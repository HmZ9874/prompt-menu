<a id="top"></a>

# 209–218　游戏专项与互动叙事 · Game specialisms and interactive stories

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [209　二维独立电子游戏 · 2D indie video game](labs-10.md#l209)
- [210　三维探索游戏 · 3D exploration game](labs-10.md#l210)
- [211　多人联机游戏原型 · Multiplayer game prototype](labs-10.md#l211)
- [212　分支叙事与视觉小说 · Interactive fiction and visual novels](labs-10.md#l212)
- [213　实景解谜与密室策划 · Live puzzle rooms](labs-10.md#l213)
- [214　桌面角色扮演模组 · Tabletop role-playing module](labs-10.md#l214)
- [215　集换式卡牌设计 · Collectible card design](labs-10.md#l215)
- [216　教学模拟与严肃游戏 · Educational simulations](labs-10.md#l216)
- [217　游戏上线与版本运营 · Game live operations](labs-10.md#l217)
- [218　游戏本地化与测试 · Game localisation](labs-10.md#l218)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

用原创纸牌做一次三回合测试，写出合法动作、下一状态和终局，再逐条复盘。

Play three rounds with original cards. Record valid actions, next states and ending conditions, then replay the trace.

**论文与适用范围 · Research and limits**　[GameASG-Bench: Benchmarking Autonomous Software Generation for Game Development](https://arxiv.org/abs/2609.21293)

GameASG-Bench 检查游戏生成后的行为要求。只有启动证据时，碰撞、得分和结束逻辑都仍待验证。

GameASG-Bench examines behavioural requirements in generated games. Launch evidence leaves collisions, scoring and end states untested.

<a id="l209"></a>

## 209　二维独立电子游戏 · 2D indie video game

**交付 · Deliverable**　可安装试玩版、关卡和发布页 · Playable build, levels and store page

25 个技能分区 · units　/　54 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“可安装试玩版、关卡和发布页”缩成能单独检查的一个样本，用“精灵图集”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Playable build, levels and store page). Annotate the first decision involving Sprite atlas. Save the original.

3. **变式 · Stress test**　加入“角色边缘闪出邻帧”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Neighbour frame bleeds at edges. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　检查边距与采样，避免缩放串色。按同一方法完成其余部分，交付“可安装试玩版、关卡和发布页”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Inspect padding and sampling to prevent bleed. Apply the check across the full deliverable (Playable build, levels and store page). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 精灵图集 · Sprite atlas

把多帧图像排进一张纹理

Pack frames into one texture

![精灵图集 · Sprite atlas · 角色边缘闪出邻帧 · Neighbour frame bleeds at edges → 检查边距与采样，避免缩放串色 · Inspect padding and sampling to prevent bleed](figures/lab-209.png)

**初阶 · Start**

我是第一次做「二维独立电子游戏」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“精灵图集”（把多帧图像排进一张纹理），让我指出它在哪里起作用。说明离完成“可安装试玩版、关卡和发布页”还差哪一步。

I am new to 2D indie video game. Ask who will use the result and what materials I have. Demonstrate Sprite atlas (Pack frames into one texture) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Playable build, levels and store page.

**中阶 · Compare**

为「二维独立电子游戏」准备两版“可安装试玩版、关卡和发布页”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“角色边缘闪出邻帧”。对照“精灵图集”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for 2D indie video game. Target — Playable build, levels and store page. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Neighbour frame bleeds at edges. Use Sprite atlas to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「二维独立电子游戏」的交付评审，审查[我的样稿与原始记录]。验收对象为“可安装试玩版、关卡和发布页”。先独立判断，再处理“角色边缘闪出邻帧”。用“精灵图集”复核这一方案——检查边距与采样，避免缩放串色。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for 2D indie video game. Deliverable — Playable build, levels and store page. Record your judgment before testing this change — Neighbour frame bleeds at edges. Evaluate the following proposal using Sprite atlas — Inspect padding and sampling to prevent bleed. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

角色边缘闪出邻帧。检查边距与采样，避免缩放串色。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Neighbour frame bleeds at edges. Inspect padding and sampling to prevent bleed. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 209　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 06　[战斗与技能系统 · Combat and abilities](unit-06.md#k17-06) | [技能冷却 · Ability cooldown](atlas-15.md#k17-06) | [同一时间窗内可用次数<br>uses within a fixed window](studio-17.md#t17-06) |
| 07　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 08　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 09　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 10　[像素画与精灵图集 · Pixel art and sprite sheets](unit-06.md#k17-10) | [精灵帧 · Sprite frame](atlas-15.md#k17-10) | [循环接缝重复帧数<br>duplicate frames at loop boundary](studio-17.md#t17-10) |
| 11　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 12　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 13　[最小可玩片段 · Playable slice](unit-19.md#k68-03) | [垂直切片 · Vertical slice](atlas-26.md#kt68-02) <br>[纵向切片 · Vertical slice](atlas-07.md#ko16-4) <br>[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21) | [首个可玩回合<br>playable turn](project-68.md#s03) |
| 14　[输入和反馈 · Input and feedback](unit-19.md#k68-05) | [命中反馈 · Hit feedback](atlas-26.md#kt68-03) <br>[操作手感 · Game feel](atlas-22.md#kx17-1a) <br>[响应延迟 · Input latency](atlas-22.md#kx17-1b) <br>[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) | [无油移动反馈<br>empty-tank cue](project-68.md#s05) |
| 15　[美术与精灵 · Game art](unit-19.md#k68-10) | [精灵帧 · Sprite frame](atlas-15.md#k17-10) <br>[调色板 · Palette](atlas-22.md#kx17-8a) <br>[色深 · Color depth](atlas-22.md#kx17-8b) <br>[游戏概念设计 · Game concept art](atlas-12.md#ko39-4) <br>[洋葱皮 · Onion skinning](atlas-15.md#k16-11) | [船只精灵表<br>boat sprites](project-68.md#s10) |
| 16　[场景和碰撞 · Scenes and collisions](unit-19.md#k68-11) | [碰撞体 · Collider](atlas-15.md#k17-11) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作间距 · Spacing](atlas-26.md#kt77-04) | [岸线碰撞图<br>coast bounds](project-68.md#s11) |
| 17　[界面与引导 · Interface and tutorial](unit-19.md#k68-12) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) <br>[UI层级 · UI layer](atlas-22.md#kx17-7a) <br>[操作优先级 · Action priority](atlas-17.md#k37-07) <br>[对比度阈值 · Contrast threshold](atlas-17.md#k37-11) <br>[触控目标 · Touch target](atlas-20.md#k56-10) | [首回合教程<br>tutorial turn](project-68.md#s12) |
| 18　[声音与替代提示 · Audio alternatives](unit-19.md#k68-13) | [拟音点 · Foley cue](atlas-14.md#k14-08) <br>[声景 · Soundscape](atlas-14.md#k14-09) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) | [声音对应的视觉提示<br>visual sound cues](project-68.md#s13) |
| 19　[存档与重开 · Save and restart](unit-19.md#k68-14) | [存档点 · Save point](atlas-26.md#kt68-06) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) | [重开前后状态<br>reset trace](project-68.md#s14) |
| 20　[失败与死局 · Failure states](unit-19.md#k68-15) | [软锁 · Soft lock](atlas-26.md#kt68-05) <br>[边界条件 · Edge case](atlas-13.md#k06-12) <br>[不变量 · Invariant](atlas-07.md#ko17-20) <br>[断言 · Assertion](atlas-07.md#ko17-31) | [不可胜状态样例<br>unwinnable state](project-68.md#s15) |
| 21　[试玩记录 · Playtest log](unit-19.md#k68-16) | [可玩性测试 · Playtest](atlas-15.md#k17-03) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) | [首轮观察日志<br>playtest notes](project-68.md#s16) |
| 22　[平衡与对照 · Balancing](unit-19.md#k68-17) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) <br>[随机种子 · Random seed](atlas-16.md#k28-04) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [两版通关步数<br>win lengths](project-68.md#s17) |
| 23　[发布与更新 · Distribution and updates](unit-19.md#k68-18) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[权利清单 · Rights register](atlas-19.md#k54-07) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [可交付游戏包<br>release bundle](project-68.md#s18) |
| 24　[测试设计与回归用例 · Test planning and regression suites](unit-03.md#k06-12) | [边界条件 · Edge case](atlas-13.md#k06-12) | [空输入的预期返回值<br>expected empty result](studio-06.md#t06-12) |
| 25　[Git 协作与版本发布 · Git workflows and releases](unit-03.md#k06-13) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) | [受影响的调用方字段<br>affected client field](studio-06.md#t06-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

**延伸阅读 · Companion studies**　[P68 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](PROJECT-RESEARCH.md#p68)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l208)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l210)

---

<a id="l210"></a>

## 210　三维探索游戏 · 3D exploration game

**交付 · Deliverable**　可行走场景、任务和存档样机 · Walkable world, quest and save system

22 个技能分区 · units　/　43 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“可行走场景、任务和存档样机”缩成能单独检查的一个样本，用“导航网格”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Walkable world, quest and save system). Annotate the first decision involving Navigation mesh. Save the original.

3. **变式 · Stress test**　加入“玩家可穿门而同伴卡住”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Companion stuck at doorway. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按角色半径核通路，视觉宽度不代表可达。按同一方法完成其余部分，交付“可行走场景、任务和存档样机”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check agent radius against navigable clearance. Apply the check across the full deliverable (Walkable world, quest and save system). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 导航网格 · Navigation mesh

标出角色可行走表面

Map traversable surfaces

![导航网格 · Navigation mesh · 玩家可穿门而同伴卡住 · Companion stuck at doorway → 按角色半径核通路，视觉宽度不代表可达 · Check agent radius against navigable clearance](figures/lab-210.png)

**初阶 · Start**

我是第一次做「三维探索游戏」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“导航网格”（标出角色可行走表面），让我指出它在哪里起作用。说明离完成“可行走场景、任务和存档样机”还差哪一步。

I am new to 3D exploration game. Ask who will use the result and what materials I have. Demonstrate Navigation mesh (Map traversable surfaces) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Walkable world, quest and save system.

**中阶 · Compare**

为「三维探索游戏」准备两版“可行走场景、任务和存档样机”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“玩家可穿门而同伴卡住”。对照“导航网格”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for 3D exploration game. Target — Walkable world, quest and save system. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Companion stuck at doorway. Use Navigation mesh to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「三维探索游戏」的交付评审，审查[我的样稿与原始记录]。验收对象为“可行走场景、任务和存档样机”。先独立判断，再处理“玩家可穿门而同伴卡住”。用“导航网格”复核这一方案——按角色半径核通路，视觉宽度不代表可达。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for 3D exploration game. Deliverable — Walkable world, quest and save system. Record your judgment before testing this change — Companion stuck at doorway. Evaluate the following proposal using Navigation mesh — Check agent radius against navigable clearance. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

玩家可穿门而同伴卡住。按角色半径核通路，视觉宽度不代表可达。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Companion stuck at doorway. Check agent radius against navigable clearance. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 210　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 06　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 07　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 08　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 09　[解谜与密室体验 · Puzzles and escape rooms](unit-06.md#k17-14) | [线索链 · Clue chain](atlas-15.md#k17-14) | [漏线索后仍可到达的路径<br>remaining solvable path](studio-17.md#t17-14) |
| 10　[增强现实与虚拟现实体验 · AR and VR experiences](unit-06.md#k17-15) | [空间锚点 · Spatial anchor](atlas-15.md#k17-15) | [视点移动后的锚点偏移<br>anchor drift across viewpoints](studio-17.md#t17-15) |
| 11　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 12　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 13　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 14　[布料、粒子与物理模拟 · Cloth, particles and simulation](unit-06.md#k16-13) | [碰撞体积 · Collision volume](atlas-15.md#k16-13) | [碰撞边界与外形的偏差<br>collider-to-mesh gap](studio-16.md#t16-13) |
| 15　[场景和碰撞 · Scenes and collisions](unit-19.md#k68-11) | [碰撞体 · Collider](atlas-15.md#k17-11) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作间距 · Spacing](atlas-26.md#kt77-04) | [岸线碰撞图<br>coast bounds](project-68.md#s11) |
| 16　[界面与引导 · Interface and tutorial](unit-19.md#k68-12) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) <br>[UI层级 · UI layer](atlas-22.md#kx17-7a) <br>[操作优先级 · Action priority](atlas-17.md#k37-07) <br>[对比度阈值 · Contrast threshold](atlas-17.md#k37-11) <br>[触控目标 · Touch target](atlas-20.md#k56-10) | [首回合教程<br>tutorial turn](project-68.md#s12) |
| 17　[声音与替代提示 · Audio alternatives](unit-19.md#k68-13) | [拟音点 · Foley cue](atlas-14.md#k14-08) <br>[声景 · Soundscape](atlas-14.md#k14-09) <br>[声响标注 · Sound cue labeling](atlas-20.md#k56-03) | [声音对应的视觉提示<br>visual sound cues](project-68.md#s13) |
| 18　[存档与重开 · Save and restart](unit-19.md#k68-14) | [存档点 · Save point](atlas-26.md#kt68-06) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) | [重开前后状态<br>reset trace](project-68.md#s14) |
| 19　[失败与死局 · Failure states](unit-19.md#k68-15) | [软锁 · Soft lock](atlas-26.md#kt68-05) <br>[边界条件 · Edge case](atlas-13.md#k06-12) <br>[不变量 · Invariant](atlas-07.md#ko17-20) <br>[断言 · Assertion](atlas-07.md#ko17-31) | [不可胜状态样例<br>unwinnable state](project-68.md#s15) |
| 20　[试玩记录 · Playtest log](unit-19.md#k68-16) | [可玩性测试 · Playtest](atlas-15.md#k17-03) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) | [首轮观察日志<br>playtest notes](project-68.md#s16) |
| 21　[平衡与对照 · Balancing](unit-19.md#k68-17) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) <br>[随机种子 · Random seed](atlas-16.md#k28-04) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [两版通关步数<br>win lengths](project-68.md#s17) |
| 22　[发布与更新 · Distribution and updates](unit-19.md#k68-18) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[权利清单 · Rights register](atlas-19.md#k54-07) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [可交付游戏包<br>release bundle](project-68.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

**延伸阅读 · Companion studies**　[P68 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](PROJECT-RESEARCH.md#p68)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l209)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l211)

---

<a id="l211"></a>

## 211　多人联机游戏原型 · Multiplayer game prototype

**交付 · Deliverable**　双端同步、重连与回合测试 · Two-client sync, reconnection and turn tests

20 个技能分区 · units　/　52 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“双端同步、重连与回合测试”缩成能单独检查的一个样本，用“权威状态”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Two-client sync, reconnection and turn tests). Annotate the first decision involving Authoritative state. Save the original.

3. **变式 · Stress test**　加入“双方都拾取同一物品”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Both claim the same item. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　重连对照唯一归属，避免本地重复发放。按同一方法完成其余部分，交付“双端同步、重连与回合测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Confirm one owner after reconnection. Apply the check across the full deliverable (Two-client sync, reconnection and turn tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 权威状态 · Authoritative state

决定最终结果的统一状态

Canonical state settling conflicting updates

![权威状态 · Authoritative state · 双方都拾取同一物品 · Both claim the same item → 重连对照唯一归属，避免本地重复发放 · Confirm one owner after reconnection](figures/lab-211.png)

**初阶 · Start**

我是第一次做「多人联机游戏原型」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“权威状态”（决定最终结果的统一状态），让我指出它在哪里起作用。说明离完成“双端同步、重连与回合测试”还差哪一步。

I am new to Multiplayer game prototype. Ask who will use the result and what materials I have. Demonstrate Authoritative state (Canonical state settling conflicting updates) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Two-client sync, reconnection and turn tests.

**中阶 · Compare**

为「多人联机游戏原型」准备两版“双端同步、重连与回合测试”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“双方都拾取同一物品”。对照“权威状态”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Multiplayer game prototype. Target — Two-client sync, reconnection and turn tests. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Both claim the same item. Use Authoritative state to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「多人联机游戏原型」的交付评审，审查[我的样稿与原始记录]。验收对象为“双端同步、重连与回合测试”。先独立判断，再处理“双方都拾取同一物品”。用“权威状态”复核这一方案——重连对照唯一归属，避免本地重复发放。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Multiplayer game prototype. Deliverable — Two-client sync, reconnection and turn tests. Record your judgment before testing this change — Both claim the same item. Evaluate the following proposal using Authoritative state — Confirm one owner after reconnection. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

双方都拾取同一物品。重连对照唯一归属，避免本地重复发放。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Both claim the same item. Confirm one owner after reconnection. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 211　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 06　[战斗与技能系统 · Combat and abilities](unit-06.md#k17-06) | [技能冷却 · Ability cooldown](atlas-15.md#k17-06) | [同一时间窗内可用次数<br>uses within a fixed window](studio-17.md#t17-06) |
| 07　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 08　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 09　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 10　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 11　[输入和反馈 · Input and feedback](unit-19.md#k68-05) | [命中反馈 · Hit feedback](atlas-26.md#kt68-03) <br>[操作手感 · Game feel](atlas-22.md#kx17-1a) <br>[响应延迟 · Input latency](atlas-22.md#kx17-1b) <br>[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) | [无油移动反馈<br>empty-tank cue](project-68.md#s05) |
| 12　[回合与状态 · Turn states](unit-19.md#k68-06) | [技能冷却 · Ability cooldown](atlas-15.md#k17-06) <br>[状态效果 · Status effect](atlas-22.md#kx17-3a) <br>[触发器 · Trigger](atlas-22.md#kx17-3b) <br>[状态机 · State machine](atlas-07.md#ko16-64) | [回合状态表<br>turn states](project-68.md#s06) |
| 13　[存档与重开 · Save and restart](unit-19.md#k68-14) | [存档点 · Save point](atlas-26.md#kt68-06) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) | [重开前后状态<br>reset trace](project-68.md#s14) |
| 14　[失败与死局 · Failure states](unit-19.md#k68-15) | [软锁 · Soft lock](atlas-26.md#kt68-05) <br>[边界条件 · Edge case](atlas-13.md#k06-12) <br>[不变量 · Invariant](atlas-07.md#ko17-20) <br>[断言 · Assertion](atlas-07.md#ko17-31) | [不可胜状态样例<br>unwinnable state](project-68.md#s15) |
| 15　[试玩记录 · Playtest log](unit-19.md#k68-16) | [可玩性测试 · Playtest](atlas-15.md#k17-03) <br>[任务完成率 · Task success rate](atlas-17.md#k37-13) <br>[失效归因 · Failure attribution](atlas-13.md#k08-11) | [首轮观察日志<br>playtest notes](project-68.md#s16) |
| 16　[平衡与对照 · Balancing](unit-19.md#k68-17) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) <br>[随机种子 · Random seed](atlas-16.md#k28-04) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [两版通关步数<br>win lengths](project-68.md#s17) |
| 17　[发布与更新 · Distribution and updates](unit-19.md#k68-18) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[权利清单 · Rights register](atlas-19.md#k54-07) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [可交付游戏包<br>release bundle](project-68.md#s18) |
| 18　[字段约束与冲突 · Constraints and conflicts](unit-19.md#k66-06) | [乐观锁 · Optimistic locking](atlas-21.md#kx06-4a) <br>[悲观锁 · Pessimistic locking](atlas-21.md#kx06-4b) <br>[外键约束 · Foreign key constraint](atlas-13.md#k06-08) <br>[关联基数 · Join cardinality](atlas-13.md#k06-09) <br>[冲突解决 · Conflict resolution](atlas-25.md#kt62-06) | [两人同改时序图<br>concurrent edit trace](project-66.md#s06) |
| 19　[协作与通知 · Collaboration and alerts](unit-19.md#k66-07) | [定时触发 · Scheduled trigger](atlas-21.md#kx11-2a) <br>[事件触发 · Event trigger](atlas-21.md#kx11-2b) <br>[队列 · Queue](atlas-14.md#k11-03) <br>[推送通知 · Push notification](atlas-25.md#kt62-07) | [重复提醒去重表<br>reminder deduplication](project-66.md#s07) |
| 20　[可用性与响应 · Availability and response](unit-19.md#k66-14) | [服务等级目标 · SLO](atlas-26.md#kt66-07) <br>[告警阈值 · Alert threshold](atlas-17.md#k40-05) <br>[日志 · Log](atlas-24.md#kx40-3a) <br>[指标 · Metric](atlas-24.md#kx40-3b) | [服务目标与告警表<br>service targets](project-66.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 / MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[哈佛大学 CS50 · Python 单元测试讲义 · Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

**延伸阅读 · Companion studies**　[P68 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](PROJECT-RESEARCH.md#p68)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l210)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l212)

---

<a id="l212"></a>

## 212　分支叙事与视觉小说 · Interactive fiction and visual novels

**[加练 M064　多条阅读路线都能独立成篇 · Make nonlinear reading paths coherent · Practice](fieldbook/practice-11.md#m064)**

> 把[可跳读章节]画成入口与依赖图。沿三条路线检查陌生指代、提前剧透和重复说明，把必要背景移到各自首次需要的位置。

> Map entry points and dependencies in [nonlinear chapters]. Test three paths for unexplained references, spoilers and repeated setup. Place context where first needed.

**交付 · Deliverable**　多结局脚本和可玩路径图 · Branching script and playable paths

20 个技能分区 · units　/　31 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“多结局脚本和可玩路径图”缩成能单独检查的一个样本，用“剧情标记”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Branching script and playable paths). Annotate the first decision involving Story flag. Save the original.

3. **变式 · Stress test**　加入“没拿钥匙却进密室”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Locked room opens without key. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按分支枚举进入条件找漏判。按同一方法完成其余部分，交付“多结局脚本和可玩路径图”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Enumerate entry conditions across branches. Apply the check across the full deliverable (Branching script and playable paths). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 剧情标记 · Story flag

记录影响后续剧情的选择

Stored choice affecting later scenes

![剧情标记 · Story flag · 没拿钥匙却进密室 · Locked room opens without key → 按分支枚举进入条件找漏判 · Enumerate entry conditions across branches](figures/lab-212.png)

**初阶 · Start**

我是第一次做「分支叙事与视觉小说」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“剧情标记”（记录影响后续剧情的选择），让我指出它在哪里起作用。说明离完成“多结局脚本和可玩路径图”还差哪一步。

I am new to Interactive fiction and visual novels. Ask who will use the result and what materials I have. Demonstrate Story flag (Stored choice affecting later scenes) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Branching script and playable paths.

**中阶 · Compare**

为「分支叙事与视觉小说」准备两版“多结局脚本和可玩路径图”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“没拿钥匙却进密室”。对照“剧情标记”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Interactive fiction and visual novels. Target — Branching script and playable paths. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Locked room opens without key. Use Story flag to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「分支叙事与视觉小说」的交付评审，审查[我的样稿与原始记录]。验收对象为“多结局脚本和可玩路径图”。先独立判断，再处理“没拿钥匙却进密室”。用“剧情标记”复核这一方案——按分支枚举进入条件找漏判。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Interactive fiction and visual novels. Deliverable — Branching script and playable paths. Record your judgment before testing this change — Locked room opens without key. Evaluate the following proposal using Story flag — Enumerate entry conditions across branches. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

没拿钥匙却进密室。按分支枚举进入条件找漏判。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Locked room opens without key. Enumerate entry conditions across branches. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 212　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[短篇小说构思 · Short story development](unit-05.md#k15-01) | [核心冲突 · Central conflict](atlas-14.md#k15-01) | [仍阻碍目标的具体事件<br>remaining obstacle](studio-15.md#t15-01) |
| 02　[长篇小说大纲与分卷 · Novel and volume outlines](unit-05.md#k15-02) | [分卷节点 · Volume break](atlas-14.md#k15-02) | [提前高潮后的未解问题<br>open question after the climax](studio-15.md#t15-02) |
| 03　[世界观与设定规则 · Worldbuilding and rules](unit-05.md#k15-03) | [硬设定 · Hard rule](atlas-14.md#k15-03) | [规则例外的触发条件<br>exception trigger](studio-15.md#t15-03) |
| 04　[人物小传与成长弧线 · Character biographies and arcs](unit-05.md#k15-04) | [人物弧光 · Character arc](atlas-14.md#k15-04) | [角色选择缺掉的因果环节<br>missing motivation link](studio-15.md#t15-04) |
| 05　[情节因果与伏笔回收 · Plot logic and payoffs](unit-05.md#k15-05) | [伏笔回收 · Foreshadow payoff](atlas-14.md#k15-05) | [埋设到回收的章节间距<br>chapters from clue to payoff](studio-15.md#t15-05) |
| 06　[场景对白与潜台词 · Dialogue and subtext](unit-05.md#k15-06) | [潜台词 · Subtext](atlas-14.md#k15-06) | [删词后动作暗示的意图<br>intent implied by action](studio-15.md#t15-06) |
| 07　[悬疑线索与时间线检查 · Mystery clues and timelines](unit-05.md#k15-07) | [时间线矛盾 · Timeline inconsistency](atlas-14.md#k15-07) | [冲突的地点和时刻<br>conflicting times and places](studio-15.md#t15-07) |
| 08　[电影剧本与场次 · Screenplays and scenes](unit-05.md#k15-08) | [动作提示 · Action line](atlas-14.md#k15-08) | [可替代转身的可见动作<br>visible substitute for turning](studio-15.md#t15-08) |
| 09　[剧集大纲与编剧手册 · Series bibles and episode arcs](unit-05.md#k15-09) | [剧集设定集 · Series bible](atlas-14.md#k15-09) | [逐季年龄对照表<br>age by season](studio-15.md#t15-09) |
| 10　[漫画脚本与翻页悬念 · Comics scripts and page turns](unit-05.md#k15-12) | [翻页钩子 · Page-turn hook](atlas-14.md#k15-12) | [翻页前可见的答案线索<br>answer visible before page turn](studio-15.md#t15-12) |
| 11　[长篇修订与设定查错 · Manuscript revision and continuity](unit-05.md#k15-15) | [设定漂移 · Continuity drift](atlas-14.md#k15-15) | [地名首次与末次写法<br>first and last place names](studio-15.md#t15-15) |
| 12　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 13　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 14　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 15　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 16　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 17　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 18　[世界、任务和台词 · World and dialogue](unit-19.md#k68-09) | [分支后果 · Branch consequence](atlas-15.md#k17-07) <br>[叙事钩子 · Narrative hook](atlas-15.md#k17-13) <br>[线索链 · Clue chain](atlas-15.md#k17-14) <br>[对话选项 · Dialogue choice](atlas-22.md#kx17-5a) <br>[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b) <br>[硬设定 · Hard rule](atlas-14.md#k15-03) <br>[潜台词 · Subtext](atlas-14.md#k15-06) | [支线取舍卡<br>optional quest](project-68.md#s09) |
| 19　[存档与重开 · Save and restart](unit-19.md#k68-14) | [存档点 · Save point](atlas-26.md#kt68-06) <br>[本地持久化 · Local persistence](atlas-07.md#ko16-15) <br>[序列化 · Serialization](atlas-07.md#ko16-53) <br>[反序列化 · Deserialization](atlas-07.md#ko16-54) <br>[原子写入 · Atomic write](atlas-13.md#k06-10) | [重开前后状态<br>reset trace](project-68.md#s14) |
| 20　[失败与死局 · Failure states](unit-19.md#k68-15) | [软锁 · Soft lock](atlas-26.md#kt68-05) <br>[边界条件 · Edge case](atlas-13.md#k06-12) <br>[不变量 · Invariant](atlas-07.md#ko17-20) <br>[断言 · Assertion](atlas-07.md#ko17-31) | [不可胜状态样例<br>unwinnable state](project-68.md#s15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[英国开放大学 · 小说创作入门 · The Open University · Start writing fiction](https://www.open.edu/openlearn/history-the-arts/creative-writing/start-writing-fiction)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R15 创作接力 · Creative handoffs](STUDIO-RESEARCH.md#r15)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l211)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l213)

---

<a id="l213"></a>

## 213　实景解谜与密室策划 · Live puzzle rooms

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C718　城市实景寻宝与定向游戏 · City treasure trail](prompts/cases-14.md#c718)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c718)

> 依[开放路线]设计地标线索、递进提示和提前退出路径。
>
> Design landmark clues, hints and exits for [public route].

**[C1119　定向运动地图与路线复测 · Orienteering course design](prompts/cases-43.md#c1119)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-43.md#c1119)

> 为[定向地图]写检查点、路径备选与试走验证题。
>
> Draft checkpoints, routes and trials for [orienteering map].

**交付 · Deliverable**　谜题链、提示机制和测试记录 · Puzzle chain, hint system and playtests

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“谜题链、提示机制和测试记录”缩成能单独检查的一个样本，用“谜题依赖图”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Puzzle chain, hint system and playtests). Annotate the first decision involving Puzzle dependency graph. Save the original.

3. **变式 · Stress test**　加入“答案藏在待开的箱里”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Answer inside its own locked box. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　从现有线索反推路径排除循环。按同一方法完成其余部分，交付“谜题链、提示机制和测试记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Trace from available clues to detect cycles. Apply the check across the full deliverable (Puzzle chain, hint system and playtests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 谜题依赖图 · Puzzle dependency graph

标明线索解锁次序

Map prerequisites between puzzles

![谜题依赖图 · Puzzle dependency graph · 答案藏在待开的箱里 · Answer inside its own locked box → 从现有线索反推路径排除循环 · Trace from available clues to detect cycles](figures/lab-213.png)

**初阶 · Start**

我是第一次做「实景解谜与密室策划」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“谜题依赖图”（标明线索解锁次序），让我指出它在哪里起作用。说明离完成“谜题链、提示机制和测试记录”还差哪一步。

I am new to Live puzzle rooms. Ask who will use the result and what materials I have. Demonstrate Puzzle dependency graph (Map prerequisites between puzzles) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Puzzle chain, hint system and playtests.

**中阶 · Compare**

为「实景解谜与密室策划」准备两版“谜题链、提示机制和测试记录”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“答案藏在待开的箱里”。对照“谜题依赖图”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Live puzzle rooms. Target — Puzzle chain, hint system and playtests. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Answer inside its own locked box. Use Puzzle dependency graph to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「实景解谜与密室策划」的交付评审，审查[我的样稿与原始记录]。验收对象为“谜题链、提示机制和测试记录”。先独立判断，再处理“答案藏在待开的箱里”。用“谜题依赖图”复核这一方案——从现有线索反推路径排除循环。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Live puzzle rooms. Deliverable — Puzzle chain, hint system and playtests. Record your judgment before testing this change — Answer inside its own locked box. Evaluate the following proposal using Puzzle dependency graph — Trace from available clues to detect cycles. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

答案藏在待开的箱里。从现有线索反推路径排除循环。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Answer inside its own locked box. Trace from available clues to detect cycles. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 213　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 06　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 07　[解谜与密室体验 · Puzzles and escape rooms](unit-06.md#k17-14) | [线索链 · Clue chain](atlas-15.md#k17-14) | [漏线索后仍可到达的路径<br>remaining solvable path](studio-17.md#t17-14) |
| 08　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 09　[活动方案与经费预算 · Event proposals and budgets](unit-11.md#k35-01) | [活动预算 · Event budget](atlas-17.md#k35-01) | [场地费变化后的预算余量<br>budget remaining after venue fees](studio-35.md#t35-01) |
| 10　[会场座位与人流动线 · Seating and circulation](unit-11.md#k35-03) | [动线 · Guest flow](atlas-17.md#k35-03) | [备用入口与合流位置<br>alternate entrance and merge point](studio-35.md#t35-03) |
| 11　[主持串词与分钟流程 · Emcee scripts and run sheets](unit-11.md#k35-04) | [分钟流程单 · Rundown](atlas-17.md#k35-04) | [超时后的首个冲突节目<br>first conflict after overrun](studio-35.md#t35-04) |
| 12　[志愿者分工与排班 · Volunteer rosters](unit-11.md#k35-09) | [排班表 · Shift schedule](atlas-17.md#k35-09) | [无人覆盖的岗位时段<br>uncovered shift window](studio-35.md#t35-09) |
| 13　[现场备选方案与复盘 · Event contingencies and reviews](unit-11.md#k35-10) | [应急预案 · Contingency plan](atlas-17.md#k35-10) | [备用失效后待确认的安排<br>unconfirmed fallback arrangements](studio-35.md#t35-10) |
| 14　[舞美与道具清单 · Scenery and props](unit-07.md#k19-05) | [道具清单 · Prop list](atlas-15.md#k19-05) | [道具侧别和接手人<br>prop side and recipient](studio-19.md#t19-05) |
| 15　[互动装置与沉浸体验 · Interactive installations](unit-07.md#k19-11) | [交互响应 · Interaction response](atlas-15.md#k19-11) | [等待期间可见的状态<br>feedback during the wait](studio-19.md#t19-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[麻省理工学院 · 项目管理课表 · MIT · Project management calendar](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R68 活动质量维度 · Event quality](STUDIO-RESEARCH.md#r68)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l212)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l214)

---

<a id="l214"></a>

## 214　桌面角色扮演模组 · Tabletop role-playing module

**交付 · Deliverable**　主持手册、角色卡和跑团记录 · Facilitator guide, characters and session log

18 个技能分区 · units　/　19 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“主持手册、角色卡和跑团记录”缩成能单独检查的一个样本，用“遭遇设计”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Facilitator guide, characters and session log). Annotate the first decision involving Encounter design. Save the original.

3. **变式 · Stress test**　加入“拒绝战斗后剧情停滞”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Declining combat stalls play. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　提供谈判或绕行以保持能动性。按同一方法完成其余部分，交付“主持手册、角色卡和跑团记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Add negotiation or bypass to preserve agency. Apply the check across the full deliverable (Facilitator guide, characters and session log). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 遭遇设计 · Encounter design

安排玩家面对的选择和后果

Design situations with alternative outcomes

![遭遇设计 · Encounter design · 拒绝战斗后剧情停滞 · Declining combat stalls play → 提供谈判或绕行以保持能动性 · Add negotiation or bypass to preserve agency](figures/lab-214.png)

**初阶 · Start**

我是第一次做「桌面角色扮演模组」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“遭遇设计”（安排玩家面对的选择和后果），让我指出它在哪里起作用。说明离完成“主持手册、角色卡和跑团记录”还差哪一步。

I am new to Tabletop role-playing module. Ask who will use the result and what materials I have. Demonstrate Encounter design (Design situations with alternative outcomes) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Facilitator guide, characters and session log.

**中阶 · Compare**

为「桌面角色扮演模组」准备两版“主持手册、角色卡和跑团记录”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“拒绝战斗后剧情停滞”。对照“遭遇设计”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Tabletop role-playing module. Target — Facilitator guide, characters and session log. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Declining combat stalls play. Use Encounter design to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「桌面角色扮演模组」的交付评审，审查[我的样稿与原始记录]。验收对象为“主持手册、角色卡和跑团记录”。先独立判断，再处理“拒绝战斗后剧情停滞”。用“遭遇设计”复核这一方案——提供谈判或绕行以保持能动性。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Tabletop role-playing module. Deliverable — Facilitator guide, characters and session log. Record your judgment before testing this change — Declining combat stalls play. Evaluate the following proposal using Encounter design — Add negotiation or bypass to preserve agency. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

拒绝战斗后剧情停滞。提供谈判或绕行以保持能动性。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Declining combat stalls play. Add negotiation or bypass to preserve agency. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 214　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 06　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 07　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 08　[桌游与卡牌规则 · Board and card games](unit-06.md#k17-12) | [回合顺序 · Turn order](atlas-15.md#k17-12) | [同速时的判定规则<br>tie-break rule](studio-17.md#t17-12) |
| 09　[跑团模组与主持 · Tabletop role-playing sessions](unit-06.md#k17-13) | [叙事钩子 · Narrative hook](atlas-15.md#k17-13) | [观众可辨的首个目标<br>first discernible goal](studio-17.md#t17-13) |
| 10　[解谜与密室体验 · Puzzles and escape rooms](unit-06.md#k17-14) | [线索链 · Clue chain](atlas-15.md#k17-14) | [漏线索后仍可到达的路径<br>remaining solvable path](studio-17.md#t17-14) |
| 11　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 12　[短篇小说构思 · Short story development](unit-05.md#k15-01) | [核心冲突 · Central conflict](atlas-14.md#k15-01) | [仍阻碍目标的具体事件<br>remaining obstacle](studio-15.md#t15-01) |
| 13　[世界观与设定规则 · Worldbuilding and rules](unit-05.md#k15-03) | [硬设定 · Hard rule](atlas-14.md#k15-03) | [规则例外的触发条件<br>exception trigger](studio-15.md#t15-03) |
| 14　[人物小传与成长弧线 · Character biographies and arcs](unit-05.md#k15-04) | [人物弧光 · Character arc](atlas-14.md#k15-04) | [角色选择缺掉的因果环节<br>missing motivation link](studio-15.md#t15-04) |
| 15　[情节因果与伏笔回收 · Plot logic and payoffs](unit-05.md#k15-05) | [伏笔回收 · Foreshadow payoff](atlas-14.md#k15-05) | [埋设到回收的章节间距<br>chapters from clue to payoff](studio-15.md#t15-05) |
| 16　[场景对白与潜台词 · Dialogue and subtext](unit-05.md#k15-06) | [潜台词 · Subtext](atlas-14.md#k15-06) | [删词后动作暗示的意图<br>intent implied by action](studio-15.md#t15-06) |
| 17　[悬疑线索与时间线检查 · Mystery clues and timelines](unit-05.md#k15-07) | [时间线矛盾 · Timeline inconsistency](atlas-14.md#k15-07) | [冲突的地点和时刻<br>conflicting times and places](studio-15.md#t15-07) |
| 18　[剧集大纲与编剧手册 · Series bibles and episode arcs](unit-05.md#k15-09) | [剧集设定集 · Series bible](atlas-14.md#k15-09) | [逐季年龄对照表<br>age by season](studio-15.md#t15-09) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[英国开放大学 · 小说创作入门 · The Open University · Start writing fiction](https://www.open.edu/openlearn/history-the-arts/creative-writing/start-writing-fiction)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R15 创作接力 · Creative handoffs](STUDIO-RESEARCH.md#r15)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l213)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l215)

---

<a id="l215"></a>

## 215　集换式卡牌设计 · Collectible card design

**交付 · Deliverable**　首系列卡牌、规则书与平衡测试 · First set, rulebook and balance tests

17 个技能分区 · units　/　24 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“首系列卡牌、规则书与平衡测试”缩成能单独检查的一个样本，用“卡池”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (First set, rulebook and balance tests). Annotate the first decision involving Card pool. Save the original.

3. **变式 · Stress test**　加入“两张牌循环无限抽取”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Two cards loop draws indefinitely. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　先验组合再定次数上限，单卡平衡不够。按同一方法完成其余部分，交付“首系列卡牌、规则书与平衡测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Test interactions before limiting repeats. Apply the check across the full deliverable (First set, rulebook and balance tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 卡池 · Card pool

某种玩法可选的全部牌

All cards legal in a play format

![卡池 · Card pool · 两张牌循环无限抽取 · Two cards loop draws indefinitely → 先验组合再定次数上限，单卡平衡不够 · Test interactions before limiting repeats](figures/lab-215.png)

**初阶 · Start**

我是第一次做「集换式卡牌设计」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“卡池”（某种玩法可选的全部牌），让我指出它在哪里起作用。说明离完成“首系列卡牌、规则书与平衡测试”还差哪一步。

I am new to Collectible card design. Ask who will use the result and what materials I have. Demonstrate Card pool (All cards legal in a play format) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — First set, rulebook and balance tests.

**中阶 · Compare**

为「集换式卡牌设计」准备两版“首系列卡牌、规则书与平衡测试”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“两张牌循环无限抽取”。对照“卡池”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Collectible card design. Target — First set, rulebook and balance tests. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Two cards loop draws indefinitely. Use Card pool to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「集换式卡牌设计」的交付评审，审查[我的样稿与原始记录]。验收对象为“首系列卡牌、规则书与平衡测试”。先独立判断，再处理“两张牌循环无限抽取”。用“卡池”复核这一方案——先验组合再定次数上限，单卡平衡不够。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Collectible card design. Deliverable — First set, rulebook and balance tests. Record your judgment before testing this change — Two cards loop draws indefinitely. Evaluate the following proposal using Card pool — Test interactions before limiting repeats. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

两张牌循环无限抽取。先验组合再定次数上限，单卡平衡不够。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Two cards loop draws indefinitely. Test interactions before limiting repeats. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 215　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 06　[战斗与技能系统 · Combat and abilities](unit-06.md#k17-06) | [技能冷却 · Ability cooldown](atlas-15.md#k17-06) | [同一时间窗内可用次数<br>uses within a fixed window](studio-17.md#t17-06) |
| 07　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 08　[像素画与精灵图集 · Pixel art and sprite sheets](unit-06.md#k17-10) | [精灵帧 · Sprite frame](atlas-15.md#k17-10) | [循环接缝重复帧数<br>duplicate frames at loop boundary](studio-17.md#t17-10) |
| 09　[桌游与卡牌规则 · Board and card games](unit-06.md#k17-12) | [回合顺序 · Turn order](atlas-15.md#k17-12) | [同速时的判定规则<br>tie-break rule](studio-17.md#t17-12) |
| 10　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 11　[中英文字体搭配 · Bilingual typography](unit-01.md#k01-05) | [字重 · Font weight](atlas-12.md#k01-05) | [双语笔画黑度对照<br>bilingual stroke density](studio-01.md#t01-05) |
| 12　[成套图标设计 · Icon sets](unit-01.md#k01-08) | [网格 · Grid](atlas-12.md#k01-08) | [单列阅读顺序<br>single-column reading order](studio-01.md#t01-08) |
| 13　[角色三视图与设定集 · Character turnarounds and model sheets](unit-01.md#k01-09) | [三视图 · Turnaround](atlas-12.md#k01-09) | [口袋侧视位置<br>pocket in side view](studio-01.md#t01-09) |
| 14　[印刷打样与交付 · Print proofs and handoff](unit-01.md#k01-15) | [套准 · Registration](atlas-12.md#k01-15) | [色边偏移量<br>registration offset](studio-01.md#t01-15) |
| 15　[系列图一致性检查 · Consistency across a series](unit-01.md#k01-16) | [风格一致性 · Style consistency](atlas-12.md#k01-16) | [两位作者的同类线条<br>matching strokes across artists](studio-01.md#t01-16) |
| 16　[资源经济 · Resource economy](unit-19.md#k68-07) | [资源消耗口 · Resource sink](atlas-26.md#kt68-04) <br>[经济通胀 · Economy inflation](atlas-15.md#k17-05) <br>[成长曲线 · Progression curve](atlas-22.md#kx17-2a) <br>[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b) <br>[任务奖励 · Quest reward](atlas-22.md#kx17-4b) | [燃料收支账<br>fuel ledger](project-68.md#s07) |
| 17　[平衡与对照 · Balancing](unit-19.md#k68-17) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) <br>[随机种子 · Random seed](atlas-16.md#k28-04) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [两版通关步数<br>win lengths](project-68.md#s17) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[罗德岛设计学院 · 本科培养方案 · RISD · BFA curriculum](https://www.risd.edu/academics/graphic-design/bachelors-program)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R01 作者访谈 · Practitioner interviews](STUDIO-RESEARCH.md#r01)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l214)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l216)

---

<a id="l216"></a>

## 216　教学模拟与严肃游戏 · Educational simulations

**交付 · Deliverable**　教学目标、可玩任务与迁移测验 · Learning objectives, playable tasks and transfer test

19 个技能分区 · units　/　31 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“教学目标、可玩任务与迁移测验”缩成能单独检查的一个样本，用“学习迁移”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Learning objectives, playable tasks and transfer test). Annotate the first decision involving Transfer of learning. Save the original.

3. **变式 · Stress test**　加入“通关却答不出生活题”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Player wins but fails real tasks. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　撤掉提示换情境，排除背路线。按同一方法完成其余部分，交付“教学目标、可玩任务与迁移测验”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Remove cues and change context to test transfer. Apply the check across the full deliverable (Learning objectives, playable tasks and transfer test). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 学习迁移 · Transfer of learning

把游戏中所学用于新情境

Apply learned skills outside play

![学习迁移 · Transfer of learning · 通关却答不出生活题 · Player wins but fails real tasks → 撤掉提示换情境，排除背路线 · Remove cues and change context to test transfer](figures/lab-216.png)

**初阶 · Start**

我是第一次做「教学模拟与严肃游戏」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“学习迁移”（把游戏中所学用于新情境），让我指出它在哪里起作用。说明离完成“教学目标、可玩任务与迁移测验”还差哪一步。

I am new to Educational simulations. Ask who will use the result and what materials I have. Demonstrate Transfer of learning (Apply learned skills outside play) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Learning objectives, playable tasks and transfer test.

**中阶 · Compare**

为「教学模拟与严肃游戏」准备两版“教学目标、可玩任务与迁移测验”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“通关却答不出生活题”。对照“学习迁移”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Educational simulations. Target — Learning objectives, playable tasks and transfer test. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Player wins but fails real tasks. Use Transfer of learning to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「教学模拟与严肃游戏」的交付评审，审查[我的样稿与原始记录]。验收对象为“教学目标、可玩任务与迁移测验”。先独立判断，再处理“通关却答不出生活题”。用“学习迁移”复核这一方案——撤掉提示换情境，排除背路线。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Educational simulations. Deliverable — Learning objectives, playable tasks and transfer test. Record your judgment before testing this change — Player wins but fails real tasks. Evaluate the following proposal using Transfer of learning — Remove cues and change context to test transfer. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

通关却答不出生活题。撤掉提示换情境，排除背路线。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Player wins but fails real tasks. Remove cues and change context to test transfer. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 216　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[课程标准与目标对齐 · Learning standards and objectives](unit-08.md#k26-01) | [课标对标 · Standards alignment](atlas-16.md#k26-01) | [能证明应用的学生动作<br>observable application](studio-26.md#t26-01) |
| 02　[学期课程与单元规划 · Curriculum mapping](unit-08.md#k26-02) | [单元蓝图 · Unit blueprint](atlas-16.md#k26-02) | [删课后仍覆盖的目标<br>outcomes retained after the cut](studio-26.md#t26-02) |
| 03　[分层教案设计 · Differentiated lesson plans](unit-08.md#k26-03) | [分层任务 · Differentiated tasks](atlas-16.md#k26-03) | [限时与不限时的完成差别<br>timed and untimed completion](studio-26.md#t26-03) |
| 04　[课堂导入与提问 · Lesson openings and questions](unit-08.md#k26-04) | [驱动问题 · Driving question](atlas-16.md#k26-04) | [必须推理才能回答的部分<br>portion requiring reasoning](studio-26.md#t26-04) |
| 05　[例题、练习与答案解析 · Worked examples and practice sets](unit-08.md#k26-05) | [错因归类 · Error taxonomy](atlas-16.md#k26-05) | [同一结果的两条错误路径<br>two faulty paths to one result](studio-26.md#t26-05) |
| 06　[项目式学习与小组活动 · Project-based learning](unit-08.md#k26-06) | [脚手架 · Scaffolding](atlas-16.md#k26-06) | [学生独立补足的步骤<br>step supplied independently](studio-26.md#t26-06) |
| 07　[试卷命题与难度分布 · Test blueprints](unit-09.md#k26-07) | [双向细目表 · Two-way specification table](atlas-16.md#k26-07) | [没有对应题目的目标<br>unassessed outcome](studio-26.md#t26-07) |
| 08　[作业点评与评分量规 · Grading rubrics and feedback](unit-09.md#k26-08) | [评分量规 · Rubric](atlas-16.md#k26-08) | [评分差异对应的样卷语句<br>sample passage behind disagreement](studio-26.md#t26-08) |
| 09　[学情分析与补救教学 · Learning gaps and reteaching](unit-09.md#k26-09) | [前测诊断 · Pre-assessment](atlas-16.md#k26-09) | [陌生同类题的独立表现<br>independent transfer result](studio-26.md#t26-09) |
| 10　[在线课程与录课脚本 · Online courses and lecture scripts](unit-09.md#k26-13) | [学习路径图 · Learning pathway map](atlas-16.md#k26-13) | [答错后的补救路径<br>remedial route](studio-26.md#t26-13) |
| 11　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 12　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 13　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 14　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 15　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 16　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 17　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 18　[迁移测验 · Transfer](unit-20.md#k80-12) | [迁移任务 · Transfer task](atlas-26.md#kt80-03) <br>[行动学习 · Action learning](atlas-16.md#k26-14) <br>[迁移测验 · Transfer test](atlas-05.md#ko11-20) <br>[近迁移 · Near transfer](atlas-05.md#ko11-56) <br>[远迁移 · Far transfer](atlas-05.md#ko11-57) | [陌生图表任务<br>unseen chart task](project-80.md#s12) |
| 19　[结业与评分 · Grading](unit-20.md#k80-13) | [双向细目表 · Two-way specification table](atlas-16.md#k26-07) <br>[评分量规 · Rubric](atlas-16.md#k26-08) <br>[表现性任务 · Performance task](atlas-22.md#kx26-8a) <br>[纸笔测验 · Paper-and-pencil test](atlas-22.md#kx26-8b) <br>[效标参照 · Criterion referencing](atlas-05.md#ko11-53) <br>[常模参照 · Norm referencing](atlas-05.md#ko11-54) <br>[总结性评价 · Summative assessment](atlas-05.md#ko11-55) <br>[天花板效应 · Ceiling effect](atlas-05.md#ko11-60) <br>[地板效应 · Floor effect](atlas-05.md#ko11-61) <br>[评分者一致性 · Inter-rater agreement](atlas-05.md#ko11-62) | [评分锚点样卷<br>scored anchor work](project-80.md#s13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[康奈尔大学教学创新中心 · 课程设计指南 · Cornell Center for Teaching Innovation · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l215)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l217)

---

<a id="l217"></a>

## 217　游戏上线与版本运营 · Game live operations

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C714　游戏存档跨版本迁移 · Game save compatibility](prompts/cases-14.md#c714)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c714)

> 对[新旧存档]列字段迁移、缺省值和回读校验。
>
> Map [save versions] with defaults and read-back tests.

**交付 · Deliverable**　赛季内容、更新计划与玩家反馈复盘 · Season content, update plan and player feedback

21 个技能分区 · units　/　28 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“赛季内容、更新计划与玩家反馈复盘”缩成能单独检查的一个样本，用“赛季重置”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Season content, update plan and player feedback). Annotate the first decision involving Season reset. Save the original.

3. **变式 · Stress test**　加入“重置后永久装饰也消失”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Permanent cosmetics disappear. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分列赛季与永久权益防止误清。按同一方法完成其余部分，交付“赛季内容、更新计划与玩家反馈复盘”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Separate seasonal and permanent entitlements. Apply the check across the full deliverable (Season content, update plan and player feedback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 赛季重置 · Season reset

新周期选择性重算进度

Selective progression reset

![赛季重置 · Season reset · 重置后永久装饰也消失 · Permanent cosmetics disappear → 分列赛季与永久权益防止误清 · Separate seasonal and permanent entitlements](figures/lab-217.png)

**初阶 · Start**

我是第一次做「游戏上线与版本运营」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“赛季重置”（新周期选择性重算进度），让我指出它在哪里起作用。说明离完成“赛季内容、更新计划与玩家反馈复盘”还差哪一步。

I am new to Game live operations. Ask who will use the result and what materials I have. Demonstrate Season reset (Selective progression reset) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Season content, update plan and player feedback.

**中阶 · Compare**

为「游戏上线与版本运营」准备两版“赛季内容、更新计划与玩家反馈复盘”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“重置后永久装饰也消失”。对照“赛季重置”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Game live operations. Target — Season content, update plan and player feedback. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Permanent cosmetics disappear. Use Season reset to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「游戏上线与版本运营」的交付评审，审查[我的样稿与原始记录]。验收对象为“赛季内容、更新计划与玩家反馈复盘”。先独立判断，再处理“重置后永久装饰也消失”。用“赛季重置”复核这一方案——分列赛季与永久权益防止误清。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Game live operations. Deliverable — Season content, update plan and player feedback. Record your judgment before testing this change — Permanent cosmetics disappear. Evaluate the following proposal using Season reset — Separate seasonal and permanent entitlements. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

重置后永久装饰也消失。分列赛季与永久权益防止误清。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Permanent cosmetics disappear. Separate seasonal and permanent entitlements. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 217　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 03　[数值平衡与经济系统 · Balance and economies](unit-06.md#k17-05) | [经济通胀 · Economy inflation](atlas-15.md#k17-05) | [每轮资源净增量<br>net resources per turn](studio-17.md#t17-05) |
| 04　[战斗与技能系统 · Combat and abilities](unit-06.md#k17-06) | [技能冷却 · Ability cooldown](atlas-15.md#k17-06) | [同一时间窗内可用次数<br>uses within a fixed window](studio-17.md#t17-06) |
| 05　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 06　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 07　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 08　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 09　[直播控场与评论管理 · Live moderation](unit-10.md#k31-08) | [弹幕节奏 · Chat cadence](atlas-16.md#k31-08) | [重复问题与独立提问人数<br>repeats and unique questioners](studio-31.md#t31-08) |
| 10　[社群入群与新人引导 · Community onboarding](unit-10.md#k31-09) | [入群门槛 · Entry gate](atlas-16.md#k31-09) | [新人首次可见的规则<br>first rule a newcomer encounters](studio-31.md#t31-09) |
| 11　[社群规则与争议处理 · Community standards and conflicts](unit-10.md#k31-10) | [群规公示 · Rule posting](atlas-16.md#k31-10) | [两条规则的冲突情境<br>case where both rules conflict](studio-31.md#t31-10) |
| 12　[粉丝活动与会员权益 · Fan events and memberships](unit-10.md#k31-11) | [会员权益 · Member perk](atlas-16.md#k31-11) | [原承诺与更新后的兑现日<br>original and revised fulfilment dates](studio-31.md#t31-11) |
| 13　[账号数据诊断与复盘 · Channel analytics](unit-10.md#k31-13) | [留存曲线 · Retention curve](atlas-16.md#k31-13) | [新老观众各自留存率<br>retention by audience tenure](studio-31.md#t31-13) |
| 14　[产品路线图 · Product roadmaps](unit-02.md#k05-12) | [路线图 · Roadmap](atlas-13.md#k05-12) | [连带延后的首个交付<br>first downstream delay](studio-05.md#t05-12) |
| 15　[最小可行产品试运行 · MVP pilots](unit-02.md#k05-13) | [假设清单 · Hypothesis list](atlas-13.md#k05-13) | [与假设冲突的观察<br>disconfirming observation](studio-05.md#t05-13) |
| 16　[产品发布与版本公告 · Launches and release notes](unit-02.md#k05-14) | [变更日志 · Changelog](atlas-13.md#k05-14) | [撤回后的有效版本<br>effective version after rollback](studio-05.md#t05-14) |
| 17　[激活与留存诊断 · Activation and retention analysis](unit-02.md#k05-15) | [流失漏斗 · Churn funnel](atlas-13.md#k05-15) | [去重前后新增人数<br>unique entrant count](studio-05.md#t05-15) |
| 18　[用户反馈归类与迭代 · Feedback triage and iteration](unit-02.md#k05-16) | [反馈聚类 · Feedback clustering](atlas-13.md#k05-16) | [合并前的三条用户原话<br>three original statements](studio-05.md#t05-16) |
| 19　[产品下线与迁移 · Product retirement and migration](unit-02.md#k05-17) | [迁移窗口 · Migration window](atlas-13.md#k05-17) | [实际可用的迁移天数<br>available migration days](studio-05.md#t05-17) |
| 20　[平衡与对照 · Balancing](unit-19.md#k68-17) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) <br>[随机种子 · Random seed](atlas-16.md#k28-04) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) <br>[样本量 · Sample size](atlas-17.md#k38-09) <br>[混杂变量 · Confounding variable](atlas-17.md#k38-10) | [两版通关步数<br>win lengths](project-68.md#s17) |
| 21　[发布与更新 · Distribution and updates](unit-19.md#k68-18) | [语义化版本 · Semantic versioning](atlas-13.md#k06-13) <br>[GitHub 静态托管 · GitHub Pages](atlas-25.md#kt61-38) <br>[构建产物 · Build artifact](atlas-25.md#kt61-39) <br>[权利清单 · Rights register](atlas-19.md#k54-07) <br>[变更日志 · Changelog](atlas-13.md#k05-14) | [可交付游戏包<br>release bundle](project-68.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[科罗拉多大学博尔德分校 · 社交媒体内容与策略 · University of Colorado Boulder · Social media content and strategy](https://www.coursera.org/learn/social-media-content-and-strategy/)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R31 平台与好奇心 · Curiosity by design](STUDIO-RESEARCH.md#r31)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l216)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l218)

---

<a id="l218"></a>

## 218　游戏本地化与测试 · Game localisation

**交付 · Deliverable**　双语资源包与界面溢出记录 · Bilingual assets and layout test report

18 个技能分区 · units　/　20 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f10)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备原创规则、初始状态和结束条件，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Original rules, initial state and end conditions.

2. **试作 · Prototype**　把“双语资源包与界面溢出记录”缩成能单独检查的一个样本，用“字符串冻结”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Bilingual assets and layout test report). Annotate the first decision involving String freeze. Save the original.

3. **变式 · Stress test**　加入“临发布改了任务条件”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Quest condition changes late. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　追踪改动键并重测路径，避免新旧文案冲突。按同一方法完成其余部分，交付“双语资源包与界面溢出记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Retest changed keys to prevent conflicting instructions. Apply the check across the full deliverable (Bilingual assets and layout test report). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 字符串冻结 · String freeze

约定译制期间源文本稳定期

Stabilise source copy during translation

![字符串冻结 · String freeze · 临发布改了任务条件 · Quest condition changes late → 追踪改动键并重测路径，避免新旧文案冲突 · Retest changed keys to prevent conflicting instructions](figures/lab-218.png)

**初阶 · Start**

我是第一次做「游戏本地化与测试」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“字符串冻结”（约定译制期间源文本稳定期），让我指出它在哪里起作用。说明离完成“双语资源包与界面溢出记录”还差哪一步。

I am new to Game localisation. Ask who will use the result and what materials I have. Demonstrate String freeze (Stabilise source copy during translation) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Bilingual assets and layout test report.

**中阶 · Compare**

为「游戏本地化与测试」准备两版“双语资源包与界面溢出记录”。先列所需材料（原创规则、初始状态和结束条件），缺项留空。A 按正常条件试作，B 只引入“临发布改了任务条件”。对照“字符串冻结”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Game localisation. Target — Bilingual assets and layout test report. Gather the inputs (Original rules, initial state and end conditions) and mark gaps. Build a baseline, then vary only this condition — Quest condition changes late. Use String freeze to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「游戏本地化与测试」的交付评审，审查[我的样稿与原始记录]。验收对象为“双语资源包与界面溢出记录”。先独立判断，再处理“临发布改了任务条件”。用“字符串冻结”复核这一方案——追踪改动键并重测路径，避免新旧文案冲突。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Game localisation. Deliverable — Bilingual assets and layout test report. Record your judgment before testing this change — Quest condition changes late. Evaluate the following proposal using String freeze — Retest changed keys to prevent conflicting instructions. Replay a complete action trace. Features that work in isolation can interact to block completion. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

临发布改了任务条件。追踪改动键并重测路径，避免新旧文案冲突。保存一次完整操作轨迹并回放。逐个功能通过也可能在组合时陷入无法结束的状态。

Quest condition changes late. Retest changed keys to prevent conflicting instructions. Replay a complete action trace. Features that work in isolation can interact to block completion.

### 218　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[外语写作批改 · Writing feedback](unit-08.md#k25-07) | [语域 · Register](atlas-16.md#k25-07) | [称呼与请求语气变化<br>address and request register](studio-25.md#t25-07) |
| 02　[语言考试专项练习 · Language test practice](unit-08.md#k25-08) | [回译 · Back translation](atlas-16.md#k25-08) | [动作发出者是否保持<br>agent preserved in back-translation](studio-25.md#t25-08) |
| 03　[商务与旅行口语 · Business and travel conversations](unit-08.md#k25-09) | [术语一致性 · Terminology consistency](atlas-16.md#k25-09) | [两种译法所处语境<br>context of competing translations](studio-25.md#t25-09) |
| 04　[中英互译与语气调整 · Chinese–English translation and tone](unit-08.md#k25-10) | [本地化 · Localization](atlas-16.md#k25-10) | [日期对应的无歧义年月日<br>unambiguous calendar date](studio-25.md#t25-10) |
| 05　[多语种术语表与译文审校 · Multilingual glossaries and QA](unit-08.md#k25-11) | [断句 · Segmentation](atlas-16.md#k25-11) | [被拆开的完整词组<br>intact phrase spanning the break](studio-25.md#t25-11) |
| 06　[技术文档与专业翻译 · Technical translation](unit-08.md#k25-12) | [双关 · Pun](atlas-16.md#k25-12) | [排除另一种功能读法的改写<br>revision ruling out a second function](studio-25.md#t25-12) |
| 07　[影视字幕与配音翻译 · Audiovisual translation](unit-08.md#k25-13) | [文化负载词 · Culture-loaded term](atlas-16.md#k25-13) | [需要补足的文化信息<br>missing cultural cue](studio-25.md#t25-13) |
| 08　[软件与游戏本地化 · Software and game localization](unit-08.md#k25-14) | [语料对齐 · Corpus alignment](atlas-16.md#k25-14) | [两句合并后的对应片段<br>aligned text after merging](studio-25.md#t25-14) |
| 09　[汉语学习与识字 · Learning Chinese and literacy](unit-08.md#k25-16) | [正字法 · Orthography](atlas-16.md#k25-16) | [两个字的横画长度对照<br>relative horizontal stroke lengths](studio-25.md#t25-16) |
| 10　[分支剧情与任务设计 · Branching quests](unit-06.md#k17-07) | [分支后果 · Branch consequence](atlas-15.md#k17-07) | [分支汇合前保留的差异<br>consequences before convergence](studio-17.md#t17-07) |
| 11　[非玩家角色行为 · NPC behavior](unit-06.md#k17-08) | [行为树 · Behavior tree](atlas-15.md#k17-08) | [冲突条件的执行顺序<br>priority under simultaneous conditions](studio-17.md#t17-08) |
| 12　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 13　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 14　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 15　[听障字幕与声响标注 · Captions and sound labels](unit-17.md#k56-03) | [声响标注 · Sound cue labeling](atlas-20.md#k56-03) | [画外声的来源与时点<br>off-screen source and timing](studio-56.md#t56-03) |
| 16　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |
| 17　[易读版与低识字门槛表达 · Easy-read communication](unit-17.md#k56-09) | [短句改写 · Short sentence rewrite](atlas-20.md#k56-09) | [短句中必须保留的限定<br>qualification retained in the short version](studio-56.md#t56-09) |
| 18　[多语言网站 · Multilingual sites](unit-19.md#k61-23) | [国际化 · Internationalisation](atlas-25.md#kt61-29) <br>[语域 · Register](atlas-16.md#k25-07) <br>[回译 · Back translation](atlas-16.md#k25-08) <br>[术语一致性 · Terminology consistency](atlas-16.md#k25-09) <br>[本地化 · Localization](atlas-16.md#k25-10) <br>[语料对齐 · Corpus alignment](atlas-16.md#k25-14) <br>[标签结构 · Tagged structure](atlas-20.md#k56-08) | [切换语言前后的卡片编号<br>card ID before and after switching](project-61.md#s23) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f10)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[康奈尔大学教学创新中心 · 课程设计指南 · Cornell Center for Teaching Innovation · Course design guide](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R04 即时学习 · Immediate learning](STUDIO-RESEARCH.md#r04)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-10.md#l217)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-11.md#l219)

---
