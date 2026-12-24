# 1,310 张图解卡 · Illustrated cards

[按任务找课 · Menu](README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

[01 越用越准的提示词 · Improving prompts by testing](#g01)　/　[02 日常购物、账单与消费选择 · Shopping, bills and everyday choices](#g02)　/　[03 家里那些容易说不清的事 · Practical household instructions](#g03)　/　[04 日历、旅行、场馆与票务 · Calendars, travel and seating](#g04)　/　[05 办公表格、文书与批量核对 · Office records and spreadsheets](#g05)　/　[06 会议、沟通与多人协作 · Meetings and collaborative decisions](#g06)　/　[07 网页、应用与数字交互 · Web and app interaction](#g07)　/　[08 程序行为与软件质量 · Software behavior and quality](#g08)　/　[09 画面、摄影与视觉制作 · Images and photographic judgment](#g09)　/　[10 视频、动画与声音细节 · Moving images and sound](#g10)　/　[11 文学实验、叙事与阅读玩法 · Narrative, language games and close reading](#g11)　/　[12 语言、文字与跨文化表达 · Language and script systems](#g12)　/　[13 历史、文献和物质文化 · Historical sources and material culture](#g13)　/　[14 手作、图案和制作说明 · Crafts and making instructions](#g14)　/　[15 学习、考试和课堂提问 · Learning and assessment](#g15)　/　[16 调查、统计与证据判断 · Survey design and quantitative evidence](#g16)　/　[17 数学、逻辑与可视化思考 · Mathematical and visual reasoning](#g17)　/　[18 工程读图、仪器和信号 · Engineering diagrams and signals](#g18)　/　[19 自然观察、天气和空间数据 · Earth observation and spatial data](#g19)　/　[20 体育、比赛与益智游戏 · Sports, tournaments and puzzles](#g20)　/　[21 商业机制、采购与履约 · Commerce, procurement and fulfillment](#g21)　/　[22 组织、激励与规则设计 · Organizations and incentives](#g22)　/　[23 公共服务、空间与集体选择 · Public services, space and collective choices](#g23)　/　[24 无障碍、家庭沟通与自主选择 · Accessibility and personal agency](#g24)　/　[25 媒体、传播和受众反馈 · Media and audience feedback](#g25)　/　[26 AI 输出的可靠性与检索质量 · AI answer reliability and retrieval](#g26)　/　[27 印前、出版与实体制品 · Print production and physical editions](#g27)　/　[28 地方文化、传统技艺与艺术表达 · Traditional arts and cultural interpretation](#g28)　/　[29 新型交互、设备与空间计算 · Sensors, devices and spatial interaction](#g29)　/　[30 食物、风味与日常观察 · Food and sensory observation](#g30)

<a id="g01"></a>

## 01　越用越准的提示词 · Improving prompts by testing

### [674　从正反例找出隐含规则 · Infer a hidden rule from examples](674.md)

[正例 · Positive example](674.md#t01)　/　[反例 · Counterexample](674.md#t02)　/　[负例 · Negative example](674.md#t03)　/　[标签 · Label](674.md#t04)　/　[判别特征 · Discriminating feature](674.md#t05)　/　[候选规则 · Candidate rule](674.md#t06)　/　[决策边界 · Decision boundary](674.md#t07)　/　[最小对立对 · Minimal pair](674.md#t08)　/　[混杂因素 · Confounder](674.md#t09)　/　[区分性样例 · Discriminating case](674.md#t10)　/　[留出样本 · Holdout example](674.md#t11)　/　[过度拟合 · Overfitting](674.md#t12)

### [675　给提示词找最短有效版本 · Trim a prompt without losing behavior](675.md)

[基准提示词 · Baseline prompt](675.md#t01)　/　[原子指令 · Atomic instruction](675.md#t02)　/　[硬约束 · Hard constraint](675.md#t03)　/　[冗余 · Redundancy](675.md#t04)　/　[消融测试 · Ablation test](675.md#t05)　/　[交互作用 · Interaction](675.md#t06)　/　[回归样例 · Regression case](675.md#t07)　/　[语义等价 · Semantic equivalence](675.md#t08)　/　[压缩率 · Reduction ratio](675.md#t09)　/　[停止准则 · Stopping criterion](675.md#t10)

### [676　没有标准答案时怎么验收 · Test output invariants without an answer key](676.md)

[测试预言 · Test oracle](676.md#t01)　/　[源用例 · Source case](676.md#t02)　/　[后续用例 · Follow-up case](676.md#t03)　/　[蜕变关系 · Metamorphic relation](676.md#t04)　/　[排列不变性 · Permutation invariance](676.md#t05)　/　[等变性 · Equivariance](676.md#t06)　/　[幂等性 · Idempotence](676.md#t07)　/　[单调性 · Monotonicity](676.md#t08)　/　[容差 · Tolerance](676.md#t09)　/　[最小反例 · Minimal counterexample](676.md#t10)

### [677　输出字数、字符数和字节数同时受限 · Fit multiple hard output limits](677.md)

[硬上限 · Hard limit](677.md#t01)　/　[字数预算 · Word budget](677.md#t02)　/　[计数口径 · Counting convention](677.md#t03)　/　[码点 · Code point](677.md#t04)　/　[UTF-8字节数 · UTF-8 byte length](677.md#t05)　/　[显式换行 · Hard break](677.md#t06)　/　[自动折行 · Soft wrap](677.md#t07)　/　[保留字段 · Protected field](677.md#t08)　/　[余量 · Headroom](677.md#t09)　/　[截断 · Truncation](677.md#t10)

### [678　长上下文里有没有漏读中段 · Check coverage across a long context](678.md)

[上下文窗口 · Context window](678.md#t01)　/　[分段标识 · Segment ID](678.md#t02)　/　[核对点 · Checkpoint](678.md#t03)　/　[位置偏差 · Position bias](678.md#t04)　/　[首因效应 · Primacy effect](678.md#t05)　/　[近因效应 · Recency effect](678.md#t06)　/　[干扰项 · Distractor](678.md#t07)　/　[覆盖率 · Coverage](678.md#t08)　/　[位置对照 · Position swap](678.md#t09)　/　[出处回指 · Source pointer](678.md#t10)

### [679　让 AI 学会什么时候不答 · Set an answer-or-abstain rule](679.md)

[置信分数 · Confidence score](679.md#t01)　/　[校准 · Calibration](679.md#t02)　/　[拒答区间 · Abstention region](679.md#t03)　/　[复核区间 · Review band](679.md#t04)　/　[放行阈值 · Acceptance threshold](679.md#t05)　/　[代价矩阵 · Cost matrix](679.md#t06)　/　[应答覆盖率 · Answer coverage](679.md#t07)　/　[选择性风险 · Selective risk](679.md#t08)　/　[预期损失 · Expected loss](679.md#t09)　/　[人工升级 · Escalation](679.md#t10)

### [加练 · Practice](practice-01.md)

[M001　信息增益 · Information gain](practice-01.md#m001)

[M002　约束冲突 · Constraint conflict](practice-01.md#m002)

[M003　偏好失效 · Preference expiry](practice-01.md#m003)

[M004　回归样例 · Regression case](practice-01.md#m004)

[M005　长度偏差 · Verbosity bias](practice-01.md#m005)

<a id="g02"></a>

## 02　日常购物、账单与消费选择 · Shopping, bills and everyday choices

### [680　套餐结转和到期扣减 · Trace expiring service allowances](680.md)

[发放批次 · Grant batch](680.md#t01)　/　[生效日 · Effective date](680.md#t02)　/　[有效期 · Validity window](680.md#t03)　/　[到期先扣 · Earliest expiry first](680.md#t04)　/　[结转 · Carryover](680.md#t05)　/　[结转上限 · Rollover cap](680.md#t06)　/　[失效量 · Expired balance](680.md#t07)　/　[冲回 · Reversal](680.md#t08)　/　[期末余额 · Closing balance](680.md#t09)

### [681　预授权、实扣和退款怎样对账 · Reconstruct temporary holds and refunds](681.md)

[预授权 · Authorization hold](681.md#t01)　/　[可用额度 · Available balance](681.md#t02)　/　[请款 · Capture](681.md#t03)　/　[部分请款 · Partial capture](681.md#t04)　/　[撤销授权 · Authorization reversal](681.md#t05)　/　[待入账 · Pending transaction](681.md#t06)　/　[记账日 · Posting date](681.md#t07)　/　[部分退款 · Partial refund](681.md#t08)　/　[交易关联号 · Transaction reference](681.md#t09)　/　[净支出 · Net spend](681.md#t10)

### [加练 · Practice](practice-02.md)

[M006　优惠回算 · Discount recalculation](practice-02.md#m006)

[M007　单位净价 · Unit cost](practice-02.md#m007)

[M008　接口兼容 · Interface compatibility](practice-02.md#m008)

[M009　测试基线 · Test baseline](practice-02.md#m009)

[M010　分账归属 · Expense allocation](practice-02.md#m010)

[M011　差异证据 · Discrepancy evidence](practice-02.md#m011)

[M012　盈亏平衡次数 · Break-even uses](practice-02.md#m012)

[M013　受众隔离 · Audience separation](practice-02.md#m013)

<a id="g03"></a>

## 03　家里那些容易说不清的事 · Practical household instructions

### [682　从散乱零件反查说明书步骤 · Reconcile loose parts with assembly drawings](682.md)

[零件号 · Part number](682.md#t01)　/　[物料清单 · Bill of materials](682.md#t02)　/　[爆炸图 · Exploded view](682.md#t03)　/　[镜像件 · Handed part](682.md#t04)　/　[定位特征 · Locating feature](682.md#t05)　/　[基准面 · Datum plane](682.md#t06)　/　[单步用量 · Step consumption](682.md#t07)　/　[余量核对 · Balance check](682.md#t08)　/　[备件 · Spare](682.md#t09)

### [683　没标日期的老照片怎样排序 · Sequence undated photographs](683.md)

[时间锚点 · Date anchor](683.md#t01)　/　[最早可能时间 · Terminus post quem](683.md#t02)　/　[最晚可能时间 · Terminus ante quem](683.md#t03)　/　[相对年代 · Relative dating](683.md#t04)　/　[底片序号 · Frame number](683.md#t05)　/　[印相日期 · Print date](683.md#t06)　/　[数字化时间 · Digitization time](683.md#t07)　/　[旁证 · Corroboration](683.md#t08)　/　[区间交集 · Interval intersection](683.md#t09)

### [加练 · Practice](practice-03.md)

[M014　出成率 · Yield ratio](practice-03.md#m014)

[M015　烘焙百分比 · Baker's percentage](practice-03.md#m015)

[M016　条件交集 · Compatible settings](practice-03.md#m016)

[M017　取出净空 · Retrieval clearance](practice-03.md#m017)

[M018　轮转公平 · Rotation fairness](practice-03.md#m018)

[M019　交接确认 · Handoff confirmation](practice-03.md#m019)

[M020　安静窗口 · Quiet window](practice-03.md#m020)

[M021　余寿命 · Remaining life](practice-03.md#m021)

<a id="g04"></a>

## 04　日历、旅行、场馆与票务 · Calendars, travel and seating

### [684　周期事件只改一次还是全部改 · Edit recurring events without losing exceptions](684.md)

[系列标识 · UID](684.md#t01)　/　[重复规则 · Recurrence rule](684.md#t02)　/　[重复间隔 · Interval](684.md#t03)　/　[起始时刻 · DTSTART](684.md#t04)　/　[截止条件 · UNTIL](684.md#t05)　/　[次数限制 · COUNT](684.md#t06)　/　[例外日期 · EXDATE](684.md#t07)　/　[附加日期 · RDATE](684.md#t08)　/　[实例标识 · RECURRENCE-ID](684.md#t09)　/　[单次覆盖 · Instance override](684.md#t10)　/　[系列拆分 · Series split](684.md#t11)

### [685　跨日界线与在途天数 · Rebuild dates across the date line](685.md)

[本地时刻 · Local time](685.md#t01)　/　[协调世界时 · UTC](685.md#t02)　/　[时差偏移 · UTC offset](685.md#t03)　/　[国际日期变更线 · Date line](685.md#t04)　/　[夏令时 · Daylight saving](685.md#t05)　/　[重复时刻 · Repeated time](685.md#t06)　/　[经过时长 · Elapsed time](685.md#t07)　/　[停留时间 · Layover](685.md#t08)　/　[间夜 · Room night](685.md#t09)

### [686　选座时怎样权衡视线、遮挡和连座 · Compare sightlines and adjacent seats](686.md)

[排号 · Row identifier](686.md#t01)　/　[座位编号 · Seat numbering](686.md#t02)　/　[邻接 · Adjacency](686.md#t03)　/　[视点 · Eye point](686.md#t04)　/　[视线 · Sightline](686.md#t05)　/　[水平视角 · Horizontal angle](686.md#t06)　/　[遮挡区 · Occluded area](686.md#t07)　/　[错排 · Staggered seating](686.md#t08)　/　[视线净高 · Sightline clearance](686.md#t09)

### [687　通票、预约时段与重复入场 · Compare pass validity and timed entry](687.md)

[激活 · Activation](687.md#t01)　/　[自然日 · Calendar day](687.md#t02)　/　[滚动时长 · Rolling validity](687.md#t03)　/　[适用范围 · Coverage](687.md#t04)　/　[排除日 · Blackout date](687.md#t05)　/　[预约时段 · Timed entry](687.md#t06)　/　[入场次数 · Admission limit](687.md#t07)　/　[再入场 · Re-entry](687.md#t08)　/　[末次入场 · Last admission](687.md#t09)

### [加练 · Practice](practice-04.md)

[M022　换乘余量 · Transfer slack](practice-04.md#m022)

[M023　墙钟时间 · Wall time](practice-04.md#m023)

[M024　路线重连 · Route reconnection](practice-04.md#m024)

[M025　站点替换 · Stop substitution](practice-04.md#m025)

<a id="g05"></a>

## 05　办公表格、文书与批量核对 · Office records and spreadsheets

### [688　正文、附表和脚注谁限定了谁 · Propagate footnote exceptions](688.md)

[注号 · Note marker](688.md#t01)　/　[注释锚点 · Note anchor](688.md#t02)　/　[单元格注 · Cell note](688.md#t03)　/　[列表头注 · Column note](688.md#t04)　/　[行级例外 · Row exception](688.md#t05)　/　[全表注 · General note](688.md#t06)　/　[排除条件 · Exclusion](688.md#t07)　/　[交叉引用 · Cross-reference](688.md#t08)

### [689　文件改版后旧页码怎么找 · Map page references across editions](689.md)

[版本标识 · Edition ID](689.md#t01)　/　[逻辑页码 · Printed page](689.md#t02)　/　[物理页序 · Page index](689.md#t03)　/　[文本锚点 · Text anchor](689.md#t04)　/　[上下文窗口 · Context window](689.md#t05)　/　[一对多映射 · Split mapping](689.md#t06)　/　[多对一映射 · Merge mapping](689.md#t07)　/　[孤立批注 · Orphan annotation](689.md#t08)　/　[歧义匹配 · Ambiguous match](689.md#t09)　/　[双向核对 · Round-trip check](689.md#t10)

### [加练 · Practice](practice-05.md)

[M026　层级表头 · Hierarchical header](practice-05.md#m026)

[M027　混合引用 · Mixed reference](practice-05.md#m027)

[M028　连接基数 · Join cardinality](practice-05.md#m028)

[M029　分母范围 · Denominator scope](practice-05.md#m029)

[M030　主从合并 · Parent-child merge](practice-05.md#m030)

[M031　隐藏信息 · Hidden content](practice-05.md#m031)

[M032　依赖环 · Dependency cycle](practice-05.md#m032)

[M033　自然排序 · Natural sort](practice-05.md#m033)

<a id="g06"></a>

## 06　会议、沟通与多人协作 · Meetings and collaborative decisions

### [690　公共讨论里谁还没被听见 · Audit participation in a discussion](690.md)

[话轮 · Turn](690.md#t01)　/　[话轮转换 · Turn transition](690.md#t02)　/　[重叠话语 · Overlap](690.md#t03)　/　[打断 · Interruption](690.md#t04)　/　[附和语 · Backchannel](690.md#t05)　/　[发言占比 · Airtime share](690.md#t06)　/　[话题承接 · Uptake](690.md#t07)　/　[提议归属 · Attribution](690.md#t08)　/　[开放邀请 · Open invitation](690.md#t09)

### [691　多议题交换条件怎么写 · Trade off several negotiation issues](691.md)

[议题 · Issue](691.md#t01)　/　[权重 · Weight](691.md#t02)　/　[保留值 · Reservation value](691.md#t03)　/　[最佳替代方案 · BATNA](691.md#t04)　/　[可协议区间 · ZOPA](691.md#t05)　/　[效用分数 · Utility score](691.md#t06)　/　[多项等值方案 · MESO](691.md#t07)　/　[议题交换 · Logrolling](691.md#t08)　/　[条件让步 · Conditional concession](691.md#t09)

### [692　匿名征询怎样逐轮收敛 · Run anonymous multi-round elicitation](692.md)

[德尔菲法 · Delphi method](692.md#t01)　/　[专家组 · Panel](692.md#t02)　/　[匿名编码 · Anonymous code](692.md#t03)　/　[中位数 · Median](692.md#t04)　/　[四分位距 · Interquartile range](692.md#t05)　/　[受控反馈 · Controlled feedback](692.md#t06)　/　[共识标准 · Consensus criterion](692.md#t07)　/　[轮间流失 · Panel attrition](692.md#t08)　/　[少数意见 · Minority view](692.md#t09)　/　[稳定性 · Stability](692.md#t10)

### [加练 · Practice](practice-06.md)

[M034　承诺强度 · Commitment strength](practice-06.md#m034)

[M035　影响传播 · Impact propagation](practice-06.md#m035)

[M036　责任空窗 · Ownership gap](practice-06.md#m036)

[M037　行动负责人 · Action owner](practice-06.md#m037)

[M038　容量约束 · Capacity constraint](practice-06.md#m038)

[M039　先决条件 · Prerequisite](practice-06.md#m039)

<a id="g07"></a>

## 07　网页、应用与数字交互 · Web and app interaction

### [693　很长的表单改答案后怎么办 · Handle changed answers in branching forms](693.md)

[条件显示 · Conditional visibility](693.md#t01)　/　[依赖字段 · Dependent field](693.md#t02)　/　[分支路径 · Branch path](693.md#t03)　/　[跳题逻辑 · Skip logic](693.md#t04)　/　[陈旧值 · Stale value](693.md#t05)　/　[清空策略 · Reset policy](693.md#t06)　/　[草稿保留 · Draft retention](693.md#t07)　/　[条件必填 · Conditional requirement](693.md#t08)　/　[级联重置 · Cascading reset](693.md#t09)　/　[提交载荷 · Submission payload](693.md#t10)　/　[重新校验 · Revalidation](693.md#t11)　/　[往返测试 · Round-trip test](693.md#t12)

### [694　从分享链接进来，返回会去哪 · Trace deep links and back navigation](694.md)

[深链接 · Deep link](694.md#t01)　/　[入口来源 · Entry point](694.md#t02)　/　[冷启动 · Cold start](694.md#t03)　/　[热启动 · Warm start](694.md#t04)　/　[历史栈 · History stack](694.md#t05)　/　[入栈 · Push](694.md#t06)　/　[替换 · Replace](694.md#t07)　/　[重定向 · Redirect](694.md#t08)　/　[返回目标 · Return destination](694.md#t09)　/　[兜底页 · Fallback page](694.md#t10)　/　[账号上下文 · Account context](694.md#t11)

### [695　跨页全选和批量排除 · Specify selection across paginated results](695.md)

[当前页 · Current page](695.md#t01)　/　[筛选结果集 · Filtered set](695.md#t02)　/　[显式选择 · Explicit selection](695.md#t03)　/　[全选范围 · Selection scope](695.md#t04)　/　[排除集 · Exclusion set](695.md#t05)　/　[半选态 · Indeterminate state](695.md#t06)　/　[快照选择 · Snapshot selection](695.md#t07)　/　[动态选择 · Live selection](695.md#t08)　/　[失效项 · Invalidated item](695.md#t09)　/　[操作预览 · Action preview](695.md#t10)

### [696　多端通知何时合并或过期 · Group and expire cross-device notifications](696.md)

[事件时间 · Event time](696.md#t01)　/　[到达时间 · Arrival time](696.md#t02)　/　[消息标识 · Message ID](696.md#t03)　/　[分组键 · Grouping key](696.md#t04)　/　[替换键 · Collapse key](696.md#t05)　/　[生存时间 · TTL](696.md#t06)　/　[乱序投递 · Out-of-order delivery](696.md#t07)　/　[去重 · Deduplication](696.md#t08)　/　[已读回执 · Read receipt](696.md#t09)　/　[终态 · Terminal state](696.md#t10)

### [697　拖拽排序中目标位置怎么定义 · Define reorder destinations](697.md)

[拖动源 · Drag source](697.md#t01)　/　[放置目标 · Drop target](697.md#t02)　/　[命中区域 · Hit zone](697.md#t03)　/　[前插 · Insert before](697.md#t04)　/　[后插 · Insert after](697.md#t05)　/　[嵌套 · Nesting](697.md#t06)　/　[占位符 · Placeholder](697.md#t07)　/　[索引偏移 · Index shift](697.md#t08)　/　[自动滚动 · Auto-scroll](697.md#t09)　/　[取消回滚 · Cancel rollback](697.md#t10)　/　[等价操作 · Equivalent action](697.md#t11)

### [698　搜索筛选里的数字代表什么 · Define faceted search counts](698.md)

[分面 · Facet](698.md#t01)　/　[分面值 · Facet value](698.md#t02)　/　[并集 · Union](698.md#t03)　/　[交集 · Intersection](698.md#t04)　/　[当前计数 · Current count](698.md#t05)　/　[预期计数 · Prospective count](698.md#t06)　/　[自排除计数 · Self-excluding count](698.md#t07)　/　[零结果项 · Zero-result option](698.md#t08)　/　[去重粒度 · Counting unit](698.md#t09)　/　[清除条件 · Clear filter](698.md#t10)

### [加练 · Practice](practice-07.md)

[M040　原子扣减 · Atomic decrement](practice-07.md#m040)

[M041　语义色 · Semantic color](practice-07.md#m041)

[M042　布局断点 · Layout breakpoint](practice-07.md#m042)

[M043　手势仲裁 · Gesture arbitration](practice-07.md#m043)

[M044　并发编辑 · Concurrent edits](practice-07.md#m044)

<a id="g08"></a>

## 08　程序行为与软件质量 · Software behavior and quality

### [699　有太多组合怎么选测试用例 · Select pairwise test cases](699.md)

[因子 · Factor](699.md#t01)　/　[水平 · Level](699.md#t02)　/　[笛卡尔积 · Cartesian product](699.md#t03)　/　[二因子覆盖 · Pairwise coverage](699.md#t04)　/　[组合强度 · Interaction strength](699.md#t05)　/　[约束条件 · Constraint](699.md#t06)　/　[覆盖数组 · Covering array](699.md#t07)　/　[未覆盖对 · Uncovered pair](699.md#t08)　/　[冗余用例 · Redundant case](699.md#t09)　/　[高阶交互 · Higher-order interaction](699.md#t10)

### [700　怎样判断测试真的能抓错 · Check tests with deliberate small changes](700.md)

[原程序 · Original program](700.md#t01)　/　[变异算子 · Mutation operator](700.md#t02)　/　[变异体 · Mutant](700.md#t03)　/　[边界变异 · Boundary mutation](700.md#t04)　/　[断言 · Assertion](700.md#t05)　/　[杀死变异体 · Killed mutant](700.md#t06)　/　[幸存变异体 · Surviving mutant](700.md#t07)　/　[等价变异 · Equivalent mutant](700.md#t08)　/　[未覆盖代码 · Uncovered code](700.md#t09)　/　[变异得分 · Mutation score](700.md#t10)

### [701　同时修改同一笔记录 · Trace concurrent record edits](701.md)

[事务 · Transaction](701.md#t01)　/　[快照 · Snapshot](701.md#t02)　/　[提交 · Commit](701.md#t03)　/　[回滚 · Rollback](701.md#t04)　/　[丢失更新 · Lost update](701.md#t05)　/　[不可重复读 · Nonrepeatable read](701.md#t06)　/　[幻读 · Phantom read](701.md#t07)　/　[乐观并发控制 · Optimistic concurrency](701.md#t08)　/　[行锁 · Row lock](701.md#t09)　/　[隔离级别 · Isolation level](701.md#t10)　/　[冲突重试 · Conflict retry](701.md#t11)

### [702　缓存为什么还显示旧内容 · Track stale content across caches](702.md)

[源站 · Origin](702.md#t01)　/　[缓存键 · Cache key](702.md#t02)　/　[命中 · Cache hit](702.md#t03)　/　[未命中 · Cache miss](702.md#t04)　/　[新鲜度 · Freshness](702.md#t05)　/　[缓存年龄 · Age](702.md#t06)　/　[实体标签 · ETag](702.md#t07)　/　[条件请求 · Conditional request](702.md#t08)　/　[重新验证 · Revalidation](702.md#t09)　/　[主动失效 · Invalidation](702.md#t10)　/　[缓存变体 · Vary](702.md#t11)　/　[后台更新 · Stale-while-revalidate](702.md#t12)

### [703　多步操作只成功一半，怎样撤回影响 · Plan compensation for partial success](703.md)

[本地事务 · Local transaction](703.md#t01)　/　[长事务 · Saga](703.md#t02)　/　[补偿动作 · Compensation](703.md#t03)　/　[幂等键 · Idempotency key](703.md#t04)　/　[超时 · Timeout](703.md#t05)　/　[未知结果 · Unknown outcome](703.md#t06)　/　[补偿顺序 · Compensation order](703.md#t07)　/　[检查点 · Checkpoint](703.md#t08)　/　[不可逆副作用 · Irreversible effect](703.md#t09)　/　[最终对账 · Final reconciliation](703.md#t10)

### [704　同一表情为什么算几个字符 · Explain Unicode text boundaries](704.md)

[字素簇 · Grapheme cluster](704.md#t01)　/　[码点 · Code point](704.md#t02)　/　[码元 · Code unit](704.md#t03)　/　[组合附加符 · Combining mark](704.md#t04)　/　[代理对 · Surrogate pair](704.md#t05)　/　[零宽连接符 · Zero width joiner](704.md#t06)　/　[变体选择符 · Variation selector](704.md#t07)　/　[区域指示符 · Regional indicator](704.md#t08)　/　[规范化 · Normalization](704.md#t09)　/　[字素边界 · Grapheme boundary](704.md#t10)　/　[退格行为 · Backspace behavior](704.md#t11)

### [加练 · Practice](practice-08.md)

[M045　最小复现 · Minimal reproducer](practice-08.md#m045)

[M046　游标分页 · Cursor pagination](practice-08.md#m046)

[M047　二分定位 · Bisection](practice-08.md#m047)

[M048　幂等性 · Idempotency](practice-08.md#m048)

[M049　传递依赖 · Transitive dependency](practice-08.md#m049)

[M050　行为等价 · Behavioral equivalence](practice-08.md#m050)

<a id="g09"></a>

## 09　画面、摄影与视觉制作 · Images and photographic judgment

### [705　透视错觉怎样只在一个观察点成立 · Design a forced-perspective illusion](705.md)

[固定视点 · Station point](705.md#t01)　/　[视高 · Eye height](705.md#t02)　/　[画面平面 · Picture plane](705.md#t03)　/　[地面 · Ground plane](705.md#t04)　/　[视线射束 · Projection rays](705.md#t05)　/　[射线交点 · Ray intersection](705.md#t06)　/　[消失线 · Vanishing line](705.md#t07)　/　[透视缩短 · Foreshortening](705.md#t08)　/　[变形透视 · Anamorphosis](705.md#t09)　/　[反投影 · Back-projection](705.md#t10)　/　[偏轴复核 · Off-axis test](705.md#t11)

### [706　镜面里应该出现什么 · Check reflected geometry](706.md)

[镜面平面 · Mirror plane](706.md#t01)　/　[法线 · Surface normal](706.md#t02)　/　[入射角 · Incidence angle](706.md#t03)　/　[反射角 · Reflection angle](706.md#t04)　/　[虚像 · Virtual image](706.md#t05)　/　[虚拟视点 · Reflected eye](706.md#t06)　/　[反射点 · Reflection point](706.md#t07)　/　[有效镜面 · Aperture](706.md#t08)　/　[遮挡检验 · Occlusion test](706.md#t09)　/　[视域 · Field of view](706.md#t10)　/　[镜像归属 · Reflection correspondence](706.md#t11)　/　[深度反转 · Depth reversal](706.md#t12)

### [707　滚动快门和屏幕条纹 · Separate rolling shutter and display banding](707.md)

[滚动快门 · Rolling shutter](707.md#t01)　/　[全局快门 · Global shutter](707.md#t02)　/　[读出时间 · Readout time](707.md#t03)　/　[曝光时间 · Exposure time](707.md#t04)　/　[几何偏斜 · Skew](707.md#t05)　/　[果冻效应 · Wobble](707.md#t06)　/　[频闪 · Flicker](707.md#t07)　/　[明暗带 · Banding](707.md#t08)　/　[刷新率 · Refresh rate](707.md#t09)　/　[控制补拍 · Controlled retake](707.md#t10)

### [708　双眼立体图怎样检查深度 · Read a stereo pair](708.md)

[左眼视图 · Left view](708.md#t01)　/　[右眼视图 · Right view](708.md#t02)　/　[基线 · Baseline](708.md#t03)　/　[对应点 · Correspondence](708.md#t04)　/　[水平视差 · Horizontal disparity](708.md#t05)　/　[垂直视差 · Vertical disparity](708.md#t06)　/　[极线校正 · Rectification](708.md#t07)　/　[零视差面 · Zero-parallax plane](708.md#t08)　/　[单眼遮挡 · Monocular occlusion](708.md#t09)　/　[左右眼互换 · Eye reversal](708.md#t10)　/　[深度次序 · Depth order](708.md#t11)

### [709　怎样生成一对只有指定差异的图 · Specify a controlled spot-the-difference pair](709.md)

[基准图 · Reference image](709.md#t01)　/　[配准 · Registration](709.md#t02)　/　[变化清单 · Change list](709.md#t03)　/　[编辑蒙版 · Edit mask](709.md#t04)　/　[保护区 · Protected region](709.md#t05)　/　[对象计数 · Object count](709.md#t06)　/　[差异单元 · Difference unit](709.md#t07)　/　[差异热图 · Difference map](709.md#t08)　/　[生成漂移 · Generation drift](709.md#t09)　/　[答案图 · Answer key](709.md#t10)

### [加练 · Practice](practice-09.md)

[M051　径向畸变 · Radial distortion](practice-09.md#m051)

[M052　同色异谱 · Metamerism](practice-09.md#m052)

[M053　镜像对应 · Mirror correspondence](practice-09.md#m053)

[M054　材质迁移 · Material transfer](practice-09.md#m054)

<a id="g10"></a>

## 10　视频、动画与声音细节 · Moving images and sound

### [710　变帧率素材和时间码换算 · Translate frame indices and timecodes](710.md)

[帧索引 · Frame index](710.md#t01)　/　[帧率 · Frame rate](710.md#t02)　/　[恒定帧率 · CFR](710.md#t03)　/　[可变帧率 · VFR](710.md#t04)　/　[时基 · Time base](710.md#t05)　/　[呈现时间戳 · PTS](710.md#t06)　/　[解码时间戳 · DTS](710.md#t07)　/　[源时间码 · Source timecode](710.md#t08)　/　[序列时间码 · Sequence timecode](710.md#t09)　/　[丢帧时间码 · Drop-frame timecode](710.md#t10)　/　[舍入残差 · Rounding residual](710.md#t11)

### [711　剪辑改版后怎样迁移字幕和批注 · Conform notes to a revised cut](711.md)

[剪辑决定表 · EDL](711.md#t01)　/　[素材标识 · Reel ID](711.md#t02)　/　[入点 · In point](711.md#t03)　/　[出点 · Out point](711.md#t04)　/　[重套 · Conform](711.md#t05)　/　[修剪 · Trim](711.md#t06)　/　[片段拆分 · Clip split](711.md#t07)　/　[变速映射 · Retime map](711.md#t08)　/　[重复使用 · Reuse](711.md#t09)　/　[失配批注 · Unmatched note](711.md#t10)

### [712　多支麦克风叠在一起为何变薄 · Check cancellations across microphones](712.md)

[瞬态 · Transient](712.md#t01)　/　[到达时间差 · Arrival delay](712.md#t02)　/　[采样率 · Sample rate](712.md#t03)　/　[样本偏移 · Sample offset](712.md#t04)　/　[极性反转 · Polarity inversion](712.md#t05)　/　[相位差 · Phase offset](712.md#t06)　/　[梳状滤波 · Comb filtering](712.md#t07)　/　[互相关 · Cross-correlation](712.md#t08)　/　[单声道折叠 · Mono fold-down](712.md#t09)　/　[增益匹配 · Gain matching](712.md#t10)

### [713　日期、型号、价格和网址应该怎样读 · Write pronunciation rules for text-to-speech](713.md)

[文本正则化 · Text normalization](713.md#t01)　/　[逐位读 · Digit spelling](713.md#t02)　/　[基数 · Cardinal](713.md#t03)　/　[序数 · Ordinal](713.md#t04)　/　[日期消歧 · Date disambiguation](713.md#t05)　/　[缩略词 · Acronym](713.md#t06)　/　[首字母拼读 · Initialism](713.md#t07)　/　[发音词典 · Pronunciation lexicon](713.md#t08)　/　[停顿边界 · Pause boundary](713.md#t09)　/　[替代读法 · Substitution](713.md#t10)　/　[回听校对 · Listening check](713.md#t11)

### [加练 · Practice](practice-10.md)

[M055　循环连续性 · Loop continuity](practice-10.md#m055)

[M056　动作匹配 · Match on action](practice-10.md#m056)

[M057　修复边界 · Repair scope](practice-10.md#m057)

[M058　视线遮挡 · Sightline obstruction](practice-10.md#m058)

[M059　字幕阅读速度 · Subtitle reading rate](practice-10.md#m059)

[M060　时钟漂移 · Clock drift](practice-10.md#m060)

<a id="g11"></a>

## 11　文学实验、叙事与阅读玩法 · Narrative, language games and close reading

### [714　时间循环和记忆继承 · Trace a time-loop story](714.md)

[循环起点 · Loop anchor](714.md#t01)　/　[触发事件 · Trigger](714.md#t02)　/　[重置范围 · Reset scope](714.md#t03)　/　[持久状态 · Persistent state](714.md#t04)　/　[记忆继承 · Memory carryover](714.md#t05)　/　[物品连续性 · Object continuity](714.md#t06)　/　[分歧点 · Divergence point](714.md#t07)　/　[因果传播 · Causal propagation](714.md#t08)　/　[退出条件 · Exit condition](714.md#t09)

### [715　受限写作的机械校验 · Verify constrained writing](715.md)

[限制写作 · Constrained writing](715.md#t01)　/　[禁字文 · Lipogram](715.md#t02)　/　[藏头 · Acrostic](715.md#t03)　/　[藏尾 · Telestich](715.md#t04)　/　[定长行 · Fixed line length](715.md#t05)　/　[白名单 · Allowlist](715.md#t06)　/　[标点口径 · Punctuation policy](715.md#t07)　/　[违规定位 · Violation index](715.md#t08)　/　[最小改写 · Minimal repair](715.md#t09)

### [716　回文、倒读与双向成篇 · Write and check reversible text](716.md)

[回文 · Palindrome](716.md#t01)　/　[回环句 · Reversible line](716.md#t02)　/　[反转单元 · Reversal unit](716.md#t03)　/　[对称轴 · Symmetry axis](716.md#t04)　/　[中心字 · Pivot character](716.md#t05)　/　[镜像索引 · Mirror index](716.md#t06)　/　[归一化 · Normalization](716.md#t07)　/　[首个失配 · First mismatch](716.md#t08)

### [717　拼贴诗和删减写作 · Compose by selecting from a source](717.md)

[源文本 · Source text](717.md#t01)　/　[删减诗 · Erasure poetry](717.md#t02)　/　[选词单位 · Selection unit](717.md#t03)　/　[子序列 · Subsequence](717.md#t04)　/　[连续片段 · Contiguous span](717.md#t05)　/　[位置索引 · Source offset](717.md#t06)　/　[留白 · Negative space](717.md#t07)　/　[增补标点 · Added punctuation](717.md#t08)　/　[回查 · Concordance check](717.md#t09)

### [加练 · Practice](practice-11.md)

[M061　叙述可靠性 · Narrative reliability](practice-11.md#m061)

[M062　叙事次序 · Narrative order](practice-11.md#m062)

[M063　潜台词 · Subtext](practice-11.md#m063)

[M064　路径可读性 · Path coherence](practice-11.md#m064)

[M065　信息截止点 · Reveal cutoff](practice-11.md#m065)

[M066　多音异读 · Alternative readings](practice-11.md#m066)

<a id="g12"></a>

## 12　语言、文字与跨文化表达 · Language and script systems

### [718　省掉主语后，到底是谁做的 · Resolve omitted subjects across sentences](718.md)

[零主语 · Null subject](718.md#t01)　/　[先行项 · Antecedent](718.md#t02)　/　[指称链 · Reference chain](718.md#t03)　/　[施事 · Agent](718.md#t04)　/　[受事 · Patient](718.md#t05)　/　[话题延续 · Topic continuity](718.md#t06)　/　[话题转换 · Topic shift](718.md#t07)　/　[语义相容 · Semantic compatibility](718.md#t08)　/　[歧义保留 · Ambiguity preservation](718.md#t09)

### [719　双关语跨语言怎么留住笑点 · Translate puns under competing constraints](719.md)

[双关 · Pun](719.md#t01)　/　[同音异义 · Homophony](719.md#t02)　/　[多义 · Polysemy](719.md#t03)　/　[表层义 · Literal reading](719.md#t04)　/　[隐含义 · Implied meaning](719.md#t05)　/　[触发词 · Trigger word](719.md#t06)　/　[功能对等 · Functional equivalence](719.md#t07)　/　[补偿 · Compensation](719.md#t08)　/　[文化替换 · Cultural substitution](719.md#t09)　/　[回译 · Back translation](719.md#t10)

### [720　语言接触与句内切换 · Annotate code-switching](720.md)

[语码转换 · Code-switching](720.md#t01)　/　[句内转换 · Intrasentential switch](720.md#t02)　/　[句间转换 · Intersentential switch](720.md#t03)　/　[借词 · Loanword](720.md#t04)　/　[专名 · Proper name](720.md#t05)　/　[直接引语 · Direct quotation](720.md#t06)　/　[主体语言 · Matrix language](720.md#t07)　/　[切换点 · Switch point](720.md#t08)　/　[话者标注 · Speaker tag](720.md#t09)

### [721　人名音译与多套拼写 · Reconcile name transliterations](721.md)

[原文姓名 · Original-script name](721.md#t01)　/　[转写 · Transliteration](721.md#t02)　/　[音译 · Transcription](721.md#t03)　/　[姓 · Family name](721.md#t04)　/　[名 · Given name](721.md#t05)　/　[姓名次序 · Name order](721.md#t06)　/　[首选署名 · Preferred byline](721.md#t07)　/　[变体名 · Variant name](721.md#t08)　/　[消歧标识 · Disambiguator](721.md#t09)

### [722　听错词还是切错了词界 · Diagnose misheard word boundaries](722.md)

[语流 · Connected speech](722.md#t01)　/　[分词 · Segmentation](722.md#t02)　/　[词界 · Word boundary](722.md#t03)　/　[连读 · Linking](722.md#t04)　/　[弱读 · Weak form](722.md#t05)　/　[重音 · Stress](722.md#t06)　/　[音素 · Phoneme](722.md#t07)　/　[最小对立体 · Minimal pair](722.md#t08)　/　[时间对齐 · Time alignment](722.md#t09)　/　[辨听测试 · Discrimination task](722.md#t10)

### [加练 · Practice](practice-12.md)

[M067　语域 · Register](practice-12.md#m067)

[M068　搭配频率 · Collocation frequency](practice-12.md#m068)

[M069　字形标准 · Glyph standard](practice-12.md#m069)

[M070　地域词汇 · Regional vocabulary](practice-12.md#m070)

[M071　强制对齐 · Forced alignment](practice-12.md#m071)

[M072　首现全称 · First-use expansion](practice-12.md#m072)

<a id="g13"></a>

## 13　历史、文献和物质文化 · Historical sources and material culture

### [723　古籍断句与标点改义 · Compare punctuation in unmarked texts](723.md)

[底本 · Base text](723.md#t01)　/　[句读 · Phrasing](723.md#t02)　/　[断句 · Sentence division](723.md#t03)　/　[引语界限 · Quotation boundary](723.md#t04)　/　[省略主语 · Implied subject](723.md#t05)　/　[虚词 · Function word](723.md#t06)　/　[对偶 · Parallelism](723.md#t07)　/　[异读 · Alternative reading](723.md#t08)　/　[校记 · Critical note](723.md#t09)

### [724　同名的旧单位在不同时代差多少 · Interpret historical measures](724.md)

[原始量 · Original quantity](724.md#t01)　/　[时代口径 · Period convention](724.md#t02)　/　[地方尺度 · Local standard](724.md#t03)　/　[量纲 · Dimension](724.md#t04)　/　[进位关系 · Unit hierarchy](724.md#t05)　/　[换算系数 · Conversion factor](724.md#t06)　/　[区间估计 · Range estimate](724.md#t07)　/　[有效数字 · Significant figures](724.md#t08)　/　[反向核算 · Back conversion](724.md#t09)

### [725　拓片和碑刻缺字怎么标 · Transcribe damaged inscriptions](725.md)

[原刻 · Original carving](725.md#t01)　/　[拓片 · Rubbing](725.md#t02)　/　[行款 · Layout](725.md#t03)　/　[字位 · Character position](725.md#t04)　/　[残笔 · Stroke fragment](725.md#t05)　/　[漫漶 · Effacement](725.md#t06)　/　[阙文 · Lacuna](725.md#t07)　/　[补字 · Supplied character](725.md#t08)　/　[异体字 · Variant glyph](725.md#t09)　/　[摹录 · Diplomatic transcription](725.md#t10)

### [726　古籍抄本的书页次序 · Reconstruct leaf order](726.md)

[叶 · Leaf](726.md#t01)　/　[正面 · Recto](726.md#t02)　/　[背面 · Verso](726.md#t03)　/　[版心 · Block center](726.md#t04)　/　[叶码 · Foliation](726.md#t05)　/　[接字 · Catchword](726.md#t06)　/　[错简 · Displacement](726.md#t07)　/　[缺叶 · Missing leaf](726.md#t08)　/　[重扫 · Duplicate scan](726.md#t09)　/　[装订痕 · Binding trace](726.md#t10)

### [727　行政区划改变后怎样比较统计数 · Compare records across changing boundaries](727.md)

[统计单元 · Reporting unit](727.md#t01)　/　[边界版本 · Boundary vintage](727.md#t02)　/　[区划对照表 · Geographic crosswalk](727.md#t03)　/　[拆分 · Split](727.md#t04)　/　[合并 · Merger](727.md#t05)　/　[交叠区域 · Intersection area](727.md#t06)　/　[面积权重 · Area weight](727.md#t07)　/　[人口权重 · Population weight](727.md#t08)　/　[守恒检查 · Mass preservation](727.md#t09)　/　[可比口径 · Harmonized geography](727.md#t10)

### [加练 · Practice](practice-13.md)

[M073　时态地名 · Historical toponym](practice-13.md#m073)

[M074　图像志属性 · Iconographic attribute](practice-13.md#m074)

[M075　共同讹误 · Shared error](practice-13.md#m075)

[M076　闰月标记 · Leap-month marker](practice-13.md#m076)

<a id="g14"></a>

## 14　手作、图案和制作说明 · Crafts and making instructions

### [728　十字绣图纸和布目换算 · Size a cross-stitch chart](728.md)

[针数 · Stitch count](728.md#t01)　/　[布目 · Fabric count](728.md#t02)　/　[跨线数 · Threads per stitch](728.md#t03)　/　[有效密度 · Stitch density](728.md#t04)　/　[绣面尺寸 · Design size](728.md#t05)　/　[留边 · Border allowance](728.md#t06)　/　[裁布尺寸 · Cut size](728.md#t07)　/　[装框开口 · Mat opening](728.md#t08)　/　[中心定位 · Centering](728.md#t09)

### [729　装饰绳结的穿越顺序 · Trace decorative knots](729.md)

[活动端 · Working end](729.md#t01)　/　[固定端 · Standing end](729.md#t02)　/　[绳弯 · Bight](729.md#t03)　/　[绳圈 · Loop](729.md#t04)　/　[交叉点 · Crossing](729.md#t05)　/　[上穿 · Overpass](729.md#t06)　/　[下穿 · Underpass](729.md#t07)　/　[穿越序列 · Crossing sequence](729.md#t08)　/　[镜像 · Mirror image](729.md#t09)

### [730　板材排样与纹理方向 · Nest pieces on sheet stock](730.md)

[原板 · Stock sheet](730.md#t01)　/　[净料尺寸 · Finished size](730.md#t02)　/　[毛坯 · Blank](730.md#t03)　/　[纹理方向 · Grain direction](730.md#t04)　/　[旋转限制 · Rotation constraint](730.md#t05)　/　[切缝 · Kerf](730.md#t06)　/　[修边余量 · Trim allowance](730.md#t07)　/　[排样 · Nesting](730.md#t08)　/　[利用率 · Yield](730.md#t09)　/　[可用余料 · Remnant](730.md#t10)

### [731　印章反字与钤印效果 · Trace seal reversal and ink coverage](731.md)

[印稿 · Seal design](731.md#t01)　/　[刻面 · Matrix](731.md#t02)　/　[钤印 · Impression](731.md#t03)　/　[反字 · Reversed lettering](731.md#t04)　/　[朱文 · Relief inscription](731.md#t05)　/　[白文 · Intaglio inscription](731.md#t06)　/　[边栏 · Border](731.md#t07)　/　[留红 · Inked ground](731.md#t08)　/　[粘连 · Bridging](731.md#t09)　/　[章法 · Composition](731.md#t10)

### [加练 · Practice](practice-14.md)

[M077　净增针 · Stitch balance](practice-14.md#m077)

[M078　刀模线 · Dieline](practice-14.md#m078)

[M079　层叠次序 · Layer order](practice-14.md#m079)

[M080　线收缩率 · Linear shrinkage](practice-14.md#m080)

[M081　结体空间 · Character spacing](practice-14.md#m081)

[M082　色号映射 · Palette mapping](practice-14.md#m082)

[M083　缝份 · Seam allowance](practice-14.md#m083)

<a id="g15"></a>

## 15　学习、考试和课堂提问 · Learning and assessment

### [732　两份难度不同的试卷怎样比较 · Compare test forms with shared anchors](732.md)

[试卷形式 · Test form](732.md#t01)　/　[共同题 · Common item](732.md#t02)　/　[锚题 · Anchor item](732.md#t03)　/　[锚题漂移 · Anchor drift](732.md#t04)　/　[题目通过率 · Item facility](732.md#t05)　/　[内容蓝图 · Test blueprint](732.md#t06)　/　[群体差异 · Cohort difference](732.md#t07)　/　[量尺连接 · Scale linking](732.md#t08)　/　[等值 · Equating](732.md#t09)　/　[标准误 · Standard error](732.md#t10)

### [加练 · Practice](practice-15.md)

[M084　诊断追问 · Diagnostic probe](practice-15.md#m084)

[M085　最小变式 · Minimal variation](practice-15.md#m085)

[M086　前置技能 · Prerequisite skill](practice-15.md#m086)

[M087　诊断干扰项 · Diagnostic distractor](practice-15.md#m087)

[M088　检索练习 · Retrieval practice](practice-15.md#m088)

[M089　个体证据 · Individual evidence](practice-15.md#m089)

[M090　提示梯度 · Hint ladder](practice-15.md#m090)

[M091　错因诊断 · Error diagnosis](practice-15.md#m091)

[M092　反向讲解 · Teach-back](practice-15.md#m092)

<a id="g16"></a>

## 16　调查、统计与证据判断 · Survey design and quantitative evidence

### [733　多次偷看结果会怎样 · Review early stopping in experiments](733.md)

[预先方案 · Prespecified plan](733.md#t01)　/　[固定样本设计 · Fixed sample design](733.md#t02)　/　[中期分析 · Interim analysis](733.md#t03)　/　[重复查看 · Repeated looks](733.md#t04)　/　[可选停止 · Optional stopping](733.md#t05)　/　[停止边界 · Stopping boundary](733.md#t06)　/　[序贯设计 · Sequential design](733.md#t07)　/　[第一类错误 · Type I error](733.md#t08)　/　[显著性消耗 · Alpha spending](733.md#t09)　/　[探索性分析 · Exploratory analysis](733.md#t10)

### [734　样本回收偏了怎样加权 · Reweight an unbalanced survey](734.md)

[目标总体 · Target population](734.md#t01)　/　[抽样框 · Sampling frame](734.md#t02)　/　[抽取概率 · Inclusion probability](734.md#t03)　/　[设计权重 · Design weight](734.md#t04)　/　[无应答 · Nonresponse](734.md#t05)　/　[后分层 · Poststratification](734.md#t06)　/　[迭代比例拟合 · Raking](734.md#t07)　/　[空单元 · Empty cell](734.md#t08)　/　[权重截尾 · Weight trimming](734.md#t09)　/　[加权均值 · Weighted mean](734.md#t10)　/　[有效样本量 · Effective sample size](734.md#t11)

### [735　两个方案差不多，能说等效吗 · Distinguish equivalence from inconclusive results](735.md)

[目标差值 · Target contrast](735.md#t01)　/　[等效界值 · Equivalence margin](735.md#t02)　/　[置信区间 · Confidence interval](735.md#t03)　/　[双单侧检验 · TOST](735.md#t04)　/　[区间包含 · Containment](735.md#t05)　/　[跨界 · Boundary crossing](735.md#t06)　/　[非劣效 · Noninferiority](735.md#t07)　/　[估计精度 · Precision](735.md#t08)　/　[证据不足 · Inconclusive result](735.md#t09)

### [736　时间序列的拐点是真变化吗 · Investigate change points](736.md)

[基准期 · Baseline period](736.md#t01)　/　[变点 · Change point](736.md#t02)　/　[水平突变 · Level shift](736.md#t03)　/　[斜率变化 · Slope change](736.md#t04)　/　[季节性 · Seasonality](736.md#t05)　/　[孤立异常 · Point anomaly](736.md#t06)　/　[滑动窗口 · Rolling window](736.md#t07)　/　[结构断点 · Structural break](736.md#t08)　/　[口径变更 · Definition change](736.md#t09)　/　[敏感性检验 · Sensitivity check](736.md#t10)

### [737　基础比例怎样改变对检测结果的理解 · Update a belief with new evidence](737.md)

[基础率 · Base rate](737.md#t01)　/　[真阳性 · True positive](737.md#t02)　/　[假阴性 · False negative](737.md#t03)　/　[假阳性 · False positive](737.md#t04)　/　[真阴性 · True negative](737.md#t05)　/　[灵敏度 · Sensitivity](737.md#t06)　/　[特异度 · Specificity](737.md#t07)　/　[自然频数 · Natural frequencies](737.md#t08)　/　[阳性预测值 · Precision](737.md#t09)　/　[条件概率 · Conditional probability](737.md#t10)

### [加练 · Practice](practice-16.md)

[M093　辛普森悖论 · Simpson's paradox](practice-16.md#m093)

[M094　多重比较 · Multiple comparisons](practice-16.md#m094)

[M095　缺失机制 · Missingness mechanism](practice-16.md#m095)

[M096　研究异质性 · Study heterogeneity](practice-16.md#m096)

[M097　样本重叠 · Sample overlap](practice-16.md#m097)

[M098　碰撞点 · Collider](practice-16.md#m098)

[M099　竞争事件 · Competing event](practice-16.md#m099)

<a id="g17"></a>

## 17　数学、逻辑与可视化思考 · Mathematical and visual reasoning

### [738　“每人有一个”和“有一个适合所有人”差在哪 · Make quantifier scope explicit](738.md)

[论域 · Domain](738.md#t01)　/　[谓词 · Predicate](738.md#t02)　/　[全称量词 · Universal quantifier](738.md#t03)　/　[存在量词 · Existential quantifier](738.md#t04)　/　[辖域 · Scope](738.md#t05)　/　[量词次序 · Quantifier order](738.md#t06)　/　[见证 · Witness](738.md#t07)　/　[共同见证 · Common witness](738.md#t08)　/　[反模型 · Countermodel](738.md#t09)　/　[量词否定 · Quantifier negation](738.md#t10)

### [739　递推关系和边界条件 · Build a recurrence from a counting story](739.md)

[状态 · State](739.md#t01)　/　[初值 · Base case](739.md#t02)　/　[递推式 · Recurrence](739.md#t03)　/　[状态转移 · Transition](739.md#t04)　/　[互斥 · Disjoint cases](739.md#t05)　/　[完备性 · Exhaustiveness](739.md#t06)　/　[重复计数 · Double counting](739.md#t07)　/　[边界条件 · Boundary condition](739.md#t08)　/　[手工枚举 · Enumeration](739.md#t09)

### [740　展开图能否折回指定立体 · Check a solid’s net](740.md)

[展开图 · Net](740.md#t01)　/　[底面 · Base face](740.md#t02)　/　[折棱 · Hinge edge](740.md#t03)　/　[面法向 · Face normal](740.md#t04)　/　[相邻面 · Adjacent faces](740.md#t05)　/　[相对面 · Opposite faces](740.md#t06)　/　[顶点汇合 · Vertex incidence](740.md#t07)　/　[重叠 · Overlap](740.md#t08)　/　[面内方向 · In-plane orientation](740.md#t09)　/　[闭合检验 · Closure check](740.md#t10)

### [741　矩阵变换的顺序怎么画 · Visualize ordered transformations](741.md)

[坐标原点 · Origin](741.md#t01)　/　[基向量 · Basis vector](741.md#t02)　/　[位置向量 · Position vector](741.md#t03)　/　[旋转中心 · Pivot](741.md#t04)　/　[平移 · Translation](741.md#t05)　/　[旋转 · Rotation](741.md#t06)　/　[齐次坐标 · Homogeneous coordinates](741.md#t07)　/　[复合变换 · Composition](741.md#t08)　/　[非交换性 · Noncommutativity](741.md#t09)　/　[逆变换 · Inverse transform](741.md#t10)

### [742　固定其他变量与沿路径变化 · Compare partial and along-path change](742.md)

[标量场 · Scalar field](742.md#t01)　/　[等高线 · Contour](742.md#t02)　/　[切片 · Slice](742.md#t03)　/　[偏导数 · Partial derivative](742.md#t04)　/　[方向向量 · Direction vector](742.md#t05)　/　[单位向量 · Unit vector](742.md#t06)　/　[梯度 · Gradient](742.md#t07)　/　[方向导数 · Directional derivative](742.md#t08)　/　[链式法则 · Chain rule](742.md#t09)　/　[有限差分 · Finite difference](742.md#t10)

### [743　不停切换状态最终会怎样 · Trace a Markov model](743.md)

[状态空间 · State space](743.md#t01)　/　[马尔可夫性 · Markov property](743.md#t02)　/　[初始分布 · Initial distribution](743.md#t03)　/　[转移概率 · Transition probability](743.md#t04)　/　[转移矩阵 · Transition matrix](743.md#t05)　/　[多步转移 · Multi-step transition](743.md#t06)　/　[吸收态 · Absorbing state](743.md#t07)　/　[可达性 · Reachability](743.md#t08)　/　[周期性 · Periodicity](743.md#t09)　/　[平稳分布 · Stationary distribution](743.md#t10)　/　[收敛 · Convergence](743.md#t11)

### [加练 · Practice](practice-17.md)

[M100　逆命题 · Converse](practice-17.md#m100)

[M101　等可能样本点 · Equiprobable outcomes](practice-17.md#m101)

[M102　唯一性 · Uniqueness](practice-17.md#m102)

[M103　最佳回应 · Best response](practice-17.md#m103)

<a id="g18"></a>

## 18　工程读图、仪器和信号 · Engineering diagrams and signals

### [744　三视图之间怎样互相验证 · Reconcile orthographic views](744.md)

[正投影 · Orthographic projection](744.md#t01)　/　[主视图 · Front view](744.md#t02)　/　[俯视图 · Top view](744.md#t03)　/　[侧视图 · Side view](744.md#t04)　/　[第一角法 · First-angle projection](744.md#t05)　/　[第三角法 · Third-angle projection](744.md#t06)　/　[投影对齐 · Projection alignment](744.md#t07)　/　[可见轮廓 · Visible edge](744.md#t08)　/　[隐藏线 · Hidden line](744.md#t09)　/　[中心线 · Centerline](744.md#t10)　/　[剖视图 · Section view](744.md#t11)　/　[欠定 · Underdetermination](744.md#t12)

### [745　视频里轮子为什么倒转 · Explain sampling and aliasing](745.md)

[采样频率 · Sampling frequency](745.md#t01)　/　[采样周期 · Sampling interval](745.md#t02)　/　[角位移 · Angular displacement](745.md#t03)　/　[旋转对称 · Rotational symmetry](745.md#t04)　/　[奈奎斯特频率 · Nyquist frequency](745.md#t05)　/　[混叠 · Aliasing](745.md#t06)　/　[车轮效应 · Wagon-wheel effect](745.md#t07)　/　[相位展开 · Phase unwrapping](745.md#t08)　/　[运动模糊 · Motion blur](745.md#t09)

### [746　如何读时频图 · Read a spectrogram](746.md)

[声谱图 · Spectrogram](746.md#t01)　/　[短时傅里叶变换 · STFT](746.md#t02)　/　[分析窗 · Analysis window](746.md#t03)　/　[窗函数 · Window function](746.md#t04)　/　[帧移 · Hop size](746.md#t05)　/　[重叠率 · Overlap ratio](746.md#t06)　/　[频率分辨率 · Frequency resolution](746.md#t07)　/　[时间分辨率 · Time resolution](746.md#t08)　/　[谱泄漏 · Spectral leakage](746.md#t09)　/　[动态范围 · Dynamic range](746.md#t10)

### [747　自动控制的阶跃响应 · Compare simulated step responses](747.md)

[阶跃输入 · Step input](747.md#t01)　/　[设定值 · Setpoint](747.md#t02)　/　[上升时间 · Rise time](747.md#t03)　/　[首次到达 · First crossing](747.md#t04)　/　[峰值时间 · Peak time](747.md#t05)　/　[超调量 · Overshoot](747.md#t06)　/　[容许带 · Tolerance band](747.md#t07)　/　[调节时间 · Settling time](747.md#t08)　/　[稳态误差 · Steady-state error](747.md#t09)　/　[阻尼 · Damping](747.md#t10)

### [748　应力应变图的读法 · Read stress–strain plots](748.md)

[标距 · Gauge length](748.md#t01)　/　[工程应变 · Engineering strain](748.md#t02)　/　[工程应力 · Engineering stress](748.md#t03)　/　[弹性区 · Elastic region](748.md#t04)　/　[弹性模量 · Young’s modulus](748.md#t05)　/　[屈服 · Yielding](748.md#t06)　/　[规定塑性延伸强度 · Offset yield strength](748.md#t07)　/　[抗拉强度 · Ultimate tensile strength](748.md#t08)　/　[颈缩 · Necking](748.md#t09)　/　[断裂应变 · Fracture strain](748.md#t10)

### [749　热力学循环的状态路径 · Explain thermodynamic diagrams](749.md)

[状态点 · State point](749.md#t01)　/　[准静态过程 · Quasi-static process](749.md#t02)　/　[等压过程 · Isobaric process](749.md#t03)　/　[等容过程 · Isochoric process](749.md#t04)　/　[等温过程 · Isothermal process](749.md#t05)　/　[绝热过程 · Adiabatic process](749.md#t06)　/　[状态函数 · State function](749.md#t07)　/　[路径量 · Path quantity](749.md#t08)　/　[边界功 · Boundary work](749.md#t09)　/　[循环净功 · Net cycle work](749.md#t10)　/　[符号约定 · Sign convention](749.md#t11)

### [750　齿轮组的转向与速比 · Trace a gear train](750.md)

[主动轮 · Driver](750.md#t01)　/　[从动轮 · Driven gear](750.md#t02)　/　[齿数 · Tooth count](750.md#t03)　/　[节圆 · Pitch circle](750.md#t04)　/　[外啮合 · External mesh](750.md#t05)　/　[内啮合 · Internal mesh](750.md#t06)　/　[同轴固连 · Rigid common shaft](750.md#t07)　/　[传动比 · Transmission ratio](750.md#t08)　/　[惰轮 · Idler](750.md#t09)　/　[复合轮系 · Compound train](750.md#t10)

### [751　超量程、低于检出限与真实零值 · Interpret readings beyond instrument limits](751.md)

[量程 · Measuring range](751.md#t01)　/　[检出限 · Detection limit](751.md#t02)　/　[定量限 · Quantitation limit](751.md#t03)　/　[低于检出限 · Below detection](751.md#t04)　/　[超量程 · Overrange](751.md#t05)　/　[饱和 · Saturation](751.md#t06)　/　[真实零值 · True zero](751.md#t07)　/　[缺测 · Missing reading](751.md#t08)　/　[区间界限 · Bounds](751.md#t09)　/　[替代值 · Substitution value](751.md#t10)

### [加练 · Practice](practice-18.md)

[M104　触发沿 · Trigger edge](practice-18.md#m104)

[M105　分辨力 · Resolution](practice-18.md#m105)

[M106　共因失效 · Common-cause failure](practice-18.md#m106)

<a id="g19"></a>

## 19　自然观察、天气和空间数据 · Earth observation and spatial data

### [752　天气雷达里移动还是增强 · Track changes across radar images](752.md)

[雷达回波 · Radar echo](752.md#t01)　/　[反射率因子 · Reflectivity factor](752.md#t02)　/　[色标 · Color scale](752.md#t03)　/　[扫描时刻 · Scan time](752.md#t04)　/　[回波单体 · Echo cell](752.md#t05)　/　[质心 · Centroid](752.md#t06)　/　[位移 · Displacement](752.md#t07)　/　[强度变化 · Intensity change](752.md#t08)　/　[分裂与合并 · Split and merge](752.md#t09)　/　[拼图接缝 · Mosaic seam](752.md#t10)

### [753　分区改变后地图结论为什么反转 · Check scale dependence in maps](753.md)

[可变空间单元问题 · MAUP](753.md#t01)　/　[尺度效应 · Scale effect](753.md#t02)　/　[分区效应 · Zoning effect](753.md#t03)　/　[网格原点 · Grid origin](753.md#t04)　/　[空间连接 · Spatial join](753.md#t05)　/　[面积标准化 · Area normalization](753.md#t06)　/　[人口分母 · Population denominator](753.md#t07)　/　[边界点 · Boundary point](753.md#t08)　/　[排名翻转 · Rank reversal](753.md#t09)　/　[生态谬误 · Ecological fallacy](753.md#t10)

### [754　星图上的方向为何与目镜相反 · Map sky charts to eyepiece views](754.md)

[视场 · Field of view](754.md#t01)　/　[天球北向 · Celestial north](754.md#t02)　/　[方位标 · Orientation marker](754.md#t03)　/　[参照星 · Reference star](754.md#t04)　/　[星点质心 · Stellar centroid](754.md#t05)　/　[图像尺度 · Plate scale](754.md#t06)　/　[视场旋转 · Field rotation](754.md#t07)　/　[镜像翻转 · Parity flip](754.md#t08)　/　[配准残差 · Alignment residual](754.md#t09)

### [755　亮度曲线里的周期是真的吗 · Compare candidate periods in light curves](755.md)

[光变曲线 · Light curve](755.md#t01)　/　[时间采样 · Cadence](755.md#t02)　/　[历元 · Epoch](755.md#t03)　/　[周期图 · Periodogram](755.md#t04)　/　[候选周期 · Trial period](755.md#t05)　/　[相位 · Phase](755.md#t06)　/　[相位折叠 · Phase folding](755.md#t07)　/　[倍周期 · Period multiple](755.md#t08)　/　[混叠周期 · Alias period](755.md#t09)　/　[窗口函数 · Sampling window](755.md#t10)　/　[残差 · Residual](755.md#t11)

### [756　如何记录宠物行为才方便别人复核 · Build a behavioral observation codebook](756.md)

[行为谱 · Ethogram](756.md#t01)　/　[操作性定义 · Operational definition](756.md#t02)　/　[行为起点 · Onset](756.md#t03)　/　[行为终点 · Offset](756.md#t04)　/　[事件行为 · Event behavior](756.md#t05)　/　[状态行为 · State behavior](756.md#t06)　/　[瞬时取样 · Instantaneous sampling](756.md#t07)　/　[连续记录 · Continuous recording](756.md#t08)　/　[互斥分类 · Mutually exclusive coding](756.md#t09)　/　[观察者一致性 · Interobserver agreement](756.md#t10)

### [加练 · Practice](practice-19.md)

[M107　概率校准 · Probability calibration](practice-19.md#m107)

[M108　垂直夸张 · Vertical exaggeration](practice-19.md#m108)

[M109　时相差异 · Acquisition timing](practice-19.md#m109)

[M110　探测概率 · Detection probability](practice-19.md#m110)

[M111　高程基准 · Vertical datum](practice-19.md#m111)

[M112　观察努力 · Sampling effort](practice-19.md#m112)

<a id="g20"></a>

## 20　体育、比赛与益智游戏 · Sports, tournaments and puzzles

### [757　排球轮转和发球时的位置核对 · Trace volleyball rotations](757.md)

[轮转表 · Rotation order](757.md#t01)　/　[发球次序 · Serving order](757.md#t02)　/　[场区编号 · Court zones](757.md#t03)　/　[前排 · Front row](757.md#t04)　/　[后排 · Back row](757.md#t05)　/　[发球击球时刻 · Service contact](757.md#t06)　/　[相对站位 · Relative position](757.md#t07)　/　[轮转 · Rotation](757.md#t08)　/　[位置错误 · Positional fault](757.md#t09)　/　[战术换位 · Positional switch](757.md#t10)

### [758　围棋提子、劫与既往局面 · Check Go positions with move history](758.md)

[交叉点 · Intersection](758.md#t01)　/　[棋块 · Chain](758.md#t02)　/　[气 · Liberty](758.md#t03)　/　[打吃 · Atari](758.md#t04)　/　[提子 · Capture](758.md#t05)　/　[自杀着 · Self-capture](758.md#t06)　/　[劫 · Ko](758.md#t07)　/　[单劫禁着 · Simple ko rule](758.md#t08)　/　[超级劫 · Superko](758.md#t09)　/　[局面历史 · Position history](758.md#t10)

### [759　国际象棋特殊行棋权利 · Recover chess rights from history](759.md)

[行棋方 · Side to move](759.md#t01)　/　[受攻击格 · Attacked square](759.md#t02)　/　[将军 · Check](759.md#t03)　/　[易位权 · Castling rights](759.md#t04)　/　[王翼易位 · Kingside castling](759.md#t05)　/　[后翼易位 · Queenside castling](759.md#t06)　/　[过境格 · Transit square](759.md#t07)　/　[兵首着双进 · Double pawn push](759.md#t08)　/　[吃过路兵 · En passant](759.md#t09)　/　[兵升变 · Promotion](759.md#t10)　/　[局面记录 · FEN](759.md#t11)

### [760　卡牌触发与结算顺序 · Resolve simultaneous card effects](760.md)

[触发条件 · Trigger condition](760.md#t01)　/　[同时触发 · Simultaneous triggers](760.md#t02)　/　[优先次序 · Tie breaker](760.md#t03)　/　[响应窗口 · Response window](760.md#t04)　/　[后进先出 · Last in first out](760.md#t05)　/　[目标合法性 · Target legality](760.md#t06)　/　[替代效应 · Replacement effect](760.md#t07)　/　[结算 · Resolution](760.md#t08)　/　[循环终止 · Loop termination](760.md#t09)

### [761　推箱子与不可逆死局 · Analyze irreversible puzzle states](761.md)

[通行格 · Floor tile](761.md#t01)　/　[目标格 · Goal cell](761.md#t02)　/　[支撑格 · Pushing square](761.md#t03)　/　[可达区域 · Reachable region](761.md#t04)　/　[合法推步 · Legal push](761.md#t05)　/　[非目标角落 · Non-goal corner](761.md#t06)　/　[死格 · Dead square](761.md#t07)　/　[冻结死局 · Freeze deadlock](761.md#t08)　/　[逆向可达 · Reverse reachability](761.md#t09)

### [加练 · Practice](practice-20.md)

[M113　破同分规则 · Tiebreak hierarchy](practice-20.md#m113)

[M114　轮空 · Bye](practice-20.md#m114)

[M115　越位位置 · Offside position](practice-20.md#m115)

[M116　净用时 · Elapsed time](practice-20.md#m116)

[M117　配对历史 · Pairing history](practice-20.md#m117)

[M118　距离对齐 · Distance alignment](practice-20.md#m118)

<a id="g21"></a>

## 21　商业机制、采购与履约 · Commerce, procurement and fulfillment

### [762　从平台到账金额反查每笔订单 · Rebuild marketplace payouts](762.md)

[订单原额 · Gross order amount](762.md#t01)　/　[结算批次 · Settlement batch](762.md#t02)　/　[净到账 · Net payout](762.md#t03)　/　[拆分入账 · Split payout](762.md#t04)　/　[合并入账 · Bundled deposit](762.md#t05)　/　[分摊桥表 · Allocation bridge](762.md#t06)　/　[冲正 · Reversal](762.md#t07)　/　[在途差 · Timing difference](762.md#t08)　/　[未匹配余额 · Unmatched balance](762.md#t09)

### [763　分段计价与整单跳档 · Compare graduated and all-unit pricing](763.md)

[计费单位 · Billing unit](763.md#t01)　/　[含端点区间 · Inclusive bound](763.md#t02)　/　[分段累进 · Graduated pricing](763.md#t03)　/　[整单换档 · Volume pricing](763.md#t04)　/　[基础费 · Base fee](763.md#t05)　/　[最低消费 · Minimum charge](763.md#t06)　/　[边际总价差 · Incremental cost](763.md#t07)　/　[平均单价 · Average unit price](763.md#t08)　/　[断点测试 · Breakpoint test](763.md#t09)

### [764　可承诺量与多订单抢库存 · Explain available-to-promise quantities](764.md)

[现有量 · On-hand stock](764.md#t01)　/　[锁定量 · Reserved quantity](764.md#t02)　/　[安全库存 · Safety stock](764.md#t03)　/　[计划到货 · Scheduled receipt](764.md#t04)　/　[未交需求 · Open demand](764.md#t05)　/　[可承诺量 · Available to promise](764.md#t06)　/　[预计可用余额 · Projected balance](764.md#t07)　/　[优先级分配 · Priority allocation](764.md#t08)　/　[重新承诺 · Re-promise](764.md#t09)

### [765　多品种切换的顺序成本 · Compare sequence-dependent changeovers](765.md)

[初始机型 · Initial setup](765.md#t01)　/　[加工时间 · Processing time](765.md#t02)　/　[换型矩阵 · Setup matrix](765.md#t03)　/　[非对称换型 · Asymmetric setup](765.md#t04)　/　[同类成组 · Family batching](765.md#t05)　/　[释放时间 · Release time](765.md#t06)　/　[完工时刻 · Completion time](765.md#t07)　/　[拖期 · Tardiness](765.md#t08)　/　[总完工跨度 · Makespan](765.md#t09)

### [766　断货时，实际销量漏掉了多少需求 · Estimate demand hidden by stockouts](766.md)

[可售窗口 · In-stock window](766.md#t01)　/　[存货耗尽 · Stockout](766.md#t02)　/　[需求删失 · Demand censoring](766.md#t03)　/　[丢失销售 · Lost sales](766.md#t04)　/　[延期交货 · Backorder](766.md#t05)　/　[替代购买 · Substitution](766.md#t06)　/　[参照时段 · Reference window](766.md#t07)　/　[暴露校正 · Exposure adjustment](766.md#t08)　/　[情景范围 · Scenario range](766.md#t09)

### [加练 · Practice](practice-21.md)

[M119　订货倍数 · Order multiple](practice-21.md#m119)

[M120　计费重量 · Chargeable weight](practice-21.md#m120)

[M121　套装分摊 · Bundle allocation](practice-21.md#m121)

[M122　成本动因 · Cost driver](practice-21.md#m122)

[M123　有效成交额 · Eligible sales](practice-21.md#m123)

[M124　免费期 · Free time](practice-21.md#m124)

<a id="g22"></a>

## 22　组织、激励与规则设计 · Organizations and incentives

### [767　目标达标了但结果变差了 · Find incentives to game a metric](767.md)

[代理指标 · Proxy metric](767.md#t01)　/　[目标替代 · Goal displacement](767.md#t02)　/　[挑选样本 · Cherry-picking](767.md#t03)　/　[分母漂移 · Denominator drift](767.md#t04)　/　[门槛扎堆 · Bunching](767.md#t05)　/　[跨期挪移 · Timing shift](767.md#t06)　/　[防护指标 · Guardrail metric](767.md#t07)　/　[独立抽查 · Independent audit sample](767.md#t08)

### [768　阶梯提成与跨月退单 · Trace tiered commissions across periods](768.md)

[计提基数 · Commission base](768.md#t01)　/　[业绩归属 · Sales credit](768.md#t02)　/　[业绩分拆 · Split credit](768.md#t03)　/　[达成率 · Attainment](768.md#t04)　/　[超额提成 · Accelerator](768.md#t05)　/　[追溯重算 · Retroactive tier](768.md#t06)　/　[退单追回 · Clawback](768.md#t07)　/　[跨档回落 · Tier fallback](768.md#t08)　/　[结算快照 · Statement snapshot](768.md#t09)

### [769　部门拆分合并后怎样比较历史业绩 · Reconcile reorganized reporting lines](769.md)

[组织层级 · Reporting hierarchy](769.md#t01)　/　[稳定标识 · Stable identifier](769.md#t02)　/　[生效区间 · Validity interval](769.md#t03)　/　[多对一合并 · Consolidation](769.md#t04)　/　[一对多拆分 · Split mapping](769.md#t05)　/　[分配权重 · Allocation weight](769.md#t06)　/　[历史重述 · Restatement](769.md#t07)　/　[同口径比较 · Like-for-like comparison](769.md#t08)　/　[总额守恒 · Reconciliation invariant](769.md#t09)

### [加练 · Practice](practice-22.md)

[M125　最终决策权 · Decision authority](practice-22.md#m125)

[M126　行为锚点 · Behavioral anchor](practice-22.md#m126)

[M127　关键路径 · Critical path](practice-22.md#m127)

[M128　不利班次负担 · Unpopular shift load](practice-22.md#m128)

[M129　评分一致性 · Inter-rater agreement](practice-22.md#m129)

<a id="g23"></a>

## 23　公共服务、空间与集体选择 · Public services, space and collective choices

### [770　名额按比例分给各组 · Apportion integer seats across groups](770.md)

[席位总数 · House size](770.md#t01)　/　[标准除数 · Standard divisor](770.md#t02)　/　[理想配额 · Exact quota](770.md#t03)　/　[下配额 · Lower quota](770.md#t04)　/　[上配额 · Upper quota](770.md#t05)　/　[小数余数 · Fractional remainder](770.md#t06)　/　[最大余数法 · Largest remainder](770.md#t07)　/　[最高平均数法 · Highest averages](770.md#t08)　/　[同余裁决 · Tie resolution](770.md#t09)　/　[阿拉巴马悖论 · Alabama paradox](770.md#t10)

### [771　模拟政策中门槛附近的待遇变化 · Trace eligibility cliffs in a mock policy](771.md)

[资格条件 · Eligibility condition](771.md#t01)　/　[计入基数 · Countable base](771.md#t02)　/　[豁免额 · Disregard](771.md#t03)　/　[硬门槛 · Hard cutoff](771.md#t04)　/　[逐步递减 · Taper](771.md#t05)　/　[待遇悬崖 · Benefit cliff](771.md#t06)　/　[净资源变化 · Net resource change](771.md#t07)　/　[多项叠加 · Program interaction](771.md#t08)

### [772　公交间隔相同为何等得更久 · Explain unequal transit waits](772.md)

[发车间隔 · Headway](772.md#t01)　/　[车辆串车 · Bunching](772.md#t02)　/　[等间隔服务 · Regular service](772.md#t03)　/　[随机到站 · Random arrival](772.md#t04)　/　[长度偏倚 · Length bias](772.md#t05)　/　[条件等待 · Conditional wait](772.md#t06)　/　[车次平均 · Mean headway](772.md#t07)　/　[乘客平均等待 · Passenger mean wait](772.md#t08)　/　[超额等待 · Excess wait](772.md#t09)

### [加练 · Practice](practice-23.md)

[M130　最低保障 · Minimum allocation](practice-23.md#m130)

[M131　材料复用 · Document reuse](practice-23.md#m131)

[M132　绕行系数 · Circuity ratio](practice-23.md#m132)

[M133　邻接矩阵 · Adjacency matrix](practice-23.md#m133)

[M134　剖切方向 · Section direction](practice-23.md#m134)

[M135　耗尽选票 · Exhausted ballot](practice-23.md#m135)

[M136　首次使用路径 · First-use path](practice-23.md#m136)

<a id="g24"></a>

## 24　无障碍、家庭沟通与自主选择 · Accessibility and personal agency

### [773　数学公式怎样朗读才不歧义 · Read formulas aloud without ambiguity](773.md)

[作用域 · Scope](773.md#t01)　/　[分子 · Numerator](773.md#t02)　/　[分母 · Denominator](773.md#t03)　/　[嵌套分式 · Nested fraction](773.md#t04)　/　[根号范围 · Radicand](773.md#t05)　/　[指数范围 · Exponent scope](773.md#t06)　/　[下标 · Subscript](773.md#t07)　/　[结束标记 · End cue](773.md#t08)　/　[回读重建 · Round trip](773.md#t09)

### [774　动态页面该什么时候播报 · Prioritize screen-reader announcements](774.md)

[动态区域 · Live region](774.md#t01)　/　[礼貌播报 · Polite announcement](774.md#t02)　/　[即时播报 · Assertive announcement](774.md#t03)　/　[状态角色 · Status role](774.md#t04)　/　[警报角色 · Alert role](774.md#t05)　/　[整体播报 · Atomic update](774.md#t06)　/　[忙碌状态 · Busy state](774.md#t07)　/　[防抖 · Debounce](774.md#t08)　/　[焦点管理 · Focus management](774.md#t09)　/　[重复抑制 · Deduplication](774.md#t10)

### [775　本人意愿、家属转述和现场观察 · Separate a person’s wishes from proxy reports](775.md)

[本人原话 · First-person statement](775.md#t01)　/　[转述 · Proxy report](775.md#t02)　/　[可观察行为 · Observable behavior](775.md#t03)　/　[来源标记 · Source attribution](775.md#t04)　/　[意愿冲突 · Preference conflict](775.md#t05)　/　[未表态 · Unexpressed preference](775.md#t06)　/　[支持性沟通 · Communication support](775.md#t07)　/　[中性确认 · Neutral check-back](775.md#t08)

### [加练 · Practice](practice-24.md)

[M137　扫描步数 · Scan steps](practice-24.md#m137)

[M138　字幕避让 · Caption placement](practice-24.md#m138)

[M139　逐项确认 · Item confirmation](practice-24.md#m139)

[M140　感官预告 · Sensory preview](practice-24.md#m140)

[M141　渠道偏好 · Channel preference](practice-24.md#m141)

[M142　环境预演 · Environment rehearsal](practice-24.md#m142)

[M143　信息核对 · Record reconciliation](practice-24.md#m143)

<a id="g25"></a>

## 25　媒体、传播和受众反馈 · Media and audience feedback

### [776　广告里到底接触了多少不同的人 · Bound unique audience reach](776.md)

[曝光次数 · Impressions](776.md#t01)　/　[独立触达 · Unique reach](776.md#t02)　/　[平均频次 · Average frequency](776.md#t03)　/　[重合受众 · Audience overlap](776.md#t04)　/　[容斥原理 · Inclusion-exclusion](776.md#t05)　/　[三重交集 · Triple overlap](776.md#t06)　/　[触达下界 · Reach lower bound](776.md#t07)　/　[触达上界 · Reach upper bound](776.md#t08)　/　[身份单位 · Identity unit](776.md#t09)

### [777　评论串里的引用、反讽和立场 · Trace stance in nested comments](777.md)

[回复边 · Reply link](777.md#t01)　/　[引文边界 · Quote span](777.md#t02)　/　[观点持有者 · Stance holder](777.md#t03)　/　[评价对象 · Stance target](777.md#t04)　/　[局部赞同 · Partial agreement](777.md#t05)　/　[反讽线索 · Irony cue](777.md#t06)　/　[否定范围 · Negation scope](777.md#t07)　/　[多解标注 · Ambiguous label](777.md#t08)

### [加练 · Practice](practice-25.md)

[M144　更正记录 · Correction log](practice-25.md#m144)

[M145　留存拐点 · Retention shift](practice-25.md#m145)

[M146　渠道蚕食 · Cannibalization](practice-25.md#m146)

[M147　自然频数 · Natural frequencies](practice-25.md#m147)

[M148　信源去重 · Source deduplication](practice-25.md#m148)

[M149　随机分流 · Random assignment](practice-25.md#m149)

<a id="g26"></a>

## 26　AI 输出的可靠性与检索质量 · AI answer reliability and retrieval

### [778　多个 AI 同意是否因为共用同一份材料 · Detect correlated model agreement](778.md)

[原始来源 · Primary source](778.md#t01)　/　[转引 · Secondary citation](778.md#t02)　/　[证据图 · Evidence graph](778.md#t03)　/　[共享上游 · Common origin](778.md#t04)　/　[循环引用 · Circular citation](778.md#t05)　/　[证据独立性 · Evidence independence](778.md#t06)　/　[移除检验 · Leave-one-source-out](778.md#t07)　/　[反驳证据 · Counterevidence](778.md#t08)

### [加练 · Practice](practice-26.md)

[M150　引用覆盖 · Citation coverage](practice-26.md#m150)

[M151　检索归因 · Retrieval diagnosis](practice-26.md#m151)

[M152　召回率 · Recall](practice-26.md#m152)

[M153　标注分歧 · Annotation disagreement](practice-26.md#m153)

[M154　过程合规 · Process compliance](practice-26.md#m154)

[M155　判定阈值 · Decision threshold](practice-26.md#m155)

[M156　执行边界 · Action boundary](practice-26.md#m156)

[M157　测试污染 · Test contamination](practice-26.md#m157)

[M158　跨模型迁移 · Prompt portability](practice-26.md#m158)

<a id="g27"></a>

## 27　印前、出版与实体制品 · Print production and physical editions

### [779　折帖与拼版页序 · Impose a folded booklet](779.md)

[成品页 · Finished page](779.md#t01)　/　[书帖 · Signature](779.md#t02)　/　[对折 · Half fold](779.md#t03)　/　[拼版 · Imposition](779.md#t04)　/　[正反套准 · Duplex registration](779.md#t05)　/　[翻转边 · Flip edge](779.md#t06)　/　[骑马订 · Saddle stitching](779.md#t07)　/　[爬移 · Creep](779.md#t08)　/　[补白页 · Padding page](779.md#t09)　/　[折样校验 · Folding dummy](779.md#t10)

### [780　透明包装在不同底色上的可读性 · Predict transparent-label contrast](780.md)

[透明基材 · Clear substrate](780.md#t01)　/　[底色透映 · Show-through](780.md#t02)　/　[白墨打底 · White underprint](780.md#t03)　/　[镂空 · Knockout](780.md#t04)　/　[叠印 · Overprint](780.md#t05)　/　[缩边 · Choke](780.md#t06)　/　[套印偏差 · Misregistration](780.md#t07)　/　[反白字 · Reversed type](780.md#t08)　/　[实物打样 · Physical proof](780.md#t09)

### [加练 · Practice](practice-27.md)

[M159　专色版 · Spot plate](practice-27.md#m159)

[M160　断行禁则 · Line-break restrictions](practice-27.md#m160)

[M161　字体回退 · Font fallback](practice-27.md#m161)

[M162　书脊厚度 · Spine width](practice-27.md#m162)

[M163　补漏白 · Trapping](practice-27.md#m163)

<a id="g28"></a>

## 28　地方文化、传统技艺与艺术表达 · Traditional arts and cultural interpretation

### [781　临摹差异还是碑帖版本差异 · Compare calligraphy exemplars](781.md)

[拓本 · Rubbing](781.md#t01)　/　[翻刻 · Recut edition](781.md#t02)　/　[底本 · Exemplar](781.md#t03)　/　[字口 · Cut edge](781.md#t04)　/　[泐损 · Surface loss](781.md#t05)　/　[墨色 · Ink density](781.md#t06)　/　[图像配准 · Image registration](781.md#t07)　/　[阈值化 · Thresholding](781.md#t08)　/　[疑缺标注 · Lacuna marking](781.md#t09)

### [782　山水长卷怎样按展开顺序读 · Read a handscroll in sequence](782.md)

[展阅方向 · Viewing direction](782.md#t01)　/　[可视窗口 · Viewing window](782.md#t02)　/　[视点游移 · Shifting viewpoint](782.md#t03)　/　[段落转场 · Scene transition](782.md#t04)　/　[留白 · Negative space](782.md#t05)　/　[同图异时 · Continuous narrative](782.md#t06)　/　[重复母题 · Recurring motif](782.md#t07)　/　[遮展顺序 · Reveal sequence](782.md#t08)

### [783　题跋、印记与画心的关系 · Read colophons and collectors’ seals](783.md)

[画心 · Pictorial field](783.md#t01)　/　[引首 · Frontispiece](783.md#t02)　/　[题签 · Title slip](783.md#t03)　/　[题款 · Artist inscription](783.md#t04)　/　[题跋 · Colophon](783.md#t05)　/　[拖尾 · Trailing section](783.md#t06)　/　[鉴藏印 · Collector seal](783.md#t07)　/　[骑缝印 · Seam seal](783.md#t08)　/　[题录 · Catalog record](783.md#t09)

### [加练 · Practice](practice-28.md)

[M164　构件异名 · Regional naming](practice-28.md#m164)

[M165　舞台方位 · Stage orientation](practice-28.md#m165)

[M166　地方变体 · Local variant](practice-28.md#m166)

[M167　身段程式 · Codified movement](practice-28.md#m167)

[M168　默会知识 · Tacit knowledge](practice-28.md#m168)

<a id="g29"></a>

## 29　新型交互、设备与空间计算 · Sensors, devices and spatial interaction

### [784　手表抬腕识别与误唤醒 · Distinguish deliberate gestures from clutter](784.md)

[正例事件 · Positive event](784.md#t01)　/　[干扰动作 · Distractor movement](784.md#t02)　/　[判定窗口 · Decision window](784.md#t03)　/　[方向阈值 · Orientation threshold](784.md#t04)　/　[持续时长 · Dwell time](784.md#t05)　/　[误唤醒 · False wake](784.md#t06)　/　[漏识别 · Miss](784.md#t07)　/　[触发延迟 · Wake latency](784.md#t08)　/　[冷却期 · Cooldown](784.md#t09)　/　[分组复测 · Stratified retest](784.md#t10)

### [785　虚拟空间中看得到却够不到 · Compare reach across virtual viewpoints](785.md)

[眼高 · Eye height](785.md#t01)　/　[视野 · Field of view](785.md#t02)　/　[遮挡 · Occlusion](785.md#t03)　/　[肩部原点 · Shoulder origin](785.md#t04)　/　[舒适可达区 · Comfortable reach](785.md#t05)　/　[极限可达区 · Maximum reach](785.md#t06)　/　[动作净空 · Movement clearance](785.md#t07)　/　[替代交互 · Alternative input](785.md#t08)　/　[校准 · Calibration](785.md#t09)

### [786　机器人坐标中的“左边”是谁的左边 · Translate between coordinate frames](786.md)

[世界坐标系 · World frame](786.md#t01)　/　[机体坐标系 · Body frame](786.md#t02)　/　[相机坐标系 · Camera frame](786.md#t03)　/　[坐标原点 · Origin](786.md#t04)　/　[手性 · Handedness](786.md#t05)　/　[位姿 · Pose](786.md#t06)　/　[点与向量 · Point vs vector](786.md#t07)　/　[齐次变换 · Homogeneous transform](786.md#t08)　/　[变换链 · Transform chain](786.md#t09)　/　[逆变换 · Inverse transform](786.md#t10)　/　[回代误差 · Round-trip error](786.md#t11)

### [加练 · Practice](practice-29.md)

[M169　指令仲裁 · Command arbitration](practice-29.md#m169)

[M170　空间锚点 · Spatial anchor](practice-29.md#m170)

[M171　数据新鲜度 · Data freshness](practice-29.md#m171)

[M172　中断恢复 · Interruption recovery](practice-29.md#m172)

[M173　跨端接续 · Cross-device handoff](practice-29.md#m173)

<a id="g30"></a>

## 30　食物、风味与日常观察 · Food and sensory observation

### [787　同一款茶多次冲泡怎样比较 · Compare successive tea infusions](787.md)

[投茶量 · Leaf dose](787.md#t01)　/　[茶水比 · Leaf-water ratio](787.md#t02)　/　[泡次 · Infusion number](787.md#t03)　/　[入水温度 · Pour temperature](787.md#t04)　/　[浸泡时长 · Steep duration](787.md#t05)　/　[出汤时间 · Drain time](787.md#t06)　/　[残液 · Carryover](787.md#t07)　/　[叶底 · Spent leaves](787.md#t08)　/　[回甘 · Returning sweetness](787.md#t09)　/　[涩感 · Astringency](787.md#t10)

### [788　咖啡浓度与萃取率读数 · Read coffee strength and extraction](788.md)

[干粉量 · Dry dose](788.md#t01)　/　[注水量 · Brew water mass](788.md#t02)　/　[饮品质量 · Beverage mass](788.md#t03)　/　[总溶解固体比例 · TDS fraction](788.md#t04)　/　[溶解物质量 · Dissolved mass](788.md#t05)　/　[表观萃取率 · Apparent extraction yield](788.md#t06)　/　[冲煮比例 · Brew ratio](788.md#t07)　/　[旁路加水 · Bypass dilution](788.md#t08)　/　[折射读数 · Refractometer reading](788.md#t09)　/　[误差传递 · Error propagation](788.md#t10)

### [789　食物的脆、酥、韧怎么说清 · Build a texture vocabulary](789.md)

[初咬硬度 · First-bite hardness](789.md#t01)　/　[脆裂性 · Fracturability](789.md#t02)　/　[酥脆感 · Crispness](789.md#t03)　/　[黏附性 · Adhesiveness](789.md#t04)　/　[内聚性 · Cohesiveness](789.md#t05)　/　[弹性 · Springiness](789.md#t06)　/　[咀嚼性 · Chewiness](789.md#t07)　/　[颗粒感 · Graininess](789.md#t08)　/　[多汁性 · Juiciness](789.md#t09)　/　[残留感 · Residual mouthfeel](789.md#t10)　/　[强度锚点 · Intensity anchor](789.md#t11)　/　[喜好评分 · Hedonic rating](789.md#t12)

### [加练 · Practice](practice-30.md)

[M174　三角检验 · Triangle test](practice-30.md#m174)

[M175　菜名异义 · Dish-name variation](practice-30.md#m175)

[M176　倒排时间 · Backward scheduling](practice-30.md#m176)

[M177　功能替代 · Functional substitution](practice-30.md#m177)
