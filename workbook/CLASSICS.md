[首页 · Home](../README.md)　/　[60 个分区案例 · 60 more cases](EVIDENCE.md#cases)　/　[文献 · Sources](EVIDENCE.md#papers)

<a id="top"></a>

# 原有 21 个场景的高阶练习 · Advanced exercises for the original 21 tasks

先从原菜单选一个术语，把下方的练习接在高阶提示词后，再附上你的材料。示例为教学构造。没有材料或能力完成实测时，只提出测试方案，保留待填结果。

Pick a term in the original menu. Append the exercise to its advanced prompt and include your material. Examples are illustrative. If a check cannot be performed, provide a plan and leave outcomes blank.

[01 AI 绘画](#task-01)　·　[02 活动海报](#task-02)　·　[03 标志设计](#task-03)　·　[04 文章写作](#task-04)　·　[05 小红书笔记](#task-05)　·　[06 短视频脚本](#task-06)　·　[07 工作周报](#task-07)　·　[08 汇报 PPT](#task-08)　·　[09 沟通消息](#task-09)　·　[10 概念理解](#task-10)　·　[11 技能学习](#task-11)　·　[12 论文阅读](#task-12)　·　[13 需求验证](#task-13)　·　[14 顾客访谈](#task-14)　·　[15 商品文案](#task-15)　·　[16 小工具开发](#task-16)　·　[17 报错排查](#task-17)　·　[18 表格分析](#task-18)　·　[19 旅行规划](#task-19)　·　[20 选购比较](#task-20)　·　[21 晚餐安排](#task-21)

[01 AI illustration](#task-01)　·　[02 Event posters](#task-02)　·　[03 Logo design](#task-03)　·　[04 Article writing](#task-04)　·　[05 Xiaohongshu posts](#task-05)　·　[06 Short video scripts](#task-06)　·　[07 Weekly updates](#task-07)　·　[08 Presentation planning](#task-08)　·　[09 Difficult messages](#task-09)　·　[10 Understanding concepts](#task-10)　·　[11 Learning a skill](#task-11)　·　[12 Reading papers](#task-12)　·　[13 Testing demand](#task-13)　·　[14 Customer interviews](#task-14)　·　[15 Product copy](#task-15)　·　[16 Building a utility](#task-16)　·　[17 Debugging](#task-17)　·　[18 Table analysis](#task-18)　·　[19 Trip planning](#task-19)　·　[20 Product comparisons](#task-20)　·　[21 Dinner planning](#task-21)

---

<a id="task-01"></a>

## 01　AI 绘画 · AI illustration

[原课程](../01-画图与设计/01-AI绘画/README.md)　·　[Original lesson](../01-画图与设计/01-AI绘画/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C01](studio-01.md#tc01)

**高阶加练**

```text
示例设定为一位骑手，左手戴红手套，右手戴蓝手套，双手握车把。请先按人物自身左右建立检查表。逐手核对手腕连接、拇指与其余手指的相对位置、握把遮挡和接触阴影。对每处写出可见证据和不确定性，只有明确矛盾才提出最小修复区域。
```

**为什么这样查**　只见三个指尖不能证明少了两指。先沿掌缘追踪轮廓，判断车把遮挡了什么。两种颜色都出现也不能证明戴对了手。

**Advanced extension**

```text
One cyclist wears a red glove on the left hand and a blue one on the right. Both grip the bars. Use the rider’s own left and right. Check wrist continuity, thumb opposition, overlap with each grip and contact shadows for each hand. Record visual evidence and uncertainty. Specify the smallest repair region only for a clear contradiction.
```

**Why this check matters**　Three visible fingertips cannot establish two missing digits. Trace the palm outline and occlusion by the handlebar. Both colors can be present yet assigned to the wrong hand.

**方法借鉴 · Adapted from**　[Ghosh et al. 2023](EVIDENCE.md#p-gen) · [Huang et al. 2023](EVIDENCE.md#p-t2) · [Cho et al. 2024](EVIDENCE.md#p-dsg) · [Zhang et al. 2023](EVIDENCE.md#p-cn) · [Lu et al. 2024](EVIDENCE.md#p-hand)

### 怎样验收一双握车把的手 · How to inspect a rider’s grip

![捏持时食指与拇指接触物体，另三指弯曲。Pinch grip with index finger and thumb in contact and three fingers curled.](../01-画图与设计/01-AI绘画/atlas/figures/19-06.png)

上图演示的是**捏持**，标明了两处接触点。握车把是另一种手势。借用的是找接触点的办法，不能照搬指位。 [原图与练习](../01-画图与设计/01-AI绘画/atlas/19-repairs.md#zh-19-06)

The diagram shows **a pinch** with two contact points. A handlebar grip uses a different pose. Transfer the contact check, keeping the actual finger placement specific to the grip. [Original diagram and exercise](../01-画图与设计/01-AI绘画/atlas/19-repairs.md#en-19-06)

| 顺序 · Step | 假设画面中看到了什么 · Hypothetical observation | 判断和下一步 · Decision and next step |
| --- | --- | --- |
| 1 · 主体 / Presence | 右手在画外。 / The right hand is outside the frame. | 若要求双手入镜，构图未通过。右手结构暂不评分。 / If both hands are required, framing fails. Defer anatomy for the unseen hand. |
| 2 · 属性 / Binding | 骑手面向镜头，左手红手套在画面右边。 / A rider faces the camera. The red left glove is screen right. | 以非镜像正面为前提，颜色归属通过。 / In a non-mirrored front view, the color assignment passes. |
| 3 · 遮挡 / Visibility | 车把挡住了指尖，掌缘连续。 / The grip hides fingertips. The palm edge continues behind it. | 只记录可见轮廓。需要时索取侧面参照，不能为凑数新增指尖。 / Record the visible contour. Request a side reference if needed. Avoid adding fingertips to meet a count. |
| 4 · 结构 / Structure | 设定为普通五指手，同一手掌有六条可独立追踪的手指轮廓，排除了反光、手套缝和另一只手。 / Six distinct digits connect to one palm in a five-digit brief, after ruling out reflections, seams and another hand. | 记录矛盾，标出分叉处和相邻关节。 / Flag a contradiction and mark the branching point and neighboring joint. |
| 5 · 复核 / Regression | 修后多余轮廓消失，车把却折断。 / The extra contour disappears but the bar is broken. | 退回上一版，调整修复区域，连同遮挡层次复查。 / Return to the prior version. Adjust the edit boundary and recheck depth order. |

**换一个问题，换一种控制方法 · Match the control to the failure**

| 失败表现 · Failure | 只改一个因素 · Change one factor | 保持不变 · Hold fixed |
| --- | --- | --- |
| 车把斜率错误 / Wrong bar angle | 若工具支持，提供轮廓参考。 / Supply an edge reference if supported. | 画幅和机位 / Frame and viewpoint |
| 掌心与车把前后颠倒 / Reversed overlap | 核对遮挡边界，必要时用深度条件。 / Check the overlap edge and use depth conditioning where supported. | 手腕位置与镜头方向 / Wrist position and camera direction |
| 主体姿势正确，局部多指 / Extra digit in an otherwise sound pose | 若可局部重绘，圈住错误根部、相邻关节和接触边缘，保留原图作对照。 / If inpainting is available, include the faulty root, adjacent joint and contact edge. Retain the original for comparison. | 人脸、衣着、未受影响的车架 / Face, clothes and unaffected frame |
| 接触处像在漂浮 / Floating grip | 沿主光方向检查接触附近的明暗变化，再核对遮挡。 / Check local light falloff relative to the key light, then verify occlusion. | 手势和车把几何关系 / Grip pose and geometry |

[GenEval](EVIDENCE.md#p-gen) 和 [T2I-CompBench](EVIDENCE.md#p-t2) 提供分项检查的思路，[DSG](EVIDENCE.md#p-dsg) 解释为什么需要先检查前提。[ControlNet](EVIDENCE.md#p-cn) 和 [HandRefiner](EVIDENCE.md#p-hand) 涉及具体模型输入与修复流程。手工表格是教学改编，不能代表模型得分。没有看见原图时，只能提供检查计划。

[GenEval](EVIDENCE.md#p-gen) and [T2I-CompBench](EVIDENCE.md#p-t2) motivate separate checks. [DSG](EVIDENCE.md#p-dsg) motivates prerequisite order. [ControlNet](EVIDENCE.md#p-cn) and [HandRefiner](EVIDENCE.md#p-hand) involve specific model inputs and repair procedures. This manual exercise yields no benchmark score. Without the image, give a plan only.

---

<a id="task-02"></a>

## 02　活动海报 · Event posters

[原课程](../01-画图与设计/02-活动海报/README.md)　·　[Original lesson](../01-画图与设计/02-活动海报/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C02](studio-01.md#tc02)

**高阶加练**

```text
用相同文案做两版海报，只改变日期的位置。按实际手机缩略尺寸展示，要求读者说出时间、地点、报名动作。给出一张记录漏读和误读的空表。
```

**为什么这样查**　若两版都看漏地点，先查共同的地点字号。继续移动日期无法检验这个新猜想。

**Advanced extension**

```text
Use identical poster copy and change only date placement. Show each at actual phone thumbnail size. Ask for time, venue and registration action. Supply a blank omission and misreading log.
```

**Why this check matters**　If both versions hide the venue, test the shared venue type size. Moving the date again cannot test that hypothesis.

**方法借鉴 · Adapted from**　[Heer & Bostock 2010](EVIDENCE.md#p-percept) · [Jiang et al. 2024](EVIDENCE.md#p-follow)

---

<a id="task-03"></a>

## 03　标志设计 · Logo design

[标志设计工作室 · Logo studio](../01-画图与设计/03-标志设计/studio.md#menu)　/　[从简报开始 · Start from a brief](../01-画图与设计/03-标志设计/studio.md#start)　·　[工作室 · Studio C03](studio-01.md#tc03)

[原课程](../01-画图与设计/03-标志设计/README.md)　·　[Original lesson](../01-画图与设计/03-标志设计/README.md#english)　·　[目录 · Contents](#top)

**高阶加练**

```text
为标志指定一个必须保留的负形。交叉比较原尺寸与小尺寸、彩色与单色四版，记录第一次出现粘连的位置。
```

**为什么这样查**　缩小时彩色和单色都糊成一块，优先查几何间距。若只在去色后失去边界，再检查明度差。

**Advanced extension**

```text
Identify essential negative space. Cross full and small size with color and monochrome. Mark the first gap to close.
```

**Why this check matters**　If both small versions merge, investigate spacing. If only monochrome loses the edge, check tonal contrast.

**方法借鉴 · Adapted from**　[Ribeiro et al. 2020](EVIDENCE.md#p-test) · [Heer & Bostock 2010](EVIDENCE.md#p-percept)

---

<a id="task-04"></a>

## 04　文章写作 · Article writing

[原课程](../02-写作与视频/04-文章写作/README.md)　·　[Original lesson](../02-写作与视频/04-文章写作/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C04](studio-02.md#tc04)

**高阶加练**

```text
对文章中最强的一句结论，把数字、对象、比较基准和因果动词拆开查证。给每一部分标出处，再重写为全部有依据的一句。
```

**为什么这样查**　“新流程令所有人提速 30%”若依据只是一组志愿者的前后均值，就写清样本、时间和测量指标，撤掉全称与因果承诺。

**Advanced extension**

```text
Break the article’s strongest sentence into number, population, comparator and causal verb. Source each part and rewrite the sentence at the supported strength.
```

**Why this check matters**　If “the process made everyone 30% faster” rests on volunteer averages before and after, report the sample, dates and metric. Remove universal and causal claims.

**方法借鉴 · Adapted from**　[Gao et al. 2023](EVIDENCE.md#p-alce) · [Min et al. 2023](EVIDENCE.md#p-fact)

---

<a id="task-05"></a>

## 05　小红书笔记 · Xiaohongshu posts

[原课程](../02-写作与视频/05-小红书笔记/README.md)　·　[Original lesson](../02-写作与视频/05-小红书笔记/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C05](studio-02.md#tc05)

**高阶加练**

```text
把体验笔记中的个人观察、品牌说法和读者建议分色标注或加文字标签。核对标题有无删掉正文中的条件。
```

**为什么这样查**　“我在室内用了三天没掉色”不能缩成“永不掉色”。保留环境和时长比更换语气词更影响购买判断。

**Advanced extension**

```text
Tag first-hand observations, brand claims and reader advice separately. Check whether the headline drops a condition from the body.
```

**Why this check matters**　“No fading in three days indoors” cannot support “never fades”. Conditions and duration matter more than a catchy adjective.

**方法借鉴 · Adapted from**　[Xu et al. 2025](EVIDENCE.md#p-cite) · [Freitag et al. 2021](EVIDENCE.md#p-trans)

---

<a id="task-06"></a>

## 06　短视频脚本 · Short video scripts

[原课程](../02-写作与视频/06-短视频脚本/README.md)　·　[Original lesson](../02-写作与视频/06-短视频脚本/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C06](studio-02.md#tc06)

**高阶加练**

```text
把推杯分镜拆成接触前、接触时和释放后三段。记录手与杯的相对位置、杯子轨迹和剪切点。逐帧回看第一次不连续的位置。
```

**为什么这样查**　若接触前杯子就移动，先找其他施力线索。假如剧本要求手推动而没有其他解释，修起动帧比调色更直接。

**Advanced extension**

```text
Split a cup push into approach, contact and release. Track hand relative to cup, cup path and cut point. Replay around the first discontinuity.
```

**Why this check matters**　If the cup moves before contact, look for another force. When the script requires a hand push and no alternative is shown, revise motion onset before adjusting color.

**方法借鉴 · Adapted from**　[Huang et al. 2024](EVIDENCE.md#p-film) · [Cho et al. 2024](EVIDENCE.md#p-dsg)

---

<a id="task-07"></a>

## 07　工作周报 · Weekly updates

[原课程](../03-工作与沟通/07-工作周报/README.md)　·　[Original lesson](../03-工作与沟通/07-工作周报/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C07](studio-03.md#tc07)

**高阶加练**

```text
把周报中的每项“进行中”改成可观察状态、下一位负责人、触发条件与验收凭据。再写一句接手者可以复述的确认语。
```

**为什么这样查**　“方案已发给采购”仍缺采购确认。把收到编号列为下一步，能防止发件人与收件人都以为对方会跟进。

**Advanced extension**

```text
Replace each “in progress” with an observable state, next owner, trigger and acceptance record. Draft a confirmation the recipient can repeat.
```

**Why this check matters**　“Sent to purchasing” leaves receipt open. Assigning someone to obtain the reference prevents mutual assumptions.

**方法借鉴 · Adapted from**　[Starmer et al. 2014](EVIDENCE.md#p-pass) · [Gollwitzer & Brandstätter 1997](EVIDENCE.md#p-plan)

---

<a id="task-08"></a>

## 08　汇报 PPT · Presentation planning

[原课程](../03-工作与沟通/08-汇报PPT/README.md)　·　[Original lesson](../03-工作与沟通/08-汇报PPT/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C08](studio-03.md#tc08)

**高阶加练**

```text
汇报中有两组均值时，先确认是否为同一批对象。若能配对，附变化线与方向统计。若只有均值，列出无法回答的问题。
```

**为什么这样查**　2、8 变为 5、5，均值都为 5，但一人升一人降。只画两根等高柱会抹掉变化。

**Advanced extension**

```text
For two slide averages, check whether the observations are paired. If so, show individual changes and counts by direction. With means alone, list unanswered questions.
```

**Why this check matters**　From 2 and 8 to 5 and 5, both means are 5 but individuals move in opposite directions. Equal bars hide that change.

**方法借鉴 · Adapted from**　[Weissgerber et al. 2015](EVIDENCE.md#p-dots) · [Heer & Bostock 2010](EVIDENCE.md#p-percept)

---

<a id="task-09"></a>

## 09　沟通消息 · Difficult messages

[原课程](../03-工作与沟通/09-沟通消息/README.md)　·　[Original lesson](../03-工作与沟通/09-沟通消息/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C09](studio-03.md#tc09)

**高阶加练**

```text
为一条有分歧的消息分别写可观察事件、尚未核实的解读和可回答的请求。保留让对方修正日期或背景的入口。
```

**为什么这样查**　将“你一直不配合”改为“周二的稿件我还没收到，时间是否改过？”先确认事实，减少对动机的猜测。

**Advanced extension**

```text
Separate a disputed message into observable event, unverified interpretation and answerable request. Allow the recipient to correct the date or context.
```

**Why this check matters**　Replace “You never cooperate” with “I haven’t received Tuesday’s draft. Did the date change?” Verify the event before inferring motives.

**方法借鉴 · Adapted from**　[Collins 2022](EVIDENCE.md#p-listen)

---

<a id="task-10"></a>

## 10　概念理解 · Understanding concepts

[原课程](../04-学习与研究/10-概念理解/README.md)　·　[Original lesson](../04-学习与研究/10-概念理解/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C10](studio-04.md#tc10)

**高阶加练**

```text
给一个概念各出一题正例、近似反例和新情境迁移题。先只显示题干，等我作答再指出我误用了哪条必要条件。
```

**为什么这样查**　理解“充分条件”可用正方形与长方形。正方形足以推出长方形，交换方向立即出现反例。

**Advanced extension**

```text
Write a positive example, a near miss and a transfer item for one concept. Show only the questions first. After my answer, identify the necessary condition I mishandled.
```

**Why this check matters**　Being a square suffices for being a rectangle. Reversing the implication exposes a counterexample and tests the direction of sufficiency.

**方法借鉴 · Adapted from**　[Roediger & Karpicke 2006](EVIDENCE.md#p-ret) · [Ribeiro et al. 2020](EVIDENCE.md#p-test)

---

<a id="task-11"></a>

## 11　技能学习 · Learning a skill

[原课程](../04-学习与研究/11-技能学习/README.md)　·　[Original lesson](../04-学习与研究/11-技能学习/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C11](studio-04.md#tc11)

**高阶加练**

```text
把操作技能拆成步骤记忆和实际表现。分别设计一次无提示复述和一次延后独立完成任务，列出两套不同的错误记录。
```

**为什么这样查**　能背出剪辑快捷键，却无法用新素材完成剪切。把“记得按键”和“剪切位置正确”分别评分，记忆研究不能替代动作测试。

**Advanced extension**

```text
Separate recalling a procedure from performing it. Plan unaided recall and delayed independent execution. Use different error logs.
```

**Why this check matters**　Naming a shortcut and placing a cut correctly on unfamiliar footage are separate outcomes. Memory research alone cannot establish performance.

**方法借鉴 · Adapted from**　[Cepeda et al. 2008](EVIDENCE.md#p-space) · [Roediger & Karpicke 2006](EVIDENCE.md#p-ret)

---

<a id="task-12"></a>

## 12　论文阅读 · Reading papers

[原课程](../04-学习与研究/12-论文阅读/README.md)　·　[Original lesson](../04-学习与研究/12-论文阅读/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C12](studio-04.md#tc12)

**高阶加练**

```text
先列我实际提供了摘要、正文还是补充材料，再摘出研究对象、对照、终点、测量时间和主要局限，逐项指向表号或段落。区分作者主张、你推断的应用和还需查证的条件。
```

**为什么这样查**　摘要只说“随访改善”，没有时间或失访人数。把两项写成待查，不能默认全部对象都完成了长期随访。

**Advanced extension**

```text
List whether the abstract, paper or supplement was supplied. Map population, comparison, outcome, timing and key limitations to tables or paragraphs. Separate author claims, proposed applications and conditions still needing verification.
```

**Why this check matters**　If an abstract reports improvement without duration or attrition, mark both unknown. Full long-term follow-up cannot be assumed.

**方法借鉴 · Adapted from**　[Page et al. 2021](EVIDENCE.md#p-prisma) · [Xu et al. 2025](EVIDENCE.md#p-cite) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain)

---

<a id="task-13"></a>

## 13　需求验证 · Testing demand

[原课程](../05-生意与产品/13-需求验证/README.md)　·　[Original lesson](../05-生意与产品/13-需求验证/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C13](studio-05.md#tc13)

**高阶加练**

```text
给需求假设指定一种可记录行为、一个最小观察窗口和一个会让你放弃假设的结果。分开列看到邀请、表达意向和实际完成的人数。
```

**为什么这样查**　100 人看到、30 人说想用、3 人试用，结果可以写 3/100 或 3/30，但要说明分母。两者都不能证明付费意愿。

**Advanced extension**

```text
Define one observable behavior, an observation window and a result that would challenge demand. Separate invitation views, expressed interest and completed actions.
```

**Why this check matters**　With 100 viewers, 30 interested and three trials, report 3/100 or 3/30 with the denominator named. Neither establishes willingness to pay.

**方法借鉴 · Adapted from**　[Groves & Peytcheva 2008](EVIDENCE.md#p-survey) · [Gollwitzer & Brandstätter 1997](EVIDENCE.md#p-plan)

---

<a id="task-14"></a>

## 14　顾客访谈 · Customer interviews

[原课程](../05-生意与产品/14-顾客访谈/README.md)　·　[Original lesson](../05-生意与产品/14-顾客访谈/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C14](studio-05.md#tc14)

**高阶加练**

```text
把“你会用这个功能吗”改成最近一次发生的事件追问。按原话、实际行为、替代做法和未接触到的顾客类型分别记录。
```

**为什么这样查**　受访者说“应该会”，却在上周手工处理了三次。优先问每次哪里费时，不把礼貌回应换算成购买概率。

**Advanced extension**

```text
Replace “Would you use this?” with questions about the latest incident. Log exact wording, actual behavior, workaround and missing customer groups.
```

**Why this check matters**　A polite “probably” sits alongside three manual workarounds last week. Ask where time went. Avoid converting polite interest into purchase probability.

**方法借鉴 · Adapted from**　[Collins 2022](EVIDENCE.md#p-listen) · [Groves & Peytcheva 2008](EVIDENCE.md#p-survey)

---

<a id="task-15"></a>

## 15　商品文案 · Product copy

[原课程](../05-生意与产品/15-商品文案/README.md)　·　[Original lesson](../05-生意与产品/15-商品文案/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C15](studio-05.md#tc15)

**高阶加练**

```text
将商品页每条卖点对齐到型号、测试条件、数据来源与适用版本。找出一句删掉条件会误导的文案并改写。
```

**为什么这样查**　“低亮度离线播放 12 小时”不能缩成“全天联网 12 小时”。使用情境变了，原证据不再覆盖。

**Advanced extension**

```text
Match each product claim to model, test conditions, data source and applicable version. Restore a condition whose omission could mislead.
```

**Why this check matters**　“12 hours of offline playback at low brightness” does not support 12 hours online. The operating conditions changed.

**方法借鉴 · Adapted from**　[Min et al. 2023](EVIDENCE.md#p-fact) · [Xu et al. 2025](EVIDENCE.md#p-cite)

---

<a id="task-16"></a>

## 16　小工具开发 · Building a utility

[原课程](../06-编程与数据/16-小工具开发/README.md)　·　[Original lesson](../06-编程与数据/16-小工具开发/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C16](studio-06.md#tc16)

**高阶加练**

```text
为批量改名工具设计一份仅预览的练习清单。加入重名、空名、重复运行三种情况，先列预期结果，再说明用户如何取消或恢复。
```

**为什么这样查**　两个文件都将变成“报告”，预览必须在写入前指出冲突。显示“处理了两项”无法证明原件仍在。

**Advanced extension**

```text
Design a preview-only test for a batch renamer with collisions, blank names and reruns. State expected outcomes and show how users cancel or recover.
```

**Why this check matters**　Two files would become “Report”. Flag the collision before any write. “Processed two” cannot prove preservation.

**方法借鉴 · Adapted from**　[Amershi et al. 2019](EVIDENCE.md#p-ux) · [Ribeiro et al. 2020](EVIDENCE.md#p-test)

---

<a id="task-17"></a>

## 17　报错排查 · Debugging

[原课程](../06-编程与数据/17-报错排查/README.md)　·　[Original lesson](../06-编程与数据/17-报错排查/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C17](studio-06.md#tc17)

**高阶加练**

```text
把报错压缩成最小输入、环境、预期与实际结果。每次只撤回一处变化，保留一个原本正确的用例防止修复引入回归。
```

**为什么这样查**　空表报错，增加默认值后不再报错。再用只有一行有效数据的表复测，确认补丁没有吞掉首行。

**Advanced extension**

```text
Reduce the failure to minimal input, environment, expected and actual results. Reverse one change per test. Retain a previously passing case to detect regression.
```

**Why this check matters**　A default fixes an empty-table error. Retest a one-row table to ensure the first record survives.

**方法借鉴 · Adapted from**　[Ribeiro et al. 2020](EVIDENCE.md#p-test)

---

<a id="task-18"></a>

## 18　表格分析 · Table analysis

[原课程](../06-编程与数据/18-表格分析/README.md)　·　[Original lesson](../06-编程与数据/18-表格分析/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C18](studio-06.md#tc18)

**高阶加练**

```text
对比例汇总同时报告分子、分母和组别权重。先算合并比例，再用统一权重比较，指出组内与总体排序是否一致。
```

**为什么这样查**　甲两组为 9/10、30/100，乙为 80/100、2/10。甲组内都高，合并却是 39/110 对 82/110。难易组占比不同可以反转排名。

**Advanced extension**

```text
Report numerator, denominator and group weights for rates. Compare pooled and equally weighted rates and identify ranking reversals.
```

**Why this check matters**　A has 9/10 and 30/100. B has 80/100 and 2/10. A leads within both groups but pooled counts are 39/110 versus 82/110. Different group weights can reverse the ranking.

**方法借鉴 · Adapted from**　[Weissgerber et al. 2015](EVIDENCE.md#p-dots) · [Saltelli & Annoni 2010](EVIDENCE.md#p-sense)

---

<a id="task-19"></a>

## 19　旅行规划 · Trip planning

[原课程](../07-日常与选择/19-旅行规划/README.md)　·　[Original lesson](../07-日常与选择/19-旅行规划/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C19](studio-07.md#tc19)

**高阶加练**

```text
列出行程硬截止和可取消项目。让排队时间与交通时间同时变化，标出最早必须做决定的时刻。开放时间无有效来源时列为待确认。
```

**为什么这样查**　距末班车还有 50 分钟，路上最久 35 分钟，另留 5 分钟进站，排队上限仅 10 分钟。超过就切换备选计划。

**Advanced extension**

```text
Separate fixed deadlines from optional stops. Vary queues and travel together and mark the earliest decision point. Flag unsourced opening times.
```

**Why this check matters**　With 50 minutes left, 35 for travel and five for entry, the queue budget is ten minutes. Switch plans if it is exceeded.

**方法借鉴 · Adapted from**　[Saltelli & Annoni 2010](EVIDENCE.md#p-sense) · [Buchmann et al. 2024](EVIDENCE.md#p-abstain)

---

<a id="task-20"></a>

## 20　选购比较 · Product comparisons

[原课程](../07-日常与选择/20-选购比较/README.md)　·　[Original lesson](../07-日常与选择/20-选购比较/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C20](studio-07.md#tc20)

**高阶加练**

```text
先隐去品牌和价格，按同一使用任务设定淘汰条件。交换两款的展示顺序复评，最后加入预算与使用频率检查选择何时改变。
```

**为什么这样查**　若必须离线使用，不支持离线的型号再便宜也过不了首轮。硬条件和偏好分开，可以避免总分把不可用的选项推到第一。

**Advanced extension**

```text
Hide brand and price. Set disqualifiers for the same use case. Reverse product order and reassess. Then add budget and frequency to locate ranking changes.
```

**Why this check matters**　For mandatory offline use, an online-only model fails at any price. Separate requirements from preferences so a weighted score cannot rescue an unusable option.

**方法借鉴 · Adapted from**　[Zheng et al. 2023](EVIDENCE.md#p-judge) · [Saltelli & Annoni 2010](EVIDENCE.md#p-sense)

---

<a id="task-21"></a>

## 21　晚餐安排 · Dinner planning

[原课程](../07-日常与选择/21-晚餐安排/README.md)　·　[Original lesson](../07-日常与选择/21-晚餐安排/README.md#english)　·　[目录 · Contents](#top)　·　[工作室 · Studio C21](studio-07.md#tc21)

**高阶加练**

```text
从一份晚餐安排开始，逐项加回人数、器具和开饭时间。画出设备占用顺序，指出第一处冲突和换掉一道菜能节省的等待时间。
```

**为什么这样查**　两道菜各占唯一烤箱 25 分钟，距离开饭只有 40 分钟且不能同烤。串行需 50 分钟。把一道换成无需烤箱的菜后，还要核对备料时间。

**Advanced extension**

```text
Start with dinner and restore guest count, equipment and serving time one by one. Map equipment use. Identify the first conflict and waiting time saved by one substitution.
```

**Why this check matters**　Two dishes each need the only oven for 25 minutes and cannot share it. With 40 minutes left, 50 serial minutes fail. Swap one for a non-oven dish and recheck prep time.

**方法借鉴 · Adapted from**　[Jiang et al. 2024](EVIDENCE.md#p-follow) · [Gollwitzer & Brandstätter 1997](EVIDENCE.md#p-plan)
