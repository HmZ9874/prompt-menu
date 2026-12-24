<a id="start"></a>

# 08　AI 入门与提问 · Working with AI　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](08.md)　/　[15 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**提示约束 · Prompt constraints**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![提示约束 · Prompt constraints — 5 行 · 5 lines · A 写摘要 · Summarise · B 带出处 · Cite sources · 控制篇幅相同，另测主张能否追溯。 · Match length, then check source coverage.](figures/studio-08.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning**　[大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。
The course pairs a model primer with a practical framework for structuring prompts.

**康奈尔大学教学创新中心 · Cornell Center for Teaching Innovation**　[课程设计指南 · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

先明确学习成果，再决定用什么评估学习。
Set outcomes before deciding how to assess learning.

**课程分析 · Analysis**

提示结构可以让回答更整齐。再用课程设计的方法检查学习者离开范例后能否发现同一类错误。
Prompt structure can tidy an answer. Use an assessment without the example to test whether learners can still find the same error.

**课堂评议 · Critique**

给相同输入只增补一个条件。哪个输出更容易检查，换一份输入后优势还在吗？
Add one condition to a fixed input. Which output is easier to audit, and does that hold for a fresh input?

**两轮提交 · Two submissions**

1. 给我可以直接复制的指令和预期输出样式。
   Give a copy-ready instruction and an example of the expected format.
2. 保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。
   Change one variable on the same input. Distinguish expected differences from observed results.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 08.01 | [让 AI 反问并帮我选 · Guided prompting through questions](#t08-01) | 只允许一个反问 · One clarification only |
| 08.02 | [模糊需求变任务说明 · Turning vague goals into briefs](#t08-02) | 目标不变但格式变 · New format, same goal |
| 08.03 | [按任务选择模型与工具 · Matching tools to tasks](#t08-03) | 预算减半 · Half the budget |
| 08.04 | [准备背景与参考材料 · Context and reference packs](#t08-04) | 资料没有答案 · Answer absent |
| 08.05 | [指定受众与角色边界 · Audience and role boundaries](#t08-05) | 去掉角色描述 · Omit persona |
| 08.06 | [用示例和反例描述标准 · Examples and counterexamples](#t08-06) | 加入一个极相似反例 · Near miss added |
| 08.07 | [拆解长任务与检查点 · Task breakdown and checkpoints](#t08-07) | 中途暂停 · Stop midway |
| 08.08 | [处理互相冲突的要求 · Resolving conflicting constraints](#t08-08) | 两个限制互相冲突 · Conflicting constraints |
| 08.09 | [指定表格、清单与 JSON 输出 · Tables, checklists and JSON output](#t08-09) | 空值与空字符串并存 · Null and empty string |
| 08.10 | [对比两版结果与修改 · Comparing and revising outputs](#t08-10) | 只改一个限定词 · One qualifier changes |
| 08.11 | [分析提示词失效原因 · Diagnosing failed prompts](#t08-11) | 换掉唯一输入样例 · Replace sole example |
| 08.12 | [多轮对话与上下文交接 · Conversation handoffs](#t08-12) | 换人继续任务 · New operator resumes |
| 08.13 | [提示词模板与版本管理 · Prompt templates and versioning](#t08-13) | 恢复旧提示 · Restore earlier prompt |
| 08.14 | [识别不确定回答与编造 · Detecting unsupported answers](#t08-14) | 来源标题真实但内容不符 · Real title, unrelated claim |
| 08.15 | [隐私脱敏与上传前检查 · Redaction before upload](#t08-15) | 删去姓名仍可识别 · Identifiable after name removal |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　431 人的编程课随机研究对比四种提示训练，六周后仍有提示能力改善，但期末成绩无对应组间差异。 **课堂应用与边界**　另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。
  - A randomised programming-course study of 431 learners compared four interventions. Prompting gains persisted at six weeks without matching exam differences. **Application and limits**　Test independent transfer without AI separately from prompt quality.
- [R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64)　四个同题案例把成品与对话、工作表和反思记录对照，显示相近结果背后过程可能不同。 **课堂应用与边界**　附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。
  - Four matched-topic cases compare outputs with chats, worksheets and reflection. Similar grades can conceal different processes. **Application and limits**　Attach one consequential revision. Cases suggest what to inspect without estimating prevalence.
- [R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　跨组织研究关注不同部门在安全意识教育中的差异，提醒读者留意汇总结果掩盖的变化。 **课堂应用与边界**　只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。
  - A cross-organisation study examines departmental differences in security awareness obscured by global summaries. **Application and limits**　Use anonymous group records to audit training coverage. Aggregates cannot label individuals.

---

<a id="t08-01"></a>

## 08.01　让 AI 反问并帮我选 · Guided prompting through questions

**[加练 M001　下一问怎样最省事 · Choose the most informative question · Practice](fieldbook/practice-01.md#m001)**

> 对[几个可能的需求]，列出每个问题能排除哪些选项。先问最能缩小范围且我最容易回答的一题，答完重排。

> For [possible needs], show what each question rules out. Ask the easiest high-value question first and rerank after my answer.

**[加练 B01　用二选一找出审美偏好 · Preference elicitation by comparison · Practice](guides/PRACTICE.md#b01)**

> 我说不清[想要的感觉]。每轮给两个只差一个特征的选项。三轮后总结我的选择，再用一个反例让我纠正。

> I struggle to describe [look]. Offer pairs differing in one feature. After three choices summarize my preferences and test a counterexample.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-01) · [Original EN](08.md#en-08-01)　/　[课程对读 · Courses](#courses)

**澄清式提问 · Clarifying questions**　让 AI 先反问再作答的指令。 Instructing the AI to ask before answering.

![澄清式提问 · Clarifying questions — 让 AI 先反问再作答的指令。 Instructing the AI to ask before answering.](figures/08-01.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“澄清式提问”检查一个回答能排除的选项。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Clarifying questions to examine options excluded by one answer.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先问我这张图要用在哪里，再给两种版式让我选 | 只允许一个反问 | 一个回答能排除的选项 |
| Ask where the image will appear, then offer two layouts | One clarification only | options excluded by one answer |

**初阶 · Beginner**

> 我在做「让 AI 反问并帮我选」。用一个虚构小例子教我什么是“澄清式提问”。先问我这张图要用在哪里，再给两种版式让我选。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Guided prompting through questions. Teach me “Clarifying questions” with a small fictional example. Ask where the image will appear, then offer two layouts. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「让 AI 反问并帮我选」的澄清式提问。A 版先这样做。先问我这张图要用在哪里，再给两种版式让我选。B 版只改这个条件——只允许一个反问。把变化与不变量分列。提交一个回答能排除的选项。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Clarifying questions in Guided prompting through questions. Version A — Ask where the image will appear, then offer two layouts. Change only this condition in B — One clarification only. Compare what changes and what holds. Document options excluded by one answer. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「让 AI 反问并帮我选」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查澄清式提问。先问我这张图要用在哪里，再给两种版式让我选。先记录原判断，再引入情境“只允许一个反问”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核一个回答能排除的选项。解释取舍时考虑这一点——同一张海报在手机上和橱窗里需要不同的阅读距离。先区分用途，再给两个有明显区别的小样。每答一次只改变一个关键条件，才能知道是哪项选择起作用。未实测的部分写成待验证假设。

> Review Guided prompting through questions in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Clarifying questions. Ask where the image will appear, then offer two layouts. Record the initial decision before the change “One clarification only”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify options excluded by one answer. Justify your decision in light of this observation — A window poster and a phone graphic are read from different distances. Start with the use case, then vary one choice between examples to show what changed. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

同一张海报在手机上和橱窗里需要不同的阅读距离。先区分用途，再给两个有明显区别的小样。每答一次只改变一个关键条件，才能知道是哪项选择起作用。
A window poster and a phone graphic are read from different distances. Start with the use case, then vary one choice between examples to show what changed.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“只允许一个反问”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “One clarification only”?


---

<a id="t08-02"></a>

## 08.02　模糊需求变任务说明 · Turning vague goals into briefs

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C532　一句话需求变项目任务书 · One sentence to a working brief](prompts/cases-01.md#c532)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-01.md#c532)

> 把[一句话想法]写成任务说明。先逐次问用途、受众和不可改动项，确认后给一个合格样例。
>
> Turn [idea] into a brief. Ask about use, audience and fixed details one at a time, then give a passing example.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-02) · [Original EN](08.md#en-08-02)　/　[课程对读 · Courses](#courses)

**任务规格化 · Task specification**　把模糊想法写成可执行说明。 Turning a vague idea into an actionable brief.

![任务规格化 · Task specification — 把模糊想法写成可执行说明。 Turning a vague idea into an actionable brief.](figures/08-02.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“任务规格化”检查格式变化前后的字段映射。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Task specification to examine output field mapping.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出目标、输入、约束和验收标准 | 目标不变但格式变 | 格式变化前后的字段映射 |
| List goal, inputs, constraints, and acceptance criteria | New format, same goal | output field mapping |

**初阶 · Beginner**

> 我在做「模糊需求变任务说明」。用一个虚构小例子教我什么是“任务规格化”。列出目标、输入、约束和验收标准。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Turning vague goals into briefs. Teach me “Task specification” with a small fictional example. List goal, inputs, constraints, and acceptance criteria. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「模糊需求变任务说明」的任务规格化。A 版先这样做。列出目标、输入、约束和验收标准。B 版只改这个条件——目标不变但格式变。把变化与不变量分列。提交格式变化前后的字段映射。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Task specification in Turning vague goals into briefs. Version A — List goal, inputs, constraints, and acceptance criteria. Change only this condition in B — New format, same goal. Compare what changes and what holds. Document output field mapping. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「模糊需求变任务说明」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查任务规格化。列出目标、输入、约束和验收标准。先记录原判断，再引入情境“目标不变但格式变”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核格式变化前后的字段映射。解释取舍时考虑这一点——缺少边界时 AI 会自行补全错误条件。未实测的部分写成待验证假设。

> Review Turning vague goals into briefs in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Task specification. List goal, inputs, constraints, and acceptance criteria. Record the initial decision before the change “New format, same goal”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify output field mapping. Justify your decision in light of this observation — Without limits the AI fills gaps with wrong assumptions. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少边界时 AI 会自行补全错误条件。
Without limits the AI fills gaps with wrong assumptions.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“目标不变但格式变”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “New format, same goal”?


---

<a id="t08-03"></a>

## 08.03　按任务选择模型与工具 · Matching tools to tasks

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-03) · [Original EN](08.md#en-08-03)　/　[课程对读 · Courses](#courses)

**模型匹配 · Model fit**　按任务难度选择合适模型。 Choosing the model that matches task difficulty.

![模型匹配 · Model fit — 按任务难度选择合适模型。 Choosing the model that matches task difficulty.](figures/08-03.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“模型匹配”检查相同样本的质量和成本。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Model fit to examine matched quality and cost.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 让候选工具处理同一页带表格的扫描件，比较错列数与耗时 | 预算减半 | 相同样本的质量和成本 |
| Run the same scanned table through each tool and compare column errors and elapsed time | Half the budget | matched quality and cost |

**初阶 · Beginner**

> 我在做「按任务选择模型与工具」。用一个虚构小例子教我什么是“模型匹配”。让候选工具处理同一页带表格的扫描件，比较错列数与耗时。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Matching tools to tasks. Teach me “Model fit” with a small fictional example. Run the same scanned table through each tool and compare column errors and elapsed time. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「按任务选择模型与工具」的模型匹配。A 版先这样做。让候选工具处理同一页带表格的扫描件，比较错列数与耗时。B 版只改这个条件——预算减半。把变化与不变量分列。提交相同样本的质量和成本。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Model fit in Matching tools to tasks. Version A — Run the same scanned table through each tool and compare column errors and elapsed time. Change only this condition in B — Half the budget. Compare what changes and what holds. Document matched quality and cost. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「按任务选择模型与工具」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查模型匹配。让候选工具处理同一页带表格的扫描件，比较错列数与耗时。先记录原判断，再引入情境“预算减半”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核相同样本的质量和成本。解释取舍时考虑这一点——模型大小不能直接预测特定表格的还原效果。未实测的部分写成待验证假设。

> Review Matching tools to tasks in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Model fit. Run the same scanned table through each tool and compare column errors and elapsed time. Record the initial decision before the change “Half the budget”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify matched quality and cost. Justify your decision in light of this observation — Model size alone cannot predict performance on a particular layout. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

模型大小不能直接预测特定表格的还原效果。
Model size alone cannot predict performance on a particular layout.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“预算减半”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Half the budget”?


---

<a id="t08-04"></a>

## 08.04　准备背景与参考材料 · Context and reference packs

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-04) · [Original EN](08.md#en-08-04)　/　[课程对读 · Courses](#courses)

**依据材料作答 · Grounding**　用可核对的材料约束回答。 Tying an answer to verifiable evidence.

![依据材料作答 · Grounding — 用可核对的材料约束回答。 Tying an answer to verifiable evidence.](figures/08-04.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“依据材料作答”检查无法从材料推出的主张。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Grounding to examine unsupported claim.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 粘贴产品手册段落并要求据此回答 | 资料没有答案 | 无法从材料推出的主张 |
| Paste the manual section and require answers based on it | Answer absent | unsupported claim |

**初阶 · Beginner**

> 我在做「准备背景与参考材料」。用一个虚构小例子教我什么是“依据材料作答”。粘贴产品手册段落并要求据此回答。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Context and reference packs. Teach me “Grounding” with a small fictional example. Paste the manual section and require answers based on it. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「准备背景与参考材料」的依据材料作答。A 版先这样做。粘贴产品手册段落并要求据此回答。B 版只改这个条件——资料没有答案。把变化与不变量分列。提交无法从材料推出的主张。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Grounding in Context and reference packs. Version A — Paste the manual section and require answers based on it. Change only this condition in B — Answer absent. Compare what changes and what holds. Document unsupported claim. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「准备背景与参考材料」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查依据材料作答。粘贴产品手册段落并要求据此回答。先记录原判断，再引入情境“资料没有答案”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核无法从材料推出的主张。解释取舍时考虑这一点——缺少依据时容易把常见参数误当成本品规格。未实测的部分写成待验证假设。

> Review Context and reference packs in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Grounding. Paste the manual section and require answers based on it. Record the initial decision before the change “Answer absent”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify unsupported claim. Justify your decision in light of this observation — Without evidence, a typical specification can be mistaken for this product’s actual value. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少依据时容易把常见参数误当成本品规格。
Without evidence, a typical specification can be mistaken for this product’s actual value.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“资料没有答案”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Answer absent”?


---

<a id="t08-05"></a>

## 08.05　指定受众与角色边界 · Audience and role boundaries

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-05) · [Original EN](08.md#en-08-05)　/　[课程对读 · Courses](#courses)

**角色限定 · Role scoping**　限定 AI 的身份与能力范围。 Defining the AI identity and capability boundary.

![角色限定 · Role scoping — 限定 AI 的身份与能力范围。 Defining the AI identity and capability boundary.](figures/08-05.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“角色限定”检查去掉角色后缺失的要求。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Role scoping to examine lost role requirement.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 写明“你是面向新手的科普作者” | 去掉角色描述 | 去掉角色后缺失的要求 |
| Write “You are a science writer for beginners” | Omit persona | lost role requirement |

**初阶 · Beginner**

> 我在做「指定受众与角色边界」。用一个虚构小例子教我什么是“角色限定”。写明“你是面向新手的科普作者”。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Audience and role boundaries. Teach me “Role scoping” with a small fictional example. Write “You are a science writer for beginners”. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「指定受众与角色边界」的角色限定。A 版先这样做。写明“你是面向新手的科普作者”。B 版只改这个条件——去掉角色描述。把变化与不变量分列。提交去掉角色后缺失的要求。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Role scoping in Audience and role boundaries. Version A — Write “You are a science writer for beginners”. Change only this condition in B — Omit persona. Compare what changes and what holds. Document lost role requirement. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「指定受众与角色边界」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查角色限定。写明“你是面向新手的科普作者”。先记录原判断，再引入情境“去掉角色描述”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核去掉角色后缺失的要求。解释取舍时考虑这一点——不限定角色时语气和专业度会漂移。未实测的部分写成待验证假设。

> Review Audience and role boundaries in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Role scoping. Write “You are a science writer for beginners”. Record the initial decision before the change “Omit persona”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify lost role requirement. Justify your decision in light of this observation — Without role limits tone and expertise drift. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不限定角色时语气和专业度会漂移。
Without role limits tone and expertise drift.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“去掉角色描述”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Omit persona”?


---

<a id="t08-06"></a>

## 08.06　用示例和反例描述标准 · Examples and counterexamples

**[加练 B02　把形容词变成可调参数 · Turning adjectives into adjustable settings · Practice](guides/PRACTICE.md#b02)**

> 把[高级但别太冷]拆成能看见的变化。各写轻、中、强三档，每次只改一项，让我说哪里过头了。

> Translate [polished but warm] into observable changes. Vary one feature across three levels and ask where it goes too far.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-06) · [Original EN](08.md#en-08-06)　/　[课程对读 · Courses](#courses)

**对照示例 · Contrastive examples**　用正确和错误样例界定标准。 Setting standards with correct and wrong examples.

![对照示例 · Contrastive examples — 用正确和错误样例界定标准。 Setting standards with correct and wrong examples.](figures/08-06.png)

**课程方法 · Course lens**　[康奈尔大学教学创新中心 · Cornell Center for Teaching Innovation — 课程设计指南 · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

先明确学习成果，再决定用什么评估学习。 本题用“对照示例”检查正反例的最小差别。
Set outcomes before deciding how to assess learning. For this exercise, use Contrastive examples to examine minimal contrast.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照一句模糊要求和一句可检验的要求 | 加入一个极相似反例 | 正反例的最小差别 |
| Compare one vague instruction and one testable instruction | Near miss added | minimal contrast |

**初阶 · Beginner**

> 我在做「用示例和反例描述标准」。用一个虚构小例子教我什么是“对照示例”。对照一句模糊要求和一句可检验的要求。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Examples and counterexamples. Teach me “Contrastive examples” with a small fictional example. Compare one vague instruction and one testable instruction. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「用示例和反例描述标准」的对照示例。A 版先这样做。对照一句模糊要求和一句可检验的要求。B 版只改这个条件——加入一个极相似反例。把变化与不变量分列。提交正反例的最小差别。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Contrastive examples in Examples and counterexamples. Version A — Compare one vague instruction and one testable instruction. Change only this condition in B — Near miss added. Compare what changes and what holds. Document minimal contrast. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「用示例和反例描述标准」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查对照示例。对照一句模糊要求和一句可检验的要求。先记录原判断，再引入情境“加入一个极相似反例”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核正反例的最小差别。解释取舍时考虑这一点——只说要求而不举例时理解会偏差。未实测的部分写成待验证假设。

> Review Examples and counterexamples in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Contrastive examples. Compare one vague instruction and one testable instruction. Record the initial decision before the change “Near miss added”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify minimal contrast. Justify your decision in light of this observation — Stating rules without examples leads to misinterpretation. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只说要求而不举例时理解会偏差。
Stating rules without examples leads to misinterpretation.

**方法借鉴 · Method transfer**　[R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64)　/　[研究原文 · Source](https://arxiv.org/abs/2612.10710)

附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 哪一点也适用于“加入一个极相似反例”的情境？
Attach one consequential revision. Cases suggest what to inspect without estimating prevalence. Which part transfers to the variation “Near miss added”?


---

<a id="t08-07"></a>

## 08.07　拆解长任务与检查点 · Task breakdown and checkpoints

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-07) · [Original EN](08.md#en-08-07)　/　[课程对读 · Courses](#courses)

**检查点 · Checkpoint**　把长任务切成带验证的小步。 Breaking a long task into verifiable substeps.

![检查点 · Checkpoint — 把长任务切成带验证的小步。 Breaking a long task into verifiable substeps.](figures/08-07.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“检查点”检查恢复所需的最后结果。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Checkpoint to examine last state needed to resume.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每完成一步让我确认后再继续下一步 | 中途暂停 | 恢复所需的最后结果 |
| Ask me to confirm each step before proceeding | Stop midway | last state needed to resume |

**初阶 · Beginner**

> 我在做「拆解长任务与检查点」。用一个虚构小例子教我什么是“检查点”。每完成一步让我确认后再继续下一步。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Task breakdown and checkpoints. Teach me “Checkpoint” with a small fictional example. Ask me to confirm each step before proceeding. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「拆解长任务与检查点」的检查点。A 版先这样做。每完成一步让我确认后再继续下一步。B 版只改这个条件——中途暂停。把变化与不变量分列。提交恢复所需的最后结果。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Checkpoint in Task breakdown and checkpoints. Version A — Ask me to confirm each step before proceeding. Change only this condition in B — Stop midway. Compare what changes and what holds. Document last state needed to resume. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「拆解长任务与检查点」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查检查点。每完成一步让我确认后再继续下一步。先记录原判断，再引入情境“中途暂停”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核恢复所需的最后结果。解释取舍时考虑这一点——一口气跑完出错后难以定位哪步坏了。未实测的部分写成待验证假设。

> Review Task breakdown and checkpoints in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Checkpoint. Ask me to confirm each step before proceeding. Record the initial decision before the change “Stop midway”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify last state needed to resume. Justify your decision in light of this observation — Running all at once makes it hard to find the failure point. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

一口气跑完出错后难以定位哪步坏了。
Running all at once makes it hard to find the failure point.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“中途暂停”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Stop midway”?


---

<a id="t08-08"></a>

## 08.08　处理互相冲突的要求 · Resolving conflicting constraints

**[加练 M002　老板和客户的要求互相冲突 · Conflicting stakeholder requests · Practice](fieldbook/practice-01.md#m002)**

> 对[两份要求]按来源、硬约束、偏好分栏。只问会改变方案的冲突，等确认后再合成一版。

> Separate sources, constraints and preferences in [two briefs]. Ask only about conflicts affecting the result before combining them.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-08) · [Original EN](08.md#en-08-08)　/　[课程对读 · Courses](#courses)

**优先级排序 · Priority ordering**　明确冲突要求中哪个优先。 Declaring which conflicting requirement wins.

![优先级排序 · Priority ordering — 明确冲突要求中哪个优先。 Declaring which conflicting requirement wins.](figures/08-08.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“优先级排序”检查无法同时满足的条件对。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Priority ordering to examine incompatible constraints.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 写明“准确性高于简洁性” | 两个限制互相冲突 | 无法同时满足的条件对 |
| State “Accuracy takes priority over brevity” | Conflicting constraints | incompatible constraints |

**初阶 · Beginner**

> 我在做「处理互相冲突的要求」。用一个虚构小例子教我什么是“优先级排序”。写明“准确性高于简洁性”。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Resolving conflicting constraints. Teach me “Priority ordering” with a small fictional example. State “Accuracy takes priority over brevity”. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「处理互相冲突的要求」的优先级排序。A 版先这样做。写明“准确性高于简洁性”。B 版只改这个条件——两个限制互相冲突。把变化与不变量分列。提交无法同时满足的条件对。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Priority ordering in Resolving conflicting constraints. Version A — State “Accuracy takes priority over brevity”. Change only this condition in B — Conflicting constraints. Compare what changes and what holds. Document incompatible constraints. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「处理互相冲突的要求」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查优先级排序。写明“准确性高于简洁性”。先记录原判断，再引入情境“两个限制互相冲突”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核无法同时满足的条件对。解释取舍时考虑这一点——不排序时模型随机取舍导致结果不稳定。未实测的部分写成待验证假设。

> Review Resolving conflicting constraints in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Priority ordering. State “Accuracy takes priority over brevity”. Record the initial decision before the change “Conflicting constraints”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify incompatible constraints. Justify your decision in light of this observation — Without ranking the model picks arbitrarily and results vary. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不排序时模型随机取舍导致结果不稳定。
Without ranking the model picks arbitrarily and results vary.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“两个限制互相冲突”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Conflicting constraints”?


---

<a id="t08-09"></a>

## 08.09　指定表格、清单与 JSON 输出 · Tables, checklists and JSON output

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-09) · [Original EN](08.md#en-08-09)　/　[课程对读 · Courses](#courses)

**结构化输出 · Structured output**　指定机器可读的返回格式。 Requiring machine readable return format.

![结构化输出 · Structured output — 指定机器可读的返回格式。 Requiring machine readable return format.](figures/08-09.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“结构化输出”检查两类空值的输出样例。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Structured output to examine null and empty outputs.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 返回对象组成的 JSON 数组，每个对象都按给定字段名填写 | 空值与空字符串并存 | 两类空值的输出样例 |
| Return a JSON array of objects with the specified field names | Null and empty string | null and empty outputs |

**初阶 · Beginner**

> 我在做「指定表格、清单与 JSON 输出」。用一个虚构小例子教我什么是“结构化输出”。返回对象组成的 JSON 数组，每个对象都按给定字段名填写。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Tables, checklists and JSON output. Teach me “Structured output” with a small fictional example. Return a JSON array of objects with the specified field names. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「指定表格、清单与 JSON 输出」的结构化输出。A 版先这样做。返回对象组成的 JSON 数组，每个对象都按给定字段名填写。B 版只改这个条件——空值与空字符串并存。把变化与不变量分列。提交两类空值的输出样例。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Structured output in Tables, checklists and JSON output. Version A — Return a JSON array of objects with the specified field names. Change only this condition in B — Null and empty string. Compare what changes and what holds. Document null and empty outputs. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「指定表格、清单与 JSON 输出」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查结构化输出。返回对象组成的 JSON 数组，每个对象都按给定字段名填写。先记录原判断，再引入情境“空值与空字符串并存”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核两类空值的输出样例。解释取舍时考虑这一点——自由文本需要额外解析且易出错。未实测的部分写成待验证假设。

> Review Tables, checklists and JSON output in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Structured output. Return a JSON array of objects with the specified field names. Record the initial decision before the change “Null and empty string”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify null and empty outputs. Justify your decision in light of this observation — Free text needs extra parsing and is error prone. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

自由文本需要额外解析且易出错。
Free text needs extra parsing and is error prone.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“空值与空字符串并存”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Null and empty string”?


---

<a id="t08-10"></a>

## 08.10　对比两版结果与修改 · Comparing and revising outputs

**[加练 B04　拼合多个版本中的优点 · Combining selected parts of drafts · Practice](guides/PRACTICE.md#b04)**

> 从[三稿]取甲的开头、乙的论证、丙的例子。逐段标来源，修好接口，列出拼接后新增的矛盾。

> Use the opening of A, argument of B and examples of C from [three drafts]. Track each source and flag contradictions introduced by the merge.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-10) · [Original EN](08.md#en-08-10)　/　[课程对读 · Courses](#courses)

**差异比对 · Diff comparison**　逐条对比两版输出的改动。 Comparing two outputs change by change.

![差异比对 · Diff comparison — 逐条对比两版输出的改动。 Comparing two outputs change by change.](figures/08-10.png)

**课程方法 · Course lens**　[康奈尔大学教学创新中心 · Cornell Center for Teaching Innovation — 课程设计指南 · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

先明确学习成果，再决定用什么评估学习。 本题用“差异比对”检查限定词影响的那一行。
Set outcomes before deciding how to assess learning. For this exercise, use Diff comparison to examine line affected by qualifier.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把新旧版本并列标注增删改位置 | 只改一个限定词 | 限定词影响的那一行 |
| Place old and new versions side by side marking edits | One qualifier changes | line affected by qualifier |

**初阶 · Beginner**

> 我在做「对比两版结果与修改」。用一个虚构小例子教我什么是“差异比对”。把新旧版本并列标注增删改位置。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Comparing and revising outputs. Teach me “Diff comparison” with a small fictional example. Place old and new versions side by side marking edits. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「对比两版结果与修改」的差异比对。A 版先这样做。把新旧版本并列标注增删改位置。B 版只改这个条件——只改一个限定词。把变化与不变量分列。提交限定词影响的那一行。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Diff comparison in Comparing and revising outputs. Version A — Place old and new versions side by side marking edits. Change only this condition in B — One qualifier changes. Compare what changes and what holds. Document line affected by qualifier. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「对比两版结果与修改」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查差异比对。把新旧版本并列标注增删改位置。先记录原判断，再引入情境“只改一个限定词”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核限定词影响的那一行。解释取舍时考虑这一点——只看新版会忽略被悄悄删除的内容。未实测的部分写成待验证假设。

> Review Comparing and revising outputs in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Diff comparison. Place old and new versions side by side marking edits. Record the initial decision before the change “One qualifier changes”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify line affected by qualifier. Justify your decision in light of this observation — Reading only the new version misses silently removed content. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看新版会忽略被悄悄删除的内容。
Reading only the new version misses silently removed content.

**方法借鉴 · Method transfer**　[R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64)　/　[研究原文 · Source](https://arxiv.org/abs/2612.10710)

附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 哪一点也适用于“只改一个限定词”的情境？
Attach one consequential revision. Cases suggest what to inspect without estimating prevalence. Which part transfers to the variation “One qualifier changes”?


---

<a id="t08-11"></a>

## 08.11　分析提示词失效原因 · Diagnosing failed prompts

**[加练 M004　同一条提示词反复跑偏 · Diagnose inconsistent answers · Practice](fieldbook/practice-01.md#m004)**

> 对[三次回答]找共同误读，逐次只改目标、材料或格式中的一项，标出哪一改动解决了问题。

> Compare [three replies]. Vary only goal, evidence or format per test and identify the change that fixed the error.

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C538　AI 失败案例诊断课 · AI failure clinic](prompts/cases-01.md#c538)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-01.md#c538)

> 对照[要求和错误输出]，定位最可能失效的一句，只改这一句再给复测题。
>
> Compare [brief and failure], change the likeliest faulty line alone and supply a retest.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-11) · [Original EN](08.md#en-08-11)　/　[课程对读 · Courses](#courses)

**失效归因 · Failure attribution**　定位提示词哪部分导致坏结果。 Identifying which prompt part caused the bad result.

![失效归因 · Failure attribution — 定位提示词哪部分导致坏结果。 Identifying which prompt part caused the bad result.](figures/08-11.png)

**课程方法 · Course lens**　[康奈尔大学教学创新中心 · Cornell Center for Teaching Innovation — 课程设计指南 · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

先明确学习成果，再决定用什么评估学习。 本题用“失效归因”检查新旧样例的共同失败点。
Set outcomes before deciding how to assess learning. For this exercise, use Failure attribution to examine shared failure across examples.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每次只改一句要求，用同样的输入复测并记录差异 | 换掉唯一输入样例 | 新旧样例的共同失败点 |
| Change one instruction at a time and repeat the test on the same input | Replace sole example | shared failure across examples |

**初阶 · Beginner**

> 我在做「分析提示词失效原因」。用一个虚构小例子教我什么是“失效归因”。每次只改一句要求，用同样的输入复测并记录差异。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Diagnosing failed prompts. Teach me “Failure attribution” with a small fictional example. Change one instruction at a time and repeat the test on the same input. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「分析提示词失效原因」的失效归因。A 版先这样做。每次只改一句要求，用同样的输入复测并记录差异。B 版只改这个条件——换掉唯一输入样例。把变化与不变量分列。提交新旧样例的共同失败点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Failure attribution in Diagnosing failed prompts. Version A — Change one instruction at a time and repeat the test on the same input. Change only this condition in B — Replace sole example. Compare what changes and what holds. Document shared failure across examples. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「分析提示词失效原因」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查失效归因。每次只改一句要求，用同样的输入复测并记录差异。先记录原判断，再引入情境“换掉唯一输入样例”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核新旧样例的共同失败点。解释取舍时考虑这一点——笼统重跑无法知道真正原因。未实测的部分写成待验证假设。

> Review Diagnosing failed prompts in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Failure attribution. Change one instruction at a time and repeat the test on the same input. Record the initial decision before the change “Replace sole example”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify shared failure across examples. Justify your decision in light of this observation — Vague reruns never reveal the real cause. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

笼统重跑无法知道真正原因。
Vague reruns never reveal the real cause.

**方法借鉴 · Method transfer**　[R64 教师作业归因 · Teaching portfolios](STUDIO-RESEARCH.md#r64)　/　[研究原文 · Source](https://arxiv.org/abs/2612.10710)

附一份关键修改记录。小样本只能提示应查什么，不能估计普遍比例。 哪一点也适用于“换掉唯一输入样例”的情境？
Attach one consequential revision. Cases suggest what to inspect without estimating prevalence. Which part transfers to the variation “Replace sole example”?


---

<a id="t08-12"></a>

## 08.12　多轮对话与上下文交接 · Conversation handoffs

**[加练 B03　分批发材料与收齐确认 · Multi-part input and completion checks · Practice](guides/PRACTICE.md#b03)**

> 我将分批发[材料]。先回报已收编号、重复件和缺件。收到结束语且清单齐全后再分析，缺件时先问我。

> As I send [files] in parts, track arrivals, duplicates and gaps. Start analysis after my closing signal and a complete manifest.

**[加练 B05　长对话中的要求变更 · Tracking changed requirements · Practice](guides/PRACTICE.md#b05)**

> 对[多轮聊天]逐条标明哪一轮新增、替换或撤销了什么。只把仍有效的条件写进最终提示词，保留未解决的分歧。

> Trace additions, replacements and withdrawals across [conversation]. Build a final prompt from active requirements and retain unresolved disputes.

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-12) · [Original EN](08.md#en-08-12)　/　[课程对读 · Courses](#courses)

**上下文交接 · Context handoff**　跨会话传递必要背景信息。 Carrying essential context across sessions.

![上下文交接 · Context handoff — 跨会话传递必要背景信息。 Carrying essential context across sessions.](figures/08-12.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“上下文交接”检查接手人缺的必要上下文。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Context handoff to examine context missing at handover.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在新对话开头附上上一轮结论摘要 | 换人继续任务 | 接手人缺的必要上下文 |
| Start the new chat with a summary of prior conclusions | New operator resumes | context missing at handover |

**初阶 · Beginner**

> 我在做「多轮对话与上下文交接」。用一个虚构小例子教我什么是“上下文交接”。在新对话开头附上上一轮结论摘要。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Conversation handoffs. Teach me “Context handoff” with a small fictional example. Start the new chat with a summary of prior conclusions. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多轮对话与上下文交接」的上下文交接。A 版先这样做。在新对话开头附上上一轮结论摘要。B 版只改这个条件——换人继续任务。把变化与不变量分列。提交接手人缺的必要上下文。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Context handoff in Conversation handoffs. Version A — Start the new chat with a summary of prior conclusions. Change only this condition in B — New operator resumes. Compare what changes and what holds. Document context missing at handover. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「多轮对话与上下文交接」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查上下文交接。在新对话开头附上上一轮结论摘要。先记录原判断，再引入情境“换人继续任务”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核接手人缺的必要上下文。解释取舍时考虑这一点——丢失上下文会让 AI 重复已否定的方案。未实测的部分写成待验证假设。

> Review Conversation handoffs in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Context handoff. Start the new chat with a summary of prior conclusions. Record the initial decision before the change “New operator resumes”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify context missing at handover. Justify your decision in light of this observation — Lost context makes the AI repeat rejected options. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

丢失上下文会让 AI 重复已否定的方案。
Lost context makes the AI repeat rejected options.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“换人继续任务”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “New operator resumes”?


---

<a id="t08-13"></a>

## 08.13　提示词模板与版本管理 · Prompt templates and versioning

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-13) · [Original EN](08.md#en-08-13)　/　[课程对读 · Courses](#courses)

**版本控制 · Version control**　对提示词做编号存档便于回溯。 Numbering and archiving prompts for traceability.

![版本控制 · Version control — 对提示词做编号存档便于回溯。 Numbering and archiving prompts for traceability.](figures/08-13.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“版本控制”检查旧版提示对应输出。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Version control to examine prior version output.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 每次修改保存为新版本号并记录改动 | 恢复旧提示 | 旧版提示对应输出 |
| Save each edit as a new version noting changes | Restore earlier prompt | prior version output |

**初阶 · Beginner**

> 我在做「提示词模板与版本管理」。用一个虚构小例子教我什么是“版本控制”。每次修改保存为新版本号并记录改动。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Prompt templates and versioning. Teach me “Version control” with a small fictional example. Save each edit as a new version noting changes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「提示词模板与版本管理」的版本控制。A 版先这样做。每次修改保存为新版本号并记录改动。B 版只改这个条件——恢复旧提示。把变化与不变量分列。提交旧版提示对应输出。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Version control in Prompt templates and versioning. Version A — Save each edit as a new version noting changes. Change only this condition in B — Restore earlier prompt. Compare what changes and what holds. Document prior version output. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「提示词模板与版本管理」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查版本控制。每次修改保存为新版本号并记录改动。先记录原判断，再引入情境“恢复旧提示”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核旧版提示对应输出。解释取舍时考虑这一点——覆盖旧版后无法复现曾经有效的配置。未实测的部分写成待验证假设。

> Review Prompt templates and versioning in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Version control. Save each edit as a new version noting changes. Record the initial decision before the change “Restore earlier prompt”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify prior version output. Justify your decision in light of this observation — Overwriting loses the configuration that once worked. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

覆盖旧版后无法复现曾经有效的配置。
Overwriting loses the configuration that once worked.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“恢复旧提示”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Restore earlier prompt”?


---

<a id="t08-14"></a>

## 08.14　识别不确定回答与编造 · Detecting unsupported answers

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-14) · [Original EN](08.md#en-08-14)　/　[课程对读 · Courses](#courses)

**幻觉检测 · Hallucination detection**　识别模型编造的不可靠内容。 Spotting fabricated unreliable content.

![幻觉检测 · Hallucination detection — 识别模型编造的不可靠内容。 Spotting fabricated unreliable content.](figures/08-14.png)

**课程方法 · Course lens**　[哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning — 大语言模型与提示课 · LLM and prompting course](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals)

课程把模型工作原理和组织提示的实践框架放在一起。 本题用“幻觉检测”检查出处与主张逐句对照。
The course pairs a model primer with a practical framework for structuring prompts. For this exercise, use Hallucination detection to examine claim-to-source alignment.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 核对引用来源和数据是否真实存在 | 来源标题真实但内容不符 | 出处与主张逐句对照 |
| Verify cited sources and figures actually exist | Real title, unrelated claim | claim-to-source alignment |

**初阶 · Beginner**

> 我在做「识别不确定回答与编造」。用一个虚构小例子教我什么是“幻觉检测”。核对引用来源和数据是否真实存在。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Detecting unsupported answers. Teach me “Hallucination detection” with a small fictional example. Verify cited sources and figures actually exist. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「识别不确定回答与编造」的幻觉检测。A 版先这样做。核对引用来源和数据是否真实存在。B 版只改这个条件——来源标题真实但内容不符。把变化与不变量分列。提交出处与主张逐句对照。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Hallucination detection in Detecting unsupported answers. Version A — Verify cited sources and figures actually exist. Change only this condition in B — Real title, unrelated claim. Compare what changes and what holds. Document claim-to-source alignment. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「识别不确定回答与编造」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查幻觉检测。核对引用来源和数据是否真实存在。先记录原判断，再引入情境“来源标题真实但内容不符”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核出处与主张逐句对照。解释取舍时考虑这一点——未核实就采纳会把假数据写进报告。未实测的部分写成待验证假设。

> Review Detecting unsupported answers in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Hallucination detection. Verify cited sources and figures actually exist. Record the initial decision before the change “Real title, unrelated claim”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify claim-to-source alignment. Justify your decision in light of this observation — Adopting unchecked facts puts fake data into reports. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

未核实就采纳会把假数据写进报告。
Adopting unchecked facts puts fake data into reports.

**方法借鉴 · Method transfer**　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)　/　[研究原文 · Source](https://arxiv.org/abs/2602.16033)

另做一道不给 AI 的迁移题。能写好提示与能独立完成任务要分开测。 哪一点也适用于“来源标题真实但内容不符”的情境？
Test independent transfer without AI separately from prompt quality. Which part transfers to the variation “Real title, unrelated claim”?


---

<a id="t08-15"></a>

## 08.15　隐私脱敏与上传前检查 · Redaction before upload

[本章目录 · Tasks](#tasks)　/　[原课中文](08.md#zh-08-15) · [Original EN](08.md#en-08-15)　/　[课程对读 · Courses](#courses)

**脱敏审查 · Redaction review**　上传前移除敏感个人信息。 Removing sensitive personal data before upload.

![脱敏审查 · Redaction review — 上传前移除敏感个人信息。 Removing sensitive personal data before upload.](figures/08-15.png)

**课程方法 · Course lens**　[哈佛大学 CS50 · Harvard CS50 — 网络安全导论 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

从账户、数据、系统和隐私等角度讲解防护。 本题用“脱敏审查”检查可联合识别的剩余字段。
Examine protection across accounts, data, systems and privacy. For this exercise, use Redaction review to examine remaining identifying combination.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 扫描文本替换姓名电话和账号为占位符 | 删去姓名仍可识别 | 可联合识别的剩余字段 |
| Scan the text and replace names phones and IDs with placeholders | Identifiable after name removal | remaining identifying combination |

**初阶 · Beginner**

> 我在做「隐私脱敏与上传前检查」。用一个虚构小例子教我什么是“脱敏审查”。扫描文本替换姓名电话和账号为占位符。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Redaction before upload. Teach me “Redaction review” with a small fictional example. Scan the text and replace names phones and IDs with placeholders. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「隐私脱敏与上传前检查」的脱敏审查。A 版先这样做。扫描文本替换姓名电话和账号为占位符。B 版只改这个条件——删去姓名仍可识别。把变化与不变量分列。提交可联合识别的剩余字段。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Redaction review in Redaction before upload. Version A — Scan the text and replace names phones and IDs with placeholders. Change only this condition in B — Identifiable after name removal. Compare what changes and what holds. Document remaining identifying combination. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以AI 应用培训师的视角评审「隐私脱敏与上传前检查」。材料为[原始要求、一份样例、不能改变的事实]。本题要检查脱敏审查。扫描文本替换姓名电话和账号为占位符。先记录原判断，再引入情境“删去姓名仍可识别”。保留同一输入只改一个条件，对照说明结果差异，别把预测写成实测。给我可以直接复制的指令和预期输出样式。重点复核可联合识别的剩余字段。解释取舍时考虑这一点——敏感信息进入云端可能被日志留存。未实测的部分写成待验证假设。

> Review Redaction before upload in the role of the ai trainer using fictional or redacted material. Use [Request, one sample and fixed facts]. Focus on Redaction review. Scan the text and replace names phones and IDs with placeholders. Record the initial decision before the change “Identifiable after name removal”. Change one variable on the same input. Distinguish expected differences from observed results. Give a copy-ready instruction and an example of the expected format. Verify remaining identifying combination. Justify your decision in light of this observation — Sensitive data in the cloud may persist in logs. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

敏感信息进入云端可能被日志留存。
Sensitive data in the cloud may persist in logs.

**方法借鉴 · Method transfer**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　/　[研究原文 · Source](https://arxiv.org/abs/2511.22189)

只使用匿名分组记录检查培训覆盖。汇总差异不支持给个人贴标签。 哪一点也适用于“删去姓名仍可识别”的情境？
Use anonymous group records to audit training coverage. Aggregates cannot label individuals. Which part transfers to the variation “Identifiable after name removal”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**09　搜索、调研与事实核查 · Search, research & verification**](studio-09.md)
