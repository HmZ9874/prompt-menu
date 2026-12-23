# 68　游戏完整项目开发 · Game production　·　1/1

[68　游戏完整项目开发 · Game production](project-68.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p68)

**图解分册 · Illustrated volumes**　[68.01–68.18](cards-68-1.md)

制作原创桌游《灯塔补给》 · Make an original game called Lighthouse Supply

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[68.01 玩家与体验 · Player experience](#68-01) · [68.02 规则与原型 · Paper rules](#68-02) · [68.03 最小可玩片段 · Playable slice](#68-03) · [68.04 关卡与路径 · Level design](#68-04) · [68.05 输入和反馈 · Input and feedback](#68-05) · [68.06 回合与状态 · Turn states](#68-06) · [68.07 资源经济 · Resource economy](#68-07) · [68.08 角色行为 · Actor behaviours](#68-08) · [68.09 世界、任务和台词 · World and dialogue](#68-09) · [68.10 美术与精灵 · Game art](#68-10) · [68.11 场景和碰撞 · Scenes and collisions](#68-11) · [68.12 界面与引导 · Interface and tutorial](#68-12) · [68.13 声音与替代提示 · Audio alternatives](#68-13) · [68.14 存档与重开 · Save and restart](#68-14) · [68.15 失败与死局 · Failure states](#68-15) · [68.16 试玩记录 · Playtest log](#68-16) · [68.17 平衡与对照 · Balancing](#68-17) · [68.18 发布与更新 · Distribution and updates](#68-18)

<a id="68-01"></a>

## 68.01　玩家与体验 · Player experience

**本节交付 · Deliverable**　一句话玩法 · one-line pitch

[核心循环 · Core loop](#17-01) · [设计意图 · Design intent](#17-02) · [用户故事 · User story](#05-10)

<a id="17-01"></a>

### 核心循环 · Core loop

[68.01　玩家与体验 · Player experience](project-68.md#s01)　·　`17.01`

玩家反复执行的最小动作链。<br>
The smallest repeated action chain a player performs.

![核心循环 · Core loop](figures/17-01.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“玩家与体验”这一步，用一个小例子说明核心循环。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show core loop in a small example for player experience. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一句话玩法，标出核心循环的依据。原练习是“列出收集资源、升级装备、挑战副本三步并验证动机闭环”。写出迁移到玩家与体验时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-line pitch. Mark an example of core loop. Compare with the reference exercise “List gather, upgrade, and raid steps then verify the motivation closes the loop”. Which assumption changes for player experience?

**高阶 · Advanced**　请以游戏策划的视角审查[我的一句话玩法]。按“玩家反复执行的最小动作链”判断核心循环是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my one-line pitch] for core loop. Apply this definition — The smallest repeated action chain a player performs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少闭环会让玩家不知下一步为何而做。

Without a closed loop players lose the reason to keep playing.

[↑ 68.01](#68-01) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-02"></a>

### 设计意图 · Design intent

[68.01　玩家与体验 · Player experience](project-68.md#s01)　·　`17.02`

设计师希望玩家感受到的目标体验。<br>
The target experience the designer wants players to feel.

![设计意图 · Design intent](figures/17-02.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“玩家与体验”这一步，用一个小例子说明设计意图。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show design intent in a small example for player experience. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一句话玩法，标出设计意图的依据。原练习是“在文档开头写明本作追求紧张抉择而非无脑刷怪”。写出迁移到玩家与体验时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-line pitch. Mark an example of design intent. Compare with the reference exercise “State at the top that this game seeks tense choices not mindless grinding”. Which assumption changes for player experience?

**高阶 · Advanced**　请以游戏策划的视角审查[我的一句话玩法]。按“设计师希望玩家感受到的目标体验”判断设计意图是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my one-line pitch] for design intent. Apply this definition — The target experience the designer wants players to feel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　意图缺失会使后续功能互相冲突。

Missing intent lets later features conflict with each other.

[↑ 68.01](#68-01) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-10"></a>

### 用户故事 · User story

[68.01　玩家与体验 · Player experience](project-68.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“玩家与体验”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show user story in a small example for player experience. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一句话玩法，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到玩家与体验时必须改动的一个假设。

Use [my inputs] to produce this evidence — one-line pitch. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for player experience?

**高阶 · Advanced**　请以游戏策划的视角审查[我的一句话玩法]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my one-line pitch] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 68.01](#68-01) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-02"></a>

## 68.02　规则与原型 · Paper rules

**本节交付 · Deliverable**　五格纸板 · five-cell board

[灰盒关卡 · Greybox](#t68-01) · [回合顺序 · Turn order](#17-12) · [任务目标 · Quest objective](#x17-4a) · [步骤编号 · Step numbering](#02-09)

<a id="t68-01"></a>

### 灰盒关卡 · Greybox

[68.02　规则与原型 · Paper rules](project-68.md#s02)　·　`T68.01`

先用简单形状搭出可玩空间。<br>
Block out playable space with simple forms.

![灰盒关卡 · Greybox](figures/px-68-01.png)

起点 → 障碍 → 出口 · Start → Block → Exit

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“起点 → 障碍 → 出口”演示灰盒关卡，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show greybox with “Start → Block → Exit”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对规则与原型，把“起点 → 障碍 → 出口”换成[我的材料]里的例子。保留灰盒关卡的关键关系，做出五格纸板并标一处可能失败的地方。

For paper rules, adapt “Start → Block → Exit” to [my material]. Show how greybox works in the new case. Produce this evidence — five-cell board. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的五格纸板]中的灰盒关卡。已知“先发现路线问题可减少美术返工”。只用方格和纸片找出一条五回合胜利路径。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review greybox in [my five-cell board]. Use this criterion — Resolve route problems before final art. Find a five-turn win using paper tokens only. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先发现路线问题可减少美术返工。

Resolve route problems before final art.

[↑ 68.02](#68-02) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-12"></a>

### 回合顺序 · Turn order

[68.02　规则与原型 · Paper rules](project-68.md#s02)　·　`17.12`

多玩家轮流行动的先后可见排列。<br>
The visible sequence in which players act.

![回合顺序 · Turn order](figures/17-12.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“规则与原型”这一步，用一个小例子说明回合顺序。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show turn order in a small example for paper rules. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出五格纸板，标出回合顺序的依据。原练习是“把先攻值写入计分板并在每轮更新”。写出迁移到规则与原型时必须改动的一个假设。

Use [my inputs] to produce this evidence — five-cell board. Mark an example of turn order. Compare with the reference exercise “Write initiative onto the scoreboard and update each round”. Which assumption changes for paper rules?

**高阶 · Advanced**　请以游戏策划的视角审查[我的五格纸板]。按“多玩家轮流行动的先后可见排列”判断回合顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my five-cell board] for turn order. Apply this definition — The visible sequence in which players act. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　顺序不清会引发谁先动的争执。

Unclear order causes disputes over who acts first.

[↑ 68.02](#68-02) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-4a"></a>

### 任务目标 · Quest objective

[68.02　规则与原型 · Paper rules](project-68.md#s02)　·　`x17-4a`

需要完成的具体事项。<br>
Specific task to complete.

![任务目标 · Quest objective](figures/x17-4a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以规则与原型为例，用两句话对比“任务目标 / 任务奖励”。哪一处体现任务目标？

Make an original game called Lighthouse Supply. Contrast “Quest objective / Quest reward” in paper rules in two sentences. Point to quest objective.

**中阶 · Intermediate**　为规则与原型做一份五格纸板。把[我的材料]按“任务目标 / 任务奖励”分列，标出需要同时考虑两者的地方。

Produce this evidence for paper rules — five-cell board. Sort [my material] under “Quest objective / Quest reward”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的五格纸板]。如果把“任务目标 / 任务奖励”混用，哪项判断会变？用一个边界例、一项可观察证据解释任务目标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my five-cell board]. Which decision changes if “Quest objective / Quest reward” are confused? Give a borderline case, an observable test for quest objective and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　任务目标 / 任务奖励。目标描述可检验的完成条件，奖励说明随后发生什么。

Quest objective / Quest reward. Completion criteria precede the reward they unlock.

[↑ 68.02](#68-02) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="02-09"></a>

### 步骤编号 · Step numbering

[68.02　规则与原型 · Paper rules](project-68.md#s02)　·　`02.09`

每个操作编上顺序数字。<br>
Number each operation in sequence.

![步骤编号 · Step numbering](figures/02-09.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“规则与原型”这一步，用一个小例子说明步骤编号。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show step numbering in a small example for paper rules. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出五格纸板，标出步骤编号的依据。原练习是“把安装流程标为第一步第二步第三步”。写出迁移到规则与原型时必须改动的一个假设。

Use [my inputs] to produce this evidence — five-cell board. Mark an example of step numbering. Compare with the reference exercise “Label install steps as step one two three”. Which assumption changes for paper rules?

**高阶 · Advanced**　请以游戏策划的视角审查[我的五格纸板]。按“每个操作编上顺序数字”判断步骤编号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my five-cell board] for step numbering. Apply this definition — Number each operation in sequence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳步或漏步会导致用户卡在中间。

Skipping or missing steps traps users mid-process.

[↑ 68.02](#68-02) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-03"></a>

## 68.03　最小可玩片段 · Playable slice

**本节交付 · Deliverable**　首个可玩回合 · playable turn

[垂直切片 · Vertical slice](#t68-02) · [纵向切片 · Vertical slice](#o16-4) · [最小可行产品 · Minimum viable product · MVP](#o16-21)

<a id="t68-02"></a>

### 垂直切片 · Vertical slice

[68.03　最小可玩片段 · Playable slice](project-68.md#s03)　·　`T68.02`

做完一小段从操作到反馈的完整体验。<br>
Complete one thin playable experience.

![垂直切片 · Vertical slice](figures/px-68-02.png)

按键 → 移动 → 结算 · Input → Move → Result

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“按键 → 移动 → 结算”演示垂直切片，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show vertical slice with “Input → Move → Result”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对最小可玩片段，把“按键 → 移动 → 结算”换成[我的材料]里的例子。保留垂直切片的关键关系，做出首个可玩回合并标一处可能失败的地方。

For playable slice, adapt “Input → Move → Result” to [my material]. Show how vertical slice works in the new case. Produce this evidence — playable turn. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的首个可玩回合]中的垂直切片。已知“能早发现规则与表现衔接的问题”。打通移动到结算，延后美术和支线任务。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review vertical slice in [my playable turn]. Use this criterion — Expose gaps between rules and feedback. Complete the move-to-result path before art and side quests. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　能早发现规则与表现衔接的问题。

Expose gaps between rules and feedback.

[↑ 68.03](#68-03) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-4"></a>

### 纵向切片 · Vertical slice

[68.03　最小可玩片段 · Playable slice](project-68.md#s03)　·　`o16.4`

打通一项从输入到输出的完整小功能。<br>
Implement one thin end-to-end feature.

![纵向切片 · Vertical slice](../06-编程与数据/16-小工具开发/figures/16-04.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 写最小功能清单。从粘贴到两组展示走通，撤掉随机和导出。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Scope a working slice. Cover paste through display. Exclude randomization and export.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“最小可玩片段”这一步，用一个小例子说明纵向切片。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show vertical slice in a small example for playable slice. Name a clue I can find in the result.

**中阶 · Intermediate**　把“打通一项从输入到输出的完整小功能”用在[我的首个可玩回合]里。给出运用纵向切片之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my playable turn] — Implement one thin end-to-end feature. Show before and after versions for vertical slice. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的首个可玩回合]。按“打通一项从输入到输出的完整小功能”判断纵向切片是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my playable turn] for vertical slice. Apply this definition — Implement one thin end-to-end feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 固定顺序才能复核结果。可重复的输入让回归检查有基准。

In the illustrated case — Deterministic order makes output auditable. Repeatable inputs provide a regression baseline.

[↑ 68.03](#68-03) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-21"></a>

### 最小可行产品 · Minimum viable product · MVP

[68.03　最小可玩片段 · Playable slice](project-68.md#s03)　·　`o16.21`

足以验证关键使用假设的最小可用版本。<br>
Smallest usable version that tests an important assumption.

![最小可行产品 · Minimum viable product · MVP](../06-编程与数据/16-小工具开发/figures/16-21.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 限定第一版范围。只做输入、分组和结果区，说明为何不用账号。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Scope the first version. Limit it to input, grouping and results and explain skipping accounts.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“最小可玩片段”这一步，用一个小例子说明最小可行产品。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show minimum viable product · MVP in a small example for playable slice. Name a clue I can find in the result.

**中阶 · Intermediate**　把“足以验证关键使用假设的最小可用版本”用在[我的首个可玩回合]里。给出运用最小可行产品之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my playable turn] — Smallest usable version that tests an important assumption. Show before and after versions for minimum viable product · MVP. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的首个可玩回合]。按“足以验证关键使用假设的最小可用版本”判断最小可行产品是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my playable turn] for minimum viable product · MVP. Apply this definition — Smallest usable version that tests an important assumption. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 先验证核心流程可避免为未知需求增加负担。

In the illustrated case — Testing the core flow first avoids speculative features.

[↑ 68.03](#68-03) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-04"></a>

## 68.04　关卡与路径 · Level design

**本节交付 · Deliverable**　起终点路线图 · route map

[难度曲线 · Difficulty curve](#17-04) · [空间锚点 · Spatial anchor](#17-15) · [比例基准 · Scale reference](#16-01) · [模块拼接 · Modular assembly](#16-04)

<a id="17-04"></a>

### 难度曲线 · Difficulty curve

[68.04　关卡与路径 · Level design](project-68.md#s04)　·　`17.04`

随进度变化的挑战强度走势。<br>
How challenge intensity changes across progression.

![难度曲线 · Difficulty curve](figures/17-04.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“关卡与路径”这一步，用一个小例子说明难度曲线。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show difficulty curve in a small example for level design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出起终点路线图，标出难度曲线的依据。原练习是“画出每关的尝试次数，在突增点回看试玩记录”。写出迁移到关卡与路径时必须改动的一个假设。

Use [my inputs] to produce this evidence — route map. Mark an example of difficulty curve. Compare with the reference exercise “Plot attempts per level and review playtest notes at sudden jumps”. Which assumption changes for level design?

**高阶 · Advanced**　请以游戏策划的视角审查[我的起终点路线图]。按“随进度变化的挑战强度走势”判断难度曲线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my route map] for difficulty curve. Apply this definition — How challenge intensity changes across progression. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　尝试次数猛增可能是操作提示不清，直接改数值会掩盖问题。

A sudden rise can indicate confusing controls rather than a balance issue.

[↑ 68.04](#68-04) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-15"></a>

### 空间锚点 · Spatial anchor

[68.04　关卡与路径 · Level design](project-68.md#s04)　·　`17.15`

增强现实中固定虚拟物体的参考点。<br>
A reference point fixing virtual objects in augmented reality.

![空间锚点 · Spatial anchor](figures/17-15.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“关卡与路径”这一步，用一个小例子说明空间锚点。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show spatial anchor in a small example for level design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出起终点路线图，标出空间锚点的依据。原练习是“把虚拟奖杯锚定在桌面中心并校准”。写出迁移到关卡与路径时必须改动的一个假设。

Use [my inputs] to produce this evidence — route map. Mark an example of spatial anchor. Compare with the reference exercise “Anchor the virtual trophy at the table center and calibrate”. Which assumption changes for level design?

**高阶 · Advanced**　请以游戏策划的视角审查[我的起终点路线图]。按“增强现实中固定虚拟物体的参考点”判断空间锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my route map] for spatial anchor. Apply this definition — A reference point fixing virtual objects in augmented reality. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　锚点漂移会让虚拟物脱离现实表面。

Drifting anchors detach virtual items from real surfaces.

[↑ 68.04](#68-04) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-01"></a>

### 比例基准 · Scale reference

[68.04　关卡与路径 · Level design](project-68.md#s04)　·　`16.01`

用真实物件锁定模型尺寸。<br>
Lock model size with a real object.

![比例基准 · Scale reference](figures/16-01.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“关卡与路径”这一步，用一个小例子说明比例基准。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show scale reference in a small example for level design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出起终点路线图，标出比例基准的依据。原练习是“在场景里放一个标准人形并核对身高”。写出迁移到关卡与路径时必须改动的一个假设。

Use [my inputs] to produce this evidence — route map. Mark an example of scale reference. Compare with the reference exercise “Place a standard human figure and check its height”. Which assumption changes for level design?

**高阶 · Advanced**　请以游戏策划的视角审查[我的起终点路线图]。按“用真实物件锁定模型尺寸”判断比例基准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my route map] for scale reference. Apply this definition — Lock model size with a real object. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有参照物会让镜头透视失真。

Missing references distort camera perspective.

[↑ 68.04](#68-04) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-04"></a>

### 模块拼接 · Modular assembly

[68.04　关卡与路径 · Level design](project-68.md#s04)　·　`16.04`

用标准件组合成完整场景。<br>
Build scenes from standard parts.

![模块拼接 · Modular assembly](figures/16-04.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“关卡与路径”这一步，用一个小例子说明模块拼接。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show modular assembly in a small example for level design. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出起终点路线图，标出模块拼接的依据。原练习是“把走廊段复制旋转拼成环形通道”。写出迁移到关卡与路径时必须改动的一个假设。

Use [my inputs] to produce this evidence — route map. Mark an example of modular assembly. Compare with the reference exercise “Duplicate and rotate corridor segments into a ring”. Which assumption changes for level design?

**高阶 · Advanced**　请以游戏策划的视角审查[我的起终点路线图]。按“用标准件组合成完整场景”判断模块拼接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my route map] for modular assembly. Apply this definition — Build scenes from standard parts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　每件都单独建会浪费且难以替换。

Building every piece separately wastes time and breaks swaps.

[↑ 68.04](#68-04) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-05"></a>

## 68.05　输入和反馈 · Input and feedback

**本节交付 · Deliverable**　无油移动反馈 · empty-tank cue

[命中反馈 · Hit feedback](#t68-03) · [操作手感 · Game feel](#x17-1a) · [响应延迟 · Input latency](#x17-1b) · [交互热区 · Interaction hotspot](#x17-7b) · [缓动曲线 · Easing curve](#16-10)

<a id="t68-03"></a>

### 命中反馈 · Hit feedback

[68.05　输入和反馈 · Input and feedback](project-68.md#s05)　·　`T68.03`

让玩家察觉一次动作已生效。<br>
Show that an action connected.

![命中反馈 · Hit feedback](figures/px-68-03.png)

点击 → 触碰 → 闪光 · Tap → Contact → Flash

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“点击 → 触碰 → 闪光”演示命中反馈，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show hit feedback with “Tap → Contact → Flash”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对输入和反馈，把“点击 → 触碰 → 闪光”换成[我的材料]里的例子。保留命中反馈的关键关系，做出无油移动反馈并标一处可能失败的地方。

For input and feedback, adapt “Tap → Contact → Flash” to [my material]. Show how hit feedback works in the new case. Produce this evidence — empty-tank cue. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的无油移动反馈]中的命中反馈。已知“缺少反馈会引起无效重复操作”。为碰岸、移动成功与没油分别做不同提示。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review hit feedback in [my empty-tank cue]. Use this criterion — Missing feedback invites repeated input. Distinguish coast contact, successful movement and empty fuel. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　缺少反馈会引起无效重复操作。

Missing feedback invites repeated input.

[↑ 68.05](#68-05) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-1a"></a>

### 操作手感 · Game feel

[68.05　输入和反馈 · Input and feedback](project-68.md#s05)　·　`x17-1a`

输入到画面反馈的即时感。<br>
Immediate feedback from input to visuals.

![操作手感 · Game feel](figures/x17-1a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以输入和反馈为例，用两句话对比“操作手感 / 响应延迟”。哪一处体现操作手感？

Make an original game called Lighthouse Supply. Contrast “Game feel / Input latency” in input and feedback in two sentences. Point to game feel.

**中阶 · Intermediate**　为输入和反馈做一份无油移动反馈。把[我的材料]按“操作手感 / 响应延迟”分列，标出需要同时考虑两者的地方。

Produce this evidence for input and feedback — empty-tank cue. Sort [my material] under “Game feel / Input latency”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的无油移动反馈]。如果把“操作手感 / 响应延迟”混用，哪项判断会变？用一个边界例、一项可观察证据解释操作手感的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my empty-tank cue]. Which decision changes if “Game feel / Input latency” are confused? Give a borderline case, an observable test for game feel and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　操作手感 / 响应延迟。动作迟钝可能来自反馈设计，也可能来自真实延迟。

Game feel / Input latency. Sluggish feel can reflect feedback design or measured lag.

[↑ 68.05](#68-05) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-1b"></a>

### 响应延迟 · Input latency

[68.05　输入和反馈 · Input and feedback](project-68.md#s05)　·　`x17-1b`

从按键到画面变化的时间差。<br>
Time between pressing and visual change.

![响应延迟 · Input latency](figures/x17-1b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以输入和反馈为例，用两句话对比“响应延迟 / 操作手感”。哪一处体现响应延迟？

Make an original game called Lighthouse Supply. Contrast “Input latency / Game feel” in input and feedback in two sentences. Point to input latency.

**中阶 · Intermediate**　为输入和反馈做一份无油移动反馈。把[我的材料]按“响应延迟 / 操作手感”分列，标出需要同时考虑两者的地方。

Produce this evidence for input and feedback — empty-tank cue. Sort [my material] under “Input latency / Game feel”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的无油移动反馈]。如果把“响应延迟 / 操作手感”混用，哪项判断会变？用一个边界例、一项可观察证据解释响应延迟的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my empty-tank cue]. Which decision changes if “Input latency / Game feel” are confused? Give a borderline case, an observable test for input latency and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　响应延迟 / 操作手感。动作迟钝可能来自反馈设计，也可能来自真实延迟。

Input latency / Game feel. Sluggish feel can reflect feedback design or measured lag.

[↑ 68.05](#68-05) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-7b"></a>

### 交互热区 · Interaction hotspot

[68.05　输入和反馈 · Input and feedback](project-68.md#s05)　·　`x17-7b`

可点击的区域范围。<br>
Area where clicks register as valid.

![交互热区 · Interaction hotspot](figures/x17-7b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以输入和反馈为例，用两句话对比“交互热区 / UI层级”。哪一处体现交互热区？

Make an original game called Lighthouse Supply. Contrast “Interaction hotspot / UI layer” in input and feedback in two sentences. Point to interaction hotspot.

**中阶 · Intermediate**　为输入和反馈做一份无油移动反馈。把[我的材料]按“交互热区 / UI层级”分列，标出需要同时考虑两者的地方。

Produce this evidence for input and feedback — empty-tank cue. Sort [my material] under “Interaction hotspot / UI layer”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的无油移动反馈]。如果把“交互热区 / UI层级”混用，哪项判断会变？用一个边界例、一项可观察证据解释交互热区的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my empty-tank cue]. Which decision changes if “Interaction hotspot / UI layer” are confused? Give a borderline case, an observable test for interaction hotspot and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　交互热区 / UI层级。视觉层次明确也要检查实际能点中的范围。

Interaction hotspot / UI layer. Clear hierarchy does not guarantee an adequate hit area.

[↑ 68.05](#68-05) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-10"></a>

### 缓动曲线 · Easing curve

[68.05　输入和反馈 · Input and feedback](project-68.md#s05)　·　`16.10`

控制速度随时间变化的轨迹。<br>
The speed profile over time.

![缓动曲线 · Easing curve](figures/16-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“输入和反馈”这一步，用一个小例子说明缓动曲线。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show easing curve in a small example for input and feedback. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无油移动反馈，标出缓动曲线的依据。原练习是“把线性位移改成先慢后快的曲线”。写出迁移到输入和反馈时必须改动的一个假设。

Use [my inputs] to produce this evidence — empty-tank cue. Mark an example of easing curve. Compare with the reference exercise “Change linear motion to slow-then-fast easing”. Which assumption changes for input and feedback?

**高阶 · Advanced**　请以游戏策划的视角审查[我的无油移动反馈]。按“控制速度随时间变化的轨迹”判断缓动曲线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my empty-tank cue] for easing curve. Apply this definition — The speed profile over time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　匀速运动看起来机械僵硬。

Constant speed looks robotic.

[↑ 68.05](#68-05) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-06"></a>

## 68.06　回合与状态 · Turn states

**本节交付 · Deliverable**　回合状态表 · turn states

[技能冷却 · Ability cooldown](#17-06) · [状态效果 · Status effect](#x17-3a) · [触发器 · Trigger](#x17-3b) · [状态机 · State machine](#o16-64)

<a id="17-06"></a>

### 技能冷却 · Ability cooldown

[68.06　回合与状态 · Turn states](project-68.md#s06)　·　`17.06`

释放后必须等待的再次可用时间。<br>
The wait before an ability becomes usable again.

![技能冷却 · Ability cooldown](figures/17-06.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“回合与状态”这一步，用一个小例子说明技能冷却。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show ability cooldown in a small example for turn states. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出回合状态表，标出技能冷却的依据。原练习是“把大招冷却设为八秒并显示倒计时”。写出迁移到回合与状态时必须改动的一个假设。

Use [my inputs] to produce this evidence — turn states. Mark an example of ability cooldown. Compare with the reference exercise “Set the ultimate cooldown to eight seconds and show a countdown”. Which assumption changes for turn states?

**高阶 · Advanced**　请以游戏策划的视角审查[我的回合状态表]。按“释放后必须等待的再次可用时间”判断技能冷却是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my turn states] for ability cooldown. Apply this definition — The wait before an ability becomes usable again. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有冷却会让高伤技能被连续滥用。

No cooldown invites constant spam of high damage skills.

[↑ 68.06](#68-06) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-3a"></a>

### 状态效果 · Status effect

[68.06　回合与状态 · Turn states](project-68.md#s06)　·　`x17-3a`

持续改变属性或行为的标记。<br>
Marker that alters stats or behavior over time.

![状态效果 · Status effect](figures/x17-3a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以回合与状态为例，用两句话对比“状态效果 / 触发器”。哪一处体现状态效果？

Make an original game called Lighthouse Supply. Contrast “Status effect / Trigger” in turn states in two sentences. Point to status effect.

**中阶 · Intermediate**　为回合与状态做一份回合状态表。把[我的材料]按“状态效果 / 触发器”分列，标出需要同时考虑两者的地方。

Produce this evidence for turn states — turn states. Sort [my material] under “Status effect / Trigger”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的回合状态表]。如果把“状态效果 / 触发器”混用，哪项判断会变？用一个边界例、一项可观察证据解释状态效果的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my turn states]. Which decision changes if “Status effect / Trigger” are confused? Give a borderline case, an observable test for status effect and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　状态效果 / 触发器。触发一次和持续生效需要分开记录。

Status effect / Trigger. A triggering event and its lasting effect need different records.

[↑ 68.06](#68-06) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-3b"></a>

### 触发器 · Trigger

[68.06　回合与状态 · Turn states](project-68.md#s06)　·　`x17-3b`

满足条件时激活一次的事件。<br>
Event activated once when conditions are met.

![触发器 · Trigger](figures/x17-3b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以回合与状态为例，用两句话对比“触发器 / 状态效果”。哪一处体现触发器？

Make an original game called Lighthouse Supply. Contrast “Trigger / Status effect” in turn states in two sentences. Point to trigger.

**中阶 · Intermediate**　为回合与状态做一份回合状态表。把[我的材料]按“触发器 / 状态效果”分列，标出需要同时考虑两者的地方。

Produce this evidence for turn states — turn states. Sort [my material] under “Trigger / Status effect”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的回合状态表]。如果把“触发器 / 状态效果”混用，哪项判断会变？用一个边界例、一项可观察证据解释触发器的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my turn states]. Which decision changes if “Trigger / Status effect” are confused? Give a borderline case, an observable test for trigger and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　触发器 / 状态效果。触发一次和持续生效需要分开记录。

Trigger / Status effect. A triggering event and its lasting effect need different records.

[↑ 68.06](#68-06) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[68.06　回合与状态 · Turn states](project-68.md#s06)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“回合与状态”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show state machine in a small example for turn states. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的回合状态表]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my turn states] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的回合状态表]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my turn states] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 68.06](#68-06) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-07"></a>

## 68.07　资源经济 · Resource economy

**本节交付 · Deliverable**　燃料收支账 · fuel ledger

[资源消耗口 · Resource sink](#t68-04) · [经济通胀 · Economy inflation](#17-05) · [成长曲线 · Progression curve](#x17-2a) · [资源产出率 · Resource yield rate](#x17-2b) · [任务奖励 · Quest reward](#x17-4b)

<a id="t68-04"></a>

### 资源消耗口 · Resource sink

[68.07　资源经济 · Resource economy](project-68.md#s07)　·　`T68.04`

让游戏资源按规则退出流通。<br>
Remove resources from the game economy.

![资源消耗口 · Resource sink](figures/px-68-04.png)

燃料 → 移动 → 剩余 · 2 → −1 → 1

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“燃料 → 移动 → 剩余”演示资源消耗口，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show resource sink with “2 → −1 → 1”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对资源经济，把“燃料 → 移动 → 剩余”换成[我的材料]里的例子。保留资源消耗口的关键关系，做出燃料收支账并标一处可能失败的地方。

For resource economy, adapt “2 → −1 → 1” to [my material]. Show how resource sink works in the new case. Produce this evidence — fuel ledger. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的燃料收支账]中的资源消耗口。已知“核对收支可防止无限积累”。每步多耗一点油后重算六回合内能否到港。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review resource sink in [my fuel ledger]. Use this criterion — Balance inflows against outflows. Increase movement cost by one and recheck six-turn feasibility. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　核对收支可防止无限积累。

Balance inflows against outflows.

[↑ 68.07](#68-07) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-05"></a>

### 经济通胀 · Economy inflation

[68.07　资源经济 · Resource economy](project-68.md#s07)　·　`17.05`

货币产出超过消耗导致价值缩水。<br>
Currency supply outpacing demand until value erodes.

![经济通胀 · Economy inflation](figures/17-05.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“资源经济”这一步，用一个小例子说明经济通胀。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show economy inflation in a small example for resource economy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出燃料收支账，标出经济通胀的依据。原练习是“统计每周金币流入流出并调整商店售价”。写出迁移到资源经济时必须改动的一个假设。

Use [my inputs] to produce this evidence — fuel ledger. Mark an example of economy inflation. Compare with the reference exercise “Track weekly gold inflow and outflow then adjust shop prices”. Which assumption changes for resource economy?

**高阶 · Advanced**　请以游戏策划的视角审查[我的燃料收支账]。按“货币产出超过消耗导致价值缩水”判断经济通胀是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my fuel ledger] for economy inflation. Apply this definition — Currency supply outpacing demand until value erodes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　通胀失控会让前期积累失去意义。

Runaway inflation makes early savings meaningless.

[↑ 68.07](#68-07) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-2a"></a>

### 成长曲线 · Progression curve

[68.07　资源经济 · Resource economy](project-68.md#s07)　·　`x17-2a`

能力随时间提升的节奏。<br>
Pace at which abilities grow over time.

![成长曲线 · Progression curve](figures/x17-2a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以资源经济为例，用两句话对比“成长曲线 / 资源产出率”。哪一处体现成长曲线？

Make an original game called Lighthouse Supply. Contrast “Progression curve / Resource yield rate” in resource economy in two sentences. Point to progression curve.

**中阶 · Intermediate**　为资源经济做一份燃料收支账。把[我的材料]按“成长曲线 / 资源产出率”分列，标出需要同时考虑两者的地方。

Produce this evidence for resource economy — fuel ledger. Sort [my material] under “Progression curve / Resource yield rate”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的燃料收支账]。如果把“成长曲线 / 资源产出率”混用，哪项判断会变？用一个边界例、一项可观察证据解释成长曲线的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my fuel ledger]. Which decision changes if “Progression curve / Resource yield rate” are confused? Give a borderline case, an observable test for progression curve and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　成长曲线 / 资源产出率。升级所需资源和获得速度共同决定等待时间。

Progression curve / Resource yield rate. Resource requirements and earning rates together determine time to progress.

[↑ 68.07](#68-07) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-2b"></a>

### 资源产出率 · Resource yield rate

[68.07　资源经济 · Resource economy](project-68.md#s07)　·　`x17-2b`

单位时间内获得的资源量。<br>
Amount of resources gained per unit time.

![资源产出率 · Resource yield rate](figures/x17-2b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以资源经济为例，用两句话对比“资源产出率 / 成长曲线”。哪一处体现资源产出率？

Make an original game called Lighthouse Supply. Contrast “Resource yield rate / Progression curve” in resource economy in two sentences. Point to resource yield rate.

**中阶 · Intermediate**　为资源经济做一份燃料收支账。把[我的材料]按“资源产出率 / 成长曲线”分列，标出需要同时考虑两者的地方。

Produce this evidence for resource economy — fuel ledger. Sort [my material] under “Resource yield rate / Progression curve”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的燃料收支账]。如果把“资源产出率 / 成长曲线”混用，哪项判断会变？用一个边界例、一项可观察证据解释资源产出率的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my fuel ledger]. Which decision changes if “Resource yield rate / Progression curve” are confused? Give a borderline case, an observable test for resource yield rate and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　资源产出率 / 成长曲线。升级所需资源和获得速度共同决定等待时间。

Resource yield rate / Progression curve. Resource requirements and earning rates together determine time to progress.

[↑ 68.07](#68-07) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-4b"></a>

### 任务奖励 · Quest reward

[68.07　资源经济 · Resource economy](project-68.md#s07)　·　`x17-4b`

完成后获得的回报。<br>
Reward granted upon completion.

![任务奖励 · Quest reward](figures/x17-4b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以资源经济为例，用两句话对比“任务奖励 / 任务目标”。哪一处体现任务奖励？

Make an original game called Lighthouse Supply. Contrast “Quest reward / Quest objective” in resource economy in two sentences. Point to quest reward.

**中阶 · Intermediate**　为资源经济做一份燃料收支账。把[我的材料]按“任务奖励 / 任务目标”分列，标出需要同时考虑两者的地方。

Produce this evidence for resource economy — fuel ledger. Sort [my material] under “Quest reward / Quest objective”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的燃料收支账]。如果把“任务奖励 / 任务目标”混用，哪项判断会变？用一个边界例、一项可观察证据解释任务奖励的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my fuel ledger]. Which decision changes if “Quest reward / Quest objective” are confused? Give a borderline case, an observable test for quest reward and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　任务奖励 / 任务目标。目标描述可检验的完成条件，奖励说明随后发生什么。

Quest reward / Quest objective. Completion criteria precede the reward they unlock.

[↑ 68.07](#68-07) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-08"></a>

## 68.08　角色行为 · Actor behaviours

**本节交付 · Deliverable**　可选巡逻规则 · optional patrol rule

[行为树 · Behavior tree](#17-08) · [AI巡逻路径 · Patrol path](#x17-6a) · [感知范围 · Detection range](#x17-6b)

<a id="17-08"></a>

### 行为树 · Behavior tree

[68.08　角色行为 · Actor behaviours](project-68.md#s08)　·　`17.08`

控制非玩家角色决策的层级结构。<br>
A hierarchical structure controlling nonplayer character decisions.

![行为树 · Behavior tree](figures/17-08.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“角色行为”这一步，用一个小例子说明行为树。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show behavior tree in a small example for actor behaviours. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可选巡逻规则，标出行为树的依据。原练习是“为守卫添加巡逻、警戒、追击三个子节点”。写出迁移到角色行为时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional patrol rule. Mark an example of behavior tree. Compare with the reference exercise “Add patrol, alert, and chase child nodes to the guard”. Which assumption changes for actor behaviours?

**高阶 · Advanced**　请以游戏策划的视角审查[我的可选巡逻规则]。按“控制非玩家角色决策的层级结构”判断行为树是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional patrol rule] for behavior tree. Apply this definition — A hierarchical structure controlling nonplayer character decisions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　行为混乱会让敌人表现得不像活物。

Chaotic behavior makes enemies feel lifeless.

[↑ 68.08](#68-08) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-6a"></a>

### AI巡逻路径 · Patrol path

[68.08　角色行为 · Actor behaviours](project-68.md#s08)　·　`x17-6a`

敌人按固定路线移动的轨迹。<br>
Fixed route enemies follow while patrolling.

![AI巡逻路径 · Patrol path](figures/x17-6a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以角色行为为例，用两句话对比“AI巡逻路径 / 感知范围”。哪一处体现AI巡逻路径？

Make an original game called Lighthouse Supply. Contrast “Patrol path / Detection range” in actor behaviours in two sentences. Point to patrol path.

**中阶 · Intermediate**　为角色行为做一份可选巡逻规则。把[我的材料]按“AI巡逻路径 / 感知范围”分列，标出需要同时考虑两者的地方。

Produce this evidence for actor behaviours — optional patrol rule. Sort [my material] under “Patrol path / Detection range”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的可选巡逻规则]。如果把“AI巡逻路径 / 感知范围”混用，哪项判断会变？用一个边界例、一项可观察证据解释AI巡逻路径的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional patrol rule]. Which decision changes if “Patrol path / Detection range” are confused? Give a borderline case, an observable test for patrol path and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　AI巡逻路径 / 感知范围。角色经过哪里和能察觉多远共同影响关卡可读性。

Patrol path / Detection range. Path and perception jointly shape how players read a level.

[↑ 68.08](#68-08) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-6b"></a>

### 感知范围 · Detection range

[68.08　角色行为 · Actor behaviours](project-68.md#s08)　·　`x17-6b`

能发现玩家的距离边界。<br>
Distance within which players can be detected.

![感知范围 · Detection range](figures/x17-6b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以角色行为为例，用两句话对比“感知范围 / AI巡逻路径”。哪一处体现感知范围？

Make an original game called Lighthouse Supply. Contrast “Detection range / Patrol path” in actor behaviours in two sentences. Point to detection range.

**中阶 · Intermediate**　为角色行为做一份可选巡逻规则。把[我的材料]按“感知范围 / AI巡逻路径”分列，标出需要同时考虑两者的地方。

Produce this evidence for actor behaviours — optional patrol rule. Sort [my material] under “Detection range / Patrol path”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的可选巡逻规则]。如果把“感知范围 / AI巡逻路径”混用，哪项判断会变？用一个边界例、一项可观察证据解释感知范围的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional patrol rule]. Which decision changes if “Detection range / Patrol path” are confused? Give a borderline case, an observable test for detection range and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　感知范围 / AI巡逻路径。角色经过哪里和能察觉多远共同影响关卡可读性。

Detection range / Patrol path. Path and perception jointly shape how players read a level.

[↑ 68.08](#68-08) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-09"></a>

## 68.09　世界、任务和台词 · World and dialogue

**本节交付 · Deliverable**　支线取舍卡 · optional quest

[分支后果 · Branch consequence](#17-07) · [叙事钩子 · Narrative hook](#17-13) · [线索链 · Clue chain](#17-14) · [对话选项 · Dialogue choice](#x17-5a) · [好感度阈值 · Affinity threshold](#x17-5b) · [硬设定 · Hard rule](#15-03) · [潜台词 · Subtext](#15-06)

<a id="17-07"></a>

### 分支后果 · Branch consequence

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`17.07`

玩家选择改变后续剧情的结果。<br>
How a player choice alters later story outcomes.

![分支后果 · Branch consequence](figures/17-07.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“世界、任务和台词”这一步，用一个小例子说明分支后果。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show branch consequence in a small example for world and dialogue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出支线取舍卡，标出分支后果的依据。原练习是“在选项后标注该决定关闭哪条支线”。写出迁移到世界、任务和台词时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional quest. Mark an example of branch consequence. Compare with the reference exercise “Tag each option with which side quest it closes”. Which assumption changes for world and dialogue?

**高阶 · Advanced**　请以游戏策划的视角审查[我的支线取舍卡]。按“玩家选择改变后续剧情的结果”判断分支后果是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest] for branch consequence. Apply this definition — How a player choice alters later story outcomes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　后果不明会让玩家感觉选择没有重量。

Unclear consequences make choices feel weightless.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-13"></a>

### 叙事钩子 · Narrative hook

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`17.13`

吸引玩家继续探索的悬念线索。<br>
A suspense clue that pulls players deeper.

![叙事钩子 · Narrative hook](figures/17-13.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“世界、任务和台词”这一步，用一个小例子说明叙事钩子。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show narrative hook in a small example for world and dialogue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出支线取舍卡，标出叙事钩子的依据。原练习是“在废墟里留一封提到失踪矿工的信”。写出迁移到世界、任务和台词时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional quest. Mark an example of narrative hook. Compare with the reference exercise “Leave a letter in the ruins mentioning a missing miner”. Which assumption changes for world and dialogue?

**高阶 · Advanced**　请以游戏策划的视角审查[我的支线取舍卡]。按“吸引玩家继续探索的悬念线索”判断叙事钩子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest] for narrative hook. Apply this definition — A suspense clue that pulls players deeper. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有钩子会让探索失去方向感。

Without hooks exploration loses direction.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="17-14"></a>

### 线索链 · Clue chain

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`17.14`

解谜中前后依赖的提示序列。<br>
A dependent sequence of hints in a puzzle.

![线索链 · Clue chain](figures/17-14.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“世界、任务和台词”这一步，用一个小例子说明线索链。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show clue chain in a small example for world and dialogue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出支线取舍卡，标出线索链的依据。原练习是“把钥匙位置藏在密码解出的抽屉里”。写出迁移到世界、任务和台词时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional quest. Mark an example of clue chain. Compare with the reference exercise “Hide the key in the drawer opened by the solved code”. Which assumption changes for world and dialogue?

**高阶 · Advanced**　请以游戏策划的视角审查[我的支线取舍卡]。按“解谜中前后依赖的提示序列”判断线索链是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest] for clue chain. Apply this definition — A dependent sequence of hints in a puzzle. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　线索断裂会让玩家卡在无法推进处。

Broken clues trap players at an unsolvable point.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-5a"></a>

### 对话选项 · Dialogue choice

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`x17-5a`

玩家可选择的回应方式。<br>
Response options available to the player.

![对话选项 · Dialogue choice](figures/x17-5a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以世界、任务和台词为例，用两句话对比“对话选项 / 好感度阈值”。哪一处体现对话选项？

Make an original game called Lighthouse Supply. Contrast “Dialogue choice / Affinity threshold” in world and dialogue in two sentences. Point to dialogue choice.

**中阶 · Intermediate**　为世界、任务和台词做一份支线取舍卡。把[我的材料]按“对话选项 / 好感度阈值”分列，标出需要同时考虑两者的地方。

Produce this evidence for world and dialogue — optional quest. Sort [my material] under “Dialogue choice / Affinity threshold”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的支线取舍卡]。如果把“对话选项 / 好感度阈值”混用，哪项判断会变？用一个边界例、一项可观察证据解释对话选项的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest]. Which decision changes if “Dialogue choice / Affinity threshold” are confused? Give a borderline case, an observable test for dialogue choice and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　对话选项 / 好感度阈值。有分支并不意味着所有选项此刻都能使用。

Dialogue choice / Affinity threshold. Branches can exist even when their choices are currently unavailable.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-5b"></a>

### 好感度阈值 · Affinity threshold

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`x17-5b`

解锁特殊互动的关系值门槛。<br>
Relationship value needed to unlock special interactions.

![好感度阈值 · Affinity threshold](figures/x17-5b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以世界、任务和台词为例，用两句话对比“好感度阈值 / 对话选项”。哪一处体现好感度阈值？

Make an original game called Lighthouse Supply. Contrast “Affinity threshold / Dialogue choice” in world and dialogue in two sentences. Point to affinity threshold.

**中阶 · Intermediate**　为世界、任务和台词做一份支线取舍卡。把[我的材料]按“好感度阈值 / 对话选项”分列，标出需要同时考虑两者的地方。

Produce this evidence for world and dialogue — optional quest. Sort [my material] under “Affinity threshold / Dialogue choice”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的支线取舍卡]。如果把“好感度阈值 / 对话选项”混用，哪项判断会变？用一个边界例、一项可观察证据解释好感度阈值的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest]. Which decision changes if “Affinity threshold / Dialogue choice” are confused? Give a borderline case, an observable test for affinity threshold and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　好感度阈值 / 对话选项。有分支并不意味着所有选项此刻都能使用。

Affinity threshold / Dialogue choice. Branches can exist even when their choices are currently unavailable.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="15-03"></a>

### 硬设定 · Hard rule

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`15.03`

世界观中不可违背的运作法则。<br>
An inviolable operating law within the fictional world.

![硬设定 · Hard rule](figures/15-03.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“世界、任务和台词”这一步，用一个小例子说明硬设定。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show hard rule in a small example for world and dialogue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出支线取舍卡，标出硬设定的依据。原练习是“列出魔法或科技不能做什么并标注代价”。写出迁移到世界、任务和台词时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional quest. Mark an example of hard rule. Compare with the reference exercise “List what magic or technology cannot do and note its cost”. Which assumption changes for world and dialogue?

**高阶 · Advanced**　请以游戏策划的视角审查[我的支线取舍卡]。按“世界观中不可违背的运作法则”判断硬设定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest] for hard rule. Apply this definition — An inviolable operating law within the fictional world. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　角色随意突破规则会让读者怀疑后续一切。

Characters breaking rules at will make readers distrust later events.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="15-06"></a>

### 潜台词 · Subtext

[68.09　世界、任务和台词 · World and dialogue](project-68.md#s09)　·　`15.06`

对白表面意思之下的真实意图。<br>
The true intent beneath the literal words spoken.

![潜台词 · Subtext](figures/15-06.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“世界、任务和台词”这一步，用一个小例子说明潜台词。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show subtext in a small example for world and dialogue. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出支线取舍卡，标出潜台词的依据。原练习是“改写一句对白让角色回避直接说出需求”。写出迁移到世界、任务和台词时必须改动的一个假设。

Use [my inputs] to produce this evidence — optional quest. Mark an example of subtext. Compare with the reference exercise “Rewrite a line so the character avoids stating the need directly”. Which assumption changes for world and dialogue?

**高阶 · Advanced**　请以游戏策划的视角审查[我的支线取舍卡]。按“对白表面意思之下的真实意图”判断潜台词是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my optional quest] for subtext. Apply this definition — The true intent beneath the literal words spoken. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直白的对白剥夺了读者参与解读的乐趣。

Overt dialogue robs readers of the pleasure of interpretation.

[↑ 68.09](#68-09) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-10"></a>

## 68.10　美术与精灵 · Game art

**本节交付 · Deliverable**　船只精灵表 · boat sprites

[精灵帧 · Sprite frame](#17-10) · [调色板 · Palette](#x17-8a) · [色深 · Color depth](#x17-8b) · [游戏概念设计 · Game concept art](#o39-4) · [洋葱皮 · Onion skinning](#16-11)

<a id="17-10"></a>

### 精灵帧 · Sprite frame

[68.10　美术与精灵 · Game art](project-68.md#s10)　·　`17.10`

动画序列中的一张独立图像。<br>
One standalone image inside an animation sequence.

![精灵帧 · Sprite frame](figures/17-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“美术与精灵”这一步，用一个小例子说明精灵帧。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show sprite frame in a small example for game art. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出船只精灵表，标出精灵帧的依据。原练习是“把奔跑动画拆成八帧并保持脚底对齐”。写出迁移到美术与精灵时必须改动的一个假设。

Use [my inputs] to produce this evidence — boat sprites. Mark an example of sprite frame. Compare with the reference exercise “Split the run cycle into eight frames and align the feet”. Which assumption changes for game art?

**高阶 · Advanced**　请以游戏策划的视角审查[我的船只精灵表]。按“动画序列中的一张独立图像”判断精灵帧是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my boat sprites] for sprite frame. Apply this definition — One standalone image inside an animation sequence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　帧序错乱会让角色动作显得抽搐。

Wrong frame order makes character motion twitchy.

[↑ 68.10](#68-10) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-8a"></a>

### 调色板 · Palette

[68.10　美术与精灵 · Game art](project-68.md#s10)　·　`x17-8a`

限定使用的颜色集合。<br>
Restricted set of colors used in art.

![调色板 · Palette](figures/x17-8a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以美术与精灵为例，用两句话对比“调色板 / 色深”。哪一处体现调色板？

Make an original game called Lighthouse Supply. Contrast “Palette / Color depth” in game art in two sentences. Point to palette.

**中阶 · Intermediate**　为美术与精灵做一份船只精灵表。把[我的材料]按“调色板 / 色深”分列，标出需要同时考虑两者的地方。

Produce this evidence for game art — boat sprites. Sort [my material] under “Palette / Color depth”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的船只精灵表]。如果把“调色板 / 色深”混用，哪项判断会变？用一个边界例、一项可观察证据解释调色板的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my boat sprites]. Which decision changes if “Palette / Color depth” are confused? Give a borderline case, an observable test for palette and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　调色板 / 色深。选择了几种颜色与存储能表示几种颜色并不相同。

Palette / Color depth. A selected palette can use fewer colors than its encoding permits.

[↑ 68.10](#68-10) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-8b"></a>

### 色深 · Color depth

[68.10　美术与精灵 · Game art](project-68.md#s10)　·　`x17-8b`

每个像素可用的颜色位数。<br>
Number of color values per pixel.

![色深 · Color depth](figures/x17-8b.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以美术与精灵为例，用两句话对比“色深 / 调色板”。哪一处体现色深？

Make an original game called Lighthouse Supply. Contrast “Color depth / Palette” in game art in two sentences. Point to color depth.

**中阶 · Intermediate**　为美术与精灵做一份船只精灵表。把[我的材料]按“色深 / 调色板”分列，标出需要同时考虑两者的地方。

Produce this evidence for game art — boat sprites. Sort [my material] under “Color depth / Palette”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的船只精灵表]。如果把“色深 / 调色板”混用，哪项判断会变？用一个边界例、一项可观察证据解释色深的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my boat sprites]. Which decision changes if “Color depth / Palette” are confused? Give a borderline case, an observable test for color depth and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　色深 / 调色板。选择了几种颜色与存储能表示几种颜色并不相同。

Color depth / Palette. A selected palette can use fewer colors than its encoding permits.

[↑ 68.10](#68-10) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o39-4"></a>

### 游戏概念设计 · Game concept art

[68.10　美术与精灵 · Game art](project-68.md#s10)　·　`o39.4`

为角色、道具或场景的后续制作确定视觉方向。<br>
Set the visual direction for later character, prop or environment production.

![游戏概念设计 · Game concept art](../01-画图与设计/01-AI绘画/atlas/figures/18-04.png)

图例练习 · Illustration exercise<br>
游戏道具设定。一只橙色便携收音机。旧收音机道具设定。橙色机壳、双旋钮和提手是识别标记。<br>
Game prop sheet. An orange portable radio. Design a worn game prop. Keep the orange shell, twin knobs and carry handle as recognition cues.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“美术与精灵”这一步，用一个小例子说明游戏概念设计。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show game concept art in a small example for game art. Name a clue I can find in the result.

**中阶 · Intermediate**　把“为角色、道具或场景的后续制作确定视觉方向”用在[我的船只精灵表]里。给出运用游戏概念设计之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my boat sprites] — Set the visual direction for later character, prop or environment production. Show before and after versions for game concept art. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的船只精灵表]。按“为角色、道具或场景的后续制作确定视觉方向”判断游戏概念设计是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my boat sprites] for game concept art. Apply this definition — Set the visual direction for later character, prop or environment production. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 建模需要跨面一致。同一条接缝跨正视与侧视的位置必须一致，否则三维制作无法确定厚度。

In the illustrated case — Modeling needs consistent seams. Matching seam heights across views lets a modeler infer depth.

[↑ 68.10](#68-10) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-11"></a>

### 洋葱皮 · Onion skinning

[68.10　美术与精灵 · Game art](project-68.md#s10)　·　`16.11`

半透明显示前后帧辅助作画。<br>
Show previous frames faintly for drawing.

![洋葱皮 · Onion skinning](figures/16-11.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“美术与精灵”这一步，用一个小例子说明洋葱皮。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show onion skinning in a small example for game art. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出船只精灵表，标出洋葱皮的依据。原练习是“打开洋葱皮对照上一帧画下一帧”。写出迁移到美术与精灵时必须改动的一个假设。

Use [my inputs] to produce this evidence — boat sprites. Mark an example of onion skinning. Compare with the reference exercise “Enable onion skinning before drawing the next frame”. Which assumption changes for game art?

**高阶 · Advanced**　请以游戏策划的视角审查[我的船只精灵表]。按“半透明显示前后帧辅助作画”判断洋葱皮是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my boat sprites] for onion skinning. Apply this definition — Show previous frames faintly for drawing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不看前帧会导致动作跳脱。

Ignoring prior frames breaks motion continuity.

[↑ 68.10](#68-10) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-11"></a>

## 68.11　场景和碰撞 · Scenes and collisions

**本节交付 · Deliverable**　岸线碰撞图 · coast bounds

[碰撞体 · Collider](#17-11) · [碰撞体积 · Collision volume](#16-13) · [动作间距 · Spacing](#t77-04)

<a id="17-11"></a>

### 碰撞体 · Collider

[68.11　场景和碰撞 · Scenes and collisions](project-68.md#s11)　·　`17.11`

判定物体接触与阻挡的几何形状。<br>
The geometry used to test contact and blocking.

![碰撞体 · Collider](figures/17-11.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“场景和碰撞”这一步，用一个小例子说明碰撞体。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show collider in a small example for scenes and collisions. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出岸线碰撞图，标出碰撞体的依据。原练习是“给门框设置触发器使玩家进入时开门”。写出迁移到场景和碰撞时必须改动的一个假设。

Use [my inputs] to produce this evidence — coast bounds. Mark an example of collider. Compare with the reference exercise “Place a trigger on the door frame so entry opens it”. Which assumption changes for scenes and collisions?

**高阶 · Advanced**　请以游戏策划的视角审查[我的岸线碰撞图]。按“判定物体接触与阻挡的几何形状”判断碰撞体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my coast bounds] for collider. Apply this definition — The geometry used to test contact and blocking. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　碰撞体错位会让玩家穿墙或卡住。

Misplaced colliders let players clip walls or get stuck.

[↑ 68.11](#68-11) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-13"></a>

### 碰撞体积 · Collision volume

[68.11　场景和碰撞 · Scenes and collisions](project-68.md#s11)　·　`16.13`

限制物体互相穿透的简化体。<br>
A simplified body that prevents overlap.

![碰撞体积 · Collision volume](figures/16-13.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“场景和碰撞”这一步，用一个小例子说明碰撞体积。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show collision volume in a small example for scenes and collisions. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出岸线碰撞图，标出碰撞体积的依据。原练习是“给布料添加刚体碰撞壳”。写出迁移到场景和碰撞时必须改动的一个假设。

Use [my inputs] to produce this evidence — coast bounds. Mark an example of collision volume. Compare with the reference exercise “Add rigid collision shells around cloth”. Which assumption changes for scenes and collisions?

**高阶 · Advanced**　请以游戏策划的视角审查[我的岸线碰撞图]。按“限制物体互相穿透的简化体”判断碰撞体积是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my coast bounds] for collision volume. Apply this definition — A simplified body that prevents overlap. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有碰撞壳会让布料穿过桌面。

Cloth passes through tables without collision shells.

[↑ 68.11](#68-11) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="t77-04"></a>

### 动作间距 · Spacing

[68.11　场景和碰撞 · Scenes and collisions](project-68.md#s11)　·　`T77.04`

相邻画面中同一点移动的距离。<br>
Distance a point travels between frames.

![动作间距 · Spacing](figures/px-77-04.png)

位置 → 位置 → 位置 · x0 → x2 → x6

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“位置 → 位置 → 位置”演示动作间距，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show spacing with “x0 → x2 → x6”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对场景和碰撞，把“位置 → 位置 → 位置”换成[我的材料]里的例子。保留动作间距的关键关系，做出岸线碰撞图并标一处可能失败的地方。

For scenes and collisions, adapt “x0 → x2 → x6” to [my material]. Show how spacing works in the new case. Produce this evidence — coast bounds. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的岸线碰撞图]中的动作间距。已知“相同时长下间距增大表示加速”。保持总帧数不变，调整弧顶附近的姿势间距。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review spacing in [my coast bounds]. Use this criterion — Growing gaps over equal times indicate acceleration. Hold duration fixed and vary spacing near the apex. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　相同时长下间距增大表示加速。

Growing gaps over equal times indicate acceleration.

[↑ 68.11](#68-11) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-12"></a>

## 68.12　界面与引导 · Interface and tutorial

**本节交付 · Deliverable**　首回合教程 · tutorial turn

[新手引导 · Onboarding tutorial](#17-09) · [UI层级 · UI layer](#x17-7a) · [操作优先级 · Action priority](#37-07) · [对比度阈值 · Contrast threshold](#37-11) · [触控目标 · Touch target](#56-10)

<a id="17-09"></a>

### 新手引导 · Onboarding tutorial

[68.12　界面与引导 · Interface and tutorial](project-68.md#s12)　·　`17.09`

教玩家掌握基础操作的入门流程。<br>
The introductory flow teaching basic controls.

![新手引导 · Onboarding tutorial](figures/17-09.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“界面与引导”这一步，用一个小例子说明新手引导。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show onboarding tutorial in a small example for interface and tutorial. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首回合教程，标出新手引导的依据。原练习是“用第一个敌人演示移动、攻击、闪避”。写出迁移到界面与引导时必须改动的一个假设。

Use [my inputs] to produce this evidence — tutorial turn. Mark an example of onboarding tutorial. Compare with the reference exercise “Use the first enemy to demonstrate move, attack, and dodge”. Which assumption changes for interface and tutorial?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首回合教程]。按“教玩家掌握基础操作的入门流程”判断新手引导是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my tutorial turn] for onboarding tutorial. Apply this definition — The introductory flow teaching basic controls. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　引导过长会让玩家还没玩就先厌烦。

Overlong tutorials bore players before real play begins.

[↑ 68.12](#68-12) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="x17-7a"></a>

### UI层级 · UI layer

[68.12　界面与引导 · Interface and tutorial](project-68.md#s12)　·　`x17-7a`

界面元素的前后遮挡顺序。<br>
Stacking order of interface elements.

![UI层级 · UI layer](figures/x17-7a.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。以界面与引导为例，用两句话对比“UI层级 / 交互热区”。哪一处体现UI层级？

Make an original game called Lighthouse Supply. Contrast “UI layer / Interaction hotspot” in interface and tutorial in two sentences. Point to UI layer.

**中阶 · Intermediate**　为界面与引导做一份首回合教程。把[我的材料]按“UI层级 / 交互热区”分列，标出需要同时考虑两者的地方。

Produce this evidence for interface and tutorial — tutorial turn. Sort [my material] under “UI layer / Interaction hotspot”. Flag a decision that needs both.

**高阶 · Advanced**　作为游戏策划复核[我的首回合教程]。如果把“UI层级 / 交互热区”混用，哪项判断会变？用一个边界例、一项可观察证据解释UI层级的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my tutorial turn]. Which decision changes if “UI layer / Interaction hotspot” are confused? Give a borderline case, an observable test for UI layer and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　UI层级 / 交互热区。视觉层次明确也要检查实际能点中的范围。

UI layer / Interaction hotspot. Clear hierarchy does not guarantee an adequate hit area.

[↑ 68.12](#68-12) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-07"></a>

### 操作优先级 · Action priority

[68.12　界面与引导 · Interface and tutorial](project-68.md#s12)　·　`37.07`

把高频高影响按钮放在最显眼位置。<br>
Place high-frequency high-impact buttons in the most visible spot.

![操作优先级 · Action priority](figures/37-07.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“界面与引导”这一步，用一个小例子说明操作优先级。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show action priority in a small example for interface and tutorial. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首回合教程，标出操作优先级的依据。原练习是“把批量导出放在表格工具栏左侧”。写出迁移到界面与引导时必须改动的一个假设。

Use [my inputs] to produce this evidence — tutorial turn. Mark an example of action priority. Compare with the reference exercise “Put bulk export on the left side of the table toolbar”. Which assumption changes for interface and tutorial?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首回合教程]。按“把高频高影响按钮放在最显眼位置”判断操作优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my tutorial turn] for action priority. Apply this definition — Place high-frequency high-impact buttons in the most visible spot. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把删除放最前容易误触清空数据。

Leading with delete invites accidental mass removal.

[↑ 68.12](#68-12) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-11"></a>

### 对比度阈值 · Contrast threshold

[68.12　界面与引导 · Interface and tutorial](project-68.md#s12)　·　`37.11`

文字与背景亮度差达到可辨识下限。<br>
Text and background brightness difference meets the legibility floor.

![对比度阈值 · Contrast threshold](figures/37-11.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“界面与引导”这一步，用一个小例子说明对比度阈值。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show contrast threshold in a small example for interface and tutorial. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首回合教程，标出对比度阈值的依据。原练习是“用取色器核对正文对比度是否达标”。写出迁移到界面与引导时必须改动的一个假设。

Use [my inputs] to produce this evidence — tutorial turn. Mark an example of contrast threshold. Compare with the reference exercise “Use a color picker to verify body text contrast passes”. Which assumption changes for interface and tutorial?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首回合教程]。按“文字与背景亮度差达到可辨识下限”判断对比度阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my tutorial turn] for contrast threshold. Apply this definition — Text and background brightness difference meets the legibility floor. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　浅色灰字在白底上小字号难读。

Light gray text on white is hard to read at small sizes.

[↑ 68.12](#68-12) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-10"></a>

### 触控目标 · Touch target

[68.12　界面与引导 · Interface and tutorial](project-68.md#s12)　·　`56.10`

屏幕上响应触摸的区域。<br>
An area on screen that responds to touch.

![触控目标 · Touch target](figures/56-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“界面与引导”这一步，用一个小例子说明触控目标。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show touch target in a small example for interface and tutorial. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首回合教程，标出触控目标的依据。原练习是“画出图标与可点击边界，检查相邻区域是否重叠”。写出迁移到界面与引导时必须改动的一个假设。

Use [my inputs] to produce this evidence — tutorial turn. Mark an example of touch target. Compare with the reference exercise “Outline icons and their hit areas and check neighboring targets for overlap”. Which assumption changes for interface and tutorial?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首回合教程]。按“屏幕上响应触摸的区域”判断触控目标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my tutorial turn] for touch target. Apply this definition — An area on screen that responds to touch. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标太小会误触相邻项。

Targets that are too small cause accidental taps.

[↑ 68.12](#68-12) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-13"></a>

## 68.13　声音与替代提示 · Audio alternatives

**本节交付 · Deliverable**　声音对应的视觉提示 · visual sound cues

[拟音点 · Foley cue](#14-08) · [声景 · Soundscape](#14-09) · [声响标注 · Sound cue labeling](#56-03)

<a id="14-08"></a>

### 拟音点 · Foley cue

[68.13　声音与替代提示 · Audio alternatives](project-68.md#s13)　·　`14.08`

剧本中需要补录动作声的位置。<br>
Where a scripted action needs recorded sound.

![拟音点 · Foley cue](figures/14-08.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“声音与替代提示”这一步，用一个小例子说明拟音点。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show foley cue in a small example for audio alternatives. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出声音对应的视觉提示，标出拟音点的依据。原练习是“列出开门倒水等动作并标时间码”。写出迁移到声音与替代提示时必须改动的一个假设。

Use [my inputs] to produce this evidence — visual sound cues. Mark an example of foley cue. Compare with the reference exercise “List actions like door and pour with timecodes”. Which assumption changes for audio alternatives?

**高阶 · Advanced**　请以游戏策划的视角审查[我的声音对应的视觉提示]。按“剧本中需要补录动作声的位置”判断拟音点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my visual sound cues] for foley cue. Apply this definition — Where a scripted action needs recorded sound. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏掉动作声会让场景显得空洞。

Missing action sounds leave scenes feeling empty.

[↑ 68.13](#68-13) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="14-09"></a>

### 声景 · Soundscape

[68.13　声音与替代提示 · Audio alternatives](project-68.md#s13)　·　`14.09`

一段戏里所有声音的整体氛围。<br>
The overall sonic atmosphere of a scene.

![声景 · Soundscape](figures/14-09.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“声音与替代提示”这一步，用一个小例子说明声景。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show soundscape in a small example for audio alternatives. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出声音对应的视觉提示，标出声景的依据。原练习是“先铺环境底再叠人物对白”。写出迁移到声音与替代提示时必须改动的一个假设。

Use [my inputs] to produce this evidence — visual sound cues. Mark an example of soundscape. Compare with the reference exercise “Lay the ambient bed before adding dialogue”. Which assumption changes for audio alternatives?

**高阶 · Advanced**　请以游戏策划的视角审查[我的声音对应的视觉提示]。按“一段戏里所有声音的整体氛围”判断声景是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my visual sound cues] for soundscape. Apply this definition — The overall sonic atmosphere of a scene. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先放对白再补背景会破坏空间感。

Adding ambience after dialogue breaks spatial coherence.

[↑ 68.13](#68-13) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-03"></a>

### 声响标注 · Sound cue labeling

[68.13　声音与替代提示 · Audio alternatives](project-68.md#s13)　·　`56.03`

在字幕里写出非语言声音。<br>
Writing non-speech sounds into captions.

![声响标注 · Sound cue labeling](figures/56-03.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“声音与替代提示”这一步，用一个小例子说明声响标注。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show sound cue labeling in a small example for audio alternatives. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出声音对应的视觉提示，标出声响标注的依据。原练习是“把门铃声标成“门铃响””。写出迁移到声音与替代提示时必须改动的一个假设。

Use [my inputs] to produce this evidence — visual sound cues. Mark an example of sound cue labeling. Compare with the reference exercise “Label the doorbell as “doorbell rings””. Which assumption changes for audio alternatives?

**高阶 · Advanced**　请以游戏策划的视角审查[我的声音对应的视觉提示]。按“在字幕里写出非语言声音”判断声响标注是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my visual sound cues] for sound cue labeling. Apply this definition — Writing non-speech sounds into captions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　听障观众无法从画面得知来源。

Deaf viewers cannot infer the source from visuals alone.

[↑ 68.13](#68-13) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-14"></a>

## 68.14　存档与重开 · Save and restart

**本节交付 · Deliverable**　重开前后状态 · reset trace

[存档点 · Save point](#t68-06) · [本地持久化 · Local persistence](#o16-15) · [序列化 · Serialization](#o16-53) · [反序列化 · Deserialization](#o16-54) · [原子写入 · Atomic write](#06-10)

<a id="t68-06"></a>

### 存档点 · Save point

[68.14　存档与重开 · Save and restart](project-68.md#s14)　·　`T68.06`

允许从明确状态继续游戏的位置。<br>
A state from which play can resume.

![存档点 · Save point](figures/px-68-06.png)

第几格 → 油量 → 第几轮 · 3 → 0 → 2

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“第几格 → 油量 → 第几轮”演示存档点，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show save point with “3 → 0 → 2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对存档与重开，把“第几格 → 油量 → 第几轮”换成[我的材料]里的例子。保留存档点的关键关系，做出重开前后状态并标一处可能失败的地方。

For save and restart, adapt “3 → 0 → 2” to [my material]. Show how save point works in the new case. Produce this evidence — reset trace. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的重开前后状态]中的存档点。已知“恢复时遗漏回合会改变胜负条件”。从第三回合恢复，核对位置、油量、剩余回合。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review save point in [my reset trace]. Use this criterion — Missing turns change win conditions. Restore turn three and verify position, fuel and turns left. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　恢复时遗漏回合会改变胜负条件。

Missing turns change win conditions.

[↑ 68.14](#68-14) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-15"></a>

### 本地持久化 · Local persistence

[68.14　存档与重开 · Save and restart](project-68.md#s14)　·　`o16.15`

让数据留在设备上并跨页面刷新保存。<br>
Store data on the device across page reloads.

![本地持久化 · Local persistence](../06-编程与数据/16-小工具开发/figures/16-15.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。 按以下新条件处理 若需要刷新后恢复，必须重新说明哪项存储约定？ 对照仅内存和本地保存的清除入口、期限和说明。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — A normal clear can be undone once. A full page purge discards the undo buffer too. Apply this change — What if refreshing must restore the list? Compare memory-only and local retention with deletion controls, duration and notice.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“存档与重开”这一步，用一个小例子说明本地持久化。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show local persistence in a small example for save and restart. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让数据留在设备上并跨页面刷新保存”用在[我的重开前后状态]里。给出运用本地持久化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reset trace] — Store data on the device across page reloads. Show before and after versions for local persistence. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的重开前后状态]。按“让数据留在设备上并跨页面刷新保存”判断本地持久化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my reset trace] for local persistence. Apply this definition — Store data on the device across page reloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

In the illustrated case — Restoration outlives the page. Users need to know who can still see the list and how to clear it.

[↑ 68.14](#68-14) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-53"></a>

### 序列化 · Serialization

[68.14　存档与重开 · Save and restart](project-68.md#s14)　·　`o16.53`

把数据转成可保存形式。<br>
Encoding data for storage.

![序列化 · Serialization](../06-编程与数据/16-小工具开发/figures/16-53.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「序列化」，把条目转成JSON。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Serialization”. Encode records as JSON. Show the key step and its result.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“存档与重开”这一步，用一个小例子说明序列化。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show serialization in a small example for save and restart. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数据转成可保存形式”用在[我的重开前后状态]里。给出运用序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reset trace] — Encoding data for storage. Show before and after versions for serialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的重开前后状态]。按“把数据转成可保存形式”判断序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my reset trace] for serialization. Apply this definition — Encoding data for storage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对象需跨存储边界。

In the illustrated case — Objects cross storage boundaries.

[↑ 68.14](#68-14) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-54"></a>

### 反序列化 · Deserialization

[68.14　存档与重开 · Save and restart](project-68.md#s14)　·　`o16.54`

从保存形式还原数据。<br>
Rebuilding saved data.

![反序列化 · Deserialization](../06-编程与数据/16-小工具开发/figures/16-54.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Deserialization”. Check fields after parsing. Show the key step and its result.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“存档与重开”这一步，用一个小例子说明反序列化。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show deserialization in a small example for save and restart. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从保存形式还原数据”用在[我的重开前后状态]里。给出运用反序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reset trace] — Rebuilding saved data. Show before and after versions for deserialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的重开前后状态]。按“从保存形式还原数据”判断反序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my reset trace] for deserialization. Apply this definition — Rebuilding saved data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 语法正确也可能缺项。

In the illustrated case — Valid syntax can lack fields.

[↑ 68.14](#68-14) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-10"></a>

### 原子写入 · Atomic write

[68.14　存档与重开 · Save and restart](project-68.md#s14)　·　`06.10`

先写临时文件再改名覆盖目标。<br>
Write temp file then rename over target.

![原子写入 · Atomic write](figures/06-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“存档与重开”这一步，用一个小例子说明原子写入。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show atomic write in a small example for save and restart. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重开前后状态，标出原子写入的依据。原练习是“在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换”。写出迁移到存档与重开时必须改动的一个假设。

Use [my inputs] to produce this evidence — reset trace. Mark an example of atomic write. Compare with the reference exercise “Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox”. Which assumption changes for save and restart?

**高阶 · Advanced**　请以游戏策划的视角审查[我的重开前后状态]。按“先写临时文件再改名覆盖目标”判断原子写入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my reset trace] for atomic write. Apply this definition — Write temp file then rename over target. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　中途崩溃留下半截文件污染下次批处理。

Crash mid-write leaves partial files corrupting next run.

[↑ 68.14](#68-14) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-15"></a>

## 68.15　失败与死局 · Failure states

**本节交付 · Deliverable**　不可胜状态样例 · unwinnable state

[软锁 · Soft lock](#t68-05) · [边界条件 · Edge case](#06-12) · [不变量 · Invariant](#o17-20) · [断言 · Assertion](#o17-31)

<a id="t68-05"></a>

### 软锁 · Soft lock

[68.15　失败与死局 · Failure states](project-68.md#s15)　·　`T68.05`

仍能操作却无法推进或退出的局面。<br>
Input remains but progress is blocked.

![软锁 · Soft lock](figures/px-68-05.png)

无油 → 无补给 → 卡住 · Empty → No refill → Stuck

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“无油 → 无补给 → 卡住”演示软锁，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show soft lock with “Empty → No refill → Stuck”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对失败与死局，把“无油 → 无补给 → 卡住”换成[我的材料]里的例子。保留软锁的关键关系，做出不可胜状态样例并标一处可能失败的地方。

For failure states, adapt “Empty → No refill → Stuck” to [my material]. Show how soft lock works in the new case. Produce this evidence — unwinnable state. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的不可胜状态样例]中的软锁。已知“需要退出或重新开始的恢复路径”。区分零油可补给、已判负和无操作可选。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review soft lock in [my unwinnable state]. Use this criterion — Provide an exit or restart path. Separate refuellable zero, defeat and no legal action. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　需要退出或重新开始的恢复路径。

Provide an exit or restart path.

[↑ 68.15](#68-15) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-12"></a>

### 边界条件 · Edge case

[68.15　失败与死局 · Failure states](project-68.md#s15)　·　`06.12`

输入处于极值或空集时的行为。<br>
Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case](figures/06-12.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“失败与死局”这一步，用一个小例子说明边界条件。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show edge case in a small example for failure states. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出不可胜状态样例，标出边界条件的依据。原练习是“为空列表和单元素各写一条断言”。写出迁移到失败与死局时必须改动的一个假设。

Use [my inputs] to produce this evidence — unwinnable state. Mark an example of edge case. Compare with the reference exercise “Write assertions for empty list and single element”. Which assumption changes for failure states?

**高阶 · Advanced**　请以游戏策划的视角审查[我的不可胜状态样例]。按“输入处于极值或空集时的行为”判断边界条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my unwinnable state] for edge case. Apply this definition — Behavior when inputs hit extremes or empty sets. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只测正常路径上线后空数据直接报错。

Testing only normal paths breaks on empty production data.

[↑ 68.15](#68-15) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-20"></a>

### 不变量 · Invariant

[68.15　失败与死局 · Failure states](project-68.md#s15)　·　`o17.20`

操作前后必须始终成立的规则。<br>
A property that must hold across operations.

![不变量 · Invariant](../06-编程与数据/17-报错排查/figures/17-20.png)

图例练习 · Illustration exercise<br>
计数器重复加一。本地练习页，首次点击加一，第二次打开面板后每点加二。 制定多次重开测试。连续重开三次后只点击一次，再检查关闭时行为。<br>
Double increment. Local demo. One click adds one until panel reopens, then adds two. Plan repeated reopening tests. Reopen three times, click once and test the closed state.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“失败与死局”这一步，用一个小例子说明不变量。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show invariant in a small example for failure states. Name a clue I can find in the result.

**中阶 · Intermediate**　把“操作前后必须始终成立的规则”用在[我的不可胜状态样例]里。给出运用不变量之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my unwinnable state] — A property that must hold across operations. Show before and after versions for invariant. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的不可胜状态样例]。按“操作前后必须始终成立的规则”判断不变量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my unwinnable state] for invariant. Apply this definition — A property that must hold across operations. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 修复一次不代表生命周期稳定。保留原行为便于对照。

In the illustrated case — One pass may miss accumulated state. Preserved behavior supports comparison.

[↑ 68.15](#68-15) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-31"></a>

### 断言 · Assertion

[68.15　失败与死局 · Failure states](project-68.md#s15)　·　`o17.31`

把预期条件写成可自动检查的表达式。<br>
An automatically checked expectation.

![断言 · Assertion](../06-编程与数据/17-报错排查/figures/17-31.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 验证读出的名单。在测试中比较两处启动的完整结果与预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Verify the loaded list. Assert both launches match the full expected output.

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“失败与死局”这一步，用一个小例子说明断言。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show assertion in a small example for failure states. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把预期条件写成可自动检查的表达式”用在[我的不可胜状态样例]里。给出运用断言之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my unwinnable state] — An automatically checked expectation. Show before and after versions for assertion. Mark one change and explain how to check it.

**高阶 · Advanced**　请以游戏策划的视角审查[我的不可胜状态样例]。按“把预期条件写成可自动检查的表达式”判断断言是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my unwinnable state] for assertion. Apply this definition — An automatically checked expectation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两次都读空也可能彼此相同。

In the illustrated case — Two empty outputs can match each other.

[↑ 68.15](#68-15) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-16"></a>

## 68.16　试玩记录 · Playtest log

**本节交付 · Deliverable**　首轮观察日志 · playtest notes

[可玩性测试 · Playtest](#17-03) · [任务完成率 · Task success rate](#37-13) · [失效归因 · Failure attribution](#08-11)

<a id="17-03"></a>

### 可玩性测试 · Playtest

[68.16　试玩记录 · Playtest log](project-68.md#s16)　·　`17.03`

让真实玩家操作原型并记录卡点。<br>
Have real players run the prototype and log where they stall.

![可玩性测试 · Playtest](figures/17-03.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“试玩记录”这一步，用一个小例子说明可玩性测试。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show playtest in a small example for playtest log. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首轮观察日志，标出可玩性测试的依据。原练习是“请三位新手各玩十分钟并记录每次停顿原因”。写出迁移到试玩记录时必须改动的一个假设。

Use [my inputs] to produce this evidence — playtest notes. Mark an example of playtest. Compare with the reference exercise “Ask three novices to play ten minutes and note every pause cause”. Which assumption changes for playtest log?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首轮观察日志]。按“让真实玩家操作原型并记录卡点”判断可玩性测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my playtest notes] for playtest. Apply this definition — Have real players run the prototype and log where they stall. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过试玩会把开发者习惯误当成通用理解。

Skipping playtests mistakes developer habits for universal understanding.

[↑ 68.16](#68-16) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-13"></a>

### 任务完成率 · Task success rate

[68.16　试玩记录 · Playtest log](project-68.md#s16)　·　`37.13`

受试者在规定时间内正确完成任务的比例。<br>
Share of participants who complete the task correctly within time.

![任务完成率 · Task success rate](figures/37-13.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“试玩记录”这一步，用一个小例子说明任务完成率。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show task success rate in a small example for playtest log. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首轮观察日志，标出任务完成率的依据。原练习是“让十位新用户独立完成预约并记录卡点”。写出迁移到试玩记录时必须改动的一个假设。

Use [my inputs] to produce this evidence — playtest notes. Mark an example of task success rate. Compare with the reference exercise “Have ten new users book independently and log where they stall”. Which assumption changes for playtest log?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首轮观察日志]。按“受试者在规定时间内正确完成任务的比例”判断任务完成率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my playtest notes] for task success rate. Apply this definition — Share of participants who complete the task correctly within time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看美观评分会忽略真正阻碍使用的步骤。

Judging aesthetics alone ignores steps that actually block use.

[↑ 68.16](#68-16) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-11"></a>

### 失效归因 · Failure attribution

[68.16　试玩记录 · Playtest log](project-68.md#s16)　·　`08.11`

定位提示词哪部分导致坏结果。<br>
Identifying which prompt part caused the bad result.

![失效归因 · Failure attribution](figures/08-11.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“试玩记录”这一步，用一个小例子说明失效归因。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show failure attribution in a small example for playtest log. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首轮观察日志，标出失效归因的依据。原练习是“每次只改一句要求，用同样的输入复测并记录差异”。写出迁移到试玩记录时必须改动的一个假设。

Use [my inputs] to produce this evidence — playtest notes. Mark an example of failure attribution. Compare with the reference exercise “Change one instruction at a time and repeat the test on the same input”. Which assumption changes for playtest log?

**高阶 · Advanced**　请以游戏策划的视角审查[我的首轮观察日志]。按“定位提示词哪部分导致坏结果”判断失效归因是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my playtest notes] for failure attribution. Apply this definition — Identifying which prompt part caused the bad result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　笼统重跑无法知道真正原因。

Vague reruns never reveal the real cause.

[↑ 68.16](#68-16) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-17"></a>

## 68.17　平衡与对照 · Balancing

**本节交付 · Deliverable**　两版通关步数 · win lengths

[平衡迭代 · Balance iteration](#17-16) · [随机种子 · Random seed](#28-04) · [参数滑块 · Parameter slider](#28-14) · [样本量 · Sample size](#38-09) · [混杂变量 · Confounding variable](#38-10)

<a id="17-16"></a>

### 平衡迭代 · Balance iteration

[68.17　平衡与对照 · Balancing](project-68.md#s17)　·　`17.16`

根据数据反复调整数值的过程。<br>
Repeatedly adjusting values based on data.

![平衡迭代 · Balance iteration](figures/17-16.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“平衡与对照”这一步，用一个小例子说明平衡迭代。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show balance iteration in a small example for balancing. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两版通关步数，标出平衡迭代的依据。原练习是“按玩家经验分层比较胜率，一次只修改一个参数再复测”。写出迁移到平衡与对照时必须改动的一个假设。

Use [my inputs] to produce this evidence — win lengths. Mark an example of balance iteration. Compare with the reference exercise “Compare win rates by experience, then change one value at a time and retest”. Which assumption changes for balancing?

**高阶 · Advanced**　请以游戏策划的视角审查[我的两版通关步数]。按“根据数据反复调整数值的过程”判断平衡迭代是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my win lengths] for balance iteration. Apply this definition — Repeatedly adjusting values based on data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　混合不同熟练度的结果可能掩盖新手遇到的问题。

Combining skill groups can conceal problems specific to beginners.

[↑ 68.17](#68-17) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-04"></a>

### 随机种子 · Random seed

[68.17　平衡与对照 · Balancing](project-68.md#s17)　·　`28.04`

控制伪随机序列起始值的整数。<br>
Integer that sets the pseudo-random sequence.

![随机种子 · Random seed](figures/28-04.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“平衡与对照”这一步，用一个小例子说明随机种子。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show random seed in a small example for balancing. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两版通关步数，标出随机种子的依据。原练习是“固定种子后重跑同一组抽样实验”。写出迁移到平衡与对照时必须改动的一个假设。

Use [my inputs] to produce this evidence — win lengths. Mark an example of random seed. Compare with the reference exercise “Rerun sampling with the same fixed seed”. Which assumption changes for balancing?

**高阶 · Advanced**　请以游戏策划的视角审查[我的两版通关步数]。按“控制伪随机序列起始值的整数”判断随机种子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my win lengths] for random seed. Apply this definition — Integer that sets the pseudo-random sequence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先固定算法、种子与调用顺序，才容易区分代码变化和抽样波动。

Holding the algorithm, seed and draw order fixed helps separate code changes from sampling noise.

[↑ 68.17](#68-17) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="28-14"></a>

### 参数滑块 · Parameter slider

[68.17　平衡与对照 · Balancing](project-68.md#s17)　·　`28.14`

交互模型中连续改变数值的控件。<br>
Control that continuously changes a model value.

![参数滑块 · Parameter slider](figures/28-14.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“平衡与对照”这一步，用一个小例子说明参数滑块。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show parameter slider in a small example for balancing. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两版通关步数，标出参数滑块的依据。原练习是“拖动滑块观察抛物线开口随a值变化”。写出迁移到平衡与对照时必须改动的一个假设。

Use [my inputs] to produce this evidence — win lengths. Mark an example of parameter slider. Compare with the reference exercise “Drag the slider to see parabola width change with a”. Which assumption changes for balancing?

**高阶 · Advanced**　请以游戏策划的视角审查[我的两版通关步数]。按“交互模型中连续改变数值的控件”判断参数滑块是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my win lengths] for parameter slider. Apply this definition — Control that continuously changes a model value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　固定数值无法展示变量间的动态关系。

Fixed values hide how variables interact dynamically.

[↑ 68.17](#68-17) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-09"></a>

### 样本量 · Sample size

[68.17　平衡与对照 · Balancing](project-68.md#s17)　·　`38.09`

检测特定效应所需的最小观测数。<br>
Minimum observations needed to detect a given effect.

![样本量 · Sample size](figures/38-09.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“平衡与对照”这一步，用一个小例子说明样本量。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show sample size in a small example for balancing. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两版通关步数，标出样本量的依据。原练习是“列出基线、最小可检测差异、显著性水平和功效，核对分组方式”。写出迁移到平衡与对照时必须改动的一个假设。

Use [my inputs] to produce this evidence — win lengths. Mark an example of sample size. Compare with the reference exercise “List baseline, minimum detectable effect, significance level and power, then check the allocation scheme”. Which assumption changes for balancing?

**高阶 · Advanced**　请以游戏策划的视角审查[我的两版通关步数]。按“检测特定效应所需的最小观测数”判断样本量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my win lengths] for sample size. Apply this definition — Minimum observations needed to detect a given effect. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略功效或相关的观测单位会低估所需数据量。

Ignoring power or correlated observations can understate sample needs.

[↑ 68.17](#68-17) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-10"></a>

### 混杂变量 · Confounding variable

[68.17　平衡与对照 · Balancing](project-68.md#s17)　·　`38.10`

同时影响处理组和结果的外部因素。<br>
An external factor affecting both treatment and outcome.

![混杂变量 · Confounding variable](figures/38-10.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“平衡与对照”这一步，用一个小例子说明混杂变量。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show confounding variable in a small example for balancing. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两版通关步数，标出混杂变量的依据。原练习是“在设计阶段识别并控制可能的混杂因素”。写出迁移到平衡与对照时必须改动的一个假设。

Use [my inputs] to produce this evidence — win lengths. Mark an example of confounding variable. Compare with the reference exercise “Identify and control potential confounders during design”. Which assumption changes for balancing?

**高阶 · Advanced**　请以游戏策划的视角审查[我的两版通关步数]。按“同时影响处理组和结果的外部因素”判断混杂变量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my win lengths] for confounding variable. Apply this definition — An external factor affecting both treatment and outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略混杂会把相关性错误当作因果。

Ignoring confounders mistakes correlation for causation.

[↑ 68.17](#68-17) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="68-18"></a>

## 68.18　发布与更新 · Distribution and updates

**本节交付 · Deliverable**　可交付游戏包 · release bundle

[语义化版本 · Semantic versioning](#06-13) · [GitHub 静态托管 · GitHub Pages](#t61-38) · [构建产物 · Build artifact](#t61-39) · [权利清单 · Rights register](#54-07) · [变更日志 · Changelog](#05-14)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[68.18　发布与更新 · Distribution and updates](project-68.md#s18)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“发布与更新”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show semantic versioning in a small example for distribution and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可交付游戏包，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到发布与更新时必须改动的一个假设。

Use [my inputs] to produce this evidence — release bundle. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for distribution and updates?

**高阶 · Advanced**　请以游戏策划的视角审查[我的可交付游戏包]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my release bundle] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 68.18](#68-18) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-38"></a>

### GitHub 静态托管 · GitHub Pages

[68.18　发布与更新 · Distribution and updates](project-68.md#s18)　·　`T61.38`

从仓库发布静态站点的一种托管服务。<br>
Host a static site from repository content.

![GitHub 静态托管 · GitHub Pages](figures/px-61-38.png)

仓库 → 发布来源 → 站点 · Repo → Source → Site

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“仓库 → 发布来源 → 站点”演示GitHub 静态托管，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show gitHub Pages with “Repo → Source → Site”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对发布与更新，把“仓库 → 发布来源 → 站点”换成[我的材料]里的例子。保留GitHub 静态托管的关键关系，做出可交付游戏包并标一处可能失败的地方。

For distribution and updates, adapt “Repo → Source → Site” to [my material]. Show how gitHub Pages works in the new case. Produce this evidence — release bundle. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的可交付游戏包]中的GitHub 静态托管。已知“依赖服务端写入的功能要另接服务”。把首页放进项目子路径，核对图片相对地址和发布来源。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review gitHub Pages in [my release bundle]. Use this criterion — Server-side writes require a separate service. Publish under a project subpath. Check relative media links and publishing source. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　依赖服务端写入的功能要另接服务。

Server-side writes require a separate service.

[↑ 68.18](#68-18) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-39"></a>

### 构建产物 · Build artifact

[68.18　发布与更新 · Distribution and updates](project-68.md#s18)　·　`T61.39`

构建后可交给部署环境的文件。<br>
Files produced for deployment.

![构建产物 · Build artifact](figures/px-61-39.png)

源码 → 构建 → 输出目录 · Source → Build → Output

**初阶 · Beginner**　制作原创桌游《灯塔补给》。用“源码 → 构建 → 输出目录”演示构建产物，让我指出在哪一步可以看出效果。

Make an original game called Lighthouse Supply. Show build artifact with “Source → Build → Output”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对发布与更新，把“源码 → 构建 → 输出目录”换成[我的材料]里的例子。保留构建产物的关键关系，做出可交付游戏包并标一处可能失败的地方。

For distribution and updates, adapt “Source → Build → Output” to [my material]. Show how build artifact works in the new case. Produce this evidence — release bundle. Mark one possible failure.

**高阶 · Advanced**　作为游戏策划，审查[我的可交付游戏包]中的构建产物。已知“避免错把开发目录当成发布目录”。在空目录仅用输出文件重现站点，列缺少的资源与多带的开发文件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a game designer, review build artifact in [my release bundle]. Use this criterion — Distinguish deployment files from development sources. Recreate the site using only the output. List missing resources and stray development files. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　避免错把开发目录当成发布目录。

Distinguish deployment files from development sources.

[↑ 68.18](#68-18) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="54-07"></a>

### 权利清单 · Rights register

[68.18　发布与更新 · Distribution and updates](project-68.md#s18)　·　`54.07`

记录权利归属和使用范围的台账。<br>
A ledger of ownership and permitted uses.

![权利清单 · Rights register](figures/54-07.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“发布与更新”这一步，用一个小例子说明权利清单。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show rights register in a small example for distribution and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可交付游戏包，标出权利清单的依据。原练习是“登记作品名称、权利人、期限和地域”。写出迁移到发布与更新时必须改动的一个假设。

Use [my inputs] to produce this evidence — release bundle. Mark an example of rights register. Compare with the reference exercise “Record work name, owner, term and territory”. Which assumption changes for distribution and updates?

**高阶 · Advanced**　请以游戏策划的视角审查[我的可交付游戏包]。按“记录权利归属和使用范围的台账”判断权利清单是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my release bundle] for rights register. Apply this definition — A ledger of ownership and permitted uses. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少许可范围记录会在维权时说不清授权边界。

Missing scope details blur authorization limits during enforcement.

[↑ 68.18](#68-18) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[68.18　发布与更新 · Distribution and updates](project-68.md#s18)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　制作原创桌游《灯塔补给》。在“发布与更新”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Make an original game called Lighthouse Supply. Show changelog in a small example for distribution and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可交付游戏包，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到发布与更新时必须改动的一个假设。

Use [my inputs] to produce this evidence — release bundle. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for distribution and updates?

**高阶 · Advanced**　请以游戏策划的视角审查[我的可交付游戏包]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a game designer, review [my release bundle] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 68.18](#68-18) · [项目 · Project](project-68.md) · [总目录 · All studios](PROJECTS.md)

[68　游戏完整项目开发 · Game production](project-68.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p68)

[68.01–68.18](cards-68-1.md)
