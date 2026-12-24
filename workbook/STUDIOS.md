<a id="start"></a>

# 60 个领域工作室 · Field Studios

[532–603　双语提示词 · Prompt writing](prompts/README.md)　/　[术语图解 · Terms](prompts/TERMS.md)　/　[613 条加练 · Extra cases](prompts/CASES.md)

**[91–531 项目工作室 · 441 new studios](LABS.md)**　·　[交互式提示词菜单 · Prompt builder](LABS.md#offline)　·　[分区与图解词库 · Illustrated terms](LAB-INDEX.md)　·　[34 组研究导读 · Seminars](LAB-RESEARCH.md)

[提示词菜单 · Home](../README.md)　/　[任务目录 · Tasks](README.md)　/　[73 篇研究导读 · Readings](STUDIO-RESEARCH.md)　/　[评议记录 · Review](#review)

**[继续学习 · 61–90 项目工作室 / Project studios](PROJECTS.md)**　·　[网站搭建 / Build a website](project-61.md)　·　[论文与课程 / Research and courses](PROJECT-RESEARCH.md)

**同一笔订单，为什么三种算法算出三个金额？** 两笔订单各 120 元，一笔有三条明细，另一笔有两条。关联后直接加总得到 600 元，按金额去重只剩 120 元。以订单号为单位才能保留两笔真实交易，共 240 元。[去 SQL 课检查这五行数据](studio-06.md#t06-09)。

**Why three totals for the same orders?** Two orders of 120 each have three and two lines. A raw sum of the joined rows gives 600. A distinct-value sum gives 120. Counting each order key once preserves both sales for 240. [Audit the five rows](studio-06.md#t06-09).

![两组样本量不同，汇总应回到计数 · Unequal group sizes call for the original counts](figures/studio-38.png)

**换个入口 · Other starting points**　[手指遮挡 · Hidden fingers](studio-01.md#tc01)　·　[标志缩小 · Small marks](studio-01.md#tc03)　·　[两篇报道共用一个来源 · One source, two reports](studio-02.md#t02-01)　·　[统计功效 · Statistical power](studio-38.md#t38-09)　·　[就诊沟通 · Visit notes](studio-51.md#t51-01)

### 怎样上这门课 · How to use a studio

1. **初阶 · Beginner**　看图认术语。用自己的话指出最容易判断错的一处。 / Read the diagram and name one likely mistake in your own words.
2. **中阶 · Intermediate**　先保存 A 稿，再引入表中的 B 条件。只改一处，逐项核对证据。 / Save A before introducing B. Change one condition and inspect the evidence.
3. **高阶 · Advanced**　读一条研究，写出它能与不能支持什么。用反例挑战自己的选择，交一份修订记录。 / Read one study, state its limits, challenge your choice with a counterexample and submit a revision log.

**离线练习 · Offline practice**　[下载 ZIP · Download ZIP](https://github.com/HmZ9874/prompt-menu/archive/refs/heads/main.zip) → 解压后打开 `workbook/studio.html`。可搜中英文、切换层级、查看对照图、复制提示词和打印练习单。 / Extract the full archive and open `workbook/studio.html` for bilingual search, level selection, diagrams, prompt copying and a printable worksheet.

<a id="directory"></a>

## 862 道练习 · 862 labs

每个分区对读两份院校资料。下表列出主要院校，打开章节可见第二份资料和跨学科练习。C01–C21 为原始场景，其余 841 项沿用原编号。
Each studio compares two university resources. The table names the lead institution. Open a chapter for the second source and crossover tasks. C01–C21 are the original scenarios. The other 841 keep their numbers.

| 工作室 · Studio | 主要院校或单位 · Lead source | 课前案例 · Example | 题数 · Labs |
| --- | --- | --- | ---: |
| [**01　画图与设计 · Art & design**](studio-01.md) | [罗德岛设计学院 · RISD](https://www.risd.edu/academics/graphic-design/bachelors-program) | 图形缩小 · Scaling a mark | 19 |
| [**02　写作与视频 · Writing & video**](studio-02.md) | [哥伦比亚大学新闻学院 · Columbia Journalism School](https://journalism.columbia.edu/multimedia-journalism) | 新闻核实 · Checking a claim | 19 |
| [**03　工作与沟通 · Work & communication**](studio-03.md) | [麻省理工斯隆管理学院 · MIT Sloan](https://ocw.mit.edu/courses/15-280-communication-for-managers-fall-2016/pages/assignments/) | 会议结果 · Meeting outcome | 19 |
| [**04　学习与研究 · Learning & research**](studio-04.md) | [哈佛学院写作中心 · Harvard College Writing Center](https://writingcenter.fas.harvard.edu/counterargument) | 学习迁移 · Transfer | 21 |
| [**05　生意与产品 · Business & product**](studio-05.md) | [麻省理工斯隆管理学院 · MIT Sloan](https://ocw.mit.edu/courses/15-390-new-enterprises-spring-2013/pages/assignments/) | 需求验证 · Demand | 20 |
| [**06　编程与数据 · Programming & data**](studio-06.md) | [哈佛大学 CS50 · Harvard CS50](https://cs50.harvard.edu/python/notes/5/) | 重复请求 · Repeated request | 20 |
| [**07　日常与选择 · Everyday decisions**](studio-07.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/ids-333-risk-and-decision-analysis-fall-2021/pages/assignment-8/) | 通勤选择 · Travel choice | 19 |
| [**08　AI 入门与提问 · Working with AI**](studio-08.md) | [哈佛大学职业与终身学习 · Harvard Professional & Lifelong Learning](https://pll.harvard.edu/course/large-language-models-and-prompt-engineering-ai-fundamentals) | 提示约束 · Prompt constraints | 15 |
| [**09　搜索、调研与事实核查 · Search, research & verification**](studio-09.md) | [麻省理工学院 MITx · MITx](https://openlearninglibrary.mit.edu/courses/course-v1%3AMITx%2B0.504x%2B3T2020/about) | 证据日期 · Dating evidence | 13 |
| [**10　文档处理与知识管理 · Documents & knowledge**](studio-10.md) | [斯坦福大学图书馆 · Stanford Libraries](https://guides.library.stanford.edu/research-metadata) | 同名文件 · Same filename | 13 |
| [**11　AI 智能体与工作流 · AI agents & workflows**](studio-11.md) | [加州大学伯克利分校 · UC Berkeley](https://rdi.berkeley.edu/llm-agents/f24) | 中断恢复 · Interruption | 14 |
| [**12　摄影实拍与修图 · Photography & retouching**](studio-12.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/11-309j-sensing-place-photography-as-inquiry-fall-2012/pages/assignments/) | 取景边界 · Framing | 16 |
| [**13　AI 视频生成与影视后期 · AI video & post-production**](studio-13.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/4-351-introduction-to-video-spring-2004/pages/assignments/) | 剪辑连续性 · Continuity | 16 |
| [**14　声音、播客与音乐 · Audio, podcasts & music**](studio-14.md) | [麻省理工学院 · MIT](https://live.ocw.mit.edu/courses/21m-380-music-and-technology-sound-design-spring-2016/pages/syllabus/) | 声音剪辑 · Audio edits | 15 |
| [**15　小说、剧本与文学创作 · Fiction, scripts & literature**](studio-15.md) | [英国开放大学 · The Open University](https://www.open.edu/openlearn/history-the-arts/creative-writing/start-writing-fiction) | 人物动机 · Motivation | 16 |
| [**16　三维建模与动画 · 3D modeling & animation**](studio-16.md) | [卡内基梅隆大学 · Carnegie Mellon](https://www.csd.cs.cmu.edu/course/15362/s26) | 装配关系 · Assembly | 16 |
| [**17　游戏与互动体验 · Games & interactive experiences**](studio-17.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/) | 规则平衡 · Balance | 16 |
| [**18　时尚、美妆与造型 · Fashion, beauty & styling**](studio-18.md) | [伦敦艺术大学 · Central Saint Martins / UAL](https://www.arts.ac.uk/subjects/fashion-communication/short-courses/creative-direction/fashion-styling-for-beginners-short-course-csm) | 造型光线 · Styling light | 12 |
| [**19　表演、舞台与展览 · Performance, stage & exhibitions**](studio-19.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/21m-734-lighting-design-for-the-theatre-fall-2003/) | 舞台视点 · Stage views | 12 |
| [**20　求职、升职与转行 · Jobs & careers**](studio-20.md) | [英国开放大学 · The Open University](https://www.open.edu/openlearn/education-development/succeed-the-workplace) | 经历举证 · Career evidence | 15 |
| [**21　项目管理与协作 · Project management**](studio-21.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/1-040-project-management-spring-2004/pages/calendar/) | 排程变化 · Scheduling | 13 |
| [**22　招聘、人事与组织管理 · Hiring, HR & management**](studio-22.md) | [宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania](https://www.coursera.org/learn/wharton-people-analytics/) | 评价校准 · Rating calibration | 14 |
| [**23　个人效率与思考方法 · Productivity & thinking**](studio-23.md) | [英国开放大学 · The Open University](https://www.open.edu/openlearn/mod/oucontent/view.php?id=98421&section=3) | 日程复盘 · Time review | 12 |
| [**24　自由职业与专业服务 · Freelancing & professional services**](studio-24.md) | [英国开放大学 · The Open University](https://www.open.edu/openlearn/mod/oucontent/view.php?id=114726&section=1) | 交付范围 · Scope | 11 |
| [**25　外语学习与翻译 · Languages & translation**](studio-25.md) | [英国开放大学 · The Open University](https://www.open.edu/openlearn/mod/oucontent/view.php?id=48215&section=5.1) | 翻译语境 · Register | 16 |
| [**26　教师备课与课程开发 · Teaching & curriculum**](studio-26.md) | [康奈尔大学教学创新中心 · Cornell Center for Teaching Innovation](https://teaching.cornell.edu/teaching-resources/preparing-teach/designing-your-course) | 学习目标 · Learning goal | 14 |
| [**27　升学、留学与校园生活 · Admissions & student life**](studio-27.md) | [宾夕法尼亚大学 · University of Pennsylvania](https://www.coursera.org/learn/study-in-usa) | 申请日历 · Application dates | 13 |
| [**28　数理、自然科学与科普 · Math & natural sciences**](studio-28.md) | [麻省理工学院物理系 · MIT Physics](https://ocw.mit.edu/courses/8-13-14-experimental-physics-i-ii-junior-lab-fall-2016-spring-2017/pages/syllabus/) | 数量级 · Scale | 14 |
| [**29　人文、社科与文化理解 · Humanities & social sciences**](studio-29.md) | [哈佛大学历史系 · Harvard History](https://history.fas.harvard.edu/resource/historypdfpdf) | 史料时点 · Dating a source | 14 |
| [**30　品牌、营销与广告 · Branding, marketing & advertising**](studio-30.md) | [宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania](https://www.coursera.org/learn/wharton-marketing) | 营销指标 · Marketing | 15 |
| [**31　自媒体、直播与社群 · Creators, livestreams & communities**](studio-31.md) | [科罗拉多大学博尔德分校 · University of Colorado Boulder](https://www.coursera.org/learn/social-media-content-and-strategy/) | 社群参与 · Participation | 14 |
| [**32　电商与跨境零售 · E-commerce & cross-border retail**](studio-32.md) | [哈佛商学院在线课程 · Harvard Business School Online](https://online.hbs.edu/courses/digital-marketing-strategy) | 商品转化 · Shopping | 15 |
| [**33　销售、谈判与客户服务 · Sales, negotiation & service**](studio-33.md) | [麻省理工学院 · MIT](https://live.ocw.mit.edu/courses/11-011-the-art-and-science-of-negotiation-spring-2006/pages/assignments/) | 谈判选项 · Negotiation | 15 |
| [**34　公关、新闻与公共传播 · PR, news & communications**](studio-34.md) | [哈佛大学肯尼迪政府学院 · Harvard Kennedy School](https://www.hks.harvard.edu/courses/crisis-communications) | 更正传播 · Correction | 11 |
| [**35　活动、会展与线下门店 · Events, venues & local business**](studio-35.md) | [康奈尔大学 · Cornell University](https://ecornell.cornell.edu/courses/hospitality-and-foodservice-management/adding-value-with-special-events/) | 入口压力 · Arrivals | 15 |
| [**36　采购、仓储与供应链 · Procurement, warehousing & logistics**](studio-36.md) | [麻省理工学院 MITx · MITx](https://micromasters.mit.edu/scm/) | 在途库存 · Inventory | 13 |
| [**37　网站、应用与交互设计 · Web, app & UX design**](studio-37.md) | [斯坦福大学 · Stanford University](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf) | 界面成功率 · Task success | 14 |
| [**38　数据科学与商业分析 · Data science & business intelligence**](studio-38.md) | [加州大学伯克利分校 Data 8 · UC Berkeley Data 8](https://inferentialthinking.com/chapters/01/1/intro/index.html) | 加权汇总 · Aggregation | 14 |
| [**39　机器学习与模型开发 · Machine learning & model development**](studio-39.md) | [斯坦福大学 · Stanford University](https://cs229.stanford.edu/projects-backup-spring2020.html) | 模型基线 · Baseline | 13 |
| [**40　云服务、运维与数字安全 · Infrastructure, operations & digital safety**](studio-40.md) | [哈佛大学 CS50 · Harvard CS50](https://cs50.harvard.edu/cybersecurity/) | 事件复盘 · Incident timeline | 14 |
| [**41　机械、电子与硬件开发 · Mechanical, electronic & hardware design**](studio-41.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/) | 尺寸统一 · Units | 14 |
| [**42　生产制造与质量管理 · Manufacturing & quality**](studio-42.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/2-830j-control-of-manufacturing-processes-sma-6303-spring-2008/pages/syllabus/) | 制造波动 · Variation | 13 |
| [**43　买房、租房与装修 · Housing & renovation**](studio-43.md) | [明尼苏达大学推广教育 · University of Minnesota Extension](https://extension.umn.edu/courses-and-events/renter-101-online-course) | 空间比例 · Room shape | 15 |
| [**44　家务、饮食与厨房 · Housekeeping, food & cooking**](studio-44.md) | [康奈尔大学 · Cornell University](https://ecornell.cornell.edu/courses/food-and-plant-science/culinary-science-essentials/) | 食材结余 · Leftovers | 14 |
| [**45　育儿、亲子与家庭照护 · Parenting & caregiving**](studio-45.md) | [耶鲁大学 · Yale University](https://www.coursera.org/learn/everyday-parenting) | 共读互动 · Shared reading | 14 |
| [**46　人际关系与情绪整理 · Relationships & reflection**](studio-46.md) | [加州大学伯克利分校 · UC Berkeley Greater Good Science Center](https://ggsc.berkeley.edu/what_we_do/event/the_science_of_happiness) | 沟通请求 · Support | 13 |
| [**47　宠物、植物与园艺 · Pets, plants & gardening**](studio-47.md) | [明尼苏达大学推广教育 · University of Minnesota Extension](https://extension.umn.edu/courses-and-events/for-professionals/prohort) | 光照观察 · Light diary | 13 |
| [**48　运动、户外与赛事 · Sports, outdoors & competition**](studio-48.md) | [佛罗里达大学 · University of Florida](https://www.coursera.org/learn/youth-sports) | 运动记录 · Activity log | 13 |
| [**49　手作、收藏与生活爱好 · Crafts, collecting & hobbies**](studio-49.md) | [伦敦艺术大学切尔西艺术学院 · Chelsea College of Arts / UAL](https://www.arts.ac.uk/subjects/fine-art/short-courses/book-arts/bookbinding-short-course-chelsea) | 折页试样 · Folding proof | 13 |
| [**50　汽车、交通与出行服务 · Vehicles & mobility**](studio-50.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/1-221j-transportation-systems-fall-2004/pages/syllabus/) | 交通衔接 · Connections | 11 |
| [**51　健康信息与就医准备 · Health information & appointments**](studio-51.md) | [密歇根大学 · University of Michigan](https://www.coursera.org/learn/foundational-skills-communicating-health) | 就诊沟通 · Visit notes | 14 |
| [**52　家庭财务、投资与保险 · Personal finance, investing & insurance**](studio-52.md) | [耶鲁大学 · Yale University](https://www.coursera.org/learn/financial-markets-global/) | 预算口径 · Budget basis | 14 |
| [**53　企业财务、会计与审计 · Accounting, finance & audit**](studio-53.md) | [宾夕法尼亚大学沃顿商学院 · Wharton, University of Pennsylvania](https://www.coursera.org/learn/wharton-accounting/) | 对账日期 · Reconciliation | 14 |
| [**54　法律、合同与合规 · Law, contracts & compliance**](studio-54.md) | [哈佛大学法学院 · Harvard Law School / HarvardX](https://pll.harvard.edu/course/contractsx-trust-promise-contract) | 合同文本 · Contract record | 13 |
| [**55　政务、公益与社区服务 · Public services & nonprofits**](studio-55.md) | [哈佛大学肯尼迪政府学院 · Harvard Kennedy School](https://www.hks.harvard.edu/index.php/courses/policy-analysis-tool-evidence-based-decision-making) | 服务覆盖 · Access to services | 13 |
| [**56　无障碍与包容性沟通 · Accessibility & inclusive communication**](studio-56.md) | [华盛顿大学 · University of Washington](https://courses.cs.washington.edu/courses/cse493e/24au/) | 无障碍状态 · Accessible state | 12 |
| [**57　建筑、土木与城市规划 · Architecture, civil engineering & urban planning**](studio-57.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/) | 路径可达性 · Route access | 13 |
| [**58　农业、林业与食品经营 · Agriculture, forestry & food operations**](studio-58.md) | [宾夕法尼亚州立大学推广教育 · Penn State Extension](https://extension.psu.edu/starting-a-farm-from-planning-to-launch) | 批次核对 · Lot reconciliation | 13 |
| [**59　能源、环保与可持续发展 · Energy, environment & sustainability**](studio-59.md) | [麻省理工学院 · MIT](https://ocw.mit.edu/courses/1-964-design-for-sustainability-fall-2006/) | 核算边界 · System boundary | 12 |
| [**60　现场服务、维修与设施管理 · Field service, repairs & facilities**](studio-60.md) | [康奈尔大学 · Cornell University](https://ecornell.cornell.edu/corporate-programs/courses/hospitality-and-foodservice-management/property-management-operations/) | 工单验收 · Service acceptance | 11 |

<a id="review"></a>

## 50 分钟评议 · A 50-minute critique

| 时间 · Time | 提交内容 · Submission | 追问 · Critique |
| --- | --- | --- |
| 0–8 min | 写下初判和判断对象 · Record your first decision and unit | 你在数订单还是明细？ · Orders or lines? |
| 8–20 min | 保留 A 和 B、标出差异 · Retain A and B with a marked change | 还有什么一起变了？ · What else moved? |
| 20–32 min | 附一份可定位的证据 · Attach traceable evidence | 同伴能独立找回吗？ · Can a peer retrieve it? |
| 32–42 min | 对照一篇研究和反例 · Compare a reading with a counterexample | 样本或场景变了还能用吗？ · Would it transfer? |
| 42–50 min | 提交修订稿与停止条件 · Deliver a revision and stopping rule | 什么证据会让你改判？ · What would reverse the decision? |

**示范评议 · Sample critique**

> “按金额去重更接近正确值。”　“第二笔订单恰好同价，金额不能代表身份。请把第二笔改成 130 元再试，查清算法为什么会突然算对。”
> “The distinct sum was closer.” “Two genuine orders share a price. Try 130 for the second order and explain why the method suddenly appears to work.”

**评分方法 · Rubric**　分别给任务边界、证据定位、对照质量、专业理由和复查方法打 0–2 分。0 缺失，1 写了但无法复核，2 同伴能独立复查。满分 10。伪造实测或来源须先更正再评。
Score scope, evidence, comparison, rationale and verification separately. Give 0 for missing, 1 for stated but uncheckable, 2 for independently checkable. Maximum 10. Correct fabricated observations or citations before review.

| 练习记录 · Review slip | 填写 · Fill in |
| --- | --- |
| 编号与原判断 · ID and decision | … |
| 改动与保持项 · Change and controls | … |
| 材料定位与研究编号 · Source locator and reading | … |
| 被否决的方案及理由 · Rejected option and reason | … |
| 下一次复核条件 · Retest condition | … |

**范围与来源 · Scope and provenance**

精选 80 份院校公开资料，涵盖课程、作业、项目大纲、教师指南和推广教育。优先考虑能核查具体教学方法的学科强校及专业机构。各章共用课程分析，每项配一份主练习、一个变式、原术语图和阅读入口。60 张章首图为新编示例。课程内容、评分与练习由本项目编写，未经相关院校认证。学校链接中的学年与 2025–2026 研究版本分开标注，旧课程仍保留有用的方法。

Selected from 80 public university resources including course pages, assignments, curricula, teaching guides and extension materials. Selection favours subject expertise and inspectable teaching methods. Chapter analyses are shared. Each task has a brief, a variant, its existing concept diagram and a reading link. The 60 chapter diagrams are new. Schools have not endorsed these independent exercises or grading. Older teaching materials are distinct from the 2025–2026 research selection.

教学只使用虚构、脱敏或获准的材料，不能执行的检查请留空。就医、法律、财务、工程及其他重要决定，请由合资格人士结合当地最新资料复核。
Use fictional, de-identified or authorised material. Leave unperformed checks blank. Seek qualified local review for consequential medical, legal, financial, engineering or other decisions.

[回到顶部 · Top](#start)　/　[完整设计学专题 · Design Studio](../01-画图与设计/design-studio.md)
