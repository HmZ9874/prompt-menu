# 61　网站搭建 · Website building　·　1/3

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

**图解分册 · Illustrated volumes**　[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)

把提示词菜单做成可分享的双语网站 · Publish a bilingual prompt catalogue

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[61.01 网站需求分析 · Website brief](#61-01) · [61.02 网站类型与目标 · Site types and goals](#61-02) · [61.03 建站方式与编辑权限 · Build approaches and editors](#61-03) · [61.04 技术选型与试作 · Technology selection](#61-04) · [61.05 网站架构与渲染 · Architecture and rendering](#61-05) · [61.06 网站视觉风格 · Web visual styles](#61-06) · [61.07 页面布局与栅格 · Layout and grids](#61-07) · [61.08 网站配色 · Colour system](#61-08) · [61.09 网页字体 · Web typography](#61-09)

<a id="61-01"></a>

## 61.01　网站需求分析 · Website brief

**本节交付 · Deliverable**　首次找词访谈记录 · first-search interview

[用户故事 · User story](#05-10) · [验收标准 · Acceptance criteria](#05-09) · [RICE评分 · RICE score](#05-11) · [问题访谈 · Problem interview](#o13-1) · [招募标准 · Recruitment criteria](#o13-4) · [关键假设 · Critical assumption](#o13-6) · [早期采用者 · Early adopter](#o13-21) · [待办任务 · Jobs to be done](#o13-33) · [问题频率 · Problem frequency](#o13-35) · [痛点强度 · Pain severity](#o13-36) · [纸面原型 · Paper prototype](#o13-43) · [范围裁剪 · Scope reduction](#o16-11) · [最小可行产品 · Minimum viable product · MVP](#o16-21) · [项目章程 · Project charter](#x21-1a) · [交付物 · Deliverable](#x21-2b)

<a id="05-10"></a>

### 用户故事 · User story

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show user story in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首次找词访谈记录，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到网站需求分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — first-search interview. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for website brief?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-09"></a>

### 验收标准 · Acceptance criteria

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`05.09`

功能完成与否的可测试判定条件。<br>
Testable pass-fail conditions for a feature.

![验收标准 · Acceptance criteria](figures/05-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show acceptance criteria in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首次找词访谈记录，标出验收标准的依据。原练习是“用导出订单举例，写明字段、权限、空数据时的行为与验收步骤”。写出迁移到网站需求分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — first-search interview. Mark an example of acceptance criteria. Compare with the reference exercise “Use an order export to specify fields, permissions, behavior with no data and acceptance steps”. Which assumption changes for website brief?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“功能完成与否的可测试判定条件”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for acceptance criteria. Apply this definition — Testable pass-fail conditions for a feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊描述会让开发与测试各说各话。列出字段、权限、空数据和失败时的反馈。边界条件能把一句需求变成可验收行为。

Vague wording causes dev and QA to disagree. Define fields, permissions, empty data and failure states to make a request testable.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-11"></a>

### RICE评分 · RICE score

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`05.11`

按触达频率影响程度信心与工作量打分。<br>
Score by reach impact confidence and effort.

![RICE评分 · RICE score](figures/05-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明RICE评分。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show RICE score in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首次找词访谈记录，标出RICE评分的依据。原练习是“把触达人数乘以影响和置信度，再除以同一单位的工作量”。写出迁移到网站需求分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — first-search interview. Mark an example of RICE score. Compare with the reference exercise “Multiply reach by impact and confidence, then divide by effort in consistent units”. Which assumption changes for website brief?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“按触达频率影响程度信心与工作量打分”判断RICE评分是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for RICE score. Apply this definition — Score by reach impact confidence and effort. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　凭感觉排期会让高价值需求永远靠后。

Gut-based scheduling keeps high-value work perpetually last.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-1"></a>

### 问题访谈 · Problem interview

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.1`

追问真实经历来判断困扰是否发生。<br>
Reconstruct real incidents to check whether a problem occurs.

![问题访谈 · Problem interview](../05-生意与产品/13-需求验证/figures/13-01.png)

图例练习 · Illustration exercise<br>
共享摄影棚想法。手边只有一间空房和五个体验时段，没有付费数据。 找出谁常缺拍摄空间。问最近一次放弃拍摄的经过，记录没有发生的回答。<br>
Shared photo studio idea. One room and five trial slots. No payment history. Identify frequent space problems. Ask about the last canceled shoot and accept none.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明问题访谈。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show problem interview in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“追问真实经历来判断困扰是否发生”用在[我的首次找词访谈记录]里。给出运用问题访谈之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Reconstruct real incidents to check whether a problem occurs. Show before and after versions for problem interview. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“追问真实经历来判断困扰是否发生”判断问题访谈是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for problem interview. Apply this definition — Reconstruct real incidents to check whether a problem occurs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 真实损失比抽象兴趣具体。只找支持证据会漏掉替代解释。

In the illustrated case — Actual loss is more concrete than interest. Confirming evidence can hide alternatives.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-4"></a>

### 招募标准 · Recruitment criteria

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.4`

规定什么经历符合本轮试验。<br>
Specify which experiences qualify for a test.

![招募标准 · Recruitment criteria](../05-生意与产品/13-需求验证/figures/13-04.png)

图例练习 · Illustration exercise<br>
自行车临时代存。周末试半天，6个车位，一个值班人，只测试预约流程，不接收实车。 找三类可能使用者。按上次停车时长筛选，并记录招募地点偏差。<br>
Bike storage trial. Half-day weekend test, six spaces, one host. Simulate reservations only, no actual bikes. Recruit three potential groups. Screen by last parking duration and note location bias.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明招募标准。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show recruitment criteria in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“规定什么经历符合本轮试验”用在[我的首次找词访谈记录]里。给出运用招募标准之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Specify which experiences qualify for a test. Show before and after versions for recruitment criteria. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“规定什么经历符合本轮试验”判断招募标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for recruitment criteria. Apply this definition — Specify which experiences qualify for a test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只问车友会忽略临时访客。预约流程通过不能证明履约能力。

In the illustrated case — Cycling groups may miss occasional visitors. Reservation tests cannot prove fulfillment.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-6"></a>

### 关键假设 · Critical assumption

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.6`

若不成立就会改变产品决定的前提。<br>
A premise whose failure would change the decision.

![关键假设 · Critical assumption](../05-生意与产品/13-需求验证/figures/13-06.png)

图例练习 · Illustration exercise<br>
自行车临时代存。周末试半天，6个车位，一个值班人，只测试预约流程，不接收实车。 列最先要验证的问题。区分找不到入口、时段不合和不愿留信息。<br>
Bike storage trial. Half-day weekend test, six spaces, one host. Simulate reservations only, no actual bikes. Rank early assumptions. Separate discoverability, scheduling and disclosure.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明关键假设。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show critical assumption in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“若不成立就会改变产品决定的前提”用在[我的首次找词访谈记录]里。给出运用关键假设之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — A premise whose failure would change the decision. Show before and after versions for critical assumption. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“若不成立就会改变产品决定的前提”判断关键假设是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for critical assumption. Apply this definition — A premise whose failure would change the decision. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一放弃行为有多种原因。预约流程通过不能证明履约能力。

In the illustrated case — Abandonment has multiple causes. Reservation tests cannot prove fulfillment.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-21"></a>

### 早期采用者 · Early adopter

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.21`

较早尝试新方案的人。<br>
Someone who tries a new solution early.

![早期采用者 · Early adopter](../05-生意与产品/13-需求验证/figures/13-21.png)

图例练习 · Illustration exercise<br>
模拟一周社区借工具试点。邀请30户，12户登记，5户预约，3户取走， 每户只计一次。找优先回访对象。先问取走工具的三户，再对照未取两户。<br>
One-week tool lending pilot. Of 30 households invited, 12 registered, 5 booked and 3 collected. Count each household once. Choose early users to contact. Start with collectors then compare the two no-shows.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明早期采用者。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show early adopter in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“较早尝试新方案的人”用在[我的首次找词访谈记录]里。给出运用早期采用者之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Someone who tries a new solution early. Show before and after versions for early adopter. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“较早尝试新方案的人”判断早期采用者是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for early adopter. Apply this definition — Someone who tries a new solution early. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 实际行动提供具体情境，对照组能揭示阻力。

In the illustrated case — Actions supply context and comparison reveals friction.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-33"></a>

### 待办任务 · Jobs to be done

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.33`

用户想取得的进展。<br>
Progress a user seeks.

![待办任务 · Jobs to be done](../05-生意与产品/13-需求验证/figures/13-33.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「待办任务」，追问为何必须纸本。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Jobs to be done”. Ask why paper is needed. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明待办任务。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show jobs to be done in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用户想取得的进展”用在[我的首次找词访谈记录]里。给出运用待办任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Progress a user seeks. Show before and after versions for jobs to be done. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“用户想取得的进展”判断待办任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for jobs to be done. Apply this definition — Progress a user seeks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 任务决定替代品。

In the illustrated case — Jobs define alternatives.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-35"></a>

### 问题频率 · Problem frequency

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.35`

困难发生的次数。<br>
How often friction occurs.

![问题频率 · Problem frequency](../05-生意与产品/13-需求验证/figures/13-35.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「问题频率」，回顾近四周。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Problem frequency”. Review four weeks. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明问题频率。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show problem frequency in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“困难发生的次数”用在[我的首次找词访谈记录]里。给出运用问题频率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — How often friction occurs. Show before and after versions for problem frequency. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“困难发生的次数”判断问题频率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for problem frequency. Apply this definition — How often friction occurs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 偶发不代表常用。

In the illustrated case — Rare trouble may not recur.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-36"></a>

### 痛点强度 · Pain severity

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.36`

问题造成的负担。<br>
Burden of the problem.

![痛点强度 · Pain severity](../05-生意与产品/13-需求验证/figures/13-36.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「痛点强度」，核算耽误的事情。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Pain severity”. Identify what got delayed. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明痛点强度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show pain severity in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“问题造成的负担”用在[我的首次找词访谈记录]里。给出运用痛点强度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Burden of the problem. Show before and after versions for pain severity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“问题造成的负担”判断痛点强度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for pain severity. Apply this definition — Burden of the problem. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 耗时未必造成损失。

In the illustrated case — Elapsed time may be tolerable.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-43"></a>

### 纸面原型 · Paper prototype

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o13.43`

用纸模拟操作界面。<br>
Paper simulation of interaction.

![纸面原型 · Paper prototype](../05-生意与产品/13-需求验证/figures/13-43.png)

图例练习 · Illustration exercise<br>
仅有一台打印机和两名志愿者，试办三晚，不收款不收私人文件。 围绕「纸面原型」，画预约步骤。展示关键一步和预期结果。<br>
Pilot one printer with two volunteers over three evenings, no payments or private files. Focus on “Paper prototype”. Sketch reservation steps. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明纸面原型。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show paper prototype in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用纸模拟操作界面”用在[我的首次找词访谈记录]里。给出运用纸面原型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Paper simulation of interaction. Show before and after versions for paper prototype. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“用纸模拟操作界面”判断纸面原型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for paper prototype. Apply this definition — Paper simulation of interaction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 改动成本低。

In the illustrated case — Revisions are cheap.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-11"></a>

### 范围裁剪 · Scope reduction

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o16.11`

删掉不影响目标的功能。<br>
Remove features unnecessary for the goal.

![范围裁剪 · Scope reduction](../06-编程与数据/16-小工具开发/figures/16-11.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 输入小禾、空行、小禾，最终必须有两行，编号 1 和 2。 按以下新条件处理 若只要人数，哪些操作可以删去？ 保留输入清理和重名规则，列出可删界面与回归测试。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Alex, a blank line and Alex yield two numbered entries. Apply this change — What if only the count matters? Retain cleanup and duplicate rules. Identify removable controls and regression tests.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明范围裁剪。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show scope reduction in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“删掉不影响目标的功能”用在[我的首次找词访谈记录]里。给出运用范围裁剪之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Remove features unnecessary for the goal. Show before and after versions for scope reduction. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“删掉不影响目标的功能”判断范围裁剪是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for scope reduction. Apply this definition — Remove features unnecessary for the goal. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 人数统计仍依赖逐行清理与保留重名。去掉无关操作能缩小测试范围，核心计数规则仍要覆盖。

In the illustrated case — Counts still depend on blank lines and duplicate names. Dropping unrelated features narrows testing while preserving core checks.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-21"></a>

### 最小可行产品 · Minimum viable product · MVP

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`o16.21`

足以验证关键使用假设的最小可用版本。<br>
Smallest usable version that tests an important assumption.

![最小可行产品 · Minimum viable product · MVP](../06-编程与数据/16-小工具开发/figures/16-21.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 限定第一版范围。只做输入、分组和结果区，说明为何不用账号。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Scope the first version. Limit it to input, grouping and results and explain skipping accounts.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站需求分析”这一步，用一个小例子说明最小可行产品。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show minimum viable product · MVP in a small example for website brief. Name a clue I can find in the result.

**中阶 · Intermediate**　把“足以验证关键使用假设的最小可用版本”用在[我的首次找词访谈记录]里。给出运用最小可行产品之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first-search interview] — Smallest usable version that tests an important assumption. Show before and after versions for minimum viable product · MVP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首次找词访谈记录]。按“足以验证关键使用假设的最小可用版本”判断最小可行产品是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview] for minimum viable product · MVP. Apply this definition — Smallest usable version that tests an important assumption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先验证核心流程可避免为未知需求增加负担。

In the illustrated case — Testing the core flow first avoids speculative features.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x21-1a"></a>

### 项目章程 · Project charter

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`x21-1a`

正式授权启动项目的文件。<br>
Document that formally authorizes the project to start.

![项目章程 · Project charter](figures/x21-1a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站需求分析为例，用两句话对比“项目章程 / 项目计划”。哪一处体现项目章程？

Publish a bilingual prompt catalogue. Contrast “Project charter / Project plan” in website brief in two sentences. Point to project charter.

**中阶 · Intermediate**　为网站需求分析做一份首次找词访谈记录。把[我的材料]按“项目章程 / 项目计划”分列，标出需要同时考虑两者的地方。

Produce this evidence for website brief — first-search interview. Sort [my material] under “Project charter / Project plan”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的首次找词访谈记录]。如果把“项目章程 / 项目计划”混用，哪项判断会变？用一个边界例、一项可观察证据解释项目章程的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview]. Which decision changes if “Project charter / Project plan” are confused? Give a borderline case, an observable test for project charter and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　项目章程 / 项目计划。批准立项和安排具体执行需要不同信息。

Project charter / Project plan. Authorization and execution require different information.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x21-2b"></a>

### 交付物 · Deliverable

[61.01　网站需求分析 · Website brief](project-61.md#s01)　·　`x21-2b`

可验证的具体产出成果。<br>
A verifiable tangible output produced by work.

![交付物 · Deliverable](figures/x21-2b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站需求分析为例，用两句话对比“交付物 / 里程碑”。哪一处体现交付物？

Publish a bilingual prompt catalogue. Contrast “Deliverable / Milestone” in website brief in two sentences. Point to deliverable.

**中阶 · Intermediate**　为网站需求分析做一份首次找词访谈记录。把[我的材料]按“交付物 / 里程碑”分列，标出需要同时考虑两者的地方。

Produce this evidence for website brief — first-search interview. Sort [my material] under “Deliverable / Milestone”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的首次找词访谈记录]。如果把“交付物 / 里程碑”混用，哪项判断会变？用一个边界例、一项可观察证据解释交付物的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first-search interview]. Which decision changes if “Deliverable / Milestone” are confused? Give a borderline case, an observable test for deliverable and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　交付物 / 里程碑。节点记录何时到达，成果还需要验收内容。

Deliverable / Milestone. A milestone records timing while a deliverable needs acceptance criteria.

[↑ 61.01](#61-01) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-02"></a>

## 61.02　网站类型与目标 · Site types and goals

**本节交付 · Deliverable**　读者与站点目标表 · audience and site goals

[落地页 · Landing page](#x37-4a) · [首页 · Homepage](#x37-4b) · [管理后台 · Admin dashboard](#x37-7a) · [用户仪表盘 · User dashboard](#x37-7b) · [价值主张 · Value proposition](#x05-4a) · [收入模式 · Revenue model](#x05-5b) · [目标市场 · Target market](#x30-4b) · [行动号召 · Call to action](#30-10) · [类目映射 · Category mapping](#32-02)

<a id="x37-4a"></a>

### 落地页 · Landing page

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x37-4a`

为单一转化目标独立设计的页面。<br>
A standalone page designed for one conversion goal.

![落地页 · Landing page](figures/x37-4a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“落地页 / 首页”。哪一处体现落地页？

Publish a bilingual prompt catalogue. Contrast “Landing page / Homepage” in site types and goals in two sentences. Point to landing page.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“落地页 / 首页”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Landing page / Homepage”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“落地页 / 首页”混用，哪项判断会变？用一个边界例、一项可观察证据解释落地页的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Landing page / Homepage” are confused? Give a borderline case, an observable test for landing page and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　落地页 / 首页。落地任务越集中，越要检查无关入口是否分散注意。

Landing page / Homepage. A focused campaign benefits from checking competing exits.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-4b"></a>

### 首页 · Homepage

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x37-4b`

展示品牌全貌的入口页面。<br>
The entry point showcasing the brand overview.

![首页 · Homepage](figures/x37-4b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“首页 / 落地页”。哪一处体现首页？

Publish a bilingual prompt catalogue. Contrast “Homepage / Landing page” in site types and goals in two sentences. Point to homepage.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“首页 / 落地页”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Homepage / Landing page”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“首页 / 落地页”混用，哪项判断会变？用一个边界例、一项可观察证据解释首页的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Homepage / Landing page” are confused? Give a borderline case, an observable test for homepage and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　首页 / 落地页。落地任务越集中，越要检查无关入口是否分散注意。

Homepage / Landing page. A focused campaign benefits from checking competing exits.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-7a"></a>

### 管理后台 · Admin dashboard

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x37-7a`

面向运营人员的数据操作面板。<br>
Data operation panel for internal staff.

![管理后台 · Admin dashboard](figures/x37-7a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“管理后台 / 用户仪表盘”。哪一处体现管理后台？

Publish a bilingual prompt catalogue. Contrast “Admin dashboard / User dashboard” in site types and goals in two sentences. Point to admin dashboard.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“管理后台 / 用户仪表盘”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Admin dashboard / User dashboard”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“管理后台 / 用户仪表盘”混用，哪项判断会变？用一个边界例、一项可观察证据解释管理后台的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Admin dashboard / User dashboard” are confused? Give a borderline case, an observable test for admin dashboard and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　管理后台 / 用户仪表盘。不同角色的可见范围和允许操作需要分开验证。

Admin dashboard / User dashboard. Role visibility and allowed actions require separate checks.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-7b"></a>

### 用户仪表盘 · User dashboard

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x37-7b`

面向终端用户的个人数据视图。<br>
Personal data view for end users.

![用户仪表盘 · User dashboard](figures/x37-7b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“用户仪表盘 / 管理后台”。哪一处体现用户仪表盘？

Publish a bilingual prompt catalogue. Contrast “User dashboard / Admin dashboard” in site types and goals in two sentences. Point to user dashboard.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“用户仪表盘 / 管理后台”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “User dashboard / Admin dashboard”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“用户仪表盘 / 管理后台”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户仪表盘的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “User dashboard / Admin dashboard” are confused? Give a borderline case, an observable test for user dashboard and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户仪表盘 / 管理后台。不同角色的可见范围和允许操作需要分开验证。

User dashboard / Admin dashboard. Role visibility and allowed actions require separate checks.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x05-4a"></a>

### 价值主张 · Value proposition

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x05-4a`

你凭什么让客户选你而不选别人。<br>
Why customers pick you over alternatives.

![价值主张 · Value proposition](figures/x05-4a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“价值主张 / 卖点”。哪一处体现价值主张？

Publish a bilingual prompt catalogue. Contrast “Value proposition / Selling point” in site types and goals in two sentences. Point to value proposition.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“价值主张 / 卖点”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Value proposition / Selling point”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“价值主张 / 卖点”混用，哪项判断会变？用一个边界例、一项可观察证据解释价值主张的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Value proposition / Selling point” are confused? Give a borderline case, an observable test for value proposition and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　价值主张 / 卖点。产品特性要和实际收益建立联系。

Value proposition / Selling point. Features need a link to an actual customer benefit.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x05-5b"></a>

### 收入模式 · Revenue model

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x05-5b`

具体靠什么收费、收多少。<br>
Specific pricing structure and fee amounts.

![收入模式 · Revenue model](figures/x05-5b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“收入模式 / 商业模式画布”。哪一处体现收入模式？

Publish a bilingual prompt catalogue. Contrast “Revenue model / Business model canvas” in site types and goals in two sentences. Point to revenue model.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“收入模式 / 商业模式画布”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Revenue model / Business model canvas”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“收入模式 / 商业模式画布”混用，哪项判断会变？用一个边界例、一项可观察证据解释收入模式的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Revenue model / Business model canvas” are confused? Give a borderline case, an observable test for revenue model and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　收入模式 / 商业模式画布。有收入来源仍需检查交付成本和合作条件。

Revenue model / Business model canvas. A revenue stream still needs a check on delivery costs and partners.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x30-4b"></a>

### 目标市场 · Target market

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`x30-4b`

企业选定重点服务的那个细分市场。<br>
The specific segment a firm chooses to serve.

![目标市场 · Target market](figures/x30-4b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站类型与目标为例，用两句话对比“目标市场 / 市场细分”。哪一处体现目标市场？

Publish a bilingual prompt catalogue. Contrast “Target market / Market segmentation” in site types and goals in two sentences. Point to target market.

**中阶 · Intermediate**　为网站类型与目标做一份读者与站点目标表。把[我的材料]按“目标市场 / 市场细分”分列，标出需要同时考虑两者的地方。

Produce this evidence for site types and goals — audience and site goals. Sort [my material] under “Target market / Market segmentation”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的读者与站点目标表]。如果把“目标市场 / 市场细分”混用，哪项判断会变？用一个边界例、一项可观察证据解释目标市场的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals]. Which decision changes if “Target market / Market segmentation” are confused? Give a borderline case, an observable test for target market and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标市场 / 市场细分。划出群体后还需要选择服务对象。

Target market / Market segmentation. Forming segments still leaves a choice of whom to serve.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="30-10"></a>

### 行动号召 · Call to action

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`30.10`

引导访客下一步的具体指令。<br>
A specific instruction guiding the next step.

![行动号召 · Call to action](figures/30-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站类型与目标”这一步，用一个小例子说明行动号召。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show call to action in a small example for site types and goals. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出读者与站点目标表，标出行动号召的依据。原练习是“只有在条款确认后，才把试用时长和后续费用写在按钮旁”。写出迁移到网站类型与目标时必须改动的一个假设。

Use [my inputs] to produce this evidence — audience and site goals. Mark an example of call to action. Compare with the reference exercise “After checking the terms, state trial length and subsequent fees next to the button”. Which assumption changes for site types and goals?

**高阶 · Advanced**　请以前端负责人的视角审查[我的读者与站点目标表]。按“引导访客下一步的具体指令”判断行动号召是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals] for call to action. Apply this definition — A specific instruction guiding the next step. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊指令让访客不知道点哪里。

Vague wording leaves visitors unsure where to click.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="32-02"></a>

### 类目映射 · Category mapping

[61.02　网站类型与目标 · Site types and goals](project-61.md#s02)　·　`32.02`

把本地商品归入平台官方类目的对应关系。<br>
Matching local products to the platform’s official categories.

![类目映射 · Category mapping](figures/32-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站类型与目标”这一步，用一个小例子说明类目映射。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show category mapping in a small example for site types and goals. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出读者与站点目标表，标出类目映射的依据。原练习是“对照平台类目树逐层确认叶子节点再提交”。写出迁移到网站类型与目标时必须改动的一个假设。

Use [my inputs] to produce this evidence — audience and site goals. Mark an example of category mapping. Compare with the reference exercise “Verify the leaf node against the platform tree before submitting”. Which assumption changes for site types and goals?

**高阶 · Advanced**　请以前端负责人的视角审查[我的读者与站点目标表]。按“把本地商品归入平台官方类目的对应关系”判断类目映射是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my audience and site goals] for category mapping. Apply this definition — Matching local products to the platform’s official categories. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　错挂类目会让搜索流量和广告位全部错位。

Wrong category placement misaligns search traffic and ad slots.

[↑ 61.02](#61-02) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-03"></a>

## 61.03　建站方式与编辑权限 · Build approaches and editors

**本节交付 · Deliverable**　编辑权限矩阵 · editor matrix

[静态站点 · Static site](#t61-03) · [内容管理系统 · CMS](#t61-04) · [无代码搭建 · No-code building](#t61-05) · [低代码开发 · Low-code development](#t61-06) · [技术选型 · Technology selection](#40-01) · [角色访问控制 · RBAC](#t61-26)

<a id="t61-03"></a>

### 静态站点 · Static site

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`T61.03`

把预先准备好的文件直接给浏览器。<br>
Serve prepared files directly.

![静态站点 · Static site](figures/px-61-03.png)

写好页面 → 托管 → 浏览器 · HTML → Host → Browser

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“写好页面 → 托管 → 浏览器”演示静态站点，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show static site with “HTML → Host → Browser”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对建站方式与编辑权限，把“写好页面 → 托管 → 浏览器”换成[我的材料]里的例子。保留静态站点的关键关系，做出编辑权限矩阵并标一处可能失败的地方。

For build approaches and editors, adapt “HTML → Host → Browser” to [my material]. Show how static site works in the new case. Produce this evidence — editor matrix. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的编辑权限矩阵]中的静态站点。已知“只读目录可先减少服务器依赖”。关掉本地开发服务，只交付文件夹，找出失效的检索或写入操作。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review static site in [my editor matrix]. Use this criterion — A read-only directory needs few moving parts. Stop the development server and hand over only the folder. Identify broken searches or writes. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　只读目录可先减少服务器依赖。

A read-only directory needs few moving parts.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-04"></a>

### 内容管理系统 · CMS

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`T61.04`

让编辑通过后台管理可发布内容。<br>
Let editors manage publishable content.

![内容管理系统 · CMS](figures/px-61-04.png)

草稿 → 审阅 → 发布 · Draft → Review → Publish

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“草稿 → 审阅 → 发布”演示内容管理系统，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show CMS with “Draft → Review → Publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对建站方式与编辑权限，把“草稿 → 审阅 → 发布”换成[我的材料]里的例子。保留内容管理系统的关键关系，做出编辑权限矩阵并标一处可能失败的地方。

For build approaches and editors, adapt “Draft → Review → Publish” to [my material]. Show how CMS works in the new case. Produce this evidence — editor matrix. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的编辑权限矩阵]中的内容管理系统。已知“编辑能更新文章而不必修改模板”。作者刚撤回草稿，编辑仍开着旧版预览，画出阻止误发的流程。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review CMS in [my editor matrix]. Use this criterion — Editors can change copy without touching templates. An author withdraws a draft while an editor views it. Prevent an accidental release. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑能更新文章而不必修改模板。

Editors can change copy without touching templates.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-05"></a>

### 无代码搭建 · No-code building

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`T61.05`

用界面和规则组合网页。<br>
Assemble pages using visual controls.

![无代码搭建 · No-code building](figures/px-61-05.png)

拖入表单 → 绑定字段 → 预览 · Form → Bind fields → Preview

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“拖入表单 → 绑定字段 → 预览”演示无代码搭建，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show no-code building with “Form → Bind fields → Preview”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对建站方式与编辑权限，把“拖入表单 → 绑定字段 → 预览”换成[我的材料]里的例子。保留无代码搭建的关键关系，做出编辑权限矩阵并标一处可能失败的地方。

For build approaches and editors, adapt “Form → Bind fields → Preview” to [my material]. Show how no-code building works in the new case. Produce this evidence — editor matrix. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的编辑权限矩阵]中的无代码搭建。已知“先验证工具支持导出和必需的交互”。将三张卡导出再导入，检查关联图片、双语字段和自定义筛选。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review no-code building in [my editor matrix]. Use this criterion — Test export and essential interactions early. Export and reimport three cards. Check image relations, both languages and custom filters. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先验证工具支持导出和必需的交互。

Test export and essential interactions early.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-06"></a>

### 低代码开发 · Low-code development

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`T61.06`

用可视化模块搭配少量自定义逻辑。<br>
Combine visual modules with custom logic.

![低代码开发 · Low-code development](figures/px-61-06.png)

表单 → 自定义检查 → 状态 · Form → Custom test → State

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“表单 → 自定义检查 → 状态”演示低代码开发，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show low-code development with “Form → Custom test → State”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对建站方式与编辑权限，把“表单 → 自定义检查 → 状态”换成[我的材料]里的例子。保留低代码开发的关键关系，做出编辑权限矩阵并标一处可能失败的地方。

For build approaches and editors, adapt “Form → Custom test → State” to [my material]. Show how low-code development works in the new case. Produce this evidence — editor matrix. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的编辑权限矩阵]中的低代码开发。已知“把特殊逻辑隔离便于复查”。表单平台升级后，用一条空记录复测自定义规则与默认规则的执行次序。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review low-code development in [my editor matrix]. Use this criterion — Isolating custom logic makes review easier. After a platform update, use a blank entry to trace default and custom validation order. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　把特殊逻辑隔离便于复查。

Isolating custom logic makes review easier.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-01"></a>

### 技术选型 · Technology selection

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`40.01`

为某项功能选定具体产品或服务。<br>
Choosing a concrete product or service for a function.

![技术选型 · Technology selection](figures/40-01.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“建站方式与编辑权限”这一步，用一个小例子说明技术选型。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show technology selection in a small example for build approaches and editors. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出编辑权限矩阵，标出技术选型的依据。原练习是“在方案文档中写明所选服务及替代理由”。写出迁移到建站方式与编辑权限时必须改动的一个假设。

Use [my inputs] to produce this evidence — editor matrix. Mark an example of technology selection. Compare with the reference exercise “Record the chosen service and why alternatives were rejected”. Which assumption changes for build approaches and editors?

**高阶 · Advanced**　请以前端负责人的视角审查[我的编辑权限矩阵]。按“为某项功能选定具体产品或服务”判断技术选型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my editor matrix] for technology selection. Apply this definition — Choosing a concrete product or service for a function. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有依据的选型会在迁移时暴露隐性限制。

Unjustified choices surface hidden limits during migration.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-26"></a>

### 角色访问控制 · RBAC

[61.03　建站方式与编辑权限 · Build approaches and editors](project-61.md#s03)　·　`T61.26`

按职责集中分配操作权限。<br>
Group permissions by role.

![角色访问控制 · RBAC](figures/px-61-26.png)

校对员 → 可评论 → 发布受限 · Reviewer → Comment → No publish

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“校对员 → 可评论 → 发布受限”演示角色访问控制，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show RBAC with “Reviewer → Comment → No publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对建站方式与编辑权限，把“校对员 → 可评论 → 发布受限”换成[我的材料]里的例子。保留角色访问控制的关键关系，做出编辑权限矩阵并标一处可能失败的地方。

For build approaches and editors, adapt “Reviewer → Comment → No publish” to [my material]. Show how RBAC works in the new case. Produce this evidence — editor matrix. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的编辑权限矩阵]中的角色访问控制。已知“编辑界面隐藏按钮仍要有服务端校验”。让校对员分别试评论与发布，对照界面提示和实际保存状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review RBAC in [my editor matrix]. Use this criterion — Hidden controls still require server checks. Compare reviewer comments and publishing against actual stored state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑界面隐藏按钮仍要有服务端校验。

Hidden controls still require server checks.

[↑ 61.03](#61-03) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-04"></a>

## 61.04　技术选型与试作 · Technology selection

**本节交付 · Deliverable**　同一张卡的两份原型 · two builds of one card

[超文本标记语言 · HTML](#t61-07) · [层叠样式表 · CSS](#t61-08) · [JavaScript 脚本 · JavaScript](#t61-09) · [React · React](#t61-10) · [Vue · Vue](#t61-11) · [Next.js · Next.js](#t61-12) · [文档对象模型 · DOM](#o16-58) · [事件驱动 · Event-driven design](#o16-30) · [响应式更新 · Reactive update](#o16-13) · [运行时依赖 · Runtime dependency](#06-06)

<a id="t61-07"></a>

### 超文本标记语言 · HTML

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.07`

用元素表达网页内容和结构。<br>
Describe page meaning with elements.

![超文本标记语言 · HTML](figures/px-61-07.png)

文章 → 标题 → 段落 · article → h1 → p

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“文章 → 标题 → 段落”演示超文本标记语言，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show HTML with “article → h1 → p”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“文章 → 标题 → 段落”换成[我的材料]里的例子。保留超文本标记语言的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “article → h1 → p” to [my material]. Show how HTML works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的超文本标记语言。已知“语义结构帮助读者和工具理解顺序”。移除样式，只读标题、导航和表单标签，找出跳级或无名控件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review HTML in [my two builds of one card]. Use this criterion — Semantic structure makes order legible to tools. Disable styles and audit heading order, landmarks and unnamed controls. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　语义结构帮助读者和工具理解顺序。

Semantic structure makes order legible to tools.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-08"></a>

### 层叠样式表 · CSS

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.08`

按规则控制排版和视觉表现。<br>
Apply presentation rules to structured content.

![层叠样式表 · CSS](figures/px-61-08.png)

段落 → 字号 → 行高 · p → 18 px → 1.6

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“段落 → 字号 → 行高”演示层叠样式表，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show CSS with “p → 18 px → 1.6”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“段落 → 字号 → 行高”换成[我的材料]里的例子。保留层叠样式表的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “p → 18 px → 1.6” to [my material]. Show how CSS works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的层叠样式表。已知“统一规则能避免逐页调整”。把英文标题延长一倍，定位换行、行高和容器溢出之间的关系。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review CSS in [my two builds of one card]. Use this criterion — Shared rules avoid page-by-page fixes. Double the title length and trace wrapping, line height and box overflow. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　统一规则能避免逐页调整。

Shared rules avoid page-by-page fixes.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-09"></a>

### JavaScript 脚本 · JavaScript

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.09`

让网页响应事件和更新内容。<br>
Respond to events and update content.

![JavaScript 脚本 · JavaScript](figures/px-61-09.png)

输入 → 筛选 → 三项 · Input → Filter → 3 results

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“输入 → 筛选 → 三项”演示JavaScript 脚本，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show javaScript with “Input → Filter → 3 results”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“输入 → 筛选 → 三项”换成[我的材料]里的例子。保留JavaScript 脚本的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “Input → Filter → 3 results” to [my material]. Show how javaScript works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的JavaScript 脚本。已知“交互还要说明无结果时显示什么”。连续输入两个词，让首次请求最后返回，验证结果没有倒退。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review javaScript in [my two builds of one card]. Use this criterion — Interactions also need a no-results outcome. Type two queries and return the first response last. Verify that results stay current. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　交互还要说明无结果时显示什么。

Interactions also need a no-results outcome.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-10"></a>

### React · React

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.10`

用组件和状态描述界面。<br>
Describe interfaces with components and state.

![React · React](figures/px-61-10.png)

选择标签 → 状态 → 卡片 · Tag → State → Cards

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“选择标签 → 状态 → 卡片”演示React，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show react with “Tag → State → Cards”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“选择标签 → 状态 → 卡片”换成[我的材料]里的例子。保留React的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “Tag → State → Cards” to [my material]. Show how react works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的React。已知“明确谁持有状态才能避免多个视图不同步”。改变卡片顺序，检查收藏状态是否随卡片编号移动。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review react in [my two builds of one card]. Use this criterion — State ownership keeps views consistent. Reorder cards and check whether saved state follows IDs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　明确谁持有状态才能避免多个视图不同步。

State ownership keeps views consistent.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-11"></a>

### Vue · Vue

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.11`

用响应式数据驱动界面模板。<br>
Drive templates with reactive data.

![Vue · Vue](figures/px-61-11.png)

计数 → 模板 → 徽标 · Count → Template → Badge

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“计数 → 模板 → 徽标”演示Vue，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show vue with “Count → Template → Badge”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“计数 → 模板 → 徽标”换成[我的材料]里的例子。保留Vue的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “Count → Template → Badge” to [my material]. Show how vue works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的Vue。已知“把派生值留给计算规则可少维护一份数据”。用同一条数据驱动徽标和列表，清空筛选后比较两处数量。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review vue in [my two builds of one card]. Use this criterion — Deriving counts avoids duplicate state. Drive the badge and list from one source. Compare counts after clearing filters. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　把派生值留给计算规则可少维护一份数据。

Deriving counts avoids duplicate state.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-12"></a>

### Next.js · Next.js

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`T61.12`

组织 React 路由、页面与服务端功能的框架。<br>
A framework for React routes, pages and server features.

![Next.js · Next.js](figures/px-61-12.png)

路径 → 页面 → 详情 · Route → Page → Detail

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“路径 → 页面 → 详情”演示Next.js，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show next.js with “Route → Page → Detail”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对技术选型与试作，把“路径 → 页面 → 详情”换成[我的材料]里的例子。保留Next.js的关键关系，做出同一张卡的两份原型并标一处可能失败的地方。

For technology selection, adapt “Route → Page → Detail” to [my material]. Show how next.js works in the new case. Produce this evidence — two builds of one card. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的同一张卡的两份原型]中的Next.js。已知“先按更新频率决定哪些内容要动态获取”。直接访问详情网址并刷新，标出路由参数、取数位置与缺页处理。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review next.js in [my two builds of one card]. Use this criterion — Freshness helps decide what needs dynamic data. Open a detail URL directly and reload. Trace route parameters, data access and missing pages. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先按更新频率决定哪些内容要动态获取。

Freshness helps decide what needs dynamic data.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-58"></a>

### 文档对象模型 · DOM

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`o16.58`

页面节点组成的树。<br>
Tree of page nodes.

![文档对象模型 · DOM](../06-编程与数据/16-小工具开发/figures/16-58.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「文档对象模型」，只更新目标行。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “DOM”. Update the affected node. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“技术选型与试作”这一步，用一个小例子说明文档对象模型。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show DOM in a small example for technology selection. Name a clue I can find in the result.

**中阶 · Intermediate**　把“页面节点组成的树”用在[我的同一张卡的两份原型]里。给出运用文档对象模型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two builds of one card] — Tree of page nodes. Show before and after versions for DOM. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的同一张卡的两份原型]。按“页面节点组成的树”判断文档对象模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my two builds of one card] for DOM. Apply this definition — Tree of page nodes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留其他输入状态。

In the illustrated case — Preserves unrelated edits.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-30"></a>

### 事件驱动 · Event-driven design

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`o16.30`

由点击等事件触发相应处理。<br>
Handling work in response to events such as clicks.

![事件驱动 · Event-driven design](../06-编程与数据/16-小工具开发/figures/16-30.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 绑定分组动作。只初始化一次处理器，让按键提交也走同一路径。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Connect the grouping action. Bind once and route keyboard submission through the same path.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“技术选型与试作”这一步，用一个小例子说明事件驱动。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show event-driven design in a small example for technology selection. Name a clue I can find in the result.

**中阶 · Intermediate**　把“由点击等事件触发相应处理”用在[我的同一张卡的两份原型]里。给出运用事件驱动之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two builds of one card] — Handling work in response to events such as clicks. Show before and after versions for event-driven design. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的同一张卡的两份原型]。按“由点击等事件触发相应处理”判断事件驱动是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my two builds of one card] for event-driven design. Apply this definition — Handling work in response to events such as clicks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两条独立路径容易产生不同结果。

In the illustrated case — Independent paths can drift apart.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-13"></a>

### 响应式更新 · Reactive update

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`o16.13`

输入变动后自动刷新依赖它的结果。<br>
Refresh dependent output when the input changes.

![响应式更新 · Reactive update](../06-编程与数据/16-小工具开发/figures/16-13.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 修改输入后显示“请重新整理”，暂时停用复制。 按以下新条件处理 若改成输入时自动更新，还需要哪个状态？ 列空输入、输入中、已更新与清空四个状态。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — After editing, show “Process again” and disable copy temporarily. Apply this change — What changes with live updates? Cover empty, editing, current and cleared states.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“技术选型与试作”这一步，用一个小例子说明响应式更新。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show reactive update in a small example for technology selection. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变动后自动刷新依赖它的结果”用在[我的同一张卡的两份原型]里。给出运用响应式更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my two builds of one card] — Refresh dependent output when the input changes. Show before and after versions for reactive update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的同一张卡的两份原型]。按“输入变动后自动刷新依赖它的结果”判断响应式更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my two builds of one card] for reactive update. Apply this definition — Refresh dependent output when the input changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 实时计算会缩短等待过程，空值和复制失败仍会发生。要让使用者知道当前结果对应哪次输入。

In the illustrated case — Live computation shortens waiting, while empty input and copy failure remain. Show which input the current output reflects.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-06"></a>

### 运行时依赖 · Runtime dependency

[61.04　技术选型与试作 · Technology selection](project-61.md#s04)　·　`06.06`

程序启动或工作时需要的外部组件。<br>
An external component required while an application runs.

![运行时依赖 · Runtime dependency](figures/06-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“技术选型与试作”这一步，用一个小例子说明运行时依赖。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show runtime dependency in a small example for technology selection. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同一张卡的两份原型，标出运行时依赖的依据。原练习是“列出每个目标系统所需的运行库和资源，设计干净环境启动测试”。写出迁移到技术选型与试作时必须改动的一个假设。

Use [my inputs] to produce this evidence — two builds of one card. Mark an example of runtime dependency. Compare with the reference exercise “List runtimes and assets per platform and design a clean-environment launch test”. Which assumption changes for technology selection?

**高阶 · Advanced**　请以前端负责人的视角审查[我的同一张卡的两份原型]。按“程序启动或工作时需要的外部组件”判断运行时依赖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my two builds of one card] for runtime dependency. Apply this definition — An external component required while an application runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　开发机上已有的组件可能让漏打包的问题暂时不出现。

Preinstalled components can hide packaging omissions.

[↑ 61.04](#61-04) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-05"></a>

## 61.05　网站架构与渲染 · Architecture and rendering

**本节交付 · Deliverable**　首屏请求时序图 · request timeline

[静态生成 · SSG](#t61-13) · [服务端渲染 · SSR](#t61-14) · [客户端渲染 · CSR](#t61-15) · [前后端分离 · Decoupled frontend and backend](#t61-16) · [镜像构建 · Image build](#40-02) · [纵向切片 · Vertical slice](#o16-4) · [数据模型 · Data model](#o16-45) · [不可变更新 · Immutable update](#o16-51)

<a id="t61-13"></a>

### 静态生成 · SSG

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`T61.13`

在构建阶段把内容做成页面。<br>
Produce pages at build time.

![静态生成 · SSG](figures/px-61-13.png)

稿件 → 构建 → 现成页面 · Content → Build → HTML

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“稿件 → 构建 → 现成页面”演示静态生成，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show SSG with “Content → Build → HTML”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站架构与渲染，把“稿件 → 构建 → 现成页面”换成[我的材料]里的例子。保留静态生成的关键关系，做出首屏请求时序图并标一处可能失败的地方。

For architecture and rendering, adapt “Content → Build → HTML” to [my material]. Show how SSG works in the new case. Produce this evidence — request timeline. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏请求时序图]中的静态生成。已知“发布后更新内容要安排重新生成”。改一处标题但不重建，判断访客何时能看到新稿。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review SSG in [my request timeline]. Use this criterion — Content changes need a regeneration plan. Change a title without rebuilding. Determine when visitors can see it. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　发布后更新内容要安排重新生成。

Content changes need a regeneration plan.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-14"></a>

### 服务端渲染 · SSR

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`T61.14`

在请求时由服务器生成页面。<br>
Render HTML on the server at request time.

![服务端渲染 · SSR](figures/px-61-14.png)

请求 → 服务端 → 页面 · Request → Server → HTML

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“请求 → 服务端 → 页面”演示服务端渲染，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show SSR with “Request → Server → HTML”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站架构与渲染，把“请求 → 服务端 → 页面”换成[我的材料]里的例子。保留服务端渲染的关键关系，做出首屏请求时序图并标一处可能失败的地方。

For architecture and rendering, adapt “Request → Server → HTML” to [my material]. Show how SSR works in the new case. Produce this evidence — request timeline. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏请求时序图]中的服务端渲染。已知“请求期生成会把数据等待带入响应”。用慢数据源请求详情页，分开计时取数、生成和首屏出现。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review SSR in [my request timeline]. Use this criterion — Data waits can enter response time. Use a slow data source and time fetching, server output and first display separately. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　请求期生成会把数据等待带入响应。

Data waits can enter response time.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-15"></a>

### 客户端渲染 · CSR

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`T61.15`

主要由浏览器运行脚本来绘制界面。<br>
Render the main interface in the browser.

![客户端渲染 · CSR](figures/px-61-15.png)

外壳 → 脚本 → 列表 · Shell → Script → List

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“外壳 → 脚本 → 列表”演示客户端渲染，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show CSR with “Shell → Script → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站架构与渲染，把“外壳 → 脚本 → 列表”换成[我的材料]里的例子。保留客户端渲染的关键关系，做出首屏请求时序图并标一处可能失败的地方。

For architecture and rendering, adapt “Shell → Script → List” to [my material]. Show how CSR works in the new case. Produce this evidence — request timeline. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏请求时序图]中的客户端渲染。已知“要给脚本和数据尚未就绪时的页面设计反馈”。暂缓脚本加载，记录空壳中仍可读的内容与等待反馈。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review CSR in [my request timeline]. Use this criterion — Loading feedback covers script and data delays. Delay scripts and log readable shell content and waiting feedback. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　要给脚本和数据尚未就绪时的页面设计反馈。

Loading feedback covers script and data delays.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-16"></a>

### 前后端分离 · Decoupled frontend and backend

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`T61.16`

界面和业务通过约定交换数据。<br>
Separate interface and service using a contract.

![前后端分离 · Decoupled frontend and backend](figures/px-61-16.png)

页面 → 接口 → 业务服务 · UI → API → Service

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“页面 → 接口 → 业务服务”演示前后端分离，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show decoupled frontend and backend with “UI → API → Service”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站架构与渲染，把“页面 → 接口 → 业务服务”换成[我的材料]里的例子。保留前后端分离的关键关系，做出首屏请求时序图并标一处可能失败的地方。

For architecture and rendering, adapt “UI → API → Service” to [my material]. Show how decoupled frontend and backend works in the new case. Produce this evidence — request timeline. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏请求时序图]中的前后端分离。已知“双方可分别测试字段变化”。让接口新增可选字段，分别验证旧客户端和新客户端。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review decoupled frontend and backend in [my request timeline]. Use this criterion — Field changes can be tested on each side. Add an optional response field and test both clients. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　双方可分别测试字段变化。

Field changes can be tested on each side.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-02"></a>

### 镜像构建 · Image build

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`40.02`

从源码生成可运行的容器文件。<br>
Creating a runnable container file from source code.

![镜像构建 · Image build](figures/40-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站架构与渲染”这一步，用一个小例子说明镜像构建。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show image build in a small example for architecture and rendering. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首屏请求时序图，标出镜像构建的依据。原练习是“在示例构建记录中对比基础镜像是否锁定为同一版本”。写出迁移到网站架构与渲染时必须改动的一个假设。

Use [my inputs] to produce this evidence — request timeline. Mark an example of image build. Compare with the reference exercise “Check whether the sample build records pin the same base image version”. Which assumption changes for architecture and rendering?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏请求时序图]。按“从源码生成可运行的容器文件”判断镜像构建是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request timeline] for image build. Apply this definition — Creating a runnable container file from source code. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　基础镜像漂移会让同一代码在不同环境表现不一。

Base-image drift makes identical code behave differently across environments.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-4"></a>

### 纵向切片 · Vertical slice

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`o16.4`

打通一项从输入到输出的完整小功能。<br>
Implement one thin end-to-end feature.

![纵向切片 · Vertical slice](../06-编程与数据/16-小工具开发/figures/16-04.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 写最小功能清单。从粘贴到两组展示走通，撤掉随机和导出。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Scope a working slice. Cover paste through display. Exclude randomization and export.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站架构与渲染”这一步，用一个小例子说明纵向切片。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show vertical slice in a small example for architecture and rendering. Name a clue I can find in the result.

**中阶 · Intermediate**　把“打通一项从输入到输出的完整小功能”用在[我的首屏请求时序图]里。给出运用纵向切片之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request timeline] — Implement one thin end-to-end feature. Show before and after versions for vertical slice. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏请求时序图]。按“打通一项从输入到输出的完整小功能”判断纵向切片是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request timeline] for vertical slice. Apply this definition — Implement one thin end-to-end feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 固定顺序才能复核结果。可重复的输入让回归检查有基准。

In the illustrated case — Deterministic order makes output auditable. Repeatable inputs provide a regression baseline.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-45"></a>

### 数据模型 · Data model

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`o16.45`

字段及关系的约定。<br>
Field and relationship design.

![数据模型 · Data model](../06-编程与数据/16-小工具开发/figures/16-45.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数据模型」，定义一条记录。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Data model”. Specify a record. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站架构与渲染”这一步，用一个小例子说明数据模型。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show data model in a small example for architecture and rendering. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字段及关系的约定”用在[我的首屏请求时序图]里。给出运用数据模型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request timeline] — Field and relationship design. Show before and after versions for data model. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏请求时序图]。按“字段及关系的约定”判断数据模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request timeline] for data model. Apply this definition — Field and relationship design. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 界面和存储需一致。

In the illustrated case — UI and storage need agreement.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-51"></a>

### 不可变更新 · Immutable update

[61.05　网站架构与渲染 · Architecture and rendering](project-61.md#s05)　·　`o16.51`

返回新值保留旧值。<br>
Returning a new state.

![不可变更新 · Immutable update](../06-编程与数据/16-小工具开发/figures/16-51.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「不可变更新」，保留修改前快照。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Immutable update”. Keep prior state. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站架构与渲染”这一步，用一个小例子说明不可变更新。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show immutable update in a small example for architecture and rendering. Name a clue I can find in the result.

**中阶 · Intermediate**　把“返回新值保留旧值”用在[我的首屏请求时序图]里。给出运用不可变更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request timeline] — Returning a new state. Show before and after versions for immutable update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏请求时序图]。按“返回新值保留旧值”判断不可变更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request timeline] for immutable update. Apply this definition — Returning a new state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便撤销。

In the illustrated case — Supports undo.

[↑ 61.05](#61-05) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-06"></a>

## 61.06　网站视觉风格 · Web visual styles

**本节交付 · Deliverable**　同文案两版首页 · same copy in two designs

[极简主义 · Minimalism](#t61-41) · [瑞士国际主义风格 · Swiss Style](#t61-42) · [粗野主义 · Brutalism](#t61-43) · [新粗野主义 · Neubrutalism](#t61-44) · [玻璃拟态 · Glassmorphism](#t61-45) · [新拟物化 · Neumorphism](#t61-46) · [拟物化 · Skeuomorphism](#t61-47) · [扁平化设计 · Flat design](#t61-48) · [便当盒布局 · Bento grid](#t61-49) · [编辑设计风格 · Editorial design](#t61-50) · [未来主义 · Futurism](#t61-51) · [复古未来主义 · Retrofuturism](#t61-52) · [有机设计 · Organic design](#t61-53) · [极繁主义 · Maximalism](#t61-54) · [沉浸式网页 · Immersive web design](#t61-55)

<a id="t61-41"></a>

### 极简主义 · Minimalism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.41`

减少元素以突出一个主要任务。<br>
Reduce elements to foreground one task.

![极简主义 · Minimalism](figures/px-61-41.png)

留白 → 标题 → 主按钮 · Space → Title → Action

**初阶 · Beginner**　用极简主义设计一张城市步行路线卡。保留标题、距离和入口，指出留白、标题和主按钮在哪里。

Design a city walk card in Minimalism. Keep the title, distance and entry action. Point out Space, Title and Action.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注极简主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Minimalism.

**高阶 · Advanced**　用同一组[三张卡]做极简主义版和朴素对照版。删掉副标题，再问首次访客点击入口后会看到什么。设计找词任务，重点检查“删掉辅助文字后还要能预测下一步”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Minimalism with a plain control using the same [three cards]. Remove the subtitle and ask newcomers to predict the destination. Test a lookup task with this criterion in mind — After removing copy the next action must remain clear. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　删掉辅助文字后还要能预测下一步。

After removing copy the next action must remain clear.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-42"></a>

### 瑞士国际主义风格 · Swiss Style

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.42`

用严谨网格和清晰字体组织信息。<br>
Use grids and deliberate typographic hierarchy.

![瑞士国际主义风格 · Swiss Style](figures/px-61-42.png)

网格 → 左齐 → 层级 · Grid → Align → Scale

**初阶 · Beginner**　用瑞士国际主义风格设计一张城市步行路线卡。保留标题、距离和入口，指出网格、左齐和层级在哪里。

Design a city walk card in Swiss Style. Keep the title, distance and entry action. Point out Grid, Align and Scale.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注瑞士国际主义风格的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Swiss Style.

**高阶 · Advanced**　用同一组[三张卡]做瑞士国际主义风格版和朴素对照版。把两种语言的日期与标题对齐，标出基线错位和断行。设计找词任务，重点检查“共同基线有助于快速扫描日期与标题”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Swiss Style with a plain control using the same [three cards]. Align dates and titles in two languages. Mark baseline drift and wrapping. Test a lookup task with this criterion in mind — Shared baselines aid scanning dates and titles. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　共同基线有助于快速扫描日期与标题。

Shared baselines aid scanning dates and titles.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-43"></a>

### 粗野主义 · Brutalism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.43`

保留直接粗粝的网页结构。<br>
Expose raw and direct web structure.

![粗野主义 · Brutalism](figures/px-61-43.png)

原色 → 粗字 → 链接 · Primary → Bold → Link

**初阶 · Beginner**　用粗野主义设计一张城市步行路线卡。保留标题、距离和入口，指出原色、粗字和链接在哪里。

Design a city walk card in Brutalism. Keep the title, distance and entry action. Point out Primary, Bold and Link.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注粗野主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Brutalism.

**高阶 · Advanced**　用同一组[三张卡]做粗野主义版和朴素对照版。只用键盘区分装饰文本、链接与可提交按钮。设计找词任务，重点检查“刻意粗糙仍要让链接有清晰状态”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Brutalism with a plain control using the same [three cards]. Distinguish decorative text, links and submit controls by keyboard. Test a lookup task with this criterion in mind — Raw appearance still needs recognisable links. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　刻意粗糙仍要让链接有清晰状态。

Raw appearance still needs recognisable links.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-44"></a>

### 新粗野主义 · Neubrutalism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.44`

用重边线、平色和硬阴影强调物块。<br>
Emphasise blocks with outlines and hard shadows.

![新粗野主义 · Neubrutalism](figures/px-61-44.png)

平色 → 轮廓 → 硬影 · Flat → Outline → Shadow

**初阶 · Beginner**　用新粗野主义设计一张城市步行路线卡。保留标题、距离和入口，指出平色、轮廓和硬影在哪里。

Design a city walk card in Neubrutalism. Keep the title, distance and entry action. Point out Flat, Outline and Shadow.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注新粗野主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Neubrutalism.

**高阶 · Advanced**　用同一组[三张卡]做新粗野主义版和朴素对照版。对比黑框标签与真按钮，标明可触发状态。设计找词任务，重点检查“要区分装饰物块和真正的可按控件”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Neubrutalism with a plain control using the same [three cards]. Distinguish framed tags from real buttons and show actionable states. Test a lookup task with this criterion in mind — Distinguish decorative blocks from actionable controls. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　要区分装饰物块和真正的可按控件。

Distinguish decorative blocks from actionable controls.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-45"></a>

### 玻璃拟态 · Glassmorphism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.45`

用半透明面板表现前后层次。<br>
Suggest depth with translucent panels.

![玻璃拟态 · Glassmorphism](figures/px-61-45.png)

背景 → 透层 → 文字 · Scene → Glass → Text

**初阶 · Beginner**　用玻璃拟态设计一张城市步行路线卡。保留标题、距离和入口，指出背景、透层和文字在哪里。

Design a city walk card in Glassmorphism. Keep the title, distance and entry action. Point out Scene, Glass and Text.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注玻璃拟态的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Glassmorphism.

**高阶 · Advanced**　用同一组[三张卡]做玻璃拟态版和朴素对照版。在最亮和最暗的两块背景上检查小字。设计找词任务，重点检查“背景变化会改变文字对比度”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Glassmorphism with a plain control using the same [three cards]. Check small text over the brightest and darkest areas. Test a lookup task with this criterion in mind — Test contrast over different backgrounds. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　背景变化会改变文字对比度。

Test contrast over different backgrounds.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-46"></a>

### 新拟物化 · Neumorphism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.46`

用同色高光与阴影模拟凸凹。<br>
Use tonal shadows and highlights for relief.

![新拟物化 · Neumorphism](figures/px-61-46.png)

底色 → 凸起 → 按下 · Base → Raised → Pressed

**初阶 · Beginner**　用新拟物化设计一张城市步行路线卡。保留标题、距离和入口，指出底色、凸起和按下在哪里。

Design a city walk card in Neumorphism. Keep the title, distance and entry action. Point out Base, Raised and Pressed.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注新拟物化的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Neumorphism.

**高阶 · Advanced**　用同一组[三张卡]做新拟物化版和朴素对照版。关掉阴影，标出无法区分的选中与未选中状态。设计找词任务，重点检查“阴影消失时仍需边框或状态文字”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Neumorphism with a plain control using the same [three cards]. Remove shadows and flag ambiguous selection states. Test a lookup task with this criterion in mind — Provide borders or labels when shadows disappear. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　阴影消失时仍需边框或状态文字。

Provide borders or labels when shadows disappear.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-47"></a>

### 拟物化 · Skeuomorphism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.47`

借真实物件的外观暗示用途。<br>
Use a physical object to suggest function.

![拟物化 · Skeuomorphism](figures/px-61-47.png)

纸张 → 标签 → 翻页 · Paper → Tab → Turn

**初阶 · Beginner**　用拟物化设计一张城市步行路线卡。保留标题、距离和入口，指出纸张、标签和翻页在哪里。

Design a city walk card in Skeuomorphism. Keep the title, distance and entry action. Point out Paper, Tab and Turn.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注拟物化的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Skeuomorphism.

**高阶 · Advanced**　用同一组[三张卡]做拟物化版和朴素对照版。检查纸页卷角是否真能翻页。设计找词任务，重点检查“外观暗示的操作应该真实可用”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Skeuomorphism with a plain control using the same [three cards]. Test whether the folded corner actually turns a page. Test a lookup task with this criterion in mind — Deliver the behaviour suggested by appearance. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　外观暗示的操作应该真实可用。

Deliver the behaviour suggested by appearance.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-48"></a>

### 扁平化设计 · Flat design

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.48`

以色块、图标与排版替代立体装饰。<br>
Use blocks, icons and type with minimal depth.

![扁平化设计 · Flat design](figures/px-61-48.png)

色块 → 图标 → 标签 · Block → Icon → Label

**初阶 · Beginner**　用扁平化设计设计一张城市步行路线卡。保留标题、距离和入口，指出色块、图标和标签在哪里。

Design a city walk card in Flat design. Keep the title, distance and entry action. Point out Block, Icon and Label.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注扁平化设计的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Flat design.

**高阶 · Advanced**　用同一组[三张卡]做扁平化设计版和朴素对照版。撤掉图标旁的文字，让人猜功能后恢复文字对照。设计找词任务，重点检查“图标含义不清时配短标签”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Flat design with a plain control using the same [three cards]. Hide labels, collect guesses about icons, then restore them. Test a lookup task with this criterion in mind — Short labels disambiguate icons. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　图标含义不清时配短标签。

Short labels disambiguate icons.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-49"></a>

### 便当盒布局 · Bento grid

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.49`

将不同尺寸的模块排入共享网格。<br>
Fit unequal modules into a common grid.

![便当盒布局 · Bento grid](figures/px-61-49.png)

大卡 → 小卡 → 重排 · Hero → Tile → Reflow

**初阶 · Beginner**　用便当盒布局设计一张城市步行路线卡。保留标题、距离和入口，指出大卡、小卡和重排在哪里。

Design a city walk card in Bento grid. Keep the title, distance and entry action. Point out Hero, Tile and Reflow.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注便当盒布局的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Bento grid.

**高阶 · Advanced**　用同一组[三张卡]做便当盒布局版和朴素对照版。把六块内容排成单列，给出阅读和键盘次序。设计找词任务，重点检查“手机端要另定阅读次序”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Bento grid with a plain control using the same [three cards]. Reflow six tiles into one column and give reading and focus order. Test a lookup task with this criterion in mind — Specify reading order on narrow displays. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　手机端要另定阅读次序。

Specify reading order on narrow displays.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-50"></a>

### 编辑设计风格 · Editorial design

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.50`

用报刊式标题、图注与分栏组织长文。<br>
Arrange headlines, captions and columns like a publication.

![编辑设计风格 · Editorial design](figures/px-61-50.png)

刊头 → 题图 → 分栏 · Masthead → Image → Columns

**初阶 · Beginner**　用编辑设计风格设计一张城市步行路线卡。保留标题、距离和入口，指出刊头、题图和分栏在哪里。

Design a city walk card in Editorial design. Keep the title, distance and entry action. Point out Masthead, Image and Columns.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注编辑设计风格的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Editorial design.

**高阶 · Advanced**　用同一组[三张卡]做编辑设计风格版和朴素对照版。让一条长图注跨栏，检查它是否仍紧邻所属图片。设计找词任务，重点检查“要让跨栏后的阅读顺序明确”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Editorial design with a plain control using the same [three cards]. Wrap a long caption and check it stays with its image. Test a lookup task with this criterion in mind — Make the column reading order explicit. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　要让跨栏后的阅读顺序明确。

Make the column reading order explicit.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-51"></a>

### 未来主义 · Futurism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.51`

用锐角、空间感和高亮表现前卫体验。<br>
Use angles, depth and accents for a forward-looking feel.

![未来主义 · Futurism](figures/px-61-51.png)

暗底 → 斜线 → 高光 · Dark → Slant → Glow

**初阶 · Beginner**　用未来主义设计一张城市步行路线卡。保留标题、距离和入口，指出暗底、斜线和高光在哪里。

Design a city walk card in Futurism. Keep the title, distance and entry action. Point out Dark, Slant and Glow.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注未来主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Futurism.

**高阶 · Advanced**　用同一组[三张卡]做未来主义版和朴素对照版。将发光标题缩到手机宽度，标出细笔画消失处。设计找词任务，重点检查“细小文字需要远离辉光干扰”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Futurism with a plain control using the same [three cards]. Reduce a glowing title to phone width and identify lost strokes. Test a lookup task with this criterion in mind — Keep body text away from bright glow. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　细小文字需要远离辉光干扰。

Keep body text away from bright glow.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-52"></a>

### 复古未来主义 · Retrofuturism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.52`

借用昔日对未来的想象。<br>
Use past visions of future technology.

![复古未来主义 · Retrofuturism](figures/px-61-52.png)

落日 → 透视网 → 数字字形 · Sun → Grid → Digits

**初阶 · Beginner**　用复古未来主义设计一张城市步行路线卡。保留标题、距离和入口，指出落日、透视网和数字字形在哪里。

Design a city walk card in Retrofuturism. Keep the title, distance and entry action. Point out Sun, Grid and Digits.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注复古未来主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Retrofuturism.

**高阶 · Advanced**　用同一组[三张卡]做复古未来主义版和朴素对照版。对比数字字形用于年份和整段正文的可读性。设计找词任务，重点检查“装饰字适用于短标题而长文需另测”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Retrofuturism with a plain control using the same [three cards]. Compare the display face for a year and a paragraph. Test a lookup task with this criterion in mind — Reserve display type for titles and test long text separately. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　装饰字适用于短标题而长文需另测。

Reserve display type for titles and test long text separately.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-53"></a>

### 有机设计 · Organic design

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.53`

用曲线和非规则形状组织页面。<br>
Compose with curves and irregular forms.

![有机设计 · Organic design](figures/px-61-53.png)

轮廓 → 图文 → 按钮 · Contour → Text → Action

**初阶 · Beginner**　用有机设计设计一张城市步行路线卡。保留标题、距离和入口，指出轮廓、图文和按钮在哪里。

Design a city walk card in Organic design. Keep the title, distance and entry action. Point out Contour, Text and Action.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注有机设计的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Organic design.

**高阶 · Advanced**　用同一组[三张卡]做有机设计版和朴素对照版。改变图片长宽比，检查曲线裁切是否遮住主体。设计找词任务，重点检查“曲线裁切要避开主体和文字”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Organic design with a plain control using the same [three cards]. Change image proportions and inspect the contour crop. Test a lookup task with this criterion in mind — Curved crops must protect subject and text. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　曲线裁切要避开主体和文字。

Curved crops must protect subject and text.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-54"></a>

### 极繁主义 · Maximalism

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.54`

用丰富图案和层叠信息构成画面。<br>
Layer multiple patterns and dense visual elements.

![极繁主义 · Maximalism](figures/px-61-54.png)

纹样 → 叠放 → 焦点 · Motif → Layer → Focus

**初阶 · Beginner**　用极繁主义设计一张城市步行路线卡。保留标题、距离和入口，指出纹样、叠放和焦点在哪里。

Design a city walk card in Maximalism. Keep the title, distance and entry action. Point out Motif, Layer and Focus.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注极繁主义的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Maximalism.

**高阶 · Advanced**　用同一组[三张卡]做极繁主义版和朴素对照版。移除一层花纹，记录第一眼能否更快找到入口。设计找词任务，重点检查“保留主入口可避免装饰淹没任务”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Maximalism with a plain control using the same [three cards]. Remove one pattern layer and time first discovery of the action. Test a lookup task with this criterion in mind — One clear entry protects the primary task. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　保留主入口可避免装饰淹没任务。

One clear entry protects the primary task.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-55"></a>

### 沉浸式网页 · Immersive web design

[61.06　网站视觉风格 · Web visual styles](project-61.md#s06)　·　`T61.55`

让场景随浏览进程揭示信息。<br>
Reveal a scene progressively through interaction.

![沉浸式网页 · Immersive web design](figures/px-61-55.png)

进入 → 探索 → 跳过 · Enter → Explore → Skip

**初阶 · Beginner**　用沉浸式网页设计一张城市步行路线卡。保留标题、距离和入口，指出进入、探索和跳过在哪里。

Design a city walk card in Immersive web design. Keep the title, distance and entry action. Point out Enter, Explore and Skip.

**中阶 · Intermediate**　把[路线卡文案]换成中英提示词目录。分别给出手机与桌面草图，标注沉浸式网页的三个特征和搜索框位置。

Turn [route card copy] into a bilingual prompt directory. Sketch phone and desktop layouts. Mark the search field and three features of Immersive web design.

**高阶 · Advanced**　用同一组[三张卡]做沉浸式网页版和朴素对照版。为减少动态效果的访问者保留相同任务的直达入口。设计找词任务，重点检查“需要可跳过的路径和减动替代”。列首个误点、到达路径和需要放弃这种风格的条件。

Compare Immersive web design with a plain control using the same [three cards]. Provide direct access to the same task for reduced-motion users. Test a lookup task with this criterion in mind — Provide a skip path and reduced-motion alternative. Log first errors, paths and a condition for rejecting this style.

**专业判断 · Professional reasoning**　需要可跳过的路径和减动替代。

Provide a skip path and reduced-motion alternative.

[↑ 61.06](#61-06) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-07"></a>

## 61.07　页面布局与栅格 · Layout and grids

**本节交付 · Deliverable**　宽窄屏栅格图 · grid at two widths

[流式网格 · Fluid grid](#t61-20) · [视觉层级 · Visual hierarchy](#x37-1b) · [线框图 · Wireframe](#x37-3b) · [网格系统 · Grid system](#o2-5) · [视觉动线 · Visual flow](#o2-7) · [留白 · White space](#o2-24) · [基线网格 · Baseline grid](#o2-28) · [行长 · Line length](#o2-38) · [分栏 · Columns](#o2-44) · [栏间距 · Gutter](#o2-45) · [版心 · Type area](#o2-46) · [模块网格 · Modular grid](#o2-47) · [跨栏 · Column span](#o2-48) · [邻近原则 · Proximity](#o2-49)

<a id="t61-20"></a>

### 流式网格 · Fluid grid

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`T61.20`

列宽跟随可用空间变化。<br>
Let columns scale with available space.

![流式网格 · Fluid grid](figures/px-61-20.png)

可用宽度 → 三等分 → 每列 · 900 px → 3 shares → 300 px

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“可用宽度 → 三等分 → 每列”演示流式网格，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show fluid grid with “900 px → 3 shares → 300 px”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对页面布局与栅格，把“可用宽度 → 三等分 → 每列”换成[我的材料]里的例子。保留流式网格的关键关系，做出宽窄屏栅格图并标一处可能失败的地方。

For layout and grids, adapt “900 px → 3 shares → 300 px” to [my material]. Show how fluid grid works in the new case. Produce this evidence — grid at two widths. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的宽窄屏栅格图]中的流式网格。已知“先扣掉间隙再分配列宽能避免溢出”。用 960 像素容器和两个 24 像素间距计算三等列，检查残余宽度。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review fluid grid in [my grid at two widths]. Use this criterion — Subtract gaps before allocating shares. Compute three equal tracks in 960 pixels with two 24-pixel gaps and verify the remainder. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先扣掉间隙再分配列宽能避免溢出。

Subtract gaps before allocating shares.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-1b"></a>

### 视觉层级 · Visual hierarchy

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`x37-1b`

用大小颜色引导视线顺序。<br>
Ordering attention through size, color, and placement.

![视觉层级 · Visual hierarchy](figures/x37-1b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以页面布局与栅格为例，用两句话对比“视觉层级 / 信息架构”。哪一处体现视觉层级？

Publish a bilingual prompt catalogue. Contrast “Visual hierarchy / Information architecture” in layout and grids in two sentences. Point to visual hierarchy.

**中阶 · Intermediate**　为页面布局与栅格做一份宽窄屏栅格图。把[我的材料]按“视觉层级 / 信息架构”分列，标出需要同时考虑两者的地方。

Produce this evidence for layout and grids — grid at two widths. Sort [my material] under “Visual hierarchy / Information architecture”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的宽窄屏栅格图]。如果把“视觉层级 / 信息架构”混用，哪项判断会变？用一个边界例、一项可观察证据解释视觉层级的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths]. Which decision changes if “Visual hierarchy / Information architecture” are confused? Give a borderline case, an observable test for visual hierarchy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　视觉层级 / 信息架构。页面在哪里与进入页面后先看到什么是两个问题。

Visual hierarchy / Information architecture. Where a page lives differs from what draws attention on it.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-3b"></a>

### 线框图 · Wireframe

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`x37-3b`

低保真布局结构草图。<br>
Low-fidelity layout structure sketch.

![线框图 · Wireframe](figures/x37-3b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以页面布局与栅格为例，用两句话对比“线框图 / 关键任务流”。哪一处体现线框图？

Publish a bilingual prompt catalogue. Contrast “Wireframe / Critical task flow” in layout and grids in two sentences. Point to wireframe.

**中阶 · Intermediate**　为页面布局与栅格做一份宽窄屏栅格图。把[我的材料]按“线框图 / 关键任务流”分列，标出需要同时考虑两者的地方。

Produce this evidence for layout and grids — grid at two widths. Sort [my material] under “Wireframe / Critical task flow”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的宽窄屏栅格图]。如果把“线框图 / 关键任务流”混用，哪项判断会变？用一个边界例、一项可观察证据解释线框图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths]. Which decision changes if “Wireframe / Critical task flow” are confused? Give a borderline case, an observable test for wireframe and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　线框图 / 关键任务流。流程描述转移条件，单屏框架描述控件安排。

Wireframe / Critical task flow. Flow describes transitions while a wireframe places controls.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-5"></a>

### 网格系统 · Grid system

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.5`

用统一的列和基准线安排图文。<br>
Shared columns and guides align elements.

![网格系统 · Grid system](../01-画图与设计/02-活动海报/figures/02-05.png)

图例练习 · Illustration exercise<br>
露天电影夜。河岸草坪，周五19点入场，19点半开映，自带坐垫，雨天安排待定。 把地点、时间、携带物排成三行。给标签统一起点，测试长地名换行后归属。<br>
Outdoor cinema. River Lawn, Friday entry at 7 pm, film at 7.30. Bring a cushion. Rain plan pending. Arrange place, times and essentials in rows. Align labels and test wrapping a longer venue.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明网格系统。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show grid system in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用统一的列和基准线安排图文”用在[我的宽窄屏栅格图]里。给出运用网格系统之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Shared columns and guides align elements. Show before and after versions for grid system. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“用统一的列和基准线安排图文”判断网格系统是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for grid system. Apply this definition — Shared columns and guides align elements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 固定左边界让眼睛快速回到下一项。屏幕放大看不出现场阅读距离的影响。

In the illustrated case — A stable left edge speeds scanning. Zoomed artwork conceals real viewing distance.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-7"></a>

### 视觉动线 · Visual flow

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.7`

视线依次经过标题、主体和行动信息的路径。<br>
The eye's path through headline, subject and action.

![视觉动线 · Visual flow](../01-画图与设计/02-活动海报/figures/02-07.png)

图例练习 · Illustration exercise<br>
露天电影夜。河岸草坪，周五19点入场，19点半开映，自带坐垫，雨天安排待定。 安排观众先后看见的三件事。让光束指向片名区，再以对齐关系引到入场信息。<br>
Outdoor cinema. River Lawn, Friday entry at 7 pm, film at 7.30. Bring a cushion. Rain plan pending. Plan three visual stops. Aim the beam at the title area, then align the entry details below.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明视觉动线。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show visual flow in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“视线依次经过标题、主体和行动信息的路径”用在[我的宽窄屏栅格图]里。给出运用视觉动线之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — The eye's path through headline, subject and action. Show before and after versions for visual flow. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“视线依次经过标题、主体和行动信息的路径”判断视觉动线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for visual flow. Apply this definition — The eye's path through headline, subject and action. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 箭头式图形能把视线带离正文。屏幕放大看不出现场阅读距离的影响。

In the illustrated case — Directional shapes can lead readers away. Zoomed artwork conceals real viewing distance.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-24"></a>

### 留白 · White space

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.24`

元素之间有意空出的区域。<br>
Deliberate open areas between elements.

![留白 · White space](../01-画图与设计/02-活动海报/figures/02-24.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 给入场信息留空。挪走装饰星点，让入口与时间独立成块。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Clear space around entry details. Move stars away to isolate entrance and times.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明留白。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show white space in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“元素之间有意空出的区域”用在[我的宽窄屏栅格图]里。给出运用留白之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Deliberate open areas between elements. Show before and after versions for white space. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“元素之间有意空出的区域”判断留白是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for white space. Apply this definition — Deliberate open areas between elements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空隙能切开相邻信息又不增加线条。

In the illustrated case — Gaps separate information without adding rules.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-28"></a>

### 基线网格 · Baseline grid

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.28`

让多行文字落在一组等距水平线上的排版参考。<br>
Regular horizontal guides for aligning lines of type.

![基线网格 · Baseline grid](../01-画图与设计/02-活动海报/figures/02-28.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 对齐时间和说明。让数字与同排汉字共用基准，标题可跨行。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Align times with labels. Align each number with its label and let the title span rows.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明基线网格。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show baseline grid in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让多行文字落在一组等距水平线上的排版参考”用在[我的宽窄屏栅格图]里。给出运用基线网格之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Regular horizontal guides for aligning lines of type. Show before and after versions for baseline grid. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“让多行文字落在一组等距水平线上的排版参考”判断基线网格是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for baseline grid. Apply this definition — Regular horizontal guides for aligning lines of type. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨栏错行容易把开映看成入场。

In the illustrated case — Misalignment can associate a time with the wrong label.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-38"></a>

### 行长 · Line length

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.38`

每行文字的长度。<br>
Length of a text line.

![行长 · Line length](../01-画图与设计/02-活动海报/figures/02-38.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「行长」，将交通说明限成短行。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Line length”. Wrap directions into short lines. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明行长。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show line length in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“每行文字的长度”用在[我的宽窄屏栅格图]里。给出运用行长之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Length of a text line. Show before and after versions for line length. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“每行文字的长度”判断行长是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for line length. Apply this definition — Length of a text line. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 过长易串行。

In the illustrated case — Long lines complicate return sweeps.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-44"></a>

### 分栏 · Columns

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.44`

竖向内容区。<br>
Vertical content divisions.

![分栏 · Columns](../01-画图与设计/02-活动海报/figures/02-44.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「分栏」， 分开地图与规则。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Columns”. Separate map and rules. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明分栏。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show columns in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“竖向内容区”用在[我的宽窄屏栅格图]里。给出运用分栏之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Vertical content divisions. Show before and after versions for columns. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“竖向内容区”判断分栏是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for columns. Apply this definition — Vertical content divisions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种查找任务互不打断。

In the illustrated case — Separate lookup tasks stay independent.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-45"></a>

### 栏间距 · Gutter

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.45`

相邻栏的空隙。<br>
Gap between columns.

![栏间距 · Gutter](../01-画图与设计/02-活动海报/figures/02-45.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「栏间距」， 避免两栏读成一行。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Gutter”. Keep adjacent rows distinct. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明栏间距。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show gutter in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“相邻栏的空隙”用在[我的宽窄屏栅格图]里。给出运用栏间距之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Gap between columns. Show before and after versions for gutter. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“相邻栏的空隙”判断栏间距是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for gutter. Apply this definition — Gap between columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 横向误读会串信息。

In the illustrated case — Cross-reading mixes messages.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-46"></a>

### 版心 · Type area

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.46`

页内主要内容范围。<br>
Main area occupied by content.

![版心 · Type area](../01-画图与设计/02-活动海报/figures/02-46.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「版心」， 画出信息外框。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Type area”. Outline content bounds. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明版心。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show type area in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“页内主要内容范围”用在[我的宽窄屏栅格图]里。给出运用版心之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Main area occupied by content. Show before and after versions for type area. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“页内主要内容范围”判断版心是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for type area. Apply this definition — Main area occupied by content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免元素散到边缘。

In the illustrated case — Bounds prevent edge drift.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-47"></a>

### 模块网格 · Modular grid

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.47`

横竖划分的单元。<br>
Cells formed by rows and columns.

![模块网格 · Modular grid](../01-画图与设计/02-活动海报/figures/02-47.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「模块网格」， 用四格安放三类信息。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Modular grid”. Fit three items in four cells. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明模块网格。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show modular grid in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“横竖划分的单元”用在[我的宽窄屏栅格图]里。给出运用模块网格之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Cells formed by rows and columns. Show before and after versions for modular grid. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“横竖划分的单元”判断模块网格是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for modular grid. Apply this definition — Cells formed by rows and columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨格凸显主次。

In the illustrated case — Spanning cells signals importance.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-48"></a>

### 跨栏 · Column span

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.48`

元素横跨多栏。<br>
An object covering several columns.

![跨栏 · Column span](../01-画图与设计/02-活动海报/figures/02-48.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「跨栏」， 让地图占两栏。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Column span”. Span the map across two columns. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明跨栏。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show column span in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“元素横跨多栏”用在[我的宽窄屏栅格图]里。给出运用跨栏之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — An object covering several columns. Show before and after versions for column span. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“元素横跨多栏”判断跨栏是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for column span. Apply this definition — An object covering several columns. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留路线细节。

In the illustrated case — Extra width preserves turns.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-49"></a>

### 邻近原则 · Proximity

[61.07　页面布局与栅格 · Layout and grids](project-61.md#s07)　·　`o2.49`

靠近的内容被看作一组。<br>
Nearby objects read together.

![邻近原则 · Proximity](../01-画图与设计/02-活动海报/figures/02-49.png)

图例练习 · Illustration exercise<br>
给旧书市集做竖海报和横幅，含地图、时间和换书规则。围绕「邻近原则」， 让日期贴近时刻。展示关键一步和预期结果。<br>
Plan portrait and banner versions of a book fair with map, time and exchange rules. Focus on “Proximity”. Pair date with time. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“页面布局与栅格”这一步，用一个小例子说明邻近原则。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show proximity in a small example for layout and grids. Name a clue I can find in the result.

**中阶 · Intermediate**　把“靠近的内容被看作一组”用在[我的宽窄屏栅格图]里。给出运用邻近原则之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my grid at two widths] — Nearby objects read together. Show before and after versions for proximity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的宽窄屏栅格图]。按“靠近的内容被看作一组”判断邻近原则是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my grid at two widths] for proximity. Apply this definition — Nearby objects read together. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 缩短关联搜索。

In the illustrated case — Proximity reduces lookup effort.

[↑ 61.07](#61-07) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-08"></a>

## 61.08　网站配色 · Colour system

**本节交付 · Deliverable**　语义色与对比表 · colour roles and contrast

[互补色 · Complementary colors](#o32-1) · [类似色 · Analogous colors](#o32-2) · [分裂互补 · Split complement](#o32-3) · [冷暖对比 · Warm–cool contrast](#o32-4) · [强调色 · Accent color](#o32-5) · [低明度配色 · Dark color palette](#o32-6) · [自然色系 · Earth tones](#o32-7) · [霓虹配色 · Neon palette](#o32-8) · [无彩色 · Achromatic palette](#o32-9) · [近中性色 · Near neutrals](#o32-11) · [饱和度对比 · Saturation contrast](#o32-12) · [色相 · Hue](#o32-15) · [明度 · Value](#o32-16) · [饱和度 · Saturation](#o32-17) · [单色配色 · Monochromatic scheme](#o32-18) · [三等分配色 · Triadic scheme](#o32-19) · [双互补色 · Tetradic scheme](#o32-20) · [色彩面积比 · Color proportion](#o32-22) · [同时对比 · Simultaneous contrast](#o32-23) · [色域 · Color gamut](#o32-24) · [对比度阈值 · Contrast threshold](#37-11) · [对比度 · Contrast ratio](#56-07)

<a id="o32-1"></a>

### 互补色 · Complementary colors

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.1`

所用色环上彼此相对的两种色相。<br>
Hues opposite each other on the chosen color wheel.

![互补色 · Complementary colors](../01-画图与设计/01-AI绘画/atlas/figures/11-01.png)

图例练习 · Illustration exercise<br>
互补色。橱窗里的连衣裙和手袋。蓝裙配橙袋。<br>
Complementary. A dress and bag in a boutique window. Pair blue dress with orange bag.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明互补色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show complementary colors in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“所用色环上彼此相对的两种色相”用在[我的语义色与对比表]里。给出运用互补色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Hues opposite each other on the chosen color wheel. Show before and after versions for complementary colors. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“所用色环上彼此相对的两种色相”判断互补色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for complementary colors. Apply this definition — Hues opposite each other on the chosen color wheel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对色互相加强。亮橙面积很小也能与整件蓝裙抗衡，适合强调配件。

In the illustrated case — Opposites amplify each other. A small vivid orange can balance a full blue garment to sell an accessory.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-2"></a>

### 类似色 · Analogous colors

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.2`

选取色环上彼此相邻的色相。<br>
Hues selected from neighboring positions on a color wheel.

![类似色 · Analogous colors](../01-画图与设计/01-AI绘画/atlas/figures/11-02.png)

图例练习 · Illustration exercise<br>
类似色。橱窗里的连衣裙和手袋。黄绿、绿和蓝绿相邻。<br>
Analogous. A dress and bag in a boutique window. Pair lime, green and teal.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明类似色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show analogous colors in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“选取色环上彼此相邻的色相”用在[我的语义色与对比表]里。给出运用类似色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Hues selected from neighboring positions on a color wheel. Show before and after versions for analogous colors. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“选取色环上彼此相邻的色相”判断类似色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for analogous colors. Apply this definition — Hues selected from neighboring positions on a color wheel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 近色统一，明度分层。黄绿比蓝绿亮时仍有明确层次，适合同色系搭配展示。

In the illustrated case — Related hues cohere. A lighter lime separates clearly from teal in a coordinated look.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-3"></a>

### 分裂互补 · Split complement

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.3`

用主色及其补色两侧的邻近色配色。<br>
Combine a hue with neighbors of its complement.

![分裂互补 · Split complement](../01-画图与设计/01-AI绘画/atlas/figures/11-03.png)

图例练习 · Illustration exercise<br>
分裂互补色。橱窗里的连衣裙和手袋。蓝色配黄橙和红橙。<br>
Split complementary. A dress and bag in a boutique window. Use blue with yellow-orange and red-orange.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明分裂互补。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show split complement in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用主色及其补色两侧的邻近色配色”用在[我的语义色与对比表]里。给出运用分裂互补之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Combine a hue with neighbors of its complement. Show before and after versions for split complement. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用主色及其补色两侧的邻近色配色”判断分裂互补是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for split complement. Apply this definition — Combine a hue with neighbors of its complement. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 邻近暖色分担对比。让包扣和肩带同属暖色但稍有区别，能区分材质和功能。

In the illustrated case — Two warm neighbors share contrast. Related warm accents distinguish the clasp from its strap.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-4"></a>

### 冷暖对比 · Warm–cool contrast

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.4`

用相对偏冷与偏暖的色域分开区域。<br>
Separate regions through relative warmth and coolness.

![冷暖对比 · Warm–cool contrast](../01-画图与设计/01-AI绘画/atlas/figures/11-04.png)

图例练习 · Illustration exercise<br>
冷暖对比。橱窗里的连衣裙和手袋。暖裙靠冷墙。<br>
Warm and cool. A dress and bag in a boutique window. Warm dress against a cool wall.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明冷暖对比。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show warm–cool contrast in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用相对偏冷与偏暖的色域分开区域”用在[我的语义色与对比表]里。给出运用冷暖对比之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Separate regions through relative warmth and coolness. Show before and after versions for warm–cool contrast. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用相对偏冷与偏暖的色域分开区域”判断冷暖对比是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for warm–cool contrast. Apply this definition — Separate regions through relative warmth and coolness. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 色温分离前后。蓝灰墙在裙子阴面留一点反色，才像两件物体真的处在同一空间。

In the illustrated case — Temperature separates planes. A trace of wall color in fabric shade locates both in one space.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-5"></a>

### 强调色 · Accent color

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.5`

用少量区别于基调的颜色抓住视线。<br>
A small contrasting color attracts attention.

![强调色 · Accent color](../01-画图与设计/01-AI绘画/atlas/figures/11-05.png)

图例练习 · Illustration exercise<br>
蓝灰与琥珀黄。橱窗里的连衣裙和手袋。蓝灰裙，蜜色手袋。<br>
Slate and amber. A dress and bag in a boutique window. Slate dress with honey bag.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明强调色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show accent color in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用少量区别于基调的颜色抓住视线”用在[我的语义色与对比表]里。给出运用强调色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — A small contrasting color attracts attention. Show before and after versions for accent color. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用少量区别于基调的颜色抓住视线”判断强调色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for accent color. Apply this definition — A small contrasting color attracts attention. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 冷底显暖点。把金属扣作为最亮的点，观众能先看见开合方式。

In the illustrated case — Cool ground lifts amber. The brightest clasp shows how the bag opens.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-6"></a>

### 低明度配色 · Dark color palette

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.6`

用较深的颜色构成主调，靠色相差异区分区域。<br>
Deep colors dominate with hue differences separating areas.

![低明度配色 · Dark color palette](../01-画图与设计/01-AI绘画/atlas/figures/11-06.png)

图例练习 · Illustration exercise<br>
墨绿与酒红。橱窗里的连衣裙和手袋。绿绒裙配酒红包。<br>
Forest and wine. A dress and bag in a boutique window. Green velvet and wine leather.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明低明度配色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show dark color palette in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用较深的颜色构成主调，靠色相差异区分区域”用在[我的语义色与对比表]里。给出运用低明度配色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Deep colors dominate with hue differences separating areas. Show before and after versions for dark color palette. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用较深的颜色构成主调，靠色相差异区分区域”判断低明度配色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for dark color palette. Apply this definition — Deep colors dominate with hue differences separating areas. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 深色靠反光分开。绒面暗而散，皮面有连续边光，即使转灰度也认得材质。

In the illustrated case — Highlights separate dark hues. Diffuse velvet and a continuous leather rim remain distinct in grayscale.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-7"></a>

### 自然色系 · Earth tones

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.7`

用接近土壤、树皮和植被的颜色建立联系。<br>
Connect colors drawn from soil, bark and foliage.

![自然色系 · Earth tones](../01-画图与设计/01-AI绘画/atlas/figures/11-07.png)

图例练习 · Illustration exercise<br>
奶油白与浅棕。橱窗里的连衣裙和手袋。米白裙和浅棕皮袋。<br>
Cream and tan. A dress and bag in a boutique window. Ivory dress and tan leather.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明自然色系。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show earth tones in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用接近土壤、树皮和植被的颜色建立联系”用在[我的语义色与对比表]里。给出运用自然色系之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Connect colors drawn from soil, bark and foliage. Show before and after versions for earth tones. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用接近土壤、树皮和植被的颜色建立联系”判断自然色系是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for earth tones. Apply this definition — Connect colors drawn from soil, bark and foliage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 近色靠质感区分。同色缝线能在很少的颜色里重复品牌细节。

In the illustrated case — Texture separates close hues. Repeated stitch color links brand details in a narrow palette.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-8"></a>

### 霓虹配色 · Neon palette

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.8`

让高彩度亮色在较暗底色上呈发光感。<br>
Vivid highlights appear luminous against a dark base.

![霓虹配色 · Neon palette](../01-画图与设计/01-AI绘画/atlas/figures/11-08.png)

图例练习 · Illustration exercise<br>
靛蓝与霓虹粉。橱窗里的连衣裙和手袋。靛蓝底上点粉。<br>
Indigo and neon pink. A dress and bag in a boutique window. Accent indigo with hot pink.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明霓虹配色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show neon palette in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让高彩度亮色在较暗底色上呈发光感”用在[我的语义色与对比表]里。给出运用霓虹配色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Vivid highlights appear luminous against a dark base. Show before and after versions for neon palette. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“让高彩度亮色在较暗底色上呈发光感”判断霓虹配色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for neon palette. Apply this definition — Vivid highlights appear luminous against a dark base. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 窄亮边引眼。高纯粉边在深蓝上很显眼，可用来标示开口而不必画箭头。

In the illustrated case — A narrow edge directs attention. A vivid pink edge identifies the opening without arrows.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-9"></a>

### 无彩色 · Achromatic palette

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.9`

用黑、白和中性灰组织明暗。<br>
Use only black, white and neutral grays.

![无彩色 · Achromatic palette](../01-画图与设计/01-AI绘画/atlas/figures/11-09.png)

图例练习 · Illustration exercise<br>
黑白灰。橱窗里的连衣裙和手袋。纯黑白灰展示版型。<br>
Grayscale. A dress and bag in a boutique window. Show cut in grayscale.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明无彩色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show achromatic palette in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用黑、白和中性灰组织明暗”用在[我的语义色与对比表]里。给出运用无彩色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Use only black, white and neutral grays. Show before and after versions for achromatic palette. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用黑、白和中性灰组织明暗”判断无彩色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for achromatic palette. Apply this definition — Use only black, white and neutral grays. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 去色突出剪裁。去掉色相后仍看得清腰线，版型才不会依赖某个流行色。

In the illustrated case — Removing hue reveals cut. A waistline that survives grayscale communicates cut beyond seasonal color.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-11"></a>

### 近中性色 · Near neutrals

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.11`

接近灰色但仍带微弱色相倾向。<br>
Subtle hue remains in otherwise gray colors.

![近中性色 · Near neutrals](../01-画图与设计/01-AI绘画/atlas/figures/11-11.png)

图例练习 · Illustration exercise<br>
接近灰色。橱窗里的连衣裙和手袋。仅留微弱色相。<br>
Near gray. A dress and bag in a boutique window. Retain a trace of hue.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明近中性色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show near neutrals in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“接近灰色但仍带微弱色相倾向”用在[我的语义色与对比表]里。给出运用近中性色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Subtle hue remains in otherwise gray colors. Show before and after versions for near neutrals. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“接近灰色但仍带微弱色相倾向”判断近中性色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for near neutrals. Apply this definition — Subtle hue remains in otherwise gray colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 微色强化克制。保留一点点冷暖偏移，观众仍能把棉布与皮革分开。

In the illustrated case — Subtle hue feels restrained. Tiny temperature shifts can still distinguish cotton from leather.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-12"></a>

### 饱和度对比 · Saturation contrast

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.12`

用鲜艳程度的差异引导注意。<br>
Differences in vividness direct attention.

![饱和度对比 · Saturation contrast](../01-画图与设计/01-AI绘画/atlas/figures/11-12.png)

图例练习 · Illustration exercise<br>
整体低饱和、主角鲜明。橱窗里的连衣裙和手袋。灰调橱窗突出红裙。<br>
Muted scene, vivid subject. A dress and bag in a boutique window. Isolate a red dress in muted surroundings.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明饱和度对比。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show saturation contrast in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用鲜艳程度的差异引导注意”用在[我的语义色与对比表]里。给出运用饱和度对比之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Differences in vividness direct attention. Show before and after versions for saturation contrast. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用鲜艳程度的差异引导注意”判断饱和度对比是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for saturation contrast. Apply this definition — Differences in vividness direct attention. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 纯度差建立主次。若背景也有同样鲜的红色，它会分走原本给裙子的注意力。

In the illustrated case — Chroma contrast gives priority. An equally vivid red in the background would compete with the dress.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-15"></a>

### 色相 · Hue

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.15`

颜色属于红、绿、蓝等哪一类。<br>
Color family such as red, green or blue.

![色相 · Hue](../01-画图与设计/01-AI绘画/atlas/figures/11-15.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「色相」。只改变塔身红蓝倾向。<br>
Design a color scheme for a lighthouse poster. Focus on Hue. Change only the tower hue from red to blue.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明色相。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show hue in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“颜色属于红、绿、蓝等哪一类”用在[我的语义色与对比表]里。给出运用色相之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Color family such as red, green or blue. Show before and after versions for hue. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“颜色属于红、绿、蓝等哪一类”判断色相是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for hue. Apply this definition — Color family such as red, green or blue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免把更亮误判为颜色更合适。

In the illustrated case — Brightness can masquerade as color preference.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-16"></a>

### 明度 · Value

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.16`

颜色看起来有多亮或多暗。<br>
How light or dark a color appears.

![明度 · Value](../01-画图与设计/01-AI绘画/atlas/figures/11-16.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「明度」。先交灰阶小稿。<br>
Design a color scheme for a lighthouse poster. Focus on Value. Start with a grayscale study.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明明度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show value in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“颜色看起来有多亮或多暗”用在[我的语义色与对比表]里。给出运用明度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — How light or dark a color appears. Show before and after versions for value. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“颜色看起来有多亮或多暗”判断明度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for value. Apply this definition — How light or dark a color appears. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 灰阶能暴露只靠色相的分区。

In the illustrated case — Grayscale exposes hue-only separation.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-17"></a>

### 饱和度 · Saturation

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.17`

颜色看起来鲜明还是灰淡。<br>
How vivid or muted a color appears.

![饱和度 · Saturation](../01-画图与设计/01-AI绘画/atlas/figures/11-17.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「饱和度」。让塔尖最鲜艳。<br>
Design a color scheme for a lighthouse poster. Focus on Saturation. Give the beacon the most vivid hue.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明饱和度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show saturation in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“颜色看起来鲜明还是灰淡”用在[我的语义色与对比表]里。给出运用饱和度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — How vivid or muted a color appears. Show before and after versions for saturation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“颜色看起来鲜明还是灰淡”判断饱和度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for saturation. Apply this definition — How vivid or muted a color appears. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 降低彩度无需把背景压黑。

In the illustrated case — Muted color need not mean dark color.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-18"></a>

### 单色配色 · Monochromatic scheme

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.18`

同一色相变化明度与饱和度。<br>
Vary value and saturation within a hue.

![单色配色 · Monochromatic scheme](../01-画图与设计/01-AI绘画/atlas/figures/11-18.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「单色配色」。只用蓝色系。<br>
Design a color scheme for a lighthouse poster. Focus on Monochromatic scheme. Use blue alone.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明单色配色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show monochromatic scheme in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同一色相变化明度与饱和度”用在[我的语义色与对比表]里。给出运用单色配色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Vary value and saturation within a hue. Show before and after versions for monochromatic scheme. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“同一色相变化明度与饱和度”判断单色配色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for monochromatic scheme. Apply this definition — Vary value and saturation within a hue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 少色时明度承担层级。

In the illustrated case — Value carries hierarchy in one hue.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-19"></a>

### 三等分配色 · Triadic scheme

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.19`

在色环上选取近似等间距的三色。<br>
Choose three evenly spaced hues on a color wheel.

![三等分配色 · Triadic scheme](../01-画图与设计/01-AI绘画/atlas/figures/11-19.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「三等分配色」。采用红黄蓝三色。<br>
Design a color scheme for a lighthouse poster. Focus on Triadic scheme. Use a red-yellow-blue triad.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明三等分配色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show triadic scheme in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在色环上选取近似等间距的三色”用在[我的语义色与对比表]里。给出运用三等分配色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Choose three evenly spaced hues on a color wheel. Show before and after versions for triadic scheme. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“在色环上选取近似等间距的三色”判断三等分配色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for triadic scheme. Apply this definition — Choose three evenly spaced hues on a color wheel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 三色等量容易争抢焦点。

In the illustrated case — Equal areas can compete.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-20"></a>

### 双互补色 · Tetradic scheme

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.20`

用两组互补色安排四种色相。<br>
Organize four hues in two complementary pairs.

![双互补色 · Tetradic scheme](../01-画图与设计/01-AI绘画/atlas/figures/11-20.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「双互补色」。用蓝橙、红绿两组。<br>
Design a color scheme for a lighthouse poster. Focus on Tetradic scheme. Pair blue and orange with red and green.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明双互补色。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show tetradic scheme in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用两组互补色安排四种色相”用在[我的语义色与对比表]里。给出运用双互补色之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Organize four hues in two complementary pairs. Show before and after versions for tetradic scheme. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“用两组互补色安排四种色相”判断双互补色是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for tetradic scheme. Apply this definition — Organize four hues in two complementary pairs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 第二组冲突过强会削弱灯塔。

In the illustrated case — A strong second pair competes with the beacon.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-22"></a>

### 色彩面积比 · Color proportion

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.22`

各颜色覆盖画面的相对份额。<br>
Relative area assigned to each color.

![色彩面积比 · Color proportion](../01-画图与设计/01-AI绘画/atlas/figures/11-22.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「色彩面积比」。比较大蓝小橙和大橙小蓝。<br>
Design a color scheme for a lighthouse poster. Focus on Color proportion. Compare blue-dominant and orange-dominant versions.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明色彩面积比。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show color proportion in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“各颜色覆盖画面的相对份额”用在[我的语义色与对比表]里。给出运用色彩面积比之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Relative area assigned to each color. Show before and after versions for color proportion. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“各颜色覆盖画面的相对份额”判断色彩面积比是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for color proportion. Apply this definition — Relative area assigned to each color. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一组颜色也会产生不同气氛。

In the illustrated case — Area changes mood with an unchanged palette.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-23"></a>

### 同时对比 · Simultaneous contrast

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.23`

同色会因邻色不同看起来有差异。<br>
Neighbor colors alter perceived color.

![同时对比 · Simultaneous contrast](../01-画图与设计/01-AI绘画/atlas/figures/11-23.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「同时对比」。两块相同灰色放在冷暖背景上。<br>
Design a color scheme for a lighthouse poster. Focus on Simultaneous contrast. Place identical grays on warm and cool grounds.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明同时对比。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show simultaneous contrast in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同色会因邻色不同看起来有差异”用在[我的语义色与对比表]里。给出运用同时对比之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Neighbor colors alter perceived color. Show before and after versions for simultaneous contrast. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“同色会因邻色不同看起来有差异”判断同时对比是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for simultaneous contrast. Apply this definition — Neighbor colors alter perceived color. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 连接处能证明色值未变。

In the illustrated case — The connection demonstrates identical values.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o32-24"></a>

### 色域 · Color gamut

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`o32.24`

某种介质或设备可表现的颜色范围。<br>
Colors reproducible by a medium or device.

![色域 · Color gamut](../01-画图与设计/01-AI绘画/atlas/figures/11-24.png)

图例练习 · Illustration exercise<br>
为海港灯塔海报设计配色。重点表现「色域」。给屏幕蓝做低彩度印刷备选。<br>
Design a color scheme for a lighthouse poster. Focus on Color gamut. Offer a muted print alternative for screen blue.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明色域。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show color gamut in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　把“某种介质或设备可表现的颜色范围”用在[我的语义色与对比表]里。给出运用色域之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my colour roles and contrast] — Colors reproducible by a medium or device. Show before and after versions for color gamut. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“某种介质或设备可表现的颜色范围”判断色域是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for color gamut. Apply this definition — Colors reproducible by a medium or device. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 屏幕预览不能保证印刷颜色。

In the illustrated case — A display cannot guarantee print reproduction.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-11"></a>

### 对比度阈值 · Contrast threshold

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`37.11`

文字与背景亮度差达到可辨识下限。<br>
Text and background brightness difference meets the legibility floor.

![对比度阈值 · Contrast threshold](figures/37-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明对比度阈值。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show contrast threshold in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出语义色与对比表，标出对比度阈值的依据。原练习是“用取色器核对正文对比度是否达标”。写出迁移到网站配色时必须改动的一个假设。

Use [my inputs] to produce this evidence — colour roles and contrast. Mark an example of contrast threshold. Compare with the reference exercise “Use a color picker to verify body text contrast passes”. Which assumption changes for colour system?

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“文字与背景亮度差达到可辨识下限”判断对比度阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for contrast threshold. Apply this definition — Text and background brightness difference meets the legibility floor. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　浅色灰字在白底上小字号难读。

Light gray text on white is hard to read at small sizes.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[61.08　网站配色 · Colour system](project-61.md#s08)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站配色”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show contrast ratio in a small example for colour system. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出语义色与对比表，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到网站配色时必须改动的一个假设。

Use [my inputs] to produce this evidence — colour roles and contrast. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for colour system?

**高阶 · Advanced**　请以前端负责人的视角审查[我的语义色与对比表]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my colour roles and contrast] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 61.08](#61-08) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-09"></a>

## 61.09　网页字体 · Web typography

**本节交付 · Deliverable**　中英混排字样 · bilingual type specimen

[双语排版 · Bilingual typography](#o2-18) · [字距 · Tracking](#o2-21) · [行距 · Leading](#o2-22) · [孤行 · Orphan line](#o2-32) · [字体家族 · Typeface family](#o2-33) · [字重 · Font weight](#o2-34) · [字宽 · Type width](#o2-35) · [字号 · Type size](#o2-36) · [小写字高 · x-height](#o2-37) · [段前距 · Space before](#o2-39) · [齐左 · Flush left](#o2-40) · [两端对齐 · Justification](#o2-41) · [悬挂标点 · Hanging punctuation](#o2-42) · [避头尾 · Line breaking rules](#o2-43)

<a id="o2-18"></a>

### 双语排版 · Bilingual typography

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.18`

让两种文字与同一目的地清楚对应。<br>
Keep both languages associated with the same destination.

![双语排版 · Bilingual typography](../01-画图与设计/02-活动海报/figures/02-18.png)

图例练习 · Illustration exercise<br>
市集双语路牌。入口向左去花摊，向右去陶器摊，只有一块横板。 排中英两行指示。比较按语言分行和按目的地分栏，防止箭头串行。<br>
Bilingual market sign. From entrance left to flowers, right to ceramics. One landscape board. Lay out two languages. Compare language rows with destination columns and prevent arrow drift.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明双语排版。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show bilingual typography in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让两种文字与同一目的地清楚对应”用在[我的中英混排字样]里。给出运用双语排版之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Keep both languages associated with the same destination. Show before and after versions for bilingual typography. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“让两种文字与同一目的地清楚对应”判断双语排版是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for bilingual typography. Apply this definition — Keep both languages associated with the same destination. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一地点的词应共享箭头。方向错误在现场会直接把人带错路。

In the illustrated case — Each place needs one unambiguous arrow. Wrong directions misroute real visitors.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-21"></a>

### 字距 · Tracking

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.21`

一段文字整体的字符间隔。<br>
Overall spacing across a run of type.

![字距 · Tracking](../01-画图与设计/02-活动海报/figures/02-21.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 调标题的整体字距。比较默认和略松两版，时间数字单列。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Space the headline. Compare normal and loose settings with times on a separate line.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明字距。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show tracking in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一段文字整体的字符间隔”用在[我的中英混排字样]里。给出运用字距之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Overall spacing across a run of type. Show before and after versions for tracking. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“一段文字整体的字符间隔”判断字距是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for tracking. Apply this definition — Overall spacing across a run of type. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 字太散会把一个活动名读成几个词。

In the illustrated case — Wide spacing can break the event name into fragments.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-22"></a>

### 行距 · Leading

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.22`

相邻文字行基线间的距离。<br>
Distance between successive text baselines.

![行距 · Leading](../01-画图与设计/02-活动海报/figures/02-22.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 排两行时间说明。让两行各自清楚，行间距小于与地址的间隔。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Set the schedule on two lines. Keep lines distinct but closer to each other than to the address.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明行距。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show leading in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“相邻文字行基线间的距离”用在[我的中英混排字样]里。给出运用行距之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Distance between successive text baselines. Show before and after versions for leading. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“相邻文字行基线间的距离”判断行距是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for leading. Apply this definition — Distance between successive text baselines. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 距离告诉人哪些内容是一组。

In the illustrated case — Spacing signals which items belong together.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-32"></a>

### 孤行 · Orphan line

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.32`

段落首行单独落在一栏或一页底部。<br>
The first line of a paragraph left at the foot of a column or page.

![孤行 · Orphan line](../01-画图与设计/02-活动海报/figures/02-32.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 找出栏底孤行。让自带坐垫的说明整段换栏，保持字号。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Find isolated first lines. Move the whole cushion note together without shrinking type.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明孤行。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show orphan line in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“段落首行单独落在一栏或一页底部”用在[我的中英混排字样]里。给出运用孤行之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — The first line of a paragraph left at the foot of a column or page. Show before and after versions for orphan line. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“段落首行单独落在一栏或一页底部”判断孤行是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for orphan line. Apply this definition — The first line of a paragraph left at the foot of a column or page. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 分开的句子容易让读者错过条件。

In the illustrated case — A split note makes the condition easier to miss.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-33"></a>

### 字体家族 · Typeface family

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.33`

一套风格相同的字形。<br>
Related type styles.

![字体家族 · Typeface family](../01-画图与设计/02-活动海报/figures/02-33.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「字体家族」，用同家族区分时间和活动名。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Typeface family”. Set time and title in related styles. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明字体家族。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show typeface family in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一套风格相同的字形”用在[我的中英混排字样]里。给出运用字体家族之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Related type styles. Show before and after versions for typeface family. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“一套风格相同的字形”判断字体家族是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for typeface family. Apply this definition — Related type styles. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一家族的字形有共同特征，靠字重分出主次，能避免时间看起来像另一场活动。

In the illustrated case — Related shapes keep the time attached to the same event while weight distinguishes its role.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-34"></a>

### 字重 · Font weight

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.34`

笔画粗细。<br>
Stroke thickness.

![字重 · Font weight](../01-画图与设计/02-活动海报/figures/02-34.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「字重」，粗标题配常规地址。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Font weight”. Pair bold title with regular address. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明字重。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show font weight in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“笔画粗细”用在[我的中英混排字样]里。给出运用字重之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Stroke thickness. Show before and after versions for font weight. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“笔画粗细”判断字重是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for font weight. Apply this definition — Stroke thickness. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 全粗会失去强调。

In the illustrated case — All-bold flattens emphasis.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-35"></a>

### 字宽 · Type width

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.35`

字形横向占位。<br>
Horizontal character span.

![字宽 · Type width](../01-画图与设计/02-活动海报/figures/02-35.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「字宽」，试窄体保留完整地名。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Type width”. Try condensed type for the location. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明字宽。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show type width in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字形横向占位”用在[我的中英混排字样]里。给出运用字宽之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Horizontal character span. Show before and after versions for type width. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“字形横向占位”判断字宽是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for type width. Apply this definition — Horizontal character span. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 强行压缩会扭曲笔画。

In the illustrated case — Forced scaling distorts strokes.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-36"></a>

### 字号 · Type size

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.36`

字身的标称大小。<br>
Nominal type body size.

![字号 · Type size](../01-画图与设计/02-活动海报/figures/02-36.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「字号」，标出标题与入口的字号比。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Type size”. Give title-to-gate size ratio. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明字号。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show type size in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字身的标称大小”用在[我的中英混排字样]里。给出运用字号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Nominal type body size. Show before and after versions for type size. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“字身的标称大小”判断字号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for type size. Apply this definition — Nominal type body size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同字号看起来未必等大。

In the illustrated case — Equal sizes can look unequal.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-37"></a>

### 小写字高 · x-height

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.37`

小写x的高度。<br>
Height of lowercase x.

![小写字高 · x-height](../01-画图与设计/02-活动海报/figures/02-37.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「小写字高」，比较两款小字的East Gate。 展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “x-height”. Compare small East Gate labels. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明小写字高。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show x-height in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“小写x的高度”用在[我的中英混排字样]里。给出运用小写字高之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Height of lowercase x. Show before and after versions for x-height. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“小写x的高度”判断小写字高是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for x-height. Apply this definition — Height of lowercase x. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 小写字高影响细字辨读。

In the illustrated case — Taller bodies aid small text.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-39"></a>

### 段前距 · Space before

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.39`

段首上方的间隔。<br>
Space above a paragraph.

![段前距 · Space before](../01-画图与设计/02-活动海报/figures/02-39.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「段前距」，在入场说明上方加间隔。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Space before”. Add space before entry notes. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明段前距。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show space before in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“段首上方的间隔”用在[我的中英混排字样]里。给出运用段前距之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Space above a paragraph. Show before and after versions for space before. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“段首上方的间隔”判断段前距是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for space before. Apply this definition — Space above a paragraph. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 标记话题转换。

In the illustrated case — Gaps signal topic changes.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-40"></a>

### 齐左 · Flush left

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.40`

文字共享左边线。<br>
A shared left edge.

![齐左 · Flush left](../01-画图与设计/02-活动海报/figures/02-40.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「齐左」，让日期地点齐左。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Flush left”. Align date and location left. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明齐左。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show flush left in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文字共享左边线”用在[我的中英混排字样]里。给出运用齐左之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — A shared left edge. Show before and after versions for flush left. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“文字共享左边线”判断齐左是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for flush left. Apply this definition — A shared left edge. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 扫读有固定起点。

In the illustrated case — Scanning gains a stable start.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-41"></a>

### 两端对齐 · Justification

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.41`

把文字排齐左右两端。<br>
Text aligned at both margins.

![两端对齐 · Justification](../01-画图与设计/02-活动海报/figures/02-41.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「两端对齐」，检查窄栏空隙。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Justification”. Inspect narrow-column gaps. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明两端对齐。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show justification in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把文字排齐左右两端”用在[我的中英混排字样]里。给出运用两端对齐之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Text aligned at both margins. Show before and after versions for justification. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“把文字排齐左右两端”判断两端对齐是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for justification. Apply this definition — Text aligned at both margins. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 拉宽空格会断词组。

In the illustrated case — Wide gaps break phrases.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-42"></a>

### 悬挂标点 · Hanging punctuation

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.42`

标点略伸出对齐边。<br>
Punctuation outside the margin.

![悬挂标点 · Hanging punctuation](../01-画图与设计/02-活动海报/figures/02-42.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「悬挂标点」，把标题引号外悬。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Hanging punctuation”. Hang the opening quote. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明悬挂标点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show hanging punctuation in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“标点略伸出对齐边”用在[我的中英混排字样]里。给出运用悬挂标点之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Punctuation outside the margin. Show before and after versions for hanging punctuation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“标点略伸出对齐边”判断悬挂标点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for hanging punctuation. Apply this definition — Punctuation outside the margin. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 正文轮廓才对齐。

In the illustrated case — Letter edges then align.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-43"></a>

### 避头尾 · Line breaking rules

[61.09　网页字体 · Web typography](project-61.md#s09)　·　`o2.43`

限制标点出现的行端。<br>
Restrictions on line-edge punctuation.

![避头尾 · Line breaking rules](../01-画图与设计/02-活动海报/figures/02-43.png)

图例练习 · Illustration exercise<br>
为周六旧书市集排海报，标题「交换一本书」，10点开市，东门入场。 围绕「避头尾」，避免右引号孤立行首。展示关键一步和预期结果。<br>
Set a Saturday book fair poster with “Swap a Book”, 10 am and East Gate. Focus on “Line breaking rules”. Keep closing quotes off line starts. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网页字体”这一步，用一个小例子说明避头尾。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show line breaking rules in a small example for web typography. Name a clue I can find in the result.

**中阶 · Intermediate**　把“限制标点出现的行端”用在[我的中英混排字样]里。给出运用避头尾之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my bilingual type specimen] — Restrictions on line-edge punctuation. Show before and after versions for line breaking rules. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的中英混排字样]。按“限制标点出现的行端”判断避头尾是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my bilingual type specimen] for line breaking rules. Apply this definition — Restrictions on line-edge punctuation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免读成新句。

In the illustrated case — Prevents false sentence starts.

[↑ 61.09](#61-09) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)
