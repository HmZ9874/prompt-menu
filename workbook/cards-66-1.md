# 66　SaaS 产品开发 · SaaS products　·　1/1

[66　SaaS 产品开发 · SaaS products](project-66.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p66)

**图解分册 · Illustrated volumes**　[66.01–66.18](cards-66-1.md)

交付多团队共享排期工具 · Deliver a multi-team scheduling service

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[66.01 客户与替代方案 · Customers and alternatives](#66-01) · [66.02 排期模型 · Scheduling model](#66-02) · [66.03 租户边界 · Tenant boundaries](#66-03) · [66.04 团队、角色与邀请 · Teams and invitations](#66-04) · [66.05 任务看板 · Task board](#66-05) · [66.06 字段约束与冲突 · Constraints and conflicts](#66-06) · [66.07 协作与通知 · Collaboration and alerts](#66-07) · [66.08 导入与接口 · Imports and APIs](#66-08) · [66.09 套餐与试用 · Plans and trials](#66-09) · [66.10 订阅变更 · Subscription changes](#66-10) · [66.11 对账与退款 · Reconciliation and refunds](#66-11) · [66.12 产品分析 · Product analytics](#66-12) · [66.13 租户导出与注销 · Export and closure](#66-13) · [66.14 可用性与响应 · Availability and response](#66-14) · [66.15 容量成本 · Capacity costs](#66-15) · [66.16 上线与功能开关 · Release and flags](#66-16) · [66.17 验收与恢复 · Acceptance and recovery](#66-17) · [66.18 续约与支持 · Renewal and support](#66-18)

<a id="66-01"></a>

## 66.01　客户与替代方案 · Customers and alternatives

**本节交付 · Deliverable**　两类团队访谈记录 · team interviews

[理想客户画像（ICP） · Ideal customer profile](#05-03) · [直接竞品 · Direct competitor](#x05-2a) · [间接竞品 · Indirect competitor](#x05-2b) · [痛点确认 · Pain confirmation](#33-03)

<a id="05-03"></a>

### 理想客户画像（ICP） · Ideal customer profile

[66.01　客户与替代方案 · Customers and alternatives](project-66.md#s01)　·　`05.03`

与产品用途、预算和服务能力相匹配的目标客户特征。<br>
Target customer traits that match product use, budget and service capacity.

![理想客户画像（ICP） · Ideal customer profile](figures/05-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“客户与替代方案”这一步，用一个小例子说明理想客户画像（ICP）。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show ideal customer profile in a small example for customers and alternatives. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两类团队访谈记录，标出理想客户画像（ICP）的依据。原练习是“列出过去成交客户的共同行业规模与痛点”。写出迁移到客户与替代方案时必须改动的一个假设。

Use [my inputs] to produce this evidence — team interviews. Mark an example of ideal customer profile. Compare with the reference exercise “List shared industry size and pain points of past paying clients”. Which assumption changes for customers and alternatives?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的两类团队访谈记录]。按“与产品用途、预算和服务能力相匹配的目标客户特征”判断理想客户画像（ICP）是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my team interviews] for ideal customer profile. Apply this definition — Target customer traits that match product use, budget and service capacity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　服务错配的客户会拖垮交付团队。

Serving mismatched clients drags down the delivery team.

[↑ 66.01](#66-01) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x05-2a"></a>

### 直接竞品 · Direct competitor

[66.01　客户与替代方案 · Customers and alternatives](project-66.md#s01)　·　`x05-2a`

卖同类东西抢同一批客户的人。<br>
Sells the same thing to the same customers.

![直接竞品 · Direct competitor](figures/x05-2a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以客户与替代方案为例，用两句话对比“直接竞品 / 间接竞品”。哪一处体现直接竞品？

Deliver a multi-team scheduling service. Contrast “Direct competitor / Indirect competitor” in customers and alternatives in two sentences. Point to direct competitor.

**中阶 · Intermediate**　为客户与替代方案做一份两类团队访谈记录。把[我的材料]按“直接竞品 / 间接竞品”分列，标出需要同时考虑两者的地方。

Produce this evidence for customers and alternatives — team interviews. Sort [my material] under “Direct competitor / Indirect competitor”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的两类团队访谈记录]。如果把“直接竞品 / 间接竞品”混用，哪项判断会变？用一个边界例、一项可观察证据解释直接竞品的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my team interviews]. Which decision changes if “Direct competitor / Indirect competitor” are confused? Give a borderline case, an observable test for direct competitor and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接竞品 / 间接竞品。只列同类产品会漏掉用户实际会换用的办法。

Direct competitor / Indirect competitor. A category-only list misses substitutes people actually use.

[↑ 66.01](#66-01) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x05-2b"></a>

### 间接竞品 · Indirect competitor

[66.01　客户与替代方案 · Customers and alternatives](project-66.md#s01)　·　`x05-2b`

用别的方式解决同样问题的人。<br>
Solves the same problem in a different way.

![间接竞品 · Indirect competitor](figures/x05-2b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以客户与替代方案为例，用两句话对比“间接竞品 / 直接竞品”。哪一处体现间接竞品？

Deliver a multi-team scheduling service. Contrast “Indirect competitor / Direct competitor” in customers and alternatives in two sentences. Point to indirect competitor.

**中阶 · Intermediate**　为客户与替代方案做一份两类团队访谈记录。把[我的材料]按“间接竞品 / 直接竞品”分列，标出需要同时考虑两者的地方。

Produce this evidence for customers and alternatives — team interviews. Sort [my material] under “Indirect competitor / Direct competitor”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的两类团队访谈记录]。如果把“间接竞品 / 直接竞品”混用，哪项判断会变？用一个边界例、一项可观察证据解释间接竞品的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my team interviews]. Which decision changes if “Indirect competitor / Direct competitor” are confused? Give a borderline case, an observable test for indirect competitor and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　间接竞品 / 直接竞品。只列同类产品会漏掉用户实际会换用的办法。

Indirect competitor / Direct competitor. A category-only list misses substitutes people actually use.

[↑ 66.01](#66-01) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-03"></a>

### 痛点确认 · Pain confirmation

[66.01　客户与替代方案 · Customers and alternatives](project-66.md#s01)　·　`33.03`

在会谈中复述并核实客户的真实困扰。<br>
Restate and verify the customer’s real problem.

![痛点确认 · Pain confirmation](figures/33-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“客户与替代方案”这一步，用一个小例子说明痛点确认。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show pain confirmation in a small example for customers and alternatives. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两类团队访谈记录，标出痛点确认的依据。原练习是“让客户用自己的话描述当前流程的卡点”。写出迁移到客户与替代方案时必须改动的一个假设。

Use [my inputs] to produce this evidence — team interviews. Mark an example of pain confirmation. Compare with the reference exercise “Ask the customer to describe the workflow bottleneck in their own words”. Which assumption changes for customers and alternatives?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的两类团队访谈记录]。按“在会谈中复述并核实客户的真实困扰”判断痛点确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my team interviews] for pain confirmation. Apply this definition — Restate and verify the customer’s real problem. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只听销售讲功能会错过真正影响决策的障碍。

Hearing only features misses the obstacle that actually drives the decision.

[↑ 66.01](#66-01) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-02"></a>

## 66.02　排期模型 · Scheduling model

**本节交付 · Deliverable**　时间冲突样本 · time conflict

[约束满足 · Constraint satisfaction](#38-12) · [前置任务 · Predecessor task](#21-03) · [总浮动时间 · Total float](#21-04) · [资源冲突 · Resource conflict](#21-05)

<a id="38-12"></a>

### 约束满足 · Constraint satisfaction

[66.02　排期模型 · Scheduling model](project-66.md#s02)　·　`38.12`

在可行解空间中寻找满足全部限制的方案。<br>
Finding a solution that meets all restrictions within feasible space.

![约束满足 · Constraint satisfaction](figures/38-12.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“排期模型”这一步，用一个小例子说明约束满足。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show constraint satisfaction in a small example for scheduling model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出时间冲突样本，标出约束满足的依据。原练习是“把硬约束写入模型而非事后人工调整”。写出迁移到排期模型时必须改动的一个假设。

Use [my inputs] to produce this evidence — time conflict. Mark an example of constraint satisfaction. Compare with the reference exercise “Encode hard constraints in the model instead of manual post-fixing”. Which assumption changes for scheduling model?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的时间冲突样本]。按“在可行解空间中寻找满足全部限制的方案”判断约束满足是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my time conflict] for constraint satisfaction. Apply this definition — Finding a solution that meets all restrictions within feasible space. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　事后调整容易违反产能或库存上限。

Post-hoc adjustments can violate capacity or inventory limits.

[↑ 66.02](#66-02) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-03"></a>

### 前置任务 · Predecessor task

[66.02　排期模型 · Scheduling model](project-66.md#s02)　·　`21.03`

通过依赖关系影响本任务的上游任务。<br>
An upstream activity linked to another by a scheduling dependency.

![前置任务 · Predecessor task](figures/21-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“排期模型”这一步，用一个小例子说明前置任务。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show predecessor task in a small example for scheduling model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出时间冲突样本，标出前置任务的依据。原练习是“在甘特图里给每个任务标出依赖的前置编号”。写出迁移到排期模型时必须改动的一个假设。

Use [my inputs] to produce this evidence — time conflict. Mark an example of predecessor task. Compare with the reference exercise “Tag each task with its predecessor ID in the Gantt chart”. Which assumption changes for scheduling model?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的时间冲突样本]。按“通过依赖关系影响本任务的上游任务”判断前置任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my time conflict] for predecessor task. Apply this definition — An upstream activity linked to another by a scheduling dependency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏标依赖会让并行任务撞车或空等。

Missing links cause parallel work to collide or stall.

[↑ 66.02](#66-02) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-04"></a>

### 总浮动时间 · Total float

[66.02　排期模型 · Scheduling model](project-66.md#s02)　·　`21.04`

在既定计划中不推迟项目完工的可用延迟。<br>
Time an activity may slip without delaying the scheduled finish.

![总浮动时间 · Total float](figures/21-04.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“排期模型”这一步，用一个小例子说明总浮动时间。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show total float in a small example for scheduling model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出时间冲突样本，标出总浮动时间的依据。原练习是“比较最早和最晚开始日，复核零浮动任务的依赖”。写出迁移到排期模型时必须改动的一个假设。

Use [my inputs] to produce this evidence — time conflict. Mark an example of total float. Compare with the reference exercise “Compare early and late starts and verify dependencies on zero-float tasks”. Which assumption changes for scheduling model?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的时间冲突样本]。按“在既定计划中不推迟项目完工的可用延迟”判断总浮动时间是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my time conflict] for total float. Apply this definition — Time an activity may slip without delaying the scheduled finish. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有缓冲的任务如果延迟且不调整计划，就可能推迟交付。

A delayed activity with no slack can move delivery unless the plan changes.

[↑ 66.02](#66-02) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-05"></a>

### 资源冲突 · Resource conflict

[66.02　排期模型 · Scheduling model](project-66.md#s02)　·　`21.05`

同一人同一时段被排进两个任务。<br>
One person scheduled for two tasks at the same time.

![资源冲突 · Resource conflict](figures/21-05.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“排期模型”这一步，用一个小例子说明资源冲突。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show resource conflict in a small example for scheduling model. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出时间冲突样本，标出资源冲突的依据。原练习是“用日历视图核对每人每周的工时上限”。写出迁移到排期模型时必须改动的一个假设。

Use [my inputs] to produce this evidence — time conflict. Mark an example of resource conflict. Compare with the reference exercise “Check each person’s weekly hours against capacity limits”. Which assumption changes for scheduling model?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的时间冲突样本]。按“同一人同一时段被排进两个任务”判断资源冲突是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my time conflict] for resource conflict. Apply this definition — One person scheduled for two tasks at the same time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　超负荷排班导致质量下降和离职风险。

Overloading people degrades quality and raises turnover risk.

[↑ 66.02](#66-02) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-03"></a>

## 66.03　租户边界 · Tenant boundaries

**本节交付 · Deliverable**　同名会议隔离证明 · isolation check

[租户 · Tenant](#t66-01) · [租户隔离 · Tenant isolation](#t66-02) · [角色访问控制 · RBAC](#t61-26) · [最小权限 · Least privilege](#40-10)

<a id="t66-01"></a>

### 租户 · Tenant

[66.03　租户边界 · Tenant boundaries](project-66.md#s03)　·　`T66.01`

共享服务中拥有独立数据边界的组织。<br>
An organisation with a distinct data boundary.

![租户 · Tenant](figures/px-66-01.png)

团队甲 → 范围 → 周会 · Team A → A only → A meeting

**初阶 · Beginner**　交付多团队共享排期工具。用“团队甲 → 范围 → 周会”演示租户，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show tenant with “Team A → A only → A meeting”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对租户边界，把“团队甲 → 范围 → 周会”换成[我的材料]里的例子。保留租户的关键关系，做出同名会议隔离证明并标一处可能失败的地方。

For tenant boundaries, adapt “Team A → A only → A meeting” to [my material]. Show how tenant works in the new case. Produce this evidence — isolation check. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的同名会议隔离证明]中的租户。已知“同名资源也不能混入其他团队”。给两支同名团队分配独立标识，列出每条会议的归属。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review tenant in [my isolation check]. Use this criterion — Equal names must not mix teams. Assign distinct team IDs to namesakes and trace meeting ownership. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同名资源也不能混入其他团队。

Equal names must not mix teams.

[↑ 66.03](#66-03) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-02"></a>

### 租户隔离 · Tenant isolation

[66.03　租户边界 · Tenant boundaries](project-66.md#s03)　·　`T66.02`

确保各团队只能使用获准资源。<br>
Keep team resources in their permitted scope.

![租户隔离 · Tenant isolation](figures/px-66-02.png)

甲导出 → 范围核对 → 仅甲 · A export → Scope → A rows

**初阶 · Beginner**　交付多团队共享排期工具。用“甲导出 → 范围核对 → 仅甲”演示租户隔离，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show tenant isolation with “A export → Scope → A rows”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对租户边界，把“甲导出 → 范围核对 → 仅甲”换成[我的材料]里的例子。保留租户隔离的关键关系，做出同名会议隔离证明并标一处可能失败的地方。

For tenant boundaries, adapt “A export → Scope → A rows” to [my material]. Show how tenant isolation works in the new case. Produce this evidence — isolation check. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的同名会议隔离证明]中的租户隔离。已知“报表与导出也必须遵守相同边界”。按甲乙分别复核搜索、导出和统计数量。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review tenant isolation in [my isolation check]. Use this criterion — Exports need the same boundaries as screens. Compare search, exports and totals separately by team. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　报表与导出也必须遵守相同边界。

Exports need the same boundaries as screens.

[↑ 66.03](#66-03) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-26"></a>

### 角色访问控制 · RBAC

[66.03　租户边界 · Tenant boundaries](project-66.md#s03)　·　`T61.26`

按职责集中分配操作权限。<br>
Group permissions by role.

![角色访问控制 · RBAC](figures/px-61-26.png)

校对员 → 可评论 → 发布受限 · Reviewer → Comment → No publish

**初阶 · Beginner**　交付多团队共享排期工具。用“校对员 → 可评论 → 发布受限”演示角色访问控制，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show RBAC with “Reviewer → Comment → No publish”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对租户边界，把“校对员 → 可评论 → 发布受限”换成[我的材料]里的例子。保留角色访问控制的关键关系，做出同名会议隔离证明并标一处可能失败的地方。

For tenant boundaries, adapt “Reviewer → Comment → No publish” to [my material]. Show how RBAC works in the new case. Produce this evidence — isolation check. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的同名会议隔离证明]中的角色访问控制。已知“编辑界面隐藏按钮仍要有服务端校验”。让校对员分别试评论与发布，对照界面提示和实际保存状态。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review RBAC in [my isolation check]. Use this criterion — Hidden controls still require server checks. Compare reviewer comments and publishing against actual stored state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　编辑界面隐藏按钮仍要有服务端校验。

Hidden controls still require server checks.

[↑ 66.03](#66-03) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[66.03　租户边界 · Tenant boundaries](project-66.md#s03)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“租户边界”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show least privilege in a small example for tenant boundaries. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出同名会议隔离证明，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到租户边界时必须改动的一个假设。

Use [my inputs] to produce this evidence — isolation check. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for tenant boundaries?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的同名会议隔离证明]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my isolation check] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 66.03](#66-03) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-04"></a>

## 66.04　团队、角色与邀请 · Teams and invitations

**本节交付 · Deliverable**　邀请撤回记录 · revocation trace

[身份验证 · Authentication](#x40-2a) · [授权 · Authorization](#x40-2b) · [多因素认证 · MFA](#40-09) · [权限清单 · Access list](#03-08) · [接口人 · Liaison](#03-11)

<a id="x40-2a"></a>

### 身份验证 · Authentication

[66.04　团队、角色与邀请 · Teams and invitations](project-66.md#s04)　·　`x40-2a`

核实访问者所声明的身份。<br>
Checking a claimed identity.

![身份验证 · Authentication](figures/x40-2a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以团队、角色与邀请为例，用两句话对比“身份验证 / 授权”。哪一处体现身份验证？

Deliver a multi-team scheduling service. Contrast “Authentication / Authorization” in teams and invitations in two sentences. Point to authentication.

**中阶 · Intermediate**　为团队、角色与邀请做一份邀请撤回记录。把[我的材料]按“身份验证 / 授权”分列，标出需要同时考虑两者的地方。

Produce this evidence for teams and invitations — revocation trace. Sort [my material] under “Authentication / Authorization”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的邀请撤回记录]。如果把“身份验证 / 授权”混用，哪项判断会变？用一个边界例、一项可观察证据解释身份验证的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my revocation trace]. Which decision changes if “Authentication / Authorization” are confused? Give a borderline case, an observable test for authentication and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　身份验证 / 授权。核实身份之后仍要检查所请求动作的权限。

Authentication / Authorization. A verified identity still needs permission for a requested action.

[↑ 66.04](#66-04) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2b"></a>

### 授权 · Authorization

[66.04　团队、角色与邀请 · Teams and invitations](project-66.md#s04)　·　`x40-2b`

确认该身份可以进行哪些操作。<br>
Determining which actions an identity may perform.

![授权 · Authorization](figures/x40-2b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以团队、角色与邀请为例，用两句话对比“授权 / 身份验证”。哪一处体现授权？

Deliver a multi-team scheduling service. Contrast “Authorization / Authentication” in teams and invitations in two sentences. Point to authorization.

**中阶 · Intermediate**　为团队、角色与邀请做一份邀请撤回记录。把[我的材料]按“授权 / 身份验证”分列，标出需要同时考虑两者的地方。

Produce this evidence for teams and invitations — revocation trace. Sort [my material] under “Authorization / Authentication”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的邀请撤回记录]。如果把“授权 / 身份验证”混用，哪项判断会变？用一个边界例、一项可观察证据解释授权的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my revocation trace]. Which decision changes if “Authorization / Authentication” are confused? Give a borderline case, an observable test for authorization and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　授权 / 身份验证。核实身份之后仍要检查所请求动作的权限。

Authorization / Authentication. A verified identity still needs permission for a requested action.

[↑ 66.04](#66-04) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-09"></a>

### 多因素认证 · MFA

[66.04　团队、角色与邀请 · Teams and invitations](project-66.md#s04)　·　`40.09`

登录时组合两类或更多不同的验证因素。<br>
Combining two or more distinct factor types at sign-in.

![多因素认证 · MFA](figures/40-09.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“团队、角色与邀请”这一步，用一个小例子说明多因素认证。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show MFA in a small example for teams and invitations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出邀请撤回记录，标出多因素认证的依据。原练习是“用示意图说明密码与实体安全密钥如何代表两类因素”。写出迁移到团队、角色与邀请时必须改动的一个假设。

Use [my inputs] to produce this evidence — revocation trace. Mark an example of MFA. Compare with the reference exercise “Show how a password and physical security key represent two different factors”. Which assumption changes for teams and invitations?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的邀请撤回记录]。按“登录时组合两类或更多不同的验证因素”判断多因素认证是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my revocation trace] for MFA. Apply this definition — Combining two or more distinct factor types at sign-in. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　当一个因素泄露时，第二种独立的因素仍能提供保护。

An independent second factor can offer protection if the first is exposed.

[↑ 66.04](#66-04) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-08"></a>

### 权限清单 · Access list

[66.04　团队、角色与邀请 · Teams and invitations](project-66.md#s04)　·　`03.08`

交接时列出的系统账号与访问级别。<br>
System accounts and access levels in handover.

![权限清单 · Access list](figures/03-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“团队、角色与邀请”这一步，用一个小例子说明权限清单。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show access list in a small example for teams and invitations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出邀请撤回记录，标出权限清单的依据。原练习是“逐项确认哪些权限已移交哪些仍保留”。写出迁移到团队、角色与邀请时必须改动的一个假设。

Use [my inputs] to produce this evidence — revocation trace. Mark an example of access list. Compare with the reference exercise “Confirm which permissions transferred and which remain”. Which assumption changes for teams and invitations?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的邀请撤回记录]。按“交接时列出的系统账号与访问级别”判断权限清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my revocation trace] for access list. Apply this definition — System accounts and access levels in handover. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　遗漏权限会导致接手人卡在关键流程上。

Missed permissions block the successor at critical steps.

[↑ 66.04](#66-04) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="03-11"></a>

### 接口人 · Liaison

[66.04　团队、角色与邀请 · Teams and invitations](project-66.md#s04)　·　`03.11`

跨部门协作中指定的对接人员。<br>
The designated contact between departments.

![接口人 · Liaison](figures/03-11.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“团队、角色与邀请”这一步，用一个小例子说明接口人。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show liaison in a small example for teams and invitations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出邀请撤回记录，标出接口人的依据。原练习是“指定一名接口人统一接收对方需求”。写出迁移到团队、角色与邀请时必须改动的一个假设。

Use [my inputs] to produce this evidence — revocation trace. Mark an example of liaison. Compare with the reference exercise “Name one liaison to receive all external requests”. Which assumption changes for teams and invitations?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的邀请撤回记录]。按“跨部门协作中指定的对接人员”判断接口人是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my revocation trace] for liaison. Apply this definition — The designated contact between departments. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　多头对接会造成信息矛盾和重复劳动。

Multiple contacts create conflicting information and rework.

[↑ 66.04](#66-04) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-05"></a>

## 66.05　任务看板 · Task board

**本节交付 · Deliverable**　只读看板截图 · read-only board

[关键用户路径 · Critical user journey](#37-03) · [用户仪表盘 · User dashboard](#x37-7b) · [空状态 · Empty state](#37-08) · [新手引导 · Onboarding tour](#x37-8b) · [组件变体 · Component variant](#37-10)

<a id="37-03"></a>

### 关键用户路径 · Critical user journey

[66.05　任务看板 · Task board](project-66.md#s05)　·　`37.03`

用户最常且必须成功完成的任务路线。<br>
The most frequent task route that must succeed.

![关键用户路径 · Critical user journey](figures/37-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“任务看板”这一步，用一个小例子说明关键用户路径。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show critical user journey in a small example for task board. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读看板截图，标出关键用户路径的依据。原练习是“画出注册到首次下单的每一步”。写出迁移到任务看板时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only board. Mark an example of critical user journey. Compare with the reference exercise “Draw every step from sign-up to first purchase”. Which assumption changes for task board?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的只读看板截图]。按“用户最常且必须成功完成的任务路线”判断关键用户路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my read-only board] for critical user journey. Apply this definition — The most frequent task route that must succeed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　优化冷门页面却忽略支付失败会损失收入。

Polishing rare pages while ignoring checkout failures loses revenue.

[↑ 66.05](#66-05) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-7b"></a>

### 用户仪表盘 · User dashboard

[66.05　任务看板 · Task board](project-66.md#s05)　·　`x37-7b`

面向终端用户的个人数据视图。<br>
Personal data view for end users.

![用户仪表盘 · User dashboard](figures/x37-7b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以任务看板为例，用两句话对比“用户仪表盘 / 管理后台”。哪一处体现用户仪表盘？

Deliver a multi-team scheduling service. Contrast “User dashboard / Admin dashboard” in task board in two sentences. Point to user dashboard.

**中阶 · Intermediate**　为任务看板做一份只读看板截图。把[我的材料]按“用户仪表盘 / 管理后台”分列，标出需要同时考虑两者的地方。

Produce this evidence for task board — read-only board. Sort [my material] under “User dashboard / Admin dashboard”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的只读看板截图]。如果把“用户仪表盘 / 管理后台”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户仪表盘的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my read-only board]. Which decision changes if “User dashboard / Admin dashboard” are confused? Give a borderline case, an observable test for user dashboard and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户仪表盘 / 管理后台。不同角色的可见范围和允许操作需要分开验证。

User dashboard / Admin dashboard. Role visibility and allowed actions require separate checks.

[↑ 66.05](#66-05) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-08"></a>

### 空状态 · Empty state

[66.05　任务看板 · Task board](project-66.md#s05)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“任务看板”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show empty state in a small example for task board. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读看板截图，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到任务看板时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only board. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for task board?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的只读看板截图]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my read-only board] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 66.05](#66-05) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8b"></a>

### 新手引导 · Onboarding tour

[66.05　任务看板 · Task board](project-66.md#s05)　·　`x37-8b`

分步教学帮助用户熟悉功能。<br>
Step-by-step tutorial helping users learn features.

![新手引导 · Onboarding tour](figures/x37-8b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以任务看板为例，用两句话对比“新手引导 / 微文案”。哪一处体现新手引导？

Deliver a multi-team scheduling service. Contrast “Onboarding tour / Microcopy” in task board in two sentences. Point to onboarding tour.

**中阶 · Intermediate**　为任务看板做一份只读看板截图。把[我的材料]按“新手引导 / 微文案”分列，标出需要同时考虑两者的地方。

Produce this evidence for task board — read-only board. Sort [my material] under “Onboarding tour / Microcopy”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的只读看板截图]。如果把“新手引导 / 微文案”混用，哪项判断会变？用一个边界例、一项可观察证据解释新手引导的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my read-only board]. Which decision changes if “Onboarding tour / Microcopy” are confused? Give a borderline case, an observable test for onboarding tour and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　新手引导 / 微文案。局部文字解释眼前动作，完整引导还要安排顺序。

Onboarding tour / Microcopy. Local copy explains one action while onboarding sequences several.

[↑ 66.05](#66-05) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[66.05　任务看板 · Task board](project-66.md#s05)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“任务看板”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show component variant in a small example for task board. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出只读看板截图，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到任务看板时必须改动的一个假设。

Use [my inputs] to produce this evidence — read-only board. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for task board?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的只读看板截图]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my read-only board] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 66.05](#66-05) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-06"></a>

## 66.06　字段约束与冲突 · Constraints and conflicts

**本节交付 · Deliverable**　两人同改时序图 · concurrent edit trace

[乐观锁 · Optimistic locking](#x06-4a) · [悲观锁 · Pessimistic locking](#x06-4b) · [外键约束 · Foreign key constraint](#06-08) · [关联基数 · Join cardinality](#06-09) · [冲突解决 · Conflict resolution](#t62-06)

<a id="x06-4a"></a>

### 乐观锁 · Optimistic locking

[66.06　字段约束与冲突 · Constraints and conflicts](project-66.md#s06)　·　`x06-4a`

提交时才检查版本号是否变化。<br>
Check version number only at commit time.

![乐观锁 · Optimistic locking](figures/x06-4a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以字段约束与冲突为例，用两句话对比“乐观锁 / 悲观锁”。哪一处体现乐观锁？

Deliver a multi-team scheduling service. Contrast “Optimistic locking / Pessimistic locking” in constraints and conflicts in two sentences. Point to optimistic locking.

**中阶 · Intermediate**　为字段约束与冲突做一份两人同改时序图。把[我的材料]按“乐观锁 / 悲观锁”分列，标出需要同时考虑两者的地方。

Produce this evidence for constraints and conflicts — concurrent edit trace. Sort [my material] under “Optimistic locking / Pessimistic locking”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的两人同改时序图]。如果把“乐观锁 / 悲观锁”混用，哪项判断会变？用一个边界例、一项可观察证据解释乐观锁的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my concurrent edit trace]. Which decision changes if “Optimistic locking / Pessimistic locking” are confused? Give a borderline case, an observable test for optimistic locking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　乐观锁 / 悲观锁。并发冲突越多，重试和等待的成本越要分开核算。

Optimistic locking / Pessimistic locking. Frequent conflicts make retry cost and waiting cost worth separating.

[↑ 66.06](#66-06) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-4b"></a>

### 悲观锁 · Pessimistic locking

[66.06　字段约束与冲突 · Constraints and conflicts](project-66.md#s06)　·　`x06-4b`

操作前就加锁阻止他人修改。<br>
Lock before operation to block others.

![悲观锁 · Pessimistic locking](figures/x06-4b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以字段约束与冲突为例，用两句话对比“悲观锁 / 乐观锁”。哪一处体现悲观锁？

Deliver a multi-team scheduling service. Contrast “Pessimistic locking / Optimistic locking” in constraints and conflicts in two sentences. Point to pessimistic locking.

**中阶 · Intermediate**　为字段约束与冲突做一份两人同改时序图。把[我的材料]按“悲观锁 / 乐观锁”分列，标出需要同时考虑两者的地方。

Produce this evidence for constraints and conflicts — concurrent edit trace. Sort [my material] under “Pessimistic locking / Optimistic locking”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的两人同改时序图]。如果把“悲观锁 / 乐观锁”混用，哪项判断会变？用一个边界例、一项可观察证据解释悲观锁的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my concurrent edit trace]. Which decision changes if “Pessimistic locking / Optimistic locking” are confused? Give a borderline case, an observable test for pessimistic locking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　悲观锁 / 乐观锁。并发冲突越多，重试和等待的成本越要分开核算。

Pessimistic locking / Optimistic locking. Frequent conflicts make retry cost and waiting cost worth separating.

[↑ 66.06](#66-06) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-08"></a>

### 外键约束 · Foreign key constraint

[66.06　字段约束与冲突 · Constraints and conflicts](project-66.md#s06)　·　`06.08`

强制子表引用值必须存在于父表。<br>
Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint](figures/06-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“字段约束与冲突”这一步，用一个小例子说明外键约束。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show foreign key constraint in a small example for constraints and conflicts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两人同改时序图，标出外键约束的依据。原练习是“用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据”。写出迁移到字段约束与冲突时必须改动的一个假设。

Use [my inputs] to produce this evidence — concurrent edit trace. Mark an example of foreign key constraint. Compare with the reference exercise “Use a sample of orders and customers to find missing parent rows without changing data”. Which assumption changes for constraints and conflicts?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的两人同改时序图]。按“强制子表引用值必须存在于父表”判断外键约束是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my concurrent edit trace] for foreign key constraint. Apply this definition — Enforcing child table references exist in parent table. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　迁移时漏掉父记录会使订单失去可追溯的归属。

A missing parent record can make orders impossible to trace.

[↑ 66.06](#66-06) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-09"></a>

### 关联基数 · Join cardinality

[66.06　字段约束与冲突 · Constraints and conflicts](project-66.md#s06)　·　`06.09`

连接键在两侧各自对应多少行。<br>
The number of rows matching a key on each side of a join.

![关联基数 · Join cardinality](figures/06-09.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“字段约束与冲突”这一步，用一个小例子说明关联基数。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show join cardinality in a small example for constraints and conflicts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两人同改时序图，标出关联基数的依据。原练习是“用一笔订单两件商品演示连表，比较连表前后订单总金额”。写出迁移到字段约束与冲突时必须改动的一个假设。

Use [my inputs] to produce this evidence — concurrent edit trace. Mark an example of join cardinality. Compare with the reference exercise “Join one order to two line items and compare the order total before and after”. Which assumption changes for constraints and conflicts?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的两人同改时序图]。按“连接键在两侧各自对应多少行”判断关联基数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my concurrent edit trace] for join cardinality. Apply this definition — The number of rows matching a key on each side of a join. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　若两行都保留了整单金额，直接相加会把同一笔销售算两次。先确定每行代表什么，再查一对多匹配。用几行样本验证汇总前后的金额。

Summing an order total repeated on two item rows counts the same sale twice. Define row grain and check one-to-many matches. Reconcile a small sample before and after the join.

[↑ 66.06](#66-06) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-06"></a>

### 冲突解决 · Conflict resolution

[66.06　字段约束与冲突 · Constraints and conflicts](project-66.md#s06)　·　`T62.06`

处理同一记录的并发修改。<br>
Reconcile concurrent changes to one record.

![冲突解决 · Conflict resolution](figures/px-62-06.png)

两稿 → 对照 → 合并 · A + B → Diff → Merge

**初阶 · Beginner**　交付多团队共享排期工具。用“两稿 → 对照 → 合并”演示冲突解决，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show conflict resolution with “A + B → Diff → Merge”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对字段约束与冲突，把“两稿 → 对照 → 合并”换成[我的材料]里的例子。保留冲突解决的关键关系，做出两人同改时序图并标一处可能失败的地方。

For constraints and conflicts, adapt “A + B → Diff → Merge” to [my material]. Show how conflict resolution works in the new case. Produce this evidence — concurrent edit trace. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的两人同改时序图]中的冲突解决。已知“仅凭最后时间可能丢掉一方修改”。手机改地点，平板改备注，再模拟双方同时改备注。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review conflict resolution in [my concurrent edit trace]. Use this criterion — Last-write wins can discard a change. Merge separate location and note edits, then compare conflicting note edits. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　仅凭最后时间可能丢掉一方修改。

Last-write wins can discard a change.

[↑ 66.06](#66-06) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-07"></a>

## 66.07　协作与通知 · Collaboration and alerts

**本节交付 · Deliverable**　重复提醒去重表 · reminder deduplication

[定时触发 · Scheduled trigger](#x11-2a) · [事件触发 · Event trigger](#x11-2b) · [队列 · Queue](#11-03) · [推送通知 · Push notification](#t62-07)

<a id="x11-2a"></a>

### 定时触发 · Scheduled trigger

[66.07　协作与通知 · Collaboration and alerts](project-66.md#s07)　·　`x11-2a`

到点自动启动流程。<br>
Starts the process at a set time.

![定时触发 · Scheduled trigger](figures/x11-2a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以协作与通知为例，用两句话对比“定时触发 / 事件触发”。哪一处体现定时触发？

Deliver a multi-team scheduling service. Contrast “Scheduled trigger / Event trigger” in collaboration and alerts in two sentences. Point to scheduled trigger.

**中阶 · Intermediate**　为协作与通知做一份重复提醒去重表。把[我的材料]按“定时触发 / 事件触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for collaboration and alerts — reminder deduplication. Sort [my material] under “Scheduled trigger / Event trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的重复提醒去重表]。如果把“定时触发 / 事件触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释定时触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my reminder deduplication]. Which decision changes if “Scheduled trigger / Event trigger” are confused? Give a borderline case, an observable test for scheduled trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　定时触发 / 事件触发。触发条件决定空跑、积压和重复执行的可能性。

Scheduled trigger / Event trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 66.07](#66-07) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-2b"></a>

### 事件触发 · Event trigger

[66.07　协作与通知 · Collaboration and alerts](project-66.md#s07)　·　`x11-2b`

外部事件发生时才启动。<br>
Starts only when an external event occurs.

![事件触发 · Event trigger](figures/x11-2b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以协作与通知为例，用两句话对比“事件触发 / 定时触发”。哪一处体现事件触发？

Deliver a multi-team scheduling service. Contrast “Event trigger / Scheduled trigger” in collaboration and alerts in two sentences. Point to event trigger.

**中阶 · Intermediate**　为协作与通知做一份重复提醒去重表。把[我的材料]按“事件触发 / 定时触发”分列，标出需要同时考虑两者的地方。

Produce this evidence for collaboration and alerts — reminder deduplication. Sort [my material] under “Event trigger / Scheduled trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的重复提醒去重表]。如果把“事件触发 / 定时触发”混用，哪项判断会变？用一个边界例、一项可观察证据解释事件触发的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my reminder deduplication]. Which decision changes if “Event trigger / Scheduled trigger” are confused? Give a borderline case, an observable test for event trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　事件触发 / 定时触发。触发条件决定空跑、积压和重复执行的可能性。

Event trigger / Scheduled trigger. The trigger affects idle runs, backlogs and duplicate work.

[↑ 66.07](#66-07) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-03"></a>

### 队列 · Queue

[66.07　协作与通知 · Collaboration and alerts](project-66.md#s07)　·　`11.03`

按先后顺序排队等待处理的请求列表。<br>
An ordered list of requests waiting to be processed.

![队列 · Queue](figures/11-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“协作与通知”这一步，用一个小例子说明队列。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show queue in a small example for collaboration and alerts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复提醒去重表，标出队列的依据。原练习是“把导出报表任务放进夜间批处理队列”。写出迁移到协作与通知时必须改动的一个假设。

Use [my inputs] to produce this evidence — reminder deduplication. Mark an example of queue. Compare with the reference exercise “Put report export jobs into the overnight batch queue”. Which assumption changes for collaboration and alerts?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的重复提醒去重表]。按“按先后顺序排队等待处理的请求列表”判断队列是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my reminder deduplication] for queue. Apply this definition — An ordered list of requests waiting to be processed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接并发跑大批任务会挤占在线服务的资源。

Running bulk jobs concurrently starves online services of resources.

[↑ 66.07](#66-07) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-07"></a>

### 推送通知 · Push notification

[66.07　协作与通知 · Collaboration and alerts](project-66.md#s07)　·　`T62.07`

由服务向获准设备递送消息。<br>
Deliver a message to an opted-in device.

![推送通知 · Push notification](figures/px-62-07.png)

提醒 → 设备 → 记录 · Alert → Device → Entry

**初阶 · Beginner**　交付多团队共享排期工具。用“提醒 → 设备 → 记录”演示推送通知，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show push notification with “Alert → Device → Entry”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对协作与通知，把“提醒 → 设备 → 记录”换成[我的材料]里的例子。保留推送通知的关键关系，做出重复提醒去重表并标一处可能失败的地方。

For collaboration and alerts, adapt “Alert → Device → Entry” to [my material]. Show how push notification works in the new case. Produce this evidence — reminder deduplication. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的重复提醒去重表]中的推送通知。已知“拒绝通知的人仍需应用内入口”。点击过期提醒，确保不会误开同名记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review push notification in [my reminder deduplication]. Use this criterion — Keep an in-app path when alerts are off. Open an expired alert without jumping to a namesake. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　拒绝通知的人仍需应用内入口。

Keep an in-app path when alerts are off.

[↑ 66.07](#66-07) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-08"></a>

## 66.08　导入与接口 · Imports and APIs

**本节交付 · Deliverable**　跨版导入样本 · versioned import

[接口端点 · API endpoint](#t61-23) · [数据迁移 · Schema migration](#t61-24) · [契约测试 · Contract test](#06-14) · [脏数据标记 · Dirty flag](#06-15) · [向后兼容 · Backward compatibility](#06-17)

<a id="t61-23"></a>

### 接口端点 · API endpoint

[66.08　导入与接口 · Imports and APIs](project-66.md#s08)　·　`T61.23`

服务为某种操作提供的具体地址。<br>
An address for a service operation.

![接口端点 · API endpoint](figures/px-61-23.png)

读取 → 书目 → 列表 · GET → Books → List

**初阶 · Beginner**　交付多团队共享排期工具。用“读取 → 书目 → 列表”演示接口端点，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show API endpoint with “GET → Books → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对导入与接口，把“读取 → 书目 → 列表”换成[我的材料]里的例子。保留接口端点的关键关系，做出跨版导入样本并标一处可能失败的地方。

For imports and APIs, adapt “GET → Books → List” to [my material]. Show how API endpoint works in the new case. Produce this evidence — versioned import. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的跨版导入样本]中的接口端点。已知“同一路径的不同动作需要区分”。为无记录、请求失败和合法空列表分别写响应与前端文案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review API endpoint in [my versioned import]. Use this criterion — Separate actions sharing one path. Specify missing records, failed requests and valid empty lists with corresponding UI copy. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一路径的不同动作需要区分。

Separate actions sharing one path.

[↑ 66.08](#66-08) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-24"></a>

### 数据迁移 · Schema migration

[66.08　导入与接口 · Imports and APIs](project-66.md#s08)　·　`T61.24`

按版本逐步改变数据结构。<br>
Change a data structure in versioned steps.

![数据迁移 · Schema migration](figures/px-61-24.png)

旧表 → 补语言列 → 新表 · v1 → Locale → v2

**初阶 · Beginner**　交付多团队共享排期工具。用“旧表 → 补语言列 → 新表”演示数据迁移，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show schema migration with “v1 → Locale → v2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对导入与接口，把“旧表 → 补语言列 → 新表”换成[我的材料]里的例子。保留数据迁移的关键关系，做出跨版导入样本并标一处可能失败的地方。

For imports and APIs, adapt “v1 → Locale → v2” to [my material]. Show how schema migration works in the new case. Produce this evidence — versioned import. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的跨版导入样本]中的数据迁移。已知“旧记录也要有可解释的默认值”。给旧记录补充语言字段，列出迁移前后条数与缺译处理。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review schema migration in [my versioned import]. Use this criterion — Old rows need a meaningful default. Add a language field to legacy rows. Reconcile counts and handle missing translations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　旧记录也要有可解释的默认值。

Old rows need a meaningful default.

[↑ 66.08](#66-08) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[66.08　导入与接口 · Imports and APIs](project-66.md#s08)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“导入与接口”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show contract test in a small example for imports and APIs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版导入样本，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到导入与接口时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned import. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for imports and APIs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的跨版导入样本]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my versioned import] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 66.08](#66-08) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-15"></a>

### 脏数据标记 · Dirty flag

[66.08　导入与接口 · Imports and APIs](project-66.md#s08)　·　`06.15`

标识某行存在异常需人工复核的字段。<br>
Field marking a row as anomalous for manual review.

![脏数据标记 · Dirty flag](figures/06-15.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“导入与接口”这一步，用一个小例子说明脏数据标记。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show dirty flag in a small example for imports and APIs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版导入样本，标出脏数据标记的依据。原练习是“按列定义有效范围，保留原值，把超出范围的记录单列复核”。写出迁移到导入与接口时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned import. Mark an example of dirty flag. Compare with the reference exercise “Define a valid range per field and preserve original values while flagging exceptions”. Which assumption changes for imports and APIs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的跨版导入样本]。按“标识某行存在异常需人工复核的字段”判断脏数据标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my versioned import] for dirty flag. Apply this definition — Field marking a row as anomalous for manual review. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接删除异常行丢失了可追溯的证据。

Deleting anomalies loses traceable evidence.

[↑ 66.08](#66-08) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-17"></a>

### 向后兼容 · Backward compatibility

[66.08　导入与接口 · Imports and APIs](project-66.md#s08)　·　`06.17`

新版本仍能正确解析旧格式数据。<br>
New version still parses old-format data correctly.

![向后兼容 · Backward compatibility](figures/06-17.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“导入与接口”这一步，用一个小例子说明向后兼容。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show backward compatibility in a small example for imports and APIs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出跨版导入样本，标出向后兼容的依据。原练习是“升级前备份旧配置并跑一遍旧数据导入”。写出迁移到导入与接口时必须改动的一个假设。

Use [my inputs] to produce this evidence — versioned import. Mark an example of backward compatibility. Compare with the reference exercise “Backup old config and rerun legacy data import before upgrade”. Which assumption changes for imports and APIs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的跨版导入样本]。按“新版本仍能正确解析旧格式数据”判断向后兼容是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my versioned import] for backward compatibility. Apply this definition — New version still parses old-format data correctly. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接覆盖旧文件会让历史报表无法复现。

Overwriting old files makes historical reports unreproducible.

[↑ 66.08](#66-08) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-09"></a>

## 66.09　套餐与试用 · Plans and trials

**本节交付 · Deliverable**　套餐能力清单 · entitlement list

[套餐权益 · Entitlement](#t66-03) · [价格锚点 · Price anchor](#05-08) · [会员权益 · Member perk](#31-11)

<a id="t66-03"></a>

### 套餐权益 · Entitlement

[66.09　套餐与试用 · Plans and trials](project-66.md#s09)　·　`T66.03`

订阅状态对应的可用功能。<br>
Features allowed under a subscription.

![套餐权益 · Entitlement](figures/px-66-03.png)

试用 → 三席 → 第四席 · Trial → 3 seats → Limit

**初阶 · Beginner**　交付多团队共享排期工具。用“试用 → 三席 → 第四席”演示套餐权益，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show entitlement with “Trial → 3 seats → Limit”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对套餐与试用，把“试用 → 三席 → 第四席”换成[我的材料]里的例子。保留套餐权益的关键关系，做出套餐能力清单并标一处可能失败的地方。

For plans and trials, adapt “Trial → 3 seats → Limit” to [my material]. Show how entitlement works in the new case. Produce this evidence — entitlement list. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的套餐能力清单]中的套餐权益。已知“界面与服务要依据同一条规则”。三席已满时再邀一人，区分邀请中和已加入。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review entitlement in [my entitlement list]. Use this criterion — Service and interface need one shared rule. Invite a fourth user and distinguish pending from active seats. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　界面与服务要依据同一条规则。

Service and interface need one shared rule.

[↑ 66.09](#66-09) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-08"></a>

### 价格锚点 · Price anchor

[66.09　套餐与试用 · Plans and trials](project-66.md#s09)　·　`05.08`

套餐里故意放高的选项用来衬托性价比。<br>
An intentionally high option that highlights value.

![价格锚点 · Price anchor](figures/05-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“套餐与试用”这一步，用一个小例子说明价格锚点。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show price anchor in a small example for plans and trials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出套餐能力清单，标出价格锚点的依据。原练习是“把企业版标价放在基础版旁边”。写出迁移到套餐与试用时必须改动的一个假设。

Use [my inputs] to produce this evidence — entitlement list. Mark an example of price anchor. Compare with the reference exercise “Place the enterprise price next to the basic plan”. Which assumption changes for plans and trials?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的套餐能力清单]。按“套餐里故意放高的选项用来衬托性价比”判断价格锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my entitlement list] for price anchor. Apply this definition — An intentionally high option that highlights value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有锚点时客户只会问能不能便宜。

Without an anchor customers only ask for discounts.

[↑ 66.09](#66-09) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="31-11"></a>

### 会员权益 · Member perk

[66.09　套餐与试用 · Plans and trials](project-66.md#s09)　·　`31.11`

付费用户独享的服务或内容。<br>
Services or content exclusive to paying users.

![会员权益 · Member perk](figures/31-11.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“套餐与试用”这一步，用一个小例子说明会员权益。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show member perk in a small example for plans and trials. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出套餐能力清单，标出会员权益的依据。原练习是“每月向会员开放一次录播答疑专场”。写出迁移到套餐与试用时必须改动的一个假设。

Use [my inputs] to produce this evidence — entitlement list. Mark an example of member perk. Compare with the reference exercise “Offer members one recorded Q&A session per month”. Which assumption changes for plans and trials?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的套餐能力清单]。按“付费用户独享的服务或内容”判断会员权益是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my entitlement list] for member perk. Apply this definition — Services or content exclusive to paying users. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　权益不兑现会让续费率和口碑下降。

Unfulfilled perks lower renewal rates and reputation.

[↑ 66.09](#66-09) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-10"></a>

## 66.10　订阅变更 · Subscription changes

**本节交付 · Deliverable**　月中变更试算 · mid-month calculation

[按比例计费 · Proration](#t66-04) · [支付回调 · Webhook notification](#t61-27) · [幂等性 · Idempotency](#11-11)

<a id="t66-04"></a>

### 按比例计费 · Proration

[66.10　订阅变更 · Subscription changes](project-66.md#s10)　·　`T66.04`

按有效时段拆分费用。<br>
Allocate fees across partial periods.

![按比例计费 · Proration](figures/px-66-04.png)

十天 → 每天 → 合计 · 10 days → 2 units → 20 units

**初阶 · Beginner**　交付多团队共享排期工具。用“十天 → 每天 → 合计”演示按比例计费，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show proration with “10 days → 2 units → 20 units”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订阅变更，把“十天 → 每天 → 合计”换成[我的材料]里的例子。保留按比例计费的关键关系，做出月中变更试算并标一处可能失败的地方。

For subscription changes, adapt “10 days → 2 units → 20 units” to [my material]. Show how proration works in the new case. Produce this evidence — mid-month calculation. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的月中变更试算]中的按比例计费。已知“切换套餐时要说明起算点和舍入”。分别按期初和期中升级试算剩余天数和舍入。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review proration in [my mid-month calculation]. Use this criterion — State effective time and rounding on changes. Compare remaining days and rounding for two upgrade dates. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　切换套餐时要说明起算点和舍入。

State effective time and rounding on changes.

[↑ 66.10](#66-10) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-27"></a>

### 支付回调 · Webhook notification

[66.10　订阅变更 · Subscription changes](project-66.md#s10)　·　`T61.27`

由支付服务主动发送交易事件。<br>
A payment service sends transaction events.

![支付回调 · Webhook notification](figures/px-61-27.png)

测试成功 → 通知 → 核对订单 · Test paid → Event → Reconcile

**初阶 · Beginner**　交付多团队共享排期工具。用“测试成功 → 通知 → 核对订单”演示支付回调，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show webhook notification with “Test paid → Event → Reconcile”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订阅变更，把“测试成功 → 通知 → 核对订单”换成[我的材料]里的例子。保留支付回调的关键关系，做出月中变更试算并标一处可能失败的地方。

For subscription changes, adapt “Test paid → Event → Reconcile” to [my material]. Show how webhook notification works in the new case. Produce this evidence — mid-month calculation. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的月中变更试算]中的支付回调。已知“返回成功页面不能单独证明已经收款”。在测试环境重放同一成功通知，验证没有新增第二笔订单。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review webhook notification in [my mid-month calculation]. Use this criterion — A success page alone cannot verify settlement. Replay one success notification in a test environment and verify a single order. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　返回成功页面不能单独证明已经收款。

A success page alone cannot verify settlement.

[↑ 66.10](#66-10) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-11"></a>

### 幂等性 · Idempotency

[66.10　订阅变更 · Subscription changes](project-66.md#s10)　·　`11.11`

同一操作重复执行结果不变的特性。<br>
The property that repeating an operation yields the same result.

![幂等性 · Idempotency](figures/11-11.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“订阅变更”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show idempotency in a small example for subscription changes. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出月中变更试算，标出幂等性的依据。原练习是“以表单提交编号为唯一键，重试时返回已有记录”。写出迁移到订阅变更时必须改动的一个假设。

Use [my inputs] to produce this evidence — mid-month calculation. Mark an example of idempotency. Compare with the reference exercise “Use the submission ID as a unique key and return the existing row on retries”. Which assumption changes for subscription changes?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的月中变更试算]。按“同一操作重复执行结果不变的特性”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my mid-month calculation] for idempotency. Apply this definition — The property that repeating an operation yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重试不应把一个报名者登记两次。

A retry should not create two registrations.

[↑ 66.10](#66-10) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-11"></a>

## 66.11　对账与退款 · Reconciliation and refunds

**本节交付 · Deliverable**　重复退款核对 · refund reconciliation

[部分退款 · Partial refund](#t71-04) · [银行对账单 · Bank statement](#53-03) · [未达账项 · Outstanding item](#53-04) · [勾稽关系 · Cross-check relationship](#53-05)

<a id="t71-04"></a>

### 部分退款 · Partial refund

[66.11　对账与退款 · Reconciliation and refunds](project-66.md#s11)　·　`T71.04`

只退回原支付金额的一部分。<br>
Return part of a payment.

![部分退款 · Partial refund](figures/px-71-04.png)

实付 → 退回 → 净额 · 80 → 20 → 60

**初阶 · Beginner**　交付多团队共享排期工具。用“实付 → 退回 → 净额”演示部分退款，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show partial refund with “80 → 20 → 60”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对对账与退款，把“实付 → 退回 → 净额”换成[我的材料]里的例子。保留部分退款的关键关系，做出重复退款核对并标一处可能失败的地方。

For reconciliation and refunds, adapt “80 → 20 → 60” to [my material]. Show how partial refund works in the new case. Produce this evidence — refund reconciliation. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的重复退款核对]中的部分退款。已知“退款金额和退货数量需分别核对”。区分退金额、退件和补发三个事件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review partial refund in [my refund reconciliation]. Use this criterion — Reconcile money and item count separately. Separate refund, physical return and replacement. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　退款金额和退货数量需分别核对。

Reconcile money and item count separately.

[↑ 66.11](#66-11) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-03"></a>

### 银行对账单 · Bank statement

[66.11　对账与退款 · Reconciliation and refunds](project-66.md#s11)　·　`53.03`

银行出具的账户收支明细。<br>
The bank’s own record of deposits and withdrawals.

![银行对账单 · Bank statement](figures/53-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“对账与退款”这一步，用一个小例子说明银行对账单。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show bank statement in a small example for reconciliation and refunds. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复退款核对，标出银行对账单的依据。原练习是“逐笔比对银行流水与公司账面记录”。写出迁移到对账与退款时必须改动的一个假设。

Use [my inputs] to produce this evidence — refund reconciliation. Mark an example of bank statement. Compare with the reference exercise “Match each bank line against the company ledger one by one”. Which assumption changes for reconciliation and refunds?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的重复退款核对]。按“银行出具的账户收支明细”判断银行对账单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my refund reconciliation] for bank statement. Apply this definition — The bank’s own record of deposits and withdrawals. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未记录的手续费可能造成余额差异，逐笔匹配有助于定位。

An unrecorded fee may explain a balance difference. Line matching helps locate it.

[↑ 66.11](#66-11) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-04"></a>

### 未达账项 · Outstanding item

[66.11　对账与退款 · Reconciliation and refunds](project-66.md#s11)　·　`53.04`

一方已记另一方尚未入账的交易。<br>
A transaction recorded by one party but not yet by the other.

![未达账项 · Outstanding item](figures/53-04.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“对账与退款”这一步，用一个小例子说明未达账项。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show outstanding item in a small example for reconciliation and refunds. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复退款核对，标出未达账项的依据。原练习是“在调节表里列出公司已付银行未扣的支票”。写出迁移到对账与退款时必须改动的一个假设。

Use [my inputs] to produce this evidence — refund reconciliation. Mark an example of outstanding item. Compare with the reference exercise “List checks written but not yet cleared by the bank”. Which assumption changes for reconciliation and refunds?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的重复退款核对]。按“一方已记另一方尚未入账的交易”判断未达账项是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my refund reconciliation] for outstanding item. Apply this definition — A transaction recorded by one party but not yet by the other. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不列出来会把正常时差误判为差错。

Omitting them turns normal timing gaps into apparent errors.

[↑ 66.11](#66-11) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="53-05"></a>

### 勾稽关系 · Cross-check relationship

[66.11　对账与退款 · Reconciliation and refunds](project-66.md#s11)　·　`53.05`

报表之间必须成立的数学联系。<br>
The mathematical links that must hold between statements.

![勾稽关系 · Cross-check relationship](figures/53-05.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“对账与退款”这一步，用一个小例子说明勾稽关系。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show cross-check relationship in a small example for reconciliation and refunds. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复退款核对，标出勾稽关系的依据。原练习是“比较现金流量表期末余额与资产负债表对应口径”。写出迁移到对账与退款时必须改动的一个假设。

Use [my inputs] to produce this evidence — refund reconciliation. Mark an example of cross-check relationship. Compare with the reference exercise “Compare ending cash with the matching balance sheet amount on a consistent basis”. Which assumption changes for reconciliation and refunds?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的重复退款核对]。按“报表之间必须成立的数学联系”判断勾稽关系是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my refund reconciliation] for cross-check relationship. Apply this definition — The mathematical links that must hold between statements. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　差异可能来自期间、范围或列报口径，先做调节再调查。

Periods, scope and presentation can differ. Reconcile before drawing conclusions.

[↑ 66.11](#66-11) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-12"></a>

## 66.12　产品分析 · Product analytics

**本节交付 · Deliverable**　续订分组表 · renewal cohorts

[月度经常性收入 · MRR](#t66-05) · [客户流失率 · Customer churn rate](#t66-06) · [指标口径 · Metric definition](#38-01) · [同期群 · Cohort](#38-07) · [客户生命周期价值 · Customer lifetime value](#38-08) · [流失漏斗 · Churn funnel](#05-15)

<a id="t66-05"></a>

### 月度经常性收入 · MRR

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`T66.05`

把经常性订阅额折算到每月。<br>
Express recurring subscription value per month.

![月度经常性收入 · MRR](figures/px-66-05.png)

年订阅 → 12 个月 → 每月 · 120 → 12 months → 10

**初阶 · Beginner**　交付多团队共享排期工具。用“年订阅 → 12 个月 → 每月”演示月度经常性收入，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show MRR with “120 → 12 months → 10”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对产品分析，把“年订阅 → 12 个月 → 每月”换成[我的材料]里的例子。保留月度经常性收入的关键关系，做出续订分组表并标一处可能失败的地方。

For product analytics, adapt “120 → 12 months → 10” to [my material]. Show how MRR works in the new case. Produce this evidence — renewal cohorts. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的续订分组表]中的月度经常性收入。已知“一次性费用不能直接混入”。将年费 120 和一次性设置费 30 拆开并折算月额。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review MRR in [my renewal cohorts]. Use this criterion — Exclude one-time charges from recurring value. Separate annual 120 and one-time setup 30 before monthly conversion. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　一次性费用不能直接混入。

Exclude one-time charges from recurring value.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-06"></a>

### 客户流失率 · Customer churn rate

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`T66.06`

期初客户中在指定期间离开的比例。<br>
Fraction of starting customers lost in a period.

![客户流失率 · Customer churn rate](figures/px-66-06.png)

期初 → 流失 → 占比 · 100 → 5 → 5%

**初阶 · Beginner**　交付多团队共享排期工具。用“期初 → 流失 → 占比”演示客户流失率，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show customer churn rate with “100 → 5 → 5%”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对产品分析，把“期初 → 流失 → 占比”换成[我的材料]里的例子。保留客户流失率的关键关系，做出续订分组表并标一处可能失败的地方。

For product analytics, adapt “100 → 5 → 5%” to [my material]. Show how customer churn rate works in the new case. Produce this evidence — renewal cohorts. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的续订分组表]中的客户流失率。已知“新增客户不能掩盖原有客户流失”。期初 100 家流失 5 家又新签 8 家，给出原客流失率。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review customer churn rate in [my renewal cohorts]. Use this criterion — New customers can obscure losses. Start with 100 accounts, lose five and add eight. Compute original cohort loss. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　新增客户不能掩盖原有客户流失。

New customers can obscure losses.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-01"></a>

### 指标口径 · Metric definition

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`38.01`

同一指标在各部门的统一定义与计算规则。<br>
The shared definition and calculation rule for a metric across teams.

![指标口径 · Metric definition](figures/38-01.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“产品分析”这一步，用一个小例子说明指标口径。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show metric definition in a small example for product analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出续订分组表，标出指标口径的依据。原练习是“把每个指标的分子分母和过滤条件写进指标字典”。写出迁移到产品分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — renewal cohorts. Mark an example of metric definition. Compare with the reference exercise “Document numerator, denominator, and filters in a metric dictionary”. Which assumption changes for product analytics?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的续订分组表]。按“同一指标在各部门的统一定义与计算规则”判断指标口径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my renewal cohorts] for metric definition. Apply this definition — The shared definition and calculation rule for a metric across teams. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口径不一致会让同一数字在不同报表里互相矛盾。

Inconsistent definitions make the same number disagree across reports.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-07"></a>

### 同期群 · Cohort

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`38.07`

按首次行为时间划分的用户分组。<br>
Users grouped by their first-action timestamp.

![同期群 · Cohort](figures/38-07.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“产品分析”这一步，用一个小例子说明同期群。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show cohort in a small example for product analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出续订分组表，标出同期群的依据。原练习是“按注册月份分组再追踪各期留存曲线”。写出迁移到产品分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — renewal cohorts. Mark an example of cohort. Compare with the reference exercise “Group by signup month and track retention curves per cohort”. Which assumption changes for product analytics?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的续订分组表]。按“按首次行为时间划分的用户分组”判断同期群是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my renewal cohorts] for cohort. Apply this definition — Users grouped by their first-action timestamp. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　混在一起看平均留存会掩盖不同时期的真实差异。

Blended average retention hides true differences between periods.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-08"></a>

### 客户生命周期价值 · Customer lifetime value

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`38.08`

单个客户在整个关系期内贡献的预期利润。<br>
Expected profit from one customer over the full relationship.

![客户生命周期价值 · Customer lifetime value](figures/38-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“产品分析”这一步，用一个小例子说明客户生命周期价值。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show customer lifetime value in a small example for product analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出续订分组表，标出客户生命周期价值的依据。原练习是“用历史毛利和流失率估算每位客户的未来贡献”。写出迁移到产品分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — renewal cohorts. Mark an example of customer lifetime value. Compare with the reference exercise “Estimate future contribution per customer using historical margin and churn”. Which assumption changes for product analytics?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的续订分组表]。按“单个客户在整个关系期内贡献的预期利润”判断客户生命周期价值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my renewal cohorts] for customer lifetime value. Apply this definition — Expected profit from one customer over the full relationship. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看首单金额会低估长期高价值客户。

Focusing only on first-order value undervalues long-term customers.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-15"></a>

### 流失漏斗 · Churn funnel

[66.12　产品分析 · Product analytics](project-66.md#s12)　·　`05.15`

用户从注册到放弃各环节的流失比例。<br>
Drop-off rates at each step from signup to abandonment.

![流失漏斗 · Churn funnel](figures/05-15.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“产品分析”这一步，用一个小例子说明流失漏斗。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show churn funnel in a small example for product analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出续订分组表，标出流失漏斗的依据。原练习是“对同一批注册用户按激活、首次使用和再次使用逐步统计人数”。写出迁移到产品分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — renewal cohorts. Mark an example of churn funnel. Compare with the reference exercise “Count activation, first use and repeat use for the same signup cohort”. Which assumption changes for product analytics?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的续订分组表]。按“用户从注册到放弃各环节的流失比例”判断流失漏斗是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my renewal cohorts] for churn funnel. Apply this definition — Drop-off rates at each step from signup to abandonment. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看总数找不到哪个环节在漏人。

Total-only views hide where users leak.

[↑ 66.12](#66-12) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-13"></a>

## 66.13　租户导出与注销 · Export and closure

**本节交付 · Deliverable**　单团队导出样本 · one-team export

[数据最小化 · Data minimization](#40-12) · [二次确认 · Secondary verification](#40-13) · [数据流图 · Data flow diagram](#54-09) · [敏感字段遮蔽 · Sensitive field masking](#10-08)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[66.13　租户导出与注销 · Export and closure](project-66.md#s13)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“租户导出与注销”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show data minimization in a small example for export and closure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单团队导出样本，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到租户导出与注销时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-team export. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for export and closure?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的单团队导出样本]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my one-team export] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 66.13](#66-13) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-13"></a>

### 二次确认 · Secondary verification

[66.13　租户导出与注销 · Export and closure](project-66.md#s13)　·　`40.13`

通过独立渠道核实可疑请求。<br>
Checking a suspicious request through an independent channel.

![二次确认 · Secondary verification](figures/40-13.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“租户导出与注销”这一步，用一个小例子说明二次确认。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show secondary verification in a small example for export and closure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单团队导出样本，标出二次确认的依据。原练习是“使用自己从官方渠道独立查到的联系方式核实请求”。写出迁移到租户导出与注销时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-team export. Mark an example of secondary verification. Compare with the reference exercise “Verify requests using contact details independently obtained from the official source”. Which assumption changes for export and closure?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的单团队导出样本]。按“通过独立渠道核实可疑请求”判断二次确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my one-team export] for secondary verification. Apply this definition — Checking a suspicious request through an independent channel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单凭来电信息容易落入仿冒账户陷阱。

Relying on one incoming message invites spoofed-account traps.

[↑ 66.13](#66-13) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="54-09"></a>

### 数据流图 · Data flow diagram

[66.13　租户导出与注销 · Export and closure](project-66.md#s13)　·　`54.09`

说明收集哪些数据以及流向哪里。<br>
A description of collected data and its destinations.

![数据流图 · Data flow diagram](figures/54-09.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“租户导出与注销”这一步，用一个小例子说明数据流图。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show data flow diagram in a small example for export and closure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单团队导出样本，标出数据流图的依据。原练习是“列出表单字段、存储位置和共享对象”。写出迁移到租户导出与注销时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-team export. Mark an example of data flow diagram. Compare with the reference exercise “List form fields, storage locations and recipients”. Which assumption changes for export and closure?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的单团队导出样本]。按“说明收集哪些数据以及流向哪里”判断数据流图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my one-team export] for data flow diagram. Apply this definition — A description of collected data and its destinations. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　数据流向不明会让用户无法判断同意是否充分。

Unclear flows prevent users from judging whether consent is informed.

[↑ 66.13](#66-13) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-08"></a>

### 敏感字段遮蔽 · Sensitive field masking

[66.13　租户导出与注销 · Export and closure](project-66.md#s13)　·　`10.08`

隐藏姓名、证件号等个人信息。<br>
Hiding names, IDs and other personal data.

![敏感字段遮蔽 · Sensitive field masking](figures/10-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“租户导出与注销”这一步，用一个小例子说明敏感字段遮蔽。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show sensitive field masking in a small example for export and closure. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单团队导出样本，标出敏感字段遮蔽的依据。原练习是“在共享副本中移除证件号并检查复制文字时能否取回”。写出迁移到租户导出与注销时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-team export. Mark an example of sensitive field masking. Compare with the reference exercise “Remove ID numbers from the shared copy and check whether copying the text recovers them”. Which assumption changes for export and closure?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的单团队导出样本]。按“隐藏姓名、证件号等个人信息”判断敏感字段遮蔽是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my one-team export] for sensitive field masking. Apply this definition — Hiding names, IDs and other personal data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接转发原文件会泄露个人信息。

Forwarding the original leaks personal information.

[↑ 66.13](#66-13) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-14"></a>

## 66.14　可用性与响应 · Availability and response

**本节交付 · Deliverable**　服务目标与告警表 · service targets

[服务等级目标 · SLO](#t66-07) · [告警阈值 · Alert threshold](#40-05) · [日志 · Log](#x40-3a) · [指标 · Metric](#x40-3b)

<a id="t66-07"></a>

### 服务等级目标 · SLO

[66.14　可用性与响应 · Availability and response](project-66.md#s14)　·　`T66.07`

为服务设定时间窗与目标，再核对实绩。<br>
Define a time window and target for service quality.

![服务等级目标 · SLO](figures/px-66-07.png)

每周目标 → 实绩 → 刚好达标 · 99.5% → 995 of 1000 → Met

**初阶 · Beginner**　交付多团队共享排期工具。用“每周目标 → 实绩 → 刚好达标”演示服务等级目标，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show SLO with “99.5% → 995 of 1000 → Met”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对可用性与响应，把“每周目标 → 实绩 → 刚好达标”换成[我的材料]里的例子。保留服务等级目标的关键关系，做出服务目标与告警表并标一处可能失败的地方。

For availability and response, adapt “99.5% → 995 of 1000 → Met” to [my material]. Show how SLO works in the new case. Produce this evidence — service targets. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的服务目标与告警表]中的服务等级目标。已知“先约定哪些请求计入分母”。把计划维护是否计入分母写成两个口径比较。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review SLO in [my service targets]. Use this criterion — Define eligible requests before reporting. Compare the target with and without scheduled maintenance. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先约定哪些请求计入分母。

Define eligible requests before reporting.

[↑ 66.14](#66-14) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[66.14　可用性与响应 · Availability and response](project-66.md#s14)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“可用性与响应”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show alert threshold in a small example for availability and response. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出服务目标与告警表，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到可用性与响应时必须改动的一个假设。

Use [my inputs] to produce this evidence — service targets. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for availability and response?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的服务目标与告警表]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my service targets] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 66.14](#66-14) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-3a"></a>

### 日志 · Log

[66.14　可用性与响应 · Availability and response](project-66.md#s14)　·　`x40-3a`

按事件保留的记录。<br>
Records of individual events.

![日志 · Log](figures/x40-3a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以可用性与响应为例，用两句话对比“日志 / 指标”。哪一处体现日志？

Deliver a multi-team scheduling service. Contrast “Log / Metric” in availability and response in two sentences. Point to log.

**中阶 · Intermediate**　为可用性与响应做一份服务目标与告警表。把[我的材料]按“日志 / 指标”分列，标出需要同时考虑两者的地方。

Produce this evidence for availability and response — service targets. Sort [my material] under “Log / Metric”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的服务目标与告警表]。如果把“日志 / 指标”混用，哪项判断会变？用一个边界例、一项可观察证据解释日志的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my service targets]. Which decision changes if “Log / Metric” are confused? Give a borderline case, an observable test for log and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　日志 / 指标。汇总值用于识别趋势，单条记录用于回查细节。

Log / Metric. Aggregates show trends while event records preserve detail.

[↑ 66.14](#66-14) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-3b"></a>

### 指标 · Metric

[66.14　可用性与响应 · Availability and response](project-66.md#s14)　·　`x40-3b`

可按时间比较的测量值。<br>
A measurement that can be compared over time.

![指标 · Metric](figures/x40-3b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以可用性与响应为例，用两句话对比“指标 / 日志”。哪一处体现指标？

Deliver a multi-team scheduling service. Contrast “Metric / Log” in availability and response in two sentences. Point to metric.

**中阶 · Intermediate**　为可用性与响应做一份服务目标与告警表。把[我的材料]按“指标 / 日志”分列，标出需要同时考虑两者的地方。

Produce this evidence for availability and response — service targets. Sort [my material] under “Metric / Log”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的服务目标与告警表]。如果把“指标 / 日志”混用，哪项判断会变？用一个边界例、一项可观察证据解释指标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my service targets]. Which decision changes if “Metric / Log” are confused? Give a borderline case, an observable test for metric and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　指标 / 日志。汇总值用于识别趋势，单条记录用于回查细节。

Metric / Log. Aggregates show trends while event records preserve detail.

[↑ 66.14](#66-14) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-15"></a>

## 66.15　容量成本 · Capacity costs

**本节交付 · Deliverable**　每团队资源成本 · cost per team

[单位经济模型 · Unit economics model](#05-04) · [边际贡献 · Contribution margin](#05-07) · [预留实例 · Reserved instance](#40-06)

<a id="05-04"></a>

### 单位经济模型 · Unit economics model

[66.15　容量成本 · Capacity costs](project-66.md#s15)　·　`05.04`

以一单或一名客户为单位比较收入和相关成本。<br>
Comparing revenue with relevant costs per order or customer.

![单位经济模型 · Unit economics model](figures/05-04.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“容量成本”这一步，用一个小例子说明单位经济模型。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show unit economics model in a small example for capacity costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每团队资源成本，标出单位经济模型的依据。原练习是“算清每单毛利再减去分摊的获客费用”。写出迁移到容量成本时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per team. Mark an example of unit economics model. Compare with the reference exercise “Calculate gross margin per order then subtract allocated acquisition costs”. Which assumption changes for capacity costs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的每团队资源成本]。按“以一单或一名客户为单位比较收入和相关成本”判断单位经济模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cost per team] for unit economics model. Apply this definition — Comparing revenue with relevant costs per order or customer. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把获客成本分摊到不同订单数会改变单笔结余，比较前必须先说明分摊依据。

Spreading acquisition cost across more orders changes the amount left per order. State the basis before comparing.

[↑ 66.15](#66-15) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-07"></a>

### 边际贡献 · Contribution margin

[66.15　容量成本 · Capacity costs](project-66.md#s15)　·　`05.07`

每单收入扣除变动成本后的余额。<br>
Revenue per order minus variable costs.

![边际贡献 · Contribution margin](figures/05-07.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“容量成本”这一步，用一个小例子说明边际贡献。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show contribution margin in a small example for capacity costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每团队资源成本，标出边际贡献的依据。原练习是“从单价中扣除随订单增加的全部单位变动成本”。写出迁移到容量成本时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per team. Mark an example of contribution margin. Compare with the reference exercise “Subtract all per-unit variable costs from the selling price”. Which assumption changes for capacity costs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的每团队资源成本]。按“每单收入扣除变动成本后的余额”判断边际贡献是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cost per team] for contribution margin. Apply this definition — Revenue per order minus variable costs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看总价会误判哪些订单真正赚钱。

Looking only at total price misjudges which orders truly profit.

[↑ 66.15](#66-15) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-06"></a>

### 预留实例 · Reserved instance

[66.15　容量成本 · Capacity costs](project-66.md#s15)　·　`40.06`

承诺一段时间使用指定资源而获得折扣的计费选项。<br>
A billing option that discounts specified usage in return for a term commitment.

![预留实例 · Reserved instance](figures/40-06.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“容量成本”这一步，用一个小例子说明预留实例。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show reserved instance in a small example for capacity costs. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出每团队资源成本，标出预留实例的依据。原练习是“对比实际用量后选择匹配期限的预留方案”。写出迁移到容量成本时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per team. Mark an example of reserved instance. Compare with the reference exercise “Choose a matching reservation term after comparing actual usage”. Which assumption changes for capacity costs?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的每团队资源成本]。按“承诺一段时间使用指定资源而获得折扣的计费选项”判断预留实例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cost per team] for reserved instance. Apply this definition — A billing option that discounts specified usage in return for a term commitment. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　盲目预留会在业务下降时形成闲置成本。

Blind reservations create idle cost when demand falls.

[↑ 66.15](#66-15) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-16"></a>

## 66.16　上线与功能开关 · Release and flags

**本节交付 · Deliverable**　开关关闭验证 · flag-off test

[镜像构建 · Image build](#40-02) · [流水线门禁 · Pipeline gate](#40-03) · [依赖锁定 · Dependency lock](#40-11) · [持续部署 · Continuous deployment](#t61-31) · [功能开关 · Feature flag](#t61-37)

<a id="40-02"></a>

### 镜像构建 · Image build

[66.16　上线与功能开关 · Release and flags](project-66.md#s16)　·　`40.02`

从源码生成可运行的容器文件。<br>
Creating a runnable container file from source code.

![镜像构建 · Image build](figures/40-02.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“上线与功能开关”这一步，用一个小例子说明镜像构建。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show image build in a small example for release and flags. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出开关关闭验证，标出镜像构建的依据。原练习是“在示例构建记录中对比基础镜像是否锁定为同一版本”。写出迁移到上线与功能开关时必须改动的一个假设。

Use [my inputs] to produce this evidence — flag-off test. Mark an example of image build. Compare with the reference exercise “Check whether the sample build records pin the same base image version”. Which assumption changes for release and flags?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的开关关闭验证]。按“从源码生成可运行的容器文件”判断镜像构建是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my flag-off test] for image build. Apply this definition — Creating a runnable container file from source code. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　基础镜像漂移会让同一代码在不同环境表现不一。

Base-image drift makes identical code behave differently across environments.

[↑ 66.16](#66-16) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-03"></a>

### 流水线门禁 · Pipeline gate

[66.16　上线与功能开关 · Release and flags](project-66.md#s16)　·　`40.03`

阻止不合格构建进入下一步的检查点。<br>
A checkpoint that blocks an unqualified build from advancing.

![流水线门禁 · Pipeline gate](figures/40-03.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“上线与功能开关”这一步，用一个小例子说明流水线门禁。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show pipeline gate in a small example for release and flags. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出开关关闭验证，标出流水线门禁的依据。原练习是“把失败测试设为阻断合并的强制条件”。写出迁移到上线与功能开关时必须改动的一个假设。

Use [my inputs] to produce this evidence — flag-off test. Mark an example of pipeline gate. Compare with the reference exercise “Make failed tests a mandatory condition blocking merge”. Which assumption changes for release and flags?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的开关关闭验证]。按“阻止不合格构建进入下一步的检查点”判断流水线门禁是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my flag-off test] for pipeline gate. Apply this definition — A checkpoint that blocks an unqualified build from advancing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过门禁会把缺陷带入生产并扩大修复范围。

Skipping gates lets defects reach production and widen the fix scope.

[↑ 66.16](#66-16) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-11"></a>

### 依赖锁定 · Dependency lock

[66.16　上线与功能开关 · Release and flags](project-66.md#s16)　·　`40.11`

固定第三方组件版本的记录文件。<br>
A record file pinning third-party component versions.

![依赖锁定 · Dependency lock](figures/40-11.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“上线与功能开关”这一步，用一个小例子说明依赖锁定。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show dependency lock in a small example for release and flags. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出开关关闭验证，标出依赖锁定的依据。原练习是“对比示例锁文件的版本变化，列出需要重测的项目”。写出迁移到上线与功能开关时必须改动的一个假设。

Use [my inputs] to produce this evidence — flag-off test. Mark an example of dependency lock. Compare with the reference exercise “Compare version changes in sample lockfiles and list items to retest”. Which assumption changes for release and flags?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的开关关闭验证]。按“固定第三方组件版本的记录文件”判断依赖锁定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my flag-off test] for dependency lock. Apply this definition — A record file pinning third-party component versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未锁版本会在某天突然引入不兼容变更。

Unlocked versions can suddenly introduce breaking changes.

[↑ 66.16](#66-16) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-31"></a>

### 持续部署 · Continuous deployment

[66.16　上线与功能开关 · Release and flags](project-66.md#s16)　·　`T61.31`

通过自动检查的改动自动进入生产环境。<br>
Automatically release passing changes to production.

![持续部署 · Continuous deployment](figures/px-61-31.png)

提交 → 检查 → 上线 · Commit → Tests → Live

**初阶 · Beginner**　交付多团队共享排期工具。用“提交 → 检查 → 上线”演示持续部署，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show continuous deployment with “Commit → Tests → Live”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对上线与功能开关，把“提交 → 检查 → 上线”换成[我的材料]里的例子。保留持续部署的关键关系，做出开关关闭验证并标一处可能失败的地方。

For release and flags, adapt “Commit → Tests → Live” to [my material]. Show how continuous deployment works in the new case. Produce this evidence — flag-off test. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的开关关闭验证]中的持续部署。已知“自动发布需要可观察的结果和恢复路径”。让发布检查故意失败，说明如何确认线上仍是上一版。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review continuous deployment in [my flag-off test]. Use this criterion — Automated releases need observability and recovery. Fail a release check deliberately and prove the previous version remains live. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　自动发布需要可观察的结果和恢复路径。

Automated releases need observability and recovery.

[↑ 66.16](#66-16) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-37"></a>

### 功能开关 · Feature flag

[66.16　上线与功能开关 · Release and flags](project-66.md#s16)　·　`T61.37`

保持同一版本而切换某项功能。<br>
Turn a feature on or off within a release.

![功能开关 · Feature flag](figures/px-61-37.png)

已部署 → 小组开放 → 关闭 · Shipped → Pilot → Off

**初阶 · Beginner**　交付多团队共享排期工具。用“已部署 → 小组开放 → 关闭”演示功能开关，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show feature flag with “Shipped → Pilot → Off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对上线与功能开关，把“已部署 → 小组开放 → 关闭”换成[我的材料]里的例子。保留功能开关的关键关系，做出开关关闭验证并标一处可能失败的地方。

For release and flags, adapt “Shipped → Pilot → Off” to [my material]. Show how feature flag works in the new case. Produce this evidence — flag-off test. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的开关关闭验证]中的功能开关。已知“可在出现问题时限定影响范围”。只给试用组开启新搜索，关闭后检查旧入口与已存记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review feature flag in [my flag-off test]. Use this criterion — Selective exposure can contain failures. Enable new search for a pilot group and inspect existing links and records after disabling. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　可在出现问题时限定影响范围。

Selective exposure can contain failures.

[↑ 66.16](#66-16) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-17"></a>

## 66.17　验收与恢复 · Acceptance and recovery

**本节交付 · Deliverable**　故障恢复记录 · recovery log

[用户验收测试 · UAT](#t70-04) · [恢复点目标 · Recovery point objective](#x40-1a) · [恢复时间目标 · Recovery time objective](#x40-1b) · [事后复盘 · Post-incident review](#40-07) · [恢复演练 · Recovery drill](#40-08)

<a id="t70-04"></a>

### 用户验收测试 · UAT

[66.17　验收与恢复 · Acceptance and recovery](project-66.md#s17)　·　`T70.04`

业务使用者按真实任务检验系统。<br>
Business users verify actual task outcomes.

![用户验收测试 · UAT](figures/px-70-04.png)

用户 → 收货 → 签收 · Clerk → Receive → Sign-off

**初阶 · Beginner**　交付多团队共享排期工具。用“用户 → 收货 → 签收”演示用户验收测试，让我指出在哪一步可以看出效果。

Deliver a multi-team scheduling service. Show UAT with “Clerk → Receive → Sign-off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对验收与恢复，把“用户 → 收货 → 签收”换成[我的材料]里的例子。保留用户验收测试的关键关系，做出故障恢复记录并标一处可能失败的地方。

For acceptance and recovery, adapt “Clerk → Receive → Sign-off” to [my material]. Show how UAT works in the new case. Produce this evidence — recovery log. Mark one possible failure.

**高阶 · Advanced**　作为产品技术负责人，审查[我的故障恢复记录]中的用户验收测试。已知“技术通过不能回答流程是否好用”。让实际收货岗位独立录入一次部分到货。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a product engineer, review UAT in [my recovery log]. Use this criterion — Technical tests cannot establish workflow fit. Ask a receiver to record a partial receipt unassisted. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　技术通过不能回答流程是否好用。

Technical tests cannot establish workflow fit.

[↑ 66.17](#66-17) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-1a"></a>

### 恢复点目标 · Recovery point objective

[66.17　验收与恢复 · Acceptance and recovery](project-66.md#s17)　·　`x40-1a`

期望恢复到中断前多近的数据状态。<br>
How recent restored data should be relative to a disruption.

![恢复点目标 · Recovery point objective](figures/x40-1a.png)

**初阶 · Beginner**　交付多团队共享排期工具。以验收与恢复为例，用两句话对比“恢复点目标 / 恢复时间目标”。哪一处体现恢复点目标？

Deliver a multi-team scheduling service. Contrast “Recovery point objective / Recovery time objective” in acceptance and recovery in two sentences. Point to recovery point objective.

**中阶 · Intermediate**　为验收与恢复做一份故障恢复记录。把[我的材料]按“恢复点目标 / 恢复时间目标”分列，标出需要同时考虑两者的地方。

Produce this evidence for acceptance and recovery — recovery log. Sort [my material] under “Recovery point objective / Recovery time objective”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的故障恢复记录]。如果把“恢复点目标 / 恢复时间目标”混用，哪项判断会变？用一个边界例、一项可观察证据解释恢复点目标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my recovery log]. Which decision changes if “Recovery point objective / Recovery time objective” are confused? Give a borderline case, an observable test for recovery point objective and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　恢复点目标 / 恢复时间目标。数据新鲜程度与服务中断时长需要两条时间轴。

Recovery point objective / Recovery time objective. Data freshness and service interruption use different timelines.

[↑ 66.17](#66-17) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-1b"></a>

### 恢复时间目标 · Recovery time objective

[66.17　验收与恢复 · Acceptance and recovery](project-66.md#s17)　·　`x40-1b`

中断后希望在多长时间内恢复服务。<br>
Target interval for returning service after a disruption.

![恢复时间目标 · Recovery time objective](figures/x40-1b.png)

**初阶 · Beginner**　交付多团队共享排期工具。以验收与恢复为例，用两句话对比“恢复时间目标 / 恢复点目标”。哪一处体现恢复时间目标？

Deliver a multi-team scheduling service. Contrast “Recovery time objective / Recovery point objective” in acceptance and recovery in two sentences. Point to recovery time objective.

**中阶 · Intermediate**　为验收与恢复做一份故障恢复记录。把[我的材料]按“恢复时间目标 / 恢复点目标”分列，标出需要同时考虑两者的地方。

Produce this evidence for acceptance and recovery — recovery log. Sort [my material] under “Recovery time objective / Recovery point objective”. Flag a decision that needs both.

**高阶 · Advanced**　作为产品技术负责人复核[我的故障恢复记录]。如果把“恢复时间目标 / 恢复点目标”混用，哪项判断会变？用一个边界例、一项可观察证据解释恢复时间目标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my recovery log]. Which decision changes if “Recovery time objective / Recovery point objective” are confused? Give a borderline case, an observable test for recovery time objective and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　恢复时间目标 / 恢复点目标。数据新鲜程度与服务中断时长需要两条时间轴。

Recovery time objective / Recovery point objective. Data freshness and service interruption use different timelines.

[↑ 66.17](#66-17) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[66.17　验收与恢复 · Acceptance and recovery](project-66.md#s17)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“验收与恢复”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show post-incident review in a small example for acceptance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出故障恢复记录，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到验收与恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — recovery log. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for acceptance and recovery?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的故障恢复记录]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my recovery log] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 66.17](#66-17) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-08"></a>

### 恢复演练 · Recovery drill

[66.17　验收与恢复 · Acceptance and recovery](project-66.md#s17)　·　`40.08`

定期验证备份能否真正还原的过程。<br>
Periodically verifying that backups can actually be restored.

![恢复演练 · Recovery drill](figures/40-08.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“验收与恢复”这一步，用一个小例子说明恢复演练。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show recovery drill in a small example for acceptance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出故障恢复记录，标出恢复演练的依据。原练习是“根据隔离测试环境的还原记录核对完整性与耗时”。写出迁移到验收与恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — recovery log. Mark an example of recovery drill. Compare with the reference exercise “Review integrity and elapsed time in an isolated test restore log”. Which assumption changes for acceptance and recovery?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的故障恢复记录]。按“定期验证备份能否真正还原的过程”判断恢复演练是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my recovery log] for recovery drill. Apply this definition — Periodically verifying that backups can actually be restored. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　从未演练的备份可能在关键时刻无法读取。

Undrilled backups may fail to read at the critical moment.

[↑ 66.17](#66-17) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="66-18"></a>

## 66.18　续约与支持 · Renewal and support

**本节交付 · Deliverable**　取消原因分类 · cancellation reasons

[工单优先级 · Ticket priority](#33-11) · [升级路径 · Escalation path](#33-12) · [首解率 · First-contact resolution](#33-13) · [流失预警 · Churn signal](#33-14) · [反馈聚类 · Feedback clustering](#05-16)

<a id="33-11"></a>

### 工单优先级 · Ticket priority

[66.18　续约与支持 · Renewal and support](project-66.md#s18)　·　`33.11`

按影响范围和紧急度排定的处理顺序。<br>
Handling order set by impact and urgency.

![工单优先级 · Ticket priority](figures/33-11.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“续约与支持”这一步，用一个小例子说明工单优先级。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show ticket priority in a small example for renewal and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出取消原因分类，标出工单优先级的依据。原练习是“先标出影响多用户的故障再分派”。写出迁移到续约与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — cancellation reasons. Mark an example of ticket priority. Compare with the reference exercise “Flag multi-user outages first before assigning agents”. Which assumption changes for renewal and support?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的取消原因分类]。按“按影响范围和紧急度排定的处理顺序”判断工单优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cancellation reasons] for ticket priority. Apply this definition — Handling order set by impact and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均排队会让关键业务停摆等太久。

Even queuing leaves critical outages waiting too long.

[↑ 66.18](#66-18) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[66.18　续约与支持 · Renewal and support](project-66.md#s18)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“续约与支持”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show escalation path in a small example for renewal and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出取消原因分类，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到续约与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — cancellation reasons. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for renewal and support?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的取消原因分类]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cancellation reasons] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 66.18](#66-18) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-13"></a>

### 首解率 · First-contact resolution

[66.18　续约与支持 · Renewal and support](project-66.md#s18)　·　`33.13`

第一次联系即解决问题的比例。<br>
Share of issues solved at first contact.

![首解率 · First-contact resolution](figures/33-13.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“续约与支持”这一步，用一个小例子说明首解率。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show first-contact resolution in a small example for renewal and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出取消原因分类，标出首解率的依据。原练习是“每周统计各坐席的首解率并抽查录音”。写出迁移到续约与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — cancellation reasons. Mark an example of first-contact resolution. Compare with the reference exercise “Track weekly first-contact rates and sample calls”. Which assumption changes for renewal and support?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的取消原因分类]。按“第一次联系即解决问题的比例”判断首解率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cancellation reasons] for first-contact resolution. Apply this definition — Share of issues solved at first contact. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低首解率说明知识库或权限有缺口。

Low rates reveal gaps in knowledge base or permissions.

[↑ 66.18](#66-18) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-14"></a>

### 流失预警 · Churn signal

[66.18　续约与支持 · Renewal and support](project-66.md#s18)　·　`33.14`

提示客户可能不再续费的早期迹象。<br>
Early signs that a customer may not renew.

![流失预警 · Churn signal](figures/33-14.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“续约与支持”这一步，用一个小例子说明流失预警。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show churn signal in a small example for renewal and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出取消原因分类，标出流失预警的依据。原练习是“监控登录频率下降和工单增多两个指标”。写出迁移到续约与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — cancellation reasons. Mark an example of churn signal. Compare with the reference exercise “Watch for falling login frequency and rising ticket volume”. Which assumption changes for renewal and support?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的取消原因分类]。按“提示客户可能不再续费的早期迹象”判断流失预警是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cancellation reasons] for churn signal. Apply this definition — Early signs that a customer may not renew. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　等到合同到期才发现已来不及挽回。

Noticing at renewal is too late to save the account.

[↑ 66.18](#66-18) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-16"></a>

### 反馈聚类 · Feedback clustering

[66.18　续约与支持 · Renewal and support](project-66.md#s18)　·　`05.16`

把零散意见按主题归并成可行动类别。<br>
Merging scattered comments into actionable themes.

![反馈聚类 · Feedback clustering](figures/05-16.png)

**初阶 · Beginner**　交付多团队共享排期工具。在“续约与支持”这一步，用一个小例子说明反馈聚类。指出我能在成品中找到的线索。

Deliver a multi-team scheduling service. Show feedback clustering in a small example for renewal and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出取消原因分类，标出反馈聚类的依据。原练习是“用关键词把投诉分成支付卡顿和界面混乱”。写出迁移到续约与支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — cancellation reasons. Mark an example of feedback clustering. Compare with the reference exercise “Sort complaints into payment lag and UI confusion by keywords”. Which assumption changes for renewal and support?

**高阶 · Advanced**　请以产品技术负责人的视角审查[我的取消原因分类]。按“把零散意见按主题归并成可行动类别”判断反馈聚类是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a product engineer, review [my cancellation reasons] for feedback clustering. Apply this definition — Merging scattered comments into actionable themes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　逐条处理会淹没在噪音里抓不住重点。

Handling one by one drowns in noise and misses priorities.

[↑ 66.18](#66-18) · [项目 · Project](project-66.md) · [总目录 · All studios](PROJECTS.md)

[66　SaaS 产品开发 · SaaS products](project-66.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p66)

[66.01–66.18](cards-66-1.md)
