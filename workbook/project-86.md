<a id="start"></a>

# 86　家庭服务器与私人云 · Home servers and private cloud

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**为自有照片建立可恢复的家庭资料库 · Create a recoverable family photo library**

14 个小分区 · units　/　62 张图解卡 · illustrated cards　/　[86.01–86.14](cards-86-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　用三张获准测试图登记名称、容量和阅读权限。只在本机隔离目录练习。<br>
   Catalogue three test images with size and access. Work in a local isolated folder.

2. **试作 · Prototype**　建立只读浏览区与单独备份副本，模拟两种角色，记录备份时间和版本。<br>
   Create a read-only view and independent backup copy. Simulate two roles and record backup time and version.

3. **测试 · Test**　把旧版恢复到空目录，比对文件清单、大小和可打开性。记录耗时与未覆盖的变动。<br>
   Restore into an empty directory. Compare inventory, size and readability. Time recovery and note uncovered changes.

4. **交付 · Deliver**　架构图、授权表、备份清单、恢复证据、维护日历与退役流程<br>
   architecture, role table, backup list, recovery evidence, maintenance and retirement

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想为自有照片建立可恢复的家庭资料库。用三张获准测试图登记名称、容量和阅读权限。只在本机隔离目录练习。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Create a recoverable family photo library. Catalogue three test images with size and access. Work in a local isolated folder. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，建立只读浏览区与单独备份副本，模拟两种角色，记录备份时间和版本。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. Create a read-only view and independent backup copy. Simulate two roles and record backup time and version. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是存储管理员，请复核[试作与原始记录]。把旧版恢复到空目录，比对文件清单、大小和可打开性。记录耗时与未覆盖的变动。再考虑一个变化——备份后修改了第三张图。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括架构图、授权表、备份清单、恢复证据、维护日历与退役流程。

Act as a storage administrator. Review [prototype and raw notes]. Restore into an empty directory. Compare inventory, size and readability. Time recovery and note uncovered changes. Add a stress case — The third image changes after backup. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review architecture, role table, backup list, recovery evidence, maintenance and retirement.

**专业判断 · Professional reasoning**　读取当前文件无法证明能恢复旧版本。记录恢复点能说明最多丢失了哪段修改。

Readable current files do not prove recovery. A dated recovery point identifies unprotected edits.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　备份后修改了第三张图 · The third image changes after backup

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

还原到空目录后应得到三张备份时的版本。另列第三张图备份后未覆盖的修改。

Restore three backed-up versions to an empty folder. List later changes to image three separately.

**为什么 · Why**　读取当前文件无法证明能恢复旧版本。记录恢复点能说明最多丢失了哪段修改。 · Readable current files do not prove recovery. A dated recovery point identifies unprotected edits.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [斯坦福大学 CS144 网络课程 · Stanford CS144](https://cs144.github.io/)
- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)
- [麻省理工学院 · 数据管理工作坊 / MIT · Data management workshops](https://ocw.mit.edu/courses/res-str-002-data-management-spring-2016/pages/workshop-materials/)

从网络分层和数据整理出发，用自己的测试资料区分连接正常、文件可读与历史版本可恢复。只在隔离样例目录操作。

Connect networking layers with data stewardship. Distinguish reachability, readability and recovery of a prior version. Practise in an isolated sample folder.

**[P86](PROJECT-RESEARCH.md#p86)** · [DRBoost: Boosting Degraded Read Performance in MSR-Coded Storage Clusters](https://www.usenix.org/conference/fast26/presentation/niu) · USENIX FAST 2026 · 2026

FAST 论文 DRBoost 研究特定存储集群在降级时的读取表现。借用正常与降级分开测量的思路。集群加速幅度不能外推到家庭硬盘。

DRBoost studies degraded reads in a particular storage cluster. Separate normal and degraded observations. Cluster gains do not predict household disk performance.

**对读 · Compare**　[R40 运维任务评估 · Operations evaluation](STUDIO-RESEARCH.md#r40)　·　[R10 文档证据定位 · Locating document evidence](STUDIO-RESEARCH.md#r10)　·　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[86.01 保存目标与范围 · Preservation goal](#s01) · [86.02 设备与拓扑 · Devices and topology](#s02) · [86.03 容量规划 · Capacity planning](#s03) · [86.04 本地目录和命名 · Local paths](#s04) · [86.05 角色和共享 · Access rules](#s05) · [86.06 服务与依赖 · Services](#s06) · [86.07 导入与校验 · Ingest and checks](#s07) · [86.08 同步冲突 · Sync conflicts](#s08) · [86.09 版本和快照 · Versions and snapshots](#s09) · [86.10 独立副本 · Independent copies](#s10) · [86.11 恢复演练 · Restore drill](#s11) · [86.12 告警与诊断 · Alerts](#s12) · [86.13 维护与升级 · Maintenance](#s13) · [86.14 迁移和退役 · Migration and retirement](#s14)

<a id="s01"></a>

### 86.01　保存目标与范围 · Preservation goal

**作业 · Evidence**　三张样图清单 · file list

用“物品分拣”完成三张样图清单，再用“素材清单”指出一处需要复查的决定。

Use item sorting to produce this evidence — file list. Use asset checklist to flag one decision for review.

[物品分拣 · Item sorting](cards-86-1.md#07-08)　·　[日期标签 · Date label](cards-86-1.md#07-14)　·　[命名规则 · Naming convention](cards-86-1.md#07-15)　·　[素材清单 · Asset checklist](cards-86-1.md#24-06)

<a id="s02"></a>

### 86.02　设备与拓扑 · Devices and topology

**作业 · Evidence**　本地连接图 · local topology

用“网络附加存储”完成本地连接图，再用“连接状态”指出一处需要复查的决定。

Use NAS to produce this evidence — local topology. Use connection status to flag one decision for review.

[网络附加存储 · NAS](cards-86-1.md#t86-01)　·　[资产台账 · Asset register](cards-86-1.md#60-02)　·　[型号核对 · Model verification](cards-86-1.md#60-04)　·　[技术选型 · Technology selection](cards-86-1.md#40-01)　·　[连接状态 · Connection status](cards-86-1.md#40-14)

<a id="s03"></a>

### 86.03　容量规划 · Capacity planning

**作业 · Evidence**　容量增长表 · growth budget

用“容量余量”完成容量增长表，再用“估算值”指出一处需要复查的决定。

Use storage headroom to produce this evidence — growth budget. Use estimated value to flag one decision for review.

[容量余量 · Storage headroom](cards-86-1.md#t86-05)　·　[数量级 · Order of magnitude](cards-86-1.md#28-13)　·　[实测值 · Measured value](cards-86-1.md#x59-3a)　·　[估算值 · Estimated value](cards-86-1.md#x59-3b)

<a id="s04"></a>

### 86.04　本地目录和命名 · Local paths

**作业 · Evidence**　同名文件规则 · name rules

用“路径解析”完成同名文件规则，再用“文件名冲突”指出一处需要复查的决定。

Use path resolution to produce this evidence — name rules. Use name collision to flag one decision for review.

[路径解析 · Path resolution](cards-86-1.md#o17-13)　·　[文件扩展名 · File extension](cards-86-1.md#o17-14)　·　[工作目录 · Working directory](cards-86-1.md#o17-17)　·　[相对路径 · Relative path](cards-86-1.md#o17-23)　·　[绝对路径 · Absolute path](cards-86-1.md#o17-24)　·　[文件编码 · File encoding](cards-86-1.md#o17-30)　·　[文件名冲突 · Name collision](cards-86-1.md#t64-02)

<a id="s05"></a>

### 86.05　角色和共享 · Access rules

**作业 · Evidence**　两类角色权限表 · access matrix

用“角色访问控制”完成两类角色权限表，再用“数据最小化”指出一处需要复查的决定。

Use RBAC to produce this evidence — access matrix. Use data minimization to flag one decision for review.

[角色访问控制 · RBAC](cards-86-1.md#t61-26)　·　[身份验证 · Authentication](cards-86-1.md#x40-2a)　·　[授权 · Authorization](cards-86-1.md#x40-2b)　·　[多因素认证 · MFA](cards-86-1.md#40-09)　·　[最小权限 · Least privilege](cards-86-1.md#40-10)　·　[数据最小化 · Data minimization](cards-86-1.md#40-12)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 86.06　服务与依赖 · Services

**作业 · Evidence**　版本清单 · version list

用“镜像构建”完成版本清单，再用“语义化版本”指出一处需要复查的决定。

Use image build to produce this evidence — version list. Use semantic versioning to flag one decision for review.

[镜像构建 · Image build](cards-86-1.md#40-02)　·　[依赖锁定 · Dependency lock](cards-86-1.md#40-11)　·　[运行时依赖 · Runtime dependency](cards-86-1.md#06-06)　·　[语义化版本 · Semantic versioning](cards-86-1.md#06-13)

<a id="s07"></a>

### 86.07　导入与校验 · Ingest and checks

**作业 · Evidence**　导入差异表 · import diff

用“文件选择器”完成导入差异表，再用“空跑”指出一处需要复查的决定。

Use file picker to produce this evidence — import diff. Use dry run to flag one decision for review.

[文件选择器 · File picker](cards-86-1.md#t64-01)　·　[操作日志 · Operation journal](cards-86-1.md#t64-04)　·　[差异清单 · Delta list](cards-86-1.md#10-03)　·　[内容哈希 · Content hash](cards-86-1.md#10-09)　·　[空跑 · Dry run](cards-86-1.md#t87-03)

<a id="s08"></a>

### 86.08　同步冲突 · Sync conflicts

**作业 · Evidence**　两端改动样本 · edit conflict

用“离线优先”完成两端改动样本，再用“状态一致性”指出一处需要复查的决定。

Use offline first to produce this evidence — edit conflict. Use state consistency to flag one decision for review.

[离线优先 · Offline first](cards-86-1.md#t62-05)　·　[冲突解决 · Conflict resolution](cards-86-1.md#t62-06)　·　[原子写入 · Atomic write](cards-86-1.md#06-10)　·　[状态一致性 · State consistency](cards-86-1.md#o16-17)

<a id="s09"></a>

### 86.09　版本和快照 · Versions and snapshots

**作业 · Evidence**　快照时间线 · snapshot timeline

用“快照”完成快照时间线，再用“回滚”指出一处需要复查的决定。

Use snapshot to produce this evidence — snapshot timeline. Use rollback to flag one decision for review.

[快照 · Snapshot](cards-86-1.md#t86-02)　·　[版本标记 · Version tag](cards-86-1.md#03-15)　·　[回滚 · Rollback](cards-86-1.md#o17-27)

<a id="s10"></a>

### 86.10　独立副本 · Independent copies

**作业 · Evidence**　独立副本清单 · backup inventory

用“增量备份”完成独立副本清单，再用“恢复时间目标”指出一处需要复查的决定。

Use incremental backup to produce this evidence — backup inventory. Use recovery time objective to flag one decision for review.

[增量备份 · Incremental backup](cards-86-1.md#t86-03)　·　[恢复点目标 · Recovery point objective](cards-86-1.md#x40-1a)　·　[恢复时间目标 · Recovery time objective](cards-86-1.md#x40-1b)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 86.11　恢复演练 · Restore drill

**作业 · Evidence**　空目录恢复记录 · restore record

用“恢复验证”完成空目录恢复记录，再用“验收标准”指出一处需要复查的决定。

Use restore verification to produce this evidence — restore record. Use acceptance criteria to flag one decision for review.

[恢复验证 · Restore verification](cards-86-1.md#t86-04)　·　[恢复演练 · Recovery drill](cards-86-1.md#40-08)　·　[验收标准 · Acceptance criteria](cards-86-1.md#21-12)

<a id="s12"></a>

### 86.12　告警与诊断 · Alerts

**作业 · Evidence**　异常告警样本 · alert sample

用“日志”完成异常告警样本，再用“故障时间线”指出一处需要复查的决定。

Use log to produce this evidence — alert sample. Use fault timeline to flag one decision for review.

[日志 · Log](cards-86-1.md#x40-3a)　·　[指标 · Metric](cards-86-1.md#x40-3b)　·　[告警阈值 · Alert threshold](cards-86-1.md#40-05)　·　[事后复盘 · Post-incident review](cards-86-1.md#40-07)　·　[故障现象描述 · Fault description](cards-86-1.md#60-01)　·　[故障时间线 · Fault timeline](cards-86-1.md#60-03)

<a id="s13"></a>

### 86.13　维护与升级 · Maintenance

**作业 · Evidence**　升级回退表 · rollback sheet

用“巡检记录”完成升级回退表，再用“变更日志”指出一处需要复查的决定。

Use inspection log to produce this evidence — rollback sheet. Use changelog to flag one decision for review.

[巡检记录 · Inspection log](cards-86-1.md#60-05)　·　[维护周期 · Maintenance interval](cards-86-1.md#44-14)　·　[向后兼容 · Backward compatibility](cards-86-1.md#06-17)　·　[变更日志 · Changelog](cards-86-1.md#05-14)

<a id="s14"></a>

### 86.14　迁移和退役 · Migration and retirement

**作业 · Evidence**　旧设备退役清单 · retirement list

用“数据迁移”完成旧设备退役清单，再用“交接清单”指出一处需要复查的决定。

Use schema migration to produce this evidence — retirement list. Use handover checklist to flag one decision for review.

[数据迁移 · Schema migration](cards-86-1.md#t61-24)　·　[并行运行 · Parallel run](cards-86-1.md#t70-05)　·　[切换窗口 · Cutover window](cards-86-1.md#t70-06)　·　[交接清单 · Handover checklist](cards-86-1.md#20-14)

## 交付前 · Before handover

请另一人只看交付包，重做“备份后修改了第三张图”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “The third image changes after backup”. Record observations, unresolved risks, owners and next review date.

[85　智能家居系统搭建 · Smart home systems](project-85.md) · [87　自动化办公系统 · Office automation](project-87.md)　·　[总目录 · Projects](PROJECTS.md)
