<a id="start"></a>

# 87　自动化办公系统 · Office automation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1159　Excel 多来源月报自动汇总 · Excel reporting with Power Query](prompts/cases-47.md#c1159)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1159)

> 让 Excel 按[列名映射]合并月报，缺列单列异常，保留来源文件名。
>
> Merge Excel reports by [column map], retaining file names and flagging missing columns.

**[C1170　收件箱规则与邮件任务管理 · Inbox and task workflows](prompts/cases-47.md#c1170)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1170)

> 从[邮件样本]提取分类规则、截止日和防漏件反例。
>
> Derive filters, deadlines and missed-mail tests from [messages].

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**自动汇总部门月报并生成待审邮件 · Consolidate reports into draft email**

19 个小分区 · units　/　146 张图解卡 · illustrated cards　/　[87.01–87.13](cards-87-1.md) · [87.14–87.19](cards-87-2.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　用两份虚构月报定义月份、部门、单位和金额，保留一条重复记录。<br>
   Define month, team, unit and amount in two mock reports. Include a duplicate.

2. **试作 · Prototype**　读取副本、统一列名、隔离错误、生成汇总表与邮件草稿。发送保持关闭。<br>
   Read copies, normalise headers, quarantine errors and produce a summary and draft. Keep sending disabled.

3. **测试 · Test**　同批输入再运行一次，金额不变。附件缺失时停止并给出缺件名称。<br>
   Repeat the batch without changing totals. Stop on a missing attachment and identify it.

4. **交付 · Deliver**　样例输入输出、流程配置、复算记录、人工审批点和手工替代流程<br>
   input and output fixtures, workflow, reconciliation, approval and manual fallback

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想自动汇总部门月报并生成待审邮件。用两份虚构月报定义月份、部门、单位和金额，保留一条重复记录。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Consolidate reports into draft email. Define month, team, unit and amount in two mock reports. Include a duplicate. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，读取副本、统一列名、隔离错误、生成汇总表与邮件草稿。发送保持关闭。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Read copies, normalise headers, quarantine errors and produce a summary and draft. Keep sending disabled. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是流程负责人，请复核[试作与原始记录]。同批输入再运行一次，金额不变。附件缺失时停止并给出缺件名称。再考虑一个变化——月报 A01 金额 120 重复两次，B01 同为 120。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括样例输入输出、流程配置、复算记录、人工审批点和手工替代流程。

Act as a workflow lead. Review [prototype and raw notes]. Repeat the batch without changing totals. Stop on a missing attachment and identify it. Add a stress case — A01 for 120 appears twice and B01 also holds 120. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review input and output fixtures, workflow, reconciliation, approval and manual fallback.

**专业判断 · Professional reasoning**　按金额去重会误删真实业务。需要业务键和版本才能区分重复与修订。

Deduplication by amount drops real activity. Business keys and versions separate repeats from revisions.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　月报 A01 金额 120 重复两次，B01 同为 120 · A01 for 120 appears twice and B01 also holds 120

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

先确认 A01 是同一版本重复行。保留 A01、B01 共 240，重跑仍为 240。

Confirm identical A01 versions. Retain A01 and B01 for 240, unchanged on replay.

**为什么 · Why**　按金额去重会误删真实业务。需要业务键和版本才能区分重复与修订。 · Deduplication by amount drops real activity. Business keys and versions separate repeats from revisions.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [麻省理工斯隆管理学院 · 管理沟通作业 / MIT Sloan · Managerial communication assignments](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/)
- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

将管理沟通中的收件人与行动要求写入文件管理流程。每个输出都同时保留来源版本、转换记录和待确认的发送对象。

Carry the audience and action from managerial communication into file management. Preserve source version, transformation history and intended recipient per output.

**[P87](PROJECT-RESEARCH.md#p87)** · [OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](https://arxiv.org/abs/2612.13448) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.13448)

OfficeRL 从可验证的编辑任务研究文档、表格和演示操作。分别检查指定改动和受保护区域。通过自动核验不能代替签发人阅读。

OfficeRL uses verifiable edits in documents, spreadsheets and slides. Inspect target edits and protected areas separately. Automated checks cannot replace sign-off.

**对读 · Compare**　[R38 电子表格基准 · Spreadsheet tasks](STUDIO-RESEARCH.md#r38)　·　[R23 时间再分配 · Time reallocation](STUDIO-RESEARCH.md#r23)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[R71 线下协作 · Office contact](STUDIO-RESEARCH.md#r71)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[87.01 流程盘点与分工 · Workflow inventory](#s01) · [87.02 定时与事件触发 · Triggers](#s02) · [87.03 文件与附件 · Input files](#s03) · [87.04 文档提取 · Document intake](#s04) · [87.05 字段字典 · Field dictionary](#s05) · [87.06 清洗与规范化 · Text cleanup](#s06) · [87.07 月份和工作日 · Dates and working days](#s07) · [87.08 查找、比对和合并 · Lookups and joins](#s08) · [87.09 筛选、去重与排序 · Filtering and sorting](#s09) · [87.10 汇总与条件统计 · Aggregation](#s10) · [87.11 格式、公式和引用 · Formula design](#s11) · [87.12 自动执行 · Execution](#s12) · [87.13 模板与批量生成 · Template merge](#s13) · [87.14 邮件草稿 · Email drafts](#s14) · [87.15 异常分流 · Exceptions](#s15) · [87.16 人工复核 · Review](#s16) · [87.17 空跑与重复执行 · Dry run and replay](#s17) · [87.18 对账和日志 · Reconciliation](#s18) · [87.19 交接与停用 · Handover and fallback](#s19)

<a id="s01"></a>

### 87.01　流程盘点与分工 · Workflow inventory

**作业 · Evidence**　责任人泳道图 · workflow lanes

用“工作规程”完成责任人泳道图，再用“业务流程模型与标记法”指出一处需要复查的决定。

Use work procedure to produce this evidence — workflow lanes. Use BPMN to flag one decision for review.

[工作规程 · Work procedure](cards-87-1.md#23-12)　·　[RACI矩阵 · RACI matrix](cards-87-1.md#21-06)　·　[业务流程模型与标记法 · BPMN](cards-87-1.md#t70-02)

<a id="s02"></a>

### 87.02　定时与事件触发 · Triggers

**作业 · Evidence**　触发规则表 · trigger list

用“触发条件”完成触发规则表，再用“事件触发”指出一处需要复查的决定。

Use trigger condition to produce this evidence — trigger list. Use event trigger to flag one decision for review.

[触发条件 · Trigger condition](cards-87-1.md#03-09)　·　[连接器 · Connector](cards-87-1.md#11-01)　·　[触发器 · Trigger](cards-87-1.md#11-02)　·　[定时触发 · Scheduled trigger](cards-87-1.md#x11-2a)　·　[事件触发 · Event trigger](cards-87-1.md#x11-2b)

<a id="s03"></a>

### 87.03　文件与附件 · Input files

**作业 · Evidence**　缺附件消息 · missing file notice

用“文件选择器”完成缺附件消息，再用“权限错误”指出一处需要复查的决定。

Use file picker to produce this evidence — missing file notice. Use permissionError to flag one decision for review.

[文件选择器 · File picker](cards-87-1.md#t64-01)　·　[文件名冲突 · Name collision](cards-87-1.md#t64-02)　·　[路径解析 · Path resolution](cards-87-1.md#o17-13)　·　[文件扩展名 · File extension](cards-87-1.md#o17-14)　·　[文件编码 · File encoding](cards-87-1.md#o17-30)　·　[文件未找到 · FileNotFoundError](cards-87-1.md#o17-44)　·　[权限错误 · PermissionError](cards-87-1.md#o17-47)

<a id="s04"></a>

### 87.04　文档提取 · Document intake

**作业 · Evidence**　原文定位样本 · source sample

用“版面分析”完成原文定位样本，再用“敏感字段遮蔽”指出一处需要复查的决定。

Use layout analysis to produce this evidence — source sample. Use sensitive field masking to flag one decision for review.

[版面分析 · Layout analysis](cards-87-1.md#10-01)　·　[文本锚点 · Text anchor](cards-87-1.md#10-02)　·　[差异清单 · Delta list](cards-87-1.md#10-03)　·　[字段映射 · Field mapping](cards-87-1.md#10-04)　·　[图注核对 · Caption check](cards-87-1.md#10-05)　·　[样式保留 · Style preservation](cards-87-1.md#10-07)　·　[敏感字段遮蔽 · Sensitive field masking](cards-87-1.md#10-08)

<a id="s05"></a>

### 87.05　字段字典 · Field dictionary

**作业 · Evidence**　列名映射表 · column map

用“受控词表”完成列名映射表，再用“数据字典”指出一处需要复查的决定。

Use controlled vocabulary to produce this evidence — column map. Use data dictionary to flag one decision for review.

[受控词表 · Controlled vocabulary](cards-87-1.md#10-12)　·　[统计粒度 · Granularity](cards-87-1.md#o18-21)　·　[唯一键 · Unique key](cards-87-1.md#o18-22)　·　[复合键 · Composite key](cards-87-1.md#o18-118)　·　[数据字典 · Data dictionary](cards-87-1.md#o18-119)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 87.06　清洗与规范化 · Text cleanup

**作业 · Evidence**　脏数据改动表 · cleanup diff

用“去除多余空格”完成脏数据改动表，再用“脏数据标记”指出一处需要复查的决定。

Use TRIM to produce this evidence — cleanup diff. Use dirty flag to flag one decision for review.

[去除多余空格 · TRIM](cards-87-1.md#o18-75)　·　[清除控制字符 · CLEAN](cards-87-1.md#o18-76)　·　[文本长度 · LEN](cards-87-1.md#o18-77)　·　[左侧截取 · LEFT](cards-87-1.md#o18-78)　·　[右侧截取 · RIGHT](cards-87-1.md#o18-79)　·　[中段截取 · MID](cards-87-1.md#o18-80)　·　[区分大小写定位 · FIND](cards-87-1.md#o18-81)　·　[忽略大小写定位 · SEARCH](cards-87-1.md#o18-82)　·　[按内容替换 · SUBSTITUTE](cards-87-1.md#o18-83)　·　[分列 · TEXTSPLIT](cards-87-1.md#o18-84)　·　[文本合并 · TEXTJOIN](cards-87-1.md#o18-85)　·　[统一大写 · UPPER](cards-87-1.md#o18-86)　·　[精确文本比较 · EXACT](cards-87-1.md#o18-87)　·　[文本转数值 · VALUE](cards-87-1.md#o18-88)　·　[脏数据标记 · Dirty flag](cards-87-1.md#06-15)

<a id="s07"></a>

### 87.07　月份和工作日 · Dates and working days

**作业 · Evidence**　跨月边界用例 · date boundary

用“构造日期”完成跨月边界用例，再用“工作日平移”指出一处需要复查的决定。

Use DATE to produce this evidence — date boundary. Use WORKDAY to flag one decision for review.

[构造日期 · DATE](cards-87-1.md#o18-100)　·　[提取年份 · YEAR](cards-87-1.md#o18-101)　·　[提取月份 · MONTH](cards-87-1.md#o18-102)　·　[提取日号 · DAY](cards-87-1.md#o18-103)　·　[星期序号 · WEEKDAY](cards-87-1.md#o18-104)　·　[月末日期 · EOMONTH](cards-87-1.md#o18-105)　·　[整月偏移 · EDATE](cards-87-1.md#o18-106)　·　[工作日计数 · NETWORKDAYS](cards-87-1.md#o18-107)　·　[工作日平移 · WORKDAY](cards-87-1.md#o18-108)

<a id="s08"></a>

### 87.08　查找、比对和合并 · Lookups and joins

**作业 · Evidence**　重名部门合并记录 · join trace

用“横向或纵向查找”完成重名部门合并记录，再用“多对多”指出一处需要复查的决定。

Use XLOOKUP to produce this evidence — join trace. Use many-to-many to flag one decision for review.

[横向或纵向查找 · XLOOKUP](cards-87-1.md#o18-59)　·　[纵向查找 · VLOOKUP](cards-87-1.md#o18-60)　·　[索引取值 · INDEX](cards-87-1.md#o18-61)　·　[位置匹配 · MATCH](cards-87-1.md#o18-62)　·　[扩展位置匹配 · XMATCH](cards-87-1.md#o18-63)　·　[纵向堆叠 · VSTACK](cards-87-1.md#o18-71)　·　[横向堆叠 · HSTACK](cards-87-1.md#o18-72)　·　[计行 · ROWS](cards-87-1.md#o18-73)　·　[查无匹配处理 · IFNA](cards-87-1.md#o18-74)　·　[内连接 · Inner join](cards-87-1.md#o18-112)　·　[左连接 · Left join](cards-87-1.md#o18-113)　·　[全外连接 · Full outer join](cards-87-1.md#o18-114)　·　[反连接 · Anti join](cards-87-1.md#o18-115)　·　[一对多 · One-to-many](cards-87-1.md#o18-116)　·　[多对多 · Many-to-many](cards-87-1.md#o18-117)

<a id="s09"></a>

### 87.09　筛选、去重与排序 · Filtering and sorting

**作业 · Evidence**　重复键清单 · duplicate keys

用“筛选函数”完成重复键清单，再用“内容哈希”指出一处需要复查的决定。

Use FILTER to produce this evidence — duplicate keys. Use content hash to flag one decision for review.

[筛选函数 · FILTER](cards-87-1.md#o18-64)　·　[去重函数 · UNIQUE](cards-87-1.md#o18-65)　·　[排序函数 · SORT](cards-87-1.md#o18-66)　·　[按数组排序 · SORTBY](cards-87-1.md#o18-67)　·　[选列 · CHOOSECOLS](cards-87-1.md#o18-68)　·　[取行 · TAKE](cards-87-1.md#o18-69)　·　[舍弃行列 · DROP](cards-87-1.md#o18-70)　·　[内容哈希 · Content hash](cards-87-1.md#10-09)

<a id="s10"></a>

### 87.10　汇总与条件统计 · Aggregation

**作业 · Evidence**　分部门汇总表 · team totals

用“透视表”完成分部门汇总表，再用“分类汇总”指出一处需要复查的决定。

Use pivot table to produce this evidence — team totals. Use SUBTOTAL to flag one decision for review.

[透视表 · Pivot table](cards-87-1.md#o18-31)　·　[求和 · SUM](cards-87-1.md#o18-33)　·　[均值 · AVERAGE](cards-87-1.md#o18-34)　·　[计数 · COUNT](cards-87-1.md#o18-35)　·　[非空计数 · COUNTA](cards-87-1.md#o18-36)　·　[空白计数 · COUNTBLANK](cards-87-1.md#o18-37)　·　[最大值 · MAX](cards-87-1.md#o18-38)　·　[最小值 · MIN](cards-87-1.md#o18-39)　·　[乘积求和 · SUMPRODUCT](cards-87-1.md#o18-49)　·　[条件计数 · COUNTIF](cards-87-1.md#o18-50)　·　[多条件计数 · COUNTIFS](cards-87-1.md#o18-51)　·　[条件求和 · SUMIF](cards-87-1.md#o18-52)　·　[多条件求和 · SUMIFS](cards-87-1.md#o18-53)　·　[条件平均 · AVERAGEIF](cards-87-1.md#o18-54)　·　[多条件平均 · AVERAGEIFS](cards-87-1.md#o18-55)　·　[条件最大值 · MAXIFS](cards-87-1.md#o18-56)　·　[条件最小值 · MINIFS](cards-87-1.md#o18-57)　·　[分类汇总 · SUBTOTAL](cards-87-1.md#o18-58)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 87.11　格式、公式和引用 · Formula design

**作业 · Evidence**　复算工作表 · check sheet

用“数字格式化”完成复算工作表，再用“混合引用”指出一处需要复查的决定。

Use TEXT to produce this evidence — check sheet. Use mixed reference to flag one decision for review.

[数字格式化 · TEXT](cards-87-1.md#o18-89)　·　[四舍五入 · ROUND](cards-87-1.md#o18-90)　·　[向外舍入 · ROUNDUP](cards-87-1.md#o18-91)　·　[向内舍入 · ROUNDDOWN](cards-87-1.md#o18-92)　·　[条件判断 · IF](cards-87-1.md#o18-93)　·　[多分支判断 · IFS](cards-87-1.md#o18-94)　·　[逻辑与 · AND](cards-87-1.md#o18-95)　·　[逻辑或 · OR](cards-87-1.md#o18-96)　·　[错误处理 · IFERROR](cards-87-1.md#o18-97)　·　[局部命名 · LET](cards-87-1.md#o18-98)　·　[自定义函数 · LAMBDA](cards-87-1.md#o18-99)　·　[相对引用 · Relative reference](cards-87-1.md#o18-109)　·　[绝对引用 · Absolute reference](cards-87-1.md#o18-110)　·　[混合引用 · Mixed reference](cards-87-1.md#o18-111)

<a id="s12"></a>

### 87.12　自动执行 · Execution

**作业 · Evidence**　单批运行轨迹 · batch trace

用“宏录制回放”完成单批运行轨迹，再用“检查点”指出一处需要复查的决定。

Use macro replay to produce this evidence — batch trace. Use checkpoint to flag one decision for review.

[宏录制回放 · Macro replay](cards-87-1.md#06-16)　·　[队列 · Queue](cards-87-1.md#11-03)　·　[批处理 · Batch processing](cards-87-1.md#x11-3a)　·　[实时处理 · Real-time processing](cards-87-1.md#x11-3b)　·　[检查点 · Checkpoint](cards-87-1.md#11-08)

<a id="s13"></a>

### 87.13　模板与批量生成 · Template merge

**作业 · Evidence**　两封合并样信 · merged drafts

用“文档合并”完成两封合并样信，再用“版本标记”指出一处需要复查的决定。

Use mail merge to produce this evidence — merged drafts. Use version tag to flag one decision for review.

[文档合并 · Mail merge](cards-87-1.md#t87-02)　·　[字段映射 · Field mapping](cards-87-1.md#10-04)　·　[样式保留 · Style preservation](cards-87-1.md#10-07)　·　[版本标记 · Version tag](cards-87-1.md#03-15)

<a id="s14"></a>

### 87.14　邮件草稿 · Email drafts

**作业 · Evidence**　收件人与附件配对表 · recipient checks

用“抄送”完成收件人与附件配对表，再用“脱敏审查”指出一处需要复查的决定。

Use CC to produce this evidence — recipient checks. Use redaction review to flag one decision for review.

[抄送 · CC](cards-87-2.md#03-01)　·　[纪要 · Minutes](cards-87-2.md#03-03)　·　[行动项 · Action item](cards-87-2.md#03-04)　·　[接口人 · Liaison](cards-87-2.md#03-11)　·　[结构化输出 · Structured output](cards-87-2.md#08-09)　·　[脱敏审查 · Redaction review](cards-87-2.md#08-15)

<a id="s15"></a>

### 87.15　异常分流 · Exceptions

**作业 · Evidence**　待核记录表 · exceptions

用“异常分流”完成待核记录表，再用“超时”指出一处需要复查的决定。

Use exception routing to produce this evidence — exceptions. Use timeout to flag one decision for review.

[异常分流 · Exception routing](cards-87-2.md#t87-04)　·　[参数校验 · Parameter validation](cards-87-2.md#11-05)　·　[断点续跑 · Resume from checkpoint](cards-87-2.md#x11-8a)　·　[从头重跑 · Rerun from scratch](cards-87-2.md#x11-8b)　·　[错误消息 · Error message](cards-87-2.md#o17-21)　·　[异常处理 · Exception handling](cards-87-2.md#o17-25)　·　[超时 · Timeout](cards-87-2.md#o17-74)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 87.16　人工复核 · Review

**作业 · Evidence**　审批留痕 · approval trail

用“人工复核队列”完成审批留痕，再用“二次确认”指出一处需要复查的决定。

Use human review queue to produce this evidence — approval trail. Use secondary verification to flag one decision for review.

[人工复核队列 · Human review queue](cards-87-2.md#t87-01)　·　[人工确认 · Human approval](cards-87-2.md#11-09)　·　[交接协议 · Handoff protocol](cards-87-2.md#11-10)　·　[最小权限 · Least privilege](cards-87-2.md#40-10)　·　[二次确认 · Secondary verification](cards-87-2.md#40-13)

<a id="s17"></a>

### 87.17　空跑与重复执行 · Dry run and replay

**作业 · Evidence**　二次运行差额 · replay difference

用“空跑”完成二次运行差额，再用“幂等性”指出一处需要复查的决定。

Use dry run to produce this evidence — replay difference. Use idempotency to flag one decision for review.

[空跑 · Dry run](cards-87-2.md#t87-03)　·　[幂等性 · Idempotency](cards-87-2.md#11-11)　·　[回归测试 · Regression test](cards-87-2.md#11-12)　·　[沙箱 · Sandbox](cards-87-2.md#11-14)　·　[幂等性 · Idempotency](cards-87-2.md#06-04)

<a id="s18"></a>

### 87.18　对账和日志 · Reconciliation

**作业 · Evidence**　来源与合计勾稽表 · reconciliation

用“勾稽关系”完成来源与合计勾稽表，再用“结构化日志”指出一处需要复查的决定。

Use cross-check relationship to produce this evidence — reconciliation. Use structured logging to flag one decision for review.

[勾稽关系 · Cross-check relationship](cards-87-2.md#53-05)　·　[审计底稿 · Audit working paper](cards-87-2.md#53-12)　·　[日志 · Log](cards-87-2.md#x40-3a)　·　[断言 · Assertion](cards-87-2.md#o17-31)　·　[结构化日志 · Structured logging](cards-87-2.md#o17-62)

<a id="s19"></a>

### 87.19　交接与停用 · Handover and fallback

**作业 · Evidence**　手工接管说明 · manual procedure

用“用户验收测试”完成手工接管说明，再用“恢复演练”指出一处需要复查的决定。

Use UAT to produce this evidence — manual procedure. Use recovery drill to flag one decision for review.

[用户验收测试 · UAT](cards-87-2.md#t70-04)　·　[并行运行 · Parallel run](cards-87-2.md#t70-05)　·　[切换窗口 · Cutover window](cards-87-2.md#t70-06)　·　[交接清单 · Handover checklist](cards-87-2.md#20-14)　·　[恢复演练 · Recovery drill](cards-87-2.md#40-08)

## 交付前 · Before handover

请另一人只看交付包，重做“月报 A01 金额 120 重复两次，B01 同为 120”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “A01 for 120 appears twice and B01 also holds 120”. Record observations, unresolved risks, owners and next review date.

[86　家庭服务器与私人云 · Home servers and private cloud](project-86.md) · [88　数据分析平台 · Data analytics platform](project-88.md)　·　[总目录 · Projects](PROJECTS.md)
