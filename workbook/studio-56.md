<a id="start"></a>

# 56　无障碍与包容性沟通 · Accessibility & inclusive communication　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](56.md)　/　[12 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**无障碍状态 · Accessible state**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![无障碍状态 · Accessible state — 仅有红色 · Red alone · A 颜色线索 · Colour cue · B 加文字提示 · Add text · 去色后仍要能辨认错误与下一步。 · Keep the error and next step legible without colour.](figures/studio-56.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**华盛顿大学 · University of Washington**　[无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。
Bring accessible applications and disability perspectives into computing design.

**哈佛大学数字无障碍团队 · Harvard Digital Accessibility**　[设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order.

**课程分析 · Analysis**

无障碍课程从人的体验出发，系统审查定位共用组件。把同一障碍追到第二个页面，判断是否需要系统性修正。
Start with lived experience and trace the shared component. Follow a barrier to a second page to assess the scope of the repair.

**课堂评议 · Critique**

同一个任务用第二种感知或操作方式完成。哪条状态、顺序或错误提示消失了？模拟检查后仍需当事人评估。
Repeat one task in another modality. Which state, sequence or error message disappears? Ask users to evaluate beyond simulation.

**两轮提交 · Two submissions**

1. 给出原版问题、等效替代和验证方法。
   Identify a barrier, an equivalent alternative and how to test it.
2. 分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。
   Check without one sensory cue and without a mouse. Flag what needs user testing.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 56.01 | [图片替代文字与长描述 · Alt text and long descriptions](#t56-01) | 画面承担按钮功能 · Image acts as button |
| 56.02 | [复杂图表文字转述 · Chart descriptions](#t56-02) | 横轴跳过一年 · One year missing |
| 56.03 | [听障字幕与声响标注 · Captions and sound labels](#t56-03) | 关键声音来自画外 · Key sound off screen |
| 56.04 | [影视口述影像 · Audio description](#t56-04) | 对白占满空隙 · No dialogue gaps |
| 56.05 | [键盘操作与焦点检查 · Keyboard and focus audits](#t56-05) | 弹窗关闭后失焦 · Focus lost on close |
| 56.06 | [屏幕阅读器体验走查 · Screen reader reviews](#t56-06) | 长串数字连读 · Unbroken digits |
| 56.07 | [色觉差异与对比度检查 · Color and contrast checks](#t56-07) | 状态只靠色相 · Hue-only status |
| 56.08 | [无障碍 PDF、文档与演示 · Accessible documents and slides](#t56-08) | 标题层级跳一级 · Heading level skipped |
| 56.09 | [易读版与低识字门槛表达 · Easy-read communication](#t56-09) | 删词后失去限定 · Qualifier lost |
| 56.10 | [适老界面与大字版 · Large print and age-friendly interfaces](#t56-10) | 相邻目标太近 · Targets too close |
| 56.11 | [无障碍活动与路线说明 · Accessible event and travel information](#t56-11) | 指引只写颜色 · Colour-only directions |
| 56.12 | [包容性用词与文化审校 · Inclusive and cultural review](#t56-12) | 当事人偏好另一称谓 · Preferred term differs |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　ADCanvas 将对话、键盘播放控制和读屏可用的纯文本编辑结合，支持口述影像创作。 **课堂应用与边界**　连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。
  - ADCanvas combines dialogue, keyboard playback and screen-reader-friendly editing for audio-description authoring. **Application and limits**　Test revision and undo as well. A text alternative cannot demonstrate full workflow access.
- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　UXCascade 把模拟用户的目标、特征、结果与具体界面问题联系起来。 **课堂应用与边界**　把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。
  - UXCascade links simulated goals, traits and outcomes to interface issues. **Application and limits**　Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

---

<a id="t56-01"></a>

## 56.01　图片替代文字与长描述 · Alt text and long descriptions

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-01) · [Original EN](56.md#en-56-01)　/　[课程对读 · Courses](#courses)

**替代文字 · Alt text**　替图片写的简短文字说明。 A short written description of an image.

![替代文字 · Alt text — 替图片写的简短文字说明。 A short written description of an image.](figures/56-01.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“替代文字”检查按钮名称与触发动作。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Alt text to examine button name and action.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为信息图写一句说明并另附长描述 | 画面承担按钮功能 | 按钮名称与触发动作 |
| Write a concise alt label and add a long description for the infographic | Image acts as button | button name and action |

**初阶 · Beginner**

> 我在做「图片替代文字与长描述」。用一个虚构小例子教我什么是“替代文字”。为信息图写一句说明并另附长描述。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Alt text and long descriptions. Teach me “Alt text” with a small fictional example. Write a concise alt label and add a long description for the infographic. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「图片替代文字与长描述」的替代文字。A 版先这样做。为信息图写一句说明并另附长描述。B 版只改这个条件——画面承担按钮功能。把变化与不变量分列。提交按钮名称与触发动作。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Alt text in Alt text and long descriptions. Version A — Write a concise alt label and add a long description for the infographic. Change only this condition in B — Image acts as button. Compare what changes and what holds. Document button name and action. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「图片替代文字与长描述」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查替代文字。为信息图写一句说明并另附长描述。先记录原判断，再引入情境“画面承担按钮功能”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核按钮名称与触发动作。解释取舍时考虑这一点——关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。未实测的部分写成待验证假设。

> Review Alt text and long descriptions in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Alt text. Write a concise alt label and add a long description for the infographic. Record the initial decision before the change “Image acts as button”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify button name and action. Justify your decision in light of this observation — Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。
Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“画面承担按钮功能”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Image acts as button”?


---

<a id="t56-02"></a>

## 56.02　复杂图表文字转述 · Chart descriptions

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1155　仪表盘非视觉数据导航 · Nonvisual dashboard access](prompts/cases-46.md#c1155)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-46.md#c1155)

> 按[仪表盘]描述趋势、异常值、表格替代和键盘查看顺序。
>
> Describe [dashboard] trends, outliers, table alternatives and keyboard order.

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-02) · [Original EN](56.md#en-56-02)　/　[课程对读 · Courses](#courses)

**图表转述 · Chart transcription**　把图表数据改写成文字。 Rewriting chart data as text.

![图表转述 · Chart transcription — 把图表数据改写成文字。 Rewriting chart data as text.](figures/56-02.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“图表转述”检查横轴缺失年份的明确说明。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Chart transcription to examine explicit note of omitted year.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出标题、坐标轴和关键数值 | 横轴跳过一年 | 横轴缺失年份的明确说明 |
| List the title, axes, and key values | One year missing | explicit note of omitted year |

**初阶 · Beginner**

> 我在做「复杂图表文字转述」。用一个虚构小例子教我什么是“图表转述”。列出标题、坐标轴和关键数值。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Chart descriptions. Teach me “Chart transcription” with a small fictional example. List the title, axes, and key values. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「复杂图表文字转述」的图表转述。A 版先这样做。列出标题、坐标轴和关键数值。B 版只改这个条件——横轴跳过一年。把变化与不变量分列。提交横轴缺失年份的明确说明。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Chart transcription in Chart descriptions. Version A — List the title, axes, and key values. Change only this condition in B — One year missing. Compare what changes and what holds. Document explicit note of omitted year. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「复杂图表文字转述」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查图表转述。列出标题、坐标轴和关键数值。先记录原判断，再引入情境“横轴跳过一年”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核横轴缺失年份的明确说明。解释取舍时考虑这一点——只看图形会漏掉趋势与异常。未实测的部分写成待验证假设。

> Review Chart descriptions in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Chart transcription. List the title, axes, and key values. Record the initial decision before the change “One year missing”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify explicit note of omitted year. Justify your decision in light of this observation — Reading only the graphic misses trends and outliers. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看图形会漏掉趋势与异常。
Reading only the graphic misses trends and outliers.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“横轴跳过一年”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “One year missing”?


---

<a id="t56-03"></a>

## 56.03　听障字幕与声响标注 · Captions and sound labels

**[加练 M138　字幕和画面文字争抢空间 · Resolve caption and graphic collisions · Practice](fieldbook/practice-24.md#m138)**

> 在[有字幕和图表的视频截图]标必须看见的区域。按时间给出移位、拆句和延后显示的优先顺序，检查说话人归属。

> Mark essential areas in [captioned frames with graphics]. Prioritize moving, splitting or delaying cues and check speaker attribution.

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-03) · [Original EN](56.md#en-56-03)　/　[课程对读 · Courses](#courses)

**声响标注 · Sound cue labeling**　在字幕里写出非语言声音。 Writing non-speech sounds into captions.

![声响标注 · Sound cue labeling — 在字幕里写出非语言声音。 Writing non-speech sounds into captions.](figures/56-03.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“声响标注”检查画外声的来源与时点。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Sound cue labeling to examine off-screen source and timing.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把门铃声标成“门铃响” | 关键声音来自画外 | 画外声的来源与时点 |
| Label the doorbell as “doorbell rings” | Key sound off screen | off-screen source and timing |

**初阶 · Beginner**

> 我在做「听障字幕与声响标注」。用一个虚构小例子教我什么是“声响标注”。把门铃声标成“门铃响”。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Captions and sound labels. Teach me “Sound cue labeling” with a small fictional example. Label the doorbell as “doorbell rings”. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「听障字幕与声响标注」的声响标注。A 版先这样做。把门铃声标成“门铃响”。B 版只改这个条件——关键声音来自画外。把变化与不变量分列。提交画外声的来源与时点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sound cue labeling in Captions and sound labels. Version A — Label the doorbell as “doorbell rings”. Change only this condition in B — Key sound off screen. Compare what changes and what holds. Document off-screen source and timing. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「听障字幕与声响标注」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查声响标注。把门铃声标成“门铃响”。先记录原判断，再引入情境“关键声音来自画外”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核画外声的来源与时点。解释取舍时考虑这一点——听障观众无法从画面得知来源。未实测的部分写成待验证假设。

> Review Captions and sound labels in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Sound cue labeling. Label the doorbell as “doorbell rings”. Record the initial decision before the change “Key sound off screen”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify off-screen source and timing. Justify your decision in light of this observation — Deaf viewers cannot infer the source from visuals alone. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

听障观众无法从画面得知来源。
Deaf viewers cannot infer the source from visuals alone.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“关键声音来自画外”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Key sound off screen”?


---

<a id="t56-04"></a>

## 56.04　影视口述影像 · Audio description

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-04) · [Original EN](56.md#en-56-04)　/　[课程对读 · Courses](#courses)

**口述影像 · Audio description**　为视频补说画面动作。 Narrating visual actions in video.

![口述影像 · Audio description — 为视频补说画面动作。 Narrating visual actions in video.](figures/56-04.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“口述影像”检查不遮挡对白的替代方案。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Audio description to examine description option preserving speech.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 找到不遮挡对白的空隙，描述能看见的动作 | 对白占满空隙 | 不遮挡对白的替代方案 |
| Use a gap in dialogue to describe a visible action | No dialogue gaps | description option preserving speech |

**初阶 · Beginner**

> 我在做「影视口述影像」。用一个虚构小例子教我什么是“口述影像”。找到不遮挡对白的空隙，描述能看见的动作。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Audio description. Teach me “Audio description” with a small fictional example. Use a gap in dialogue to describe a visible action. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「影视口述影像」的口述影像。A 版先这样做。找到不遮挡对白的空隙，描述能看见的动作。B 版只改这个条件——对白占满空隙。把变化与不变量分列。提交不遮挡对白的替代方案。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Audio description in Audio description. Version A — Use a gap in dialogue to describe a visible action. Change only this condition in B — No dialogue gaps. Compare what changes and what holds. Document description option preserving speech. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「影视口述影像」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查口述影像。找到不遮挡对白的空隙，描述能看见的动作。先记录原判断，再引入情境“对白占满空隙”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核不遮挡对白的替代方案。解释取舍时考虑这一点——先讲影响剧情的可见信息，避免替观众猜测人物想法。未实测的部分写成待验证假设。

> Review Audio description in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Audio description. Use a gap in dialogue to describe a visible action. Record the initial decision before the change “No dialogue gaps”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify description option preserving speech. Justify your decision in light of this observation — Prioritizing visible plot details avoids interpreting a character’s thoughts for the audience. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

先讲影响剧情的可见信息，避免替观众猜测人物想法。
Prioritizing visible plot details avoids interpreting a character’s thoughts for the audience.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“对白占满空隙”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “No dialogue gaps”?


---

<a id="t56-05"></a>

## 56.05　键盘操作与焦点检查 · Keyboard and focus audits

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-05) · [Original EN](56.md#en-56-05)　/　[课程对读 · Courses](#courses)

**焦点顺序 · Focus order**　键盘 Tab 键的访问次序。 The sequence reached by pressing Tab.

![焦点顺序 · Focus order — 键盘 Tab 键的访问次序。 The sequence reached by pressing Tab.](figures/56-05.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“焦点顺序”检查关闭后实际返回的焦点。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Focus order to examine focus destination after dismissal.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 调整按钮 DOM 顺序使 Tab 合理 | 弹窗关闭后失焦 | 关闭后实际返回的焦点 |
| Reorder buttons so Tab follows the layout | Focus lost on close | focus destination after dismissal |

**初阶 · Beginner**

> 我在做「键盘操作与焦点检查」。用一个虚构小例子教我什么是“焦点顺序”。调整按钮 DOM 顺序使 Tab 合理。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Keyboard and focus audits. Teach me “Focus order” with a small fictional example. Reorder buttons so Tab follows the layout. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「键盘操作与焦点检查」的焦点顺序。A 版先这样做。调整按钮 DOM 顺序使 Tab 合理。B 版只改这个条件——弹窗关闭后失焦。把变化与不变量分列。提交关闭后实际返回的焦点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Focus order in Keyboard and focus audits. Version A — Reorder buttons so Tab follows the layout. Change only this condition in B — Focus lost on close. Compare what changes and what holds. Document focus destination after dismissal. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「键盘操作与焦点检查」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查焦点顺序。调整按钮 DOM 顺序使 Tab 合理。先记录原判断，再引入情境“弹窗关闭后失焦”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核关闭后实际返回的焦点。解释取舍时考虑这一点——跳错焦点会让表单难以完成。未实测的部分写成待验证假设。

> Review Keyboard and focus audits in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Focus order. Reorder buttons so Tab follows the layout. Record the initial decision before the change “Focus lost on close”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify focus destination after dismissal. Justify your decision in light of this observation — Wrong focus jumps make forms hard to finish. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳错焦点会让表单难以完成。
Wrong focus jumps make forms hard to finish.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“弹窗关闭后失焦”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Focus lost on close”?


---

<a id="t56-06"></a>

## 56.06　屏幕阅读器体验走查 · Screen reader reviews

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-06) · [Original EN](56.md#en-56-06)　/　[课程对读 · Courses](#courses)

**朗读断句 · Reader phrasing**　屏幕阅读器如何停顿与分组。 How a screen reader pauses and groups content.

![朗读断句 · Reader phrasing — 屏幕阅读器如何停顿与分组。 How a screen reader pauses and groups content.](figures/56-06.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“朗读断句”检查数字分组后的复述结果。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Reader phrasing to examine restated grouped digits.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 实际试听地址中的地名、门牌和邮编如何分组 | 长串数字连读 | 数字分组后的复述结果 |
| Listen to how a reader groups the place, building number and postal code | Unbroken digits | restated grouped digits |

**初阶 · Beginner**

> 我在做「屏幕阅读器体验走查」。用一个虚构小例子教我什么是“朗读断句”。实际试听地址中的地名、门牌和邮编如何分组。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Screen reader reviews. Teach me “Reader phrasing” with a small fictional example. Listen to how a reader groups the place, building number and postal code. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「屏幕阅读器体验走查」的朗读断句。A 版先这样做。实际试听地址中的地名、门牌和邮编如何分组。B 版只改这个条件——长串数字连读。把变化与不变量分列。提交数字分组后的复述结果。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Reader phrasing in Screen reader reviews. Version A — Listen to how a reader groups the place, building number and postal code. Change only this condition in B — Unbroken digits. Compare what changes and what holds. Document restated grouped digits. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「屏幕阅读器体验走查」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查朗读断句。实际试听地址中的地名、门牌和邮编如何分组。先记录原判断，再引入情境“长串数字连读”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核数字分组后的复述结果。解释取舍时考虑这一点——整段连读会混淆数字与文字。未实测的部分写成待验证假设。

> Review Screen reader reviews in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Reader phrasing. Listen to how a reader groups the place, building number and postal code. Record the initial decision before the change “Unbroken digits”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify restated grouped digits. Justify your decision in light of this observation — Continuous reading blurs numbers and words. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

整段连读会混淆数字与文字。
Continuous reading blurs numbers and words.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“长串数字连读”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Unbroken digits”?


---

<a id="t56-07"></a>

## 56.07　色觉差异与对比度检查 · Color and contrast checks

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-07) · [Original EN](56.md#en-56-07)　/　[课程对读 · Courses](#courses)

**对比度 · Contrast ratio**　依据两种颜色的相对亮度计算的比值。 Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio — 依据两种颜色的相对亮度计算的比值。 Ratio computed from the relative luminances of two colors.](figures/56-07.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“对比度”检查去色后仍可辨认的状态。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Contrast ratio to examine state recognisable without colour.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较同一背景上两种文字颜色，记录实测比值 | 状态只靠色相 | 去色后仍可辨认的状态 |
| Compare two text colors on one background and record measured ratios | Hue-only status | state recognisable without colour |

**初阶 · Beginner**

> 我在做「色觉差异与对比度检查」。用一个虚构小例子教我什么是“对比度”。比较同一背景上两种文字颜色，记录实测比值。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Color and contrast checks. Teach me “Contrast ratio” with a small fictional example. Compare two text colors on one background and record measured ratios. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「色觉差异与对比度检查」的对比度。A 版先这样做。比较同一背景上两种文字颜色，记录实测比值。B 版只改这个条件——状态只靠色相。把变化与不变量分列。提交去色后仍可辨认的状态。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Contrast ratio in Color and contrast checks. Version A — Compare two text colors on one background and record measured ratios. Change only this condition in B — Hue-only status. Compare what changes and what holds. Document state recognisable without colour. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「色觉差异与对比度检查」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查对比度。比较同一背景上两种文字颜色，记录实测比值。先记录原判断，再引入情境“状态只靠色相”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核去色后仍可辨认的状态。解释取舍时考虑这一点——低对比让弱视者费力辨认。未实测的部分写成待验证假设。

> Review Color and contrast checks in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Contrast ratio. Compare two text colors on one background and record measured ratios. Record the initial decision before the change “Hue-only status”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify state recognisable without colour. Justify your decision in light of this observation — Low contrast strains low-vision readers. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

低对比让弱视者费力辨认。
Low contrast strains low-vision readers.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“状态只靠色相”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Hue-only status”?


---

<a id="t56-08"></a>

## 56.08　无障碍 PDF、文档与演示 · Accessible documents and slides

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-08) · [Original EN](56.md#en-56-08)　/　[课程对读 · Courses](#courses)

**标签结构 · Tagged structure**　PDF 里的语义层级标记。 Semantic hierarchy marks inside a PDF.

![标签结构 · Tagged structure — PDF 里的语义层级标记。 Semantic hierarchy marks inside a PDF.](figures/56-08.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“标签结构”检查标题层级与实际阅读顺序。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Tagged structure to examine heading outline and reading order.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 导出时保留标题与列表标签 | 标题层级跳一级 | 标题层级与实际阅读顺序 |
| Keep heading and list tags during export | Heading level skipped | heading outline and reading order |

**初阶 · Beginner**

> 我在做「无障碍 PDF、文档与演示」。用一个虚构小例子教我什么是“标签结构”。导出时保留标题与列表标签。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Accessible documents and slides. Teach me “Tagged structure” with a small fictional example. Keep heading and list tags during export. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「无障碍 PDF、文档与演示」的标签结构。A 版先这样做。导出时保留标题与列表标签。B 版只改这个条件——标题层级跳一级。把变化与不变量分列。提交标题层级与实际阅读顺序。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Tagged structure in Accessible documents and slides. Version A — Keep heading and list tags during export. Change only this condition in B — Heading level skipped. Compare what changes and what holds. Document heading outline and reading order. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「无障碍 PDF、文档与演示」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查标签结构。导出时保留标题与列表标签。先记录原判断，再引入情境“标题层级跳一级”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核标题层级与实际阅读顺序。解释取舍时考虑这一点——无标签文件会被读成乱序文本。未实测的部分写成待验证假设。

> Review Accessible documents and slides in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Tagged structure. Keep heading and list tags during export. Record the initial decision before the change “Heading level skipped”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify heading outline and reading order. Justify your decision in light of this observation — Untagged files read as disordered text. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

无标签文件会被读成乱序文本。
Untagged files read as disordered text.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“标题层级跳一级”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Heading level skipped”?


---

<a id="t56-09"></a>

## 56.09　易读版与低识字门槛表达 · Easy-read communication

**[加练 B19　把任务改成一次只看一步 · Single-step task guidance · Practice](guides/PRACTICE.md#b19)**

> 把[复杂任务]改成每次只出现一个动作的引导。每步给一个完成信号、暂停点和回来后第一句提示。

> Guide [complex task] one action at a time. Give each step a completion cue, pause point and resumption prompt.

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-09) · [Original EN](56.md#en-56-09)　/　[课程对读 · Courses](#courses)

**短句改写 · Short sentence rewrite**　把长句拆成简单句。 Breaking long sentences into simple ones.

![短句改写 · Short sentence rewrite — 把长句拆成简单句。 Breaking long sentences into simple ones.](figures/56-09.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“短句改写”检查短句中必须保留的限定。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Short sentence rewrite to examine qualification retained in the short version.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把复合从句改成两个短句 | 删词后失去限定 | 短句中必须保留的限定 |
| Turn the compound clause into two short sentences | Qualifier lost | qualification retained in the short version |

**初阶 · Beginner**

> 我在做「易读版与低识字门槛表达」。用一个虚构小例子教我什么是“短句改写”。把复合从句改成两个短句。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Easy-read communication. Teach me “Short sentence rewrite” with a small fictional example. Turn the compound clause into two short sentences. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「易读版与低识字门槛表达」的短句改写。A 版先这样做。把复合从句改成两个短句。B 版只改这个条件——删词后失去限定。把变化与不变量分列。提交短句中必须保留的限定。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Short sentence rewrite in Easy-read communication. Version A — Turn the compound clause into two short sentences. Change only this condition in B — Qualifier lost. Compare what changes and what holds. Document qualification retained in the short version. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「易读版与低识字门槛表达」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查短句改写。把复合从句改成两个短句。先记录原判断，再引入情境“删词后失去限定”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核短句中必须保留的限定。解释取舍时考虑这一点——长句增加工作记忆负担。未实测的部分写成待验证假设。

> Review Easy-read communication in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Short sentence rewrite. Turn the compound clause into two short sentences. Record the initial decision before the change “Qualifier lost”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify qualification retained in the short version. Justify your decision in light of this observation — Long sentences overload working memory. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

长句增加工作记忆负担。
Long sentences overload working memory.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“删词后失去限定”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Qualifier lost”?


---

<a id="t56-10"></a>

## 56.10　适老界面与大字版 · Large print and age-friendly interfaces

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1089　老年人手机个性化设置与交接 · Personalized phone setup](prompts/cases-41.md#c1089)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-41.md#c1089)

> 依[本人偏好]写字体、常用入口和撤销步骤，保留本人操作权。
>
> Adapt text, shortcuts and undo to [preferences] while preserving user control.

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-10) · [Original EN](56.md#en-56-10)　/　[课程对读 · Courses](#courses)

**触控目标 · Touch target**　屏幕上响应触摸的区域。 An area on screen that responds to touch.

![触控目标 · Touch target — 屏幕上响应触摸的区域。 An area on screen that responds to touch.](figures/56-10.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“触控目标”检查相邻目标的间距与误触记录。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Touch target to examine spacing and accidental hits.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 画出图标与可点击边界，检查相邻区域是否重叠 | 相邻目标太近 | 相邻目标的间距与误触记录 |
| Outline icons and their hit areas and check neighboring targets for overlap | Targets too close | spacing and accidental hits |

**初阶 · Beginner**

> 我在做「适老界面与大字版」。用一个虚构小例子教我什么是“触控目标”。画出图标与可点击边界，检查相邻区域是否重叠。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Large print and age-friendly interfaces. Teach me “Touch target” with a small fictional example. Outline icons and their hit areas and check neighboring targets for overlap. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「适老界面与大字版」的触控目标。A 版先这样做。画出图标与可点击边界，检查相邻区域是否重叠。B 版只改这个条件——相邻目标太近。把变化与不变量分列。提交相邻目标的间距与误触记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Touch target in Large print and age-friendly interfaces. Version A — Outline icons and their hit areas and check neighboring targets for overlap. Change only this condition in B — Targets too close. Compare what changes and what holds. Document spacing and accidental hits. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「适老界面与大字版」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查触控目标。画出图标与可点击边界，检查相邻区域是否重叠。先记录原判断，再引入情境“相邻目标太近”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核相邻目标的间距与误触记录。解释取舍时考虑这一点——目标太小会误触相邻项。未实测的部分写成待验证假设。

> Review Large print and age-friendly interfaces in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Touch target. Outline icons and their hit areas and check neighboring targets for overlap. Record the initial decision before the change “Targets too close”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify spacing and accidental hits. Justify your decision in light of this observation — Targets that are too small cause accidental taps. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

目标太小会误触相邻项。
Targets that are too small cause accidental taps.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“相邻目标太近”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Targets too close”?


---

<a id="t56-11"></a>

## 56.11　无障碍活动与路线说明 · Accessible event and travel information

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-11) · [Original EN](56.md#en-56-11)　/　[课程对读 · Courses](#courses)

**路线提示 · Route cues**　步行指引里的地标与方向。 Landmarks and directions in walking guidance.

![路线提示 · Route cues — 步行指引里的地标与方向。 Landmarks and directions in walking guidance.](figures/56-11.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“路线提示”检查颜色之外的方向或地标。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Route cues to examine direction or landmark beyond colour.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 写明“过斑马线后左转” | 指引只写颜色 | 颜色之外的方向或地标 |
| State “cross the zebra crossing then turn left” | Colour-only directions | direction or landmark beyond colour |

**初阶 · Beginner**

> 我在做「无障碍活动与路线说明」。用一个虚构小例子教我什么是“路线提示”。写明“过斑马线后左转”。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Accessible event and travel information. Teach me “Route cues” with a small fictional example. State “cross the zebra crossing then turn left”. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「无障碍活动与路线说明」的路线提示。A 版先这样做。写明“过斑马线后左转”。B 版只改这个条件——指引只写颜色。把变化与不变量分列。提交颜色之外的方向或地标。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Route cues in Accessible event and travel information. Version A — State “cross the zebra crossing then turn left”. Change only this condition in B — Colour-only directions. Compare what changes and what holds. Document direction or landmark beyond colour. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「无障碍活动与路线说明」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查路线提示。写明“过斑马线后左转”。先记录原判断，再引入情境“指引只写颜色”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核颜色之外的方向或地标。解释取舍时考虑这一点——模糊方向会让访客迷路。未实测的部分写成待验证假设。

> Review Accessible event and travel information in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Route cues. State “cross the zebra crossing then turn left”. Record the initial decision before the change “Colour-only directions”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify direction or landmark beyond colour. Justify your decision in light of this observation — Vague directions leave visitors lost. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

模糊方向会让访客迷路。
Vague directions leave visitors lost.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“指引只写颜色”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Colour-only directions”?


---

<a id="t56-12"></a>

## 56.12　包容性用词与文化审校 · Inclusive and cultural review

[本章目录 · Tasks](#tasks)　/　[原课中文](56.md#zh-56-12) · [Original EN](56.md#en-56-12)　/　[课程对读 · Courses](#courses)

**称谓审校 · Inclusive wording review**　检查性别与身份用词是否中性。 Checking whether gender and identity terms are neutral.

![称谓审校 · Inclusive wording review — 检查性别与身份用词是否中性。 Checking whether gender and identity terms are neutral.](figures/56-12.png)

**课程方法 · Course lens**　[华盛顿大学 · University of Washington — 无障碍计算课程 · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

把应用可达性、残障体验与计算技术设计结合起来。 本题用“称谓审校”检查本人认可的称谓与替换范围。
Bring accessible applications and disability perspectives into computing design. For this exercise, use Inclusive wording review to examine preferred term and replacement scope.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 不需要性别信息时，尝试用“申请人”等具体角色名 | 当事人偏好另一称谓 | 本人认可的称谓与替换范围 |
| Try a role such as “applicant” when gender is irrelevant | Preferred term differs | preferred term and replacement scope |

**初阶 · Beginner**

> 我在做「包容性用词与文化审校」。用一个虚构小例子教我什么是“称谓审校”。不需要性别信息时，尝试用“申请人”等具体角色名。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Inclusive and cultural review. Teach me “Inclusive wording review” with a small fictional example. Try a role such as “applicant” when gender is irrelevant. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「包容性用词与文化审校」的称谓审校。A 版先这样做。不需要性别信息时，尝试用“申请人”等具体角色名。B 版只改这个条件——当事人偏好另一称谓。把变化与不变量分列。提交本人认可的称谓与替换范围。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Inclusive wording review in Inclusive and cultural review. Version A — Try a role such as “applicant” when gender is irrelevant. Change only this condition in B — Preferred term differs. Compare what changes and what holds. Document preferred term and replacement scope. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以无障碍评审员的视角评审「包容性用词与文化审校」。材料为[内容、使用环境、目标任务和辅助方式]。本题要检查称谓审校。不需要性别信息时，尝试用“申请人”等具体角色名。先记录原判断，再引入情境“当事人偏好另一称谓”。分别在缺少一种感官线索和不用鼠标的条件下复核，标出待用户验证项。给出原版问题、等效替代和验证方法。重点复核本人认可的称谓与替换范围。解释取舍时考虑这一点——明确角色能减少无依据的身份假设，同时保留当事人表达的称谓偏好。未实测的部分写成待验证假设。

> Review Inclusive and cultural review in the role of the accessibility reviewer using fictional or redacted material. Use [Content, context, task and access method]. Focus on Inclusive wording review. Try a role such as “applicant” when gender is irrelevant. Record the initial decision before the change “Preferred term differs”. Check without one sensory cue and without a mouse. Flag what needs user testing. Identify a barrier, an equivalent alternative and how to test it. Verify preferred term and replacement scope. Justify your decision in light of this observation — A specific role avoids assumptions while respecting stated preferences. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

明确角色能减少无依据的身份假设，同时保留当事人表达的称谓偏好。
A specific role avoids assumptions while respecting stated preferences.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“当事人偏好另一称谓”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Preferred term differs”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**57　建筑、土木与城市规划 · Architecture, civil engineering & urban planning**](studio-57.md)
