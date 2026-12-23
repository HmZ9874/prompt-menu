<a id="start"></a>

# 63　微信小程序开发 · WeChat mini programs

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**给社区展览做扫码导览 · Create a scan-to-guide exhibition experience**

17 个小分区 · units　/　73 张图解卡 · illustrated cards　/　[63.01–63.17](cards-63-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　选两件虚构展品，给每件一个编号、讲解和图片说明。<br>
   Choose two fictional exhibits with IDs, descriptions and image alternatives.

2. **试作 · Prototype**　用开发工具做列表、展品详情和收藏，先读取本地 JSON，再切到模拟接口。<br>
   Build list, detail and favourites in the developer tool. Start with local JSON and then a mock endpoint.

3. **测试 · Test**　从分享直达第二件，返回时能回列表。无效编号显示重新选择，弱网不重复收藏。<br>
   Deep-link to exhibit two and return to the list. Handle invalid IDs and slow-network duplicate taps.

4. **交付 · Deliver**　真机预览记录、入口参数表、审核材料草案、发布与撤回清单<br>
   device preview, entry parameters, review draft and release and withdrawal checklist

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想给社区展览做扫码导览。选两件虚构展品，给每件一个编号、讲解和图片说明。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Create a scan-to-guide exhibition experience. Choose two fictional exhibits with IDs, descriptions and image alternatives. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，用开发工具做列表、展品详情和收藏，先读取本地 JSON，再切到模拟接口。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Build list, detail and favourites in the developer tool. Start with local JSON and then a mock endpoint. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是小程序开发者，请复核[试作与原始记录]。从分享直达第二件，返回时能回列表。无效编号显示重新选择，弱网不重复收藏。再考虑一个变化——分享链接指向已撤展的 B02。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括真机预览记录、入口参数表、审核材料草案、发布与撤回清单。

Act as a mini-program developer. Review [prototype and raw notes]. Deep-link to exhibit two and return to the list. Handle invalid IDs and slow-network duplicate taps. Add a stress case — A shared link points to retired B02. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review device preview, entry parameters, review draft and release and withdrawal checklist.

**专业判断 · Professional reasoning**　访客可能从站外进来，页面栈里未必有上一页。明确出口能避免用户被困。

An incoming visitor may have no previous screen. An explicit route out prevents a dead end.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　分享链接指向已撤展的 B02 · A shared link points to retired B02

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

直达 B02 时显示撤展说明和展品列表入口，收藏数不变。

Show a retirement note and a list link for B02. Keep favourites unchanged.

**为什么 · Why**　访客可能从站外进来，页面栈里未必有上一页。明确出口能避免用户被困。 · An incoming visitor may have no previous screen. An explicit route out prevents a dead end.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [三亚学院微信小程序项目课 · University of Sanya mini-program project](https://iie.sanyau.edu.cn/2026/0610/c1904a456195/page.htm)
- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)
- [哈佛大学 CS50 · Python 单元测试讲义 / Harvard CS50 · Python unit-testing lecture](https://cs50.harvard.edu/python/notes/5/)

本地课程强调页面、接口与真机联调。把斯坦福的低保真任务测试提前到扫码场景，再比较首次进入和从分享返回的页面状态。

The platform course joins pages, APIs and device tests. Apply Stanford’s low-fidelity walkthrough at a scan entry and compare it with a shared link.

**[P63](PROJECT-RESEARCH.md#p63)** · [Evaluating Digital Interaction Design in WeChat Mini-Programs for Cross-Cultural Appreciation of Nanchang Porcelain Panel Paintings](https://journal.uitm.edu.my/index.php/IJAD/article/view/9688) · International Journal of Art & Design · 2026 · [DOI](https://doi.org/10.24191/ijad.v10i1.macdyc29)

南昌瓷板画研究采用质性方法讨论跨文化交互。让不熟悉展品的人解释图标和入口，单一文化项目不能代表所有小程序。

A qualitative Nanchang porcelain study explores cross-cultural interaction. Ask newcomers to explain labels and entry points. One heritage project cannot generalise to every mini program.

**对读 · Compare**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R55 公共服务共创 · Public co-design](STUDIO-RESEARCH.md#r55)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[63.01 入口场景与用户需求 · Entry use cases](#s01) · [63.02 项目骨架与配置 · Project setup](#s02) · [63.03 扫码与分享 · Scan and share](#s03) · [63.04 页面导航 · Navigation](#s04) · [63.05 结构与样式 · Template and styles](#s05) · [63.06 状态更新 · View updates](#s06) · [63.07 表单输入 · Form handling](#s07) · [63.08 生命周期与缓存 · Lifecycle and cache](#s08) · [63.09 接口联调 · API integration](#s09) · [63.10 授权与最少采集 · Consent and minimisation](#s10) · [63.11 图片与导览文案 · Images and interpretation](#s11) · [63.12 收藏与失败恢复 · Favourites and recovery](#s12) · [63.13 分包与性能 · Packages and speed](#s13) · [63.14 无障碍走查 · Accessibility walkthrough](#s14) · [63.15 真机和弱网测试 · Devices and weak networks](#s15) · [63.16 审核与交付 · Review and delivery](#s16) · [63.17 运行反馈与版本维护 · Feedback and updates](#s17)

<a id="s01"></a>

### 63.01　入口场景与用户需求 · Entry use cases

**作业 · Evidence**　扫码任务卡 · visitor task card

用“用户故事”完成扫码任务卡，再用“痛点强度”指出一处需要复查的决定。

Use user story to produce this evidence — visitor task card. Use pain severity to flag one decision for review.

[用户故事 · User story](cards-63-1.md#05-10)　·　[用户旅程图 · User journey map](cards-63-1.md#x37-2a)　·　[关键用户路径 · Critical user journey](cards-63-1.md#37-03)　·　[痛点强度 · Pain severity](cards-63-1.md#o13-36)

<a id="s02"></a>

### 63.02　项目骨架与配置 · Project setup

**作业 · Evidence**　最小目录树 · minimal file tree

用“入口点”完成最小目录树，再用“相对路径”指出一处需要复查的决定。

Use entry point to produce this evidence — minimal file tree. Use relative path to flag one decision for review.

[入口点 · Entry point](cards-63-1.md#06-01)　·　[运行时依赖 · Runtime dependency](cards-63-1.md#06-06)　·　[运行环境 · Runtime environment](cards-63-1.md#o17-1)　·　[工作目录 · Working directory](cards-63-1.md#o17-17)　·　[相对路径 · Relative path](cards-63-1.md#o17-23)

<a id="s03"></a>

### 63.03　扫码与分享 · Scan and share

**作业 · Evidence**　错编号与有效编号两条路径 · valid and invalid ID paths

用“页面路径参数”完成错编号与有效编号两条路径，再用“参数校验”指出一处需要复查的决定。

Use route parameters to produce this evidence — valid and invalid ID paths. Use parameter validation to flag one decision for review.

[页面路径参数 · Route parameters](cards-63-1.md#t63-02)　·　[深层链接 · Deep link](cards-63-1.md#t62-03)　·　[二维码静区 · QR quiet zone](cards-63-1.md#o2-26)　·　[参数校验 · Parameter validation](cards-63-1.md#11-05)

<a id="s04"></a>

### 63.04　页面导航 · Navigation

**作业 · Evidence**　页面栈前后图 · page stack trace

用“小程序页面栈”完成页面栈前后图，再用“可发现性”指出一处需要复查的决定。

Use page stack to produce this evidence — page stack trace. Use discoverability to flag one decision for review.

[小程序页面栈 · Page stack](cards-63-1.md#t63-01)　·　[底部标签栏 · Bottom tab bar](cards-63-1.md#37-05)　·　[面包屑导航 · Breadcrumb navigation](cards-63-1.md#x37-5b)　·　[可发现性 · Discoverability](cards-63-1.md#o16-36)

<a id="s05"></a>

### 63.05　结构与样式 · Template and styles

**作业 · Evidence**　两件展品的共用模板 · shared exhibit template

用“页面模板”完成两件展品的共用模板，再用“组件变体”指出一处需要复查的决定。

Use WXML to produce this evidence — shared exhibit template. Use component variant to flag one decision for review.

[页面模板 · WXML](cards-63-1.md#t63-03)　·　[样式表 · WXSS](cards-63-1.md#t63-04)　·　[断点策略 · Breakpoint strategy](cards-63-1.md#37-09)　·　[组件变体 · Component variant](cards-63-1.md#37-10)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 63.06　状态更新 · View updates

**作业 · Evidence**　收藏前后计数 · favourite count change

用“视图数据更新”完成收藏前后计数，再用“派生状态”指出一处需要复查的决定。

Use setData to produce this evidence — favourite count change. Use derived state to flag one decision for review.

[视图数据更新 · setData](cards-63-1.md#t63-05)　·　[响应式更新 · Reactive update](cards-63-1.md#o16-13)　·　[状态一致性 · State consistency](cards-63-1.md#o16-17)　·　[派生状态 · Derived state](cards-63-1.md#o16-52)

<a id="s07"></a>

### 63.07　表单输入 · Form handling

**作业 · Evidence**　输入校验消息 · validation message

用“字段级校验”完成输入校验消息，再用“空值校验”指出一处需要复查的决定。

Use field-level validation to produce this evidence — validation message. Use missing input validation to flag one decision for review.

[字段级校验 · Field-level validation](cards-63-1.md#37-06)　·　[内联校验 · Inline validation](cards-63-1.md#x37-6a)　·　[可见标签 · Visible label](cards-63-1.md#x56-2a)　·　[无障碍名称 · Accessible name](cards-63-1.md#x56-2b)　·　[空值校验 · Missing input validation](cards-63-1.md#o16-19)

<a id="s08"></a>

### 63.08　生命周期与缓存 · Lifecycle and cache

**作业 · Evidence**　过期缓存替换记录 · cache refresh log

用“生命周期钩子”完成过期缓存替换记录，再用“内存状态”指出一处需要复查的决定。

Use lifecycle hook to produce this evidence — cache refresh log. Use in-memory state to flag one decision for review.

[生命周期钩子 · Lifecycle hook](cards-63-1.md#06-05)　·　[过期状态 · Stale state](cards-63-1.md#o16-6)　·　[本地持久化 · Local persistence](cards-63-1.md#o16-15)　·　[内存状态 · In-memory state](cards-63-1.md#o16-25)

<a id="s09"></a>

### 63.09　接口联调 · API integration

**作业 · Evidence**　本地和模拟返回对照 · local and mock responses

用“接口端点”完成本地和模拟返回对照，再用“竞态条件”指出一处需要复查的决定。

Use API endpoint to produce this evidence — local and mock responses. Use race condition to flag one decision for review.

[接口端点 · API endpoint](cards-63-1.md#t61-23)　·　[契约测试 · Contract test](cards-63-1.md#06-14)　·　[异步任务 · Async task](cards-63-1.md#o16-59)　·　[异步结果对象 · Promise](cards-63-1.md#o16-60)　·　[异步等待 · Async/await](cards-63-1.md#o16-61)　·　[竞态条件 · Race condition](cards-63-1.md#o16-62)

<a id="s10"></a>

### 63.10　授权与最少采集 · Consent and minimisation

**作业 · Evidence**　拒绝授权后的参观路径 · guest route

用“身份验证”完成拒绝授权后的参观路径，再用“脱敏审查”指出一处需要复查的决定。

Use authentication to produce this evidence — guest route. Use redaction review to flag one decision for review.

[身份验证 · Authentication](cards-63-1.md#x40-2a)　·　[授权 · Authorization](cards-63-1.md#x40-2b)　·　[最小权限 · Least privilege](cards-63-1.md#40-10)　·　[数据最小化 · Data minimization](cards-63-1.md#40-12)　·　[脱敏审查 · Redaction review](cards-63-1.md#08-15)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 63.11　图片与导览文案 · Images and interpretation

**作业 · Evidence**　一张双语展签 · bilingual exhibit label

用“替代文字”完成一张双语展签，再用“对象存储”指出一处需要复查的决定。

Use alt text to produce this evidence — bilingual exhibit label. Use object storage to flag one decision for review.

[替代文字 · Alt text](cards-63-1.md#56-01)　·　[短句改写 · Short sentence rewrite](cards-63-1.md#56-09)　·　[展签 · Label](cards-63-1.md#19-10)　·　[对象存储 · Object storage](cards-63-1.md#t61-28)

<a id="s12"></a>

### 63.12　收藏与失败恢复 · Favourites and recovery

**作业 · Evidence**　重复点击结果 · repeated tap result

用“幂等性”完成重复点击结果，再用“冲突解决”指出一处需要复查的决定。

Use idempotency to produce this evidence — repeated tap result. Use conflict resolution to flag one decision for review.

[幂等性 · Idempotency](cards-63-1.md#06-04)　·　[可撤销操作 · Undoable action](cards-63-1.md#o16-9)　·　[乐观更新 · Optimistic update](cards-63-1.md#o16-42)　·　[冲突解决 · Conflict resolution](cards-63-1.md#t62-06)

<a id="s13"></a>

### 63.13　分包与性能 · Packages and speed

**作业 · Evidence**　入口包资源表 · entry bundle manifest

用“分包加载”完成入口包资源表，再用“尾沿防抖”指出一处需要复查的决定。

Use subpackages to produce this evidence — entry bundle manifest. Use trailing debounce to flag one decision for review.

[分包加载 · Subpackages](cards-63-1.md#t63-06)　·　[延迟加载 · Lazy loading](cards-63-1.md#t61-32)　·　[尾沿防抖 · Trailing debounce](cards-63-1.md#x06-3a)

<a id="s14"></a>

### 63.14　无障碍走查 · Accessibility walkthrough

**作业 · Evidence**　非视觉浏览顺序 · nonvisual reading order

用“替代文字”完成非视觉浏览顺序，再用“微文案”指出一处需要复查的决定。

Use alt text to produce this evidence — nonvisual reading order. Use microcopy to flag one decision for review.

[替代文字 · Alt text](cards-63-1.md#56-01)　·　[焦点顺序 · Focus order](cards-63-1.md#56-05)　·　[朗读断句 · Reader phrasing](cards-63-1.md#56-06)　·　[对比度 · Contrast ratio](cards-63-1.md#56-07)　·　[触控目标 · Touch target](cards-63-1.md#56-10)　·　[微文案 · Microcopy](cards-63-1.md#x37-8a)

<a id="s15"></a>

### 63.15　真机和弱网测试 · Devices and weak networks

**作业 · Evidence**　弱网回放记录 · slow network replay

用“体验版”完成弱网回放记录，再用“超时”指出一处需要复查的决定。

Use trial build to produce this evidence — slow network replay. Use timeout to flag one decision for review.

[体验版 · Trial build](cards-63-1.md#t63-07)　·　[连接状态 · Connection status](cards-63-1.md#40-14)　·　[回归测试 · Regression testing](cards-63-1.md#o17-9)　·　[偶发失败 · Flaky test](cards-63-1.md#o17-68)　·　[超时 · Timeout](cards-63-1.md#o17-74)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 63.16　审核与交付 · Review and delivery

**作业 · Evidence**　体验版审核包 · review bundle

用“验收标准”完成体验版审核包，再用“语义化版本”指出一处需要复查的决定。

Use acceptance criteria to produce this evidence — review bundle. Use semantic versioning to flag one decision for review.

[验收标准 · Acceptance criteria](cards-63-1.md#21-12)　·　[变更日志 · Changelog](cards-63-1.md#05-14)　·　[语义化版本 · Semantic versioning](cards-63-1.md#06-13)

<a id="s17"></a>

### 63.17　运行反馈与版本维护 · Feedback and updates

**作业 · Evidence**　失效入口修复单 · broken entry repair

用“事件埋点”完成失效入口修复单，再用“事后复盘”指出一处需要复查的决定。

Use event tracking to produce this evidence — broken entry repair. Use post-incident review to flag one decision for review.

[事件埋点 · Event tracking](cards-63-1.md#38-02)　·　[反馈聚类 · Feedback clustering](cards-63-1.md#05-16)　·　[告警阈值 · Alert threshold](cards-63-1.md#40-05)　·　[事后复盘 · Post-incident review](cards-63-1.md#40-07)

## 交付前 · Before handover

请另一人只看交付包，重做“分享链接指向已撤展的 B02”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “A shared link points to retired B02”. Record observations, unresolved risks, owners and next review date.

[62　手机 App 开发 · Mobile apps](project-62.md) · [64　桌面软件开发 · Desktop software](project-64.md)　·　[总目录 · Projects](PROJECTS.md)
