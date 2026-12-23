<a id="start"></a>

# 64　桌面软件开发 · Desktop software

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**实现可预览的批量文件改名器 · Build a batch rename previewer**

17 个小分区 · units　/　82 张图解卡 · illustrated cards　/　[64.01–64.17](cards-64-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　复制三份测试文件到临时目录，包含中文和同名不同后缀。<br>
   Place three dummy files in a scratch folder with Unicode and differing suffixes.

2. **试作 · Prototype**　先生成旧名到新名的映射，只对副本执行。提供进度和取消。<br>
   Preview the name mapping. Operate only on copies with progress and cancel controls.

3. **测试 · Test**　让两个结果重名，冲突项必须停下。中断后按日志还原副本并逐项核对。<br>
   Force a collision and stop affected items. Interrupt, restore the copies from the log and compare.

4. **交付 · Deliver**　安装与卸载说明、签名状态、样例包、兼容性表和恢复步骤<br>
   install and uninstall notes, signing status, sample bundle, compatibility and recovery steps

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想实现可预览的批量文件改名器。复制三份测试文件到临时目录，包含中文和同名不同后缀。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build a batch rename previewer. Place three dummy files in a scratch folder with Unicode and differing suffixes. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，先生成旧名到新名的映射，只对副本执行。提供进度和取消。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Preview the name mapping. Operate only on copies with progress and cancel controls. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是桌面应用工程师，请复核[试作与原始记录]。让两个结果重名，冲突项必须停下。中断后按日志还原副本并逐项核对。再考虑一个变化——两张副本都将改名为 01.jpg。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括安装与卸载说明、签名状态、样例包、兼容性表和恢复步骤。

Act as a desktop engineer. Review [prototype and raw notes]. Force a collision and stop affected items. Interrupt, restore the copies from the log and compare. Add a stress case — Two copies target 01.jpg. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review install and uninstall notes, signing status, sample bundle, compatibility and recovery steps.

**专业判断 · Professional reasoning**　只在写入时检查会让结果受执行顺序影响。先核对整张映射表才能发现批内冲突。

Write-time checks make results order-dependent. A complete map exposes within-batch collisions.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　两张副本都将改名为 01.jpg · Two copies target 01.jpg

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

预览列出两个来源并暂停两项。取消后原文件名逐一可见。

List both sources and pause both. Cancelling preserves each original name.

**为什么 · Why**　只在写入时检查会让结果受执行顺序影响。先核对整张映射表才能发现批内冲突。 · Write-time checks make results order-dependent. A complete map exposes within-batch collisions.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [麻省理工学院 6.031 图形界面 · MIT 6.031 GUI reading](https://web.mit.edu/6.031/www/sp21/ts/classes/25-graphical-user-interfaces/)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)
- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把事件监听与函数测试放在同一条时间线上。将“打开文件”拆为用户动作、后台任务和界面反馈，单测通过后仍要试取消。

Pair event listeners with function tests. Split opening a file into action, background work and feedback. Exercise cancellation even after unit tests pass.

**[P64](PROJECT-RESEARCH.md#p64)** · [ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2612.33947)

ProgramBench Pro 从完整界面工作流评价应用。录下一次打开、修改、另存和重开，比对实际文件。可见窗口相似并不证明格式兼容。

ProgramBench Pro evaluates full GUI workflows. Trace opening, editing, saving a copy and reopening. Compare files since window similarity cannot establish compatibility.

**对读 · Compare**　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[64.01 使用场景与系统要求 · Use case and requirements](#s01) · [64.02 本地目录与路径 · Local paths](#s02) · [64.03 文件选择和拖放 · Selection and drop](#s03) · [64.04 窗口、菜单与快捷键 · Windows, menus and shortcuts](#s04) · [64.05 命名规则 · Naming rules](#s05) · [64.06 批量预览 · Batch preview](#s06) · [64.07 文件操作与撤销 · File changes and undo](#s07) · [64.08 进度、线程与取消 · Progress and cancellation](#s08) · [64.09 本地偏好设置 · Preferences](#s09) · [64.10 错误提示与找回 · Error recovery](#s10) · [64.11 跨平台验证 · Portability](#s11) · [64.12 内存与耗时 · Memory and time](#s12) · [64.13 日志和复现 · Logging and reproduction](#s13) · [64.14 自动化测试 · Automated tests](#s14) · [64.15 打包、签名与卸载 · Packaging and removal](#s15) · [64.16 兼容升级 · Updates and compatibility](#s16) · [64.17 交付与故障支持 · Delivery and support](#s17)

<a id="s01"></a>

### 64.01　使用场景与系统要求 · Use case and requirements

**作业 · Evidence**　系统支持表 · support matrix

用“验收标准”完成系统支持表，再用“运行环境”指出一处需要复查的决定。

Use acceptance criteria to produce this evidence — support matrix. Use runtime environment to flag one decision for review.

[验收标准 · Acceptance criteria](cards-64-1.md#05-09)　·　[用户故事 · User story](cards-64-1.md#05-10)　·　[技术选型 · Technology selection](cards-64-1.md#40-01)　·　[运行环境 · Runtime environment](cards-64-1.md#o17-1)

<a id="s02"></a>

### 64.02　本地目录与路径 · Local paths

**作业 · Evidence**　路径与扩展名样例 · path fixtures

用“路径解析”完成路径与扩展名样例，再用“文件编码”指出一处需要复查的决定。

Use path resolution to produce this evidence — path fixtures. Use file encoding to flag one decision for review.

[路径解析 · Path resolution](cards-64-1.md#o17-13)　·　[文件扩展名 · File extension](cards-64-1.md#o17-14)　·　[工作目录 · Working directory](cards-64-1.md#o17-17)　·　[相对路径 · Relative path](cards-64-1.md#o17-23)　·　[绝对路径 · Absolute path](cards-64-1.md#o17-24)　·　[路径拼接 · Path joining](cards-64-1.md#o17-29)　·　[文件编码 · File encoding](cards-64-1.md#o17-30)

<a id="s03"></a>

### 64.03　文件选择和拖放 · Selection and drop

**作业 · Evidence**　取消选择状态 · cancelled selection

用“文件选择器”完成取消选择状态，再用“事件委托”指出一处需要复查的决定。

Use file picker to produce this evidence — cancelled selection. Use event delegation to flag one decision for review.

[文件选择器 · File picker](cards-64-1.md#t64-01)　·　[事件驱动 · Event-driven design](cards-64-1.md#o16-30)　·　[事件冒泡 · Event bubbling](cards-64-1.md#o16-55)　·　[事件委托 · Event delegation](cards-64-1.md#o16-56)

<a id="s04"></a>

### 64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts

**作业 · Evidence**　无鼠标操作序列 · keyboard sequence

用“操作优先级”完成无鼠标操作序列，再用“焦点顺序”指出一处需要复查的决定。

Use action priority to produce this evidence — keyboard sequence. Use focus order to flag one decision for review.

[操作优先级 · Action priority](cards-64-1.md#37-07)　·　[微文案 · Microcopy](cards-64-1.md#x37-8a)　·　[可发现性 · Discoverability](cards-64-1.md#o16-36)　·　[焦点管理 · Focus management](cards-64-1.md#o16-37)　·　[焦点指示器 · Focus indicator](cards-64-1.md#o16-38)　·　[可访问名称 · Accessible name](cards-64-1.md#o16-39)　·　[焦点顺序 · Focus order](cards-64-1.md#56-05)

<a id="s05"></a>

### 64.05　命名规则 · Naming rules

**作业 · Evidence**　重名判定表 · collision table

用“文件名冲突”完成重名判定表，再用“空白字符”指出一处需要复查的决定。

Use name collision to produce this evidence — collision table. Use whitespace to flag one decision for review.

[文件名冲突 · Name collision](cards-64-1.md#t64-02)　·　[输入规范化 · Input normalization](cards-64-1.md#o16-2)　·　[换行符 · Line ending](cards-64-1.md#o16-5)　·　[分隔符 · Delimiter](cards-64-1.md#o16-12)　·　[前导零填充 · Zero padding](cards-64-1.md#o16-14)　·　[空白字符 · Whitespace](cards-64-1.md#o16-22)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 64.06　批量预览 · Batch preview

**作业 · Evidence**　更名前后对照表 · rename preview

用“空跑”完成更名前后对照表，再用“批处理”指出一处需要复查的决定。

Use dry run to produce this evidence — rename preview. Use batch processing to flag one decision for review.

[空跑 · Dry run](cards-64-1.md#t87-03)　·　[只读控件 · Read-only control](cards-64-1.md#o16-26)　·　[批处理 · Batch processing](cards-64-1.md#x11-3a)

<a id="s07"></a>

### 64.07　文件操作与撤销 · File changes and undo

**作业 · Evidence**　可撤回操作序列 · reversible actions

用“操作日志”完成可撤回操作序列，再用“回滚”指出一处需要复查的决定。

Use operation journal to produce this evidence — reversible actions. Use rollback to flag one decision for review.

[操作日志 · Operation journal](cards-64-1.md#t64-04)　·　[原子写入 · Atomic write](cards-64-1.md#06-10)　·　[可撤销操作 · Undoable action](cards-64-1.md#o16-9)　·　[回滚 · Rollback](cards-64-1.md#o17-27)

<a id="s08"></a>

### 64.08　进度、线程与取消 · Progress and cancellation

**作业 · Evidence**　中途取消时序图 · cancellation timeline

用“后台工作线程”完成中途取消时序图，再用“资源释放”指出一处需要复查的决定。

Use worker thread to produce this evidence — cancellation timeline. Use resource cleanup to flag one decision for review.

[后台工作线程 · Worker thread](cards-64-1.md#t64-03)　·　[异步任务 · Async task](cards-64-1.md#o16-59)　·　[竞态条件 · Race condition](cards-64-1.md#o16-62)　·　[资源释放 · Resource cleanup](cards-64-1.md#o17-32)

<a id="s09"></a>

### 64.09　本地偏好设置 · Preferences

**作业 · Evidence**　重启后的选项值 · reopened preferences

用“本地持久化”完成重启后的选项值，再用“向后兼容”指出一处需要复查的决定。

Use local persistence to produce this evidence — reopened preferences. Use backward compatibility to flag one decision for review.

[本地持久化 · Local persistence](cards-64-1.md#o16-15)　·　[数据模型 · Data model](cards-64-1.md#o16-45)　·　[序列化 · Serialization](cards-64-1.md#o16-53)　·　[反序列化 · Deserialization](cards-64-1.md#o16-54)　·　[向后兼容 · Backward compatibility](cards-64-1.md#06-17)

<a id="s10"></a>

### 64.10　错误提示与找回 · Error recovery

**作业 · Evidence**　每类错误的恢复入口 · recovery per error

用“错误消息”完成每类错误的恢复入口，再用“操作日志”指出一处需要复查的决定。

Use error message to produce this evidence — recovery per error. Use operation journal to flag one decision for review.

[错误消息 · Error message](cards-64-1.md#o17-21)　·　[异常处理 · Exception handling](cards-64-1.md#o17-25)　·　[文件未找到 · FileNotFoundError](cards-64-1.md#o17-44)　·　[目录误作文件 · IsADirectoryError](cards-64-1.md#o17-45)　·　[非目录错误 · NotADirectoryError](cards-64-1.md#o17-46)　·　[权限错误 · PermissionError](cards-64-1.md#o17-47)　·　[解码错误 · UnicodeDecodeError](cards-64-1.md#o17-48)　·　[编码错误 · UnicodeEncodeError](cards-64-1.md#o17-49)　·　[操作日志 · Operation journal](cards-64-1.md#t64-04)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 64.11　跨平台验证 · Portability

**作业 · Evidence**　双系统文件名样本 · cross-system filenames

用“运行时依赖”完成双系统文件名样本，再用“差分测试”指出一处需要复查的决定。

Use runtime dependency to produce this evidence — cross-system filenames. Use differential testing to flag one decision for review.

[运行时依赖 · Runtime dependency](cards-64-1.md#06-06)　·　[断点策略 · Breakpoint strategy](cards-64-1.md#37-09)　·　[文件编码 · File encoding](cards-64-1.md#o17-30)　·　[差分测试 · Differential testing](cards-64-1.md#o17-64)

<a id="s12"></a>

### 64.12　内存与耗时 · Memory and time

**作业 · Evidence**　小批与大批耗时 · batch timings

用“时间复杂度”完成小批与大批耗时，再用“监视表达式”指出一处需要复查的决定。

Use time complexity to produce this evidence — batch timings. Use watch expression to flag one decision for review.

[时间复杂度 · Time complexity](cards-64-1.md#06-02)　·　[空间复杂度 · Space complexity](cards-64-1.md#o16-72)　·　[资源释放 · Resource cleanup](cards-64-1.md#o17-32)　·　[监视表达式 · Watch expression](cards-64-1.md#o17-60)

<a id="s13"></a>

### 64.13　日志和复现 · Logging and reproduction

**作业 · Evidence**　最小失败目录 · minimal failing folder

用“实际行为”完成最小失败目录，再用“根因分析”指出一处需要复查的决定。

Use actual behavior to produce this evidence — minimal failing folder. Use root cause analysis to flag one decision for review.

[实际行为 · Actual behavior](cards-64-1.md#o17-4)　·　[调用栈 · Call stack](cards-64-1.md#o17-5)　·　[最小可复现示例 · Minimal reproducible example · MRE](cards-64-1.md#o17-6)　·　[回归测试 · Regression testing](cards-64-1.md#o17-9)　·　[复现步骤 · Steps to reproduce](cards-64-1.md#o17-10)　·　[日志级别 · Log level](cards-64-1.md#o17-61)　·　[结构化日志 · Structured logging](cards-64-1.md#o17-62)　·　[根因分析 · Root cause analysis](cards-64-1.md#o17-75)

<a id="s14"></a>

### 64.14　自动化测试 · Automated tests

**作业 · Evidence**　临时目录回归测试 · fixture test

用“边界条件”完成临时目录回归测试，再用“清理阶段”指出一处需要复查的决定。

Use edge case to produce this evidence — fixture test. Use teardown to flag one decision for review.

[边界条件 · Edge case](cards-64-1.md#06-12)　·　[单元测试 · Unit test](cards-64-1.md#o16-66)　·　[集成测试 · Integration test](cards-64-1.md#o16-67)　·　[端到端测试 · End-to-end test](cards-64-1.md#o16-68)　·　[测试替身 · Test double](cards-64-1.md#o16-69)　·　[测试夹具 · Test fixture](cards-64-1.md#o17-26)　·　[清理阶段 · Teardown](cards-64-1.md#o17-71)

<a id="s15"></a>

### 64.15　打包、签名与卸载 · Packaging and removal

**作业 · Evidence**　安装与卸载核对表 · install and removal checks

用“安装包”完成安装与卸载核对表，再用“构建产物”指出一处需要复查的决定。

Use installer to produce this evidence — install and removal checks. Use build artifact to flag one decision for review.

[安装包 · Installer](cards-64-1.md#t64-05)　·　[应用签名 · App signing](cards-64-1.md#t62-08)　·　[构建产物 · Build artifact](cards-64-1.md#t61-39)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 64.16　兼容升级 · Updates and compatibility

**作业 · Evidence**　旧版配置兼容表 · legacy settings test

用“自动更新”完成旧版配置兼容表，再用“变更日志”指出一处需要复查的决定。

Use automatic update to produce this evidence — legacy settings test. Use changelog to flag one decision for review.

[自动更新 · Automatic update](cards-64-1.md#t64-06)　·　[语义化版本 · Semantic versioning](cards-64-1.md#06-13)　·　[向后兼容 · Backward compatibility](cards-64-1.md#06-17)　·　[变更日志 · Changelog](cards-64-1.md#05-14)

<a id="s17"></a>

### 64.17　交付与故障支持 · Delivery and support

**作业 · Evidence**　故障交接单 · support ticket

用“验收标准”完成故障交接单，再用“回滚”指出一处需要复查的决定。

Use acceptance criteria to produce this evidence — support ticket. Use rollback to flag one decision for review.

[验收标准 · Acceptance criteria](cards-64-1.md#21-12)　·　[工单优先级 · Ticket priority](cards-64-1.md#33-11)　·　[升级路径 · Escalation path](cards-64-1.md#33-12)　·　[回滚 · Rollback](cards-64-1.md#o17-27)

## 交付前 · Before handover

请另一人只看交付包，重做“两张副本都将改名为 01.jpg”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Two copies target 01.jpg”. Record observations, unresolved risks, owners and next review date.

[63　微信小程序开发 · WeChat mini programs](project-63.md) · [65　AI 应用与智能体开发 · AI apps and agents](project-65.md)　·　[总目录 · Projects](PROJECTS.md)
