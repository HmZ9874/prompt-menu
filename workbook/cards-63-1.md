# 63　微信小程序开发 · WeChat mini programs　·　1/1

[63　微信小程序开发 · WeChat mini programs](project-63.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p63)

**图解分册 · Illustrated volumes**　[63.01–63.17](cards-63-1.md)

给社区展览做扫码导览 · Create a scan-to-guide exhibition experience

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[63.01 入口场景与用户需求 · Entry use cases](#63-01) · [63.02 项目骨架与配置 · Project setup](#63-02) · [63.03 扫码与分享 · Scan and share](#63-03) · [63.04 页面导航 · Navigation](#63-04) · [63.05 结构与样式 · Template and styles](#63-05) · [63.06 状态更新 · View updates](#63-06) · [63.07 表单输入 · Form handling](#63-07) · [63.08 生命周期与缓存 · Lifecycle and cache](#63-08) · [63.09 接口联调 · API integration](#63-09) · [63.10 授权与最少采集 · Consent and minimisation](#63-10) · [63.11 图片与导览文案 · Images and interpretation](#63-11) · [63.12 收藏与失败恢复 · Favourites and recovery](#63-12) · [63.13 分包与性能 · Packages and speed](#63-13) · [63.14 无障碍走查 · Accessibility walkthrough](#63-14) · [63.15 真机和弱网测试 · Devices and weak networks](#63-15) · [63.16 审核与交付 · Review and delivery](#63-16) · [63.17 运行反馈与版本维护 · Feedback and updates](#63-17)

<a id="63-01"></a>

## 63.01　入口场景与用户需求 · Entry use cases

**本节交付 · Deliverable**　扫码任务卡 · visitor task card

[用户故事 · User story](#05-10) · [用户旅程图 · User journey map](#x37-2a) · [关键用户路径 · Critical user journey](#37-03) · [痛点强度 · Pain severity](#o13-36)

<a id="05-10"></a>

### 用户故事 · User story

[63.01　入口场景与用户需求 · Entry use cases](project-63.md#s01)　·　`05.10`

以角色身份描述一个具体使用场景。<br>
A specific use case told from a role’s perspective.

![用户故事 · User story](figures/05-10.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“入口场景与用户需求”这一步，用一个小例子说明用户故事。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show user story in a small example for entry use cases. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出扫码任务卡，标出用户故事的依据。原练习是“写成作为仓库管理员我要扫码入库”。写出迁移到入口场景与用户需求时必须改动的一个假设。

Use [my inputs] to produce this evidence — visitor task card. Mark an example of user story. Compare with the reference exercise “Write as a warehouse manager I want to scan items in”. Which assumption changes for entry use cases?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的扫码任务卡]。按“以角色身份描述一个具体使用场景”判断用户故事是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my visitor task card] for user story. Apply this definition — A specific use case told from a role’s perspective. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　脱离角色的需求容易变成技术自嗨。

Role-free requirements become tech self-indulgence.

[↑ 63.01](#63-01) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-2a"></a>

### 用户旅程图 · User journey map

[63.01　入口场景与用户需求 · Entry use cases](project-63.md#s01)　·　`x37-2a`

记录用户全流程的体验与情绪。<br>
Mapping the full experience and emotions across stages.

![用户旅程图 · User journey map](figures/x37-2a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以入口场景与用户需求为例，用两句话对比“用户旅程图 / 服务蓝图”。哪一处体现用户旅程图？

Create a scan-to-guide exhibition experience. Contrast “User journey map / Service blueprint” in entry use cases in two sentences. Point to user journey map.

**中阶 · Intermediate**　为入口场景与用户需求做一份扫码任务卡。把[我的材料]按“用户旅程图 / 服务蓝图”分列，标出需要同时考虑两者的地方。

Produce this evidence for entry use cases — visitor task card. Sort [my material] under “User journey map / Service blueprint”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的扫码任务卡]。如果把“用户旅程图 / 服务蓝图”混用，哪项判断会变？用一个边界例、一项可观察证据解释用户旅程图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my visitor task card]. Which decision changes if “User journey map / Service blueprint” are confused? Give a borderline case, an observable test for user journey map and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户旅程图 / 服务蓝图。加入后台步骤才能定位等待发生在哪个交接处。

User journey map / Service blueprint. Backstage steps reveal which handoff creates a delay.

[↑ 63.01](#63-01) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-03"></a>

### 关键用户路径 · Critical user journey

[63.01　入口场景与用户需求 · Entry use cases](project-63.md#s01)　·　`37.03`

用户最常且必须成功完成的任务路线。<br>
The most frequent task route that must succeed.

![关键用户路径 · Critical user journey](figures/37-03.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“入口场景与用户需求”这一步，用一个小例子说明关键用户路径。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show critical user journey in a small example for entry use cases. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出扫码任务卡，标出关键用户路径的依据。原练习是“画出注册到首次下单的每一步”。写出迁移到入口场景与用户需求时必须改动的一个假设。

Use [my inputs] to produce this evidence — visitor task card. Mark an example of critical user journey. Compare with the reference exercise “Draw every step from sign-up to first purchase”. Which assumption changes for entry use cases?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的扫码任务卡]。按“用户最常且必须成功完成的任务路线”判断关键用户路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my visitor task card] for critical user journey. Apply this definition — The most frequent task route that must succeed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　优化冷门页面却忽略支付失败会损失收入。

Polishing rare pages while ignoring checkout failures loses revenue.

[↑ 63.01](#63-01) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-36"></a>

### 痛点强度 · Pain severity

[63.01　入口场景与用户需求 · Entry use cases](project-63.md#s01)　·　`o13.36`

问题造成的负担。<br>
Burden of the problem.

![痛点强度 · Pain severity](../05-生意与产品/13-需求验证/figures/13-36.png)

图例练习 · Illustration exercise<br>
社区试办共享打印。受访者说想用，但最近多去便利店，每次步行15分钟。 围绕「痛点强度」，核算耽误的事情。展示关键一步和预期结果。<br>
Residents like a shared printer idea but usually walk 15 minutes to a shop. Focus on “Pain severity”. Identify what got delayed. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“入口场景与用户需求”这一步，用一个小例子说明痛点强度。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show pain severity in a small example for entry use cases. Name a clue I can find in the result.

**中阶 · Intermediate**　把“问题造成的负担”用在[我的扫码任务卡]里。给出运用痛点强度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my visitor task card] — Burden of the problem. Show before and after versions for pain severity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的扫码任务卡]。按“问题造成的负担”判断痛点强度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my visitor task card] for pain severity. Apply this definition — Burden of the problem. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 耗时未必造成损失。

In the illustrated case — Elapsed time may be tolerable.

[↑ 63.01](#63-01) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-02"></a>

## 63.02　项目骨架与配置 · Project setup

**本节交付 · Deliverable**　最小目录树 · minimal file tree

[入口点 · Entry point](#06-01) · [运行时依赖 · Runtime dependency](#06-06) · [运行环境 · Runtime environment](#o17-1) · [工作目录 · Working directory](#o17-17) · [相对路径 · Relative path](#o17-23)

<a id="06-01"></a>

### 入口点 · Entry point

[63.02　项目骨架与配置 · Project setup](project-63.md#s02)　·　`06.01`

程序启动时最先执行的函数或文件。<br>
The function or file executed first at startup.

![入口点 · Entry point](figures/06-01.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“项目骨架与配置”这一步，用一个小例子说明入口点。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show entry point in a small example for project setup. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最小目录树，标出入口点的依据。原练习是“从 main 函数或路由注册处开始读起”。写出迁移到项目骨架与配置时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimal file tree. Mark an example of entry point. Compare with the reference exercise “Start reading from the main function or route registration”. Which assumption changes for project setup?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的最小目录树]。按“程序启动时最先执行的函数或文件”判断入口点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my minimal file tree] for entry point. Apply this definition — The function or file executed first at startup. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过入口直接看工具函数会漏掉初始化顺序。

Skipping the entry misses initialization order.

[↑ 63.02](#63-02) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-06"></a>

### 运行时依赖 · Runtime dependency

[63.02　项目骨架与配置 · Project setup](project-63.md#s02)　·　`06.06`

程序启动或工作时需要的外部组件。<br>
An external component required while an application runs.

![运行时依赖 · Runtime dependency](figures/06-06.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“项目骨架与配置”这一步，用一个小例子说明运行时依赖。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show runtime dependency in a small example for project setup. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出最小目录树，标出运行时依赖的依据。原练习是“列出每个目标系统所需的运行库和资源，设计干净环境启动测试”。写出迁移到项目骨架与配置时必须改动的一个假设。

Use [my inputs] to produce this evidence — minimal file tree. Mark an example of runtime dependency. Compare with the reference exercise “List runtimes and assets per platform and design a clean-environment launch test”. Which assumption changes for project setup?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的最小目录树]。按“程序启动或工作时需要的外部组件”判断运行时依赖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my minimal file tree] for runtime dependency. Apply this definition — An external component required while an application runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　开发机上已有的组件可能让漏打包的问题暂时不出现。

Preinstalled components can hide packaging omissions.

[↑ 63.02](#63-02) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-1"></a>

### 运行环境 · Runtime environment

[63.02　项目骨架与配置 · Project setup](project-63.md#s02)　·　`o17.1`

程序实际使用的解释器、依赖和启动设置。<br>
Interpreter, dependencies and settings actually in use.

![运行环境 · Runtime environment](../06-编程与数据/17-报错排查/figures/17-01.png)

图例练习 · Illustration exercise<br>
本地记账脚本排查。练习脚本读取虚构账单，只用副本，不改原文件。 处理启动时找不到模块。先对照启动方式和解释器位置，不直接重装。<br>
Local expense script diagnosis. Practice script reading fictional expenses from copies. Leave originals alone. Investigate missing module at startup. Compare launch method and interpreter before reinstalling.

**初阶 · Beginner**　给社区展览做扫码导览。在“项目骨架与配置”这一步，用一个小例子说明运行环境。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show runtime environment in a small example for project setup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“程序实际使用的解释器、依赖和启动设置”用在[我的最小目录树]里。给出运用运行环境之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal file tree] — Interpreter, dependencies and settings actually in use. Show before and after versions for runtime environment. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的最小目录树]。按“程序实际使用的解释器、依赖和启动设置”判断运行环境是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my minimal file tree] for runtime environment. Apply this definition — Interpreter, dependencies and settings actually in use. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编辑器和终端可能使用不同环境。可证伪的检查能减少盲改。

In the illustrated case — Editor and terminal may use different environments. Falsifiable checks prevent blind edits.

[↑ 63.02](#63-02) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-17"></a>

### 工作目录 · Working directory

[63.02　项目骨架与配置 · Project setup](project-63.md#s02)　·　`o17.17`

进程解释许多相对路径时的起点。<br>
The process location used to resolve many relative paths.

![工作目录 · Working directory](../06-编程与数据/17-报错排查/figures/17-17.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 “待执行两处启动测试”比“已全面修复”更准确。 按以下新条件处理 如果只有编辑器内验证通过，记录里还要留哪项？ 给交接清单补运行目录、命令和未验证终端用例。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — “Both launch tests pending” is more accurate than “fully fixed.” Apply this change — What if only the editor run passed? Add working folder, command and unverified terminal cases to the handoff.

**初阶 · Beginner**　给社区展览做扫码导览。在“项目骨架与配置”这一步，用一个小例子说明工作目录。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show working directory in a small example for project setup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“进程解释许多相对路径时的起点”用在[我的最小目录树]里。给出运用工作目录之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal file tree] — The process location used to resolve many relative paths. Show before and after versions for working directory. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的最小目录树]。按“进程解释许多相对路径时的起点”判断工作目录是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my minimal file tree] for working directory. Apply this definition — The process location used to resolve many relative paths. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 编辑器能单独指定工作目录，可能遮住原故障。按原启动方式复测才知道问题是否真正解除。

In the illustrated case — An editor may set its own working directory and hide the failure. Recheck the original launch procedure before closing the issue.

[↑ 63.02](#63-02) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-23"></a>

### 相对路径 · Relative path

[63.02　项目骨架与配置 · Project setup](project-63.md#s02)　·　`o17.23`

需结合基准目录才能解释的路径。<br>
A path interpreted from a base directory.

![相对路径 · Relative path](../06-编程与数据/17-报错排查/figures/17-23.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 解释相对于哪里。对比从项目与上级目录启动的查找位置。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Identify the reference directory. Compare lookups from project and parent directories.

**初阶 · Beginner**　给社区展览做扫码导览。在“项目骨架与配置”这一步，用一个小例子说明相对路径。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show relative path in a small example for project setup. Name a clue I can find in the result.

**中阶 · Intermediate**　把“需结合基准目录才能解释的路径”用在[我的最小目录树]里。给出运用相对路径之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my minimal file tree] — A path interpreted from a base directory. Show before and after versions for relative path. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的最小目录树]。按“需结合基准目录才能解释的路径”判断相对路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my minimal file tree] for relative path. Apply this definition — A path interpreted from a base directory. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 启动位置会改变相对查找基准。

In the illustrated case — Launch location changes relative lookup.

[↑ 63.02](#63-02) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-03"></a>

## 63.03　扫码与分享 · Scan and share

**本节交付 · Deliverable**　错编号与有效编号两条路径 · valid and invalid ID paths

[页面路径参数 · Route parameters](#t63-02) · [深层链接 · Deep link](#t62-03) · [二维码静区 · QR quiet zone](#o2-26) · [参数校验 · Parameter validation](#11-05)

<a id="t63-02"></a>

### 页面路径参数 · Route parameters

[63.03　扫码与分享 · Scan and share](project-63.md#s03)　·　`T63.02`

用入口附带的值定位内容。<br>
Identify content from entry values.

![页面路径参数 · Route parameters](figures/px-63-02.png)

扫码 → 编号 → 展品 · Scan → E02 → Exhibit

**初阶 · Beginner**　给社区展览做扫码导览。用“扫码 → 编号 → 展品”演示页面路径参数，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show route parameters with “Scan → E02 → Exhibit”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对扫码与分享，把“扫码 → 编号 → 展品”换成[我的材料]里的例子。保留页面路径参数的关键关系，做出错编号与有效编号两条路径并标一处可能失败的地方。

For scan and share, adapt “Scan → E02 → Exhibit” to [my material]. Show how route parameters works in the new case. Produce this evidence — valid and invalid ID paths. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的错编号与有效编号两条路径]中的页面路径参数。已知“失效编号需要可理解的返回入口”。用 B02、空值和未知编号分别测试同一入口。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review route parameters in [my valid and invalid ID paths]. Use this criterion — Invalid IDs need a recovery path. Test B02, blank and unknown IDs at one entry. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　失效编号需要可理解的返回入口。

Invalid IDs need a recovery path.

[↑ 63.03](#63-03) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-03"></a>

### 深层链接 · Deep link

[63.03　扫码与分享 · Scan and share](project-63.md#s03)　·　`T62.03`

让外部入口直达应用内特定内容。<br>
Open specific app content directly.

![深层链接 · Deep link](figures/px-62-03.png)

链接 → 记录 → 详情 · Link → ID 7 → Detail

**初阶 · Beginner**　给社区展览做扫码导览。用“链接 → 记录 → 详情”演示深层链接，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show deep link with “Link → ID 7 → Detail”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对扫码与分享，把“链接 → 记录 → 详情”换成[我的材料]里的例子。保留深层链接的关键关系，做出错编号与有效编号两条路径并标一处可能失败的地方。

For scan and share, adapt “Link → ID 7 → Detail” to [my material]. Show how deep link works in the new case. Produce this evidence — valid and invalid ID paths. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的错编号与有效编号两条路径]中的深层链接。已知“冷启动时没有上一个列表可依赖”。删除目标记录后再点旧链接，给出回列表方案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review deep link in [my valid and invalid ID paths]. Use this criterion — Cold starts lack previous navigation state. Reopen a link to a deleted entry and restore list access. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　冷启动时没有上一个列表可依赖。

Cold starts lack previous navigation state.

[↑ 63.03](#63-03) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-26"></a>

### 二维码静区 · QR quiet zone

[63.03　扫码与分享 · Scan and share](project-63.md#s03)　·　`o2.26`

二维码周边避免印刷干扰的空白。<br>
Blank border protecting a QR symbol from interference.

![二维码静区 · QR quiet zone](../01-画图与设计/02-活动海报/figures/02-26.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 为报名码留净空。按供码方要求移开边框，用等大实码试扫。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Leave clear space around the sign-up code. Follow supplied clearance specs and scan the actual code at print size.

**初阶 · Beginner**　给社区展览做扫码导览。在“扫码与分享”这一步，用一个小例子说明二维码静区。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show QR quiet zone in a small example for scan and share. Name a clue I can find in the result.

**中阶 · Intermediate**　把“二维码周边避免印刷干扰的空白”用在[我的错编号与有效编号两条路径]里。给出运用二维码静区之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my valid and invalid ID paths] — Blank border protecting a QR symbol from interference. Show before and after versions for QR quiet zone. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的错编号与有效编号两条路径]。按“二维码周边避免印刷干扰的空白”判断二维码静区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my valid and invalid ID paths] for QR quiet zone. Apply this definition — Blank border protecting a QR symbol from interference. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 周围花纹会干扰识别边界。

In the illustrated case — Patterns can interfere with edge detection.

[↑ 63.03](#63-03) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-05"></a>

### 参数校验 · Parameter validation

[63.03　扫码与分享 · Scan and share](project-63.md#s03)　·　`11.05`

检查工具入参类型取值范围是否合法。<br>
Checking that tool inputs have valid types and ranges.

![参数校验 · Parameter validation](figures/11-05.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“扫码与分享”这一步，用一个小例子说明参数校验。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show parameter validation in a small example for scan and share. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出错编号与有效编号两条路径，标出参数校验的依据。原练习是“在调用前用模式校验日期格式与必填字段”。写出迁移到扫码与分享时必须改动的一个假设。

Use [my inputs] to produce this evidence — valid and invalid ID paths. Mark an example of parameter validation. Compare with the reference exercise “Validate date formats and required fields against a schema before calling”. Which assumption changes for scan and share?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的错编号与有效编号两条路径]。按“检查工具入参类型取值范围是否合法”判断参数校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my valid and invalid ID paths] for parameter validation. Apply this definition — Checking that tool inputs have valid types and ranges. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　非法参数会让工具报错或写入脏数据。

Invalid parameters cause tool errors or dirty data writes.

[↑ 63.03](#63-03) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-04"></a>

## 63.04　页面导航 · Navigation

**本节交付 · Deliverable**　页面栈前后图 · page stack trace

[小程序页面栈 · Page stack](#t63-01) · [底部标签栏 · Bottom tab bar](#37-05) · [面包屑导航 · Breadcrumb navigation](#x37-5b) · [可发现性 · Discoverability](#o16-36)

<a id="t63-01"></a>

### 小程序页面栈 · Page stack

[63.04　页面导航 · Navigation](project-63.md#s04)　·　`T63.01`

记录已打开页面与返回顺序。<br>
Track open screens for back navigation.

![小程序页面栈 · Page stack](figures/px-63-01.png)

列表 → 详情 → 返回 · List → Detail → List

**初阶 · Beginner**　给社区展览做扫码导览。用“列表 → 详情 → 返回”演示小程序页面栈，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show page stack with “List → Detail → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对页面导航，把“列表 → 详情 → 返回”换成[我的材料]里的例子。保留小程序页面栈的关键关系，做出页面栈前后图并标一处可能失败的地方。

For navigation, adapt “List → Detail → List” to [my material]. Show how page stack works in the new case. Produce this evidence — page stack trace. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的页面栈前后图]中的小程序页面栈。已知“扫码直达时可能没有上一页”。比较列表进入和分享直达时的返回路径。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review page stack in [my page stack trace]. Use this criterion — Direct scan entry may have no previous page. Compare back paths from list navigation and shared entry. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　扫码直达时可能没有上一页。

Direct scan entry may have no previous page.

[↑ 63.04](#63-04) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-05"></a>

### 底部标签栏 · Bottom tab bar

[63.04　页面导航 · Navigation](project-63.md#s04)　·　`37.05`

移动端常驻的主要入口导航。<br>
Permanent primary navigation at the bottom of mobile screens.

![底部标签栏 · Bottom tab bar](figures/37-05.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“页面导航”这一步，用一个小例子说明底部标签栏。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show bottom tab bar in a small example for navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出页面栈前后图，标出底部标签栏的依据。原练习是“只保留高频的主目的地，把低频设置移到次级页面”。写出迁移到页面导航时必须改动的一个假设。

Use [my inputs] to produce this evidence — page stack trace. Mark an example of bottom tab bar. Compare with the reference exercise “Reserve tabs for frequent destinations and move infrequent settings to a secondary screen”. Which assumption changes for navigation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的页面栈前后图]。按“移动端常驻的主要入口导航”判断底部标签栏是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my page stack trace] for bottom tab bar. Apply this definition — Permanent primary navigation at the bottom of mobile screens. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把深层设置放主导航会挤占核心任务。

Putting deep settings in main nav crowds core tasks.

[↑ 63.04](#63-04) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-5b"></a>

### 面包屑导航 · Breadcrumb navigation

[63.04　页面导航 · Navigation](project-63.md#s04)　·　`x37-5b`

显示当前页面在层级中的位置。<br>
Showing the current page's position in the hierarchy.

![面包屑导航 · Breadcrumb navigation](figures/x37-5b.png)

**初阶 · Beginner**　给社区展览做扫码导览。以页面导航为例，用两句话对比“面包屑导航 / 底部标签栏”。哪一处体现面包屑导航？

Create a scan-to-guide exhibition experience. Contrast “Breadcrumb navigation / Bottom tab bar” in navigation in two sentences. Point to breadcrumb navigation.

**中阶 · Intermediate**　为页面导航做一份页面栈前后图。把[我的材料]按“面包屑导航 / 底部标签栏”分列，标出需要同时考虑两者的地方。

Produce this evidence for navigation — page stack trace. Sort [my material] under “Breadcrumb navigation / Bottom tab bar”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的页面栈前后图]。如果把“面包屑导航 / 底部标签栏”混用，哪项判断会变？用一个边界例、一项可观察证据解释面包屑导航的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my page stack trace]. Which decision changes if “Breadcrumb navigation / Bottom tab bar” are confused? Give a borderline case, an observable test for breadcrumb navigation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　面包屑导航 / 底部标签栏。并列切换与向上返回层级需要不同导航。

Breadcrumb navigation / Bottom tab bar. Peer switching and ancestor navigation solve different problems.

[↑ 63.04](#63-04) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-36"></a>

### 可发现性 · Discoverability

[63.04　页面导航 · Navigation](project-63.md#s04)　·　`o16.36`

功能能否被找到。<br>
Ease of finding a control.

![可发现性 · Discoverability](../06-编程与数据/16-小工具开发/figures/16-36.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可发现性」， 让筛选入口可见。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Discoverability”. Expose filters. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“页面导航”这一步，用一个小例子说明可发现性。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show discoverability in a small example for navigation. Name a clue I can find in the result.

**中阶 · Intermediate**　把“功能能否被找到”用在[我的页面栈前后图]里。给出运用可发现性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my page stack trace] — Ease of finding a control. Show before and after versions for discoverability. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的页面栈前后图]。按“功能能否被找到”判断可发现性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my page stack trace] for discoverability. Apply this definition — Ease of finding a control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隐藏功能易被忽略。

In the illustrated case — Hidden tools go unnoticed.

[↑ 63.04](#63-04) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-05"></a>

## 63.05　结构与样式 · Template and styles

**本节交付 · Deliverable**　两件展品的共用模板 · shared exhibit template

[页面模板 · WXML](#t63-03) · [样式表 · WXSS](#t63-04) · [断点策略 · Breakpoint strategy](#37-09) · [组件变体 · Component variant](#37-10)

<a id="t63-03"></a>

### 页面模板 · WXML

[63.05　结构与样式 · Template and styles](project-63.md#s05)　·　`T63.03`

在微信小程序中描述视图结构。<br>
Describe WeChat mini-program views.

![页面模板 · WXML](figures/px-63-03.png)

数据 → 列表模板 → 展品卡 · Data → Template → Card

**初阶 · Beginner**　给社区展览做扫码导览。用“数据 → 列表模板 → 展品卡”演示页面模板，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show WXML with “Data → Template → Card”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对结构与样式，把“数据 → 列表模板 → 展品卡”换成[我的材料]里的例子。保留页面模板的关键关系，做出两件展品的共用模板并标一处可能失败的地方。

For template and styles, adapt “Data → Template → Card” to [my material]. Show how WXML works in the new case. Produce this evidence — shared exhibit template. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的两件展品的共用模板]中的页面模板。已知“数据为空时也要有明确视图”。让两件展品共用模板，其中一件缺图。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review WXML in [my shared exhibit template]. Use this criterion — Empty data needs its own view. Render two exhibits with one template and a missing image. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　数据为空时也要有明确视图。

Empty data needs its own view.

[↑ 63.05](#63-05) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="t63-04"></a>

### 样式表 · WXSS

[63.05　结构与样式 · Template and styles](project-63.md#s05)　·　`T63.04`

指定小程序视图的视觉规则。<br>
Specify mini-program presentation.

![样式表 · WXSS](figures/px-63-04.png)

类名 → 间距 → 列表 · Class → Gap → List

**初阶 · Beginner**　给社区展览做扫码导览。用“类名 → 间距 → 列表”演示样式表，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show WXSS with “Class → Gap → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对结构与样式，把“类名 → 间距 → 列表”换成[我的材料]里的例子。保留样式表的关键关系，做出两件展品的共用模板并标一处可能失败的地方。

For template and styles, adapt “Class → Gap → List” to [my material]. Show how WXSS works in the new case. Produce this evidence — shared exhibit template. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的两件展品的共用模板]中的样式表。已知“不同屏宽需核对换行与点击范围”。让长展名换行并核对两端边距。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review WXSS in [my shared exhibit template]. Use this criterion — Check wrapping and tap targets at multiple widths. Wrap a long title and check margins. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　不同屏宽需核对换行与点击范围。

Check wrapping and tap targets at multiple widths.

[↑ 63.05](#63-05) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-09"></a>

### 断点策略 · Breakpoint strategy

[63.05　结构与样式 · Template and styles](project-63.md#s05)　·　`37.09`

依据内容重排而非设备宽度调整布局。<br>
Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy](figures/37-09.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“结构与样式”这一步，用一个小例子说明断点策略。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show breakpoint strategy in a small example for template and styles. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两件展品的共用模板，标出断点策略的依据。原练习是“测量各模块最小可读宽度再设断点”。写出迁移到结构与样式时必须改动的一个假设。

Use [my inputs] to produce this evidence — shared exhibit template. Mark an example of breakpoint strategy. Compare with the reference exercise “Measure minimum readable width of each module before setting breakpoints”. Which assumption changes for template and styles?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的两件展品的共用模板]。按“依据内容重排而非设备宽度调整布局”判断断点策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my shared exhibit template] for breakpoint strategy. Apply this definition — Rearrange content based on its needs rather than device width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬手机平板桌面三档会浪费空间。

Copying phone tablet desktop tiers wastes space.

[↑ 63.05](#63-05) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[63.05　结构与样式 · Template and styles](project-63.md#s05)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“结构与样式”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show component variant in a small example for template and styles. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出两件展品的共用模板，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到结构与样式时必须改动的一个假设。

Use [my inputs] to produce this evidence — shared exhibit template. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for template and styles?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的两件展品的共用模板]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my shared exhibit template] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 63.05](#63-05) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-06"></a>

## 63.06　状态更新 · View updates

**本节交付 · Deliverable**　收藏前后计数 · favourite count change

[视图数据更新 · setData](#t63-05) · [响应式更新 · Reactive update](#o16-13) · [状态一致性 · State consistency](#o16-17) · [派生状态 · Derived state](#o16-52)

<a id="t63-05"></a>

### 视图数据更新 · setData

[63.06　状态更新 · View updates](project-63.md#s06)　·　`T63.05`

把页面数据变更送到视图层。<br>
Send page data changes to the view.

![视图数据更新 · setData](figures/px-63-05.png)

点收藏 → 更新 → 新状态 · Tap → Update → Saved

**初阶 · Beginner**　给社区展览做扫码导览。用“点收藏 → 更新 → 新状态”演示视图数据更新，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show setData with “Tap → Update → Saved”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对状态更新，把“点收藏 → 更新 → 新状态”换成[我的材料]里的例子。保留视图数据更新的关键关系，做出收藏前后计数并标一处可能失败的地方。

For view updates, adapt “Tap → Update → Saved” to [my material]. Show how setData works in the new case. Produce this evidence — favourite count change. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的收藏前后计数]中的视图数据更新。已知“只改变需要更新的字段更易检查”。连续点收藏两次，列出界面和存储的最终值。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review setData in [my favourite count change]. Use this criterion — Targeted changes are easier to inspect. Tap favourite twice and reconcile screen and saved state. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　只改变需要更新的字段更易检查。

Targeted changes are easier to inspect.

[↑ 63.06](#63-06) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-13"></a>

### 响应式更新 · Reactive update

[63.06　状态更新 · View updates](project-63.md#s06)　·　`o16.13`

输入变动后自动刷新依赖它的结果。<br>
Refresh dependent output when the input changes.

![响应式更新 · Reactive update](../06-编程与数据/16-小工具开发/figures/16-13.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 修改输入后显示“请重新整理”，暂时停用复制。 按以下新条件处理 若改成输入时自动更新，还需要哪个状态？ 列空输入、输入中、已更新与清空四个状态。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — After editing, show “Process again” and disable copy temporarily. Apply this change — What changes with live updates? Cover empty, editing, current and cleared states.

**初阶 · Beginner**　给社区展览做扫码导览。在“状态更新”这一步，用一个小例子说明响应式更新。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show reactive update in a small example for view updates. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变动后自动刷新依赖它的结果”用在[我的收藏前后计数]里。给出运用响应式更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my favourite count change] — Refresh dependent output when the input changes. Show before and after versions for reactive update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的收藏前后计数]。按“输入变动后自动刷新依赖它的结果”判断响应式更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my favourite count change] for reactive update. Apply this definition — Refresh dependent output when the input changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 实时计算会缩短等待过程，空值和复制失败仍会发生。要让使用者知道当前结果对应哪次输入。

In the illustrated case — Live computation shortens waiting, while empty input and copy failure remain. Show which input the current output reflects.

[↑ 63.06](#63-06) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-17"></a>

### 状态一致性 · State consistency

[63.06　状态更新 · View updates](project-63.md#s06)　·　`o16.17`

输入、显示结果和复制内容对应同一版本。<br>
Input, display and copied output match one version.

![状态一致性 · State consistency](../06-编程与数据/16-小工具开发/figures/16-17.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 依次输入“小安”“A&B”“小安”，核对人数 3、顺序不变、符号原样显示。 按以下新条件处理 撤销后再粘贴新名单，旧的结果还能被复制吗？ 写按键序列、当前有效内容与复制结果三列验收表。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — Enter “Ana”, “A&B”, “Ana” on separate lines. Expect three rows in order and literal symbols. Apply this change — After undo and a new paste, can you copy the old result? Tabulate actions, active text and expected clipboard content.

**初阶 · Beginner**　给社区展览做扫码导览。在“状态更新”这一步，用一个小例子说明状态一致性。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show state consistency in a small example for view updates. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入、显示结果和复制内容对应同一版本”用在[我的收藏前后计数]里。给出运用状态一致性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my favourite count change] — Input, display and copied output match one version. Show before and after versions for state consistency. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的收藏前后计数]。按“输入、显示结果和复制内容对应同一版本”判断状态一致性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my favourite count change] for state consistency. Apply this definition — Input, display and copied output match one version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 撤销和粘贴都会改变当前输入。每次变化后都核对可复制内容，才能发现屏幕和剪贴板的版本差。

In the illustrated case — Undo and paste both change input. Check the copy result after each transition to detect stale clipboard output.

[↑ 63.06](#63-06) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-52"></a>

### 派生状态 · Derived state

[63.06　状态更新 · View updates](project-63.md#s06)　·　`o16.52`

从现有数据算出的值。<br>
Value computed from source data.

![派生状态 · Derived state](../06-编程与数据/16-小工具开发/figures/16-52.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「派生状态」，计算未买总数。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Derived state”. Compute outstanding count. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“状态更新”这一步，用一个小例子说明派生状态。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show derived state in a small example for view updates. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从现有数据算出的值”用在[我的收藏前后计数]里。给出运用派生状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my favourite count change] — Value computed from source data. Show before and after versions for derived state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的收藏前后计数]。按“从现有数据算出的值”判断派生状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my favourite count change] for derived state. Apply this definition — Value computed from source data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免重复维护。

In the illustrated case — Avoids manual synchronization.

[↑ 63.06](#63-06) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-07"></a>

## 63.07　表单输入 · Form handling

**本节交付 · Deliverable**　输入校验消息 · validation message

[字段级校验 · Field-level validation](#37-06) · [内联校验 · Inline validation](#x37-6a) · [可见标签 · Visible label](#x56-2a) · [无障碍名称 · Accessible name](#x56-2b) · [空值校验 · Missing input validation](#o16-19)

<a id="37-06"></a>

### 字段级校验 · Field-level validation

[63.07　表单输入 · Form handling](project-63.md#s07)　·　`37.06`

在具体输入项旁检查并说明错误。<br>
Checking an individual field and explaining its error in context.

![字段级校验 · Field-level validation](figures/37-06.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“表单输入”这一步，用一个小例子说明字段级校验。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show field-level validation in a small example for form handling. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出输入校验消息，标出字段级校验的依据。原练习是“邮箱格式错误时在该框下方显示原因”。写出迁移到表单输入时必须改动的一个假设。

Use [my inputs] to produce this evidence — validation message. Mark an example of field-level validation. Compare with the reference exercise “Show the reason below the box when email format fails”. Which assumption changes for form handling?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的输入校验消息]。按“在具体输入项旁检查并说明错误”判断字段级校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my validation message] for field-level validation. Apply this definition — Checking an individual field and explaining its error in context. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后才报错会让用户怀疑已填内容。

Reporting only after submit makes users doubt earlier entries.

[↑ 63.07](#63-07) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6a"></a>

### 内联校验 · Inline validation

[63.07　表单输入 · Form handling](project-63.md#s07)　·　`x37-6a`

输入时即时提示单个字段问题。<br>
Real-time feedback on a single field as you type.

![内联校验 · Inline validation](figures/x37-6a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以表单输入为例，用两句话对比“内联校验 / 提交后校验”。哪一处体现内联校验？

Create a scan-to-guide exhibition experience. Contrast “Inline validation / Post-submission validation” in form handling in two sentences. Point to inline validation.

**中阶 · Intermediate**　为表单输入做一份输入校验消息。把[我的材料]按“内联校验 / 提交后校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for form handling — validation message. Sort [my material] under “Inline validation / Post-submission validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的输入校验消息]。如果把“内联校验 / 提交后校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释内联校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my validation message]. Which decision changes if “Inline validation / Post-submission validation” are confused? Give a borderline case, an observable test for inline validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　内联校验 / 提交后校验。提示时机影响打断频率和返工范围。

Inline validation / Post-submission validation. Validation timing changes interruption frequency and rework.

[↑ 63.07](#63-07) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x56-2a"></a>

### 可见标签 · Visible label

[63.07　表单输入 · Form handling](project-63.md#s07)　·　`x56-2a`

屏幕上显示的控件名称。<br>
Text identifying a control on screen.

![可见标签 · Visible label](figures/x56-2a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以表单输入为例，用两句话对比“可见标签 / 无障碍名称”。哪一处体现可见标签？

Create a scan-to-guide exhibition experience. Contrast “Visible label / Accessible name” in form handling in two sentences. Point to visible label.

**中阶 · Intermediate**　为表单输入做一份输入校验消息。把[我的材料]按“可见标签 / 无障碍名称”分列，标出需要同时考虑两者的地方。

Produce this evidence for form handling — validation message. Sort [my material] under “Visible label / Accessible name”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的输入校验消息]。如果把“可见标签 / 无障碍名称”混用，哪项判断会变？用一个边界例、一项可观察证据解释可见标签的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my validation message]. Which decision changes if “Visible label / Accessible name” are confused? Give a borderline case, an observable test for visible label and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　可见标签 / 无障碍名称。核对可见文字与可访问名称有助于用户按看到的名称操作。

Visible label / Accessible name. Matching visible text with the accessible name helps users invoke controls by label.

[↑ 63.07](#63-07) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x56-2b"></a>

### 无障碍名称 · Accessible name

[63.07　表单输入 · Form handling](project-63.md#s07)　·　`x56-2b`

辅助技术可以获得的控件名称。<br>
A control’s name exposed to assistive technology.

![无障碍名称 · Accessible name](figures/x56-2b.png)

**初阶 · Beginner**　给社区展览做扫码导览。以表单输入为例，用两句话对比“无障碍名称 / 可见标签”。哪一处体现无障碍名称？

Create a scan-to-guide exhibition experience. Contrast “Accessible name / Visible label” in form handling in two sentences. Point to accessible name.

**中阶 · Intermediate**　为表单输入做一份输入校验消息。把[我的材料]按“无障碍名称 / 可见标签”分列，标出需要同时考虑两者的地方。

Produce this evidence for form handling — validation message. Sort [my material] under “Accessible name / Visible label”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的输入校验消息]。如果把“无障碍名称 / 可见标签”混用，哪项判断会变？用一个边界例、一项可观察证据解释无障碍名称的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my validation message]. Which decision changes if “Accessible name / Visible label” are confused? Give a borderline case, an observable test for accessible name and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无障碍名称 / 可见标签。核对可见文字与可访问名称有助于用户按看到的名称操作。

Accessible name / Visible label. Matching visible text with the accessible name helps users invoke controls by label.

[↑ 63.07](#63-07) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-19"></a>

### 空值校验 · Missing input validation

[63.07　表单输入 · Form handling](project-63.md#s07)　·　`o16.19`

区分未填写、纯空白和合法零值。<br>
Distinguish missing input, whitespace and valid zero.

![空值校验 · Missing input validation](../06-编程与数据/16-小工具开发/figures/16-19.png)

图例练习 · Illustration exercise<br>
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。 区分空白与零。先查原始输入再转数字，保留合法零。<br>
Duration converter. Convert nonnegative whole minutes into hours and remainder on device. Distinguish blank from zero. Inspect raw input before numeric conversion. Preserve zero.

**初阶 · Beginner**　给社区展览做扫码导览。在“表单输入”这一步，用一个小例子说明空值校验。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show missing input validation in a small example for form handling. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分未填写、纯空白和合法零值”用在[我的输入校验消息]里。给出运用空值校验之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my validation message] — Distinguish missing input, whitespace and valid zero. Show before and after versions for missing input validation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的输入校验消息]。按“区分未填写、纯空白和合法零值”判断空值校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my validation message] for missing input validation. Apply this definition — Distinguish missing input, whitespace and valid zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 自动转换可能吞掉空值。示例是规格的一部分。

In the illustrated case — Coercion can erase missing values. Examples help define the contract.

[↑ 63.07](#63-07) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-08"></a>

## 63.08　生命周期与缓存 · Lifecycle and cache

**本节交付 · Deliverable**　过期缓存替换记录 · cache refresh log

[生命周期钩子 · Lifecycle hook](#06-05) · [过期状态 · Stale state](#o16-6) · [本地持久化 · Local persistence](#o16-15) · [内存状态 · In-memory state](#o16-25)

<a id="06-05"></a>

### 生命周期钩子 · Lifecycle hook

[63.08　生命周期与缓存 · Lifecycle and cache](project-63.md#s08)　·　`06.05`

组件创建更新销毁时的回调时机。<br>
Callback timing during component creation update and teardown.

![生命周期钩子 · Lifecycle hook](figures/06-05.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“生命周期与缓存”这一步，用一个小例子说明生命周期钩子。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show lifecycle hook in a small example for lifecycle and cache. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出过期缓存替换记录，标出生命周期钩子的依据。原练习是“标出移动应用进入后台和恢复时保存与重读草稿的位置”。写出迁移到生命周期与缓存时必须改动的一个假设。

Use [my inputs] to produce this evidence — cache refresh log. Mark an example of lifecycle hook. Compare with the reference exercise “Mark where the app saves and restores a draft across background and resume events”. Which assumption changes for lifecycle and cache?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的过期缓存替换记录]。按“组件创建更新销毁时的回调时机”判断生命周期钩子是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my cache refresh log] for lifecycle hook. Apply this definition — Callback timing during component creation update and teardown. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过早读取未布局元素会得到零宽高。

Reading unmounted elements returns zero dimensions.

[↑ 63.08](#63-08) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-6"></a>

### 过期状态 · Stale state

[63.08　生命周期与缓存 · Lifecycle and cache](project-63.md#s08)　·　`o16.6`

显示的结果仍对应上一次输入。<br>
Displayed output still corresponds to earlier input.

![过期状态 · Stale state](../06-编程与数据/16-小工具开发/figures/16-06.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 避免名单改了仍见旧组。画输入变化到重算之间的状态和按钮条件。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Prevent stale groups after edits. Map edit to recompute states and button rules.

**初阶 · Beginner**　给社区展览做扫码导览。在“生命周期与缓存”这一步，用一个小例子说明过期状态。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show stale state in a small example for lifecycle and cache. Name a clue I can find in the result.

**中阶 · Intermediate**　把“显示的结果仍对应上一次输入”用在[我的过期缓存替换记录]里。给出运用过期状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cache refresh log] — Displayed output still corresponds to earlier input. Show before and after versions for stale state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的过期缓存替换记录]。按“显示的结果仍对应上一次输入”判断过期状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my cache refresh log] for stale state. Apply this definition — Displayed output still corresponds to earlier input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 旧结果看似有效时易被复制。可重复的输入让回归检查有基准。

In the illustrated case — Stale results look usable. Repeatable inputs provide a regression baseline.

[↑ 63.08](#63-08) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-15"></a>

### 本地持久化 · Local persistence

[63.08　生命周期与缓存 · Lifecycle and cache](project-63.md#s08)　·　`o16.15`

让数据留在设备上并跨页面刷新保存。<br>
Store data on the device across page reloads.

![本地持久化 · Local persistence](../06-编程与数据/16-小工具开发/figures/16-15.png)

图例练习 · Illustration exercise<br>
原任务 做一个离线单文件网页。粘贴每行一个名字的名单，去首尾空格和空行，按原顺序编号， 同名者都保留，显示总人数。不要联网。 参考片段 清空后可撤销一次，选择彻底清除后同时丢弃撤销缓存。 按以下新条件处理 若需要刷新后恢复，必须重新说明哪项存储约定？ 对照仅内存和本地保存的清除入口、期限和说明。<br>
Original task — Build an offline single-file web page. Paste one name per line. Trim outer whitespace, ignore blank lines, number in order, retain identical names and show a total. No network calls. Reference — A normal clear can be undone once. A full page purge discards the undo buffer too. Apply this change — What if refreshing must restore the list? Compare memory-only and local retention with deletion controls, duration and notice.

**初阶 · Beginner**　给社区展览做扫码导览。在“生命周期与缓存”这一步，用一个小例子说明本地持久化。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show local persistence in a small example for lifecycle and cache. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让数据留在设备上并跨页面刷新保存”用在[我的过期缓存替换记录]里。给出运用本地持久化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cache refresh log] — Store data on the device across page reloads. Show before and after versions for local persistence. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的过期缓存替换记录]。按“让数据留在设备上并跨页面刷新保存”判断本地持久化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my cache refresh log] for local persistence. Apply this definition — Store data on the device across page reloads. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 跨刷新恢复意味着数据比当前页面活得更久。使用者需要知道谁还能看到名单以及怎样清除。

In the illustrated case — Restoration outlives the page. Users need to know who can still see the list and how to clear it.

[↑ 63.08](#63-08) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-25"></a>

### 内存状态 · In-memory state

[63.08　生命周期与缓存 · Lifecycle and cache](project-63.md#s08)　·　`o16.25`

只在当前运行环境中保留的数据。<br>
Data retained in the current running instance.

![内存状态 · In-memory state](../06-编程与数据/16-小工具开发/figures/16-25.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 说明名单保存在哪。仅在当前页面变量中维护结果，不写持久存储。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Explain where names live. Keep results in page variables without persistent storage.

**初阶 · Beginner**　给社区展览做扫码导览。在“生命周期与缓存”这一步，用一个小例子说明内存状态。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show in-memory state in a small example for lifecycle and cache. Name a clue I can find in the result.

**中阶 · Intermediate**　把“只在当前运行环境中保留的数据”用在[我的过期缓存替换记录]里。给出运用内存状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my cache refresh log] — Data retained in the current running instance. Show before and after versions for in-memory state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的过期缓存替换记录]。按“只在当前运行环境中保留的数据”判断内存状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my cache refresh log] for in-memory state. Apply this definition — Data retained in the current running instance. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 短期任务无需跨会话保留名单。

In the illustrated case — A short task needs no cross-session roster.

[↑ 63.08](#63-08) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-09"></a>

## 63.09　接口联调 · API integration

**本节交付 · Deliverable**　本地和模拟返回对照 · local and mock responses

[接口端点 · API endpoint](#t61-23) · [契约测试 · Contract test](#06-14) · [异步任务 · Async task](#o16-59) · [异步结果对象 · Promise](#o16-60) · [异步等待 · Async/await](#o16-61) · [竞态条件 · Race condition](#o16-62)

<a id="t61-23"></a>

### 接口端点 · API endpoint

[63.09　接口联调 · API integration](project-63.md#s09)　·　`T61.23`

服务为某种操作提供的具体地址。<br>
An address for a service operation.

![接口端点 · API endpoint](figures/px-61-23.png)

读取 → 书目 → 列表 · GET → Books → List

**初阶 · Beginner**　给社区展览做扫码导览。用“读取 → 书目 → 列表”演示接口端点，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show API endpoint with “GET → Books → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对接口联调，把“读取 → 书目 → 列表”换成[我的材料]里的例子。保留接口端点的关键关系，做出本地和模拟返回对照并标一处可能失败的地方。

For API integration, adapt “GET → Books → List” to [my material]. Show how API endpoint works in the new case. Produce this evidence — local and mock responses. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的本地和模拟返回对照]中的接口端点。已知“同一路径的不同动作需要区分”。为无记录、请求失败和合法空列表分别写响应与前端文案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review API endpoint in [my local and mock responses]. Use this criterion — Separate actions sharing one path. Specify missing records, failed requests and valid empty lists with corresponding UI copy. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一路径的不同动作需要区分。

Separate actions sharing one path.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[63.09　接口联调 · API integration](project-63.md#s09)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“接口联调”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show contract test in a small example for API integration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出本地和模拟返回对照，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到接口联调时必须改动的一个假设。

Use [my inputs] to produce this evidence — local and mock responses. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for API integration?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的本地和模拟返回对照]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my local and mock responses] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-59"></a>

### 异步任务 · Async task

[63.09　接口联调 · API integration](project-63.md#s09)　·　`o16.59`

结果稍后到达的工作。<br>
Work completing later.

![异步任务 · Async task](../06-编程与数据/16-小工具开发/figures/16-59.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async task”. Trace start and finish order. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“接口联调”这一步，用一个小例子说明异步任务。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show async task in a small example for API integration. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果稍后到达的工作”用在[我的本地和模拟返回对照]里。给出运用异步任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my local and mock responses] — Work completing later. Show before and after versions for async task. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的本地和模拟返回对照]。按“结果稍后到达的工作”判断异步任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my local and mock responses] for async task. Apply this definition — Work completing later. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种顺序可能相反。

In the illustrated case — Orders can reverse.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-60"></a>

### 异步结果对象 · Promise

[63.09　接口联调 · API integration](project-63.md#s09)　·　`o16.60`

表示未来成功或失败的对象。<br>
Object representing eventual outcome.

![异步结果对象 · Promise](../06-编程与数据/16-小工具开发/figures/16-60.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步结果对象」，处理两种结果。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Promise”. Handle fulfillment and rejection. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“接口联调”这一步，用一个小例子说明异步结果对象。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show promise in a small example for API integration. Name a clue I can find in the result.

**中阶 · Intermediate**　把“表示未来成功或失败的对象”用在[我的本地和模拟返回对照]里。给出运用异步结果对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my local and mock responses] — Object representing eventual outcome. Show before and after versions for promise. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的本地和模拟返回对照]。按“表示未来成功或失败的对象”判断异步结果对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my local and mock responses] for promise. Apply this definition — Object representing eventual outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败也需更新界面。

In the illustrated case — Failures need UI handling.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-61"></a>

### 异步等待 · Async/await

[63.09　接口联调 · API integration](project-63.md#s09)　·　`o16.61`

顺序书写异步流程。<br>
Sequential syntax for asynchronous work.

![异步等待 · Async/await](../06-编程与数据/16-小工具开发/figures/16-61.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步等待」，分开两次调用。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async/await”. Separate the invocations. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“接口联调”这一步，用一个小例子说明异步等待。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show async/await in a small example for API integration. Name a clue I can find in the result.

**中阶 · Intermediate**　把“顺序书写异步流程”用在[我的本地和模拟返回对照]里。给出运用异步等待之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my local and mock responses] — Sequential syntax for asynchronous work. Show before and after versions for async/await. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的本地和模拟返回对照]。按“顺序书写异步流程”判断异步等待是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my local and mock responses] for async/await. Apply this definition — Sequential syntax for asynchronous work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单次等待不排列所有调用。

In the illustrated case — Await does not order separate calls.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[63.09　接口联调 · API integration](project-63.md#s09)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“接口联调”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show race condition in a small example for API integration. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的本地和模拟返回对照]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my local and mock responses] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的本地和模拟返回对照]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my local and mock responses] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 63.09](#63-09) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-10"></a>

## 63.10　授权与最少采集 · Consent and minimisation

**本节交付 · Deliverable**　拒绝授权后的参观路径 · guest route

[身份验证 · Authentication](#x40-2a) · [授权 · Authorization](#x40-2b) · [最小权限 · Least privilege](#40-10) · [数据最小化 · Data minimization](#40-12) · [脱敏审查 · Redaction review](#08-15)

<a id="x40-2a"></a>

### 身份验证 · Authentication

[63.10　授权与最少采集 · Consent and minimisation](project-63.md#s10)　·　`x40-2a`

核实访问者所声明的身份。<br>
Checking a claimed identity.

![身份验证 · Authentication](figures/x40-2a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以授权与最少采集为例，用两句话对比“身份验证 / 授权”。哪一处体现身份验证？

Create a scan-to-guide exhibition experience. Contrast “Authentication / Authorization” in consent and minimisation in two sentences. Point to authentication.

**中阶 · Intermediate**　为授权与最少采集做一份拒绝授权后的参观路径。把[我的材料]按“身份验证 / 授权”分列，标出需要同时考虑两者的地方。

Produce this evidence for consent and minimisation — guest route. Sort [my material] under “Authentication / Authorization”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的拒绝授权后的参观路径]。如果把“身份验证 / 授权”混用，哪项判断会变？用一个边界例、一项可观察证据解释身份验证的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my guest route]. Which decision changes if “Authentication / Authorization” are confused? Give a borderline case, an observable test for authentication and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　身份验证 / 授权。核实身份之后仍要检查所请求动作的权限。

Authentication / Authorization. A verified identity still needs permission for a requested action.

[↑ 63.10](#63-10) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2b"></a>

### 授权 · Authorization

[63.10　授权与最少采集 · Consent and minimisation](project-63.md#s10)　·　`x40-2b`

确认该身份可以进行哪些操作。<br>
Determining which actions an identity may perform.

![授权 · Authorization](figures/x40-2b.png)

**初阶 · Beginner**　给社区展览做扫码导览。以授权与最少采集为例，用两句话对比“授权 / 身份验证”。哪一处体现授权？

Create a scan-to-guide exhibition experience. Contrast “Authorization / Authentication” in consent and minimisation in two sentences. Point to authorization.

**中阶 · Intermediate**　为授权与最少采集做一份拒绝授权后的参观路径。把[我的材料]按“授权 / 身份验证”分列，标出需要同时考虑两者的地方。

Produce this evidence for consent and minimisation — guest route. Sort [my material] under “Authorization / Authentication”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的拒绝授权后的参观路径]。如果把“授权 / 身份验证”混用，哪项判断会变？用一个边界例、一项可观察证据解释授权的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my guest route]. Which decision changes if “Authorization / Authentication” are confused? Give a borderline case, an observable test for authorization and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　授权 / 身份验证。核实身份之后仍要检查所请求动作的权限。

Authorization / Authentication. A verified identity still needs permission for a requested action.

[↑ 63.10](#63-10) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[63.10　授权与最少采集 · Consent and minimisation](project-63.md#s10)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“授权与最少采集”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show least privilege in a small example for consent and minimisation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝授权后的参观路径，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到授权与最少采集时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest route. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for consent and minimisation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的拒绝授权后的参观路径]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my guest route] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 63.10](#63-10) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[63.10　授权与最少采集 · Consent and minimisation](project-63.md#s10)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“授权与最少采集”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show data minimization in a small example for consent and minimisation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝授权后的参观路径，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到授权与最少采集时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest route. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for consent and minimisation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的拒绝授权后的参观路径]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my guest route] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 63.10](#63-10) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-15"></a>

### 脱敏审查 · Redaction review

[63.10　授权与最少采集 · Consent and minimisation](project-63.md#s10)　·　`08.15`

上传前移除敏感个人信息。<br>
Removing sensitive personal data before upload.

![脱敏审查 · Redaction review](figures/08-15.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“授权与最少采集”这一步，用一个小例子说明脱敏审查。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show redaction review in a small example for consent and minimisation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出拒绝授权后的参观路径，标出脱敏审查的依据。原练习是“扫描文本替换姓名电话和账号为占位符”。写出迁移到授权与最少采集时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest route. Mark an example of redaction review. Compare with the reference exercise “Scan the text and replace names phones and IDs with placeholders”. Which assumption changes for consent and minimisation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的拒绝授权后的参观路径]。按“上传前移除敏感个人信息”判断脱敏审查是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my guest route] for redaction review. Apply this definition — Removing sensitive personal data before upload. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　敏感信息进入云端可能被日志留存。

Sensitive data in the cloud may persist in logs.

[↑ 63.10](#63-10) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-11"></a>

## 63.11　图片与导览文案 · Images and interpretation

**本节交付 · Deliverable**　一张双语展签 · bilingual exhibit label

[替代文字 · Alt text](#56-01) · [短句改写 · Short sentence rewrite](#56-09) · [展签 · Label](#19-10) · [对象存储 · Object storage](#t61-28)

<a id="56-01"></a>

### 替代文字 · Alt text

[63.11　图片与导览文案 · Images and interpretation](project-63.md#s11)　·　`56.01`

替图片写的简短文字说明。<br>
A short written description of an image.

![替代文字 · Alt text](figures/56-01.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“图片与导览文案”这一步，用一个小例子说明替代文字。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show alt text in a small example for images and interpretation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一张双语展签，标出替代文字的依据。原练习是“为信息图写一句说明并另附长描述”。写出迁移到图片与导览文案时必须改动的一个假设。

Use [my inputs] to produce this evidence — bilingual exhibit label. Mark an example of alt text. Compare with the reference exercise “Write a concise alt label and add a long description for the infographic”. Which assumption changes for images and interpretation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的一张双语展签]。按“替图片写的简短文字说明”判断替代文字是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my bilingual exhibit label] for alt text. Apply this definition — A short written description of an image. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。

Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart.

[↑ 63.11](#63-11) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-09"></a>

### 短句改写 · Short sentence rewrite

[63.11　图片与导览文案 · Images and interpretation](project-63.md#s11)　·　`56.09`

把长句拆成简单句。<br>
Breaking long sentences into simple ones.

![短句改写 · Short sentence rewrite](figures/56-09.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“图片与导览文案”这一步，用一个小例子说明短句改写。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show short sentence rewrite in a small example for images and interpretation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一张双语展签，标出短句改写的依据。原练习是“把复合从句改成两个短句”。写出迁移到图片与导览文案时必须改动的一个假设。

Use [my inputs] to produce this evidence — bilingual exhibit label. Mark an example of short sentence rewrite. Compare with the reference exercise “Turn the compound clause into two short sentences”. Which assumption changes for images and interpretation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的一张双语展签]。按“把长句拆成简单句”判断短句改写是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my bilingual exhibit label] for short sentence rewrite. Apply this definition — Breaking long sentences into simple ones. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长句增加工作记忆负担。

Long sentences overload working memory.

[↑ 63.11](#63-11) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="19-10"></a>

### 展签 · Label

[63.11　图片与导览文案 · Images and interpretation](project-63.md#s11)　·　`19.10`

贴在展品旁说明名称作者和背景的短文。<br>
A short text beside a work giving title, maker, and context.

![展签 · Label](figures/19-10.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“图片与导览文案”这一步，用一个小例子说明展签。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show label in a small example for images and interpretation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出一张双语展签，标出展签的依据。原练习是“用简洁句子写出作品名称创作者年代和一句背景”。写出迁移到图片与导览文案时必须改动的一个假设。

Use [my inputs] to produce this evidence — bilingual exhibit label. Mark an example of label. Compare with the reference exercise “Write title, creator, date, and one contextual sentence plainly”. Which assumption changes for images and interpretation?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的一张双语展签]。按“贴在展品旁说明名称作者和背景的短文”判断展签是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my bilingual exhibit label] for label. Apply this definition — A short text beside a work giving title, maker, and context. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　信息过少无法帮助观众理解作品。

Too little information prevents audience comprehension.

[↑ 63.11](#63-11) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-28"></a>

### 对象存储 · Object storage

[63.11　图片与导览文案 · Images and interpretation](project-63.md#s11)　·　`T61.28`

通过对象键管理图片等文件。<br>
Address file objects by keys.

![对象存储 · Object storage](figures/px-61-28.png)

图片 → 对象键 → 授权读取 · Image → Key → Allowed read

**初阶 · Beginner**　给社区展览做扫码导览。用“图片 → 对象键 → 授权读取”演示对象存储，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show object storage with “Image → Key → Allowed read”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对图片与导览文案，把“图片 → 对象键 → 授权读取”换成[我的材料]里的例子。保留对象存储的关键关系，做出一张双语展签并标一处可能失败的地方。

For images and interpretation, adapt “Image → Key → Allowed read” to [my material]. Show how object storage works in the new case. Produce this evidence — bilingual exhibit label. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的一张双语展签]中的对象存储。已知“文件名相同也应防止覆盖无关对象”。替换同名图片，检查历史文章引用的对象版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review object storage in [my bilingual exhibit label]. Use this criterion — Equal filenames should not overwrite other objects. Replace an image under the same name and inspect the version used in an older article. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　文件名相同也应防止覆盖无关对象。

Equal filenames should not overwrite other objects.

[↑ 63.11](#63-11) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-12"></a>

## 63.12　收藏与失败恢复 · Favourites and recovery

**本节交付 · Deliverable**　重复点击结果 · repeated tap result

[幂等性 · Idempotency](#06-04) · [可撤销操作 · Undoable action](#o16-9) · [乐观更新 · Optimistic update](#o16-42) · [冲突解决 · Conflict resolution](#t62-06)

<a id="06-04"></a>

### 幂等性 · Idempotency

[63.12　收藏与失败恢复 · Favourites and recovery](project-63.md#s12)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“收藏与失败恢复”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show idempotency in a small example for favourites and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出重复点击结果，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到收藏与失败恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — repeated tap result. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for favourites and recovery?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的重复点击结果]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my repeated tap result] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 63.12](#63-12) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-9"></a>

### 可撤销操作 · Undoable action

[63.12　收藏与失败恢复 · Favourites and recovery](project-63.md#s12)　·　`o16.9`

允许用户恢复到改动前的状态。<br>
Allow restoration of the prior state.

![可撤销操作 · Undoable action](../06-编程与数据/16-小工具开发/figures/16-09.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 处理空名单与误清空。空名单显示提示，非空清除前允许取消。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Handle empty input and accidental clear. Explain empty input and let users cancel clearing.

**初阶 · Beginner**　给社区展览做扫码导览。在“收藏与失败恢复”这一步，用一个小例子说明可撤销操作。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show undoable action in a small example for favourites and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许用户恢复到改动前的状态”用在[我的重复点击结果]里。给出运用可撤销操作之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my repeated tap result] — Allow restoration of the prior state. Show before and after versions for undoable action. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的重复点击结果]。按“允许用户恢复到改动前的状态”判断可撤销操作是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my repeated tap result] for undoable action. Apply this definition — Allow restoration of the prior state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 取消比事后恢复更少依赖备份。可重复的输入让回归检查有基准。

In the illustrated case — Canceling avoids relying on backups. Repeatable inputs provide a regression baseline.

[↑ 63.12](#63-12) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-42"></a>

### 乐观更新 · Optimistic update

[63.12　收藏与失败恢复 · Favourites and recovery](project-63.md#s12)　·　`o16.42`

确认写入前先改界面。<br>
Updating UI before confirmation.

![乐观更新 · Optimistic update](../06-编程与数据/16-小工具开发/figures/16-42.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「乐观更新」， 模拟保存失败恢复。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Optimistic update”. Simulate failed save and restore. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“收藏与失败恢复”这一步，用一个小例子说明乐观更新。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show optimistic update in a small example for favourites and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“确认写入前先改界面”用在[我的重复点击结果]里。给出运用乐观更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my repeated tap result] — Updating UI before confirmation. Show before and after versions for optimistic update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的重复点击结果]。按“确认写入前先改界面”判断乐观更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my repeated tap result] for optimistic update. Apply this definition — Updating UI before confirmation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 界面可能领先存储。

In the illustrated case — UI can outrun storage.

[↑ 63.12](#63-12) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-06"></a>

### 冲突解决 · Conflict resolution

[63.12　收藏与失败恢复 · Favourites and recovery](project-63.md#s12)　·　`T62.06`

处理同一记录的并发修改。<br>
Reconcile concurrent changes to one record.

![冲突解决 · Conflict resolution](figures/px-62-06.png)

两稿 → 对照 → 合并 · A + B → Diff → Merge

**初阶 · Beginner**　给社区展览做扫码导览。用“两稿 → 对照 → 合并”演示冲突解决，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show conflict resolution with “A + B → Diff → Merge”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对收藏与失败恢复，把“两稿 → 对照 → 合并”换成[我的材料]里的例子。保留冲突解决的关键关系，做出重复点击结果并标一处可能失败的地方。

For favourites and recovery, adapt “A + B → Diff → Merge” to [my material]. Show how conflict resolution works in the new case. Produce this evidence — repeated tap result. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的重复点击结果]中的冲突解决。已知“仅凭最后时间可能丢掉一方修改”。手机改地点，平板改备注，再模拟双方同时改备注。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review conflict resolution in [my repeated tap result]. Use this criterion — Last-write wins can discard a change. Merge separate location and note edits, then compare conflicting note edits. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　仅凭最后时间可能丢掉一方修改。

Last-write wins can discard a change.

[↑ 63.12](#63-12) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-13"></a>

## 63.13　分包与性能 · Packages and speed

**本节交付 · Deliverable**　入口包资源表 · entry bundle manifest

[分包加载 · Subpackages](#t63-06) · [延迟加载 · Lazy loading](#t61-32) · [尾沿防抖 · Trailing debounce](#x06-3a)

<a id="t63-06"></a>

### 分包加载 · Subpackages

[63.13　分包与性能 · Packages and speed](project-63.md#s13)　·　`T63.06`

把部分功能资源划入按需加载的包。<br>
Group feature assets into on-demand packages.

![分包加载 · Subpackages](figures/px-63-06.png)

首页 → 展厅包 → 讲解 · Home → Hall → Guide

**初阶 · Beginner**　给社区展览做扫码导览。用“首页 → 展厅包 → 讲解”演示分包加载，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show subpackages with “Home → Hall → Guide”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对分包与性能，把“首页 → 展厅包 → 讲解”换成[我的材料]里的例子。保留分包加载的关键关系，做出入口包资源表并标一处可能失败的地方。

For packages and speed, adapt “Home → Hall → Guide” to [my material]. Show how subpackages works in the new case. Produce this evidence — entry bundle manifest. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的入口包资源表]中的分包加载。已知“直达子页也要验证资源能否取得”。讲解包暂时不可用时保留基础展签。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review subpackages in [my entry bundle manifest]. Use this criterion — Check resources when entering a subpage directly. Keep the label readable when the narration package fails. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　直达子页也要验证资源能否取得。

Check resources when entering a subpage directly.

[↑ 63.13](#63-13) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-32"></a>

### 延迟加载 · Lazy loading

[63.13　分包与性能 · Packages and speed](project-63.md#s13)　·　`T61.32`

等接近需要时再取资源。<br>
Defer fetching until content is nearly needed.

![延迟加载 · Lazy loading](figures/px-61-32.png)

滚动 → 接近视口 → 取图 · Scroll → Near view → Fetch

**初阶 · Beginner**　给社区展览做扫码导览。用“滚动 → 接近视口 → 取图”演示延迟加载，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show lazy loading with “Scroll → Near view → Fetch”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对分包与性能，把“滚动 → 接近视口 → 取图”换成[我的材料]里的例子。保留延迟加载的关键关系，做出入口包资源表并标一处可能失败的地方。

For packages and speed, adapt “Scroll → Near view → Fetch” to [my material]. Show how lazy loading works in the new case. Produce this evidence — entry bundle manifest. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的入口包资源表]中的延迟加载。已知“首屏关键图通常不宜等待滚动”。区分首屏主图与第十张卡，比较两者推迟请求的代价。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review lazy loading in [my entry bundle manifest]. Use this criterion — Do not make essential initial content wait for scrolling. Compare the cost of delaying the hero image and the tenth card. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　首屏关键图通常不宜等待滚动。

Do not make essential initial content wait for scrolling.

[↑ 63.13](#63-13) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-3a"></a>

### 尾沿防抖 · Trailing debounce

[63.13　分包与性能 · Packages and speed](project-63.md#s13)　·　`x06-3a`

事件连续触发时只执行最后一次。<br>
Only execute the last event in a burst.

![尾沿防抖 · Trailing debounce](figures/x06-3a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以分包与性能为例，用两句话对比“尾沿防抖 / 节流”。哪一处体现尾沿防抖？

Create a scan-to-guide exhibition experience. Contrast “Trailing debounce / Throttle” in packages and speed in two sentences. Point to trailing debounce.

**中阶 · Intermediate**　为分包与性能做一份入口包资源表。把[我的材料]按“尾沿防抖 / 节流”分列，标出需要同时考虑两者的地方。

Produce this evidence for packages and speed — entry bundle manifest. Sort [my material] under “Trailing debounce / Throttle”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的入口包资源表]。如果把“尾沿防抖 / 节流”混用，哪项判断会变？用一个边界例、一项可观察证据解释尾沿防抖的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my entry bundle manifest]. Which decision changes if “Trailing debounce / Throttle” are confused? Give a borderline case, an observable test for trailing debounce and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　尾沿防抖 / 节流。搜索框等待停顿，滚动反馈则可能需要持续更新。

Trailing debounce / Throttle. Search can wait for a pause while scrolling may need ongoing feedback.

[↑ 63.13](#63-13) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-14"></a>

## 63.14　无障碍走查 · Accessibility walkthrough

**本节交付 · Deliverable**　非视觉浏览顺序 · nonvisual reading order

[焦点顺序 · Focus order](#56-05) · [朗读断句 · Reader phrasing](#56-06) · [对比度 · Contrast ratio](#56-07) · [触控目标 · Touch target](#56-10) · [微文案 · Microcopy](#x37-8a)

<a id="56-05"></a>

### 焦点顺序 · Focus order

[63.14　无障碍走查 · Accessibility walkthrough](project-63.md#s14)　·　`56.05`

键盘 Tab 键的访问次序。<br>
The sequence reached by pressing Tab.

![焦点顺序 · Focus order](figures/56-05.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“无障碍走查”这一步，用一个小例子说明焦点顺序。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show focus order in a small example for accessibility walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出非视觉浏览顺序，标出焦点顺序的依据。原练习是“调整按钮 DOM 顺序使 Tab 合理”。写出迁移到无障碍走查时必须改动的一个假设。

Use [my inputs] to produce this evidence — nonvisual reading order. Mark an example of focus order. Compare with the reference exercise “Reorder buttons so Tab follows the layout”. Which assumption changes for accessibility walkthrough?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的非视觉浏览顺序]。按“键盘 Tab 键的访问次序”判断焦点顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my nonvisual reading order] for focus order. Apply this definition — The sequence reached by pressing Tab. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳错焦点会让表单难以完成。

Wrong focus jumps make forms hard to finish.

[↑ 63.14](#63-14) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-06"></a>

### 朗读断句 · Reader phrasing

[63.14　无障碍走查 · Accessibility walkthrough](project-63.md#s14)　·　`56.06`

屏幕阅读器如何停顿与分组。<br>
How a screen reader pauses and groups content.

![朗读断句 · Reader phrasing](figures/56-06.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“无障碍走查”这一步，用一个小例子说明朗读断句。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show reader phrasing in a small example for accessibility walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出非视觉浏览顺序，标出朗读断句的依据。原练习是“实际试听地址中的地名、门牌和邮编如何分组”。写出迁移到无障碍走查时必须改动的一个假设。

Use [my inputs] to produce this evidence — nonvisual reading order. Mark an example of reader phrasing. Compare with the reference exercise “Listen to how a reader groups the place, building number and postal code”. Which assumption changes for accessibility walkthrough?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的非视觉浏览顺序]。按“屏幕阅读器如何停顿与分组”判断朗读断句是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my nonvisual reading order] for reader phrasing. Apply this definition — How a screen reader pauses and groups content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　整段连读会混淆数字与文字。

Continuous reading blurs numbers and words.

[↑ 63.14](#63-14) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-07"></a>

### 对比度 · Contrast ratio

[63.14　无障碍走查 · Accessibility walkthrough](project-63.md#s14)　·　`56.07`

依据两种颜色的相对亮度计算的比值。<br>
Ratio computed from the relative luminances of two colors.

![对比度 · Contrast ratio](figures/56-07.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“无障碍走查”这一步，用一个小例子说明对比度。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show contrast ratio in a small example for accessibility walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出非视觉浏览顺序，标出对比度的依据。原练习是“比较同一背景上两种文字颜色，记录实测比值”。写出迁移到无障碍走查时必须改动的一个假设。

Use [my inputs] to produce this evidence — nonvisual reading order. Mark an example of contrast ratio. Compare with the reference exercise “Compare two text colors on one background and record measured ratios”. Which assumption changes for accessibility walkthrough?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的非视觉浏览顺序]。按“依据两种颜色的相对亮度计算的比值”判断对比度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my nonvisual reading order] for contrast ratio. Apply this definition — Ratio computed from the relative luminances of two colors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　低对比让弱视者费力辨认。

Low contrast strains low-vision readers.

[↑ 63.14](#63-14) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-10"></a>

### 触控目标 · Touch target

[63.14　无障碍走查 · Accessibility walkthrough](project-63.md#s14)　·　`56.10`

屏幕上响应触摸的区域。<br>
An area on screen that responds to touch.

![触控目标 · Touch target](figures/56-10.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“无障碍走查”这一步，用一个小例子说明触控目标。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show touch target in a small example for accessibility walkthrough. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出非视觉浏览顺序，标出触控目标的依据。原练习是“画出图标与可点击边界，检查相邻区域是否重叠”。写出迁移到无障碍走查时必须改动的一个假设。

Use [my inputs] to produce this evidence — nonvisual reading order. Mark an example of touch target. Compare with the reference exercise “Outline icons and their hit areas and check neighboring targets for overlap”. Which assumption changes for accessibility walkthrough?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的非视觉浏览顺序]。按“屏幕上响应触摸的区域”判断触控目标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my nonvisual reading order] for touch target. Apply this definition — An area on screen that responds to touch. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标太小会误触相邻项。

Targets that are too small cause accidental taps.

[↑ 63.14](#63-14) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8a"></a>

### 微文案 · Microcopy

[63.14　无障碍走查 · Accessibility walkthrough](project-63.md#s14)　·　`x37-8a`

按钮提示等短文本的措辞。<br>
Wording of short texts like buttons and hints.

![微文案 · Microcopy](figures/x37-8a.png)

**初阶 · Beginner**　给社区展览做扫码导览。以无障碍走查为例，用两句话对比“微文案 / 新手引导”。哪一处体现微文案？

Create a scan-to-guide exhibition experience. Contrast “Microcopy / Onboarding tour” in accessibility walkthrough in two sentences. Point to microcopy.

**中阶 · Intermediate**　为无障碍走查做一份非视觉浏览顺序。把[我的材料]按“微文案 / 新手引导”分列，标出需要同时考虑两者的地方。

Produce this evidence for accessibility walkthrough — nonvisual reading order. Sort [my material] under “Microcopy / Onboarding tour”. Flag a decision that needs both.

**高阶 · Advanced**　作为小程序开发者复核[我的非视觉浏览顺序]。如果把“微文案 / 新手引导”混用，哪项判断会变？用一个边界例、一项可观察证据解释微文案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my nonvisual reading order]. Which decision changes if “Microcopy / Onboarding tour” are confused? Give a borderline case, an observable test for microcopy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　微文案 / 新手引导。局部文字解释眼前动作，完整引导还要安排顺序。

Microcopy / Onboarding tour. Local copy explains one action while onboarding sequences several.

[↑ 63.14](#63-14) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-15"></a>

## 63.15　真机和弱网测试 · Devices and weak networks

**本节交付 · Deliverable**　弱网回放记录 · slow network replay

[体验版 · Trial build](#t63-07) · [连接状态 · Connection status](#40-14) · [回归测试 · Regression testing](#o17-9) · [偶发失败 · Flaky test](#o17-68) · [超时 · Timeout](#o17-74)

<a id="t63-07"></a>

### 体验版 · Trial build

[63.15　真机和弱网测试 · Devices and weak networks](project-63.md#s15)　·　`T63.07`

供指定体验者在正式发布前检查的版本。<br>
A pre-release build for selected testers.

![体验版 · Trial build](figures/px-63-07.png)

开发 → 体验 → 评审 · Dev → Trial → Review

**初阶 · Beginner**　给社区展览做扫码导览。用“开发 → 体验 → 评审”演示体验版，让我指出在哪一步可以看出效果。

Create a scan-to-guide exhibition experience. Show trial build with “Dev → Trial → Review”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对真机和弱网测试，把“开发 → 体验 → 评审”换成[我的材料]里的例子。保留体验版的关键关系，做出弱网回放记录并标一处可能失败的地方。

For devices and weak networks, adapt “Dev → Trial → Review” to [my material]. Show how trial build works in the new case. Produce this evidence — slow network replay. Mark one possible failure.

**高阶 · Advanced**　作为小程序开发者，审查[我的弱网回放记录]中的体验版。已知“工具预览无法覆盖真机分享路径”。用非开发者视角记录预览版本和真机差异。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a mini-program developer, review trial build in [my slow network replay]. Use this criterion — Preview alone misses real device entry paths. Compare preview and device as a non-developer. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　工具预览无法覆盖真机分享路径。

Preview alone misses real device entry paths.

[↑ 63.15](#63-15) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-14"></a>

### 连接状态 · Connection status

[63.15　真机和弱网测试 · Devices and weak networks](project-63.md#s15)　·　`40.14`

设备与网络各段是否可用的记录。<br>
A record of which parts of a device’s network connection are available.

![连接状态 · Connection status](figures/40-14.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“真机和弱网测试”这一步，用一个小例子说明连接状态。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show connection status in a small example for devices and weak networks. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出弱网回放记录，标出连接状态的依据。原练习是“把虚构设备的无线连接状态和联网状态分列”。写出迁移到真机和弱网测试时必须改动的一个假设。

Use [my inputs] to produce this evidence — slow network replay. Mark an example of connection status. Compare with the reference exercise “Separate Wi-Fi status from internet availability for fictional devices”. Which assumption changes for devices and weak networks?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的弱网回放记录]。按“设备与网络各段是否可用的记录”判断连接状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my slow network replay] for connection status. Apply this definition — A record of which parts of a device’s network connection are available. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　连上路由器不代表有外网，分列可以避免把两段故障混为一谈。

Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment.

[↑ 63.15](#63-15) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-9"></a>

### 回归测试 · Regression testing

[63.15　真机和弱网测试 · Devices and weak networks](project-63.md#s15)　·　`o17.9`

改动后复查已有行为是否仍然正确。<br>
Recheck existing behavior after a change.

![回归测试 · Regression testing](../06-编程与数据/17-报错排查/figures/17-09.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape versus validity.

**初阶 · Beginner**　给社区展览做扫码导览。在“真机和弱网测试”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show regression testing in a small example for devices and weak networks. Name a clue I can find in the result.

**中阶 · Intermediate**　把“改动后复查已有行为是否仍然正确”用在[我的弱网回放记录]里。给出运用回归测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my slow network replay] — Recheck existing behavior after a change. Show before and after versions for regression testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的弱网回放记录]。按“改动后复查已有行为是否仍然正确”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my slow network replay] for regression testing. Apply this definition — Recheck existing behavior after a change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 格式匹配不代表日期存在。日期解析成功也可能写错月份。

In the illustrated case — A valid pattern may be an impossible date. Parsing may silently swap month and day.

[↑ 63.15](#63-15) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-68"></a>

### 偶发失败 · Flaky test

[63.15　真机和弱网测试 · Devices and weak networks](project-63.md#s15)　·　`o17.68`

同一版本结果不稳定。<br>
Inconsistent outcome without code changes.

![偶发失败 · Flaky test](../06-编程与数据/17-报错排查/figures/17-68.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「偶发失败」， 记录重复运行结果。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Flaky test”. Repeat and log outcomes. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“真机和弱网测试”这一步，用一个小例子说明偶发失败。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show flaky test in a small example for devices and weak networks. Name a clue I can find in the result.

**中阶 · Intermediate**　把“同一版本结果不稳定”用在[我的弱网回放记录]里。给出运用偶发失败之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my slow network replay] — Inconsistent outcome without code changes. Show before and after versions for flaky test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的弱网回放记录]。按“同一版本结果不稳定”判断偶发失败是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my slow network replay] for flaky test. Apply this definition — Inconsistent outcome without code changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 一次通过不足以结案。

In the illustrated case — One pass cannot close the issue.

[↑ 63.15](#63-15) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-74"></a>

### 超时 · Timeout

[63.15　真机和弱网测试 · Devices and weak networks](project-63.md#s15)　·　`o17.74`

等待超过设定期限。<br>
Wait exceeded a limit.

![超时 · Timeout](../06-编程与数据/17-报错排查/figures/17-74.png)

图例练习 · Illustration exercise<br>
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」， 记录超时前最后步骤。展示关键一步和预期结果。<br>
A local export test passes alone but sometimes fails in the suite using a shared temp name. Focus on “Timeout”. Log last completed step. Show the key step and its result.

**初阶 · Beginner**　给社区展览做扫码导览。在“真机和弱网测试”这一步，用一个小例子说明超时。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show timeout in a small example for devices and weak networks. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等待超过设定期限”用在[我的弱网回放记录]里。给出运用超时之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my slow network replay] — Wait exceeded a limit. Show before and after versions for timeout. Mark one change and explain how to check it.

**高阶 · Advanced**　请以小程序开发者的视角审查[我的弱网回放记录]。按“等待超过设定期限”判断超时是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my slow network replay] for timeout. Apply this definition — Wait exceeded a limit. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 延长等待可能遮住问题。

In the illustrated case — Longer waits can hide faults.

[↑ 63.15](#63-15) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-16"></a>

## 63.16　审核与交付 · Review and delivery

**本节交付 · Deliverable**　体验版审核包 · review bundle

[验收标准 · Acceptance criteria](#21-12) · [变更日志 · Changelog](#05-14) · [语义化版本 · Semantic versioning](#06-13)

<a id="21-12"></a>

### 验收标准 · Acceptance criteria

[63.16　审核与交付 · Review and delivery](project-63.md#s16)　·　`21.12`

交付物必须满足的可验证条件清单。<br>
Verifiable conditions a deliverable must meet.

![验收标准 · Acceptance criteria](figures/21-12.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“审核与交付”这一步，用一个小例子说明验收标准。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show acceptance criteria in a small example for review and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出体验版审核包，标出验收标准的依据。原练习是“在合同附件里逐条写明可测试的指标”。写出迁移到审核与交付时必须改动的一个假设。

Use [my inputs] to produce this evidence — review bundle. Mark an example of acceptance criteria. Compare with the reference exercise “Write testable metrics as contract annex items”. Which assumption changes for review and delivery?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的体验版审核包]。按“交付物必须满足的可验证条件清单”判断验收标准是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my review bundle] for acceptance criteria. Apply this definition — Verifiable conditions a deliverable must meet. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模糊的验收描述会在付款时引发争议。

Vague acceptance language invites payment disputes later.

[↑ 63.16](#63-16) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[63.16　审核与交付 · Review and delivery](project-63.md#s16)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“审核与交付”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show changelog in a small example for review and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出体验版审核包，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到审核与交付时必须改动的一个假设。

Use [my inputs] to produce this evidence — review bundle. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for review and delivery?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的体验版审核包]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my review bundle] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 63.16](#63-16) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[63.16　审核与交付 · Review and delivery](project-63.md#s16)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“审核与交付”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show semantic versioning in a small example for review and delivery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出体验版审核包，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到审核与交付时必须改动的一个假设。

Use [my inputs] to produce this evidence — review bundle. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for review and delivery?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的体验版审核包]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my review bundle] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 63.16](#63-16) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="63-17"></a>

## 63.17　运行反馈与版本维护 · Feedback and updates

**本节交付 · Deliverable**　失效入口修复单 · broken entry repair

[事件埋点 · Event tracking](#38-02) · [反馈聚类 · Feedback clustering](#05-16) · [告警阈值 · Alert threshold](#40-05) · [事后复盘 · Post-incident review](#40-07)

<a id="38-02"></a>

### 事件埋点 · Event tracking

[63.17　运行反馈与版本维护 · Feedback and updates](project-63.md#s17)　·　`38.02`

记录用户行为的数据采集点设计。<br>
Design of data capture points for user behavior.

![事件埋点 · Event tracking](figures/38-02.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“运行反馈与版本维护”这一步，用一个小例子说明事件埋点。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show event tracking in a small example for feedback and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失效入口修复单，标出事件埋点的依据。原练习是“为关键转化动作定义事件名、参数和触发时机”。写出迁移到运行反馈与版本维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — broken entry repair. Mark an example of event tracking. Compare with the reference exercise “Define event names, parameters, and trigger timing for key actions”. Which assumption changes for feedback and updates?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的失效入口修复单]。按“记录用户行为的数据采集点设计”判断事件埋点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my broken entry repair] for event tracking. Apply this definition — Design of data capture points for user behavior. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏埋或错埋会让后续分析缺少必要字段。

Missing or wrong events leave later analysis without needed fields.

[↑ 63.17](#63-17) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-16"></a>

### 反馈聚类 · Feedback clustering

[63.17　运行反馈与版本维护 · Feedback and updates](project-63.md#s17)　·　`05.16`

把零散意见按主题归并成可行动类别。<br>
Merging scattered comments into actionable themes.

![反馈聚类 · Feedback clustering](figures/05-16.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“运行反馈与版本维护”这一步，用一个小例子说明反馈聚类。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show feedback clustering in a small example for feedback and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失效入口修复单，标出反馈聚类的依据。原练习是“用关键词把投诉分成支付卡顿和界面混乱”。写出迁移到运行反馈与版本维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — broken entry repair. Mark an example of feedback clustering. Compare with the reference exercise “Sort complaints into payment lag and UI confusion by keywords”. Which assumption changes for feedback and updates?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的失效入口修复单]。按“把零散意见按主题归并成可行动类别”判断反馈聚类是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my broken entry repair] for feedback clustering. Apply this definition — Merging scattered comments into actionable themes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　逐条处理会淹没在噪音里抓不住重点。

Handling one by one drowns in noise and misses priorities.

[↑ 63.17](#63-17) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[63.17　运行反馈与版本维护 · Feedback and updates](project-63.md#s17)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“运行反馈与版本维护”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show alert threshold in a small example for feedback and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失效入口修复单，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到运行反馈与版本维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — broken entry repair. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for feedback and updates?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的失效入口修复单]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my broken entry repair] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 63.17](#63-17) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[63.17　运行反馈与版本维护 · Feedback and updates](project-63.md#s17)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　给社区展览做扫码导览。在“运行反馈与版本维护”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Create a scan-to-guide exhibition experience. Show post-incident review in a small example for feedback and updates. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出失效入口修复单，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到运行反馈与版本维护时必须改动的一个假设。

Use [my inputs] to produce this evidence — broken entry repair. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for feedback and updates?

**高阶 · Advanced**　请以小程序开发者的视角审查[我的失效入口修复单]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a mini-program developer, review [my broken entry repair] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 63.17](#63-17) · [项目 · Project](project-63.md) · [总目录 · All studios](PROJECTS.md)

[63　微信小程序开发 · WeChat mini programs](project-63.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p63)

[63.01–63.17](cards-63-1.md)
