<a id="start"></a>

# 17　游戏与互动体验 · Games & interactive experiences　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](17.md)　/　[16 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**规则平衡 · Balance**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![规则平衡 · Balance — 10 局 · 10 games · A 先手 8 胜 · First wins 8 · B 后手 2 胜 · Second wins 2 · 换人交换先后手再查策略差异。 · Swap turn order before attributing a strategy gap.](figures/studio-17.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**麻省理工学院 · MIT**　[游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。
Students take a design concept through to a playable prototype.

**斯坦福大学 · Stanford University**　[CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。
Move from needfinding and ideation through low- and medium-fidelity prototypes.

**课程分析 · Analysis**

试玩看到玩家怎样应对规则，界面测试看到玩家是否发现入口。分开记录没看见与看见后不愿做。
Playtesting reveals responses to rules. Interface testing reveals discovery. Code missed options separately from deliberate refusals.

**课堂评议 · Critique**

撤掉美术包装，让首次体验者只靠规则走一轮。卡住源于没有发现操作，还是无法预测后果？
Remove decoration and observe a first round using rules alone. Did the player miss an action or misunderstand its consequence?

**两轮提交 · Two submissions**

1. 用一轮可试玩的例子写出规则、反馈和结束条件。
   Show one playable turn with rules, feedback and an ending condition.
2. 模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。
   Walk a novice and an experienced player through it and change just one variable for the next test.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 17.01 | [核心玩法与循环 · Core mechanics and loops](#t17-01) | 奖励延后一轮 · Reward one round later |
| 17.02 | [游戏设计文档 · Game design documents](#t17-02) | 胜利目标突然变化 · Win condition changes |
| 17.03 | [纸面原型与试玩 · Paper prototypes and playtests](#t17-03) | 首轮无人讲解 · No facilitator on first run |
| 17.04 | [关卡地图与难度曲线 · Levels and difficulty curves](#t17-04) | 新机制提前一关 · Mechanic introduced earlier |
| 17.05 | [数值平衡与经济系统 · Balance and economies](#t17-05) | 产出翻倍消耗不变 · Double supply, fixed sinks |
| 17.06 | [战斗与技能系统 · Combat and abilities](#t17-06) | 技能等待减半 · Half the cooldown |
| 17.07 | [分支剧情与任务设计 · Branching quests](#t17-07) | 两条结局合并 · Endings merge |
| 17.08 | [非玩家角色行为 · NPC behavior](#t17-08) | 两个条件同时满足 · Two branches eligible |
| 17.09 | [游戏界面与新手引导 · Game UI and onboarding](#t17-09) | 跳过第一条提示 · Skip first hint |
| 17.10 | [像素画与精灵图集 · Pixel art and sprite sheets](#t17-10) | 循环末帧重复 · Last frame duplicated |
| 17.11 | [游戏引擎场景与交互 · Engine scenes and interactions](#t17-11) | 图形边缘超出碰撞区 · Art extends beyond hit area |
| 17.12 | [桌游与卡牌规则 · Board and card games](#t17-12) | 两名玩家同速 · Speed tie |
| 17.13 | [跑团模组与主持 · Tabletop role-playing sessions](#t17-13) | 开场不显示背景 · Opening context hidden |
| 17.14 | [解谜与密室体验 · Puzzles and escape rooms](#t17-14) | 关键线索未被找到 · Key clue missed |
| 17.15 | [增强现实与虚拟现实体验 · AR and VR experiences](#t17-15) | 观察位置改变 · Viewpoint shifts |
| 17.16 | [试玩反馈与平衡迭代 · Playtest feedback and tuning](#t17-16) | 只调整弱势方一项属性 · Change one underdog attribute |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　研究提出把反思记录与试玩过程同步保存的工具和方法。 **课堂应用与边界**　记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。
  - The authors propose capturing reflections at the moment of playtesting alongside recordings. **Application and limits**　Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment.
- [R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　UXCascade 把模拟用户的目标、特征、结果与具体界面问题联系起来。 **课堂应用与边界**　把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。
  - UXCascade links simulated goals, traits and outcomes to interface issues. **Application and limits**　Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience.

---

<a id="t17-01"></a>

## 17.01　核心玩法与循环 · Core mechanics and loops

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-01) · [Original EN](17.md#en-17-01)　/　[课程对读 · Courses](#courses)

**核心循环 · Core loop**　玩家反复执行的最小动作链。 The smallest repeated action chain a player performs.

![核心循环 · Core loop — 玩家反复执行的最小动作链。 The smallest repeated action chain a player performs.](figures/17-01.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“核心循环”检查行动到奖励的等待轮数。
Students take a design concept through to a playable prototype. For this exercise, use Core loop to examine turns from action to reward.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 列出收集资源、升级装备、挑战副本三步并验证动机闭环 | 奖励延后一轮 | 行动到奖励的等待轮数 |
| List gather, upgrade, and raid steps then verify the motivation closes the loop | Reward one round later | turns from action to reward |

**初阶 · Beginner**

> 我在做「核心玩法与循环」。用一个虚构小例子教我什么是“核心循环”。列出收集资源、升级装备、挑战副本三步并验证动机闭环。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Core mechanics and loops. Teach me “Core loop” with a small fictional example. List gather, upgrade, and raid steps then verify the motivation closes the loop. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「核心玩法与循环」的核心循环。A 版先这样做。列出收集资源、升级装备、挑战副本三步并验证动机闭环。B 版只改这个条件——奖励延后一轮。把变化与不变量分列。提交行动到奖励的等待轮数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Core loop in Core mechanics and loops. Version A — List gather, upgrade, and raid steps then verify the motivation closes the loop. Change only this condition in B — Reward one round later. Compare what changes and what holds. Document turns from action to reward. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「核心玩法与循环」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查核心循环。列出收集资源、升级装备、挑战副本三步并验证动机闭环。先记录原判断，再引入情境“奖励延后一轮”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核行动到奖励的等待轮数。解释取舍时考虑这一点——缺少闭环会让玩家不知下一步为何而做。未实测的部分写成待验证假设。

> Review Core mechanics and loops in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Core loop. List gather, upgrade, and raid steps then verify the motivation closes the loop. Record the initial decision before the change “Reward one round later”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify turns from action to reward. Justify your decision in light of this observation — Without a closed loop players lose the reason to keep playing. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少闭环会让玩家不知下一步为何而做。
Without a closed loop players lose the reason to keep playing.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“奖励延后一轮”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Reward one round later”?


---

<a id="t17-02"></a>

## 17.02　游戏设计文档 · Game design documents

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-02) · [Original EN](17.md#en-17-02)　/　[课程对读 · Courses](#courses)

**设计意图 · Design intent**　设计师希望玩家感受到的目标体验。 The target experience the designer wants players to feel.

![设计意图 · Design intent — 设计师希望玩家感受到的目标体验。 The target experience the designer wants players to feel.](figures/17-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“设计意图”检查新目标对应的胜利条件。
Students take a design concept through to a playable prototype. For this exercise, use Design intent to examine revised win condition.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在文档开头写明本作追求紧张抉择而非无脑刷怪 | 胜利目标突然变化 | 新目标对应的胜利条件 |
| State at the top that this game seeks tense choices not mindless grinding | Win condition changes | revised win condition |

**初阶 · Beginner**

> 我在做「游戏设计文档」。用一个虚构小例子教我什么是“设计意图”。在文档开头写明本作追求紧张抉择而非无脑刷怪。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Game design documents. Teach me “Design intent” with a small fictional example. State at the top that this game seeks tense choices not mindless grinding. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「游戏设计文档」的设计意图。A 版先这样做。在文档开头写明本作追求紧张抉择而非无脑刷怪。B 版只改这个条件——胜利目标突然变化。把变化与不变量分列。提交新目标对应的胜利条件。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Design intent in Game design documents. Version A — State at the top that this game seeks tense choices not mindless grinding. Change only this condition in B — Win condition changes. Compare what changes and what holds. Document revised win condition. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「游戏设计文档」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查设计意图。在文档开头写明本作追求紧张抉择而非无脑刷怪。先记录原判断，再引入情境“胜利目标突然变化”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核新目标对应的胜利条件。解释取舍时考虑这一点——意图缺失会使后续功能互相冲突。未实测的部分写成待验证假设。

> Review Game design documents in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Design intent. State at the top that this game seeks tense choices not mindless grinding. Record the initial decision before the change “Win condition changes”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify revised win condition. Justify your decision in light of this observation — Missing intent lets later features conflict with each other. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

意图缺失会使后续功能互相冲突。
Missing intent lets later features conflict with each other.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“胜利目标突然变化”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Win condition changes”?


---

<a id="t17-03"></a>

## 17.03　纸面原型与试玩 · Paper prototypes and playtests

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-03) · [Original EN](17.md#en-17-03)　/　[课程对读 · Courses](#courses)

**可玩性测试 · Playtest**　让真实玩家操作原型并记录卡点。 Have real players run the prototype and log where they stall.

![可玩性测试 · Playtest — 让真实玩家操作原型并记录卡点。 Have real players run the prototype and log where they stall.](figures/17-03.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“可玩性测试”检查首轮首次停顿位置。
Students take a design concept through to a playable prototype. For this exercise, use Playtest to examine first unaided hesitation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 请三位新手各玩十分钟并记录每次停顿原因 | 首轮无人讲解 | 首轮首次停顿位置 |
| Ask three novices to play ten minutes and note every pause cause | No facilitator on first run | first unaided hesitation |

**初阶 · Beginner**

> 我在做「纸面原型与试玩」。用一个虚构小例子教我什么是“可玩性测试”。请三位新手各玩十分钟并记录每次停顿原因。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Paper prototypes and playtests. Teach me “Playtest” with a small fictional example. Ask three novices to play ten minutes and note every pause cause. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「纸面原型与试玩」的可玩性测试。A 版先这样做。请三位新手各玩十分钟并记录每次停顿原因。B 版只改这个条件——首轮无人讲解。把变化与不变量分列。提交首轮首次停顿位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Playtest in Paper prototypes and playtests. Version A — Ask three novices to play ten minutes and note every pause cause. Change only this condition in B — No facilitator on first run. Compare what changes and what holds. Document first unaided hesitation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「纸面原型与试玩」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查可玩性测试。请三位新手各玩十分钟并记录每次停顿原因。先记录原判断，再引入情境“首轮无人讲解”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核首轮首次停顿位置。解释取舍时考虑这一点——跳过试玩会把开发者习惯误当成通用理解。未实测的部分写成待验证假设。

> Review Paper prototypes and playtests in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Playtest. Ask three novices to play ten minutes and note every pause cause. Record the initial decision before the change “No facilitator on first run”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify first unaided hesitation. Justify your decision in light of this observation — Skipping playtests mistakes developer habits for universal understanding. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跳过试玩会把开发者习惯误当成通用理解。
Skipping playtests mistakes developer habits for universal understanding.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“首轮无人讲解”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “No facilitator on first run”?


---

<a id="t17-04"></a>

## 17.04　关卡地图与难度曲线 · Levels and difficulty curves

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-04) · [Original EN](17.md#en-17-04)　/　[课程对读 · Courses](#courses)

**难度曲线 · Difficulty curve**　随进度变化的挑战强度走势。 How challenge intensity changes across progression.

![难度曲线 · Difficulty curve — 随进度变化的挑战强度走势。 How challenge intensity changes across progression.](figures/17-04.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“难度曲线”检查首次遇见机制时的已有技能。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Difficulty curve to examine skills available at introduction.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 画出每关的尝试次数，在突增点回看试玩记录 | 新机制提前一关 | 首次遇见机制时的已有技能 |
| Plot attempts per level and review playtest notes at sudden jumps | Mechanic introduced earlier | skills available at introduction |

**初阶 · Beginner**

> 我在做「关卡地图与难度曲线」。用一个虚构小例子教我什么是“难度曲线”。画出每关的尝试次数，在突增点回看试玩记录。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Levels and difficulty curves. Teach me “Difficulty curve” with a small fictional example. Plot attempts per level and review playtest notes at sudden jumps. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「关卡地图与难度曲线」的难度曲线。A 版先这样做。画出每关的尝试次数，在突增点回看试玩记录。B 版只改这个条件——新机制提前一关。把变化与不变量分列。提交首次遇见机制时的已有技能。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Difficulty curve in Levels and difficulty curves. Version A — Plot attempts per level and review playtest notes at sudden jumps. Change only this condition in B — Mechanic introduced earlier. Compare what changes and what holds. Document skills available at introduction. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「关卡地图与难度曲线」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查难度曲线。画出每关的尝试次数，在突增点回看试玩记录。先记录原判断，再引入情境“新机制提前一关”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核首次遇见机制时的已有技能。解释取舍时考虑这一点——尝试次数猛增可能是操作提示不清，直接改数值会掩盖问题。未实测的部分写成待验证假设。

> Review Levels and difficulty curves in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Difficulty curve. Plot attempts per level and review playtest notes at sudden jumps. Record the initial decision before the change “Mechanic introduced earlier”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify skills available at introduction. Justify your decision in light of this observation — A sudden rise can indicate confusing controls rather than a balance issue. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

尝试次数猛增可能是操作提示不清，直接改数值会掩盖问题。
A sudden rise can indicate confusing controls rather than a balance issue.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“新机制提前一关”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Mechanic introduced earlier”?


---

<a id="t17-05"></a>

## 17.05　数值平衡与经济系统 · Balance and economies

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C711　游戏数值与虚拟经济平衡 · Game economy balancing](prompts/cases-14.md#c711)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c711)

> 用[资源账]比较新老玩家的产出、消耗和囤积趋势。
>
> Compare earnings, sinks and hoarding across cohorts in [economy log].

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-05) · [Original EN](17.md#en-17-05)　/　[课程对读 · Courses](#courses)

**经济通胀 · Economy inflation**　货币产出超过消耗导致价值缩水。 Currency supply outpacing demand until value erodes.

![经济通胀 · Economy inflation — 货币产出超过消耗导致价值缩水。 Currency supply outpacing demand until value erodes.](figures/17-05.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“经济通胀”检查每轮资源净增量。
Students take a design concept through to a playable prototype. For this exercise, use Economy inflation to examine net resources per turn.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 统计每周金币流入流出并调整商店售价 | 产出翻倍消耗不变 | 每轮资源净增量 |
| Track weekly gold inflow and outflow then adjust shop prices | Double supply, fixed sinks | net resources per turn |

**初阶 · Beginner**

> 我在做「数值平衡与经济系统」。用一个虚构小例子教我什么是“经济通胀”。统计每周金币流入流出并调整商店售价。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Balance and economies. Teach me “Economy inflation” with a small fictional example. Track weekly gold inflow and outflow then adjust shop prices. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「数值平衡与经济系统」的经济通胀。A 版先这样做。统计每周金币流入流出并调整商店售价。B 版只改这个条件——产出翻倍消耗不变。把变化与不变量分列。提交每轮资源净增量。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Economy inflation in Balance and economies. Version A — Track weekly gold inflow and outflow then adjust shop prices. Change only this condition in B — Double supply, fixed sinks. Compare what changes and what holds. Document net resources per turn. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「数值平衡与经济系统」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查经济通胀。统计每周金币流入流出并调整商店售价。先记录原判断，再引入情境“产出翻倍消耗不变”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核每轮资源净增量。解释取舍时考虑这一点——通胀失控会让前期积累失去意义。未实测的部分写成待验证假设。

> Review Balance and economies in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Economy inflation. Track weekly gold inflow and outflow then adjust shop prices. Record the initial decision before the change “Double supply, fixed sinks”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify net resources per turn. Justify your decision in light of this observation — Runaway inflation makes early savings meaningless. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

通胀失控会让前期积累失去意义。
Runaway inflation makes early savings meaningless.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“产出翻倍消耗不变”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Double supply, fixed sinks”?


---

<a id="t17-06"></a>

## 17.06　战斗与技能系统 · Combat and abilities

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-06) · [Original EN](17.md#en-17-06)　/　[课程对读 · Courses](#courses)

**技能冷却 · Ability cooldown**　释放后必须等待的再次可用时间。 The wait before an ability becomes usable again.

![技能冷却 · Ability cooldown — 释放后必须等待的再次可用时间。 The wait before an ability becomes usable again.](figures/17-06.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“技能冷却”检查同一时间窗内可用次数。
Students take a design concept through to a playable prototype. For this exercise, use Ability cooldown to examine uses within a fixed window.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把大招冷却设为八秒并显示倒计时 | 技能等待减半 | 同一时间窗内可用次数 |
| Set the ultimate cooldown to eight seconds and show a countdown | Half the cooldown | uses within a fixed window |

**初阶 · Beginner**

> 我在做「战斗与技能系统」。用一个虚构小例子教我什么是“技能冷却”。把大招冷却设为八秒并显示倒计时。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Combat and abilities. Teach me “Ability cooldown” with a small fictional example. Set the ultimate cooldown to eight seconds and show a countdown. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「战斗与技能系统」的技能冷却。A 版先这样做。把大招冷却设为八秒并显示倒计时。B 版只改这个条件——技能等待减半。把变化与不变量分列。提交同一时间窗内可用次数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Ability cooldown in Combat and abilities. Version A — Set the ultimate cooldown to eight seconds and show a countdown. Change only this condition in B — Half the cooldown. Compare what changes and what holds. Document uses within a fixed window. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「战斗与技能系统」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查技能冷却。把大招冷却设为八秒并显示倒计时。先记录原判断，再引入情境“技能等待减半”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核同一时间窗内可用次数。解释取舍时考虑这一点——没有冷却会让高伤技能被连续滥用。未实测的部分写成待验证假设。

> Review Combat and abilities in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Ability cooldown. Set the ultimate cooldown to eight seconds and show a countdown. Record the initial decision before the change “Half the cooldown”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify uses within a fixed window. Justify your decision in light of this observation — No cooldown invites constant spam of high damage skills. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有冷却会让高伤技能被连续滥用。
No cooldown invites constant spam of high damage skills.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“技能等待减半”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Half the cooldown”?


---

<a id="t17-07"></a>

## 17.07　分支剧情与任务设计 · Branching quests

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-07) · [Original EN](17.md#en-17-07)　/　[课程对读 · Courses](#courses)

**分支后果 · Branch consequence**　玩家选择改变后续剧情的结果。 How a player choice alters later story outcomes.

![分支后果 · Branch consequence — 玩家选择改变后续剧情的结果。 How a player choice alters later story outcomes.](figures/17-07.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“分支后果”检查分支汇合前保留的差异。
Students take a design concept through to a playable prototype. For this exercise, use Branch consequence to examine consequences before convergence.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在选项后标注该决定关闭哪条支线 | 两条结局合并 | 分支汇合前保留的差异 |
| Tag each option with which side quest it closes | Endings merge | consequences before convergence |

**初阶 · Beginner**

> 我在做「分支剧情与任务设计」。用一个虚构小例子教我什么是“分支后果”。在选项后标注该决定关闭哪条支线。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Branching quests. Teach me “Branch consequence” with a small fictional example. Tag each option with which side quest it closes. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「分支剧情与任务设计」的分支后果。A 版先这样做。在选项后标注该决定关闭哪条支线。B 版只改这个条件——两条结局合并。把变化与不变量分列。提交分支汇合前保留的差异。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Branch consequence in Branching quests. Version A — Tag each option with which side quest it closes. Change only this condition in B — Endings merge. Compare what changes and what holds. Document consequences before convergence. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「分支剧情与任务设计」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查分支后果。在选项后标注该决定关闭哪条支线。先记录原判断，再引入情境“两条结局合并”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核分支汇合前保留的差异。解释取舍时考虑这一点——后果不明会让玩家感觉选择没有重量。未实测的部分写成待验证假设。

> Review Branching quests in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Branch consequence. Tag each option with which side quest it closes. Record the initial decision before the change “Endings merge”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify consequences before convergence. Justify your decision in light of this observation — Unclear consequences make choices feel weightless. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

后果不明会让玩家感觉选择没有重量。
Unclear consequences make choices feel weightless.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“两条结局合并”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Endings merge”?


---

<a id="t17-08"></a>

## 17.08　非玩家角色行为 · NPC behavior

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-08) · [Original EN](17.md#en-17-08)　/　[课程对读 · Courses](#courses)

**行为树 · Behavior tree**　控制非玩家角色决策的层级结构。 A hierarchical structure controlling nonplayer character decisions.

![行为树 · Behavior tree — 控制非玩家角色决策的层级结构。 A hierarchical structure controlling nonplayer character decisions.](figures/17-08.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“行为树”检查冲突条件的执行顺序。
Students take a design concept through to a playable prototype. For this exercise, use Behavior tree to examine priority under simultaneous conditions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为守卫添加巡逻、警戒、追击三个子节点 | 两个条件同时满足 | 冲突条件的执行顺序 |
| Add patrol, alert, and chase child nodes to the guard | Two branches eligible | priority under simultaneous conditions |

**初阶 · Beginner**

> 我在做「非玩家角色行为」。用一个虚构小例子教我什么是“行为树”。为守卫添加巡逻、警戒、追击三个子节点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on NPC behavior. Teach me “Behavior tree” with a small fictional example. Add patrol, alert, and chase child nodes to the guard. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「非玩家角色行为」的行为树。A 版先这样做。为守卫添加巡逻、警戒、追击三个子节点。B 版只改这个条件——两个条件同时满足。把变化与不变量分列。提交冲突条件的执行顺序。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Behavior tree in NPC behavior. Version A — Add patrol, alert, and chase child nodes to the guard. Change only this condition in B — Two branches eligible. Compare what changes and what holds. Document priority under simultaneous conditions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「非玩家角色行为」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查行为树。为守卫添加巡逻、警戒、追击三个子节点。先记录原判断，再引入情境“两个条件同时满足”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核冲突条件的执行顺序。解释取舍时考虑这一点——行为混乱会让敌人表现得不像活物。未实测的部分写成待验证假设。

> Review NPC behavior in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Behavior tree. Add patrol, alert, and chase child nodes to the guard. Record the initial decision before the change “Two branches eligible”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify priority under simultaneous conditions. Justify your decision in light of this observation — Chaotic behavior makes enemies feel lifeless. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

行为混乱会让敌人表现得不像活物。
Chaotic behavior makes enemies feel lifeless.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“两个条件同时满足”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Two branches eligible”?


---

<a id="t17-09"></a>

## 17.09　游戏界面与新手引导 · Game UI and onboarding

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-09) · [Original EN](17.md#en-17-09)　/　[课程对读 · Courses](#courses)

**新手引导 · Onboarding tutorial**　教玩家掌握基础操作的入门流程。 The introductory flow teaching basic controls.

![新手引导 · Onboarding tutorial — 教玩家掌握基础操作的入门流程。 The introductory flow teaching basic controls.](figures/17-09.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“新手引导”检查跳过引导后的首次误操作。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Onboarding tutorial to examine first error without tutorial.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用第一个敌人演示移动、攻击、闪避 | 跳过第一条提示 | 跳过引导后的首次误操作 |
| Use the first enemy to demonstrate move, attack, and dodge | Skip first hint | first error without tutorial |

**初阶 · Beginner**

> 我在做「游戏界面与新手引导」。用一个虚构小例子教我什么是“新手引导”。用第一个敌人演示移动、攻击、闪避。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Game UI and onboarding. Teach me “Onboarding tutorial” with a small fictional example. Use the first enemy to demonstrate move, attack, and dodge. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「游戏界面与新手引导」的新手引导。A 版先这样做。用第一个敌人演示移动、攻击、闪避。B 版只改这个条件——跳过第一条提示。把变化与不变量分列。提交跳过引导后的首次误操作。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Onboarding tutorial in Game UI and onboarding. Version A — Use the first enemy to demonstrate move, attack, and dodge. Change only this condition in B — Skip first hint. Compare what changes and what holds. Document first error without tutorial. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以交互设计师的视角评审「游戏界面与新手引导」。材料为[用户目标、屏幕尺寸与界面状态]。本题要检查新手引导。用第一个敌人演示移动、攻击、闪避。先记录原判断，再引入情境“跳过第一条提示”。走通一次正常操作和一次失败恢复，复核键盘顺序与可读性。按用户动作给出页面状态和反馈，解释关键控件的位置。重点复核跳过引导后的首次误操作。解释取舍时考虑这一点——引导过长会让玩家还没玩就先厌烦。未实测的部分写成待验证假设。

> Review Game UI and onboarding in the role of the interaction designer using fictional or redacted material. Use [User goal, viewport and interface state]. Focus on Onboarding tutorial. Use the first enemy to demonstrate move, attack, and dodge. Record the initial decision before the change “Skip first hint”. Walk through success and error recovery and check keyboard order and readability. Show states and feedback by user action and explain placement of important controls. Verify first error without tutorial. Justify your decision in light of this observation — Overlong tutorials bore players before real play begins. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

引导过长会让玩家还没玩就先厌烦。
Overlong tutorials bore players before real play begins.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“跳过第一条提示”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Skip first hint”?


---

<a id="t17-10"></a>

## 17.10　像素画与精灵图集 · Pixel art and sprite sheets

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-10) · [Original EN](17.md#en-17-10)　/　[课程对读 · Courses](#courses)

**精灵帧 · Sprite frame**　动画序列中的一张独立图像。 One standalone image inside an animation sequence.

![精灵帧 · Sprite frame — 动画序列中的一张独立图像。 One standalone image inside an animation sequence.](figures/17-10.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“精灵帧”检查循环接缝重复帧数。
Students take a design concept through to a playable prototype. For this exercise, use Sprite frame to examine duplicate frames at loop boundary.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把奔跑动画拆成八帧并保持脚底对齐 | 循环末帧重复 | 循环接缝重复帧数 |
| Split the run cycle into eight frames and align the feet | Last frame duplicated | duplicate frames at loop boundary |

**初阶 · Beginner**

> 我在做「像素画与精灵图集」。用一个虚构小例子教我什么是“精灵帧”。把奔跑动画拆成八帧并保持脚底对齐。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Pixel art and sprite sheets. Teach me “Sprite frame” with a small fictional example. Split the run cycle into eight frames and align the feet. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「像素画与精灵图集」的精灵帧。A 版先这样做。把奔跑动画拆成八帧并保持脚底对齐。B 版只改这个条件——循环末帧重复。把变化与不变量分列。提交循环接缝重复帧数。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Sprite frame in Pixel art and sprite sheets. Version A — Split the run cycle into eight frames and align the feet. Change only this condition in B — Last frame duplicated. Compare what changes and what holds. Document duplicate frames at loop boundary. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「像素画与精灵图集」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查精灵帧。把奔跑动画拆成八帧并保持脚底对齐。先记录原判断，再引入情境“循环末帧重复”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核循环接缝重复帧数。解释取舍时考虑这一点——帧序错乱会让角色动作显得抽搐。未实测的部分写成待验证假设。

> Review Pixel art and sprite sheets in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Sprite frame. Split the run cycle into eight frames and align the feet. Record the initial decision before the change “Last frame duplicated”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify duplicate frames at loop boundary. Justify your decision in light of this observation — Wrong frame order makes character motion twitchy. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

帧序错乱会让角色动作显得抽搐。
Wrong frame order makes character motion twitchy.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“循环末帧重复”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Last frame duplicated”?


---

<a id="t17-11"></a>

## 17.11　游戏引擎场景与交互 · Engine scenes and interactions

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-11) · [Original EN](17.md#en-17-11)　/　[课程对读 · Courses](#courses)

**碰撞体 · Collider**　判定物体接触与阻挡的几何形状。 The geometry used to test contact and blocking.

![碰撞体 · Collider — 判定物体接触与阻挡的几何形状。 The geometry used to test contact and blocking.](figures/17-11.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“碰撞体”检查图形外缘的未响应区。
Students take a design concept through to a playable prototype. For this exercise, use Collider to examine unresponsive visible edge.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给门框设置触发器使玩家进入时开门 | 图形边缘超出碰撞区 | 图形外缘的未响应区 |
| Place a trigger on the door frame so entry opens it | Art extends beyond hit area | unresponsive visible edge |

**初阶 · Beginner**

> 我在做「游戏引擎场景与交互」。用一个虚构小例子教我什么是“碰撞体”。给门框设置触发器使玩家进入时开门。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Engine scenes and interactions. Teach me “Collider” with a small fictional example. Place a trigger on the door frame so entry opens it. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「游戏引擎场景与交互」的碰撞体。A 版先这样做。给门框设置触发器使玩家进入时开门。B 版只改这个条件——图形边缘超出碰撞区。把变化与不变量分列。提交图形外缘的未响应区。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Collider in Engine scenes and interactions. Version A — Place a trigger on the door frame so entry opens it. Change only this condition in B — Art extends beyond hit area. Compare what changes and what holds. Document unresponsive visible edge. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「游戏引擎场景与交互」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查碰撞体。给门框设置触发器使玩家进入时开门。先记录原判断，再引入情境“图形边缘超出碰撞区”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核图形外缘的未响应区。解释取舍时考虑这一点——碰撞体错位会让玩家穿墙或卡住。未实测的部分写成待验证假设。

> Review Engine scenes and interactions in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Collider. Place a trigger on the door frame so entry opens it. Record the initial decision before the change “Art extends beyond hit area”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify unresponsive visible edge. Justify your decision in light of this observation — Misplaced colliders let players clip walls or get stuck. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

碰撞体错位会让玩家穿墙或卡住。
Misplaced colliders let players clip walls or get stuck.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“图形边缘超出碰撞区”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Art extends beyond hit area”?


---

<a id="t17-12"></a>

## 17.12　桌游与卡牌规则 · Board and card games

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C717　原创桌游从纸样到生产 · Board game publishing](prompts/cases-14.md#c717)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c717)

> 把[原创桌游]写成陌生人能读懂的回合规则、平局判定和组件清单。
>
> Explain [original game] turns, ties and pieces for blind playtesting.

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-12) · [Original EN](17.md#en-17-12)　/　[课程对读 · Courses](#courses)

**回合顺序 · Turn order**　多玩家轮流行动的先后可见排列。 The visible sequence in which players act.

![回合顺序 · Turn order — 多玩家轮流行动的先后可见排列。 The visible sequence in which players act.](figures/17-12.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“回合顺序”检查同速时的判定规则。
Students take a design concept through to a playable prototype. For this exercise, use Turn order to examine tie-break rule.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把先攻值写入计分板并在每轮更新 | 两名玩家同速 | 同速时的判定规则 |
| Write initiative onto the scoreboard and update each round | Speed tie | tie-break rule |

**初阶 · Beginner**

> 我在做「桌游与卡牌规则」。用一个虚构小例子教我什么是“回合顺序”。把先攻值写入计分板并在每轮更新。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Board and card games. Teach me “Turn order” with a small fictional example. Write initiative onto the scoreboard and update each round. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「桌游与卡牌规则」的回合顺序。A 版先这样做。把先攻值写入计分板并在每轮更新。B 版只改这个条件——两名玩家同速。把变化与不变量分列。提交同速时的判定规则。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Turn order in Board and card games. Version A — Write initiative onto the scoreboard and update each round. Change only this condition in B — Speed tie. Compare what changes and what holds. Document tie-break rule. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「桌游与卡牌规则」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查回合顺序。把先攻值写入计分板并在每轮更新。先记录原判断，再引入情境“两名玩家同速”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核同速时的判定规则。解释取舍时考虑这一点——顺序不清会引发谁先动的争执。未实测的部分写成待验证假设。

> Review Board and card games in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Turn order. Write initiative onto the scoreboard and update each round. Record the initial decision before the change “Speed tie”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify tie-break rule. Justify your decision in light of this observation — Unclear order causes disputes over who acts first. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

顺序不清会引发谁先动的争执。
Unclear order causes disputes over who acts first.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“两名玩家同速”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Speed tie”?


---

<a id="t17-13"></a>

## 17.13　跑团模组与主持 · Tabletop role-playing sessions

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-13) · [Original EN](17.md#en-17-13)　/　[课程对读 · Courses](#courses)

**叙事钩子 · Narrative hook**　吸引玩家继续探索的悬念线索。 A suspense clue that pulls players deeper.

![叙事钩子 · Narrative hook — 吸引玩家继续探索的悬念线索。 A suspense clue that pulls players deeper.](figures/17-13.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“叙事钩子”检查观众可辨的首个目标。
Students take a design concept through to a playable prototype. For this exercise, use Narrative hook to examine first discernible goal.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在废墟里留一封提到失踪矿工的信 | 开场不显示背景 | 观众可辨的首个目标 |
| Leave a letter in the ruins mentioning a missing miner | Opening context hidden | first discernible goal |

**初阶 · Beginner**

> 我在做「跑团模组与主持」。用一个虚构小例子教我什么是“叙事钩子”。在废墟里留一封提到失踪矿工的信。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Tabletop role-playing sessions. Teach me “Narrative hook” with a small fictional example. Leave a letter in the ruins mentioning a missing miner. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「跑团模组与主持」的叙事钩子。A 版先这样做。在废墟里留一封提到失踪矿工的信。B 版只改这个条件——开场不显示背景。把变化与不变量分列。提交观众可辨的首个目标。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Narrative hook in Tabletop role-playing sessions. Version A — Leave a letter in the ruins mentioning a missing miner. Change only this condition in B — Opening context hidden. Compare what changes and what holds. Document first discernible goal. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「跑团模组与主持」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查叙事钩子。在废墟里留一封提到失踪矿工的信。先记录原判断，再引入情境“开场不显示背景”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核观众可辨的首个目标。解释取舍时考虑这一点——没有钩子会让探索失去方向感。未实测的部分写成待验证假设。

> Review Tabletop role-playing sessions in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Narrative hook. Leave a letter in the ruins mentioning a missing miner. Record the initial decision before the change “Opening context hidden”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify first discernible goal. Justify your decision in light of this observation — Without hooks exploration loses direction. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有钩子会让探索失去方向感。
Without hooks exploration loses direction.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“开场不显示背景”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Opening context hidden”?


---

<a id="t17-14"></a>

## 17.14　解谜与密室体验 · Puzzles and escape rooms

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-14) · [Original EN](17.md#en-17-14)　/　[课程对读 · Courses](#courses)

**线索链 · Clue chain**　解谜中前后依赖的提示序列。 A dependent sequence of hints in a puzzle.

![线索链 · Clue chain — 解谜中前后依赖的提示序列。 A dependent sequence of hints in a puzzle.](figures/17-14.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 游戏设计方法 · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)

学生将构思发展到可操作的原型。 本题用“线索链”检查漏线索后仍可到达的路径。
Students take a design concept through to a playable prototype. For this exercise, use Clue chain to examine remaining solvable path.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把钥匙位置藏在密码解出的抽屉里 | 关键线索未被找到 | 漏线索后仍可到达的路径 |
| Hide the key in the drawer opened by the solved code | Key clue missed | remaining solvable path |

**初阶 · Beginner**

> 我在做「解谜与密室体验」。用一个虚构小例子教我什么是“线索链”。把钥匙位置藏在密码解出的抽屉里。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Puzzles and escape rooms. Teach me “Clue chain” with a small fictional example. Hide the key in the drawer opened by the solved code. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「解谜与密室体验」的线索链。A 版先这样做。把钥匙位置藏在密码解出的抽屉里。B 版只改这个条件——关键线索未被找到。把变化与不变量分列。提交漏线索后仍可到达的路径。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Clue chain in Puzzles and escape rooms. Version A — Hide the key in the drawer opened by the solved code. Change only this condition in B — Key clue missed. Compare what changes and what holds. Document remaining solvable path. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「解谜与密室体验」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查线索链。把钥匙位置藏在密码解出的抽屉里。先记录原判断，再引入情境“关键线索未被找到”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核漏线索后仍可到达的路径。解释取舍时考虑这一点——线索断裂会让玩家卡在无法推进处。未实测的部分写成待验证假设。

> Review Puzzles and escape rooms in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Clue chain. Hide the key in the drawer opened by the solved code. Record the initial decision before the change “Key clue missed”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify remaining solvable path. Justify your decision in light of this observation — Broken clues trap players at an unsolvable point. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

线索断裂会让玩家卡在无法推进处。
Broken clues trap players at an unsolvable point.

**方法借鉴 · Method transfer**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　/　[研究原文 · Source](https://arxiv.org/abs/2602.12887)

记录卡住的时刻和当时的解释。工具提案没有证明所有规则都更有趣。 哪一点也适用于“关键线索未被找到”的情境？
Pair the point of friction with its interpretation. A logging tool cannot establish enjoyment. Which part transfers to the variation “Key clue missed”?


---

<a id="t17-15"></a>

## 17.15　增强现实与虚拟现实体验 · AR and VR experiences

**[加练 M170　虚拟标注怎样固定在真实物体上 · Trace spatial anchor drift · Practice](fieldbook/practice-29.md#m170)**

> 拿[授权实景标注录屏]中三个稳定参照物，逐帧比较视角改变、暂时遮挡和重新进入后的锚点位移。区分目标移动与跟踪漂移。

> Use three landmarks in [annotated footage]. Track anchors through camera motion, occlusion and return. Separate object motion from tracking drift.

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-15) · [Original EN](17.md#en-17-15)　/　[课程对读 · Courses](#courses)

**空间锚点 · Spatial anchor**　增强现实中固定虚拟物体的参考点。 A reference point fixing virtual objects in augmented reality.

![空间锚点 · Spatial anchor — 增强现实中固定虚拟物体的参考点。 A reference point fixing virtual objects in augmented reality.](figures/17-15.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“空间锚点”检查视点移动后的锚点偏移。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Spatial anchor to examine anchor drift across viewpoints.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把虚拟奖杯锚定在桌面中心并校准 | 观察位置改变 | 视点移动后的锚点偏移 |
| Anchor the virtual trophy at the table center and calibrate | Viewpoint shifts | anchor drift across viewpoints |

**初阶 · Beginner**

> 我在做「增强现实与虚拟现实体验」。用一个虚构小例子教我什么是“空间锚点”。把虚拟奖杯锚定在桌面中心并校准。指出新手最容易看错的一处，用一句话教我检查。

> I am working on AR and VR experiences. Teach me “Spatial anchor” with a small fictional example. Anchor the virtual trophy at the table center and calibrate. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「增强现实与虚拟现实体验」的空间锚点。A 版先这样做。把虚拟奖杯锚定在桌面中心并校准。B 版只改这个条件——观察位置改变。把变化与不变量分列。提交视点移动后的锚点偏移。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Spatial anchor in AR and VR experiences. Version A — Anchor the virtual trophy at the table center and calibrate. Change only this condition in B — Viewpoint shifts. Compare what changes and what holds. Document anchor drift across viewpoints. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「增强现实与虚拟现实体验」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查空间锚点。把虚拟奖杯锚定在桌面中心并校准。先记录原判断，再引入情境“观察位置改变”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核视点移动后的锚点偏移。解释取舍时考虑这一点——锚点漂移会让虚拟物脱离现实表面。未实测的部分写成待验证假设。

> Review AR and VR experiences in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Spatial anchor. Anchor the virtual trophy at the table center and calibrate. Record the initial decision before the change “Viewpoint shifts”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify anchor drift across viewpoints. Justify your decision in light of this observation — Drifting anchors detach virtual items from real surfaces. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

锚点漂移会让虚拟物脱离现实表面。
Drifting anchors detach virtual items from real surfaces.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“观察位置改变”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Viewpoint shifts”?


---

<a id="t17-16"></a>

## 17.16　试玩反馈与平衡迭代 · Playtest feedback and tuning

[本章目录 · Tasks](#tasks)　/　[原课中文](17.md#zh-17-16) · [Original EN](17.md#en-17-16)　/　[课程对读 · Courses](#courses)

**平衡迭代 · Balance iteration**　根据数据反复调整数值的过程。 Repeatedly adjusting values based on data.

![平衡迭代 · Balance iteration — 根据数据反复调整数值的过程。 Repeatedly adjusting values based on data.](figures/17-16.png)

**课程方法 · Course lens**　[斯坦福大学 · Stanford University — CS147 项目作业 · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

从需求观察、构思过渡到低保真与中保真原型。 本题用“平衡迭代”检查同一对局条件下胜负记录。
Move from needfinding and ideation through low- and medium-fidelity prototypes. For this exercise, use Balance iteration to examine outcomes under matched conditions.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按玩家经验分层比较胜率，一次只修改一个参数再复测 | 只调整弱势方一项属性 | 同一对局条件下胜负记录 |
| Compare win rates by experience, then change one value at a time and retest | Change one underdog attribute | outcomes under matched conditions |

**初阶 · Beginner**

> 我在做「试玩反馈与平衡迭代」。用一个虚构小例子教我什么是“平衡迭代”。按玩家经验分层比较胜率，一次只修改一个参数再复测。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Playtest feedback and tuning. Teach me “Balance iteration” with a small fictional example. Compare win rates by experience, then change one value at a time and retest. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「试玩反馈与平衡迭代」的平衡迭代。A 版先这样做。按玩家经验分层比较胜率，一次只修改一个参数再复测。B 版只改这个条件——只调整弱势方一项属性。把变化与不变量分列。提交同一对局条件下胜负记录。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Balance iteration in Playtest feedback and tuning. Version A — Compare win rates by experience, then change one value at a time and retest. Change only this condition in B — Change one underdog attribute. Compare what changes and what holds. Document outcomes under matched conditions. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以游戏设计师的视角评审「试玩反馈与平衡迭代」。材料为[原创玩法、玩家目标、一次游玩时长]。本题要检查平衡迭代。按玩家经验分层比较胜率，一次只修改一个参数再复测。先记录原判断，再引入情境“只调整弱势方一项属性”。模拟新手与熟手的两条路径，标明一次只改哪个参数再试玩。用一轮可试玩的例子写出规则、反馈和结束条件。重点复核同一对局条件下胜负记录。解释取舍时考虑这一点——混合不同熟练度的结果可能掩盖新手遇到的问题。未实测的部分写成待验证假设。

> Review Playtest feedback and tuning in the role of the game designer using fictional or redacted material. Use [Original mechanic, player goal and session length]. Focus on Balance iteration. Compare win rates by experience, then change one value at a time and retest. Record the initial decision before the change “Change one underdog attribute”. Walk a novice and an experienced player through it and change just one variable for the next test. Show one playable turn with rules, feedback and an ending condition. Verify outcomes under matched conditions. Justify your decision in light of this observation — Combining skill groups can conceal problems specific to beginners. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

混合不同熟练度的结果可能掩盖新手遇到的问题。
Combining skill groups can conceal problems specific to beginners.

**方法借鉴 · Method transfer**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　/　[研究原文 · Source](https://arxiv.org/abs/2601.15777)

把模拟失败列为待查假设，再看真实用户记录。模拟角色无法代表障碍体验。 哪一点也适用于“只调整弱势方一项属性”的情境？
Treat synthetic failures as hypotheses for user testing. Simulations cannot stand in for lived experience. Which part transfers to the variation “Change one underdog attribute”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**18　时尚、美妆与造型 · Fashion, beauty & styling**](studio-18.md)
