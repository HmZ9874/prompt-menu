<a id="start"></a>

# 40　云服务、运维与数字安全 · Infrastructure, operations & digital safety　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](40.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**事件复盘 · Incident timeline**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![事件复盘 · Incident timeline — 10:05 · 10:22 · A 告警确认 · Acknowledged · B 恢复验证 · Verified · 确认告警比验证恢复早了 17 分钟。 · Acknowledgement precedes verification by 17 min.](figures/studio-40.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**哈佛大学 CS50 · Harvard CS50**　[网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。
Examine protection across accounts, data, systems and privacy.

**斯坦福大学图书馆 · Stanford Libraries**　[研究元数据教学指南 · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

用描述数据的信息支持发现、理解和长期保存。
Document data so others can discover, interpret and preserve them.

**课程分析 · Analysis**

账户保护确定谁能接触资料，元数据管理确定交接时如何辨认资料。只用模拟台账把权限和版本对应起来。
Protection concerns who can access a record. Metadata distinguishes versions at handover. Map permissions to versions in a mock ledger.

**课堂评议 · Critique**

只用脱敏台账和模拟记录，按业务需要核对权限。若负责人员离岗，谁能复核、撤销并确认交接？
Use sanitised registers and simulated records to review access against business needs. Who checks, revokes and confirms a handoff after a departure?

**两轮提交 · Two submissions**

1. 只写防护与诊断清单，先列安全的只读检查。
   Give a defensive diagnostic checklist starting with read-only checks.
2. 列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。
   List evidence, stop conditions and recovery checks without exposing credentials or changing systems.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 40.01 | [系统架构图与技术选型 · Architecture diagrams and trade-offs](#t40-01) | 旧系统必须保留 · Legacy dependency remains |
| 40.02 | [开发环境与容器配置 · Environments and containers](#t40-02) | 基础组件版本变化 · Base component changes |
| 40.03 | [持续集成与部署流水线 · CI/CD pipelines](#t40-03) | 一项必检未完成 · Required check pending |
| 40.04 | [域名、证书与上线核对 · Domains, certificates and launch checks](#t40-04) | 台账日期互相矛盾 · Inventory dates conflict |
| 40.05 | [日志、指标与告警 · Logs, metrics and alerts](#t40-05) | 短时尖峰后恢复 · Brief spike |
| 40.06 | [容量规划与云成本 · Capacity and cloud spending](#t40-06) | 实际用量低于承诺 · Usage below commitment |
| 40.07 | [事故响应与复盘 · Incident response and postmortems](#t40-07) | 告警先于记录时间 · Alert predates log |
| 40.08 | [备份、恢复与容灾演练 · Backup and recovery drills](#t40-08) | 演练记录缺少验收 · Drill lacks sign-off |
| 40.09 | [账号保护与多因素登录 · Account protection and MFA](#t40-09) | 恢复联系人已离职 · Recovery contact left |
| 40.10 | [权限清单与离职回收 · Access reviews and offboarding](#t40-10) | 临时授权到期 · Temporary grant expires |
| 40.11 | [安全更新与依赖维护 · Patching and dependency hygiene](#t40-11) | 依赖清单版本不一致 · Dependency lists differ |
| 40.12 | [隐私设置与个人数据管理 · Privacy settings and personal data](#t40-12) | 收集字段多于说明 · Excess data fields |
| 40.13 | [诈骗信息识别与求证 · Scam awareness and verification](#t40-13) | 确认前请求已撤回 · Request withdrawn |
| 40.14 | [家庭网络与设备排障 · Home network troubleshooting](#t40-14) | 状态页落后一次刷新 · Status page one refresh behind |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　Incident-Arena 用 20 个经过选择的应用情境研究智能体处理运维问题的可靠性。 **课堂应用与边界**　仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。
  - Incident-Arena examines operational reliability on 20 selected application scenarios. **Application and limits**　Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability.
- [R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　跨组织研究关注不同部门在安全意识教育中的差异，提醒读者留意汇总结果掩盖的变化。 **课堂应用与边界**　只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。
  - A cross-organisation study examines departmental differences in security awareness obscured by global summaries. **Application and limits**　Use anonymous group records to audit training coverage. Aggregates cannot label individuals.
- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　十个领域的专业人士构造文档问题，并保留至少两种模型出现实质错误的难例。 **课堂应用与边界**　提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。
  - Professionals in ten fields wrote document questions. Selection retained cases with substantive failures by at least two models. **Application and limits**　Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

---

<a id="t40-01"></a>

## 40.01　系统架构图与技术选型 · Architecture diagrams and trade-offs

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-01) · [Original EN](40.md#en-40-01)　/　[课程对读 · Courses](#courses)

**技术选型 · Technology selection**　为某项功能选定具体产品或服务。 Choosing a concrete product or service for a function.

![技术选型 · Technology selection — 为某项功能选定具体产品或服务。 Choosing a concrete product or service for a function.](figures/40-01.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“技术选型”检查旧系统必须支持的接口。
Examine protection across accounts, data, systems and privacy. For this exercise, use Technology selection to examine required legacy interface.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在方案文档中写明所选服务及替代理由 | 旧系统必须保留 | 旧系统必须支持的接口 |
| Record the chosen service and why alternatives were rejected | Legacy dependency remains | required legacy interface |

**初阶 · Beginner**

> 我在做「系统架构图与技术选型」。用一个虚构小例子教我什么是“技术选型”。在方案文档中写明所选服务及替代理由。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Architecture diagrams and trade-offs. Teach me “Technology selection” with a small fictional example. Record the chosen service and why alternatives were rejected. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「系统架构图与技术选型」的技术选型。A 版先这样做。在方案文档中写明所选服务及替代理由。B 版只改这个条件——旧系统必须保留。把变化与不变量分列。提交旧系统必须支持的接口。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Technology selection in Architecture diagrams and trade-offs. Version A — Record the chosen service and why alternatives were rejected. Change only this condition in B — Legacy dependency remains. Compare what changes and what holds. Document required legacy interface. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「系统架构图与技术选型」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查技术选型。在方案文档中写明所选服务及替代理由。先记录原判断，再引入情境“旧系统必须保留”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核旧系统必须支持的接口。解释取舍时考虑这一点——没有依据的选型会在迁移时暴露隐性限制。未实测的部分写成待验证假设。

> Review Architecture diagrams and trade-offs in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Technology selection. Record the chosen service and why alternatives were rejected. Record the initial decision before the change “Legacy dependency remains”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify required legacy interface. Justify your decision in light of this observation — Unjustified choices surface hidden limits during migration. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有依据的选型会在迁移时暴露隐性限制。
Unjustified choices surface hidden limits during migration.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“旧系统必须保留”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Legacy dependency remains”?


---

<a id="t40-02"></a>

## 40.02　开发环境与容器配置 · Environments and containers

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-02) · [Original EN](40.md#en-40-02)　/　[课程对读 · Courses](#courses)

**镜像构建 · Image build**　从源码生成可运行的容器文件。 Creating a runnable container file from source code.

![镜像构建 · Image build — 从源码生成可运行的容器文件。 Creating a runnable container file from source code.](figures/40-02.png)

**课程方法 · Course lens**　[斯坦福大学图书馆 · Stanford Libraries — 研究元数据教学指南 · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

用描述数据的信息支持发现、理解和长期保存。 本题用“镜像构建”检查基础版本与制品记录。
Document data so others can discover, interpret and preserve them. For this exercise, use Image build to examine base version and artefact record.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在示例构建记录中对比基础镜像是否锁定为同一版本 | 基础组件版本变化 | 基础版本与制品记录 |
| Check whether the sample build records pin the same base image version | Base component changes | base version and artefact record |

**初阶 · Beginner**

> 我在做「开发环境与容器配置」。用一个虚构小例子教我什么是“镜像构建”。在示例构建记录中对比基础镜像是否锁定为同一版本。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Environments and containers. Teach me “Image build” with a small fictional example. Check whether the sample build records pin the same base image version. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「开发环境与容器配置」的镜像构建。A 版先这样做。在示例构建记录中对比基础镜像是否锁定为同一版本。B 版只改这个条件——基础组件版本变化。把变化与不变量分列。提交基础版本与制品记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Image build in Environments and containers. Version A — Check whether the sample build records pin the same base image version. Change only this condition in B — Base component changes. Compare what changes and what holds. Document base version and artefact record. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「开发环境与容器配置」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查镜像构建。在示例构建记录中对比基础镜像是否锁定为同一版本。先记录原判断，再引入情境“基础组件版本变化”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核基础版本与制品记录。解释取舍时考虑这一点——基础镜像漂移会让同一代码在不同环境表现不一。未实测的部分写成待验证假设。

> Review Environments and containers in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Image build. Check whether the sample build records pin the same base image version. Record the initial decision before the change “Base component changes”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify base version and artefact record. Justify your decision in light of this observation — Base-image drift makes identical code behave differently across environments. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

基础镜像漂移会让同一代码在不同环境表现不一。
Base-image drift makes identical code behave differently across environments.

**方法借鉴 · Method transfer**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　/　[研究原文 · Source](https://arxiv.org/abs/2607.11192)

提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 哪一点也适用于“基础组件版本变化”的情境？
Submit answers with page evidence. A challenge set cannot estimate everyday error rates. Which part transfers to the variation “Base component changes”?


---

<a id="t40-03"></a>

## 40.03　持续集成与部署流水线 · CI/CD pipelines

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-03) · [Original EN](40.md#en-40-03)　/　[课程对读 · Courses](#courses)

**流水线门禁 · Pipeline gate**　阻止不合格构建进入下一步的检查点。 A checkpoint that blocks an unqualified build from advancing.

![流水线门禁 · Pipeline gate — 阻止不合格构建进入下一步的检查点。 A checkpoint that blocks an unqualified build from advancing.](figures/40-03.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“流水线门禁”检查尚未完成的必检项目。
Examine protection across accounts, data, systems and privacy. For this exercise, use Pipeline gate to examine pending required check.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把失败测试设为阻断合并的强制条件 | 一项必检未完成 | 尚未完成的必检项目 |
| Make failed tests a mandatory condition blocking merge | Required check pending | pending required check |

**初阶 · Beginner**

> 我在做「持续集成与部署流水线」。用一个虚构小例子教我什么是“流水线门禁”。把失败测试设为阻断合并的强制条件。指出新手最容易看错的一处，用一句话教我检查。

> I am working on CI/CD pipelines. Teach me “Pipeline gate” with a small fictional example. Make failed tests a mandatory condition blocking merge. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「持续集成与部署流水线」的流水线门禁。A 版先这样做。把失败测试设为阻断合并的强制条件。B 版只改这个条件——一项必检未完成。把变化与不变量分列。提交尚未完成的必检项目。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Pipeline gate in CI/CD pipelines. Version A — Make failed tests a mandatory condition blocking merge. Change only this condition in B — Required check pending. Compare what changes and what holds. Document pending required check. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「持续集成与部署流水线」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查流水线门禁。把失败测试设为阻断合并的强制条件。先记录原判断，再引入情境“一项必检未完成”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核尚未完成的必检项目。解释取舍时考虑这一点——跳过门禁会把缺陷带入生产并扩大修复范围。未实测的部分写成待验证假设。

> Review CI/CD pipelines in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Pipeline gate. Make failed tests a mandatory condition blocking merge. Record the initial decision before the change “Required check pending”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify pending required check. Justify your decision in light of this observation — Skipping gates lets defects reach production and widen the fix scope. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过门禁会把缺陷带入生产并扩大修复范围。
Skipping gates lets defects reach production and widen the fix scope.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“一项必检未完成”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Required check pending”?


---

<a id="t40-04"></a>

## 40.04　域名、证书与上线核对 · Domains, certificates and launch checks

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C613　域名与证书生命周期管理 · Domain and certificate operations](prompts/cases-06.md#c613)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c613)

> 从[域名台账]列到期、负责人和续期后验证清单。
>
> Extract expiry, ownership and renewal checks from [domain list].

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-04) · [Original EN](40.md#en-40-04)　/　[课程对读 · Courses](#courses)

**证书有效期 · Certificate validity period**　证书规定的起止时间，校验还需检查域名等条件。 A certificate’s date range. Checks such as host name matching are also needed.

![证书有效期 · Certificate validity period — 证书规定的起止时间，校验还需检查域名等条件。 A certificate’s date range. Checks such as host name matching are also needed.](figures/40-04.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“证书有效期”检查相互矛盾的日期来源。
Examine protection across accounts, data, systems and privacy. For this exercise, use Certificate validity period to examine sources of inconsistent dates.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按样例日期标记何时需要复核续期计划 | 台账日期互相矛盾 | 相互矛盾的日期来源 |
| Mark when to review the renewal plan using the sample dates | Inventory dates conflict | sources of inconsistent dates |

**初阶 · Beginner**

> 我在做「域名、证书与上线核对」。用一个虚构小例子教我什么是“证书有效期”。按样例日期标记何时需要复核续期计划。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Domains, certificates and launch checks. Teach me “Certificate validity period” with a small fictional example. Mark when to review the renewal plan using the sample dates. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「域名、证书与上线核对」的证书有效期。A 版先这样做。按样例日期标记何时需要复核续期计划。B 版只改这个条件——台账日期互相矛盾。把变化与不变量分列。提交相互矛盾的日期来源。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Certificate validity period in Domains, certificates and launch checks. Version A — Mark when to review the renewal plan using the sample dates. Change only this condition in B — Inventory dates conflict. Compare what changes and what holds. Document sources of inconsistent dates. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「域名、证书与上线核对」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查证书有效期。按样例日期标记何时需要复核续期计划。先记录原判断，再引入情境“台账日期互相矛盾”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核相互矛盾的日期来源。解释取舍时考虑这一点——过期证书会让浏览器显示不安全警告。未实测的部分写成待验证假设。

> Review Domains, certificates and launch checks in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Certificate validity period. Mark when to review the renewal plan using the sample dates. Record the initial decision before the change “Inventory dates conflict”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify sources of inconsistent dates. Justify your decision in light of this observation — An expired certificate triggers browser security warnings. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

过期证书会让浏览器显示不安全警告。
An expired certificate triggers browser security warnings.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“台账日期互相矛盾”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Inventory dates conflict”?


---

<a id="t40-05"></a>

## 40.05　日志、指标与告警 · Logs, metrics and alerts

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C605　分布式服务观测平台 · Distributed observability](prompts/cases-06.md#c605)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c605)

> 按请求编号串起[日志]，区分观测到的延迟和推测原因。
>
> Link [logs] by request ID and separate latency from hypotheses.

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-05) · [Original EN](40.md#en-40-05)　/　[课程对读 · Courses](#courses)

**告警阈值 · Alert threshold**　触发通知的指标临界值。 The metric boundary that triggers a notification.

![告警阈值 · Alert threshold — 触发通知的指标临界值。 The metric boundary that triggers a notification.](figures/40-05.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“告警阈值”检查越界持续时间与恢复记录。
Examine protection across accounts, data, systems and privacy. For this exercise, use Alert threshold to examine breach duration and recovery.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按业务影响而非机器数量设定阈值 | 短时尖峰后恢复 | 越界持续时间与恢复记录 |
| Set thresholds by business impact rather than machine count | Brief spike | breach duration and recovery |

**初阶 · Beginner**

> 我在做「日志、指标与告警」。用一个虚构小例子教我什么是“告警阈值”。按业务影响而非机器数量设定阈值。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Logs, metrics and alerts. Teach me “Alert threshold” with a small fictional example. Set thresholds by business impact rather than machine count. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「日志、指标与告警」的告警阈值。A 版先这样做。按业务影响而非机器数量设定阈值。B 版只改这个条件——短时尖峰后恢复。把变化与不变量分列。提交越界持续时间与恢复记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Alert threshold in Logs, metrics and alerts. Version A — Set thresholds by business impact rather than machine count. Change only this condition in B — Brief spike. Compare what changes and what holds. Document breach duration and recovery. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「日志、指标与告警」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查告警阈值。按业务影响而非机器数量设定阈值。先记录原判断，再引入情境“短时尖峰后恢复”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核越界持续时间与恢复记录。解释取舍时考虑这一点——只看CPU会漏掉慢查询造成的用户卡顿。未实测的部分写成待验证假设。

> Review Logs, metrics and alerts in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Alert threshold. Set thresholds by business impact rather than machine count. Record the initial decision before the change “Brief spike”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify breach duration and recovery. Justify your decision in light of this observation — Watching only CPU misses user lag caused by slow queries. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看CPU会漏掉慢查询造成的用户卡顿。
Watching only CPU misses user lag caused by slow queries.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“短时尖峰后恢复”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Brief spike”?


---

<a id="t40-06"></a>

## 40.06　容量规划与云成本 · Capacity and cloud spending

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C604　季节高峰容量规划 · Seasonal capacity planning](prompts/cases-06.md#c604)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c604)

> 用[高峰曲线]估算容量缺口，标出无法外推的时段。
>
> Estimate capacity gaps from [peaks] and flag extrapolation limits.

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-06) · [Original EN](40.md#en-40-06)　/　[课程对读 · Courses](#courses)

**预留实例 · Reserved instance**　承诺一段时间使用指定资源而获得折扣的计费选项。 A billing option that discounts specified usage in return for a term commitment.

![预留实例 · Reserved instance — 承诺一段时间使用指定资源而获得折扣的计费选项。 A billing option that discounts specified usage in return for a term commitment.](figures/40-06.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“预留实例”检查承诺容量与实际用量差。
Examine protection across accounts, data, systems and privacy. For this exercise, use Reserved instance to examine committed versus actual usage.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对比实际用量后选择匹配期限的预留方案 | 实际用量低于承诺 | 承诺容量与实际用量差 |
| Choose a matching reservation term after comparing actual usage | Usage below commitment | committed versus actual usage |

**初阶 · Beginner**

> 我在做「容量规划与云成本」。用一个虚构小例子教我什么是“预留实例”。对比实际用量后选择匹配期限的预留方案。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Capacity and cloud spending. Teach me “Reserved instance” with a small fictional example. Choose a matching reservation term after comparing actual usage. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「容量规划与云成本」的预留实例。A 版先这样做。对比实际用量后选择匹配期限的预留方案。B 版只改这个条件——实际用量低于承诺。把变化与不变量分列。提交承诺容量与实际用量差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Reserved instance in Capacity and cloud spending. Version A — Choose a matching reservation term after comparing actual usage. Change only this condition in B — Usage below commitment. Compare what changes and what holds. Document committed versus actual usage. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「容量规划与云成本」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查预留实例。对比实际用量后选择匹配期限的预留方案。先记录原判断，再引入情境“实际用量低于承诺”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核承诺容量与实际用量差。解释取舍时考虑这一点——盲目预留会在业务下降时形成闲置成本。未实测的部分写成待验证假设。

> Review Capacity and cloud spending in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Reserved instance. Choose a matching reservation term after comparing actual usage. Record the initial decision before the change “Usage below commitment”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify committed versus actual usage. Justify your decision in light of this observation — Blind reservations create idle cost when demand falls. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

盲目预留会在业务下降时形成闲置成本。
Blind reservations create idle cost when demand falls.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“实际用量低于承诺”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Usage below commitment”?


---

<a id="t40-07"></a>

## 40.07　事故响应与复盘 · Incident response and postmortems

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-07) · [Original EN](40.md#en-40-07)　/　[课程对读 · Courses](#courses)

**事后复盘 · Post-incident review**　事故结束后分析原因与改进措施。 Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review — 事故结束后分析原因与改进措施。 Analyzing causes and improvements after an incident ends.](figures/40-07.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“事后复盘”检查事件发生与日志写入时间。
Examine protection across accounts, data, systems and privacy. For this exercise, use Post-incident review to examine event and ingestion timestamps.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 让当事工程师陈述时间线再讨论对策 | 告警先于记录时间 | 事件发生与日志写入时间 |
| Have the involved engineer present the timeline before discussing actions | Alert predates log | event and ingestion timestamps |

**初阶 · Beginner**

> 我在做「事故响应与复盘」。用一个虚构小例子教我什么是“事后复盘”。让当事工程师陈述时间线再讨论对策。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Incident response and postmortems. Teach me “Post-incident review” with a small fictional example. Have the involved engineer present the timeline before discussing actions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「事故响应与复盘」的事后复盘。A 版先这样做。让当事工程师陈述时间线再讨论对策。B 版只改这个条件——告警先于记录时间。把变化与不变量分列。提交事件发生与日志写入时间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Post-incident review in Incident response and postmortems. Version A — Have the involved engineer present the timeline before discussing actions. Change only this condition in B — Alert predates log. Compare what changes and what holds. Document event and ingestion timestamps. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「事故响应与复盘」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查事后复盘。让当事工程师陈述时间线再讨论对策。先记录原判断，再引入情境“告警先于记录时间”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核事件发生与日志写入时间。解释取舍时考虑这一点——先追责会让关键细节在复盘中被隐瞒。未实测的部分写成待验证假设。

> Review Incident response and postmortems in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Post-incident review. Have the involved engineer present the timeline before discussing actions. Record the initial decision before the change “Alert predates log”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify event and ingestion timestamps. Justify your decision in light of this observation — Assigning blame first hides critical details during review. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

先追责会让关键细节在复盘中被隐瞒。
Assigning blame first hides critical details during review.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“告警先于记录时间”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Alert predates log”?


---

<a id="t40-08"></a>

## 40.08　备份、恢复与容灾演练 · Backup and recovery drills

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C611　家庭账号与设备恢复演练 · Household account recovery](prompts/cases-06.md#c611)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c611)

> 写[家庭设备]的恢复演练清单，不收集密码或验证码。
>
> Draft a [home device] recovery drill without requesting secrets.

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-08) · [Original EN](40.md#en-40-08)　/　[课程对读 · Courses](#courses)

**恢复演练 · Recovery drill**　定期验证备份能否真正还原的过程。 Periodically verifying that backups can actually be restored.

![恢复演练 · Recovery drill — 定期验证备份能否真正还原的过程。 Periodically verifying that backups can actually be restored.](figures/40-08.png)

**课程方法 · Course lens**　[斯坦福大学图书馆 · Stanford Libraries — 研究元数据教学指南 · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

用描述数据的信息支持发现、理解和长期保存。 本题用“恢复演练”检查缺少验收的恢复步骤。
Document data so others can discover, interpret and preserve them. For this exercise, use Recovery drill to examine recovery step lacking sign-off.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 根据隔离测试环境的还原记录核对完整性与耗时 | 演练记录缺少验收 | 缺少验收的恢复步骤 |
| Review integrity and elapsed time in an isolated test restore log | Drill lacks sign-off | recovery step lacking sign-off |

**初阶 · Beginner**

> 我在做「备份、恢复与容灾演练」。用一个虚构小例子教我什么是“恢复演练”。根据隔离测试环境的还原记录核对完整性与耗时。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Backup and recovery drills. Teach me “Recovery drill” with a small fictional example. Review integrity and elapsed time in an isolated test restore log. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「备份、恢复与容灾演练」的恢复演练。A 版先这样做。根据隔离测试环境的还原记录核对完整性与耗时。B 版只改这个条件——演练记录缺少验收。把变化与不变量分列。提交缺少验收的恢复步骤。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Recovery drill in Backup and recovery drills. Version A — Review integrity and elapsed time in an isolated test restore log. Change only this condition in B — Drill lacks sign-off. Compare what changes and what holds. Document recovery step lacking sign-off. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「备份、恢复与容灾演练」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查恢复演练。根据隔离测试环境的还原记录核对完整性与耗时。先记录原判断，再引入情境“演练记录缺少验收”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核缺少验收的恢复步骤。解释取舍时考虑这一点——从未演练的备份可能在关键时刻无法读取。未实测的部分写成待验证假设。

> Review Backup and recovery drills in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Recovery drill. Review integrity and elapsed time in an isolated test restore log. Record the initial decision before the change “Drill lacks sign-off”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify recovery step lacking sign-off. Justify your decision in light of this observation — Undrilled backups may fail to read at the critical moment. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

从未演练的备份可能在关键时刻无法读取。
Undrilled backups may fail to read at the critical moment.

**方法借鉴 · Method transfer**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　/　[研究原文 · Source](https://arxiv.org/abs/2607.11192)

提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 哪一点也适用于“演练记录缺少验收”的情境？
Submit answers with page evidence. A challenge set cannot estimate everyday error rates. Which part transfers to the variation “Drill lacks sign-off”?


---

<a id="t40-09"></a>

## 40.09　账号保护与多因素登录 · Account protection and MFA

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-09) · [Original EN](40.md#en-40-09)　/　[课程对读 · Courses](#courses)

**多因素认证 · MFA**　登录时组合两类或更多不同的验证因素。 Combining two or more distinct factor types at sign-in.

![多因素认证 · MFA — 登录时组合两类或更多不同的验证因素。 Combining two or more distinct factor types at sign-in.](figures/40-09.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“多因素认证”检查离岗后待复核的恢复责任人。
Examine protection across accounts, data, systems and privacy. For this exercise, use MFA to examine recovery owner requiring review.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用示意图说明密码与实体安全密钥如何代表两类因素 | 恢复联系人已离职 | 离岗后待复核的恢复责任人 |
| Show how a password and physical security key represent two different factors | Recovery contact left | recovery owner requiring review |

**初阶 · Beginner**

> 我在做「账号保护与多因素登录」。用一个虚构小例子教我什么是“多因素认证”。用示意图说明密码与实体安全密钥如何代表两类因素。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Account protection and MFA. Teach me “MFA” with a small fictional example. Show how a password and physical security key represent two different factors. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「账号保护与多因素登录」的多因素认证。A 版先这样做。用示意图说明密码与实体安全密钥如何代表两类因素。B 版只改这个条件——恢复联系人已离职。把变化与不变量分列。提交离岗后待复核的恢复责任人。缺少材料时写明怎样核实。

> Use [my material and goal] to practise MFA in Account protection and MFA. Version A — Show how a password and physical security key represent two different factors. Change only this condition in B — Recovery contact left. Compare what changes and what holds. Document recovery owner requiring review. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「账号保护与多因素登录」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查多因素认证。用示意图说明密码与实体安全密钥如何代表两类因素。先记录原判断，再引入情境“恢复联系人已离职”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核离岗后待复核的恢复责任人。解释取舍时考虑这一点——当一个因素泄露时，第二种独立的因素仍能提供保护。未实测的部分写成待验证假设。

> Review Account protection and MFA in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on MFA. Show how a password and physical security key represent two different factors. Record the initial decision before the change “Recovery contact left”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify recovery owner requiring review. Justify your decision in light of this observation — An independent second factor can offer protection if the first is exposed. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

当一个因素泄露时，第二种独立的因素仍能提供保护。
An independent second factor can offer protection if the first is exposed.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“恢复联系人已离职”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Recovery contact left”?


---

<a id="t40-10"></a>

## 40.10　权限清单与离职回收 · Access reviews and offboarding

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-10) · [Original EN](40.md#en-40-10)　/　[课程对读 · Courses](#courses)

**最小权限 · Least privilege**　只授予完成工作所需的最小访问权。 Granting only the access needed to complete the work.

![最小权限 · Least privilege — 只授予完成工作所需的最小访问权。 Granting only the access needed to complete the work.](figures/40-10.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“最小权限”检查到期授权的撤销记录。
Examine protection across accounts, data, systems and privacy. For this exercise, use Least privilege to examine revocation record for expired grant.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每季度审查一次各角色实际使用的权限 | 临时授权到期 | 到期授权的撤销记录 |
| Review each role’s actually used permissions quarterly | Temporary grant expires | revocation record for expired grant |

**初阶 · Beginner**

> 我在做「权限清单与离职回收」。用一个虚构小例子教我什么是“最小权限”。每季度审查一次各角色实际使用的权限。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Access reviews and offboarding. Teach me “Least privilege” with a small fictional example. Review each role’s actually used permissions quarterly. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「权限清单与离职回收」的最小权限。A 版先这样做。每季度审查一次各角色实际使用的权限。B 版只改这个条件——临时授权到期。把变化与不变量分列。提交到期授权的撤销记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Least privilege in Access reviews and offboarding. Version A — Review each role’s actually used permissions quarterly. Change only this condition in B — Temporary grant expires. Compare what changes and what holds. Document revocation record for expired grant. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「权限清单与离职回收」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查最小权限。每季度审查一次各角色实际使用的权限。先记录原判断，再引入情境“临时授权到期”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核到期授权的撤销记录。解释取舍时考虑这一点——长期积累的多余权限会成为横向移动通道。未实测的部分写成待验证假设。

> Review Access reviews and offboarding in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Least privilege. Review each role’s actually used permissions quarterly. Record the initial decision before the change “Temporary grant expires”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify revocation record for expired grant. Justify your decision in light of this observation — Accumulated excess permissions become lateral-movement paths. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

长期积累的多余权限会成为横向移动通道。
Accumulated excess permissions become lateral-movement paths.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“临时授权到期”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Temporary grant expires”?


---

<a id="t40-11"></a>

## 40.11　安全更新与依赖维护 · Patching and dependency hygiene

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C610　软件供应链依赖治理 · Dependency governance](prompts/cases-06.md#c610)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-06.md#c610)

> 把[组件清单]按维护状态、许可和升级测试分类。
>
> Group [dependencies] by maintenance, license and upgrade checks.

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-11) · [Original EN](40.md#en-40-11)　/　[课程对读 · Courses](#courses)

**依赖锁定 · Dependency lock**　固定第三方组件版本的记录文件。 A record file pinning third-party component versions.

![依赖锁定 · Dependency lock — 固定第三方组件版本的记录文件。 A record file pinning third-party component versions.](figures/40-11.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“依赖锁定”检查组件锁定版本差异。
Examine protection across accounts, data, systems and privacy. For this exercise, use Dependency lock to examine locked component version gap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对比示例锁文件的版本变化，列出需要重测的项目 | 依赖清单版本不一致 | 组件锁定版本差异 |
| Compare version changes in sample lockfiles and list items to retest | Dependency lists differ | locked component version gap |

**初阶 · Beginner**

> 我在做「安全更新与依赖维护」。用一个虚构小例子教我什么是“依赖锁定”。对比示例锁文件的版本变化，列出需要重测的项目。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Patching and dependency hygiene. Teach me “Dependency lock” with a small fictional example. Compare version changes in sample lockfiles and list items to retest. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「安全更新与依赖维护」的依赖锁定。A 版先这样做。对比示例锁文件的版本变化，列出需要重测的项目。B 版只改这个条件——依赖清单版本不一致。把变化与不变量分列。提交组件锁定版本差异。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Dependency lock in Patching and dependency hygiene. Version A — Compare version changes in sample lockfiles and list items to retest. Change only this condition in B — Dependency lists differ. Compare what changes and what holds. Document locked component version gap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「安全更新与依赖维护」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查依赖锁定。对比示例锁文件的版本变化，列出需要重测的项目。先记录原判断，再引入情境“依赖清单版本不一致”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核组件锁定版本差异。解释取舍时考虑这一点——未锁版本会在某天突然引入不兼容变更。未实测的部分写成待验证假设。

> Review Patching and dependency hygiene in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Dependency lock. Compare version changes in sample lockfiles and list items to retest. Record the initial decision before the change “Dependency lists differ”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify locked component version gap. Justify your decision in light of this observation — Unlocked versions can suddenly introduce breaking changes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

未锁版本会在某天突然引入不兼容变更。
Unlocked versions can suddenly introduce breaking changes.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“依赖清单版本不一致”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Dependency lists differ”?


---

<a id="t40-12"></a>

## 40.12　隐私设置与个人数据管理 · Privacy settings and personal data

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-12) · [Original EN](40.md#en-40-12)　/　[课程对读 · Courses](#courses)

**数据最小化 · Data minimization**　只收集实现目的所必需的数据。 Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization — 只收集实现目的所必需的数据。 Collecting only data necessary for the stated purpose.](figures/40-12.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“数据最小化”检查用途未说明的字段。
Examine protection across accounts, data, systems and privacy. For this exercise, use Data minimization to examine fields lacking a stated purpose.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 找出注册表单中没有明确用途的字段，说明理由 | 收集字段多于说明 | 用途未说明的字段 |
| Identify sign-up fields lacking a clear purpose and explain why | Excess data fields | fields lacking a stated purpose |

**初阶 · Beginner**

> 我在做「隐私设置与个人数据管理」。用一个虚构小例子教我什么是“数据最小化”。找出注册表单中没有明确用途的字段，说明理由。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Privacy settings and personal data. Teach me “Data minimization” with a small fictional example. Identify sign-up fields lacking a clear purpose and explain why. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「隐私设置与个人数据管理」的数据最小化。A 版先这样做。找出注册表单中没有明确用途的字段，说明理由。B 版只改这个条件——收集字段多于说明。把变化与不变量分列。提交用途未说明的字段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Data minimization in Privacy settings and personal data. Version A — Identify sign-up fields lacking a clear purpose and explain why. Change only this condition in B — Excess data fields. Compare what changes and what holds. Document fields lacking a stated purpose. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「隐私设置与个人数据管理」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查数据最小化。找出注册表单中没有明确用途的字段，说明理由。先记录原判断，再引入情境“收集字段多于说明”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核用途未说明的字段。解释取舍时考虑这一点——保留无关字段会增加泄露时的影响面。未实测的部分写成待验证假设。

> Review Privacy settings and personal data in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Data minimization. Identify sign-up fields lacking a clear purpose and explain why. Record the initial decision before the change “Excess data fields”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify fields lacking a stated purpose. Justify your decision in light of this observation — Keeping irrelevant fields widens the exposure if leaked. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

保留无关字段会增加泄露时的影响面。
Keeping irrelevant fields widens the exposure if leaked.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“收集字段多于说明”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Excess data fields”?


---

<a id="t40-13"></a>

## 40.13　诈骗信息识别与求证 · Scam awareness and verification

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-13) · [Original EN](40.md#en-40-13)　/　[课程对读 · Courses](#courses)

**二次确认 · Secondary verification**　通过独立渠道核实可疑请求。 Checking a suspicious request through an independent channel.

![二次确认 · Secondary verification — 通过独立渠道核实可疑请求。 Checking a suspicious request through an independent channel.](figures/40-13.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“二次确认”检查请求撤回与确认的时间线。
Examine protection across accounts, data, systems and privacy. For this exercise, use Secondary verification to examine withdrawal and approval timeline.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 使用自己从官方渠道独立查到的联系方式核实请求 | 确认前请求已撤回 | 请求撤回与确认的时间线 |
| Verify requests using contact details independently obtained from the official source | Request withdrawn | withdrawal and approval timeline |

**初阶 · Beginner**

> 我在做「诈骗信息识别与求证」。用一个虚构小例子教我什么是“二次确认”。使用自己从官方渠道独立查到的联系方式核实请求。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Scam awareness and verification. Teach me “Secondary verification” with a small fictional example. Verify requests using contact details independently obtained from the official source. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「诈骗信息识别与求证」的二次确认。A 版先这样做。使用自己从官方渠道独立查到的联系方式核实请求。B 版只改这个条件——确认前请求已撤回。把变化与不变量分列。提交请求撤回与确认的时间线。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Secondary verification in Scam awareness and verification. Version A — Verify requests using contact details independently obtained from the official source. Change only this condition in B — Request withdrawn. Compare what changes and what holds. Document withdrawal and approval timeline. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「诈骗信息识别与求证」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查二次确认。使用自己从官方渠道独立查到的联系方式核实请求。先记录原判断，再引入情境“确认前请求已撤回”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核请求撤回与确认的时间线。解释取舍时考虑这一点——单凭来电信息容易落入仿冒账户陷阱。未实测的部分写成待验证假设。

> Review Scam awareness and verification in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Secondary verification. Verify requests using contact details independently obtained from the official source. Record the initial decision before the change “Request withdrawn”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify withdrawal and approval timeline. Justify your decision in light of this observation — Relying on one incoming message invites spoofed-account traps. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

单凭来电信息容易落入仿冒账户陷阱。
Relying on one incoming message invites spoofed-account traps.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“确认前请求已撤回”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Request withdrawn”?


---

<a id="t40-14"></a>

## 40.14　家庭网络与设备排障 · Home network troubleshooting

[本章目录 · Tasks](#tasks)　/　[原课中文](40.md#zh-40-14) · [Original EN](40.md#en-40-14)　/　[课程对读 · Courses](#courses)

**连接状态 · Connection status**　设备与网络各段是否可用的记录。 A record of which parts of a device’s network connection are available.

![连接状态 · Connection status — 设备与网络各段是否可用的记录。 A record of which parts of a device’s network connection are available.](figures/40-14.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“连接状态”检查最近刷新与观察时间之差。
Examine protection across accounts, data, systems and privacy. For this exercise, use Connection status to examine status age at observation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把虚构设备的无线连接状态和联网状态分列 | 状态页落后一次刷新 | 最近刷新与观察时间之差 |
| Separate Wi-Fi status from internet availability for fictional devices | Status page one refresh behind | status age at observation |

**初阶 · Beginner**

> 我在做「家庭网络与设备排障」。用一个虚构小例子教我什么是“连接状态”。把虚构设备的无线连接状态和联网状态分列。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Home network troubleshooting. Teach me “Connection status” with a small fictional example. Separate Wi-Fi status from internet availability for fictional devices. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「家庭网络与设备排障」的连接状态。A 版先这样做。把虚构设备的无线连接状态和联网状态分列。B 版只改这个条件——状态页落后一次刷新。把变化与不变量分列。提交最近刷新与观察时间之差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Connection status in Home network troubleshooting. Version A — Separate Wi-Fi status from internet availability for fictional devices. Change only this condition in B — Status page one refresh behind. Compare what changes and what holds. Document status age at observation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以运维工程师的视角评审「家庭网络与设备排障」。材料为[脱敏日志、允许范围和可恢复条件]。本题要检查连接状态。把虚构设备的无线连接状态和联网状态分列。先记录原判断，再引入情境“状态页落后一次刷新”。列出证据、停止条件和恢复验证，避免暴露凭据或执行未授权更改。只写防护与诊断清单，先列安全的只读检查。重点复核最近刷新与观察时间之差。解释取舍时考虑这一点——连上路由器不代表有外网，分列可以避免把两段故障混为一谈。未实测的部分写成待验证假设。

> Review Home network troubleshooting in the role of the operations engineer using fictional or redacted material. Use [Sanitized logs, authorized scope and recovery conditions]. Focus on Connection status. Separate Wi-Fi status from internet availability for fictional devices. Record the initial decision before the change “Status page one refresh behind”. List evidence, stop conditions and recovery checks without exposing credentials or changing systems. Give a defensive diagnostic checklist starting with read-only checks. Verify status age at observation. Justify your decision in light of this observation — Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

连上路由器不代表有外网，分列可以避免把两段故障混为一谈。
Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“状态页落后一次刷新”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Status page one refresh behind”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**41　机械、电子与硬件开发 · Mechanical, electronic & hardware design**](studio-41.md)
