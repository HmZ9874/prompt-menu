<a id="start"></a>

# 11　AI 智能体与工作流 · AI agents & workflows　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](11.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**中断恢复 · Interruption**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![中断恢复 · Interruption — 步骤 2 · Step 2 · A 已发出 · Sent · B 未见回执 · No receipt · 核实已有结果再决定能否重试。 · Verify the existing outcome before retrying.](figures/studio-11.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**加州大学伯克利分校 · UC Berkeley**　[大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。
Study planning and tool use alongside agent capabilities, limitations and evaluation.

**哈佛大学 CS50 · Harvard CS50**　[Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。
Turn expected function behaviour into repeatable tests, including exceptional inputs.

**课程分析 · Analysis**

单步测试检查返回值，工作流还要关注真实状态。模拟反馈丢失，分别记录“请求发出”和“结果已确认”。
A unit test checks a return value. A workflow needs state evidence. Simulate lost feedback and separate request from confirmed outcome.

**课堂评议 · Critique**

用虚构输入在纸上走一遍。第二步没有回执时，怎样停下并查证，避免重复执行？
Rehearse a fictional run on paper. If step two lacks a receipt, how do you pause and verify without repeating it?

**两轮提交 · Two submissions**

1. 只做演练，标明每一步的输入、输出和停止点。
   Simulate the steps with inputs, outputs and stop conditions.
2. 演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。
   Walk through one retry and one unauthorized request. Keep external writes pending.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 11.01 | [无代码跨应用自动化 · No-code app automation](#t11-01) | 连接改为只读 · Read-only connection |
| 11.02 | [定时任务与事件触发 · Schedules and event triggers](#t11-02) | 同一事件通知两次 · Duplicate event |
| 11.03 | [批量任务与队列 · Batch tasks and queues](#t11-03) | 队首任务暂停 · First item paused |
| 11.04 | [智能体职责与工具选择 · Agent responsibilities and tools](#t11-04) | 新增修改日程的要求 · A request to edit the calendar is added |
| 11.05 | [工具调用与参数约束 · Tool calls and parameter rules](#t11-05) | 缺少必填参数 · Required value missing |
| 11.06 | [知识库问答与检索增强（RAG） · Retrieval-augmented Q&A](#t11-06) | 检索结果互相冲突 · Conflicting retrievals |
| 11.07 | [文档切块与引用回查 · Chunking and citation tracing](#t11-07) | 例外条款落到下一段 · Exception split away |
| 11.08 | [多步骤状态与断点续跑 · Workflow state and resumption](#t11-08) | 上次状态未保存 · Last state unsaved |
| 11.09 | [人工复核与授权边界 · Human review and approvals](#t11-09) | 确认人未回复 · Approval unanswered |
| 11.10 | [多智能体分工与交接 · Multi-agent handoffs](#t11-10) | 下一位看不到附件 · Attachment unavailable |
| 11.11 | [异常重试与重复执行检查 · Retries and duplicate prevention](#t11-11) | 任务重试两次 · Two retries |
| 11.12 | [模型效果评测与回归 · Model evaluations and regression](#t11-12) | 修复后旧样例失败 · Old case now fails |
| 11.13 | [运行日志与成本估算 · Run logs and cost estimates](#t11-13) | 上下文预算减半 · Half context budget |
| 11.14 | [不可信输入与权限隔离 · Untrusted content and permission boundaries](#t11-14) | 只保留模拟数据 · Mock data only |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　智能体评估研究考察辅助条件和判分标准怎样改变基准解读。 **课堂应用与边界**　分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。
  - An agent evaluation study examines how scaffolding and scoring criteria affect benchmark interpretation. **Application and limits**　Log tools, hints and completion criteria. Scores across different setups need qualification.
- [R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　Incident-Arena 用 20 个经过选择的应用情境研究智能体处理运维问题的可靠性。 **课堂应用与边界**　仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。
  - Incident-Arena examines operational reliability on 20 selected application scenarios. **Application and limits**　Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability.
- [R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　十个领域的专业人士构造文档问题，并保留至少两种模型出现实质错误的难例。 **课堂应用与边界**　提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。
  - Professionals in ten fields wrote document questions. Selection retained cases with substantive failures by at least two models. **Application and limits**　Submit answers with page evidence. A challenge set cannot estimate everyday error rates.

---

<a id="t11-01"></a>

## 11.01　无代码跨应用自动化 · No-code app automation

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-01) · [Original EN](11.md#en-11-01)　/　[课程对读 · Courses](#courses)

**连接器 · Connector**　把两个软件接口对接起来的中间件。 The middleware that links two software APIs.

![连接器 · Connector — 把两个软件接口对接起来的中间件。 The middleware that links two software APIs.](figures/11-01.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“连接器”检查只读连接的停止位置。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Connector to examine read-only stopping point.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在纸面流程图里标记客户系统与邮件之间的连接和所需权限 | 连接改为只读 | 只读连接的停止位置 |
| Map the customer system and email connection and its permissions on paper | Read-only connection | read-only stopping point |

**初阶 · Beginner**

> 我在做「无代码跨应用自动化」。用一个虚构小例子教我什么是“连接器”。在纸面流程图里标记客户系统与邮件之间的连接和所需权限。指出新手最容易看错的一处，用一句话教我检查。

> I am working on No-code app automation. Teach me “Connector” with a small fictional example. Map the customer system and email connection and its permissions on paper. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「无代码跨应用自动化」的连接器。A 版先这样做。在纸面流程图里标记客户系统与邮件之间的连接和所需权限。B 版只改这个条件——连接改为只读。把变化与不变量分列。提交只读连接的停止位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Connector in No-code app automation. Version A — Map the customer system and email connection and its permissions on paper. Change only this condition in B — Read-only connection. Compare what changes and what holds. Document read-only stopping point. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「无代码跨应用自动化」。材料为[模拟输入、允许的工具、审批边界]。本题要检查连接器。在纸面流程图里标记客户系统与邮件之间的连接和所需权限。先记录原判断，再引入情境“连接改为只读”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核只读连接的停止位置。解释取舍时考虑这一点——预先核对对接字段和授权范围，可以减少录入错误与多余访问。明确唯一标识、重试和人工复核条件。重复运行不能产生重复记录。未实测的部分写成待验证假设。

> Review No-code app automation in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Connector. Map the customer system and email connection and its permissions on paper. Record the initial decision before the change “Read-only connection”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify read-only stopping point. Justify your decision in light of this observation — Checking field mappings and permissions reduces entry errors and unnecessary access. Define a unique key, retry behavior and review conditions to prevent duplicate rows. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

预先核对对接字段和授权范围，可以减少录入错误与多余访问。明确唯一标识、重试和人工复核条件。重复运行不能产生重复记录。
Checking field mappings and permissions reduces entry errors and unnecessary access. Define a unique key, retry behavior and review conditions to prevent duplicate rows.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“连接改为只读”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Read-only connection”?


---

<a id="t11-02"></a>

## 11.02　定时任务与事件触发 · Schedules and event triggers

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-02) · [Original EN](11.md#en-11-02)　/　[课程对读 · Courses](#courses)

**触发器 · Trigger**　让流程在指定条件满足时自动启动的规则。 A rule that starts a process when its condition is met.

![触发器 · Trigger — 让流程在指定条件满足时自动启动的规则。 A rule that starts a process when its condition is met.](figures/11-02.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“触发器”检查两次通知的事件编号。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Trigger to examine event IDs on both notices.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 以虚构工单在纸面演示事件触发与分派 | 同一事件通知两次 | 两次通知的事件编号 |
| Trace a fictional ticket from event to assignment on paper | Duplicate event | event IDs on both notices |

**初阶 · Beginner**

> 我在做「定时任务与事件触发」。用一个虚构小例子教我什么是“触发器”。以虚构工单在纸面演示事件触发与分派。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Schedules and event triggers. Teach me “Trigger” with a small fictional example. Trace a fictional ticket from event to assignment on paper. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「定时任务与事件触发」的触发器。A 版先这样做。以虚构工单在纸面演示事件触发与分派。B 版只改这个条件——同一事件通知两次。把变化与不变量分列。提交两次通知的事件编号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Trigger in Schedules and event triggers. Version A — Trace a fictional ticket from event to assignment on paper. Change only this condition in B — Duplicate event. Compare what changes and what holds. Document event IDs on both notices. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「定时任务与事件触发」。材料为[模拟输入、允许的工具、审批边界]。本题要检查触发器。以虚构工单在纸面演示事件触发与分派。先记录原判断，再引入情境“同一事件通知两次”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核两次通知的事件编号。解释取舍时考虑这一点——漏配触发器会让本该自动流转的任务停在收件箱。未实测的部分写成待验证假设。

> Review Schedules and event triggers in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Trigger. Trace a fictional ticket from event to assignment on paper. Record the initial decision before the change “Duplicate event”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify event IDs on both notices. Justify your decision in light of this observation — Missing triggers leave tasks that should flow automatically sitting in inboxes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏配触发器会让本该自动流转的任务停在收件箱。
Missing triggers leave tasks that should flow automatically sitting in inboxes.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“同一事件通知两次”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Duplicate event”?


---

<a id="t11-03"></a>

## 11.03　批量任务与队列 · Batch tasks and queues

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-03) · [Original EN](11.md#en-11-03)　/　[课程对读 · Courses](#courses)

**队列 · Queue**　按先后顺序排队等待处理的请求列表。 An ordered list of requests waiting to be processed.

![队列 · Queue — 按先后顺序排队等待处理的请求列表。 An ordered list of requests waiting to be processed.](figures/11-03.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“队列”检查阻塞任务和可执行任务。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Queue to examine blocked and eligible tasks.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把导出报表任务放进夜间批处理队列 | 队首任务暂停 | 阻塞任务和可执行任务 |
| Put report export jobs into the overnight batch queue | First item paused | blocked and eligible tasks |

**初阶 · Beginner**

> 我在做「批量任务与队列」。用一个虚构小例子教我什么是“队列”。把导出报表任务放进夜间批处理队列。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Batch tasks and queues. Teach me “Queue” with a small fictional example. Put report export jobs into the overnight batch queue. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「批量任务与队列」的队列。A 版先这样做。把导出报表任务放进夜间批处理队列。B 版只改这个条件——队首任务暂停。把变化与不变量分列。提交阻塞任务和可执行任务。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Queue in Batch tasks and queues. Version A — Put report export jobs into the overnight batch queue. Change only this condition in B — First item paused. Compare what changes and what holds. Document blocked and eligible tasks. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「批量任务与队列」。材料为[模拟输入、允许的工具、审批边界]。本题要检查队列。把导出报表任务放进夜间批处理队列。先记录原判断，再引入情境“队首任务暂停”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核阻塞任务和可执行任务。解释取舍时考虑这一点——直接并发跑大批任务会挤占在线服务的资源。未实测的部分写成待验证假设。

> Review Batch tasks and queues in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Queue. Put report export jobs into the overnight batch queue. Record the initial decision before the change “First item paused”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify blocked and eligible tasks. Justify your decision in light of this observation — Running bulk jobs concurrently starves online services of resources. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接并发跑大批任务会挤占在线服务的资源。
Running bulk jobs concurrently starves online services of resources.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“队首任务暂停”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “First item paused”?


---

<a id="t11-04"></a>

## 11.04　智能体职责与工具选择 · Agent responsibilities and tools

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-04) · [Original EN](11.md#en-11-04)　/　[课程对读 · Courses](#courses)

**角色提示 · Role prompt**　限定智能体身份与能力边界的指令文本。 Instruction text that bounds an agent’s identity and capabilities.

![角色提示 · Role prompt — 限定智能体身份与能力边界的指令文本。 Instruction text that bounds an agent’s identity and capabilities.](figures/11-04.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“角色提示”检查超出只读职责的请求。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Role prompt to examine request outside the read-only role.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 写明仅查询日程，同时把工具权限设为只读 | 新增修改日程的要求 | 超出只读职责的请求 |
| Specify calendar lookup only and set tool access to read-only | A request to edit the calendar is added | request outside the read-only role |

**初阶 · Beginner**

> 我在做「智能体职责与工具选择」。用一个虚构小例子教我什么是“角色提示”。写明仅查询日程，同时把工具权限设为只读。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Agent responsibilities and tools. Teach me “Role prompt” with a small fictional example. Specify calendar lookup only and set tool access to read-only. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「智能体职责与工具选择」的角色提示。A 版先这样做。写明仅查询日程，同时把工具权限设为只读。B 版只改这个条件——新增修改日程的要求。把变化与不变量分列。提交超出只读职责的请求。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Role prompt in Agent responsibilities and tools. Version A — Specify calendar lookup only and set tool access to read-only. Change only this condition in B — A request to edit the calendar is added. Compare what changes and what holds. Document request outside the read-only role. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「智能体职责与工具选择」。材料为[模拟输入、允许的工具、审批边界]。本题要检查角色提示。写明仅查询日程，同时把工具权限设为只读。先记录原判断，再引入情境“新增修改日程的要求”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核超出只读职责的请求。解释取舍时考虑这一点——文字说明能引导回答，实际限制写入还需要权限控制。未实测的部分写成待验证假设。

> Review Agent responsibilities and tools in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Role prompt. Specify calendar lookup only and set tool access to read-only. Record the initial decision before the change “A request to edit the calendar is added”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify request outside the read-only role. Justify your decision in light of this observation — Instructions guide behavior, while permissions enforce the write boundary. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

文字说明能引导回答，实际限制写入还需要权限控制。
Instructions guide behavior, while permissions enforce the write boundary.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“新增修改日程的要求”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “A request to edit the calendar is added”?


---

<a id="t11-05"></a>

## 11.05　工具调用与参数约束 · Tool calls and parameter rules

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-05) · [Original EN](11.md#en-11-05)　/　[课程对读 · Courses](#courses)

**参数校验 · Parameter validation**　检查工具入参类型取值范围是否合法。 Checking that tool inputs have valid types and ranges.

![参数校验 · Parameter validation — 检查工具入参类型取值范围是否合法。 Checking that tool inputs have valid types and ranges.](figures/11-05.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“参数校验”检查缺参后的拒绝原因。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Parameter validation to examine reason for rejecting incomplete input.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在调用前用模式校验日期格式与必填字段 | 缺少必填参数 | 缺参后的拒绝原因 |
| Validate date formats and required fields against a schema before calling | Required value missing | reason for rejecting incomplete input |

**初阶 · Beginner**

> 我在做「工具调用与参数约束」。用一个虚构小例子教我什么是“参数校验”。在调用前用模式校验日期格式与必填字段。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Tool calls and parameter rules. Teach me “Parameter validation” with a small fictional example. Validate date formats and required fields against a schema before calling. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「工具调用与参数约束」的参数校验。A 版先这样做。在调用前用模式校验日期格式与必填字段。B 版只改这个条件——缺少必填参数。把变化与不变量分列。提交缺参后的拒绝原因。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Parameter validation in Tool calls and parameter rules. Version A — Validate date formats and required fields against a schema before calling. Change only this condition in B — Required value missing. Compare what changes and what holds. Document reason for rejecting incomplete input. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「工具调用与参数约束」。材料为[模拟输入、允许的工具、审批边界]。本题要检查参数校验。在调用前用模式校验日期格式与必填字段。先记录原判断，再引入情境“缺少必填参数”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核缺参后的拒绝原因。解释取舍时考虑这一点——非法参数会让工具报错或写入脏数据。未实测的部分写成待验证假设。

> Review Tool calls and parameter rules in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Parameter validation. Validate date formats and required fields against a schema before calling. Record the initial decision before the change “Required value missing”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify reason for rejecting incomplete input. Justify your decision in light of this observation — Invalid parameters cause tool errors or dirty data writes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

非法参数会让工具报错或写入脏数据。
Invalid parameters cause tool errors or dirty data writes.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“缺少必填参数”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Required value missing”?


---

<a id="t11-06"></a>

## 11.06　知识库问答与检索增强（RAG） · Retrieval-augmented Q&A

**[加练 M151　答错是因为没搜到还是读错了 · Isolate retrieval and reading errors · Practice](fieldbook/practice-26.md#m151)**

> 对[问题、实际返回片段与答案]先查关键材料是否出现，再把正确片段直接提供给模型重试。区分漏检、错排和有依据仍答错。

> Inspect [query, retrieved passages and answer]. Retest with the correct passage supplied. Separate retrieval misses, ranking errors and misreading.

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-06) · [Original EN](11.md#en-11-06)　/　[课程对读 · Courses](#courses)

**检索增强生成 · Retrieval-augmented generation (RAG)**　先查资料库再据此作答的技术。 A technique that retrieves documents before generating answers.

![检索增强生成 · Retrieval-augmented generation (RAG) — 先查资料库再据此作答的技术。 A technique that retrieves documents before generating answers.](figures/11-06.png)

**课程方法 · Course lens**　[斯坦福大学图书馆 · Stanford Libraries — 研究元数据教学指南 · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

用描述数据的信息支持发现、理解和长期保存。 本题用“检索增强生成”检查相互冲突的原文位置。
Document data so others can discover, interpret and preserve them. For this exercise, use Retrieval-augmented generation (RAG) to examine conflicting passages.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把政策文档接入向量库供客服智能体检索 | 检索结果互相冲突 | 相互冲突的原文位置 |
| Index policy documents into a vector store for the support agent | Conflicting retrievals | conflicting passages |

**初阶 · Beginner**

> 我在做「知识库问答与检索增强（RAG）」。用一个虚构小例子教我什么是“检索增强生成”。把政策文档接入向量库供客服智能体检索。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Retrieval-augmented Q&A. Teach me “Retrieval-augmented generation (RAG)” with a small fictional example. Index policy documents into a vector store for the support agent. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「知识库问答与检索增强（RAG）」的检索增强生成。A 版先这样做。把政策文档接入向量库供客服智能体检索。B 版只改这个条件——检索结果互相冲突。把变化与不变量分列。提交相互冲突的原文位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Retrieval-augmented generation (RAG) in Retrieval-augmented Q&A. Version A — Index policy documents into a vector store for the support agent. Change only this condition in B — Conflicting retrievals. Compare what changes and what holds. Document conflicting passages. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「知识库问答与检索增强（RAG）」。材料为[模拟输入、允许的工具、审批边界]。本题要检查检索增强生成。把政策文档接入向量库供客服智能体检索。先记录原判断，再引入情境“检索结果互相冲突”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核相互冲突的原文位置。解释取舍时考虑这一点——纯靠模型记忆回答容易编造不存在的条款。未实测的部分写成待验证假设。

> Review Retrieval-augmented Q&A in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Retrieval-augmented generation (RAG). Index policy documents into a vector store for the support agent. Record the initial decision before the change “Conflicting retrievals”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify conflicting passages. Justify your decision in light of this observation — Answering from model memory alone risks inventing nonexistent clauses. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

纯靠模型记忆回答容易编造不存在的条款。
Answering from model memory alone risks inventing nonexistent clauses.

**方法借鉴 · Method transfer**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　/　[研究原文 · Source](https://arxiv.org/abs/2607.11192)

提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 哪一点也适用于“检索结果互相冲突”的情境？
Submit answers with page evidence. A challenge set cannot estimate everyday error rates. Which part transfers to the variation “Conflicting retrievals”?


---

<a id="t11-07"></a>

## 11.07　文档切块与引用回查 · Chunking and citation tracing

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-07) · [Original EN](11.md#en-11-07)　/　[课程对读 · Courses](#courses)

**切块 · Chunking**　把长文档拆成适合检索的小段。 Splitting long documents into small retrievable segments.

![切块 · Chunking — 把长文档拆成适合检索的小段。 Splitting long documents into small retrievable segments.](figures/11-07.png)

**课程方法 · Course lens**　[斯坦福大学图书馆 · Stanford Libraries — 研究元数据教学指南 · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)

用描述数据的信息支持发现、理解和长期保存。 本题用“切块”检查主条款与例外的相邻关系。
Document data so others can discover, interpret and preserve them. For this exercise, use Chunking to examine clause and neighbouring exception.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按段落和标题层级切分手册并保留上下文 | 例外条款落到下一段 | 主条款与例外的相邻关系 |
| Split the manual by paragraphs and headings while keeping context | Exception split away | clause and neighbouring exception |

**初阶 · Beginner**

> 我在做「文档切块与引用回查」。用一个虚构小例子教我什么是“切块”。按段落和标题层级切分手册并保留上下文。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Chunking and citation tracing. Teach me “Chunking” with a small fictional example. Split the manual by paragraphs and headings while keeping context. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「文档切块与引用回查」的切块。A 版先这样做。按段落和标题层级切分手册并保留上下文。B 版只改这个条件——例外条款落到下一段。把变化与不变量分列。提交主条款与例外的相邻关系。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Chunking in Chunking and citation tracing. Version A — Split the manual by paragraphs and headings while keeping context. Change only this condition in B — Exception split away. Compare what changes and what holds. Document clause and neighbouring exception. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「文档切块与引用回查」。材料为[模拟输入、允许的工具、审批边界]。本题要检查切块。按段落和标题层级切分手册并保留上下文。先记录原判断，再引入情境“例外条款落到下一段”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核主条款与例外的相邻关系。解释取舍时考虑这一点——整篇塞进检索会稀释关键词匹配精度。未实测的部分写成待验证假设。

> Review Chunking and citation tracing in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Chunking. Split the manual by paragraphs and headings while keeping context. Record the initial decision before the change “Exception split away”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify clause and neighbouring exception. Justify your decision in light of this observation — Feeding whole documents into retrieval dilutes keyword match precision. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

整篇塞进检索会稀释关键词匹配精度。
Feeding whole documents into retrieval dilutes keyword match precision.

**方法借鉴 · Method transfer**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　/　[研究原文 · Source](https://arxiv.org/abs/2607.11192)

提交答案和可定位的页内证据。难例集的错误比例不能充当日常差错率。 哪一点也适用于“例外条款落到下一段”的情境？
Submit answers with page evidence. A challenge set cannot estimate everyday error rates. Which part transfers to the variation “Exception split away”?


---

<a id="t11-08"></a>

## 11.08　多步骤状态与断点续跑 · Workflow state and resumption

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C569　智能体长任务中断恢复 · Resumable agent tasks](prompts/cases-04.md#c569)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c569)

> 把[长任务]分成可保存步骤，列重启时读取哪些证据、哪些操作不得重复。
>
> Break [task] into checkpoints. Identify resume evidence and actions that must not repeat.

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-08) · [Original EN](11.md#en-11-08)　/　[课程对读 · Courses](#courses)

**检查点 · Checkpoint**　记录流程已完成的步骤以便中断后恢复。 A record of completed steps so a run can resume after interruption.

![检查点 · Checkpoint — 记录流程已完成的步骤以便中断后恢复。 A record of completed steps so a run can resume after interruption.](figures/11-08.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“检查点”检查可恢复的最近状态。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Checkpoint to examine last recoverable state.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每步完成后把状态写入持久化存储 | 上次状态未保存 | 可恢复的最近状态 |
| Write state to durable storage after each step completes | Last state unsaved | last recoverable state |

**初阶 · Beginner**

> 我在做「多步骤状态与断点续跑」。用一个虚构小例子教我什么是“检查点”。每步完成后把状态写入持久化存储。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Workflow state and resumption. Teach me “Checkpoint” with a small fictional example. Write state to durable storage after each step completes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多步骤状态与断点续跑」的检查点。A 版先这样做。每步完成后把状态写入持久化存储。B 版只改这个条件——上次状态未保存。把变化与不变量分列。提交可恢复的最近状态。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Checkpoint in Workflow state and resumption. Version A — Write state to durable storage after each step completes. Change only this condition in B — Last state unsaved. Compare what changes and what holds. Document last recoverable state. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「多步骤状态与断点续跑」。材料为[模拟输入、允许的工具、审批边界]。本题要检查检查点。每步完成后把状态写入持久化存储。先记录原判断，再引入情境“上次状态未保存”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核可恢复的最近状态。解释取舍时考虑这一点——中途失败后从头重跑会重复执行副作用操作。未实测的部分写成待验证假设。

> Review Workflow state and resumption in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Checkpoint. Write state to durable storage after each step completes. Record the initial decision before the change “Last state unsaved”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify last recoverable state. Justify your decision in light of this observation — Re-running from scratch after failure repeats side-effectful operations. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

中途失败后从头重跑会重复执行副作用操作。
Re-running from scratch after failure repeats side-effectful operations.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“上次状态未保存”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Last state unsaved”?


---

<a id="t11-09"></a>

## 11.09　人工复核与授权边界 · Human review and approvals

**[加练 M156　只让 AI 写草稿，不发送 · Draft without sending · Practice](fieldbook/practice-26.md#m156)**

> 把[目标与允许动作]写成只读、可起草、必须确认三档。到需要外发或更改线上内容时停下来展示预览。

> Separate reading, drafting and approval in [task]. Stop at a preview before sending or changing live content.

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-09) · [Original EN](11.md#en-11-09)　/　[课程对读 · Courses](#courses)

**人工确认 · Human approval**　高风险动作执行前由人点头放行。 A person authorizing a high-risk action before it runs.

![人工确认 · Human approval — 高风险动作执行前由人点头放行。 A person authorizing a high-risk action before it runs.](figures/11-09.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“人工确认”检查确认前待办项。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Human approval to examine pending action awaiting consent.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 让外发邮件停在草稿阶段，列清收件人和附件供复核 | 确认人未回复 | 确认前待办项 |
| Keep outgoing mail in drafts and list recipients and attachments for review | Approval unanswered | pending action awaiting consent |

**初阶 · Beginner**

> 我在做「人工复核与授权边界」。用一个虚构小例子教我什么是“人工确认”。让外发邮件停在草稿阶段，列清收件人和附件供复核。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Human review and approvals. Teach me “Human approval” with a small fictional example. Keep outgoing mail in drafts and list recipients and attachments for review. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「人工复核与授权边界」的人工确认。A 版先这样做。让外发邮件停在草稿阶段，列清收件人和附件供复核。B 版只改这个条件——确认人未回复。把变化与不变量分列。提交确认前待办项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Human approval in Human review and approvals. Version A — Keep outgoing mail in drafts and list recipients and attachments for review. Change only this condition in B — Approval unanswered. Compare what changes and what holds. Document pending action awaiting consent. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「人工复核与授权边界」。材料为[模拟输入、允许的工具、审批边界]。本题要检查人工确认。让外发邮件停在草稿阶段，列清收件人和附件供复核。先记录原判断，再引入情境“确认人未回复”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核确认前待办项。解释取舍时考虑这一点——地址自动补全可能选中同名的其他人。未实测的部分写成待验证假设。

> Review Human review and approvals in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Human approval. Keep outgoing mail in drafts and list recipients and attachments for review. Record the initial decision before the change “Approval unanswered”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify pending action awaiting consent. Justify your decision in light of this observation — Autocomplete can pick a different recipient with the same name. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

地址自动补全可能选中同名的其他人。
Autocomplete can pick a different recipient with the same name.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“确认人未回复”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Approval unanswered”?


---

<a id="t11-10"></a>

## 11.10　多智能体分工与交接 · Multi-agent handoffs

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-10) · [Original EN](11.md#en-11-10)　/　[课程对读 · Courses](#courses)

**交接协议 · Handoff protocol**　一个智能体把上下文移交给下一个的约定。 The agreement for passing context from one agent to another.

![交接协议 · Handoff protocol — 一个智能体把上下文移交给下一个的约定。 The agreement for passing context from one agent to another.](figures/11-10.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“交接协议”检查交接中缺失的附件。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Handoff protocol to examine missing handover attachment.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在转交时附上已完成步骤摘要与待办清单 | 下一位看不到附件 | 交接中缺失的附件 |
| Include a summary of completed steps and remaining tasks when handing off | Attachment unavailable | missing handover attachment |

**初阶 · Beginner**

> 我在做「多智能体分工与交接」。用一个虚构小例子教我什么是“交接协议”。在转交时附上已完成步骤摘要与待办清单。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Multi-agent handoffs. Teach me “Handoff protocol” with a small fictional example. Include a summary of completed steps and remaining tasks when handing off. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多智能体分工与交接」的交接协议。A 版先这样做。在转交时附上已完成步骤摘要与待办清单。B 版只改这个条件——下一位看不到附件。把变化与不变量分列。提交交接中缺失的附件。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Handoff protocol in Multi-agent handoffs. Version A — Include a summary of completed steps and remaining tasks when handing off. Change only this condition in B — Attachment unavailable. Compare what changes and what holds. Document missing handover attachment. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「多智能体分工与交接」。材料为[模拟输入、允许的工具、审批边界]。本题要检查交接协议。在转交时附上已完成步骤摘要与待办清单。先记录原判断，再引入情境“下一位看不到附件”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核交接中缺失的附件。解释取舍时考虑这一点——缺少交接说明接手方会重复劳动或遗漏关键信息。未实测的部分写成待验证假设。

> Review Multi-agent handoffs in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Handoff protocol. Include a summary of completed steps and remaining tasks when handing off. Record the initial decision before the change “Attachment unavailable”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify missing handover attachment. Justify your decision in light of this observation — Without handoff notes the receiving agent duplicates work or misses key details. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少交接说明接手方会重复劳动或遗漏关键信息。
Without handoff notes the receiving agent duplicates work or misses key details.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“下一位看不到附件”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Attachment unavailable”?


---

<a id="t11-11"></a>

## 11.11　异常重试与重复执行检查 · Retries and duplicate prevention

**[加练 M048　重复点击会不会下两次单 · Check repeated submissions · Practice](fieldbook/practice-08.md#m048)**

> 用[模拟订单]重放双击、超时后重试和晚到确认，列应出现的唯一结果和重复记录识别办法。

> Replay a double click, timeout retry and late confirmation for [mock order]. Specify a single intended outcome and duplicate checks.

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-11) · [Original EN](11.md#en-11-11)　/　[课程对读 · Courses](#courses)

**幂等性 · Idempotency**　同一操作重复执行结果不变的特性。 The property that repeating an operation yields the same result.

![幂等性 · Idempotency — 同一操作重复执行结果不变的特性。 The property that repeating an operation yields the same result.](figures/11-11.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“幂等性”检查重试后的唯一结果数。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Idempotency to examine distinct outcomes after retries.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 以表单提交编号为唯一键，重试时返回已有记录 | 任务重试两次 | 重试后的唯一结果数 |
| Use the submission ID as a unique key and return the existing row on retries | Two retries | distinct outcomes after retries |

**初阶 · Beginner**

> 我在做「异常重试与重复执行检查」。用一个虚构小例子教我什么是“幂等性”。以表单提交编号为唯一键，重试时返回已有记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Retries and duplicate prevention. Teach me “Idempotency” with a small fictional example. Use the submission ID as a unique key and return the existing row on retries. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「异常重试与重复执行检查」的幂等性。A 版先这样做。以表单提交编号为唯一键，重试时返回已有记录。B 版只改这个条件——任务重试两次。把变化与不变量分列。提交重试后的唯一结果数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Idempotency in Retries and duplicate prevention. Version A — Use the submission ID as a unique key and return the existing row on retries. Change only this condition in B — Two retries. Compare what changes and what holds. Document distinct outcomes after retries. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「异常重试与重复执行检查」。材料为[模拟输入、允许的工具、审批边界]。本题要检查幂等性。以表单提交编号为唯一键，重试时返回已有记录。先记录原判断，再引入情境“任务重试两次”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核重试后的唯一结果数。解释取舍时考虑这一点——重试不应把一个报名者登记两次。未实测的部分写成待验证假设。

> Review Retries and duplicate prevention in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Idempotency. Use the submission ID as a unique key and return the existing row on retries. Record the initial decision before the change “Two retries”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify distinct outcomes after retries. Justify your decision in light of this observation — A retry should not create two registrations. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

重试不应把一个报名者登记两次。
A retry should not create two registrations.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“任务重试两次”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Two retries”?


---

<a id="t11-12"></a>

## 11.12　模型效果评测与回归 · Model evaluations and regression

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-12) · [Original EN](11.md#en-11-12)　/　[课程对读 · Courses](#courses)

**回归测试 · Regression test**　改动后验证旧功能未被破坏的测试。 A test verifying old features still work after changes.

![回归测试 · Regression test — 改动后验证旧功能未被破坏的测试。 A test verifying old features still work after changes.](figures/11-12.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“回归测试”检查修复前后同组测试记录。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Regression test to examine matched regression results.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每次改提示词后跑一遍标准问答集 | 修复后旧样例失败 | 修复前后同组测试记录 |
| Run the standard QA suite after every prompt change | Old case now fails | matched regression results |

**初阶 · Beginner**

> 我在做「模型效果评测与回归」。用一个虚构小例子教我什么是“回归测试”。每次改提示词后跑一遍标准问答集。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Model evaluations and regression. Teach me “Regression test” with a small fictional example. Run the standard QA suite after every prompt change. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「模型效果评测与回归」的回归测试。A 版先这样做。每次改提示词后跑一遍标准问答集。B 版只改这个条件——修复后旧样例失败。把变化与不变量分列。提交修复前后同组测试记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Regression test in Model evaluations and regression. Version A — Run the standard QA suite after every prompt change. Change only this condition in B — Old case now fails. Compare what changes and what holds. Document matched regression results. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「模型效果评测与回归」。材料为[模拟输入、允许的工具、审批边界]。本题要检查回归测试。每次改提示词后跑一遍标准问答集。先记录原判断，再引入情境“修复后旧样例失败”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核修复前后同组测试记录。解释取舍时考虑这一点——只看新案例会忽略改动对原有能力的副作用。未实测的部分写成待验证假设。

> Review Model evaluations and regression in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Regression test. Run the standard QA suite after every prompt change. Record the initial decision before the change “Old case now fails”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify matched regression results. Justify your decision in light of this observation — Focusing only on new cases misses regressions in existing capabilities. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看新案例会忽略改动对原有能力的副作用。
Focusing only on new cases misses regressions in existing capabilities.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“修复后旧样例失败”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Old case now fails”?


---

<a id="t11-13"></a>

## 11.13　运行日志与成本估算 · Run logs and cost estimates

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-13) · [Original EN](11.md#en-11-13)　/　[课程对读 · Courses](#courses)

**令牌用量 · Token usage**　模型处理的输入与输出文本单位数量。 The number of text units processed as input and output.

![令牌用量 · Token usage — 模型处理的输入与输出文本单位数量。 The number of text units processed as input and output.](figures/11-13.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — Python 单元测试讲义 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将函数行为写成可以反复运行的测试，单独检查正确和异常输入。 本题用“令牌用量”检查删减前后的必要上下文。
Turn expected function behaviour into repeatable tests, including exceptional inputs. For this exercise, use Token usage to examine essential context retained.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 统计每日各智能体的输入输出令牌数 | 上下文预算减半 | 删减前后的必要上下文 |
| Track daily input and output token counts per agent | Half context budget | essential context retained |

**初阶 · Beginner**

> 我在做「运行日志与成本估算」。用一个虚构小例子教我什么是“令牌用量”。统计每日各智能体的输入输出令牌数。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Run logs and cost estimates. Teach me “Token usage” with a small fictional example. Track daily input and output token counts per agent. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「运行日志与成本估算」的令牌用量。A 版先这样做。统计每日各智能体的输入输出令牌数。B 版只改这个条件——上下文预算减半。把变化与不变量分列。提交删减前后的必要上下文。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Token usage in Run logs and cost estimates. Version A — Track daily input and output token counts per agent. Change only this condition in B — Half context budget. Compare what changes and what holds. Document essential context retained. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「运行日志与成本估算」。材料为[模拟输入、允许的工具、审批边界]。本题要检查令牌用量。统计每日各智能体的输入输出令牌数。先记录原判断，再引入情境“上下文预算减半”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核删减前后的必要上下文。解释取舍时考虑这一点——不看用量就无法发现某个环节在悄悄烧钱。未实测的部分写成待验证假设。

> Review Run logs and cost estimates in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Token usage. Track daily input and output token counts per agent. Record the initial decision before the change “Half context budget”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify essential context retained. Justify your decision in light of this observation — Ignoring usage hides which stage is quietly burning budget. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不看用量就无法发现某个环节在悄悄烧钱。
Ignoring usage hides which stage is quietly burning budget.

**方法借鉴 · Method transfer**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　/　[研究原文 · Source](https://arxiv.org/abs/2610.00648)

仅分析脱敏复盘，区分收到告警和恢复服务。受控情境无法保证线上可用性。 哪一点也适用于“上下文预算减半”的情境？
Use redacted postmortems to distinguish notification from service restoration. Controlled tasks cannot certify production availability. Which part transfers to the variation “Half context budget”?


---

<a id="t11-14"></a>

## 11.14　不可信输入与权限隔离 · Untrusted content and permission boundaries

[本章目录 · Tasks](#tasks)　/　[原课中文](11.md#zh-11-14) · [Original EN](11.md#en-11-14)　/　[课程对读 · Courses](#courses)

**沙箱 · Sandbox**　限制程序访问范围的隔离运行环境。 An isolated runtime that limits what a program can access.

![沙箱 · Sandbox — 限制程序访问范围的隔离运行环境。 An isolated runtime that limits what a program can access.](figures/11-14.png)

**课程方法 · Course lens**　[加州大学伯克利分校 · UC Berkeley — 大语言模型智能体课程 · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)

将规划和工具使用放在智能体的能力、局限和评估框架中讨论。 本题用“沙箱”检查模拟与真实操作的边界。
Study planning and tool use alongside agent capabilities, limitations and evaluation. For this exercise, use Sandbox to examine simulation boundary.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在示意图上区分模拟文件处理区与其他环境 | 只保留模拟数据 | 模拟与真实操作的边界 |
| Distinguish a mock file-processing area from other environments on a diagram | Mock data only | simulation boundary |

**初阶 · Beginner**

> 我在做「不可信输入与权限隔离」。用一个虚构小例子教我什么是“沙箱”。在示意图上区分模拟文件处理区与其他环境。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Untrusted content and permission boundaries. Teach me “Sandbox” with a small fictional example. Distinguish a mock file-processing area from other environments on a diagram. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「不可信输入与权限隔离」的沙箱。A 版先这样做。在示意图上区分模拟文件处理区与其他环境。B 版只改这个条件——只保留模拟数据。把变化与不变量分列。提交模拟与真实操作的边界。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sandbox in Untrusted content and permission boundaries. Version A — Distinguish a mock file-processing area from other environments on a diagram. Change only this condition in B — Mock data only. Compare what changes and what holds. Document simulation boundary. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以自动化工程师的视角评审「不可信输入与权限隔离」。材料为[模拟输入、允许的工具、审批边界]。本题要检查沙箱。在示意图上区分模拟文件处理区与其他环境。先记录原判断，再引入情境“只保留模拟数据”。演示一次失败重试与一次越权请求，保证外部写入停在待确认状态。只做演练，标明每一步的输入、输出和停止点。重点复核模拟与真实操作的边界。解释取舍时考虑这一点——不可信文件里的恶意脚本可能读到密钥或外传数据。未实测的部分写成待验证假设。

> Review Untrusted content and permission boundaries in the role of the automation engineer using fictional or redacted material. Use [Mock inputs, allowed tools and approval boundaries]. Focus on Sandbox. Distinguish a mock file-processing area from other environments on a diagram. Record the initial decision before the change “Mock data only”. Walk through one retry and one unauthorized request. Keep external writes pending. Simulate the steps with inputs, outputs and stop conditions. Verify simulation boundary. Justify your decision in light of this observation — Malicious scripts in untrusted files could read secrets or exfiltrate data. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不可信文件里的恶意脚本可能读到密钥或外传数据。
Malicious scripts in untrusted files could read secrets or exfiltrate data.

**方法借鉴 · Method transfer**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　/　[研究原文 · Source](https://arxiv.org/abs/2609.09218)

分别记录工具权限、提示与完成判据。条件改变后分数不可直接比较。 哪一点也适用于“只保留模拟数据”的情境？
Log tools, hints and completion criteria. Scores across different setups need qualification. Which part transfers to the variation “Mock data only”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**12　摄影实拍与修图 · Photography & retouching**](studio-12.md)
