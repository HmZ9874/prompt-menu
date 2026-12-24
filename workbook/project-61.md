<a id="start"></a>

# 61　网站搭建 · Website building

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**把提示词菜单做成可分享的双语网站 · Publish a bilingual prompt catalogue**

34 个小分区 · units　/　331 张图解卡 · illustrated cards　/　[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　选 3 张卡，保留编号、标题、图片和双语文本。先画从搜索到复制的三屏草图。<br>
   Pick three cards with IDs, images and both languages. Sketch the path from search to copy.

2. **试作 · Prototype**　用一个静态首页读本地数据，支持切换语言、搜索和复制。先跳过账户与支付。<br>
   Read local data on a static page with language switch, search and copy. Defer accounts and payment.

3. **测试 · Test**　用“遮挡”和不存在的词测试，切换英文后保留同一卡片。复制被拒时仍能选中文字。<br>
   Search for 遮挡 and a missing word. Keep the card across languages and allow selection when copy is denied.

4. **交付 · Deliver**　可访问的网址、源码、移动端走查、更新一张卡的说明和可恢复的上一版<br>
   public URL, source, mobile walkthrough, one-card update guide and restorable previous release

## 第一次把网页交给别人用 · Your first working site

1. **先跑通三张卡。** 下载 [first-site.html](first-site.html) 原文件，在浏览器打开。它把数据、图和脚本放在一个文件里。搜索“遮挡”，选第二张，切成英文，检查编号没变。搜索 zz404，试一次清空。<br>
   **Start with three cards.** Download the raw [first-site.html](first-site.html) file and open it locally. Search for 遮挡, choose the second match and switch to English. Check the ID, search for zz404 and clear.
2. **自己改一处。** 留一份副本，用文本编辑器找 `const data=` 后第一张卡的中文标题，改文字，保留引号和编号。重新打开，分别查新标题和英文标题。图片编码很长，先不要动它。<br>
   **Edit one thing.** Keep a copy. In a text editor find the first Chinese card title after `const data=`, change only the text and preserve quotes and ID. Reopen and search both titles. Leave the long image strings intact.
3. **发布一份试作。** 在自己的独立练习仓库把副本命名为 `index.html`，放到主分支根目录。按 [GitHub Pages 快速入门](https://docs.github.com/en/pages/quickstart) 在 Settings → Pages 选择从分支发布，确认分支与根目录。用页面给出的地址做手机和键盘测试。只放有权公开的内容。<br>
   **Publish a trial.** In a separate practice repository name the copy `index.html` at the root of the main branch. Follow [GitHub Pages](https://docs.github.com/en/pages/quickstart) to publish from that branch and folder. Test the supplied URL on a phone and with a keyboard. Use material cleared for release.
4. **演练更新。** 记下版本，改一张卡后检查新旧地址、两种语言和复制失败时能否手动选择。若首屏空白，先还原工作版本，再对照控制台第一条报错和最近改动。<br>
   **Rehearse an update.** Record the version, edit one card and retest both URLs, both languages and manual selection. If the page goes blank, restore the working file and compare the first console error with the diff.

**怎样选工具 · Choosing tools**

- 只读目录先用 HTML、CSS 和 JavaScript。多人定期写稿，可用 WordPress 试做起草、审阅、发布。用 Webflow 或 Framer 做视觉验证时，先检查双语长标题、键盘路径和可迁移内容。<br>
  Start a read-only catalogue with HTML, CSS and JavaScript. Rehearse multi-editor review in WordPress. When prototyping in Webflow or Framer, test long translated headings, keyboard access and content portability.
- 给 Codex、Cursor 或 Claude Code 一次一个改动。可复制“只改搜索为空时的反馈，保留卡片编号和语言。给我修改前后的差异、一次失败用例和还原步骤。”<br>
  Give Codex, Cursor or Claude Code one change at a time. Try “Change only the empty search response. Preserve card IDs and language. Show the diff, a failing case and a way to undo the edit.”
- 比较 GitHub Pages、Vercel、Cloudflare 时用同一份构建产物，记录发布目录、重定向、回退和谁维护运行环境。需要自管服务时再评估 Docker 镜像。账户、支付、数据库等扩展课可按项目需要选修。<br>
  Compare the same build on GitHub Pages, Vercel or Cloudflare. Document the output folder, redirects, recovery and runtime owner. Evaluate a Docker image for a self-managed service. Choose account, billing and database labs only if the project needs them.

[MDN · 第一站 / First website](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website) · [Web Vitals · 性能 / Performance](https://web.dev/articles/vitals) · [WAI · 无障碍初查 / Accessibility checks](https://www.w3.org/WAI/test-evaluate/preliminary/)

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想把提示词菜单做成可分享的双语网站。选 3 张卡，保留编号、标题、图片和双语文本。先画从搜索到复制的三屏草图。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Publish a bilingual prompt catalogue. Pick three cards with IDs, images and both languages. Sketch the path from search to copy. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，用一个静态首页读本地数据，支持切换语言、搜索和复制。先跳过账户与支付。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Read local data on a static page with language switch, search and copy. Defer accounts and payment. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是前端负责人，请复核[试作与原始记录]。用“遮挡”和不存在的词测试，切换英文后保留同一卡片。复制被拒时仍能选中文字。再考虑一个变化——首次到访者把“遮挡”误当一种效果。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括可访问的网址、源码、移动端走查、更新一张卡的说明和可恢复的上一版。

Act as a web lead. Review [prototype and raw notes]. Search for 遮挡 and a missing word. Keep the card across languages and allow selection when copy is denied. Add a stress case — A first visitor thinks occlusion is an effect. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review public URL, source, mobile walkthrough, one-card update guide and restorable previous release.

**专业判断 · Professional reasoning**　同名或近义词出现在不同专业。稳定编号能保住阅读位置，翻译后的标题顺序做不到这一点。

Related terms span disciplines. Stable IDs preserve the reader’s place even if translated titles sort differently.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　首次到访者把“遮挡”误当一种效果 · A first visitor thinks occlusion is an effect

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

同一检索词命中两张卡，切换语言后保留选中编号。无结果时给出清空入口。

One query returns two cards. Preserve the selected ID on language change. Provide a clear action on zero matches.

**为什么 · Why**　同名或近义词出现在不同专业。稳定编号能保住阅读位置，翻译后的标题顺序做不到这一点。 · Related terms span disciplines. Stable IDs preserve the reader’s place even if translated titles sort differently.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [哈佛大学 CS50 Web 结课项目 · Harvard CS50 Web capstone](https://cs50.harvard.edu/web/projects/final/capstone/)
- [斯坦福大学 · CS147 项目作业 / Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)
- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

哈佛要求独立完成动态网站并解释复杂性。先用斯坦福纸面原型确认找词过程，再把检索、收藏、刷新写成独立测试。静态目录也能作为第一版。

Harvard asks for a working dynamic site and a case for its complexity. Prototype the lookup on paper first. Test search, saving and reload separately. A static directory can be the first release.

**[P61](PROJECT-RESEARCH.md#p61)** · [Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification](https://arxiv.org/abs/2603.26648) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2603.26648)

Vision2Web 用 193 项任务区分静态、跨页和全栈能力。分别提交页面截图、操作路径和刷新后的状态，基准分数无法替代本站访客实测。

Vision2Web separates static, multi-page and full-stack work in 193 tasks. Submit a screenshot, an interaction trace and a post-refresh state. Scores cannot replace a visitor test.

**对读 · Compare**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)　·　[R73 原型取舍 · Prototype trade-offs](STUDIO-RESEARCH.md#r73)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[61.01 网站需求分析 · Website brief](#s01) · [61.02 网站类型与目标 · Site types and goals](#s02) · [61.03 建站方式与编辑权限 · Build approaches and editors](#s03) · [61.04 技术选型与试作 · Technology selection](#s04) · [61.05 网站架构与渲染 · Architecture and rendering](#s05) · [61.06 网站视觉风格 · Web visual styles](#s06) · [61.07 页面布局与栅格 · Layout and grids](#s07) · [61.08 网站配色 · Colour system](#s08) · [61.09 网页字体 · Web typography](#s09) · [61.10 导航系统与地址结构 · Navigation and addresses](#s10) · [61.11 首页搭建 · Home page](#s11) · [61.12 内容页、分类与搜索 · Content, categories and search](#s12) · [61.13 交互动效 · Motion and feedback](#s13) · [61.14 响应式设计 · Responsive layouts](#s14) · [61.15 前端组件 · Frontend components](#s15) · [61.16 后端开发 · Backend development](#s16) · [61.17 数据库与迁移 · Database and migrations](#s17) · [61.18 用户系统 · Accounts and access](#s18) · [61.19 管理后台 · Admin workspace](#s19) · [61.20 订单与支付 · Orders and payments](#s20) · [61.21 AI 功能接入 · AI integration](#s21) · [61.22 文件与媒体 · Files and media](#s22) · [61.23 多语言网站 · Multilingual sites](#s23) · [61.24 域名与服务器 · Domain and hosting](#s24) · [61.25 网站部署 · Deployment](#s25) · [61.26 网站安全与隐私 · Protection and privacy](#s26) · [61.27 性能优化 · Performance](#s27) · [61.28 搜索优化 · Search optimisation](#s28) · [61.29 网站测试与无障碍 · Testing and accessibility](#s29) · [61.30 数据分析 · Site analytics](#s30) · [61.31 维护、备份与恢复 · Maintenance and recovery](#s31) · [61.32 网站商业化 · Revenue models](#s32) · [61.33 网站改版 · Redesign and migration](#s33) · [61.34 AI 建站工具与代码审查 · AI builders and review](#s34)

<a id="s01"></a>

### 61.01　网站需求分析 · Website brief

**作业 · Evidence**　首次找词访谈记录 · first-search interview

用“用户故事”完成首次找词访谈记录，再用“交付物”指出一处需要复查的决定。

Use user story to produce this evidence — first-search interview. Use deliverable to flag one decision for review.

[用户故事 · User story](cards-61-1.md#05-10)　·　[验收标准 · Acceptance criteria](cards-61-1.md#05-09)　·　[RICE评分 · RICE score](cards-61-1.md#05-11)　·　[问题访谈 · Problem interview](cards-61-1.md#o13-1)　·　[招募标准 · Recruitment criteria](cards-61-1.md#o13-4)　·　[关键假设 · Critical assumption](cards-61-1.md#o13-6)　·　[早期采用者 · Early adopter](cards-61-1.md#o13-21)　·　[待办任务 · Jobs to be done](cards-61-1.md#o13-33)　·　[问题频率 · Problem frequency](cards-61-1.md#o13-35)　·　[痛点强度 · Pain severity](cards-61-1.md#o13-36)　·　[纸面原型 · Paper prototype](cards-61-1.md#o13-43)　·　[范围裁剪 · Scope reduction](cards-61-1.md#o16-11)　·　[最小可行产品 · Minimum viable product · MVP](cards-61-1.md#o16-21)　·　[项目章程 · Project charter](cards-61-1.md#x21-1a)　·　[交付物 · Deliverable](cards-61-1.md#x21-2b)

<a id="s02"></a>

### 61.02　网站类型与目标 · Site types and goals

**作业 · Evidence**　读者与站点目标表 · audience and site goals

用“落地页”完成读者与站点目标表，再用“类目映射”指出一处需要复查的决定。

Use landing page to produce this evidence — audience and site goals. Use category mapping to flag one decision for review.

[落地页 · Landing page](cards-61-1.md#x37-4a)　·　[首页 · Homepage](cards-61-1.md#x37-4b)　·　[管理后台 · Admin dashboard](cards-61-1.md#x37-7a)　·　[用户仪表盘 · User dashboard](cards-61-1.md#x37-7b)　·　[价值主张 · Value proposition](cards-61-1.md#x05-4a)　·　[收入模式 · Revenue model](cards-61-1.md#x05-5b)　·　[目标市场 · Target market](cards-61-1.md#x30-4b)　·　[行动号召 · Call to action](cards-61-1.md#30-10)　·　[类目映射 · Category mapping](cards-61-1.md#32-02)

<a id="s03"></a>

### 61.03　建站方式与编辑权限 · Build approaches and editors

**作业 · Evidence**　编辑权限矩阵 · editor matrix

用“静态站点”完成编辑权限矩阵，再用“角色访问控制”指出一处需要复查的决定。

Use static site to produce this evidence — editor matrix. Use RBAC to flag one decision for review.

[静态站点 · Static site](cards-61-1.md#t61-03)　·　[内容管理系统 · CMS](cards-61-1.md#t61-04)　·　[无代码搭建 · No-code building](cards-61-1.md#t61-05)　·　[低代码开发 · Low-code development](cards-61-1.md#t61-06)　·　[技术选型 · Technology selection](cards-61-1.md#40-01)　·　[角色访问控制 · RBAC](cards-61-1.md#t61-26)

<a id="s04"></a>

### 61.04　技术选型与试作 · Technology selection

**作业 · Evidence**　同一张卡的两份原型 · two builds of one card

用“超文本标记语言”完成同一张卡的两份原型，再用“运行时依赖”指出一处需要复查的决定。

Use HTML to produce this evidence — two builds of one card. Use runtime dependency to flag one decision for review.

[超文本标记语言 · HTML](cards-61-1.md#t61-07)　·　[层叠样式表 · CSS](cards-61-1.md#t61-08)　·　[JavaScript 脚本 · JavaScript](cards-61-1.md#t61-09)　·　[React · React](cards-61-1.md#t61-10)　·　[Vue · Vue](cards-61-1.md#t61-11)　·　[Next.js · Next.js](cards-61-1.md#t61-12)　·　[文档对象模型 · DOM](cards-61-1.md#o16-58)　·　[事件驱动 · Event-driven design](cards-61-1.md#o16-30)　·　[响应式更新 · Reactive update](cards-61-1.md#o16-13)　·　[运行时依赖 · Runtime dependency](cards-61-1.md#06-06)

<a id="s05"></a>

### 61.05　网站架构与渲染 · Architecture and rendering

**作业 · Evidence**　首屏请求时序图 · request timeline

用“静态生成”完成首屏请求时序图，再用“不可变更新”指出一处需要复查的决定。

Use SSG to produce this evidence — request timeline. Use immutable update to flag one decision for review.

[静态生成 · SSG](cards-61-1.md#t61-13)　·　[服务端渲染 · SSR](cards-61-1.md#t61-14)　·　[客户端渲染 · CSR](cards-61-1.md#t61-15)　·　[前后端分离 · Decoupled frontend and backend](cards-61-1.md#t61-16)　·　[镜像构建 · Image build](cards-61-1.md#40-02)　·　[纵向切片 · Vertical slice](cards-61-1.md#o16-4)　·　[数据模型 · Data model](cards-61-1.md#o16-45)　·　[不可变更新 · Immutable update](cards-61-1.md#o16-51)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 61.06　网站视觉风格 · Web visual styles

**作业 · Evidence**　同文案两版首页 · same copy in two designs

用“极简主义”完成同文案两版首页，再用“沉浸式网页”指出一处需要复查的决定。

Use minimalism to produce this evidence — same copy in two designs. Use immersive web design to flag one decision for review.

[极简主义 · Minimalism](cards-61-1.md#t61-41)　·　[瑞士国际主义风格 · Swiss Style](cards-61-1.md#t61-42)　·　[粗野主义 · Brutalism](cards-61-1.md#t61-43)　·　[新粗野主义 · Neubrutalism](cards-61-1.md#t61-44)　·　[玻璃拟态 · Glassmorphism](cards-61-1.md#t61-45)　·　[新拟物化 · Neumorphism](cards-61-1.md#t61-46)　·　[拟物化 · Skeuomorphism](cards-61-1.md#t61-47)　·　[扁平化设计 · Flat design](cards-61-1.md#t61-48)　·　[便当盒布局 · Bento grid](cards-61-1.md#t61-49)　·　[编辑设计风格 · Editorial design](cards-61-1.md#t61-50)　·　[未来主义 · Futurism](cards-61-1.md#t61-51)　·　[复古未来主义 · Retrofuturism](cards-61-1.md#t61-52)　·　[有机设计 · Organic design](cards-61-1.md#t61-53)　·　[极繁主义 · Maximalism](cards-61-1.md#t61-54)　·　[沉浸式网页 · Immersive web design](cards-61-1.md#t61-55)

**同一条城市路线，15 种网页表达 · One route, fifteen web treatments**

固定信息，比较标题、入口、对比度和手机阅读顺序。选两张后打开各自的练习。<br>
Hold the content fixed. Compare title, action, contrast and phone reading order. Pick two cards for the exercises.

| A | B | C |
|---|---|---|
| [![极简主义 · Minimalism](figures/px-61-41.png)](cards-61-1.md#t61-41)<br>[极简主义 · Minimalism](cards-61-1.md#t61-41) | [![瑞士国际主义风格 · Swiss Style](figures/px-61-42.png)](cards-61-1.md#t61-42)<br>[瑞士国际主义风格 · Swiss Style](cards-61-1.md#t61-42) | [![粗野主义 · Brutalism](figures/px-61-43.png)](cards-61-1.md#t61-43)<br>[粗野主义 · Brutalism](cards-61-1.md#t61-43) |
| [![新粗野主义 · Neubrutalism](figures/px-61-44.png)](cards-61-1.md#t61-44)<br>[新粗野主义 · Neubrutalism](cards-61-1.md#t61-44) | [![玻璃拟态 · Glassmorphism](figures/px-61-45.png)](cards-61-1.md#t61-45)<br>[玻璃拟态 · Glassmorphism](cards-61-1.md#t61-45) | [![新拟物化 · Neumorphism](figures/px-61-46.png)](cards-61-1.md#t61-46)<br>[新拟物化 · Neumorphism](cards-61-1.md#t61-46) |
| [![拟物化 · Skeuomorphism](figures/px-61-47.png)](cards-61-1.md#t61-47)<br>[拟物化 · Skeuomorphism](cards-61-1.md#t61-47) | [![扁平化设计 · Flat design](figures/px-61-48.png)](cards-61-1.md#t61-48)<br>[扁平化设计 · Flat design](cards-61-1.md#t61-48) | [![便当盒布局 · Bento grid](figures/px-61-49.png)](cards-61-1.md#t61-49)<br>[便当盒布局 · Bento grid](cards-61-1.md#t61-49) |
| [![编辑设计风格 · Editorial design](figures/px-61-50.png)](cards-61-1.md#t61-50)<br>[编辑设计风格 · Editorial design](cards-61-1.md#t61-50) | [![未来主义 · Futurism](figures/px-61-51.png)](cards-61-1.md#t61-51)<br>[未来主义 · Futurism](cards-61-1.md#t61-51) | [![复古未来主义 · Retrofuturism](figures/px-61-52.png)](cards-61-1.md#t61-52)<br>[复古未来主义 · Retrofuturism](cards-61-1.md#t61-52) |
| [![有机设计 · Organic design](figures/px-61-53.png)](cards-61-1.md#t61-53)<br>[有机设计 · Organic design](cards-61-1.md#t61-53) | [![极繁主义 · Maximalism](figures/px-61-54.png)](cards-61-1.md#t61-54)<br>[极繁主义 · Maximalism](cards-61-1.md#t61-54) | [![沉浸式网页 · Immersive web design](figures/px-61-55.png)](cards-61-1.md#t61-55)<br>[沉浸式网页 · Immersive web design](cards-61-1.md#t61-55) |

<a id="s07"></a>

### 61.07　页面布局与栅格 · Layout and grids

**作业 · Evidence**　宽窄屏栅格图 · grid at two widths

用“流式网格”完成宽窄屏栅格图，再用“邻近原则”指出一处需要复查的决定。

Use fluid grid to produce this evidence — grid at two widths. Use proximity to flag one decision for review.

[流式网格 · Fluid grid](cards-61-1.md#t61-20)　·　[视觉层级 · Visual hierarchy](cards-61-1.md#x37-1b)　·　[线框图 · Wireframe](cards-61-1.md#x37-3b)　·　[网格系统 · Grid system](cards-61-1.md#o2-5)　·　[视觉动线 · Visual flow](cards-61-1.md#o2-7)　·　[留白 · White space](cards-61-1.md#o2-24)　·　[基线网格 · Baseline grid](cards-61-1.md#o2-28)　·　[行长 · Line length](cards-61-1.md#o2-38)　·　[分栏 · Columns](cards-61-1.md#o2-44)　·　[栏间距 · Gutter](cards-61-1.md#o2-45)　·　[版心 · Type area](cards-61-1.md#o2-46)　·　[模块网格 · Modular grid](cards-61-1.md#o2-47)　·　[跨栏 · Column span](cards-61-1.md#o2-48)　·　[邻近原则 · Proximity](cards-61-1.md#o2-49)

<a id="s08"></a>

### 61.08　网站配色 · Colour system

**作业 · Evidence**　语义色与对比表 · colour roles and contrast

用“互补色”完成语义色与对比表，再用“对比度”指出一处需要复查的决定。

Use complementary colors to produce this evidence — colour roles and contrast. Use contrast ratio to flag one decision for review.

[互补色 · Complementary colors](cards-61-1.md#o32-1)　·　[类似色 · Analogous colors](cards-61-1.md#o32-2)　·　[分裂互补 · Split complement](cards-61-1.md#o32-3)　·　[冷暖对比 · Warm–cool contrast](cards-61-1.md#o32-4)　·　[强调色 · Accent color](cards-61-1.md#o32-5)　·　[低明度配色 · Dark color palette](cards-61-1.md#o32-6)　·　[自然色系 · Earth tones](cards-61-1.md#o32-7)　·　[霓虹配色 · Neon palette](cards-61-1.md#o32-8)　·　[无彩色 · Achromatic palette](cards-61-1.md#o32-9)　·　[近中性色 · Near neutrals](cards-61-1.md#o32-11)　·　[饱和度对比 · Saturation contrast](cards-61-1.md#o32-12)　·　[色相 · Hue](cards-61-1.md#o32-15)　·　[明度 · Value](cards-61-1.md#o32-16)　·　[饱和度 · Saturation](cards-61-1.md#o32-17)　·　[单色配色 · Monochromatic scheme](cards-61-1.md#o32-18)　·　[三等分配色 · Triadic scheme](cards-61-1.md#o32-19)　·　[双互补色 · Tetradic scheme](cards-61-1.md#o32-20)　·　[色彩面积比 · Color proportion](cards-61-1.md#o32-22)　·　[同时对比 · Simultaneous contrast](cards-61-1.md#o32-23)　·　[色域 · Color gamut](cards-61-1.md#o32-24)　·　[对比度阈值 · Contrast threshold](cards-61-1.md#37-11)　·　[对比度 · Contrast ratio](cards-61-1.md#56-07)

<a id="s09"></a>

### 61.09　网页字体 · Web typography

**作业 · Evidence**　中英混排字样 · bilingual type specimen

用“双语排版”完成中英混排字样，再用“避头尾”指出一处需要复查的决定。

Use bilingual typography to produce this evidence — bilingual type specimen. Use line breaking rules to flag one decision for review.

[双语排版 · Bilingual typography](cards-61-1.md#o2-18)　·　[字距 · Tracking](cards-61-1.md#o2-21)　·　[行距 · Leading](cards-61-1.md#o2-22)　·　[孤行 · Orphan line](cards-61-1.md#o2-32)　·　[字体家族 · Typeface family](cards-61-1.md#o2-33)　·　[字重 · Font weight](cards-61-1.md#o2-34)　·　[字宽 · Type width](cards-61-1.md#o2-35)　·　[字号 · Type size](cards-61-1.md#o2-36)　·　[小写字高 · x-height](cards-61-1.md#o2-37)　·　[段前距 · Space before](cards-61-1.md#o2-39)　·　[齐左 · Flush left](cards-61-1.md#o2-40)　·　[两端对齐 · Justification](cards-61-1.md#o2-41)　·　[悬挂标点 · Hanging punctuation](cards-61-1.md#o2-42)　·　[避头尾 · Line breaking rules](cards-61-1.md#o2-43)

<a id="s10"></a>

### 61.10　导航系统与地址结构 · Navigation and addresses

**作业 · Evidence**　深层页面返回路径 · return path from a deep link

用“站点地图”完成深层页面返回路径，再用“可发现性”指出一处需要复查的决定。

Use sitemap to produce this evidence — return path from a deep link. Use discoverability to flag one decision for review.

[站点地图 · Sitemap](cards-61-2.md#t61-17)　·　[路由 · Routing](cards-61-2.md#t61-22)　·　[卡片分类 · Card sorting](cards-61-2.md#37-01)　·　[信息架构 · Information architecture](cards-61-2.md#x37-1a)　·　[关键用户路径 · Critical user journey](cards-61-2.md#37-03)　·　[面包屑导航 · Breadcrumb navigation](cards-61-2.md#x37-5b)　·　[可发现性 · Discoverability](cards-61-2.md#o16-36)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 61.11　首页搭建 · Home page

**作业 · Evidence**　首屏行动草图 · first action sketch

用“首屏主视觉”完成首屏行动草图，再用“行动号召”指出一处需要复查的决定。

Use hero section to produce this evidence — first action sketch. Use call to action to flag one decision for review.

[首屏主视觉 · Hero section](cards-61-2.md#t61-18)　·　[首屏价值主张 · Above-fold value proposition](cards-61-2.md#37-04)　·　[首页 · Homepage](cards-61-1.md#x37-4b)　·　[信息层级 · Visual hierarchy](cards-61-2.md#o2-4)　·　[行动号召 · Call to action · CTA](cards-61-2.md#o2-9)　·　[主视觉 · Key visual](cards-61-2.md#o2-23)　·　[行动号召 · Call to action](cards-61-1.md#30-10)

<a id="s12"></a>

### 61.12　内容页、分类与搜索 · Content, categories and search

**作业 · Evidence**　命中、空结果与清除三态 · match, empty and clear states

用“文本锚点”完成命中、空结果与清除三态，再用“倒排索引”指出一处需要复查的决定。

Use text anchor to produce this evidence — match, empty and clear states. Use inverted index to flag one decision for review.

[文本锚点 · Text anchor](cards-61-2.md#10-02)　·　[受控词表 · Controlled vocabulary](cards-61-2.md#10-12)　·　[语义检索 · Semantic search](cards-61-2.md#x11-5a)　·　[关键词检索 · Keyword search](cards-61-2.md#x11-5b)　·　[重排序 · Re-ranking](cards-61-2.md#x11-6a)　·　[召回 · Retrieval](cards-61-2.md#x11-6b)　·　[空状态 · Empty state](cards-61-2.md#37-08)　·　[倒排索引 · Inverted index](cards-61-2.md#t69-02)

<a id="s13"></a>

### 61.13　交互动效 · Motion and feedback

**作业 · Evidence**　减少动态效果的替代帧 · reduced-motion frame

用“过渡时长”完成减少动态效果的替代帧，再用“事件委托”指出一处需要复查的决定。

Use transition duration to produce this evidence — reduced-motion frame. Use event delegation to flag one decision for review.

[过渡时长 · Transition duration](cards-61-2.md#37-12)　·　[缓动曲线 · Easing curve](cards-61-2.md#16-10)　·　[尾沿防抖 · Trailing debounce](cards-61-2.md#x06-3a)　·　[节流 · Throttle](cards-61-2.md#x06-3b)　·　[响应式更新 · Reactive update](cards-61-1.md#o16-13)　·　[事件冒泡 · Event bubbling](cards-61-2.md#o16-55)　·　[事件委托 · Event delegation](cards-61-2.md#o16-56)

<a id="s14"></a>

### 61.14　响应式设计 · Responsive layouts

**作业 · Evidence**　横屏与竖屏对照 · portrait and landscape pair

用“容器查询”完成横屏与竖屏对照，再用“安全区域”指出一处需要复查的决定。

Use container query to produce this evidence — portrait and landscape pair. Use safe area to flag one decision for review.

[容器查询 · Container query](cards-61-2.md#t61-19)　·　[响应式断点 · Responsive breakpoint](cards-61-2.md#06-03)　·　[断点策略 · Breakpoint strategy](cards-61-2.md#37-09)　·　[触控目标 · Touch target](cards-61-2.md#56-10)　·　[安全区域 · Safe area](cards-61-2.md#t62-04)

<a id="s15"></a>

### 61.15　前端组件 · Frontend components

**作业 · Evidence**　卡片状态表 · card state table

用“设计令牌”完成卡片状态表，再用“乐观更新”指出一处需要复查的决定。

Use design token to produce this evidence — card state table. Use optimistic update to flag one decision for review.

[设计令牌 · Design token](cards-61-2.md#t61-21)　·　[加载骨架 · Skeleton screen](cards-61-2.md#t61-40)　·　[组件变体 · Component variant](cards-61-2.md#37-10)　·　[字段级校验 · Field-level validation](cards-61-2.md#37-06)　·　[内联校验 · Inline validation](cards-61-2.md#x37-6a)　·　[提交后校验 · Post-submission validation](cards-61-2.md#x37-6b)　·　[微文案 · Microcopy](cards-61-2.md#x37-8a)　·　[表单重置 · Form reset](cards-61-2.md#o16-1)　·　[空值校验 · Missing input validation](cards-61-2.md#o16-19)　·　[空状态 · Empty state](cards-61-2.md#o16-23)　·　[语义化标记 · Semantic HTML](cards-61-2.md#o16-31)　·　[焦点管理 · Focus management](cards-61-2.md#o16-37)　·　[可访问名称 · Accessible name](cards-61-2.md#o16-39)　·　[动态播报区 · ARIA live region](cards-61-2.md#o16-40)　·　[内联校验 · Inline validation](cards-61-2.md#o16-41)　·　[乐观更新 · Optimistic update](cards-61-2.md#o16-42)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 61.16　后端开发 · Backend development

**作业 · Evidence**　请求和返回样本 · request and response pair

用“接口端点”完成请求和返回样本，再用“异常传播”指出一处需要复查的决定。

Use API endpoint to produce this evidence — request and response pair. Use error propagation to flag one decision for review.

[接口端点 · API endpoint](cards-61-2.md#t61-23)　·　[幂等性 · Idempotency](cards-61-2.md#06-04)　·　[契约测试 · Contract test](cards-61-2.md#06-14)　·　[参数校验 · Parameter validation](cards-61-2.md#11-05)　·　[异步任务 · Async task](cards-61-2.md#o16-59)　·　[异步结果对象 · Promise](cards-61-2.md#o16-60)　·　[异步等待 · Async/await](cards-61-2.md#o16-61)　·　[竞态条件 · Race condition](cards-61-2.md#o16-62)　·　[请求序号 · Request sequence number](cards-61-2.md#o16-63)　·　[状态机 · State machine](cards-61-2.md#o16-64)　·　[异常传播 · Error propagation](cards-61-2.md#o16-65)

<a id="s17"></a>

### 61.17　数据库与迁移 · Database and migrations

**作业 · Evidence**　旧编号迁移对账 · old ID reconciliation

用“数据迁移”完成旧编号迁移对账，再用“反序列化”指出一处需要复查的决定。

Use schema migration to produce this evidence — old ID reconciliation. Use deserialization to flag one decision for review.

[数据迁移 · Schema migration](cards-61-2.md#t61-24)　·　[外键约束 · Foreign key constraint](cards-61-2.md#06-08)　·　[关联基数 · Join cardinality](cards-61-2.md#06-09)　·　[乐观锁 · Optimistic locking](cards-61-2.md#x06-4a)　·　[悲观锁 · Pessimistic locking](cards-61-2.md#x06-4b)　·　[左连接 · Left join](cards-61-2.md#x06-5a)　·　[反连接 · Anti-join](cards-61-2.md#x06-5b)　·　[数据模型 · Data model](cards-61-1.md#o16-45)　·　[唯一标识符 · Unique identifier](cards-61-2.md#o16-46)　·　[数组 · Array](cards-61-2.md#o16-47)　·　[对象 · Object](cards-61-2.md#o16-48)　·　[映射表 · Map](cards-61-2.md#o16-49)　·　[集合 · Set](cards-61-2.md#o16-50)　·　[序列化 · Serialization](cards-61-2.md#o16-53)　·　[反序列化 · Deserialization](cards-61-2.md#o16-54)

<a id="s18"></a>

### 61.18　用户系统 · Accounts and access

**作业 · Evidence**　匿名和编辑者权限表 · guest and editor rights

用“会话”完成匿名和编辑者权限表，再用“数据最小化”指出一处需要复查的决定。

Use session to produce this evidence — guest and editor rights. Use data minimization to flag one decision for review.

[会话 · Session](cards-61-2.md#t61-25)　·　[角色访问控制 · RBAC](cards-61-1.md#t61-26)　·　[身份验证 · Authentication](cards-61-2.md#x40-2a)　·　[授权 · Authorization](cards-61-2.md#x40-2b)　·　[多因素认证 · MFA](cards-61-2.md#40-09)　·　[最小权限 · Least privilege](cards-61-2.md#40-10)　·　[数据最小化 · Data minimization](cards-61-2.md#40-12)

<a id="s19"></a>

### 61.19　管理后台 · Admin workspace

**作业 · Evidence**　待审到发布的记录 · moderation trail

用“操作优先级”完成待审到发布的记录，再用“日志”指出一处需要复查的决定。

Use action priority to produce this evidence — moderation trail. Use log to flag one decision for review.

[操作优先级 · Action priority](cards-61-2.md#37-07)　·　[管理后台 · Admin dashboard](cards-61-1.md#x37-7a)　·　[用户仪表盘 · User dashboard](cards-61-1.md#x37-7b)　·　[人工确认 · Human approval](cards-61-2.md#11-09)　·　[变更日志 · Changelog](cards-61-2.md#05-14)　·　[日志 · Log](cards-61-2.md#x40-3a)

<a id="s20"></a>

### 61.20　订单与支付 · Orders and payments

**作业 · Evidence**　测试订单流水 · test order ledger

用“支付回调”完成测试订单流水，再用“幂等性”指出一处需要复查的决定。

Use webhook notification to produce this evidence — test order ledger. Use idempotency to flag one decision for review.

[支付回调 · Webhook notification](cards-61-2.md#t61-27)　·　[结账流程 · Checkout](cards-61-2.md#t71-02)　·　[库存预留 · Stock reservation](cards-61-2.md#t71-03)　·　[部分退款 · Partial refund](cards-61-2.md#t71-04)　·　[订单履约 · Order fulfilment](cards-61-2.md#t71-05)　·　[套餐权益 · Entitlement](cards-61-2.md#t66-03)　·　[按比例计费 · Proration](cards-61-2.md#t66-04)　·　[幂等性 · Idempotency](cards-61-2.md#11-11)

[↑ 菜单 · Menu](#menu)

<a id="s21"></a>

### 61.21　AI 功能接入 · AI integration

**作业 · Evidence**　问题与引用段落对照 · answer to passage trace

用“检索增强生成”完成问题与引用段落对照，再用“幻觉检测”指出一处需要复查的决定。

Use retrieval-augmented generation (RAG) to produce this evidence — answer to passage trace. Use hallucination detection to flag one decision for review.

[检索增强生成 · Retrieval-augmented generation (RAG)](cards-61-2.md#11-06)　·　[切块 · Chunking](cards-61-2.md#11-07)　·　[令牌用量 · Token usage](cards-61-2.md#11-13)　·　[工具契约 · Tool contract](cards-61-2.md#t65-01)　·　[向量嵌入 · Embedding](cards-61-2.md#t65-02)　·　[依据性 · Groundedness](cards-61-2.md#t65-03)　·　[拒答条件 · Abstention rule](cards-61-2.md#t65-04)　·　[评测集 · Evaluation set](cards-61-2.md#t65-05)　·　[调用轨迹 · Execution trace](cards-61-2.md#t65-06)　·　[令牌预算 · Token budget](cards-61-2.md#t65-07)　·　[幻觉检测 · Hallucination detection](cards-61-2.md#08-14)

<a id="s22"></a>

### 61.22　文件与媒体 · Files and media

**作业 · Evidence**　缺图替代样例 · missing media fallback

用“对象存储”完成缺图替代样例，再用“文件名冲突”指出一处需要复查的决定。

Use object storage to produce this evidence — missing media fallback. Use name collision to flag one decision for review.

[对象存储 · Object storage](cards-61-2.md#t61-28)　·　[矢量 · Vector](cards-61-2.md#x01-3a)　·　[位图 · Bitmap](cards-61-2.md#x01-3b)　·　[像素密度 · Pixel density](cards-61-2.md#x01-4a)　·　[尺寸 · Dimensions](cards-61-2.md#x01-4b)　·　[文件扩展名 · File extension](cards-61-2.md#o17-14)　·　[文件编码 · File encoding](cards-61-2.md#o17-30)　·　[替代文字 · Alt text](cards-61-2.md#56-01)　·　[文件名冲突 · Name collision](cards-61-2.md#t64-02)

<a id="s23"></a>

### 61.23　多语言网站 · Multilingual sites

**作业 · Evidence**　切换语言前后的卡片编号 · card ID before and after switching

用“国际化”完成切换语言前后的卡片编号，再用“标签结构”指出一处需要复查的决定。

Use internationalisation to produce this evidence — card ID before and after switching. Use tagged structure to flag one decision for review.

[国际化 · Internationalisation](cards-61-2.md#t61-29)　·　[语域 · Register](cards-61-2.md#25-07)　·　[回译 · Back translation](cards-61-2.md#25-08)　·　[术语一致性 · Terminology consistency](cards-61-2.md#25-09)　·　[本地化 · Localization](cards-61-2.md#25-10)　·　[语料对齐 · Corpus alignment](cards-61-2.md#25-14)　·　[标签结构 · Tagged structure](cards-61-2.md#56-08)

<a id="s24"></a>

### 61.24　域名与服务器 · Domain and hosting

**作业 · Evidence**　域名到文件的路径图 · domain to file path

用“域名”完成域名到文件的路径图，再用“连接状态”指出一处需要复查的决定。

Use domain name to produce this evidence — domain to file path. Use connection status to flag one decision for review.

[域名 · Domain name](cards-61-3.md#t61-01)　·　[域名系统 · DNS](cards-61-3.md#t61-02)　·　[内容分发网络 · CDN](cards-61-3.md#t61-30)　·　[技术选型 · Technology selection](cards-61-1.md#40-01)　·　[证书有效期 · Certificate validity period](cards-61-3.md#40-04)　·　[预留实例 · Reserved instance](cards-61-3.md#40-06)　·　[连接状态 · Connection status](cards-61-3.md#40-14)

<a id="s25"></a>

### 61.25　网站部署 · Deployment

**作业 · Evidence**　发布目录清单 · release inventory

用“持续部署”完成发布目录清单，再用“回滚”指出一处需要复查的决定。

Use continuous deployment to produce this evidence — release inventory. Use rollback to flag one decision for review.

[持续部署 · Continuous deployment](cards-61-3.md#t61-31)　·　[GitHub 静态托管 · GitHub Pages](cards-61-3.md#t61-38)　·　[构建产物 · Build artifact](cards-61-3.md#t61-39)　·　[镜像构建 · Image build](cards-61-1.md#40-02)　·　[流水线门禁 · Pipeline gate](cards-61-3.md#40-03)　·　[语义化版本 · Semantic versioning](cards-61-3.md#06-13)　·　[回滚 · Rollback](cards-61-3.md#o17-27)

[↑ 菜单 · Menu](#menu)

<a id="s26"></a>

### 61.26　网站安全与隐私 · Protection and privacy

**作业 · Evidence**　字段保留与删除表 · field retention plan

用“多因素认证”完成字段保留与删除表，再用“脱敏审查”指出一处需要复查的决定。

Use MFA to produce this evidence — field retention plan. Use redaction review to flag one decision for review.

[多因素认证 · MFA](cards-61-2.md#40-09)　·　[最小权限 · Least privilege](cards-61-2.md#40-10)　·　[依赖锁定 · Dependency lock](cards-61-3.md#40-11)　·　[数据最小化 · Data minimization](cards-61-2.md#40-12)　·　[二次确认 · Secondary verification](cards-61-3.md#40-13)　·　[敏感字段遮蔽 · Sensitive field masking](cards-61-3.md#10-08)　·　[最小权限原则 · Least privilege](cards-61-3.md#06-07)　·　[脱敏审查 · Redaction review](cards-61-3.md#08-15)

<a id="s27"></a>

### 61.27　性能优化 · Performance

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C552　高访问量网站性能改造 · High-traffic web performance](prompts/cases-02.md#c552)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-02.md#c552)

> 从[加载记录]找最慢请求，区分传输和渲染延迟，为首屏设可复测预算。
>
> Find slow requests in [trace]. Separate transfer and rendering delays and set a testable first-view budget.

**作业 · Evidence**　首屏加载记录与布局位移图 · load trace and shift map

用“延迟加载”完成首屏加载记录与布局位移图，再用“推理延迟”指出一处需要复查的决定。

Use lazy loading to produce this evidence — load trace and shift map. Use inference latency to flag one decision for review.

[延迟加载 · Lazy loading](cards-61-3.md#t61-32)　·　[最大内容绘制 · LCP](cards-61-3.md#t61-33)　·　[累积布局偏移 · CLS](cards-61-3.md#t61-34)　·　[时间复杂度 · Time complexity](cards-61-3.md#06-02)　·　[防抖 · Debounce](cards-61-3.md#o16-43)　·　[节流 · Throttle](cards-61-3.md#o16-44)　·　[空间复杂度 · Space complexity](cards-61-3.md#o16-72)　·　[推理延迟 · Inference latency](cards-61-3.md#39-13)

<a id="s28"></a>

### 61.28　搜索优化 · Search optimisation

**作业 · Evidence**　旧网址转向表 · redirect map

用“规范网址”完成旧网址转向表，再用“替代文字”指出一处需要复查的决定。

Use canonical URL to produce this evidence — redirect map. Use alt text to flag one decision for review.

[规范网址 · Canonical URL](cards-61-3.md#t61-35)　·　[永久重定向 · Permanent redirect](cards-61-3.md#t61-36)　·　[关键词研究 · Keyword research](cards-61-3.md#30-09)　·　[长尾词 · Long-tail keyword](cards-61-3.md#x32-1a)　·　[大词 · Head term](cards-61-3.md#x32-1b)　·　[替代文字 · Alt text](cards-61-2.md#56-01)

<a id="s29"></a>

### 61.29　网站测试与无障碍 · Testing and accessibility

**作业 · Evidence**　纯键盘走查日志 · keyboard walkthrough

用“任务完成率”完成纯键盘走查日志，再用“回归测试”指出一处需要复查的决定。

Use task success rate to produce this evidence — keyboard walkthrough. Use regression testing to flag one decision for review.

[任务完成率 · Task success rate](cards-61-3.md#37-13)　·　[标注尺寸 · Dimension annotation](cards-61-3.md#37-14)　·　[替代文字 · Alt text](cards-61-2.md#56-01)　·　[图表转述 · Chart transcription](cards-61-3.md#56-02)　·　[声响标注 · Sound cue labeling](cards-61-3.md#56-03)　·　[口述影像 · Audio description](cards-61-3.md#56-04)　·　[焦点顺序 · Focus order](cards-61-3.md#56-05)　·　[朗读断句 · Reader phrasing](cards-61-3.md#56-06)　·　[对比度 · Contrast ratio](cards-61-1.md#56-07)　·　[标签结构 · Tagged structure](cards-61-2.md#56-08)　·　[短句改写 · Short sentence rewrite](cards-61-3.md#56-09)　·　[触控目标 · Touch target](cards-61-2.md#56-10)　·　[验收测试 · Acceptance testing](cards-61-3.md#o16-10)　·　[边界值分析 · Boundary value analysis](cards-61-3.md#o16-18)　·　[无障碍访问 · Accessibility](cards-61-3.md#o16-20)　·　[测试用例 · Test case](cards-61-3.md#o16-27)　·　[焦点指示器 · Focus indicator](cards-61-3.md#o16-38)　·　[单元测试 · Unit test](cards-61-3.md#o16-66)　·　[集成测试 · Integration test](cards-61-3.md#o16-67)　·　[端到端测试 · End-to-end test](cards-61-3.md#o16-68)　·　[测试替身 · Test double](cards-61-3.md#o16-69)　·　[最小可复现示例 · Minimal reproducible example · MRE](cards-61-3.md#o17-6)　·　[回归测试 · Regression testing](cards-61-3.md#o17-9)

<a id="s30"></a>

### 61.30　数据分析 · Site analytics

**作业 · Evidence**　搜索到复制的事件表 · search to copy event log

用“指标口径”完成搜索到复制的事件表，再用“任务成功率”指出一处需要复查的决定。

Use metric definition to produce this evidence — search to copy event log. Use task success rate to flag one decision for review.

[指标口径 · Metric definition](cards-61-3.md#38-01)　·　[事件埋点 · Event tracking](cards-61-3.md#38-02)　·　[埋点方案 · Tracking plan](cards-61-3.md#x38-2a)　·　[埋点实现 · Instrumentation implementation](cards-61-3.md#x38-2b)　·　[同期群 · Cohort](cards-61-3.md#38-07)　·　[样本量 · Sample size](cards-61-3.md#38-09)　·　[混杂变量 · Confounding variable](cards-61-3.md#38-10)　·　[流失漏斗 · Churn funnel](cards-61-3.md#05-15)　·　[留存率 · Retention rate](cards-61-3.md#o13-16)　·　[行为指标 · Behavioral metric](cards-61-3.md#o13-25)　·　[激活事件 · Activation event](cards-61-3.md#o13-29)　·　[同期群 · Cohort](cards-61-3.md#o13-30)　·　[护栏指标 · Guardrail metric](cards-61-3.md#o13-31)　·　[任务成功率 · Task success rate](cards-61-3.md#o13-54)

[↑ 菜单 · Menu](#menu)

<a id="s31"></a>

### 61.31　维护、备份与恢复 · Maintenance and recovery

**作业 · Evidence**　恢复计时单 · timed restore

用“告警阈值”完成恢复计时单，再用“结构化日志”指出一处需要复查的决定。

Use alert threshold to produce this evidence — timed restore. Use structured logging to flag one decision for review.

[告警阈值 · Alert threshold](cards-61-3.md#40-05)　·　[事后复盘 · Post-incident review](cards-61-3.md#40-07)　·　[恢复演练 · Recovery drill](cards-61-3.md#40-08)　·　[依赖锁定 · Dependency lock](cards-61-3.md#40-11)　·　[恢复点目标 · Recovery point objective](cards-61-3.md#x40-1a)　·　[恢复时间目标 · Recovery time objective](cards-61-3.md#x40-1b)　·　[快照 · Snapshot](cards-61-3.md#t86-02)　·　[增量备份 · Incremental backup](cards-61-3.md#t86-03)　·　[恢复验证 · Restore verification](cards-61-3.md#t86-04)　·　[日志级别 · Log level](cards-61-3.md#o17-61)　·　[结构化日志 · Structured logging](cards-61-3.md#o17-62)

<a id="s32"></a>

### 61.32　网站商业化 · Revenue models

**作业 · Evidence**　单次使用成本估算 · cost per use

用“单位经济模型”完成单次使用成本估算，再用“客户终身价值”指出一处需要复查的决定。

Use unit economics model to produce this evidence — cost per use. Use customer lifetime value to flag one decision for review.

[单位经济模型 · Unit economics model](cards-61-3.md#05-04)　·　[边际贡献 · Contribution margin](cards-61-3.md#05-07)　·　[价格锚点 · Price anchor](cards-61-3.md#05-08)　·　[收入模式 · Revenue model](cards-61-1.md#x05-5b)　·　[套餐权益 · Entitlement](cards-61-2.md#t66-03)　·　[按比例计费 · Proration](cards-61-2.md#t66-04)　·　[月度经常性收入 · MRR](cards-61-3.md#t66-05)　·　[客户流失率 · Customer churn rate](cards-61-3.md#t66-06)　·　[获客成本 · Customer acquisition cost](cards-61-3.md#x30-7a)　·　[客户终身价值 · Customer lifetime value](cards-61-3.md#x30-7b)

<a id="s33"></a>

### 61.33　网站改版 · Redesign and migration

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C543　网站改版与旧链接迁移 · Website relaunch and URL migration](prompts/cases-02.md#c543)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-02.md#c543)

> 按[新旧网址表]逐页匹配内容等价的新网址。输出旧网址、新网址和匹配依据，单列没有去处、跳转循环和资料不足的项，给出抽检样例。
>
> Map [old and new URLs] by equivalent content. List old URL, new URL and supporting evidence. Separate unmatched pages, redirect loops and missing data. Give sample checks.

**作业 · Evidence**　新旧页面对照与回退条件 · parity and rollback criteria

用“永久重定向”完成新旧页面对照与回退条件，再用“切换窗口”指出一处需要复查的决定。

Use permanent redirect to produce this evidence — parity and rollback criteria. Use cutover window to flag one decision for review.

[永久重定向 · Permanent redirect](cards-61-3.md#t61-36)　·　[功能开关 · Feature flag](cards-61-3.md#t61-37)　·　[变更日志 · Changelog](cards-61-2.md#05-14)　·　[迁移窗口 · Migration window](cards-61-3.md#05-17)　·　[变更影响分析 · Change impact analysis](cards-61-3.md#21-11)　·　[任务完成率 · Task success rate](cards-61-3.md#37-13)　·　[并行运行 · Parallel run](cards-61-3.md#t70-05)　·　[切换窗口 · Cutover window](cards-61-3.md#t70-06)

<a id="s34"></a>

### 61.34　AI 建站工具与代码审查 · AI builders and review

**作业 · Evidence**　生成补丁逐行审查记录 · review of the generated patch

用“澄清式提问”完成生成补丁逐行审查记录，再用“差分测试”指出一处需要复查的决定。

Use clarifying questions to produce this evidence — review of the generated patch. Use differential testing to flag one decision for review.

[澄清式提问 · Clarifying questions](cards-61-3.md#08-01)　·　[任务规格化 · Task specification](cards-61-3.md#08-02)　·　[模型匹配 · Model fit](cards-61-3.md#08-03)　·　[依据材料作答 · Grounding](cards-61-3.md#08-04)　·　[对照示例 · Contrastive examples](cards-61-3.md#08-06)　·　[检查点 · Checkpoint](cards-61-3.md#08-07)　·　[优先级排序 · Priority ordering](cards-61-3.md#08-08)　·　[结构化输出 · Structured output](cards-61-3.md#08-09)　·　[差异比对 · Diff comparison](cards-61-3.md#08-10)　·　[失效归因 · Failure attribution](cards-61-3.md#08-11)　·　[上下文交接 · Context handoff](cards-61-3.md#08-12)　·　[版本控制 · Version control](cards-61-3.md#08-13)　·　[圈复杂度 · Cyclomatic complexity](cards-61-3.md#06-11)　·　[边界条件 · Edge case](cards-61-3.md#06-12)　·　[断言 · Assertion](cards-61-3.md#o17-31)　·　[差分测试 · Differential testing](cards-61-3.md#o17-64)

## 交付前 · Before handover

请另一人只看交付包，重做“首次到访者把“遮挡”误当一种效果”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “A first visitor thinks occlusion is an effect”. Record observations, unresolved risks, owners and next review date.

[62　手机 App 开发 · Mobile apps](project-62.md)　·　[总目录 · Projects](PROJECTS.md)
