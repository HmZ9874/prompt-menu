# 61　网站搭建 · Website building　·　3/3

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

**图解分册 · Illustrated volumes**　[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)

把提示词菜单做成可分享的双语网站 · Publish a bilingual prompt catalogue

原有图例保留原练习场景。先看图理解原理，再把自己的材料带入分级提示词。每张卡可独立练习。<br>
Earlier illustrations retain their own cases. Use them to read the principle, then bring your project to the prompts. Each card can be studied separately.

[61.24 域名与服务器 · Domain and hosting](#61-24) · [61.25 网站部署 · Deployment](#61-25) · [61.26 网站安全与隐私 · Protection and privacy](#61-26) · [61.27 性能优化 · Performance](#61-27) · [61.28 搜索优化 · Search optimisation](#61-28) · [61.29 网站测试与无障碍 · Testing and accessibility](#61-29) · [61.30 数据分析 · Site analytics](#61-30) · [61.31 维护、备份与恢复 · Maintenance and recovery](#61-31) · [61.32 网站商业化 · Revenue models](#61-32) · [61.33 网站改版 · Redesign and migration](#61-33) · [61.34 AI 建站工具与代码审查 · AI builders and review](#61-34)

<a id="61-24"></a>

## 61.24　域名与服务器 · Domain and hosting

**本节交付 · Deliverable**　域名到文件的路径图 · domain to file path

[域名 · Domain name](#t61-01) · [域名系统 · DNS](#t61-02) · [内容分发网络 · CDN](#t61-30) · [证书有效期 · Certificate validity period](#40-04) · [预留实例 · Reserved instance](#40-06) · [连接状态 · Connection status](#40-14)

<a id="t61-01"></a>

### 域名 · Domain name

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`T61.01`

给网络服务起一个人能记住的名字。<br>
A readable name for a network service.

![域名 · Domain name](figures/px-61-01.png)

读者 → 例站 → 地址查询 · Reader → example.org → Lookup

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“读者 → 例站 → 地址查询”演示域名，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show domain name with “Reader → example.org → Lookup”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对域名与服务器，把“读者 → 例站 → 地址查询”换成[我的材料]里的例子。保留域名的关键关系，做出域名到文件的路径图并标一处可能失败的地方。

For domain and hosting, adapt “Reader → example.org → Lookup” to [my material]. Show how domain name works in the new case. Produce this evidence — domain to file path. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的域名到文件的路径图]中的域名。已知“可换主机而保留入口”。把例站迁到另一台主机，列出访客仍可沿用的地址和必须更新的记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review domain name in [my domain to file path]. Use this criterion — A stable name can survive a hosting move. Move the site to a new host and list which addresses stay valid and which records change. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　可换主机而保留入口。

A stable name can survive a hosting move.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-02"></a>

### 域名系统 · DNS

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`T61.02`

按名称查询对应记录。<br>
Look up records by name.

![域名系统 · DNS](figures/px-61-02.png)

例站 → 地址记录 → 示例地址 · example.org → A record → 192.0.2.8

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“例站 → 地址记录 → 示例地址”演示域名系统，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show DNS with “example.org → A record → 192.0.2.8”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对域名与服务器，把“例站 → 地址记录 → 示例地址”换成[我的材料]里的例子。保留域名系统的关键关系，做出域名到文件的路径图并标一处可能失败的地方。

For domain and hosting, adapt “example.org → A record → 192.0.2.8” to [my material]. Show how DNS works in the new case. Produce this evidence — domain to file path. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的域名到文件的路径图]中的域名系统。已知“解析正确后仍需检查网页内容”。名称能解析但首页显示旧稿，分别核对解析目标和发布版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review DNS in [my domain to file path]. Use this criterion — Resolution alone cannot verify page content. Resolution works but the homepage is old. Compare the resolved target with the release version. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　解析正确后仍需检查网页内容。

Resolution alone cannot verify page content.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-30"></a>

### 内容分发网络 · CDN

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`T61.30`

通过分布式节点交付内容。<br>
Deliver content through distributed nodes.

![内容分发网络 · CDN](figures/px-61-30.png)

源站 → 边缘节点 → 访客 · Origin → Edge → Visitor

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“源站 → 边缘节点 → 访客”演示内容分发网络，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show CDN with “Origin → Edge → Visitor”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对域名与服务器，把“源站 → 边缘节点 → 访客”换成[我的材料]里的例子。保留内容分发网络的关键关系，做出域名到文件的路径图并标一处可能失败的地方。

For domain and hosting, adapt “Origin → Edge → Visitor” to [my material]. Show how CDN works in the new case. Produce this evidence — domain to file path. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的域名到文件的路径图]中的内容分发网络。已知“更新后要核实缓存是否仍是旧版”。源站已更新但异地仍见旧图，标记缓存版本与失效时间。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review CDN in [my domain to file path]. Use this criterion — Check for stale copies after publication. Compare cache versions and expiry when a remote visitor still sees an older image. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　更新后要核实缓存是否仍是旧版。

Check for stale copies after publication.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-04"></a>

### 证书有效期 · Certificate validity period

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`40.04`

证书规定的起止时间，校验还需检查域名等条件。<br>
A certificate’s date range. Checks such as host name matching are also needed.

![证书有效期 · Certificate validity period](figures/40-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“域名与服务器”这一步，用一个小例子说明证书有效期。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show certificate validity period in a small example for domain and hosting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出域名到文件的路径图，标出证书有效期的依据。原练习是“按样例日期标记何时需要复核续期计划”。写出迁移到域名与服务器时必须改动的一个假设。

Use [my inputs] to produce this evidence — domain to file path. Mark an example of certificate validity period. Compare with the reference exercise “Mark when to review the renewal plan using the sample dates”. Which assumption changes for domain and hosting?

**高阶 · Advanced**　请以前端负责人的视角审查[我的域名到文件的路径图]。按“证书规定的起止时间，校验还需检查域名等条件”判断证书有效期是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my domain to file path] for certificate validity period. Apply this definition — A certificate’s date range. Checks such as host name matching are also needed. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　过期证书会让浏览器显示不安全警告。

An expired certificate triggers browser security warnings.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-06"></a>

### 预留实例 · Reserved instance

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`40.06`

承诺一段时间使用指定资源而获得折扣的计费选项。<br>
A billing option that discounts specified usage in return for a term commitment.

![预留实例 · Reserved instance](figures/40-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“域名与服务器”这一步，用一个小例子说明预留实例。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show reserved instance in a small example for domain and hosting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出域名到文件的路径图，标出预留实例的依据。原练习是“对比实际用量后选择匹配期限的预留方案”。写出迁移到域名与服务器时必须改动的一个假设。

Use [my inputs] to produce this evidence — domain to file path. Mark an example of reserved instance. Compare with the reference exercise “Choose a matching reservation term after comparing actual usage”. Which assumption changes for domain and hosting?

**高阶 · Advanced**　请以前端负责人的视角审查[我的域名到文件的路径图]。按“承诺一段时间使用指定资源而获得折扣的计费选项”判断预留实例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my domain to file path] for reserved instance. Apply this definition — A billing option that discounts specified usage in return for a term commitment. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　盲目预留会在业务下降时形成闲置成本。

Blind reservations create idle cost when demand falls.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-14"></a>

### 连接状态 · Connection status

[61.24　域名与服务器 · Domain and hosting](project-61.md#s24)　·　`40.14`

设备与网络各段是否可用的记录。<br>
A record of which parts of a device’s network connection are available.

![连接状态 · Connection status](figures/40-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“域名与服务器”这一步，用一个小例子说明连接状态。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show connection status in a small example for domain and hosting. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出域名到文件的路径图，标出连接状态的依据。原练习是“把虚构设备的无线连接状态和联网状态分列”。写出迁移到域名与服务器时必须改动的一个假设。

Use [my inputs] to produce this evidence — domain to file path. Mark an example of connection status. Compare with the reference exercise “Separate Wi-Fi status from internet availability for fictional devices”. Which assumption changes for domain and hosting?

**高阶 · Advanced**　请以前端负责人的视角审查[我的域名到文件的路径图]。按“设备与网络各段是否可用的记录”判断连接状态是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my domain to file path] for connection status. Apply this definition — A record of which parts of a device’s network connection are available. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　连上路由器不代表有外网，分列可以避免把两段故障混为一谈。

Joining Wi-Fi does not imply internet access. Separate fields prevent misidentifying the failing segment.

[↑ 61.24](#61-24) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-25"></a>

## 61.25　网站部署 · Deployment

**本节交付 · Deliverable**　发布目录清单 · release inventory

[持续部署 · Continuous deployment](#t61-31) · [GitHub 静态托管 · GitHub Pages](#t61-38) · [构建产物 · Build artifact](#t61-39) · [流水线门禁 · Pipeline gate](#40-03) · [语义化版本 · Semantic versioning](#06-13) · [回滚 · Rollback](#o17-27)

<a id="t61-31"></a>

### 持续部署 · Continuous deployment

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`T61.31`

通过自动检查的改动自动进入生产环境。<br>
Automatically release passing changes to production.

![持续部署 · Continuous deployment](figures/px-61-31.png)

提交 → 检查 → 上线 · Commit → Tests → Live

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“提交 → 检查 → 上线”演示持续部署，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show continuous deployment with “Commit → Tests → Live”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站部署，把“提交 → 检查 → 上线”换成[我的材料]里的例子。保留持续部署的关键关系，做出发布目录清单并标一处可能失败的地方。

For deployment, adapt “Commit → Tests → Live” to [my material]. Show how continuous deployment works in the new case. Produce this evidence — release inventory. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的发布目录清单]中的持续部署。已知“自动发布需要可观察的结果和恢复路径”。让发布检查故意失败，说明如何确认线上仍是上一版。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review continuous deployment in [my release inventory]. Use this criterion — Automated releases need observability and recovery. Fail a release check deliberately and prove the previous version remains live. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　自动发布需要可观察的结果和恢复路径。

Automated releases need observability and recovery.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-38"></a>

### GitHub 静态托管 · GitHub Pages

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`T61.38`

从仓库发布静态站点的一种托管服务。<br>
Host a static site from repository content.

![GitHub 静态托管 · GitHub Pages](figures/px-61-38.png)

仓库 → 发布来源 → 站点 · Repo → Source → Site

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“仓库 → 发布来源 → 站点”演示GitHub 静态托管，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show gitHub Pages with “Repo → Source → Site”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站部署，把“仓库 → 发布来源 → 站点”换成[我的材料]里的例子。保留GitHub 静态托管的关键关系，做出发布目录清单并标一处可能失败的地方。

For deployment, adapt “Repo → Source → Site” to [my material]. Show how gitHub Pages works in the new case. Produce this evidence — release inventory. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的发布目录清单]中的GitHub 静态托管。已知“依赖服务端写入的功能要另接服务”。把首页放进项目子路径，核对图片相对地址和发布来源。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review gitHub Pages in [my release inventory]. Use this criterion — Server-side writes require a separate service. Publish under a project subpath. Check relative media links and publishing source. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　依赖服务端写入的功能要另接服务。

Server-side writes require a separate service.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-39"></a>

### 构建产物 · Build artifact

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`T61.39`

构建后可交给部署环境的文件。<br>
Files produced for deployment.

![构建产物 · Build artifact](figures/px-61-39.png)

源码 → 构建 → 输出目录 · Source → Build → Output

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“源码 → 构建 → 输出目录”演示构建产物，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show build artifact with “Source → Build → Output”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站部署，把“源码 → 构建 → 输出目录”换成[我的材料]里的例子。保留构建产物的关键关系，做出发布目录清单并标一处可能失败的地方。

For deployment, adapt “Source → Build → Output” to [my material]. Show how build artifact works in the new case. Produce this evidence — release inventory. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的发布目录清单]中的构建产物。已知“避免错把开发目录当成发布目录”。在空目录仅用输出文件重现站点，列缺少的资源与多带的开发文件。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review build artifact in [my release inventory]. Use this criterion — Distinguish deployment files from development sources. Recreate the site using only the output. List missing resources and stray development files. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　避免错把开发目录当成发布目录。

Distinguish deployment files from development sources.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-03"></a>

### 流水线门禁 · Pipeline gate

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`40.03`

阻止不合格构建进入下一步的检查点。<br>
A checkpoint that blocks an unqualified build from advancing.

![流水线门禁 · Pipeline gate](figures/40-03.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站部署”这一步，用一个小例子说明流水线门禁。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show pipeline gate in a small example for deployment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出发布目录清单，标出流水线门禁的依据。原练习是“把失败测试设为阻断合并的强制条件”。写出迁移到网站部署时必须改动的一个假设。

Use [my inputs] to produce this evidence — release inventory. Mark an example of pipeline gate. Compare with the reference exercise “Make failed tests a mandatory condition blocking merge”. Which assumption changes for deployment?

**高阶 · Advanced**　请以前端负责人的视角审查[我的发布目录清单]。按“阻止不合格构建进入下一步的检查点”判断流水线门禁是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my release inventory] for pipeline gate. Apply this definition — A checkpoint that blocks an unqualified build from advancing. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过门禁会把缺陷带入生产并扩大修复范围。

Skipping gates lets defects reach production and widen the fix scope.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-13"></a>

### 语义化版本 · Semantic versioning

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`06.13`

主.次.补丁三段表达兼容变更级别。<br>
Major.minor.patch encoding compatibility change level.

![语义化版本 · Semantic versioning](figures/06-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站部署”这一步，用一个小例子说明语义化版本。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show semantic versioning in a small example for deployment. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出发布目录清单，标出语义化版本的依据。原练习是“破坏 API 时升主版本号并更新 CHANGELOG”。写出迁移到网站部署时必须改动的一个假设。

Use [my inputs] to produce this evidence — release inventory. Mark an example of semantic versioning. Compare with the reference exercise “Bump major version and update CHANGELOG on breaking API”. Which assumption changes for deployment?

**高阶 · Advanced**　请以前端负责人的视角审查[我的发布目录清单]。按“主.次.补丁三段表达兼容变更级别”判断语义化版本是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my release inventory] for semantic versioning. Apply this definition — Major.minor.patch encoding compatibility change level. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　版本号不升会让下游误以为可以无缝升级。

Unbumped versions mislead downstream into seamless upgrade.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-27"></a>

### 回滚 · Rollback

[61.25　网站部署 · Deployment](project-61.md#s25)　·　`o17.27`

把改动恢复到之前可用的版本或状态。<br>
Restore a prior working state or version.

![回滚 · Rollback](../06-编程与数据/17-报错排查/figures/17-27.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 写撤销修复方案。保留单处路径变更的差异，列恢复后预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Plan a rollback. Keep the isolated path diff and specify expected behavior on reversal.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站部署”这一步，用一个小例子说明回滚。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show rollback in a small example for deployment. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把改动恢复到之前可用的版本或状态”用在[我的发布目录清单]里。给出运用回滚之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my release inventory] — Restore a prior working state or version. Show before and after versions for rollback. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的发布目录清单]。按“把改动恢复到之前可用的版本或状态”判断回滚是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my release inventory] for rollback. Apply this definition — Restore a prior working state or version. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只回退相关代码能保护其他修改。

In the illustrated case — A narrow reversal preserves unrelated edits.

[↑ 61.25](#61-25) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-26"></a>

## 61.26　网站安全与隐私 · Protection and privacy

**本节交付 · Deliverable**　字段保留与删除表 · field retention plan

[依赖锁定 · Dependency lock](#40-11) · [二次确认 · Secondary verification](#40-13) · [敏感字段遮蔽 · Sensitive field masking](#10-08) · [最小权限原则 · Least privilege](#06-07) · [脱敏审查 · Redaction review](#08-15)

<a id="40-11"></a>

### 依赖锁定 · Dependency lock

[61.26　网站安全与隐私 · Protection and privacy](project-61.md#s26)　·　`40.11`

固定第三方组件版本的记录文件。<br>
A record file pinning third-party component versions.

![依赖锁定 · Dependency lock](figures/40-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站安全与隐私”这一步，用一个小例子说明依赖锁定。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show dependency lock in a small example for protection and privacy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出字段保留与删除表，标出依赖锁定的依据。原练习是“对比示例锁文件的版本变化，列出需要重测的项目”。写出迁移到网站安全与隐私时必须改动的一个假设。

Use [my inputs] to produce this evidence — field retention plan. Mark an example of dependency lock. Compare with the reference exercise “Compare version changes in sample lockfiles and list items to retest”. Which assumption changes for protection and privacy?

**高阶 · Advanced**　请以前端负责人的视角审查[我的字段保留与删除表]。按“固定第三方组件版本的记录文件”判断依赖锁定是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my field retention plan] for dependency lock. Apply this definition — A record file pinning third-party component versions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　未锁版本会在某天突然引入不兼容变更。

Unlocked versions can suddenly introduce breaking changes.

[↑ 61.26](#61-26) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-13"></a>

### 二次确认 · Secondary verification

[61.26　网站安全与隐私 · Protection and privacy](project-61.md#s26)　·　`40.13`

通过独立渠道核实可疑请求。<br>
Checking a suspicious request through an independent channel.

![二次确认 · Secondary verification](figures/40-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站安全与隐私”这一步，用一个小例子说明二次确认。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show secondary verification in a small example for protection and privacy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出字段保留与删除表，标出二次确认的依据。原练习是“使用自己从官方渠道独立查到的联系方式核实请求”。写出迁移到网站安全与隐私时必须改动的一个假设。

Use [my inputs] to produce this evidence — field retention plan. Mark an example of secondary verification. Compare with the reference exercise “Verify requests using contact details independently obtained from the official source”. Which assumption changes for protection and privacy?

**高阶 · Advanced**　请以前端负责人的视角审查[我的字段保留与删除表]。按“通过独立渠道核实可疑请求”判断二次确认是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my field retention plan] for secondary verification. Apply this definition — Checking a suspicious request through an independent channel. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　单凭来电信息容易落入仿冒账户陷阱。

Relying on one incoming message invites spoofed-account traps.

[↑ 61.26](#61-26) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="10-08"></a>

### 敏感字段遮蔽 · Sensitive field masking

[61.26　网站安全与隐私 · Protection and privacy](project-61.md#s26)　·　`10.08`

隐藏姓名、证件号等个人信息。<br>
Hiding names, IDs and other personal data.

![敏感字段遮蔽 · Sensitive field masking](figures/10-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站安全与隐私”这一步，用一个小例子说明敏感字段遮蔽。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show sensitive field masking in a small example for protection and privacy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出字段保留与删除表，标出敏感字段遮蔽的依据。原练习是“在共享副本中移除证件号并检查复制文字时能否取回”。写出迁移到网站安全与隐私时必须改动的一个假设。

Use [my inputs] to produce this evidence — field retention plan. Mark an example of sensitive field masking. Compare with the reference exercise “Remove ID numbers from the shared copy and check whether copying the text recovers them”. Which assumption changes for protection and privacy?

**高阶 · Advanced**　请以前端负责人的视角审查[我的字段保留与删除表]。按“隐藏姓名、证件号等个人信息”判断敏感字段遮蔽是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my field retention plan] for sensitive field masking. Apply this definition — Hiding names, IDs and other personal data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　直接转发原文件会泄露个人信息。

Forwarding the original leaks personal information.

[↑ 61.26](#61-26) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-07"></a>

### 最小权限原则 · Least privilege

[61.26　网站安全与隐私 · Protection and privacy](project-61.md#s26)　·　`06.07`

只授予当前任务必需的访问范围。<br>
Granting only the access a task needs.

![最小权限原则 · Least privilege](figures/06-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站安全与隐私”这一步，用一个小例子说明最小权限原则。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show least privilege in a small example for protection and privacy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出字段保留与删除表，标出最小权限原则的依据。原练习是“将每个功能与申请的权限对应，标记可移除项”。写出迁移到网站安全与隐私时必须改动的一个假设。

Use [my inputs] to produce this evidence — field retention plan. Mark an example of least privilege. Compare with the reference exercise “Map each feature to requested permissions and flag unnecessary ones”. Which assumption changes for protection and privacy?

**高阶 · Advanced**　请以前端负责人的视角审查[我的字段保留与删除表]。按“只授予当前任务必需的访问范围”判断最小权限原则是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my field retention plan] for least privilege. Apply this definition — Granting only the access a task needs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　无关权限会让操作失误影响更大范围。

Unneeded access widens the effects of mistakes.

[↑ 61.26](#61-26) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-15"></a>

### 脱敏审查 · Redaction review

[61.26　网站安全与隐私 · Protection and privacy](project-61.md#s26)　·　`08.15`

上传前移除敏感个人信息。<br>
Removing sensitive personal data before upload.

![脱敏审查 · Redaction review](figures/08-15.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站安全与隐私”这一步，用一个小例子说明脱敏审查。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show redaction review in a small example for protection and privacy. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出字段保留与删除表，标出脱敏审查的依据。原练习是“扫描文本替换姓名电话和账号为占位符”。写出迁移到网站安全与隐私时必须改动的一个假设。

Use [my inputs] to produce this evidence — field retention plan. Mark an example of redaction review. Compare with the reference exercise “Scan the text and replace names phones and IDs with placeholders”. Which assumption changes for protection and privacy?

**高阶 · Advanced**　请以前端负责人的视角审查[我的字段保留与删除表]。按“上传前移除敏感个人信息”判断脱敏审查是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my field retention plan] for redaction review. Apply this definition — Removing sensitive personal data before upload. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　敏感信息进入云端可能被日志留存。

Sensitive data in the cloud may persist in logs.

[↑ 61.26](#61-26) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-27"></a>

## 61.27　性能优化 · Performance

**本节交付 · Deliverable**　首屏加载记录与布局位移图 · load trace and shift map

[延迟加载 · Lazy loading](#t61-32) · [最大内容绘制 · LCP](#t61-33) · [累积布局偏移 · CLS](#t61-34) · [时间复杂度 · Time complexity](#06-02) · [防抖 · Debounce](#o16-43) · [节流 · Throttle](#o16-44) · [空间复杂度 · Space complexity](#o16-72) · [推理延迟 · Inference latency](#39-13)

<a id="t61-32"></a>

### 延迟加载 · Lazy loading

[61.27　性能优化 · Performance](project-61.md#s27)　·　`T61.32`

等接近需要时再取资源。<br>
Defer fetching until content is nearly needed.

![延迟加载 · Lazy loading](figures/px-61-32.png)

滚动 → 接近视口 → 取图 · Scroll → Near view → Fetch

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“滚动 → 接近视口 → 取图”演示延迟加载，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show lazy loading with “Scroll → Near view → Fetch”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对性能优化，把“滚动 → 接近视口 → 取图”换成[我的材料]里的例子。保留延迟加载的关键关系，做出首屏加载记录与布局位移图并标一处可能失败的地方。

For performance, adapt “Scroll → Near view → Fetch” to [my material]. Show how lazy loading works in the new case. Produce this evidence — load trace and shift map. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏加载记录与布局位移图]中的延迟加载。已知“首屏关键图通常不宜等待滚动”。区分首屏主图与第十张卡，比较两者推迟请求的代价。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review lazy loading in [my load trace and shift map]. Use this criterion — Do not make essential initial content wait for scrolling. Compare the cost of delaying the hero image and the tenth card. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　首屏关键图通常不宜等待滚动。

Do not make essential initial content wait for scrolling.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-33"></a>

### 最大内容绘制 · LCP

[61.27　性能优化 · Performance](project-61.md#s27)　·　`T61.33`

记录视口内最大合格内容出现的时间。<br>
Time to display the largest eligible visible content.

![最大内容绘制 · LCP](figures/px-61-33.png)

开始 → 主图加载 → 出现 · Start → Hero loads → 2.1 s

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“开始 → 主图加载 → 出现”演示最大内容绘制，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show LCP with “Start → Hero loads → 2.1 s”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对性能优化，把“开始 → 主图加载 → 出现”换成[我的材料]里的例子。保留最大内容绘制的关键关系，做出首屏加载记录与布局位移图并标一处可能失败的地方。

For performance, adapt “Start → Hero loads → 2.1 s” to [my material]. Show how LCP works in the new case. Produce this evidence — load trace and shift map. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏加载记录与布局位移图]中的最大内容绘制。已知“首屏出现速度和操作响应需要分别测”。保持同一设备和网络，对照主图压缩前后的最大内容元素与出现时间。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review LCP in [my load trace and shift map]. Use this criterion — Loading and interaction require separate measures. Hold device and network fixed. Identify and time the largest element before and after compression. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　首屏出现速度和操作响应需要分别测。

Loading and interaction require separate measures.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-34"></a>

### 累积布局偏移 · CLS

[61.27　性能优化 · Performance](project-61.md#s27)　·　`T61.34`

衡量意外布局移动造成的视觉不稳定。<br>
Measure visual instability from unexpected shifts.

![累积布局偏移 · CLS](figures/px-61-34.png)

图未加载 → 按钮下移 → 预留空间 · No image → Shift → Reserve

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“图未加载 → 按钮下移 → 预留空间”演示累积布局偏移，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show CLS with “No image → Shift → Reserve”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对性能优化，把“图未加载 → 按钮下移 → 预留空间”换成[我的材料]里的例子。保留累积布局偏移的关键关系，做出首屏加载记录与布局位移图并标一处可能失败的地方。

For performance, adapt “No image → Shift → Reserve” to [my material]. Show how CLS works in the new case. Produce this evidence — load trace and shift map. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的首屏加载记录与布局位移图]中的累积布局偏移。已知“预留尺寸能减少误点”。让图片晚到两秒，测量按钮在有无尺寸占位时的位置差。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review CLS in [my load trace and shift map]. Use this criterion — Reserved space can reduce misplaced clicks. Delay an image by two seconds and compare button movement with and without reserved space. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　预留尺寸能减少误点。

Reserved space can reduce misplaced clicks.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-02"></a>

### 时间复杂度 · Time complexity

[61.27　性能优化 · Performance](project-61.md#s27)　·　`06.02`

输入规模增长时运行步数的增长趋势。<br>
How operation count grows with input size.

![时间复杂度 · Time complexity](figures/06-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“性能优化”这一步，用一个小例子说明时间复杂度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show time complexity in a small example for performance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首屏加载记录与布局位移图，标出时间复杂度的依据。原练习是“分别统计输入翻倍后两种实现的主要操作次数，解释增长阶”。写出迁移到性能优化时必须改动的一个假设。

Use [my inputs] to produce this evidence — load trace and shift map. Mark an example of time complexity. Compare with the reference exercise “Count dominant operations when input doubles in two implementations and explain the growth order”. Which assumption changes for performance?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏加载记录与布局位移图]。按“输入规模增长时运行步数的增长趋势”判断时间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my load trace and shift map] for time complexity. Apply this definition — How operation count grows with input size. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看常数忽略阶数会在大数据量下误判性能。

Ignoring growth class misjudges performance at scale.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-43"></a>

### 防抖 · Debounce

[61.27　性能优化 · Performance](project-61.md#s27)　·　`o16.43`

等输入暂停再执行。<br>
Run after activity pauses.

![防抖 · Debounce](../06-编程与数据/16-小工具开发/figures/16-43.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「防抖」， 停止输入后再筛选。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Debounce”. Filter after typing pauses. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“性能优化”这一步，用一个小例子说明防抖。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show debounce in a small example for performance. Name a clue I can find in the result.

**中阶 · Intermediate**　把“等输入暂停再执行”用在[我的首屏加载记录与布局位移图]里。给出运用防抖之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my load trace and shift map] — Run after activity pauses. Show before and after versions for debounce. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏加载记录与布局位移图]。按“等输入暂停再执行”判断防抖是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my load trace and shift map] for debounce. Apply this definition — Run after activity pauses. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 合并连续触发。

In the illustrated case — Coalesces bursts.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-44"></a>

### 节流 · Throttle

[61.27　性能优化 · Performance](project-61.md#s27)　·　`o16.44`

限制单位时间调用频率。<br>
Limit invocation rate.

![节流 · Throttle](../06-编程与数据/16-小工具开发/figures/16-44.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「节流」， 限制滚动统计刷新。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Throttle”. Limit scroll updates. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“性能优化”这一步，用一个小例子说明节流。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show throttle in a small example for performance. Name a clue I can find in the result.

**中阶 · Intermediate**　把“限制单位时间调用频率”用在[我的首屏加载记录与布局位移图]里。给出运用节流之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my load trace and shift map] — Limit invocation rate. Show before and after versions for throttle. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏加载记录与布局位移图]。按“限制单位时间调用频率”判断节流是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my load trace and shift map] for throttle. Apply this definition — Limit invocation rate. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 连续滚动仍有反馈。

In the illustrated case — Maintains periodic feedback.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-72"></a>

### 空间复杂度 · Space complexity

[61.27　性能优化 · Performance](project-61.md#s27)　·　`o16.72`

输入变大时内存需求的趋势。<br>
How memory scales with input.

![空间复杂度 · Space complexity](../06-编程与数据/16-小工具开发/figures/16-72.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「空间复杂度」，比较整文件与分块读取。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Space complexity”. Compare whole and chunked reading. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“性能优化”这一步，用一个小例子说明空间复杂度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show space complexity in a small example for performance. Name a clue I can find in the result.

**中阶 · Intermediate**　把“输入变大时内存需求的趋势”用在[我的首屏加载记录与布局位移图]里。给出运用空间复杂度之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my load trace and shift map] — How memory scales with input. Show before and after versions for space complexity. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏加载记录与布局位移图]。按“输入变大时内存需求的趋势”判断空间复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my load trace and shift map] for space complexity. Apply this definition — How memory scales with input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 大文件可能挤占内存。

In the illustrated case — Large files strain memory.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="39-13"></a>

### 推理延迟 · Inference latency

[61.27　性能优化 · Performance](project-61.md#s27)　·　`39.13`

单次请求从输入到输出的耗时。<br>
Time from input to output for one request.

![推理延迟 · Inference latency](figures/39-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“性能优化”这一步，用一个小例子说明推理延迟。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show inference latency in a small example for performance. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出首屏加载记录与布局位移图，标出推理延迟的依据。原练习是“在目标硬件上实测P95延迟”。写出迁移到性能优化时必须改动的一个假设。

Use [my inputs] to produce this evidence — load trace and shift map. Mark an example of inference latency. Compare with the reference exercise “Measure P95 latency on the target hardware”. Which assumption changes for performance?

**高阶 · Advanced**　请以前端负责人的视角审查[我的首屏加载记录与布局位移图]。按“单次请求从输入到输出的耗时”判断推理延迟是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my load trace and shift map] for inference latency. Apply this definition — Time from input to output for one request. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　平均速度达标但尾部请求仍会超时。

Average speed passes while tail requests still time out.

[↑ 61.27](#61-27) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-28"></a>

## 61.28　搜索优化 · Search optimisation

**本节交付 · Deliverable**　旧网址转向表 · redirect map

[规范网址 · Canonical URL](#t61-35) · [永久重定向 · Permanent redirect](#t61-36) · [关键词研究 · Keyword research](#30-09) · [长尾词 · Long-tail keyword](#x32-1a) · [大词 · Head term](#x32-1b)

<a id="t61-35"></a>

### 规范网址 · Canonical URL

[61.28　搜索优化 · Search optimisation](project-61.md#s28)　·　`T61.35`

向搜索引擎指明相似页面的首选网址。<br>
Signal a preferred URL among similar pages.

![规范网址 · Canonical URL](figures/px-61-35.png)

带参数 → 首选提示 → 主页面 · Variant → Canonical → Main

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“带参数 → 首选提示 → 主页面”演示规范网址，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show canonical URL with “Variant → Canonical → Main”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对搜索优化，把“带参数 → 首选提示 → 主页面”换成[我的材料]里的例子。保留规范网址的关键关系，做出旧网址转向表并标一处可能失败的地方。

For search optimisation, adapt “Variant → Canonical → Main” to [my material]. Show how canonical URL works in the new case. Produce this evidence — redirect map. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的旧网址转向表]中的规范网址。已知“规范提示不能替代实际跳转”。比较同页跟踪参数和真正不同的译文，标出哪些网址可以合并。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review canonical URL in [my redirect map]. Use this criterion — A canonical hint does not redirect visitors. Separate tracking variants from genuine translations before choosing preferred URLs. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　规范提示不能替代实际跳转。

A canonical hint does not redirect visitors.

[↑ 61.28](#61-28) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t61-36"></a>

### 永久重定向 · Permanent redirect

[61.28　搜索优化 · Search optimisation](project-61.md#s28)　·　`T61.36`

告诉访问方资源已长期移到另一地址。<br>
Indicate a lasting address change.

![永久重定向 · Permanent redirect](figures/px-61-36.png)

旧入口 → 状态码 → 新入口 · Old → 301 → New

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“旧入口 → 状态码 → 新入口”演示永久重定向，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show permanent redirect with “Old → 301 → New”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对搜索优化，把“旧入口 → 状态码 → 新入口”换成[我的材料]里的例子。保留永久重定向的关键关系，做出旧网址转向表并标一处可能失败的地方。

For search optimisation, adapt “Old → 301 → New” to [my material]. Show how permanent redirect works in the new case. Produce this evidence — redirect map. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的旧网址转向表]中的永久重定向。已知“改版要逐条检查旧书签的去向”。列出旧目录到新目录的映射，检查丢失的深链和多次跳转。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review permanent redirect in [my redirect map]. Use this criterion — Verify old bookmarks after a move. Map old to new paths and check lost detail links and redirect chains. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　改版要逐条检查旧书签的去向。

Verify old bookmarks after a move.

[↑ 61.28](#61-28) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="30-09"></a>

### 关键词研究 · Keyword research

[61.28　搜索优化 · Search optimisation](project-61.md#s28)　·　`30.09`

找出用户实际搜索的词组。<br>
Finding the phrases users actually search.

![关键词研究 · Keyword research](figures/30-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“搜索优化”这一步，用一个小例子说明关键词研究。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show keyword research in a small example for search optimisation. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出旧网址转向表，标出关键词研究的依据。原练习是“导出搜索词报告剔除无关长尾词”。写出迁移到搜索优化时必须改动的一个假设。

Use [my inputs] to produce this evidence — redirect map. Mark an example of keyword research. Compare with the reference exercise “Export the query report and drop irrelevant long-tail terms”. Which assumption changes for search optimisation?

**高阶 · Advanced**　请以前端负责人的视角审查[我的旧网址转向表]。按“找出用户实际搜索的词组”判断关键词研究是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my redirect map] for keyword research. Apply this definition — Finding the phrases users actually search. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　盲目堆词会把流量引向不相关页面。

Blindly adding terms sends traffic to unrelated pages.

[↑ 61.28](#61-28) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x32-1a"></a>

### 长尾词 · Long-tail keyword

[61.28　搜索优化 · Search optimisation](project-61.md#s28)　·　`x32-1a`

搜索量小但意图明确的词。<br>
Low-volume search terms with clear intent.

![长尾词 · Long-tail keyword](figures/x32-1a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以搜索优化为例，用两句话对比“长尾词 / 大词”。哪一处体现长尾词？

Publish a bilingual prompt catalogue. Contrast “Long-tail keyword / Head term” in search optimisation in two sentences. Point to long-tail keyword.

**中阶 · Intermediate**　为搜索优化做一份旧网址转向表。把[我的材料]按“长尾词 / 大词”分列，标出需要同时考虑两者的地方。

Produce this evidence for search optimisation — redirect map. Sort [my material] under “Long-tail keyword / Head term”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧网址转向表]。如果把“长尾词 / 大词”混用，哪项判断会变？用一个边界例、一项可观察证据解释长尾词的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my redirect map]. Which decision changes if “Long-tail keyword / Head term” are confused? Give a borderline case, an observable test for long-tail keyword and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长尾词 / 大词。总搜索量和具体购买意图不能互相替代。

Long-tail keyword / Head term. Search volume alone does not establish purchase intent.

[↑ 61.28](#61-28) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x32-1b"></a>

### 大词 · Head term

[61.28　搜索优化 · Search optimisation](project-61.md#s28)　·　`x32-1b`

搜索量大但竞争激烈的通用词。<br>
High-volume generic terms with heavy competition.

![大词 · Head term](figures/x32-1b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以搜索优化为例，用两句话对比“大词 / 长尾词”。哪一处体现大词？

Publish a bilingual prompt catalogue. Contrast “Head term / Long-tail keyword” in search optimisation in two sentences. Point to head term.

**中阶 · Intermediate**　为搜索优化做一份旧网址转向表。把[我的材料]按“大词 / 长尾词”分列，标出需要同时考虑两者的地方。

Produce this evidence for search optimisation — redirect map. Sort [my material] under “Head term / Long-tail keyword”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的旧网址转向表]。如果把“大词 / 长尾词”混用，哪项判断会变？用一个边界例、一项可观察证据解释大词的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my redirect map]. Which decision changes if “Head term / Long-tail keyword” are confused? Give a borderline case, an observable test for head term and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　大词 / 长尾词。总搜索量和具体购买意图不能互相替代。

Head term / Long-tail keyword. Search volume alone does not establish purchase intent.

[↑ 61.28](#61-28) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-29"></a>

## 61.29　网站测试与无障碍 · Testing and accessibility

**本节交付 · Deliverable**　纯键盘走查日志 · keyboard walkthrough

[任务完成率 · Task success rate](#37-13) · [标注尺寸 · Dimension annotation](#37-14) · [图表转述 · Chart transcription](#56-02) · [声响标注 · Sound cue labeling](#56-03) · [口述影像 · Audio description](#56-04) · [焦点顺序 · Focus order](#56-05) · [朗读断句 · Reader phrasing](#56-06) · [短句改写 · Short sentence rewrite](#56-09) · [验收测试 · Acceptance testing](#o16-10) · [边界值分析 · Boundary value analysis](#o16-18) · [无障碍访问 · Accessibility](#o16-20) · [测试用例 · Test case](#o16-27) · [焦点指示器 · Focus indicator](#o16-38) · [单元测试 · Unit test](#o16-66) · [集成测试 · Integration test](#o16-67) · [端到端测试 · End-to-end test](#o16-68) · [测试替身 · Test double](#o16-69) · [最小可复现示例 · Minimal reproducible example · MRE](#o17-6) · [回归测试 · Regression testing](#o17-9)

<a id="37-13"></a>

### 任务完成率 · Task success rate

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`37.13`

受试者在规定时间内正确完成任务的比例。<br>
Share of participants who complete the task correctly within time.

![任务完成率 · Task success rate](figures/37-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明任务完成率。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show task success rate in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出任务完成率的依据。原练习是“让十位新用户独立完成预约并记录卡点”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of task success rate. Compare with the reference exercise “Have ten new users book independently and log where they stall”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“受试者在规定时间内正确完成任务的比例”判断任务完成率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for task success rate. Apply this definition — Share of participants who complete the task correctly within time. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看美观评分会忽略真正阻碍使用的步骤。

Judging aesthetics alone ignores steps that actually block use.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="37-14"></a>

### 标注尺寸 · Dimension annotation

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`37.14`

在设计稿上标明间距与字号数值。<br>
Mark spacing and font size values directly on the design file.

![标注尺寸 · Dimension annotation](figures/37-14.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明标注尺寸。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show dimension annotation in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出标注尺寸的依据。原练习是“在切图旁写明十六像素边距”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of dimension annotation. Compare with the reference exercise “Write sixteen pixel margin beside the exported asset”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“在设计稿上标明间距与字号数值”判断标注尺寸是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for dimension annotation. Apply this definition — Mark spacing and font size values directly on the design file. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口头描述间距会导致开发反复返工。

Verbal spacing descriptions cause repeated rework.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-02"></a>

### 图表转述 · Chart transcription

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.02`

把图表数据改写成文字。<br>
Rewriting chart data as text.

![图表转述 · Chart transcription](figures/56-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明图表转述。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show chart transcription in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出图表转述的依据。原练习是“列出标题、坐标轴和关键数值”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of chart transcription. Compare with the reference exercise “List the title, axes, and key values”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“把图表数据改写成文字”判断图表转述是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for chart transcription. Apply this definition — Rewriting chart data as text. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看图形会漏掉趋势与异常。

Reading only the graphic misses trends and outliers.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-03"></a>

### 声响标注 · Sound cue labeling

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.03`

在字幕里写出非语言声音。<br>
Writing non-speech sounds into captions.

![声响标注 · Sound cue labeling](figures/56-03.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明声响标注。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show sound cue labeling in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出声响标注的依据。原练习是“把门铃声标成“门铃响””。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of sound cue labeling. Compare with the reference exercise “Label the doorbell as “doorbell rings””. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“在字幕里写出非语言声音”判断声响标注是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for sound cue labeling. Apply this definition — Writing non-speech sounds into captions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　听障观众无法从画面得知来源。

Deaf viewers cannot infer the source from visuals alone.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-04"></a>

### 口述影像 · Audio description

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.04`

为视频补说画面动作。<br>
Narrating visual actions in video.

![口述影像 · Audio description](figures/56-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明口述影像。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show audio description in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出口述影像的依据。原练习是“找到不遮挡对白的空隙，描述能看见的动作”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of audio description. Compare with the reference exercise “Use a gap in dialogue to describe a visible action”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“为视频补说画面动作”判断口述影像是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for audio description. Apply this definition — Narrating visual actions in video. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先讲影响剧情的可见信息，避免替观众猜测人物想法。

Prioritizing visible plot details avoids interpreting a character’s thoughts for the audience.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-05"></a>

### 焦点顺序 · Focus order

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.05`

键盘 Tab 键的访问次序。<br>
The sequence reached by pressing Tab.

![焦点顺序 · Focus order](figures/56-05.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明焦点顺序。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show focus order in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出焦点顺序的依据。原练习是“调整按钮 DOM 顺序使 Tab 合理”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of focus order. Compare with the reference exercise “Reorder buttons so Tab follows the layout”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“键盘 Tab 键的访问次序”判断焦点顺序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for focus order. Apply this definition — The sequence reached by pressing Tab. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳错焦点会让表单难以完成。

Wrong focus jumps make forms hard to finish.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-06"></a>

### 朗读断句 · Reader phrasing

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.06`

屏幕阅读器如何停顿与分组。<br>
How a screen reader pauses and groups content.

![朗读断句 · Reader phrasing](figures/56-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明朗读断句。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show reader phrasing in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出朗读断句的依据。原练习是“实际试听地址中的地名、门牌和邮编如何分组”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of reader phrasing. Compare with the reference exercise “Listen to how a reader groups the place, building number and postal code”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“屏幕阅读器如何停顿与分组”判断朗读断句是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for reader phrasing. Apply this definition — How a screen reader pauses and groups content. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　整段连读会混淆数字与文字。

Continuous reading blurs numbers and words.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="56-09"></a>

### 短句改写 · Short sentence rewrite

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`56.09`

把长句拆成简单句。<br>
Breaking long sentences into simple ones.

![短句改写 · Short sentence rewrite](figures/56-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明短句改写。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show short sentence rewrite in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出纯键盘走查日志，标出短句改写的依据。原练习是“把复合从句改成两个短句”。写出迁移到网站测试与无障碍时必须改动的一个假设。

Use [my inputs] to produce this evidence — keyboard walkthrough. Mark an example of short sentence rewrite. Compare with the reference exercise “Turn the compound clause into two short sentences”. Which assumption changes for testing and accessibility?

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“把长句拆成简单句”判断短句改写是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for short sentence rewrite. Apply this definition — Breaking long sentences into simple ones. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　长句增加工作记忆负担。

Long sentences overload working memory.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-10"></a>

### 验收测试 · Acceptance testing

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.10`

按事先定义的用户需求检验交付结果。<br>
Check delivered behavior against agreed needs.

![验收测试 · Acceptance testing](../06-编程与数据/16-小工具开发/figures/16-10.png)

图例练习 · Illustration exercise<br>
离线分组器。名单按行输入，依序循环分到两组，允许重名，不联网，不持久化。 列三组验收用例。含重名、空白和连续修改，核对总人数守恒。<br>
Offline group maker. Names by line, alternating into two groups. Allow duplicates. Offline, no persistence. Draft three acceptance cases. Cover duplicates, blanks and edits. Check total preservation.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明验收测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show acceptance testing in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按事先定义的用户需求检验交付结果”用在[我的纯键盘走查日志]里。给出运用验收测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Check delivered behavior against agreed needs. Show before and after versions for acceptance testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“按事先定义的用户需求检验交付结果”判断验收测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for acceptance testing. Apply this definition — Check delivered behavior against agreed needs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 人数相加可发现漏行但无法验证顺序。可重复的输入让回归检查有基准。

In the illustrated case — Totals detect omissions but not order. Repeatable inputs provide a regression baseline.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-18"></a>

### 边界值分析 · Boundary value analysis

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.18`

在规则切换点及其两侧选取测试输入。<br>
Test at a transition and on either side.

![边界值分析 · Boundary value analysis](../06-编程与数据/16-小工具开发/figures/16-18.png)

图例练习 · Illustration exercise<br>
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。 写换算函数。用59、60、61验证商和余数。<br>
Duration converter. Convert nonnegative whole minutes into hours and remainder on device. Write the conversion. Check quotient and remainder at 59, 60 and 61.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明边界值分析。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show boundary value analysis in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在规则切换点及其两侧选取测试输入”用在[我的纯键盘走查日志]里。给出运用边界值分析之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Test at a transition and on either side. Show before and after versions for boundary value analysis. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“在规则切换点及其两侧选取测试输入”判断边界值分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for boundary value analysis. Apply this definition — Test at a transition and on either side. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 整点容易出现60分钟余数。示例是规格的一部分。

In the illustrated case — Hour boundaries expose incorrect remainders. Examples help define the contract.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-20"></a>

### 无障碍访问 · Accessibility

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.20`

让不同能力和交互方式的用户都能完成任务。<br>
Support people with different abilities and input methods.

![无障碍访问 · Accessibility](../06-编程与数据/16-小工具开发/figures/16-20.png)

图例练习 · Illustration exercise<br>
时长换算器。将非负整数分钟转成小时和余下分钟，纯前端。 设计键盘操作。关联输入标签和错误文本，检查焦点与结果通知。<br>
Duration converter. Convert nonnegative whole minutes into hours and remainder on device. Design keyboard use. Link labels and errors. Check focus and result announcements.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明无障碍访问。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show accessibility in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“让不同能力和交互方式的用户都能完成任务”用在[我的纯键盘走查日志]里。给出运用无障碍访问之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Support people with different abilities and input methods. Show before and after versions for accessibility. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“让不同能力和交互方式的用户都能完成任务”判断无障碍访问是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for accessibility. Apply this definition — Support people with different abilities and input methods. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只靠红色无法说明错误原因。示例是规格的一部分。

In the illustrated case — Color alone cannot explain failure. Examples help define the contract.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-27"></a>

### 测试用例 · Test case

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.27`

一组前提、操作、输入和预期结果。<br>
A set of conditions, actions, inputs and expected results.

![测试用例 · Test case](../06-编程与数据/16-小工具开发/figures/16-27.png)

图例练习 · Illustration exercise<br>
做一个离线网页分组器。逐行输入姓名，忽略空行，按顺序轮流分到两组，同名保留。 列三个功能测试。覆盖全空、奇数行和同名，分别列输入输出。<br>
Build an offline web grouper. Take one name per line, skip blanks and alternate between two groups. Keep duplicates. List three functional tests. Cover all blanks, odd counts and duplicates with expected outputs.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明测试用例。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show test case in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“一组前提、操作、输入和预期结果”用在[我的纯键盘走查日志]里。给出运用测试用例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — A set of conditions, actions, inputs and expected results. Show before and after versions for test case. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“一组前提、操作、输入和预期结果”判断测试用例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for test case. Apply this definition — A set of conditions, actions, inputs and expected results. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 只有明确预期才能判断行为有没有变。

In the illustrated case — Explicit expectations expose changed behavior.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-38"></a>

### 焦点指示器 · Focus indicator

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.38`

显示键盘当前所在。<br>
Visible keyboard position.

![焦点指示器 · Focus indicator](../06-编程与数据/16-小工具开发/figures/16-38.png)

图例练习 · Illustration exercise<br>
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点指示器」， 标出按钮外框。展示关键一步和预期结果。<br>
Build a local to-do list in vanilla HTML and JS with add, complete and filter. Focus on “Focus indicator”. Outline focused buttons. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明焦点指示器。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show focus indicator in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“显示键盘当前所在”用在[我的纯键盘走查日志]里。给出运用焦点指示器之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Visible keyboard position. Show before and after versions for focus indicator. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“显示键盘当前所在”判断焦点指示器是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for focus indicator. Apply this definition — Visible keyboard position. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 方便定位。

In the illustrated case — Makes navigation visible.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-66"></a>

### 单元测试 · Unit test

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.66`

独立验证小模块。<br>
Test of one component.

![单元测试 · Unit test](../06-编程与数据/16-小工具开发/figures/16-66.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「单元测试」，单测结果选择逻辑。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Unit test”. Isolate result-selection logic. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明单元测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show unit test in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“独立验证小模块”用在[我的纯键盘走查日志]里。给出运用单元测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Test of one component. Show before and after versions for unit test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“独立验证小模块”判断单元测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for unit test. Apply this definition — Test of one component. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 失败容易定位。

In the illustrated case — Localizes faults.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-67"></a>

### 集成测试 · Integration test

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.67`

验证多个部件协作。<br>
Check component interaction.

![集成测试 · Integration test](../06-编程与数据/16-小工具开发/figures/16-67.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「集成测试」，联测选择与预览。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Integration test”. Test picker with preview. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明集成测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show integration test in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“验证多个部件协作”用在[我的纯键盘走查日志]里。给出运用集成测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Check component interaction. Show before and after versions for integration test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“验证多个部件协作”判断集成测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for integration test. Apply this definition — Check component interaction. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 接口处容易错配。

In the illustrated case — Interfaces can disagree.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-68"></a>

### 端到端测试 · End-to-end test

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.68`

从用户操作到最终结果。<br>
Full user journey test.

![端到端测试 · End-to-end test](../06-编程与数据/16-小工具开发/figures/16-68.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「端到端测试」，验证最后显示文件名。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “End-to-end test”. Check last visible filename. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明端到端测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show end-to-end test in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“从用户操作到最终结果”用在[我的纯键盘走查日志]里。给出运用端到端测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Full user journey test. Show before and after versions for end-to-end test. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“从用户操作到最终结果”判断端到端测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for end-to-end test. Apply this definition — Full user journey test. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 内部通过仍可能显示错。

In the illustrated case — Internal success can misrender.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o16-69"></a>

### 测试替身 · Test double

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o16.69`

在测试中代替真实依赖。<br>
Substitute for a dependency.

![测试替身 · Test double](../06-编程与数据/16-小工具开发/figures/16-69.png)

图例练习 · Illustration exercise<br>
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。 围绕「测试替身」，用可控读取器。展示关键一步和预期结果。<br>
Build a local CSV preview. Two sample files are selected and the second read finishes first. Focus on “Test double”. Use a controllable reader. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明测试替身。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show test double in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“在测试中代替真实依赖”用在[我的纯键盘走查日志]里。给出运用测试替身之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Substitute for a dependency. Show before and after versions for test double. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“在测试中代替真实依赖”判断测试替身是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for test double. Apply this definition — Substitute for a dependency. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 稳定重现时序。

In the illustrated case — Makes timing repeatable.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-6"></a>

### 最小可复现示例 · Minimal reproducible example · MRE

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o17.6`

仍能稳定触发同一问题的精简样例。<br>
A reduced example that still triggers the issue.

![最小可复现示例 · Minimal reproducible example · MRE](../06-编程与数据/17-报错排查/figures/17-06.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 设计两轮测试。先只换分隔符，再只换字段顺序。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Design two test rounds. Vary delimiter then order separately.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明最小可复现示例。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show minimal reproducible example · MRE in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“仍能稳定触发同一问题的精简样例”用在[我的纯键盘走查日志]里。给出运用最小可复现示例之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — A reduced example that still triggers the issue. Show before and after versions for minimal reproducible example · MRE. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“仍能稳定触发同一问题的精简样例”判断最小可复现示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for minimal reproducible example · MRE. Apply this definition — A reduced example that still triggers the issue. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 原例同时改变了两个因素。日期解析成功也可能写错月份。

In the illustrated case — The original changes two variables. Parsing may silently swap month and day.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-9"></a>

### 回归测试 · Regression testing

[61.29　网站测试与无障碍 · Testing and accessibility](project-61.md#s29)　·　`o17.9`

改动后复查已有行为是否仍然正确。<br>
Recheck existing behavior after a change.

![回归测试 · Regression testing](../06-编程与数据/17-报错排查/figures/17-09.png)

图例练习 · Illustration exercise<br>
日期解析问题。本地示例约定输入年-月-日，2026-04-07可读， 07/04/2026报格式错误。 覆盖闰年和非法日期。用2024与2025年2月29日区分格式和日历合法性。<br>
Date parsing issue. Local parser expects YYYY-MM-DD. 2026-04-07 works, 07/04/2026 fails. Cover leap and invalid dates. Compare February 29 in 2024 and 2025 for shape versus validity.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站测试与无障碍”这一步，用一个小例子说明回归测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show regression testing in a small example for testing and accessibility. Name a clue I can find in the result.

**中阶 · Intermediate**　把“改动后复查已有行为是否仍然正确”用在[我的纯键盘走查日志]里。给出运用回归测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my keyboard walkthrough] — Recheck existing behavior after a change. Show before and after versions for regression testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的纯键盘走查日志]。按“改动后复查已有行为是否仍然正确”判断回归测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my keyboard walkthrough] for regression testing. Apply this definition — Recheck existing behavior after a change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 格式匹配不代表日期存在。日期解析成功也可能写错月份。

In the illustrated case — A valid pattern may be an impossible date. Parsing may silently swap month and day.

[↑ 61.29](#61-29) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-30"></a>

## 61.30　数据分析 · Site analytics

**本节交付 · Deliverable**　搜索到复制的事件表 · search to copy event log

[指标口径 · Metric definition](#38-01) · [事件埋点 · Event tracking](#38-02) · [埋点方案 · Tracking plan](#x38-2a) · [埋点实现 · Instrumentation implementation](#x38-2b) · [同期群 · Cohort](#38-07) · [样本量 · Sample size](#38-09) · [混杂变量 · Confounding variable](#38-10) · [流失漏斗 · Churn funnel](#05-15) · [留存率 · Retention rate](#o13-16) · [行为指标 · Behavioral metric](#o13-25) · [激活事件 · Activation event](#o13-29) · [同期群 · Cohort](#o13-30) · [护栏指标 · Guardrail metric](#o13-31) · [任务成功率 · Task success rate](#o13-54)

<a id="38-01"></a>

### 指标口径 · Metric definition

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`38.01`

同一指标在各部门的统一定义与计算规则。<br>
The shared definition and calculation rule for a metric across teams.

![指标口径 · Metric definition](figures/38-01.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明指标口径。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show metric definition in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出指标口径的依据。原练习是“把每个指标的分子分母和过滤条件写进指标字典”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of metric definition. Compare with the reference exercise “Document numerator, denominator, and filters in a metric dictionary”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“同一指标在各部门的统一定义与计算规则”判断指标口径是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for metric definition. Apply this definition — The shared definition and calculation rule for a metric across teams. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　口径不一致会让同一数字在不同报表里互相矛盾。

Inconsistent definitions make the same number disagree across reports.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-02"></a>

### 事件埋点 · Event tracking

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`38.02`

记录用户行为的数据采集点设计。<br>
Design of data capture points for user behavior.

![事件埋点 · Event tracking](figures/38-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明事件埋点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show event tracking in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出事件埋点的依据。原练习是“为关键转化动作定义事件名、参数和触发时机”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of event tracking. Compare with the reference exercise “Define event names, parameters, and trigger timing for key actions”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“记录用户行为的数据采集点设计”判断事件埋点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for event tracking. Apply this definition — Design of data capture points for user behavior. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　漏埋或错埋会让后续分析缺少必要字段。

Missing or wrong events leave later analysis without needed fields.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-2a"></a>

### 埋点方案 · Tracking plan

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`x38-2a`

事前约定要采集哪些事件及属性。<br>
Predefined specification of events and properties to collect.

![埋点方案 · Tracking plan](figures/x38-2a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据分析为例，用两句话对比“埋点方案 / 埋点实现”。哪一处体现埋点方案？

Publish a bilingual prompt catalogue. Contrast “Tracking plan / Instrumentation implementation” in site analytics in two sentences. Point to tracking plan.

**中阶 · Intermediate**　为数据分析做一份搜索到复制的事件表。把[我的材料]按“埋点方案 / 埋点实现”分列，标出需要同时考虑两者的地方。

Produce this evidence for site analytics — search to copy event log. Sort [my material] under “Tracking plan / Instrumentation implementation”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的搜索到复制的事件表]。如果把“埋点方案 / 埋点实现”混用，哪项判断会变？用一个边界例、一项可观察证据解释埋点方案的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log]. Which decision changes if “Tracking plan / Instrumentation implementation” are confused? Give a borderline case, an observable test for tracking plan and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　埋点方案 / 埋点实现。计划中的字段可能没有被正确记录。

Tracking plan / Instrumentation implementation. Planned fields can be missing in recorded events.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x38-2b"></a>

### 埋点实现 · Instrumentation implementation

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`x38-2b`

在代码或工具中实际写入采集逻辑。<br>
Actual coding or configuration that emits the events.

![埋点实现 · Instrumentation implementation](figures/x38-2b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以数据分析为例，用两句话对比“埋点实现 / 埋点方案”。哪一处体现埋点实现？

Publish a bilingual prompt catalogue. Contrast “Instrumentation implementation / Tracking plan” in site analytics in two sentences. Point to instrumentation implementation.

**中阶 · Intermediate**　为数据分析做一份搜索到复制的事件表。把[我的材料]按“埋点实现 / 埋点方案”分列，标出需要同时考虑两者的地方。

Produce this evidence for site analytics — search to copy event log. Sort [my material] under “Instrumentation implementation / Tracking plan”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的搜索到复制的事件表]。如果把“埋点实现 / 埋点方案”混用，哪项判断会变？用一个边界例、一项可观察证据解释埋点实现的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log]. Which decision changes if “Instrumentation implementation / Tracking plan” are confused? Give a borderline case, an observable test for instrumentation implementation and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　埋点实现 / 埋点方案。计划中的字段可能没有被正确记录。

Instrumentation implementation / Tracking plan. Planned fields can be missing in recorded events.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-07"></a>

### 同期群 · Cohort

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`38.07`

按首次行为时间划分的用户分组。<br>
Users grouped by their first-action timestamp.

![同期群 · Cohort](figures/38-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明同期群。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show cohort in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出同期群的依据。原练习是“按注册月份分组再追踪各期留存曲线”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of cohort. Compare with the reference exercise “Group by signup month and track retention curves per cohort”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“按首次行为时间划分的用户分组”判断同期群是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for cohort. Apply this definition — Users grouped by their first-action timestamp. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　混在一起看平均留存会掩盖不同时期的真实差异。

Blended average retention hides true differences between periods.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-09"></a>

### 样本量 · Sample size

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`38.09`

检测特定效应所需的最小观测数。<br>
Minimum observations needed to detect a given effect.

![样本量 · Sample size](figures/38-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明样本量。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show sample size in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出样本量的依据。原练习是“列出基线、最小可检测差异、显著性水平和功效，核对分组方式”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of sample size. Compare with the reference exercise “List baseline, minimum detectable effect, significance level and power, then check the allocation scheme”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“检测特定效应所需的最小观测数”判断样本量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for sample size. Apply this definition — Minimum observations needed to detect a given effect. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略功效或相关的观测单位会低估所需数据量。

Ignoring power or correlated observations can understate sample needs.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="38-10"></a>

### 混杂变量 · Confounding variable

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`38.10`

同时影响处理组和结果的外部因素。<br>
An external factor affecting both treatment and outcome.

![混杂变量 · Confounding variable](figures/38-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明混杂变量。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show confounding variable in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出混杂变量的依据。原练习是“在设计阶段识别并控制可能的混杂因素”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of confounding variable. Compare with the reference exercise “Identify and control potential confounders during design”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“同时影响处理组和结果的外部因素”判断混杂变量是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for confounding variable. Apply this definition — An external factor affecting both treatment and outcome. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　忽略混杂会把相关性错误当作因果。

Ignoring confounders mistakes correlation for causation.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-15"></a>

### 流失漏斗 · Churn funnel

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`05.15`

用户从注册到放弃各环节的流失比例。<br>
Drop-off rates at each step from signup to abandonment.

![流失漏斗 · Churn funnel](figures/05-15.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明流失漏斗。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show churn funnel in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出搜索到复制的事件表，标出流失漏斗的依据。原练习是“对同一批注册用户按激活、首次使用和再次使用逐步统计人数”。写出迁移到数据分析时必须改动的一个假设。

Use [my inputs] to produce this evidence — search to copy event log. Mark an example of churn funnel. Compare with the reference exercise “Count activation, first use and repeat use for the same signup cohort”. Which assumption changes for site analytics?

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“用户从注册到放弃各环节的流失比例”判断流失漏斗是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for churn funnel. Apply this definition — Drop-off rates at each step from signup to abandonment. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看总数找不到哪个环节在漏人。

Total-only views hide where users leak.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-16"></a>

### 留存率 · Retention rate

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.16`

原有用户在后续指定时段仍活跃的比例。<br>
Share of an original cohort active in a later window.

![留存率 · Retention rate](../05-生意与产品/13-需求验证/figures/13-16.png)

图例练习 · Illustration exercise<br>
原任务 我想做社区旧书交换服务。只有一个周末、一张登记表和一位志愿者， 想先决定要不要开发小程序。 参考片段 即使首次顺利完成三对交换，也可先复办一次观察复参与，再讨论开发。 按以下新条件处理 若第二次全是新面孔，原先的判断要改哪一条？ 撤回留存推断，定义哪些旧用户有机会再次参加。<br>
Original task — I have one weekend, one volunteer and a form to test a neighborhood book exchange. I'm deciding whether to build an app. Reference — Three completed swaps might justify a second event before any software investment. Apply this change — What if everyone at event two is new? Withdraw retention claims and define who could return.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明留存率。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show retention rate in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“原有用户在后续指定时段仍活跃的比例”用在[我的搜索到复制的事件表]里。给出运用留存率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — Share of an original cohort active in a later window. Show before and after versions for retention rate. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“原有用户在后续指定时段仍活跃的比例”判断留存率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for retention rate. Apply this definition — Share of an original cohort active in a later window. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 新人多说明还有人进来。旧人没有再换的机会时，缺席无法区分暂时无需求和体验不佳。

In the illustrated case — Newcomers indicate acquisition. Without another opportunity to swap, absence cannot distinguish no current need from a poor experience.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-25"></a>

### 行为指标 · Behavioral metric

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.25`

记录实际行动的数量、比例或时长。<br>
Count, share or duration of observable behavior.

![行为指标 · Behavioral metric](../05-生意与产品/13-需求验证/figures/13-25.png)

图例练习 · Illustration exercise<br>
模拟一周社区借工具试点。邀请30户，12户登记，5户预约，3户取走， 每户只计一次。选能观察的需求信号。用实际取走户数除以受邀户数，写出结果。<br>
One-week tool lending pilot. Of 30 households invited, 12 registered, 5 booked and 3 collected. Count each household once. Choose an observable demand signal. Compute collections per invited household.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明行为指标。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show behavioral metric in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“记录实际行动的数量、比例或时长”用在[我的搜索到复制的事件表]里。给出运用行为指标之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — Count, share or duration of observable behavior. Show before and after versions for behavioral metric. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“记录实际行动的数量、比例或时长”判断行为指标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for behavioral metric. Apply this definition — Count, share or duration of observable behavior. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 登记比到场付出的成本低。

In the illustrated case — Signing up demands less effort than showing up.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-29"></a>

### 激活事件 · Activation event

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.29`

首次实际获得核心价值的可观察动作。<br>
An observable first experience of core value.

![激活事件 · Activation event](../05-生意与产品/13-需求验证/figures/13-29.png)

图例练习 · Illustration exercise<br>
模拟一周社区借工具试点。邀请30户，12户登记，5户预约，3户取走， 每户只计一次。定义首次使用信号。区分取走与完成修理，补一句确认问题。<br>
One-week tool lending pilot. Of 30 households invited, 12 registered, 5 booked and 3 collected. Count each household once. Define first use. Distinguish pickup from a completed repair with a follow-up.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明激活事件。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show activation event in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“首次实际获得核心价值的可观察动作”用在[我的搜索到复制的事件表]里。给出运用激活事件之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — An observable first experience of core value. Show before and after versions for activation event. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“首次实际获得核心价值的可观察动作”判断激活事件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for activation event. Apply this definition — An observable first experience of core value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 拿到工具仍可能没解决问题。

In the illustrated case — Possession may leave the need unmet.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-30"></a>

### 同期群 · Cohort

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.30`

按相同起点归在一起的一组对象。<br>
A group sharing a starting event or period.

![同期群 · Cohort](../05-生意与产品/13-需求验证/figures/13-30.png)

图例练习 · Illustration exercise<br>
模拟一周社区借工具试点。邀请30户，12户登记，5户预约，3户取走， 每户只计一次。建立首周登记组。固定12户，设计下一周回访表。<br>
One-week tool lending pilot. Of 30 households invited, 12 registered, 5 booked and 3 collected. Count each household once. Create a first-week registration cohort. Fix the twelve registrants and design next week’s check.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明同期群。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show cohort in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按相同起点归在一起的一组对象”用在[我的搜索到复制的事件表]里。给出运用同期群之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — A group sharing a starting event or period. Show before and after versions for cohort. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“按相同起点归在一起的一组对象”判断同期群是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for cohort. Apply this definition — A group sharing a starting event or period. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 混入新户会掩盖原组流失。

In the illustrated case — New arrivals can hide attrition in the original group.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-31"></a>

### 护栏指标 · Guardrail metric

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.31`

主指标提高时仍需守住的其他表现。<br>
A measure monitored for harm while optimizing a target.

![护栏指标 · Guardrail metric](../05-生意与产品/13-需求验证/figures/13-31.png)

图例练习 · Illustration exercise<br>
模拟一周社区借工具试点。邀请30户，12户登记，5户预约，3户取走， 每户只计一次。为取用量设保护指标。同时记录逾期未还数和可借库存。<br>
One-week tool lending pilot. Of 30 households invited, 12 registered, 5 booked and 3 collected. Count each household once. Protect against a pickup trade-off. Track overdue loans and available stock.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明护栏指标。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show guardrail metric in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“主指标提高时仍需守住的其他表现”用在[我的搜索到复制的事件表]里。给出运用护栏指标之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — A measure monitored for harm while optimizing a target. Show before and after versions for guardrail metric. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“主指标提高时仍需守住的其他表现”判断护栏指标是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for guardrail metric. Apply this definition — A measure monitored for harm while optimizing a target. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 取用增加也可能挤压后来者机会。

In the illustrated case — More pickups may reduce access for later users.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o13-54"></a>

### 任务成功率 · Task success rate

[61.30　数据分析 · Site analytics](project-61.md#s30)　·　`o13.54`

尝试后完成的比例。<br>
Completions among attempts.

![任务成功率 · Task success rate](../05-生意与产品/13-需求验证/figures/13-54.png)

图例练习 · Illustration exercise<br>
首周80户看见入口，24预约、18到场、15完成，次周其中6户复用， 一户一计。围绕「任务成功率」，核实到场是否都尝试。展示关键一步和预期结果。<br>
Week one 80 households see the offer, 24 book, 18 attend, 15 complete and 6 of those repeat in week two. Focus on “Task success rate”. Confirm all arrivals attempted. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“数据分析”这一步，用一个小例子说明任务成功率。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show task success rate in a small example for site analytics. Name a clue I can find in the result.

**中阶 · Intermediate**　把“尝试后完成的比例”用在[我的搜索到复制的事件表]里。给出运用任务成功率之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my search to copy event log] — Completions among attempts. Show before and after versions for task success rate. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的搜索到复制的事件表]。按“尝试后完成的比例”判断任务成功率是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my search to copy event log] for task success rate. Apply this definition — Completions among attempts. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 未尝试影响分母。

In the illustrated case — Non-attempts change the base.

[↑ 61.30](#61-30) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-31"></a>

## 61.31　维护、备份与恢复 · Maintenance and recovery

**本节交付 · Deliverable**　恢复计时单 · timed restore

[告警阈值 · Alert threshold](#40-05) · [事后复盘 · Post-incident review](#40-07) · [恢复演练 · Recovery drill](#40-08) · [恢复点目标 · Recovery point objective](#x40-1a) · [恢复时间目标 · Recovery time objective](#x40-1b) · [快照 · Snapshot](#t86-02) · [增量备份 · Incremental backup](#t86-03) · [恢复验证 · Restore verification](#t86-04) · [日志级别 · Log level](#o17-61) · [结构化日志 · Structured logging](#o17-62)

<a id="40-05"></a>

### 告警阈值 · Alert threshold

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`40.05`

触发通知的指标临界值。<br>
The metric boundary that triggers a notification.

![告警阈值 · Alert threshold](figures/40-05.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“维护、备份与恢复”这一步，用一个小例子说明告警阈值。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show alert threshold in a small example for maintenance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出恢复计时单，标出告警阈值的依据。原练习是“按业务影响而非机器数量设定阈值”。写出迁移到维护、备份与恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — timed restore. Mark an example of alert threshold. Compare with the reference exercise “Set thresholds by business impact rather than machine count”. Which assumption changes for maintenance and recovery?

**高阶 · Advanced**　请以前端负责人的视角审查[我的恢复计时单]。按“触发通知的指标临界值”判断告警阈值是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore] for alert threshold. Apply this definition — The metric boundary that triggers a notification. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看CPU会漏掉慢查询造成的用户卡顿。

Watching only CPU misses user lag caused by slow queries.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-07"></a>

### 事后复盘 · Post-incident review

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`40.07`

事故结束后分析原因与改进措施。<br>
Analyzing causes and improvements after an incident ends.

![事后复盘 · Post-incident review](figures/40-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“维护、备份与恢复”这一步，用一个小例子说明事后复盘。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show post-incident review in a small example for maintenance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出恢复计时单，标出事后复盘的依据。原练习是“让当事工程师陈述时间线再讨论对策”。写出迁移到维护、备份与恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — timed restore. Mark an example of post-incident review. Compare with the reference exercise “Have the involved engineer present the timeline before discussing actions”. Which assumption changes for maintenance and recovery?

**高阶 · Advanced**　请以前端负责人的视角审查[我的恢复计时单]。按“事故结束后分析原因与改进措施”判断事后复盘是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore] for post-incident review. Apply this definition — Analyzing causes and improvements after an incident ends. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　先追责会让关键细节在复盘中被隐瞒。

Assigning blame first hides critical details during review.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="40-08"></a>

### 恢复演练 · Recovery drill

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`40.08`

定期验证备份能否真正还原的过程。<br>
Periodically verifying that backups can actually be restored.

![恢复演练 · Recovery drill](figures/40-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“维护、备份与恢复”这一步，用一个小例子说明恢复演练。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show recovery drill in a small example for maintenance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出恢复计时单，标出恢复演练的依据。原练习是“根据隔离测试环境的还原记录核对完整性与耗时”。写出迁移到维护、备份与恢复时必须改动的一个假设。

Use [my inputs] to produce this evidence — timed restore. Mark an example of recovery drill. Compare with the reference exercise “Review integrity and elapsed time in an isolated test restore log”. Which assumption changes for maintenance and recovery?

**高阶 · Advanced**　请以前端负责人的视角审查[我的恢复计时单]。按“定期验证备份能否真正还原的过程”判断恢复演练是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore] for recovery drill. Apply this definition — Periodically verifying that backups can actually be restored. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　从未演练的备份可能在关键时刻无法读取。

Undrilled backups may fail to read at the critical moment.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-1a"></a>

### 恢复点目标 · Recovery point objective

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`x40-1a`

期望恢复到中断前多近的数据状态。<br>
How recent restored data should be relative to a disruption.

![恢复点目标 · Recovery point objective](figures/x40-1a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以维护、备份与恢复为例，用两句话对比“恢复点目标 / 恢复时间目标”。哪一处体现恢复点目标？

Publish a bilingual prompt catalogue. Contrast “Recovery point objective / Recovery time objective” in maintenance and recovery in two sentences. Point to recovery point objective.

**中阶 · Intermediate**　为维护、备份与恢复做一份恢复计时单。把[我的材料]按“恢复点目标 / 恢复时间目标”分列，标出需要同时考虑两者的地方。

Produce this evidence for maintenance and recovery — timed restore. Sort [my material] under “Recovery point objective / Recovery time objective”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的恢复计时单]。如果把“恢复点目标 / 恢复时间目标”混用，哪项判断会变？用一个边界例、一项可观察证据解释恢复点目标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore]. Which decision changes if “Recovery point objective / Recovery time objective” are confused? Give a borderline case, an observable test for recovery point objective and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　恢复点目标 / 恢复时间目标。数据新鲜程度与服务中断时长需要两条时间轴。

Recovery point objective / Recovery time objective. Data freshness and service interruption use different timelines.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x40-1b"></a>

### 恢复时间目标 · Recovery time objective

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`x40-1b`

中断后希望在多长时间内恢复服务。<br>
Target interval for returning service after a disruption.

![恢复时间目标 · Recovery time objective](figures/x40-1b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以维护、备份与恢复为例，用两句话对比“恢复时间目标 / 恢复点目标”。哪一处体现恢复时间目标？

Publish a bilingual prompt catalogue. Contrast “Recovery time objective / Recovery point objective” in maintenance and recovery in two sentences. Point to recovery time objective.

**中阶 · Intermediate**　为维护、备份与恢复做一份恢复计时单。把[我的材料]按“恢复时间目标 / 恢复点目标”分列，标出需要同时考虑两者的地方。

Produce this evidence for maintenance and recovery — timed restore. Sort [my material] under “Recovery time objective / Recovery point objective”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的恢复计时单]。如果把“恢复时间目标 / 恢复点目标”混用，哪项判断会变？用一个边界例、一项可观察证据解释恢复时间目标的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore]. Which decision changes if “Recovery time objective / Recovery point objective” are confused? Give a borderline case, an observable test for recovery time objective and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　恢复时间目标 / 恢复点目标。数据新鲜程度与服务中断时长需要两条时间轴。

Recovery time objective / Recovery point objective. Data freshness and service interruption use different timelines.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-02"></a>

### 快照 · Snapshot

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`T86.02`

保留某一时刻的系统或文件视图。<br>
Retain a view of data at a point in time.

![快照 · Snapshot](figures/px-86-02.png)

上午 → 改动 → 回看 · A → B → A

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“上午 → 改动 → 回看”演示快照，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show snapshot with “A → B → A”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对维护、备份与恢复，把“上午 → 改动 → 回看”换成[我的材料]里的例子。保留快照的关键关系，做出恢复计时单并标一处可能失败的地方。

For maintenance and recovery, adapt “A → B → A” to [my material]. Show how snapshot works in the new case. Produce this evidence — timed restore. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的恢复计时单]中的快照。已知“同一设备中的快照也会受设备失效影响”。说明同一存储设备不可用时快照的局限。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review snapshot in [my timed restore]. Use this criterion — On-device snapshots share device risks. Explain snapshot limits when the backing device is unavailable. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同一设备中的快照也会受设备失效影响。

On-device snapshots share device risks.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-03"></a>

### 增量备份 · Incremental backup

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`T86.03`

只保存相对上次备份改变的内容。<br>
Save changes since the preceding backup.

![增量备份 · Incremental backup](figures/px-86-03.png)

完整 → 增量 → 增量 · A → B → C

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“完整 → 增量 → 增量”演示增量备份，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show incremental backup with “A → B → C”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对维护、备份与恢复，把“完整 → 增量 → 增量”换成[我的材料]里的例子。保留增量备份的关键关系，做出恢复计时单并标一处可能失败的地方。

For maintenance and recovery, adapt “A → B → C” to [my material]. Show how incremental backup works in the new case. Produce this evidence — timed restore. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的恢复计时单]中的增量备份。已知“恢复要检查所需的整条链”。模拟缺少中间增量，标注仍可恢复的版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review incremental backup in [my timed restore]. Use this criterion — Check the full dependency chain for recovery. Simulate a missing middle increment and identify recoverable versions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　恢复要检查所需的整条链。

Check the full dependency chain for recovery.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t86-04"></a>

### 恢复验证 · Restore verification

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`T86.04`

把副本恢复到隔离位置并检查是否可用。<br>
Restore to an isolated location and verify usability.

![恢复验证 · Restore verification](figures/px-86-04.png)

副本 → 空目录 → 打开 · Copy → Empty → Open

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“副本 → 空目录 → 打开”演示恢复验证，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show restore verification with “Copy → Empty → Open”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对维护、备份与恢复，把“副本 → 空目录 → 打开”换成[我的材料]里的例子。保留恢复验证的关键关系，做出恢复计时单并标一处可能失败的地方。

For maintenance and recovery, adapt “Copy → Empty → Open” to [my material]. Show how restore verification works in the new case. Produce this evidence — timed restore. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的恢复计时单]中的恢复验证。已知“有备份记录不代表内容可读”。还原三份样图后逐一打开并比对版本。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review restore verification in [my timed restore]. Use this criterion — Backup logs cannot prove readability. Open all three restored images and compare versions. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　有备份记录不代表内容可读。

Backup logs cannot prove readability.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-61"></a>

### 日志级别 · Log level

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`o17.61`

按用途或严重性区分记录。<br>
Message severity or purpose.

![日志级别 · Log level](../06-编程与数据/17-报错排查/figures/17-61.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「日志级别」，区分调试与错误。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Log level”. Separate debug and error. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“维护、备份与恢复”这一步，用一个小例子说明日志级别。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show log level in a small example for maintenance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“按用途或严重性区分记录”用在[我的恢复计时单]里。给出运用日志级别之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my timed restore] — Message severity or purpose. Show before and after versions for log level. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的恢复计时单]。按“按用途或严重性区分记录”判断日志级别是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore] for log level. Apply this definition — Message severity or purpose. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 规则未知不宜报错。

In the illustrated case — Unknown policy may be valid.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-62"></a>

### 结构化日志 · Structured logging

[61.31　维护、备份与恢复 · Maintenance and recovery](project-61.md#s31)　·　`o17.62`

固定字段的事件记录。<br>
Events with stable fields.

![结构化日志 · Structured logging](../06-编程与数据/17-报错排查/figures/17-62.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Structured logging”. Log row ID and status only. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“维护、备份与恢复”这一步，用一个小例子说明结构化日志。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show structured logging in a small example for maintenance and recovery. Name a clue I can find in the result.

**中阶 · Intermediate**　把“固定字段的事件记录”用在[我的恢复计时单]里。给出运用结构化日志之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my timed restore] — Events with stable fields. Show before and after versions for structured logging. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的恢复计时单]。按“固定字段的事件记录”判断结构化日志是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my timed restore] for structured logging. Apply this definition — Events with stable fields. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 可筛查且少暴露内容。

In the illustrated case — Enables filtering with less exposure.

[↑ 61.31](#61-31) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-32"></a>

## 61.32　网站商业化 · Revenue models

**本节交付 · Deliverable**　单次使用成本估算 · cost per use

[单位经济模型 · Unit economics model](#05-04) · [边际贡献 · Contribution margin](#05-07) · [价格锚点 · Price anchor](#05-08) · [月度经常性收入 · MRR](#t66-05) · [客户流失率 · Customer churn rate](#t66-06) · [获客成本 · Customer acquisition cost](#x30-7a) · [客户终身价值 · Customer lifetime value](#x30-7b)

<a id="05-04"></a>

### 单位经济模型 · Unit economics model

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`05.04`

以一单或一名客户为单位比较收入和相关成本。<br>
Comparing revenue with relevant costs per order or customer.

![单位经济模型 · Unit economics model](figures/05-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站商业化”这一步，用一个小例子说明单位经济模型。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show unit economics model in a small example for revenue models. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单次使用成本估算，标出单位经济模型的依据。原练习是“算清每单毛利再减去分摊的获客费用”。写出迁移到网站商业化时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per use. Mark an example of unit economics model. Compare with the reference exercise “Calculate gross margin per order then subtract allocated acquisition costs”. Which assumption changes for revenue models?

**高阶 · Advanced**　请以前端负责人的视角审查[我的单次使用成本估算]。按“以一单或一名客户为单位比较收入和相关成本”判断单位经济模型是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my cost per use] for unit economics model. Apply this definition — Comparing revenue with relevant costs per order or customer. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　把获客成本分摊到不同订单数会改变单笔结余，比较前必须先说明分摊依据。

Spreading acquisition cost across more orders changes the amount left per order. State the basis before comparing.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-07"></a>

### 边际贡献 · Contribution margin

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`05.07`

每单收入扣除变动成本后的余额。<br>
Revenue per order minus variable costs.

![边际贡献 · Contribution margin](figures/05-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站商业化”这一步，用一个小例子说明边际贡献。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show contribution margin in a small example for revenue models. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单次使用成本估算，标出边际贡献的依据。原练习是“从单价中扣除随订单增加的全部单位变动成本”。写出迁移到网站商业化时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per use. Mark an example of contribution margin. Compare with the reference exercise “Subtract all per-unit variable costs from the selling price”. Which assumption changes for revenue models?

**高阶 · Advanced**　请以前端负责人的视角审查[我的单次使用成本估算]。按“每单收入扣除变动成本后的余额”判断边际贡献是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my cost per use] for contribution margin. Apply this definition — Revenue per order minus variable costs. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看总价会误判哪些订单真正赚钱。

Looking only at total price misjudges which orders truly profit.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-08"></a>

### 价格锚点 · Price anchor

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`05.08`

套餐里故意放高的选项用来衬托性价比。<br>
An intentionally high option that highlights value.

![价格锚点 · Price anchor](figures/05-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站商业化”这一步，用一个小例子说明价格锚点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show price anchor in a small example for revenue models. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出单次使用成本估算，标出价格锚点的依据。原练习是“把企业版标价放在基础版旁边”。写出迁移到网站商业化时必须改动的一个假设。

Use [my inputs] to produce this evidence — cost per use. Mark an example of price anchor. Compare with the reference exercise “Place the enterprise price next to the basic plan”. Which assumption changes for revenue models?

**高阶 · Advanced**　请以前端负责人的视角审查[我的单次使用成本估算]。按“套餐里故意放高的选项用来衬托性价比”判断价格锚点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my cost per use] for price anchor. Apply this definition — An intentionally high option that highlights value. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　没有锚点时客户只会问能不能便宜。

Without an anchor customers only ask for discounts.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-05"></a>

### 月度经常性收入 · MRR

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`T66.05`

把经常性订阅额折算到每月。<br>
Express recurring subscription value per month.

![月度经常性收入 · MRR](figures/px-66-05.png)

年订阅 → 12 个月 → 每月 · 120 → 12 months → 10

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“年订阅 → 12 个月 → 每月”演示月度经常性收入，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show MRR with “120 → 12 months → 10”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站商业化，把“年订阅 → 12 个月 → 每月”换成[我的材料]里的例子。保留月度经常性收入的关键关系，做出单次使用成本估算并标一处可能失败的地方。

For revenue models, adapt “120 → 12 months → 10” to [my material]. Show how MRR works in the new case. Produce this evidence — cost per use. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的单次使用成本估算]中的月度经常性收入。已知“一次性费用不能直接混入”。将年费 120 和一次性设置费 30 拆开并折算月额。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review MRR in [my cost per use]. Use this criterion — Exclude one-time charges from recurring value. Separate annual 120 and one-time setup 30 before monthly conversion. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　一次性费用不能直接混入。

Exclude one-time charges from recurring value.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t66-06"></a>

### 客户流失率 · Customer churn rate

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`T66.06`

期初客户中在指定期间离开的比例。<br>
Fraction of starting customers lost in a period.

![客户流失率 · Customer churn rate](figures/px-66-06.png)

期初 → 流失 → 占比 · 100 → 5 → 5%

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“期初 → 流失 → 占比”演示客户流失率，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show customer churn rate with “100 → 5 → 5%”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站商业化，把“期初 → 流失 → 占比”换成[我的材料]里的例子。保留客户流失率的关键关系，做出单次使用成本估算并标一处可能失败的地方。

For revenue models, adapt “100 → 5 → 5%” to [my material]. Show how customer churn rate works in the new case. Produce this evidence — cost per use. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的单次使用成本估算]中的客户流失率。已知“新增客户不能掩盖原有客户流失”。期初 100 家流失 5 家又新签 8 家，给出原客流失率。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review customer churn rate in [my cost per use]. Use this criterion — New customers can obscure losses. Start with 100 accounts, lose five and add eight. Compute original cohort loss. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　新增客户不能掩盖原有客户流失。

New customers can obscure losses.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x30-7a"></a>

### 获客成本 · Customer acquisition cost

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`x30-7a`

获取一个新客户平均花的钱。<br>
Average spend to acquire one new customer.

![获客成本 · Customer acquisition cost](figures/x30-7a.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站商业化为例，用两句话对比“获客成本 / 客户终身价值”。哪一处体现获客成本？

Publish a bilingual prompt catalogue. Contrast “Customer acquisition cost / Customer lifetime value” in revenue models in two sentences. Point to customer acquisition cost.

**中阶 · Intermediate**　为网站商业化做一份单次使用成本估算。把[我的材料]按“获客成本 / 客户终身价值”分列，标出需要同时考虑两者的地方。

Produce this evidence for revenue models — cost per use. Sort [my material] under “Customer acquisition cost / Customer lifetime value”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的单次使用成本估算]。如果把“获客成本 / 客户终身价值”混用，哪项判断会变？用一个边界例、一项可观察证据解释获客成本的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my cost per use]. Which decision changes if “Customer acquisition cost / Customer lifetime value” are confused? Give a borderline case, an observable test for customer acquisition cost and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　获客成本 / 客户终身价值。一次性获客支出要与同群客户的持续贡献按同口径比较。

Customer acquisition cost / Customer lifetime value. Use consistent cohorts and cost treatment when comparing acquisition with ongoing contribution.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="x30-7b"></a>

### 客户终身价值 · Customer lifetime value

[61.32　网站商业化 · Revenue models](project-61.md#s32)　·　`x30-7b`

按给定关系周期与利润口径估计的单客贡献。<br>
Estimated contribution over a customer relationship under stated profit assumptions.

![客户终身价值 · Customer lifetime value](figures/x30-7b.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。以网站商业化为例，用两句话对比“客户终身价值 / 获客成本”。哪一处体现客户终身价值？

Publish a bilingual prompt catalogue. Contrast “Customer lifetime value / Customer acquisition cost” in revenue models in two sentences. Point to customer lifetime value.

**中阶 · Intermediate**　为网站商业化做一份单次使用成本估算。把[我的材料]按“客户终身价值 / 获客成本”分列，标出需要同时考虑两者的地方。

Produce this evidence for revenue models — cost per use. Sort [my material] under “Customer lifetime value / Customer acquisition cost”. Flag a decision that needs both.

**高阶 · Advanced**　作为前端负责人复核[我的单次使用成本估算]。如果把“客户终身价值 / 获客成本”混用，哪项判断会变？用一个边界例、一项可观察证据解释客户终身价值的适用条件，写明改判依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my cost per use]. Which decision changes if “Customer lifetime value / Customer acquisition cost” are confused? Give a borderline case, an observable test for customer lifetime value and evidence that would reverse the decision. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　客户终身价值 / 获客成本。一次性获客支出要与同群客户的持续贡献按同口径比较。

Customer lifetime value / Customer acquisition cost. Use consistent cohorts and cost treatment when comparing acquisition with ongoing contribution.

[↑ 61.32](#61-32) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-33"></a>

## 61.33　网站改版 · Redesign and migration

**本节交付 · Deliverable**　新旧页面对照与回退条件 · parity and rollback criteria

[功能开关 · Feature flag](#t61-37) · [迁移窗口 · Migration window](#05-17) · [变更影响分析 · Change impact analysis](#21-11) · [并行运行 · Parallel run](#t70-05) · [切换窗口 · Cutover window](#t70-06)

<a id="t61-37"></a>

### 功能开关 · Feature flag

[61.33　网站改版 · Redesign and migration](project-61.md#s33)　·　`T61.37`

保持同一版本而切换某项功能。<br>
Turn a feature on or off within a release.

![功能开关 · Feature flag](figures/px-61-37.png)

已部署 → 小组开放 → 关闭 · Shipped → Pilot → Off

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“已部署 → 小组开放 → 关闭”演示功能开关，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show feature flag with “Shipped → Pilot → Off”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站改版，把“已部署 → 小组开放 → 关闭”换成[我的材料]里的例子。保留功能开关的关键关系，做出新旧页面对照与回退条件并标一处可能失败的地方。

For redesign and migration, adapt “Shipped → Pilot → Off” to [my material]. Show how feature flag works in the new case. Produce this evidence — parity and rollback criteria. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的新旧页面对照与回退条件]中的功能开关。已知“可在出现问题时限定影响范围”。只给试用组开启新搜索，关闭后检查旧入口与已存记录。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review feature flag in [my parity and rollback criteria]. Use this criterion — Selective exposure can contain failures. Enable new search for a pilot group and inspect existing links and records after disabling. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　可在出现问题时限定影响范围。

Selective exposure can contain failures.

[↑ 61.33](#61-33) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="05-17"></a>

### 迁移窗口 · Migration window

[61.33　网站改版 · Redesign and migration](project-61.md#s33)　·　`05.17`

旧产品停止服务前给用户搬家的时间段。<br>
The period before sunset when users can move data.

![迁移窗口 · Migration window](figures/05-17.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站改版”这一步，用一个小例子说明迁移窗口。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show migration window in a small example for redesign and migration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出新旧页面对照与回退条件，标出迁移窗口的依据。原练习是“发邮件告知最后导出日期并提供模板”。写出迁移到网站改版时必须改动的一个假设。

Use [my inputs] to produce this evidence — parity and rollback criteria. Mark an example of migration window. Compare with the reference exercise “Email the final export date and attach a template”. Which assumption changes for redesign and migration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的新旧页面对照与回退条件]。按“旧产品停止服务前给用户搬家的时间段”判断迁移窗口是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my parity and rollback criteria] for migration window. Apply this definition — The period before sunset when users can move data. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　窗口太短会让大客户数据丢失引发纠纷。

Too short a window risks data loss and client disputes.

[↑ 61.33](#61-33) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="21-11"></a>

### 变更影响分析 · Change impact analysis

[61.33　网站改版 · Redesign and migration](project-61.md#s33)　·　`21.11`

评估新需求对工期成本和质量的连锁效应。<br>
Assessing how a new requirement ripples through schedule cost and quality.

![变更影响分析 · Change impact analysis](figures/21-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“网站改版”这一步，用一个小例子说明变更影响分析。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show change impact analysis in a small example for redesign and migration. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出新旧页面对照与回退条件，标出变更影响分析的依据。原练习是“收到变更请求后先列出受影响的任务再报价”。写出迁移到网站改版时必须改动的一个假设。

Use [my inputs] to produce this evidence — parity and rollback criteria. Mark an example of change impact analysis. Compare with the reference exercise “List affected tasks before quoting a price for any change”. Which assumption changes for redesign and migration?

**高阶 · Advanced**　请以前端负责人的视角审查[我的新旧页面对照与回退条件]。按“评估新需求对工期成本和质量的连锁效应”判断变更影响分析是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my parity and rollback criteria] for change impact analysis. Apply this definition — Assessing how a new requirement ripples through schedule cost and quality. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　跳过影响分析会低估返工量导致亏损。

Skipping impact analysis underestimates rework and erodes margin.

[↑ 61.33](#61-33) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-05"></a>

### 并行运行 · Parallel run

[61.33　网站改版 · Redesign and migration](project-61.md#s33)　·　`T70.05`

新旧流程短期处理同一批样例。<br>
Run old and new processes side by side.

![并行运行 · Parallel run](figures/px-70-05.png)

同批 → 两套表 → 差异 · Batch → A + B → Diff

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“同批 → 两套表 → 差异”演示并行运行，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show parallel run with “Batch → A + B → Diff”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站改版，把“同批 → 两套表 → 差异”换成[我的材料]里的例子。保留并行运行的关键关系，做出新旧页面对照与回退条件并标一处可能失败的地方。

For redesign and migration, adapt “Batch → A + B → Diff” to [my material]. Show how parallel run works in the new case. Produce this evidence — parity and rollback criteria. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的新旧页面对照与回退条件]中的并行运行。已知“同批数据便于发现迁移遗漏”。给新旧系统同一张冲销单，核对余额。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review parallel run in [my parity and rollback criteria]. Use this criterion — Matched batches reveal migration gaps. Post the same reversal to both systems and reconcile. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　同批数据便于发现迁移遗漏。

Matched batches reveal migration gaps.

[↑ 61.33](#61-33) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="t70-06"></a>

### 切换窗口 · Cutover window

[61.33　网站改版 · Redesign and migration](project-61.md#s33)　·　`T70.06`

约定旧流程结束和新流程接管的时段。<br>
Plan the handover period between systems.

![切换窗口 · Cutover window](figures/px-70-06.png)

冻结 → 核对 → 接管 · Freeze → Check → Switch

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。用“冻结 → 核对 → 接管”演示切换窗口，让我指出在哪一步可以看出效果。

Publish a bilingual prompt catalogue. Show cutover window with “Freeze → Check → Switch”. Ask me where the effect becomes visible.

**中阶 · Intermediate**　针对网站改版，把“冻结 → 核对 → 接管”换成[我的材料]里的例子。保留切换窗口的关键关系，做出新旧页面对照与回退条件并标一处可能失败的地方。

For redesign and migration, adapt “Freeze → Check → Switch” to [my material]. Show how cutover window works in the new case. Produce this evidence — parity and rollback criteria. Mark one possible failure.

**高阶 · Advanced**　作为前端负责人，审查[我的新旧页面对照与回退条件]中的切换窗口。已知“明确时间可避免双重记账”。指定最后一张旧单和第一张新单，防止重记。解释这样检查的原因，提交判断依据、失效条件和最小修正。

As a web lead, review cutover window in [my parity and rollback criteria]. Use this criterion — Precise timing helps prevent double posting. Name the last legacy order and first new order to prevent overlap. Justify the test and give evidence, a failure condition and the smallest repair.

**专业判断 · Professional reasoning**　明确时间可避免双重记账。

Precise timing helps prevent double posting.

[↑ 61.33](#61-33) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="61-34"></a>

## 61.34　AI 建站工具与代码审查 · AI builders and review

**本节交付 · Deliverable**　生成补丁逐行审查记录 · review of the generated patch

[澄清式提问 · Clarifying questions](#08-01) · [任务规格化 · Task specification](#08-02) · [模型匹配 · Model fit](#08-03) · [依据材料作答 · Grounding](#08-04) · [对照示例 · Contrastive examples](#08-06) · [检查点 · Checkpoint](#08-07) · [优先级排序 · Priority ordering](#08-08) · [结构化输出 · Structured output](#08-09) · [差异比对 · Diff comparison](#08-10) · [失效归因 · Failure attribution](#08-11) · [上下文交接 · Context handoff](#08-12) · [版本控制 · Version control](#08-13) · [圈复杂度 · Cyclomatic complexity](#06-11) · [边界条件 · Edge case](#06-12) · [断言 · Assertion](#o17-31) · [差分测试 · Differential testing](#o17-64)

<a id="08-01"></a>

### 澄清式提问 · Clarifying questions

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.01`

让 AI 先反问再作答的指令。<br>
Instructing the AI to ask before answering.

![澄清式提问 · Clarifying questions](figures/08-01.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明澄清式提问。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show clarifying questions in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出澄清式提问的依据。原练习是“先问我这张图要用在哪里，再给两种版式让我选”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of clarifying questions. Compare with the reference exercise “Ask where the image will appear, then offer two layouts”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“让 AI 先反问再作答的指令”判断澄清式提问是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for clarifying questions. Apply this definition — Instructing the AI to ask before answering. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　同一张海报在手机上和橱窗里需要不同的阅读距离。先区分用途，再给两个有明显区别的小样。每答一次只改变一个关键条件，才能知道是哪项选择起作用。

A window poster and a phone graphic are read from different distances. Start with the use case, then vary one choice between examples to show what changed.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-02"></a>

### 任务规格化 · Task specification

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.02`

把模糊想法写成可执行说明。<br>
Turning a vague idea into an actionable brief.

![任务规格化 · Task specification](figures/08-02.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明任务规格化。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show task specification in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出任务规格化的依据。原练习是“列出目标、输入、约束和验收标准”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of task specification. Compare with the reference exercise “List goal, inputs, constraints, and acceptance criteria”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“把模糊想法写成可执行说明”判断任务规格化是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for task specification. Apply this definition — Turning a vague idea into an actionable brief. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少边界时 AI 会自行补全错误条件。

Without limits the AI fills gaps with wrong assumptions.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-03"></a>

### 模型匹配 · Model fit

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.03`

按任务难度选择合适模型。<br>
Choosing the model that matches task difficulty.

![模型匹配 · Model fit](figures/08-03.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明模型匹配。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show model fit in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出模型匹配的依据。原练习是“让候选工具处理同一页带表格的扫描件，比较错列数与耗时”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of model fit. Compare with the reference exercise “Run the same scanned table through each tool and compare column errors and elapsed time”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“按任务难度选择合适模型”判断模型匹配是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for model fit. Apply this definition — Choosing the model that matches task difficulty. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　模型大小不能直接预测特定表格的还原效果。

Model size alone cannot predict performance on a particular layout.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-04"></a>

### 依据材料作答 · Grounding

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.04`

用可核对的材料约束回答。<br>
Tying an answer to verifiable evidence.

![依据材料作答 · Grounding](figures/08-04.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明依据材料作答。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show grounding in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出依据材料作答的依据。原练习是“粘贴产品手册段落并要求据此回答”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of grounding. Compare with the reference exercise “Paste the manual section and require answers based on it”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“用可核对的材料约束回答”判断依据材料作答是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for grounding. Apply this definition — Tying an answer to verifiable evidence. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　缺少依据时容易把常见参数误当成本品规格。

Without evidence, a typical specification can be mistaken for this product’s actual value.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-06"></a>

### 对照示例 · Contrastive examples

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.06`

用正确和错误样例界定标准。<br>
Setting standards with correct and wrong examples.

![对照示例 · Contrastive examples](figures/08-06.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明对照示例。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show contrastive examples in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出对照示例的依据。原练习是“对照一句模糊要求和一句可检验的要求”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of contrastive examples. Compare with the reference exercise “Compare one vague instruction and one testable instruction”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“用正确和错误样例界定标准”判断对照示例是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for contrastive examples. Apply this definition — Setting standards with correct and wrong examples. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只说要求而不举例时理解会偏差。

Stating rules without examples leads to misinterpretation.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-07"></a>

### 检查点 · Checkpoint

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.07`

把长任务切成带验证的小步。<br>
Breaking a long task into verifiable substeps.

![检查点 · Checkpoint](figures/08-07.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明检查点。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show checkpoint in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出检查点的依据。原练习是“每完成一步让我确认后再继续下一步”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of checkpoint. Compare with the reference exercise “Ask me to confirm each step before proceeding”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“把长任务切成带验证的小步”判断检查点是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for checkpoint. Apply this definition — Breaking a long task into verifiable substeps. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　一口气跑完出错后难以定位哪步坏了。

Running all at once makes it hard to find the failure point.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-08"></a>

### 优先级排序 · Priority ordering

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.08`

明确冲突要求中哪个优先。<br>
Declaring which conflicting requirement wins.

![优先级排序 · Priority ordering](figures/08-08.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明优先级排序。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show priority ordering in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出优先级排序的依据。原练习是“写明“准确性高于简洁性””。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of priority ordering. Compare with the reference exercise “State “Accuracy takes priority over brevity””. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“明确冲突要求中哪个优先”判断优先级排序是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for priority ordering. Apply this definition — Declaring which conflicting requirement wins. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　不排序时模型随机取舍导致结果不稳定。

Without ranking the model picks arbitrarily and results vary.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-09"></a>

### 结构化输出 · Structured output

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.09`

指定机器可读的返回格式。<br>
Requiring machine readable return format.

![结构化输出 · Structured output](figures/08-09.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明结构化输出。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show structured output in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出结构化输出的依据。原练习是“返回对象组成的 JSON 数组，每个对象都按给定字段名填写”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of structured output. Compare with the reference exercise “Return a JSON array of objects with the specified field names”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“指定机器可读的返回格式”判断结构化输出是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for structured output. Apply this definition — Requiring machine readable return format. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　自由文本需要额外解析且易出错。

Free text needs extra parsing and is error prone.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-10"></a>

### 差异比对 · Diff comparison

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.10`

逐条对比两版输出的改动。<br>
Comparing two outputs change by change.

![差异比对 · Diff comparison](figures/08-10.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明差异比对。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show diff comparison in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出差异比对的依据。原练习是“把新旧版本并列标注增删改位置”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of diff comparison. Compare with the reference exercise “Place old and new versions side by side marking edits”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“逐条对比两版输出的改动”判断差异比对是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for diff comparison. Apply this definition — Comparing two outputs change by change. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只看新版会忽略被悄悄删除的内容。

Reading only the new version misses silently removed content.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-11"></a>

### 失效归因 · Failure attribution

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.11`

定位提示词哪部分导致坏结果。<br>
Identifying which prompt part caused the bad result.

![失效归因 · Failure attribution](figures/08-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明失效归因。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show failure attribution in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出失效归因的依据。原练习是“每次只改一句要求，用同样的输入复测并记录差异”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of failure attribution. Compare with the reference exercise “Change one instruction at a time and repeat the test on the same input”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“定位提示词哪部分导致坏结果”判断失效归因是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for failure attribution. Apply this definition — Identifying which prompt part caused the bad result. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　笼统重跑无法知道真正原因。

Vague reruns never reveal the real cause.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-12"></a>

### 上下文交接 · Context handoff

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.12`

跨会话传递必要背景信息。<br>
Carrying essential context across sessions.

![上下文交接 · Context handoff](figures/08-12.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明上下文交接。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show context handoff in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出上下文交接的依据。原练习是“在新对话开头附上上一轮结论摘要”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of context handoff. Compare with the reference exercise “Start the new chat with a summary of prior conclusions”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“跨会话传递必要背景信息”判断上下文交接是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for context handoff. Apply this definition — Carrying essential context across sessions. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　丢失上下文会让 AI 重复已否定的方案。

Lost context makes the AI repeat rejected options.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="08-13"></a>

### 版本控制 · Version control

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`08.13`

对提示词做编号存档便于回溯。<br>
Numbering and archiving prompts for traceability.

![版本控制 · Version control](figures/08-13.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明版本控制。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show version control in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出版本控制的依据。原练习是“每次修改保存为新版本号并记录改动”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of version control. Compare with the reference exercise “Save each edit as a new version noting changes”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“对提示词做编号存档便于回溯”判断版本控制是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for version control. Apply this definition — Numbering and archiving prompts for traceability. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　覆盖旧版后无法复现曾经有效的配置。

Overwriting loses the configuration that once worked.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-11"></a>

### 圈复杂度 · Cyclomatic complexity

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`06.11`

分支路径数量的度量指标。<br>
Metric counting independent branch paths.

![圈复杂度 · Cyclomatic complexity](figures/06-11.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明圈复杂度。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show cyclomatic complexity in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出圈复杂度的依据。原练习是“对超过阈值的函数拆成小函数降低分支”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of cyclomatic complexity. Compare with the reference exercise “Split functions exceeding thresholds into smaller ones”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“分支路径数量的度量指标”判断圈复杂度是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for cyclomatic complexity. Apply this definition — Metric counting independent branch paths. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　高复杂度函数难以穷举测试容易藏 bug。

High-complexity functions hide bugs hard to test exhaustively.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="06-12"></a>

### 边界条件 · Edge case

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`06.12`

输入处于极值或空集时的行为。<br>
Behavior when inputs hit extremes or empty sets.

![边界条件 · Edge case](figures/06-12.png)

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明边界条件。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show edge case in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　用[实际材料]做出生成补丁逐行审查记录，标出边界条件的依据。原练习是“为空列表和单元素各写一条断言”。写出迁移到AI 建站工具与代码审查时必须改动的一个假设。

Use [my inputs] to produce this evidence — review of the generated patch. Mark an example of edge case. Compare with the reference exercise “Write assertions for empty list and single element”. Which assumption changes for AI builders and review?

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“输入处于极值或空集时的行为”判断边界条件是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for edge case. Apply this definition — Behavior when inputs hit extremes or empty sets. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　只测正常路径上线后空数据直接报错。

Testing only normal paths breaks on empty production data.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-31"></a>

### 断言 · Assertion

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`o17.31`

把预期条件写成可自动检查的表达式。<br>
An automatically checked expectation.

![断言 · Assertion](../06-编程与数据/17-报错排查/figures/17-31.png)

图例练习 · Illustration exercise<br>
本地Python练习。项目里有data/list.txt， 脚本放在项目根目录， 换目录运行时读取相对路径报FileNotFoundError。 验证读出的名单。在测试中比较两处启动的完整结果与预期。<br>
Local Python exercise. The project contains data/list.txt and a root-level script. Reading the relative path from another directory raises FileNotFoundError. Verify the loaded list. Assert both launches match the full expected output.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明断言。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show assertion in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　把“把预期条件写成可自动检查的表达式”用在[我的生成补丁逐行审查记录]里。给出运用断言之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my review of the generated patch] — An automatically checked expectation. Show before and after versions for assertion. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“把预期条件写成可自动检查的表达式”判断断言是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for assertion. Apply this definition — An automatically checked expectation. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 两次都读空也可能彼此相同。

In the illustrated case — Two empty outputs can match each other.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

<a id="o17-64"></a>

### 差分测试 · Differential testing

[61.34　AI 建站工具与代码审查 · AI builders and review](project-61.md#s34)　·　`o17.64`

比较两实现同输入输出。<br>
Compare implementations on shared input.

![差分测试 · Differential testing](../06-编程与数据/17-报错排查/figures/17-64.png)

图例练习 · Illustration exercise<br>
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。 围绕「差分测试」，对比旧版结果。展示关键一步和预期结果。<br>
Local script turns three rows into two. The second is blank and the specification omits blank-row policy. Focus on “Differential testing”. Compare older implementation. Show the key step and its result.

**初阶 · Beginner**　把提示词菜单做成可分享的双语网站。在“AI 建站工具与代码审查”这一步，用一个小例子说明差分测试。指出我能在成品中找到的线索。

Publish a bilingual prompt catalogue. Show differential testing in a small example for AI builders and review. Name a clue I can find in the result.

**中阶 · Intermediate**　把“比较两实现同输入输出”用在[我的生成补丁逐行审查记录]里。给出运用差分测试之前和之后的版本，标出只改动的一处，以及如何检查。

Apply this idea to [my review of the generated patch] — Compare implementations on shared input. Show before and after versions for differential testing. Mark one change and explain how to check it.

**高阶 · Advanced**　请以前端负责人的视角审查[我的生成补丁逐行审查记录]。按“比较两实现同输入输出”判断差分测试是否用对，比较保留和调整两案。指出能推翻首选的反例，给出可复查的修改依据。 说明专业人士为什么需要这项检查，指出原例中不能直接套用的条件。

As a web lead, review [my review of the generated patch] for differential testing. Apply this definition — Compare implementations on shared input. Compare keeping and revising the choice. Give a counterexample and checkable evidence for the edit. Explain the reason for this check and one limit of transferring the example.

**专业判断 · Professional reasoning**　图例中的取舍 · 差异仍需规格裁决。

In the illustrated case — Differences need adjudication.

[↑ 61.34](#61-34) · [项目 · Project](project-61.md) · [总目录 · All studios](PROJECTS.md)

[61　网站搭建 · Website building](project-61.md) · [全部项目 · Projects](PROJECTS.md) · [课程与研究 · Readings](PROJECT-RESEARCH.md#p61)

[61.01–61.09](cards-61-1.md) · [61.10–61.23](cards-61-2.md) · [61.24–61.34](cards-61-3.md)
