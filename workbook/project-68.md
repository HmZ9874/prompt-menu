<a id="start"></a>

# 68　游戏完整项目开发 · Game production

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C712　关卡编辑器与玩家创作 · Level editor and user content](prompts/cases-14.md#c712)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c712)

> 将[自制关卡规则]写成编辑器提示、非法摆放反馈与发布检查。
>
> Turn [level rules] into editor hints, invalid placement errors and release checks.

**[C713　游戏无障碍与替代输入 · Accessible game controls](prompts/cases-14.md#c713)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c713)

> 给[操作表]拟单键替代方案，保持挑战目标并测试能否通关。
>
> Adapt [controls] to one switch without removing the core challenge.

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**制作原创桌游《灯塔补给》 · Make an original game called Lighthouse Supply**

18 个小分区 · units　/　76 张图解卡 · illustrated cards　/　[68.01–68.18](cards-68-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　画五格海岸，用两枚纸片表示船与燃料。玩家每回合可移动或补给，六回合内到港。<br>
   Draw five coastal cells with a boat and fuel token. Move or refuel each turn and reach port in six turns.

2. **试作 · Prototype**　从第 1 格、2 点油出发，每步耗 1 点，补给加 2 点且上限 3。实现重来、胜负和回合提示。<br>
   Start on cell 1 with 2 fuel. Moving costs 1. Refuelling adds 2 up to 3. Show turns, outcome and restart.

3. **测试 · Test**　走两步、补给、再走两步应在第 5 回合到港。另测无油移动、最后一回合、重开清零。<br>
   Move twice, refuel and move twice to win on turn five. Test empty fuel, last turn and restart.

4. **交付 · Deliver**　可玩版本、规则卡、原创素材清单、试玩日志、调整前后对照<br>
   playable build, rules, original asset list, playtest log and tuning comparison

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想制作原创桌游《灯塔补给》。画五格海岸，用两枚纸片表示船与燃料。玩家每回合可移动或补给，六回合内到港。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Make an original game called Lighthouse Supply. Draw five coastal cells with a boat and fuel token. Move or refuel each turn and reach port in six turns. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，从第 1 格、2 点油出发，每步耗 1 点，补给加 2 点且上限 3。实现重来、胜负和回合提示。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Start on cell 1 with 2 fuel. Moving costs 1. Refuelling adds 2 up to 3. Show turns, outcome and restart. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是游戏策划，请复核[试作与原始记录]。走两步、补给、再走两步应在第 5 回合到港。另测无油移动、最后一回合、重开清零。再考虑一个变化——第 2 回合后燃料为零。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括可玩版本、规则卡、原创素材清单、试玩日志、调整前后对照。

Act as a game designer. Review [prototype and raw notes]. Move twice, refuel and move twice to win on turn five. Test empty fuel, last turn and restart. Add a stress case — Fuel runs out after turn two. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review playable build, rules, original asset list, playtest log and tuning comparison.

**专业判断 · Professional reasoning**　缺油时还有补给动作。若零油直接判负，设计好的路线会被错误切断。

Refuelling remains legal at zero. Declaring defeat there would break the intended route.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　第 2 回合后燃料为零 · Fuel runs out after turn two

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

逐回合位置和油量为 (2,1)、(3,0)、(3,2)、(4,1)、(5,0)。第 5 回合胜。

Position and fuel go (2,1), (3,0), (3,2), (4,1), (5,0). Win on turn five.

**为什么 · Why**　缺油时还有补给动作。若零油直接判负，设计好的路线会被错误切断。 · Refuelling remains legal at zero. Declaring defeat there would break the intended route.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)
- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

麻省理工的可玩原型与斯坦福的用户观察结合。先让新手只拿纸卡走完一轮，区分看不见操作、看不懂反馈和明显优势策略。

Combine MIT playable prototypes with Stanford observation. Run a paper round. Distinguish undiscovered actions, unclear feedback and dominant strategies.

**[P68](PROJECT-RESEARCH.md#p68)** · [3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.01413)

3AGameFactory-GameBench 分解白盒、素材和试玩修订。先固定规则再换表现层。阶段验收有助于定位问题，不能代替玩家对乐趣的评价。

3AGameFactory-GameBench separates blockout, assets and iteration. Freeze rules during art changes. Stage checks localise defects but cannot measure enjoyment alone.

**对读 · Compare**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[68.01 玩家与体验 · Player experience](#s01) · [68.02 规则与原型 · Paper rules](#s02) · [68.03 最小可玩片段 · Playable slice](#s03) · [68.04 关卡与路径 · Level design](#s04) · [68.05 输入和反馈 · Input and feedback](#s05) · [68.06 回合与状态 · Turn states](#s06) · [68.07 资源经济 · Resource economy](#s07) · [68.08 角色行为 · Actor behaviours](#s08) · [68.09 世界、任务和台词 · World and dialogue](#s09) · [68.10 美术与精灵 · Game art](#s10) · [68.11 场景和碰撞 · Scenes and collisions](#s11) · [68.12 界面与引导 · Interface and tutorial](#s12) · [68.13 声音与替代提示 · Audio alternatives](#s13) · [68.14 存档与重开 · Save and restart](#s14) · [68.15 失败与死局 · Failure states](#s15) · [68.16 试玩记录 · Playtest log](#s16) · [68.17 平衡与对照 · Balancing](#s17) · [68.18 发布与更新 · Distribution and updates](#s18)

<a id="s01"></a>

### 68.01　玩家与体验 · Player experience

**作业 · Evidence**　一句话玩法 · one-line pitch

用“核心循环”完成一句话玩法，再用“用户故事”指出一处需要复查的决定。

Use core loop to produce this evidence — one-line pitch. Use user story to flag one decision for review.

[核心循环 · Core loop](cards-68-1.md#17-01)　·　[设计意图 · Design intent](cards-68-1.md#17-02)　·　[用户故事 · User story](cards-68-1.md#05-10)

<a id="s02"></a>

### 68.02　规则与原型 · Paper rules

**作业 · Evidence**　五格纸板 · five-cell board

用“灰盒关卡”完成五格纸板，再用“步骤编号”指出一处需要复查的决定。

Use greybox to produce this evidence — five-cell board. Use step numbering to flag one decision for review.

[灰盒关卡 · Greybox](cards-68-1.md#t68-01)　·　[回合顺序 · Turn order](cards-68-1.md#17-12)　·　[任务目标 · Quest objective](cards-68-1.md#x17-4a)　·　[步骤编号 · Step numbering](cards-68-1.md#02-09)

<a id="s03"></a>

### 68.03　最小可玩片段 · Playable slice

**作业 · Evidence**　首个可玩回合 · playable turn

用“垂直切片”完成首个可玩回合，再用“最小可行产品”指出一处需要复查的决定。

Use vertical slice to produce this evidence — playable turn. Use minimum viable product · MVP to flag one decision for review.

[垂直切片 · Vertical slice](cards-68-1.md#t68-02)　·　[纵向切片 · Vertical slice](cards-68-1.md#o16-4)　·　[最小可行产品 · Minimum viable product · MVP](cards-68-1.md#o16-21)

<a id="s04"></a>

### 68.04　关卡与路径 · Level design

**作业 · Evidence**　起终点路线图 · route map

用“难度曲线”完成起终点路线图，再用“模块拼接”指出一处需要复查的决定。

Use difficulty curve to produce this evidence — route map. Use modular assembly to flag one decision for review.

[难度曲线 · Difficulty curve](cards-68-1.md#17-04)　·　[空间锚点 · Spatial anchor](cards-68-1.md#17-15)　·　[比例基准 · Scale reference](cards-68-1.md#16-01)　·　[模块拼接 · Modular assembly](cards-68-1.md#16-04)

<a id="s05"></a>

### 68.05　输入和反馈 · Input and feedback

**作业 · Evidence**　无油移动反馈 · empty-tank cue

用“命中反馈”完成无油移动反馈，再用“缓动曲线”指出一处需要复查的决定。

Use hit feedback to produce this evidence — empty-tank cue. Use easing curve to flag one decision for review.

[命中反馈 · Hit feedback](cards-68-1.md#t68-03)　·　[操作手感 · Game feel](cards-68-1.md#x17-1a)　·　[响应延迟 · Input latency](cards-68-1.md#x17-1b)　·　[交互热区 · Interaction hotspot](cards-68-1.md#x17-7b)　·　[缓动曲线 · Easing curve](cards-68-1.md#16-10)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 68.06　回合与状态 · Turn states

**作业 · Evidence**　回合状态表 · turn states

用“技能冷却”完成回合状态表，再用“状态机”指出一处需要复查的决定。

Use ability cooldown to produce this evidence — turn states. Use state machine to flag one decision for review.

[技能冷却 · Ability cooldown](cards-68-1.md#17-06)　·　[状态效果 · Status effect](cards-68-1.md#x17-3a)　·　[触发器 · Trigger](cards-68-1.md#x17-3b)　·　[状态机 · State machine](cards-68-1.md#o16-64)

<a id="s07"></a>

### 68.07　资源经济 · Resource economy

**作业 · Evidence**　燃料收支账 · fuel ledger

用“资源消耗口”完成燃料收支账，再用“任务奖励”指出一处需要复查的决定。

Use resource sink to produce this evidence — fuel ledger. Use quest reward to flag one decision for review.

[资源消耗口 · Resource sink](cards-68-1.md#t68-04)　·　[经济通胀 · Economy inflation](cards-68-1.md#17-05)　·　[成长曲线 · Progression curve](cards-68-1.md#x17-2a)　·　[资源产出率 · Resource yield rate](cards-68-1.md#x17-2b)　·　[任务奖励 · Quest reward](cards-68-1.md#x17-4b)

<a id="s08"></a>

### 68.08　角色行为 · Actor behaviours

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C715　游戏角色行为与寻路 · Game character AI](prompts/cases-14.md#c715)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c715)

> 根据[地图]写角色状态转换、避障优先级与卡住后的退出规则。
>
> Define states, avoidance priorities and stuck exits on [map].

**作业 · Evidence**　可选巡逻规则 · optional patrol rule

用“行为树”完成可选巡逻规则，再用“感知范围”指出一处需要复查的决定。

Use behavior tree to produce this evidence — optional patrol rule. Use detection range to flag one decision for review.

[行为树 · Behavior tree](cards-68-1.md#17-08)　·　[AI巡逻路径 · Patrol path](cards-68-1.md#x17-6a)　·　[感知范围 · Detection range](cards-68-1.md#x17-6b)

<a id="s09"></a>

### 68.09　世界、任务和台词 · World and dialogue

**作业 · Evidence**　支线取舍卡 · optional quest

用“分支后果”完成支线取舍卡，再用“潜台词”指出一处需要复查的决定。

Use branch consequence to produce this evidence — optional quest. Use subtext to flag one decision for review.

[分支后果 · Branch consequence](cards-68-1.md#17-07)　·　[叙事钩子 · Narrative hook](cards-68-1.md#17-13)　·　[线索链 · Clue chain](cards-68-1.md#17-14)　·　[对话选项 · Dialogue choice](cards-68-1.md#x17-5a)　·　[好感度阈值 · Affinity threshold](cards-68-1.md#x17-5b)　·　[硬设定 · Hard rule](cards-68-1.md#15-03)　·　[潜台词 · Subtext](cards-68-1.md#15-06)

<a id="s10"></a>

### 68.10　美术与精灵 · Game art

**作业 · Evidence**　船只精灵表 · boat sprites

用“精灵帧”完成船只精灵表，再用“洋葱皮”指出一处需要复查的决定。

Use sprite frame to produce this evidence — boat sprites. Use onion skinning to flag one decision for review.

[精灵帧 · Sprite frame](cards-68-1.md#17-10)　·　[调色板 · Palette](cards-68-1.md#x17-8a)　·　[色深 · Color depth](cards-68-1.md#x17-8b)　·　[游戏概念设计 · Game concept art](cards-68-1.md#o39-4)　·　[洋葱皮 · Onion skinning](cards-68-1.md#16-11)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 68.11　场景和碰撞 · Scenes and collisions

**作业 · Evidence**　岸线碰撞图 · coast bounds

用“碰撞体”完成岸线碰撞图，再用“动作间距”指出一处需要复查的决定。

Use collider to produce this evidence — coast bounds. Use spacing to flag one decision for review.

[碰撞体 · Collider](cards-68-1.md#17-11)　·　[碰撞体积 · Collision volume](cards-68-1.md#16-13)　·　[动作间距 · Spacing](cards-68-1.md#t77-04)

<a id="s12"></a>

### 68.12　界面与引导 · Interface and tutorial

**作业 · Evidence**　首回合教程 · tutorial turn

用“新手引导”完成首回合教程，再用“触控目标”指出一处需要复查的决定。

Use onboarding tutorial to produce this evidence — tutorial turn. Use touch target to flag one decision for review.

[新手引导 · Onboarding tutorial](cards-68-1.md#17-09)　·　[UI层级 · UI layer](cards-68-1.md#x17-7a)　·　[操作优先级 · Action priority](cards-68-1.md#37-07)　·　[对比度阈值 · Contrast threshold](cards-68-1.md#37-11)　·　[触控目标 · Touch target](cards-68-1.md#56-10)

<a id="s13"></a>

### 68.13　声音与替代提示 · Audio alternatives

**作业 · Evidence**　声音对应的视觉提示 · visual sound cues

用“拟音点”完成声音对应的视觉提示，再用“声响标注”指出一处需要复查的决定。

Use foley cue to produce this evidence — visual sound cues. Use sound cue labeling to flag one decision for review.

[拟音点 · Foley cue](cards-68-1.md#14-08)　·　[声景 · Soundscape](cards-68-1.md#14-09)　·　[声响标注 · Sound cue labeling](cards-68-1.md#56-03)

<a id="s14"></a>

### 68.14　存档与重开 · Save and restart

**作业 · Evidence**　重开前后状态 · reset trace

用“存档点”完成重开前后状态，再用“原子写入”指出一处需要复查的决定。

Use save point to produce this evidence — reset trace. Use atomic write to flag one decision for review.

[存档点 · Save point](cards-68-1.md#t68-06)　·　[本地持久化 · Local persistence](cards-68-1.md#o16-15)　·　[序列化 · Serialization](cards-68-1.md#o16-53)　·　[反序列化 · Deserialization](cards-68-1.md#o16-54)　·　[原子写入 · Atomic write](cards-68-1.md#06-10)

<a id="s15"></a>

### 68.15　失败与死局 · Failure states

**作业 · Evidence**　不可胜状态样例 · unwinnable state

用“软锁”完成不可胜状态样例，再用“断言”指出一处需要复查的决定。

Use soft lock to produce this evidence — unwinnable state. Use assertion to flag one decision for review.

[软锁 · Soft lock](cards-68-1.md#t68-05)　·　[边界条件 · Edge case](cards-68-1.md#06-12)　·　[不变量 · Invariant](cards-68-1.md#o17-20)　·　[断言 · Assertion](cards-68-1.md#o17-31)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 68.16　试玩记录 · Playtest log

**作业 · Evidence**　首轮观察日志 · playtest notes

用“可玩性测试”完成首轮观察日志，再用“失效归因”指出一处需要复查的决定。

Use playtest to produce this evidence — playtest notes. Use failure attribution to flag one decision for review.

[可玩性测试 · Playtest](cards-68-1.md#17-03)　·　[任务完成率 · Task success rate](cards-68-1.md#37-13)　·　[失效归因 · Failure attribution](cards-68-1.md#08-11)

<a id="s17"></a>

### 68.17　平衡与对照 · Balancing

**作业 · Evidence**　两版通关步数 · win lengths

用“平衡迭代”完成两版通关步数，再用“混杂变量”指出一处需要复查的决定。

Use balance iteration to produce this evidence — win lengths. Use confounding variable to flag one decision for review.

[平衡迭代 · Balance iteration](cards-68-1.md#17-16)　·　[随机种子 · Random seed](cards-68-1.md#28-04)　·　[参数滑块 · Parameter slider](cards-68-1.md#28-14)　·　[样本量 · Sample size](cards-68-1.md#38-09)　·　[混杂变量 · Confounding variable](cards-68-1.md#38-10)

<a id="s18"></a>

### 68.18　发布与更新 · Distribution and updates

**作业 · Evidence**　可交付游戏包 · release bundle

用“语义化版本”完成可交付游戏包，再用“变更日志”指出一处需要复查的决定。

Use semantic versioning to produce this evidence — release bundle. Use changelog to flag one decision for review.

[语义化版本 · Semantic versioning](cards-68-1.md#06-13)　·　[GitHub 静态托管 · GitHub Pages](cards-68-1.md#t61-38)　·　[构建产物 · Build artifact](cards-68-1.md#t61-39)　·　[权利清单 · Rights register](cards-68-1.md#54-07)　·　[变更日志 · Changelog](cards-68-1.md#05-14)

## 交付前 · Before handover

请另一人只看交付包，重做“第 2 回合后燃料为零”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Fuel runs out after turn two”. Record observations, unresolved risks, owners and next review date.

[67　浏览器扩展与插件 · Browser extensions](project-67.md) · [69　个人知识库搭建 · Personal knowledge base](project-69.md)　·　[总目录 · Projects](PROJECTS.md)
