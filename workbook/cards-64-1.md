# 64　桌面软件开发 · Desktop software　·　1/1

[64　桌面软件开发 · Desktop software](project-64.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p64)

**图解分册 · Illustrated volumes**　[64.01–64.17](cards-64-1.md)

实现可预览的批量文件改名器 · Build a batch rename previewer

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[64.01 使用场景与系统要求 · Use case and requirements](#64-01) · [64.02 本地目录与路径 · Local paths](#64-02) · [64.03 文件选择和拖放 · Selection and drop](#64-03) · [64.04 窗口、菜单与快捷键 · Windows, menus and shortcuts](#64-04) · [64.05 命名规则 · Naming rules](#64-05) · [64.06 批量预览 · Batch preview](#64-06) · [64.07 文件操作与撤销 · File changes and undo](#64-07) · [64.08 进度、线程与取消 · Progress and cancellation](#64-08) · [64.09 本地偏好设置 · Preferences](#64-09) · [64.10 错误提示与找回 · Error recovery](#64-10) · [64.11 跨平台验证 · Portability](#64-11) · [64.12 内存与耗时 · Memory and time](#64-12) · [64.13 日志和复现 · Logging and reproduction](#64-13) · [64.14 自动化测试 · Automated tests](#64-14) · [64.15 打包、签名与卸载 · Packaging and removal](#64-15) · [64.16 兼容升级 · Updates and compatibility](#64-16) · [64.17 交付与故障支持 · Delivery and support](#64-17)

<a id="64-01"></a>

## 64.01　使用场景与系统要求 · Use case and requirements

**本节交付 · Deliverable**　系统支持表 · support matrix

[验收标准 · Acceptance criteria](#05-09) · [用户故事 · User story](#05-10) · [技术选型 · Technology selection](#40-01) · [运行环境 · Runtime environment](#o17-1)

<a id="05-09"></a>

### 验收标准 · Acceptance criteria

[64.01　使用场景与系统要求 · Use case and requirements](project-64.md#s01)　·　`05.09`

功能完成与否的可测试判定条件。<br>
Testable pass-fail conditions for a feature.

![验收标准 · Acceptance criteria](figures/05-09.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“使用场景与系统要求”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Build a batch rename previewer. Show acceptance criteria in a small example for use case and requirements. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出系统支持表，标出验收标准的依据。原练习是“用导出订单举例，写明字段、权限、空数据时的行为与验收步骤”。写出迁移到使用场景与系统要求时必须改动的一个假设。

Use [my inputs] to produce this evidence — support matrix. Mark an example of acceptance criteria. Compare with the reference exercise “Use an order export to specify fields, permissions, behavior with no data and acceptance steps”. Which assumption changes for use case and requirements?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的系统支持表]。按“功能完成与否的可测试判定条件”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support matrix] for acceptance criteria. Apply this definition — Testable pass-fail conditions for a feature. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊描述会让开发与测试各说各话。列出字段、权限、空数据和失败时的反馈。边界条件能把一句需求变成可验收行为。

Vague wording causes dev and QA to disagree. Define fields, permissions, empty data and failure states to make a request testable.

[↑ 64.01](#64-01) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-10"></a>

### 用户故事 · User story

[64.01　使用场景与系统要求 · Use case and requirements](project-64.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“使用场景与系统要求”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Build a batch rename previewer. Show user story in a small example for use case and requirements. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出系统支持表，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到使用场景与系统要求时必须改动的一个假设。

Use [my inputs] to produce this evidence — support matrix. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for use case and requirements?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的系统支持表]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support matrix] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 64.01](#64-01) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-01"></a>

### 技术选型 · Technology selection

[64.01　使用场景与系统要求 · Use case and requirements](project-64.md#s01)　·　`40.01`

为某项功能选定具体产品或服务。<br>
Choosing a concrete product or service for a function.

![技术选型 · Technology selection](figures/40-01.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“使用场景与系统要求”这一步，用一个小例子说明技术选型。指出我能在成品中找到的线索。

Build a batch rename previewer. Show technology selection in a small example for use case and requirements. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出系统支持表，标出技术选型的依据。原练习是“在方案文档中写明所选服务及替代理由”。写出迁移到使用场景与系统要求时必须改动的一个假设。

Use [my inputs] to produce this evidence — support matrix. Mark an example of technology selection. Compare with the reference exercise “Record the chosen service and why alternatives were rejected”. Which assumption changes for use case and requirements?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的系统支持表]。按“为某项功能选定具体产品或服务”判断技术选型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support matrix] for technology selection. Apply this definition — Choosing a concrete product or service for a function. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有依据的选型会在迁移时暴露隐性限制。

Unjustified choices surface hidden limits during migration.

[↑ 64.01](#64-01) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-1"></a>

### 运行环境 · Runtime environment

[64.01　使用场景与系统要求 · Use case and requirements](project-64.md#s01)　·　`o17.1`

程序实际使用的解释器、依赖和启动设置。<br>
Interpreter, dependencies and settings actually in use.

![运行环境 · Runtime environment](../06-编程与数据/17-报错排查/figures/17-01.png)

图例练习 · Illustration exercise<br>
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。 处理启动时找不到模块。先对照启动方式和解释器位置，不直接重装。<br>
Local expense script diagnosis. Practice script reading fictional expenses from copies. Leave originals alone. Investigate missing module at startup. Compare launch method and interpreter before reinstalling.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“使用场景与系统要求”这一步，用一个小例子说明运行环境。指出我能在成品中找到的线索。

Build a batch rename previewer. Show runtime environment in a small example for use case and requirements. Name a clue I can find in the result.

**中阶 · Intermediate**　把“程序实际使用的解释器、依赖和启动设置”用在[我的系统支持表]里。给出运用运行环境之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my support matrix] — Interpreter, dependencies and settings actually in use. Show before and after versions for runtime environment. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的系统支持表]。按“程序实际使用的解释器、依赖和启动设置”判断运行环境是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support matrix] for runtime environment. Apply this definition — Interpreter, dependencies and settings actually in use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编辑器和终端可能使用不同环境。可证伪的检查能减少盲改。

In the illustrated case — Editor and terminal may use different environments. Falsifiable checks prevent blind edits.

[↑ 64.01](#64-01) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-02"></a>

## 64.02　本地目录与路径 · Local paths

**本节交付 · Deliverable**　路径与扩展名样例 · path fixtures

[路径解析 · Path resolution](#o17-13) · [文件扩展名 · File extension](#o17-14) · [工作目录 · Working directory](#o17-17) · [相对路径 · Relative path](#o17-23) · [绝对路径 · Absolute path](#o17-24) · [路径拼接 · Path joining](#o17-29) · [文件编码 · File encoding](#o17-30)

<a id="o17-13"></a>

### 路径解析 · Path resolution

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.13`

按基准目录等规则确定实际目标。<br>
Determine the actual target from a path and its base.

![路径解析 · Path resolution](../06-编程与数据/17-报错排查/figures/17-13.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 在 demo 目录运行 python3 run.py， 再回上层运行 python3 demo/run.py。 按以下新条件处理 如果上级目录也有同名文件，成功运行能证明读对了吗？ 在两个临时目录中使用不同虚构标记，列出预期来源。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — Run python3 run.py in demo, then python3 demo/run.py from its parent. Apply this change — What if both directories contain a data.csv? Use distinct dummy markers in temporary folders and predict the source.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明路径解析。指出我能在成品中找到的线索。

Build a batch rename previewer. Show path resolution in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按基准目录等规则确定实际目标”用在[我的路径与扩展名样例]里。给出运用路径解析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — Determine the actual target from a path and its base. Show before and after versions for path resolution. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“按基准目录等规则确定实际目标”判断路径解析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for path resolution. Apply this definition — Determine the actual target from a path and its base. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同名文件会让读错数据的程序也正常退出。不同的样本标记能证明本次真正使用了哪一份。

In the illustrated case — Identically named files can hide a wrong read behind a successful exit. Distinct markers identify the actual source.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-14"></a>

### 文件扩展名 · File extension

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.14`

文件名末尾常用于标识格式的部分。<br>
A filename suffix often indicating format.

![文件扩展名 · File extension](../06-编程与数据/17-报错排查/figures/17-14.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 当前目录为项目根时，相对路径指向根目录的 data.csv， 脚本旁则在 demo 内。 按以下新条件处理 若两个候选位置完全相同，接下来检查文件名的哪处差异？ 核对大小写、完整扩展名和文件类型，不读取真实内容。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — From the project root, the relative path points to its data.csv. The script's neighbor is inside demo. Apply this change — What if both paths coincide? Check case, full extension and file type without reading actual contents.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明文件扩展名。指出我能在成品中找到的线索。

Build a batch rename previewer. Show file extension in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文件名末尾常用于标识格式的部分”用在[我的路径与扩展名样例]里。给出运用文件扩展名之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — A filename suffix often indicating format. Show before and after versions for file extension. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“文件名末尾常用于标识格式的部分”判断文件扩展名是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for file extension. Apply this definition — A filename suffix often indicating format. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两个路径解析到同一点，就无法用启动目录解释差异。完整名称与对象类型比界面显示名更有用。

In the illustrated case — If both paths resolve to one target, the working directory cannot explain the difference. Inspect the full name and object type.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-17"></a>

### 工作目录 · Working directory

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.17`

进程解释许多相对路径时的起点。<br>
The process location used to resolve many relative paths.

![工作目录 · Working directory](../06-编程与数据/17-报错排查/figures/17-17.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 “待执行两处启动测试”比“已全面修复”更准确。 按以下新条件处理 如果只有编辑器内验证通过，记录里还要留哪项？ 给交接清单补运行目录、命令和未验证终端用例。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — “Both launch tests pending” is more accurate than “fully fixed.” Apply this change — What if only the editor run passed? Add working folder, command and unverified terminal cases to the handoff.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明工作目录。指出我能在成品中找到的线索。

Build a batch rename previewer. Show working directory in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“进程解释许多相对路径时的起点”用在[我的路径与扩展名样例]里。给出运用工作目录之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — The process location used to resolve many relative paths. Show before and after versions for working directory. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“进程解释许多相对路径时的起点”判断工作目录是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for working directory. Apply this definition — The process location used to resolve many relative paths. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编辑器能单独指定工作目录，可能遮住原故障。按原启动方式复测才知道问题是否真正解除。

In the illustrated case — An editor may set its own working directory and hide the failure. Recheck the original launch procedure before closing the issue.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-23"></a>

### 相对路径 · Relative path

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.23`

需结合基准目录才能解释的路径。<br>
A path interpreted from a base directory.

![相对路径 · Relative path](../06-编程与数据/17-报错排查/figures/17-23.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 解释相对于哪里。对比从项目与上级目录启动的查找位置。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Identify the reference directory. Compare lookups from project and parent directories.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明相对路径。指出我能在成品中找到的线索。

Build a batch rename previewer. Show relative path in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“需结合基准目录才能解释的路径”用在[我的路径与扩展名样例]里。给出运用相对路径之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — A path interpreted from a base directory. Show before and after versions for relative path. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“需结合基准目录才能解释的路径”判断相对路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for relative path. Apply this definition — A path interpreted from a base directory. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 启动位置会改变相对查找基准。

In the illustrated case — Launch location changes relative lookup.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-24"></a>

### 绝对路径 · Absolute path

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.24`

从文件系统根位置指定的完整路径。<br>
A complete path starting from a filesystem root.

![绝对路径 · Absolute path](../06-编程与数据/17-报错排查/figures/17-24.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 展示完整查找位置。示例用脚本位置拼路径，避免写死个人目录。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Show the full lookup path. Build from the script location without hardcoding a home directory.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明绝对路径。指出我能在成品中找到的线索。

Build a batch rename previewer. Show absolute path in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从文件系统根位置指定的完整路径”用在[我的路径与扩展名样例]里。给出运用绝对路径之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — A complete path starting from a filesystem root. Show before and after versions for absolute path. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“从文件系统根位置指定的完整路径”判断绝对路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for absolute path. Apply this definition — A complete path starting from a filesystem root. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 绝对路径可用于诊断，固定电脑路径难迁移。

In the illustrated case — A full diagnostic path helps while machine-specific constants limit portability.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-29"></a>

### 路径拼接 · Path joining

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.29`

按目录层级组合文件位置。<br>
Combining directory and file components.

![路径拼接 · Path joining](../06-编程与数据/17-报错排查/figures/17-29.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 用路径对象组装位置。 从Path(__file__).resolve().parent依次接data和文件名。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Join path components. Join data and the filename to Path(__file__).resolve().parent.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明路径拼接。指出我能在成品中找到的线索。

Build a batch rename previewer. Show path joining in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按目录层级组合文件位置”用在[我的路径与扩展名样例]里。给出运用路径拼接之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — Combining directory and file components. Show before and after versions for path joining. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“按目录层级组合文件位置”判断路径拼接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for path joining. Apply this definition — Combining directory and file components. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 按组件组合能减少分隔符错误。

In the illustrated case — Component joins reduce separator mistakes.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-30"></a>

### 文件编码 · File encoding

[64.02　本地目录与路径 · Local paths](project-64.md#s02)　·　`o17.30`

文本字符与存储字节之间的对应规则。<br>
A mapping between text and bytes.

![文件编码 · File encoding](../06-编程与数据/17-报错排查/figures/17-30.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 指定示例文本编码。读写样例统一用UTF-8，区分解码错与路径错。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Set the fixture encoding. Use UTF-8 for fixture I/O and separate decoding errors from lookup failures.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地目录与路径”这一步，用一个小例子说明文件编码。指出我能在成品中找到的线索。

Build a batch rename previewer. Show file encoding in a small example for local paths. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文本字符与存储字节之间的对应规则”用在[我的路径与扩展名样例]里。给出运用文件编码之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my path fixtures] — A mapping between text and bytes. Show before and after versions for file encoding. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的路径与扩展名样例]。按“文本字符与存储字节之间的对应规则”判断文件编码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my path fixtures] for file encoding. Apply this definition — A mapping between text and bytes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 文件找到后才会暴露内容解码问题。

In the illustrated case — Decoding can fail after lookup succeeds.

[↑ 64.02](#64-02) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-03"></a>

## 64.03　文件选择和拖放 · Selection and drop

**本节交付 · Deliverable**　取消选择状态 · cancelled selection

[文件选择器 · File picker](#t64-01) · [事件驱动 · Event-driven design](#o16-30) · [事件冒泡 · Event bubbling](#o16-55) · [事件委托 · Event delegation](#o16-56)

<a id="t64-01"></a>

### 文件选择器 · File picker

[64.03　文件选择和拖放 · Selection and drop](project-64.md#s03)　·　`T64.01`

让用户选择本次允许处理的文件。<br>
Choose which files the operation may use.

![文件选择器 · File picker](figures/px-64-01.png)

选择 → 预览 → 确认 · Pick → Review → Confirm

**初阶 · Beginner**　实现可预览的批量文件改名器。用“选择 → 预览 → 确认”演示文件选择器，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show file picker with “Pick → Review → Confirm”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件选择和拖放，把“选择 → 预览 → 确认”换成[我的材料]里的例子。保留文件选择器的关键关系，做出取消选择状态并标一处可能失败的地方。

For selection and drop, adapt “Pick → Review → Confirm” to [my material]. Show how file picker works in the new case. Produce this evidence — cancelled selection. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的取消选择状态]中的文件选择器。已知“取消时应保持原列表不动”。取消第二次选择，检查首次预览有无被清空。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review file picker in [my cancelled selection]. Use this criterion — Cancel should retain the original list. Cancel a second selection and inspect the original preview. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　取消时应保持原列表不动。

Cancel should retain the original list.

[↑ 64.03](#64-03) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-30"></a>

### 事件驱动 · Event-driven design

[64.03　文件选择和拖放 · Selection and drop](project-64.md#s03)　·　`o16.30`

由点击等事件触发相应处理。<br>
Handling work in response to events such as clicks.

![事件驱动 · Event-driven design](../06-编程与数据/16-小工具开发/figures/16-30.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 绑定分组动作。只初始化一次处理器，让按键提交也走同一路径。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Connect the grouping action. Bind once and route keyboard submission through the same path.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件选择和拖放”这一步，用一个小例子说明事件驱动。指出我能在成品中找到的线索。

Build a batch rename previewer. Show event-driven design in a small example for selection and drop. Name a clue I can find in the result.

**中阶 · Intermediate**　把“由点击等事件触发相应处理”用在[我的取消选择状态]里。给出运用事件驱动之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancelled selection] — Handling work in response to events such as clicks. Show before and after versions for event-driven design. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的取消选择状态]。按“由点击等事件触发相应处理”判断事件驱动是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancelled selection] for event-driven design. Apply this definition — Handling work in response to events such as clicks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两条独立路径容易产生不同结果。

In the illustrated case — Independent paths can drift apart.

[↑ 64.03](#64-03) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-55"></a>

### 事件冒泡 · Event bubbling

[64.03　文件选择和拖放 · Selection and drop](project-64.md#s03)　·　`o16.55`

事件由目标沿祖先传播。<br>
Event travels up ancestors.

![事件冒泡 · Event bubbling](../06-编程与数据/16-小工具开发/figures/16-55.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件冒泡」，记录点击经过的层级。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event bubbling”. Trace a click path. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件选择和拖放”这一步，用一个小例子说明事件冒泡。指出我能在成品中找到的线索。

Build a batch rename previewer. Show event bubbling in a small example for selection and drop. Name a clue I can find in the result.

**中阶 · Intermediate**　把“事件由目标沿祖先传播”用在[我的取消选择状态]里。给出运用事件冒泡之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancelled selection] — Event travels up ancestors. Show before and after versions for event bubbling. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的取消选择状态]。按“事件由目标沿祖先传播”判断事件冒泡是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancelled selection] for event bubbling. Apply this definition — Event travels up ancestors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 嵌套可能重复响应。

In the illustrated case — Nested handlers can repeat work.

[↑ 64.03](#64-03) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-56"></a>

### 事件委托 · Event delegation

[64.03　文件选择和拖放 · Selection and drop](project-64.md#s03)　·　`o16.56`

父级统一处理后代事件。<br>
Ancestor handles descendant events.

![事件委托 · Event delegation](../06-编程与数据/16-小工具开发/figures/16-56.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件委托」，在列表监听新增行。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event delegation”. Handle new rows at list level. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件选择和拖放”这一步，用一个小例子说明事件委托。指出我能在成品中找到的线索。

Build a batch rename previewer. Show event delegation in a small example for selection and drop. Name a clue I can find in the result.

**中阶 · Intermediate**　把“父级统一处理后代事件”用在[我的取消选择状态]里。给出运用事件委托之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancelled selection] — Ancestor handles descendant events. Show before and after versions for event delegation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的取消选择状态]。按“父级统一处理后代事件”判断事件委托是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancelled selection] for event delegation. Apply this definition — Ancestor handles descendant events. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 动态行无需逐个绑定。

In the illustrated case — Dynamic rows share handling.

[↑ 64.03](#64-03) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-04"></a>

## 64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts

**本节交付 · Deliverable**　无鼠标操作序列 · keyboard sequence

[操作优先级 · Action priority](#37-07) · [微文案 · Microcopy](#x37-8a) · [可发现性 · Discoverability](#o16-36) · [焦点管理 · Focus management](#o16-37) · [焦点指示器 · Focus indicator](#o16-38) · [可访问名称 · Accessible name](#o16-39) · [焦点顺序 · Focus order](#56-05)

<a id="37-07"></a>

### 操作优先级 · Action priority

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`37.07`

把高频高影响按钮放在最显眼位置。<br>
Place high-frequency high-impact buttons in the most visible spot.

![操作优先级 · Action priority](figures/37-07.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明操作优先级。指出我能在成品中找到的线索。

Build a batch rename previewer. Show action priority in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无鼠标操作序列，标出操作优先级的依据。原练习是“把批量导出放在表格工具栏左侧”。写出迁移到窗口、菜单与快捷键时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard sequence. Mark an example of action priority. Compare with the reference exercise “Put bulk export on the left side of the table toolbar”. Which assumption changes for windows, menus and shortcuts?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“把高频高影响按钮放在最显眼位置”判断操作优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for action priority. Apply this definition — Place high-frequency high-impact buttons in the most visible spot. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把删除放最前容易误触清空数据。

Leading with delete invites accidental mass removal.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8a"></a>

### 微文案 · Microcopy

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`x37-8a`

按钮提示等短文本的措辞。<br>
Wording of short texts like buttons and hints.

![微文案 · Microcopy](figures/x37-8a.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。以窗口、菜单与快捷键为例，用两句话对比“微文案 / 新手引导”。哪一处体现微文案？

Build a batch rename previewer. Contrast “Microcopy / Onboarding tour” in windows, menus and shortcuts in two sentences. Point to microcopy.

**中阶 · Intermediate**　为窗口、菜单与快捷键做一份无鼠标操作序列。把[我的材料]按“微文案 / 新手引导”分列，标出需要同时考虑两者的地方。

Produce this evidence for windows, menus and shortcuts — keyboard sequence. Sort [my material] under “Microcopy / Onboarding tour”. Flag a decision that needs both.

**高阶 · Advanced**　作为桌面应用工程师复核[我的无鼠标操作序列]。如果把“微文案 / 新手引导”混用，哪项判断会变？用一个边界例、一项可观察证据解释微文案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence]. Which decision changes if “Microcopy / Onboarding tour” are confused? Give a borderline case, an observable test for microcopy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　微文案 / 新手引导。局部文字解释眼前动作，完整引导还要安排顺序。

Microcopy / Onboarding tour. Local copy explains one action while onboarding sequences several.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-36"></a>

### 可发现性 · Discoverability

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`o16.36`

功能能否被找到。<br>
Ease of finding a control.

![可发现性 · Discoverability](../06-编程与数据/16-小工具开发/figures/16-36.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可发现性」， 让筛选入口可见。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Discoverability”. Expose filters. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明可发现性。指出我能在成品中找到的线索。

Build a batch rename previewer. Show discoverability in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“功能能否被找到”用在[我的无鼠标操作序列]里。给出运用可发现性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard sequence] — Ease of finding a control. Show before and after versions for discoverability. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“功能能否被找到”判断可发现性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for discoverability. Apply this definition — Ease of finding a control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隐藏功能易被忽略。

In the illustrated case — Hidden tools go unnoticed.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-37"></a>

### 焦点管理 · Focus management

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`o16.37`

决定操作后键盘落点。<br>
Controlling keyboard focus.

![焦点管理 · Focus management](../06-编程与数据/16-小工具开发/figures/16-37.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点管理」， 完成后移向下一项。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus management”. Focus the next item. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明焦点管理。指出我能在成品中找到的线索。

Build a batch rename previewer. Show focus management in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“决定操作后键盘落点”用在[我的无鼠标操作序列]里。给出运用焦点管理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard sequence] — Controlling keyboard focus. Show before and after versions for focus management. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“决定操作后键盘落点”判断焦点管理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for focus management. Apply this definition — Controlling keyboard focus. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免焦点丢失。

In the illustrated case — Prevents focus loss.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-38"></a>

### 焦点指示器 · Focus indicator

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`o16.38`

显示键盘当前所在。<br>
Visible keyboard position.

![焦点指示器 · Focus indicator](../06-编程与数据/16-小工具开发/figures/16-38.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点指示器」， 标出按钮外框。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus indicator”. Outline focused buttons. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明焦点指示器。指出我能在成品中找到的线索。

Build a batch rename previewer. Show focus indicator in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“显示键盘当前所在”用在[我的无鼠标操作序列]里。给出运用焦点指示器之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard sequence] — Visible keyboard position. Show before and after versions for focus indicator. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“显示键盘当前所在”判断焦点指示器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for focus indicator. Apply this definition — Visible keyboard position. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便定位。

In the illustrated case — Makes navigation visible.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-39"></a>

### 可访问名称 · Accessible name

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`o16.39`

辅助技术识别控件的名称。<br>
Control name for assistive tools.

![可访问名称 · Accessible name](../06-编程与数据/16-小工具开发/figures/16-39.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可访问名称」， 为每个删除键带上任务名。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Accessible name”. Name delete buttons by task. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明可访问名称。指出我能在成品中找到的线索。

Build a batch rename previewer. Show accessible name in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术识别控件的名称”用在[我的无鼠标操作序列]里。给出运用可访问名称之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard sequence] — Control name for assistive tools. Show before and after versions for accessible name. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“辅助技术识别控件的名称”判断可访问名称是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for accessible name. Apply this definition — Control name for assistive tools. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区分同名操作。

In the illustrated case — Distinguishes repeated controls.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-05"></a>

### 焦点顺序 · Focus order

[64.04　窗口、菜单与快捷键 · Windows, menus and shortcuts](project-64.md#s04)　·　`56.05`

键盘 Tab 键的访问次序。<br>
The sequence reached by pressing Tab.

![焦点顺序 · Focus order](figures/56-05.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“窗口、菜单与快捷键”这一步，用一个小例子说明焦点顺序。指出我能在成品中找到的线索。

Build a batch rename previewer. Show focus order in a small example for windows, menus and shortcuts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出无鼠标操作序列，标出焦点顺序的依据。原练习是“调整按钮 DOM 顺序使 Tab 合理”。写出迁移到窗口、菜单与快捷键时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard sequence. Mark an example of focus order. Compare with the reference exercise “Reorder buttons so Tab follows the layout”. Which assumption changes for windows, menus and shortcuts?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的无鼠标操作序列]。按“键盘 Tab 键的访问次序”判断焦点顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my keyboard sequence] for focus order. Apply this definition — The sequence reached by pressing Tab. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳错焦点会让表单难以完成。

Wrong focus jumps make forms hard to finish.

[↑ 64.04](#64-04) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-05"></a>

## 64.05　命名规则 · Naming rules

**本节交付 · Deliverable**　重名判定表 · collision table

[文件名冲突 · Name collision](#t64-02) · [输入规范化 · Input normalization](#o16-2) · [换行符 · Line ending](#o16-5) · [分隔符 · Delimiter](#o16-12) · [前导零填充 · Zero padding](#o16-14) · [空白字符 · Whitespace](#o16-22)

<a id="t64-02"></a>

### 文件名冲突 · Name collision

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`T64.02`

多个输入指向同一输出名称。<br>
Two inputs resolve to one target name.

![文件名冲突 · Name collision](figures/px-64-02.png)

两项 → 同名 → 暂停 · A+B → X → Stop

**初阶 · Beginner**　实现可预览的批量文件改名器。用“两项 → 同名 → 暂停”演示文件名冲突，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show name collision with “A+B → X → Stop”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对命名规则，把“两项 → 同名 → 暂停”换成[我的材料]里的例子。保留文件名冲突的关键关系，做出重名判定表并标一处可能失败的地方。

For naming rules, adapt “A+B → X → Stop” to [my material]. Show how name collision works in the new case. Produce this evidence — collision table. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的重名判定表]中的文件名冲突。已知“静默覆盖会损失原有内容”。让大小写不同的两个目标名分别在两种文件系统规则下试算。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review name collision in [my collision table]. Use this criterion — Silent replacement can lose content. Test case-only name differences under both case policies. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　静默覆盖会损失原有内容。

Silent replacement can lose content.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-2"></a>

### 输入规范化 · Input normalization

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`o16.2`

按约定把等价输入整理成一致形式。<br>
Convert equivalent inputs into a consistent representation.

![输入规范化 · Input normalization](../06-编程与数据/16-小工具开发/figures/16-02.png)

图例练习 · Illustration exercise<br>
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。 按书名整理记录。明确仅去首尾空格，保留原始行顺序。<br>
Reading log utility. Offline page for title and daily reading minutes. No server storage. Group entries by title. Trim outer spaces only and retain source order.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“命名规则”这一步，用一个小例子说明输入规范化。指出我能在成品中找到的线索。

Build a batch rename previewer. Show input normalization in a small example for naming rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按约定把等价输入整理成一致形式”用在[我的重名判定表]里。给出运用输入规范化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my collision table] — Convert equivalent inputs into a consistent representation. Show before and after versions for input normalization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重名判定表]。按“按约定把等价输入整理成一致形式”判断输入规范化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my collision table] for input normalization. Apply this definition — Convert equivalent inputs into a consistent representation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 自动合并近似书名可能混书。代码生成不表示已通过测试。

In the illustrated case — Fuzzy matching may merge distinct books. Generated code has not necessarily been tested.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-5"></a>

### 换行符 · Line ending

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`o16.5`

用于标记一行结束的字符，如 LF 或 CRLF。<br>
Characters marking a line boundary, such as LF or CRLF.

![换行符 · Line ending](../06-编程与数据/16-小工具开发/figures/16-05.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 处理不同系统的换行。覆盖回车换行、空行和只有空格的行。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Handle mixed line endings. Cover CRLF, blank and whitespace-only lines.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“命名规则”这一步，用一个小例子说明换行符。指出我能在成品中找到的线索。

Build a batch rename previewer. Show line ending in a small example for naming rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用于标记一行结束的字符，如 LF 或 CRLF”用在[我的重名判定表]里。给出运用换行符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my collision table] — Characters marking a line boundary, such as LF or CRLF. Show before and after versions for line ending. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重名判定表]。按“用于标记一行结束的字符，如 LF 或 CRLF”判断换行符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my collision table] for line ending. Apply this definition — Characters marking a line boundary, such as LF or CRLF. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 空行若参与轮换会改变分组。可重复的输入让回归检查有基准。

In the illustrated case — Empty turns change assignment. Repeatable inputs provide a regression baseline.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-12"></a>

### 分隔符 · Delimiter

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`o16.12`

标出相邻字段或记录边界的字符。<br>
A character marking field or record boundaries.

![分隔符 · Delimiter](../06-编程与数据/16-小工具开发/figures/16-12.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 “ 林 小雨 ”去首尾后仍是“林 小雨”，不改成“林小雨”。 按以下新条件处理 如果名字里允许逗号，还能按逗号拆分吗？ 给一个含逗号、一个含空格的样本和逐行输出。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — “ Lin Yu ” becomes “Lin Yu,” preserving the space inside. Apply this change — Should commas start new names? Provide comma and space examples and exact row outputs.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“命名规则”这一步，用一个小例子说明分隔符。指出我能在成品中找到的线索。

Build a batch rename previewer. Show delimiter in a small example for naming rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“标出相邻字段或记录边界的字符”用在[我的重名判定表]里。给出运用分隔符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my collision table] — A character marking field or record boundaries. Show before and after versions for delimiter. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重名判定表]。按“标出相邻字段或记录边界的字符”判断分隔符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my collision table] for delimiter. Apply this definition — A character marking field or record boundaries. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一行一人的输入约定已经确定分隔符。再按逗号切一次会把同一个人的姓名拆成两条。

In the illustrated case — One person per line already defines the delimiter. A second split on commas can turn one name into two records.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-14"></a>

### 前导零填充 · Zero padding

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`o16.14`

在数字左侧补零达到最小显示宽度。<br>
Add leading zeros to reach a minimum display width.

![前导零填充 · Zero padding](../06-编程与数据/16-小工具开发/figures/16-14.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 只输入空行会得到空数组、空字符串和人数 0。 按以下新条件处理 要把编号改成三位数，哪些测试结果不应变？ 测试1、99、100和1000，明确不允许截断。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Blank lines alone yield an empty array, empty string and zero. Apply this change — What should survive a move to three-digit numbers? Test 1, 99, 100 and 1000 without truncation.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“命名规则”这一步，用一个小例子说明前导零填充。指出我能在成品中找到的线索。

Build a batch rename previewer. Show zero padding in a small example for naming rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在数字左侧补零达到最小显示宽度”用在[我的重名判定表]里。给出运用前导零填充之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my collision table] — Add leading zeros to reach a minimum display width. Show before and after versions for zero padding. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重名判定表]。按“在数字左侧补零达到最小显示宽度”判断前导零填充是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my collision table] for zero padding. Apply this definition — Add leading zeros to reach a minimum display width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 补零只改展示。用第1000项检验实现是否错误截断，也能防止产生看似相同的编号。

In the illustrated case — Padding affects display. Entry 1000 reveals truncation that could produce indistinguishable labels.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-22"></a>

### 空白字符 · Whitespace

[64.05　命名规则 · Naming rules](project-64.md#s05)　·　`o16.22`

包括空格、制表符和换行等字符。<br>
Characters such as spaces, tabs and line breaks.

![空白字符 · Whitespace](../06-编程与数据/16-小工具开发/figures/16-22.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 清理多余空格。去掉行首尾空白，保留姓名内部空格。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Clean extra spaces. Trim line ends and retain spaces inside names.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“命名规则”这一步，用一个小例子说明空白字符。指出我能在成品中找到的线索。

Build a batch rename previewer. Show whitespace in a small example for naming rules. Name a clue I can find in the result.

**中阶 · Intermediate**　把“包括空格、制表符和换行等字符”用在[我的重名判定表]里。给出运用空白字符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my collision table] — Characters such as spaces, tabs and line breaks. Show before and after versions for whitespace. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重名判定表]。按“包括空格、制表符和换行等字符”判断空白字符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my collision table] for whitespace. Apply this definition — Characters such as spaces, tabs and line breaks. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 按所有空格拆分会破坏复姓或多词姓名。

In the illustrated case — Splitting on all whitespace breaks multiword names.

[↑ 64.05](#64-05) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-06"></a>

## 64.06　批量预览 · Batch preview

**本节交付 · Deliverable**　更名前后对照表 · rename preview

[空跑 · Dry run](#t87-03) · [只读控件 · Read-only control](#o16-26) · [批处理 · Batch processing](#x11-3a)

<a id="t87-03"></a>

### 空跑 · Dry run

[64.06　批量预览 · Batch preview](project-64.md#s06)　·　`T87.03`

只预演拟发生的变化而不实际写入。<br>
Preview proposed changes without applying them.

![空跑 · Dry run](figures/px-87-03.png)

样本 → 预演 → 零写入 · Input → Preview → 0 writes

**初阶 · Beginner**　实现可预览的批量文件改名器。用“样本 → 预演 → 零写入”演示空跑，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show dry run with “Input → Preview → 0 writes”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对批量预览，把“样本 → 预演 → 零写入”换成[我的材料]里的例子。保留空跑的关键关系，做出更名前后对照表并标一处可能失败的地方。

For batch preview, adapt “Input → Preview → 0 writes” to [my material]. Show how dry run works in the new case. Produce this evidence — rename preview. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的更名前后对照表]中的空跑。已知“先看影响范围可避免批量误改”。列出将写入的文件与收件人，保持发送关闭。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review dry run in [my rename preview]. Use this criterion — Inspect scope before bulk changes. Preview output files and recipients with sending disabled. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　先看影响范围可避免批量误改。

Inspect scope before bulk changes.

[↑ 64.06](#64-06) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-26"></a>

### 只读控件 · Read-only control

[64.06　批量预览 · Batch preview](project-64.md#s06)　·　`o16.26`

允许查看内容但限制直接修改的控件。<br>
A control that displays content without direct editing.

![只读控件 · Read-only control](../06-编程与数据/16-小工具开发/figures/16-26.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 让结果可复制。用带标签的只读文本框并保留键盘选择。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Make output copyable. Use labeled read-only fields with keyboard selection.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“批量预览”这一步，用一个小例子说明只读控件。指出我能在成品中找到的线索。

Build a batch rename previewer. Show read-only control in a small example for batch preview. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许查看内容但限制直接修改的控件”用在[我的更名前后对照表]里。给出运用只读控件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my rename preview] — A control that displays content without direct editing. Show before and after versions for read-only control. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的更名前后对照表]。按“允许查看内容但限制直接修改的控件”判断只读控件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my rename preview] for read-only control. Apply this definition — A control that displays content without direct editing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只读可减少误改，同时允许选择内容。

In the illustrated case — Read-only output limits edits while allowing selection.

[↑ 64.06](#64-06) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-3a"></a>

### 批处理 · Batch processing

[64.06　批量预览 · Batch preview](project-64.md#s06)　·　`x11-3a`

一次集中处理大量同类数据。<br>
Processes many similar items together at once.

![批处理 · Batch processing](figures/x11-3a.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。以批量预览为例，用两句话对比“批处理 / 实时处理”。哪一处体现批处理？

Build a batch rename previewer. Contrast “Batch processing / Real-time processing” in batch preview in two sentences. Point to batch processing.

**中阶 · Intermediate**　为批量预览做一份更名前后对照表。把[我的材料]按“批处理 / 实时处理”分列，标出需要同时考虑两者的地方。

Produce this evidence for batch preview — rename preview. Sort [my material] under “Batch processing / Real-time processing”. Flag a decision that needs both.

**高阶 · Advanced**　作为桌面应用工程师复核[我的更名前后对照表]。如果把“批处理 / 实时处理”混用，哪项判断会变？用一个边界例、一项可观察证据解释批处理的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my rename preview]. Which decision changes if “Batch processing / Real-time processing” are confused? Give a borderline case, an observable test for batch processing and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　批处理 / 实时处理。批次大小会影响等待时间和处理开销。

Batch processing / Real-time processing. Batch size affects waiting time and overhead.

[↑ 64.06](#64-06) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-07"></a>

## 64.07　文件操作与撤销 · File changes and undo

**本节交付 · Deliverable**　可撤回操作序列 · reversible actions

[操作日志 · Operation journal](#t64-04) · [原子写入 · Atomic write](#06-10) · [可撤销操作 · Undoable action](#o16-9) · [回滚 · Rollback](#o17-27)

<a id="t64-04"></a>

### 操作日志 · Operation journal

[64.07　文件操作与撤销 · File changes and undo](project-64.md#s07)　·　`T64.04`

逐条记录已执行变更以便恢复。<br>
Record completed changes for recovery.

![操作日志 · Operation journal](figures/px-64-04.png)

旧名 → 新名 → 反向 · A → B → B→A

**初阶 · Beginner**　实现可预览的批量文件改名器。用“旧名 → 新名 → 反向”演示操作日志，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show operation journal with “A → B → B→A”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件操作与撤销，把“旧名 → 新名 → 反向”换成[我的材料]里的例子。保留操作日志的关键关系，做出可撤回操作序列并标一处可能失败的地方。

For file changes and undo, adapt “A → B → B→A” to [my material]. Show how operation journal works in the new case. Produce this evidence — reversible actions. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的可撤回操作序列]中的操作日志。已知“中断时只能撤销真正完成的项目”。按反向顺序恢复三份副本，跳过已撤销项。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review operation journal in [my reversible actions]. Use this criterion — Undo only completed operations. Restore three copies in reverse, skipping completed reversals. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　中断时只能撤销真正完成的项目。

Undo only completed operations.

[↑ 64.07](#64-07) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-10"></a>

### 原子写入 · Atomic write

[64.07　文件操作与撤销 · File changes and undo](project-64.md#s07)　·　`06.10`

先写临时文件再改名覆盖目标。<br>
Write temp file then rename over target.

![原子写入 · Atomic write](figures/06-10.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件操作与撤销”这一步，用一个小例子说明原子写入。指出我能在成品中找到的线索。

Build a batch rename previewer. Show atomic write in a small example for file changes and undo. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出可撤回操作序列，标出原子写入的依据。原练习是“在同一文件系统用临时副本验证写入内容，在沙盒中演示原子替换”。写出迁移到文件操作与撤销时必须改动的一个假设。

Use [my inputs] to produce this evidence — reversible actions. Mark an example of atomic write. Compare with the reference exercise “Verify a temporary copy on the same file system and demonstrate atomic replacement in a sandbox”. Which assumption changes for file changes and undo?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的可撤回操作序列]。按“先写临时文件再改名覆盖目标”判断原子写入是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reversible actions] for atomic write. Apply this definition — Write temp file then rename over target. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　中途崩溃留下半截文件污染下次批处理。

Crash mid-write leaves partial files corrupting next run.

[↑ 64.07](#64-07) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-9"></a>

### 可撤销操作 · Undoable action

[64.07　文件操作与撤销 · File changes and undo](project-64.md#s07)　·　`o16.9`

允许用户恢复到改动前的状态。<br>
Allow restoration of the prior state.

![可撤销操作 · Undoable action](../06-编程与数据/16-小工具开发/figures/16-09.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 处理空名单与误清空。空名单显示提示，非空清除前允许取消。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Handle empty input and accidental clear. Explain empty input and let users cancel clearing.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件操作与撤销”这一步，用一个小例子说明可撤销操作。指出我能在成品中找到的线索。

Build a batch rename previewer. Show undoable action in a small example for file changes and undo. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许用户恢复到改动前的状态”用在[我的可撤回操作序列]里。给出运用可撤销操作之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reversible actions] — Allow restoration of the prior state. Show before and after versions for undoable action. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的可撤回操作序列]。按“允许用户恢复到改动前的状态”判断可撤销操作是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reversible actions] for undoable action. Apply this definition — Allow restoration of the prior state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 取消比事后恢复更少依赖备份。可重复的输入让回归检查有基准。

In the illustrated case — Canceling avoids relying on backups. Repeatable inputs provide a regression baseline.

[↑ 64.07](#64-07) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-27"></a>

### 回滚 · Rollback

[64.07　文件操作与撤销 · File changes and undo](project-64.md#s07)　·　`o17.27`

把改动恢复到之前可用的版本或状态。<br>
Restore a prior working state or version.

![回滚 · Rollback](../06-编程与数据/17-报错排查/figures/17-27.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 写撤销修复方案。保留单处路径变更的差异，列恢复后预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Plan a rollback. Keep the isolated path diff and specify expected behavior on reversal.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“文件操作与撤销”这一步，用一个小例子说明回滚。指出我能在成品中找到的线索。

Build a batch rename previewer. Show rollback in a small example for file changes and undo. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把改动恢复到之前可用的版本或状态”用在[我的可撤回操作序列]里。给出运用回滚之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reversible actions] — Restore a prior working state or version. Show before and after versions for rollback. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的可撤回操作序列]。按“把改动恢复到之前可用的版本或状态”判断回滚是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reversible actions] for rollback. Apply this definition — Restore a prior working state or version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只回退相关代码能保护其他修改。

In the illustrated case — A narrow reversal preserves unrelated edits.

[↑ 64.07](#64-07) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-08"></a>

## 64.08　进度、线程与取消 · Progress and cancellation

**本节交付 · Deliverable**　中途取消时序图 · cancellation timeline

[后台工作线程 · Worker thread](#t64-03) · [异步任务 · Async task](#o16-59) · [竞态条件 · Race condition](#o16-62) · [资源释放 · Resource cleanup](#o17-32)

<a id="t64-03"></a>

### 后台工作线程 · Worker thread

[64.08　进度、线程与取消 · Progress and cancellation](project-64.md#s08)　·　`T64.03`

在界面线程之外处理耗时任务。<br>
Run lengthy work outside the UI thread.

![后台工作线程 · Worker thread](figures/px-64-03.png)

点击 → 后台 → 进度 · Click → Worker → Progress

**初阶 · Beginner**　实现可预览的批量文件改名器。用“点击 → 后台 → 进度”演示后台工作线程，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show worker thread with “Click → Worker → Progress”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对进度、线程与取消，把“点击 → 后台 → 进度”换成[我的材料]里的例子。保留后台工作线程的关键关系，做出中途取消时序图并标一处可能失败的地方。

For progress and cancellation, adapt “Click → Worker → Progress” to [my material]. Show how worker thread works in the new case. Produce this evidence — cancellation timeline. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的中途取消时序图]中的后台工作线程。已知“界面仍需响应取消”。批量到一半取消，核对后台停止点和主界面反馈。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review worker thread in [my cancellation timeline]. Use this criterion — Keep cancellation responsive. Cancel halfway and compare worker stop position with UI progress. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　界面仍需响应取消。

Keep cancellation responsive.

[↑ 64.08](#64-08) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-59"></a>

### 异步任务 · Async task

[64.08　进度、线程与取消 · Progress and cancellation](project-64.md#s08)　·　`o16.59`

结果稍后到达的工作。<br>
Work completing later.

![异步任务 · Async task](../06-编程与数据/16-小工具开发/figures/16-59.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async task”. Trace start and finish order. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“进度、线程与取消”这一步，用一个小例子说明异步任务。指出我能在成品中找到的线索。

Build a batch rename previewer. Show async task in a small example for progress and cancellation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果稍后到达的工作”用在[我的中途取消时序图]里。给出运用异步任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancellation timeline] — Work completing later. Show before and after versions for async task. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的中途取消时序图]。按“结果稍后到达的工作”判断异步任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancellation timeline] for async task. Apply this definition — Work completing later. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种顺序可能相反。

In the illustrated case — Orders can reverse.

[↑ 64.08](#64-08) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[64.08　进度、线程与取消 · Progress and cancellation](project-64.md#s08)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“进度、线程与取消”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Build a batch rename previewer. Show race condition in a small example for progress and cancellation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的中途取消时序图]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancellation timeline] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的中途取消时序图]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancellation timeline] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 64.08](#64-08) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-32"></a>

### 资源释放 · Resource cleanup

[64.08　进度、线程与取消 · Progress and cancellation](project-64.md#s08)　·　`o17.32`

用完后关闭文件等资源。<br>
Releasing resources such as open files after use.

![资源释放 · Resource cleanup](../06-编程与数据/17-报错排查/figures/17-32.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。确保文件关闭。 使用with打开文件，说明读取异常时如何退出。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Ensure the file closes. Use a with block and explain exit on read failure.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“进度、线程与取消”这一步，用一个小例子说明资源释放。指出我能在成品中找到的线索。

Build a batch rename previewer. Show resource cleanup in a small example for progress and cancellation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用完后关闭文件等资源”用在[我的中途取消时序图]里。给出运用资源释放之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cancellation timeline] — Releasing resources such as open files after use. Show before and after versions for resource cleanup. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的中途取消时序图]。按“用完后关闭文件等资源”判断资源释放是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cancellation timeline] for resource cleanup. Apply this definition — Releasing resources such as open files after use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 异常路径也必须结束对文件的占用。

In the illustrated case — Failure paths also need to release files.

[↑ 64.08](#64-08) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-09"></a>

## 64.09　本地偏好设置 · Preferences

**本节交付 · Deliverable**　重启后的选项值 · reopened preferences

[本地持久化 · Local persistence](#o16-15) · [数据模型 · Data model](#o16-45) · [序列化 · Serialization](#o16-53) · [反序列化 · Deserialization](#o16-54) · [向后兼容 · Backward compatibility](#06-17)

<a id="o16-15"></a>

### 本地持久化 · Local persistence

[64.09　本地偏好设置 · Preferences](project-64.md#s09)　·　`o16.15`

让数据留在设备上并跨页面刷新保存。<br>
Store data on the device across page reloads.

![本地持久化 · Local persistence](../06-编程与数据/16-小工具开发/figures/16-15.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。 按以下新条件处理 若需要刷新后恢复，必须重新说明哪项存储约定？ 对照仅内存和本地保存的清除入口、期限和说明。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — A normal clear can be undone once. A full page purge discards the undo buffer too. Apply this change — What if refreshing must restore the list? Compare memory-only and local retention with deletion controls, duration and notice.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地偏好设置”这一步，用一个小例子说明本地持久化。指出我能在成品中找到的线索。

Build a batch rename previewer. Show local persistence in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让数据留在设备上并跨页面刷新保存”用在[我的重启后的选项值]里。给出运用本地持久化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reopened preferences] — Store data on the device across page reloads. Show before and after versions for local persistence. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重启后的选项值]。按“让数据留在设备上并跨页面刷新保存”判断本地持久化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reopened preferences] for local persistence. Apply this definition — Store data on the device across page reloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

In the illustrated case — Restoration outlives the page. Users need to know who can still see the list and how to clear it.

[↑ 64.09](#64-09) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-45"></a>

### 数据模型 · Data model

[64.09　本地偏好设置 · Preferences](project-64.md#s09)　·　`o16.45`

字段及关系的约定。<br>
Field and relationship design.

![数据模型 · Data model](../06-编程与数据/16-小工具开发/figures/16-45.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数据模型」，定义一条记录。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Data model”. Specify a record. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地偏好设置”这一步，用一个小例子说明数据模型。指出我能在成品中找到的线索。

Build a batch rename previewer. Show data model in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字段及关系的约定”用在[我的重启后的选项值]里。给出运用数据模型之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reopened preferences] — Field and relationship design. Show before and after versions for data model. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重启后的选项值]。按“字段及关系的约定”判断数据模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reopened preferences] for data model. Apply this definition — Field and relationship design. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 界面和存储需一致。

In the illustrated case — UI and storage need agreement.

[↑ 64.09](#64-09) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-53"></a>

### 序列化 · Serialization

[64.09　本地偏好设置 · Preferences](project-64.md#s09)　·　`o16.53`

把数据转成可保存形式。<br>
Encoding data for storage.

![序列化 · Serialization](../06-编程与数据/16-小工具开发/figures/16-53.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「序列化」，把条目转成JSON。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Serialization”. Encode records as JSON. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地偏好设置”这一步，用一个小例子说明序列化。指出我能在成品中找到的线索。

Build a batch rename previewer. Show serialization in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数据转成可保存形式”用在[我的重启后的选项值]里。给出运用序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reopened preferences] — Encoding data for storage. Show before and after versions for serialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重启后的选项值]。按“把数据转成可保存形式”判断序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reopened preferences] for serialization. Apply this definition — Encoding data for storage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对象需跨存储边界。

In the illustrated case — Objects cross storage boundaries.

[↑ 64.09](#64-09) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-54"></a>

### 反序列化 · Deserialization

[64.09　本地偏好设置 · Preferences](project-64.md#s09)　·　`o16.54`

从保存形式还原数据。<br>
Rebuilding saved data.

![反序列化 · Deserialization](../06-编程与数据/16-小工具开发/figures/16-54.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Deserialization”. Check fields after parsing. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地偏好设置”这一步，用一个小例子说明反序列化。指出我能在成品中找到的线索。

Build a batch rename previewer. Show deserialization in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从保存形式还原数据”用在[我的重启后的选项值]里。给出运用反序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reopened preferences] — Rebuilding saved data. Show before and after versions for deserialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重启后的选项值]。按“从保存形式还原数据”判断反序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reopened preferences] for deserialization. Apply this definition — Rebuilding saved data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 语法正确也可能缺项。

In the illustrated case — Valid syntax can lack fields.

[↑ 64.09](#64-09) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-17"></a>

### 向后兼容 · Backward compatibility

[64.09　本地偏好设置 · Preferences](project-64.md#s09)　·　`06.17`

新版本仍能正确解析旧格式数据。<br>
New version still parses old-format data correctly.

![向后兼容 · Backward compatibility](figures/06-17.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“本地偏好设置”这一步，用一个小例子说明向后兼容。指出我能在成品中找到的线索。

Build a batch rename previewer. Show backward compatibility in a small example for preferences. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重启后的选项值，标出向后兼容的依据。原练习是“升级前备份旧配置并跑一遍旧数据导入”。写出迁移到本地偏好设置时必须改动的一个假设。

Use [my inputs] to produce this evidence — reopened preferences. Mark an example of backward compatibility. Compare with the reference exercise “Backup old config and rerun legacy data import before upgrade”. Which assumption changes for preferences?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的重启后的选项值]。按“新版本仍能正确解析旧格式数据”判断向后兼容是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my reopened preferences] for backward compatibility. Apply this definition — New version still parses old-format data correctly. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接覆盖旧文件会让历史报表无法复现。

Overwriting old files makes historical reports unreproducible.

[↑ 64.09](#64-09) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-10"></a>

## 64.10　错误提示与找回 · Error recovery

**本节交付 · Deliverable**　每类错误的恢复入口 · recovery per error

[错误消息 · Error message](#o17-21) · [异常处理 · Exception handling](#o17-25) · [文件未找到 · FileNotFoundError](#o17-44) · [目录误作文件 · IsADirectoryError](#o17-45) · [非目录错误 · NotADirectoryError](#o17-46) · [权限错误 · PermissionError](#o17-47) · [解码错误 · UnicodeDecodeError](#o17-48) · [编码错误 · UnicodeEncodeError](#o17-49)

<a id="o17-21"></a>

### 错误消息 · Error message

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.21`

程序对失败情况给出的可见说明。<br>
A program's visible description of a failure.

![错误消息 · Error message](../06-编程与数据/17-报错排查/figures/17-21.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。解释异常含义。 区分哪个路径没找到和为何没找到。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Explain the error. Separate the missing path from the reason.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明错误消息。指出我能在成品中找到的线索。

Build a batch rename previewer. Show error message in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“程序对失败情况给出的可见说明”用在[我的每类错误的恢复入口]里。给出运用错误消息之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — A program's visible description of a failure. Show before and after versions for error message. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“程序对失败情况给出的可见说明”判断错误消息是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for error message. Apply this definition — A program's visible description of a failure. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 错误类别本身不能确定文件是否被删除。

In the illustrated case — An exception type cannot establish deletion.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-25"></a>

### 异常处理 · Exception handling

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.25`

发生异常后报告、恢复或中止的逻辑。<br>
Logic for reporting, recovering or stopping after exceptions.

![异常处理 · Exception handling](../06-编程与数据/17-报错排查/figures/17-25.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。加上缺失提示。 仅捕获目标异常，补充候选路径再抛出。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Add a missing-file hint. Catch only the relevant exception and re-raise with path context.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明异常处理。指出我能在成品中找到的线索。

Build a batch rename previewer. Show exception handling in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“发生异常后报告、恢复或中止的逻辑”用在[我的每类错误的恢复入口]里。给出运用异常处理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — Logic for reporting, recovering or stopping after exceptions. Show before and after versions for exception handling. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“发生异常后报告、恢复或中止的逻辑”判断异常处理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for exception handling. Apply this definition — Logic for reporting, recovering or stopping after exceptions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 吞掉异常会把读失败伪装成空名单。

In the illustrated case — Swallowing errors turns failure into an apparently empty list.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-44"></a>

### 文件未找到 · FileNotFoundError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.44`

请求的文件或目录不存在。<br>
Path component cannot be found.

![文件未找到 · FileNotFoundError](../06-编程与数据/17-报错排查/figures/17-44.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 FileNotFoundError（文件未找到）。 查名单路径，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate FileNotFoundError. Check roster path. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明文件未找到。指出我能在成品中找到的线索。

Build a batch rename previewer. Show fileNotFoundError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“请求的文件或目录不存在”用在[我的每类错误的恢复入口]里。给出运用文件未找到之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — Path component cannot be found. Show before and after versions for fileNotFoundError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“请求的文件或目录不存在”判断文件未找到是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for fileNotFoundError. Apply this definition — Path component cannot be found. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 起点会改变查找。

In the illustrated case — Base path matters.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-45"></a>

### 目录误作文件 · IsADirectoryError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.45`

对目录执行文件操作。<br>
File operation on directory.

![目录误作文件 · IsADirectoryError](../06-编程与数据/17-报错排查/figures/17-45.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 IsADirectoryError（目录误作文件）。 比较目录和文件名，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate IsADirectoryError. Compare file and directory. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明目录误作文件。指出我能在成品中找到的线索。

Build a batch rename previewer. Show isADirectoryError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“对目录执行文件操作”用在[我的每类错误的恢复入口]里。给出运用目录误作文件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — File operation on directory. Show before and after versions for isADirectoryError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“对目录执行文件操作”判断目录误作文件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for isADirectoryError. Apply this definition — File operation on directory. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 存在也可能类型错。

In the illustrated case — Existence is insufficient.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-46"></a>

### 非目录错误 · NotADirectoryError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.46`

路径中应为目录的部分是文件。<br>
File where directory required.

![非目录错误 · NotADirectoryError](../06-编程与数据/17-报错排查/figures/17-46.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 NotADirectoryError（非目录错误）。 检查路径中间层，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate NotADirectoryError. Inspect intermediate components. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明非目录错误。指出我能在成品中找到的线索。

Build a batch rename previewer. Show notADirectoryError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“路径中应为目录的部分是文件”用在[我的每类错误的恢复入口]里。给出运用非目录错误之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — File where directory required. Show before and after versions for notADirectoryError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“路径中应为目录的部分是文件”判断非目录错误是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for notADirectoryError. Apply this definition — File where directory required. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 末端名称可能没错。

In the illustrated case — Final filename may be fine.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-47"></a>

### 权限错误 · PermissionError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.47`

系统拒绝操作。<br>
Operation denied.

![权限错误 · PermissionError](../06-编程与数据/17-报错排查/figures/17-47.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 PermissionError（权限错误）。 用模拟异常测试提示是否易懂，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate PermissionError. Simulate denial for error copy. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明权限错误。指出我能在成品中找到的线索。

Build a batch rename previewer. Show permissionError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“系统拒绝操作”用在[我的每类错误的恢复入口]里。给出运用权限错误之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — Operation denied. Show before and after versions for permissionError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“系统拒绝操作”判断权限错误是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for permissionError. Apply this definition — Operation denied. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无需更改系统权限。

In the illustrated case — No permission change is necessary.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-48"></a>

### 解码错误 · UnicodeDecodeError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.48`

字节不能按指定编码读取。<br>
Bytes invalid for selected decoding.

![解码错误 · UnicodeDecodeError](../06-编程与数据/17-报错排查/figures/17-48.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 UnicodeDecodeError（解码错误）。 用样本字节复现，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate UnicodeDecodeError. Reproduce with sample bytes. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明解码错误。指出我能在成品中找到的线索。

Build a batch rename previewer. Show unicodeDecodeError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“字节不能按指定编码读取”用在[我的每类错误的恢复入口]里。给出运用解码错误之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — Bytes invalid for selected decoding. Show before and after versions for unicodeDecodeError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“字节不能按指定编码读取”判断解码错误是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for unicodeDecodeError. Apply this definition — Bytes invalid for selected decoding. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 盲目忽略会丢字。

In the illustrated case — Ignoring errors loses text.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-49"></a>

### 编码错误 · UnicodeEncodeError

[64.10　错误提示与找回 · Error recovery](project-64.md#s10)　·　`o17.49`

目标编码无法表示字符。<br>
Character unavailable in encoding.

![编码错误 · UnicodeEncodeError](../06-编程与数据/17-报错排查/figures/17-49.png)

图例练习 · Illustration exercise<br>
在临时目录用Python 3整理本地练习名单，示例数据为小林、 空行和数字3。演示 UnicodeEncodeError（编码错误）。 用ASCII保存中文示例，标出触发位置和当时的状态。<br>
Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3. Illustrate UnicodeEncodeError. Encode a Chinese name as ASCII. Point out the line that triggers it.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“错误提示与找回”这一步，用一个小例子说明编码错误。指出我能在成品中找到的线索。

Build a batch rename previewer. Show unicodeEncodeError in a small example for error recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“目标编码无法表示字符”用在[我的每类错误的恢复入口]里。给出运用编码错误之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my recovery per error] — Character unavailable in encoding. Show before and after versions for unicodeEncodeError. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的每类错误的恢复入口]。按“目标编码无法表示字符”判断编码错误是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my recovery per error] for unicodeEncodeError. Apply this definition — Character unavailable in encoding. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区分读入与写出。

In the illustrated case — Separates reading from writing.

[↑ 64.10](#64-10) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-11"></a>

## 64.11　跨平台验证 · Portability

**本节交付 · Deliverable**　双系统文件名样本 · cross-system filenames

[运行时依赖 · Runtime dependency](#06-06) · [断点策略 · Breakpoint strategy](#37-09) · [差分测试 · Differential testing](#o17-64)

<a id="06-06"></a>

### 运行时依赖 · Runtime dependency

[64.11　跨平台验证 · Portability](project-64.md#s11)　·　`06.06`

程序启动或工作时需要的外部组件。<br>
An external component required while an application runs.

![运行时依赖 · Runtime dependency](figures/06-06.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“跨平台验证”这一步，用一个小例子说明运行时依赖。指出我能在成品中找到的线索。

Build a batch rename previewer. Show runtime dependency in a small example for portability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出双系统文件名样本，标出运行时依赖的依据。原练习是“列出每个目标系统所需的运行库和资源，设计干净环境启动测试”。写出迁移到跨平台验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — cross-system filenames. Mark an example of runtime dependency. Compare with the reference exercise “List runtimes and assets per platform and design a clean-environment launch test”. Which assumption changes for portability?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的双系统文件名样本]。按“程序启动或工作时需要的外部组件”判断运行时依赖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cross-system filenames] for runtime dependency. Apply this definition — An external component required while an application runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　开发机上已有的组件可能让漏打包的问题暂时不出现。

Preinstalled components can hide packaging omissions.

[↑ 64.11](#64-11) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-09"></a>

### 断点策略 · Breakpoint strategy

[64.11　跨平台验证 · Portability](project-64.md#s11)　·　`37.09`

依据内容重排而非设备宽度调整布局。<br>
Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy](figures/37-09.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“跨平台验证”这一步，用一个小例子说明断点策略。指出我能在成品中找到的线索。

Build a batch rename previewer. Show breakpoint strategy in a small example for portability. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出双系统文件名样本，标出断点策略的依据。原练习是“测量各模块最小可读宽度再设断点”。写出迁移到跨平台验证时必须改动的一个假设。

Use [my inputs] to produce this evidence — cross-system filenames. Mark an example of breakpoint strategy. Compare with the reference exercise “Measure minimum readable width of each module before setting breakpoints”. Which assumption changes for portability?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的双系统文件名样本]。按“依据内容重排而非设备宽度调整布局”判断断点策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cross-system filenames] for breakpoint strategy. Apply this definition — Rearrange content based on its needs rather than device width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬手机平板桌面三档会浪费空间。

Copying phone tablet desktop tiers wastes space.

[↑ 64.11](#64-11) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-64"></a>

### 差分测试 · Differential testing

[64.11　跨平台验证 · Portability](project-64.md#s11)　·　`o17.64`

比较两实现同输入输出。<br>
Compare implementations on shared input.

![差分测试 · Differential testing](../06-编程与数据/17-报错排查/figures/17-64.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「差分测试」，对比旧版结果。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Differential testing”. Compare older implementation. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“跨平台验证”这一步，用一个小例子说明差分测试。指出我能在成品中找到的线索。

Build a batch rename previewer. Show differential testing in a small example for portability. Name a clue I can find in the result.

**中阶 · Intermediate**　把“比较两实现同输入输出”用在[我的双系统文件名样本]里。给出运用差分测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cross-system filenames] — Compare implementations on shared input. Show before and after versions for differential testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的双系统文件名样本]。按“比较两实现同输入输出”判断差分测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my cross-system filenames] for differential testing. Apply this definition — Compare implementations on shared input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 差异仍需规格裁决。

In the illustrated case — Differences need adjudication.

[↑ 64.11](#64-11) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-12"></a>

## 64.12　内存与耗时 · Memory and time

**本节交付 · Deliverable**　小批与大批耗时 · batch timings

[时间复杂度 · Time complexity](#06-02) · [空间复杂度 · Space complexity](#o16-72) · [监视表达式 · Watch expression](#o17-60)

<a id="06-02"></a>

### 时间复杂度 · Time complexity

[64.12　内存与耗时 · Memory and time](project-64.md#s12)　·　`06.02`

输入规模增长时运行步数的增长趋势。<br>
How operation count grows with input size.

![时间复杂度 · Time complexity](figures/06-02.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“内存与耗时”这一步，用一个小例子说明时间复杂度。指出我能在成品中找到的线索。

Build a batch rename previewer. Show time complexity in a small example for memory and time. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出小批与大批耗时，标出时间复杂度的依据。原练习是“分别统计输入翻倍后两种实现的主要操作次数，解释增长阶”。写出迁移到内存与耗时时必须改动的一个假设。

Use [my inputs] to produce this evidence — batch timings. Mark an example of time complexity. Compare with the reference exercise “Count dominant operations when input doubles in two implementations and explain the growth order”. Which assumption changes for memory and time?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的小批与大批耗时]。按“输入规模增长时运行步数的增长趋势”判断时间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my batch timings] for time complexity. Apply this definition — How operation count grows with input size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看常数忽略阶数会在大数据量下误判性能。

Ignoring growth class misjudges performance at scale.

[↑ 64.12](#64-12) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-72"></a>

### 空间复杂度 · Space complexity

[64.12　内存与耗时 · Memory and time](project-64.md#s12)　·　`o16.72`

输入变大时内存需求的趋势。<br>
How memory scales with input.

![空间复杂度 · Space complexity](../06-编程与数据/16-小工具开发/figures/16-72.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「空间复杂度」，比较整文件与分块读取。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Space complexity”. Compare whole and chunked reading. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“内存与耗时”这一步，用一个小例子说明空间复杂度。指出我能在成品中找到的线索。

Build a batch rename previewer. Show space complexity in a small example for memory and time. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变大时内存需求的趋势”用在[我的小批与大批耗时]里。给出运用空间复杂度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my batch timings] — How memory scales with input. Show before and after versions for space complexity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的小批与大批耗时]。按“输入变大时内存需求的趋势”判断空间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my batch timings] for space complexity. Apply this definition — How memory scales with input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 大文件可能挤占内存。

In the illustrated case — Large files strain memory.

[↑ 64.12](#64-12) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-60"></a>

### 监视表达式 · Watch expression

[64.12　内存与耗时 · Memory and time](project-64.md#s12)　·　`o17.60`

持续查看指定值。<br>
Expression inspected across stops.

![监视表达式 · Watch expression](../06-编程与数据/17-报错排查/figures/17-60.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「监视表达式」，监看列表长度。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Watch expression”. Watch list length. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“内存与耗时”这一步，用一个小例子说明监视表达式。指出我能在成品中找到的线索。

Build a batch rename previewer. Show watch expression in a small example for memory and time. Name a clue I can find in the result.

**中阶 · Intermediate**　把“持续查看指定值”用在[我的小批与大批耗时]里。给出运用监视表达式之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my batch timings] — Expression inspected across stops. Show before and after versions for watch expression. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的小批与大批耗时]。按“持续查看指定值”判断监视表达式是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my batch timings] for watch expression. Apply this definition — Expression inspected across stops. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 找到首次变化。

In the illustrated case — Finds first divergence.

[↑ 64.12](#64-12) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-13"></a>

## 64.13　日志和复现 · Logging and reproduction

**本节交付 · Deliverable**　最小失败目录 · minimal failing folder

[实际行为 · Actual behavior](#o17-4) · [调用栈 · Call stack](#o17-5) · [最小可复现示例 · Minimal reproducible example · MRE](#o17-6) · [回归测试 · Regression testing](#o17-9) · [复现步骤 · Steps to reproduce](#o17-10) · [日志级别 · Log level](#o17-61) · [结构化日志 · Structured logging](#o17-62) · [根因分析 · Root cause analysis](#o17-75)

<a id="o17-4"></a>

### 实际行为 · Actual behavior

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.4`

指定输入下真正观察到的结果。<br>
What was observed for a given input.

![实际行为 · Actual behavior](../06-编程与数据/17-报错排查/figures/17-04.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 写一条报错工单。分列原始字符串、期望格式与失败阶段。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Draft a bug ticket. Record raw token, expected format and failure stage.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明实际行为。指出我能在成品中找到的线索。

Build a batch rename previewer. Show actual behavior in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“指定输入下真正观察到的结果”用在[我的最小失败目录]里。给出运用实际行为之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — What was observed for a given input. Show before and after versions for actual behavior. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“指定输入下真正观察到的结果”判断实际行为是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for actual behavior. Apply this definition — What was observed for a given input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 用户看到日期不代表程序收到同样字符串。日期解析成功也可能写错月份。

In the illustrated case — Displayed dates may differ from input. Parsing may silently swap month and day.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-5"></a>

### 调用栈 · Call stack

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.5`

当前操作所经过的嵌套函数调用。<br>
The nested calls leading to the current operation.

![调用栈 · Call stack](../06-编程与数据/17-报错排查/figures/17-05.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 说明该找哪一行。没有堆栈就要最小片段，区分调用点和抛错点。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Explain which frame matters. Request a minimal trace if missing and distinguish caller from throw site.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明调用栈。指出我能在成品中找到的线索。

Build a batch rename previewer. Show call stack in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“当前操作所经过的嵌套函数调用”用在[我的最小失败目录]里。给出运用调用栈之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — The nested calls leading to the current operation. Show before and after versions for call stack. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“当前操作所经过的嵌套函数调用”判断调用栈是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for call stack. Apply this definition — The nested calls leading to the current operation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 库函数抛错可能源自上游格式。日期解析成功也可能写错月份。

In the illustrated case — Library failures can originate upstream. Parsing may silently swap month and day.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-6"></a>

### 最小可复现示例 · Minimal reproducible example · MRE

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.6`

仍能稳定触发同一问题的精简样例。<br>
A reduced example that still triggers the issue.

![最小可复现示例 · Minimal reproducible example · MRE](../06-编程与数据/17-报错排查/figures/17-06.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 设计两轮测试。先只换分隔符，再只换字段顺序。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Design two test rounds. Vary delimiter then order separately.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明最小可复现示例。指出我能在成品中找到的线索。

Build a batch rename previewer. Show minimal reproducible example · MRE in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仍能稳定触发同一问题的精简样例”用在[我的最小失败目录]里。给出运用最小可复现示例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — A reduced example that still triggers the issue. Show before and after versions for minimal reproducible example · MRE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“仍能稳定触发同一问题的精简样例”判断最小可复现示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for minimal reproducible example · MRE. Apply this definition — A reduced example that still triggers the issue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 原例同时改变了两个因素。日期解析成功也可能写错月份。

In the illustrated case — The original changes two variables. Parsing may silently swap month and day.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-9"></a>

### 回归测试 · Regression testing

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.9`

改动后复查已有行为是否仍然正确。<br>
Recheck existing behavior after a change.

![回归测试 · Regression testing](../06-编程与数据/17-报错排查/figures/17-09.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape versus validity.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Build a batch rename previewer. Show regression testing in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“改动后复查已有行为是否仍然正确”用在[我的最小失败目录]里。给出运用回归测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — Recheck existing behavior after a change. Show before and after versions for regression testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“改动后复查已有行为是否仍然正确”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for regression testing. Apply this definition — Recheck existing behavior after a change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 格式匹配不代表日期存在。日期解析成功也可能写错月份。

In the illustrated case — A valid pattern may be an impossible date. Parsing may silently swap month and day.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-10"></a>

### 复现步骤 · Steps to reproduce

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.10`

他人从初始状态重现现象的操作顺序。<br>
Actions that recreate the behavior from a known state.

![复现步骤 · Steps to reproduce](../06-编程与数据/17-报错排查/figures/17-10.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 总结排查结果。分别记录已知复现、候选改动和未跑用例。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Summarize findings. Separate known report, proposed patch and unrun tests.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明复现步骤。指出我能在成品中找到的线索。

Build a batch rename previewer. Show steps to reproduce in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“他人从初始状态重现现象的操作顺序”用在[我的最小失败目录]里。给出运用复现步骤之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — Actions that recreate the behavior from a known state. Show before and after versions for steps to reproduce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“他人从初始状态重现现象的操作顺序”判断复现步骤是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for steps to reproduce. Apply this definition — Actions that recreate the behavior from a known state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接手者要知道还不能宣告什么？日期解析成功也可能写错月份。

In the illustrated case — A maintainer needs unresolved limits. Parsing may silently swap month and day.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-61"></a>

### 日志级别 · Log level

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.61`

按用途或严重性区分记录。<br>
Message severity or purpose.

![日志级别 · Log level](../06-编程与数据/17-报错排查/figures/17-61.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「日志级别」，区分调试与错误。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Log level”. Separate debug and error. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明日志级别。指出我能在成品中找到的线索。

Build a batch rename previewer. Show log level in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按用途或严重性区分记录”用在[我的最小失败目录]里。给出运用日志级别之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — Message severity or purpose. Show before and after versions for log level. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“按用途或严重性区分记录”判断日志级别是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for log level. Apply this definition — Message severity or purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 规则未知不宜报错。

In the illustrated case — Unknown policy may be valid.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-62"></a>

### 结构化日志 · Structured logging

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.62`

固定字段的事件记录。<br>
Events with stable fields.

![结构化日志 · Structured logging](../06-编程与数据/17-报错排查/figures/17-62.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Structured logging”. Log row ID and status only. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明结构化日志。指出我能在成品中找到的线索。

Build a batch rename previewer. Show structured logging in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“固定字段的事件记录”用在[我的最小失败目录]里。给出运用结构化日志之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — Events with stable fields. Show before and after versions for structured logging. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“固定字段的事件记录”判断结构化日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for structured logging. Apply this definition — Events with stable fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可筛查且少暴露内容。

In the illustrated case — Enables filtering with less exposure.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-75"></a>

### 根因分析 · Root cause analysis

[64.13　日志和复现 · Logging and reproduction](project-64.md#s13)　·　`o17.75`

追查导致现象的机制。<br>
Tracing the mechanism behind failure.

![根因分析 · Root cause analysis](../06-编程与数据/17-报错排查/figures/17-75.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「根因分析」， 只换文件名重跑。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Root cause analysis”. Change filenames only. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“日志和复现”这一步，用一个小例子说明根因分析。指出我能在成品中找到的线索。

Build a batch rename previewer. Show root cause analysis in a small example for logging and reproduction. Name a clue I can find in the result.

**中阶 · Intermediate**　把“追查导致现象的机制”用在[我的最小失败目录]里。给出运用根因分析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal failing folder] — Tracing the mechanism behind failure. Show before and after versions for root cause analysis. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的最小失败目录]。按“追查导致现象的机制”判断根因分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my minimal failing folder] for root cause analysis. Apply this definition — Tracing the mechanism behind failure. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单改变量有助验证。

In the illustrated case — Isolates a candidate cause.

[↑ 64.13](#64-13) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-14"></a>

## 64.14　自动化测试 · Automated tests

**本节交付 · Deliverable**　临时目录回归测试 · fixture test

[边界条件 · Edge case](#06-12) · [单元测试 · Unit test](#o16-66) · [集成测试 · Integration test](#o16-67) · [端到端测试 · End-to-end test](#o16-68) · [测试替身 · Test double](#o16-69) · [测试夹具 · Test fixture](#o17-26) · [清理阶段 · Teardown](#o17-71)

<a id="06-12"></a>

### 边界条件 · Edge case

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`06.12`

输入处于极值或空集时的行为。<br>
Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case](figures/06-12.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明边界条件。指出我能在成品中找到的线索。

Build a batch rename previewer. Show edge case in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出临时目录回归测试，标出边界条件的依据。原练习是“为空列表和单元素各写一条断言”。写出迁移到自动化测试时必须改动的一个假设。

Use [my inputs] to produce this evidence — fixture test. Mark an example of edge case. Compare with the reference exercise “Write assertions for empty list and single element”. Which assumption changes for automated tests?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“输入处于极值或空集时的行为”判断边界条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for edge case. Apply this definition — Behavior when inputs hit extremes or empty sets. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只测正常路径上线后空数据直接报错。

Testing only normal paths breaks on empty production data.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-66"></a>

### 单元测试 · Unit test

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o16.66`

独立验证小模块。<br>
Test of one component.

![单元测试 · Unit test](../06-编程与数据/16-小工具开发/figures/16-66.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「单元测试」，单测结果选择逻辑。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Unit test”. Isolate result-selection logic. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明单元测试。指出我能在成品中找到的线索。

Build a batch rename previewer. Show unit test in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“独立验证小模块”用在[我的临时目录回归测试]里。给出运用单元测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Test of one component. Show before and after versions for unit test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“独立验证小模块”判断单元测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for unit test. Apply this definition — Test of one component. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败容易定位。

In the illustrated case — Localizes faults.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-67"></a>

### 集成测试 · Integration test

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o16.67`

验证多个部件协作。<br>
Check component interaction.

![集成测试 · Integration test](../06-编程与数据/16-小工具开发/figures/16-67.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「集成测试」，联测选择与预览。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Integration test”. Test picker with preview. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明集成测试。指出我能在成品中找到的线索。

Build a batch rename previewer. Show integration test in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“验证多个部件协作”用在[我的临时目录回归测试]里。给出运用集成测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Check component interaction. Show before and after versions for integration test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“验证多个部件协作”判断集成测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for integration test. Apply this definition — Check component interaction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接口处容易错配。

In the illustrated case — Interfaces can disagree.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-68"></a>

### 端到端测试 · End-to-end test

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o16.68`

从用户操作到最终结果。<br>
Full user journey test.

![端到端测试 · End-to-end test](../06-编程与数据/16-小工具开发/figures/16-68.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「端到端测试」，验证最后显示文件名。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “End-to-end test”. Check last visible filename. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明端到端测试。指出我能在成品中找到的线索。

Build a batch rename previewer. Show end-to-end test in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从用户操作到最终结果”用在[我的临时目录回归测试]里。给出运用端到端测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Full user journey test. Show before and after versions for end-to-end test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“从用户操作到最终结果”判断端到端测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for end-to-end test. Apply this definition — Full user journey test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 内部通过仍可能显示错。

In the illustrated case — Internal success can misrender.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-69"></a>

### 测试替身 · Test double

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o16.69`

在测试中代替真实依赖。<br>
Substitute for a dependency.

![测试替身 · Test double](../06-编程与数据/16-小工具开发/figures/16-69.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「测试替身」，用可控读取器。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Test double”. Use a controllable reader. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明测试替身。指出我能在成品中找到的线索。

Build a batch rename previewer. Show test double in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在测试中代替真实依赖”用在[我的临时目录回归测试]里。给出运用测试替身之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Substitute for a dependency. Show before and after versions for test double. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“在测试中代替真实依赖”判断测试替身是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for test double. Apply this definition — Substitute for a dependency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 稳定重现时序。

In the illustrated case — Makes timing repeatable.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-26"></a>

### 测试夹具 · Test fixture

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o17.26`

复测需要的已知数据和环境。<br>
Known data and environment for repeated tests.

![测试夹具 · Test fixture](../06-编程与数据/17-报错排查/figures/17-26.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。搭建临时样例。 在临时目录建立同样层级并写入一行已知内容。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Create a temporary fixture. Mirror the tree in a temporary directory with one known line.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明测试夹具。指出我能在成品中找到的线索。

Build a batch rename previewer. Show test fixture in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“复测需要的已知数据和环境”用在[我的临时目录回归测试]里。给出运用测试夹具之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Known data and environment for repeated tests. Show before and after versions for test fixture. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“复测需要的已知数据和环境”判断测试夹具是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for test fixture. Apply this definition — Known data and environment for repeated tests. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可控数据便于区分路径错和内容错。

In the illustrated case — Controlled input isolates location from data problems.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-71"></a>

### 清理阶段 · Teardown

[64.14　自动化测试 · Automated tests](project-64.md#s14)　·　`o17.71`

测试结束释放资源。<br>
Post-test cleanup.

![清理阶段 · Teardown](../06-编程与数据/17-报错排查/figures/17-71.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「清理阶段」， 异常时也清理样例。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Teardown”. Clean fixtures after failure. Show the key step and its result.

**初阶 · Beginner**　实现可预览的批量文件改名器。在“自动化测试”这一步，用一个小例子说明清理阶段。指出我能在成品中找到的线索。

Build a batch rename previewer. Show teardown in a small example for automated tests. Name a clue I can find in the result.

**中阶 · Intermediate**　把“测试结束释放资源”用在[我的临时目录回归测试]里。给出运用清理阶段之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my fixture test] — Post-test cleanup. Show before and after versions for teardown. Mark one change and explain how to check it.

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的临时目录回归测试]。按“测试结束释放资源”判断清理阶段是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my fixture test] for teardown. Apply this definition — Post-test cleanup. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 残留会污染下轮。

In the illustrated case — Leftovers affect later runs.

[↑ 64.14](#64-14) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-15"></a>

## 64.15　打包、签名与卸载 · Packaging and removal

**本节交付 · Deliverable**　安装与卸载核对表 · install and removal checks

[安装包 · Installer](#t64-05) · [应用签名 · App signing](#t62-08) · [构建产物 · Build artifact](#t61-39)

<a id="t64-05"></a>

### 安装包 · Installer

[64.15　打包、签名与卸载 · Packaging and removal](project-64.md#s15)　·　`T64.05`

把程序和必要资源交付到目标设备。<br>
Place the app and required resources on the target.

![安装包 · Installer](figures/px-64-05.png)

打包 → 安装 → 启动 · Bundle → Install → Open

**初阶 · Beginner**　实现可预览的批量文件改名器。用“打包 → 安装 → 启动”演示安装包，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show installer with “Bundle → Install → Open”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对打包、签名与卸载，把“打包 → 安装 → 启动”换成[我的材料]里的例子。保留安装包的关键关系，做出安装与卸载核对表并标一处可能失败的地方。

For packaging and removal, adapt “Bundle → Install → Open” to [my material]. Show how installer works in the new case. Produce this evidence — install and removal checks. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的安装与卸载核对表]中的安装包。已知“干净环境能暴露隐含依赖”。在空白测试账户演练安装、首次启动与卸载。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review installer in [my install and removal checks]. Use this criterion — A clean install exposes hidden dependencies. Try installation, first launch and removal in a fresh test account. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　干净环境能暴露隐含依赖。

A clean install exposes hidden dependencies.

[↑ 64.15](#64-15) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-08"></a>

### 应用签名 · App signing

[64.15　打包、签名与卸载 · Packaging and removal](project-64.md#s15)　·　`T62.08`

把可安装包与发布身份关联。<br>
Bind a distributable build to a publisher identity.

![应用签名 · App signing](figures/px-62-08.png)

构建 → 签名 → 分发 · Build → Sign → Release

**初阶 · Beginner**　实现可预览的批量文件改名器。用“构建 → 签名 → 分发”演示应用签名，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show app signing with “Build → Sign → Release”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对打包、签名与卸载，把“构建 → 签名 → 分发”换成[我的材料]里的例子。保留应用签名的关键关系，做出安装与卸载核对表并标一处可能失败的地方。

For packaging and removal, adapt “Build → Sign → Release” to [my material]. Show how app signing works in the new case. Produce this evidence — install and removal checks. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的安装与卸载核对表]中的应用签名。已知“交付要核实版本与发布身份匹配”。核对测试构建的应用标识、签发主体和分发渠道。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review app signing in [my install and removal checks]. Use this criterion — Match the release version and identity. Reconcile app ID, signer and distribution channel for a beta. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　交付要核实版本与发布身份匹配。

Match the release version and identity.

[↑ 64.15](#64-15) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-39"></a>

### 构建产物 · Build artifact

[64.15　打包、签名与卸载 · Packaging and removal](project-64.md#s15)　·　`T61.39`

构建后可交给部署环境的文件。<br>
Files produced for deployment.

![构建产物 · Build artifact](figures/px-61-39.png)

源码 → 构建 → 输出目录 · Source → Build → Output

**初阶 · Beginner**　实现可预览的批量文件改名器。用“源码 → 构建 → 输出目录”演示构建产物，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show build artifact with “Source → Build → Output”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对打包、签名与卸载，把“源码 → 构建 → 输出目录”换成[我的材料]里的例子。保留构建产物的关键关系，做出安装与卸载核对表并标一处可能失败的地方。

For packaging and removal, adapt “Source → Build → Output” to [my material]. Show how build artifact works in the new case. Produce this evidence — install and removal checks. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的安装与卸载核对表]中的构建产物。已知“避免错把开发目录当成发布目录”。在空目录仅用输出文件重现站点，列缺少的资源与多带的开发文件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review build artifact in [my install and removal checks]. Use this criterion — Distinguish deployment files from development sources. Recreate the site using only the output. List missing resources and stray development files. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　避免错把开发目录当成发布目录。

Distinguish deployment files from development sources.

[↑ 64.15](#64-15) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-16"></a>

## 64.16　兼容升级 · Updates and compatibility

**本节交付 · Deliverable**　旧版配置兼容表 · legacy settings test

[自动更新 · Automatic update](#t64-06) · [语义化版本 · Semantic versioning](#06-13) · [变更日志 · Changelog](#05-14)

<a id="t64-06"></a>

### 自动更新 · Automatic update

[64.16　兼容升级 · Updates and compatibility](project-64.md#s16)　·　`T64.06`

让已安装应用获取并应用新版本。<br>
Deliver a new version to installed clients.

![自动更新 · Automatic update](figures/px-64-06.png)

旧版 → 检查 → 新版 · v1 → Check → v2

**初阶 · Beginner**　实现可预览的批量文件改名器。用“旧版 → 检查 → 新版”演示自动更新，让我指出在哪一步可以看出效果。

Build a batch rename previewer. Show automatic update with “v1 → Check → v2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对兼容升级，把“旧版 → 检查 → 新版”换成[我的材料]里的例子。保留自动更新的关键关系，做出旧版配置兼容表并标一处可能失败的地方。

For updates and compatibility, adapt “v1 → Check → v2” to [my material]. Show how automatic update works in the new case. Produce this evidence — legacy settings test. Mark one possible failure.

**高阶 · Advanced**　作为桌面应用工程师，审查[我的旧版配置兼容表]中的自动更新。已知“失败时仍需恢复可运行版本”。在测试副本上模拟更新中断，复核旧版配置。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a desktop engineer, review automatic update in [my legacy settings test]. Use this criterion — Preserve a working version on failure. Interrupt an update on a copy and check previous settings. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　失败时仍需恢复可运行版本。

Preserve a working version on failure.

[↑ 64.16](#64-16) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[64.16　兼容升级 · Updates and compatibility](project-64.md#s16)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“兼容升级”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Build a batch rename previewer. Show semantic versioning in a small example for updates and compatibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出旧版配置兼容表，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到兼容升级时必须改动的一个假设。

Use [my inputs] to produce this evidence — legacy settings test. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for updates and compatibility?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的旧版配置兼容表]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my legacy settings test] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 64.16](#64-16) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[64.16　兼容升级 · Updates and compatibility](project-64.md#s16)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“兼容升级”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Build a batch rename previewer. Show changelog in a small example for updates and compatibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出旧版配置兼容表，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到兼容升级时必须改动的一个假设。

Use [my inputs] to produce this evidence — legacy settings test. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for updates and compatibility?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的旧版配置兼容表]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my legacy settings test] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 64.16](#64-16) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="64-17"></a>

## 64.17　交付与故障支持 · Delivery and support

**本节交付 · Deliverable**　故障交接单 · support ticket

[验收标准 · Acceptance criteria](#21-12) · [工单优先级 · Ticket priority](#33-11) · [升级路径 · Escalation path](#33-12)

<a id="21-12"></a>

### 验收标准 · Acceptance criteria

[64.17　交付与故障支持 · Delivery and support](project-64.md#s17)　·　`21.12`

交付物必须满足的可验证条件清单。<br>
Verifiable conditions a deliverable must meet.

![验收标准 · Acceptance criteria](figures/21-12.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“交付与故障支持”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Build a batch rename previewer. Show acceptance criteria in a small example for delivery and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出故障交接单，标出验收标准的依据。原练习是“在合同附件里逐条写明可测试的指标”。写出迁移到交付与故障支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — support ticket. Mark an example of acceptance criteria. Compare with the reference exercise “Write testable metrics as contract annex items”. Which assumption changes for delivery and support?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的故障交接单]。按“交付物必须满足的可验证条件清单”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support ticket] for acceptance criteria. Apply this definition — Verifiable conditions a deliverable must meet. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊的验收描述会在付款时引发争议。

Vague acceptance language invites payment disputes later.

[↑ 64.17](#64-17) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-11"></a>

### 工单优先级 · Ticket priority

[64.17　交付与故障支持 · Delivery and support](project-64.md#s17)　·　`33.11`

按影响范围和紧急度排定的处理顺序。<br>
Handling order set by impact and urgency.

![工单优先级 · Ticket priority](figures/33-11.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“交付与故障支持”这一步，用一个小例子说明工单优先级。指出我能在成品中找到的线索。

Build a batch rename previewer. Show ticket priority in a small example for delivery and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出故障交接单，标出工单优先级的依据。原练习是“先标出影响多用户的故障再分派”。写出迁移到交付与故障支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — support ticket. Mark an example of ticket priority. Compare with the reference exercise “Flag multi-user outages first before assigning agents”. Which assumption changes for delivery and support?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的故障交接单]。按“按影响范围和紧急度排定的处理顺序”判断工单优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support ticket] for ticket priority. Apply this definition — Handling order set by impact and urgency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均排队会让关键业务停摆等太久。

Even queuing leaves critical outages waiting too long.

[↑ 64.17](#64-17) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

<a id="33-12"></a>

### 升级路径 · Escalation path

[64.17　交付与故障支持 · Delivery and support](project-64.md#s17)　·　`33.12`

一线无法解决时转交专家的规则。<br>
The rule for handing unresolved cases to experts.

![升级路径 · Escalation path](figures/33-12.png)

**初阶 · Beginner**　实现可预览的批量文件改名器。在“交付与故障支持”这一步，用一个小例子说明升级路径。指出我能在成品中找到的线索。

Build a batch rename previewer. Show escalation path in a small example for delivery and support. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出故障交接单，标出升级路径的依据。原练习是“按给定服务规则标出升级条件和接手人，附已尝试步骤”。写出迁移到交付与故障支持时必须改动的一个假设。

Use [my inputs] to produce this evidence — support ticket. Mark an example of escalation path. Compare with the reference exercise “Use the service policy to mark escalation triggers, the next owner and steps already tried”. Which assumption changes for delivery and support?

**高阶 · Advanced**　请以桌面应用工程师的视角审查[我的故障交接单]。按“一线无法解决时转交专家的规则”判断升级路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a desktop engineer, review [my support ticket] for escalation path. Apply this definition — The rule for handing unresolved cases to experts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反复踢皮球会放大客户的不满情绪。

Repeated hand-offs amplify customer frustration.

[↑ 64.17](#64-17) · [项目 · Project](project-64.md) · [总目录 · All studios](PROJECTS.md)

[64　桌面软件开发 · Desktop software](project-64.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p64)

[64.01–64.17](cards-64-1.md)
