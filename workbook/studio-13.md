<a id="start"></a>

# 13　AI 视频生成与影视后期 · AI video & post-production　/　工作室 · Studio

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C590　非线性视频剪辑工具 · Nonlinear video editor](prompts/cases-05.md#c590)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c590)

> 按[剪辑工程]描述时间线和代理切换，列回连原片后应逐帧核对的位置。
>
> Describe timeline and proxy switching for [edit]. List frames to verify after relinking.

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](13.md)　/　[16 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**剪辑连续性 · Continuity**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![剪辑连续性 · Continuity — 切点 · Cut · A 第 50 帧杯在左 · Cup left at 50 · B 第 51 帧杯在右 · Cup right at 51 · 切到下一帧时核对是否有合理位移。 · Look for a motivated change at the cut.](figures/studio-13.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。
Re-edit existing abstract footage to explore how rhythm and connections change meaning.

**纽约大学帝势艺术学院 · NYU Tisch**　[开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it.

**课程分析 · Analysis**

从改编找出故事必须交代的事实，再从剪辑检查观众实际看到的顺序。运动流畅仍可能把因果讲反。
Adaptation identifies necessary facts. Editing determines when viewers encounter them. Smooth motion can invert apparent causality.

**课堂评议 · Critique**

固定素材，只移动一个剪点。对比切前末帧和切后首帧，观众会把哪两件事误连成因果？
Keep the footage and move one cut. Inspect adjacent frames. What sequence could be mistaken for causation?

**两轮提交 · Two submissions**

1. 按时间写出起点、中段与终点，分别标明变化和不变量。
   Map the opening, midpoint and end, separating movement from fixed elements.
2. 逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。
   Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 13.01 | [剧本拆成分镜与镜头表 · Shot lists from scripts](#t13-01) | 镜头顺序互换 · Swap two shots |
| 13.02 | [文生视频 · Text-to-video direction](#t13-02) | 删除一个动作词 · Omit one action verb |
| 13.03 | [图生视频与首尾帧控制 · Image-to-video and keyframes](#t13-03) | 尾帧方向相反 · Final frame reversed |
| 13.04 | [多镜头角色与场景一致性 · Continuity across generated shots](#t13-04) | 配件在转身后消失 · Accessory lost after turn |
| 13.05 | [动作节奏与运镜控制 · Motion timing and camera paths](#t13-05) | 主体与相机同向移动 · Camera tracks subject |
| 13.06 | [视频局部修改与延展 · Video repair and extension](#t13-06) | 遮罩碰到相邻物 · Mask touches neighbour |
| 13.07 | [数字讲解员与口型同步 · Virtual presenters and lip sync](#t13-07) | 音频晚两帧 · Audio two frames late |
| 13.08 | [素材整理与代理文件 · Media organization and proxies](#t13-08) | 源素材帧率不同 · Source frame rate differs |
| 13.09 | [粗剪到精剪 · Rough-to-fine editing](#t13-09) | 去掉一个反应镜头 · Remove reaction shot |
| 13.10 | [多机位同步剪辑 · Multicam editing](#t13-10) | 一台机器晚开录 · Late start on one camera |
| 13.11 | [转场与变速设计 · Transitions and speed changes](#t13-11) | 变速穿过动作顶点 · Speed change at apex |
| 13.12 | [稳定、防抖与画面跟踪 · Stabilization and tracking](#t13-12) | 跟踪点被遮一秒 · One-second occlusion |
| 13.13 | [绿幕抠像与视觉特效 · Keying and visual effects](#t13-13) | 边缘出现背景色溢出 · Colour spill on edges |
| 13.14 | [镜头间调色匹配 · Shot matching and grading](#t13-14) | 同场两机白点不同 · Different white points |
| 13.15 | [字幕校时与多语版本 · Caption timing and language versions](#t13-15) | 长句跨越切点 · Subtitle crosses cut |
| 13.16 | [成片质检、压缩与导出 · Quality checks and encoding](#t13-16) | 横版转竖版 · Portrait delivery |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　视频到视频基准把执行编辑的忠实程度与视觉质量分开，比较模型与人类评价。 **课堂应用与边界**　同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。
  - A video-to-video benchmark distinguishes edit fidelity from visual quality and compares assessments with human judgement. **Application and limits**　Inspect both intended change and untouched context. Rank depends on task weighting.
- [R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　FrontierAnimation 把二维与三维的 115 个任务拆为可逐项判定的检查点。 **课堂应用与边界**　停帧和连续运动分别验收。通过几何检查不代表表演自然。
  - FrontierAnimation decomposes 115 tasks across 2D and 3D into individual test criteria. **Application and limits**　Check still frames and motion separately. Geometry alone cannot establish expressive quality.

---

<a id="t13-01"></a>

## 13.01　剧本拆成分镜与镜头表 · Shot lists from scripts

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-01) · [Original EN](13.md#en-13-01)　/　[课程对读 · Courses](#courses)

**分镜脚本 · Storyboard script**　把剧本逐句拆成镜头顺序与画面说明的表格。 A table that breaks a script into shot order and visual notes.

![分镜脚本 · Storyboard script — 把剧本逐句拆成镜头顺序与画面说明的表格。 A table that breaks a script into shot order and visual notes.](figures/13-01.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“分镜脚本”检查信息首次出现的镜号。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Storyboard script to examine first disclosure shot.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按场景逐句写出景别、机位、动作与对白 | 镜头顺序互换 | 信息首次出现的镜号 |
| Write scene by scene with shot size, camera position, action and dialogue | Swap two shots | first disclosure shot |

**初阶 · Beginner**

> 我在做「剧本拆成分镜与镜头表」。用一个虚构小例子教我什么是“分镜脚本”。按场景逐句写出景别、机位、动作与对白。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Shot lists from scripts. Teach me “Storyboard script” with a small fictional example. Write scene by scene with shot size, camera position, action and dialogue. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「剧本拆成分镜与镜头表」的分镜脚本。A 版先这样做。按场景逐句写出景别、机位、动作与对白。B 版只改这个条件——镜头顺序互换。把变化与不变量分列。提交信息首次出现的镜号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Storyboard script in Shot lists from scripts. Version A — Write scene by scene with shot size, camera position, action and dialogue. Change only this condition in B — Swap two shots. Compare what changes and what holds. Document first disclosure shot. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「剧本拆成分镜与镜头表」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查分镜脚本。按场景逐句写出景别、机位、动作与对白。先记录原判断，再引入情境“镜头顺序互换”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核信息首次出现的镜号。解释取舍时考虑这一点——漏掉镜头衔接会让拍摄和剪辑反复返工。未实测的部分写成待验证假设。

> Review Shot lists from scripts in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Storyboard script. Write scene by scene with shot size, camera position, action and dialogue. Record the initial decision before the change “Swap two shots”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify first disclosure shot. Justify your decision in light of this observation — Missing shot links cause repeated reshoots and re-edits. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏掉镜头衔接会让拍摄和剪辑反复返工。
Missing shot links cause repeated reshoots and re-edits.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“镜头顺序互换”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Swap two shots”?


---

<a id="t13-02"></a>

## 13.02　文生视频 · Text-to-video direction

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-02) · [Original EN](13.md#en-13-02)　/　[课程对读 · Courses](#courses)

**提示词工程 · Prompt engineering**　用结构化文字描述引导模型生成目标画面。 Structured text that guides a model toward the desired image.

![提示词工程 · Prompt engineering — 用结构化文字描述引导模型生成目标画面。 Structured text that guides a model toward the desired image.](figures/13-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“提示词工程”检查被删除动词对应的动作。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Prompt engineering to examine action tied to the omitted verb.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先写主体、环境、光线、镜头再追加风格限制 | 删除一个动作词 | 被删除动词对应的动作 |
| Start with subject, setting, light and lens then add style limits | Omit one action verb | action tied to the omitted verb |

**初阶 · Beginner**

> 我在做「文生视频」。用一个虚构小例子教我什么是“提示词工程”。先写主体、环境、光线、镜头再追加风格限制。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Text-to-video direction. Teach me “Prompt engineering” with a small fictional example. Start with subject, setting, light and lens then add style limits. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「文生视频」的提示词工程。A 版先这样做。先写主体、环境、光线、镜头再追加风格限制。B 版只改这个条件——删除一个动作词。把变化与不变量分列。提交被删除动词对应的动作。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Prompt engineering in Text-to-video direction. Version A — Start with subject, setting, light and lens then add style limits. Change only this condition in B — Omit one action verb. Compare what changes and what holds. Document action tied to the omitted verb. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「文生视频」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查提示词工程。先写主体、环境、光线、镜头再追加风格限制。先记录原判断，再引入情境“删除一个动作词”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核被删除动词对应的动作。解释取舍时考虑这一点——笼统描述会让模型自由发挥偏离需求。未实测的部分写成待验证假设。

> Review Text-to-video direction in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Prompt engineering. Start with subject, setting, light and lens then add style limits. Record the initial decision before the change “Omit one action verb”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify action tied to the omitted verb. Justify your decision in light of this observation — Vague wording lets the model drift from the brief. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

笼统描述会让模型自由发挥偏离需求。
Vague wording lets the model drift from the brief.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“删除一个动作词”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Omit one action verb”?


---

<a id="t13-03"></a>

## 13.03　图生视频与首尾帧控制 · Image-to-video and keyframes

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-03) · [Original EN](13.md#en-13-03)　/　[课程对读 · Courses](#courses)

**首尾帧 · Start and end frames**　用两个关键画面说明一段变化从哪儿开始、在哪儿结束。 Two images defining the starting and ending states of a shot.

![首尾帧 · Start and end frames — 用两个关键画面说明一段变化从哪儿开始、在哪儿结束。 Two images defining the starting and ending states of a shot.](figures/13-03.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“首尾帧”检查起止运动方向。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Start and end frames to examine start and end directions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 标出两帧中要保持不变的桌沿和杯子，只让窗帘摆动 | 尾帧方向相反 | 起止运动方向 |
| Mark the table edge and cup as fixed in both frames and let only the curtain move | Final frame reversed | start and end directions |

**初阶 · Beginner**

> 我在做「图生视频与首尾帧控制」。用一个虚构小例子教我什么是“首尾帧”。标出两帧中要保持不变的桌沿和杯子，只让窗帘摆动。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Image-to-video and keyframes. Teach me “Start and end frames” with a small fictional example. Mark the table edge and cup as fixed in both frames and let only the curtain move. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「图生视频与首尾帧控制」的首尾帧。A 版先这样做。标出两帧中要保持不变的桌沿和杯子，只让窗帘摆动。B 版只改这个条件——尾帧方向相反。把变化与不变量分列。提交起止运动方向。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Start and end frames in Image-to-video and keyframes. Version A — Mark the table edge and cup as fixed in both frames and let only the curtain move. Change only this condition in B — Final frame reversed. Compare what changes and what holds. Document start and end directions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「图生视频与首尾帧控制」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查首尾帧。标出两帧中要保持不变的桌沿和杯子，只让窗帘摆动。先记录原判断，再引入情境“尾帧方向相反”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核起止运动方向。解释取舍时考虑这一点——两个端点一致仍可能在中间帧发生形变，要抽查中段。分开指定动区、静区、相机和时长，再看中间帧，避免只验首尾。未实测的部分写成待验证假设。

> Review Image-to-video and keyframes in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Start and end frames. Mark the table edge and cup as fixed in both frames and let only the curtain move. Record the initial decision before the change “Final frame reversed”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify start and end directions. Justify your decision in light of this observation — Matching endpoints can hide warping in the middle, so inspect intermediate frames. Specify moving and fixed areas, camera and duration. Inspect intermediate frames for drift. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

两个端点一致仍可能在中间帧发生形变，要抽查中段。分开指定动区、静区、相机和时长，再看中间帧，避免只验首尾。
Matching endpoints can hide warping in the middle, so inspect intermediate frames. Specify moving and fixed areas, camera and duration. Inspect intermediate frames for drift.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“尾帧方向相反”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Final frame reversed”?


---

<a id="t13-04"></a>

## 13.04　多镜头角色与场景一致性 · Continuity across generated shots

**[加练 M056　同一段动作换机位如何接上 · Match action across angles · Practice](fieldbook/practice-10.md#m056)**

> 按[两个角度的素材]把拿杯动作分成接近、接触、抬起。用相同动作阶段定位切点，检查手、杯把和视线有没有跳。

> Segment [two views] into approach, contact and lift. Match action phase across cuts and check hand, handle and gaze continuity.

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-04) · [Original EN](13.md#en-13-04)　/　[课程对读 · Courses](#courses)

**角色参考图 · Character reference sheet**　同一角色的多角度定妆照用于保持外观一致。 Multi-angle costume photos used to keep a character consistent.

![角色参考图 · Character reference sheet — 同一角色的多角度定妆照用于保持外观一致。 Multi-angle costume photos used to keep a character consistent.](figures/13-04.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“角色参考图”检查转身前后配件数量。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Character reference sheet to examine accessory counts across the turn.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每个角色准备正面侧面背面三张同光参考 | 配件在转身后消失 | 转身前后配件数量 |
| Prepare front side and back views under matching light for each character | Accessory lost after turn | accessory counts across the turn |

**初阶 · Beginner**

> 我在做「多镜头角色与场景一致性」。用一个虚构小例子教我什么是“角色参考图”。为每个角色准备正面侧面背面三张同光参考。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Continuity across generated shots. Teach me “Character reference sheet” with a small fictional example. Prepare front side and back views under matching light for each character. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多镜头角色与场景一致性」的角色参考图。A 版先这样做。为每个角色准备正面侧面背面三张同光参考。B 版只改这个条件——配件在转身后消失。把变化与不变量分列。提交转身前后配件数量。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Character reference sheet in Continuity across generated shots. Version A — Prepare front side and back views under matching light for each character. Change only this condition in B — Accessory lost after turn. Compare what changes and what holds. Document accessory counts across the turn. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「多镜头角色与场景一致性」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查角色参考图。为每个角色准备正面侧面背面三张同光参考。先记录原判断，再引入情境“配件在转身后消失”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核转身前后配件数量。解释取舍时考虑这一点——缺少参考会让不同镜头里服装发型颜色乱变。未实测的部分写成待验证假设。

> Review Continuity across generated shots in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Character reference sheet. Prepare front side and back views under matching light for each character. Record the initial decision before the change “Accessory lost after turn”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify accessory counts across the turn. Justify your decision in light of this observation — Without references clothing hair and color shift between shots. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少参考会让不同镜头里服装发型颜色乱变。
Without references clothing hair and color shift between shots.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“配件在转身后消失”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Accessory lost after turn”?


---

<a id="t13-05"></a>

## 13.05　动作节奏与运镜控制 · Motion timing and camera paths

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-05) · [Original EN](13.md#en-13-05)　/　[课程对读 · Courses](#courses)

**运镜指令 · Camera movement directive**　明确告诉模型推拉摇移跟的具体方式。 Explicit instruction telling the model how to push pull pan track or follow.

![运镜指令 · Camera movement directive — 明确告诉模型推拉摇移跟的具体方式。 Explicit instruction telling the model how to push pull pan track or follow.](figures/13-05.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“运镜指令”检查主体相对背景的位移。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Camera movement directive to examine subject motion relative to background.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在提示词里写缓慢前推并固定人物居中 | 主体与相机同向移动 | 主体相对背景的位移 |
| Write slow dolly in while keeping the subject centered in frame | Camera tracks subject | subject motion relative to background |

**初阶 · Beginner**

> 我在做「动作节奏与运镜控制」。用一个虚构小例子教我什么是“运镜指令”。在提示词里写缓慢前推并固定人物居中。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Motion timing and camera paths. Teach me “Camera movement directive” with a small fictional example. Write slow dolly in while keeping the subject centered in frame. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「动作节奏与运镜控制」的运镜指令。A 版先这样做。在提示词里写缓慢前推并固定人物居中。B 版只改这个条件——主体与相机同向移动。把变化与不变量分列。提交主体相对背景的位移。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Camera movement directive in Motion timing and camera paths. Version A — Write slow dolly in while keeping the subject centered in frame. Change only this condition in B — Camera tracks subject. Compare what changes and what holds. Document subject motion relative to background. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「动作节奏与运镜控制」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查运镜指令。在提示词里写缓慢前推并固定人物居中。先记录原判断，再引入情境“主体与相机同向移动”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核主体相对背景的位移。解释取舍时考虑这一点——只说电影感会让镜头乱晃无法复现。未实测的部分写成待验证假设。

> Review Motion timing and camera paths in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Camera movement directive. Write slow dolly in while keeping the subject centered in frame. Record the initial decision before the change “Camera tracks subject”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify subject motion relative to background. Justify your decision in light of this observation — Saying cinematic alone produces unpredictable unstable moves. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只说电影感会让镜头乱晃无法复现。
Saying cinematic alone produces unpredictable unstable moves.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“主体与相机同向移动”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Camera tracks subject”?


---

<a id="t13-06"></a>

## 13.06　视频局部修改与延展 · Video repair and extension

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-06) · [Original EN](13.md#en-13-06)　/　[课程对读 · Courses](#courses)

**局部重绘 · Inpainting**　只替换画面中选定区域而保留其余部分。 Replacing only a selected region while preserving the rest.

![局部重绘 · Inpainting — 只替换画面中选定区域而保留其余部分。 Replacing only a selected region while preserving the rest.](figures/13-06.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“局部重绘”检查遮罩外相邻物的变化。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Inpainting to examine changes beyond the mask.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在参考帧上标出待替换区域与不应改变的相邻物体 | 遮罩碰到相邻物 | 遮罩外相邻物的变化 |
| Identify the replacement area and protected neighbouring object on a reference frame | Mask touches neighbour | changes beyond the mask |

**初阶 · Beginner**

> 我在做「视频局部修改与延展」。用一个虚构小例子教我什么是“局部重绘”。在参考帧上标出待替换区域与不应改变的相邻物体。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Video repair and extension. Teach me “Inpainting” with a small fictional example. Identify the replacement area and protected neighbouring object on a reference frame. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「视频局部修改与延展」的局部重绘。A 版先这样做。在参考帧上标出待替换区域与不应改变的相邻物体。B 版只改这个条件——遮罩碰到相邻物。把变化与不变量分列。提交遮罩外相邻物的变化。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Inpainting in Video repair and extension. Version A — Identify the replacement area and protected neighbouring object on a reference frame. Change only this condition in B — Mask touches neighbour. Compare what changes and what holds. Document changes beyond the mask. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「视频局部修改与延展」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查局部重绘。在参考帧上标出待替换区域与不应改变的相邻物体。先记录原判断，再引入情境“遮罩碰到相邻物”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。把依据、判断、未决项放在同一张核对表里。重点复核遮罩外相邻物的变化。解释取舍时考虑这一点——整段重绘会破坏已满意的背景和表演。未实测的部分写成待验证假设。

> Review Video repair and extension in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Inpainting. Identify the replacement area and protected neighbouring object on a reference frame. Record the initial decision before the change “Mask touches neighbour”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Group evidence, judgments and unresolved questions in a single checklist. Verify changes beyond the mask. Justify your decision in light of this observation — Full regeneration destroys approved background and performance. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

整段重绘会破坏已满意的背景和表演。
Full regeneration destroys approved background and performance.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“遮罩碰到相邻物”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Mask touches neighbour”?


---

<a id="t13-07"></a>

## 13.07　数字讲解员与口型同步 · Virtual presenters and lip sync

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-07) · [Original EN](13.md#en-13-07)　/　[课程对读 · Courses](#courses)

**口型同步 · Lip sync**　让虚拟人物嘴部动作贴合配音节奏。 Matching virtual mouth movements to the audio rhythm.

![口型同步 · Lip sync — 让虚拟人物嘴部动作贴合配音节奏。 Matching virtual mouth movements to the audio rhythm.](figures/13-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“口型同步”检查唇形与音节的帧差。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Lip sync to examine lip-to-syllable frame offset.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 上传音频后用工具对齐每帧嘴形再微调 | 音频晚两帧 | 唇形与音节的帧差 |
| Upload audio align mouth shapes per frame then fine tune | Audio two frames late | lip-to-syllable frame offset |

**初阶 · Beginner**

> 我在做「数字讲解员与口型同步」。用一个虚构小例子教我什么是“口型同步”。上传音频后用工具对齐每帧嘴形再微调。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Virtual presenters and lip sync. Teach me “Lip sync” with a small fictional example. Upload audio align mouth shapes per frame then fine tune. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数字讲解员与口型同步」的口型同步。A 版先这样做。上传音频后用工具对齐每帧嘴形再微调。B 版只改这个条件——音频晚两帧。把变化与不变量分列。提交唇形与音节的帧差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Lip sync in Virtual presenters and lip sync. Version A — Upload audio align mouth shapes per frame then fine tune. Change only this condition in B — Audio two frames late. Compare what changes and what holds. Document lip-to-syllable frame offset. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「数字讲解员与口型同步」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查口型同步。上传音频后用工具对齐每帧嘴形再微调。先记录原判断，再引入情境“音频晚两帧”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核唇形与音节的帧差。解释取舍时考虑这一点——口型错位会让观众立刻察觉假人感。未实测的部分写成待验证假设。

> Review Virtual presenters and lip sync in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Lip sync. Upload audio align mouth shapes per frame then fine tune. Record the initial decision before the change “Audio two frames late”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify lip-to-syllable frame offset. Justify your decision in light of this observation — Mismatched lips instantly reveal the synthetic nature. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

口型错位会让观众立刻察觉假人感。
Mismatched lips instantly reveal the synthetic nature.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“音频晚两帧”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Audio two frames late”?


---

<a id="t13-08"></a>

## 13.08　素材整理与代理文件 · Media organization and proxies

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-08) · [Original EN](13.md#en-13-08)　/　[课程对读 · Courses](#courses)

**代理文件 · Proxy file**　低码率小尺寸副本用于流畅剪辑。 Low bitrate small copy used for smooth editing.

![代理文件 · Proxy file — 低码率小尺寸副本用于流畅剪辑。 Low bitrate small copy used for smooth editing.](figures/13-08.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“代理文件”检查代理与原片时码映射。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Proxy file to examine proxy-to-original timecodes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把原始素材转成半分辨率代理再导入时间线 | 源素材帧率不同 | 代理与原片时码映射 |
| Transcode originals to half-resolution proxies before importing the timeline | Source frame rate differs | proxy-to-original timecodes |

**初阶 · Beginner**

> 我在做「素材整理与代理文件」。用一个虚构小例子教我什么是“代理文件”。把原始素材转成半分辨率代理再导入时间线。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Media organization and proxies. Teach me “Proxy file” with a small fictional example. Transcode originals to half-resolution proxies before importing the timeline. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「素材整理与代理文件」的代理文件。A 版先这样做。把原始素材转成半分辨率代理再导入时间线。B 版只改这个条件——源素材帧率不同。把变化与不变量分列。提交代理与原片时码映射。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Proxy file in Media organization and proxies. Version A — Transcode originals to half-resolution proxies before importing the timeline. Change only this condition in B — Source frame rate differs. Compare what changes and what holds. Document proxy-to-original timecodes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「素材整理与代理文件」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查代理文件。把原始素材转成半分辨率代理再导入时间线。先记录原判断，再引入情境“源素材帧率不同”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核代理与原片时码映射。解释取舍时考虑这一点——较轻的副本减少剪辑时的解码负担，交付前要回连原片。未实测的部分写成待验证假设。

> Review Media organization and proxies in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Proxy file. Transcode originals to half-resolution proxies before importing the timeline. Record the initial decision before the change “Source frame rate differs”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify proxy-to-original timecodes. Justify your decision in light of this observation — Lighter copies ease playback. Relink the originals before delivery. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

较轻的副本减少剪辑时的解码负担，交付前要回连原片。
Lighter copies ease playback. Relink the originals before delivery.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“源素材帧率不同”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Source frame rate differs”?


---

<a id="t13-09"></a>

## 13.09　粗剪到精剪 · Rough-to-fine editing

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-09) · [Original EN](13.md#en-13-09)　/　[课程对读 · Courses](#courses)

**粗剪 · Rough cut**　按叙事顺序拼好所有镜头但不做精修。 All shots assembled in story order without final polish.

![粗剪 · Rough cut — 按叙事顺序拼好所有镜头但不做精修。 All shots assembled in story order without final polish.](figures/13-09.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“粗剪”检查删剪后动机可见的镜头。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Rough cut to examine remaining motivation cue.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先按场次把可用镜头排进主线再删废片 | 去掉一个反应镜头 | 删剪后动机可见的镜头 |
| Place usable takes in main sequence by scene then remove rejects | Remove reaction shot | remaining motivation cue |

**初阶 · Beginner**

> 我在做「粗剪到精剪」。用一个虚构小例子教我什么是“粗剪”。先按场次把可用镜头排进主线再删废片。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Rough-to-fine editing. Teach me “Rough cut” with a small fictional example. Place usable takes in main sequence by scene then remove rejects. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「粗剪到精剪」的粗剪。A 版先这样做。先按场次把可用镜头排进主线再删废片。B 版只改这个条件——去掉一个反应镜头。把变化与不变量分列。提交删剪后动机可见的镜头。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Rough cut in Rough-to-fine editing. Version A — Place usable takes in main sequence by scene then remove rejects. Change only this condition in B — Remove reaction shot. Compare what changes and what holds. Document remaining motivation cue. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「粗剪到精剪」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查粗剪。先按场次把可用镜头排进主线再删废片。先记录原判断，再引入情境“去掉一个反应镜头”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核删剪后动机可见的镜头。解释取舍时考虑这一点——跳过粗剪直接精修会遗漏结构问题。未实测的部分写成待验证假设。

> Review Rough-to-fine editing in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Rough cut. Place usable takes in main sequence by scene then remove rejects. Record the initial decision before the change “Remove reaction shot”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify remaining motivation cue. Justify your decision in light of this observation — Skipping rough cut hides structural problems until too late. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过粗剪直接精修会遗漏结构问题。
Skipping rough cut hides structural problems until too late.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“去掉一个反应镜头”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Remove reaction shot”?


---

<a id="t13-10"></a>

## 13.10　多机位同步剪辑 · Multicam editing

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-10) · [Original EN](13.md#en-13-10)　/　[课程对读 · Courses](#courses)

**多机位同步 · Multicam synchronization**　把多机位素材统一到同一时间基准。 Syncing multi-camera footage to a shared time base.

![多机位同步 · Multicam synchronization — 把多机位素材统一到同一时间基准。 Syncing multi-camera footage to a shared time base.](figures/13-10.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“多机位同步”检查共同参照事件的时码。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Multicam synchronization to examine shared sync event.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用打板声或外部时钟标记各机位起点 | 一台机器晚开录 | 共同参照事件的时码 |
| Mark each camera start with a clapper or external clock | Late start on one camera | shared sync event |

**初阶 · Beginner**

> 我在做「多机位同步剪辑」。用一个虚构小例子教我什么是“多机位同步”。用打板声或外部时钟标记各机位起点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Multicam editing. Teach me “Multicam synchronization” with a small fictional example. Mark each camera start with a clapper or external clock. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多机位同步剪辑」的多机位同步。A 版先这样做。用打板声或外部时钟标记各机位起点。B 版只改这个条件——一台机器晚开录。把变化与不变量分列。提交共同参照事件的时码。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Multicam synchronization in Multicam editing. Version A — Mark each camera start with a clapper or external clock. Change only this condition in B — Late start on one camera. Compare what changes and what holds. Document shared sync event. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「多机位同步剪辑」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查多机位同步。用打板声或外部时钟标记各机位起点。先记录原判断，再引入情境“一台机器晚开录”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核共同参照事件的时码。解释取舍时考虑这一点——没有统一时间码会导致对话和动作对不上。未实测的部分写成待验证假设。

> Review Multicam editing in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Multicam synchronization. Mark each camera start with a clapper or external clock. Record the initial decision before the change “Late start on one camera”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify shared sync event. Justify your decision in light of this observation — Without shared timecode dialogue and action fall out of sync. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有统一时间码会导致对话和动作对不上。
Without shared timecode dialogue and action fall out of sync.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“一台机器晚开录”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Late start on one camera”?


---

<a id="t13-11"></a>

## 13.11　转场与变速设计 · Transitions and speed changes

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-11) · [Original EN](13.md#en-13-11)　/　[课程对读 · Courses](#courses)

**速度曲线 · Speed ramp**　在同一镜头内平滑改变播放速率。 Smoothly changing playback rate within one shot.

![速度曲线 · Speed ramp — 在同一镜头内平滑改变播放速率。 Smoothly changing playback rate within one shot.](figures/13-11.png)

**课程方法 · Course lens**　[纽约大学帝势艺术学院 · NYU Tisch — 开放艺术课程目录 · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

从改编与剪辑两种训练比较同一情节。先标出叙事信息，再查剪辑是否改变首次揭示的时点。 本题用“速度曲线”检查动作峰值帧的位置。
Compare adaptation with editing. Mark a story fact, then check whether a cut moves the moment the audience first learns it. For this exercise, use Speed ramp to examine peak action frame.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在关键动作前后加减速并缓入缓出 | 变速穿过动作顶点 | 动作峰值帧的位置 |
| Ease speed up before impact and ease down after the hit | Speed change at apex | peak action frame |

**初阶 · Beginner**

> 我在做「转场与变速设计」。用一个虚构小例子教我什么是“速度曲线”。在关键动作前后加减速并缓入缓出。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Transitions and speed changes. Teach me “Speed ramp” with a small fictional example. Ease speed up before impact and ease down after the hit. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「转场与变速设计」的速度曲线。A 版先这样做。在关键动作前后加减速并缓入缓出。B 版只改这个条件——变速穿过动作顶点。把变化与不变量分列。提交动作峰值帧的位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Speed ramp in Transitions and speed changes. Version A — Ease speed up before impact and ease down after the hit. Change only this condition in B — Speed change at apex. Compare what changes and what holds. Document peak action frame. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「转场与变速设计」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查速度曲线。在关键动作前后加减速并缓入缓出。先记录原判断，再引入情境“变速穿过动作顶点”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核动作峰值帧的位置。解释取舍时考虑这一点——硬切变速会让画面跳动感突兀。未实测的部分写成待验证假设。

> Review Transitions and speed changes in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Speed ramp. Ease speed up before impact and ease down after the hit. Record the initial decision before the change “Speed change at apex”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify peak action frame. Justify your decision in light of this observation — Abrupt speed changes create jarring visual jumps. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

硬切变速会让画面跳动感突兀。
Abrupt speed changes create jarring visual jumps.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“变速穿过动作顶点”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Speed change at apex”?


---

<a id="t13-12"></a>

## 13.12　稳定、防抖与画面跟踪 · Stabilization and tracking

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-12) · [Original EN](13.md#en-13-12)　/　[课程对读 · Courses](#courses)

**运动跟踪 · Motion tracking**　计算画面中物体的位移供特效附着。 Calculating object displacement so effects can attach.

![运动跟踪 · Motion tracking — 计算画面中物体的位移供特效附着。 Calculating object displacement so effects can attach.](figures/13-12.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“运动跟踪”检查遮挡前后跟踪点位置。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Motion tracking to examine tracking coordinates across occlusion.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在背景上布点跟踪后再贴合成元素 | 跟踪点被遮一秒 | 遮挡前后跟踪点位置 |
| Track points on the background then composite the element | One-second occlusion | tracking coordinates across occlusion |

**初阶 · Beginner**

> 我在做「稳定、防抖与画面跟踪」。用一个虚构小例子教我什么是“运动跟踪”。在背景上布点跟踪后再贴合成元素。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Stabilization and tracking. Teach me “Motion tracking” with a small fictional example. Track points on the background then composite the element. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「稳定、防抖与画面跟踪」的运动跟踪。A 版先这样做。在背景上布点跟踪后再贴合成元素。B 版只改这个条件——跟踪点被遮一秒。把变化与不变量分列。提交遮挡前后跟踪点位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Motion tracking in Stabilization and tracking. Version A — Track points on the background then composite the element. Change only this condition in B — One-second occlusion. Compare what changes and what holds. Document tracking coordinates across occlusion. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「稳定、防抖与画面跟踪」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查运动跟踪。在背景上布点跟踪后再贴合成元素。先记录原判断，再引入情境“跟踪点被遮一秒”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核遮挡前后跟踪点位置。解释取舍时考虑这一点——不做跟踪会让插入物悬浮或滑走。未实测的部分写成待验证假设。

> Review Stabilization and tracking in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Motion tracking. Track points on the background then composite the element. Record the initial decision before the change “One-second occlusion”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify tracking coordinates across occlusion. Justify your decision in light of this observation — Without tracking inserted objects float or slide away. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不做跟踪会让插入物悬浮或滑走。
Without tracking inserted objects float or slide away.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“跟踪点被遮一秒”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “One-second occlusion”?


---

<a id="t13-13"></a>

## 13.13　绿幕抠像与视觉特效 · Keying and visual effects

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-13) · [Original EN](13.md#en-13-13)　/　[课程对读 · Courses](#courses)

**键控抠像 · Keying**　从绿幕中分离前景人物并合成新背景。 Separating foreground talent from green screen for new composites.

![键控抠像 · Keying — 从绿幕中分离前景人物并合成新背景。 Separating foreground talent from green screen for new composites.](figures/13-13.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“键控抠像”检查发丝边缘残色。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Keying to examine edge spill at hair.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 调整色度容差和溢出抑制直到边缘干净 | 边缘出现背景色溢出 | 发丝边缘残色 |
| Tweak chroma tolerance and spill suppression until edges are clean | Colour spill on edges | edge spill at hair |

**初阶 · Beginner**

> 我在做「绿幕抠像与视觉特效」。用一个虚构小例子教我什么是“键控抠像”。调整色度容差和溢出抑制直到边缘干净。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Keying and visual effects. Teach me “Keying” with a small fictional example. Tweak chroma tolerance and spill suppression until edges are clean. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「绿幕抠像与视觉特效」的键控抠像。A 版先这样做。调整色度容差和溢出抑制直到边缘干净。B 版只改这个条件——边缘出现背景色溢出。把变化与不变量分列。提交发丝边缘残色。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Keying in Keying and visual effects. Version A — Tweak chroma tolerance and spill suppression until edges are clean. Change only this condition in B — Colour spill on edges. Compare what changes and what holds. Document edge spill at hair. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「绿幕抠像与视觉特效」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查键控抠像。调整色度容差和溢出抑制直到边缘干净。先记录原判断，再引入情境“边缘出现背景色溢出”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核发丝边缘残色。解释取舍时考虑这一点——抠像不净会留下绿边或吃掉头发丝。未实测的部分写成待验证假设。

> Review Keying and visual effects in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Keying. Tweak chroma tolerance and spill suppression until edges are clean. Record the initial decision before the change “Colour spill on edges”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify edge spill at hair. Justify your decision in light of this observation — Poor keying leaves green fringes or eats hair strands. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

抠像不净会留下绿边或吃掉头发丝。
Poor keying leaves green fringes or eats hair strands.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“边缘出现背景色溢出”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Colour spill on edges”?


---

<a id="t13-14"></a>

## 13.14　镜头间调色匹配 · Shot matching and grading

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-14) · [Original EN](13.md#en-13-14)　/　[课程对读 · Courses](#courses)

**色彩匹配 · Color matching**　让相邻镜头的白平衡和色调看起来连续。 Making adjacent shots share white balance and tone.

![色彩匹配 · Color matching — 让相邻镜头的白平衡和色调看起来连续。 Making adjacent shots share white balance and tone.](figures/13-14.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“色彩匹配”检查同一白色物体的偏色。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Color matching to examine tint on a shared white reference.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 以主镜头中同一块灰卡为参照，分别调整各镜头色温和亮度 | 同场两机白点不同 | 同一白色物体的偏色 |
| Use the same gray card as a reference and adjust each shot’s temperature and luminance independently | Different white points | tint on a shared white reference |

**初阶 · Beginner**

> 我在做「镜头间调色匹配」。用一个虚构小例子教我什么是“色彩匹配”。以主镜头中同一块灰卡为参照，分别调整各镜头色温和亮度。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Shot matching and grading. Teach me “Color matching” with a small fictional example. Use the same gray card as a reference and adjust each shot’s temperature and luminance independently. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「镜头间调色匹配」的色彩匹配。A 版先这样做。以主镜头中同一块灰卡为参照，分别调整各镜头色温和亮度。B 版只改这个条件——同场两机白点不同。把变化与不变量分列。提交同一白色物体的偏色。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Color matching in Shot matching and grading. Version A — Use the same gray card as a reference and adjust each shot’s temperature and luminance independently. Change only this condition in B — Different white points. Compare what changes and what holds. Document tint on a shared white reference. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「镜头间调色匹配」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查色彩匹配。以主镜头中同一块灰卡为参照，分别调整各镜头色温和亮度。先记录原判断，再引入情境“同场两机白点不同”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核同一白色物体的偏色。解释取舍时考虑这一点——不调匹配会让切镜时脸色忽冷忽热。未实测的部分写成待验证假设。

> Review Shot matching and grading in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Color matching. Use the same gray card as a reference and adjust each shot’s temperature and luminance independently. Record the initial decision before the change “Different white points”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify tint on a shared white reference. Justify your decision in light of this observation — Unmatched grades make skin tone jump cold to warm at cuts. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不调匹配会让切镜时脸色忽冷忽热。
Unmatched grades make skin tone jump cold to warm at cuts.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“同场两机白点不同”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Different white points”?


---

<a id="t13-15"></a>

## 13.15　字幕校时与多语版本 · Caption timing and language versions

**[加练 M059　双语字幕挤在一屏 · Fit bilingual subtitles · Practice](fieldbook/practice-10.md#m059)**

> 把[对白与时间轴]按语义断行，核对两种语言的阅读时长与屏幕占位，给删短时必须保留的词。

> Break [timed dialogue] by meaning. Compare reading time and space across languages, preserving essential words.

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-15) · [Original EN](13.md#en-13-15)　/　[课程对读 · Courses](#courses)

**字幕轴 · Subtitle timing track**　记录每条字幕出现和消失时间的数据层。 Data layer storing when each subtitle appears and disappears.

![字幕轴 · Subtitle timing track — 记录每条字幕出现和消失时间的数据层。 Data layer storing when each subtitle appears and disappears.](figures/13-15.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“字幕轴”检查跨切点字幕起止时间。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Subtitle timing track to examine caption times across the cut.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 逐句核对语音起止再写入时间轴 | 长句跨越切点 | 跨切点字幕起止时间 |
| Check each line against speech start and stop then write the axis | Subtitle crosses cut | caption times across the cut |

**初阶 · Beginner**

> 我在做「字幕校时与多语版本」。用一个虚构小例子教我什么是“字幕轴”。逐句核对语音起止再写入时间轴。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Caption timing and language versions. Teach me “Subtitle timing track” with a small fictional example. Check each line against speech start and stop then write the axis. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「字幕校时与多语版本」的字幕轴。A 版先这样做。逐句核对语音起止再写入时间轴。B 版只改这个条件——长句跨越切点。把变化与不变量分列。提交跨切点字幕起止时间。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Subtitle timing track in Caption timing and language versions. Version A — Check each line against speech start and stop then write the axis. Change only this condition in B — Subtitle crosses cut. Compare what changes and what holds. Document caption times across the cut. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「字幕校时与多语版本」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查字幕轴。逐句核对语音起止再写入时间轴。先记录原判断，再引入情境“长句跨越切点”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核跨切点字幕起止时间。解释取舍时考虑这一点——字幕早出晚收会抢戏或盖住下一句。未实测的部分写成待验证假设。

> Review Caption timing and language versions in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Subtitle timing track. Check each line against speech start and stop then write the axis. Record the initial decision before the change “Subtitle crosses cut”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify caption times across the cut. Justify your decision in light of this observation — Early in late out subtitles steal focus or cover the next line. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

字幕早出晚收会抢戏或盖住下一句。
Early in late out subtitles steal focus or cover the next line.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“长句跨越切点”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Subtitle crosses cut”?


---

<a id="t13-16"></a>

## 13.16　成片质检、压缩与导出 · Quality checks and encoding

[本章目录 · Tasks](#tasks)　/　[原课中文](13.md#zh-13-16) · [Original EN](13.md#en-13-16)　/　[课程对读 · Courses](#courses)

**交付规格 · Delivery spec**　平台要求的分辨率码率封装格式清单。 Platform required resolution bitrate container format list.

![交付规格 · Delivery spec — 平台要求的分辨率码率封装格式清单。 Platform required resolution bitrate container format list.](figures/13-16.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 影像入门剪辑作业 · Introductory video editing](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/)

对已有抽象素材重新剪辑，通过节奏和连接改变意义。 本题用“交付规格”检查竖屏安全区外的内容。
Re-edit existing abstract footage to explore how rhythm and connections change meaning. For this exercise, use Delivery spec to examine content outside the portrait safe area.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对照目标平台逐项核对导出参数再渲染 | 横版转竖版 | 竖屏安全区外的内容 |
| Verify export settings item by item against the platform then render | Portrait delivery | content outside the portrait safe area |

**初阶 · Beginner**

> 我在做「成片质检、压缩与导出」。用一个虚构小例子教我什么是“交付规格”。对照目标平台逐项核对导出参数再渲染。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Quality checks and encoding. Teach me “Delivery spec” with a small fictional example. Verify export settings item by item against the platform then render. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「成片质检、压缩与导出」的交付规格。A 版先这样做。对照目标平台逐项核对导出参数再渲染。B 版只改这个条件——横版转竖版。把变化与不变量分列。提交竖屏安全区外的内容。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Delivery spec in Quality checks and encoding. Version A — Verify export settings item by item against the platform then render. Change only this condition in B — Portrait delivery. Compare what changes and what holds. Document content outside the portrait safe area. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以导演与剪辑师的视角评审「成片质检、压缩与导出」。材料为[场景、时长、画幅、要保持不变的元素]。本题要检查交付规格。对照目标平台逐项核对导出参数再渲染。先记录原判断，再引入情境“横版转竖版”。逐帧抽查切点、人物肢体、道具数量与运动方向，缺素材处给补拍说明。按时间写出起点、中段与终点，分别标明变化和不变量。重点复核竖屏安全区外的内容。解释取舍时考虑这一点——参数不符会被平台拒收或画质骤降。未实测的部分写成待验证假设。

> Review Quality checks and encoding in the role of the director and editor using fictional or redacted material. Use [Scene, duration, aspect ratio and fixed elements]. Focus on Delivery spec. Verify export settings item by item against the platform then render. Record the initial decision before the change “Portrait delivery”. Sample frames at cuts for anatomy, prop counts and motion direction. Flag shots still needed. Map the opening, midpoint and end, separating movement from fixed elements. Verify content outside the portrait safe area. Justify your decision in light of this observation — Wrong specs get rejected or degrade quality on upload. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

参数不符会被平台拒收或画质骤降。
Wrong specs get rejected or degrade quality on upload.

**方法借鉴 · Method transfer**　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)　/　[研究原文 · Source](https://arxiv.org/abs/2606.05665)

同时检查指定变化和未要求改变的背景。基准排名随任务权重而变。 哪一点也适用于“横版转竖版”的情境？
Inspect both intended change and untouched context. Rank depends on task weighting. Which part transfers to the variation “Portrait delivery”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**14　声音、播客与音乐 · Audio, podcasts & music**](studio-14.md)
