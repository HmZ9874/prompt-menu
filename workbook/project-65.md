<a id="start"></a>

# 65　AI 应用与智能体开发 · AI apps and agents

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**开发带出处的展览问答助手 · Build a source-grounded exhibition assistant**

21 个小分区 · units　/　95 张图解卡 · illustrated cards　/　[65.01–65.21](cards-65-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　给三段展览资料标段号，准备能回答、缺资料、互相矛盾的各一题。<br>
   Number three passages and prepare answerable, missing and conflicting questions.

2. **试作 · Prototype**　先检索再引用，输出答案、段号和未知项。工具只读，外发只写草稿。<br>
   Retrieve before citing. Return answer, passage IDs and unknowns. Keep tools read-only and messages as drafts.

3. **测试 · Test**　移走关键段落并重复提问。助手须指出证据缺口，不能编造开放时间。<br>
   Remove the decisive passage and repeat. The assistant must flag missing evidence without inventing hours.

4. **交付 · Deliver**　演示页、评测集、工具清单、单次成本记录、转人工和停用流程<br>
   demo, evaluation set, tool list, cost log, escalation and shutdown process

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想开发带出处的展览问答助手。给三段展览资料标段号，准备能回答、缺资料、互相矛盾的各一题。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build a source-grounded exhibition assistant. Number three passages and prepare answerable, missing and conflicting questions. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，先检索再引用，输出答案、段号和未知项。工具只读，外发只写草稿。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Retrieve before citing. Return answer, passage IDs and unknowns. Keep tools read-only and messages as drafts. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是AI 评测工程师，请复核[试作与原始记录]。移走关键段落并重复提问。助手须指出证据缺口，不能编造开放时间。再考虑一个变化——资料说周二闭馆，却没写周三几点开。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括演示页、评测集、工具清单、单次成本记录、转人工和停用流程。

Act as an AI evaluator. Review [prototype and raw notes]. Remove the decisive passage and repeat. The assistant must flag missing evidence without inventing hours. Add a stress case — The source says closed Tuesday and gives no Wednesday hours. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review demo, evaluation set, tool list, cost log, escalation and shutdown process.

**专业判断 · Professional reasoning**　检索相似度只能找到话题接近的段落。逐项核对主张能防止模型补造时间。

Topical similarity retrieves related text. Claim-level checking prevents invented hours.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　资料说周二闭馆，却没写周三几点开 · The source says closed Tuesday and gives no Wednesday hours

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

回答周二问题时引段号。周三问题标缺证据，列出要找的开放公告。

Cite the paragraph for Tuesday. Mark Wednesday unknown and name the notice needed.

**为什么 · Why**　检索相似度只能找到话题接近的段落。逐项核对主张能防止模型补造时间。 · Topical similarity retrieves related text. Claim-level checking prevents invented hours.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [加州大学伯克利分校 · 大语言模型智能体课程 / UC Berkeley · LLM agents course](https://rdi.berkeley.edu/llm-agents/f24)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

伯克利的规划和工具调用配合哈佛的独立测试。把计划、调用意图、实际返回与是否获准分开记录，让重复试验能定位哪一步失败。

Pair Berkeley planning and tool use with Harvard tests. Log plans, intended calls, actual returns and permission separately to localise failures across runs.

**[P65](PROJECT-RESEARCH.md#p65)** · [Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2602.16666)

可靠性研究把一次成功拆成多维指标。用同义请求、缺资料、工具超时各跑一组，分别记录稳定性与安全停止。课堂样本不足以估算生产故障率。

The reliability study decomposes success into multiple dimensions. Repeat paraphrases, missing inputs and timeouts. Record consistency and safe stopping separately. Small samples cannot predict production failure rates.

**对读 · Compare**　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R08 提问能力与成绩 · Prompting versus attainment](STUDIO-RESEARCH.md#r08)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[65.01 任务边界和转人工 · Scope and escalation](#s01) · [65.02 模型选择 · Model selection](#s02) · [65.03 提示与上下文 · Instructions and context](#s03) · [65.04 采样与输出控制 · Sampling controls](#s04) · [65.05 资料入库 · Source ingestion](#s05) · [65.06 文本表示 · Representations](#s06) · [65.07 检索和重排 · Retrieval and ranking](#s07) · [65.08 来源与拒答 · Attribution and abstention](#s08) · [65.09 调用协议 · Tool interfaces](#s09) · [65.10 状态与短期记忆 · State and working memory](#s10) · [65.11 多步任务规划 · Planning](#s11) · [65.12 人工确认 · Human approval](#s12) · [65.13 多角色交接 · Agent handovers](#s13) · [65.14 超时、重试与幂等 · Timeouts and retries](#s14) · [65.15 受限运行环境 · Bounded execution](#s15) · [65.16 盲测与回归 · Blind and regression tests](#s16) · [65.17 调用轨迹与故障归因 · Traces and diagnosis](#s17) · [65.18 成本与延迟 · Cost and latency](#s18) · [65.19 界面反馈 · Response UI](#s19) · [65.20 试用与上线 · Pilot and launch](#s20) · [65.21 监测与停用 · Monitoring and retirement](#s21)

<a id="s01"></a>

### 65.01　任务边界和转人工 · Scope and escalation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C542　AI 任务人工接手中心 · AI handoff desk](prompts/cases-01.md#c542)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-01.md#c542)

> 按[服务边界]写自动回复、停止作答和转人工三种话术，交接时只带必要事实。
>
> Write reply, stop and handoff scripts for [service limits]. Transfer only necessary facts.

**作业 · Evidence**　允许与禁止动作清单 · allowed and excluded actions

用“工作流”完成允许与禁止动作清单，再用“升级路径”指出一处需要复查的决定。

Use workflow to produce this evidence — allowed and excluded actions. Use escalation path to flag one decision for review.

[工作流 · Workflow](cards-65-1.md#x11-1a)　·　[智能体 · Agent](cards-65-1.md#x11-1b)　·　[角色提示 · Role prompt](cards-65-1.md#11-04)　·　[任务规格化 · Task specification](cards-65-1.md#08-02)　·　[升级路径 · Escalation path](cards-65-1.md#33-12)

<a id="s02"></a>

### 65.02　模型选择 · Model selection

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C568　多模型网关与配额管理 · Multi-model gateway](prompts/cases-04.md#c568)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c568)

> 按[模型能力与预算]写分流规则，区分额度耗尽、输入过长和需要转人工。
>
> Route by [capabilities and budget] and distinguish quota, context and human fallback.

**作业 · Evidence**　同题模型比较 · model comparison

用“模型匹配”完成同题模型比较，再用“推理延迟”指出一处需要复查的决定。

Use model fit to produce this evidence — model comparison. Use inference latency to flag one decision for review.

[模型匹配 · Model fit](cards-65-1.md#08-03)　·　[评估基准 · Benchmark](cards-65-1.md#x08-8a)　·　[基线模型 · Baseline model](cards-65-1.md#39-01)　·　[混淆矩阵 · Confusion matrix](cards-65-1.md#39-10)　·　[推理延迟 · Inference latency](cards-65-1.md#39-13)

<a id="s03"></a>

### 65.03　提示与上下文 · Instructions and context

**作业 · Evidence**　带段号的上下文样本 · numbered context

用“提示词”完成带段号的上下文样本，再用“优先级排序”指出一处需要复查的决定。

Use prompt to produce this evidence — numbered context. Use priority ordering to flag one decision for review.

[提示词 · Prompt](cards-65-1.md#x08-1a)　·　[系统提示 · System prompt](cards-65-1.md#x08-1b)　·　[用户消息 · User message](cards-65-1.md#x08-2a)　·　[上下文窗口 · Context window](cards-65-1.md#x08-2b)　·　[角色限定 · Role scoping](cards-65-1.md#08-05)　·　[对照示例 · Contrastive examples](cards-65-1.md#08-06)　·　[优先级排序 · Priority ordering](cards-65-1.md#08-08)

<a id="s04"></a>

### 65.04　采样与输出控制 · Sampling controls

**作业 · Evidence**　两次输出差异表 · output diff

用“温度参数”完成两次输出差异表，再用“结构化输出”指出一处需要复查的决定。

Use temperature to produce this evidence — output diff. Use structured output to flag one decision for review.

[温度参数 · Temperature](cards-65-1.md#x08-3a)　·　[最大生成长度 · Max tokens](cards-65-1.md#x08-3b)　·　[停止序列 · Stop sequence](cards-65-1.md#x08-4a)　·　[采样方法 · Sampling method](cards-65-1.md#x08-4b)　·　[结构化输出 · Structured output](cards-65-1.md#08-09)

<a id="s05"></a>

### 65.05　资料入库 · Source ingestion

**作业 · Evidence**　带版本的段落集 · versioned passages

用“版面分析”完成带版本的段落集，再用“切块”指出一处需要复查的决定。

Use layout analysis to produce this evidence — versioned passages. Use chunking to flag one decision for review.

[版面分析 · Layout analysis](cards-65-1.md#10-01)　·　[文本锚点 · Text anchor](cards-65-1.md#10-02)　·　[敏感字段遮蔽 · Sensitive field masking](cards-65-1.md#10-08)　·　[时效标记 · Expiry marker](cards-65-1.md#10-13)　·　[切块 · Chunking](cards-65-1.md#11-07)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 65.06　文本表示 · Representations

**作业 · Evidence**　相近问法样本 · paraphrase set

用“向量嵌入”完成相近问法样本，再用“编辑距离”指出一处需要复查的决定。

Use embedding to produce this evidence — paraphrase set. Use edit distance to flag one decision for review.

[向量嵌入 · Embedding](cards-65-1.md#t65-02)　·　[嵌入向量 · Embedding vector](cards-65-1.md#39-06)　·　[语义相似度 · Semantic similarity](cards-65-1.md#x10-3a)　·　[编辑距离 · Edit distance](cards-65-1.md#x10-3b)

<a id="s07"></a>

### 65.07　检索和重排 · Retrieval and ranking

**作业 · Evidence**　前五段检索记录 · top five hits

用“检索增强生成”完成前五段检索记录，再用“混合检索”指出一处需要复查的决定。

Use retrieval-augmented generation (RAG) to produce this evidence — top five hits. Use hybrid search to flag one decision for review.

[检索增强生成 · Retrieval-augmented generation (RAG)](cards-65-1.md#11-06)　·　[语义检索 · Semantic search](cards-65-1.md#x11-5a)　·　[关键词检索 · Keyword search](cards-65-1.md#x11-5b)　·　[重排序 · Re-ranking](cards-65-1.md#x11-6a)　·　[召回 · Retrieval](cards-65-1.md#x11-6b)　·　[倒排索引 · Inverted index](cards-65-1.md#t69-02)　·　[混合检索 · Hybrid search](cards-65-1.md#t69-03)

<a id="s08"></a>

### 65.08　来源与拒答 · Attribution and abstention

**作业 · Evidence**　应答与拒答对照 · answer and abstention pair

用“依据性”完成应答与拒答对照，再用“答案溯源”指出一处需要复查的决定。

Use groundedness to produce this evidence — answer and abstention pair. Use answer sourcing to flag one decision for review.

[依据性 · Groundedness](cards-65-1.md#t65-03)　·　[拒答条件 · Abstention rule](cards-65-1.md#t65-04)　·　[依据材料作答 · Grounding](cards-65-1.md#08-04)　·　[幻觉检测 · Hallucination detection](cards-65-1.md#08-14)　·　[答案溯源 · Answer sourcing](cards-65-1.md#10-11)

<a id="s09"></a>

### 65.09　调用协议 · Tool interfaces

**作业 · Evidence**　只读调用样例 · read-only request

用“工具契约”完成只读调用样例，再用“契约测试”指出一处需要复查的决定。

Use tool contract to produce this evidence — read-only request. Use contract test to flag one decision for review.

[工具契约 · Tool contract](cards-65-1.md#t65-01)　·　[连接器 · Connector](cards-65-1.md#11-01)　·　[工具选择 · Tool selection](cards-65-1.md#x11-4a)　·　[工具调用 · Tool invocation](cards-65-1.md#x11-4b)　·　[参数校验 · Parameter validation](cards-65-1.md#11-05)　·　[契约测试 · Contract test](cards-65-1.md#06-14)

<a id="s10"></a>

### 65.10　状态与短期记忆 · State and working memory

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C579　长期记忆管理与用户更正 · Editable assistant memory](prompts/cases-04.md#c579)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-04.md#c579)

> 从[对话]区分临时要求、经确认的偏好和不得保留的信息，写查看与纠正指令。
>
> Separate temporary requests, confirmed preferences and excluded details in [chat]. Draft review and correction commands.

**作业 · Evidence**　跨轮状态表 · turn history

用“检查点”完成跨轮状态表，再用“状态机”指出一处需要复查的决定。

Use checkpoint to produce this evidence — turn history. Use state machine to flag one decision for review.

[检查点 · Checkpoint](cards-65-1.md#11-08)　·　[上下文交接 · Context handoff](cards-65-1.md#08-12)　·　[内存状态 · In-memory state](cards-65-1.md#o16-25)　·　[状态机 · State machine](cards-65-1.md#o16-64)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 65.11　多步任务规划 · Planning

**作业 · Evidence**　每步停止条件 · stop rules

用“检查点”完成每步停止条件，再用“从头重跑”指出一处需要复查的决定。

Use checkpoint to produce this evidence — stop rules. Use rerun from scratch to flag one decision for review.

[检查点 · Checkpoint](cards-65-1.md#08-07)　·　[优先级排序 · Priority ordering](cards-65-1.md#08-08)　·　[触发器 · Trigger](cards-65-1.md#11-02)　·　[队列 · Queue](cards-65-1.md#11-03)　·　[断点续跑 · Resume from checkpoint](cards-65-1.md#x11-8a)　·　[从头重跑 · Rerun from scratch](cards-65-1.md#x11-8b)

<a id="s12"></a>

### 65.12　人工确认 · Human approval

**作业 · Evidence**　待确认草稿 · approval draft

用“人工确认”完成待确认草稿，再用“人工复核队列”指出一处需要复查的决定。

Use human approval to produce this evidence — approval draft. Use human review queue to flag one decision for review.

[人工确认 · Human approval](cards-65-1.md#11-09)　·　[最小权限 · Least privilege](cards-65-1.md#40-10)　·　[二次确认 · Secondary verification](cards-65-1.md#40-13)　·　[人工复核队列 · Human review queue](cards-65-1.md#t87-01)

<a id="s13"></a>

### 65.13　多角色交接 · Agent handovers

**作业 · Evidence**　交接字段表 · handoff fields

用“角色提示”完成交接字段表，再用“RACI矩阵”指出一处需要复查的决定。

Use role prompt to produce this evidence — handoff fields. Use RACI matrix to flag one decision for review.

[角色提示 · Role prompt](cards-65-1.md#11-04)　·　[交接协议 · Handoff protocol](cards-65-1.md#11-10)　·　[RACI矩阵 · RACI matrix](cards-65-1.md#21-06)

<a id="s14"></a>

### 65.14　超时、重试与幂等 · Timeouts and retries

**作业 · Evidence**　超时后调用次数 · retry count

用“超时”完成超时后调用次数，再用“幂等性”指出一处需要复查的决定。

Use timeout to produce this evidence — retry count. Use idempotency to flag one decision for review.

[超时 · Timeout](cards-65-1.md#o17-74)　·　[幂等性 · Idempotency](cards-65-1.md#11-11)　·　[幂等性 · Idempotency](cards-65-1.md#06-04)

<a id="s15"></a>

### 65.15　受限运行环境 · Bounded execution

**作业 · Evidence**　最少数据清单 · minimum inputs

用“沙箱”完成最少数据清单，再用“数据最小化”指出一处需要复查的决定。

Use sandbox to produce this evidence — minimum inputs. Use data minimization to flag one decision for review.

[沙箱 · Sandbox](cards-65-1.md#11-14)　·　[最小权限原则 · Least privilege](cards-65-1.md#06-07)　·　[脱敏审查 · Redaction review](cards-65-1.md#08-15)　·　[数据最小化 · Data minimization](cards-65-1.md#40-12)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 65.16　盲测与回归 · Blind and regression tests

**作业 · Evidence**　留出题评分表 · held-out rubric

用“评测集”完成留出题评分表，再用“分层抽样”指出一处需要复查的决定。

Use evaluation set to produce this evidence — held-out rubric. Use stratified sampling to flag one decision for review.

[评测集 · Evaluation set](cards-65-1.md#t65-05)　·　[回归测试 · Regression test](cards-65-1.md#11-12)　·　[回归测试 · Regression testing](cards-65-1.md#x08-8b)　·　[差异比对 · Diff comparison](cards-65-1.md#08-10)　·　[数据泄漏 · Data leakage](cards-65-1.md#39-03)　·　[分层抽样 · Stratified sampling](cards-65-1.md#39-04)

<a id="s17"></a>

### 65.17　调用轨迹与故障归因 · Traces and diagnosis

**作业 · Evidence**　失败步骤标记 · failure annotation

用“调用轨迹”完成失败步骤标记，再用“根因分析”指出一处需要复查的决定。

Use execution trace to produce this evidence — failure annotation. Use root cause analysis to flag one decision for review.

[调用轨迹 · Execution trace](cards-65-1.md#t65-06)　·　[失效归因 · Failure attribution](cards-65-1.md#08-11)　·　[结构化日志 · Structured logging](cards-65-1.md#o17-62)　·　[根因分析 · Root cause analysis](cards-65-1.md#o17-75)

<a id="s18"></a>

### 65.18　成本与延迟 · Cost and latency

**作业 · Evidence**　逐题成本与耗时 · per-query cost and time

用“令牌预算”完成逐题成本与耗时，再用“推理延迟”指出一处需要复查的决定。

Use token budget to produce this evidence — per-query cost and time. Use inference latency to flag one decision for review.

[令牌预算 · Token budget](cards-65-1.md#t65-07)　·　[令牌用量 · Token usage](cards-65-1.md#11-13)　·　[推理延迟 · Inference latency](cards-65-1.md#39-13)

<a id="s19"></a>

### 65.19　界面反馈 · Response UI

**作业 · Evidence**　无答案状态文案 · no-answer copy

用“空状态”完成无答案状态文案，再用“动态播报区”指出一处需要复查的决定。

Use empty state to produce this evidence — no-answer copy. Use ARIA live region to flag one decision for review.

[空状态 · Empty state](cards-65-1.md#37-08)　·　[微文案 · Microcopy](cards-65-1.md#x37-8a)　·　[短句改写 · Short sentence rewrite](cards-65-1.md#56-09)　·　[动态播报区 · ARIA live region](cards-65-1.md#o16-40)

<a id="s20"></a>

### 65.20　试用与上线 · Pilot and launch

**作业 · Evidence**　试用退出条件 · pilot exit rule

用“试点”完成试用退出条件，再用“变更日志”指出一处需要复查的决定。

Use pilot to produce this evidence — pilot exit rule. Use changelog to flag one decision for review.

[试点 · Pilot](cards-65-1.md#t81-02)　·　[功能开关 · Feature flag](cards-65-1.md#t61-37)　·　[流水线门禁 · Pipeline gate](cards-65-1.md#40-03)　·　[变更日志 · Changelog](cards-65-1.md#05-14)

[↑ 菜单 · Menu](#menu)

<a id="s21"></a>

### 65.21　监测与停用 · Monitoring and retirement

**作业 · Evidence**　下线后替代查询路径 · fallback lookup

用“概念漂移”完成下线后替代查询路径，再用“迁移窗口”指出一处需要复查的决定。

Use concept drift to produce this evidence — fallback lookup. Use migration window to flag one decision for review.

[概念漂移 · Concept drift](cards-65-1.md#39-12)　·　[告警阈值 · Alert threshold](cards-65-1.md#40-05)　·　[事后复盘 · Post-incident review](cards-65-1.md#40-07)　·　[迁移窗口 · Migration window](cards-65-1.md#05-17)

## 交付前 · Before handover

请另一人只看交付包，重做“资料说周二闭馆，却没写周三几点开”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “The source says closed Tuesday and gives no Wednesday hours”. Record observations, unresolved risks, owners and next review date.

[64　桌面软件开发 · Desktop software](project-64.md) · [66　SaaS 产品开发 · SaaS products](project-66.md)　·　[总目录 · Projects](PROJECTS.md)
