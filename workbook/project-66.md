<a id="start"></a>

# 66　SaaS 产品开发 · SaaS products

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C599　多租户软件隔离与迁移 · Tenant lifecycle management](prompts/cases-05.md#c599)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c599)

> 按[虚构租户清单]写开通、限额、迁出与数据可见范围的验收用例。
>
> Write onboarding, quota, exit and visibility checks for [mock tenants].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**交付多团队共享排期工具 · Deliver a multi-team scheduling service**

18 个小分区 · units　/　78 张图解卡 · illustrated cards　/　[66.01–66.18](cards-66-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　用甲乙两个虚构团队，各建一份叫“周会”的活动，先标所有者。<br>
   Give two fictional teams identically named meetings. Mark ownership.

2. **试作 · Prototype**　打通注册、建团队、邀请、排期和只读成员。订阅使用测试事件。<br>
   Connect signup, workspace creation, invites, scheduling and viewer access. Use simulated billing events.

3. **测试 · Test**　两队的导出互不混入。重复收到同一续订记录只能记一次，取消后按约定保留导出。<br>
   Keep exports separate. Apply a duplicate renewal once and preserve the agreed export window after cancellation.

4. **交付 · Deliver**　试用环境、套餐权益表、租户检查记录、导出与退出指南和维护台账<br>
   trial workspace, entitlements, tenancy checks, exit guide and operations log

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想交付多团队共享排期工具。用甲乙两个虚构团队，各建一份叫“周会”的活动，先标所有者。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Deliver a multi-team scheduling service. Give two fictional teams identically named meetings. Mark ownership. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，打通注册、建团队、邀请、排期和只读成员。订阅使用测试事件。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Connect signup, workspace creation, invites, scheduling and viewer access. Use simulated billing events. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是产品技术负责人，请复核[试作与原始记录]。两队的导出互不混入。重复收到同一续订记录只能记一次，取消后按约定保留导出。再考虑一个变化——两个团队都创建周会并收到重复测试事件。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括试用环境、套餐权益表、租户检查记录、导出与退出指南和维护台账。

Act as a product engineer. Review [prototype and raw notes]. Keep exports separate. Apply a duplicate renewal once and preserve the agreed export window after cancellation. Add a stress case — Both teams name a meeting Weekly and receive duplicate test events. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review trial workspace, entitlements, tenancy checks, exit guide and operations log.

**专业判断 · Professional reasoning**　显示名可能重复。团队范围决定可见数据，事件编号决定一次操作是否已处理。

Display names repeat. Team scope governs visibility and event IDs govern replay.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　两个团队都创建周会并收到重复测试事件 · Both teams name a meeting Weekly and receive duplicate test events

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

甲导出只含甲的一条周会，乙无变化。重复事件只入账一次。

Export one A meeting. Leave B unchanged and post the event once.

**为什么 · Why**　显示名可能重复。团队范围决定可见数据，事件编号决定一次操作是否已处理。 · Display names repeat. Team scope governs visibility and event IDs govern replay.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [加州大学伯克利分校 CS169A · UC Berkeley CS169A](https://cs169.org/fa26/)
- [麻省理工斯隆管理学院 · 创业课程作业 / MIT Sloan · Venture assignments](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

把敏捷模块化开发与创业课的目标客户假设相连。先做一个团队的一条业务，再引入第二团队，测试隔离、续订与导出。

Connect modular agile delivery to customer assumptions. Complete one team workflow, then introduce another team and test separation, renewal and export.

**[P66](PROJECT-RESEARCH.md#p66)** · [E2E-SWE: Benchmarking LLMs on Building Working Codebases from Scratch](https://arxiv.org/abs/2609.38335) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2609.38335)

E2E-SWE 从自然语言规格检验整个代码库。将需求改写成外部可核的行为，换实现后重跑。通过功能检查不能证明商业模式成立。

E2E-SWE tests whole repositories against written specifications. Specify observable behaviours and rerun them across implementations. Functional coverage cannot validate revenue.

**对读 · Compare**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R05 平均值的盲点 · Heterogeneous outcomes](STUDIO-RESEARCH.md#r05)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[66.01 客户与替代方案 · Customers and alternatives](#s01) · [66.02 排期模型 · Scheduling model](#s02) · [66.03 租户边界 · Tenant boundaries](#s03) · [66.04 团队、角色与邀请 · Teams and invitations](#s04) · [66.05 任务看板 · Task board](#s05) · [66.06 字段约束与冲突 · Constraints and conflicts](#s06) · [66.07 协作与通知 · Collaboration and alerts](#s07) · [66.08 导入与接口 · Imports and APIs](#s08) · [66.09 套餐与试用 · Plans and trials](#s09) · [66.10 订阅变更 · Subscription changes](#s10) · [66.11 对账与退款 · Reconciliation and refunds](#s11) · [66.12 产品分析 · Product analytics](#s12) · [66.13 租户导出与注销 · Export and closure](#s13) · [66.14 可用性与响应 · Availability and response](#s14) · [66.15 容量成本 · Capacity costs](#s15) · [66.16 上线与功能开关 · Release and flags](#s16) · [66.17 验收与恢复 · Acceptance and recovery](#s17) · [66.18 续约与支持 · Renewal and support](#s18)

<a id="s01"></a>

### 66.01　客户与替代方案 · Customers and alternatives

**作业 · Evidence**　两类团队访谈记录 · team interviews

用“理想客户画像（ICP）”完成两类团队访谈记录，再用“痛点确认”指出一处需要复查的决定。

Use ideal customer profile to produce this evidence — team interviews. Use pain confirmation to flag one decision for review.

[理想客户画像（ICP） · Ideal customer profile](cards-66-1.md#05-03)　·　[直接竞品 · Direct competitor](cards-66-1.md#x05-2a)　·　[间接竞品 · Indirect competitor](cards-66-1.md#x05-2b)　·　[痛点确认 · Pain confirmation](cards-66-1.md#33-03)

<a id="s02"></a>

### 66.02　排期模型 · Scheduling model

**作业 · Evidence**　时间冲突样本 · time conflict

用“约束满足”完成时间冲突样本，再用“资源冲突”指出一处需要复查的决定。

Use constraint satisfaction to produce this evidence — time conflict. Use resource conflict to flag one decision for review.

[约束满足 · Constraint satisfaction](cards-66-1.md#38-12)　·　[前置任务 · Predecessor task](cards-66-1.md#21-03)　·　[总浮动时间 · Total float](cards-66-1.md#21-04)　·　[资源冲突 · Resource conflict](cards-66-1.md#21-05)

<a id="s03"></a>

### 66.03　租户边界 · Tenant boundaries

**作业 · Evidence**　同名会议隔离证明 · isolation check

用“租户”完成同名会议隔离证明，再用“最小权限”指出一处需要复查的决定。

Use tenant to produce this evidence — isolation check. Use least privilege to flag one decision for review.

[租户 · Tenant](cards-66-1.md#t66-01)　·　[租户隔离 · Tenant isolation](cards-66-1.md#t66-02)　·　[角色访问控制 · RBAC](cards-66-1.md#t61-26)　·　[最小权限 · Least privilege](cards-66-1.md#40-10)

<a id="s04"></a>

### 66.04　团队、角色与邀请 · Teams and invitations

**作业 · Evidence**　邀请撤回记录 · revocation trace

用“身份验证”完成邀请撤回记录，再用“接口人”指出一处需要复查的决定。

Use authentication to produce this evidence — revocation trace. Use liaison to flag one decision for review.

[身份验证 · Authentication](cards-66-1.md#x40-2a)　·　[授权 · Authorization](cards-66-1.md#x40-2b)　·　[多因素认证 · MFA](cards-66-1.md#40-09)　·　[权限清单 · Access list](cards-66-1.md#03-08)　·　[接口人 · Liaison](cards-66-1.md#03-11)

<a id="s05"></a>

### 66.05　任务看板 · Task board

**作业 · Evidence**　只读看板截图 · read-only board

用“关键用户路径”完成只读看板截图，再用“组件变体”指出一处需要复查的决定。

Use critical user journey to produce this evidence — read-only board. Use component variant to flag one decision for review.

[关键用户路径 · Critical user journey](cards-66-1.md#37-03)　·　[用户仪表盘 · User dashboard](cards-66-1.md#x37-7b)　·　[空状态 · Empty state](cards-66-1.md#37-08)　·　[新手引导 · Onboarding tour](cards-66-1.md#x37-8b)　·　[组件变体 · Component variant](cards-66-1.md#37-10)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 66.06　字段约束与冲突 · Constraints and conflicts

**作业 · Evidence**　两人同改时序图 · concurrent edit trace

用“乐观锁”完成两人同改时序图，再用“冲突解决”指出一处需要复查的决定。

Use optimistic locking to produce this evidence — concurrent edit trace. Use conflict resolution to flag one decision for review.

[乐观锁 · Optimistic locking](cards-66-1.md#x06-4a)　·　[悲观锁 · Pessimistic locking](cards-66-1.md#x06-4b)　·　[外键约束 · Foreign key constraint](cards-66-1.md#06-08)　·　[关联基数 · Join cardinality](cards-66-1.md#06-09)　·　[冲突解决 · Conflict resolution](cards-66-1.md#t62-06)

<a id="s07"></a>

### 66.07　协作与通知 · Collaboration and alerts

**作业 · Evidence**　重复提醒去重表 · reminder deduplication

用“定时触发”完成重复提醒去重表，再用“推送通知”指出一处需要复查的决定。

Use scheduled trigger to produce this evidence — reminder deduplication. Use push notification to flag one decision for review.

[定时触发 · Scheduled trigger](cards-66-1.md#x11-2a)　·　[事件触发 · Event trigger](cards-66-1.md#x11-2b)　·　[队列 · Queue](cards-66-1.md#11-03)　·　[推送通知 · Push notification](cards-66-1.md#t62-07)

<a id="s08"></a>

### 66.08　导入与接口 · Imports and APIs

**作业 · Evidence**　跨版导入样本 · versioned import

用“接口端点”完成跨版导入样本，再用“向后兼容”指出一处需要复查的决定。

Use API endpoint to produce this evidence — versioned import. Use backward compatibility to flag one decision for review.

[接口端点 · API endpoint](cards-66-1.md#t61-23)　·　[数据迁移 · Schema migration](cards-66-1.md#t61-24)　·　[契约测试 · Contract test](cards-66-1.md#06-14)　·　[脏数据标记 · Dirty flag](cards-66-1.md#06-15)　·　[向后兼容 · Backward compatibility](cards-66-1.md#06-17)

<a id="s09"></a>

### 66.09　套餐与试用 · Plans and trials

**作业 · Evidence**　套餐能力清单 · entitlement list

用“套餐权益”完成套餐能力清单，再用“会员权益”指出一处需要复查的决定。

Use entitlement to produce this evidence — entitlement list. Use member perk to flag one decision for review.

[套餐权益 · Entitlement](cards-66-1.md#t66-03)　·　[价格锚点 · Price anchor](cards-66-1.md#05-08)　·　[会员权益 · Member perk](cards-66-1.md#31-11)

<a id="s10"></a>

### 66.10　订阅变更 · Subscription changes

**作业 · Evidence**　月中变更试算 · mid-month calculation

用“按比例计费”完成月中变更试算，再用“幂等性”指出一处需要复查的决定。

Use proration to produce this evidence — mid-month calculation. Use idempotency to flag one decision for review.

[按比例计费 · Proration](cards-66-1.md#t66-04)　·　[支付回调 · Webhook notification](cards-66-1.md#t61-27)　·　[幂等性 · Idempotency](cards-66-1.md#11-11)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 66.11　对账与退款 · Reconciliation and refunds

**作业 · Evidence**　重复退款核对 · refund reconciliation

用“部分退款”完成重复退款核对，再用“勾稽关系”指出一处需要复查的决定。

Use partial refund to produce this evidence — refund reconciliation. Use cross-check relationship to flag one decision for review.

[部分退款 · Partial refund](cards-66-1.md#t71-04)　·　[银行对账单 · Bank statement](cards-66-1.md#53-03)　·　[未达账项 · Outstanding item](cards-66-1.md#53-04)　·　[勾稽关系 · Cross-check relationship](cards-66-1.md#53-05)

<a id="s12"></a>

### 66.12　产品分析 · Product analytics

**作业 · Evidence**　续订分组表 · renewal cohorts

用“月度经常性收入”完成续订分组表，再用“流失漏斗”指出一处需要复查的决定。

Use MRR to produce this evidence — renewal cohorts. Use churn funnel to flag one decision for review.

[月度经常性收入 · MRR](cards-66-1.md#t66-05)　·　[客户流失率 · Customer churn rate](cards-66-1.md#t66-06)　·　[指标口径 · Metric definition](cards-66-1.md#38-01)　·　[同期群 · Cohort](cards-66-1.md#38-07)　·　[客户生命周期价值 · Customer lifetime value](cards-66-1.md#38-08)　·　[流失漏斗 · Churn funnel](cards-66-1.md#05-15)

<a id="s13"></a>

### 66.13　租户导出与注销 · Export and closure

**作业 · Evidence**　单团队导出样本 · one-team export

用“数据最小化”完成单团队导出样本，再用“敏感字段遮蔽”指出一处需要复查的决定。

Use data minimization to produce this evidence — one-team export. Use sensitive field masking to flag one decision for review.

[数据最小化 · Data minimization](cards-66-1.md#40-12)　·　[二次确认 · Secondary verification](cards-66-1.md#40-13)　·　[数据流图 · Data flow diagram](cards-66-1.md#54-09)　·　[敏感字段遮蔽 · Sensitive field masking](cards-66-1.md#10-08)

<a id="s14"></a>

### 66.14　可用性与响应 · Availability and response

**作业 · Evidence**　服务目标与告警表 · service targets

用“服务等级目标”完成服务目标与告警表，再用“指标”指出一处需要复查的决定。

Use SLO to produce this evidence — service targets. Use metric to flag one decision for review.

[服务等级目标 · SLO](cards-66-1.md#t66-07)　·　[告警阈值 · Alert threshold](cards-66-1.md#40-05)　·　[日志 · Log](cards-66-1.md#x40-3a)　·　[指标 · Metric](cards-66-1.md#x40-3b)

<a id="s15"></a>

### 66.15　容量成本 · Capacity costs

**作业 · Evidence**　每团队资源成本 · cost per team

用“单位经济模型”完成每团队资源成本，再用“预留实例”指出一处需要复查的决定。

Use unit economics model to produce this evidence — cost per team. Use reserved instance to flag one decision for review.

[单位经济模型 · Unit economics model](cards-66-1.md#05-04)　·　[边际贡献 · Contribution margin](cards-66-1.md#05-07)　·　[预留实例 · Reserved instance](cards-66-1.md#40-06)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 66.16　上线与功能开关 · Release and flags

**作业 · Evidence**　开关关闭验证 · flag-off test

用“镜像构建”完成开关关闭验证，再用“功能开关”指出一处需要复查的决定。

Use image build to produce this evidence — flag-off test. Use feature flag to flag one decision for review.

[镜像构建 · Image build](cards-66-1.md#40-02)　·　[流水线门禁 · Pipeline gate](cards-66-1.md#40-03)　·　[依赖锁定 · Dependency lock](cards-66-1.md#40-11)　·　[持续部署 · Continuous deployment](cards-66-1.md#t61-31)　·　[功能开关 · Feature flag](cards-66-1.md#t61-37)

<a id="s17"></a>

### 66.17　验收与恢复 · Acceptance and recovery

**作业 · Evidence**　故障恢复记录 · recovery log

用“用户验收测试”完成故障恢复记录，再用“恢复演练”指出一处需要复查的决定。

Use UAT to produce this evidence — recovery log. Use recovery drill to flag one decision for review.

[用户验收测试 · UAT](cards-66-1.md#t70-04)　·　[恢复点目标 · Recovery point objective](cards-66-1.md#x40-1a)　·　[恢复时间目标 · Recovery time objective](cards-66-1.md#x40-1b)　·　[事后复盘 · Post-incident review](cards-66-1.md#40-07)　·　[恢复演练 · Recovery drill](cards-66-1.md#40-08)

<a id="s18"></a>

### 66.18　续约与支持 · Renewal and support

**作业 · Evidence**　取消原因分类 · cancellation reasons

用“工单优先级”完成取消原因分类，再用“反馈聚类”指出一处需要复查的决定。

Use ticket priority to produce this evidence — cancellation reasons. Use feedback clustering to flag one decision for review.

[工单优先级 · Ticket priority](cards-66-1.md#33-11)　·　[升级路径 · Escalation path](cards-66-1.md#33-12)　·　[首解率 · First-contact resolution](cards-66-1.md#33-13)　·　[流失预警 · Churn signal](cards-66-1.md#33-14)　·　[反馈聚类 · Feedback clustering](cards-66-1.md#05-16)

## 交付前 · Before handover

请另一人只看交付包，重做“两个团队都创建周会并收到重复测试事件”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Both teams name a meeting Weekly and receive duplicate test events”. Record observations, unresolved risks, owners and next review date.

[65　AI 应用与智能体开发 · AI apps and agents](project-65.md) · [67　浏览器扩展与插件 · Browser extensions](project-67.md)　·　[总目录 · Projects](PROJECTS.md)
