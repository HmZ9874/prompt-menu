<a id="start"></a>

# 67　浏览器扩展与插件 · Browser extensions

[61–90 总目录 · Projects](PROJECTS.md)　/　[验收 · Test](#check)　/　[课程 · Courses](#study)　/　[术语菜单 · Menu](#menu)

**给长文页面做本地阅读目录 · Build an on-device article outline**

16 个小分区 · units　/　68 张图解卡 · illustrated cards　/　[67.01–67.16](cards-67-1.md)

## 从零到交付 · From scratch to handover

1. **备料 · Prepare**　用两张自制网页做样本，一张有多级标题，一张无标题。<br>
   Make two fixtures, one with nested headings and one without headings.

2. **试作 · Prototype**　点击扩展按钮时在获准的当前页列标题，点条目跳转。无需把正文发出设备。<br>
   On an authorised page, list headings on demand and jump to selections. Keep content on device.

3. **测试 · Test**　重复打开不能新增第二个侧栏。页面无标题时说明原因，关闭后焦点回到原位置。<br>
   Reopen without duplicating the panel. Explain an empty outline and return focus on close.

4. **交付 · Deliver**　可加载样包、权限逐项用途、键盘测试、商店说明和卸载复查包<br>
   loadable package, permission rationale, keyboard test, listing and uninstall checks

[Chrome · 内容脚本 / Content scripts](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts)

## 三档项目提示词 · Project prompts

**初阶 · Beginner**　我是新手，想给长文页面做本地阅读目录。用两张自制网页做样本，一张有多级标题，一张无标题。带我做第一个样例，标出需要我提供的材料。

I am new to this. Help me with this goal — Build an on-device article outline. Make two fixtures, one with nested headings and one without headings. Walk through the first example and identify inputs I need to supply.

**中阶 · Intermediate**　根据[我的初稿]，点击扩展按钮时在获准的当前页列标题，点条目跳转。无需把正文发出设备。逐步列出输入、操作、预期结果，说明哪一步能交给别人独立试用。

Use [my draft]. On an authorised page, list headings on demand and jump to selections. Keep content on device. List inputs, actions and expected results. Identify when an independent tester can start.

**高阶 · Advanced**　你是扩展开发者，请复核[试作与原始记录]。重复打开不能新增第二个侧栏。页面无标题时说明原因，关闭后焦点回到原位置。再考虑一个变化——页面上有两个“方法”标题。解释为什么这样测试，区分预测和实测，列出通过、返工或暂停的依据。验收材料包括可加载样包、权限逐项用途、键盘测试、商店说明和卸载复查包。

Act as an extension developer. Review [prototype and raw notes]. Reopen without duplicating the panel. Explain an empty outline and return focus on close. Add a stress case — Two headings both read Method. Justify the test, separate predictions from observations and define acceptance, revision and stop criteria. Review loadable package, permission rationale, keyboard test, listing and uninstall checks.

**专业判断 · Professional reasoning**　标题文本无法唯一定位元素。稳定目标和可逆跳转能保住读者的位置。

Labels alone cannot identify nodes. Stable targets and reversible jumps protect reading position.

<a id="check"></a>

## 换一个条件 · Change one condition

**练习情境 · Scenario**　页面上有两个“方法”标题 · Two headings both read Method

<details><summary>先自己推演，再看参考答案 · Try first, then reveal the worked answer</summary>

第二条应跳到第二处。重开后只有一个面板，关闭回到触发点。

The second link reaches the second heading. Reopen to one panel and restore focus on close.

**为什么 · Why**　标题文本无法唯一定位元素。稳定目标和可逆跳转能保住读者的位置。 · Labels alone cannot identify nodes. Stable targets and reversible jumps protect reading position.

</details>

<a id="study"></a>

## 课程与论文怎样改变做法 · From teaching and research to practice

- [斯坦福大学 CS193X 扩展作业 · Stanford CS193X extension assignment](https://web.stanford.edu/class/archive/cs/cs193x/cs193x.1176/homework/2-quiz-ext)
- [哈佛大学 CS50 · 网络安全导论 / Harvard CS50 · Introduction to cybersecurity](https://cs50.harvard.edu/cybersecurity/)
- [哈佛大学数字无障碍团队 · 设计系统审查 / Harvard Digital Accessibility · Design system audit](https://accessibility.huit.harvard.edu/auditing-design-systems-accessibility)

把网页交互作业与权限清单结合。先画宿主页与弹窗之间的边界，逐项说明缺少权限时仍可完成什么。历史作业用于分析职责，发布规范另查官方文档。

Combine a browser assignment with a permission inventory. Draw page and popup boundaries. Identify features still available when access is declined. Use current official release guidance for packaging.

**[P67](PROJECT-RESEARCH.md#p67)** · [AXECC: Benchmarking the Privacy and Accessibility Impact of Browser Extensions](https://doi.org/10.1145/3805701) · ACM Transactions on Privacy and Security · 2026

AXECC 同时关注扩展对隐私与无障碍的影响。用相同样页比较开关前后的键盘路径及声明的数据使用。不能据此认证任意第三方扩展。

AXECC considers privacy and accessibility together. Compare keyboard paths and declared data use on the same fixture with the extension on and off. This cannot certify another extension.

**对读 · Compare**　[R66 部门差异 · Department variation](STUDIO-RESEARCH.md#r66)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)　·　[R06 可运行与可维护 · Application evaluation](STUDIO-RESEARCH.md#r06)

<a id="menu"></a>

## 术语菜单 · Unit and term menu

沿上面的四步完成首版。按需求选下方专题。点击术语打开图、白话解释、三档提示词和判断依据。<br>
Build a first version in the four steps above. Pick relevant units below. Each linked card includes a diagram, definition, prompts and reasoning.

[67.01 单一用途 · Single purpose](#s01) · [67.02 扩展结构 · Extension structure](#s02) · [67.03 访问范围 · Site access](#s03) · [67.04 文档结构 · Document structure](#s04) · [67.05 层级提取 · Heading extraction](#s05) · [67.06 弹窗与侧栏 · Popup and panel](#s06) · [67.07 键盘跳转 · Keyboard navigation](#s07) · [67.08 动态页面 · Dynamic pages](#s08) · [67.09 跨组件消息 · Inter-component messages](#s09) · [67.10 后台生命周期 · Background lifecycle](#s10) · [67.11 偏好存储 · Preferences](#s11) · [67.12 竞态与故障 · Races and errors](#s12) · [67.13 大文档性能 · Large documents](#s13) · [67.14 测试页面与复现 · Fixtures and reproduction](#s14) · [67.15 打包与审查 · Packaging and review](#s15) · [67.16 版本与回退 · Releases and rollback](#s16)

<a id="s01"></a>

### 67.01　单一用途 · Single purpose

**作业 · Evidence**　单句用途说明 · one-sentence purpose

用“验收标准”完成单句用途说明，再用“最小可行产品”指出一处需要复查的决定。

Use acceptance criteria to produce this evidence — one-sentence purpose. Use minimum viable product · MVP to flag one decision for review.

[验收标准 · Acceptance criteria](cards-67-1.md#05-09)　·　[用户故事 · User story](cards-67-1.md#05-10)　·　[范围裁剪 · Scope reduction](cards-67-1.md#o16-11)　·　[最小可行产品 · Minimum viable product · MVP](cards-67-1.md#o16-21)

<a id="s02"></a>

### 67.02　扩展结构 · Extension structure

**作业 · Evidence**　文件与职责图 · file responsibilities

用“扩展清单”完成文件与职责图，再用“运行时依赖”指出一处需要复查的决定。

Use extension manifest to produce this evidence — file responsibilities. Use runtime dependency to flag one decision for review.

[扩展清单 · Extension manifest](cards-67-1.md#t67-01)　·　[入口点 · Entry point](cards-67-1.md#06-01)　·　[运行时依赖 · Runtime dependency](cards-67-1.md#06-06)

<a id="s03"></a>

### 67.03　访问范围 · Site access

**作业 · Evidence**　授权前后功能表 · access comparison

用“站点访问范围”完成授权前后功能表，再用“数据最小化”指出一处需要复查的决定。

Use host access scope to produce this evidence — access comparison. Use data minimization to flag one decision for review.

[站点访问范围 · Host access scope](cards-67-1.md#t67-06)　·　[最小权限原则 · Least privilege](cards-67-1.md#06-07)　·　[数据最小化 · Data minimization](cards-67-1.md#40-12)

<a id="s04"></a>

### 67.04　文档结构 · Document structure

**作业 · Evidence**　多级标题样页 · heading fixture

用“内容脚本”完成多级标题样页，再用“标签结构”指出一处需要复查的决定。

Use content script to produce this evidence — heading fixture. Use tagged structure to flag one decision for review.

[内容脚本 · Content script](cards-67-1.md#t67-02)　·　[语义化标记 · Semantic HTML](cards-67-1.md#o16-31)　·　[文档对象模型 · DOM](cards-67-1.md#o16-58)　·　[标签结构 · Tagged structure](cards-67-1.md#56-08)

<a id="s05"></a>

### 67.05　层级提取 · Heading extraction

**作业 · Evidence**　重复标题索引 · duplicate heading index

用“唯一标识符”完成重复标题索引，再用“文本锚点”指出一处需要复查的决定。

Use unique identifier to produce this evidence — duplicate heading index. Use text anchor to flag one decision for review.

[唯一标识符 · Unique identifier](cards-67-1.md#o16-46)　·　[数组 · Array](cards-67-1.md#o16-47)　·　[映射表 · Map](cards-67-1.md#o16-49)　·　[集合 · Set](cards-67-1.md#o16-50)　·　[文本锚点 · Text anchor](cards-67-1.md#10-02)

[↑ 菜单 · Menu](#menu)

<a id="s06"></a>

### 67.06　弹窗与侧栏 · Popup and panel

**作业 · Evidence**　面板空状态 · empty panel

用“扩展弹窗”完成面板空状态，再用“组件变体”指出一处需要复查的决定。

Use action popup to produce this evidence — empty panel. Use component variant to flag one decision for review.

[扩展弹窗 · Action popup](cards-67-1.md#t67-03)　·　[视觉层级 · Visual hierarchy](cards-67-1.md#x37-1b)　·　[空状态 · Empty state](cards-67-1.md#37-08)　·　[组件变体 · Component variant](cards-67-1.md#37-10)

<a id="s07"></a>

### 67.07　键盘跳转 · Keyboard navigation

**作业 · Evidence**　跳转和关闭的焦点轨迹 · focus path

用“焦点顺序”完成跳转和关闭的焦点轨迹，再用“动态播报区”指出一处需要复查的决定。

Use focus order to produce this evidence — focus path. Use ARIA live region to flag one decision for review.

[焦点顺序 · Focus order](cards-67-1.md#56-05)　·　[对比度 · Contrast ratio](cards-67-1.md#56-07)　·　[焦点管理 · Focus management](cards-67-1.md#o16-37)　·　[焦点指示器 · Focus indicator](cards-67-1.md#o16-38)　·　[可访问名称 · Accessible name](cards-67-1.md#o16-39)　·　[动态播报区 · ARIA live region](cards-67-1.md#o16-40)

<a id="s08"></a>

### 67.08　动态页面 · Dynamic pages

**作业 · Evidence**　动态插入标题测试 · late heading test

用“响应式更新”完成动态插入标题测试，再用“路由”指出一处需要复查的决定。

Use reactive update to produce this evidence — late heading test. Use routing to flag one decision for review.

[响应式更新 · Reactive update](cards-67-1.md#o16-13)　·　[防抖 · Debounce](cards-67-1.md#o16-43)　·　[节流 · Throttle](cards-67-1.md#o16-44)　·　[事件冒泡 · Event bubbling](cards-67-1.md#o16-55)　·　[事件委托 · Event delegation](cards-67-1.md#o16-56)　·　[路由 · Routing](cards-67-1.md#t61-22)

<a id="s09"></a>

### 67.09　跨组件消息 · Inter-component messages

**作业 · Evidence**　消息样本 · message sample

用“消息传递”完成消息样本，再用“反序列化”指出一处需要复查的决定。

Use message passing to produce this evidence — message sample. Use deserialization to flag one decision for review.

[消息传递 · Message passing](cards-67-1.md#t67-04)　·　[参数校验 · Parameter validation](cards-67-1.md#11-05)　·　[序列化 · Serialization](cards-67-1.md#o16-53)　·　[反序列化 · Deserialization](cards-67-1.md#o16-54)

<a id="s10"></a>

### 67.10　后台生命周期 · Background lifecycle

**作业 · Evidence**　休眠重开记录 · wake-up trace

用“扩展服务工作线程”完成休眠重开记录，再用“资源释放”指出一处需要复查的决定。

Use extension service worker to produce this evidence — wake-up trace. Use resource cleanup to flag one decision for review.

[扩展服务工作线程 · Extension service worker](cards-67-1.md#t67-05)　·　[生命周期钩子 · Lifecycle hook](cards-67-1.md#06-05)　·　[生命周期 · Lifecycle](cards-67-1.md#o17-18)　·　[事件监听器 · Event listener](cards-67-1.md#o17-19)　·　[资源释放 · Resource cleanup](cards-67-1.md#o17-32)

[↑ 菜单 · Menu](#menu)

<a id="s11"></a>

### 67.11　偏好存储 · Preferences

**作业 · Evidence**　设置恢复记录 · restored preferences

用“本地持久化”完成设置恢复记录，再用“数据最小化”指出一处需要复查的决定。

Use local persistence to produce this evidence — restored preferences. Use data minimization to flag one decision for review.

[本地持久化 · Local persistence](cards-67-1.md#o16-15)　·　[内存状态 · In-memory state](cards-67-1.md#o16-25)　·　[数据最小化 · Data minimization](cards-67-1.md#40-12)

<a id="s12"></a>

### 67.12　竞态与故障 · Races and errors

**作业 · Evidence**　旧响应丢弃证据 · stale response check

用“异步任务”完成旧响应丢弃证据，再用“超时”指出一处需要复查的决定。

Use async task to produce this evidence — stale response check. Use timeout to flag one decision for review.

[异步任务 · Async task](cards-67-1.md#o16-59)　·　[异步结果对象 · Promise](cards-67-1.md#o16-60)　·　[异步等待 · Async/await](cards-67-1.md#o16-61)　·　[竞态条件 · Race condition](cards-67-1.md#o16-62)　·　[请求序号 · Request sequence number](cards-67-1.md#o16-63)　·　[状态机 · State machine](cards-67-1.md#o16-64)　·　[异常传播 · Error propagation](cards-67-1.md#o16-65)　·　[超时 · Timeout](cards-67-1.md#o17-74)

<a id="s13"></a>

### 67.13　大文档性能 · Large documents

**作业 · Evidence**　长文响应计时 · long article timing

用“时间复杂度”完成长文响应计时，再用“空间复杂度”指出一处需要复查的决定。

Use time complexity to produce this evidence — long article timing. Use space complexity to flag one decision for review.

[时间复杂度 · Time complexity](cards-67-1.md#06-02)　·　[空间复杂度 · Space complexity](cards-67-1.md#o16-72)

<a id="s14"></a>

### 67.14　测试页面与复现 · Fixtures and reproduction

**作业 · Evidence**　无标题回归样页 · no-heading fixture

用“最小可复现示例”完成无标题回归样页，再用“边界条件”指出一处需要复查的决定。

Use minimal reproducible example · MRE to produce this evidence — no-heading fixture. Use edge case to flag one decision for review.

[最小可复现示例 · Minimal reproducible example · MRE](cards-67-1.md#o17-6)　·　[复现步骤 · Steps to reproduce](cards-67-1.md#o17-10)　·　[测试夹具 · Test fixture](cards-67-1.md#o17-26)　·　[差分测试 · Differential testing](cards-67-1.md#o17-64)　·　[边界条件 · Edge case](cards-67-1.md#06-12)

<a id="s15"></a>

### 67.15　打包与审查 · Packaging and review

**作业 · Evidence**　发布包权限说明 · package permissions

用“构建产物”完成发布包权限说明，再用“数据流图”指出一处需要复查的决定。

Use build artifact to produce this evidence — package permissions. Use data flow diagram to flag one decision for review.

[构建产物 · Build artifact](cards-67-1.md#t61-39)　·　[依赖锁定 · Dependency lock](cards-67-1.md#40-11)　·　[语义化版本 · Semantic versioning](cards-67-1.md#06-13)　·　[数据流图 · Data flow diagram](cards-67-1.md#54-09)

[↑ 菜单 · Menu](#menu)

<a id="s16"></a>

### 67.16　版本与回退 · Releases and rollback

**作业 · Evidence**　停用后的宿主页检查 · host page after disable

用“变更日志”完成停用后的宿主页检查，再用“回滚”指出一处需要复查的决定。

Use changelog to produce this evidence — host page after disable. Use rollback to flag one decision for review.

[变更日志 · Changelog](cards-67-1.md#05-14)　·　[向后兼容 · Backward compatibility](cards-67-1.md#06-17)　·　[回滚 · Rollback](cards-67-1.md#o17-27)

## 交付前 · Before handover

请另一人只看交付包，重做“页面上有两个“方法”标题”这一题。记录实际结果、未解决的风险、负责人和下一次检查日期。

Give another reader only the handover package. Ask them to repeat “Two headings both read Method”. Record observations, unresolved risks, owners and next review date.

[66　SaaS 产品开发 · SaaS products](project-66.md) · [68　游戏完整项目开发 · Game production](project-68.md)　·　[总目录 · Projects](PROJECTS.md)
