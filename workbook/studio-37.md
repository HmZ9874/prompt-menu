<a id="start"></a>

# 37　网站、应用与交互设计 · Web, app & UX design　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](37.md)　/　[14 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**界面成功率 · Task success**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![界面成功率 · Task success — 8 / 10 · 5 / 10 · A 找到入口 · Found entry · B 完成任务 · Finished · 找到入口和完成操作需要分别记录。 · Entry discovery and completion are separate.](figures/studio-37.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**斯坦福大学 · Stanford University**　[CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。
Move from needfinding and ideation through low- and medium-fidelity prototypes.

**哈佛大学数字无障碍团队 · Harvard Digital Accessibility**　[设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order.

**课程分析 · Analysis**

原型测试说明用户能否完成任务，组件审查能解释某类用户在哪里失去提示。记录错误恢复路径和成功路径。
Prototyping tests task completion. A component audit can locate missing cues. Record error recovery alongside the successful path.

**课堂评议 · Critique**

保留目标任务，交换两张纸面原型的入口位置。首次点击和最终完成是否支持同一选择？
Keep the task and relocate the entry on two paper prototypes. Do first click and completion favour the same version?

**两轮提交 · Two submissions**

1. 按用户动作给出页面状态和反馈，解释关键控件的位置。
   Show states and feedback by user action and explain placement of important controls.
2. 走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。
   Walk through success and error recovery and check keyboard order and readability.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 37.01 | [站点地图与信息架构 · Sitemaps and information architecture](#t37-01) | 类别名称相近 · Similar category names |
| 37.02 | [用户旅程与服务蓝图 · Journey maps and service blueprints](#t37-02) | 交接从线下改为线上 · Online handoff |
| 37.03 | [关键任务流程与线框图 · Task flows and wireframes](#t37-03) | 未登录用户进入 · Signed-out visitor |
| 37.04 | [网页首页与落地页布局 · Home and landing page layouts](#t37-04) | 标题缩为一行 · One-line headline |
| 37.05 | [移动应用页面与导航 · Mobile navigation and screens](#t37-05) | 末个标签超出屏宽 · Final tab clipped |
| 37.06 | [登录、表单与错误提示 · Sign-in, forms and errors](#t37-06) | 输入前后有空格 · Leading and trailing spaces |
| 37.07 | [后台管理与仪表盘布局 · Admin and dashboard layouts](#t37-07) | 两个主按钮同样醒目 · Two equal primary actions |
| 37.08 | [界面微文案与新手引导 · UX writing and onboarding](#t37-08) | 数据尚未加载 · Still loading |
| 37.09 | [多端响应式布局 · Responsive layouts](#t37-09) | 设备旋转为横屏 · Landscape orientation |
| 37.10 | [组件库与设计规范 · Component libraries and design systems](#t37-10) | 组件增加禁用状态 · Disabled variant |
| 37.11 | [深色主题与配色适配 · Dark themes and color modes](#t37-11) | 深色主题切换 · Dark theme |
| 37.12 | [交互原型与微动效 · Prototypes and microinteractions](#t37-12) | 减少动态效果开启 · Reduced motion enabled |
| 37.13 | [可用性测试与改版 · Usability studies and redesign](#t37-13) | 用户中途求助 · Help requested |
| 37.14 | [设计交付与还原验收 · Design handoff and QA](#t37-14) | 开发端用不同单位 · Implementation uses other units |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　UXCascade 把模拟用户的目标、特征、结果与具体界面问题联系起来。 **课堂应用与边界**　把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。
  - UXCascade links simulated goals, traits and outcomes to interface issues. **Application and limits**　Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.
- [R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　研究比较初学者在并行原型试验前后如何为选择辩护，涉及吸引力、可行性及成本。 **课堂应用与边界**　保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。
  - A study considers how novices justify choices before and after parallel prototyping across appeal, feasibility and cost. **Application and limits**　Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference.
- [R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　ADCanvas 将对话、键盘播放控制和读屏可用的纯文本编辑结合，支持口述影像创作。 **课堂应用与边界**　连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。
  - ADCanvas combines dialogue, keyboard playback and screen-reader-friendly editing for audio-description authoring. **Application and limits**　Test revision and undo as well. A text alternative cannot demonstrate full workflow access.

---

<a id="t37-01"></a>

## 37.01　站点地图与信息架构 · Sitemaps and information architecture

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-01) · [Original EN](37.md#en-37-01)　/　[课程对读 · Courses](#courses)

**卡片分类 · Card sorting**　让用户自由归组内容项以发现心智模型。 Ask users to group content items freely to reveal their mental model.

![卡片分类 · Card sorting — 让用户自由归组内容项以发现心智模型。 Ask users to group content items freely to reveal their mental model.](figures/37-01.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“卡片分类”检查被混放的卡片和类别。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Card sorting to examine confused cards and categories.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把现有栏目名打印成卡片请受试者分组命名 | 类别名称相近 | 被混放的卡片和类别 |
| Print current section names as cards and ask participants to group and label them | Similar category names | confused cards and categories |

**初阶 · Beginner**

> 我在做「站点地图与信息架构」。用一个虚构小例子教我什么是“卡片分类”。把现有栏目名打印成卡片请受试者分组命名。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Sitemaps and information architecture. Teach me “Card sorting” with a small fictional example. Print current section names as cards and ask participants to group and label them. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「站点地图与信息架构」的卡片分类。A 版先这样做。把现有栏目名打印成卡片请受试者分组命名。B 版只改这个条件——类别名称相近。把变化与不变量分列。提交被混放的卡片和类别。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Card sorting in Sitemaps and information architecture. Version A — Print current section names as cards and ask participants to group and label them. Change only this condition in B — Similar category names. Compare what changes and what holds. Document confused cards and categories. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「站点地图与信息架构」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查卡片分类。把现有栏目名打印成卡片请受试者分组命名。先记录原判断，再引入情境“类别名称相近”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核被混放的卡片和类别。解释取舍时考虑这一点——沿用旧目录会让新用户找不到功能。未实测的部分写成待验证假设。

> Review Sitemaps and information architecture in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Card sorting. Print current section names as cards and ask participants to group and label them. Record the initial decision before the change “Similar category names”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify confused cards and categories. Justify your decision in light of this observation — Keeping legacy menus hides features from new users. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

沿用旧目录会让新用户找不到功能。
Keeping legacy menus hides features from new users.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“类别名称相近”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Similar category names”?


---

<a id="t37-02"></a>

## 37.02　用户旅程与服务蓝图 · Journey maps and service blueprints

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-02) · [Original EN](37.md#en-37-02)　/　[课程对读 · Courses](#courses)

**触点清单 · Touchpoint inventory**　记录用户完成目标时接触的所有环节。 List every point where the user interacts while completing a goal.

![触点清单 · Touchpoint inventory — 记录用户完成目标时接触的所有环节。 List every point where the user interacts while completing a goal.](figures/37-02.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“触点清单”检查线上交接的确认信号。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Touchpoint inventory to examine digital handover confirmation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出从搜索到售后客服的全部接触点 | 交接从线下改为线上 | 线上交接的确认信号 |
| List all contact points from search through after-sale support | Online handoff | digital handover confirmation |

**初阶 · Beginner**

> 我在做「用户旅程与服务蓝图」。用一个虚构小例子教我什么是“触点清单”。列出从搜索到售后客服的全部接触点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Journey maps and service blueprints. Teach me “Touchpoint inventory” with a small fictional example. List all contact points from search through after-sale support. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「用户旅程与服务蓝图」的触点清单。A 版先这样做。列出从搜索到售后客服的全部接触点。B 版只改这个条件——交接从线下改为线上。把变化与不变量分列。提交线上交接的确认信号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Touchpoint inventory in Journey maps and service blueprints. Version A — List all contact points from search through after-sale support. Change only this condition in B — Online handoff. Compare what changes and what holds. Document digital handover confirmation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「用户旅程与服务蓝图」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查触点清单。列出从搜索到售后客服的全部接触点。先记录原判断，再引入情境“交接从线下改为线上”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核线上交接的确认信号。解释取舍时考虑这一点——漏掉线下门店会遗漏真实抱怨来源。未实测的部分写成待验证假设。

> Review Journey maps and service blueprints in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Touchpoint inventory. List all contact points from search through after-sale support. Record the initial decision before the change “Online handoff”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify digital handover confirmation. Justify your decision in light of this observation — Missing the store visit misses real complaint sources. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

漏掉线下门店会遗漏真实抱怨来源。
Missing the store visit misses real complaint sources.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“交接从线下改为线上”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Online handoff”?


---

<a id="t37-03"></a>

## 37.03　关键任务流程与线框图 · Task flows and wireframes

**[加练 B07　草图转交互状态 · Wireframes to interaction states · Practice](guides/PRACTICE.md#b07)**

> 根据[手绘网页]给每个控件编号。写出点击后的内容、返回位置、加载中、空白和失败状态，未知流程先提问。

> Number the controls in [sketch]. Define click results, return locations, loading, empty and failure states. Ask about unknown flows.

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-03) · [Original EN](37.md#en-37-03)　/　[课程对读 · Courses](#courses)

**关键用户路径 · Critical user journey**　用户最常且必须成功完成的任务路线。 The most frequent task route that must succeed.

![关键用户路径 · Critical user journey — 用户最常且必须成功完成的任务路线。 The most frequent task route that must succeed.](figures/37-03.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“关键用户路径”检查首次被要求登录的位置。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Critical user journey to examine first authentication prompt.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 画出注册到首次下单的每一步 | 未登录用户进入 | 首次被要求登录的位置 |
| Draw every step from sign-up to first purchase | Signed-out visitor | first authentication prompt |

**初阶 · Beginner**

> 我在做「关键任务流程与线框图」。用一个虚构小例子教我什么是“关键用户路径”。画出注册到首次下单的每一步。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Task flows and wireframes. Teach me “Critical user journey” with a small fictional example. Draw every step from sign-up to first purchase. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「关键任务流程与线框图」的关键用户路径。A 版先这样做。画出注册到首次下单的每一步。B 版只改这个条件——未登录用户进入。把变化与不变量分列。提交首次被要求登录的位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Critical user journey in Task flows and wireframes. Version A — Draw every step from sign-up to first purchase. Change only this condition in B — Signed-out visitor. Compare what changes and what holds. Document first authentication prompt. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「关键任务流程与线框图」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查关键用户路径。画出注册到首次下单的每一步。先记录原判断，再引入情境“未登录用户进入”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核首次被要求登录的位置。解释取舍时考虑这一点——优化冷门页面却忽略支付失败会损失收入。未实测的部分写成待验证假设。

> Review Task flows and wireframes in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Critical user journey. Draw every step from sign-up to first purchase. Record the initial decision before the change “Signed-out visitor”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify first authentication prompt. Justify your decision in light of this observation — Polishing rare pages while ignoring checkout failures loses revenue. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

优化冷门页面却忽略支付失败会损失收入。
Polishing rare pages while ignoring checkout failures loses revenue.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“未登录用户进入”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “Signed-out visitor”?


---

<a id="t37-04"></a>

## 37.04　网页首页与落地页布局 · Home and landing page layouts

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-04) · [Original EN](37.md#en-37-04)　/　[课程对读 · Courses](#courses)

**首屏价值主张 · Above-fold value proposition**　打开页面立刻传达产品解决什么问题。 State what problem the product solves immediately on load.

![首屏价值主张 · Above-fold value proposition — 打开页面立刻传达产品解决什么问题。 State what problem the product solves immediately on load.](figures/37-04.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“首屏价值主张”检查单行标题保留的用户收益。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Above-fold value proposition to examine benefit retained in one line.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用一句话说明为谁解决什么痛点 | 标题缩为一行 | 单行标题保留的用户收益 |
| Write one sentence naming who gets which pain solved | One-line headline | benefit retained in one line |

**初阶 · Beginner**

> 我在做「网页首页与落地页布局」。用一个虚构小例子教我什么是“首屏价值主张”。用一句话说明为谁解决什么痛点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Home and landing page layouts. Teach me “Above-fold value proposition” with a small fictional example. Write one sentence naming who gets which pain solved. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「网页首页与落地页布局」的首屏价值主张。A 版先这样做。用一句话说明为谁解决什么痛点。B 版只改这个条件——标题缩为一行。把变化与不变量分列。提交单行标题保留的用户收益。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Above-fold value proposition in Home and landing page layouts. Version A — Write one sentence naming who gets which pain solved. Change only this condition in B — One-line headline. Compare what changes and what holds. Document benefit retained in one line. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「网页首页与落地页布局」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查首屏价值主张。用一句话说明为谁解决什么痛点。先记录原判断，再引入情境“标题缩为一行”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核单行标题保留的用户收益。解释取舍时考虑这一点——用户如果看不出用途，就缺少继续探索的理由。未实测的部分写成待验证假设。

> Review Home and landing page layouts in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Above-fold value proposition. Write one sentence naming who gets which pain solved. Record the initial decision before the change “One-line headline”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify benefit retained in one line. Justify your decision in light of this observation — Visitors need a clear use case to decide whether to continue. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

用户如果看不出用途，就缺少继续探索的理由。
Visitors need a clear use case to decide whether to continue.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“标题缩为一行”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “One-line headline”?


---

<a id="t37-05"></a>

## 37.05　移动应用页面与导航 · Mobile navigation and screens

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-05) · [Original EN](37.md#en-37-05)　/　[课程对读 · Courses](#courses)

**底部标签栏 · Bottom tab bar**　移动端常驻的主要入口导航。 Permanent primary navigation at the bottom of mobile screens.

![底部标签栏 · Bottom tab bar — 移动端常驻的主要入口导航。 Permanent primary navigation at the bottom of mobile screens.](figures/37-05.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“底部标签栏”检查末项可见与可触区域。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Bottom tab bar to examine last tab visibility and target.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 只保留高频的主目的地，把低频设置移到次级页面 | 末个标签超出屏宽 | 末项可见与可触区域 |
| Reserve tabs for frequent destinations and move infrequent settings to a secondary screen | Final tab clipped | last tab visibility and target |

**初阶 · Beginner**

> 我在做「移动应用页面与导航」。用一个虚构小例子教我什么是“底部标签栏”。只保留高频的主目的地，把低频设置移到次级页面。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Mobile navigation and screens. Teach me “Bottom tab bar” with a small fictional example. Reserve tabs for frequent destinations and move infrequent settings to a secondary screen. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「移动应用页面与导航」的底部标签栏。A 版先这样做。只保留高频的主目的地，把低频设置移到次级页面。B 版只改这个条件——末个标签超出屏宽。把变化与不变量分列。提交末项可见与可触区域。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Bottom tab bar in Mobile navigation and screens. Version A — Reserve tabs for frequent destinations and move infrequent settings to a secondary screen. Change only this condition in B — Final tab clipped. Compare what changes and what holds. Document last tab visibility and target. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「移动应用页面与导航」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查底部标签栏。只保留高频的主目的地，把低频设置移到次级页面。先记录原判断，再引入情境“末个标签超出屏宽”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核末项可见与可触区域。解释取舍时考虑这一点——把深层设置放主导航会挤占核心任务。未实测的部分写成待验证假设。

> Review Mobile navigation and screens in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Bottom tab bar. Reserve tabs for frequent destinations and move infrequent settings to a secondary screen. Record the initial decision before the change “Final tab clipped”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify last tab visibility and target. Justify your decision in light of this observation — Putting deep settings in main nav crowds core tasks. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

把深层设置放主导航会挤占核心任务。
Putting deep settings in main nav crowds core tasks.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“末个标签超出屏宽”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Final tab clipped”?


---

<a id="t37-06"></a>

## 37.06　登录、表单与错误提示 · Sign-in, forms and errors

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-06) · [Original EN](37.md#en-37-06)　/　[课程对读 · Courses](#courses)

**字段级校验 · Field-level validation**　在具体输入项旁检查并说明错误。 Checking an individual field and explaining its error in context.

![字段级校验 · Field-level validation — 在具体输入项旁检查并说明错误。 Checking an individual field and explaining its error in context.](figures/37-06.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“字段级校验”检查空格处理前后的字段值。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Field-level validation to examine field before and after trimming.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 邮箱格式错误时在该框下方显示原因 | 输入前后有空格 | 空格处理前后的字段值 |
| Show the reason below the box when email format fails | Leading and trailing spaces | field before and after trimming |

**初阶 · Beginner**

> 我在做「登录、表单与错误提示」。用一个虚构小例子教我什么是“字段级校验”。邮箱格式错误时在该框下方显示原因。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Sign-in, forms and errors. Teach me “Field-level validation” with a small fictional example. Show the reason below the box when email format fails. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「登录、表单与错误提示」的字段级校验。A 版先这样做。邮箱格式错误时在该框下方显示原因。B 版只改这个条件——输入前后有空格。把变化与不变量分列。提交空格处理前后的字段值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Field-level validation in Sign-in, forms and errors. Version A — Show the reason below the box when email format fails. Change only this condition in B — Leading and trailing spaces. Compare what changes and what holds. Document field before and after trimming. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「登录、表单与错误提示」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查字段级校验。邮箱格式错误时在该框下方显示原因。先记录原判断，再引入情境“输入前后有空格”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核空格处理前后的字段值。解释取舍时考虑这一点——提交后才报错会让用户怀疑已填内容。未实测的部分写成待验证假设。

> Review Sign-in, forms and errors in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Field-level validation. Show the reason below the box when email format fails. Record the initial decision before the change “Leading and trailing spaces”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify field before and after trimming. Justify your decision in light of this observation — Reporting only after submit makes users doubt earlier entries. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

提交后才报错会让用户怀疑已填内容。
Reporting only after submit makes users doubt earlier entries.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“输入前后有空格”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Leading and trailing spaces”?


---

<a id="t37-07"></a>

## 37.07　后台管理与仪表盘布局 · Admin and dashboard layouts

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-07) · [Original EN](37.md#en-37-07)　/　[课程对读 · Courses](#courses)

**操作优先级 · Action priority**　把高频高影响按钮放在最显眼位置。 Place high-frequency high-impact buttons in the most visible spot.

![操作优先级 · Action priority — 把高频高影响按钮放在最显眼位置。 Place high-frequency high-impact buttons in the most visible spot.](figures/37-07.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“操作优先级”检查首击位置与用户意图。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Action priority to examine first click and intent.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把批量导出放在表格工具栏左侧 | 两个主按钮同样醒目 | 首击位置与用户意图 |
| Put bulk export on the left side of the table toolbar | Two equal primary actions | first click and intent |

**初阶 · Beginner**

> 我在做「后台管理与仪表盘布局」。用一个虚构小例子教我什么是“操作优先级”。把批量导出放在表格工具栏左侧。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Admin and dashboard layouts. Teach me “Action priority” with a small fictional example. Put bulk export on the left side of the table toolbar. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「后台管理与仪表盘布局」的操作优先级。A 版先这样做。把批量导出放在表格工具栏左侧。B 版只改这个条件——两个主按钮同样醒目。把变化与不变量分列。提交首击位置与用户意图。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Action priority in Admin and dashboard layouts. Version A — Put bulk export on the left side of the table toolbar. Change only this condition in B — Two equal primary actions. Compare what changes and what holds. Document first click and intent. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「后台管理与仪表盘布局」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查操作优先级。把批量导出放在表格工具栏左侧。先记录原判断，再引入情境“两个主按钮同样醒目”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核首击位置与用户意图。解释取舍时考虑这一点——把删除放最前容易误触清空数据。未实测的部分写成待验证假设。

> Review Admin and dashboard layouts in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Action priority. Put bulk export on the left side of the table toolbar. Record the initial decision before the change “Two equal primary actions”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify first click and intent. Justify your decision in light of this observation — Leading with delete invites accidental mass removal. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

把删除放最前容易误触清空数据。
Leading with delete invites accidental mass removal.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“两个主按钮同样醒目”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Two equal primary actions”?


---

<a id="t37-08"></a>

## 37.08　界面微文案与新手引导 · UX writing and onboarding

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-08) · [Original EN](37.md#en-37-08)　/　[课程对读 · Courses](#courses)

**空状态 · Empty state**　列表没有数据时告诉用户下一步做什么。 Tell users what to do next when a list has no data.

![空状态 · Empty state — 列表没有数据时告诉用户下一步做什么。 Tell users what to do next when a list has no data.](figures/37-08.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“空状态”检查加载中与无结果的不同提示。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Empty state to examine loading versus empty messages.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在新建项目页给出创建按钮和示例 | 数据尚未加载 | 加载中与无结果的不同提示 |
| Offer a create button and sample on the new project page | Still loading | loading versus empty messages |

**初阶 · Beginner**

> 我在做「界面微文案与新手引导」。用一个虚构小例子教我什么是“空状态”。在新建项目页给出创建按钮和示例。指出新手最容易看错的一处，用一句话教我检查。

> I am working on UX writing and onboarding. Teach me “Empty state” with a small fictional example. Offer a create button and sample on the new project page. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「界面微文案与新手引导」的空状态。A 版先这样做。在新建项目页给出创建按钮和示例。B 版只改这个条件——数据尚未加载。把变化与不变量分列。提交加载中与无结果的不同提示。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Empty state in UX writing and onboarding. Version A — Offer a create button and sample on the new project page. Change only this condition in B — Still loading. Compare what changes and what holds. Document loading versus empty messages. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「界面微文案与新手引导」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查空状态。在新建项目页给出创建按钮和示例。先记录原判断，再引入情境“数据尚未加载”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核加载中与无结果的不同提示。解释取舍时考虑这一点——空白屏幕会让用户以为系统故障。未实测的部分写成待验证假设。

> Review UX writing and onboarding in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Empty state. Offer a create button and sample on the new project page. Record the initial decision before the change “Still loading”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify loading versus empty messages. Justify your decision in light of this observation — A blank screen looks like a system failure. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

空白屏幕会让用户以为系统故障。
A blank screen looks like a system failure.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“数据尚未加载”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Still loading”?


---

<a id="t37-09"></a>

## 37.09　多端响应式布局 · Responsive layouts

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-09) · [Original EN](37.md#en-37-09)　/　[课程对读 · Courses](#courses)

**断点策略 · Breakpoint strategy**　依据内容重排而非设备宽度调整布局。 Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy — 依据内容重排而非设备宽度调整布局。 Rearrange content based on its needs rather than device width.](figures/37-09.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“断点策略”检查横屏后的内容重排顺序。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Breakpoint strategy to examine landscape order.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 测量各模块最小可读宽度再设断点 | 设备旋转为横屏 | 横屏后的内容重排顺序 |
| Measure minimum readable width of each module before setting breakpoints | Landscape orientation | landscape order |

**初阶 · Beginner**

> 我在做「多端响应式布局」。用一个虚构小例子教我什么是“断点策略”。测量各模块最小可读宽度再设断点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Responsive layouts. Teach me “Breakpoint strategy” with a small fictional example. Measure minimum readable width of each module before setting breakpoints. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「多端响应式布局」的断点策略。A 版先这样做。测量各模块最小可读宽度再设断点。B 版只改这个条件——设备旋转为横屏。把变化与不变量分列。提交横屏后的内容重排顺序。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Breakpoint strategy in Responsive layouts. Version A — Measure minimum readable width of each module before setting breakpoints. Change only this condition in B — Landscape orientation. Compare what changes and what holds. Document landscape order. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「多端响应式布局」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查断点策略。测量各模块最小可读宽度再设断点。先记录原判断，再引入情境“设备旋转为横屏”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核横屏后的内容重排顺序。解释取舍时考虑这一点——照搬手机平板桌面三档会浪费空间。未实测的部分写成待验证假设。

> Review Responsive layouts in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Breakpoint strategy. Measure minimum readable width of each module before setting breakpoints. Record the initial decision before the change “Landscape orientation”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify landscape order. Justify your decision in light of this observation — Copying phone tablet desktop tiers wastes space. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

照搬手机平板桌面三档会浪费空间。
Copying phone tablet desktop tiers wastes space.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“设备旋转为横屏”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Landscape orientation”?


---

<a id="t37-10"></a>

## 37.10　组件库与设计规范 · Component libraries and design systems

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-10) · [Original EN](37.md#en-37-10)　/　[课程对读 · Courses](#courses)

**组件变体 · Component variant**　同一控件在不同状态下的外观集合。 All visual states of the same control.

![组件变体 · Component variant — 同一控件在不同状态下的外观集合。 All visual states of the same control.](figures/37-10.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“组件变体”检查禁用原因的可发现性。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Component variant to examine discoverability of disabled reason.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为按钮定义默认悬停禁用加载四态 | 组件增加禁用状态 | 禁用原因的可发现性 |
| Define default hover disabled loading states for the button | Disabled variant | discoverability of disabled reason |

**初阶 · Beginner**

> 我在做「组件库与设计规范」。用一个虚构小例子教我什么是“组件变体”。为按钮定义默认悬停禁用加载四态。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Component libraries and design systems. Teach me “Component variant” with a small fictional example. Define default hover disabled loading states for the button. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「组件库与设计规范」的组件变体。A 版先这样做。为按钮定义默认悬停禁用加载四态。B 版只改这个条件——组件增加禁用状态。把变化与不变量分列。提交禁用原因的可发现性。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Component variant in Component libraries and design systems. Version A — Define default hover disabled loading states for the button. Change only this condition in B — Disabled variant. Compare what changes and what holds. Document discoverability of disabled reason. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「组件库与设计规范」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查组件变体。为按钮定义默认悬停禁用加载四态。先记录原判断，再引入情境“组件增加禁用状态”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核禁用原因的可发现性。解释取舍时考虑这一点——只画正常态会让开发自行猜测异常样式。未实测的部分写成待验证假设。

> Review Component libraries and design systems in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Component variant. Define default hover disabled loading states for the button. Record the initial decision before the change “Disabled variant”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify discoverability of disabled reason. Justify your decision in light of this observation — Drawing only normal state forces developers to guess error styles. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只画正常态会让开发自行猜测异常样式。
Drawing only normal state forces developers to guess error styles.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“组件增加禁用状态”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Disabled variant”?


---

<a id="t37-11"></a>

## 37.11　深色主题与配色适配 · Dark themes and color modes

**[加练 M041　主题切换时语义色怎么保留 · Maintain meaning across UI themes · Practice](fieldbook/practice-07.md#m041)**

> 把[浅色页面]的警告、禁用、选中、链接状态改到深色和高对比主题。逐项写颜色之外需要保留的形状或文字。

> Map warning, disabled, selected and link states in [screen] to dark and high-contrast themes. Specify non-color cues for each.

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-11) · [Original EN](37.md#en-37-11)　/　[课程对读 · Courses](#courses)

**对比度阈值 · Contrast threshold**　文字与背景亮度差达到可辨识下限。 Text and background brightness difference meets the legibility floor.

![对比度阈值 · Contrast threshold — 文字与背景亮度差达到可辨识下限。 Text and background brightness difference meets the legibility floor.](figures/37-11.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“对比度阈值”检查两种主题下同一文字对比度。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Contrast threshold to examine text contrast under both themes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用取色器核对正文对比度是否达标 | 深色主题切换 | 两种主题下同一文字对比度 |
| Use a color picker to verify body text contrast passes | Dark theme | text contrast under both themes |

**初阶 · Beginner**

> 我在做「深色主题与配色适配」。用一个虚构小例子教我什么是“对比度阈值”。用取色器核对正文对比度是否达标。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Dark themes and color modes. Teach me “Contrast threshold” with a small fictional example. Use a color picker to verify body text contrast passes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「深色主题与配色适配」的对比度阈值。A 版先这样做。用取色器核对正文对比度是否达标。B 版只改这个条件——深色主题切换。把变化与不变量分列。提交两种主题下同一文字对比度。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Contrast threshold in Dark themes and color modes. Version A — Use a color picker to verify body text contrast passes. Change only this condition in B — Dark theme. Compare what changes and what holds. Document text contrast under both themes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「深色主题与配色适配」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查对比度阈值。用取色器核对正文对比度是否达标。先记录原判断，再引入情境“深色主题切换”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核两种主题下同一文字对比度。解释取舍时考虑这一点——浅色灰字在白底上小字号难读。未实测的部分写成待验证假设。

> Review Dark themes and color modes in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Contrast threshold. Use a color picker to verify body text contrast passes. Record the initial decision before the change “Dark theme”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify text contrast under both themes. Justify your decision in light of this observation — Light gray text on white is hard to read at small sizes. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

浅色灰字在白底上小字号难读。
Light gray text on white is hard to read at small sizes.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“深色主题切换”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Dark theme”?


---

<a id="t37-12"></a>

## 37.12　交互原型与微动效 · Prototypes and microinteractions

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-12) · [Original EN](37.md#en-37-12)　/　[课程对读 · Courses](#courses)

**过渡时长 · Transition duration**　界面元素状态切换所用的毫秒数。 Milliseconds used when an element changes state.

![过渡时长 · Transition duration — 界面元素状态切换所用的毫秒数。 Milliseconds used when an element changes state.](figures/37-12.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“过渡时长”检查减动后剩余的状态反馈。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Transition duration to examine state cue under reduced motion.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 比较两种展开时长，记录能否连续操作和辨认内容来源 | 减少动态效果开启 | 减动后剩余的状态反馈 |
| Compare two expansion durations for ease of repeated use and clarity of spatial origin | Reduced motion enabled | state cue under reduced motion |

**初阶 · Beginner**

> 我在做「交互原型与微动效」。用一个虚构小例子教我什么是“过渡时长”。比较两种展开时长，记录能否连续操作和辨认内容来源。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Prototypes and microinteractions. Teach me “Transition duration” with a small fictional example. Compare two expansion durations for ease of repeated use and clarity of spatial origin. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「交互原型与微动效」的过渡时长。A 版先这样做。比较两种展开时长，记录能否连续操作和辨认内容来源。B 版只改这个条件——减少动态效果开启。把变化与不变量分列。提交减动后剩余的状态反馈。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Transition duration in Prototypes and microinteractions. Version A — Compare two expansion durations for ease of repeated use and clarity of spatial origin. Change only this condition in B — Reduced motion enabled. Compare what changes and what holds. Document state cue under reduced motion. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「交互原型与微动效」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查过渡时长。比较两种展开时长，记录能否连续操作和辨认内容来源。先记录原判断，再引入情境“减少动态效果开启”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核减动后剩余的状态反馈。解释取舍时考虑这一点——过长会拖慢操作，过短可能让人看不出新内容从哪儿来。未实测的部分写成待验证假设。

> Review Prototypes and microinteractions in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Transition duration. Compare two expansion durations for ease of repeated use and clarity of spatial origin. Record the initial decision before the change “Reduced motion enabled”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify state cue under reduced motion. Justify your decision in light of this observation — Long transitions delay actions, while very fast changes can hide where new content came from. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

过长会拖慢操作，过短可能让人看不出新内容从哪儿来。
Long transitions delay actions, while very fast changes can hide where new content came from.

**方法借鉴 · Method transfer**　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　/　[研究原文 · Source](https://dl.designresearchsociety.org/drs-conference-papers/drs2026/researchpapers/588)

保存被放弃的版本及触发改动的证据。新手的理由不代表用户偏好。 哪一点也适用于“减少动态效果开启”的情境？
Keep a rejected option and evidence that prompted change. Novice reasoning cannot stand for user preference. Which part transfers to the variation “Reduced motion enabled”?


---

<a id="t37-13"></a>

## 37.13　可用性测试与改版 · Usability studies and redesign

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-13) · [Original EN](37.md#en-37-13)　/　[课程对读 · Courses](#courses)

**任务完成率 · Task success rate**　受试者在规定时间内正确完成任务的比例。 Share of participants who complete the task correctly within time.

![任务完成率 · Task success rate — 受试者在规定时间内正确完成任务的比例。 Share of participants who complete the task correctly within time.](figures/37-13.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“任务完成率”检查独立完成和求助完成的人数。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Task success rate to examine assisted and independent completions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 让十位新用户独立完成预约并记录卡点 | 用户中途求助 | 独立完成和求助完成的人数 |
| Have ten new users book independently and log where they stall | Help requested | assisted and independent completions |

**初阶 · Beginner**

> 我在做「可用性测试与改版」。用一个虚构小例子教我什么是“任务完成率”。让十位新用户独立完成预约并记录卡点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Usability studies and redesign. Teach me “Task success rate” with a small fictional example. Have ten new users book independently and log where they stall. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「可用性测试与改版」的任务完成率。A 版先这样做。让十位新用户独立完成预约并记录卡点。B 版只改这个条件——用户中途求助。把变化与不变量分列。提交独立完成和求助完成的人数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Task success rate in Usability studies and redesign. Version A — Have ten new users book independently and log where they stall. Change only this condition in B — Help requested. Compare what changes and what holds. Document assisted and independent completions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「可用性测试与改版」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查任务完成率。让十位新用户独立完成预约并记录卡点。先记录原判断，再引入情境“用户中途求助”。写明无人协助、获得协助和未完成的分组规则。比较两种成功口径，说明哪一种更适合评价自助预约。把依据、判断、未决项放在同一张核对表里。重点复核独立完成和求助完成的人数。解释取舍时考虑这一点——只看美观评分会忽略真正阻碍使用的步骤。未实测的部分写成待验证假设。

> Review Usability studies and redesign in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Task success rate. Have ten new users book independently and log where they stall. Record the initial decision before the change “Help requested”. Define independent success, assisted success and failure. Compare two rates and justify which best reflects self-service booking. Group evidence, judgments and unresolved questions in a single checklist. Verify assisted and independent completions. Justify your decision in light of this observation — Judging aesthetics alone ignores steps that actually block use. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

只看美观评分会忽略真正阻碍使用的步骤。
Judging aesthetics alone ignores steps that actually block use.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“用户中途求助”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Help requested”?


---

<a id="t37-14"></a>

## 37.14　设计交付与还原验收 · Design handoff and QA

[本章目录 · Tasks](#tasks)　/　[原课中文](37.md#zh-37-14) · [Original EN](37.md#en-37-14)　/　[课程对读 · Courses](#courses)

**标注尺寸 · Dimension annotation**　在设计稿上标明间距与字号数值。 Mark spacing and font size values directly on the design file.

![标注尺寸 · Dimension annotation — 在设计稿上标明间距与字号数值。 Mark spacing and font size values directly on the design file.](figures/37-14.png)

**课程方法 · Course lens**　[哈佛大学数字无障碍团队 · Harvard Digital Accessibility — 设计系统审查 · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把系统级审查带到组件实例中。检查同一错误提示在键盘、视觉和读屏顺序中能否被找到。 本题用“标注尺寸”检查统一单位后的实际尺寸差。
Follow a design-system audit down to a component. Locate the same error by keyboard, visually and in reading order. For this exercise, use Dimension annotation to examine size difference in shared units.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在切图旁写明十六像素边距 | 开发端用不同单位 | 统一单位后的实际尺寸差 |
| Write sixteen pixel margin beside the exported asset | Implementation uses other units | size difference in shared units |

**初阶 · Beginner**

> 我在做「设计交付与还原验收」。用一个虚构小例子教我什么是“标注尺寸”。在切图旁写明十六像素边距。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Design handoff and QA. Teach me “Dimension annotation” with a small fictional example. Write sixteen pixel margin beside the exported asset. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「设计交付与还原验收」的标注尺寸。A 版先这样做。在切图旁写明十六像素边距。B 版只改这个条件——开发端用不同单位。把变化与不变量分列。提交统一单位后的实际尺寸差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Dimension annotation in Design handoff and QA. Version A — Write sixteen pixel margin beside the exported asset. Change only this condition in B — Implementation uses other units. Compare what changes and what holds. Document size difference in shared units. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「设计交付与还原验收」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查标注尺寸。在切图旁写明十六像素边距。先记录原判断，再引入情境“开发端用不同单位”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核统一单位后的实际尺寸差。解释取舍时考虑这一点——口头描述间距会导致开发反复返工。未实测的部分写成待验证假设。

> Review Design handoff and QA in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Dimension annotation. Write sixteen pixel margin beside the exported asset. Record the initial decision before the change “Implementation uses other units”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify size difference in shared units. Justify your decision in light of this observation — Verbal spacing descriptions cause repeated rework. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

口头描述间距会导致开发反复返工。
Verbal spacing descriptions cause repeated rework.

**方法借鉴 · Method transfer**　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　/　[研究原文 · Source](https://arxiv.org/abs/2602.07266)

连同修改和撤回一起走查。仅提供替代文字无法证明整个流程可操作。 哪一点也适用于“开发端用不同单位”的情境？
Test revision and undo as well. A text alternative cannot demonstrate full workflow access. Which part transfers to the variation “Implementation uses other units”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**38　数据科学与商业分析 · Data science & business intelligence**](studio-38.md)
