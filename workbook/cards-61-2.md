# 61　网站搭建 · Website building　·　2/3

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

**图解分册 · Illustrated volumes**　[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)

把提示词菜单做成可分享的双语网站 · Publish a bilingual prompt catalogue

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[61.10 导航系统与地址结构 · Navigation and addresses](#61-10) · [61.11 首页搭建 · Home page](#61-11) · [61.12 内容页、分类与搜索 · Content, categories and search](#61-12) · [61.13 交互动效 · Motion and feedback](#61-13) · [61.14 响应式设计 · Responsive layouts](#61-14) · [61.15 前端组件 · Frontend components](#61-15) · [61.16 后端开发 · Backend development](#61-16) · [61.17 数据库与迁移 · Database and migrations](#61-17) · [61.18 用户系统 · Accounts and access](#61-18) · [61.19 管理后台 · Admin workspace](#61-19) · [61.20 订单与支付 · Orders and payments](#61-20) · [61.21 AI 功能接入 · AI integration](#61-21) · [61.22 文件与媒体 · Files and media](#61-22) · [61.23 多语言网站 · Multilingual sites](#61-23)

<a id="61-10"></a>

## 61.10　导航系统与地址结构 · Navigation and addresses

**本节交付 · Deliverable**　深层页面返回路径 · return path from a deep link

[站点地图 · Sitemap](#t61-17) · [路由 · Routing](#t61-22) · [卡片分类 · Card sorting](#37-01) · [信息架构 · Information architecture](#x37-1a) · [关键用户路径 · Critical user journey](#37-03) · [面包屑导航 · Breadcrumb navigation](#x37-5b) · [可发现性 · Discoverability](#o16-36)

<a id="t61-17"></a>

### 站点地图 · Sitemap

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`T61.17`

显示页面之间的层级和归属。<br>
Organise pages into a hierarchy.

![站点地图 · Sitemap](figures/px-61-17.png)

首页 → 项目 → 详情 · Home → Projects → Detail

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“首页 → 项目 → 详情”演示站点地图，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show sitemap with “Home → Projects → Detail”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对导航系统与地址结构，把“首页 → 项目 → 详情”换成[我的材料]里的例子。保留站点地图的关键关系，做出深层页面返回路径并标一处可能失败的地方。

For navigation and addresses, adapt “Home → Projects → Detail” to [my material]. Show how sitemap works in the new case. Produce this evidence — return path from a deep link. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的深层页面返回路径]中的站点地图。已知“找不到父级的详情容易成为孤页”。让只记得术语的人与只知道目标的人分别找卡，标出各自绕路处。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review sitemap in [my return path from a deep link]. Use this criterion — A missing parent can leave a page orphaned. Trace detours for a visitor who knows the term and one who knows only the goal. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　找不到父级的详情容易成为孤页。

A missing parent can leave a page orphaned.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-22"></a>

### 路由 · Routing

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`T61.22`

让地址指向正确页面或处理逻辑。<br>
Map a location to a page or handler.

![路由 · Routing](figures/px-61-22.png)

路径 → 匹配 → 指南 · guide → Match → Guide

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“路径 → 匹配 → 指南”演示路由，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show routing with “guide → Match → Guide”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对导航系统与地址结构，把“路径 → 匹配 → 指南”换成[我的材料]里的例子。保留路由的关键关系，做出深层页面返回路径并标一处可能失败的地方。

For navigation and addresses, adapt “guide → Match → Guide” to [my material]. Show how routing works in the new case. Produce this evidence — return path from a deep link. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的深层页面返回路径]中的路由。已知“直接打开链接也要落到正确位置”。测试直达、返回、刷新与不存在的路径，记录当前卡是否一致。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review routing in [my return path from a deep link]. Use this criterion — Direct links must reach the same destination. Test direct entry, back, reload and a missing route. Check selected card identity. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　直接打开链接也要落到正确位置。

Direct links must reach the same destination.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-01"></a>

### 卡片分类 · Card sorting

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`37.01`

让用户自由归组内容项以发现心智模型。<br>
Ask users to group content items freely to reveal their mental model.

![卡片分类 · Card sorting](figures/37-01.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“导航系统与地址结构”这一步，用一个小例子说明卡片分类。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show card sorting in a small example for navigation and addresses. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出深层页面返回路径，标出卡片分类的依据。原练习是“把现有栏目名打印成卡片请受试者分组命名”。写出迁移到导航系统与地址结构时必须改动的一个假设。

Use [my inputs] to produce this evidence — return path from a deep link. Mark an example of card sorting. Compare with the reference exercise “Print current section names as cards and ask participants to group and label them”. Which assumption changes for navigation and addresses?

**高阶 · Advanced**　请以前端负责人的视角审查[我的深层页面返回路径]。按“让用户自由归组内容项以发现心智模型”判断卡片分类是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my return path from a deep link] for card sorting. Apply this definition — Ask users to group content items freely to reveal their mental model. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　沿用旧目录会让新用户找不到功能。

Keeping legacy menus hides features from new users.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-1a"></a>

### 信息架构 · Information architecture

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`x37-1a`

组织内容的层级与逻辑关系。<br>
Structural hierarchy and logic of content organization.

![信息架构 · Information architecture](figures/x37-1a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以导航系统与地址结构为例，用两句话对比“信息架构 / 视觉层级”。哪一处体现信息架构？

Publish a bilingual prompt catalogue. Contrast “Information architecture / Visual hierarchy” in navigation and addresses in two sentences. Point to information architecture.

**中阶 · Intermediate**　为导航系统与地址结构做一份深层页面返回路径。把[我的材料]按“信息架构 / 视觉层级”分列，标出需要同时考虑两者的地方。

Produce this evidence for navigation and addresses — return path from a deep link. Sort [my material] under “Information architecture / Visual hierarchy”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的深层页面返回路径]。如果把“信息架构 / 视觉层级”混用，哪项判断会变？用一个边界例、一项可观察证据解释信息架构的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my return path from a deep link]. Which decision changes if “Information architecture / Visual hierarchy” are confused? Give a borderline case, an observable test for information architecture and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　信息架构 / 视觉层级。页面在哪里与进入页面后先看到什么是两个问题。

Information architecture / Visual hierarchy. Where a page lives differs from what draws attention on it.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-03"></a>

### 关键用户路径 · Critical user journey

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`37.03`

用户最常且必须成功完成的任务路线。<br>
The most frequent task route that must succeed.

![关键用户路径 · Critical user journey](figures/37-03.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“导航系统与地址结构”这一步，用一个小例子说明关键用户路径。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show critical user journey in a small example for navigation and addresses. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出深层页面返回路径，标出关键用户路径的依据。原练习是“画出注册到首次下单的每一步”。写出迁移到导航系统与地址结构时必须改动的一个假设。

Use [my inputs] to produce this evidence — return path from a deep link. Mark an example of critical user journey. Compare with the reference exercise “Draw every step from sign-up to first purchase”. Which assumption changes for navigation and addresses?

**高阶 · Advanced**　请以前端负责人的视角审查[我的深层页面返回路径]。按“用户最常且必须成功完成的任务路线”判断关键用户路径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my return path from a deep link] for critical user journey. Apply this definition — The most frequent task route that must succeed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　优化冷门页面却忽略支付失败会损失收入。

Polishing rare pages while ignoring checkout failures loses revenue.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-5b"></a>

### 面包屑导航 · Breadcrumb navigation

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`x37-5b`

显示当前页面在层级中的位置。<br>
Showing the current page's position in the hierarchy.

![面包屑导航 · Breadcrumb navigation](figures/x37-5b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以导航系统与地址结构为例，用两句话对比“面包屑导航 / 底部标签栏”。哪一处体现面包屑导航？

Publish a bilingual prompt catalogue. Contrast “Breadcrumb navigation / Bottom tab bar” in navigation and addresses in two sentences. Point to breadcrumb navigation.

**中阶 · Intermediate**　为导航系统与地址结构做一份深层页面返回路径。把[我的材料]按“面包屑导航 / 底部标签栏”分列，标出需要同时考虑两者的地方。

Produce this evidence for navigation and addresses — return path from a deep link. Sort [my material] under “Breadcrumb navigation / Bottom tab bar”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的深层页面返回路径]。如果把“面包屑导航 / 底部标签栏”混用，哪项判断会变？用一个边界例、一项可观察证据解释面包屑导航的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my return path from a deep link]. Which decision changes if “Breadcrumb navigation / Bottom tab bar” are confused? Give a borderline case, an observable test for breadcrumb navigation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　面包屑导航 / 底部标签栏。并列切换与向上返回层级需要不同导航。

Breadcrumb navigation / Bottom tab bar. Peer switching and ancestor navigation solve different problems.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-36"></a>

### 可发现性 · Discoverability

[61.10　导航系统与地址结构 · Navigation and addresses](project-61.md#s10)　·　`o16.36`

功能能否被找到。<br>
Ease of finding a control.

![可发现性 · Discoverability](../06-编程与数据/16-小工具开发/figures/16-36.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可发现性」， 让筛选入口可见。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Discoverability”. Expose filters. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“导航系统与地址结构”这一步，用一个小例子说明可发现性。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show discoverability in a small example for navigation and addresses. Name a clue I can find in the result.

**中阶 · Intermediate**　把“功能能否被找到”用在[我的深层页面返回路径]里。给出运用可发现性之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my return path from a deep link] — Ease of finding a control. Show before and after versions for discoverability. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的深层页面返回路径]。按“功能能否被找到”判断可发现性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my return path from a deep link] for discoverability. Apply this definition — Ease of finding a control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 隐藏功能易被忽略。

In the illustrated case — Hidden tools go unnoticed.

[↑ 61.10](#61-10) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-11"></a>

## 61.11　首页搭建 · Home page

**本节交付 · Deliverable**　首屏行动草图 · first action sketch

[首屏主视觉 · Hero section](#t61-18) · [首屏价值主张 · Above-fold value proposition](#37-04) · [信息层级 · Visual hierarchy](#o2-4) · [行动号召 · Call to action · CTA](#o2-9) · [主视觉 · Key visual](#o2-23)

<a id="t61-18"></a>

### 首屏主视觉 · Hero section

[61.11　首页搭建 · Home page](project-61.md#s11)　·　`T61.18`

入口处集中表达价值和主行动的区域。<br>
Lead section for the main promise and action.

![首屏主视觉 · Hero section](figures/px-61-18.png)

需求 → 示例 → 试用 · Need → Example → Try

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“需求 → 示例 → 试用”演示首屏主视觉，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show hero section with “Need → Example → Try”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对首页搭建，把“需求 → 示例 → 试用”换成[我的材料]里的例子。保留首屏主视觉的关键关系，做出首屏行动草图并标一处可能失败的地方。

For home page, adapt “Need → Example → Try” to [my material]. Show how hero section works in the new case. Produce this evidence — first action sketch. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏行动草图]中的首屏主视觉。已知“访客应能解释按钮会带去哪里”。遮住主图，检查用户是否还能说清站点用途和第一步。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review hero section in [my first action sketch]. Use this criterion — Visitors need to predict the button destination. Hide the hero image. Check whether a visitor can explain the purpose and first action. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　访客应能解释按钮会带去哪里。

Visitors need to predict the button destination.

[↑ 61.11](#61-11) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-04"></a>

### 首屏价值主张 · Above-fold value proposition

[61.11　首页搭建 · Home page](project-61.md#s11)　·　`37.04`

打开页面立刻传达产品解决什么问题。<br>
State what problem the product solves immediately on load.

![首屏价值主张 · Above-fold value proposition](figures/37-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“首页搭建”这一步，用一个小例子说明首屏价值主张。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show above-fold value proposition in a small example for home page. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首屏行动草图，标出首屏价值主张的依据。原练习是“用一句话说明为谁解决什么痛点”。写出迁移到首页搭建时必须改动的一个假设。

Use [my inputs] to produce this evidence — first action sketch. Mark an example of above-fold value proposition. Compare with the reference exercise “Write one sentence naming who gets which pain solved”. Which assumption changes for home page?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏行动草图]。按“打开页面立刻传达产品解决什么问题”判断首屏价值主张是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first action sketch] for above-fold value proposition. Apply this definition — State what problem the product solves immediately on load. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户如果看不出用途，就缺少继续探索的理由。

Visitors need a clear use case to decide whether to continue.

[↑ 61.11](#61-11) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-4"></a>

### 信息层级 · Visual hierarchy

[61.11　首页搭建 · Home page](project-61.md#s11)　·　`o2.4`

用大小、位置和对比标出先读什么。<br>
Size, position and contrast establish reading order.

![信息层级 · Visual hierarchy](../01-画图与设计/02-活动海报/figures/02-04.png)

图例练习 · Illustration exercise<br>
露天电影夜。河岸草坪，周五19点入场，19点半开映，自带坐垫，雨天安排待定。 分清入场和开映。比较并排数字与动词领起版，标出迟到风险。<br>
Outdoor cinema. River Lawn, Friday entry at 7 pm, film at 7.30. Bring a cushion. Rain plan pending. Distinguish entry from showtime. Compare bare times with verb labels and flag lateness risk.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“首页搭建”这一步，用一个小例子说明信息层级。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show visual hierarchy in a small example for home page. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用大小、位置和对比标出先读什么”用在[我的首屏行动草图]里。给出运用信息层级之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first action sketch] — Size, position and contrast establish reading order. Show before and after versions for visual hierarchy. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏行动草图]。按“用大小、位置和对比标出先读什么”判断信息层级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first action sketch] for visual hierarchy. Apply this definition — Size, position and contrast establish reading order. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 同一行两个时间容易被当成起止时间。屏幕放大看不出现场阅读距离的影响。

In the illustrated case — Two unlabeled times suggest duration. Zoomed artwork conceals real viewing distance.

[↑ 61.11](#61-11) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-9"></a>

### 行动号召 · Call to action · CTA

[61.11　首页搭建 · Home page](project-61.md#s11)　·　`o2.9`

告诉读者下一步做什么的具体指令。<br>
A specific invitation to act next.

![行动号召 · Call to action · CTA](../01-画图与设计/02-活动海报/figures/02-09.png)

图例练习 · Illustration exercise<br>
露天电影夜。河岸草坪，周五19点入场，19点半开映，自带坐垫，雨天安排待定。 提醒大家带坐垫。比较出发前消息和入口指示，写各自仍能执行的动作。<br>
Outdoor cinema. River Lawn, Friday entry at 7 pm, film at 7.30. Bring a cushion. Rain plan pending. Remind guests to pack a cushion. Separate actions possible before departure and at entry.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“首页搭建”这一步，用一个小例子说明行动号召。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show call to action · CTA in a small example for home page. Name a clue I can find in the result.

**中阶 · Intermediate**　把“告诉读者下一步做什么的具体指令”用在[我的首屏行动草图]里。给出运用行动号召之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first action sketch] — A specific invitation to act next. Show before and after versions for call to action · CTA. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏行动草图]。按“告诉读者下一步做什么的具体指令”判断行动号召是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first action sketch] for call to action · CTA. Apply this definition — A specific invitation to act next. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 到场才提醒自带物品已经太晚。屏幕放大看不出现场阅读距离的影响。

In the illustrated case — Packing reminders arrive too late at entry. Zoomed artwork conceals real viewing distance.

[↑ 61.11](#61-11) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o2-23"></a>

### 主视觉 · Key visual

[61.11　首页搭建 · Home page](project-61.md#s11)　·　`o2.23`

最能代表活动主题的画面。<br>
Image carrying the event identity.

![主视觉 · Key visual](../01-画图与设计/02-活动海报/figures/02-23.png)

图例练习 · Illustration exercise<br>
社区电影夜海报，周六草坪入口，19点入场，19点半开映，自带坐垫。 选一个代表电影夜的图案。用银幕和草地做主体，避开时间区。<br>
Community movie poster. Lawn gate on Saturday, doors at 7 pm, film at 7.30 pm. Bring a cushion. Choose a motif for movie night. Feature a screen on grass and leave the time area clear.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“首页搭建”这一步，用一个小例子说明主视觉。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show key visual in a small example for home page. Name a clue I can find in the result.

**中阶 · Intermediate**　把“最能代表活动主题的画面”用在[我的首屏行动草图]里。给出运用主视觉之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my first action sketch] — Image carrying the event identity. Show before and after versions for key visual. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏行动草图]。按“最能代表活动主题的画面”判断主视觉是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my first action sketch] for key visual. Apply this definition — Image carrying the event identity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 远看能辨出活动才值得人走近读。

In the illustrated case — A recognizable event draws people close enough to read.

[↑ 61.11](#61-11) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-12"></a>

## 61.12　内容页、分类与搜索 · Content, categories and search

**本节交付 · Deliverable**　命中、空结果与清除三态 · match, empty and clear states

[文本锚点 · Text anchor](#10-02) · [受控词表 · Controlled vocabulary](#10-12) · [语义检索 · Semantic search](#x11-5a) · [关键词检索 · Keyword search](#x11-5b) · [重排序 · Re-ranking](#x11-6a) · [召回 · Retrieval](#x11-6b) · [空状态 · Empty state](#37-08) · [倒排索引 · Inverted index](#t69-02)

<a id="10-02"></a>

### 文本锚点 · Text anchor

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`10.02`

能唯一指向某段内容的特征句。<br>
A distinctive phrase that pinpoints a passage.

![文本锚点 · Text anchor](figures/10-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“内容页、分类与搜索”这一步，用一个小例子说明文本锚点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show text anchor in a small example for content, categories and search. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出命中、空结果与清除三态，标出文本锚点的依据。原练习是“用原文关键短语做书签定位段落”。写出迁移到内容页、分类与搜索时必须改动的一个假设。

Use [my inputs] to produce this evidence — match, empty and clear states. Mark an example of text anchor. Compare with the reference exercise “Bookmark the paragraph with its exact key phrase”. Which assumption changes for content, categories and search?

**高阶 · Advanced**　请以前端负责人的视角审查[我的命中、空结果与清除三态]。按“能唯一指向某段内容的特征句”判断文本锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states] for text anchor. Apply this definition — A distinctive phrase that pinpoints a passage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　靠页码定位在重排后会失效。

Page numbers break after reflow or repagination.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-12"></a>

### 受控词表 · Controlled vocabulary

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`10.12`

限定可用的标签集合。<br>
A fixed set of allowed tags.

![受控词表 · Controlled vocabulary](figures/10-12.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“内容页、分类与搜索”这一步，用一个小例子说明受控词表。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show controlled vocabulary in a small example for content, categories and search. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出命中、空结果与清除三态，标出受控词表的依据。原练习是“新建标签前先查现有词表”。写出迁移到内容页、分类与搜索时必须改动的一个假设。

Use [my inputs] to produce this evidence — match, empty and clear states. Mark an example of controlled vocabulary. Compare with the reference exercise “Check the existing tag list before creating one”. Which assumption changes for content, categories and search?

**高阶 · Advanced**　请以前端负责人的视角审查[我的命中、空结果与清除三态]。按“限定可用的标签集合”判断受控词表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states] for controlled vocabulary. Apply this definition — A fixed set of allowed tags. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　同义标签会让同一资料分散各处。

Synonymous tags scatter related materials.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-5a"></a>

### 语义检索 · Semantic search

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`x11-5a`

按意思相近找内容。<br>
Finds content by meaning similarity.

![语义检索 · Semantic search](figures/x11-5a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以内容页、分类与搜索为例，用两句话对比“语义检索 / 关键词检索”。哪一处体现语义检索？

Publish a bilingual prompt catalogue. Contrast “Semantic search / Keyword search” in content, categories and search in two sentences. Point to semantic search.

**中阶 · Intermediate**　为内容页、分类与搜索做一份命中、空结果与清除三态。把[我的材料]按“语义检索 / 关键词检索”分列，标出需要同时考虑两者的地方。

Produce this evidence for content, categories and search — match, empty and clear states. Sort [my material] under “Semantic search / Keyword search”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的命中、空结果与清除三态]。如果把“语义检索 / 关键词检索”混用，哪项判断会变？用一个边界例、一项可观察证据解释语义检索的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states]. Which decision changes if “Semantic search / Keyword search” are confused? Give a borderline case, an observable test for semantic search and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　语义检索 / 关键词检索。语义检索覆盖近义表达，关键词便于保留确切编号。

Semantic search / Keyword search. Meaning helps find paraphrases while terms help preserve exact IDs.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-5b"></a>

### 关键词检索 · Keyword search

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`x11-5b`

按字面匹配找内容。<br>
Finds content by exact word matching.

![关键词检索 · Keyword search](figures/x11-5b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以内容页、分类与搜索为例，用两句话对比“关键词检索 / 语义检索”。哪一处体现关键词检索？

Publish a bilingual prompt catalogue. Contrast “Keyword search / Semantic search” in content, categories and search in two sentences. Point to keyword search.

**中阶 · Intermediate**　为内容页、分类与搜索做一份命中、空结果与清除三态。把[我的材料]按“关键词检索 / 语义检索”分列，标出需要同时考虑两者的地方。

Produce this evidence for content, categories and search — match, empty and clear states. Sort [my material] under “Keyword search / Semantic search”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的命中、空结果与清除三态]。如果把“关键词检索 / 语义检索”混用，哪项判断会变？用一个边界例、一项可观察证据解释关键词检索的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states]. Which decision changes if “Keyword search / Semantic search” are confused? Give a borderline case, an observable test for keyword search and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键词检索 / 语义检索。语义检索覆盖近义表达，关键词便于保留确切编号。

Keyword search / Semantic search. Meaning helps find paraphrases while terms help preserve exact IDs.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-6a"></a>

### 重排序 · Re-ranking

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`x11-6a`

对初筛结果再精排。<br>
Refines an initial result list by relevance.

![重排序 · Re-ranking](figures/x11-6a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以内容页、分类与搜索为例，用两句话对比“重排序 / 召回”。哪一处体现重排序？

Publish a bilingual prompt catalogue. Contrast “Re-ranking / Retrieval” in content, categories and search in two sentences. Point to re-ranking.

**中阶 · Intermediate**　为内容页、分类与搜索做一份命中、空结果与清除三态。把[我的材料]按“重排序 / 召回”分列，标出需要同时考虑两者的地方。

Produce this evidence for content, categories and search — match, empty and clear states. Sort [my material] under “Re-ranking / Retrieval”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的命中、空结果与清除三态]。如果把“重排序 / 召回”混用，哪项判断会变？用一个边界例、一项可观察证据解释重排序的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states]. Which decision changes if “Re-ranking / Retrieval” are confused? Give a borderline case, an observable test for re-ranking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重排序 / 召回。初选漏掉的材料无法靠重排找回。

Re-ranking / Retrieval. Reranking cannot recover an absent candidate.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x11-6b"></a>

### 召回 · Retrieval

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`x11-6b`

先粗筛出一批候选。<br>
Coarsely pulls a candidate set from the corpus.

![召回 · Retrieval](figures/x11-6b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以内容页、分类与搜索为例，用两句话对比“召回 / 重排序”。哪一处体现召回？

Publish a bilingual prompt catalogue. Contrast “Retrieval / Re-ranking” in content, categories and search in two sentences. Point to retrieval.

**中阶 · Intermediate**　为内容页、分类与搜索做一份命中、空结果与清除三态。把[我的材料]按“召回 / 重排序”分列，标出需要同时考虑两者的地方。

Produce this evidence for content, categories and search — match, empty and clear states. Sort [my material] under “Retrieval / Re-ranking”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的命中、空结果与清除三态]。如果把“召回 / 重排序”混用，哪项判断会变？用一个边界例、一项可观察证据解释召回的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states]. Which decision changes if “Retrieval / Re-ranking” are confused? Give a borderline case, an observable test for retrieval and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　召回 / 重排序。初选漏掉的材料无法靠重排找回。

Retrieval / Re-ranking. Reranking cannot recover an absent candidate.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-08"></a>

### 空状态 · Empty state

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`37.08`

列表没有数据时告诉用户下一步做什么。<br>
Tell users what to do next when a list has no data.

![空状态 · Empty state](figures/37-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“内容页、分类与搜索”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show empty state in a small example for content, categories and search. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出命中、空结果与清除三态，标出空状态的依据。原练习是“在新建项目页给出创建按钮和示例”。写出迁移到内容页、分类与搜索时必须改动的一个假设。

Use [my inputs] to produce this evidence — match, empty and clear states. Mark an example of empty state. Compare with the reference exercise “Offer a create button and sample on the new project page”. Which assumption changes for content, categories and search?

**高阶 · Advanced**　请以前端负责人的视角审查[我的命中、空结果与清除三态]。按“列表没有数据时告诉用户下一步做什么”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my match, empty and clear states] for empty state. Apply this definition — Tell users what to do next when a list has no data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　空白屏幕会让用户以为系统故障。

A blank screen looks like a system failure.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t69-02"></a>

### 倒排索引 · Inverted index

[61.12　内容页、分类与搜索 · Content, categories and search](project-61.md#s12)　·　`T69.02`

从词项反查含它的文档。<br>
Map a term to matching documents.

![倒排索引 · Inverted index](figures/px-69-02.png)

关键词 → 文档号 → 定位 · Map → 2, 5 → Passage

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“关键词 → 文档号 → 定位”演示倒排索引，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show inverted index with “Map → 2, 5 → Passage”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对内容页、分类与搜索，把“关键词 → 文档号 → 定位”换成[我的材料]里的例子。保留倒排索引的关键关系，做出命中、空结果与清除三态并标一处可能失败的地方。

For content, categories and search, adapt “Map → 2, 5 → Passage” to [my material]. Show how inverted index works in the new case. Produce this evidence — match, empty and clear states. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的命中、空结果与清除三态]中的倒排索引。已知“检索速度和结果相关性须分开测”。手工为三段文字建词到段号的表。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review inverted index in [my match, empty and clear states]. Use this criterion — Test speed and relevance separately. Build a term-to-passage table for three paragraphs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　检索速度和结果相关性须分开测。

Test speed and relevance separately.

[↑ 61.12](#61-12) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-13"></a>

## 61.13　交互动效 · Motion and feedback

**本节交付 · Deliverable**　减少动态效果的替代帧 · reduced-motion frame

[过渡时长 · Transition duration](#37-12) · [缓动曲线 · Easing curve](#16-10) · [尾沿防抖 · Trailing debounce](#x06-3a) · [节流 · Throttle](#x06-3b) · [事件冒泡 · Event bubbling](#o16-55) · [事件委托 · Event delegation](#o16-56)

<a id="37-12"></a>

### 过渡时长 · Transition duration

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`37.12`

界面元素状态切换所用的毫秒数。<br>
Milliseconds used when an element changes state.

![过渡时长 · Transition duration](figures/37-12.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“交互动效”这一步，用一个小例子说明过渡时长。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show transition duration in a small example for motion and feedback. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出减少动态效果的替代帧，标出过渡时长的依据。原练习是“比较两种展开时长，记录能否连续操作和辨认内容来源”。写出迁移到交互动效时必须改动的一个假设。

Use [my inputs] to produce this evidence — reduced-motion frame. Mark an example of transition duration. Compare with the reference exercise “Compare two expansion durations for ease of repeated use and clarity of spatial origin”. Which assumption changes for motion and feedback?

**高阶 · Advanced**　请以前端负责人的视角审查[我的减少动态效果的替代帧]。按“界面元素状态切换所用的毫秒数”判断过渡时长是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame] for transition duration. Apply this definition — Milliseconds used when an element changes state. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过长会拖慢操作，过短可能让人看不出新内容从哪儿来。

Long transitions delay actions, while very fast changes can hide where new content came from.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="16-10"></a>

### 缓动曲线 · Easing curve

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`16.10`

控制速度随时间变化的轨迹。<br>
The speed profile over time.

![缓动曲线 · Easing curve](figures/16-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“交互动效”这一步，用一个小例子说明缓动曲线。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show easing curve in a small example for motion and feedback. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出减少动态效果的替代帧，标出缓动曲线的依据。原练习是“把线性位移改成先慢后快的曲线”。写出迁移到交互动效时必须改动的一个假设。

Use [my inputs] to produce this evidence — reduced-motion frame. Mark an example of easing curve. Compare with the reference exercise “Change linear motion to slow-then-fast easing”. Which assumption changes for motion and feedback?

**高阶 · Advanced**　请以前端负责人的视角审查[我的减少动态效果的替代帧]。按“控制速度随时间变化的轨迹”判断缓动曲线是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame] for easing curve. Apply this definition — The speed profile over time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　匀速运动看起来机械僵硬。

Constant speed looks robotic.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-3a"></a>

### 尾沿防抖 · Trailing debounce

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`x06-3a`

事件连续触发时只执行最后一次。<br>
Only execute the last event in a burst.

![尾沿防抖 · Trailing debounce](figures/x06-3a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以交互动效为例，用两句话对比“尾沿防抖 / 节流”。哪一处体现尾沿防抖？

Publish a bilingual prompt catalogue. Contrast “Trailing debounce / Throttle” in motion and feedback in two sentences. Point to trailing debounce.

**中阶 · Intermediate**　为交互动效做一份减少动态效果的替代帧。把[我的材料]按“尾沿防抖 / 节流”分列，标出需要同时考虑两者的地方。

Produce this evidence for motion and feedback — reduced-motion frame. Sort [my material] under “Trailing debounce / Throttle”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的减少动态效果的替代帧]。如果把“尾沿防抖 / 节流”混用，哪项判断会变？用一个边界例、一项可观察证据解释尾沿防抖的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame]. Which decision changes if “Trailing debounce / Throttle” are confused? Give a borderline case, an observable test for trailing debounce and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　尾沿防抖 / 节流。搜索框等待停顿，滚动反馈则可能需要持续更新。

Trailing debounce / Throttle. Search can wait for a pause while scrolling may need ongoing feedback.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-3b"></a>

### 节流 · Throttle

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`x06-3b`

固定时间间隔内最多执行一次。<br>
At most one execution per fixed interval.

![节流 · Throttle](figures/x06-3b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以交互动效为例，用两句话对比“节流 / 尾沿防抖”。哪一处体现节流？

Publish a bilingual prompt catalogue. Contrast “Throttle / Trailing debounce” in motion and feedback in two sentences. Point to throttle.

**中阶 · Intermediate**　为交互动效做一份减少动态效果的替代帧。把[我的材料]按“节流 / 尾沿防抖”分列，标出需要同时考虑两者的地方。

Produce this evidence for motion and feedback — reduced-motion frame. Sort [my material] under “Throttle / Trailing debounce”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的减少动态效果的替代帧]。如果把“节流 / 尾沿防抖”混用，哪项判断会变？用一个边界例、一项可观察证据解释节流的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame]. Which decision changes if “Throttle / Trailing debounce” are confused? Give a borderline case, an observable test for throttle and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　节流 / 尾沿防抖。搜索框等待停顿，滚动反馈则可能需要持续更新。

Throttle / Trailing debounce. Search can wait for a pause while scrolling may need ongoing feedback.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-55"></a>

### 事件冒泡 · Event bubbling

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`o16.55`

事件由目标沿祖先传播。<br>
Event travels up ancestors.

![事件冒泡 · Event bubbling](../06-编程与数据/16-小工具开发/figures/16-55.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件冒泡」，记录点击经过的层级。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event bubbling”. Trace a click path. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“交互动效”这一步，用一个小例子说明事件冒泡。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show event bubbling in a small example for motion and feedback. Name a clue I can find in the result.

**中阶 · Intermediate**　把“事件由目标沿祖先传播”用在[我的减少动态效果的替代帧]里。给出运用事件冒泡之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reduced-motion frame] — Event travels up ancestors. Show before and after versions for event bubbling. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的减少动态效果的替代帧]。按“事件由目标沿祖先传播”判断事件冒泡是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame] for event bubbling. Apply this definition — Event travels up ancestors. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 嵌套可能重复响应。

In the illustrated case — Nested handlers can repeat work.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-56"></a>

### 事件委托 · Event delegation

[61.13　交互动效 · Motion and feedback](project-61.md#s13)　·　`o16.56`

父级统一处理后代事件。<br>
Ancestor handles descendant events.

![事件委托 · Event delegation](../06-编程与数据/16-小工具开发/figures/16-56.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「事件委托」，在列表监听新增行。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Event delegation”. Handle new rows at list level. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“交互动效”这一步，用一个小例子说明事件委托。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show event delegation in a small example for motion and feedback. Name a clue I can find in the result.

**中阶 · Intermediate**　把“父级统一处理后代事件”用在[我的减少动态效果的替代帧]里。给出运用事件委托之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my reduced-motion frame] — Ancestor handles descendant events. Show before and after versions for event delegation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的减少动态效果的替代帧]。按“父级统一处理后代事件”判断事件委托是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my reduced-motion frame] for event delegation. Apply this definition — Ancestor handles descendant events. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 动态行无需逐个绑定。

In the illustrated case — Dynamic rows share handling.

[↑ 61.13](#61-13) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-14"></a>

## 61.14　响应式设计 · Responsive layouts

**本节交付 · Deliverable**　横屏与竖屏对照 · portrait and landscape pair

[容器查询 · Container query](#t61-19) · [响应式断点 · Responsive breakpoint](#06-03) · [断点策略 · Breakpoint strategy](#37-09) · [触控目标 · Touch target](#56-10) · [安全区域 · Safe area](#t62-04)

<a id="t61-19"></a>

### 容器查询 · Container query

[61.14　响应式设计 · Responsive layouts](project-61.md#s14)　·　`T61.19`

依据所在容器的条件调整组件样式。<br>
Adapt styling to a component container.

![容器查询 · Container query](figures/px-61-19.png)

侧栏 → 宽度 → 单列 · Sidebar → 240 px → 1 column

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“侧栏 → 宽度 → 单列”演示容器查询，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show container query with “Sidebar → 240 px → 1 column”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对响应式设计，把“侧栏 → 宽度 → 单列”换成[我的材料]里的例子。保留容器查询的关键关系，做出横屏与竖屏对照并标一处可能失败的地方。

For responsive layouts, adapt “Sidebar → 240 px → 1 column” to [my material]. Show how container query works in the new case. Produce this evidence — portrait and landscape pair. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的横屏与竖屏对照]中的容器查询。已知“同一屏幕中的侧栏与正文可能宽度不同”。固定窗口宽度，让同一卡分别进入窄侧栏和宽正文。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review container query in [my portrait and landscape pair]. Use this criterion — A sidebar and main column differ on one screen. Hold viewport width fixed and place the same card in a sidebar and main column. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一屏幕中的侧栏与正文可能宽度不同。

A sidebar and main column differ on one screen.

[↑ 61.14](#61-14) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-03"></a>

### 响应式断点 · Responsive breakpoint

[61.14　响应式设计 · Responsive layouts](project-61.md#s14)　·　`06.03`

布局切换的视口宽度阈值。<br>
Viewport width threshold where layout changes.

![响应式断点 · Responsive breakpoint](figures/06-03.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“响应式设计”这一步，用一个小例子说明响应式断点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show responsive breakpoint in a small example for responsive layouts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出横屏与竖屏对照，标出响应式断点的依据。原练习是“在媒体查询里设置最小宽度触发重排”。写出迁移到响应式设计时必须改动的一个假设。

Use [my inputs] to produce this evidence — portrait and landscape pair. Mark an example of responsive breakpoint. Compare with the reference exercise “Set min-width in media queries to trigger reflow”. Which assumption changes for responsive layouts?

**高阶 · Advanced**　请以前端负责人的视角审查[我的横屏与竖屏对照]。按“布局切换的视口宽度阈值”判断响应式断点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my portrait and landscape pair] for responsive breakpoint. Apply this definition — Viewport width threshold where layout changes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　断点缺失会让窄屏内容溢出容器。

Missing breakpoints let content overflow on narrow screens.

[↑ 61.14](#61-14) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-09"></a>

### 断点策略 · Breakpoint strategy

[61.14　响应式设计 · Responsive layouts](project-61.md#s14)　·　`37.09`

依据内容重排而非设备宽度调整布局。<br>
Rearrange content based on its needs rather than device width.

![断点策略 · Breakpoint strategy](figures/37-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“响应式设计”这一步，用一个小例子说明断点策略。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show breakpoint strategy in a small example for responsive layouts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出横屏与竖屏对照，标出断点策略的依据。原练习是“测量各模块最小可读宽度再设断点”。写出迁移到响应式设计时必须改动的一个假设。

Use [my inputs] to produce this evidence — portrait and landscape pair. Mark an example of breakpoint strategy. Compare with the reference exercise “Measure minimum readable width of each module before setting breakpoints”. Which assumption changes for responsive layouts?

**高阶 · Advanced**　请以前端负责人的视角审查[我的横屏与竖屏对照]。按“依据内容重排而非设备宽度调整布局”判断断点策略是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my portrait and landscape pair] for breakpoint strategy. Apply this definition — Rearrange content based on its needs rather than device width. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬手机平板桌面三档会浪费空间。

Copying phone tablet desktop tiers wastes space.

[↑ 61.14](#61-14) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-10"></a>

### 触控目标 · Touch target

[61.14　响应式设计 · Responsive layouts](project-61.md#s14)　·　`56.10`

屏幕上响应触摸的区域。<br>
An area on screen that responds to touch.

![触控目标 · Touch target](figures/56-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“响应式设计”这一步，用一个小例子说明触控目标。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show touch target in a small example for responsive layouts. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出横屏与竖屏对照，标出触控目标的依据。原练习是“画出图标与可点击边界，检查相邻区域是否重叠”。写出迁移到响应式设计时必须改动的一个假设。

Use [my inputs] to produce this evidence — portrait and landscape pair. Mark an example of touch target. Compare with the reference exercise “Outline icons and their hit areas and check neighboring targets for overlap”. Which assumption changes for responsive layouts?

**高阶 · Advanced**　请以前端负责人的视角审查[我的横屏与竖屏对照]。按“屏幕上响应触摸的区域”判断触控目标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my portrait and landscape pair] for touch target. Apply this definition — An area on screen that responds to touch. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　目标太小会误触相邻项。

Targets that are too small cause accidental taps.

[↑ 61.14](#61-14) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t62-04"></a>

### 安全区域 · Safe area

[61.14　响应式设计 · Responsive layouts](project-61.md#s14)　·　`T62.04`

避开遮挡与系统控件的可用区域。<br>
Usable area clear of system obstructions.

![安全区域 · Safe area](figures/px-62-04.png)

全屏 → 扣除边缘 → 内容 · Screen → Insets → Content

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“全屏 → 扣除边缘 → 内容”演示安全区域，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show safe area with “Screen → Insets → Content”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对响应式设计，把“全屏 → 扣除边缘 → 内容”换成[我的材料]里的例子。保留安全区域的关键关系，做出横屏与竖屏对照并标一处可能失败的地方。

For responsive layouts, adapt “Screen → Insets → Content” to [my material]. Show how safe area works in the new case. Produce this evidence — portrait and landscape pair. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的横屏与竖屏对照]中的安全区域。已知“横屏与竖屏的边缘不同”。旋转屏幕并放大字号，检查保存键和系统手势区域。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review safe area in [my portrait and landscape pair]. Use this criterion — Insets vary with orientation. Rotate with enlarged type and inspect Save against gesture areas. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　横屏与竖屏的边缘不同。

Insets vary with orientation.

[↑ 61.14](#61-14) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-15"></a>

## 61.15　前端组件 · Frontend components

**本节交付 · Deliverable**　卡片状态表 · card state table

[设计令牌 · Design token](#t61-21) · [加载骨架 · Skeleton screen](#t61-40) · [组件变体 · Component variant](#37-10) · [字段级校验 · Field-level validation](#37-06) · [内联校验 · Inline validation](#x37-6a) · [提交后校验 · Post-submission validation](#x37-6b) · [微文案 · Microcopy](#x37-8a) · [表单重置 · Form reset](#o16-1) · [空值校验 · Missing input validation](#o16-19) · [空状态 · Empty state](#o16-23) · [语义化标记 · Semantic HTML](#o16-31) · [焦点管理 · Focus management](#o16-37) · [可访问名称 · Accessible name](#o16-39) · [动态播报区 · ARIA live region](#o16-40) · [内联校验 · Inline validation](#o16-41) · [乐观更新 · Optimistic update](#o16-42)

<a id="t61-21"></a>

### 设计令牌 · Design token

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`T61.21`

把可复用的视觉决策命名。<br>
Name a reusable design decision.

![设计令牌 · Design token](figures/px-61-21.png)

强调色 → 主按钮 → 焦点环 · Accent → Button → Focus ring

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“强调色 → 主按钮 → 焦点环”演示设计令牌，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show design token with “Accent → Button → Focus ring”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对前端组件，把“强调色 → 主按钮 → 焦点环”换成[我的材料]里的例子。保留设计令牌的关键关系，做出卡片状态表并标一处可能失败的地方。

For frontend components, adapt “Accent → Button → Focus ring” to [my material]. Show how design token works in the new case. Produce this evidence — card state table. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的卡片状态表]中的设计令牌。已知“共享值变更时要检查所有使用场景”。替换全局强调色，列出按钮和焦点环是否应共用同一角色。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review design token in [my card state table]. Use this criterion — Check every use when a shared value changes. Change the accent and decide if buttons and focus rings need different tokens. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　共享值变更时要检查所有使用场景。

Check every use when a shared value changes.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-40"></a>

### 加载骨架 · Skeleton screen

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`T61.40`

用位置占位表示内容仍在加载。<br>
Reserve content shapes during loading.

![加载骨架 · Skeleton screen](figures/px-61-40.png)

占位 → 返回 → 正文 · Placeholder → Data → Content

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“占位 → 返回 → 正文”演示加载骨架，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show skeleton screen with “Placeholder → Data → Content”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对前端组件，把“占位 → 返回 → 正文”换成[我的材料]里的例子。保留加载骨架的关键关系，做出卡片状态表并标一处可能失败的地方。

For frontend components, adapt “Placeholder → Data → Content” to [my material]. Show how skeleton screen works in the new case. Produce this evidence — card state table. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的卡片状态表]中的加载骨架。已知“加载状态需要和确实没有数据区分”。分别演练慢响应、空结果和失败，定义占位何时退出。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review skeleton screen in [my card state table]. Use this criterion — Distinguish loading from genuinely empty results. Define when placeholders end for slow, empty and failed responses. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　加载状态需要和确实没有数据区分。

Distinguish loading from genuinely empty results.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-10"></a>

### 组件变体 · Component variant

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`37.10`

同一控件在不同状态下的外观集合。<br>
All visual states of the same control.

![组件变体 · Component variant](figures/37-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明组件变体。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show component variant in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出卡片状态表，标出组件变体的依据。原练习是“为按钮定义默认悬停禁用加载四态”。写出迁移到前端组件时必须改动的一个假设。

Use [my inputs] to produce this evidence — card state table. Mark an example of component variant. Compare with the reference exercise “Define default hover disabled loading states for the button”. Which assumption changes for frontend components?

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“同一控件在不同状态下的外观集合”判断组件变体是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for component variant. Apply this definition — All visual states of the same control. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只画正常态会让开发自行猜测异常样式。

Drawing only normal state forces developers to guess error styles.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-06"></a>

### 字段级校验 · Field-level validation

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`37.06`

在具体输入项旁检查并说明错误。<br>
Checking an individual field and explaining its error in context.

![字段级校验 · Field-level validation](figures/37-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明字段级校验。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show field-level validation in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出卡片状态表，标出字段级校验的依据。原练习是“邮箱格式错误时在该框下方显示原因”。写出迁移到前端组件时必须改动的一个假设。

Use [my inputs] to produce this evidence — card state table. Mark an example of field-level validation. Compare with the reference exercise “Show the reason below the box when email format fails”. Which assumption changes for frontend components?

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“在具体输入项旁检查并说明错误”判断字段级校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for field-level validation. Apply this definition — Checking an individual field and explaining its error in context. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后才报错会让用户怀疑已填内容。

Reporting only after submit makes users doubt earlier entries.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6a"></a>

### 内联校验 · Inline validation

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`x37-6a`

输入时即时提示单个字段问题。<br>
Real-time feedback on a single field as you type.

![内联校验 · Inline validation](figures/x37-6a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以前端组件为例，用两句话对比“内联校验 / 提交后校验”。哪一处体现内联校验？

Publish a bilingual prompt catalogue. Contrast “Inline validation / Post-submission validation” in frontend components in two sentences. Point to inline validation.

**中阶 · Intermediate**　为前端组件做一份卡片状态表。把[我的材料]按“内联校验 / 提交后校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for frontend components — card state table. Sort [my material] under “Inline validation / Post-submission validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的卡片状态表]。如果把“内联校验 / 提交后校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释内联校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table]. Which decision changes if “Inline validation / Post-submission validation” are confused? Give a borderline case, an observable test for inline validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　内联校验 / 提交后校验。提示时机影响打断频率和返工范围。

Inline validation / Post-submission validation. Validation timing changes interruption frequency and rework.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-6b"></a>

### 提交后校验 · Post-submission validation

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`x37-6b`

点击提交后才统一报错。<br>
Errors reported only after clicking submit.

![提交后校验 · Post-submission validation](figures/x37-6b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以前端组件为例，用两句话对比“提交后校验 / 内联校验”。哪一处体现提交后校验？

Publish a bilingual prompt catalogue. Contrast “Post-submission validation / Inline validation” in frontend components in two sentences. Point to post-submission validation.

**中阶 · Intermediate**　为前端组件做一份卡片状态表。把[我的材料]按“提交后校验 / 内联校验”分列，标出需要同时考虑两者的地方。

Produce this evidence for frontend components — card state table. Sort [my material] under “Post-submission validation / Inline validation”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的卡片状态表]。如果把“提交后校验 / 内联校验”混用，哪项判断会变？用一个边界例、一项可观察证据解释提交后校验的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table]. Which decision changes if “Post-submission validation / Inline validation” are confused? Give a borderline case, an observable test for post-submission validation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　提交后校验 / 内联校验。提示时机影响打断频率和返工范围。

Post-submission validation / Inline validation. Validation timing changes interruption frequency and rework.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x37-8a"></a>

### 微文案 · Microcopy

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`x37-8a`

按钮提示等短文本的措辞。<br>
Wording of short texts like buttons and hints.

![微文案 · Microcopy](figures/x37-8a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以前端组件为例，用两句话对比“微文案 / 新手引导”。哪一处体现微文案？

Publish a bilingual prompt catalogue. Contrast “Microcopy / Onboarding tour” in frontend components in two sentences. Point to microcopy.

**中阶 · Intermediate**　为前端组件做一份卡片状态表。把[我的材料]按“微文案 / 新手引导”分列，标出需要同时考虑两者的地方。

Produce this evidence for frontend components — card state table. Sort [my material] under “Microcopy / Onboarding tour”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的卡片状态表]。如果把“微文案 / 新手引导”混用，哪项判断会变？用一个边界例、一项可观察证据解释微文案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table]. Which decision changes if “Microcopy / Onboarding tour” are confused? Give a borderline case, an observable test for microcopy and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　微文案 / 新手引导。局部文字解释眼前动作，完整引导还要安排顺序。

Microcopy / Onboarding tour. Local copy explains one action while onboarding sequences several.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-1"></a>

### 表单重置 · Form reset

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.1`

明确提交后哪些值恢复初始状态。<br>
Determine which fields return to defaults after submission.

![表单重置 · Form reset](../06-编程与数据/16-小工具开发/figures/16-01.png)

图例练习 · Illustration exercise<br>
读书记录小工具。离线网页，输入书名和当天阅读分钟数，不保存到服务器。 减少重复输入书名。提交后只清分钟，显式切换书名，刷新丢失先告知。<br>
Reading log utility. Offline page for title and daily reading minutes. No server storage. Avoid retyping the title. Clear minutes after save, allow title change and warn about refresh loss.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明表单重置。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show form reset in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“明确提交后哪些值恢复初始状态”用在[我的卡片状态表]里。给出运用表单重置之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Determine which fields return to defaults after submission. Show before and after versions for form reset. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“明确提交后哪些值恢复初始状态”判断表单重置是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for form reset. Apply this definition — Determine which fields return to defaults after submission. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 保留所有字段会导致误提交。代码生成不表示已通过测试。

In the illustrated case — Keeping all fields invites stale input. Generated code has not necessarily been tested.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-19"></a>

### 空值校验 · Missing input validation

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.19`

区分未填写、纯空白和合法零值。<br>
Distinguish missing input, whitespace and valid zero.

![空值校验 · Missing input validation](../06-编程与数据/16-小工具开发/figures/16-19.png)

图例练习 · Illustration exercise<br>
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。 区分空白与零。先查原始输入再转数字，保留合法零。<br>
Duration converter. Convert nonnegative whole minutes into hours and remainder on device. Distinguish blank from zero. Inspect raw input before numeric conversion. Preserve zero.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明空值校验。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show missing input validation in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分未填写、纯空白和合法零值”用在[我的卡片状态表]里。给出运用空值校验之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Distinguish missing input, whitespace and valid zero. Show before and after versions for missing input validation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“区分未填写、纯空白和合法零值”判断空值校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for missing input validation. Apply this definition — Distinguish missing input, whitespace and valid zero. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 自动转换可能吞掉空值。示例是规格的一部分。

In the illustrated case — Coercion can erase missing values. Examples help define the contract.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-23"></a>

### 空状态 · Empty state

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.23`

没有可展示数据时的界面。<br>
Interface shown when no data is available.

![空状态 · Empty state](../06-编程与数据/16-小工具开发/figures/16-23.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 处理无人输入。纯空白时清空旧名单并显示输入提示。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Handle no entries. Clear old lists and show guidance on whitespace only.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明空状态。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show empty state in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“没有可展示数据时的界面”用在[我的卡片状态表]里。给出运用空状态之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Interface shown when no data is available. Show before and after versions for empty state. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“没有可展示数据时的界面”判断空状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for empty state. Apply this definition — Interface shown when no data is available. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 旧名单会让用户误认新分组已成功。

In the illustrated case — Stale results can suggest a successful new run.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-31"></a>

### 语义化标记 · Semantic HTML

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.31`

选择能表达内容角色的网页元素。<br>
Using elements that convey the role of content.

![语义化标记 · Semantic HTML](../06-编程与数据/16-小工具开发/figures/16-31.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 改进表单结构。使用标签、提交按钮和两组标题。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. Improve form structure. Use labels, a submit button and two group headings.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明语义化标记。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show semantic HTML in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“选择能表达内容角色的网页元素”用在[我的卡片状态表]里。给出运用语义化标记之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Using elements that convey the role of content. Show before and after versions for semantic HTML. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“选择能表达内容角色的网页元素”判断语义化标记是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for semantic HTML. Apply this definition — Using elements that convey the role of content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 清楚的元素角色帮助辅助技术识别控件。

In the illustrated case — Element roles help assistive tools identify controls.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-37"></a>

### 焦点管理 · Focus management

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.37`

决定操作后键盘落点。<br>
Controlling keyboard focus.

![焦点管理 · Focus management](../06-编程与数据/16-小工具开发/figures/16-37.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点管理」， 完成后移向下一项。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus management”. Focus the next item. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明焦点管理。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show focus management in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“决定操作后键盘落点”用在[我的卡片状态表]里。给出运用焦点管理之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Controlling keyboard focus. Show before and after versions for focus management. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“决定操作后键盘落点”判断焦点管理是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for focus management. Apply this definition — Controlling keyboard focus. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免焦点丢失。

In the illustrated case — Prevents focus loss.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-39"></a>

### 可访问名称 · Accessible name

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.39`

辅助技术识别控件的名称。<br>
Control name for assistive tools.

![可访问名称 · Accessible name](../06-编程与数据/16-小工具开发/figures/16-39.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可访问名称」， 为每个删除键带上任务名。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Accessible name”. Name delete buttons by task. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明可访问名称。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show accessible name in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术识别控件的名称”用在[我的卡片状态表]里。给出运用可访问名称之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Control name for assistive tools. Show before and after versions for accessible name. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“辅助技术识别控件的名称”判断可访问名称是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for accessible name. Apply this definition — Control name for assistive tools. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 区分同名操作。

In the illustrated case — Distinguishes repeated controls.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-40"></a>

### 动态播报区 · ARIA live region

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.40`

辅助技术可获知更新的区域。<br>
Region announcing updates.

![动态播报区 · ARIA live region](../06-编程与数据/16-小工具开发/figures/16-40.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「动态播报区」， 用礼貌级别提示剩余数。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “ARIA live region”. Announce remaining count politely. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明动态播报区。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show ARIA live region in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“辅助技术可获知更新的区域”用在[我的卡片状态表]里。给出运用动态播报区之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Region announcing updates. Show before and after versions for ARIA live region. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“辅助技术可获知更新的区域”判断动态播报区是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for ARIA live region. Apply this definition — Region announcing updates. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 不必夺取焦点。

In the illustrated case — Avoids stealing focus.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-41"></a>

### 内联校验 · Inline validation

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.41`

在字段附近显示问题。<br>
Feedback beside a field.

![内联校验 · Inline validation](../06-编程与数据/16-小工具开发/figures/16-41.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「内联校验」， 空项就地提示。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Inline validation”. Flag blank entries beside input. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明内联校验。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show inline validation in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在字段附近显示问题”用在[我的卡片状态表]里。给出运用内联校验之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Feedback beside a field. Show before and after versions for inline validation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“在字段附近显示问题”判断内联校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for inline validation. Apply this definition — Feedback beside a field. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 便于定位修改。

In the illustrated case — Localizes correction.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-42"></a>

### 乐观更新 · Optimistic update

[61.15　前端组件 · Frontend components](project-61.md#s15)　·　`o16.42`

确认写入前先改界面。<br>
Updating UI before confirmation.

![乐观更新 · Optimistic update](../06-编程与数据/16-小工具开发/figures/16-42.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「乐观更新」， 模拟保存失败恢复。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Optimistic update”. Simulate failed save and restore. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“前端组件”这一步，用一个小例子说明乐观更新。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show optimistic update in a small example for frontend components. Name a clue I can find in the result.

**中阶 · Intermediate**　把“确认写入前先改界面”用在[我的卡片状态表]里。给出运用乐观更新之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my card state table] — Updating UI before confirmation. Show before and after versions for optimistic update. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的卡片状态表]。按“确认写入前先改界面”判断乐观更新是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card state table] for optimistic update. Apply this definition — Updating UI before confirmation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 界面可能领先存储。

In the illustrated case — UI can outrun storage.

[↑ 61.15](#61-15) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-16"></a>

## 61.16　后端开发 · Backend development

**本节交付 · Deliverable**　请求和返回样本 · request and response pair

[接口端点 · API endpoint](#t61-23) · [幂等性 · Idempotency](#06-04) · [契约测试 · Contract test](#06-14) · [参数校验 · Parameter validation](#11-05) · [异步任务 · Async task](#o16-59) · [异步结果对象 · Promise](#o16-60) · [异步等待 · Async/await](#o16-61) · [竞态条件 · Race condition](#o16-62) · [请求序号 · Request sequence number](#o16-63) · [状态机 · State machine](#o16-64) · [异常传播 · Error propagation](#o16-65)

<a id="t61-23"></a>

### 接口端点 · API endpoint

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`T61.23`

服务为某种操作提供的具体地址。<br>
An address for a service operation.

![接口端点 · API endpoint](figures/px-61-23.png)

读取 → 书目 → 列表 · GET → Books → List

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“读取 → 书目 → 列表”演示接口端点，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show API endpoint with “GET → Books → List”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对后端开发，把“读取 → 书目 → 列表”换成[我的材料]里的例子。保留接口端点的关键关系，做出请求和返回样本并标一处可能失败的地方。

For backend development, adapt “GET → Books → List” to [my material]. Show how API endpoint works in the new case. Produce this evidence — request and response pair. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的请求和返回样本]中的接口端点。已知“同一路径的不同动作需要区分”。为无记录、请求失败和合法空列表分别写响应与前端文案。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review API endpoint in [my request and response pair]. Use this criterion — Separate actions sharing one path. Specify missing records, failed requests and valid empty lists with corresponding UI copy. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一路径的不同动作需要区分。

Separate actions sharing one path.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-04"></a>

### 幂等性 · Idempotency

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`06.04`

同一请求重复发送产生相同结果。<br>
Repeating a request yields the same result.

![幂等性 · Idempotency](figures/06-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show idempotency in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出请求和返回样本，标出幂等性的依据。原练习是“给写操作加唯一键防止重复提交”。写出迁移到后端开发时必须改动的一个假设。

Use [my inputs] to produce this evidence — request and response pair. Mark an example of idempotency. Compare with the reference exercise “Add unique keys to writes to prevent duplicate submissions”. Which assumption changes for backend development?

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“同一请求重复发送产生相同结果”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for idempotency. Apply this definition — Repeating a request yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　网络重试造成重复扣款或重复记录。

Network retries cause duplicate charges or records.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-14"></a>

### 契约测试 · Contract test

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`06.14`

验证提供方与消费方约定一致的测试。<br>
Test verifying provider and consumer agree on contract.

![契约测试 · Contract test](figures/06-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明契约测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show contract test in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出请求和返回样本，标出契约测试的依据。原练习是“用 OpenAPI 规范生成客户端桩做集成校验”。写出迁移到后端开发时必须改动的一个假设。

Use [my inputs] to produce this evidence — request and response pair. Mark an example of contract test. Compare with the reference exercise “Generate client stubs from OpenAPI spec for integration checks”. Which assumption changes for backend development?

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“验证提供方与消费方约定一致的测试”判断契约测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for contract test. Apply this definition — Test verifying provider and consumer agree on contract. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　接口悄悄改字段名导致线上调用静默失败。

Silent field renames cause silent production call failures.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-05"></a>

### 参数校验 · Parameter validation

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`11.05`

检查工具入参类型取值范围是否合法。<br>
Checking that tool inputs have valid types and ranges.

![参数校验 · Parameter validation](figures/11-05.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明参数校验。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show parameter validation in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出请求和返回样本，标出参数校验的依据。原练习是“在调用前用模式校验日期格式与必填字段”。写出迁移到后端开发时必须改动的一个假设。

Use [my inputs] to produce this evidence — request and response pair. Mark an example of parameter validation. Compare with the reference exercise “Validate date formats and required fields against a schema before calling”. Which assumption changes for backend development?

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“检查工具入参类型取值范围是否合法”判断参数校验是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for parameter validation. Apply this definition — Checking that tool inputs have valid types and ranges. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　非法参数会让工具报错或写入脏数据。

Invalid parameters cause tool errors or dirty data writes.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-59"></a>

### 异步任务 · Async task

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.59`

结果稍后到达的工作。<br>
Work completing later.

![异步任务 · Async task](../06-编程与数据/16-小工具开发/figures/16-59.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async task”. Trace start and finish order. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明异步任务。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show async task in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果稍后到达的工作”用在[我的请求和返回样本]里。给出运用异步任务之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Work completing later. Show before and after versions for async task. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“结果稍后到达的工作”判断异步任务是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for async task. Apply this definition — Work completing later. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两种顺序可能相反。

In the illustrated case — Orders can reverse.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-60"></a>

### 异步结果对象 · Promise

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.60`

表示未来成功或失败的对象。<br>
Object representing eventual outcome.

![异步结果对象 · Promise](../06-编程与数据/16-小工具开发/figures/16-60.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步结果对象」，处理两种结果。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Promise”. Handle fulfillment and rejection. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明异步结果对象。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show promise in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“表示未来成功或失败的对象”用在[我的请求和返回样本]里。给出运用异步结果对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Object representing eventual outcome. Show before and after versions for promise. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“表示未来成功或失败的对象”判断异步结果对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for promise. Apply this definition — Object representing eventual outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败也需更新界面。

In the illustrated case — Failures need UI handling.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-61"></a>

### 异步等待 · Async/await

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.61`

顺序书写异步流程。<br>
Sequential syntax for asynchronous work.

![异步等待 · Async/await](../06-编程与数据/16-小工具开发/figures/16-61.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异步等待」，分开两次调用。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Async/await”. Separate the invocations. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明异步等待。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show async/await in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“顺序书写异步流程”用在[我的请求和返回样本]里。给出运用异步等待之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Sequential syntax for asynchronous work. Show before and after versions for async/await. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“顺序书写异步流程”判断异步等待是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for async/await. Apply this definition — Sequential syntax for asynchronous work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 单次等待不排列所有调用。

In the illustrated case — Await does not order separate calls.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-62"></a>

### 竞态条件 · Race condition

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.62`

结果依赖非确定顺序。<br>
Outcome depends on timing.

![竞态条件 · Race condition](../06-编程与数据/16-小工具开发/figures/16-62.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Race condition”. Delay the first read. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明竞态条件。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show race condition in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“结果依赖非确定顺序”用在[我的请求和返回样本]里。给出运用竞态条件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Outcome depends on timing. Show before and after versions for race condition. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“结果依赖非确定顺序”判断竞态条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for race condition. Apply this definition — Outcome depends on timing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 暴露过期覆盖。

In the illustrated case — Reveals stale overwrite.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-63"></a>

### 请求序号 · Request sequence number

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.63`

给每次请求递增编号。<br>
Monotonic operation ID.

![请求序号 · Request sequence number](../06-编程与数据/16-小工具开发/figures/16-63.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「请求序号」，只接受最新编号。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Request sequence number”. Accept latest ID only. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明请求序号。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show request sequence number in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“给每次请求递增编号”用在[我的请求和返回样本]里。给出运用请求序号之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Monotonic operation ID. Show before and after versions for request sequence number. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“给每次请求递增编号”判断请求序号是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for request sequence number. Apply this definition — Monotonic operation ID. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 完成顺序不可控。

In the illustrated case — Completion order varies.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-64"></a>

### 状态机 · State machine

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.64`

允许的状态及转换。<br>
Allowed states and transitions.

![状态机 · State machine](../06-编程与数据/16-小工具开发/figures/16-64.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “State machine”. List idle loading success failure. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明状态机。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show state machine in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“允许的状态及转换”用在[我的请求和返回样本]里。给出运用状态机之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Allowed states and transitions. Show before and after versions for state machine. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“允许的状态及转换”判断状态机是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for state machine. Apply this definition — Allowed states and transitions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止状态冲突。

In the illustrated case — Prevents contradictions.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-65"></a>

### 异常传播 · Error propagation

[61.16　后端开发 · Backend development](project-61.md#s16)　·　`o16.65`

错误沿调用关系传递。<br>
Errors travel through calls.

![异常传播 · Error propagation](../06-编程与数据/16-小工具开发/figures/16-65.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「异常传播」，指定哪层显示提示。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Error propagation”. Choose error display layer. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“后端开发”这一步，用一个小例子说明异常传播。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show error propagation in a small example for backend development. Name a clue I can find in the result.

**中阶 · Intermediate**　把“错误沿调用关系传递”用在[我的请求和返回样本]里。给出运用异常传播之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my request and response pair] — Errors travel through calls. Show before and after versions for error propagation. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的请求和返回样本]。按“错误沿调用关系传递”判断异常传播是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my request and response pair] for error propagation. Apply this definition — Errors travel through calls. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 避免重复弹窗。

In the illustrated case — Avoids duplicate messages.

[↑ 61.16](#61-16) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-17"></a>

## 61.17　数据库与迁移 · Database and migrations

**本节交付 · Deliverable**　旧编号迁移对账 · old ID reconciliation

[数据迁移 · Schema migration](#t61-24) · [外键约束 · Foreign key constraint](#06-08) · [关联基数 · Join cardinality](#06-09) · [乐观锁 · Optimistic locking](#x06-4a) · [悲观锁 · Pessimistic locking](#x06-4b) · [左连接 · Left join](#x06-5a) · [反连接 · Anti-join](#x06-5b) · [唯一标识符 · Unique identifier](#o16-46) · [数组 · Array](#o16-47) · [对象 · Object](#o16-48) · [映射表 · Map](#o16-49) · [集合 · Set](#o16-50) · [序列化 · Serialization](#o16-53) · [反序列化 · Deserialization](#o16-54)

<a id="t61-24"></a>

### 数据迁移 · Schema migration

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`T61.24`

按版本逐步改变数据结构。<br>
Change a data structure in versioned steps.

![数据迁移 · Schema migration](figures/px-61-24.png)

旧表 → 补语言列 → 新表 · v1 → Locale → v2

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“旧表 → 补语言列 → 新表”演示数据迁移，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show schema migration with “v1 → Locale → v2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对数据库与迁移，把“旧表 → 补语言列 → 新表”换成[我的材料]里的例子。保留数据迁移的关键关系，做出旧编号迁移对账并标一处可能失败的地方。

For database and migrations, adapt “v1 → Locale → v2” to [my material]. Show how schema migration works in the new case. Produce this evidence — old ID reconciliation. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的旧编号迁移对账]中的数据迁移。已知“旧记录也要有可解释的默认值”。给旧记录补充语言字段，列出迁移前后条数与缺译处理。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review schema migration in [my old ID reconciliation]. Use this criterion — Old rows need a meaningful default. Add a language field to legacy rows. Reconcile counts and handle missing translations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　旧记录也要有可解释的默认值。

Old rows need a meaningful default.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-08"></a>

### 外键约束 · Foreign key constraint

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`06.08`

强制子表引用值必须存在于父表。<br>
Enforcing child table references exist in parent table.

![外键约束 · Foreign key constraint](figures/06-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明外键约束。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show foreign key constraint in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出旧编号迁移对账，标出外键约束的依据。原练习是“用订单和顾客的示例核对引用关系，列出找不到父记录的行，勿修改数据”。写出迁移到数据库与迁移时必须改动的一个假设。

Use [my inputs] to produce this evidence — old ID reconciliation. Mark an example of foreign key constraint. Compare with the reference exercise “Use a sample of orders and customers to find missing parent rows without changing data”. Which assumption changes for database and migrations?

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“强制子表引用值必须存在于父表”判断外键约束是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for foreign key constraint. Apply this definition — Enforcing child table references exist in parent table. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　迁移时漏掉父记录会使订单失去可追溯的归属。

A missing parent record can make orders impossible to trace.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-09"></a>

### 关联基数 · Join cardinality

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`06.09`

连接键在两侧各自对应多少行。<br>
The number of rows matching a key on each side of a join.

![关联基数 · Join cardinality](figures/06-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明关联基数。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show join cardinality in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出旧编号迁移对账，标出关联基数的依据。原练习是“用一笔订单两件商品演示连表，比较连表前后订单总金额”。写出迁移到数据库与迁移时必须改动的一个假设。

Use [my inputs] to produce this evidence — old ID reconciliation. Mark an example of join cardinality. Compare with the reference exercise “Join one order to two line items and compare the order total before and after”. Which assumption changes for database and migrations?

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“连接键在两侧各自对应多少行”判断关联基数是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for join cardinality. Apply this definition — The number of rows matching a key on each side of a join. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　若两行都保留了整单金额，直接相加会把同一笔销售算两次。先确定每行代表什么，再查一对多匹配。用几行样本验证汇总前后的金额。

Summing an order total repeated on two item rows counts the same sale twice. Define row grain and check one-to-many matches. Reconcile a small sample before and after the join.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-4a"></a>

### 乐观锁 · Optimistic locking

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`x06-4a`

提交时才检查版本号是否变化。<br>
Check version number only at commit time.

![乐观锁 · Optimistic locking](figures/x06-4a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据库与迁移为例，用两句话对比“乐观锁 / 悲观锁”。哪一处体现乐观锁？

Publish a bilingual prompt catalogue. Contrast “Optimistic locking / Pessimistic locking” in database and migrations in two sentences. Point to optimistic locking.

**中阶 · Intermediate**　为数据库与迁移做一份旧编号迁移对账。把[我的材料]按“乐观锁 / 悲观锁”分列，标出需要同时考虑两者的地方。

Produce this evidence for database and migrations — old ID reconciliation. Sort [my material] under “Optimistic locking / Pessimistic locking”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧编号迁移对账]。如果把“乐观锁 / 悲观锁”混用，哪项判断会变？用一个边界例、一项可观察证据解释乐观锁的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation]. Which decision changes if “Optimistic locking / Pessimistic locking” are confused? Give a borderline case, an observable test for optimistic locking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　乐观锁 / 悲观锁。并发冲突越多，重试和等待的成本越要分开核算。

Optimistic locking / Pessimistic locking. Frequent conflicts make retry cost and waiting cost worth separating.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-4b"></a>

### 悲观锁 · Pessimistic locking

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`x06-4b`

操作前就加锁阻止他人修改。<br>
Lock before operation to block others.

![悲观锁 · Pessimistic locking](figures/x06-4b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据库与迁移为例，用两句话对比“悲观锁 / 乐观锁”。哪一处体现悲观锁？

Publish a bilingual prompt catalogue. Contrast “Pessimistic locking / Optimistic locking” in database and migrations in two sentences. Point to pessimistic locking.

**中阶 · Intermediate**　为数据库与迁移做一份旧编号迁移对账。把[我的材料]按“悲观锁 / 乐观锁”分列，标出需要同时考虑两者的地方。

Produce this evidence for database and migrations — old ID reconciliation. Sort [my material] under “Pessimistic locking / Optimistic locking”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧编号迁移对账]。如果把“悲观锁 / 乐观锁”混用，哪项判断会变？用一个边界例、一项可观察证据解释悲观锁的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation]. Which decision changes if “Pessimistic locking / Optimistic locking” are confused? Give a borderline case, an observable test for pessimistic locking and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　悲观锁 / 乐观锁。并发冲突越多，重试和等待的成本越要分开核算。

Pessimistic locking / Optimistic locking. Frequent conflicts make retry cost and waiting cost worth separating.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-5a"></a>

### 左连接 · Left join

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`x06-5a`

保留左表全部行匹配右表。<br>
Keep all left rows, match right table.

![左连接 · Left join](figures/x06-5a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据库与迁移为例，用两句话对比“左连接 / 反连接”。哪一处体现左连接？

Publish a bilingual prompt catalogue. Contrast “Left join / Anti-join” in database and migrations in two sentences. Point to left join.

**中阶 · Intermediate**　为数据库与迁移做一份旧编号迁移对账。把[我的材料]按“左连接 / 反连接”分列，标出需要同时考虑两者的地方。

Produce this evidence for database and migrations — old ID reconciliation. Sort [my material] under “Left join / Anti-join”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧编号迁移对账]。如果把“左连接 / 反连接”混用，哪项判断会变？用一个边界例、一项可观察证据解释左连接的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation]. Which decision changes if “Left join / Anti-join” are confused? Give a borderline case, an observable test for left join and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　左连接 / 反连接。要找漏匹配的记录就应单列未命中行。

Left join / Anti-join. Missing matches are easier to audit when isolated.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x06-5b"></a>

### 反连接 · Anti-join

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`x06-5b`

只取左表中无对应右表的行。<br>
Only left rows with no matching right row.

![反连接 · Anti-join](figures/x06-5b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据库与迁移为例，用两句话对比“反连接 / 左连接”。哪一处体现反连接？

Publish a bilingual prompt catalogue. Contrast “Anti-join / Left join” in database and migrations in two sentences. Point to anti-join.

**中阶 · Intermediate**　为数据库与迁移做一份旧编号迁移对账。把[我的材料]按“反连接 / 左连接”分列，标出需要同时考虑两者的地方。

Produce this evidence for database and migrations — old ID reconciliation. Sort [my material] under “Anti-join / Left join”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧编号迁移对账]。如果把“反连接 / 左连接”混用，哪项判断会变？用一个边界例、一项可观察证据解释反连接的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation]. Which decision changes if “Anti-join / Left join” are confused? Give a borderline case, an observable test for anti-join and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　反连接 / 左连接。要找漏匹配的记录就应单列未命中行。

Anti-join / Left join. Missing matches are easier to audit when isolated.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-46"></a>

### 唯一标识符 · Unique identifier

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.46`

区分对象的稳定编号。<br>
Stable item identity.

![唯一标识符 · Unique identifier](../06-编程与数据/16-小工具开发/figures/16-46.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「唯一标识符」，按ID更新。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Unique identifier”. Update by ID. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明唯一标识符。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show unique identifier in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“区分对象的稳定编号”用在[我的旧编号迁移对账]里。给出运用唯一标识符之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Stable item identity. Show before and after versions for unique identifier. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“区分对象的稳定编号”判断唯一标识符是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for unique identifier. Apply this definition — Stable item identity. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 名称可以相同。

In the illustrated case — Names may repeat.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-47"></a>

### 数组 · Array

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.47`

按顺序存放的集合。<br>
Ordered collection.

![数组 · Array](../06-编程与数据/16-小工具开发/figures/16-47.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「数组」，保留添加顺序。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Array”. Preserve insertion order. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明数组。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show array in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按顺序存放的集合”用在[我的旧编号迁移对账]里。给出运用数组之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Ordered collection. Show before and after versions for array. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“按顺序存放的集合”判断数组是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for array. Apply this definition — Ordered collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 位置可变化。

In the illustrated case — Positions can change.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-48"></a>

### 对象 · Object

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.48`

把相关属性组合在一起。<br>
Named fields grouped together.

![对象 · Object](../06-编程与数据/16-小工具开发/figures/16-48.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「对象」，让数量跟随名称。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Object”. Keep quantity with name. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明对象。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show object in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把相关属性组合在一起”用在[我的旧编号迁移对账]里。给出运用对象之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Named fields grouped together. Show before and after versions for object. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“把相关属性组合在一起”判断对象是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for object. Apply this definition — Named fields grouped together. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 防止平行数组错位。

In the illustrated case — Avoids parallel-array drift.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-49"></a>

### 映射表 · Map

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.49`

用键查找值的结构。<br>
Keyed collection.

![映射表 · Map](../06-编程与数据/16-小工具开发/figures/16-49.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「映射表」，按编号取条目。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Map”. Retrieve items by ID. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明映射表。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show map in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“用键查找值的结构”用在[我的旧编号迁移对账]里。给出运用映射表之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Keyed collection. Show before and after versions for map. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“用键查找值的结构”判断映射表是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for map. Apply this definition — Keyed collection. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 无需依赖可变排序。

In the illustrated case — Independent of order.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-50"></a>

### 集合 · Set

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.50`

不重复值的容器。<br>
Container of distinct values.

![集合 · Set](../06-编程与数据/16-小工具开发/figures/16-50.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「集合」，存已购编号。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Set”. Store purchased IDs. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明集合。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show set in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“不重复值的容器”用在[我的旧编号迁移对账]里。给出运用集合之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Container of distinct values. Show before and after versions for set. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“不重复值的容器”判断集合是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for set. Apply this definition — Container of distinct values. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 重复标记不叠加。

In the illustrated case — Repeated marks coalesce.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-53"></a>

### 序列化 · Serialization

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.53`

把数据转成可保存形式。<br>
Encoding data for storage.

![序列化 · Serialization](../06-编程与数据/16-小工具开发/figures/16-53.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「序列化」，把条目转成JSON。 展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Serialization”. Encode records as JSON. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明序列化。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show serialization in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把数据转成可保存形式”用在[我的旧编号迁移对账]里。给出运用序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Encoding data for storage. Show before and after versions for serialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“把数据转成可保存形式”判断序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for serialization. Apply this definition — Encoding data for storage. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 对象需跨存储边界。

In the illustrated case — Objects cross storage boundaries.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-54"></a>

### 反序列化 · Deserialization

[61.17　数据库与迁移 · Database and migrations](project-61.md#s17)　·　`o16.54`

从保存形式还原数据。<br>
Rebuilding saved data.

![反序列化 · Deserialization](../06-编程与数据/16-小工具开发/figures/16-54.png)

图例练习 · Illustration exercise<br>
用JavaScript写本地购物清单，允许同名条目，含名称、 数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。<br>
Write a local JS shopping list with repeated names, quantities and purchased flags. Focus on “Deserialization”. Check fields after parsing. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据库与迁移”这一步，用一个小例子说明反序列化。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show deserialization in a small example for database and migrations. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从保存形式还原数据”用在[我的旧编号迁移对账]里。给出运用反序列化之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my old ID reconciliation] — Rebuilding saved data. Show before and after versions for deserialization. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧编号迁移对账]。按“从保存形式还原数据”判断反序列化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my old ID reconciliation] for deserialization. Apply this definition — Rebuilding saved data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 语法正确也可能缺项。

In the illustrated case — Valid syntax can lack fields.

[↑ 61.17](#61-17) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-18"></a>

## 61.18　用户系统 · Accounts and access

**本节交付 · Deliverable**　匿名和编辑者权限表 · guest and editor rights

[会话 · Session](#t61-25) · [身份验证 · Authentication](#x40-2a) · [授权 · Authorization](#x40-2b) · [多因素认证 · MFA](#40-09) · [最小权限 · Least privilege](#40-10) · [数据最小化 · Data minimization](#40-12)

<a id="t61-25"></a>

### 会话 · Session

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`T61.25`

在多次请求间延续访问状态。<br>
Carry access state across requests.

![会话 · Session](figures/px-61-25.png)

登录 → 使用 → 到期 · Sign in → Use → Expire

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“登录 → 使用 → 到期”演示会话，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show session with “Sign in → Use → Expire”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对用户系统，把“登录 → 使用 → 到期”换成[我的材料]里的例子。保留会话的关键关系，做出匿名和编辑者权限表并标一处可能失败的地方。

For accounts and access, adapt “Sign in → Use → Expire” to [my material]. Show how session works in the new case. Produce this evidence — guest and editor rights. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的匿名和编辑者权限表]中的会话。已知“过期时要让用户知道如何继续”。让编辑中途过期，核对草稿保留和重新登录后的操作权限。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review session in [my guest and editor rights]. Use this criterion — Users need a recovery path after expiry. Expire a session during editing. Verify draft retention and rights on return. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　过期时要让用户知道如何继续。

Users need a recovery path after expiry.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2a"></a>

### 身份验证 · Authentication

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`x40-2a`

核实访问者所声明的身份。<br>
Checking a claimed identity.

![身份验证 · Authentication](figures/x40-2a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以用户系统为例，用两句话对比“身份验证 / 授权”。哪一处体现身份验证？

Publish a bilingual prompt catalogue. Contrast “Authentication / Authorization” in accounts and access in two sentences. Point to authentication.

**中阶 · Intermediate**　为用户系统做一份匿名和编辑者权限表。把[我的材料]按“身份验证 / 授权”分列，标出需要同时考虑两者的地方。

Produce this evidence for accounts and access — guest and editor rights. Sort [my material] under “Authentication / Authorization”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的匿名和编辑者权限表]。如果把“身份验证 / 授权”混用，哪项判断会变？用一个边界例、一项可观察证据解释身份验证的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my guest and editor rights]. Which decision changes if “Authentication / Authorization” are confused? Give a borderline case, an observable test for authentication and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　身份验证 / 授权。核实身份之后仍要检查所请求动作的权限。

Authentication / Authorization. A verified identity still needs permission for a requested action.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-2b"></a>

### 授权 · Authorization

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`x40-2b`

确认该身份可以进行哪些操作。<br>
Determining which actions an identity may perform.

![授权 · Authorization](figures/x40-2b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以用户系统为例，用两句话对比“授权 / 身份验证”。哪一处体现授权？

Publish a bilingual prompt catalogue. Contrast “Authorization / Authentication” in accounts and access in two sentences. Point to authorization.

**中阶 · Intermediate**　为用户系统做一份匿名和编辑者权限表。把[我的材料]按“授权 / 身份验证”分列，标出需要同时考虑两者的地方。

Produce this evidence for accounts and access — guest and editor rights. Sort [my material] under “Authorization / Authentication”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的匿名和编辑者权限表]。如果把“授权 / 身份验证”混用，哪项判断会变？用一个边界例、一项可观察证据解释授权的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my guest and editor rights]. Which decision changes if “Authorization / Authentication” are confused? Give a borderline case, an observable test for authorization and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　授权 / 身份验证。核实身份之后仍要检查所请求动作的权限。

Authorization / Authentication. A verified identity still needs permission for a requested action.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-09"></a>

### 多因素认证 · MFA

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`40.09`

登录时组合两类或更多不同的验证因素。<br>
Combining two or more distinct factor types at sign-in.

![多因素认证 · MFA](figures/40-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“用户系统”这一步，用一个小例子说明多因素认证。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show MFA in a small example for accounts and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出匿名和编辑者权限表，标出多因素认证的依据。原练习是“用示意图说明密码与实体安全密钥如何代表两类因素”。写出迁移到用户系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest and editor rights. Mark an example of MFA. Compare with the reference exercise “Show how a password and physical security key represent two different factors”. Which assumption changes for accounts and access?

**高阶 · Advanced**　请以前端负责人的视角审查[我的匿名和编辑者权限表]。按“登录时组合两类或更多不同的验证因素”判断多因素认证是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my guest and editor rights] for MFA. Apply this definition — Combining two or more distinct factor types at sign-in. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　当一个因素泄露时，第二种独立的因素仍能提供保护。

An independent second factor can offer protection if the first is exposed.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-10"></a>

### 最小权限 · Least privilege

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`40.10`

只授予完成工作所需的最小访问权。<br>
Granting only the access needed to complete the work.

![最小权限 · Least privilege](figures/40-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“用户系统”这一步，用一个小例子说明最小权限。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show least privilege in a small example for accounts and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出匿名和编辑者权限表，标出最小权限的依据。原练习是“每季度审查一次各角色实际使用的权限”。写出迁移到用户系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest and editor rights. Mark an example of least privilege. Compare with the reference exercise “Review each role’s actually used permissions quarterly”. Which assumption changes for accounts and access?

**高阶 · Advanced**　请以前端负责人的视角审查[我的匿名和编辑者权限表]。按“只授予完成工作所需的最小访问权”判断最小权限是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my guest and editor rights] for least privilege. Apply this definition — Granting only the access needed to complete the work. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长期积累的多余权限会成为横向移动通道。

Accumulated excess permissions become lateral-movement paths.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-12"></a>

### 数据最小化 · Data minimization

[61.18　用户系统 · Accounts and access](project-61.md#s18)　·　`40.12`

只收集实现目的所必需的数据。<br>
Collecting only data necessary for the stated purpose.

![数据最小化 · Data minimization](figures/40-12.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“用户系统”这一步，用一个小例子说明数据最小化。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show data minimization in a small example for accounts and access. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出匿名和编辑者权限表，标出数据最小化的依据。原练习是“找出注册表单中没有明确用途的字段，说明理由”。写出迁移到用户系统时必须改动的一个假设。

Use [my inputs] to produce this evidence — guest and editor rights. Mark an example of data minimization. Compare with the reference exercise “Identify sign-up fields lacking a clear purpose and explain why”. Which assumption changes for accounts and access?

**高阶 · Advanced**　请以前端负责人的视角审查[我的匿名和编辑者权限表]。按“只收集实现目的所必需的数据”判断数据最小化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my guest and editor rights] for data minimization. Apply this definition — Collecting only data necessary for the stated purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　保留无关字段会增加泄露时的影响面。

Keeping irrelevant fields widens the exposure if leaked.

[↑ 61.18](#61-18) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-19"></a>

## 61.19　管理后台 · Admin workspace

**本节交付 · Deliverable**　待审到发布的记录 · moderation trail

[操作优先级 · Action priority](#37-07) · [人工确认 · Human approval](#11-09) · [变更日志 · Changelog](#05-14) · [日志 · Log](#x40-3a)

<a id="37-07"></a>

### 操作优先级 · Action priority

[61.19　管理后台 · Admin workspace](project-61.md#s19)　·　`37.07`

把高频高影响按钮放在最显眼位置。<br>
Place high-frequency high-impact buttons in the most visible spot.

![操作优先级 · Action priority](figures/37-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“管理后台”这一步，用一个小例子说明操作优先级。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show action priority in a small example for admin workspace. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待审到发布的记录，标出操作优先级的依据。原练习是“把批量导出放在表格工具栏左侧”。写出迁移到管理后台时必须改动的一个假设。

Use [my inputs] to produce this evidence — moderation trail. Mark an example of action priority. Compare with the reference exercise “Put bulk export on the left side of the table toolbar”. Which assumption changes for admin workspace?

**高阶 · Advanced**　请以前端负责人的视角审查[我的待审到发布的记录]。按“把高频高影响按钮放在最显眼位置”判断操作优先级是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my moderation trail] for action priority. Apply this definition — Place high-frequency high-impact buttons in the most visible spot. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把删除放最前容易误触清空数据。

Leading with delete invites accidental mass removal.

[↑ 61.19](#61-19) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-09"></a>

### 人工确认 · Human approval

[61.19　管理后台 · Admin workspace](project-61.md#s19)　·　`11.09`

高风险动作执行前由人点头放行。<br>
A person authorizing a high-risk action before it runs.

![人工确认 · Human approval](figures/11-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“管理后台”这一步，用一个小例子说明人工确认。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show human approval in a small example for admin workspace. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待审到发布的记录，标出人工确认的依据。原练习是“让外发邮件停在草稿阶段，列清收件人和附件供复核”。写出迁移到管理后台时必须改动的一个假设。

Use [my inputs] to produce this evidence — moderation trail. Mark an example of human approval. Compare with the reference exercise “Keep outgoing mail in drafts and list recipients and attachments for review”. Which assumption changes for admin workspace?

**高阶 · Advanced**　请以前端负责人的视角审查[我的待审到发布的记录]。按“高风险动作执行前由人点头放行”判断人工确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my moderation trail] for human approval. Apply this definition — A person authorizing a high-risk action before it runs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　地址自动补全可能选中同名的其他人。

Autocomplete can pick a different recipient with the same name.

[↑ 61.19](#61-19) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-14"></a>

### 变更日志 · Changelog

[61.19　管理后台 · Admin workspace](project-61.md#s19)　·　`05.14`

每次版本更新对用户可见的改动说明。<br>
User-visible change notes for each release.

![变更日志 · Changelog](figures/05-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“管理后台”这一步，用一个小例子说明变更日志。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show changelog in a small example for admin workspace. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出待审到发布的记录，标出变更日志的依据。原练习是“在应用商店更新页列出新增与修复项”。写出迁移到管理后台时必须改动的一个假设。

Use [my inputs] to produce this evidence — moderation trail. Mark an example of changelog. Compare with the reference exercise “List new and fixed items on the store update page”. Which assumption changes for admin workspace?

**高阶 · Advanced**　请以前端负责人的视角审查[我的待审到发布的记录]。按“每次版本更新对用户可见的改动说明”判断变更日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my moderation trail] for changelog. Apply this definition — User-visible change notes for each release. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用户不知道改了什么就不会重新打开。

Users who see no changes won’t reopen the app.

[↑ 61.19](#61-19) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-3a"></a>

### 日志 · Log

[61.19　管理后台 · Admin workspace](project-61.md#s19)　·　`x40-3a`

按事件保留的记录。<br>
Records of individual events.

![日志 · Log](figures/x40-3a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以管理后台为例，用两句话对比“日志 / 指标”。哪一处体现日志？

Publish a bilingual prompt catalogue. Contrast “Log / Metric” in admin workspace in two sentences. Point to log.

**中阶 · Intermediate**　为管理后台做一份待审到发布的记录。把[我的材料]按“日志 / 指标”分列，标出需要同时考虑两者的地方。

Produce this evidence for admin workspace — moderation trail. Sort [my material] under “Log / Metric”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的待审到发布的记录]。如果把“日志 / 指标”混用，哪项判断会变？用一个边界例、一项可观察证据解释日志的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my moderation trail]. Which decision changes if “Log / Metric” are confused? Give a borderline case, an observable test for log and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　日志 / 指标。汇总值用于识别趋势，单条记录用于回查细节。

Log / Metric. Aggregates show trends while event records preserve detail.

[↑ 61.19](#61-19) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-20"></a>

## 61.20　订单与支付 · Orders and payments

**本节交付 · Deliverable**　测试订单流水 · test order ledger

[支付回调 · Webhook notification](#t61-27) · [结账流程 · Checkout](#t71-02) · [库存预留 · Stock reservation](#t71-03) · [部分退款 · Partial refund](#t71-04) · [订单履约 · Order fulfilment](#t71-05) · [套餐权益 · Entitlement](#t66-03) · [按比例计费 · Proration](#t66-04) · [幂等性 · Idempotency](#11-11)

<a id="t61-27"></a>

### 支付回调 · Webhook notification

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T61.27`

由支付服务主动发送交易事件。<br>
A payment service sends transaction events.

![支付回调 · Webhook notification](figures/px-61-27.png)

测试成功 → 通知 → 核对订单 · Test paid → Event → Reconcile

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“测试成功 → 通知 → 核对订单”演示支付回调，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show webhook notification with “Test paid → Event → Reconcile”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“测试成功 → 通知 → 核对订单”换成[我的材料]里的例子。保留支付回调的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “Test paid → Event → Reconcile” to [my material]. Show how webhook notification works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的支付回调。已知“返回成功页面不能单独证明已经收款”。在测试环境重放同一成功通知，验证没有新增第二笔订单。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review webhook notification in [my test order ledger]. Use this criterion — A success page alone cannot verify settlement. Replay one success notification in a test environment and verify a single order. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　返回成功页面不能单独证明已经收款。

A success page alone cannot verify settlement.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t71-02"></a>

### 结账流程 · Checkout

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T71.02`

从核对购物车到确认订单的步骤。<br>
Steps from cart review to order confirmation.

![结账流程 · Checkout](figures/px-71-02.png)

购物车 → 配送 → 确认 · Cart → Delivery → Confirm

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“购物车 → 配送 → 确认”演示结账流程，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show checkout with “Cart → Delivery → Confirm”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“购物车 → 配送 → 确认”换成[我的材料]里的例子。保留结账流程的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “Cart → Delivery → Confirm” to [my material]. Show how checkout works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的结账流程。已知“中途新增费用可能改变购买决定”。结账末步新增运费时允许重选配送方式。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review checkout in [my test order ledger]. Use this criterion — Unexpected fees can change a decision. Allow a shipping change when final fees appear. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　中途新增费用可能改变购买决定。

Unexpected fees can change a decision.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t71-03"></a>

### 库存预留 · Stock reservation

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T71.03`

为待完成订单暂留可售数量。<br>
Hold inventory for a pending order.

![库存预留 · Stock reservation](figures/px-71-03.png)

现货 → 预留 → 可售 · 3 → 1 → 2

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“现货 → 预留 → 可售”演示库存预留，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show stock reservation with “3 → 1 → 2”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“现货 → 预留 → 可售”换成[我的材料]里的例子。保留库存预留的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “3 → 1 → 2” to [my material]. Show how stock reservation works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的库存预留。已知“必须约定未付款时何时释放”。未付订单过期时只释放一次库存。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review stock reservation in [my test order ledger]. Use this criterion — Define when unpaid holds expire. Release stock once when a pending order expires. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　必须约定未付款时何时释放。

Define when unpaid holds expire.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t71-04"></a>

### 部分退款 · Partial refund

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T71.04`

只退回原支付金额的一部分。<br>
Return part of a payment.

![部分退款 · Partial refund](figures/px-71-04.png)

实付 → 退回 → 净额 · 80 → 20 → 60

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“实付 → 退回 → 净额”演示部分退款，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show partial refund with “80 → 20 → 60”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“实付 → 退回 → 净额”换成[我的材料]里的例子。保留部分退款的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “80 → 20 → 60” to [my material]. Show how partial refund works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的部分退款。已知“退款金额和退货数量需分别核对”。区分退金额、退件和补发三个事件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review partial refund in [my test order ledger]. Use this criterion — Reconcile money and item count separately. Separate refund, physical return and replacement. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　退款金额和退货数量需分别核对。

Reconcile money and item count separately.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t71-05"></a>

### 订单履约 · Order fulfilment

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T71.05`

从接单到交付的连续过程。<br>
Move an order from acceptance to delivery.

![订单履约 · Order fulfilment](figures/px-71-05.png)

接单 → 发运 → 签收 · Accept → Ship → Receive

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“接单 → 发运 → 签收”演示订单履约，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show order fulfilment with “Accept → Ship → Receive”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“接单 → 发运 → 签收”换成[我的材料]里的例子。保留订单履约的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “Accept → Ship → Receive” to [my material]. Show how order fulfilment works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的订单履约。已知“发货时间不能冒充签收时间”。承诺到货日前只拿到发货记录时如何回复。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review order fulfilment in [my test order ledger]. Use this criterion — Dispatch time cannot establish receipt. Write a status update with dispatch evidence but no delivery confirmation. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　发货时间不能冒充签收时间。

Dispatch time cannot establish receipt.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-03"></a>

### 套餐权益 · Entitlement

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T66.03`

订阅状态对应的可用功能。<br>
Features allowed under a subscription.

![套餐权益 · Entitlement](figures/px-66-03.png)

试用 → 三席 → 第四席 · Trial → 3 seats → Limit

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“试用 → 三席 → 第四席”演示套餐权益，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show entitlement with “Trial → 3 seats → Limit”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“试用 → 三席 → 第四席”换成[我的材料]里的例子。保留套餐权益的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “Trial → 3 seats → Limit” to [my material]. Show how entitlement works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的套餐权益。已知“界面与服务要依据同一条规则”。三席已满时再邀一人，区分邀请中和已加入。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review entitlement in [my test order ledger]. Use this criterion — Service and interface need one shared rule. Invite a fourth user and distinguish pending from active seats. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　界面与服务要依据同一条规则。

Service and interface need one shared rule.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-04"></a>

### 按比例计费 · Proration

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`T66.04`

按有效时段拆分费用。<br>
Allocate fees across partial periods.

![按比例计费 · Proration](figures/px-66-04.png)

十天 → 每天 → 合计 · 10 days → 2 units → 20 units

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“十天 → 每天 → 合计”演示按比例计费，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show proration with “10 days → 2 units → 20 units”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对订单与支付，把“十天 → 每天 → 合计”换成[我的材料]里的例子。保留按比例计费的关键关系，做出测试订单流水并标一处可能失败的地方。

For orders and payments, adapt “10 days → 2 units → 20 units” to [my material]. Show how proration works in the new case. Produce this evidence — test order ledger. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的测试订单流水]中的按比例计费。已知“切换套餐时要说明起算点和舍入”。分别按期初和期中升级试算剩余天数和舍入。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review proration in [my test order ledger]. Use this criterion — State effective time and rounding on changes. Compare remaining days and rounding for two upgrade dates. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　切换套餐时要说明起算点和舍入。

State effective time and rounding on changes.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-11"></a>

### 幂等性 · Idempotency

[61.20　订单与支付 · Orders and payments](project-61.md#s20)　·　`11.11`

同一操作重复执行结果不变的特性。<br>
The property that repeating an operation yields the same result.

![幂等性 · Idempotency](figures/11-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“订单与支付”这一步，用一个小例子说明幂等性。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show idempotency in a small example for orders and payments. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出测试订单流水，标出幂等性的依据。原练习是“以表单提交编号为唯一键，重试时返回已有记录”。写出迁移到订单与支付时必须改动的一个假设。

Use [my inputs] to produce this evidence — test order ledger. Mark an example of idempotency. Compare with the reference exercise “Use the submission ID as a unique key and return the existing row on retries”. Which assumption changes for orders and payments?

**高阶 · Advanced**　请以前端负责人的视角审查[我的测试订单流水]。按“同一操作重复执行结果不变的特性”判断幂等性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my test order ledger] for idempotency. Apply this definition — The property that repeating an operation yields the same result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　重试不应把一个报名者登记两次。

A retry should not create two registrations.

[↑ 61.20](#61-20) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-21"></a>

## 61.21　AI 功能接入 · AI integration

**本节交付 · Deliverable**　问题与引用段落对照 · answer to passage trace

[检索增强生成 · Retrieval-augmented generation (RAG)](#11-06) · [切块 · Chunking](#11-07) · [令牌用量 · Token usage](#11-13) · [工具契约 · Tool contract](#t65-01) · [向量嵌入 · Embedding](#t65-02) · [依据性 · Groundedness](#t65-03) · [拒答条件 · Abstention rule](#t65-04) · [评测集 · Evaluation set](#t65-05) · [调用轨迹 · Execution trace](#t65-06) · [令牌预算 · Token budget](#t65-07) · [幻觉检测 · Hallucination detection](#08-14)

<a id="11-06"></a>

### 检索增强生成 · Retrieval-augmented generation (RAG)

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`11.06`

先查资料库再据此作答的技术。<br>
A technique that retrieves documents before generating answers.

![检索增强生成 · Retrieval-augmented generation (RAG)](figures/11-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 功能接入”这一步，用一个小例子说明检索增强生成。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show retrieval-augmented generation (RAG) in a small example for AI integration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出问题与引用段落对照，标出检索增强生成的依据。原练习是“把政策文档接入向量库供客服智能体检索”。写出迁移到AI 功能接入时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer to passage trace. Mark an example of retrieval-augmented generation (RAG). Compare with the reference exercise “Index policy documents into a vector store for the support agent”. Which assumption changes for AI integration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的问题与引用段落对照]。按“先查资料库再据此作答的技术”判断检索增强生成是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my answer to passage trace] for retrieval-augmented generation (RAG). Apply this definition — A technique that retrieves documents before generating answers. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　纯靠模型记忆回答容易编造不存在的条款。

Answering from model memory alone risks inventing nonexistent clauses.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-07"></a>

### 切块 · Chunking

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`11.07`

把长文档拆成适合检索的小段。<br>
Splitting long documents into small retrievable segments.

![切块 · Chunking](figures/11-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 功能接入”这一步，用一个小例子说明切块。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show chunking in a small example for AI integration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出问题与引用段落对照，标出切块的依据。原练习是“按段落和标题层级切分手册并保留上下文”。写出迁移到AI 功能接入时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer to passage trace. Mark an example of chunking. Compare with the reference exercise “Split the manual by paragraphs and headings while keeping context”. Which assumption changes for AI integration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的问题与引用段落对照]。按“把长文档拆成适合检索的小段”判断切块是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my answer to passage trace] for chunking. Apply this definition — Splitting long documents into small retrievable segments. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　整篇塞进检索会稀释关键词匹配精度。

Feeding whole documents into retrieval dilutes keyword match precision.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="11-13"></a>

### 令牌用量 · Token usage

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`11.13`

模型处理的输入与输出文本单位数量。<br>
The number of text units processed as input and output.

![令牌用量 · Token usage](figures/11-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 功能接入”这一步，用一个小例子说明令牌用量。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show token usage in a small example for AI integration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出问题与引用段落对照，标出令牌用量的依据。原练习是“统计每日各智能体的输入输出令牌数”。写出迁移到AI 功能接入时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer to passage trace. Mark an example of token usage. Compare with the reference exercise “Track daily input and output token counts per agent”. Which assumption changes for AI integration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的问题与引用段落对照]。按“模型处理的输入与输出文本单位数量”判断令牌用量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my answer to passage trace] for token usage. Apply this definition — The number of text units processed as input and output. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不看用量就无法发现某个环节在悄悄烧钱。

Ignoring usage hides which stage is quietly burning budget.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-01"></a>

### 工具契约 · Tool contract

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.01`

明确调用所需参数、结果和错误。<br>
Define arguments, results and errors.

![工具契约 · Tool contract](figures/px-65-01.png)

展品号 → 查询 → 记录 · ID → Lookup → Record

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“展品号 → 查询 → 记录”演示工具契约，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show tool contract with “ID → Lookup → Record”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“展品号 → 查询 → 记录”换成[我的材料]里的例子。保留工具契约的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “ID → Lookup → Record” to [my material]. Show how tool contract works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的工具契约。已知“说明缺参时如何停下可避免臆造值”。给只读查询传入缺编号的对象，说明拒绝发生在哪层。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review tool contract in [my answer to passage trace]. Use this criterion — Explicit missing-input handling prevents guessed values. Pass a missing ID to the read-only lookup and locate rejection. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　说明缺参时如何停下可避免臆造值。

Explicit missing-input handling prevents guessed values.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-02"></a>

### 向量嵌入 · Embedding

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.02`

把内容表示为可比较的数值向量。<br>
Represent content as comparable vectors.

![向量嵌入 · Embedding](figures/px-65-02.png)

展签 → 向量 → 近邻 · Label → Vector → Neighbours

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“展签 → 向量 → 近邻”演示向量嵌入，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show embedding with “Label → Vector → Neighbours”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“展签 → 向量 → 近邻”换成[我的材料]里的例子。保留向量嵌入的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “Label → Vector → Neighbours” to [my material]. Show how embedding works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的向量嵌入。已知“距离接近仍需核对实体与日期”。比较“几点关门”和“闭馆时间”能否召回同一展签。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review embedding in [my answer to passage trace]. Use this criterion — Similarity cannot confirm identity or date. Compare retrieval for two paraphrases of closing time. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　距离接近仍需核对实体与日期。

Similarity cannot confirm identity or date.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-03"></a>

### 依据性 · Groundedness

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.03`

回答中每个断言在材料中有支持。<br>
Check support for each claim in supplied evidence.

![依据性 · Groundedness](figures/px-65-03.png)

回答 → 主张 → 原句 · Answer → Claim → Passage

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“回答 → 主张 → 原句”演示依据性，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show groundedness with “Answer → Claim → Passage”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“回答 → 主张 → 原句”换成[我的材料]里的例子。保留依据性的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “Answer → Claim → Passage” to [my material]. Show how groundedness works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的依据性。已知“引用存在不等于主张成立”。把回答拆成两项主张，逐项连到段号。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review groundedness in [my answer to passage trace]. Use this criterion — A citation may not support the claim. Split the answer into two claims and attach evidence to each. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　引用存在不等于主张成立。

A citation may not support the claim.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-04"></a>

### 拒答条件 · Abstention rule

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.04`

事先约定何时保留未知。<br>
Decide when to withhold an answer.

![拒答条件 · Abstention rule](figures/px-65-04.png)

缺资料 → 说明 → 转交 · Gap → Explain → Refer

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“缺资料 → 说明 → 转交”演示拒答条件，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show abstention rule with “Gap → Explain → Refer”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“缺资料 → 说明 → 转交”换成[我的材料]里的例子。保留拒答条件的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “Gap → Explain → Refer” to [my material]. Show how abstention rule works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的拒答条件。已知“能明确表达不确定性有助于复核”。两份展签的时间冲突，明确待核实的来源。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review abstention rule in [my answer to passage trace]. Use this criterion — Explicit uncertainty helps review. Identify what must be verified when two schedules disagree. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　能明确表达不确定性有助于复核。

Explicit uncertainty helps review.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-05"></a>

### 评测集 · Evaluation set

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.05`

用一组固定问题重复检验系统。<br>
Repeat a fixed set of evaluation tasks.

![评测集 · Evaluation set](figures/px-65-05.png)

正例 → 缺失 → 冲突 · Valid → Missing → Conflict

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“正例 → 缺失 → 冲突”演示评测集，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show evaluation set with “Valid → Missing → Conflict”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“正例 → 缺失 → 冲突”换成[我的材料]里的例子。保留评测集的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “Valid → Missing → Conflict” to [my material]. Show how evaluation set works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的评测集。已知“只考简单问题会高估可靠性”。把近义题分到同一组，避免训练和留出题重复。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review evaluation set in [my answer to passage trace]. Use this criterion — Easy cases hide reliability failures. Group paraphrases to prevent overlap with held-out questions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　只考简单问题会高估可靠性。

Easy cases hide reliability failures.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-06"></a>

### 调用轨迹 · Execution trace

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.06`

按时间串起一次运行的关键步骤。<br>
Record the steps of a single run.

![调用轨迹 · Execution trace](figures/px-65-06.png)

计划 → 只读查找 → 答复 · Plan → Read → Reply

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“计划 → 只读查找 → 答复”演示调用轨迹，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show execution trace with “Plan → Read → Reply”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“计划 → 只读查找 → 答复”换成[我的材料]里的例子。保留调用轨迹的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “Plan → Read → Reply” to [my material]. Show how execution trace works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的调用轨迹。已知“失败时可区分查错资料和解释错误”。区分未发起、超时、返回空值和答案遗漏。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review execution trace in [my answer to passage trace]. Use this criterion — Distinguish retrieval errors from reading errors. Distinguish no call, timeout, empty response and omitted answer. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　失败时可区分查错资料和解释错误。

Distinguish retrieval errors from reading errors.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t65-07"></a>

### 令牌预算 · Token budget

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`T65.07`

限制每次任务消耗的文本处理量。<br>
Allocate a text-processing allowance per task.

![令牌预算 · Token budget](figures/px-65-07.png)

输入 → 证据 → 输出 · 600 → 300 → 100

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“输入 → 证据 → 输出”演示令牌预算，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show token budget with “600 → 300 → 100”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对AI 功能接入，把“输入 → 证据 → 输出”换成[我的材料]里的例子。保留令牌预算的关键关系，做出问题与引用段落对照并标一处可能失败的地方。

For AI integration, adapt “600 → 300 → 100” to [my material]. Show how token budget works in the new case. Produce this evidence — answer to passage trace. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的问题与引用段落对照]中的令牌预算。已知“要先为回答预留空间”。缩短上下文后检查关键段落和引用是否仍在。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review token budget in [my answer to passage trace]. Use this criterion — Reserve room for the answer. Shorten context and recheck decisive passages and citations. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　要先为回答预留空间。

Reserve room for the answer.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-14"></a>

### 幻觉检测 · Hallucination detection

[61.21　AI 功能接入 · AI integration](project-61.md#s21)　·　`08.14`

识别模型编造的不可靠内容。<br>
Spotting fabricated unreliable content.

![幻觉检测 · Hallucination detection](figures/08-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 功能接入”这一步，用一个小例子说明幻觉检测。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show hallucination detection in a small example for AI integration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出问题与引用段落对照，标出幻觉检测的依据。原练习是“核对引用来源和数据是否真实存在”。写出迁移到AI 功能接入时必须改动的一个假设。

Use [my inputs] to produce this evidence — answer to passage trace. Mark an example of hallucination detection. Compare with the reference exercise “Verify cited sources and figures actually exist”. Which assumption changes for AI integration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的问题与引用段落对照]。按“识别模型编造的不可靠内容”判断幻觉检测是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my answer to passage trace] for hallucination detection. Apply this definition — Spotting fabricated unreliable content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未核实就采纳会把假数据写进报告。

Adopting unchecked facts puts fake data into reports.

[↑ 61.21](#61-21) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-22"></a>

## 61.22　文件与媒体 · Files and media

**本节交付 · Deliverable**　缺图替代样例 · missing media fallback

[对象存储 · Object storage](#t61-28) · [矢量 · Vector](#x01-3a) · [位图 · Bitmap](#x01-3b) · [像素密度 · Pixel density](#x01-4a) · [尺寸 · Dimensions](#x01-4b) · [文件扩展名 · File extension](#o17-14) · [文件编码 · File encoding](#o17-30) · [替代文字 · Alt text](#56-01) · [文件名冲突 · Name collision](#t64-02)

<a id="t61-28"></a>

### 对象存储 · Object storage

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`T61.28`

通过对象键管理图片等文件。<br>
Address file objects by keys.

![对象存储 · Object storage](figures/px-61-28.png)

图片 → 对象键 → 授权读取 · Image → Key → Allowed read

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“图片 → 对象键 → 授权读取”演示对象存储，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show object storage with “Image → Key → Allowed read”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件与媒体，把“图片 → 对象键 → 授权读取”换成[我的材料]里的例子。保留对象存储的关键关系，做出缺图替代样例并标一处可能失败的地方。

For files and media, adapt “Image → Key → Allowed read” to [my material]. Show how object storage works in the new case. Produce this evidence — missing media fallback. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的缺图替代样例]中的对象存储。已知“文件名相同也应防止覆盖无关对象”。替换同名图片，检查历史文章引用的对象版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review object storage in [my missing media fallback]. Use this criterion — Equal filenames should not overwrite other objects. Replace an image under the same name and inspect the version used in an older article. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　文件名相同也应防止覆盖无关对象。

Equal filenames should not overwrite other objects.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x01-3a"></a>

### 矢量 · Vector

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`x01-3a`

由数学公式定义的图形。<br>
Graphic defined by mathematical formulas.

![矢量 · Vector](figures/x01-3a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以文件与媒体为例，用两句话对比“矢量 / 位图”。哪一处体现矢量？

Publish a bilingual prompt catalogue. Contrast “Vector / Bitmap” in files and media in two sentences. Point to vector.

**中阶 · Intermediate**　为文件与媒体做一份缺图替代样例。把[我的材料]按“矢量 / 位图”分列，标出需要同时考虑两者的地方。

Produce this evidence for files and media — missing media fallback. Sort [my material] under “Vector / Bitmap”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的缺图替代样例]。如果把“矢量 / 位图”混用，哪项判断会变？用一个边界例、一项可观察证据解释矢量的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback]. Which decision changes if “Vector / Bitmap” are confused? Give a borderline case, an observable test for vector and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　矢量 / 位图。放大时几何路径与固定像素的边缘表现不同。

Vector / Bitmap. Scale exposes the difference between geometry and a fixed pixel grid.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x01-3b"></a>

### 位图 · Bitmap

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`x01-3b`

由像素点阵组成的图像。<br>
Image composed of pixel dots.

![位图 · Bitmap](figures/x01-3b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以文件与媒体为例，用两句话对比“位图 / 矢量”。哪一处体现位图？

Publish a bilingual prompt catalogue. Contrast “Bitmap / Vector” in files and media in two sentences. Point to bitmap.

**中阶 · Intermediate**　为文件与媒体做一份缺图替代样例。把[我的材料]按“位图 / 矢量”分列，标出需要同时考虑两者的地方。

Produce this evidence for files and media — missing media fallback. Sort [my material] under “Bitmap / Vector”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的缺图替代样例]。如果把“位图 / 矢量”混用，哪项判断会变？用一个边界例、一项可观察证据解释位图的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback]. Which decision changes if “Bitmap / Vector” are confused? Give a borderline case, an observable test for bitmap and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　位图 / 矢量。放大时几何路径与固定像素的边缘表现不同。

Bitmap / Vector. Scale exposes the difference between geometry and a fixed pixel grid.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x01-4a"></a>

### 像素密度 · Pixel density

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`x01-4a`

单位长度内的像素数量。<br>
Number of pixels per unit length.

![像素密度 · Pixel density](figures/x01-4a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以文件与媒体为例，用两句话对比“像素密度 / 尺寸”。哪一处体现像素密度？

Publish a bilingual prompt catalogue. Contrast “Pixel density / Dimensions” in files and media in two sentences. Point to pixel density.

**中阶 · Intermediate**　为文件与媒体做一份缺图替代样例。把[我的材料]按“像素密度 / 尺寸”分列，标出需要同时考虑两者的地方。

Produce this evidence for files and media — missing media fallback. Sort [my material] under “Pixel density / Dimensions”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的缺图替代样例]。如果把“像素密度 / 尺寸”混用，哪项判断会变？用一个边界例、一项可观察证据解释像素密度的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback]. Which decision changes if “Pixel density / Dimensions” are confused? Give a borderline case, an observable test for pixel density and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　像素密度 / 尺寸。相同像素尺寸可按不同密度印刷。

Pixel density / Dimensions. Identical pixel dimensions can print at different densities.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x01-4b"></a>

### 尺寸 · Dimensions

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`x01-4b`

图像的宽度和高度数值。<br>
Numeric width and height of an image.

![尺寸 · Dimensions](figures/x01-4b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以文件与媒体为例，用两句话对比“尺寸 / 像素密度”。哪一处体现尺寸？

Publish a bilingual prompt catalogue. Contrast “Dimensions / Pixel density” in files and media in two sentences. Point to dimensions.

**中阶 · Intermediate**　为文件与媒体做一份缺图替代样例。把[我的材料]按“尺寸 / 像素密度”分列，标出需要同时考虑两者的地方。

Produce this evidence for files and media — missing media fallback. Sort [my material] under “Dimensions / Pixel density”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的缺图替代样例]。如果把“尺寸 / 像素密度”混用，哪项判断会变？用一个边界例、一项可观察证据解释尺寸的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback]. Which decision changes if “Dimensions / Pixel density” are confused? Give a borderline case, an observable test for dimensions and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　尺寸 / 像素密度。相同像素尺寸可按不同密度印刷。

Dimensions / Pixel density. Identical pixel dimensions can print at different densities.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-14"></a>

### 文件扩展名 · File extension

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`o17.14`

文件名末尾常用于标识格式的部分。<br>
A filename suffix often indicating format.

![文件扩展名 · File extension](../06-编程与数据/17-报错排查/figures/17-14.png)

图例练习 · Illustration exercise<br>
原任务 Python 脚本 run.py 用 open("data.csv") 读脚本旁的文件。 从脚本目录启动能运行， 从上级目录运行 python3 demo/run.py 时出现 FileNotFoundError。 参考片段 当前目录为项目根时，相对路径指向根目录的 data.csv， 脚本旁则在 demo 内。 按以下新条件处理 若两个候选位置完全相同，接下来检查文件名的哪处差异？ 核对大小写、完整扩展名和文件类型，不读取真实内容。<br>
Original task — In Python, run.py uses open("data.csv") for a file beside the script. It works from the script folder but running python3 demo/run.py from its parent raises FileNotFoundError. Reference — From the project root, the relative path points to its data.csv. The script's neighbor is inside demo. Apply this change — What if both paths coincide? Check case, full extension and file type without reading actual contents.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“文件与媒体”这一步，用一个小例子说明文件扩展名。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show file extension in a small example for files and media. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文件名末尾常用于标识格式的部分”用在[我的缺图替代样例]里。给出运用文件扩展名之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing media fallback] — A filename suffix often indicating format. Show before and after versions for file extension. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的缺图替代样例]。按“文件名末尾常用于标识格式的部分”判断文件扩展名是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback] for file extension. Apply this definition — A filename suffix often indicating format. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两个路径解析到同一点，就无法用启动目录解释差异。完整名称与对象类型比界面显示名更有用。

In the illustrated case — If both paths resolve to one target, the working directory cannot explain the difference. Inspect the full name and object type.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-30"></a>

### 文件编码 · File encoding

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`o17.30`

文本字符与存储字节之间的对应规则。<br>
A mapping between text and bytes.

![文件编码 · File encoding](../06-编程与数据/17-报错排查/figures/17-30.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 指定示例文本编码。读写样例统一用UTF-8，区分解码错与路径错。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Set the fixture encoding. Use UTF-8 for fixture I/O and separate decoding errors from lookup failures.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“文件与媒体”这一步，用一个小例子说明文件编码。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show file encoding in a small example for files and media. Name a clue I can find in the result.

**中阶 · Intermediate**　把“文本字符与存储字节之间的对应规则”用在[我的缺图替代样例]里。给出运用文件编码之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my missing media fallback] — A mapping between text and bytes. Show before and after versions for file encoding. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的缺图替代样例]。按“文本字符与存储字节之间的对应规则”判断文件编码是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback] for file encoding. Apply this definition — A mapping between text and bytes. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 文件找到后才会暴露内容解码问题。

In the illustrated case — Decoding can fail after lookup succeeds.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-01"></a>

### 替代文字 · Alt text

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`56.01`

替图片写的简短文字说明。<br>
A short written description of an image.

![替代文字 · Alt text](figures/56-01.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“文件与媒体”这一步，用一个小例子说明替代文字。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show alt text in a small example for files and media. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出缺图替代样例，标出替代文字的依据。原练习是“为信息图写一句说明并另附长描述”。写出迁移到文件与媒体时必须改动的一个假设。

Use [my inputs] to produce this evidence — missing media fallback. Mark an example of alt text. Compare with the reference exercise “Write a concise alt label and add a long description for the infographic”. Which assumption changes for files and media?

**高阶 · Advanced**　请以前端负责人的视角审查[我的缺图替代样例]。按“替图片写的简短文字说明”判断替代文字是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my missing media fallback] for alt text. Apply this definition — A short written description of an image. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　关键信息要有文字等价物，复杂图表的一句话通常无法保留全部比较关系。

Key information needs a text equivalent. A single line rarely preserves every comparison in a complex chart.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t64-02"></a>

### 文件名冲突 · Name collision

[61.22　文件与媒体 · Files and media](project-61.md#s22)　·　`T64.02`

多个输入指向同一输出名称。<br>
Two inputs resolve to one target name.

![文件名冲突 · Name collision](figures/px-64-02.png)

两项 → 同名 → 暂停 · A+B → X → Stop

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“两项 → 同名 → 暂停”演示文件名冲突，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show name collision with “A+B → X → Stop”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对文件与媒体，把“两项 → 同名 → 暂停”换成[我的材料]里的例子。保留文件名冲突的关键关系，做出缺图替代样例并标一处可能失败的地方。

For files and media, adapt “A+B → X → Stop” to [my material]. Show how name collision works in the new case. Produce this evidence — missing media fallback. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的缺图替代样例]中的文件名冲突。已知“静默覆盖会损失原有内容”。让大小写不同的两个目标名分别在两种文件系统规则下试算。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review name collision in [my missing media fallback]. Use this criterion — Silent replacement can lose content. Test case-only name differences under both case policies. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　静默覆盖会损失原有内容。

Silent replacement can lose content.

[↑ 61.22](#61-22) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-23"></a>

## 61.23　多语言网站 · Multilingual sites

**本节交付 · Deliverable**　切换语言前后的卡片编号 · card ID before and after switching

[国际化 · Internationalisation](#t61-29) · [语域 · Register](#25-07) · [回译 · Back translation](#25-08) · [术语一致性 · Terminology consistency](#25-09) · [本地化 · Localization](#25-10) · [语料对齐 · Corpus alignment](#25-14) · [标签结构 · Tagged structure](#56-08)

<a id="t61-29"></a>

### 国际化 · Internationalisation

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`T61.29`

让同一功能能切换语言和地区格式。<br>
Design for different languages and locales.

![国际化 · Internationalisation](figures/px-61-29.png)

日期值 → 地区 → 本地格式 · Date → Locale → Display

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“日期值 → 地区 → 本地格式”演示国际化，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show internationalisation with “Date → Locale → Display”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对多语言网站，把“日期值 → 地区 → 本地格式”换成[我的材料]里的例子。保留国际化的关键关系，做出切换语言前后的卡片编号并标一处可能失败的地方。

For multilingual sites, adapt “Date → Locale → Display” to [my material]. Show how internationalisation works in the new case. Produce this evidence — card ID before and after switching. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的切换语言前后的卡片编号]中的国际化。已知“文字和日期格式要能独立调整”。固定同一时刻，比较中英日期、时区和排序，保留原始值。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review internationalisation in [my card ID before and after switching]. Use this criterion — Text and date formats need independent checks. Keep one instant and compare locale, zone and sorting while retaining the source value. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　文字和日期格式要能独立调整。

Text and date formats need independent checks.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-07"></a>

### 语域 · Register

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`25.07`

语言随场合变化的正式程度。<br>
How formal language becomes by context.

![语域 · Register](figures/25-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明语域。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show register in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出语域的依据。原练习是“把邮件问候从Hi改为Dear Mr Smith”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of register. Compare with the reference exercise “Change Hi to Dear Mr Smith in business mail”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“语言随场合变化的正式程度”判断语域是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for register. Apply this definition — How formal language becomes by context. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　用错语域会显得失礼或不专业。

Wrong register sounds rude or unprofessional.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-08"></a>

### 回译 · Back translation

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`25.08`

把译文翻回原文以检验准确性。<br>
Translating the target text back into the source.

![回译 · Back translation](figures/25-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明回译。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show back translation in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出回译的依据。原练习是“将英译汉稿再译成英文对照原意”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of back translation. Compare with the reference exercise “Translate the Chinese draft back into English for comparison”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“把译文翻回原文以检验准确性”判断回译是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for back translation. Apply this definition — Translating the target text back into the source. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直译常掩盖语义偏移和漏译。

Literal rendering hides meaning drift and omissions.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-09"></a>

### 术语一致性 · Terminology consistency

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`25.09`

同一概念在全文使用统一译名。<br>
Using one approved term throughout.

![术语一致性 · Terminology consistency](figures/25-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明术语一致性。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show terminology consistency in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出术语一致性的依据。原练习是“为商务角色扮演建立术语表，谈到同一笔定金时保持译法一致”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of terminology consistency. Compare with the reference exercise “Use a glossary in a business role-play and keep the translation of the same deposit consistent”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“同一概念在全文使用统一译名”判断术语一致性是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for terminology consistency. Apply this definition — Using one approved term throughout. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　前后译名不一会让读者以为是两个概念。

Inconsistent terms confuse readers into seeing two concepts.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-10"></a>

### 本地化 · Localization

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`25.10`

让产品适应目标市场习惯的调整。<br>
Adapting content to local conventions.

![本地化 · Localization](figures/25-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明本地化。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show localization in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出本地化的依据。原练习是“对照英美日期习惯改写邀请函，用月份全称消除歧义”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of localization. Compare with the reference exercise “Adapt an invitation to UK and US date conventions and spell out the month to avoid ambiguity”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“让产品适应目标市场习惯的调整”判断本地化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for localization. Apply this definition — Adapting content to local conventions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　照搬源文格式会造成误解和使用障碍。

Copying source formats causes confusion and usability issues.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="25-14"></a>

### 语料对齐 · Corpus alignment

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`25.14`

把平行文本逐句对应起来。<br>
Matching parallel texts sentence by sentence.

![语料对齐 · Corpus alignment](figures/25-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明语料对齐。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show corpus alignment in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出语料对齐的依据。原练习是“将中文段落与英文译文逐行编号对齐”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of corpus alignment. Compare with the reference exercise “Number and align each Chinese line with its English match”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“把平行文本逐句对应起来”判断语料对齐是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for corpus alignment. Apply this definition — Matching parallel texts sentence by sentence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　错位对齐会误导后续检索和统计。

Misaligned pairs corrupt search results and statistics.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-08"></a>

### 标签结构 · Tagged structure

[61.23　多语言网站 · Multilingual sites](project-61.md#s23)　·　`56.08`

PDF 里的语义层级标记。<br>
Semantic hierarchy marks inside a PDF.

![标签结构 · Tagged structure](figures/56-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“多语言网站”这一步，用一个小例子说明标签结构。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show tagged structure in a small example for multilingual sites. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出切换语言前后的卡片编号，标出标签结构的依据。原练习是“导出时保留标题与列表标签”。写出迁移到多语言网站时必须改动的一个假设。

Use [my inputs] to produce this evidence — card ID before and after switching. Mark an example of tagged structure. Compare with the reference exercise “Keep heading and list tags during export”. Which assumption changes for multilingual sites?

**高阶 · Advanced**　请以前端负责人的视角审查[我的切换语言前后的卡片编号]。按“PDF 里的语义层级标记”判断标签结构是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my card ID before and after switching] for tagged structure. Apply this definition — Semantic hierarchy marks inside a PDF. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无标签文件会被读成乱序文本。

Untagged files read as disordered text.

[↑ 61.23](#61-23) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)
