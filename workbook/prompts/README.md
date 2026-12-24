# 怎样把需求写成提示词 · Prompt writing 532–603

[首页 · Home](../../README.md)　/　[按术语检索 · Terms](TERMS.md)　/　[旧课的 613 个场景 · Cases](CASES.md)　/　[708 个例子对照表 · Crosswalk](MAP.md)

[我不知道专业术语 · Start in plain language](../guides/START.md)　/　[604–673　新课 · Next lessons](../guides/README.md)　/　[674 张图解 · Cards](../guides/TERMS.md)

**72 个分区，743 张双语术语卡。** 先按问题选课，再选一个会改变结果的词。复制一档提示词，把方括号里的文字换成自己的材料。还拿不准时，试试同一张卡上的检查方法。

**72 lessons and 743 bilingual term cards.** Find your question, choose a term that will change the answer, then copy a prompt and replace the bracketed text. Each card includes a check and the reason for it.

用自有、获准、脱敏或虚构的材料练习。请模型先说明能否查看附件、执行计算或编辑原图。例子里的数值只作演示。合同、健康、财务和工程问题请按原始文件练习整理信息，实际决定交由合适的专业人士复核。

Use authorized, anonymized or fictional inputs. Check whether the model can read attachments, calculate or edit an image. Numbers illustrate the method. Use original records for practice and qualified review for consequential decisions.

## 试一张卡 · Try a card

[为什么看见四根手指还不能判断画错了？ · Visible fingers and occlusion](534.md#t03)　/　[网页改版 · URL migration](cases-02.md#c543)　/　[为什么排队平均值会骗人？ · Median wait](568.md#t07)　/　[年初与调整预算 · Revised budget](602.md#t03)

![示例 · Visible fingers and a hidden region](fig/534.03.svg)

## 选择问题 · Choose a question

- [532–535　用参考材料写提示词 · Prompting from references](#g1)
- [536–543　绘画、摄影与工艺表达 · Art, photography and craft](#g2)
- [544–553　媒体、出版与馆藏 · Media, publishing and collections](#g3)
- [554–560　交互状态与无障碍表达 · Interaction states and accessibility](#g4)
- [561–567　数据、软件与数字逻辑 · Data, software and digital logic](#g5)
- [568–570　排队、排程与计费 · Queues, schedules and charges](#g6)
- [571–577　业务规则、报价与合作 · Commercial terms and collaboration](#g7)
- [578–586　人事、财务与法律材料 · People, finance and legal materials](#g8)
- [587–592　研究设计与证据解释 · Research design and evidence](#g9)
- [593–599　空间、资源与环境 · Space, resources and environment](#g10)
- [600–603　生活沟通与公共事务 · Personal and public communication](#g11)

<a id="g1"></a>

## 532–535　用参考材料写提示词 · Prompting from references

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [532　从参考图反推绘图提示词 · From visual clues to a prompt](532.md) | 我只知道喜欢这张图，怎么让 AI 说清光从哪来，再写成绘图提示词？<br>How do I turn lighting I like in a photo into a reusable prompt? | 19 |
| [533　跨模型与跨语言改写提示词 · Prompt adaptation across models and languages](533.md) | 换模型或换语言，怎么让“两个人、没有旁人”仍然有效？<br>How can I preserve “exactly two people” across tools and languages? | 14 |
| [534　图文核验与局部纠错提示词 · Visual audits and local corrections](534.md) | 图里好像多了一根手指，怎么让 AI 先看清遮挡，再只修错处？<br>How can I ask for a finger check that respects occlusion and edits only the error? | 21 |
| [535　从自己的样文提炼写作规则 · Personal voice from writing samples](535.md) | 怎么让 AI 学我的说话节奏，换个题材也像我写的？<br>How do I keep my writing rhythm on a new topic? | 13 |

<a id="g2"></a>

## 536–543　绘画、摄影与工艺表达 · Art, photography and craft

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [536　科学插画、剖视与结构标注 · Scientific cutaways and labels](536.md) | 怎么说清从哪切开、放大哪里、箭头指到哪一层？<br>How do I specify the cut plane, enlarged detail and label endpoints? | 13 |
| [537　评论插画的视觉隐喻 · Editorial visual metaphors](537.md) | 怎么把一句观点变成画面，又避免让读者以为事情真的发生过？<br>How can an illustration convey an opinion without implying a real event? | 9 |
| [538　版画分色与套印效果 · Print separations and registration](538.md) | 怎么分别写出套色准确和故意错版的效果？<br>How do I prompt for precise registration versus a deliberate offset? | 10 |
| [539　微距焦点堆叠与瑕疵检查 · Macro focus stacking](539.md) | 怎么让 AI 检查花蕊清楚、花瓣边缘却重影的原因？<br>How can I ask for a focus-stack check when petals have double edges? | 10 |
| [540　程序化生成与约束描述 · Procedural rules and constraints](540.md) | 想让树木随机分布又不挡住小路，该写哪些限制？<br>How do I request random tree placement while keeping paths clear? | 12 |
| [541　书籍装帧结构与开合 · Book structures and opening](541.md) | 怎么描述一本书摊开、合上、放入书盒时的样子？<br>How do I describe a book opening, closing and fitting its case? | 10 |
| [542　织物组织与图案循环 · Weave drafting and repeats](542.md) | 怎么让 AI 说清纹样怎样重复，哪些交织点只是猜测？<br>How can I describe a weave repeat and flag uncertain crossings? | 11 |
| [543　玻璃镶嵌与透光构图 · Stained glass and transmitted light](543.md) | 同一扇彩窗白天和夜晚各是什么样，怎么写对照提示词？<br>How do I compare daylight and night lighting on the same stained-glass window? | 9 |

<a id="g3"></a>

## 544–553　媒体、出版与馆藏 · Media, publishing and collections

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [544　竞演节目赛制与悬念 · Competition formats and reveals](544.md) | 怎么安排揭晓顺序，还能事先试出平票时的漏洞？<br>How do I stage reveals and test the rules for a tie? | 9 |
| [545　声学观察、混响与隔声描述 · Acoustics and sound transmission](545.md) | 屋里有回声和隔壁听得见，分别该让 AI 检查什么？<br>What should I ask about room echoes versus sound reaching the next room? | 10 |
| [546　音乐权属与版税核对 · Music rights and royalty statements](546.md) | 怎么让 AI 看出同一笔钱是作品分成、录音分成还是重复入账？<br>How do I distinguish publishing and recording royalties from duplicate entries? | 10 |
| [547　图书印量与加印判断 · Print-run decisions](547.md) | 怎么问首印多少、何时加印，并看清卖不完的代价？<br>How do I compare first print runs, reprints and unsold stock? | 10 |
| [548　词典义项与语料释义 · Lexicographic definitions](548.md) | 一个词有好几个意思，怎么让 AI 用语料举例并标出处？<br>How do I request a sourced example for each sense of a word? | 10 |
| [549　主题索引与交叉参见 · Subject indexing](549.md) | 怎么把同义词指向同一主题，同时分开同名人物？<br>How do I consolidate synonyms while keeping namesakes separate in an index? | 10 |
| [550　匿名审稿与编辑决策 · Editorial review and decisions](550.md) | 两位审稿人意见相反，怎么让 AI 提炼编辑真正要决定的事？<br>How do I isolate editorial decisions when reviewers disagree? | 9 |
| [551　借展交接与监测记录核对 · Loan handovers and monitoring logs](551.md) | 借展回来多了一道划痕，怎么让 AI 根据前后资料描述变化？<br>How do I document a possible new scratch using before-and-after loan records? | 9 |
| [552　艺术品寄售、拍卖与结算 · Consignment and auction accounting](552.md) | 作品卖出后，怎么分清标价、成交价和创作者实收？<br>How do I distinguish asking price, sale price and artist proceeds? | 9 |
| [553　馆藏编目与数字借阅 · Library cataloguing](553.md) | 书名一样，怎么判断是不同版本、多本复本还是不同借阅授权？<br>How do I distinguish editions, copies and lending rights under one title? | 10 |

<a id="g4"></a>

## 554–560　交互状态与无障碍表达 · Interaction states and accessibility

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [554　多人编审与版本冲突 · Editorial states and conflict resolution](554.md) | 两个人同时改了同一段，怎么让 AI 写冲突提示和恢复办法？<br>How do I request a conflict message and recovery steps for simultaneous edits? | 10 |
| [555　遥控器与方向键焦点导航 · Directional focus navigation](555.md) | 电视遥控器按返回后，怎么说清选中框应该回到哪里？<br>How do I specify where focus goes after pressing Back on a TV remote? | 10 |
| [556　公共终端与排队叫号 · Kiosk and queue interactions](556.md) | 过号了、操作超时了，每一屏该怎么提示下一步？<br>What should each screen say after a missed turn or timeout? | 9 |
| [557　输入法候选与纠错指令 · Typing suggestions and corrections](557.md) | 输入法总把人名改错，怎么给出例子教 AI 写纠错例外？<br>How do I specify autocorrect exceptions for personal names? | 9 |
| [558　触觉地图与触觉统计图 · Tactile maps and charts](558.md) | 一张图改成用手摸也能读懂的版本，哪些信息该保留？<br>Which cues should survive when a visual chart becomes tactile? | 9 |
| [559　辅助与替代沟通图板 · Augmentative communication boards](559.md) | 怎么让沟通图板上的人能表达“我不想要”和“你理解错了”？<br>How do I include refusal and correction on a communication board? | 9 |
| [560　订阅源、修订与去重 · Feed updates and deduplication](560.md) | 同一篇文章换标题、补内容、被转载，怎么避免重复推送？<br>How do I distinguish edits, retitling and syndication in a feed? | 9 |

<a id="g5"></a>

## 561–567　数据、软件与数字逻辑 · Data, software and digital logic

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [561　公式、单位与数值边界 · Formula and unit specifications](561.md) | 公式遇到零、空白或单位不同，怎么要求 AI 给测试例子？<br>How do I request tests for zero, missing values and mixed units? | 12 |
| [562　合成数据的可用范围 · Synthetic data fitness](562.md) | 模拟数据看起来像真的，怎么问它能回答哪些问题？<br>How do I check which questions synthetic data can support? | 10 |
| [563　知识图谱抽取与实体消歧 · Knowledge graphs and entity resolution](563.md) | 两条记录里公司同名，怎么让 AI 给证据再决定合不合并？<br>How do I request evidence before merging organizations with the same name? | 10 |
| [564　公式依赖与增量重算 · Formula dependency and recalculation](564.md) | 改一个单元格，怎么找出哪些结果要跟着重算？<br>How do I trace the cells that need recalculation after an edit? | 9 |
| [565　进程调度的逐步推演 · Process scheduling traces](565.md) | 几个任务轮流用处理器，怎么让 AI 逐步演示谁在等、为什么？<br>How do I trace which process is waiting and why at each turn? | 12 |
| [566　依赖版本与兼容性推理 · Dependency resolution](566.md) | 两个组件需要不同版本，怎么让 AI 找出冲突并给可验证的组合？<br>How do I ask for the conflicting dependencies and a testable version set? | 9 |
| [567　数字逻辑与时序图 · Digital logic timing](567.md) | 给一段逻辑规则，怎么让 AI 写出每个时钟周期应该出现的信号？<br>How do I specify expected signals for each clock cycle? | 14 |

<a id="g6"></a>

## 568–570　排队、排程与计费 · Queues, schedules and charges

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [568　排队等待与服务容量 · Queues and service capacity](568.md) | 多开一个窗口，怎么问最久那批人能少等多久？<br>How can I estimate the effect of another counter on the longest waits? | 14 |
| [569　多资源排课与冲突解释 · Timetable constraints](569.md) | 老师和教室都撞时间，怎么要求 AI 解释冲突并尽量少调课？<br>How do I ask for an explanation of scheduling conflicts and the fewest timetable changes? | 10 |
| [570　集装箱时间窗与费用核对 · Container time windows and charges](570.md) | 一只箱子从进港到还箱，怎么让 AI 按合同查每笔费用？<br>How do I check each container charge against events and contract terms? | 11 |

<a id="g7"></a>

## 571–577　业务规则、报价与合作 · Commercial terms and collaboration

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [571　可配置产品的条件报价 · Configurable quotes](571.md) | 选配项不能同时选、折扣有顺序，报价提示词该写哪些条件？<br>How do I encode incompatible options and discount order in a quote? | 10 |
| [572　租借前后状态与损伤争议 · Rental condition disputes](572.md) | 归还时发现损伤，怎么让 AI 按照片和记录区分旧损与新损？<br>How do I compare records and photos for prior and new rental damage? | 9 |
| [573　推荐归因与佣金冲正 · Referral attribution and reversals](573.md) | 两个人都推荐了同一单，后来又退款，佣金怎么追溯？<br>How do I trace commissions across duplicate referrals and a refund? | 10 |
| [574　门店模式复制与本地化 · Store replication and localization](574.md) | 同一家店开到别处，怎么让 AI 区分哪些照搬、哪些要改？<br>How do I identify what should stay standard or change at a new location? | 9 |
| [575　合伙人试合作与分歧推演 · Cofounder trial scenarios](575.md) | 合伙前，怎么用试合作情景问清谁拍板、谁承担变更？<br>How do I use a trial project to clarify decision rights and changes? | 9 |
| [576　并购整合的依赖梳理 · Merger integration dependencies](576.md) | 两家公司合并，怎么让 AI 排出先迁什么、哪些服务要一直保留？<br>How do I map migration order and essential services during a merger? | 9 |
| [577　业务关停与善后沟通 · Business closure communications](577.md) | 决定停业后，怎么给客户、员工和供应商分别说明后续安排？<br>How do I tailor closure notices for customers, staff and vendors? | 9 |

<a id="g8"></a>

## 578–586　人事、财务与法律材料 · People, finance and legal materials

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [578　考勤异常与计薪核对 · Attendance and payroll checks](578.md) | 夜班跨天又缺一次打卡，怎么要求 AI 按给定规则核对？<br>How do I check an overnight shift with a missing punch against supplied rules? | 9 |
| [579　岗位薪酬带与预算模拟 · Pay bands and budgets](579.md) | 怎么让 AI 比较薪级重叠、倒挂和调薪所需预算？<br>How do I compare pay-band overlap, inversions and adjustment budgets? | 10 |
| [580　保密举报与中性受理 · Confidential reports and neutral intake](580.md) | 怎么把一段举报改成中性记录，同时删掉能认出当事人的线索？<br>How do I summarize a report neutrally and remove identifying clues? | 9 |
| [581　多实体合并与抵销 · Consolidation and eliminations](581.md) | 集团内部买卖怎样逐笔配对，哪些差额需要人再查？<br>How do I match intercompany entries and flag unresolved differences? | 9 |
| [582　多币种收支与敞口情景 · Currency exposure scenarios](582.md) | 下月收美元、付欧元，怎么让 AI 对比不同汇率假设的影响？<br>How do I compare exchange-rate scenarios across receipts and payments? | 9 |
| [583　保险赔付频率与损失程度 · Claim frequency and severity](583.md) | 赔付增加，是出险变多还是每次赔得更多，怎么分开问？<br>How do I distinguish more frequent claims from larger losses? | 9 |
| [584　模拟法庭与证据质询 · Moot court questioning](584.md) | 同一份模拟案卷，怎么要求正反双方各找证据、互相追问？<br>How do I generate competing arguments and cross-questions from one mock case? | 9 |
| [585　发明交底与技术差异描述 · Invention disclosures](585.md) | 怎么介绍自己的发明，让人看清实测结果和预期效果的区别？<br>How do I separate measured and expected effects in an invention brief? | 9 |
| [586　合作社盈余分配规则 · Cooperative distributions](586.md) | 有的按交易量分、有的按份额分，怎么让 AI 逐户试算并对总数？<br>How do I model mixed allocation rules and reconcile member totals? | 9 |

<a id="g9"></a>

## 587–592　研究设计与证据解释 · Research design and evidence

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [587　文献计量与研究脉络 · Bibliometrics and research themes](587.md) | 怎么从书目看研究主题的变化，避免只按引用量排好坏？<br>How do I trace changes in research topics beyond citation rankings? | 11 |
| [588　潜在概念与量表题项 · Constructs and scale items](588.md) | “满意度”太笼统，怎么让 AI 拆成每题只问一件事的问卷？<br>How do I turn satisfaction into survey items that each ask one thing? | 12 |
| [589　测量不确定度表达 · Measurement uncertainty](589.md) | 同一个量测了几次都不同，怎么要求 AI 解释误差来源和范围？<br>How do I ask about uncertainty in repeated measurements? | 13 |
| [590　人口结构与迁移分解 · Population and migration](590.md) | 人口少了，怎么问清自然变化、迁移和统计口径各影响多少？<br>How do I distinguish demographic change, migration and definition changes? | 10 |
| [591　社会网络与关系图分析 · Social network analysis](591.md) | 谁联系得多、谁连接不同群体，怎么让 AI 分开分析？<br>How do I distinguish frequent contacts from links between groups? | 11 |
| [592　感官盲测与偏好提问 · Sensory testing and preference questions](592.md) | 怎么让试吃者分别说出“有多甜”和“有多喜欢”？<br>How do I ask tasters about sweetness separately from preference? | 9 |

<a id="g10"></a>

## 593–599　空间、资源与环境 · Space, resources and environment

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [593　夜间眩光、溢出光与分时能耗 · Night glare, light spill and energy use](593.md) | 路灯照进家里，怎么让 AI 区分刺眼、越界照明和不同时段用电的问题？<br>How do I separate glare, light spilling into homes and energy use at different hours? | 10 |
| [594　房产可比案例与估值假设 · Property comparable analysis](594.md) | 附近成交价差很大，怎么让 AI 说明哪些房子能比、哪些不能？<br>How do I request explicit reasons to include or exclude comparable homes? | 10 |
| [595　水文过程线与降雨响应 · Hydrographs and rainfall response](595.md) | 下雨后多久流量到顶，怎么让 AI 标时间差并保留缺测空白？<br>How do I show rainfall-to-flow lag while keeping measurement gaps visible? | 11 |
| [596　供需平衡与分级计量 · Meter balances and reconciliation](596.md) | 总表和分表对不上，怎么逐项排查时间差、重复计算和真实缺口？<br>How do I separate timing errors and double counting from an unexplained gap? | 10 |
| [597　森林碳储量与样地外推 · Forest stock extrapolation](597.md) | 测了几块林地，怎么问这些数据能代表多大范围、哪段时间？<br>How do I ask where and when a forest plot estimate applies? | 10 |
| [598　风资源初筛与边界条件 · Wind resource screening](598.md) | 两个测风点高度不同，怎么要求 AI 说明比较前提和待核条件？<br>How do I compare wind observations from different heights and flag assumptions? | 9 |
| [599　栖息地连通与生态廊道 · Habitat connectivity](599.md) | 地图上两片绿地挨得近，怎么问清中间的路会不会阻断通行？<br>How do I ask whether a road interrupts connectivity between nearby habitats? | 9 |

<a id="g11"></a>

## 600–603　生活沟通与公共事务 · Personal and public communication

| 分区 · Lesson | 我想问 · Question | 词卡 · Cards |
| --- | --- | --- |
| [600　追思文字与纪念场合表达 · Remembrance writing](600.md) | 追思会上怎么邀请大家分享，又让不愿发言的人自在地跳过？<br>How can I invite memories while making it comfortable to pass? | 9 |
| [601　托育与养老机构探访提问 · Care provider interviews](601.md) | 探访托育或养老机构时，怎么把“照护周到”变成现场能问的问题？<br>How do I turn broad promises of good care into concrete questions for a visit? | 9 |
| [602　公共预算与决算白话解读 · Public budget explanations](602.md) | 一笔公共支出比预算多，怎么让 AI 给居民讲清钱去了哪里？<br>How do I explain a budget overrun to residents using the actual accounts? | 10 |
| [603　互助时数记账与争议沟通 · Time banking and disputes](603.md) | 一人同时帮三户一小时，怎么把计时规则和发生争议时的说法写清楚？<br>How do I explain time credits and handle a dispute when one person helps three households at once? | 10 |
