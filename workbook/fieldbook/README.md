# 674–789　从问题到提示词 · Prompt Menu

[首页 · Home](../../README.md)　/　[604–673](../guides/README.md)　/　[术语图解 · Terms](TERMS.md)　/　[旧课加练 · Practice](PRACTICE.md)　/　[离线选词 · Picker](README.md#picker)

**30 组任务，116 个新分区，1,133 张术语卡，另有 177 条旧课加练。** 先从自己想解决的问题开始。每张卡可以单独复制任一档提示词。<br>
**30 topic groups, 116 new lessons, 1,133 term cards and 177 exercises in earlier lessons.** Start with your task. Each level is a standalone prompt.

**试三道题 · Try three tasks**　[全选后又加了两行 · Select all](695.md#t07)　/　[镜框装得下这个倒影吗 · Mirror limits](706.md#t08)　/　[90% 命中，为什么只有 47.6% · Base rates](737.md#t09)

<a id="picker"></a>

## 离线选词器 · Offline picker

**[下载单文件 · Download picker.html](https://raw.githubusercontent.com/HmZ9874/prompt-menu/main/workbook/fieldbook/picker.html)**　用支持解压数据流的现代浏览器保存为 HTML 后打开，可离线搜索、看图、切换语言和级别、编辑与复制。<br>
Save the linked HTML and open it in a modern browser with DecompressionStream support. Search, diagrams, language and level switches, editing and copying work offline.

先把方括号换成自己的材料。图中箭头指示阅读顺序，双箭头用于对照，问号表示待核。例值只用来演示。多轮对话请在需要你作选择时暂停。<br>
Replace bracketed inputs. Arrows guide reading, double arrows compare and question marks flag checks. Keep illustrative values separate. Pause at user decisions in multi-turn tasks.

## 目录 · Topics

[01 越用越准的提示词 · Improving prompts by testing](#g01)　/　[02 日常购物、账单与消费选择 · Shopping, bills and everyday choices](#g02)　/　[03 家里那些容易说不清的事 · Practical household instructions](#g03)　/　[04 日历、旅行、场馆与票务 · Calendars, travel and seating](#g04)　/　[05 办公表格、文书与批量核对 · Office records and spreadsheets](#g05)　/　[06 会议、沟通与多人协作 · Meetings and collaborative decisions](#g06)　/　[07 网页、应用与数字交互 · Web and app interaction](#g07)　/　[08 程序行为与软件质量 · Software behavior and quality](#g08)　/　[09 画面、摄影与视觉制作 · Images and photographic judgment](#g09)　/　[10 视频、动画与声音细节 · Moving images and sound](#g10)　/　[11 文学实验、叙事与阅读玩法 · Narrative, language games and close reading](#g11)　/　[12 语言、文字与跨文化表达 · Language and script systems](#g12)　/　[13 历史、文献和物质文化 · Historical sources and material culture](#g13)　/　[14 手作、图案和制作说明 · Crafts and making instructions](#g14)　/　[15 学习、考试和课堂提问 · Learning and assessment](#g15)　/　[16 调查、统计与证据判断 · Survey design and quantitative evidence](#g16)　/　[17 数学、逻辑与可视化思考 · Mathematical and visual reasoning](#g17)　/　[18 工程读图、仪器和信号 · Engineering diagrams and signals](#g18)　/　[19 自然观察、天气和空间数据 · Earth observation and spatial data](#g19)　/　[20 体育、比赛与益智游戏 · Sports, tournaments and puzzles](#g20)　/　[21 商业机制、采购与履约 · Commerce, procurement and fulfillment](#g21)　/　[22 组织、激励与规则设计 · Organizations and incentives](#g22)　/　[23 公共服务、空间与集体选择 · Public services, space and collective choices](#g23)　/　[24 无障碍、家庭沟通与自主选择 · Accessibility and personal agency](#g24)　/　[25 媒体、传播和受众反馈 · Media and audience feedback](#g25)　/　[26 AI 输出的可靠性与检索质量 · AI answer reliability and retrieval](#g26)　/　[27 印前、出版与实体制品 · Print production and physical editions](#g27)　/　[28 地方文化、传统技艺与艺术表达 · Traditional arts and cultural interpretation](#g28)　/　[29 新型交互、设备与空间计算 · Sensors, devices and spatial interaction](#g29)　/　[30 食物、风味与日常观察 · Food and sensory observation](#g30)

<a id="g01"></a>

## 01　越用越准的提示词 · Improving prompts by testing

**[674　从正反例找出隐含规则 · Infer a hidden rule from examples](674.md)**　·　12 张卡 / cards<br>
从好坏样例推导规则，再用新例子排除歧义 · Candidate rules and a test that separates them

**[675　给提示词找最短有效版本 · Trim a prompt without losing behavior](675.md)**　·　10 张卡 / cards<br>
按句子删改并记录哪些要求不可删 · A clause-by-clause removal test

**[676　没有标准答案时怎么验收 · Test output invariants without an answer key](676.md)**　·　10 张卡 / cards<br>
没有参考答案时，先约定改输入后哪些结果不应变 · Expected invariants and violations under input changes

**[677　输出字数、字符数和字节数同时受限 · Fit multiple hard output limits](677.md)**　·　10 张卡 / cards<br>
同时满足多种长度限制并列明删减次序 · A constrained draft with a prioritized cut list

**[678　长上下文里有没有漏读中段 · Check coverage across a long context](678.md)**　·　10 张卡 / cards<br>
换段落顺序，测试重要信息放在中间是否被遗漏 · A coverage check before and after reordering

**[679　让 AI 学会什么时候不答 · Set an answer-or-abstain rule](679.md)**　·　10 张卡 / cards<br>
用错答和漏答的不同代价确定何时先核实 · Answer, verify and abstain decisions by cost

[加练 5 条 · 5 related exercises](practice-01.md)　/　[↑](#picker)

<a id="g02"></a>

## 02　日常购物、账单与消费选择 · Shopping, bills and everyday choices

**[680　套餐结转和到期扣减 · Trace expiring service allowances](680.md)**　·　9 张卡 / cards<br>
按批次重放课时包、流量包的扣减顺序 · An allowance ledger by batch and expiry

**[681　预授权、实扣和退款怎样对账 · Reconstruct temporary holds and refunds](681.md)**　·　10 张卡 / cards<br>
沿流水还原临时冻结、撤销和实际付款 · A timeline separating holds from settled spending

[加练 8 条 · 8 related exercises](practice-02.md)　/　[↑](#picker)

<a id="g03"></a>

## 03　家里那些容易说不清的事 · Practical household instructions

**[682　从散乱零件反查说明书步骤 · Reconcile loose parts with assembly drawings](682.md)**　·　9 张卡 / cards<br>
对照说明书，用剩余零件倒查省略的步骤 · A parts balance with missing views to request

**[683　没标日期的老照片怎样排序 · Sequence undated photographs](683.md)**　·　9 张卡 / cards<br>
利用已知日期给没标时间的照片限定区间 · Bounded photo dates and alternative sequences

[加练 8 条 · 8 related exercises](practice-03.md)　/　[↑](#picker)

<a id="g04"></a>

## 04　日历、旅行、场馆与票务 · Calendars, travel and seating

**[684　周期事件只改一次还是全部改 · Edit recurring events without losing exceptions](684.md)**　·　11 张卡 / cards<br>
保留单独挪过或取消过的场次，再改循环日程 · A preview of series edits and exceptions

**[685　跨日界线与在途天数 · Rebuild dates across the date line](685.md)**　·　9 张卡 / cards<br>
分开算实际飞行时长、当地日历天和入住夜数 · Elapsed time, local calendar days and hotel nights

**[686　选座时怎样权衡视线、遮挡和连座 · Compare sightlines and adjacent seats](686.md)**　·　9 张卡 / cards<br>
先查视线和遮挡，再给出能坐在一起的座位 · Adjacent-seat options with sightline checks

**[687　通票、预约时段与重复入场 · Compare pass validity and timed entry](687.md)**　·　9 张卡 / cards<br>
按激活时点和再入场规则逐站验证通票 · Pass eligibility and reservations at each stop

[加练 4 条 · 4 related exercises](practice-04.md)　/　[↑](#picker)

<a id="g05"></a>

## 05　办公表格、文书与批量核对 · Office records and spreadsheets

**[688　正文、附表和脚注谁限定了谁 · Propagate footnote exceptions](688.md)**　·　8 张卡 / cards<br>
把脚注、星号和例外条件准确挂回受影响的内容 · A note-to-scope map with affected conclusions

**[689　文件改版后旧页码怎么找 · Map page references across editions](689.md)**　·　10 张卡 / cards<br>
跨版本定位旧批注，处理段落拆分、移动和删除 · A page and annotation crosswalk across editions

[加练 8 条 · 8 related exercises](practice-05.md)　/　[↑](#picker)

<a id="g06"></a>

## 06　会议、沟通与多人协作 · Meetings and collaborative decisions

**[690　公共讨论里谁还没被听见 · Audit participation in a discussion](690.md)**　·　9 张卡 / cards<br>
分开发言多少与建议是否得到回应 · Turn counts, idea uptake and targeted invitations

**[691　多议题交换条件怎么写 · Trade off several negotiation issues](691.md)**　·　9 张卡 / cards<br>
为不同优先级的人设计几套总价值接近的交换方案 · Equivalent offer packages with private trade-offs

**[692　匿名征询怎样逐轮收敛 · Run anonymous multi-round elicitation](692.md)**　·　10 张卡 / cards<br>
汇总匿名多轮意见，同时保留少数派理由 · Round-by-round consensus and dissent

[加练 6 条 · 6 related exercises](practice-06.md)　/　[↑](#picker)

<a id="g07"></a>

## 07　网页、应用与数字交互 · Web and app interaction

**[693　很长的表单改答案后怎么办 · Handle changed answers in branching forms](693.md)**　·　12 张卡 / cards<br>
改早期答案后，逐字段决定保留、清空还是隐藏 · Field behavior after a branching answer changes

**[694　从分享链接进来，返回会去哪 · Trace deep links and back navigation](694.md)**　·　11 张卡 / cards<br>
比较从站外、应用内和换账号进入时的返回路线 · Back paths for three entry states

**[695　跨页全选和批量排除 · Specify selection across paginated results](695.md)**　·　10 张卡 / cards<br>
写清全选范围，核对筛选变化后的实际执行对象 · Selection scope and resulting record counts

**[696　多端通知何时合并或过期 · Group and expire cross-device notifications](696.md)**　·　10 张卡 / cards<br>
合并手机与电脑上的重复提醒，阻止过期状态覆盖新消息 · A cross-device notification ordering policy

**[697　拖拽排序中目标位置怎么定义 · Define reorder destinations](697.md)**　·　11 张卡 / cards<br>
明确拖到前面、后面和里面的差别，补键盘操作 · Insertion targets, indices and keyboard equivalents

**[698　搜索筛选里的数字代表什么 · Define faceted search counts](698.md)**　·　10 张卡 / cards<br>
定义每个筛选项的数字是当前数量还是点选后数量 · Current versus prospective filter counts

[加练 5 条 · 5 related exercises](practice-07.md)　/　[↑](#picker)

<a id="g08"></a>

## 08　程序行为与软件质量 · Software behavior and quality

**[699　有太多组合怎么选测试用例 · Select pairwise test cases](699.md)**　·　10 张卡 / cards<br>
用尽量少的案例覆盖所有可行参数对 · A pair-coverage grid and missing combinations

**[700　怎样判断测试真的能抓错 · Check tests with deliberate small changes](700.md)**　·　10 张卡 / cards<br>
主动给玩具程序制造小错，检查测试能否发现 · A test-to-change detection matrix

**[701　同时修改同一笔记录 · Trace concurrent record edits](701.md)**　·　11 张卡 / cards<br>
交错重放两个人的读写，解释修改如何被覆盖 · A concurrent edit trace and retry points

**[702　缓存为什么还显示旧内容 · Track stale content across caches](702.md)**　·　12 张卡 / cards<br>
沿着各层版本追查最先读到旧值的位置 · A stale-read timeline across cache layers

**[703　多步操作只成功一半，怎样撤回影响 · Plan compensation for partial success](703.md)**　·　10 张卡 / cards<br>
分步说明部分成功后的补偿、不可逆影响和复核 · A recovery plan for partially completed operations

**[704　同一表情为什么算几个字符 · Explain Unicode text boundaries](704.md)**　·　11 张卡 / cards<br>
拆分可见字符、码点和字节，测试截断和退格 · Grapheme, code point and byte boundaries

[加练 6 条 · 6 related exercises](practice-08.md)　/　[↑](#picker)

<a id="g09"></a>

## 09　画面、摄影与视觉制作 · Images and photographic judgment

**[705　透视错觉怎样只在一个观察点成立 · Design a forced-perspective illusion](705.md)**　·　11 张卡 / cards<br>
从固定观看点反推地面图案该怎样变形 · A viewpoint-to-floor projection check

**[706　镜面里应该出现什么 · Check reflected geometry](706.md)**　·　12 张卡 / cards<br>
通过镜面和视线核对哪些物体应该出现在反射里 · A geometry-based reflection visibility map

**[707　滚动快门和屏幕条纹 · Separate rolling shutter and display banding](707.md)**　·　10 张卡 / cards<br>
用对照补拍区分几何歪斜和明暗横纹 · Retakes that distinguish skew and banding

**[708　双眼立体图怎样检查深度 · Read a stereo pair](708.md)**　·　11 张卡 / cards<br>
用左右眼对应点判断景深顺序和错位 · A stereo correspondence and depth-order check

**[709　怎样生成一对只有指定差异的图 · Specify a controlled spot-the-difference pair](709.md)**　·　10 张卡 / cards<br>
一次指定若干故意差异，检查其余区域有没有意外改变 · Paired prompts with an allowed-difference checklist

[加练 4 条 · 4 related exercises](practice-09.md)　/　[↑](#picker)

<a id="g10"></a>

## 10　视频、动画与声音细节 · Moving images and sound

**[710　变帧率素材和时间码换算 · Translate frame indices and timecodes](710.md)**　·　11 张卡 / cards<br>
用真实时间戳对齐素材帧、时间线和交付时间码 · A source-frame to delivery-timecode map

**[711　剪辑改版后怎样迁移字幕和批注 · Conform notes to a revised cut](711.md)**　·　10 张卡 / cards<br>
移动或复用镜头后重定向旧字幕和批注 · A remapped cue list with ambiguous matches

**[712　多支麦克风叠在一起为何变薄 · Check cancellations across microphones](712.md)**　·　10 张卡 / cards<br>
分轨试听以区分时间偏移和极性反转 · A track comparison for timing and polarity

**[713　日期、型号、价格和网址应该怎样读 · Write pronunciation rules for text-to-speech](713.md)**　·　11 张卡 / cards<br>
同一段文字分别为屏幕显示和语音朗读改写 · Parallel display and spoken forms

[加练 6 条 · 6 related exercises](practice-10.md)　/　[↑](#picker)

<a id="g11"></a>

## 11　文学实验、叙事与阅读玩法 · Narrative, language games and close reading

**[714　时间循环和记忆继承 · Trace a time-loop story](714.md)**　·　9 张卡 / cards<br>
追踪每一轮保留的记忆、重置的物品与后续影响 · A state ledger for narrative loops

**[715　受限写作的机械校验 · Verify constrained writing](715.md)**　·　9 张卡 / cards<br>
按字逐行核对禁字、藏头和长度，修订后再验证 · A line-by-line constraint report

**[716　回文、倒读与双向成篇 · Write and check reversible text](716.md)**　·　8 张卡 / cards<br>
指定倒读单位，分别验形式和语义 · Aligned forward and reverse readings

**[717　拼贴诗和删减写作 · Compose by selecting from a source](717.md)**　·　9 张卡 / cards<br>
限定原文词序并反查每个保留字词的出处 · A source-position map for selected words

[加练 6 条 · 6 related exercises](practice-11.md)　/　[↑](#picker)

<a id="g12"></a>

## 12　语言、文字与跨文化表达 · Language and script systems

**[718　省掉主语后，到底是谁做的 · Resolve omitted subjects across sentences](718.md)**　·　9 张卡 / cards<br>
区分省略主语的候选对象，译文保留不确定性 · Possible agents with evidence and translation options

**[719　双关语跨语言怎么留住笑点 · Translate puns under competing constraints](719.md)**　·　10 张卡 / cards<br>
拆解双关的两层意思并比较三种译法的损失 · Three pun translations with trade-offs

**[720　语言接触与句内切换 · Annotate code-switching](720.md)**　·　9 张卡 / cards<br>
标语言切换点，分开借词、引语和换人说话 · A multilingual transcript with switch types

**[721　人名音译与多套拼写 · Reconcile name transliterations](721.md)**　·　9 张卡 / cards<br>
统一首选署名和可检索别名，避免误并同名者 · A name-variant table with identity cautions

**[722　听错词还是切错了词界 · Diagnose misheard word boundaries](722.md)**　·　10 张卡 / cards<br>
定位听错音和切错词的位置，设计辨听练习 · Two segmentations and a listening check

[加练 6 条 · 6 related exercises](practice-12.md)　/　[↑](#picker)

<a id="g13"></a>

## 13　历史、文献和物质文化 · Historical sources and material culture

**[723　古籍断句与标点改义 · Compare punctuation in unmarked texts](723.md)**　·　9 张卡 / cards<br>
对照两种断句，解释意义和说话人如何改变 · Parallel punctuation and meaning changes

**[724　同名的旧单位在不同时代差多少 · Interpret historical measures](724.md)**　·　9 张卡 / cards<br>
把同名古单位按地区、年代和来源分开换算 · A historical conversion range by source

**[725　拓片和碑刻缺字怎么标 · Transcribe damaged inscriptions](725.md)**　·　10 张卡 / cards<br>
区分原字、残笔、缺字与后人补字 · A line-indexed diplomatic transcription

**[726　古籍抄本的书页次序 · Reconstruct leaf order](726.md)**　·　10 张卡 / cards<br>
用页码、版心和装订痕迹区分缺叶、错序与重扫 · Alternative leaf orders and physical evidence

**[727　行政区划改变后怎样比较统计数 · Compare records across changing boundaries](727.md)**　·　10 张卡 / cards<br>
让两期数据回到可比地域，拆分区划影响和实际变化 · A boundary crosswalk and comparable totals

[加练 4 条 · 4 related exercises](practice-13.md)　/　[↑](#picker)

<a id="g14"></a>

## 14　手作、图案和制作说明 · Crafts and making instructions

**[728　十字绣图纸和布目换算 · Size a cross-stitch chart](728.md)**　·　9 张卡 / cards<br>
把格数转换成绣面、布料与装框尺寸 · Design, fabric and frame dimensions

**[729　装饰绳结的穿越顺序 · Trace decorative knots](729.md)**　·　9 张卡 / cards<br>
沿线头记录上穿、下穿、走向与镜像 · A crossing sequence for each strand

**[730　板材排样与纹理方向 · Nest pieces on sheet stock](730.md)**　·　10 张卡 / cards<br>
在纹向、切缝和尺寸限制下比较两版排样 · Two cutting layouts with reusable waste

**[731　印章反字与钤印效果 · Trace seal reversal and ink coverage](731.md)**　·　10 张卡 / cards<br>
检查反字、阴阳文和实际印痕的对应关系 · A seal-to-impression comparison

[加练 7 条 · 7 related exercises](practice-14.md)　/　[↑](#picker)

<a id="g15"></a>

## 15　学习、考试和课堂提问 · Learning and assessment

**[732　两份难度不同的试卷怎样比较 · Compare test forms with shared anchors](732.md)**　·　10 张卡 / cards<br>
通过共同题判断不同试卷能否直接比较 · Anchor items and limits on score conversion

[加练 9 条 · 9 related exercises](practice-15.md)　/　[↑](#picker)

<a id="g16"></a>

## 16　调查、统计与证据判断 · Survey design and quantitative evidence

**[733　多次偷看结果会怎样 · Review early stopping in experiments](733.md)**　·　10 张卡 / cards<br>
追查何时看过结果、何时决定停止试验 · Planned versus result-driven stopping decisions

**[734　样本回收偏了怎样加权 · Reweight an unbalanced survey](734.md)**　·　11 张卡 / cards<br>
对照目标人群重算权重，指出哪些空白补不了 · Stratum weights, empty cells and residual bias

**[735　两个方案差不多，能说等效吗 · Distinguish equivalence from inconclusive results](735.md)**　·　9 张卡 / cards<br>
用预设容许差区分等效与证据不足 · An interval compared with equivalence bounds

**[736　时间序列的拐点是真变化吗 · Investigate change points](736.md)**　·　10 张卡 / cards<br>
对照采集日志，区分真实转折和口径变化 · A change-point review against data definitions

**[737　基础比例怎样改变对检测结果的理解 · Update a belief with new evidence](737.md)**　·　10 张卡 / cards<br>
用人数或件数解释基础比例如何改变判断 · A natural-frequency tree for conditional probability

[加练 7 条 · 7 related exercises](practice-16.md)　/　[↑](#picker)

<a id="g17"></a>

## 17　数学、逻辑与可视化思考 · Mathematical and visual reasoning

**[738　“每人有一个”和“有一个适合所有人”差在哪 · Make quantifier scope explicit](738.md)**　·　10 张卡 / cards<br>
对调“每个”和“有一个”，画能区分二者的反例 · A counterexample to a quantifier swap

**[739　递推关系和边界条件 · Build a recurrence from a counting story](739.md)**　·　9 张卡 / cards<br>
从最后一步推导递推关系，并手算最小几例 · A recurrence with checked base cases

**[740　展开图能否折回指定立体 · Check a solid’s net](740.md)**　·　10 张卡 / cards<br>
用面编号验证折叠后的邻接、重叠和朝向 · A face adjacency and orientation map

**[741　矩阵变换的顺序怎么画 · Visualize ordered transformations](741.md)**　·　10 张卡 / cards<br>
用同一组顶点演示先旋转和先平移的差别 · Two transformation orders on one grid

**[742　固定其他变量与沿路径变化 · Compare partial and along-path change](742.md)**　·　10 张卡 / cards<br>
比较只改一个变量与沿一条路径同时改变多个变量时的坡度 · A slice slope versus a path slope

**[743　不停切换状态最终会怎样 · Trace a Markov model](743.md)**　·　11 张卡 / cards<br>
从不同初始状态逐轮推演概率分布 · State distributions over successive steps

[加练 4 条 · 4 related exercises](practice-17.md)　/　[↑](#picker)

<a id="g18"></a>

## 18　工程读图、仪器和信号 · Engineering diagrams and signals

**[744　三视图之间怎样互相验证 · Reconcile orthographic views](744.md)**　·　12 张卡 / cards<br>
在三个正投影视图间追踪同一尺寸和隐藏结构 · Aligned orthographic views and hidden features

**[745　视频里轮子为什么倒转 · Explain sampling and aliasing](745.md)**　·　9 张卡 / cards<br>
先推演相邻采样画面，再判断视运动与真实方向 · Frame samples under competing rotation speeds

**[746　如何读时频图 · Read a spectrogram](746.md)**　·　10 张卡 / cards<br>
比较时频图两种窗口各自能分辨的细节 · A time and frequency resolution comparison

**[747　自动控制的阶跃响应 · Compare simulated step responses](747.md)**　·　10 张卡 / cards<br>
用统一容许带比较超调、稳定时间和最终偏差 · Annotated simulated response curves

**[748　应力应变图的读法 · Read stress–strain plots](748.md)**　·　10 张卡 / cards<br>
分别读材料曲线的斜率、屈服、峰值和断点 · Labeled material curves and comparison limits

**[749　热力学循环的状态路径 · Explain thermodynamic diagrams](749.md)**　·　11 张卡 / cards<br>
用路径箭头、闭合区域和符号约定解释循环 · A signed cycle diagram with state and path labels

**[750　齿轮组的转向与速比 · Trace a gear train](750.md)**　·　10 张卡 / cards<br>
逐对核对齿轮转向、同轴关系和转速比 · A gear-by-gear direction and ratio trace

**[751　超量程、低于检出限与真实零值 · Interpret readings beyond instrument limits](751.md)**　·　10 张卡 / cards<br>
区分测到零、测不到、超出量程和没有数据 · A measurement status table with valid bounds

[加练 3 条 · 3 related exercises](practice-18.md)　/　[↑](#picker)

<a id="g19"></a>

## 19　自然观察、天气和空间数据 · Earth observation and spatial data

**[752　天气雷达里移动还是增强 · Track changes across radar images](752.md)**　·　10 张卡 / cards<br>
从连续雷达图分开读位置、范围和强度 · Separate radar motion, area and intensity

**[753　分区改变后地图结论为什么反转 · Check scale dependence in maps](753.md)**　·　10 张卡 / cards<br>
换网格和边界，检查地图排名是否稳健 · A sensitivity comparison for mapped rankings

**[754　星图上的方向为何与目镜相反 · Map sky charts to eyepiece views](754.md)**　·　9 张卡 / cards<br>
用参照星点判断需要旋转、镜像还是二者都做 · An orientation match for sky images

**[755　亮度曲线里的周期是真的吗 · Compare candidate periods in light curves](755.md)**　·　11 张卡 / cards<br>
用不同周期重排同一组观测，查时间空档造成的假象 · Alternative period folds and sampling gaps

**[756　如何记录宠物行为才方便别人复核 · Build a behavioral observation codebook](756.md)**　·　10 张卡 / cards<br>
把可见行为定义成不同人能重复标记的观察记录 · A behavior codebook and two sampling plans

[加练 6 条 · 6 related exercises](practice-19.md)　/　[↑](#picker)

<a id="g20"></a>

## 20　体育、比赛与益智游戏 · Sports, tournaments and puzzles

**[757　排球轮转和发球时的位置核对 · Trace volleyball rotations](757.md)**　·　10 张卡 / cards<br>
分开核对发球瞬间站位和发球后的跑动 · Rotation and positioning at service contact

**[758　围棋提子、劫与既往局面 · Check Go positions with move history](758.md)**　·　10 张卡 / cards<br>
根据已有棋谱判断提子和重复局面限制 · A Go move trace and unresolved history

**[759　国际象棋特殊行棋权利 · Recover chess rights from history](759.md)**　·　11 张卡 / cards<br>
区分棋盘摆放和仅靠历史才能确定的行棋权 · Visible chess position versus historical rights

**[760　卡牌触发与结算顺序 · Resolve simultaneous card effects](760.md)**　·　9 张卡 / cards<br>
逐步推演同时触发、替换和目标消失 · An ordered card-effect resolution trace

**[761　推箱子与不可逆死局 · Analyze irreversible puzzle states](761.md)**　·　9 张卡 / cards<br>
用可站位置和退路区分绕路与不可逆死局 · A spoiler-free deadlock check

[加练 6 条 · 6 related exercises](practice-20.md)　/　[↑](#picker)

<a id="g21"></a>

## 21　商业机制、采购与履约 · Commerce, procurement and fulfillment

**[762　从平台到账金额反查每笔订单 · Rebuild marketplace payouts](762.md)**　·　9 张卡 / cards<br>
追踪订单拆款、合款和跨期退款到实际入账 · An order-to-payout reconciliation

**[763　分段计价与整单跳档 · Compare graduated and all-unit pricing](763.md)**　·　9 张卡 / cards<br>
算每个门槛前后一件，检查是否整单换价 · A threshold-by-threshold price comparison

**[764　可承诺量与多订单抢库存 · Explain available-to-promise quantities](764.md)**　·　9 张卡 / cards<br>
扣除已承诺和锁定数量，再判断哪些交期会变 · Daily availability and affected order promises

**[765　多品种切换的顺序成本 · Compare sequence-dependent changeovers](765.md)**　·　9 张卡 / cards<br>
用有方向的换型时间比较订单先后 · Changeover costs by production sequence

**[766　断货时，实际销量漏掉了多少需求 · Estimate demand hidden by stockouts](766.md)**　·　9 张卡 / cards<br>
分开记录真实销量和因缺货看不到的需求 · Bounds on demand during stockouts

[加练 6 条 · 6 related exercises](practice-21.md)　/　[↑](#picker)

<a id="g22"></a>

## 22　组织、激励与规则设计 · Organizations and incentives

**[767　目标达标了但结果变差了 · Find incentives to game a metric](767.md)**　·　8 张卡 / cards<br>
找出只提高分数却伤害目标的激励漏洞 · A scorecard with counterproductive incentives

**[768　阶梯提成与跨月退单 · Trace tiered commissions across periods](768.md)**　·　9 张卡 / cards<br>
追踪跨档、分单、退单如何改变提成 · An adjustment ledger across payout periods

**[769　部门拆分合并后怎样比较历史业绩 · Reconcile reorganized reporting lines](769.md)**　·　9 张卡 / cards<br>
在部门拆并前后按两套结构重算历史指标 · Comparable trends under old and new structures

[加练 5 条 · 5 related exercises](practice-22.md)　/　[↑](#picker)

<a id="g23"></a>

## 23　公共服务、空间与集体选择 · Public services, space and collective choices

**[770　名额按比例分给各组 · Apportion integer seats across groups](770.md)**　·　10 张卡 / cards<br>
用相同总席位比较不同取整办法的最后一席归属 · An integer allocation with rounding and seat sensitivity

**[771　模拟政策中门槛附近的待遇变化 · Trace eligibility cliffs in a mock policy](771.md)**　·　8 张卡 / cards<br>
只改一个输入，观察多条模拟资格规则叠加后的跳变 · A mock eligibility and benefit comparison at thresholds

**[772　公交间隔相同为何等得更久 · Explain unequal transit waits](772.md)**　·　9 张卡 / cards<br>
比较按班次统计与按乘客经历统计的等待时间 · Headways versus passenger-weighted waits

[加练 7 条 · 7 related exercises](practice-23.md)　/　[↑](#picker)

<a id="g24"></a>

## 24　无障碍、家庭沟通与自主选择 · Accessibility and personal agency

**[773　数学公式怎样朗读才不歧义 · Read formulas aloud without ambiguity](773.md)**　·　9 张卡 / cards<br>
让别人能只靠朗读稿还原嵌套公式 · A spoken formula checked by reconstruction

**[774　动态页面该什么时候播报 · Prioritize screen-reader announcements](774.md)**　·　10 张卡 / cards<br>
规定哪些动态变化应立即播报、合并或等待 · A prioritized announcement sequence

**[775　本人意愿、家属转述和现场观察 · Separate a person’s wishes from proxy reports](775.md)**　·　8 张卡 / cards<br>
把本人原话和他人观察分栏，再向本人确认 · A source-labeled preference record

[加练 7 条 · 7 related exercises](practice-24.md)　/　[↑](#picker)

<a id="g25"></a>

## 25　媒体、传播和受众反馈 · Media and audience feedback

**[776　广告里到底接触了多少不同的人 · Bound unique audience reach](776.md)**　·　9 张卡 / cards<br>
按渠道重合情况推算独立受众的上下界 · Upper and lower bounds on unique reach

**[777　评论串里的引用、反讽和立场 · Trace stance in nested comments](777.md)**　·　8 张卡 / cards<br>
沿回复关系辨别引用、反讽和真实表态 · A reply tree with attributed stances

[加练 6 条 · 6 related exercises](practice-25.md)　/　[↑](#picker)

<a id="g26"></a>

## 26　AI 输出的可靠性与检索质量 · AI answer reliability and retrieval

**[778　多个 AI 同意是否因为共用同一份材料 · Detect correlated model agreement](778.md)**　·　8 张卡 / cards<br>
撤掉共同来源，检验多个模型的同意是否独立 · An agreement test after removing shared evidence

[加练 9 条 · 9 related exercises](practice-26.md)　/　[↑](#picker)

<a id="g27"></a>

## 27　印前、出版与实体制品 · Print production and physical editions

**[779　折帖与拼版页序 · Impose a folded booklet](779.md)**　·　10 张卡 / cards<br>
从装订方式反推印刷页序并模拟折回 · A front-and-back imposition map

**[780　透明包装在不同底色上的可读性 · Predict transparent-label contrast](780.md)**　·　9 张卡 / cards<br>
在不同内容物背景下核对透明标签可读性 · A background-by-background proof checklist

[加练 5 条 · 5 related exercises](practice-27.md)　/　[↑](#picker)

<a id="g28"></a>

## 28　地方文化、传统技艺与艺术表达 · Traditional arts and cultural interpretation

**[781　临摹差异还是碑帖版本差异 · Compare calligraphy exemplars](781.md)**　·　9 张卡 / cards<br>
区分书写特征与原帖磨损、翻刻和扫描偏差 · An exemplar comparison by type of difference

**[782　山水长卷怎样按展开顺序读 · Read a handscroll in sequence](782.md)**　·　8 张卡 / cards<br>
跟着展开方向追踪长卷中视点和时间变化 · A window-by-window handscroll reading

**[783　题跋、印记与画心的关系 · Read colophons and collectors’ seals](783.md)**　·　9 张卡 / cards<br>
在画面上分层标题签、题跋、印记和来源依据 · A location and provenance map of inscriptions

[加练 5 条 · 5 related exercises](practice-28.md)　/　[↑](#picker)

<a id="g29"></a>

## 29　新型交互、设备与空间计算 · Sensors, devices and spatial interaction

**[784　手表抬腕识别与误唤醒 · Distinguish deliberate gestures from clutter](784.md)**　·　10 张卡 / cards<br>
从日常手势里找出容易造成误唤醒的动作 · Gesture detections and false activations

**[785　虚拟空间中看得到却够不到 · Compare reach across virtual viewpoints](785.md)**　·　9 张卡 / cards<br>
分别检查坐姿、站姿下能否看见、够到和操作 · A seated and standing interaction check

**[786　机器人坐标中的“左边”是谁的左边 · Translate between coordinate frames](786.md)**　·　11 张卡 / cards<br>
从不同参照系解释同一方向并反向验算 · A coordinate-frame round trip

[加练 5 条 · 5 related exercises](practice-29.md)　/　[↑](#picker)

<a id="g30"></a>

## 30　食物、风味与日常观察 · Food and sensory observation

**[787　同一款茶多次冲泡怎样比较 · Compare successive tea infusions](787.md)**　·　10 张卡 / cards<br>
比较同一泡次与整段风味变化，分开记录条件 · Matched infusions and flavor progression

**[788　咖啡浓度与萃取率读数 · Read coffee strength and extraction](788.md)**　·　10 张卡 / cards<br>
用同浓度、不同饮品量的例子区分浓度和萃取率 · A unit-checked comparison of strength and extraction

**[789　食物的脆、酥、韧怎么说清 · Build a texture vocabulary](789.md)**　·　12 张卡 / cards<br>
用参照物和咀嚼阶段把“脆”“酥”“韧”写具体 · A texture vocabulary by stage of eating

[加练 4 条 · 4 related exercises](practice-30.md)　/　[↑](#picker)
