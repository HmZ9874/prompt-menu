<a id="start"></a>

# 70　企业数字化系统 · Enterprise systems

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C627　中小企业 ERP 上线 · Small-business ERP rollout](prompts/cases-08.md#c627)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-08.md#c627)

> 用[跨月退货]串起进销存和应付，逐步写对账点。
>
> Trace [return] across months, stock and payables. Mark reconciliation points.

**[C632　费用报销与审批平台 · Expense approval system](prompts/cases-08.md#c632)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-08.md#c632)

> 按[费用政策]写超标、重复票据与主管代审分支。
>
> Define excess, duplicate and delegate rules from [expense policy].

**[C635　企业内网门户与员工自助 · Employee self-service portal](prompts/cases-08.md#c635)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-08.md#c635)

> 按[员工角色]写自助入口排序和常见办事问句。
>
> Prioritize self-service links and questions for [staff roles].

**[C819　应付账款与付款复核 · Accounts payable review](prompts/cases-22.md#c819)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-22.md#c819)

> 按[采购单、收货单、发票]列三单差异和待确认项。
>
> Reconcile [order, receipt and invoice] and flag exceptions.

**[C1165　飞书多维表格项目台账 · Feishu project tracker](prompts/cases-47.md#c1165)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1165)

> 用[岗位分工]写飞书多维表格的关联、可见范围和提醒条件。
>
> Specify Feishu relations, visibility and alerts from [roles].

**[C1167　钉钉审批流程改造 · DingTalk approvals](prompts/cases-47.md#c1167)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1167)

> 根据[钉钉审批规则]描述条件分支、代审和退回路径。
>
> Describe branching, delegation and returns for [DingTalk rules].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**把纸面采购转成可追踪的审批流程 · Turn purchasing forms into a traceable workflow**

17 个小分区 · units　/　68 张图解卡 · illustrated cards　/　[70.01–70.17](cards-70-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　准备一笔含两项物料的虚构申请，画申请、核准、收货和对账四个岗位。<br>
   Prepare a two-item request and map requester, approver, receiver and reconciler.

2. **试作 · Prototype**　在沙盒中打通申请号、订单号与收货记录，先跑部分到货，再补齐。<br>
   Link request, order and receipt IDs in a sandbox. Receive part first and then the remainder.

3. **测试 · Test**　订 10 件，先收 6 件，再收 4 件。重复导入最后一张单，累计仍为 10。<br>
   Order 10, receive 6 then 4. Reimport the last receipt and verify the total stays 10.

4. **交付 · Deliver**　流程图、字段字典、授权矩阵、迁移差异表、试点签收与切回方案<br>
   process map, field dictionary, roles, migration differences, pilot sign-off and fallback

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想把纸面采购转成可追踪的审批流程。准备一笔含两项物料的虚构申请，画申请、核准、收货和对账四个岗位。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Turn purchasing forms into a traceable workflow. Prepare a two-item request and map requester, approver, receiver and reconciler. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，在沙盒中打通申请号、订单号与收货记录，先跑部分到货，再补齐。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Link request, order and receipt IDs in a sandbox. Receive part first and then the remainder. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是业务分析师，请复核[试作与原始记录]。订 10 件，先收 6 件，再收 4 件。重复导入最后一张单，累计仍为 10。再考虑一个变化——收货单 B 被导入两遍。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括流程图、字段字典、授权矩阵、迁移差异表、试点签收与切回方案。

Act as a business analyst. Review [prototype and raw notes]. Order 10, receive 6 then 4. Reimport the last receipt and verify the total stays 10. Add a stress case — Receipt B is imported twice. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review process map, field dictionary, roles, migration differences, pilot sign-off and fallback.

**专业判断 · Professional reasoning**　相同数量也可能来自不同批次。以单号和行号核对，才不会漏记正常分批到货。

Different deliveries can have equal quantities. Receipt and line IDs protect legitimate splits.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　收货单 B 被导入两遍 · Receipt B is imported twice

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

订单 10，A 收 6，B 收 4，再导入 B 后仍收 10。第一批只匹配 6。

Order 10. Receive 6 on A and 4 on B. Replay B for a total of 10. Match only 6 on the first receipt.

**为什么 · Why**　相同数量也可能来自不同批次。以单号和行号核对，才不会漏记正常分批到货。 · Different deliveries can have equal quantities. Receipt and line IDs protect legitimate splits.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [麻省理工斯隆学院 IT 与业务转型 · MIT Sloan IT and Business Transformation](https://ocw.mit.edu/courses/15-598-it-and-business-transformation-spring-2003/pages/readings/)
- [麻省理工学院 · 项目管理课表 / MIT · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)
- [宾夕法尼亚大学沃顿商学院 · 财务会计导论 / Wharton, University of Pennsylvania · Financial accounting](https://www.coursera.org/learn/wharton-accounting/)

从流程再造案例找出重复录入，再按项目管理课标依赖。每取消一个人工环节，都写清由谁接手原来的核对责任。

Find duplicate entry in transformation cases and map dependencies. For every manual step removed, assign its old verification duty.

**[P70](PROJECT-RESEARCH.md#p70)** · [ERPBench: A State-Grounded Evaluation Paradigm for Computer-Use Agents in Enterprise Software](https://arxiv.org/abs/2609.17885) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2609.17885)

ERPBench 将企业任务的结果追到持久业务状态。完成一次审批后核对关联单据和汇总，模拟企业记录不能证明真实内控有效。

ERPBench checks persistent business state. After approval, inspect linked records and totals. Simulated records cannot establish real control effectiveness.

**对读 · Compare**　[R21 协作痕迹 · Collaboration traces](STUDIO-RESEARCH.md#r21)　·　[R53 财表与规则 · Financial rules](STUDIO-RESEARCH.md#r53)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[70.01 现状调研 · Current process](#s01) · [70.02 职责与审批 · Approval roles](#s02) · [70.03 流程图 · Process modelling](#s03) · [70.04 主数据与编码 · Reference data](#s04) · [70.05 采购申请 · Purchase request](#s05) · [70.06 供应商与交期 · Vendors and delivery](#s06) · [70.07 收货与验收 · Receipt and acceptance](#s07) · [70.08 发票与付款 · Invoice and payment](#s08) · [70.09 例外队列 · Exception queue](#s09) · [70.10 权限与日志 · Permissions and logs](#s10) · [70.11 接口与重复提交 · Integration and duplicates](#s11) · [70.12 历史数据迁移 · Data migration](#s12) · [70.13 运营报表 · Operations reporting](#s13) · [70.14 用户走查 · User walkthrough](#s14) · [70.15 新旧系统核对 · Dual operation](#s15) · [70.16 培训与切换 · Training and cutover](#s16) · [70.17 恢复与追踪 · Recovery and tracking](#s17)

<a id="s01"></a>

### 70.01　现状调研 · Current process

**作业 · Evidence**　纸单流转图 · paper trail

用“触点清单”完成纸单流转图，再用“工作规程”指出一处需要复查的决定。

Use touchpoint inventory to produce this evidence — paper trail. Use work procedure to flag one decision for review.

[触点清单 · Touchpoint inventory](cards-70-1.md#37-02)　·　[服务蓝图 · Service blueprint](cards-70-1.md#x37-2b)　·　[工作规程 · Work procedure](cards-70-1.md#23-12)

<a id="s02"></a>

### 70.02　职责与审批 · Approval roles

**作业 · Evidence**　四岗权限表 · role matrix

用“RACI矩阵”完成四岗权限表，再用“权限清单”指出一处需要复查的决定。

Use RACI matrix to produce this evidence — role matrix. Use access list to flag one decision for review.

[RACI矩阵 · RACI matrix](cards-70-1.md#21-06)　·　[决策权边界 · Decision authority](cards-70-1.md#22-09)　·　[权限清单 · Access list](cards-70-1.md#03-08)

<a id="s03"></a>

### 70.03　流程图 · Process modelling

**作业 · Evidence**　审批分支图 · approval branches

用“业务流程模型与标记法”完成审批分支图，再用“交接协议”指出一处需要复查的决定。

Use BPMN to produce this evidence — approval branches. Use handoff protocol to flag one decision for review.

[业务流程模型与标记法 · BPMN](cards-70-1.md#t70-02)　·　[触发器 · Trigger](cards-70-1.md#11-02)　·　[人工确认 · Human approval](cards-70-1.md#11-09)　·　[交接协议 · Handoff protocol](cards-70-1.md#11-10)

<a id="s04"></a>

### 70.04　主数据与编码 · Reference data

**作业 · Evidence**　物料编码对照 · item code map

用“主数据”完成物料编码对照，再用“资质核查”指出一处需要复查的决定。

Use master data to produce this evidence — item code map. Use qualification check to flag one decision for review.

[主数据 · Master data](cards-70-1.md#t70-01)　·　[字段映射 · Field mapping](cards-70-1.md#10-04)　·　[受控词表 · Controlled vocabulary](cards-70-1.md#10-12)　·　[技术规格书 · Technical specification](cards-70-1.md#36-01)　·　[资质核查 · Qualification check](cards-70-1.md#36-02)

<a id="s05"></a>

### 70.05　采购申请 · Purchase request

**作业 · Evidence**　超额申请反馈 · over-budget response

用“必填字段”完成超额申请反馈，再用“预算差异”指出一处需要复查的决定。

Use required field to produce this evidence — over-budget response. Use budget variance to flag one decision for review.

[必填字段 · Required field](cards-70-1.md#55-04)　·　[字段级校验 · Field-level validation](cards-70-1.md#37-06)　·　[内联校验 · Inline validation](cards-70-1.md#x37-6a)　·　[提交后校验 · Post-submission validation](cards-70-1.md#x37-6b)　·　[预算差异 · Budget variance](cards-70-1.md#53-07)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 70.06　供应商与交期 · Vendors and delivery

**作业 · Evidence**　交货计划 · receiving schedule

用“到岸成本”完成交货计划，再用“双源策略”指出一处需要复查的决定。

Use landed cost to produce this evidence — receiving schedule. Use dual sourcing to flag one decision for review.

[到岸成本 · Landed cost](cards-70-1.md#36-03)　·　[交货承诺 · Delivery commitment](cards-70-1.md#36-04)　·　[时效承诺 · Service level](cards-70-1.md#36-10)　·　[双源策略 · Dual sourcing](cards-70-1.md#36-11)

<a id="s07"></a>

### 70.07　收货与验收 · Receipt and acceptance

**作业 · Evidence**　部分到货明细 · partial receipts

用“账实差异”完成部分到货明细，再用“验收签字”指出一处需要复查的决定。

Use book-to-stock variance to produce this evidence — partial receipts. Use acceptance sign-off to flag one decision for review.

[账实差异 · Book-to-stock variance](cards-70-1.md#36-07)　·　[首件检验 · First article inspection](cards-70-1.md#42-05)　·　[批次追溯 · Lot traceability](cards-70-1.md#42-11)　·　[验收签字 · Acceptance sign-off](cards-70-1.md#60-09)

<a id="s08"></a>

### 70.08　发票与付款 · Invoice and payment

**作业 · Evidence**　未匹配发票清单 · unmatched invoices

用“三单匹配”完成未匹配发票清单，再用“审计底稿”指出一处需要复查的决定。

Use three-way matching to produce this evidence — unmatched invoices. Use audit working paper to flag one decision for review.

[三单匹配 · Three-way matching](cards-70-1.md#t70-03)　·　[原始凭证 · Source document](cards-70-1.md#53-01)　·　[勾稽关系 · Cross-check relationship](cards-70-1.md#53-05)　·　[内控缺陷 · Control deficiency](cards-70-1.md#53-11)　·　[审计底稿 · Audit working paper](cards-70-1.md#53-12)

<a id="s09"></a>

### 70.09　例外队列 · Exception queue

**作业 · Evidence**　异常归属表 · exception owners

用“人工复核队列”完成异常归属表，再用“升级路径”指出一处需要复查的决定。

Use human review queue to produce this evidence — exception owners. Use escalation path to flag one decision for review.

[人工复核队列 · Human review queue](cards-70-1.md#t87-01)　·　[异常分流 · Exception routing](cards-70-1.md#t87-04)　·　[工单优先级 · Ticket priority](cards-70-1.md#33-11)　·　[升级路径 · Escalation path](cards-70-1.md#33-12)

<a id="s10"></a>

### 70.10　权限与日志 · Permissions and logs

**作业 · Evidence**　审批追踪页 · approval history

用“角色访问控制”完成审批追踪页，再用“二次确认”指出一处需要复查的决定。

Use RBAC to produce this evidence — approval history. Use secondary verification to flag one decision for review.

[角色访问控制 · RBAC](cards-70-1.md#t61-26)　·　[身份验证 · Authentication](cards-70-1.md#x40-2a)　·　[授权 · Authorization](cards-70-1.md#x40-2b)　·　[日志 · Log](cards-70-1.md#x40-3a)　·　[最小权限 · Least privilege](cards-70-1.md#40-10)　·　[二次确认 · Secondary verification](cards-70-1.md#40-13)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 70.11　接口与重复提交 · Integration and duplicates

**作业 · Evidence**　重放导入结果 · import replay

用“接口端点”完成重放导入结果，再用“幂等性”指出一处需要复查的决定。

Use API endpoint to produce this evidence — import replay. Use idempotency to flag one decision for review.

[接口端点 · API endpoint](cards-70-1.md#t61-23)　·　[幂等性 · Idempotency](cards-70-1.md#06-04)　·　[契约测试 · Contract test](cards-70-1.md#06-14)　·　[幂等性 · Idempotency](cards-70-1.md#11-11)

<a id="s12"></a>

### 70.12　历史数据迁移 · Data migration

**作业 · Evidence**　迁移差异清单 · migration diff

用“数据迁移”完成迁移差异清单，再用“差异清单”指出一处需要复查的决定。

Use schema migration to produce this evidence — migration diff. Use delta list to flag one decision for review.

[数据迁移 · Schema migration](cards-70-1.md#t61-24)　·　[外键约束 · Foreign key constraint](cards-70-1.md#06-08)　·　[脏数据标记 · Dirty flag](cards-70-1.md#06-15)　·　[差异清单 · Delta list](cards-70-1.md#10-03)

<a id="s13"></a>

### 70.13　运营报表 · Operations reporting

**作业 · Evidence**　未结订单报表 · open orders

用“数据血缘”完成未结订单报表，再用“指标口径”指出一处需要复查的决定。

Use data lineage to produce this evidence — open orders. Use metric definition to flag one decision for review.

[数据血缘 · Data lineage](cards-70-1.md#t88-01)　·　[数据粒度 · Data grain](cards-70-1.md#t88-02)　·　[下钻 · Drill-down](cards-70-1.md#t88-05)　·　[指标口径 · Metric definition](cards-70-1.md#38-01)

<a id="s14"></a>

### 70.14　用户走查 · User walkthrough

**作业 · Evidence**　岗位验收签注 · user sign-off notes

用“用户验收测试”完成岗位验收签注，再用“端到端测试”指出一处需要复查的决定。

Use UAT to produce this evidence — user sign-off notes. Use end-to-end test to flag one decision for review.

[用户验收测试 · UAT](cards-70-1.md#t70-04)　·　[验收标准 · Acceptance criteria](cards-70-1.md#21-12)　·　[端到端测试 · End-to-end test](cards-70-1.md#o16-68)

<a id="s15"></a>

### 70.15　新旧系统核对 · Dual operation

**作业 · Evidence**　并行期差额表 · parallel run differences

用“并行运行”完成并行期差额表，再用“勾稽关系”指出一处需要复查的决定。

Use parallel run to produce this evidence — parallel run differences. Use cross-check relationship to flag one decision for review.

[并行运行 · Parallel run](cards-70-1.md#t70-05)　·　[空跑 · Dry run](cards-70-1.md#t87-03)　·　[勾稽关系 · Cross-check relationship](cards-70-1.md#53-05)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 70.16　培训与切换 · Training and cutover

**作业 · Evidence**　切换责任表 · cutover owners

用“切换窗口”完成切换责任表，再用“交接清单”指出一处需要复查的决定。

Use cutover window to produce this evidence — cutover owners. Use handover checklist to flag one decision for review.

[切换窗口 · Cutover window](cards-70-1.md#t70-06)　·　[迁移窗口 · Migration window](cards-70-1.md#05-17)　·　[培训记录 · Training record](cards-70-1.md#54-11)　·　[交接清单 · Handover checklist](cards-70-1.md#20-14)

<a id="s17"></a>

### 70.17　恢复与追踪 · Recovery and tracking

**作业 · Evidence**　回退后核对表 · post-rollback checks

用“事后复盘”完成回退后核对表，再用“经验教训库”指出一处需要复查的决定。

Use post-incident review to produce this evidence — post-rollback checks. Use lessons learned repository to flag one decision for review.

[事后复盘 · Post-incident review](cards-70-1.md#40-07)　·　[恢复演练 · Recovery drill](cards-70-1.md#40-08)　·　[恢复验证 · Restore verification](cards-70-1.md#t86-04)　·　[经验教训库 · Lessons learned repository](cards-70-1.md#21-13)

## 交付前 · Before handover

请另一人只看交付包，重做“收货单 B 被导入两遍”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Receipt B is imported twice”. Record observations, unresolved risks, owners and next review date.

[69　个人知识库搭建 · Personal knowledge base](project-69.md) · [71　电商独立站搭建 · E-commerce storefronts](project-71.md)　·　[总目录 · Projects](PROJECTS.md)
