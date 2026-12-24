<a id="top"></a>

# 505–518　常用平台、自动化与可复用工具 · Platform projects and reusable tools

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [505　零代码业务自动化 · No-code business automation](labs-33.md#l505)
- [506　可交付的电子表格模板 · Reusable spreadsheet product](labs-33.md#l506)
- [507　批量文档与报告生成 · Report generation system](labs-33.md#l507)
- [508　文件格式批量转换工具 · Batch format converter](labs-33.md#l508)
- [509　浏览器新标签页工作台 · Browser start page](labs-33.md#l509)
- [510　门店扫码点单与自提 · Scan-to-order pickup](labs-33.md#l510)
- [511　社区报名与候补小程序 · Community booking mini program](labs-33.md#l511)
- [512　家庭共享控制面板 · Shared household controls](labs-33.md#l512)
- [513　群聊问答与值班助手 · Community support bot](labs-33.md#l513)
- [514　电商无障碍结账改造 · Accessible checkout redesign](labs-33.md#l514)
- [515　个人数字花园与公开笔记 · Digital garden publishing](labs-33.md#l515)
- [516　个人作品集网站与询盘 · Portfolio and enquiry site](labs-33.md#l516)
- [517　网站可用性监测与运维交接 · Site monitoring and handover](labs-33.md#l517)
- [518　多语网站国际化改造 · International website rollout](labs-33.md#l518)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

设计从导入到交付的整条样例，加入空表、重复行与中断后重试，保留原件和结果差异。

Test import through handover with empty tables, duplicate rows and interrupted retries. Retain before-and-after evidence.

**论文与适用范围 · Research and limits**　[SpreadsheetBench 2: Evaluating Agents on End-to-End Business Spreadsheet Workflows](https://arxiv.org/abs/2606.29955)

SpreadsheetBench 2 以完整表格业务流程测试智能体。单个公式正确还需要核对最终汇总和应保留的内容。

SpreadsheetBench 2 tests complete business workflows. Check final totals and preserved content even when individual formulas pass.

<a id="l505"></a>

## 505　零代码业务自动化 · No-code business automation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1162　Google 表单收集与协作核对 · Google Forms review workflow](prompts/cases-47.md#c1162)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1162)

> 按[表单字段]设计 Google 表单的收件、去重与更正回执。
>
> Design Google Forms intake, deduplication and corrections for [fields].

**交付 · Deliverable**　表单收集、审批、消息通知与失败补偿 · Form, approvals, notifications and recovery

21 个技能分区 · units　/　127 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“表单收集、审批、消息通知与失败补偿”缩成能单独检查的一个样本，用“重复触发保护”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Form, approvals, notifications and recovery). Annotate the first decision involving Trigger deduplication. Save the original.

3. **变式 · Stress test**　加入“同一表单提交两次”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Form event delivered twice. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按事件编号核历史以免重复建单。按同一方法完成其余部分，交付“表单收集、审批、消息通知与失败补偿”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check event history to prevent duplicate orders. Apply the check across the full deliverable (Form, approvals, notifications and recovery). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 重复触发保护 · Trigger deduplication

同一事件重送时避免重复执行

Prevent repeated action on redelivery

![重复触发保护 · Trigger deduplication · 同一表单提交两次 · Form event delivered twice → 按事件编号核历史以免重复建单 · Check event history to prevent duplicate orders](figures/lab-505.png)

**初阶 · Start**

我是第一次做「零代码业务自动化」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“重复触发保护”（同一事件重送时避免重复执行），让我指出它在哪里起作用。说明离完成“表单收集、审批、消息通知与失败补偿”还差哪一步。

I am new to No-code business automation. Ask who will use the result and what materials I have. Demonstrate Trigger deduplication (Prevent repeated action on redelivery) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Form, approvals, notifications and recovery.

**中阶 · Compare**

为「零代码业务自动化」准备两版“表单收集、审批、消息通知与失败补偿”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“同一表单提交两次”。对照“重复触发保护”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for No-code business automation. Target — Form, approvals, notifications and recovery. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Form event delivered twice. Use Trigger deduplication to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「零代码业务自动化」的交付评审，审查[我的样稿与原始记录]。验收对象为“表单收集、审批、消息通知与失败补偿”。先独立判断，再处理“同一表单提交两次”。用“重复触发保护”复核这一方案——按事件编号核历史以免重复建单。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for No-code business automation. Deliverable — Form, approvals, notifications and recovery. Record your judgment before testing this change — Form event delivered twice. Evaluate the following proposal using Trigger deduplication — Check event history to prevent duplicate orders. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

同一表单提交两次。按事件编号核历史以免重复建单。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Form event delivered twice. Check event history to prevent duplicate orders. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 505　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[流程盘点与分工 · Workflow inventory](unit-20.md#k87-01) | [工作规程 · Work procedure](atlas-15.md#k23-12) <br>[RACI矩阵 · RACI matrix](atlas-15.md#k21-06) <br>[业务流程模型与标记法 · BPMN](atlas-26.md#kt70-02) | [责任人泳道图<br>workflow lanes](project-87.md#s01) |
| 02　[定时与事件触发 · Triggers](unit-20.md#k87-02) | [触发条件 · Trigger condition](atlas-13.md#k03-09) <br>[连接器 · Connector](atlas-14.md#k11-01) <br>[触发器 · Trigger](atlas-14.md#k11-02) <br>[定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) | [触发规则表<br>trigger list](project-87.md#s02) |
| 03　[文件与附件 · Input files](unit-20.md#k87-03) | [文件选择器 · File picker](atlas-26.md#kt64-01) <br>[文件名冲突 · Name collision](atlas-26.md#kt64-02) <br>[路径解析 · Path resolution](atlas-07.md#ko17-13) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) | [缺附件消息<br>missing file notice](project-87.md#s03) |
| 04　[文档提取 · Document intake](unit-20.md#k87-04) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[差异清单 · Delta list](atlas-14.md#k10-03) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[图注核对 · Caption check](atlas-14.md#k10-05) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [原文定位样本<br>source sample](project-87.md#s04) |
| 05　[字段字典 · Field dictionary](unit-20.md#k87-05) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[统计粒度 · Granularity](atlas-08.md#ko18-21) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) <br>[数据字典 · Data dictionary](atlas-08.md#ko18-119) | [列名映射表<br>column map](project-87.md#s05) |
| 06　[清洗与规范化 · Text cleanup](unit-20.md#k87-06) | [去除多余空格 · TRIM](atlas-08.md#ko18-75) <br>[清除控制字符 · CLEAN](atlas-08.md#ko18-76) <br>[文本长度 · LEN](atlas-08.md#ko18-77) <br>[左侧截取 · LEFT](atlas-08.md#ko18-78) <br>[右侧截取 · RIGHT](atlas-08.md#ko18-79) <br>[中段截取 · MID](atlas-08.md#ko18-80) <br>[区分大小写定位 · FIND](atlas-08.md#ko18-81) <br>[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82) <br>[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83) <br>[分列 · TEXTSPLIT](atlas-08.md#ko18-84) <br>[文本合并 · TEXTJOIN](atlas-08.md#ko18-85) <br>[统一大写 · UPPER](atlas-08.md#ko18-86) <br>[精确文本比较 · EXACT](atlas-08.md#ko18-87) <br>[文本转数值 · VALUE](atlas-08.md#ko18-88) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [脏数据改动表<br>cleanup diff](project-87.md#s06) |
| 07　[查找、比对和合并 · Lookups and joins](unit-20.md#k87-08) | [横向或纵向查找 · XLOOKUP](atlas-08.md#ko18-59) <br>[纵向查找 · VLOOKUP](atlas-08.md#ko18-60) <br>[索引取值 · INDEX](atlas-08.md#ko18-61) <br>[位置匹配 · MATCH](atlas-08.md#ko18-62) <br>[扩展位置匹配 · XMATCH](atlas-08.md#ko18-63) <br>[纵向堆叠 · VSTACK](atlas-08.md#ko18-71) <br>[横向堆叠 · HSTACK](atlas-08.md#ko18-72) <br>[计行 · ROWS](atlas-08.md#ko18-73) <br>[查无匹配处理 · IFNA](atlas-08.md#ko18-74) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [重名部门合并记录<br>join trace](project-87.md#s08) |
| 08　[筛选、去重与排序 · Filtering and sorting](unit-20.md#k87-09) | [筛选函数 · FILTER](atlas-08.md#ko18-64) <br>[去重函数 · UNIQUE](atlas-08.md#ko18-65) <br>[排序函数 · SORT](atlas-08.md#ko18-66) <br>[按数组排序 · SORTBY](atlas-08.md#ko18-67) <br>[选列 · CHOOSECOLS](atlas-08.md#ko18-68) <br>[取行 · TAKE](atlas-08.md#ko18-69) <br>[舍弃行列 · DROP](atlas-08.md#ko18-70) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) | [重复键清单<br>duplicate keys](project-87.md#s09) |
| 09　[汇总与条件统计 · Aggregation](unit-20.md#k87-10) | [透视表 · Pivot table](atlas-08.md#ko18-31) <br>[求和 · SUM](atlas-08.md#ko18-33) <br>[均值 · AVERAGE](atlas-08.md#ko18-34) <br>[计数 · COUNT](atlas-08.md#ko18-35) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[最大值 · MAX](atlas-08.md#ko18-38) <br>[最小值 · MIN](atlas-08.md#ko18-39) <br>[乘积求和 · SUMPRODUCT](atlas-08.md#ko18-49) <br>[条件计数 · COUNTIF](atlas-08.md#ko18-50) <br>[多条件计数 · COUNTIFS](atlas-08.md#ko18-51) <br>[条件求和 · SUMIF](atlas-08.md#ko18-52) <br>[多条件求和 · SUMIFS](atlas-08.md#ko18-53) <br>[条件平均 · AVERAGEIF](atlas-08.md#ko18-54) <br>[多条件平均 · AVERAGEIFS](atlas-08.md#ko18-55) <br>[条件最大值 · MAXIFS](atlas-08.md#ko18-56) <br>[条件最小值 · MINIFS](atlas-08.md#ko18-57) <br>[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58) | [分部门汇总表<br>team totals](project-87.md#s10) |
| 10　[自动执行 · Execution](unit-20.md#k87-12) | [宏录制回放 · Macro replay](atlas-13.md#k06-16) <br>[队列 · Queue](atlas-14.md#k11-03) <br>[批处理 · Batch processing](atlas-21.md#kx11-3a) <br>[实时处理 · Real-time processing](atlas-21.md#kx11-3b) <br>[检查点 · Checkpoint](atlas-14.md#k11-08) | [单批运行轨迹<br>batch trace](project-87.md#s12) |
| 11　[模板与批量生成 · Template merge](unit-20.md#k87-13) | [文档合并 · Mail merge](atlas-26.md#kt87-02) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[版本标记 · Version tag](atlas-13.md#k03-15) | [两封合并样信<br>merged drafts](project-87.md#s13) |
| 12　[邮件草稿 · Email drafts](unit-20.md#k87-14) | [抄送 · CC](atlas-13.md#k03-01) <br>[纪要 · Minutes](atlas-13.md#k03-03) <br>[行动项 · Action item](atlas-13.md#k03-04) <br>[接口人 · Liaison](atlas-13.md#k03-11) <br>[结构化输出 · Structured output](atlas-13.md#k08-09) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [收件人与附件配对表<br>recipient checks](project-87.md#s14) |
| 13　[异常分流 · Exceptions](unit-20.md#k87-15) | [异常分流 · Exception routing](atlas-26.md#kt87-04) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) <br>[错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [待核记录表<br>exceptions](project-87.md#s15) |
| 14　[人工复核 · Review](unit-20.md#k87-16) | [人工复核队列 · Human review queue](atlas-26.md#kt87-01) <br>[人工确认 · Human approval](atlas-14.md#k11-09) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [审批留痕<br>approval trail](project-87.md#s16) |
| 15　[空跑与重复执行 · Dry run and replay](unit-20.md#k87-17) | [空跑 · Dry run](atlas-26.md#kt87-03) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[沙箱 · Sandbox](atlas-14.md#k11-14) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [二次运行差额<br>replay difference](project-87.md#s17) |
| 16　[对账和日志 · Reconciliation](unit-20.md#k87-18) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[审计底稿 · Audit working paper](atlas-19.md#k53-12) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[断言 · Assertion](atlas-07.md#ko17-31) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [来源与合计勾稽表<br>reconciliation](project-87.md#s18) |
| 17　[交接与停用 · Handover and fallback](unit-20.md#k87-19) | [用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[切换窗口 · Cutover window](atlas-26.md#kt70-06) <br>[交接清单 · Handover checklist](atlas-15.md#k20-14) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [手工接管说明<br>manual procedure](project-87.md#s19) |
| 18　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 19　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 20　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 21　[隐私设置与个人数据管理 · Privacy settings and personal data](unit-13.md#k40-12) | [数据最小化 · Data minimization](atlas-18.md#k40-12) | [用途未说明的字段<br>fields lacking a stated purpose](studio-40.md#t40-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[麻省理工斯隆管理学院 · 管理沟通作业 / MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)　·　[加州大学伯克利分校 · 大语言模型智能体课程 · UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

**延伸阅读 · Companion studies**　[P87 OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](PROJECT-RESEARCH.md#p87)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-32.md#l504)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l506)

---

<a id="l506"></a>

## 506　可交付的电子表格模板 · Reusable spreadsheet product

**[加练 M027　表格拖拽哪部分应该锁住 · Trace copied spreadsheet references · Practice](fieldbook/practice-05.md#m027)**

> 在[原公式]上模拟向右和向下各复制两格。列出每个引用变到哪里，给出只锁行、只锁列或都锁的理由。

> Copy [formula] two cells down and right. Trace each reference and explain which row or column must stay fixed.

**交付 · Deliverable**　带校验、样例、空表和使用说明的工作簿 · Validated workbook, fixtures, blank copy and guide

23 个技能分区 · units　/　138 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“带校验、样例、空表和使用说明的工作簿”缩成能单独检查的一个样本，用“输入区保护”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Validated workbook, fixtures, blank copy and guide). Annotate the first decision involving Input area protection. Save the original.

3. **变式 · Stress test**　加入“新用户粘贴覆盖公式”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Paste overwrites a formula. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分离输入和计算以保留模板逻辑。按同一方法完成其余部分，交付“带校验、样例、空表和使用说明的工作簿”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Separate inputs to preserve formulas. Apply the check across the full deliverable (Validated workbook, fixtures, blank copy and guide). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 输入区保护 · Input area protection

限定哪些单元格允许改动

Restrict editing to designated cells

![输入区保护 · Input area protection · 新用户粘贴覆盖公式 · Paste overwrites a formula → 分离输入和计算以保留模板逻辑 · Separate inputs to preserve formulas](figures/lab-506.png)

**初阶 · Start**

我是第一次做「可交付的电子表格模板」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“输入区保护”（限定哪些单元格允许改动），让我指出它在哪里起作用。说明离完成“带校验、样例、空表和使用说明的工作簿”还差哪一步。

I am new to Reusable spreadsheet product. Ask who will use the result and what materials I have. Demonstrate Input area protection (Restrict editing to designated cells) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Validated workbook, fixtures, blank copy and guide.

**中阶 · Compare**

为「可交付的电子表格模板」准备两版“带校验、样例、空表和使用说明的工作簿”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“新用户粘贴覆盖公式”。对照“输入区保护”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Reusable spreadsheet product. Target — Validated workbook, fixtures, blank copy and guide. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Paste overwrites a formula. Use Input area protection to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「可交付的电子表格模板」的交付评审，审查[我的样稿与原始记录]。验收对象为“带校验、样例、空表和使用说明的工作簿”。先独立判断，再处理“新用户粘贴覆盖公式”。用“输入区保护”复核这一方案——分离输入和计算以保留模板逻辑。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Reusable spreadsheet product. Deliverable — Validated workbook, fixtures, blank copy and guide. Record your judgment before testing this change — Paste overwrites a formula. Evaluate the following proposal using Input area protection — Separate inputs to preserve formulas. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新用户粘贴覆盖公式。分离输入和计算以保留模板逻辑。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Paste overwrites a formula. Separate inputs to preserve formulas. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 506　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[流程盘点与分工 · Workflow inventory](unit-20.md#k87-01) | [工作规程 · Work procedure](atlas-15.md#k23-12) <br>[RACI矩阵 · RACI matrix](atlas-15.md#k21-06) <br>[业务流程模型与标记法 · BPMN](atlas-26.md#kt70-02) | [责任人泳道图<br>workflow lanes](project-87.md#s01) |
| 02　[文件与附件 · Input files](unit-20.md#k87-03) | [文件选择器 · File picker](atlas-26.md#kt64-01) <br>[文件名冲突 · Name collision](atlas-26.md#kt64-02) <br>[路径解析 · Path resolution](atlas-07.md#ko17-13) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) | [缺附件消息<br>missing file notice](project-87.md#s03) |
| 03　[文档提取 · Document intake](unit-20.md#k87-04) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[差异清单 · Delta list](atlas-14.md#k10-03) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[图注核对 · Caption check](atlas-14.md#k10-05) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [原文定位样本<br>source sample](project-87.md#s04) |
| 04　[字段字典 · Field dictionary](unit-20.md#k87-05) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[统计粒度 · Granularity](atlas-08.md#ko18-21) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) <br>[数据字典 · Data dictionary](atlas-08.md#ko18-119) | [列名映射表<br>column map](project-87.md#s05) |
| 05　[清洗与规范化 · Text cleanup](unit-20.md#k87-06) | [去除多余空格 · TRIM](atlas-08.md#ko18-75) <br>[清除控制字符 · CLEAN](atlas-08.md#ko18-76) <br>[文本长度 · LEN](atlas-08.md#ko18-77) <br>[左侧截取 · LEFT](atlas-08.md#ko18-78) <br>[右侧截取 · RIGHT](atlas-08.md#ko18-79) <br>[中段截取 · MID](atlas-08.md#ko18-80) <br>[区分大小写定位 · FIND](atlas-08.md#ko18-81) <br>[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82) <br>[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83) <br>[分列 · TEXTSPLIT](atlas-08.md#ko18-84) <br>[文本合并 · TEXTJOIN](atlas-08.md#ko18-85) <br>[统一大写 · UPPER](atlas-08.md#ko18-86) <br>[精确文本比较 · EXACT](atlas-08.md#ko18-87) <br>[文本转数值 · VALUE](atlas-08.md#ko18-88) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [脏数据改动表<br>cleanup diff](project-87.md#s06) |
| 06　[月份和工作日 · Dates and working days](unit-20.md#k87-07) | [构造日期 · DATE](atlas-08.md#ko18-100) <br>[提取年份 · YEAR](atlas-08.md#ko18-101) <br>[提取月份 · MONTH](atlas-08.md#ko18-102) <br>[提取日号 · DAY](atlas-08.md#ko18-103) <br>[星期序号 · WEEKDAY](atlas-08.md#ko18-104) <br>[月末日期 · EOMONTH](atlas-08.md#ko18-105) <br>[整月偏移 · EDATE](atlas-08.md#ko18-106) <br>[工作日计数 · NETWORKDAYS](atlas-08.md#ko18-107) <br>[工作日平移 · WORKDAY](atlas-08.md#ko18-108) | [跨月边界用例<br>date boundary](project-87.md#s07) |
| 07　[查找、比对和合并 · Lookups and joins](unit-20.md#k87-08) | [横向或纵向查找 · XLOOKUP](atlas-08.md#ko18-59) <br>[纵向查找 · VLOOKUP](atlas-08.md#ko18-60) <br>[索引取值 · INDEX](atlas-08.md#ko18-61) <br>[位置匹配 · MATCH](atlas-08.md#ko18-62) <br>[扩展位置匹配 · XMATCH](atlas-08.md#ko18-63) <br>[纵向堆叠 · VSTACK](atlas-08.md#ko18-71) <br>[横向堆叠 · HSTACK](atlas-08.md#ko18-72) <br>[计行 · ROWS](atlas-08.md#ko18-73) <br>[查无匹配处理 · IFNA](atlas-08.md#ko18-74) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [重名部门合并记录<br>join trace](project-87.md#s08) |
| 08　[筛选、去重与排序 · Filtering and sorting](unit-20.md#k87-09) | [筛选函数 · FILTER](atlas-08.md#ko18-64) <br>[去重函数 · UNIQUE](atlas-08.md#ko18-65) <br>[排序函数 · SORT](atlas-08.md#ko18-66) <br>[按数组排序 · SORTBY](atlas-08.md#ko18-67) <br>[选列 · CHOOSECOLS](atlas-08.md#ko18-68) <br>[取行 · TAKE](atlas-08.md#ko18-69) <br>[舍弃行列 · DROP](atlas-08.md#ko18-70) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) | [重复键清单<br>duplicate keys](project-87.md#s09) |
| 09　[汇总与条件统计 · Aggregation](unit-20.md#k87-10) | [透视表 · Pivot table](atlas-08.md#ko18-31) <br>[求和 · SUM](atlas-08.md#ko18-33) <br>[均值 · AVERAGE](atlas-08.md#ko18-34) <br>[计数 · COUNT](atlas-08.md#ko18-35) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[最大值 · MAX](atlas-08.md#ko18-38) <br>[最小值 · MIN](atlas-08.md#ko18-39) <br>[乘积求和 · SUMPRODUCT](atlas-08.md#ko18-49) <br>[条件计数 · COUNTIF](atlas-08.md#ko18-50) <br>[多条件计数 · COUNTIFS](atlas-08.md#ko18-51) <br>[条件求和 · SUMIF](atlas-08.md#ko18-52) <br>[多条件求和 · SUMIFS](atlas-08.md#ko18-53) <br>[条件平均 · AVERAGEIF](atlas-08.md#ko18-54) <br>[多条件平均 · AVERAGEIFS](atlas-08.md#ko18-55) <br>[条件最大值 · MAXIFS](atlas-08.md#ko18-56) <br>[条件最小值 · MINIFS](atlas-08.md#ko18-57) <br>[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58) | [分部门汇总表<br>team totals](project-87.md#s10) |
| 10　[格式、公式和引用 · Formula design](unit-20.md#k87-11) | [数字格式化 · TEXT](atlas-08.md#ko18-89) <br>[四舍五入 · ROUND](atlas-08.md#ko18-90) <br>[向外舍入 · ROUNDUP](atlas-08.md#ko18-91) <br>[向内舍入 · ROUNDDOWN](atlas-08.md#ko18-92) <br>[条件判断 · IF](atlas-08.md#ko18-93) <br>[多分支判断 · IFS](atlas-08.md#ko18-94) <br>[逻辑与 · AND](atlas-08.md#ko18-95) <br>[逻辑或 · OR](atlas-08.md#ko18-96) <br>[错误处理 · IFERROR](atlas-08.md#ko18-97) <br>[局部命名 · LET](atlas-08.md#ko18-98) <br>[自定义函数 · LAMBDA](atlas-08.md#ko18-99) <br>[相对引用 · Relative reference](atlas-08.md#ko18-109) <br>[绝对引用 · Absolute reference](atlas-08.md#ko18-110) <br>[混合引用 · Mixed reference](atlas-08.md#ko18-111) | [复算工作表<br>check sheet](project-87.md#s11) |
| 11　[模板与批量生成 · Template merge](unit-20.md#k87-13) | [文档合并 · Mail merge](atlas-26.md#kt87-02) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[版本标记 · Version tag](atlas-13.md#k03-15) | [两封合并样信<br>merged drafts](project-87.md#s13) |
| 12　[异常分流 · Exceptions](unit-20.md#k87-15) | [异常分流 · Exception routing](atlas-26.md#kt87-04) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) <br>[错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [待核记录表<br>exceptions](project-87.md#s15) |
| 13　[人工复核 · Review](unit-20.md#k87-16) | [人工复核队列 · Human review queue](atlas-26.md#kt87-01) <br>[人工确认 · Human approval](atlas-14.md#k11-09) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [审批留痕<br>approval trail](project-87.md#s16) |
| 14　[空跑与重复执行 · Dry run and replay](unit-20.md#k87-17) | [空跑 · Dry run](atlas-26.md#kt87-03) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[沙箱 · Sandbox](atlas-14.md#k11-14) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [二次运行差额<br>replay difference](project-87.md#s17) |
| 15　[对账和日志 · Reconciliation](unit-20.md#k87-18) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[审计底稿 · Audit working paper](atlas-19.md#k53-12) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[断言 · Assertion](atlas-07.md#ko17-31) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [来源与合计勾稽表<br>reconciliation](project-87.md#s18) |
| 16　[交接与停用 · Handover and fallback](unit-20.md#k87-19) | [用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[切换窗口 · Cutover window](atlas-26.md#kt70-06) <br>[交接清单 · Handover checklist](atlas-15.md#k20-14) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [手工接管说明<br>manual procedure](project-87.md#s19) |
| 17　[业务指标树与统一口径 · Metric trees and definitions](unit-12.md#k38-01) | [指标口径 · Metric definition](atlas-17.md#k38-01) | [退款进入分子或分母的规则<br>refund policy for both counts](studio-38.md#t38-01) |
| 18　[数据采集与埋点方案 · Analytics instrumentation](unit-12.md#k38-02) | [事件埋点 · Event tracking](atlas-17.md#k38-02) | [唯一事件键与重复次数<br>event key and repeat count](studio-38.md#t38-02) |
| 19　[数据管道与仓库建模 · Data pipelines and warehouses](unit-12.md#k38-03) | [维度建模 · Dimensional modeling](atlas-17.md#k38-03) | [账户到个人的聚合规则<br>account-to-person aggregation](studio-38.md#t38-03) |
| 20　[数据质量与异常监测 · Data quality monitoring](unit-12.md#k38-04) | [数据断流 · Data outage](atlas-17.md#k38-04) | [缺失时段与真零区分<br>missing interval versus real zero](studio-38.md#t38-04) |
| 21　[探索性数据分析 · Exploratory data analysis](unit-12.md#k38-05) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) | [分层后的缺失比例<br>missingness by stratum](studio-38.md#t38-05) |
| 22　[经营看板与自动报告 · BI dashboards and reporting](unit-12.md#k38-06) | [刷新频率 · Refresh cadence](atlas-17.md#k38-06) | [最近完整数据对应时间<br>latest complete observation time](studio-38.md#t38-06) |
| 23　[数据故事与可视化选择 · Data storytelling](unit-12.md#k38-14) | [图表类型匹配 · Chart-type fit](atlas-17.md#k38-14) | [十二项的排序与可读标签<br>ordered legible labels for twelve items](studio-38.md#t38-14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[麻省理工斯隆管理学院 · 管理沟通作业 / MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)　·　[加州大学伯克利分校 · Data 8 课程大纲 · UC Berkeley · Data 8 syllabus](https://data8.org/su26/syllabus/)

**延伸阅读 · Companion studies**　[P87 OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](PROJECT-RESEARCH.md#p87)　·　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l505)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l507)

---

<a id="l507"></a>

## 507　批量文档与报告生成 · Report generation system

**[加练 M030　一个收件人多条明细怎样套打 · Handle one-to-many document merges · Practice](fieldbook/practice-05.md#m030)**

> 按[客户和多笔订单]每人生成一封样稿。检查换页时表头、跨页小计和下一位收件人的边界，先用虚构姓名试跑。

> Merge [customers and orders] into one letter per recipient. Test repeated headers, page subtotals and recipient boundaries with fictional names.

**交付 · Deliverable**　多份模板、模拟输入与逐页检查 · Templates, test inputs and page-by-page checks

23 个技能分区 · units　/　133 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“多份模板、模拟输入与逐页检查”缩成能单独检查的一个样本，用“合并字段”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Templates, test inputs and page-by-page checks). Annotate the first decision involving Merge field. Save the original.

3. **变式 · Stress test**　加入“缺值时保留上一客户的姓名”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Missing field keeps previous name. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　逐份清空再填，防止跨客户泄露。按同一方法完成其余部分，交付“多份模板、模拟输入与逐页检查”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Reset every record to prevent data leakage. Apply the check across the full deliverable (Templates, test inputs and page-by-page checks). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 合并字段 · Merge field

模板中从记录取值的位置

Placeholder populated from a record

![合并字段 · Merge field · 缺值时保留上一客户的姓名 · Missing field keeps previous name → 逐份清空再填，防止跨客户泄露 · Reset every record to prevent data leakage](figures/lab-507.png)

**初阶 · Start**

我是第一次做「批量文档与报告生成」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“合并字段”（模板中从记录取值的位置），让我指出它在哪里起作用。说明离完成“多份模板、模拟输入与逐页检查”还差哪一步。

I am new to Report generation system. Ask who will use the result and what materials I have. Demonstrate Merge field (Placeholder populated from a record) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Templates, test inputs and page-by-page checks.

**中阶 · Compare**

为「批量文档与报告生成」准备两版“多份模板、模拟输入与逐页检查”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“缺值时保留上一客户的姓名”。对照“合并字段”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Report generation system. Target — Templates, test inputs and page-by-page checks. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Missing field keeps previous name. Use Merge field to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「批量文档与报告生成」的交付评审，审查[我的样稿与原始记录]。验收对象为“多份模板、模拟输入与逐页检查”。先独立判断，再处理“缺值时保留上一客户的姓名”。用“合并字段”复核这一方案——逐份清空再填，防止跨客户泄露。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Report generation system. Deliverable — Templates, test inputs and page-by-page checks. Record your judgment before testing this change — Missing field keeps previous name. Evaluate the following proposal using Merge field — Reset every record to prevent data leakage. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

缺值时保留上一客户的姓名。逐份清空再填，防止跨客户泄露。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Missing field keeps previous name. Reset every record to prevent data leakage. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 507　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[流程盘点与分工 · Workflow inventory](unit-20.md#k87-01) | [工作规程 · Work procedure](atlas-15.md#k23-12) <br>[RACI矩阵 · RACI matrix](atlas-15.md#k21-06) <br>[业务流程模型与标记法 · BPMN](atlas-26.md#kt70-02) | [责任人泳道图<br>workflow lanes](project-87.md#s01) |
| 02　[定时与事件触发 · Triggers](unit-20.md#k87-02) | [触发条件 · Trigger condition](atlas-13.md#k03-09) <br>[连接器 · Connector](atlas-14.md#k11-01) <br>[触发器 · Trigger](atlas-14.md#k11-02) <br>[定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) | [触发规则表<br>trigger list](project-87.md#s02) |
| 03　[文件与附件 · Input files](unit-20.md#k87-03) | [文件选择器 · File picker](atlas-26.md#kt64-01) <br>[文件名冲突 · Name collision](atlas-26.md#kt64-02) <br>[路径解析 · Path resolution](atlas-07.md#ko17-13) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) | [缺附件消息<br>missing file notice](project-87.md#s03) |
| 04　[文档提取 · Document intake](unit-20.md#k87-04) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[差异清单 · Delta list](atlas-14.md#k10-03) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[图注核对 · Caption check](atlas-14.md#k10-05) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [原文定位样本<br>source sample](project-87.md#s04) |
| 05　[字段字典 · Field dictionary](unit-20.md#k87-05) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[统计粒度 · Granularity](atlas-08.md#ko18-21) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) <br>[数据字典 · Data dictionary](atlas-08.md#ko18-119) | [列名映射表<br>column map](project-87.md#s05) |
| 06　[清洗与规范化 · Text cleanup](unit-20.md#k87-06) | [去除多余空格 · TRIM](atlas-08.md#ko18-75) <br>[清除控制字符 · CLEAN](atlas-08.md#ko18-76) <br>[文本长度 · LEN](atlas-08.md#ko18-77) <br>[左侧截取 · LEFT](atlas-08.md#ko18-78) <br>[右侧截取 · RIGHT](atlas-08.md#ko18-79) <br>[中段截取 · MID](atlas-08.md#ko18-80) <br>[区分大小写定位 · FIND](atlas-08.md#ko18-81) <br>[忽略大小写定位 · SEARCH](atlas-08.md#ko18-82) <br>[按内容替换 · SUBSTITUTE](atlas-08.md#ko18-83) <br>[分列 · TEXTSPLIT](atlas-08.md#ko18-84) <br>[文本合并 · TEXTJOIN](atlas-08.md#ko18-85) <br>[统一大写 · UPPER](atlas-08.md#ko18-86) <br>[精确文本比较 · EXACT](atlas-08.md#ko18-87) <br>[文本转数值 · VALUE](atlas-08.md#ko18-88) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) | [脏数据改动表<br>cleanup diff](project-87.md#s06) |
| 07　[查找、比对和合并 · Lookups and joins](unit-20.md#k87-08) | [横向或纵向查找 · XLOOKUP](atlas-08.md#ko18-59) <br>[纵向查找 · VLOOKUP](atlas-08.md#ko18-60) <br>[索引取值 · INDEX](atlas-08.md#ko18-61) <br>[位置匹配 · MATCH](atlas-08.md#ko18-62) <br>[扩展位置匹配 · XMATCH](atlas-08.md#ko18-63) <br>[纵向堆叠 · VSTACK](atlas-08.md#ko18-71) <br>[横向堆叠 · HSTACK](atlas-08.md#ko18-72) <br>[计行 · ROWS](atlas-08.md#ko18-73) <br>[查无匹配处理 · IFNA](atlas-08.md#ko18-74) <br>[内连接 · Inner join](atlas-08.md#ko18-112) <br>[左连接 · Left join](atlas-08.md#ko18-113) <br>[全外连接 · Full outer join](atlas-08.md#ko18-114) <br>[反连接 · Anti join](atlas-08.md#ko18-115) <br>[一对多 · One-to-many](atlas-08.md#ko18-116) <br>[多对多 · Many-to-many](atlas-08.md#ko18-117) | [重名部门合并记录<br>join trace](project-87.md#s08) |
| 08　[筛选、去重与排序 · Filtering and sorting](unit-20.md#k87-09) | [筛选函数 · FILTER](atlas-08.md#ko18-64) <br>[去重函数 · UNIQUE](atlas-08.md#ko18-65) <br>[排序函数 · SORT](atlas-08.md#ko18-66) <br>[按数组排序 · SORTBY](atlas-08.md#ko18-67) <br>[选列 · CHOOSECOLS](atlas-08.md#ko18-68) <br>[取行 · TAKE](atlas-08.md#ko18-69) <br>[舍弃行列 · DROP](atlas-08.md#ko18-70) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) | [重复键清单<br>duplicate keys](project-87.md#s09) |
| 09　[汇总与条件统计 · Aggregation](unit-20.md#k87-10) | [透视表 · Pivot table](atlas-08.md#ko18-31) <br>[求和 · SUM](atlas-08.md#ko18-33) <br>[均值 · AVERAGE](atlas-08.md#ko18-34) <br>[计数 · COUNT](atlas-08.md#ko18-35) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[最大值 · MAX](atlas-08.md#ko18-38) <br>[最小值 · MIN](atlas-08.md#ko18-39) <br>[乘积求和 · SUMPRODUCT](atlas-08.md#ko18-49) <br>[条件计数 · COUNTIF](atlas-08.md#ko18-50) <br>[多条件计数 · COUNTIFS](atlas-08.md#ko18-51) <br>[条件求和 · SUMIF](atlas-08.md#ko18-52) <br>[多条件求和 · SUMIFS](atlas-08.md#ko18-53) <br>[条件平均 · AVERAGEIF](atlas-08.md#ko18-54) <br>[多条件平均 · AVERAGEIFS](atlas-08.md#ko18-55) <br>[条件最大值 · MAXIFS](atlas-08.md#ko18-56) <br>[条件最小值 · MINIFS](atlas-08.md#ko18-57) <br>[分类汇总 · SUBTOTAL](atlas-08.md#ko18-58) | [分部门汇总表<br>team totals](project-87.md#s10) |
| 10　[格式、公式和引用 · Formula design](unit-20.md#k87-11) | [数字格式化 · TEXT](atlas-08.md#ko18-89) <br>[四舍五入 · ROUND](atlas-08.md#ko18-90) <br>[向外舍入 · ROUNDUP](atlas-08.md#ko18-91) <br>[向内舍入 · ROUNDDOWN](atlas-08.md#ko18-92) <br>[条件判断 · IF](atlas-08.md#ko18-93) <br>[多分支判断 · IFS](atlas-08.md#ko18-94) <br>[逻辑与 · AND](atlas-08.md#ko18-95) <br>[逻辑或 · OR](atlas-08.md#ko18-96) <br>[错误处理 · IFERROR](atlas-08.md#ko18-97) <br>[局部命名 · LET](atlas-08.md#ko18-98) <br>[自定义函数 · LAMBDA](atlas-08.md#ko18-99) <br>[相对引用 · Relative reference](atlas-08.md#ko18-109) <br>[绝对引用 · Absolute reference](atlas-08.md#ko18-110) <br>[混合引用 · Mixed reference](atlas-08.md#ko18-111) | [复算工作表<br>check sheet](project-87.md#s11) |
| 11　[模板与批量生成 · Template merge](unit-20.md#k87-13) | [文档合并 · Mail merge](atlas-26.md#kt87-02) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[样式保留 · Style preservation](atlas-14.md#k10-07) <br>[版本标记 · Version tag](atlas-13.md#k03-15) | [两封合并样信<br>merged drafts](project-87.md#s13) |
| 12　[邮件草稿 · Email drafts](unit-20.md#k87-14) | [抄送 · CC](atlas-13.md#k03-01) <br>[纪要 · Minutes](atlas-13.md#k03-03) <br>[行动项 · Action item](atlas-13.md#k03-04) <br>[接口人 · Liaison](atlas-13.md#k03-11) <br>[结构化输出 · Structured output](atlas-13.md#k08-09) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [收件人与附件配对表<br>recipient checks](project-87.md#s14) |
| 13　[异常分流 · Exceptions](unit-20.md#k87-15) | [异常分流 · Exception routing](atlas-26.md#kt87-04) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) <br>[错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [待核记录表<br>exceptions](project-87.md#s15) |
| 14　[人工复核 · Review](unit-20.md#k87-16) | [人工复核队列 · Human review queue](atlas-26.md#kt87-01) <br>[人工确认 · Human approval](atlas-14.md#k11-09) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [审批留痕<br>approval trail](project-87.md#s16) |
| 15　[空跑与重复执行 · Dry run and replay](unit-20.md#k87-17) | [空跑 · Dry run](atlas-26.md#kt87-03) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[沙箱 · Sandbox](atlas-14.md#k11-14) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [二次运行差额<br>replay difference](project-87.md#s17) |
| 16　[对账和日志 · Reconciliation](unit-20.md#k87-18) | [勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[审计底稿 · Audit working paper](atlas-19.md#k53-12) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[断言 · Assertion](atlas-07.md#ko17-31) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [来源与合计勾稽表<br>reconciliation](project-87.md#s18) |
| 17　[交接与停用 · Handover and fallback](unit-20.md#k87-19) | [用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[切换窗口 · Cutover window](atlas-26.md#kt70-06) <br>[交接清单 · Handover checklist](atlas-15.md#k20-14) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [手工接管说明<br>manual procedure](project-87.md#s19) |
| 18　[多份文档对照找差异 · Document comparison](unit-04.md#k10-03) | [差异清单 · Delta list](atlas-14.md#k10-03) | [同单位换算后的差额<br>difference after unit conversion](studio-10.md#t10-03) |
| 19　[合同、发票与表单字段提取 · Form and invoice extraction](unit-04.md#k10-04) | [字段映射 · Field mapping](atlas-14.md#k10-04) | [拆分字段的回拼结果<br>recombined field value](studio-10.md#t10-04) |
| 20　[文档格式转换与重排 · Document conversion and reflow](unit-04.md#k10-07) | [样式保留 · Style preservation](atlas-14.md#k10-07) | [首个文字溢出位置<br>first overflow location](studio-10.md#t10-07) |
| 21　[文档脱敏与共享版本 · Redacted sharing copies](unit-04.md#k10-08) | [敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) | [页眉检查结果<br>header redaction check](studio-10.md#t10-08) |
| 22　[文件命名、归档与去重 · File naming, filing and deduplication](unit-04.md#k10-09) | [内容哈希 · Content hash](atlas-14.md#k10-09) | [同名文件的内容校验结果<br>content comparison for namesakes](studio-10.md#t10-09) |
| 23　[资料标签与检索目录 · Tags and finding aids](unit-04.md#k10-12) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) | [同形词的两个概念编号<br>distinct concept identifiers](studio-10.md#t10-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[麻省理工斯隆管理学院 · 管理沟通作业 / MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)　·　[斯坦福大学图书馆 · 研究元数据教学指南 · Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

**延伸阅读 · Companion studies**　[P87 OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](PROJECT-RESEARCH.md#p87)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l506)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l508)

---

<a id="l508"></a>

## 508　文件格式批量转换工具 · Batch format converter

**交付 · Deliverable**　离线工具、格式保真对照与失败清单 · Offline tool, fidelity tests and error list

20 个技能分区 · units　/　83 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“离线工具、格式保真对照与失败清单”缩成能单独检查的一个样本，用“往返保真度”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Offline tool, fidelity tests and error list). Annotate the first decision involving Round-trip fidelity. Save the original.

3. **变式 · Stress test**　加入“表格脚注在导出时消失”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Footnotes lost on export. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　逐类对照关键元素以发现静默丢失。按同一方法完成其余部分，交付“离线工具、格式保真对照与失败清单”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare elements to detect silent loss. Apply the check across the full deliverable (Offline tool, fidelity tests and error list). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 往返保真度 · Round-trip fidelity

转换后再转回时的内容保留程度

What survives converting out and back

![往返保真度 · Round-trip fidelity · 表格脚注在导出时消失 · Footnotes lost on export → 逐类对照关键元素以发现静默丢失 · Compare elements to detect silent loss](figures/lab-508.png)

**初阶 · Start**

我是第一次做「文件格式批量转换工具」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“往返保真度”（转换后再转回时的内容保留程度），让我指出它在哪里起作用。说明离完成“离线工具、格式保真对照与失败清单”还差哪一步。

I am new to Batch format converter. Ask who will use the result and what materials I have. Demonstrate Round-trip fidelity (What survives converting out and back) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Offline tool, fidelity tests and error list.

**中阶 · Compare**

为「文件格式批量转换工具」准备两版“离线工具、格式保真对照与失败清单”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“表格脚注在导出时消失”。对照“往返保真度”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Batch format converter. Target — Offline tool, fidelity tests and error list. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Footnotes lost on export. Use Round-trip fidelity to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「文件格式批量转换工具」的交付评审，审查[我的样稿与原始记录]。验收对象为“离线工具、格式保真对照与失败清单”。先独立判断，再处理“表格脚注在导出时消失”。用“往返保真度”复核这一方案——逐类对照关键元素以发现静默丢失。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Batch format converter. Deliverable — Offline tool, fidelity tests and error list. Record your judgment before testing this change — Footnotes lost on export. Evaluate the following proposal using Round-trip fidelity — Compare elements to detect silent loss. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

表格脚注在导出时消失。逐类对照关键元素以发现静默丢失。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Footnotes lost on export. Compare elements to detect silent loss. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 508　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[使用场景与系统要求 · Use case and requirements](unit-19.md#k64-01) | [验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[用户故事 · User story](atlas-13.md#k05-10) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) <br>[运行环境 · Runtime environment](atlas-07.md#ko17-1) | [系统支持表<br>support matrix](project-64.md#s01) |
| 02　[本地目录与路径 · Local paths](unit-19.md#k64-02) | [路径解析 · Path resolution](atlas-07.md#ko17-13) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[工作目录 · Working directory](atlas-07.md#ko17-17) <br>[相对路径 · Relative path](atlas-07.md#ko17-23) <br>[绝对路径 · Absolute path](atlas-07.md#ko17-24) <br>[路径拼接 · Path joining](atlas-07.md#ko17-29) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) | [路径与扩展名样例<br>path fixtures](project-64.md#s02) |
| 03　[文件选择和拖放 · Selection and drop](unit-19.md#k64-03) | [文件选择器 · File picker](atlas-26.md#kt64-01) <br>[事件驱动 · Event-driven design](atlas-07.md#ko16-30) <br>[事件冒泡 · Event bubbling](atlas-07.md#ko16-55) <br>[事件委托 · Event delegation](atlas-07.md#ko16-56) | [取消选择状态<br>cancelled selection](project-64.md#s03) |
| 04　[窗口、菜单与快捷键 · Windows, menus and shortcuts](unit-19.md#k64-04) | [操作优先级 · Action priority](atlas-17.md#k37-07) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) <br>[焦点管理 · Focus management](atlas-07.md#ko16-37) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[可访问名称 · Accessible name](atlas-07.md#ko16-39) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) | [无鼠标操作序列<br>keyboard sequence](project-64.md#s04) |
| 05　[命名规则 · Naming rules](unit-19.md#k64-05) | [文件名冲突 · Name collision](atlas-26.md#kt64-02) <br>[输入规范化 · Input normalization](atlas-07.md#ko16-2) <br>[换行符 · Line ending](atlas-07.md#ko16-5) <br>[分隔符 · Delimiter](atlas-07.md#ko16-12) <br>[前导零填充 · Zero padding](atlas-07.md#ko16-14) <br>[空白字符 · Whitespace](atlas-07.md#ko16-22) | [重名判定表<br>collision table](project-64.md#s05) |
| 06　[批量预览 · Batch preview](unit-19.md#k64-06) | [空跑 · Dry run](atlas-26.md#kt87-03) <br>[只读控件 · Read-only control](atlas-07.md#ko16-26) <br>[批处理 · Batch processing](atlas-21.md#kx11-3a) | [更名前后对照表<br>rename preview](project-64.md#s06) |
| 07　[文件操作与撤销 · File changes and undo](unit-19.md#k64-07) | [操作日志 · Operation journal](atlas-26.md#kt64-04) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[可撤销操作 · Undoable action](atlas-07.md#ko16-9) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [可撤回操作序列<br>reversible actions](project-64.md#s07) |
| 08　[进度、线程与取消 · Progress and cancellation](unit-19.md#k64-08) | [后台工作线程 · Worker thread](atlas-26.md#kt64-03) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [中途取消时序图<br>cancellation timeline](project-64.md#s08) |
| 09　[错误提示与找回 · Error recovery](unit-19.md#k64-10) | [错误消息 · Error message](atlas-07.md#ko17-21) <br>[异常处理 · Exception handling](atlas-07.md#ko17-25) <br>[文件未找到 · FileNotFoundError](atlas-07.md#ko17-44) <br>[目录误作文件 · IsADirectoryError](atlas-07.md#ko17-45) <br>[非目录错误 · NotADirectoryError](atlas-07.md#ko17-46) <br>[权限错误 · PermissionError](atlas-07.md#ko17-47) <br>[解码错误 · UnicodeDecodeError](atlas-07.md#ko17-48) <br>[编码错误 · UnicodeEncodeError](atlas-07.md#ko17-49) <br>[操作日志 · Operation journal](atlas-26.md#kt64-04) | [每类错误的恢复入口<br>recovery per error](project-64.md#s10) |
| 10　[跨平台验证 · Portability](unit-19.md#k64-11) | [运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[差分测试 · Differential testing](atlas-08.md#ko17-64) | [双系统文件名样本<br>cross-system filenames](project-64.md#s11) |
| 11　[内存与耗时 · Memory and time](unit-19.md#k64-12) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) <br>[监视表达式 · Watch expression](atlas-08.md#ko17-60) | [小批与大批耗时<br>batch timings](project-64.md#s12) |
| 12　[日志和复现 · Logging and reproduction](unit-19.md#k64-13) | [实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [最小失败目录<br>minimal failing folder](project-64.md#s13) |
| 13　[自动化测试 · Automated tests](unit-19.md#k64-14) | [边界条件 · Edge case](atlas-13.md#k06-12) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[清理阶段 · Teardown](atlas-08.md#ko17-71) | [临时目录回归测试<br>fixture test](project-64.md#s14) |
| 14　[打包、签名与卸载 · Packaging and removal](unit-19.md#k64-15) | [安装包 · Installer](atlas-26.md#kt64-05) <br>[应用签名 · App signing](atlas-25.md#kt62-08) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) | [安装与卸载核对表<br>install and removal checks](project-64.md#s15) |
| 15　[兼容升级 · Updates and compatibility](unit-19.md#k64-16) | [自动更新 · Automatic update](atlas-26.md#kt64-06) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [旧版配置兼容表<br>legacy settings test](project-64.md#s16) |
| 16　[交付与故障支持 · Delivery and support](unit-19.md#k64-17) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [故障交接单<br>support ticket](project-64.md#s17) |
| 17　[图片替代文字与长描述 · Alt text and long descriptions](unit-17.md#k56-01) | [替代文字 · Alt text](atlas-20.md#k56-01) | [按钮名称与触发动作<br>button name and action](studio-56.md#t56-01) |
| 18　[复杂图表文字转述 · Chart descriptions](unit-17.md#k56-02) | [图表转述 · Chart transcription](atlas-20.md#k56-02) | [横轴缺失年份的明确说明<br>explicit note of omitted year](studio-56.md#t56-02) |
| 19　[无障碍 PDF、文档与演示 · Accessible documents and slides](unit-17.md#k56-08) | [标签结构 · Tagged structure](atlas-20.md#k56-08) | [标题层级与实际阅读顺序<br>heading outline and reading order](studio-56.md#t56-08) |
| 20　[易读版与低识字门槛表达 · Easy-read communication](unit-17.md#k56-09) | [短句改写 · Short sentence rewrite](atlas-20.md#k56-09) | [短句中必须保留的限定<br>qualification retained in the short version](studio-56.md#t56-09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[麻省理工学院 6.031 图形界面 · MIT 6.031 GUI reading](https://web.mit.edu/6.031/www/sp21/ts/classes/25-graphical-user-interfaces/)　·　[华盛顿大学 · 无障碍计算课程 · University of Washington · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

**延伸阅读 · Companion studies**　[P64 ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](PROJECT-RESEARCH.md#p64)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l507)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l509)

---

<a id="l509"></a>

## 509　浏览器新标签页工作台 · Browser start page

**交付 · Deliverable**　可定制卡片、键盘操作与设置迁移 · Custom widgets, keyboard controls and settings transfer

23 个技能分区 · units　/　71 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“可定制卡片、键盘操作与设置迁移”缩成能单独检查的一个样本，用“启动空态”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Custom widgets, keyboard controls and settings transfer). Annotate the first decision involving Initial empty state. Save the original.

3. **变式 · Stress test**　加入“新用户看见空白面板”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — New user gets a blank panel. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　给可撤销示例以降低上手成本。按同一方法完成其余部分，交付“可定制卡片、键盘操作与设置迁移”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Offer removable examples to ease onboarding. Apply the check across the full deliverable (Custom widgets, keyboard controls and settings transfer). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 启动空态 · Initial empty state

首次使用没有数据时的界面

First screen before data exists

![启动空态 · Initial empty state · 新用户看见空白面板 · New user gets a blank panel → 给可撤销示例以降低上手成本 · Offer removable examples to ease onboarding](figures/lab-509.png)

**初阶 · Start**

我是第一次做「浏览器新标签页工作台」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“启动空态”（首次使用没有数据时的界面），让我指出它在哪里起作用。说明离完成“可定制卡片、键盘操作与设置迁移”还差哪一步。

I am new to Browser start page. Ask who will use the result and what materials I have. Demonstrate Initial empty state (First screen before data exists) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Custom widgets, keyboard controls and settings transfer.

**中阶 · Compare**

为「浏览器新标签页工作台」准备两版“可定制卡片、键盘操作与设置迁移”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“新用户看见空白面板”。对照“启动空态”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Browser start page. Target — Custom widgets, keyboard controls and settings transfer. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — New user gets a blank panel. Use Initial empty state to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「浏览器新标签页工作台」的交付评审，审查[我的样稿与原始记录]。验收对象为“可定制卡片、键盘操作与设置迁移”。先独立判断，再处理“新用户看见空白面板”。用“启动空态”复核这一方案——给可撤销示例以降低上手成本。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Browser start page. Deliverable — Custom widgets, keyboard controls and settings transfer. Record your judgment before testing this change — New user gets a blank panel. Evaluate the following proposal using Initial empty state — Offer removable examples to ease onboarding. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

新用户看见空白面板。给可撤销示例以降低上手成本。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

New user gets a blank panel. Offer removable examples to ease onboarding. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 509　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[单一用途 · Single purpose](unit-19.md#k67-01) | [验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[用户故事 · User story](atlas-13.md#k05-10) <br>[范围裁剪 · Scope reduction](atlas-07.md#ko16-11) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) | [单句用途说明<br>one-sentence purpose](project-67.md#s01) |
| 02　[扩展结构 · Extension structure](unit-19.md#k67-02) | [扩展清单 · Extension manifest](atlas-26.md#kt67-01) <br>[入口点 · Entry point](atlas-13.md#k06-01) <br>[运行时依赖 · Runtime dependency](atlas-13.md#k06-06) | [文件与职责图<br>file responsibilities](project-67.md#s02) |
| 03　[访问范围 · Site access](unit-19.md#k67-03) | [站点访问范围 · Host access scope](atlas-26.md#kt67-06) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [授权前后功能表<br>access comparison](project-67.md#s03) |
| 04　[文档结构 · Document structure](unit-19.md#k67-04) | [内容脚本 · Content script](atlas-26.md#kt67-02) <br>[语义化标记 · Semantic HTML](atlas-07.md#ko16-31) <br>[文档对象模型 · DOM](atlas-07.md#ko16-58) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) | [多级标题样页<br>heading fixture](project-67.md#s04) |
| 05　[弹窗与侧栏 · Popup and panel](unit-19.md#k67-06) | [扩展弹窗 · Action popup](atlas-26.md#kt67-03) <br>[视觉层级 · Visual hierarchy](atlas-23.md#kx37-1b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[组件变体 · Component variant](atlas-17.md#k37-10) | [面板空状态<br>empty panel](project-67.md#s06) |
| 06　[键盘跳转 · Keyboard navigation](unit-19.md#k67-07) | [焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[焦点管理 · Focus management](atlas-07.md#ko16-37) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[可访问名称 · Accessible name](atlas-07.md#ko16-39) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) | [跳转和关闭的焦点轨迹<br>focus path](project-67.md#s07) |
| 07　[动态页面 · Dynamic pages](unit-19.md#k67-08) | [响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[防抖 · Debounce](atlas-07.md#ko16-43) <br>[节流 · Throttle](atlas-07.md#ko16-44) <br>[事件冒泡 · Event bubbling](atlas-07.md#ko16-55) <br>[事件委托 · Event delegation](atlas-07.md#ko16-56) <br>[路由 · Routing](atlas-25.md#kt61-22) | [动态插入标题测试<br>late heading test](project-67.md#s08) |
| 08　[跨组件消息 · Inter-component messages](unit-19.md#k67-09) | [消息传递 · Message passing](atlas-26.md#kt67-04) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) | [消息样本<br>message sample](project-67.md#s09) |
| 09　[后台生命周期 · Background lifecycle](unit-19.md#k67-10) | [扩展服务工作线程 · Extension service worker](atlas-26.md#kt67-05) <br>[生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05) <br>[生命周期 · Lifecycle](atlas-07.md#ko17-18) <br>[事件监听器 · Event listener](atlas-07.md#ko17-19) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [休眠重开记录<br>wake-up trace](project-67.md#s10) |
| 10　[偏好存储 · Preferences](unit-19.md#k67-11) | [本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [设置恢复记录<br>restored preferences](project-67.md#s11) |
| 11　[竞态与故障 · Races and errors](unit-19.md#k67-12) | [异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[请求序号 · Request sequence number](atlas-07.md#ko16-63) <br>[状态机 · State machine](atlas-07.md#ko16-64) <br>[异常传播 · Error propagation](atlas-07.md#ko16-65) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [旧响应丢弃证据<br>stale response check](project-67.md#s12) |
| 12　[大文档性能 · Large documents](unit-19.md#k67-13) | [时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) | [长文响应计时<br>long article timing](project-67.md#s13) |
| 13　[测试页面与复现 · Fixtures and reproduction](unit-19.md#k67-14) | [最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[测试夹具 · Test fixture](atlas-07.md#ko17-26) <br>[差分测试 · Differential testing](atlas-08.md#ko17-64) <br>[边界条件 · Edge case](atlas-13.md#k06-12) | [无标题回归样页<br>no-heading fixture](project-67.md#s14) |
| 14　[打包与审查 · Packaging and review](unit-19.md#k67-15) | [构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[数据流图 · Data flow diagram](atlas-19.md#k54-09) | [发布包权限说明<br>package permissions](project-67.md#s15) |
| 15　[版本与回退 · Releases and rollback](unit-19.md#k67-16) | [变更日志 · Changelog](atlas-13.md#k05-14) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [停用后的宿主页检查<br>host page after disable](project-67.md#s16) |
| 16　[站点地图与信息架构 · Sitemaps and information architecture](unit-12.md#k37-01) | [卡片分类 · Card sorting](atlas-17.md#k37-01) | [被混放的卡片和类别<br>confused cards and categories](studio-37.md#t37-01) |
| 17　[关键任务流程与线框图 · Task flows and wireframes](unit-12.md#k37-03) | [关键用户路径 · Critical user journey](atlas-17.md#k37-03) | [首次被要求登录的位置<br>first authentication prompt](studio-37.md#t37-03) |
| 18　[网页首页与落地页布局 · Home and landing page layouts](unit-12.md#k37-04) | [首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) | [单行标题保留的用户收益<br>benefit retained in one line](studio-37.md#t37-04) |
| 19　[后台管理与仪表盘布局 · Admin and dashboard layouts](unit-12.md#k37-07) | [操作优先级 · Action priority](atlas-17.md#k37-07) | [首击位置与用户意图<br>first click and intent](studio-37.md#t37-07) |
| 20　[界面微文案与新手引导 · UX writing and onboarding](unit-12.md#k37-08) | [空状态 · Empty state](atlas-17.md#k37-08) | [加载中与无结果的不同提示<br>loading versus empty messages](studio-37.md#t37-08) |
| 21　[多端响应式布局 · Responsive layouts](unit-12.md#k37-09) | [断点策略 · Breakpoint strategy](atlas-17.md#k37-09) | [横屏后的内容重排顺序<br>landscape order](studio-37.md#t37-09) |
| 22　[深色主题与配色适配 · Dark themes and color modes](unit-12.md#k37-11) | [对比度阈值 · Contrast threshold](atlas-17.md#k37-11) | [两种主题下同一文字对比度<br>text contrast under both themes](studio-37.md#t37-11) |
| 23　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[斯坦福大学 CS193X 扩展作业 · Stanford CS193X extension assignment](https://web.stanford.edu/class/archive/cs/cs193x/cs193x.1176/homework/2-quiz-ext)　·　[斯坦福大学 · CS147 项目作业 · Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

**延伸阅读 · Companion studies**　[P67 AXECC: Benchmarking the Privacy and Accessibility Impact of Browser Extensions](PROJECT-RESEARCH.md#p67)　·　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l508)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l510)

---

<a id="l510"></a>

## 510　门店扫码点单与自提 · Scan-to-order pickup

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C958　社区团购与集中取货 · Group buying pickup](prompts/cases-32.md#c958)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-32.md#c958)

> 从[团购明细]生成分拣签、核销规则与误领追溯问题。
>
> Create pickup labels, validation rules and error queries for [orders].

**交付 · Deliverable**　桌码、缺货、叫号与核销模拟 · Table codes, stockouts, queues and pickup simulation

26 个技能分区 · units　/　127 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“桌码、缺货、叫号与核销模拟”缩成能单独检查的一个样本，用“取餐码”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Table codes, stockouts, queues and pickup simulation). Annotate the first decision involving Pickup code. Save the original.

3. **变式 · Stress test**　加入“隔日沿用相同号码”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Same number reused next day. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按门店和日期核对以免交错订单。按同一方法完成其余部分，交付“桌码、缺货、叫号与核销模拟”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check location and day to prevent mix-ups. Apply the check across the full deliverable (Table codes, stockouts, queues and pickup simulation). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 取餐码 · Pickup code

关联待取餐品和订单的短标识

Short token linking an order to pickup

![取餐码 · Pickup code · 隔日沿用相同号码 · Same number reused next day → 按门店和日期核对以免交错订单 · Check location and day to prevent mix-ups](figures/lab-510.png)

**初阶 · Start**

我是第一次做「门店扫码点单与自提」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“取餐码”（关联待取餐品和订单的短标识），让我指出它在哪里起作用。说明离完成“桌码、缺货、叫号与核销模拟”还差哪一步。

I am new to Scan-to-order pickup. Ask who will use the result and what materials I have. Demonstrate Pickup code (Short token linking an order to pickup) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Table codes, stockouts, queues and pickup simulation.

**中阶 · Compare**

为「门店扫码点单与自提」准备两版“桌码、缺货、叫号与核销模拟”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“隔日沿用相同号码”。对照“取餐码”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Scan-to-order pickup. Target — Table codes, stockouts, queues and pickup simulation. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Same number reused next day. Use Pickup code to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「门店扫码点单与自提」的交付评审，审查[我的样稿与原始记录]。验收对象为“桌码、缺货、叫号与核销模拟”。先独立判断，再处理“隔日沿用相同号码”。用“取餐码”复核这一方案——按门店和日期核对以免交错订单。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Scan-to-order pickup. Deliverable — Table codes, stockouts, queues and pickup simulation. Record your judgment before testing this change — Same number reused next day. Evaluate the following proposal using Pickup code — Check location and day to prevent mix-ups. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

隔日沿用相同号码。按门店和日期核对以免交错订单。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Same number reused next day. Check location and day to prevent mix-ups. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 510　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[入口场景与用户需求 · Entry use cases](unit-19.md#k63-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[用户旅程图 · User journey map](atlas-23.md#kx37-2a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[痛点强度 · Pain severity](atlas-06.md#ko13-36) | [扫码任务卡<br>visitor task card](project-63.md#s01) |
| 02　[项目骨架与配置 · Project setup](unit-19.md#k63-02) | [入口点 · Entry point](atlas-13.md#k06-01) <br>[运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[运行环境 · Runtime environment](atlas-07.md#ko17-1) <br>[工作目录 · Working directory](atlas-07.md#ko17-17) <br>[相对路径 · Relative path](atlas-07.md#ko17-23) | [最小目录树<br>minimal file tree](project-63.md#s02) |
| 03　[扫码与分享 · Scan and share](unit-19.md#k63-03) | [页面路径参数 · Route parameters](atlas-25.md#kt63-02) <br>[深层链接 · Deep link](atlas-25.md#kt62-03) <br>[二维码静区 · QR quiet zone](atlas-01.md#ko2-26) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) | [错编号与有效编号两条路径<br>valid and invalid ID paths](project-63.md#s03) |
| 04　[页面导航 · Navigation](unit-19.md#k63-04) | [小程序页面栈 · Page stack](atlas-25.md#kt63-01) <br>[底部标签栏 · Bottom tab bar](atlas-17.md#k37-05) <br>[面包屑导航 · Breadcrumb navigation](atlas-23.md#kx37-5b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [页面栈前后图<br>page stack trace](project-63.md#s04) |
| 05　[结构与样式 · Template and styles](unit-19.md#k63-05) | [页面模板 · WXML](atlas-25.md#kt63-03) <br>[样式表 · WXSS](atlas-25.md#kt63-04) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[组件变体 · Component variant](atlas-17.md#k37-10) | [两件展品的共用模板<br>shared exhibit template](project-63.md#s05) |
| 06　[状态更新 · View updates](unit-19.md#k63-06) | [视图数据更新 · setData](atlas-26.md#kt63-05) <br>[响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) <br>[派生状态 · Derived state](atlas-07.md#ko16-52) | [收藏前后计数<br>favourite count change](project-63.md#s06) |
| 07　[表单输入 · Form handling](unit-19.md#k63-07) | [字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[可见标签 · Visible label](atlas-24.md#kx56-2a) <br>[无障碍名称 · Accessible name](atlas-24.md#kx56-2b) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) | [输入校验消息<br>validation message](project-63.md#s07) |
| 08　[生命周期与缓存 · Lifecycle and cache](unit-19.md#k63-08) | [生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05) <br>[过期状态 · Stale state](atlas-07.md#ko16-6) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) | [过期缓存替换记录<br>cache refresh log](project-63.md#s08) |
| 09　[接口联调 · API integration](unit-19.md#k63-09) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) | [本地和模拟返回对照<br>local and mock responses](project-63.md#s09) |
| 10　[授权与最少采集 · Consent and minimisation](unit-19.md#k63-10) | [身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [拒绝授权后的参观路径<br>guest route](project-63.md#s10) |
| 11　[图片与导览文案 · Images and interpretation](unit-19.md#k63-11) | [替代文字 · Alt text](atlas-20.md#k56-01) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[展签 · Label](atlas-15.md#k19-10) <br>[对象存储 · Object storage](atlas-25.md#kt61-28) | [一张双语展签<br>bilingual exhibit label](project-63.md#s11) |
| 12　[收藏与失败恢复 · Favourites and recovery](unit-19.md#k63-12) | [幂等性 · Idempotency](atlas-13.md#k06-04) <br>[可撤销操作 · Undoable action](atlas-07.md#ko16-9) <br>[乐观更新 · Optimistic update](atlas-07.md#ko16-42) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) | [重复点击结果<br>repeated tap result](project-63.md#s12) |
| 13　[分包与性能 · Packages and speed](unit-19.md#k63-13) | [分包加载 · Subpackages](atlas-26.md#kt63-06) <br>[延迟加载 · Lazy loading](atlas-25.md#kt61-32) <br>[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a) | [入口包资源表<br>entry bundle manifest](project-63.md#s13) |
| 14　[无障碍走查 · Accessibility walkthrough](unit-19.md#k63-14) | [替代文字 · Alt text](atlas-20.md#k56-01) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) | [非视觉浏览顺序<br>nonvisual reading order](project-63.md#s14) |
| 15　[真机和弱网测试 · Devices and weak networks](unit-19.md#k63-15) | [体验版 · Trial build](atlas-26.md#kt63-07) <br>[连接状态 · Connection status](atlas-18.md#k40-14) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[偶发失败 · Flaky test](atlas-08.md#ko17-68) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [弱网回放记录<br>slow network replay](project-63.md#s15) |
| 16　[审核与交付 · Review and delivery](unit-19.md#k63-16) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) <br>[变更日志 · Changelog](atlas-13.md#k05-14) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [体验版审核包<br>review bundle](project-63.md#s16) |
| 17　[运行反馈与版本维护 · Feedback and updates](unit-19.md#k63-17) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[反馈聚类 · Feedback clustering](atlas-13.md#k05-16) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) | [失效入口修复单<br>broken entry repair](project-63.md#s17) |
| 18　[规格与变体 · Variants and sizing](unit-19.md#k71-03) | [商品变体 · Product variant](atlas-26.md#kt71-01) <br>[净尺寸 · Clear dimension](atlas-06.md#ko15-5) <br>[规格限制 · Specification limit](atlas-06.md#ko15-9) <br>[计量单位换算 · Unit conversion](atlas-06.md#ko15-18) <br>[公差 · Tolerance](atlas-06.md#ko15-22) <br>[参照物 · Scale reference](atlas-06.md#ko15-25) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) <br>[材质成分 · Material composition](atlas-06.md#ko15-39) <br>[净重 · Net weight](atlas-06.md#ko15-40) <br>[毛重 · Gross weight](atlas-06.md#ko15-41) | [两款规格对照<br>variant comparison](project-71.md#s03) |
| 19　[价格与组合 · Pricing and bundles](unit-19.md#k71-06) | [单位经济模型 · Unit economics model](atlas-13.md#k05-04) <br>[边际贡献 · Contribution margin](atlas-13.md#k05-07) <br>[价格锚点 · Price anchor](atlas-13.md#k05-08) <br>[满减门槛 · Spend threshold](atlas-16.md#k32-07) <br>[赠品成本 · Gift cost](atlas-23.md#kx32-5a) <br>[试用品成本 · Sample cost](atlas-23.md#kx32-5b) <br>[组合装 · Bundle](atlas-07.md#ko15-54) <br>[多件装 · Multipack](atlas-07.md#ko15-55) <br>[单位价格 · Unit price](atlas-07.md#ko15-56) <br>[计价单位 · Pricing unit](atlas-07.md#ko15-57) <br>[可选配件 · Optional accessory](atlas-07.md#ko15-58) | [套装单价试算<br>bundle unit price](project-71.md#s06) |
| 20　[库存与预留 · Inventory reservation](unit-19.md#k71-07) | [库存预留 · Stock reservation](atlas-26.md#kt71-03) <br>[安全库存 · Safety stock](atlas-17.md#k36-05) <br>[账实差异 · Book-to-stock variance](atlas-17.md#k36-07) <br>[库存周转天数 · Days of inventory](atlas-23.md#kx32-6a) <br>[补货提前期 · Replenishment lead time](atlas-23.md#kx32-6b) <br>[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a) <br>[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b) | [最后一件库存轨迹<br>last unit trace](project-71.md#s07) |
| 21　[购物车与结账 · Cart and checkout](unit-19.md#k71-08) | [结账流程 · Checkout](atlas-26.md#kt71-02) <br>[字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[弃购挽回 · Cart abandonment recovery](atlas-16.md#k32-08) | [试购路径<br>test checkout](project-71.md#s08) |
| 22　[支付通知 · Payment events](unit-19.md#k71-09) | [支付回调 · Webhook notification](atlas-25.md#kt61-27) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) | [重复通知记录<br>event replay](project-71.md#s09) |
| 23　[拣货和履约 · Picking and dispatch](unit-19.md#k71-11) | [订单履约 · Order fulfilment](atlas-26.md#kt71-05) <br>[拣货路径 · Pick path](atlas-17.md#k36-08) <br>[批次追溯 · Lot traceability](atlas-18.md#k42-11) <br>[包装清单 · Package contents](atlas-06.md#ko15-30) <br>[履约时效 · Fulfillment time](atlas-07.md#ko15-62) | [出库单样本<br>dispatch slip](project-71.md#s11) |
| 24　[退换与退款 · Returns and refunds](unit-19.md#k71-12) | [部分退款 · Partial refund](atlas-26.md#kt71-04) <br>[退货原因码 · Return reason code](atlas-17.md#k32-11) <br>[差评关键词 · Negative review keywords](atlas-17.md#k32-12) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) <br>[首解率 · First-contact resolution](atlas-17.md#k33-13) | [部分退回明细<br>partial return ledger](project-71.md#s12) |
| 25　[订单后台 · Order administration](unit-19.md#k71-13) | [管理后台 · Admin dashboard](atlas-23.md#kx37-7a) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) | [客服只读视图<br>support view](project-71.md#s13) |
| 26　[试单与对账 · Test order and reconciliation](unit-19.md#k71-17) | [银行对账单 · Bank statement](atlas-19.md#k53-03) <br>[未达账项 · Outstanding item](atlas-19.md#k53-04) <br>[勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [收付核对表<br>payment reconciliation](project-71.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[三亚学院微信小程序项目课 · University of Sanya mini-program project](https://iie.sanyau.edu.cn/2026/0610/c1904a456195/page.htm)　·　[宾夕法尼亚大学沃顿商学院营销分析 · Wharton marketing analytics](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/marketing-analytics-data-tools-and-techniques/)

**延伸阅读 · Companion studies**　[P63 Evaluating Digital Interaction Design in WeChat Mini-Programs for Cross-Cultural Appreciation of Nanchang Porcelain Panel Paintings](PROJECT-RESEARCH.md#p63)　·　[P82 Proximity Dimensions and Retail Location Choice: Evidence from Urban Supermarkets in Tangier, Morocco](PROJECT-RESEARCH.md#p82)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l509)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l511)

---

<a id="l511"></a>

## 511　社区报名与候补小程序 · Community booking mini program

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1098　门诊爽约与候补管理 · Clinic appointment recovery](prompts/cases-42.md#c1098)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-42.md#c1098)

> 按[门诊预约规则]写缺席提醒和候补顺位确认，不披露就诊内容。
>
> Write private no-show and standby notices under [clinic policy].

**交付 · Deliverable**　报名名额、候补递补与现场核验 · Capacity, waitlist promotion and check-in

23 个技能分区 · units　/　78 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“报名名额、候补递补与现场核验”缩成能单独检查的一个样本，用“限时占位”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Capacity, waitlist promotion and check-in). Annotate the first decision involving Timed seat hold. Save the original.

3. **变式 · Stress test**　加入“两人同时认领最后一席”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Last seat claimed twice. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　占位过期再通知下一人以免超额。按同一方法完成其余部分，交付“报名名额、候补递补与现场核验”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Wait for expiry before reoffering to prevent overlap. Apply the check across the full deliverable (Capacity, waitlist promotion and check-in). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 限时占位 · Timed seat hold

暂时为候补人保留一个空位

Reserve an opening for a set period

![限时占位 · Timed seat hold · 两人同时认领最后一席 · Last seat claimed twice → 占位过期再通知下一人以免超额 · Wait for expiry before reoffering to prevent overlap](figures/lab-511.png)

**初阶 · Start**

我是第一次做「社区报名与候补小程序」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“限时占位”（暂时为候补人保留一个空位），让我指出它在哪里起作用。说明离完成“报名名额、候补递补与现场核验”还差哪一步。

I am new to Community booking mini program. Ask who will use the result and what materials I have. Demonstrate Timed seat hold (Reserve an opening for a set period) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Capacity, waitlist promotion and check-in.

**中阶 · Compare**

为「社区报名与候补小程序」准备两版“报名名额、候补递补与现场核验”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“两人同时认领最后一席”。对照“限时占位”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Community booking mini program. Target — Capacity, waitlist promotion and check-in. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Last seat claimed twice. Use Timed seat hold to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「社区报名与候补小程序」的交付评审，审查[我的样稿与原始记录]。验收对象为“报名名额、候补递补与现场核验”。先独立判断，再处理“两人同时认领最后一席”。用“限时占位”复核这一方案——占位过期再通知下一人以免超额。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Community booking mini program. Deliverable — Capacity, waitlist promotion and check-in. Record your judgment before testing this change — Last seat claimed twice. Evaluate the following proposal using Timed seat hold — Wait for expiry before reoffering to prevent overlap. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两人同时认领最后一席。占位过期再通知下一人以免超额。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Last seat claimed twice. Wait for expiry before reoffering to prevent overlap. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 511　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[入口场景与用户需求 · Entry use cases](unit-19.md#k63-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[用户旅程图 · User journey map](atlas-23.md#kx37-2a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[痛点强度 · Pain severity](atlas-06.md#ko13-36) | [扫码任务卡<br>visitor task card](project-63.md#s01) |
| 02　[项目骨架与配置 · Project setup](unit-19.md#k63-02) | [入口点 · Entry point](atlas-13.md#k06-01) <br>[运行时依赖 · Runtime dependency](atlas-13.md#k06-06) <br>[运行环境 · Runtime environment](atlas-07.md#ko17-1) <br>[工作目录 · Working directory](atlas-07.md#ko17-17) <br>[相对路径 · Relative path](atlas-07.md#ko17-23) | [最小目录树<br>minimal file tree](project-63.md#s02) |
| 03　[扫码与分享 · Scan and share](unit-19.md#k63-03) | [页面路径参数 · Route parameters](atlas-25.md#kt63-02) <br>[深层链接 · Deep link](atlas-25.md#kt62-03) <br>[二维码静区 · QR quiet zone](atlas-01.md#ko2-26) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) | [错编号与有效编号两条路径<br>valid and invalid ID paths](project-63.md#s03) |
| 04　[页面导航 · Navigation](unit-19.md#k63-04) | [小程序页面栈 · Page stack](atlas-25.md#kt63-01) <br>[底部标签栏 · Bottom tab bar](atlas-17.md#k37-05) <br>[面包屑导航 · Breadcrumb navigation](atlas-23.md#kx37-5b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [页面栈前后图<br>page stack trace](project-63.md#s04) |
| 05　[结构与样式 · Template and styles](unit-19.md#k63-05) | [页面模板 · WXML](atlas-25.md#kt63-03) <br>[样式表 · WXSS](atlas-25.md#kt63-04) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[组件变体 · Component variant](atlas-17.md#k37-10) | [两件展品的共用模板<br>shared exhibit template](project-63.md#s05) |
| 06　[状态更新 · View updates](unit-19.md#k63-06) | [视图数据更新 · setData](atlas-26.md#kt63-05) <br>[响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[状态一致性 · State consistency](atlas-07.md#ko16-17) <br>[派生状态 · Derived state](atlas-07.md#ko16-52) | [收藏前后计数<br>favourite count change](project-63.md#s06) |
| 07　[表单输入 · Form handling](unit-19.md#k63-07) | [字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[可见标签 · Visible label](atlas-24.md#kx56-2a) <br>[无障碍名称 · Accessible name](atlas-24.md#kx56-2b) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) | [输入校验消息<br>validation message](project-63.md#s07) |
| 08　[生命周期与缓存 · Lifecycle and cache](unit-19.md#k63-08) | [生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05) <br>[过期状态 · Stale state](atlas-07.md#ko16-6) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) | [过期缓存替换记录<br>cache refresh log](project-63.md#s08) |
| 09　[接口联调 · API integration](unit-19.md#k63-09) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) | [本地和模拟返回对照<br>local and mock responses](project-63.md#s09) |
| 10　[授权与最少采集 · Consent and minimisation](unit-19.md#k63-10) | [身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [拒绝授权后的参观路径<br>guest route](project-63.md#s10) |
| 11　[收藏与失败恢复 · Favourites and recovery](unit-19.md#k63-12) | [幂等性 · Idempotency](atlas-13.md#k06-04) <br>[可撤销操作 · Undoable action](atlas-07.md#ko16-9) <br>[乐观更新 · Optimistic update](atlas-07.md#ko16-42) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) | [重复点击结果<br>repeated tap result](project-63.md#s12) |
| 12　[分包与性能 · Packages and speed](unit-19.md#k63-13) | [分包加载 · Subpackages](atlas-26.md#kt63-06) <br>[延迟加载 · Lazy loading](atlas-25.md#kt61-32) <br>[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a) | [入口包资源表<br>entry bundle manifest](project-63.md#s13) |
| 13　[无障碍走查 · Accessibility walkthrough](unit-19.md#k63-14) | [替代文字 · Alt text](atlas-20.md#k56-01) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) | [非视觉浏览顺序<br>nonvisual reading order](project-63.md#s14) |
| 14　[真机和弱网测试 · Devices and weak networks](unit-19.md#k63-15) | [体验版 · Trial build](atlas-26.md#kt63-07) <br>[连接状态 · Connection status](atlas-18.md#k40-14) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[偶发失败 · Flaky test](atlas-08.md#ko17-68) <br>[超时 · Timeout](atlas-08.md#ko17-74) | [弱网回放记录<br>slow network replay](project-63.md#s15) |
| 15　[审核与交付 · Review and delivery](unit-19.md#k63-16) | [验收标准 · Acceptance criteria](atlas-15.md#k21-12) <br>[变更日志 · Changelog](atlas-13.md#k05-14) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [体验版审核包<br>review bundle](project-63.md#s16) |
| 16　[运行反馈与版本维护 · Feedback and updates](unit-19.md#k63-17) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[反馈聚类 · Feedback clustering](atlas-13.md#k05-16) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) | [失效入口修复单<br>broken entry repair](project-63.md#s17) |
| 17　[社区需求调查 · Community needs assessments](unit-17.md#k55-06) | [抽样框 · Sampling frame](atlas-19.md#k55-06) | [抽样框遗漏的人群<br>population missing from frame](studio-55.md#t55-06) |
| 18　[居民议事与社区公约 · Neighborhood meetings](unit-17.md#k55-07) | [议事规则 · Rules of procedure](atlas-19.md#k55-07) | [出席人数与适用议事条文<br>attendance count and applicable rule](studio-55.md#t55-07) |
| 19　[志愿者招募与培训 · Volunteer recruitment and training](unit-17.md#k55-08) | [岗位说明书 · Job description](atlas-19.md#k55-08) | [重叠任务的责任归属<br>owner of overlapping task](studio-55.md#t55-08) |
| 20　[公益项目设计与资助申请 · Nonprofit projects and grants](unit-17.md#k55-09) | [逻辑框架 · Logical framework](atlas-19.md#k55-09) | [产出与目标结果的指标差异<br>output and outcome measures](studio-55.md#t55-09) |
| 21　[公共文化与图书馆活动 · Library and cultural programs](unit-17.md#k55-12) | [无障碍设计 · Accessible design](atlas-20.md#k55-12) | [无需扫码的等效报名途径<br>equivalent sign-up without scanning](studio-55.md#t55-12) |
| 22　[活动方案与经费预算 · Event proposals and budgets](unit-11.md#k35-01) | [活动预算 · Event budget](atlas-17.md#k35-01) | [场地费变化后的预算余量<br>budget remaining after venue fees](studio-35.md#t35-01) |
| 23　[报名表、签到与分组 · Registration and check-in](unit-11.md#k35-02) | [签到表 · Sign-in sheet](atlas-17.md#k35-02) | [重复票号的签到状态<br>check-in state of duplicate ticket](studio-35.md#t35-02) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[三亚学院微信小程序项目课 · University of Sanya mini-program project](https://iie.sanyau.edu.cn/2026/0610/c1904a456195/page.htm)　·　[哈佛大学肯尼迪政府学院 · 循证政策分析课程 · Harvard Kennedy School · Evidence-based policy analysis](https://www.hks.harvard.edu/index.php/courses/policy-analysis-tool-evidence-based-decision-making)

**延伸阅读 · Companion studies**　[P63 Evaluating Digital Interaction Design in WeChat Mini-Programs for Cross-Cultural Appreciation of Nanchang Porcelain Panel Paintings](PROJECT-RESEARCH.md#p63)　·　[R72 公共讨论与信任 · Public deliberation](STUDIO-RESEARCH.md#r72)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l510)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l512)

---

<a id="l512"></a>

## 512　家庭共享控制面板 · Shared household controls

**交付 · Deliverable**　分角色界面、离线操作与手动接管 · Role-based controls, offline mode and override

22 个技能分区 · units　/　102 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“分角色界面、离线操作与手动接管”缩成能单独检查的一个样本，用“共享可见性”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Role-based controls, offline mode and override). Annotate the first decision involving Shared visibility. Save the original.

3. **变式 · Stress test**　加入“访客屏幕显示私人日程”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Guest screen reveals private events. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按角色预览以发现误公开。按同一方法完成其余部分，交付“分角色界面、离线操作与手动接管”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Preview as each role to catch disclosure. Apply the check across the full deliverable (Role-based controls, offline mode and override). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 共享可见性 · Shared visibility

每位成员可以看到的信息范围

Information each member can view

![共享可见性 · Shared visibility · 访客屏幕显示私人日程 · Guest screen reveals private events → 按角色预览以发现误公开 · Preview as each role to catch disclosure](figures/lab-512.png)

**初阶 · Start**

我是第一次做「家庭共享控制面板」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“共享可见性”（每位成员可以看到的信息范围），让我指出它在哪里起作用。说明离完成“分角色界面、离线操作与手动接管”还差哪一步。

I am new to Shared household controls. Ask who will use the result and what materials I have. Demonstrate Shared visibility (Information each member can view) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Role-based controls, offline mode and override.

**中阶 · Compare**

为「家庭共享控制面板」准备两版“分角色界面、离线操作与手动接管”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“访客屏幕显示私人日程”。对照“共享可见性”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Shared household controls. Target — Role-based controls, offline mode and override. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Guest screen reveals private events. Use Shared visibility to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「家庭共享控制面板」的交付评审，审查[我的样稿与原始记录]。验收对象为“分角色界面、离线操作与手动接管”。先独立判断，再处理“访客屏幕显示私人日程”。用“共享可见性”复核这一方案——按角色预览以发现误公开。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Shared household controls. Deliverable — Role-based controls, offline mode and override. Record your judgment before testing this change — Guest screen reveals private events. Evaluate the following proposal using Shared visibility — Preview as each role to catch disclosure. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

访客屏幕显示私人日程。按角色预览以发现误公开。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Guest screen reveals private events. Preview as each role to catch disclosure. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 512　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[移动用户与情境 · Mobile contexts](unit-19.md#k62-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[问题访谈 · Problem interview](atlas-05.md#ko13-1) <br>[待办任务 · Jobs to be done](atlas-06.md#ko13-33) <br>[绕行方案 · Workaround](atlas-06.md#ko13-37) | [野外记录情境图<br>field-use sketch](project-62.md#s01) |
| 02　[原生与跨平台 · Native and cross-platform](unit-19.md#k62-02) | [原生应用 · Native app](atlas-25.md#kt62-01) <br>[跨平台框架 · Cross-platform framework](atlas-25.md#kt62-02) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) | [设备覆盖表<br>device coverage](project-62.md#s02) |
| 03　[首版范围 · First release scope](unit-19.md#k62-03) | [纵向切片 · Vertical slice](atlas-07.md#ko16-4) <br>[范围裁剪 · Scope reduction](atlas-07.md#ko16-11) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) <br>[验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[路线图 · Roadmap](atlas-13.md#k05-12) | [首版取舍清单<br>release scope](project-62.md#s03) |
| 04　[页面流程 · Screen flow](unit-19.md#k62-04) | [信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[用户旅程图 · User journey map](atlas-23.md#kx37-2a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[线框图 · Wireframe](atlas-23.md#kx37-3b) | [三屏线框图<br>three screens](project-62.md#s04) |
| 05　[移动导航 · Navigation](unit-19.md#k62-05) | [深层链接 · Deep link](atlas-25.md#kt62-03) <br>[底部标签栏 · Bottom tab bar](atlas-17.md#k37-05) <br>[新手引导 · Onboarding tour](atlas-23.md#kx37-8b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [通知直达和返回路径<br>entry and back path](project-62.md#s05) |
| 06　[屏幕与触控 · Screen and touch](unit-19.md#k62-06) | [安全区域 · Safe area](atlas-25.md#kt62-04) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[对比度阈值 · Contrast threshold](atlas-17.md#k37-11) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[触控目标 · Touch target](atlas-20.md#k56-10) | [触控边界图<br>tap boundaries](project-62.md#s06) |
| 07　[组件和设计系统 · Components](unit-19.md#k62-07) | [组件变体 · Component variant](atlas-17.md#k37-10) <br>[过渡时长 · Transition duration](atlas-17.md#k37-12) <br>[设计令牌 · Design token](atlas-25.md#kt61-21) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) | [保存按钮状态表<br>save states](project-62.md#s07) |
| 08　[应用生命周期 · App lifecycle](unit-19.md#k62-09) | [生命周期钩子 · Lifecycle hook](atlas-13.md#k06-05) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) <br>[状态机 · State machine](atlas-07.md#ko16-64) <br>[生命周期 · Lifecycle](atlas-07.md#ko17-18) <br>[资源释放 · Resource cleanup](atlas-07.md#ko17-32) | [中断与恢复时间线<br>interruption trace](project-62.md#s09) |
| 09　[记录模型 · Record model](unit-19.md#k62-10) | [数据模型 · Data model](atlas-07.md#ko16-45) <br>[唯一标识符 · Unique identifier](atlas-07.md#ko16-46) <br>[数组 · Array](atlas-07.md#ko16-47) <br>[对象 · Object](atlas-07.md#ko16-48) <br>[映射表 · Map](atlas-07.md#ko16-49) <br>[集合 · Set](atlas-07.md#ko16-50) <br>[不可变更新 · Immutable update](atlas-07.md#ko16-51) <br>[派生状态 · Derived state](atlas-07.md#ko16-52) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[外键约束 · Foreign key constraint](atlas-13.md#k06-08) | [两条同名观察样本<br>two same-name sightings](project-62.md#s10) |
| 10　[编辑与校验 · Input and validation](unit-19.md#k62-11) | [内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[提交后校验 · Post-submission validation](atlas-23.md#kx37-6b) <br>[输入规范化 · Input normalization](atlas-07.md#ko16-2) <br>[可撤销操作 · Undoable action](atlas-07.md#ko16-9) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) <br>[空白字符 · Whitespace](atlas-07.md#ko16-22) <br>[内联校验 · Inline validation](atlas-07.md#ko16-41) | [空输入反馈<br>empty input feedback](project-62.md#s11) |
| 11　[设备能力与许可 · Device features and consent](unit-19.md#k62-12) | [最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[降级方案 · Graceful degradation](atlas-07.md#ko16-16) <br>[替代文字 · Alt text](atlas-20.md#k56-01) | [拒绝相机后的界面<br>denial fallback](project-62.md#s12) |
| 12　[数据持久化 · Persistence](unit-19.md#k62-13) | [离线优先 · Offline first](atlas-25.md#kt62-05) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) | [断网重开记录<br>offline reopen trace](project-62.md#s13) |
| 13　[网络与同步 · Network and sync](unit-19.md#k62-14) | [冲突解决 · Conflict resolution](atlas-25.md#kt62-06) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[请求序号 · Request sequence number](atlas-07.md#ko16-63) <br>[连接状态 · Connection status](atlas-18.md#k40-14) | [冲突副本去向<br>conflict record](project-62.md#s14) |
| 14　[登录与通知 · Sign-in and alerts](unit-19.md#k62-15) | [推送通知 · Push notification](atlas-25.md#kt62-07) <br>[会话 · Session](atlas-25.md#kt61-25) <br>[身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) | [通知撤回测试<br>opt-out test](project-62.md#s15) |
| 15　[本地化与无障碍 · Localization and access](unit-19.md#k62-16) | [国际化 · Internationalisation](atlas-25.md#kt61-29) <br>[本地化 · Localization](atlas-16.md#k25-10) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) | [英文大字体截屏<br>large-text screenshot](project-62.md#s16) |
| 16　[单元与用户测试 · Automated and user tests](unit-19.md#k62-18) | [测试用例 · Test case](atlas-07.md#ko16-27) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) | [重复保存测试用例<br>duplicate-save test](project-62.md#s18) |
| 17　[故障定位 · Crash triage](unit-19.md#k62-19) | [崩溃报告 · Crash report](atlas-25.md#kt62-09) <br>[实际行为 · Actual behavior](atlas-07.md#ko17-4) <br>[调用栈 · Call stack](atlas-07.md#ko17-5) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) <br>[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10) <br>[堆栈回溯 · Traceback](atlas-07.md#ko17-12) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[偶发失败 · Flaky test](atlas-08.md#ko17-68) | [崩溃复现脚本<br>crash reproduction](project-62.md#s19) |
| 18　[升级、迁移与支持 · Upgrades and support](unit-19.md#k62-21) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) <br>[向后兼容 · Backward compatibility](atlas-13.md#k06-17) <br>[回滚 · Rollback](atlas-07.md#ko17-27) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) | [跨版本数据核对<br>upgrade reconciliation](project-62.md#s21) |
| 19　[家庭作息与接送表 · Family routines and school runs](unit-14.md#k45-02) | [接送接力 · Pickup handoff](atlas-18.md#k45-02) | [尚未确认的接送环节<br>unconfirmed pickup handover](studio-45.md#t45-02) |
| 20　[家庭规则与屏幕时间约定 · Family rules and screen time](unit-14.md#k45-06) | [家庭媒体使用约定 · Family media agreement](atlas-18.md#k45-06) | [作业与娱乐的分开计时<br>separate school and leisure time](studio-45.md#t45-06) |
| 21　[照护轮班与信息交接 · Caregiver rosters and handovers](unit-14.md#k45-12) | [交接班 · Shift handover](atlas-18.md#k45-12) | [交班两份记录的冲突点<br>discrepancy between shift notes](studio-45.md#t45-12) |
| 22　[隐私设置与个人数据管理 · Privacy settings and personal data](unit-13.md#k40-12) | [数据最小化 · Data minimization](atlas-18.md#k40-12) | [用途未说明的字段<br>fields lacking a stated purpose](studio-40.md#t40-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[斯坦福大学 CS193p · Stanford CS193p](https://cs193p.sites.stanford.edu/)　·　[卡内基梅隆大学物联网设计 · CMU Designing for the Internet of Things](https://www.architecture.cmu.edu/courses/fall-2025/designing-internet-things)

**延伸阅读 · Companion studies**　[P62 MobileDev-Bench: A Benchmark for Issue Resolution in Mobile Application Development](PROJECT-RESEARCH.md#p62)　·　[P85 From Rights to Rites: Expectations Management in Smart-Home AI](PROJECT-RESEARCH.md#p85)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l511)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l513)

---

<a id="l513"></a>

## 513　群聊问答与值班助手 · Community support bot

**交付 · Deliverable**　群规问答、人工接管与答复审计 · Group FAQ, human escalation and response audit

23 个技能分区 · units　/　94 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“群规问答、人工接管与答复审计”缩成能单独检查的一个样本，用“人工接管”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Group FAQ, human escalation and response audit). Annotate the first decision involving Human takeover. Save the original.

3. **变式 · Stress test**　加入“人工接手后机器人仍回复”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Bot replies after handoff. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　切换唯一答复人以免指令冲突。按同一方法完成其余部分，交付“群规问答、人工接管与答复审计”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Assign one responder to avoid conflicting replies. Apply the check across the full deliverable (Group FAQ, human escalation and response audit). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 人工接管 · Human takeover

由值班人接替自动答复

On-duty staff assume the conversation

![人工接管 · Human takeover · 人工接手后机器人仍回复 · Bot replies after handoff → 切换唯一答复人以免指令冲突 · Assign one responder to avoid conflicting replies](figures/lab-513.png)

**初阶 · Start**

我是第一次做「群聊问答与值班助手」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“人工接管”（由值班人接替自动答复），让我指出它在哪里起作用。说明离完成“群规问答、人工接管与答复审计”还差哪一步。

I am new to Community support bot. Ask who will use the result and what materials I have. Demonstrate Human takeover (On-duty staff assume the conversation) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Group FAQ, human escalation and response audit.

**中阶 · Compare**

为「群聊问答与值班助手」准备两版“群规问答、人工接管与答复审计”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“人工接手后机器人仍回复”。对照“人工接管”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Community support bot. Target — Group FAQ, human escalation and response audit. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Bot replies after handoff. Use Human takeover to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「群聊问答与值班助手」的交付评审，审查[我的样稿与原始记录]。验收对象为“群规问答、人工接管与答复审计”。先独立判断，再处理“人工接手后机器人仍回复”。用“人工接管”复核这一方案——切换唯一答复人以免指令冲突。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Community support bot. Deliverable — Group FAQ, human escalation and response audit. Record your judgment before testing this change — Bot replies after handoff. Evaluate the following proposal using Human takeover — Assign one responder to avoid conflicting replies. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

人工接手后机器人仍回复。切换唯一答复人以免指令冲突。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Bot replies after handoff. Assign one responder to avoid conflicting replies. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 513　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[任务边界和转人工 · Scope and escalation](unit-19.md#k65-01) | [工作流 · Workflow](atlas-21.md#kx11-1a) <br>[智能体 · Agent](atlas-21.md#kx11-1b) <br>[角色提示 · Role prompt](atlas-14.md#k11-04) <br>[任务规格化 · Task specification](atlas-13.md#k08-02) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) | [允许与禁止动作清单<br>allowed and excluded actions](project-65.md#s01) |
| 02　[模型选择 · Model selection](unit-19.md#k65-02) | [模型匹配 · Model fit](atlas-13.md#k08-03) <br>[评估基准 · Benchmark](atlas-21.md#kx08-8a) <br>[基线模型 · Baseline model](atlas-17.md#k39-01) <br>[混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [同题模型比较<br>model comparison](project-65.md#s02) |
| 03　[提示与上下文 · Instructions and context](unit-19.md#k65-03) | [提示词 · Prompt](atlas-21.md#kx08-1a) <br>[系统提示 · System prompt](atlas-21.md#kx08-1b) <br>[用户消息 · User message](atlas-21.md#kx08-2a) <br>[上下文窗口 · Context window](atlas-21.md#kx08-2b) <br>[角色限定 · Role scoping](atlas-13.md#k08-05) <br>[对照示例 · Contrastive examples](atlas-13.md#k08-06) <br>[优先级排序 · Priority ordering](atlas-13.md#k08-08) | [带段号的上下文样本<br>numbered context](project-65.md#s03) |
| 04　[采样与输出控制 · Sampling controls](unit-19.md#k65-04) | [温度参数 · Temperature](atlas-21.md#kx08-3a) <br>[最大生成长度 · Max tokens](atlas-21.md#kx08-3b) <br>[停止序列 · Stop sequence](atlas-21.md#kx08-4a) <br>[采样方法 · Sampling method](atlas-21.md#kx08-4b) <br>[结构化输出 · Structured output](atlas-13.md#k08-09) | [两次输出差异表<br>output diff](project-65.md#s04) |
| 05　[资料入库 · Source ingestion](unit-19.md#k65-05) | [版面分析 · Layout analysis](atlas-14.md#k10-01) <br>[文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[时效标记 · Expiry marker](atlas-14.md#k10-13) <br>[切块 · Chunking](atlas-14.md#k11-07) | [带版本的段落集<br>versioned passages](project-65.md#s05) |
| 06　[检索和重排 · Retrieval and ranking](unit-19.md#k65-07) | [检索增强生成 · Retrieval-augmented generation (RAG)](atlas-14.md#k11-06) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[混合检索 · Hybrid search](atlas-26.md#kt69-03) | [前五段检索记录<br>top five hits](project-65.md#s07) |
| 07　[来源与拒答 · Attribution and abstention](unit-19.md#k65-08) | [依据性 · Groundedness](atlas-26.md#kt65-03) <br>[拒答条件 · Abstention rule](atlas-26.md#kt65-04) <br>[依据材料作答 · Grounding](atlas-13.md#k08-04) <br>[幻觉检测 · Hallucination detection](atlas-13.md#k08-14) <br>[答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [应答与拒答对照<br>answer and abstention pair](project-65.md#s08) |
| 08　[调用协议 · Tool interfaces](unit-19.md#k65-09) | [工具契约 · Tool contract](atlas-26.md#kt65-01) <br>[连接器 · Connector](atlas-14.md#k11-01) <br>[工具选择 · Tool selection](atlas-21.md#kx11-4a) <br>[工具调用 · Tool invocation](atlas-21.md#kx11-4b) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[契约测试 · Contract test](atlas-13.md#k06-14) | [只读调用样例<br>read-only request](project-65.md#s09) |
| 09　[状态与短期记忆 · State and working memory](unit-19.md#k65-10) | [检查点 · Checkpoint](atlas-14.md#k11-08) <br>[上下文交接 · Context handoff](atlas-13.md#k08-12) <br>[内存状态 · In-memory state](atlas-07.md#ko16-25) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [跨轮状态表<br>turn history](project-65.md#s10) |
| 10　[多步任务规划 · Planning](unit-19.md#k65-11) | [检查点 · Checkpoint](atlas-13.md#k08-07) <br>[优先级排序 · Priority ordering](atlas-13.md#k08-08) <br>[触发器 · Trigger](atlas-14.md#k11-02) <br>[队列 · Queue](atlas-14.md#k11-03) <br>[断点续跑 · Resume from checkpoint](atlas-21.md#kx11-8a) <br>[从头重跑 · Rerun from scratch](atlas-21.md#kx11-8b) | [每步停止条件<br>stop rules](project-65.md#s11) |
| 11　[人工确认 · Human approval](unit-19.md#k65-12) | [人工确认 · Human approval](atlas-14.md#k11-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[人工复核队列 · Human review queue](atlas-26.md#kt87-01) | [待确认草稿<br>approval draft](project-65.md#s12) |
| 12　[多角色交接 · Agent handovers](unit-19.md#k65-13) | [角色提示 · Role prompt](atlas-14.md#k11-04) <br>[交接协议 · Handoff protocol](atlas-14.md#k11-10) <br>[RACI矩阵 · RACI matrix](atlas-15.md#k21-06) | [交接字段表<br>handoff fields](project-65.md#s13) |
| 13　[超时、重试与幂等 · Timeouts and retries](unit-19.md#k65-14) | [超时 · Timeout](atlas-08.md#ko17-74) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) | [超时后调用次数<br>retry count](project-65.md#s14) |
| 14　[受限运行环境 · Bounded execution](unit-19.md#k65-15) | [沙箱 · Sandbox](atlas-14.md#k11-14) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [最少数据清单<br>minimum inputs](project-65.md#s15) |
| 15　[盲测与回归 · Blind and regression tests](unit-19.md#k65-16) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[回归测试 · Regression test](atlas-14.md#k11-12) <br>[回归测试 · Regression testing](atlas-21.md#kx08-8b) <br>[差异比对 · Diff comparison](atlas-13.md#k08-10) <br>[数据泄漏 · Data leakage](atlas-17.md#k39-03) <br>[分层抽样 · Stratified sampling](atlas-17.md#k39-04) | [留出题评分表<br>held-out rubric](project-65.md#s16) |
| 16　[调用轨迹与故障归因 · Traces and diagnosis](unit-19.md#k65-17) | [调用轨迹 · Execution trace](atlas-26.md#kt65-06) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) <br>[根因分析 · Root cause analysis](atlas-08.md#ko17-75) | [失败步骤标记<br>failure annotation](project-65.md#s17) |
| 17　[界面反馈 · Response UI](unit-19.md#k65-19) | [空状态 · Empty state](atlas-17.md#k37-08) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) | [无答案状态文案<br>no-answer copy](project-65.md#s19) |
| 18　[试用与上线 · Pilot and launch](unit-19.md#k65-20) | [试点 · Pilot](atlas-26.md#kt81-02) <br>[功能开关 · Feature flag](atlas-25.md#kt61-37) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [试用退出条件<br>pilot exit rule](project-65.md#s20) |
| 19　[监测与停用 · Monitoring and retirement](unit-19.md#k65-21) | [概念漂移 · Concept drift](atlas-17.md#k39-12) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) | [下线后替代查询路径<br>fallback lookup](project-65.md#s21) |
| 20　[直播控场与评论管理 · Live moderation](unit-10.md#k31-08) | [弹幕节奏 · Chat cadence](atlas-16.md#k31-08) | [重复问题与独立提问人数<br>repeats and unique questioners](studio-31.md#t31-08) |
| 21　[社群入群与新人引导 · Community onboarding](unit-10.md#k31-09) | [入群门槛 · Entry gate](atlas-16.md#k31-09) | [新人首次可见的规则<br>first rule a newcomer encounters](studio-31.md#t31-09) |
| 22　[社群规则与争议处理 · Community standards and conflicts](unit-10.md#k31-10) | [群规公示 · Rule posting](atlas-16.md#k31-10) | [两条规则的冲突情境<br>case where both rules conflict](studio-31.md#t31-10) |
| 23　[账号数据诊断与复盘 · Channel analytics](unit-10.md#k31-13) | [留存曲线 · Retention curve](atlas-16.md#k31-13) | [新老观众各自留存率<br>retention by audience tenure](studio-31.md#t31-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)　·　[科罗拉多大学博尔德分校 · 社交媒体内容与策略 · University of Colorado Boulder · Social media content and strategy](https://www.coursera.org/learn/social-media-content-and-strategy/)

**延伸阅读 · Companion studies**　[P65 Towards a Science of AI Agent Reliability](PROJECT-RESEARCH.md#p65)　·　[R31 平台与好奇心 · Curiosity by design](STUDIO-RESEARCH.md#r31)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l512)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l514)

---

<a id="l514"></a>

## 514　电商无障碍结账改造 · Accessible checkout redesign

**交付 · Deliverable**　表单纠错、读屏流程与订单完成复测 · Form errors, screen reader flow and order retest

25 个技能分区 · units　/　162 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“表单纠错、读屏流程与订单完成复测”缩成能单独检查的一个样本，用“错误摘要”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Form errors, screen reader flow and order retest). Annotate the first decision involving Error summary. Save the original.

3. **变式 · Stress test**　加入“付款失败后焦点回到页头”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Focus jumps to top after failure. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　聚焦错误摘要以便键盘用户修正。按同一方法完成其余部分，交付“表单纠错、读屏流程与订单完成复测”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Focus summary to support keyboard recovery. Apply the check across the full deliverable (Form errors, screen reader flow and order retest). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 错误摘要 · Error summary

把表单问题集中列出并指回原字段

List errors with links to affected fields

![错误摘要 · Error summary · 付款失败后焦点回到页头 · Focus jumps to top after failure → 聚焦错误摘要以便键盘用户修正 · Focus summary to support keyboard recovery](figures/lab-514.png)

**初阶 · Start**

我是第一次做「电商无障碍结账改造」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“错误摘要”（把表单问题集中列出并指回原字段），让我指出它在哪里起作用。说明离完成“表单纠错、读屏流程与订单完成复测”还差哪一步。

I am new to Accessible checkout redesign. Ask who will use the result and what materials I have. Demonstrate Error summary (List errors with links to affected fields) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Form errors, screen reader flow and order retest.

**中阶 · Compare**

为「电商无障碍结账改造」准备两版“表单纠错、读屏流程与订单完成复测”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“付款失败后焦点回到页头”。对照“错误摘要”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Accessible checkout redesign. Target — Form errors, screen reader flow and order retest. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Focus jumps to top after failure. Use Error summary to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「电商无障碍结账改造」的交付评审，审查[我的样稿与原始记录]。验收对象为“表单纠错、读屏流程与订单完成复测”。先独立判断，再处理“付款失败后焦点回到页头”。用“错误摘要”复核这一方案——聚焦错误摘要以便键盘用户修正。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Accessible checkout redesign. Deliverable — Form errors, screen reader flow and order retest. Record your judgment before testing this change — Focus jumps to top after failure. Evaluate the following proposal using Error summary — Focus summary to support keyboard recovery. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

付款失败后焦点回到页头。聚焦错误摘要以便键盘用户修正。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Focus jumps to top after failure. Focus summary to support keyboard recovery. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 514　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[页面布局与栅格 · Layout and grids](unit-19.md#k61-07) | [流式网格 · Fluid grid](atlas-25.md#kt61-20) <br>[视觉层级 · Visual hierarchy](atlas-23.md#kx37-1b) <br>[线框图 · Wireframe](atlas-23.md#kx37-3b) <br>[网格系统 · Grid system](atlas-01.md#ko2-5) <br>[视觉动线 · Visual flow](atlas-01.md#ko2-7) <br>[留白 · White space](atlas-01.md#ko2-24) <br>[基线网格 · Baseline grid](atlas-01.md#ko2-28) <br>[行长 · Line length](atlas-01.md#ko2-38) <br>[分栏 · Columns](atlas-01.md#ko2-44) <br>[栏间距 · Gutter](atlas-01.md#ko2-45) <br>[版心 · Type area](atlas-01.md#ko2-46) <br>[模块网格 · Modular grid](atlas-01.md#ko2-47) <br>[跨栏 · Column span](atlas-01.md#ko2-48) <br>[邻近原则 · Proximity](atlas-01.md#ko2-49) | [宽窄屏栅格图<br>grid at two widths](project-61.md#s07) |
| 02　[网页字体 · Web typography](unit-19.md#k61-09) | [双语排版 · Bilingual typography](atlas-01.md#ko2-18) <br>[字距 · Tracking](atlas-01.md#ko2-21) <br>[行距 · Leading](atlas-01.md#ko2-22) <br>[孤行 · Orphan line](atlas-01.md#ko2-32) <br>[字体家族 · Typeface family](atlas-01.md#ko2-33) <br>[字重 · Font weight](atlas-01.md#ko2-34) <br>[字宽 · Type width](atlas-01.md#ko2-35) <br>[字号 · Type size](atlas-01.md#ko2-36) <br>[小写字高 · x-height](atlas-01.md#ko2-37) <br>[段前距 · Space before](atlas-01.md#ko2-39) <br>[齐左 · Flush left](atlas-01.md#ko2-40) <br>[两端对齐 · Justification](atlas-01.md#ko2-41) <br>[悬挂标点 · Hanging punctuation](atlas-01.md#ko2-42) <br>[避头尾 · Line breaking rules](atlas-01.md#ko2-43) | [中英混排字样<br>bilingual type specimen](project-61.md#s09) |
| 03　[交互动效 · Motion and feedback](unit-19.md#k61-13) | [过渡时长 · Transition duration](atlas-17.md#k37-12) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) <br>[尾沿防抖 · Trailing debounce](atlas-21.md#kx06-3a) <br>[节流 · Throttle](atlas-21.md#kx06-3b) <br>[响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[事件冒泡 · Event bubbling](atlas-07.md#ko16-55) <br>[事件委托 · Event delegation](atlas-07.md#ko16-56) | [减少动态效果的替代帧<br>reduced-motion frame](project-61.md#s13) |
| 04　[响应式设计 · Responsive layouts](unit-19.md#k61-14) | [容器查询 · Container query](atlas-25.md#kt61-19) <br>[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[安全区域 · Safe area](atlas-25.md#kt62-04) | [横屏与竖屏对照<br>portrait and landscape pair](project-61.md#s14) |
| 05　[前端组件 · Frontend components](unit-19.md#k61-15) | [设计令牌 · Design token](atlas-25.md#kt61-21) <br>[加载骨架 · Skeleton screen](atlas-25.md#kt61-40) <br>[组件变体 · Component variant](atlas-17.md#k37-10) <br>[字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[提交后校验 · Post-submission validation](atlas-23.md#kx37-6b) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[表单重置 · Form reset](atlas-07.md#ko16-1) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) <br>[空状态 · Empty state](atlas-07.md#ko16-23) <br>[语义化标记 · Semantic HTML](atlas-07.md#ko16-31) <br>[焦点管理 · Focus management](atlas-07.md#ko16-37) <br>[可访问名称 · Accessible name](atlas-07.md#ko16-39) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) <br>[内联校验 · Inline validation](atlas-07.md#ko16-41) <br>[乐观更新 · Optimistic update](atlas-07.md#ko16-42) | [卡片状态表<br>card state table](project-61.md#s15) |
| 06　[后端开发 · Backend development](unit-19.md#k61-16) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[请求序号 · Request sequence number](atlas-07.md#ko16-63) <br>[状态机 · State machine](atlas-07.md#ko16-64) <br>[异常传播 · Error propagation](atlas-07.md#ko16-65) | [请求和返回样本<br>request and response pair](project-61.md#s16) |
| 07　[用户系统 · Accounts and access](unit-19.md#k61-18) | [会话 · Session](atlas-25.md#kt61-25) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) <br>[身份验证 · Authentication](atlas-24.md#kx40-2a) <br>[授权 · Authorization](atlas-24.md#kx40-2b) <br>[多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) | [匿名和编辑者权限表<br>guest and editor rights](project-61.md#s18) |
| 08　[订单与支付 · Orders and payments](unit-19.md#k61-20) | [支付回调 · Webhook notification](atlas-25.md#kt61-27) <br>[结账流程 · Checkout](atlas-26.md#kt71-02) <br>[库存预留 · Stock reservation](atlas-26.md#kt71-03) <br>[部分退款 · Partial refund](atlas-26.md#kt71-04) <br>[订单履约 · Order fulfilment](atlas-26.md#kt71-05) <br>[套餐权益 · Entitlement](atlas-26.md#kt66-03) <br>[按比例计费 · Proration](atlas-26.md#kt66-04) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) | [测试订单流水<br>test order ledger](project-61.md#s20) |
| 09　[网站安全与隐私 · Protection and privacy](unit-19.md#k61-26) | [多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [字段保留与删除表<br>field retention plan](project-61.md#s26) |
| 10　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |
| 11　[数据分析 · Site analytics](unit-19.md#k61-30) | [指标口径 · Metric definition](atlas-17.md#k38-01) <br>[事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[同期群 · Cohort](atlas-17.md#k38-07) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) <br>[流失漏斗 · Churn funnel](atlas-13.md#k05-15) <br>[留存率 · Retention rate](atlas-05.md#ko13-16) <br>[行为指标 · Behavioral metric](atlas-06.md#ko13-25) <br>[激活事件 · Activation event](atlas-06.md#ko13-29) <br>[同期群 · Cohort](atlas-06.md#ko13-30) <br>[护栏指标 · Guardrail metric](atlas-06.md#ko13-31) <br>[任务成功率 · Task success rate](atlas-06.md#ko13-54) | [搜索到复制的事件表<br>search to copy event log](project-61.md#s30) |
| 12　[规格与变体 · Variants and sizing](unit-19.md#k71-03) | [商品变体 · Product variant](atlas-26.md#kt71-01) <br>[净尺寸 · Clear dimension](atlas-06.md#ko15-5) <br>[规格限制 · Specification limit](atlas-06.md#ko15-9) <br>[计量单位换算 · Unit conversion](atlas-06.md#ko15-18) <br>[公差 · Tolerance](atlas-06.md#ko15-22) <br>[参照物 · Scale reference](atlas-06.md#ko15-25) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) <br>[材质成分 · Material composition](atlas-06.md#ko15-39) <br>[净重 · Net weight](atlas-06.md#ko15-40) <br>[毛重 · Gross weight](atlas-06.md#ko15-41) | [两款规格对照<br>variant comparison](project-71.md#s03) |
| 13　[库存与预留 · Inventory reservation](unit-19.md#k71-07) | [库存预留 · Stock reservation](atlas-26.md#kt71-03) <br>[安全库存 · Safety stock](atlas-17.md#k36-05) <br>[账实差异 · Book-to-stock variance](atlas-17.md#k36-07) <br>[库存周转天数 · Days of inventory](atlas-23.md#kx32-6a) <br>[补货提前期 · Replenishment lead time](atlas-23.md#kx32-6b) <br>[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a) <br>[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b) | [最后一件库存轨迹<br>last unit trace](project-71.md#s07) |
| 14　[购物车与结账 · Cart and checkout](unit-19.md#k71-08) | [结账流程 · Checkout](atlas-26.md#kt71-02) <br>[字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[弃购挽回 · Cart abandonment recovery](atlas-16.md#k32-08) | [试购路径<br>test checkout](project-71.md#s08) |
| 15　[支付通知 · Payment events](unit-19.md#k71-09) | [支付回调 · Webhook notification](atlas-25.md#kt61-27) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) <br>[幂等性 · Idempotency](atlas-14.md#k11-11) | [重复通知记录<br>event replay](project-71.md#s09) |
| 16　[运费与地区 · Shipping zones](unit-19.md#k71-10) | [运费模板 · Shipping template](atlas-23.md#kx32-4a) <br>[包邮区 · Free-shipping zone](atlas-23.md#kx32-4b) <br>[妥投时效 · Delivery time](atlas-17.md#k32-10) <br>[申报价值 · Declared value](atlas-17.md#k32-15) <br>[时效承诺 · Service level](atlas-17.md#k36-10) | [不可配送示例<br>excluded zone](project-71.md#s10) |
| 17　[拣货和履约 · Picking and dispatch](unit-19.md#k71-11) | [订单履约 · Order fulfilment](atlas-26.md#kt71-05) <br>[拣货路径 · Pick path](atlas-17.md#k36-08) <br>[批次追溯 · Lot traceability](atlas-18.md#k42-11) <br>[包装清单 · Package contents](atlas-06.md#ko15-30) <br>[履约时效 · Fulfillment time](atlas-07.md#ko15-62) | [出库单样本<br>dispatch slip](project-71.md#s11) |
| 18　[退换与退款 · Returns and refunds](unit-19.md#k71-12) | [部分退款 · Partial refund](atlas-26.md#kt71-04) <br>[退货原因码 · Return reason code](atlas-17.md#k32-11) <br>[差评关键词 · Negative review keywords](atlas-17.md#k32-12) <br>[工单优先级 · Ticket priority](atlas-17.md#k33-11) <br>[升级路径 · Escalation path](atlas-17.md#k33-12) <br>[首解率 · First-contact resolution](atlas-17.md#k33-13) | [部分退回明细<br>partial return ledger](project-71.md#s12) |
| 19　[试单与对账 · Test order and reconciliation](unit-19.md#k71-17) | [银行对账单 · Bank statement](atlas-19.md#k53-03) <br>[未达账项 · Outstanding item](atlas-19.md#k53-04) <br>[勾稽关系 · Cross-check relationship](atlas-19.md#k53-05) <br>[用户验收测试 · UAT](atlas-26.md#kt70-04) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) | [收付核对表<br>payment reconciliation](project-71.md#s17) |
| 20　[键盘操作与焦点检查 · Keyboard and focus audits](unit-17.md#k56-05) | [焦点顺序 · Focus order](atlas-20.md#k56-05) | [关闭后实际返回的焦点<br>focus destination after dismissal](studio-56.md#t56-05) |
| 21　[屏幕阅读器体验走查 · Screen reader reviews](unit-17.md#k56-06) | [朗读断句 · Reader phrasing](atlas-20.md#k56-06) | [数字分组后的复述结果<br>restated grouped digits](studio-56.md#t56-06) |
| 22　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |
| 23　[无障碍 PDF、文档与演示 · Accessible documents and slides](unit-17.md#k56-08) | [标签结构 · Tagged structure](atlas-20.md#k56-08) | [标题层级与实际阅读顺序<br>heading outline and reading order](studio-56.md#t56-08) |
| 24　[易读版与低识字门槛表达 · Easy-read communication](unit-17.md#k56-09) | [短句改写 · Short sentence rewrite](atlas-20.md#k56-09) | [短句中必须保留的限定<br>qualification retained in the short version](studio-56.md#t56-09) |
| 25　[适老界面与大字版 · Large print and age-friendly interfaces](unit-17.md#k56-10) | [触控目标 · Touch target](atlas-20.md#k56-10) | [相邻目标的间距与误触记录<br>spacing and accidental hits](studio-56.md#t56-10) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)　·　[宾夕法尼亚大学沃顿商学院数字营销与电商 · Wharton digital marketing and e-commerce](https://executiveeducation.wharton.upenn.edu/for-individuals/all-programs/fundamentals-of-digital-marketing-social-media-and-e-commerce/)

**延伸阅读 · Companion studies**　[P61 Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](PROJECT-RESEARCH.md#p61)　·　[P71 AgenticShop: Benchmarking Agentic Product Curation for Personalized Web Shopping](PROJECT-RESEARCH.md#p71)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l513)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l515)

---

<a id="l515"></a>

## 515　个人数字花园与公开笔记 · Digital garden publishing

**交付 · Deliverable**　双向链接、私密排除与静态发布 · Backlinks, private exclusions and static publishing

26 个技能分区 · units　/　177 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“双向链接、私密排除与静态发布”缩成能单独检查的一个样本，用“反向链接”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Backlinks, private exclusions and static publishing). Annotate the first decision involving Backlink. Save the original.

3. **变式 · Stress test**　加入“改标题后旧笔记无法到达”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Renaming strands older notes. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　用稳定标识保持引用可追踪。按同一方法完成其余部分，交付“双向链接、私密排除与静态发布”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use persistent IDs to preserve references. Apply the check across the full deliverable (Backlinks, private exclusions and static publishing). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 反向链接 · Backlink

列出引用当前笔记的其他条目

Incoming references to a note

![反向链接 · Backlink · 改标题后旧笔记无法到达 · Renaming strands older notes → 用稳定标识保持引用可追踪 · Use persistent IDs to preserve references](figures/lab-515.png)

**初阶 · Start**

我是第一次做「个人数字花园与公开笔记」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“反向链接”（列出引用当前笔记的其他条目），让我指出它在哪里起作用。说明离完成“双向链接、私密排除与静态发布”还差哪一步。

I am new to Digital garden publishing. Ask who will use the result and what materials I have. Demonstrate Backlink (Incoming references to a note) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Backlinks, private exclusions and static publishing.

**中阶 · Compare**

为「个人数字花园与公开笔记」准备两版“双向链接、私密排除与静态发布”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“改标题后旧笔记无法到达”。对照“反向链接”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Digital garden publishing. Target — Backlinks, private exclusions and static publishing. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Renaming strands older notes. Use Backlink to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「个人数字花园与公开笔记」的交付评审，审查[我的样稿与原始记录]。验收对象为“双向链接、私密排除与静态发布”。先独立判断，再处理“改标题后旧笔记无法到达”。用“反向链接”复核这一方案——用稳定标识保持引用可追踪。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Digital garden publishing. Deliverable — Backlinks, private exclusions and static publishing. Record your judgment before testing this change — Renaming strands older notes. Evaluate the following proposal using Backlink — Use persistent IDs to preserve references. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

改标题后旧笔记无法到达。用稳定标识保持引用可追踪。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Renaming strands older notes. Use persistent IDs to preserve references. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 515　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[网站需求分析 · Website brief](unit-18.md#k61-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[RICE评分 · RICE score](atlas-13.md#k05-11) <br>[问题访谈 · Problem interview](atlas-05.md#ko13-1) <br>[招募标准 · Recruitment criteria](atlas-05.md#ko13-4) <br>[关键假设 · Critical assumption](atlas-05.md#ko13-6) <br>[早期采用者 · Early adopter](atlas-06.md#ko13-21) <br>[待办任务 · Jobs to be done](atlas-06.md#ko13-33) <br>[问题频率 · Problem frequency](atlas-06.md#ko13-35) <br>[痛点强度 · Pain severity](atlas-06.md#ko13-36) <br>[纸面原型 · Paper prototype](atlas-06.md#ko13-43) <br>[范围裁剪 · Scope reduction](atlas-07.md#ko16-11) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) <br>[项目章程 · Project charter](atlas-22.md#kx21-1a) <br>[交付物 · Deliverable](atlas-22.md#kx21-2b) | [首次找词访谈记录<br>first-search interview](project-61.md#s01) |
| 02　[网站类型与目标 · Site types and goals](unit-18.md#k61-02) | [落地页 · Landing page](atlas-23.md#kx37-4a) <br>[首页 · Homepage](atlas-23.md#kx37-4b) <br>[管理后台 · Admin dashboard](atlas-23.md#kx37-7a) <br>[用户仪表盘 · User dashboard](atlas-23.md#kx37-7b) <br>[价值主张 · Value proposition](atlas-21.md#kx05-4a) <br>[收入模式 · Revenue model](atlas-21.md#kx05-5b) <br>[目标市场 · Target market](atlas-23.md#kx30-4b) <br>[行动号召 · Call to action](atlas-16.md#k30-10) <br>[类目映射 · Category mapping](atlas-16.md#k32-02) | [读者与站点目标表<br>audience and site goals](project-61.md#s02) |
| 03　[建站方式与编辑权限 · Build approaches and editors](unit-19.md#k61-03) | [静态站点 · Static site](atlas-25.md#kt61-03) <br>[内容管理系统 · CMS](atlas-25.md#kt61-04) <br>[无代码搭建 · No-code building](atlas-25.md#kt61-05) <br>[低代码开发 · Low-code development](atlas-25.md#kt61-06) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) | [编辑权限矩阵<br>editor matrix](project-61.md#s03) |
| 04　[技术选型与试作 · Technology selection](unit-19.md#k61-04) | [超文本标记语言 · HTML](atlas-25.md#kt61-07) <br>[层叠样式表 · CSS](atlas-25.md#kt61-08) <br>[JavaScript 脚本 · JavaScript](atlas-25.md#kt61-09) <br>[React · React](atlas-25.md#kt61-10) <br>[Vue · Vue](atlas-25.md#kt61-11) <br>[Next.js · Next.js](atlas-25.md#kt61-12) <br>[文档对象模型 · DOM](atlas-07.md#ko16-58) <br>[事件驱动 · Event-driven design](atlas-07.md#ko16-30) <br>[响应式更新 · Reactive update](atlas-07.md#ko16-13) <br>[运行时依赖 · Runtime dependency](atlas-13.md#k06-06) | [同一张卡的两份原型<br>two builds of one card](project-61.md#s04) |
| 05　[页面布局与栅格 · Layout and grids](unit-19.md#k61-07) | [流式网格 · Fluid grid](atlas-25.md#kt61-20) <br>[视觉层级 · Visual hierarchy](atlas-23.md#kx37-1b) <br>[线框图 · Wireframe](atlas-23.md#kx37-3b) <br>[网格系统 · Grid system](atlas-01.md#ko2-5) <br>[视觉动线 · Visual flow](atlas-01.md#ko2-7) <br>[留白 · White space](atlas-01.md#ko2-24) <br>[基线网格 · Baseline grid](atlas-01.md#ko2-28) <br>[行长 · Line length](atlas-01.md#ko2-38) <br>[分栏 · Columns](atlas-01.md#ko2-44) <br>[栏间距 · Gutter](atlas-01.md#ko2-45) <br>[版心 · Type area](atlas-01.md#ko2-46) <br>[模块网格 · Modular grid](atlas-01.md#ko2-47) <br>[跨栏 · Column span](atlas-01.md#ko2-48) <br>[邻近原则 · Proximity](atlas-01.md#ko2-49) | [宽窄屏栅格图<br>grid at two widths](project-61.md#s07) |
| 06　[网页字体 · Web typography](unit-19.md#k61-09) | [双语排版 · Bilingual typography](atlas-01.md#ko2-18) <br>[字距 · Tracking](atlas-01.md#ko2-21) <br>[行距 · Leading](atlas-01.md#ko2-22) <br>[孤行 · Orphan line](atlas-01.md#ko2-32) <br>[字体家族 · Typeface family](atlas-01.md#ko2-33) <br>[字重 · Font weight](atlas-01.md#ko2-34) <br>[字宽 · Type width](atlas-01.md#ko2-35) <br>[字号 · Type size](atlas-01.md#ko2-36) <br>[小写字高 · x-height](atlas-01.md#ko2-37) <br>[段前距 · Space before](atlas-01.md#ko2-39) <br>[齐左 · Flush left](atlas-01.md#ko2-40) <br>[两端对齐 · Justification](atlas-01.md#ko2-41) <br>[悬挂标点 · Hanging punctuation](atlas-01.md#ko2-42) <br>[避头尾 · Line breaking rules](atlas-01.md#ko2-43) | [中英混排字样<br>bilingual type specimen](project-61.md#s09) |
| 07　[导航系统与地址结构 · Navigation and addresses](unit-19.md#k61-10) | [站点地图 · Sitemap](atlas-25.md#kt61-17) <br>[路由 · Routing](atlas-25.md#kt61-22) <br>[卡片分类 · Card sorting](atlas-17.md#k37-01) <br>[信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[面包屑导航 · Breadcrumb navigation](atlas-23.md#kx37-5b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [深层页面返回路径<br>return path from a deep link](project-61.md#s10) |
| 08　[首页搭建 · Home page](unit-19.md#k61-11) | [首屏主视觉 · Hero section](atlas-25.md#kt61-18) <br>[首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) <br>[首页 · Homepage](atlas-23.md#kx37-4b) <br>[信息层级 · Visual hierarchy](atlas-01.md#ko2-4) <br>[行动号召 · Call to action · CTA](atlas-01.md#ko2-9) <br>[主视觉 · Key visual](atlas-01.md#ko2-23) <br>[行动号召 · Call to action](atlas-16.md#k30-10) | [首屏行动草图<br>first action sketch](project-61.md#s11) |
| 09　[内容页、分类与搜索 · Content, categories and search](unit-19.md#k61-12) | [文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) | [命中、空结果与清除三态<br>match, empty and clear states](project-61.md#s12) |
| 10　[响应式设计 · Responsive layouts](unit-19.md#k61-14) | [容器查询 · Container query](atlas-25.md#kt61-19) <br>[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[安全区域 · Safe area](atlas-25.md#kt62-04) | [横屏与竖屏对照<br>portrait and landscape pair](project-61.md#s14) |
| 11　[文件与媒体 · Files and media](unit-19.md#k61-22) | [对象存储 · Object storage](atlas-25.md#kt61-28) <br>[矢量 · Vector](atlas-20.md#kx01-3a) <br>[位图 · Bitmap](atlas-20.md#kx01-3b) <br>[像素密度 · Pixel density](atlas-20.md#kx01-4a) <br>[尺寸 · Dimensions](atlas-20.md#kx01-4b) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[文件名冲突 · Name collision](atlas-26.md#kt64-02) | [缺图替代样例<br>missing media fallback](project-61.md#s22) |
| 12　[网站部署 · Deployment](unit-19.md#k61-25) | [持续部署 · Continuous deployment](atlas-25.md#kt61-31) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [发布目录清单<br>release inventory](project-61.md#s25) |
| 13　[网站安全与隐私 · Protection and privacy](unit-19.md#k61-26) | [多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [字段保留与删除表<br>field retention plan](project-61.md#s26) |
| 14　[搜索优化 · Search optimisation](unit-19.md#k61-28) | [规范网址 · Canonical URL](atlas-25.md#kt61-35) <br>[永久重定向 · Permanent redirect](atlas-25.md#kt61-36) <br>[关键词研究 · Keyword research](atlas-16.md#k30-09) <br>[长尾词 · Long-tail keyword](atlas-23.md#kx32-1a) <br>[大词 · Head term](atlas-23.md#kx32-1b) <br>[替代文字 · Alt text](atlas-20.md#k56-01) | [旧网址转向表<br>redirect map](project-61.md#s28) |
| 15　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |
| 16　[维护、备份与恢复 · Maintenance and recovery](unit-19.md#k61-31) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) <br>[快照 · Snapshot](atlas-26.md#kt86-02) <br>[增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [恢复计时单<br>timed restore](project-61.md#s31) |
| 17　[摘录和批注 · Excerpts and notes](unit-19.md#k69-04) | [批注式阅读 · Marginal annotation](atlas-13.md#k04-06) <br>[原子笔记 · Atomic note](atlas-14.md#k10-10) <br>[语境还原 · Context restoration](atlas-14.md#k09-07) | [单论点卡片<br>claim card](project-69.md#s04) |
| 18　[出处与页码 · Source locations](unit-19.md#k69-05) | [来源定位符 · Source locator](atlas-26.md#kt69-04) <br>[引文漂移 · Citation drift](atlas-13.md#k04-14) <br>[引证溯源 · Citation tracing](atlas-13.md#k09-01) <br>[答案溯源 · Answer sourcing](atlas-14.md#k10-11) | [可回跳的引文<br>linked quotation](project-69.md#s05) |
| 19　[标签与同义词 · Tags and synonyms](unit-19.md#k69-06) | [受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[术语一致性 · Terminology consistency](atlas-16.md#k25-09) <br>[卡片分类 · Card sorting](atlas-17.md#k37-01) | [同义词表<br>synonym list](project-69.md#s06) |
| 20　[关联和索引 · Links and indexes](unit-19.md#k69-07) | [反向链接 · Backlink](atlas-26.md#kt69-01) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) <br>[信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) | [孤立笔记清单<br>orphan notes](project-69.md#s07) |
| 21　[检索测试 · Retrieval tests](unit-19.md#k69-12) | [评测集 · Evaluation set](atlas-26.md#kt65-05) <br>[基线模型 · Baseline model](atlas-17.md#k39-01) <br>[召回率 · Recall](atlas-17.md#k39-08) <br>[混淆矩阵 · Confusion matrix](atlas-17.md#k39-10) | [手标相关段落集<br>relevance labels](project-69.md#s12) |
| 22　[冲突与去重 · Conflicts and duplicates](unit-19.md#k69-13) | [差异清单 · Delta list](atlas-14.md#k10-03) <br>[内容哈希 · Content hash](atlas-14.md#k10-09) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) | [同名版本对照<br>version comparison](project-69.md#s13) |
| 23　[共享和脱敏 · Sharing and redaction](unit-19.md#k69-14) | [脱敏审查 · Redaction review](atlas-13.md#k08-15) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[角色访问控制 · RBAC](atlas-25.md#kt61-26) | [共享前遮蔽样本<br>redacted sample](project-69.md#s14) |
| 24　[复习与回顾 · Review cycle](unit-19.md#k69-15) | [间隔重复 · Spaced repetition](atlas-16.md#k25-05) <br>[周回顾 · Weekly review](atlas-15.md#k23-02) | [延迟回忆题<br>delayed recall item](project-69.md#s15) |
| 25　[失效与更正 · Stale knowledge](unit-19.md#k69-16) | [知识过期 · Knowledge staleness](atlas-26.md#kt69-05) <br>[动态监测 · Ongoing monitoring](atlas-14.md#k09-10) <br>[更正留痕 · Correction log](atlas-14.md#k09-13) <br>[时效标记 · Expiry marker](atlas-14.md#k10-13) | [失效引用清单<br>stale citations](project-69.md#s16) |
| 26　[迁移、导出与恢复 · Portability and recovery](unit-19.md#k69-17) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[快照 · Snapshot](atlas-26.md#kt86-02) <br>[增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) | [恢复后的链接抽查<br>restored link check](project-69.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)　·　[斯坦福大学 CS276 · Stanford CS276](https://web.stanford.edu/class/cs276/index.html)

**延伸阅读 · Companion studies**　[P61 Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](PROJECT-RESEARCH.md#p61)　·　[P69 The Bottleneck Is Retrieval, Not Reading: Diagnosing Evidence-Based Generation with RAG for Long Context Question Answering](PROJECT-RESEARCH.md#p69)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l514)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l516)

---

<a id="l516"></a>

## 516　个人作品集网站与询盘 · Portfolio and enquiry site

**交付 · Deliverable**　案例路径、联系表与询盘分流测试 · Case navigation, contact form and enquiry routing

27 个技能分区 · units　/　115 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“案例路径、联系表与询盘分流测试”缩成能单独检查的一个样本，用“询盘资格”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Case navigation, contact form and enquiry routing). Annotate the first decision involving Inquiry fit. Save the original.

3. **变式 · Stress test**　加入“咨询者以为提供印刷”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Visitor expects printing. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　把服务边界放到案例旁，减少错配。按同一方法完成其余部分，交付“案例路径、联系表与询盘分流测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Show scope beside work to reduce mismatches. Apply the check across the full deliverable (Case navigation, contact form and enquiry routing). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 询盘资格 · Inquiry fit

需求与可提供服务的匹配程度

Match between a request and offered work

![询盘资格 · Inquiry fit · 咨询者以为提供印刷 · Visitor expects printing → 把服务边界放到案例旁，减少错配 · Show scope beside work to reduce mismatches](figures/lab-516.png)

**初阶 · Start**

我是第一次做「个人作品集网站与询盘」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“询盘资格”（需求与可提供服务的匹配程度），让我指出它在哪里起作用。说明离完成“案例路径、联系表与询盘分流测试”还差哪一步。

I am new to Portfolio and enquiry site. Ask who will use the result and what materials I have. Demonstrate Inquiry fit (Match between a request and offered work) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Case navigation, contact form and enquiry routing.

**中阶 · Compare**

为「个人作品集网站与询盘」准备两版“案例路径、联系表与询盘分流测试”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“咨询者以为提供印刷”。对照“询盘资格”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Portfolio and enquiry site. Target — Case navigation, contact form and enquiry routing. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Visitor expects printing. Use Inquiry fit to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「个人作品集网站与询盘」的交付评审，审查[我的样稿与原始记录]。验收对象为“案例路径、联系表与询盘分流测试”。先独立判断，再处理“咨询者以为提供印刷”。用“询盘资格”复核这一方案——把服务边界放到案例旁，减少错配。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Portfolio and enquiry site. Deliverable — Case navigation, contact form and enquiry routing. Record your judgment before testing this change — Visitor expects printing. Evaluate the following proposal using Inquiry fit — Show scope beside work to reduce mismatches. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

咨询者以为提供印刷。把服务边界放到案例旁，减少错配。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Visitor expects printing. Show scope beside work to reduce mismatches. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 516　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[站点地图与信息架构 · Sitemaps and information architecture](unit-12.md#k37-01) | [卡片分类 · Card sorting](atlas-17.md#k37-01) | [被混放的卡片和类别<br>confused cards and categories](studio-37.md#t37-01) |
| 02　[用户旅程与服务蓝图 · Journey maps and service blueprints](unit-12.md#k37-02) | [触点清单 · Touchpoint inventory](atlas-17.md#k37-02) | [线上交接的确认信号<br>digital handover confirmation](studio-37.md#t37-02) |
| 03　[关键任务流程与线框图 · Task flows and wireframes](unit-12.md#k37-03) | [关键用户路径 · Critical user journey](atlas-17.md#k37-03) | [首次被要求登录的位置<br>first authentication prompt](studio-37.md#t37-03) |
| 04　[网页首页与落地页布局 · Home and landing page layouts](unit-12.md#k37-04) | [首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) | [单行标题保留的用户收益<br>benefit retained in one line](studio-37.md#t37-04) |
| 05　[登录、表单与错误提示 · Sign-in, forms and errors](unit-12.md#k37-06) | [字段级校验 · Field-level validation](atlas-17.md#k37-06) | [空格处理前后的字段值<br>field before and after trimming](studio-37.md#t37-06) |
| 06　[界面微文案与新手引导 · UX writing and onboarding](unit-12.md#k37-08) | [空状态 · Empty state](atlas-17.md#k37-08) | [加载中与无结果的不同提示<br>loading versus empty messages](studio-37.md#t37-08) |
| 07　[多端响应式布局 · Responsive layouts](unit-12.md#k37-09) | [断点策略 · Breakpoint strategy](atlas-17.md#k37-09) | [横屏后的内容重排顺序<br>landscape order](studio-37.md#t37-09) |
| 08　[组件库与设计规范 · Component libraries and design systems](unit-12.md#k37-10) | [组件变体 · Component variant](atlas-17.md#k37-10) | [禁用原因的可发现性<br>discoverability of disabled reason](studio-37.md#t37-10) |
| 09　[交互原型与微动效 · Prototypes and microinteractions](unit-12.md#k37-12) | [过渡时长 · Transition duration](atlas-17.md#k37-12) | [减动后剩余的状态反馈<br>state cue under reduced motion](studio-37.md#t37-12) |
| 10　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |
| 11　[设计交付与还原验收 · Design handoff and QA](unit-12.md#k37-14) | [标注尺寸 · Dimension annotation](atlas-17.md#k37-14) | [统一单位后的实际尺寸差<br>size difference in shared units](studio-37.md#t37-14) |
| 12　[能力与对象 · Skills and audience](unit-19.md#k72-01) | [技能自评 · Skills self-assessment](atlas-15.md#k20-01) <br>[差距分析 · Gap analysis](atlas-15.md#k20-02) <br>[技能迁移 · Skill transfer](atlas-15.md#k20-13) <br>[信息访谈 · Informational interview](atlas-15.md#k20-15) <br>[目标人群 · Target audience](atlas-16.md#k30-04) | [三项能力证据<br>three skill proofs](project-72.md#s01) |
| 13　[定位与差异 · Positioning](unit-19.md#k72-02) | [品牌定位陈述 · Positioning statement](atlas-26.md#kt72-01) <br>[价值主张 · Value proposition](atlas-15.md#k20-04) <br>[直接竞品 · Direct competitor](atlas-21.md#kx05-2a) <br>[间接竞品 · Indirect competitor](atlas-21.md#kx05-2b) <br>[品牌定位 · Brand positioning](atlas-25.md#ko3-65) <br>[竞品视觉审计 · Competitive visual audit](atlas-25.md#ko3-66) <br>[语义差异量表 · Semantic differential scale](atlas-25.md#ko3-67) <br>[标志描述性 · Logo descriptiveness](atlas-25.md#ko3-68) | [一句差异声明<br>position statement](project-72.md#s02) |
| 14　[命名、故事和语气 · Naming and voice](unit-19.md#k72-03) | [品牌名 · Brand name](atlas-16.md#k30-01) <br>[品牌故事 · Brand story](atlas-16.md#k30-02) <br>[语气指南 · Tone guide](atlas-16.md#k30-03) <br>[语域 · Register](atlas-16.md#k25-07) | [词汇禁用表<br>voice exclusions](project-72.md#s03) |
| 15　[不同长度的简介 · Bio lengths](unit-19.md#k72-04) | [个人简介 · Professional bio](atlas-26.md#kt72-02) <br>[电梯陈述 · Elevator pitch](atlas-15.md#k20-06) <br>[结论前置 · Conclusion first](atlas-12.md#k02-07) <br>[冗余删除 · Redundancy removal](atlas-13.md#k02-10) <br>[平台语气适配 · Platform tone fit](atlas-13.md#k02-11) | [短中长三版简介<br>three bio lengths](project-72.md#s04) |
| 16　[作品选择 · Portfolio selection](unit-19.md#k72-05) | [作品集 · Portfolio](atlas-15.md#k20-05) <br>[案例拆解 · Case breakdown](atlas-15.md#k20-08) <br>[证据链 · Evidence chain](atlas-16.md#k27-04) <br>[过程稿 · Process sheet](atlas-16.md#k27-06) | [作品入选理由<br>portfolio shortlist](project-72.md#s05) |
| 17　[案例叙事 · Case writing](unit-19.md#k72-06) | [案例研究 · Case study](atlas-26.md#kt72-03) <br>[量化成果 · Quantified outcome](atlas-13.md#k03-07) <br>[绩效举证 · Performance evidence](atlas-15.md#k20-12) <br>[事实限定 · Factual limitation](atlas-17.md#k34-07) | [个人贡献前后图<br>contribution proof](project-72.md#s06) |
| 18　[证明与授权 · Proof and consent](unit-19.md#k72-07) | [社会认同 · Social proof](atlas-26.md#kt72-04) <br>[案例授权书 · Case study consent](atlas-15.md#k24-10) <br>[权利清单 · Rights register](atlas-19.md#k54-07) <br>[肖像授权书 · Model release](atlas-19.md#k54-08) <br>[披露标签 · Disclosure tag](atlas-16.md#k30-13) | [获准素材表<br>approved assets](project-72.md#s07) |
| 19　[视觉方向 · Visual direction](unit-19.md#k72-08) | [品牌联想 · Brand association](atlas-01.md#ko3-4) <br>[品类线索 · Category cue](atlas-01.md#ko3-12) <br>[情绪板 · Mood board](atlas-25.md#ko3-69) <br>[缩略草图 · Thumbnail sketches](atlas-25.md#ko3-70) <br>[视觉隐喻 · Visual metaphor](atlas-25.md#ko3-71) <br>[图形双关 · Visual pun](atlas-25.md#ko3-72) <br>[风格一致性 · Style consistency](atlas-12.md#k01-16) | [三张方向草图<br>three sketches](project-72.md#s08) |
| 20　[作品主页 · Profile site](unit-19.md#k72-12) | [静态站点 · Static site](atlas-25.md#kt61-03) <br>[站点地图 · Sitemap](atlas-25.md#kt61-17) <br>[首屏主视觉 · Hero section](atlas-25.md#kt61-18) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) <br>[落地页 · Landing page](atlas-23.md#kx37-4a) <br>[行动号召 · Call to action](atlas-16.md#k30-10) | [首屏到联系路径<br>contact route](project-72.md#s12) |
| 21　[报价与服务 · Service offer](unit-19.md#k72-14) | [需求简报 · Brief](atlas-15.md#k24-02) <br>[服务菜单 · Service menu](atlas-15.md#k24-03) <br>[工时估算 · Time estimate](atlas-15.md#k24-04) <br>[工作说明书 · Scope of work](atlas-15.md#k24-05) <br>[修改额度 · Revision allowance](atlas-15.md#k24-07) <br>[交付清单 · Delivery checklist](atlas-15.md#k24-08) <br>[痛点确认 · Pain confirmation](atlas-17.md#k33-03) | [服务边界说明<br>service scope](project-72.md#s14) |
| 22　[演示和沟通 · Presenting](unit-19.md#k72-15) | [现场演示 · Live demo](atlas-15.md#k20-09) <br>[追问预案 · Follow-up prep](atlas-16.md#k27-08) <br>[展示脚本 · Presentation script](atlas-16.md#k27-13) <br>[演示脚本 · Demo script](atlas-17.md#k33-04) | [一分钟演示稿<br>one-minute demo](project-72.md#s15) |
| 23　[辨识度与反馈 · Recognition and feedback](unit-19.md#k72-16) | [无提示识别 · Open-ended identification](atlas-01.md#ko3-18) <br>[单变量对照 · Single-variable comparison](atlas-01.md#ko3-19) <br>[无提示回忆 · Unaided recall](atlas-25.md#ko3-124) <br>[干扰项 · Distractor](atlas-25.md#ko3-125) <br>[混淆矩阵 · Confusion matrix](atlas-25.md#ko3-126) <br>[曝光频次 · Exposure frequency](atlas-25.md#ko3-127) <br>[反馈聚类 · Feedback clustering](atlas-13.md#k05-16) | [匿名识别记录<br>blind recall](project-72.md#s16) |
| 24　[更新和交接 · Refresh and handoff](unit-19.md#k72-17) | [变更日志 · Changelog](atlas-13.md#k05-14) <br>[素材台账 · Asset ledger](atlas-16.md#k31-14) <br>[续约提醒 · Renewal reminder](atlas-16.md#k24-11) <br>[识别资产保留 · Identity asset retention](atlas-25.md#ko3-130) | [可替换资产包<br>asset pack](project-72.md#s17) |
| 25　[首页搭建 · Home page](unit-19.md#k61-11) | [首屏主视觉 · Hero section](atlas-25.md#kt61-18) <br>[首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) <br>[首页 · Homepage](atlas-23.md#kx37-4b) <br>[信息层级 · Visual hierarchy](atlas-01.md#ko2-4) <br>[行动号召 · Call to action · CTA](atlas-01.md#ko2-9) <br>[主视觉 · Key visual](atlas-01.md#ko2-23) <br>[行动号召 · Call to action](atlas-16.md#k30-10) | [首屏行动草图<br>first action sketch](project-61.md#s11) |
| 26　[网站安全与隐私 · Protection and privacy](unit-19.md#k61-26) | [多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [字段保留与删除表<br>field retention plan](project-61.md#s26) |
| 27　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[斯坦福大学 · CS147 项目作业 · Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)　·　[宾夕法尼亚大学沃顿商学院 · 营销学导论 / Wharton, University of Pennsylvania · Marketing introduction](https://www.coursera.org/learn/wharton-marketing)

**延伸阅读 · Companion studies**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[P72 Real talk or posed shots? Unpacking GenZs reaction to candid vs curated brand posts on BeReal](PROJECT-RESEARCH.md#p72)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l515)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l517)

---

<a id="l517"></a>

## 517　网站可用性监测与运维交接 · Site monitoring and handover

**交付 · Deliverable**　关键路径监测、故障记录与值班手册 · Journey checks, incident log and runbook

25 个技能分区 · units　/　151 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“关键路径监测、故障记录与值班手册”缩成能单独检查的一个样本，用“合成监测”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Journey checks, incident log and runbook). Annotate the first decision involving Synthetic monitoring. Save the original.

3. **变式 · Stress test**　加入“首页在线但搜索失效”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Home loads but search fails. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　核验核心任务结果以发现局部故障。按同一方法完成其余部分，交付“关键路径监测、故障记录与值班手册”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check task outcomes to detect partial outages. Apply the check across the full deliverable (Journey checks, incident log and runbook). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 合成监测 · Synthetic monitoring

定时模拟典型访问来检查可用性

Scheduled checks that mimic a visit

![合成监测 · Synthetic monitoring · 首页在线但搜索失效 · Home loads but search fails → 核验核心任务结果以发现局部故障 · Check task outcomes to detect partial outages](figures/lab-517.png)

**初阶 · Start**

我是第一次做「网站可用性监测与运维交接」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“合成监测”（定时模拟典型访问来检查可用性），让我指出它在哪里起作用。说明离完成“关键路径监测、故障记录与值班手册”还差哪一步。

I am new to Site monitoring and handover. Ask who will use the result and what materials I have. Demonstrate Synthetic monitoring (Scheduled checks that mimic a visit) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Journey checks, incident log and runbook.

**中阶 · Compare**

为「网站可用性监测与运维交接」准备两版“关键路径监测、故障记录与值班手册”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“首页在线但搜索失效”。对照“合成监测”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Site monitoring and handover. Target — Journey checks, incident log and runbook. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Home loads but search fails. Use Synthetic monitoring to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「网站可用性监测与运维交接」的交付评审，审查[我的样稿与原始记录]。验收对象为“关键路径监测、故障记录与值班手册”。先独立判断，再处理“首页在线但搜索失效”。用“合成监测”复核这一方案——核验核心任务结果以发现局部故障。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Site monitoring and handover. Deliverable — Journey checks, incident log and runbook. Record your judgment before testing this change — Home loads but search fails. Evaluate the following proposal using Synthetic monitoring — Check task outcomes to detect partial outages. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

首页在线但搜索失效。核验核心任务结果以发现局部故障。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Home loads but search fails. Check task outcomes to detect partial outages. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 517　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[网站需求分析 · Website brief](unit-18.md#k61-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[RICE评分 · RICE score](atlas-13.md#k05-11) <br>[问题访谈 · Problem interview](atlas-05.md#ko13-1) <br>[招募标准 · Recruitment criteria](atlas-05.md#ko13-4) <br>[关键假设 · Critical assumption](atlas-05.md#ko13-6) <br>[早期采用者 · Early adopter](atlas-06.md#ko13-21) <br>[待办任务 · Jobs to be done](atlas-06.md#ko13-33) <br>[问题频率 · Problem frequency](atlas-06.md#ko13-35) <br>[痛点强度 · Pain severity](atlas-06.md#ko13-36) <br>[纸面原型 · Paper prototype](atlas-06.md#ko13-43) <br>[范围裁剪 · Scope reduction](atlas-07.md#ko16-11) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) <br>[项目章程 · Project charter](atlas-22.md#kx21-1a) <br>[交付物 · Deliverable](atlas-22.md#kx21-2b) | [首次找词访谈记录<br>first-search interview](project-61.md#s01) |
| 02　[网站架构与渲染 · Architecture and rendering](unit-19.md#k61-05) | [静态生成 · SSG](atlas-25.md#kt61-13) <br>[服务端渲染 · SSR](atlas-25.md#kt61-14) <br>[客户端渲染 · CSR](atlas-25.md#kt61-15) <br>[前后端分离 · Decoupled frontend and backend](atlas-25.md#kt61-16) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[纵向切片 · Vertical slice](atlas-07.md#ko16-4) <br>[数据模型 · Data model](atlas-07.md#ko16-45) <br>[不可变更新 · Immutable update](atlas-07.md#ko16-51) | [首屏请求时序图<br>request timeline](project-61.md#s05) |
| 03　[导航系统与地址结构 · Navigation and addresses](unit-19.md#k61-10) | [站点地图 · Sitemap](atlas-25.md#kt61-17) <br>[路由 · Routing](atlas-25.md#kt61-22) <br>[卡片分类 · Card sorting](atlas-17.md#k37-01) <br>[信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[面包屑导航 · Breadcrumb navigation](atlas-23.md#kx37-5b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [深层页面返回路径<br>return path from a deep link](project-61.md#s10) |
| 04　[内容页、分类与搜索 · Content, categories and search](unit-19.md#k61-12) | [文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) | [命中、空结果与清除三态<br>match, empty and clear states](project-61.md#s12) |
| 05　[后端开发 · Backend development](unit-19.md#k61-16) | [接口端点 · API endpoint](atlas-25.md#kt61-23) <br>[幂等性 · Idempotency](atlas-13.md#k06-04) <br>[契约测试 · Contract test](atlas-13.md#k06-14) <br>[参数校验 · Parameter validation](atlas-14.md#k11-05) <br>[异步任务 · Async task](atlas-07.md#ko16-59) <br>[异步结果对象 · Promise](atlas-07.md#ko16-60) <br>[异步等待 · Async/await](atlas-07.md#ko16-61) <br>[竞态条件 · Race condition](atlas-07.md#ko16-62) <br>[请求序号 · Request sequence number](atlas-07.md#ko16-63) <br>[状态机 · State machine](atlas-07.md#ko16-64) <br>[异常传播 · Error propagation](atlas-07.md#ko16-65) | [请求和返回样本<br>request and response pair](project-61.md#s16) |
| 06　[数据库与迁移 · Database and migrations](unit-19.md#k61-17) | [数据迁移 · Schema migration](atlas-25.md#kt61-24) <br>[外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[乐观锁 · Optimistic locking](atlas-21.md#kx06-4a) <br>[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b) <br>[左连接 · Left join](atlas-21.md#kx06-5a) <br>[反连接 · Anti-join](atlas-21.md#kx06-5b) <br>[数据模型 · Data model](atlas-07.md#ko16-45) <br>[唯一标识符 · Unique identifier](atlas-07.md#ko16-46) <br>[数组 · Array](atlas-07.md#ko16-47) <br>[对象 · Object](atlas-07.md#ko16-48) <br>[映射表 · Map](atlas-07.md#ko16-49) <br>[集合 · Set](atlas-07.md#ko16-50) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) | [旧编号迁移对账<br>old ID reconciliation](project-61.md#s17) |
| 07　[域名与服务器 · Domain and hosting](unit-19.md#k61-24) | [域名 · Domain name](atlas-25.md#kt61-01) <br>[域名系统 · DNS](atlas-25.md#kt61-02) <br>[内容分发网络 · CDN](atlas-25.md#kt61-30) <br>[技术选型 · Technology selection](atlas-17.md#k40-01) <br>[证书有效期 · Certificate validity period](atlas-17.md#k40-04) <br>[预留实例 · Reserved instance](atlas-17.md#k40-06) <br>[连接状态 · Connection status](atlas-18.md#k40-14) | [域名到文件的路径图<br>domain to file path](project-61.md#s24) |
| 08　[网站部署 · Deployment](unit-19.md#k61-25) | [持续部署 · Continuous deployment](atlas-25.md#kt61-31) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [发布目录清单<br>release inventory](project-61.md#s25) |
| 09　[网站安全与隐私 · Protection and privacy](unit-19.md#k61-26) | [多因素认证 · MFA](atlas-18.md#k40-09) <br>[最小权限 · Least privilege](atlas-18.md#k40-10) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[数据最小化 · Data minimization](atlas-18.md#k40-12) <br>[二次确认 · Secondary verification](atlas-18.md#k40-13) <br>[敏感字段遮蔽 · Sensitive field masking](atlas-14.md#k10-08) <br>[最小权限原则 · Least privilege](atlas-13.md#k06-07) <br>[脱敏审查 · Redaction review](atlas-13.md#k08-15) | [字段保留与删除表<br>field retention plan](project-61.md#s26) |
| 10　[性能优化 · Performance](unit-19.md#k61-27) | [延迟加载 · Lazy loading](atlas-25.md#kt61-32) <br>[最大内容绘制 · LCP](atlas-25.md#kt61-33) <br>[累积布局偏移 · CLS](atlas-25.md#kt61-34) <br>[时间复杂度 · Time complexity](atlas-13.md#k06-02) <br>[防抖 · Debounce](atlas-07.md#ko16-43) <br>[节流 · Throttle](atlas-07.md#ko16-44) <br>[空间复杂度 · Space complexity](atlas-07.md#ko16-72) <br>[推理延迟 · Inference latency](atlas-17.md#k39-13) | [首屏加载记录与布局位移图<br>load trace and shift map](project-61.md#s27) |
| 11　[搜索优化 · Search optimisation](unit-19.md#k61-28) | [规范网址 · Canonical URL](atlas-25.md#kt61-35) <br>[永久重定向 · Permanent redirect](atlas-25.md#kt61-36) <br>[关键词研究 · Keyword research](atlas-16.md#k30-09) <br>[长尾词 · Long-tail keyword](atlas-23.md#kx32-1a) <br>[大词 · Head term](atlas-23.md#kx32-1b) <br>[替代文字 · Alt text](atlas-20.md#k56-01) | [旧网址转向表<br>redirect map](project-61.md#s28) |
| 12　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |
| 13　[数据分析 · Site analytics](unit-19.md#k61-30) | [指标口径 · Metric definition](atlas-17.md#k38-01) <br>[事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[同期群 · Cohort](atlas-17.md#k38-07) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) <br>[流失漏斗 · Churn funnel](atlas-13.md#k05-15) <br>[留存率 · Retention rate](atlas-05.md#ko13-16) <br>[行为指标 · Behavioral metric](atlas-06.md#ko13-25) <br>[激活事件 · Activation event](atlas-06.md#ko13-29) <br>[同期群 · Cohort](atlas-06.md#ko13-30) <br>[护栏指标 · Guardrail metric](atlas-06.md#ko13-31) <br>[任务成功率 · Task success rate](atlas-06.md#ko13-54) | [搜索到复制的事件表<br>search to copy event log](project-61.md#s30) |
| 14　[维护、备份与恢复 · Maintenance and recovery](unit-19.md#k61-31) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) <br>[快照 · Snapshot](atlas-26.md#kt86-02) <br>[增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [恢复计时单<br>timed restore](project-61.md#s31) |
| 15　[网站改版 · Redesign and migration](unit-19.md#k61-33) | [永久重定向 · Permanent redirect](atlas-25.md#kt61-36) <br>[功能开关 · Feature flag](atlas-25.md#kt61-37) <br>[变更日志 · Changelog](atlas-13.md#k05-14) <br>[迁移窗口 · Migration window](atlas-13.md#k05-17) <br>[变更影响分析 · Change impact analysis](atlas-15.md#k21-11) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[并行运行 · Parallel run](atlas-26.md#kt70-05) <br>[切换窗口 · Cutover window](atlas-26.md#kt70-06) | [新旧页面对照与回退条件<br>parity and rollback criteria](project-61.md#s33) |
| 16　[系统架构图与技术选型 · Architecture diagrams and trade-offs](unit-13.md#k40-01) | [技术选型 · Technology selection](atlas-17.md#k40-01) | [旧系统必须支持的接口<br>required legacy interface](studio-40.md#t40-01) |
| 17　[开发环境与容器配置 · Environments and containers](unit-13.md#k40-02) | [镜像构建 · Image build](atlas-17.md#k40-02) | [基础版本与制品记录<br>base version and artefact record](studio-40.md#t40-02) |
| 18　[持续集成与部署流水线 · CI/CD pipelines](unit-13.md#k40-03) | [流水线门禁 · Pipeline gate](atlas-17.md#k40-03) | [尚未完成的必检项目<br>pending required check](studio-40.md#t40-03) |
| 19　[域名、证书与上线核对 · Domains, certificates and launch checks](unit-13.md#k40-04) | [证书有效期 · Certificate validity period](atlas-17.md#k40-04) | [相互矛盾的日期来源<br>sources of inconsistent dates](studio-40.md#t40-04) |
| 20　[日志、指标与告警 · Logs, metrics and alerts](unit-13.md#k40-05) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) | [越界持续时间与恢复记录<br>breach duration and recovery](studio-40.md#t40-05) |
| 21　[容量规划与云成本 · Capacity and cloud spending](unit-13.md#k40-06) | [预留实例 · Reserved instance](atlas-17.md#k40-06) | [承诺容量与实际用量差<br>committed versus actual usage](studio-40.md#t40-06) |
| 22　[事故响应与复盘 · Incident response and postmortems](unit-13.md#k40-07) | [事后复盘 · Post-incident review](atlas-18.md#k40-07) | [事件发生与日志写入时间<br>event and ingestion timestamps](studio-40.md#t40-07) |
| 23　[备份、恢复与容灾演练 · Backup and recovery drills](unit-13.md#k40-08) | [恢复演练 · Recovery drill](atlas-18.md#k40-08) | [缺少验收的恢复步骤<br>recovery step lacking sign-off](studio-40.md#t40-08) |
| 24　[权限清单与离职回收 · Access reviews and offboarding](unit-13.md#k40-10) | [最小权限 · Least privilege](atlas-18.md#k40-10) | [到期授权的撤销记录<br>revocation record for expired grant](studio-40.md#t40-10) |
| 25　[安全更新与依赖维护 · Patching and dependency hygiene](unit-13.md#k40-11) | [依赖锁定 · Dependency lock](atlas-18.md#k40-11) | [组件锁定版本差异<br>locked component version gap](studio-40.md#t40-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)　·　[哈佛大学 CS50 · 网络安全导论 · Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

**延伸阅读 · Companion studies**　[P61 Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](PROJECT-RESEARCH.md#p61)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l516)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-33.md#l518)

---

<a id="l518"></a>

## 518　多语网站国际化改造 · International website rollout

**交付 · Deliverable**　语言网址、翻译回退与跨地区验收 · Locale URLs, fallback copy and regional acceptance

24 个技能分区 · units　/　164 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f33)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备一份副本、正常样例与异常输入，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — A working copy, a valid sample and an exceptional input.

2. **试作 · Prototype**　把“语言网址、翻译回退与跨地区验收”缩成能单独检查的一个样本，用“语言回退”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Locale URLs, fallback copy and regional acceptance). Annotate the first decision involving Locale fallback. Save the original.

3. **变式 · Stress test**　加入“结账页只有部分译文”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Checkout partially translated. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　逐键测试回退顺序以发现混语。按同一方法完成其余部分，交付“语言网址、翻译回退与跨地区验收”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Test each fallback to catch mixed messages. Apply the check across the full deliverable (Locale URLs, fallback copy and regional acceptance). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 语言回退 · Locale fallback

缺少译文时使用的候补语言

Alternate language when a translation is absent

![语言回退 · Locale fallback · 结账页只有部分译文 · Checkout partially translated → 逐键测试回退顺序以发现混语 · Test each fallback to catch mixed messages](figures/lab-518.png)

**初阶 · Start**

我是第一次做「多语网站国际化改造」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“语言回退”（缺少译文时使用的候补语言），让我指出它在哪里起作用。说明离完成“语言网址、翻译回退与跨地区验收”还差哪一步。

I am new to International website rollout. Ask who will use the result and what materials I have. Demonstrate Locale fallback (Alternate language when a translation is absent) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Locale URLs, fallback copy and regional acceptance.

**中阶 · Compare**

为「多语网站国际化改造」准备两版“语言网址、翻译回退与跨地区验收”。先列所需材料（一份副本、正常样例与异常输入），缺项留空。A 按正常条件试作，B 只引入“结账页只有部分译文”。对照“语言回退”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for International website rollout. Target — Locale URLs, fallback copy and regional acceptance. Gather the inputs (A working copy, a valid sample and an exceptional input) and mark gaps. Build a baseline, then vary only this condition — Checkout partially translated. Use Locale fallback to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「多语网站国际化改造」的交付评审，审查[我的样稿与原始记录]。验收对象为“语言网址、翻译回退与跨地区验收”。先独立判断，再处理“结账页只有部分译文”。用“语言回退”复核这一方案——逐键测试回退顺序以发现混语。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for International website rollout. Deliverable — Locale URLs, fallback copy and regional acceptance. Record your judgment before testing this change — Checkout partially translated. Evaluate the following proposal using Locale fallback — Test each fallback to catch mixed messages. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

结账页只有部分译文。逐键测试回退顺序以发现混语。在副本上重复运行并核对差异。顺利完成一次也可能在重试时重复写入。

Checkout partially translated. Test each fallback to catch mixed messages. Rerun on a copy and inspect the difference. One success can hide duplicate writes on retry.

### 518　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[网站需求分析 · Website brief](unit-18.md#k61-01) | [用户故事 · User story](atlas-13.md#k05-10) <br>[验收标准 · Acceptance criteria](atlas-13.md#k05-09) <br>[RICE评分 · RICE score](atlas-13.md#k05-11) <br>[问题访谈 · Problem interview](atlas-05.md#ko13-1) <br>[招募标准 · Recruitment criteria](atlas-05.md#ko13-4) <br>[关键假设 · Critical assumption](atlas-05.md#ko13-6) <br>[早期采用者 · Early adopter](atlas-06.md#ko13-21) <br>[待办任务 · Jobs to be done](atlas-06.md#ko13-33) <br>[问题频率 · Problem frequency](atlas-06.md#ko13-35) <br>[痛点强度 · Pain severity](atlas-06.md#ko13-36) <br>[纸面原型 · Paper prototype](atlas-06.md#ko13-43) <br>[范围裁剪 · Scope reduction](atlas-07.md#ko16-11) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) <br>[项目章程 · Project charter](atlas-22.md#kx21-1a) <br>[交付物 · Deliverable](atlas-22.md#kx21-2b) | [首次找词访谈记录<br>first-search interview](project-61.md#s01) |
| 02　[页面布局与栅格 · Layout and grids](unit-19.md#k61-07) | [流式网格 · Fluid grid](atlas-25.md#kt61-20) <br>[视觉层级 · Visual hierarchy](atlas-23.md#kx37-1b) <br>[线框图 · Wireframe](atlas-23.md#kx37-3b) <br>[网格系统 · Grid system](atlas-01.md#ko2-5) <br>[视觉动线 · Visual flow](atlas-01.md#ko2-7) <br>[留白 · White space](atlas-01.md#ko2-24) <br>[基线网格 · Baseline grid](atlas-01.md#ko2-28) <br>[行长 · Line length](atlas-01.md#ko2-38) <br>[分栏 · Columns](atlas-01.md#ko2-44) <br>[栏间距 · Gutter](atlas-01.md#ko2-45) <br>[版心 · Type area](atlas-01.md#ko2-46) <br>[模块网格 · Modular grid](atlas-01.md#ko2-47) <br>[跨栏 · Column span](atlas-01.md#ko2-48) <br>[邻近原则 · Proximity](atlas-01.md#ko2-49) | [宽窄屏栅格图<br>grid at two widths](project-61.md#s07) |
| 03　[网页字体 · Web typography](unit-19.md#k61-09) | [双语排版 · Bilingual typography](atlas-01.md#ko2-18) <br>[字距 · Tracking](atlas-01.md#ko2-21) <br>[行距 · Leading](atlas-01.md#ko2-22) <br>[孤行 · Orphan line](atlas-01.md#ko2-32) <br>[字体家族 · Typeface family](atlas-01.md#ko2-33) <br>[字重 · Font weight](atlas-01.md#ko2-34) <br>[字宽 · Type width](atlas-01.md#ko2-35) <br>[字号 · Type size](atlas-01.md#ko2-36) <br>[小写字高 · x-height](atlas-01.md#ko2-37) <br>[段前距 · Space before](atlas-01.md#ko2-39) <br>[齐左 · Flush left](atlas-01.md#ko2-40) <br>[两端对齐 · Justification](atlas-01.md#ko2-41) <br>[悬挂标点 · Hanging punctuation](atlas-01.md#ko2-42) <br>[避头尾 · Line breaking rules](atlas-01.md#ko2-43) | [中英混排字样<br>bilingual type specimen](project-61.md#s09) |
| 04　[导航系统与地址结构 · Navigation and addresses](unit-19.md#k61-10) | [站点地图 · Sitemap](atlas-25.md#kt61-17) <br>[路由 · Routing](atlas-25.md#kt61-22) <br>[卡片分类 · Card sorting](atlas-17.md#k37-01) <br>[信息架构 · Information architecture](atlas-23.md#kx37-1a) <br>[关键用户路径 · Critical user journey](atlas-17.md#k37-03) <br>[面包屑导航 · Breadcrumb navigation](atlas-23.md#kx37-5b) <br>[可发现性 · Discoverability](atlas-07.md#ko16-36) | [深层页面返回路径<br>return path from a deep link](project-61.md#s10) |
| 05　[首页搭建 · Home page](unit-19.md#k61-11) | [首屏主视觉 · Hero section](atlas-25.md#kt61-18) <br>[首屏价值主张 · Above-fold value proposition](atlas-17.md#k37-04) <br>[首页 · Homepage](atlas-23.md#kx37-4b) <br>[信息层级 · Visual hierarchy](atlas-01.md#ko2-4) <br>[行动号召 · Call to action · CTA](atlas-01.md#ko2-9) <br>[主视觉 · Key visual](atlas-01.md#ko2-23) <br>[行动号召 · Call to action](atlas-16.md#k30-10) | [首屏行动草图<br>first action sketch](project-61.md#s11) |
| 06　[内容页、分类与搜索 · Content, categories and search](unit-19.md#k61-12) | [文本锚点 · Text anchor](atlas-14.md#k10-02) <br>[受控词表 · Controlled vocabulary](atlas-14.md#k10-12) <br>[语义检索 · Semantic search](atlas-21.md#kx11-5a) <br>[关键词检索 · Keyword search](atlas-21.md#kx11-5b) <br>[重排序 · Re-ranking](atlas-21.md#kx11-6a) <br>[召回 · Retrieval](atlas-21.md#kx11-6b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[倒排索引 · Inverted index](atlas-26.md#kt69-02) | [命中、空结果与清除三态<br>match, empty and clear states](project-61.md#s12) |
| 07　[响应式设计 · Responsive layouts](unit-19.md#k61-14) | [容器查询 · Container query](atlas-25.md#kt61-19) <br>[响应式断点 · Responsive breakpoint](atlas-13.md#k06-03) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[安全区域 · Safe area](atlas-25.md#kt62-04) | [横屏与竖屏对照<br>portrait and landscape pair](project-61.md#s14) |
| 08　[前端组件 · Frontend components](unit-19.md#k61-15) | [设计令牌 · Design token](atlas-25.md#kt61-21) <br>[加载骨架 · Skeleton screen](atlas-25.md#kt61-40) <br>[组件变体 · Component variant](atlas-17.md#k37-10) <br>[字段级校验 · Field-level validation](atlas-17.md#k37-06) <br>[内联校验 · Inline validation](atlas-23.md#kx37-6a) <br>[提交后校验 · Post-submission validation](atlas-23.md#kx37-6b) <br>[微文案 · Microcopy](atlas-23.md#kx37-8a) <br>[表单重置 · Form reset](atlas-07.md#ko16-1) <br>[空值校验 · Missing input validation](atlas-07.md#ko16-19) <br>[空状态 · Empty state](atlas-07.md#ko16-23) <br>[语义化标记 · Semantic HTML](atlas-07.md#ko16-31) <br>[焦点管理 · Focus management](atlas-07.md#ko16-37) <br>[可访问名称 · Accessible name](atlas-07.md#ko16-39) <br>[动态播报区 · ARIA live region](atlas-07.md#ko16-40) <br>[内联校验 · Inline validation](atlas-07.md#ko16-41) <br>[乐观更新 · Optimistic update](atlas-07.md#ko16-42) | [卡片状态表<br>card state table](project-61.md#s15) |
| 09　[文件与媒体 · Files and media](unit-19.md#k61-22) | [对象存储 · Object storage](atlas-25.md#kt61-28) <br>[矢量 · Vector](atlas-20.md#kx01-3a) <br>[位图 · Bitmap](atlas-20.md#kx01-3b) <br>[像素密度 · Pixel density](atlas-20.md#kx01-4a) <br>[尺寸 · Dimensions](atlas-20.md#kx01-4b) <br>[文件扩展名 · File extension](atlas-07.md#ko17-14) <br>[文件编码 · File encoding](atlas-07.md#ko17-30) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[文件名冲突 · Name collision](atlas-26.md#kt64-02) | [缺图替代样例<br>missing media fallback](project-61.md#s22) |
| 10　[多语言网站 · Multilingual sites](unit-19.md#k61-23) | [国际化 · Internationalisation](atlas-25.md#kt61-29) <br>[语域 · Register](atlas-16.md#k25-07) <br>[回译 · Back translation](atlas-16.md#k25-08) <br>[术语一致性 · Terminology consistency](atlas-16.md#k25-09) <br>[本地化 · Localization](atlas-16.md#k25-10) <br>[语料对齐 · Corpus alignment](atlas-16.md#k25-14) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) | [切换语言前后的卡片编号<br>card ID before and after switching](project-61.md#s23) |
| 11　[网站部署 · Deployment](unit-19.md#k61-25) | [持续部署 · Continuous deployment](atlas-25.md#kt61-31) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[镜像构建 · Image build](atlas-17.md#k40-02) <br>[流水线门禁 · Pipeline gate](atlas-17.md#k40-03) <br>[语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[回滚 · Rollback](atlas-07.md#ko17-27) | [发布目录清单<br>release inventory](project-61.md#s25) |
| 12　[搜索优化 · Search optimisation](unit-19.md#k61-28) | [规范网址 · Canonical URL](atlas-25.md#kt61-35) <br>[永久重定向 · Permanent redirect](atlas-25.md#kt61-36) <br>[关键词研究 · Keyword research](atlas-16.md#k30-09) <br>[长尾词 · Long-tail keyword](atlas-23.md#kx32-1a) <br>[大词 · Head term](atlas-23.md#kx32-1b) <br>[替代文字 · Alt text](atlas-20.md#k56-01) | [旧网址转向表<br>redirect map](project-61.md#s28) |
| 13　[网站测试与无障碍 · Testing and accessibility](unit-19.md#k61-29) | [任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[标注尺寸 · Dimension annotation](atlas-17.md#k37-14) <br>[替代文字 · Alt text](atlas-20.md#k56-01) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) <br>[口述影像 · Audio description](atlas-20.md#k56-04) <br>[焦点顺序 · Focus order](atlas-20.md#k56-05) <br>[朗读断句 · Reader phrasing](atlas-20.md#k56-06) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) <br>[短句改写 · Short sentence rewrite](atlas-20.md#k56-09) <br>[触控目标 · Touch target](atlas-20.md#k56-10) <br>[验收测试 · Acceptance testing](atlas-07.md#ko16-10) <br>[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18) <br>[无障碍访问 · Accessibility](atlas-07.md#ko16-20) <br>[测试用例 · Test case](atlas-07.md#ko16-27) <br>[焦点指示器 · Focus indicator](atlas-07.md#ko16-38) <br>[单元测试 · Unit test](atlas-07.md#ko16-66) <br>[集成测试 · Integration test](atlas-07.md#ko16-67) <br>[端到端测试 · End-to-end test](atlas-07.md#ko16-68) <br>[测试替身 · Test double](atlas-07.md#ko16-69) <br>[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6) <br>[回归测试 · Regression testing](atlas-07.md#ko17-9) | [纯键盘走查日志<br>keyboard walkthrough](project-61.md#s29) |
| 14　[数据分析 · Site analytics](unit-19.md#k61-30) | [指标口径 · Metric definition](atlas-17.md#k38-01) <br>[事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[同期群 · Cohort](atlas-17.md#k38-07) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) <br>[流失漏斗 · Churn funnel](atlas-13.md#k05-15) <br>[留存率 · Retention rate](atlas-05.md#ko13-16) <br>[行为指标 · Behavioral metric](atlas-06.md#ko13-25) <br>[激活事件 · Activation event](atlas-06.md#ko13-29) <br>[同期群 · Cohort](atlas-06.md#ko13-30) <br>[护栏指标 · Guardrail metric](atlas-06.md#ko13-31) <br>[任务成功率 · Task success rate](atlas-06.md#ko13-54) | [搜索到复制的事件表<br>search to copy event log](project-61.md#s30) |
| 15　[维护、备份与恢复 · Maintenance and recovery](unit-19.md#k61-31) | [告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[事后复盘 · Post-incident review](atlas-18.md#k40-07) <br>[恢复演练 · Recovery drill](atlas-18.md#k40-08) <br>[依赖锁定 · Dependency lock](atlas-18.md#k40-11) <br>[恢复点目标 · Recovery point objective](atlas-24.md#kx40-1a) <br>[恢复时间目标 · Recovery time objective](atlas-24.md#kx40-1b) <br>[快照 · Snapshot](atlas-26.md#kt86-02) <br>[增量备份 · Incremental backup](atlas-26.md#kt86-03) <br>[恢复验证 · Restore verification](atlas-26.md#kt86-04) <br>[日志级别 · Log level](atlas-08.md#ko17-61) <br>[结构化日志 · Structured logging](atlas-08.md#ko17-62) | [恢复计时单<br>timed restore](project-61.md#s31) |
| 16　[词汇搭配与复习卡 · Collocations and vocabulary cards](unit-08.md#k25-05) | [间隔重复 · Spaced repetition](atlas-16.md#k25-05) | [延迟回忆的正确与遗漏<br>delayed recall and omissions](studio-25.md#t25-05) |
| 17　[中英互译与语气调整 · Chinese–English translation and tone](unit-08.md#k25-10) | [本地化 · Localization](atlas-16.md#k25-10) | [日期对应的无歧义年月日<br>unambiguous calendar date](studio-25.md#t25-10) |
| 18　[多语种术语表与译文审校 · Multilingual glossaries and QA](unit-08.md#k25-11) | [断句 · Segmentation](atlas-16.md#k25-11) | [被拆开的完整词组<br>intact phrase spanning the break](studio-25.md#t25-11) |
| 19　[技术文档与专业翻译 · Technical translation](unit-08.md#k25-12) | [双关 · Pun](atlas-16.md#k25-12) | [排除另一种功能读法的改写<br>revision ruling out a second function](studio-25.md#t25-12) |
| 20　[软件与游戏本地化 · Software and game localization](unit-08.md#k25-14) | [语料对齐 · Corpus alignment](atlas-16.md#k25-14) | [两句合并后的对应片段<br>aligned text after merging](studio-25.md#t25-14) |
| 21　[键盘操作与焦点检查 · Keyboard and focus audits](unit-17.md#k56-05) | [焦点顺序 · Focus order](atlas-20.md#k56-05) | [关闭后实际返回的焦点<br>focus destination after dismissal](studio-56.md#t56-05) |
| 22　[屏幕阅读器体验走查 · Screen reader reviews](unit-17.md#k56-06) | [朗读断句 · Reader phrasing](atlas-20.md#k56-06) | [数字分组后的复述结果<br>restated grouped digits](studio-56.md#t56-06) |
| 23　[易读版与低识字门槛表达 · Easy-read communication](unit-17.md#k56-09) | [短句改写 · Short sentence rewrite](atlas-20.md#k56-09) | [短句中必须保留的限定<br>qualification retained in the short version](studio-56.md#t56-09) |
| 24　[包容性用词与文化审校 · Inclusive and cultural review](unit-17.md#k56-12) | [称谓审校 · Inclusive wording review](atlas-20.md#k56-12) | [本人认可的称谓与替换范围<br>preferred term and replacement scope](studio-56.md#t56-12) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f33)　·　[哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)　·　[康奈尔大学教学创新中心 · 课程设计指南 · Cornell Center for Teaching Innovation · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

**延伸阅读 · Companion studies**　[P61 Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](PROJECT-RESEARCH.md#p61)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-33.md#l517)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-34.md#l519)

---
