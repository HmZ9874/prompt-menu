<a id="start"></a>

# 69　个人知识库搭建 · Personal knowledge base

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1163　Notion 项目与资料关联库 · Notion relational workspace](prompts/cases-47.md#c1163)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1163)

> 将[项目和资料]映射为 Notion 关联字段与逾期视图。
>
> Map [projects and sources] to Notion relations and overdue views.

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**搭一座能回查原文的读书库 · Build a traceable reading library**

17 个小分区 · units　/　61 张图解卡 · illustrated cards　/　[69.01–69.17](cards-69-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　选两份同名不同版笔记和一份新文章。每份记作者、日期、版本和来源。<br>
   Choose two versions of one note and another article. Capture author, date, version and origin.

2. **试作 · Prototype**　先做标签和全文搜索，再做段落索引与引文跳转。保留无结果入口。<br>
   Start with tags and text search. Add passage indexing, source jumps and a no-results path.

3. **测试 · Test**　撤下旧版后重问原问题。新版没有答案就显示缺失，反向链接可回原段。<br>
   Withdraw the old edition and repeat a query. Show gaps if the current text lacks evidence. Verify backlinks.

4. **交付 · Deliver**　可检索资料包、十道基准题、来源表、更新规则与独立恢复记录<br>
   searchable bundle, ten test questions, provenance, update rules and restoration record

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想搭一座能回查原文的读书库。选两份同名不同版笔记和一份新文章。每份记作者、日期、版本和来源。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build a traceable reading library. Choose two versions of one note and another article. Capture author, date, version and origin. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，先做标签和全文搜索，再做段落索引与引文跳转。保留无结果入口。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Start with tags and text search. Add passage indexing, source jumps and a no-results path. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是知识管理编辑，请复核[试作与原始记录]。撤下旧版后重问原问题。新版没有答案就显示缺失，反向链接可回原段。再考虑一个变化——新版删掉旧版第 3 段的结论。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括可检索资料包、十道基准题、来源表、更新规则与独立恢复记录。

Act as a knowledge curator. Review [prototype and raw notes]. Withdraw the old edition and repeat a query. Show gaps if the current text lacks evidence. Verify backlinks. Add a stress case — Revision removes a claim from paragraph three. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review searchable bundle, ten test questions, provenance, update rules and restoration record.

**专业判断 · Professional reasoning**　同名文档之间段号会漂移。版本和段落必须一起定位才能复核引用。

Paragraph numbers drift across editions. Citations need both a version and a location.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　新版删掉旧版第 3 段的结论 · Revision removes a claim from paragraph three

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

限定当前版本时返回未收录。历史检索仍指向旧版第 3 段并标过期。

Current-only search reports absence. History finds old paragraph three with a stale label.

**为什么 · Why**　同名文档之间段号会漂移。版本和段落必须一起定位才能复核引用。 · Paragraph numbers drift across editions. Citations need both a version and a location.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [斯坦福大学 CS276 · Stanford CS276](https://web.stanford.edu/class/cs276/index.html)
- [斯坦福大学图书馆 · 研究元数据教学指南 / Stanford Libraries · Metadata teaching guide](https://guides.library.stanford.edu/research-metadata)
- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)

把检索课的相关性评估与图书馆元数据规范结合。先手工标记能回答问题的段落，再比较标题检索和全文检索，分别验收召回与引用。

Connect retrieval evaluation to library metadata. Mark answer passages by hand and compare title and full-text search. Check recall and citation separately.

**[P69](PROJECT-RESEARCH.md#p69)** · [The Bottleneck Is Retrieval, Not Reading: Diagnosing Evidence-Based Generation with RAG for Long Context Question Answering](https://arxiv.org/abs/2610.26951) · arXiv · 2026 · [DOI](https://doi.org/10.48550/arxiv.2610.26951)

逐行证据研究要求回答能追到具体原文。对漏答题先提供正确段落再测，区分没找到和读错。正文相似不能保证版本正确。

Line-level evidence work demands traceable answers. Supply the correct passage on a missed item to separate retrieval and reading. Similar text does not establish version identity.

**对读 · Compare**　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R39 语义重复 · Semantic duplication](STUDIO-RESEARCH.md#r39)　·　[R54 法律引文 · Legal citations](STUDIO-RESEARCH.md#r54)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[69.01 问题与书架 · Questions and collections](#s01) · [69.02 素材清单 · Source inventory](#s02) · [69.03 纸书与扫描件 · Print and scans](#s03) · [69.04 摘录和批注 · Excerpts and notes](#s04) · [69.05 出处与页码 · Source locations](#s05) · [69.06 标签与同义词 · Tags and synonyms](#s06) · [69.07 关联和索引 · Links and indexes](#s07) · [69.08 文本分段 · Passages](#s08) · [69.09 混合搜索 · Hybrid search](#s09) · [69.10 证据对读 · Evidence comparison](#s10) · [69.11 基于原文回答 · Grounded answers](#s11) · [69.12 检索测试 · Retrieval tests](#s12) · [69.13 冲突与去重 · Conflicts and duplicates](#s13) · [69.14 共享和脱敏 · Sharing and redaction](#s14) · [69.15 复习与回顾 · Review cycle](#s15) · [69.16 失效与更正 · Stale knowledge](#s16) · [69.17 迁移、导出与恢复 · Portability and recovery](#s17)

<a id="s01"></a>

### 69.01　问题与书架 · Questions and collections

**作业 · Evidence**　三个待答问题 · three queries

用“研究问题”完成三个待答问题，再用“捕获清单”指出一处需要复查的决定。

Use research question to produce this evidence — three queries. Use capture list to flag one decision for review.

[研究问题 · Research question](cards-69-1.md#04-07)　·　[布尔检索 · Boolean search](cards-69-1.md#04-08)　·　[捕获清单 · Capture list](cards-69-1.md#23-01)

<a id="s02"></a>

### 69.02　素材清单 · Source inventory

**作业 · Evidence**　文献台账 · source index

用“一手来源”完成文献台账，再用“素材清单”指出一处需要复查的决定。

Use primary source to produce this evidence — source index. Use asset checklist to flag one decision for review.

[一手来源 · Primary source](cards-69-1.md#09-03)　·　[时效标注 · Currency check](cards-69-1.md#09-05)　·　[素材溯源 · Asset provenance](cards-69-1.md#09-08)　·　[素材清单 · Asset checklist](cards-69-1.md#24-06)

<a id="s03"></a>

### 69.03　纸书与扫描件 · Print and scans

**作业 · Evidence**　扫描错行样例 · scan error

用“版面分析”完成扫描错行样例，再用“样式保留”指出一处需要复查的决定。

Use layout analysis to produce this evidence — scan error. Use style preservation to flag one decision for review.

[版面分析 · Layout analysis](cards-69-1.md#10-01)　·　[文本锚点 · Text anchor](cards-69-1.md#10-02)　·　[图注核对 · Caption check](cards-69-1.md#10-05)　·　[样式保留 · Style preservation](cards-69-1.md#10-07)

<a id="s04"></a>

### 69.04　摘录和批注 · Excerpts and notes

**作业 · Evidence**　单论点卡片 · claim card

用“批注式阅读”完成单论点卡片，再用“语境还原”指出一处需要复查的决定。

Use marginal annotation to produce this evidence — claim card. Use context restoration to flag one decision for review.

[批注式阅读 · Marginal annotation](cards-69-1.md#04-06)　·　[原子笔记 · Atomic note](cards-69-1.md#10-10)　·　[语境还原 · Context restoration](cards-69-1.md#09-07)

<a id="s05"></a>

### 69.05　出处与页码 · Source locations

**作业 · Evidence**　可回跳的引文 · linked quotation

用“来源定位符”完成可回跳的引文，再用“答案溯源”指出一处需要复查的决定。

Use source locator to produce this evidence — linked quotation. Use answer sourcing to flag one decision for review.

[来源定位符 · Source locator](cards-69-1.md#t69-04)　·　[引文漂移 · Citation drift](cards-69-1.md#04-14)　·　[引证溯源 · Citation tracing](cards-69-1.md#09-01)　·　[答案溯源 · Answer sourcing](cards-69-1.md#10-11)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 69.06　标签与同义词 · Tags and synonyms

**作业 · Evidence**　同义词表 · synonym list

用“受控词表”完成同义词表，再用“卡片分类”指出一处需要复查的决定。

Use controlled vocabulary to produce this evidence — synonym list. Use card sorting to flag one decision for review.

[受控词表 · Controlled vocabulary](cards-69-1.md#10-12)　·　[术语一致性 · Terminology consistency](cards-69-1.md#25-09)　·　[卡片分类 · Card sorting](cards-69-1.md#37-01)

<a id="s07"></a>

### 69.07　关联和索引 · Links and indexes

**作业 · Evidence**　孤立笔记清单 · orphan notes

用“反向链接”完成孤立笔记清单，再用“关键词检索”指出一处需要复查的决定。

Use backlink to produce this evidence — orphan notes. Use keyword search to flag one decision for review.

[反向链接 · Backlink](cards-69-1.md#t69-01)　·　[倒排索引 · Inverted index](cards-69-1.md#t69-02)　·　[信息架构 · Information architecture](cards-69-1.md#x37-1a)　·　[关键词检索 · Keyword search](cards-69-1.md#x11-5b)

<a id="s08"></a>

### 69.08　文本分段 · Passages

**作业 · Evidence**　跨段问题样本 · cross-passage query

用“切块”完成跨段问题样本，再用“嵌入向量”指出一处需要复查的决定。

Use chunking to produce this evidence — cross-passage query. Use embedding vector to flag one decision for review.

[切块 · Chunking](cards-69-1.md#11-07)　·　[向量嵌入 · Embedding](cards-69-1.md#t65-02)　·　[嵌入向量 · Embedding vector](cards-69-1.md#39-06)

<a id="s09"></a>

### 69.09　混合搜索 · Hybrid search

**作业 · Evidence**　两种检索前五条 · ranked lists

用“混合检索”完成两种检索前五条，再用“召回”指出一处需要复查的决定。

Use hybrid search to produce this evidence — ranked lists. Use retrieval to flag one decision for review.

[混合检索 · Hybrid search](cards-69-1.md#t69-03)　·　[语义检索 · Semantic search](cards-69-1.md#x11-5a)　·　[重排序 · Re-ranking](cards-69-1.md#x11-6a)　·　[召回 · Retrieval](cards-69-1.md#x11-6b)

<a id="s10"></a>

### 69.10　证据对读 · Evidence comparison

**作业 · Evidence**　冲突论点与出处 · claim conflict table

用“证据矩阵”完成冲突论点与出处，再用“钢人论证”指出一处需要复查的决定。

Use evidence matrix to produce this evidence — claim conflict table. Use steelmanning to flag one decision for review.

[证据矩阵 · Evidence matrix](cards-69-1.md#04-09)　·　[独立信源 · Independent source](cards-69-1.md#09-04)　·　[论点分离 · Claim separation](cards-69-1.md#09-09)　·　[钢人论证 · Steelmanning](cards-69-1.md#23-08)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 69.11　基于原文回答 · Grounded answers

**作业 · Evidence**　缺证据答复 · evidence gap response

用“检索增强生成”完成缺证据答复，再用“幻觉检测”指出一处需要复查的决定。

Use retrieval-augmented generation (RAG) to produce this evidence — evidence gap response. Use hallucination detection to flag one decision for review.

[检索增强生成 · Retrieval-augmented generation (RAG)](cards-69-1.md#11-06)　·　[依据性 · Groundedness](cards-69-1.md#t65-03)　·　[拒答条件 · Abstention rule](cards-69-1.md#t65-04)　·　[依据材料作答 · Grounding](cards-69-1.md#08-04)　·　[幻觉检测 · Hallucination detection](cards-69-1.md#08-14)

<a id="s12"></a>

### 69.12　检索测试 · Retrieval tests

**作业 · Evidence**　手标相关段落集 · relevance labels

用“评测集”完成手标相关段落集，再用“混淆矩阵”指出一处需要复查的决定。

Use evaluation set to produce this evidence — relevance labels. Use confusion matrix to flag one decision for review.

[评测集 · Evaluation set](cards-69-1.md#t65-05)　·　[基线模型 · Baseline model](cards-69-1.md#39-01)　·　[召回率 · Recall](cards-69-1.md#39-08)　·　[混淆矩阵 · Confusion matrix](cards-69-1.md#39-10)

<a id="s13"></a>

### 69.13　冲突与去重 · Conflicts and duplicates

**作业 · Evidence**　同名版本对照 · version comparison

用“差异清单”完成同名版本对照，再用“冲突解决”指出一处需要复查的决定。

Use delta list to produce this evidence — version comparison. Use conflict resolution to flag one decision for review.

[差异清单 · Delta list](cards-69-1.md#10-03)　·　[内容哈希 · Content hash](cards-69-1.md#10-09)　·　[冲突解决 · Conflict resolution](cards-69-1.md#t62-06)

<a id="s14"></a>

### 69.14　共享和脱敏 · Sharing and redaction

**作业 · Evidence**　共享前遮蔽样本 · redacted sample

用“脱敏审查”完成共享前遮蔽样本，再用“角色访问控制”指出一处需要复查的决定。

Use redaction review to produce this evidence — redacted sample. Use RBAC to flag one decision for review.

[脱敏审查 · Redaction review](cards-69-1.md#08-15)　·　[敏感字段遮蔽 · Sensitive field masking](cards-69-1.md#10-08)　·　[角色访问控制 · RBAC](cards-69-1.md#t61-26)

<a id="s15"></a>

### 69.15　复习与回顾 · Review cycle

**作业 · Evidence**　延迟回忆题 · delayed recall item

用“间隔重复”完成延迟回忆题，再用“周回顾”指出一处需要复查的决定。

Use spaced repetition to produce this evidence — delayed recall item. Use weekly review to flag one decision for review.

[间隔重复 · Spaced repetition](cards-69-1.md#25-05)　·　[周回顾 · Weekly review](cards-69-1.md#23-02)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 69.16　失效与更正 · Stale knowledge

**作业 · Evidence**　失效引用清单 · stale citations

用“知识过期”完成失效引用清单，再用“时效标记”指出一处需要复查的决定。

Use knowledge staleness to produce this evidence — stale citations. Use expiry marker to flag one decision for review.

[知识过期 · Knowledge staleness](cards-69-1.md#t69-05)　·　[动态监测 · Ongoing monitoring](cards-69-1.md#09-10)　·　[更正留痕 · Correction log](cards-69-1.md#09-13)　·　[时效标记 · Expiry marker](cards-69-1.md#10-13)

<a id="s17"></a>

### 69.17　迁移、导出与恢复 · Portability and recovery

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C1164　Obsidian 研究笔记迁移 · Obsidian archive migration](prompts/cases-47.md#c1164)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-47.md#c1164)

> 为[笔记迁移]列 Obsidian 双链、附件路径和断链抽检项。
>
> Check Obsidian backlinks, attachments and broken references for [migration].

**作业 · Evidence**　恢复后的链接抽查 · restored link check

用“数据迁移”完成恢复后的链接抽查，再用“恢复验证”指出一处需要复查的决定。

Use schema migration to produce this evidence — restored link check. Use restore verification to flag one decision for review.

[数据迁移 · Schema migration](cards-69-1.md#t61-24)　·　[快照 · Snapshot](cards-69-1.md#t86-02)　·　[增量备份 · Incremental backup](cards-69-1.md#t86-03)　·　[恢复验证 · Restore verification](cards-69-1.md#t86-04)

## 交付前 · Before handover

请另一人只看交付包，重做“新版删掉旧版第 3 段的结论”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Revision removes a claim from paragraph three”. Record observations, unresolved risks, owners and next review date.

[68　游戏完整项目开发 · Game production](project-68.md) · [70　企业数字化系统 · Enterprise systems](project-70.md)　·　[总目录 · Projects](PROJECTS.md)
