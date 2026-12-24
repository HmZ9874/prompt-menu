<a id="start"></a>

# 85　智能家居系统搭建 · Smart home systems

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**搭一个能手动接管的虚拟阅读灯 · Simulate a reading light with manual override**

14 个小分区 · units　/　55 张图解卡 · illustrated cards　/　[85.01–85.14](cards-85-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　用虚拟传感器、开关和灯画出房间。先约定各住户的使用偏好。<br>
   Map simulated sensors, switch and lamp. Record residents’ preferences.

2. **试作 · Prototype**　给虚拟灯设置有人、光线暗、手动关闭三种输入，把当前状态展示在面板。<br>
   Model presence, low light and manual off. Display current state on a dashboard.

3. **测试 · Test**　连续收到两次有人信号，再手动关灯并模拟离线。核对优先级及恢复后是否误开。<br>
   Repeat presence, switch off manually and simulate disconnection. Check precedence and unexpected activation after recovery.

4. **交付 · Deliver**　模拟配置、规则冲突表、停用开关、隐私约定和恢复演练<br>
   simulated configuration, rule conflicts, off switch, privacy agreement and recovery drill

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想搭一个能手动接管的虚拟阅读灯。用虚拟传感器、开关和灯画出房间。先约定各住户的使用偏好。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Simulate a reading light with manual override. Map simulated sensors, switch and lamp. Record residents’ preferences. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，给虚拟灯设置有人、光线暗、手动关闭三种输入，把当前状态展示在面板。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Model presence, low light and manual off. Display current state on a dashboard. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是交互系统设计师，请复核[试作与原始记录]。连续收到两次有人信号，再手动关灯并模拟离线。核对优先级及恢复后是否误开。再考虑一个变化——读者手动关灯后网络恢复，旧事件重放。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括模拟配置、规则冲突表、停用开关、隐私约定和恢复演练。

Act as an interaction designer. Review [prototype and raw notes]. Repeat presence, switch off manually and simulate disconnection. Check precedence and unexpected activation after recovery. Add a stress case — A stale event replays after manual off and reconnection. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review simulated configuration, rule conflicts, off switch, privacy agreement and recovery drill.

**专业判断 · Professional reasoning**　旧消息的到达顺序可能与用户意图相反。显式优先级让住户能够预测设备反应。

Arrival order can contradict the resident’s intent. Explicit priority makes behaviour predictable.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　读者手动关灯后网络恢复，旧事件重放 · A stale event replays after manual off and reconnection

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

约定手动优先至显式解除。回放旧事件后仍关灯，解除时再读当前传感器。

Keep manual priority until explicit release. Replaying stale events leaves the light off. Read fresh sensors on release.

**为什么 · Why**　旧消息的到达顺序可能与用户意图相反。显式优先级让住户能够预测设备反应。 · Arrival order can contradict the resident’s intent. Explicit priority makes behaviour predictable.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [卡内基梅隆大学物联网设计 · CMU Designing for the Internet of Things](https://www.architecture.cmu.edu/courses/fall-2025/designing-internet-things)
- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)
- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)

将互联空间中的设备交互放进住户旅程。先在纸上走一次无网、有人反对和手动覆盖情境，再用虚拟灯具试验。

Put connected-space interaction inside a resident journey. Walk through offline use, dissent and manual override on paper before simulating a light.

**[P85](PROJECT-RESEARCH.md#p85)** · [From Rights to Rites: Expectations Management in Smart-Home AI](https://arxiv.org/abs/2604.23635) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2604.23635)

33 次从业者访谈讨论家庭 AI 的预期如何形成。将产品承诺、实际行为与住户理解分开核对。从业者观点不能代替同住者的同意。

Thirty-three practitioner interviews examine expectations of home AI. Compare promises, behaviour and resident interpretation. Practitioner views do not substitute for household consent.

**对读 · Compare**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[R11 支架与评分 · Scaffolding and scoring](STUDIO-RESEARCH.md#r11)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[85.01 使用者与触发条件 · People and triggers](#s01) · [85.02 住宅空间与灯位 · Room and lighting](#s02) · [85.03 传感与输出 · Sensing and output](#s03) · [85.04 设备清单 · Device inventory](#s04) · [85.05 场景规则 · Rules](#s05) · [85.06 阈值与防抖 · Thresholds](#s06) · [85.07 优先级与接管 · Overrides](#s07) · [85.08 本地和远程 · Local and remote](#s08) · [85.09 状态与重试 · State and retries](#s09) · [85.10 家庭成员权限 · Household access](#s10) · [85.11 控制面板 · Controls](#s11) · [85.12 故障模拟 · Fault simulation](#s12) · [85.13 轨迹与复测 · Logs and tests](#s13) · [85.14 交接与维护 · Handover](#s14)

<a id="s01"></a>

### 85.01　使用者与触发条件 · People and triggers

**作业 · Evidence**　住户偏好表 · household preferences

用“用户故事”完成住户偏好表，再用“触点清单”指出一处需要复查的决定。

Use user story to produce this evidence — household preferences. Use touchpoint inventory to flag one decision for review.

[用户故事 · User story](cards-85-1.md#05-10)　·　[触发条件 · Trigger condition](cards-85-1.md#03-09)　·　[触点清单 · Touchpoint inventory](cards-85-1.md#37-02)

<a id="s02"></a>

### 85.02　住宅空间与灯位 · Room and lighting

**作业 · Evidence**　阅读灯位置图 · light placement

用“动线”完成阅读灯位置图，再用“功能分区”指出一处需要复查的决定。

Use circulation path to produce this evidence — light placement. Use functional zoning to flag one decision for review.

[动线 · Circulation path](cards-85-1.md#43-06)　·　[色温 · Color temperature](cards-85-1.md#43-08)　·　[夜灯 · Night light](cards-85-1.md#45-13)　·　[功能分区 · Functional zoning](cards-85-1.md#57-03)

<a id="s03"></a>

### 85.03　传感与输出 · Sensing and output

**作业 · Evidence**　虚拟输入表 · mock inputs

用“采样率”完成虚拟输入表，再用“反馈回路”指出一处需要复查的决定。

Use sample rate to produce this evidence — mock inputs. Use feedback loop to flag one decision for review.

[采样率 · Sample rate](cards-85-1.md#41-10)　·　[状态指示 · Status indication](cards-85-1.md#41-11)　·　[输入 · Input](cards-85-1.md#x41-3a)　·　[输出 · Output](cards-85-1.md#x41-3b)　·　[反馈回路 · Feedback loop](cards-85-1.md#28-08)

<a id="s04"></a>

### 85.04　设备清单 · Device inventory

**作业 · Evidence**　设备能力表 · device capabilities

用“资产台账”完成设备能力表，再用“连接状态”指出一处需要复查的决定。

Use asset register to produce this evidence — device capabilities. Use connection status to flag one decision for review.

[资产台账 · Asset register](cards-85-1.md#60-02)　·　[型号核对 · Model verification](cards-85-1.md#60-04)　·　[技术选型 · Technology selection](cards-85-1.md#40-01)　·　[连接状态 · Connection status](cards-85-1.md#40-14)

<a id="s05"></a>

### 85.05　场景规则 · Rules

**作业 · Evidence**　触发真值表 · truth table

用“场景联动”完成触发真值表，再用“状态机”指出一处需要复查的决定。

Use automation scene to produce this evidence — truth table. Use state machine to flag one decision for review.

[场景联动 · Automation scene](cards-85-1.md#t85-01)　·　[定时触发 · Scheduled trigger](cards-85-1.md#x11-2a)　·　[事件触发 · Event trigger](cards-85-1.md#x11-2b)　·　[状态机 · State machine](cards-85-1.md#o16-64)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 85.06　阈值与防抖 · Thresholds

**作业 · Evidence**　临界亮度变化曲线 · threshold trace

用“迟滞”完成临界亮度变化曲线，再用“边界条件”指出一处需要复查的决定。

Use hysteresis to produce this evidence — threshold trace. Use edge case to flag one decision for review.

[迟滞 · Hysteresis](cards-85-1.md#t85-03)　·　[防抖 · Debounce](cards-85-1.md#o16-43)　·　[节流 · Throttle](cards-85-1.md#o16-44)　·　[边界条件 · Edge case](cards-85-1.md#06-12)

<a id="s07"></a>

### 85.07　优先级与接管 · Overrides

**[加练 M169　同一盏灯收到相反指令 · Arbitrate smart-home rules · Practice](fieldbook/practice-29.md#m169)**

> 把[传感器、手动开关和定时规则]排成事件线。模拟人刚关灯又触发感应，写明手动优先持续多久、何时恢复自动。

> Interleave [sensor, manual and scheduled commands]. After a manual switch-off, trigger motion. Define the override duration and when automation resumes.

**作业 · Evidence**　手动优先表 · priority table

用“手动覆盖”完成手动优先表，再用“优先级排序”指出一处需要复查的决定。

Use manual override to produce this evidence — priority table. Use prioritization to flag one decision for review.

[手动覆盖 · Manual override](cards-85-1.md#t85-02)　·　[操作优先级 · Action priority](cards-85-1.md#37-07)　·　[优先级排序 · Prioritization](cards-85-1.md#21-08)

<a id="s08"></a>

### 85.08　本地和远程 · Local and remote

**作业 · Evidence**　断网可用功能 · offline functions

用“本地控制”完成断网可用功能，再用“连接状态”指出一处需要复查的决定。

Use local control to produce this evidence — offline functions. Use connection status to flag one decision for review.

[本地控制 · Local control](cards-85-1.md#t85-04)　·　[接口端点 · API endpoint](cards-85-1.md#t61-23)　·　[连接状态 · Connection status](cards-85-1.md#40-14)

<a id="s09"></a>

### 85.09　状态与重试 · State and retries

**作业 · Evidence**　重复事件结果 · event replay

用“设备可用性”完成重复事件结果，再用“超时”指出一处需要复查的决定。

Use device availability to produce this evidence — event replay. Use timeout to flag one decision for review.

[设备可用性 · Device availability](cards-85-1.md#t85-05)　·　[幂等性 · Idempotency](cards-85-1.md#06-04)　·　[过期状态 · Stale state](cards-85-1.md#o16-6)　·　[状态一致性 · State consistency](cards-85-1.md#o16-17)　·　[竞态条件 · Race condition](cards-85-1.md#o16-62)　·　[超时 · Timeout](cards-85-1.md#o17-74)

<a id="s10"></a>

### 85.10　家庭成员权限 · Household access

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C565　亲子共用设备的多用户模式 · Shared family device profiles](prompts/cases-03.md#c565)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-03.md#c565)

> 根据[家庭成员角色]列共用设备可见项，切换访客后检查最近记录是否清空。
>
> Map visibility for [household roles] and check recent history when switching to guest.

**作业 · Evidence**　角色可控范围 · role access

用“角色访问控制”完成角色可控范围，再用“数据最小化”指出一处需要复查的决定。

Use RBAC to produce this evidence — role access. Use data minimization to flag one decision for review.

[角色访问控制 · RBAC](cards-85-1.md#t61-26)　·　[多因素认证 · MFA](cards-85-1.md#40-09)　·　[最小权限 · Least privilege](cards-85-1.md#40-10)　·　[数据最小化 · Data minimization](cards-85-1.md#40-12)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 85.11　控制面板 · Controls

**作业 · Evidence**　状态界面样稿 · panel mock

用“用户仪表盘”完成状态界面样稿，再用“触控目标”指出一处需要复查的决定。

Use user dashboard to produce this evidence — panel mock. Use touch target to flag one decision for review.

[用户仪表盘 · User dashboard](cards-85-1.md#x37-7b)　·　[空状态 · Empty state](cards-85-1.md#37-08)　·　[组件变体 · Component variant](cards-85-1.md#37-10)　·　[对比度 · Contrast ratio](cards-85-1.md#56-07)　·　[触控目标 · Touch target](cards-85-1.md#56-10)

<a id="s12"></a>

### 85.12　故障模拟 · Fault simulation

**作业 · Evidence**　离线故障脚本 · failure simulation

用“失效模式”完成离线故障脚本，再用“故障时间线”指出一处需要复查的决定。

Use failure mode to produce this evidence — failure simulation. Use fault timeline to flag one decision for review.

[失效模式 · Failure mode](cards-85-1.md#41-13)　·　[告警阈值 · Alert threshold](cards-85-1.md#40-05)　·　[恢复演练 · Recovery drill](cards-85-1.md#40-08)　·　[故障时间线 · Fault timeline](cards-85-1.md#60-03)

<a id="s13"></a>

### 85.13　轨迹与复测 · Logs and tests

**作业 · Evidence**　场景复测日志 · retest log

用“日志”完成场景复测日志，再用“用户验收测试”指出一处需要复查的决定。

Use log to produce this evidence — retest log. Use UAT to flag one decision for review.

[日志 · Log](cards-85-1.md#x40-3a)　·　[回归测试 · Regression test](cards-85-1.md#11-12)　·　[用户验收测试 · UAT](cards-85-1.md#t70-04)

<a id="s14"></a>

### 85.14　交接与维护 · Handover

**作业 · Evidence**　接管与维护卡 · override guide

用“交接清单”完成接管与维护卡，再用“恢复验证”指出一处需要复查的决定。

Use handover checklist to produce this evidence — override guide. Use restore verification to flag one decision for review.

[交接清单 · Handover checklist](cards-85-1.md#20-14)　·　[维护周期 · Maintenance interval](cards-85-1.md#44-14)　·　[巡检记录 · Inspection log](cards-85-1.md#60-05)　·　[恢复验证 · Restore verification](cards-85-1.md#t86-04)

## 交付前 · Before handover

请另一人只看交付包，重做“读者手动关灯后网络恢复，旧事件重放”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “A stale event replays after manual off and reconnection”. Record observations, unresolved risks, owners and next review date.

[84　独立产品设计与量产 · Product design and manufacturing](project-84.md) · [86　家庭服务器与私人云 · Home servers and private cloud](project-86.md)　·　[总目录 · Projects](PROJECTS.md)
