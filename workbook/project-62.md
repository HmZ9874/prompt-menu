<a id="start"></a>

# 62　手机 App 开发 · Mobile apps

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**做一本离线观鸟手账 · Build an offline birding log**

21 个小分区 · units　/　109 张图解卡 · illustrated cards　/　[62.01–62.21](cards-62-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　在纸上画列表、记录页、详情页。准备两条同名不同日期的观察。<br>
   Sketch list, editor and detail screens. Prepare two sightings of one species on different dates.

2. **试作 · Prototype**　在模拟器做新增、本地保存和重开。照片可选，位置先用文字。<br>
   Create, save locally and reopen in a simulator. Make photos optional and use written locations.

3. **测试 · Test**　拒绝相机权限后仍能存文字。保存中切后台，再回前台只出现一条。<br>
   Deny camera access and save text. Background during save and return to exactly one entry.

4. **交付 · Deliver**　测试安装包、支持机型与系统、数据导出样例、隐私说明和升级复测表<br>
   test build, device matrix, sample export, privacy note and upgrade retest

[Apple TestFlight · 测试分发 / Beta distribution](https://developer.apple.com/testflight/)

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想做一本离线观鸟手账。在纸上画列表、记录页、详情页。准备两条同名不同日期的观察。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build an offline birding log. Sketch list, editor and detail screens. Prepare two sightings of one species on different dates. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，在模拟器做新增、本地保存和重开。照片可选，位置先用文字。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Create, save locally and reopen in a simulator. Make photos optional and use written locations. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是移动开发工程师，请复核[试作与原始记录]。拒绝相机权限后仍能存文字。保存中切后台，再回前台只出现一条。再考虑一个变化——相机拒绝授权，相同鸟名出现两次。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括测试安装包、支持机型与系统、数据导出样例、隐私说明和升级复测表。

Act as a mobile developer. Review [prototype and raw notes]. Deny camera access and save text. Background during save and return to exactly one entry. Add a stress case — Camera denied and the bird name appears twice. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review test build, device matrix, sample export, privacy note and upgrade retest.

**专业判断 · Professional reasoning**　鸟名标识物种，记录号标识一次观察。混用两者会合并真实观察或重复写入。

A species can appear in many observations. Conflating species and record IDs loses sightings or duplicates retries.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　相机拒绝授权，相同鸟名出现两次 · Camera denied and the bird name appears twice

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

A01、A02 两条观察都可用纯文本保存。重试保存 A02 后总数仍为 2。

Save A01 and A02 as text. Retry A02 and count two entries.

**为什么 · Why**　鸟名标识物种，记录号标识一次观察。混用两者会合并真实观察或重复写入。 · A species can appear in many observations. Conflating species and record IDs loses sightings or duplicates retries.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [斯坦福大学 CS193p · Stanford CS193p](https://cs193p.sites.stanford.edu/)
- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

SwiftUI 课程把界面与应用状态联系起来。借用单元测试方法，在进入后台、被中断和重新打开三处检查同一份记录。

Connect SwiftUI state design to unit testing. Follow one record into the background, through an interruption and back into the foreground.

**[P62](PROJECT-RESEARCH.md#p62)** · [MobileDev-Bench: A Benchmark for Issue Resolution in Mobile Application Development](https://arxiv.org/abs/2603.24946) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arXiv.2603.24946)

MobileDev-Bench 将移动端问题与可执行测试配对。为一次故障保留一个复现输入和修复前后结果，测试覆盖不到的设备仍需实机验证。

MobileDev-Bench pairs mobile issues with executable tests. Keep an input and before-and-after results for a defect. Uncovered devices still require field checks.

**对读 · Compare**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[62.01 移动用户与情境 · Mobile contexts](#s01) · [62.02 原生与跨平台 · Native and cross-platform](#s02) · [62.03 首版范围 · First release scope](#s03) · [62.04 页面流程 · Screen flow](#s04) · [62.05 移动导航 · Navigation](#s05) · [62.06 屏幕与触控 · Screen and touch](#s06) · [62.07 组件和设计系统 · Components](#s07) · [62.08 开发环境与依赖 · Build environment](#s08) · [62.09 应用生命周期 · App lifecycle](#s09) · [62.10 记录模型 · Record model](#s10) · [62.11 编辑与校验 · Input and validation](#s11) · [62.12 设备能力与许可 · Device features and consent](#s12) · [62.13 数据持久化 · Persistence](#s13) · [62.14 网络与同步 · Network and sync](#s14) · [62.15 登录与通知 · Sign-in and alerts](#s15) · [62.16 本地化与无障碍 · Localization and access](#s16) · [62.17 电量与性能 · Battery and performance](#s17) · [62.18 单元与用户测试 · Automated and user tests](#s18) · [62.19 故障定位 · Crash triage](#s19) · [62.20 测试包与上架准备 · Beta and submission](#s20) · [62.21 升级、迁移与支持 · Upgrades and support](#s21)

<a id="s01"></a>

### 62.01　移动用户与情境 · Mobile contexts

**作业 · Evidence**　野外记录情境图 · field-use sketch

用“用户故事”完成野外记录情境图，再用“绕行方案”指出一处需要复查的决定。

Use user story to produce this evidence — field-use sketch. Use workaround to flag one decision for review.

[用户故事 · User story](cards-62-1.md#05-10)　·　[问题访谈 · Problem interview](cards-62-1.md#o13-1)　·　[待办任务 · Jobs to be done](cards-62-1.md#o13-33)　·　[绕行方案 · Workaround](cards-62-1.md#o13-37)

<a id="s02"></a>

### 62.02　原生与跨平台 · Native and cross-platform

**作业 · Evidence**　设备覆盖表 · device coverage

用“原生应用”完成设备覆盖表，再用“技术选型”指出一处需要复查的决定。

Use native app to produce this evidence — device coverage. Use technology selection to flag one decision for review.

[原生应用 · Native app](cards-62-1.md#t62-01)　·　[跨平台框架 · Cross-platform framework](cards-62-1.md#t62-02)　·　[技术选型 · Technology selection](cards-62-1.md#40-01)

<a id="s03"></a>

### 62.03　首版范围 · First release scope

**作业 · Evidence**　首版取舍清单 · release scope

用“纵向切片”完成首版取舍清单，再用“路线图”指出一处需要复查的决定。

Use vertical slice to produce this evidence — release scope. Use roadmap to flag one decision for review.

[纵向切片 · Vertical slice](cards-62-1.md#o16-4)　·　[范围裁剪 · Scope reduction](cards-62-1.md#o16-11)　·　[最小可行产品 · Minimum viable product · MVP](cards-62-1.md#o16-21)　·　[验收标准 · Acceptance criteria](cards-62-1.md#05-09)　·　[路线图 · Roadmap](cards-62-1.md#05-12)

<a id="s04"></a>

### 62.04　页面流程 · Screen flow

**作业 · Evidence**　三屏线框图 · three screens

用“信息架构”完成三屏线框图，再用“线框图”指出一处需要复查的决定。

Use information architecture to produce this evidence — three screens. Use wireframe to flag one decision for review.

[信息架构 · Information architecture](cards-62-1.md#x37-1a)　·　[用户旅程图 · User journey map](cards-62-1.md#x37-2a)　·　[关键用户路径 · Critical user journey](cards-62-1.md#37-03)　·　[线框图 · Wireframe](cards-62-1.md#x37-3b)

<a id="s05"></a>

### 62.05　移动导航 · Navigation

**作业 · Evidence**　通知直达和返回路径 · entry and back path

用“深层链接”完成通知直达和返回路径，再用“可发现性”指出一处需要复查的决定。

Use deep link to produce this evidence — entry and back path. Use discoverability to flag one decision for review.

[深层链接 · Deep link](cards-62-1.md#t62-03)　·　[底部标签栏 · Bottom tab bar](cards-62-1.md#37-05)　·　[新手引导 · Onboarding tour](cards-62-1.md#x37-8b)　·　[可发现性 · Discoverability](cards-62-1.md#o16-36)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 62.06　屏幕与触控 · Screen and touch

**作业 · Evidence**　触控边界图 · tap boundaries

用“安全区域”完成触控边界图，再用“触控目标”指出一处需要复查的决定。

Use safe area to produce this evidence — tap boundaries. Use touch target to flag one decision for review.

[安全区域 · Safe area](cards-62-1.md#t62-04)　·　[断点策略 · Breakpoint strategy](cards-62-1.md#37-09)　·　[对比度阈值 · Contrast threshold](cards-62-1.md#37-11)　·　[焦点顺序 · Focus order](cards-62-1.md#56-05)　·　[触控目标 · Touch target](cards-62-1.md#56-10)

<a id="s07"></a>

### 62.07　组件和设计系统 · Components

**作业 · Evidence**　保存按钮状态表 · save states

用“组件变体”完成保存按钮状态表，再用“缓动曲线”指出一处需要复查的决定。

Use component variant to produce this evidence — save states. Use easing curve to flag one decision for review.

[组件变体 · Component variant](cards-62-1.md#37-10)　·　[过渡时长 · Transition duration](cards-62-1.md#37-12)　·　[设计令牌 · Design token](cards-62-1.md#t61-21)　·　[缓动曲线 · Easing curve](cards-62-1.md#16-10)

<a id="s08"></a>

### 62.08　开发环境与依赖 · Build environment

**作业 · Evidence**　可复现构建记录 · build record

用“运行时依赖”完成可复现构建记录，再用“模块未找到”指出一处需要复查的决定。

Use runtime dependency to produce this evidence — build record. Use moduleNotFoundError to flag one decision for review.

[运行时依赖 · Runtime dependency](cards-62-1.md#06-06)　·　[依赖锁定 · Dependency lock](cards-62-1.md#40-11)　·　[运行环境 · Runtime environment](cards-62-1.md#o17-1)　·　[模块未找到 · ModuleNotFoundError](cards-62-1.md#o17-51)

<a id="s09"></a>

### 62.09　应用生命周期 · App lifecycle

**作业 · Evidence**　中断与恢复时间线 · interruption trace

用“生命周期钩子”完成中断与恢复时间线，再用“资源释放”指出一处需要复查的决定。

Use lifecycle hook to produce this evidence — interruption trace. Use resource cleanup to flag one decision for review.

[生命周期钩子 · Lifecycle hook](cards-62-1.md#06-05)　·　[内存状态 · In-memory state](cards-62-1.md#o16-25)　·　[状态机 · State machine](cards-62-1.md#o16-64)　·　[生命周期 · Lifecycle](cards-62-1.md#o17-18)　·　[资源释放 · Resource cleanup](cards-62-1.md#o17-32)

<a id="s10"></a>

### 62.10　记录模型 · Record model

**作业 · Evidence**　两条同名观察样本 · two same-name sightings

用“数据模型”完成两条同名观察样本，再用“外键约束”指出一处需要复查的决定。

Use data model to produce this evidence — two same-name sightings. Use foreign key constraint to flag one decision for review.

[数据模型 · Data model](cards-62-1.md#o16-45)　·　[唯一标识符 · Unique identifier](cards-62-1.md#o16-46)　·　[数组 · Array](cards-62-1.md#o16-47)　·　[对象 · Object](cards-62-1.md#o16-48)　·　[映射表 · Map](cards-62-1.md#o16-49)　·　[集合 · Set](cards-62-1.md#o16-50)　·　[不可变更新 · Immutable update](cards-62-1.md#o16-51)　·　[派生状态 · Derived state](cards-62-1.md#o16-52)　·　[序列化 · Serialization](cards-62-1.md#o16-53)　·　[反序列化 · Deserialization](cards-62-1.md#o16-54)　·　[外键约束 · Foreign key constraint](cards-62-1.md#06-08)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 62.11　编辑与校验 · Input and validation

**作业 · Evidence**　空输入反馈 · empty input feedback

用“内联校验”完成空输入反馈，再用“内联校验”指出一处需要复查的决定。

Use inline validation to produce this evidence — empty input feedback. Use inline validation to flag one decision for review.

[内联校验 · Inline validation](cards-62-1.md#x37-6a)　·　[提交后校验 · Post-submission validation](cards-62-1.md#x37-6b)　·　[输入规范化 · Input normalization](cards-62-1.md#o16-2)　·　[可撤销操作 · Undoable action](cards-62-1.md#o16-9)　·　[空值校验 · Missing input validation](cards-62-1.md#o16-19)　·　[空白字符 · Whitespace](cards-62-1.md#o16-22)　·　[内联校验 · Inline validation](cards-62-1.md#o16-41)

<a id="s12"></a>

### 62.12　设备能力与许可 · Device features and consent

**作业 · Evidence**　拒绝相机后的界面 · denial fallback

用“最小权限原则”完成拒绝相机后的界面，再用“替代文字”指出一处需要复查的决定。

Use least privilege to produce this evidence — denial fallback. Use alt text to flag one decision for review.

[最小权限原则 · Least privilege](cards-62-1.md#06-07)　·　[数据最小化 · Data minimization](cards-62-1.md#40-12)　·　[降级方案 · Graceful degradation](cards-62-1.md#o16-16)　·　[替代文字 · Alt text](cards-62-1.md#56-01)

<a id="s13"></a>

### 62.13　数据持久化 · Persistence

**作业 · Evidence**　断网重开记录 · offline reopen trace

用“离线优先”完成断网重开记录，再用“向后兼容”指出一处需要复查的决定。

Use offline first to produce this evidence — offline reopen trace. Use backward compatibility to flag one decision for review.

[离线优先 · Offline first](cards-62-1.md#t62-05)　·　[本地持久化 · Local persistence](cards-62-1.md#o16-15)　·　[原子写入 · Atomic write](cards-62-1.md#06-10)　·　[向后兼容 · Backward compatibility](cards-62-1.md#06-17)

<a id="s14"></a>

### 62.14　网络与同步 · Network and sync

**作业 · Evidence**　冲突副本去向 · conflict record

用“冲突解决”完成冲突副本去向，再用“连接状态”指出一处需要复查的决定。

Use conflict resolution to produce this evidence — conflict record. Use connection status to flag one decision for review.

[冲突解决 · Conflict resolution](cards-62-1.md#t62-06)　·　[幂等性 · Idempotency](cards-62-1.md#06-04)　·　[契约测试 · Contract test](cards-62-1.md#06-14)　·　[异步任务 · Async task](cards-62-1.md#o16-59)　·　[异步结果对象 · Promise](cards-62-1.md#o16-60)　·　[异步等待 · Async/await](cards-62-1.md#o16-61)　·　[竞态条件 · Race condition](cards-62-1.md#o16-62)　·　[请求序号 · Request sequence number](cards-62-1.md#o16-63)　·　[连接状态 · Connection status](cards-62-1.md#40-14)

<a id="s15"></a>

### 62.15　登录与通知 · Sign-in and alerts

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C564　推送通知与打扰控制 · Notification preference service](prompts/cases-03.md#c564)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-03.md#c564)

> 给[消息清单]区分即时、摘要和静默，写跨时区免打扰及退出文案。
>
> Classify [alerts] as instant, digest or silent and write quiet-hour and opt-out copy.

**作业 · Evidence**　通知撤回测试 · opt-out test

用“推送通知”完成通知撤回测试，再用“授权”指出一处需要复查的决定。

Use push notification to produce this evidence — opt-out test. Use authorization to flag one decision for review.

[推送通知 · Push notification](cards-62-1.md#t62-07)　·　[会话 · Session](cards-62-1.md#t61-25)　·　[身份验证 · Authentication](cards-62-1.md#x40-2a)　·　[授权 · Authorization](cards-62-1.md#x40-2b)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 62.16　本地化与无障碍 · Localization and access

**作业 · Evidence**　英文大字体截屏 · large-text screenshot

用“国际化”完成英文大字体截屏，再用“触控目标”指出一处需要复查的决定。

Use internationalisation to produce this evidence — large-text screenshot. Use touch target to flag one decision for review.

[国际化 · Internationalisation](cards-62-1.md#t61-29)　·　[本地化 · Localization](cards-62-1.md#25-10)　·　[替代文字 · Alt text](cards-62-1.md#56-01)　·　[焦点顺序 · Focus order](cards-62-1.md#56-05)　·　[对比度 · Contrast ratio](cards-62-1.md#56-07)　·　[标签结构 · Tagged structure](cards-62-1.md#56-08)　·　[短句改写 · Short sentence rewrite](cards-62-1.md#56-09)　·　[触控目标 · Touch target](cards-62-1.md#56-10)

<a id="s17"></a>

### 62.17　电量与性能 · Battery and performance

**作业 · Evidence**　待机资源记录 · idle resource log

用“时间复杂度”完成待机资源记录，再用“资源释放”指出一处需要复查的决定。

Use time complexity to produce this evidence — idle resource log. Use resource cleanup to flag one decision for review.

[时间复杂度 · Time complexity](cards-62-1.md#06-02)　·　[节流 · Throttle](cards-62-1.md#x06-3b)　·　[空间复杂度 · Space complexity](cards-62-1.md#o16-72)　·　[资源释放 · Resource cleanup](cards-62-1.md#o17-32)

<a id="s18"></a>

### 62.18　单元与用户测试 · Automated and user tests

**作业 · Evidence**　重复保存测试用例 · duplicate-save test

用“测试用例”完成重复保存测试用例，再用“任务完成率”指出一处需要复查的决定。

Use test case to produce this evidence — duplicate-save test. Use task success rate to flag one decision for review.

[测试用例 · Test case](cards-62-1.md#o16-27)　·　[单元测试 · Unit test](cards-62-1.md#o16-66)　·　[集成测试 · Integration test](cards-62-1.md#o16-67)　·　[端到端测试 · End-to-end test](cards-62-1.md#o16-68)　·　[测试替身 · Test double](cards-62-1.md#o16-69)　·　[任务完成率 · Task success rate](cards-62-1.md#37-13)

<a id="s19"></a>

### 62.19　故障定位 · Crash triage

**作业 · Evidence**　崩溃复现脚本 · crash reproduction

用“崩溃报告”完成崩溃复现脚本，再用“偶发失败”指出一处需要复查的决定。

Use crash report to produce this evidence — crash reproduction. Use flaky test to flag one decision for review.

[崩溃报告 · Crash report](cards-62-1.md#t62-09)　·　[实际行为 · Actual behavior](cards-62-1.md#o17-4)　·　[调用栈 · Call stack](cards-62-1.md#o17-5)　·　[最小可复现示例 · Minimal reproducible example · MRE](cards-62-1.md#o17-6)　·　[回归测试 · Regression testing](cards-62-1.md#o17-9)　·　[复现步骤 · Steps to reproduce](cards-62-1.md#o17-10)　·　[堆栈回溯 · Traceback](cards-62-1.md#o17-12)　·　[结构化日志 · Structured logging](cards-62-1.md#o17-62)　·　[偶发失败 · Flaky test](cards-62-1.md#o17-68)

<a id="s20"></a>

### 62.20　测试包与上架准备 · Beta and submission

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C563　应用商店多地区发行 · Multi-market app release](prompts/cases-03.md#c563)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-03.md#c563)

> 按[地区要求]改写商店页，标出版本差异、不能承诺的功能和撤回条件。
>
> Localize a listing against [regional requirements]. Flag unsupported claims and withdrawal conditions.

**[C769　应用商店搜索与下载转化 · App store optimization](prompts/cases-18.md#c769)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-18.md#c769)

> 从[搜索词]区分下载意图和误点，写两版只改标题的商店页。
>
> Separate intent from accidental clicks in [queries] and vary listing titles only.

**作业 · Evidence**　测试版说明 · beta notes

用“应用签名”完成测试版说明，再用“验收标准”指出一处需要复查的决定。

Use app signing to produce this evidence — beta notes. Use acceptance criteria to flag one decision for review.

[应用签名 · App signing](cards-62-1.md#t62-08)　·　[语义化版本 · Semantic versioning](cards-62-1.md#06-13)　·　[变更日志 · Changelog](cards-62-1.md#05-14)　·　[验收标准 · Acceptance criteria](cards-62-1.md#21-12)

[↑ 菜单 · Menu](#menu)

<a id="s21"></a>

### 62.21　升级、迁移与支持 · Upgrades and support

**作业 · Evidence**　跨版本数据核对 · upgrade reconciliation

用“数据迁移”完成跨版本数据核对，再用“升级路径”指出一处需要复查的决定。

Use schema migration to produce this evidence — upgrade reconciliation. Use escalation path to flag one decision for review.

[数据迁移 · Schema migration](cards-62-1.md#t61-24)　·　[迁移窗口 · Migration window](cards-62-1.md#05-17)　·　[向后兼容 · Backward compatibility](cards-62-1.md#06-17)　·　[回滚 · Rollback](cards-62-1.md#o17-27)　·　[工单优先级 · Ticket priority](cards-62-1.md#33-11)　·　[升级路径 · Escalation path](cards-62-1.md#33-12)

## 交付前 · Before handover

请另一人只看交付包，重做“相机拒绝授权，相同鸟名出现两次”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Camera denied and the bird name appears twice”. Record observations, unresolved risks, owners and next review date.

[61　网站搭建 · Website building](project-61.md) · [63　微信小程序开发 · WeChat mini programs](project-63.md)　·　[总目录 · Projects](PROJECTS.md)
