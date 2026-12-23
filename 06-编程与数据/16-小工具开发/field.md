<a id="zh"></a>

[English](#english) · [小工具开发](README.md#zh) · [TERMS](../../TERMS.md#zh-t16) · [图解 · Visual guide](../../GUIDE.md#f16)

# 小工具开发 · 图解与专业术语 (40)

[界面与交互](#zh-g1) · [数据与事件](#zh-g2) · [异步与工程验证](#zh-g3)

![先选A再选B。B先完成并显示，迟到的A不能覆盖它。](guide.svg)

先选A再选B。B先完成并显示，迟到的A不能覆盖它。　[竞态条件](field.md#zh-p30)

先点分组，再按术语找练习。初阶从例子入手，中阶指定操作，高阶要求判断与取舍。复制任意一档时换成自己的材料。

延伸阅读　[MDN · Events](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Events) · [MDN · aria-live](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live)

<a id="zh-g1"></a>

## 1　界面与交互 · 12

**案例**　用原生网页做本地待办清单，能添加、完成、筛选任务。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [用户故事](#zh-p01) | User story | 以角色目标说明需求 |
| [线框图](#zh-p02) | Wireframe | 只示意功能布局的草图 |
| [交互原型](#zh-p03) | Interactive prototype | 可模拟操作的界面 |
| [可发现性](#zh-p04) | Discoverability | 功能能否被找到 |
| [焦点管理](#zh-p05) | Focus management | 决定操作后键盘落点 |
| [焦点指示器](#zh-p06) | Focus indicator | 显示键盘当前所在 |
| [可访问名称](#zh-p07) | Accessible name | 辅助技术识别控件的名称 |
| [动态播报区](#zh-p08) | ARIA live region | 辅助技术可获知更新的区域 |
| [内联校验](#zh-p09) | Inline validation | 在字段附近显示问题 |
| [乐观更新](#zh-p10) | Optimistic update | 确认写入前先改界面 |
| [防抖](#zh-p11) | Debounce | 等输入暂停再执行 |
| [节流](#zh-p12) | Throttle | 限制单位时间调用频率 |

<a id="zh-check1"></a>

**专业核对**　如果纯键盘无法找到添加后的任务，鼠标点击成功并不能证明流程完整。

<a id="zh-g2"></a>

## 2　数据与事件 · 14

**案例**　用JavaScript写本地购物清单，允许同名条目，含名称、数量和已购标记。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [数据模型](#zh-p13) | Data model | 字段及关系的约定 |
| [唯一标识符](#zh-p14) | Unique identifier | 区分对象的稳定编号 |
| [数组](#zh-p15) | Array | 按顺序存放的集合 |
| [对象](#zh-p16) | Object | 把相关属性组合在一起 |
| [映射表](#zh-p17) | Map | 用键查找值的结构 |
| [集合](#zh-p18) | Set | 不重复值的容器 |
| [不可变更新](#zh-p19) | Immutable update | 返回新值保留旧值 |
| [派生状态](#zh-p20) | Derived state | 从现有数据算出的值 |
| [序列化](#zh-p21) | Serialization | 把数据转成可保存形式 |
| [反序列化](#zh-p22) | Deserialization | 从保存形式还原数据 |
| [事件冒泡](#zh-p23) | Event bubbling | 事件由目标沿祖先传播 |
| [事件委托](#zh-p24) | Event delegation | 父级统一处理后代事件 |
| [闭包](#zh-p25) | Closure | 函数保留对外部词法环境的访问 |
| [文档对象模型](#zh-p26) | DOM | 页面节点组成的树 |

<a id="zh-check2"></a>

**专业核对**　两个同名条目需要两个稳定编号。删掉第一项后也应能更新第二项。

<a id="zh-g3"></a>

## 3　异步与工程验证 · 14

**案例**　做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [异步任务](#zh-p27) | Async task | 结果稍后到达的工作 |
| [异步结果对象](#zh-p28) | Promise | 表示未来成功或失败的对象 |
| [异步等待](#zh-p29) | Async/await | 顺序书写异步流程 |
| [竞态条件](#zh-p30) | Race condition | 结果依赖非确定顺序 |
| [请求序号](#zh-p31) | Request sequence number | 给每次请求递增编号 |
| [状态机](#zh-p32) | State machine | 允许的状态及转换 |
| [异常传播](#zh-p33) | Error propagation | 错误沿调用关系传递 |
| [单元测试](#zh-p34) | Unit test | 独立验证小模块 |
| [集成测试](#zh-p35) | Integration test | 验证多个部件协作 |
| [端到端测试](#zh-p36) | End-to-end test | 从用户操作到最终结果 |
| [测试替身](#zh-p37) | Test double | 在测试中代替真实依赖 |
| [依赖注入](#zh-p38) | Dependency injection | 由外部提供依赖 |
| [重构](#zh-p39) | Refactoring | 保持行为改内部结构 |
| [空间复杂度](#zh-p40) | Space complexity | 输入变大时内存需求的趋势 |

<a id="zh-check3"></a>

**专业核对**　最终应显示第二个文件。较早请求晚到时，连错误提示也不能覆盖最新结果。

<a id="zh-p01"></a>

### 01　用户故事 · User story

[English](#en-p01) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　以角色目标说明需求。

![用户故事示意图，以角色目标说明需求](figures/16-33.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「用户故事」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「用户故事」，
写忙碌值班员的一次操作。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。写忙碌值班员的一次操作。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「用户故事」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　限定必要功能。 [核对本组案例](#zh-check1)

<a id="zh-p02"></a>

### 02　线框图 · Wireframe

[English](#en-p02) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　只示意功能布局的草图。

![线框图示意图，只示意功能布局的草图](figures/16-34.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「线框图」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「线框图」，
画输入与结果位置。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。画输入与结果位置。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「线框图」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　先验证操作动线。 [核对本组案例](#zh-check1)

<a id="zh-p03"></a>

### 03　交互原型 · Interactive prototype

[English](#en-p03) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　可模拟操作的界面。

![交互原型示意图，可模拟操作的界面](figures/16-35.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「交互原型」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「交互原型」，
演示添加再完成。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。演示添加再完成。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「交互原型」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　暴露状态遗漏。 [核对本组案例](#zh-check1)

<a id="zh-p04"></a>

### 04　可发现性 · Discoverability

[English](#en-p04) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　功能能否被找到。

![可发现性示意图，功能能否被找到](figures/16-36.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「可发现性」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可发现性」，
让筛选入口可见。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。让筛选入口可见。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「可发现性」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　隐藏功能易被忽略。 [核对本组案例](#zh-check1)

<a id="zh-p05"></a>

### 05　焦点管理 · Focus management

[English](#en-p05) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　决定操作后键盘落点。

![焦点管理示意图，决定操作后键盘落点](figures/16-37.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「焦点管理」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点管理」，
完成后移向下一项。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。完成后移向下一项。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「焦点管理」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　避免焦点丢失。 [核对本组案例](#zh-check1)

<a id="zh-p06"></a>

### 06　焦点指示器 · Focus indicator

[English](#en-p06) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　显示键盘当前所在。

![焦点指示器示意图，显示键盘当前所在](figures/16-38.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「焦点指示器」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「焦点指示器」，
标出按钮外框。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。标出按钮外框。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「焦点指示器」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　方便定位。 [核对本组案例](#zh-check1)

<a id="zh-p07"></a>

### 07　可访问名称 · Accessible name

[English](#en-p07) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　辅助技术识别控件的名称。

![可访问名称示意图，辅助技术识别控件的名称](figures/16-39.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「可访问名称」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「可访问名称」，
为每个删除键带上任务名。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。为每个删除键带上任务名。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「可访问名称」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　区分同名操作。 [核对本组案例](#zh-check1)

<a id="zh-p08"></a>

### 08　动态播报区 · ARIA live region

[English](#en-p08) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　辅助技术可获知更新的区域。

![动态播报区示意图，辅助技术可获知更新的区域](figures/16-40.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「动态播报区」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「动态播报区」，
用礼貌级别提示剩余数。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。用礼貌级别提示剩余数。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「动态播报区」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　不必夺取焦点。 [核对本组案例](#zh-check1)

<a id="zh-p09"></a>

### 09　内联校验 · Inline validation

[English](#en-p09) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　在字段附近显示问题。

![内联校验示意图，在字段附近显示问题](figures/16-41.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「内联校验」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「内联校验」，
空项就地提示。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。空项就地提示。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「内联校验」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　便于定位修改。 [核对本组案例](#zh-check1)

<a id="zh-p10"></a>

### 10　乐观更新 · Optimistic update

[English](#en-p10) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　确认写入前先改界面。

![乐观更新示意图，确认写入前先改界面](figures/16-42.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「乐观更新」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「乐观更新」，
模拟保存失败恢复。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。模拟保存失败恢复。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「乐观更新」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　界面可能领先存储。 [核对本组案例](#zh-check1)

<a id="zh-p11"></a>

### 11　防抖 · Debounce

[English](#en-p11) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　等输入暂停再执行。

![防抖示意图，等输入暂停再执行](figures/16-43.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「防抖」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「防抖」，
停止输入后再筛选。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。停止输入后再筛选。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「防抖」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　合并连续触发。 [核对本组案例](#zh-check1)

<a id="zh-p12"></a>

### 12　节流 · Throttle

[English](#en-p12) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　限制单位时间调用频率。

![节流示意图，限制单位时间调用频率](figures/16-44.png)

**初阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。
用「节流」做一个简单示范。
```

**中阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。围绕「节流」，
限制滚动统计刷新。展示关键一步和预期结果。
```

**高阶**

```text
用原生网页做本地待办清单，能添加、完成、筛选任务。限制滚动统计刷新。
给最小可运行片段，列鼠标与纯键盘操作结果和一次失败恢复。
结合本例解释为什么这样用「节流」，再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　连续滚动仍有反馈。 [核对本组案例](#zh-check1)

<a id="zh-p13"></a>

### 13　数据模型 · Data model

[English](#en-p13) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　字段及关系的约定。

![数据模型示意图，字段及关系的约定](figures/16-45.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「数据模型」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「数据模型」，定义一条记录。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。定义一条记录。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「数据模型」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　界面和存储需一致。 [核对本组案例](#zh-check2)

<a id="zh-p14"></a>

### 14　唯一标识符 · Unique identifier

[English](#en-p14) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　区分对象的稳定编号。

![唯一标识符示意图，区分对象的稳定编号](figures/16-46.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「唯一标识符」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「唯一标识符」，按ID更新。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。按ID更新。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「唯一标识符」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　名称可以相同。 [核对本组案例](#zh-check2)

<a id="zh-p15"></a>

### 15　数组 · Array

[English](#en-p15) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　按顺序存放的集合。

![数组示意图，按顺序存放的集合](figures/16-47.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「数组」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「数组」，保留添加顺序。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。保留添加顺序。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「数组」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　位置可变化。 [核对本组案例](#zh-check2)

<a id="zh-p16"></a>

### 16　对象 · Object

[English](#en-p16) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　把相关属性组合在一起。

![对象示意图，把相关属性组合在一起](figures/16-48.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「对象」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「对象」，让数量跟随名称。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。让数量跟随名称。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「对象」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　防止平行数组错位。 [核对本组案例](#zh-check2)

<a id="zh-p17"></a>

### 17　映射表 · Map

[English](#en-p17) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　用键查找值的结构。

![映射表示意图，用键查找值的结构](figures/16-49.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「映射表」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「映射表」，按编号取条目。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。按编号取条目。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「映射表」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　无需依赖可变排序。 [核对本组案例](#zh-check2)

<a id="zh-p18"></a>

### 18　集合 · Set

[English](#en-p18) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　不重复值的容器。

![集合示意图，不重复值的容器](figures/16-50.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「集合」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「集合」，存已购编号。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。存已购编号。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「集合」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　重复标记不叠加。 [核对本组案例](#zh-check2)

<a id="zh-p19"></a>

### 19　不可变更新 · Immutable update

[English](#en-p19) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　返回新值保留旧值。

![不可变更新示意图，返回新值保留旧值](figures/16-51.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「不可变更新」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「不可变更新」，保留修改前快照。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。保留修改前快照。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「不可变更新」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　方便撤销。 [核对本组案例](#zh-check2)

<a id="zh-p20"></a>

### 20　派生状态 · Derived state

[English](#en-p20) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　从现有数据算出的值。

![派生状态示意图，从现有数据算出的值](figures/16-52.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「派生状态」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「派生状态」，计算未买总数。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。计算未买总数。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「派生状态」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　避免重复维护。 [核对本组案例](#zh-check2)

<a id="zh-p21"></a>

### 21　序列化 · Serialization

[English](#en-p21) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　把数据转成可保存形式。

![序列化示意图，把数据转成可保存形式](figures/16-53.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「序列化」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「序列化」，把条目转成JSON。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。把条目转成JSON。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「序列化」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　对象需跨存储边界。 [核对本组案例](#zh-check2)

<a id="zh-p22"></a>

### 22　反序列化 · Deserialization

[English](#en-p22) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　从保存形式还原数据。

![反序列化示意图，从保存形式还原数据](figures/16-54.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「反序列化」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「反序列化」，读取后验证字段。展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。读取后验证字段。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「反序列化」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　语法正确也可能缺项。 [核对本组案例](#zh-check2)

<a id="zh-p23"></a>

### 23　事件冒泡 · Event bubbling

[English](#en-p23) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　事件由目标沿祖先传播。

![事件冒泡示意图，事件由目标沿祖先传播](figures/16-55.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「事件冒泡」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「事件冒泡」，记录点击经过的层级。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。记录点击经过的层级。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「事件冒泡」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　嵌套可能重复响应。 [核对本组案例](#zh-check2)

<a id="zh-p24"></a>

### 24　事件委托 · Event delegation

[English](#en-p24) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　父级统一处理后代事件。

![事件委托示意图，父级统一处理后代事件](figures/16-56.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「事件委托」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「事件委托」，在列表监听新增行。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。在列表监听新增行。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「事件委托」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　动态行无需逐个绑定。 [核对本组案例](#zh-check2)

<a id="zh-p25"></a>

### 25　闭包 · Closure

[English](#en-p25) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　函数保留对外部词法环境的访问。

![闭包示意图，函数保留对外部词法环境的访问](figures/16-57.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「闭包」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「闭包」，让处理器捕获稳定ID。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。让处理器捕获稳定ID。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「闭包」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　避免错用变化下标。 [核对本组案例](#zh-check2)

<a id="zh-p26"></a>

### 26　文档对象模型 · DOM

[English](#en-p26) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　页面节点组成的树。

![文档对象模型示意图，页面节点组成的树](figures/16-58.png)

**初阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。用「文档对象模型」做一个简单示范。
```

**中阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。围绕「文档对象模型」，只更新目标行。
展示关键一步和预期结果。
```

**高阶**

```text
用JavaScript写本地购物清单，允许同名条目，含名称、
数量和已购标记。只更新目标行。给数据样例和最小实现，
测试两个同名条目只改第二个。结合本例解释为什么这样用「文档对象模型」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　保留其他输入状态。 [核对本组案例](#zh-check2)

<a id="zh-p27"></a>

### 27　异步任务 · Async task

[English](#en-p27) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　结果稍后到达的工作。

![异步任务示意图，结果稍后到达的工作](figures/16-59.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「异步任务」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「异步任务」，标出发起和完成顺序。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
标出发起和完成顺序。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「异步任务」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　两种顺序可能相反。 [核对本组案例](#zh-check3)

<a id="zh-p28"></a>

### 28　异步结果对象 · Promise

[English](#en-p28) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　表示未来成功或失败的对象。

![异步结果对象示意图，表示未来成功或失败的对象](figures/16-60.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「异步结果对象」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「异步结果对象」，处理两种结果。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
处理两种结果。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「异步结果对象」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　失败也需更新界面。 [核对本组案例](#zh-check3)

<a id="zh-p29"></a>

### 29　异步等待 · Async/await

[English](#en-p29) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　顺序书写异步流程。

![异步等待示意图，顺序书写异步流程](figures/16-61.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「异步等待」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「异步等待」，分开两次调用。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
分开两次调用。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「异步等待」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　单次等待不排列所有调用。 [核对本组案例](#zh-check3)

<a id="zh-p30"></a>

### 30　竞态条件 · Race condition

[English](#en-p30) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　结果依赖非确定顺序。

![竞态条件示意图，结果依赖非确定顺序](figures/16-62.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「竞态条件」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「竞态条件」，强制首个读取较慢。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
强制首个读取较慢。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「竞态条件」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　暴露过期覆盖。 [核对本组案例](#zh-check3)

<a id="zh-p31"></a>

### 31　请求序号 · Request sequence number

[English](#en-p31) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　给每次请求递增编号。

![请求序号示意图，给每次请求递增编号](figures/16-63.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「请求序号」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「请求序号」，只接受最新编号。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
只接受最新编号。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「请求序号」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　完成顺序不可控。 [核对本组案例](#zh-check3)

<a id="zh-p32"></a>

### 32　状态机 · State machine

[English](#en-p32) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　允许的状态及转换。

![状态机示意图，允许的状态及转换](figures/16-64.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「状态机」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「状态机」，列空闲读取成功失败。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
列空闲读取成功失败。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「状态机」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　防止状态冲突。 [核对本组案例](#zh-check3)

<a id="zh-p33"></a>

### 33　异常传播 · Error propagation

[English](#en-p33) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　错误沿调用关系传递。

![异常传播示意图，错误沿调用关系传递](figures/16-65.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「异常传播」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「异常传播」，指定哪层显示提示。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
指定哪层显示提示。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「异常传播」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　避免重复弹窗。 [核对本组案例](#zh-check3)

<a id="zh-p34"></a>

### 34　单元测试 · Unit test

[English](#en-p34) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　独立验证小模块。

![单元测试示意图，独立验证小模块](figures/16-66.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「单元测试」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「单元测试」，单测结果选择逻辑。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
单测结果选择逻辑。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「单元测试」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　失败容易定位。 [核对本组案例](#zh-check3)

<a id="zh-p35"></a>

### 35　集成测试 · Integration test

[English](#en-p35) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　验证多个部件协作。

![集成测试示意图，验证多个部件协作](figures/16-67.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「集成测试」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「集成测试」，联测选择与预览。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
联测选择与预览。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「集成测试」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　接口处容易错配。 [核对本组案例](#zh-check3)

<a id="zh-p36"></a>

### 36　端到端测试 · End-to-end test

[English](#en-p36) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　从用户操作到最终结果。

![端到端测试示意图，从用户操作到最终结果](figures/16-68.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「端到端测试」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「端到端测试」，验证最后显示文件名。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
验证最后显示文件名。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「端到端测试」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　内部通过仍可能显示错。 [核对本组案例](#zh-check3)

<a id="zh-p37"></a>

### 37　测试替身 · Test double

[English](#en-p37) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　在测试中代替真实依赖。

![测试替身示意图，在测试中代替真实依赖](figures/16-69.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「测试替身」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「测试替身」，用可控读取器。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用可控读取器。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「测试替身」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　稳定重现时序。 [核对本组案例](#zh-check3)

<a id="zh-p38"></a>

### 38　依赖注入 · Dependency injection

[English](#en-p38) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　由外部提供依赖。

![依赖注入示意图，由外部提供依赖](figures/16-70.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「依赖注入」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「依赖注入」，把读取函数当参数传入。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
把读取函数当参数传入。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「依赖注入」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　便于替换实现。 [核对本组案例](#zh-check3)

<a id="zh-p39"></a>

### 39　重构 · Refactoring

[English](#en-p39) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　保持行为改内部结构。

![重构示意图，保持行为改内部结构](figures/16-71.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「重构」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「重构」，分离读取和渲染。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
分离读取和渲染。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「重构」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　降低改动耦合。 [核对本组案例](#zh-check3)

<a id="zh-p40"></a>

### 40　空间复杂度 · Space complexity

[English](#en-p40) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　输入变大时内存需求的趋势。

![空间复杂度示意图，输入变大时内存需求的趋势](figures/16-72.png)

**初阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
用「空间复杂度」做一个简单示范。
```

**中阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
围绕「空间复杂度」，比较整文件与分块读取。展示关键一步和预期结果。
```

**高阶**

```text
做本地 CSV 预览器，连续选择两个样例文件，第二个先完成读取。
比较整文件与分块读取。给最小代码和可重复测试，模拟一次失败，
不能让旧结果覆盖新选择。结合本例解释为什么这样用「空间复杂度」，
再给出一个做法需要改变的条件。
```

**开发者为什么这样做**　大文件可能挤占内存。 [核对本组案例](#zh-check3)

[English](#english) · [小工具开发](README.md#zh) · [TERMS](../../TERMS.md#zh-t16) · [图解 · Visual guide](../../GUIDE.md#f16)

---

<a id="english"></a>

[简体中文](#zh) · [Building a utility](README.md#english) · [TERMS](../../TERMS.md#en-t16) · [图解 · Visual guide](../../GUIDE.md#f16)

# Building a utility · Illustrated terms (40)

[UI and interaction](#en-g1) · [Data and events](#en-g2) · [Async and testing](#en-g3)

![A starts before B. B finishes first and is displayed. Discard the late result from A.](guide.svg)

A starts before B. B finishes first and is displayed. Discard the late result from A.　[Race condition](field.md#en-p30)

Choose a group and a term. Start with an example, specify the operation, then ask for a decision and its limits. Replace the practice material with your own.

Further reading　[MDN · Events](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Events) · [MDN · aria-live](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live)

<a id="en-g1"></a>

## 1　UI and interaction · 12

**Practice case**　Build a local to-do list in vanilla HTML and JS with add, complete and filter.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [User story](#en-p01) | 用户故事 | Goal from a user's perspective |
| [Wireframe](#en-p02) | 线框图 | Structural layout sketch |
| [Interactive prototype](#en-p03) | 交互原型 | Working interaction model |
| [Discoverability](#en-p04) | 可发现性 | Ease of finding a control |
| [Focus management](#en-p05) | 焦点管理 | Controlling keyboard focus |
| [Focus indicator](#en-p06) | 焦点指示器 | Visible keyboard position |
| [Accessible name](#en-p07) | 可访问名称 | Control name for assistive tools |
| [ARIA live region](#en-p08) | 动态播报区 | Region announcing updates |
| [Inline validation](#en-p09) | 内联校验 | Feedback beside a field |
| [Optimistic update](#en-p10) | 乐观更新 | Updating UI before confirmation |
| [Debounce](#en-p11) | 防抖 | Run after activity pauses |
| [Throttle](#en-p12) | 节流 | Limit invocation rate |

<a id="en-check1"></a>

**Case check**　If keyboard users cannot find an added task, a successful mouse test leaves a gap.

<a id="en-g2"></a>

## 2　Data and events · 14

**Practice case**　Write a local JS shopping list with repeated names, quantities and purchased flags.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Data model](#en-p13) | 数据模型 | Field and relationship design |
| [Unique identifier](#en-p14) | 唯一标识符 | Stable item identity |
| [Array](#en-p15) | 数组 | Ordered collection |
| [Object](#en-p16) | 对象 | Named fields grouped together |
| [Map](#en-p17) | 映射表 | Keyed collection |
| [Set](#en-p18) | 集合 | Container of distinct values |
| [Immutable update](#en-p19) | 不可变更新 | Returning a new state |
| [Derived state](#en-p20) | 派生状态 | Value computed from source data |
| [Serialization](#en-p21) | 序列化 | Encoding data for storage |
| [Deserialization](#en-p22) | 反序列化 | Rebuilding saved data |
| [Event bubbling](#en-p23) | 事件冒泡 | Event travels up ancestors |
| [Event delegation](#en-p24) | 事件委托 | Ancestor handles descendant events |
| [Closure](#en-p25) | 闭包 | Function retaining lexical scope |
| [DOM](#en-p26) | 文档对象模型 | Tree of page nodes |

<a id="en-check2"></a>

**Case check**　Two identically named entries need distinct IDs. The second should still update after removing the first.

<a id="en-g3"></a>

## 3　Async and testing · 14

**Practice case**　Build a local CSV preview. Two sample files are selected and the second read finishes first.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Async task](#en-p27) | 异步任务 | Work completing later |
| [Promise](#en-p28) | 异步结果对象 | Object representing eventual outcome |
| [Async/await](#en-p29) | 异步等待 | Sequential syntax for asynchronous work |
| [Race condition](#en-p30) | 竞态条件 | Outcome depends on timing |
| [Request sequence number](#en-p31) | 请求序号 | Monotonic operation ID |
| [State machine](#en-p32) | 状态机 | Allowed states and transitions |
| [Error propagation](#en-p33) | 异常传播 | Errors travel through calls |
| [Unit test](#en-p34) | 单元测试 | Test of one component |
| [Integration test](#en-p35) | 集成测试 | Check component interaction |
| [End-to-end test](#en-p36) | 端到端测试 | Full user journey test |
| [Test double](#en-p37) | 测试替身 | Substitute for a dependency |
| [Dependency injection](#en-p38) | 依赖注入 | Dependencies supplied externally |
| [Refactoring](#en-p39) | 重构 | Restructure without behavior change |
| [Space complexity](#en-p40) | 空间复杂度 | How memory scales with input |

<a id="en-check3"></a>

**Case check**　File two must remain visible. Even a late error from the earlier request must not replace it.

<a id="en-p01"></a>

### 01　User story · 用户故事

[中文](#zh-p01) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Goal from a user's perspective.

![User story — Goal from a user's perspective](figures/16-33.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “User story” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “User story”. Describe a busy clerk’s action. Show the key
step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Describe a busy clerk’s action. Provide runnable minimal code, mouse
and keyboard outcomes and one failure recovery. Explain the choice of “User
story” and show where this rule could fail.
```

**Professional reasoning · Developer**　Bounds essential scope. [Check this case](#en-check1)

<a id="en-p02"></a>

### 02　Wireframe · 线框图

[中文](#zh-p02) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Structural layout sketch.

![Wireframe — Structural layout sketch](figures/16-34.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Wireframe” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Wireframe”. Sketch input and results. Show the key step
and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Sketch input and results. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of
“Wireframe” and show where this rule could fail.
```

**Professional reasoning · Developer**　Checks task flow early. [Check this case](#en-check1)

<a id="en-p03"></a>

### 03　Interactive prototype · 交互原型

[中文](#zh-p03) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Working interaction model.

![Interactive prototype — Working interaction model](figures/16-35.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Interactive prototype” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Interactive prototype”. Demo add then complete. Show the
key step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Demo add then complete. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of
“Interactive prototype” and show where this rule could fail.
```

**Professional reasoning · Developer**　Reveals missing states. [Check this case](#en-check1)

<a id="en-p04"></a>

### 04　Discoverability · 可发现性

[中文](#zh-p04) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Ease of finding a control.

![Discoverability — Ease of finding a control](figures/16-36.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Discoverability” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Discoverability”. Expose filters. Show the key step and
its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Expose filters. Provide runnable minimal code, mouse and keyboard
outcomes and one failure recovery. Explain the choice of “Discoverability”
and show where this rule could fail.
```

**Professional reasoning · Developer**　Hidden tools go unnoticed. [Check this case](#en-check1)

<a id="en-p05"></a>

### 05　Focus management · 焦点管理

[中文](#zh-p05) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Controlling keyboard focus.

![Focus management — Controlling keyboard focus](figures/16-37.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Focus management” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Focus management”. Focus the next item. Show the key step
and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus the next item. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of “Focus
management” and show where this rule could fail.
```

**Professional reasoning · Developer**　Prevents focus loss. [Check this case](#en-check1)

<a id="en-p06"></a>

### 06　Focus indicator · 焦点指示器

[中文](#zh-p06) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Visible keyboard position.

![Focus indicator — Visible keyboard position](figures/16-38.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Focus indicator” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Focus indicator”. Outline focused buttons. Show the key
step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Outline focused buttons. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of “Focus
indicator” and show where this rule could fail.
```

**Professional reasoning · Developer**　Makes navigation visible. [Check this case](#en-check1)

<a id="en-p07"></a>

### 07　Accessible name · 可访问名称

[中文](#zh-p07) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Control name for assistive tools.

![Accessible name — Control name for assistive tools](figures/16-39.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Accessible name” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Accessible name”. Name delete buttons by task. Show the
key step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Name delete buttons by task. Provide runnable minimal code, mouse
and keyboard outcomes and one failure recovery. Explain the choice of
“Accessible name” and show where this rule could fail.
```

**Professional reasoning · Developer**　Distinguishes repeated controls. [Check this case](#en-check1)

<a id="en-p08"></a>

### 08　ARIA live region · 动态播报区

[中文](#zh-p08) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Region announcing updates.

![ARIA live region — Region announcing updates](figures/16-40.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “ARIA live region” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “ARIA live region”. Announce remaining count politely. Show
the key step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Announce remaining count politely. Provide runnable minimal code,
mouse and keyboard outcomes and one failure recovery. Explain the choice of
“ARIA live region” and show where this rule could fail.
```

**Professional reasoning · Developer**　Avoids stealing focus. [Check this case](#en-check1)

<a id="en-p09"></a>

### 09　Inline validation · 内联校验

[中文](#zh-p09) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Feedback beside a field.

![Inline validation — Feedback beside a field](figures/16-41.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Inline validation” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Inline validation”. Flag blank entries beside input. Show
the key step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Flag blank entries beside input. Provide runnable minimal code,
mouse and keyboard outcomes and one failure recovery. Explain the choice of
“Inline validation” and show where this rule could fail.
```

**Professional reasoning · Developer**　Localizes correction. [Check this case](#en-check1)

<a id="en-p10"></a>

### 10　Optimistic update · 乐观更新

[中文](#zh-p10) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Updating UI before confirmation.

![Optimistic update — Updating UI before confirmation](figures/16-42.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Optimistic update” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Optimistic update”. Simulate failed save and restore. Show
the key step and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Simulate failed save and restore. Provide runnable minimal code,
mouse and keyboard outcomes and one failure recovery. Explain the choice of
“Optimistic update” and show where this rule could fail.
```

**Professional reasoning · Developer**　UI can outrun storage. [Check this case](#en-check1)

<a id="en-p11"></a>

### 11　Debounce · 防抖

[中文](#zh-p11) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Run after activity pauses.

![Debounce — Run after activity pauses](figures/16-43.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Debounce” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Debounce”. Filter after typing pauses. Show the key step
and its result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Filter after typing pauses. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of “Debounce”
and show where this rule could fail.
```

**Professional reasoning · Developer**　Coalesces bursts. [Check this case](#en-check1)

<a id="en-p12"></a>

### 12　Throttle · 节流

[中文](#zh-p12) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Limit invocation rate.

![Throttle — Limit invocation rate](figures/16-44.png)

**Beginner**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Give a simple example of “Throttle” here.
```

**Intermediate**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Focus on “Throttle”. Limit scroll updates. Show the key step and its
result.
```

**Advanced**

```text
Build a local to-do list in vanilla HTML and JS with add, complete and
filter. Limit scroll updates. Provide runnable minimal code, mouse and
keyboard outcomes and one failure recovery. Explain the choice of “Throttle”
and show where this rule could fail.
```

**Professional reasoning · Developer**　Maintains periodic feedback. [Check this case](#en-check1)

<a id="en-p13"></a>

### 13　Data model · 数据模型

[中文](#zh-p13) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Field and relationship design.

![Data model — Field and relationship design](figures/16-45.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Data model” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Data model”. Specify a record. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Specify a record. Give sample data and minimal code. Modify only the
second of two namesakes. Explain the choice of “Data model” and show where
this rule could fail.
```

**Professional reasoning · Developer**　UI and storage need agreement. [Check this case](#en-check2)

<a id="en-p14"></a>

### 14　Unique identifier · 唯一标识符

[中文](#zh-p14) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Stable item identity.

![Unique identifier — Stable item identity](figures/16-46.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Unique identifier” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Unique identifier”. Update by ID. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Update by ID. Give sample data and minimal code. Modify only the
second of two namesakes. Explain the choice of “Unique identifier” and show
where this rule could fail.
```

**Professional reasoning · Developer**　Names may repeat. [Check this case](#en-check2)

<a id="en-p15"></a>

### 15　Array · 数组

[中文](#zh-p15) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Ordered collection.

![Array — Ordered collection](figures/16-47.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Array” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Array”. Preserve insertion order. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Preserve insertion order. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “Array” and show
where this rule could fail.
```

**Professional reasoning · Developer**　Positions can change. [Check this case](#en-check2)

<a id="en-p16"></a>

### 16　Object · 对象

[中文](#zh-p16) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Named fields grouped together.

![Object — Named fields grouped together](figures/16-48.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Object” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Object”. Keep quantity with name. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Keep quantity with name. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “Object” and show
where this rule could fail.
```

**Professional reasoning · Developer**　Avoids parallel-array drift. [Check this case](#en-check2)

<a id="en-p17"></a>

### 17　Map · 映射表

[中文](#zh-p17) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Keyed collection.

![Map — Keyed collection](figures/16-49.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Map” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Map”. Retrieve items by ID. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Retrieve items by ID. Give sample data and minimal code. Modify only
the second of two namesakes. Explain the choice of “Map” and show where this
rule could fail.
```

**Professional reasoning · Developer**　Independent of order. [Check this case](#en-check2)

<a id="en-p18"></a>

### 18　Set · 集合

[中文](#zh-p18) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Container of distinct values.

![Set — Container of distinct values](figures/16-50.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Set” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Set”. Store purchased IDs. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Store purchased IDs. Give sample data and minimal code. Modify only
the second of two namesakes. Explain the choice of “Set” and show where this
rule could fail.
```

**Professional reasoning · Developer**　Repeated marks coalesce. [Check this case](#en-check2)

<a id="en-p19"></a>

### 19　Immutable update · 不可变更新

[中文](#zh-p19) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Returning a new state.

![Immutable update — Returning a new state](figures/16-51.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Immutable update” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Immutable update”. Keep prior state. Show the key step and
its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Keep prior state. Give sample data and minimal code. Modify only the
second of two namesakes. Explain the choice of “Immutable update” and show
where this rule could fail.
```

**Professional reasoning · Developer**　Supports undo. [Check this case](#en-check2)

<a id="en-p20"></a>

### 20　Derived state · 派生状态

[中文](#zh-p20) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Value computed from source data.

![Derived state — Value computed from source data](figures/16-52.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Derived state” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Derived state”. Compute outstanding count. Show the key
step and its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Compute outstanding count. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “Derived state” and
show where this rule could fail.
```

**Professional reasoning · Developer**　Avoids manual synchronization. [Check this case](#en-check2)

<a id="en-p21"></a>

### 21　Serialization · 序列化

[中文](#zh-p21) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Encoding data for storage.

![Serialization — Encoding data for storage](figures/16-53.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Serialization” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Serialization”. Encode records as JSON. Show the key step
and its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Encode records as JSON. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “Serialization” and
show where this rule could fail.
```

**Professional reasoning · Developer**　Objects cross storage boundaries. [Check this case](#en-check2)

<a id="en-p22"></a>

### 22　Deserialization · 反序列化

[中文](#zh-p22) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Rebuilding saved data.

![Deserialization — Rebuilding saved data](figures/16-54.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Deserialization” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Deserialization”. Check fields after parsing. Show the key
step and its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Check fields after parsing. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “Deserialization”
and show where this rule could fail.
```

**Professional reasoning · Developer**　Valid syntax can lack fields. [Check this case](#en-check2)

<a id="en-p23"></a>

### 23　Event bubbling · 事件冒泡

[中文](#zh-p23) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Event travels up ancestors.

![Event bubbling — Event travels up ancestors](figures/16-55.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Event bubbling” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Event bubbling”. Trace a click path. Show the key step and
its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Trace a click path. Give sample data and minimal code. Modify only
the second of two namesakes. Explain the choice of “Event bubbling” and show
where this rule could fail.
```

**Professional reasoning · Developer**　Nested handlers can repeat work. [Check this case](#en-check2)

<a id="en-p24"></a>

### 24　Event delegation · 事件委托

[中文](#zh-p24) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Ancestor handles descendant events.

![Event delegation — Ancestor handles descendant events](figures/16-56.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Event delegation” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Event delegation”. Handle new rows at list level. Show the
key step and its result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Handle new rows at list level. Give sample data and minimal code.
Modify only the second of two namesakes. Explain the choice of “Event
delegation” and show where this rule could fail.
```

**Professional reasoning · Developer**　Dynamic rows share handling. [Check this case](#en-check2)

<a id="en-p25"></a>

### 25　Closure · 闭包

[中文](#zh-p25) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Function retaining lexical scope.

![Closure — Function retaining lexical scope](figures/16-57.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “Closure” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “Closure”. Capture a stable ID. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Capture a stable ID. Give sample data and minimal code. Modify only
the second of two namesakes. Explain the choice of “Closure” and show where
this rule could fail.
```

**Professional reasoning · Developer**　Avoids drifting indices. [Check this case](#en-check2)

<a id="en-p26"></a>

### 26　DOM · 文档对象模型

[中文](#zh-p26) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Tree of page nodes.

![DOM — Tree of page nodes](figures/16-58.png)

**Beginner**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Give a simple example of “DOM” here.
```

**Intermediate**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Focus on “DOM”. Update the affected node. Show the key step and its
result.
```

**Advanced**

```text
Write a local JS shopping list with repeated names, quantities and purchased
flags. Update the affected node. Give sample data and minimal code. Modify
only the second of two namesakes. Explain the choice of “DOM” and show where
this rule could fail.
```

**Professional reasoning · Developer**　Preserves unrelated edits. [Check this case](#en-check2)

<a id="en-p27"></a>

### 27　Async task · 异步任务

[中文](#zh-p27) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Work completing later.

![Async task — Work completing later](figures/16-59.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Async task” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Async task”. Trace start and finish order. Show
the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Trace start and finish order. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Async task” and show where this rule could fail.
```

**Professional reasoning · Developer**　Orders can reverse. [Check this case](#en-check3)

<a id="en-p28"></a>

### 28　Promise · 异步结果对象

[中文](#zh-p28) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Object representing eventual outcome.

![Promise — Object representing eventual outcome](figures/16-60.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Promise” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Promise”. Handle fulfillment and rejection. Show
the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Handle fulfillment and rejection. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Promise” and show where this rule could fail.
```

**Professional reasoning · Developer**　Failures need UI handling. [Check this case](#en-check3)

<a id="en-p29"></a>

### 29　Async/await · 异步等待

[中文](#zh-p29) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Sequential syntax for asynchronous work.

![Async/await — Sequential syntax for asynchronous work](figures/16-61.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Async/await” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Async/await”. Separate the invocations. Show the
key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Separate the invocations. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Async/await” and show where this rule could fail.
```

**Professional reasoning · Developer**　Await does not order separate calls. [Check this case](#en-check3)

<a id="en-p30"></a>

### 30　Race condition · 竞态条件

[中文](#zh-p30) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Outcome depends on timing.

![Race condition — Outcome depends on timing](figures/16-62.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Race condition” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Race condition”. Delay the first read. Show the
key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Delay the first read. Provide minimal code and repeatable
tests including failure and stale-read prevention. Explain the choice of
“Race condition” and show where this rule could fail.
```

**Professional reasoning · Developer**　Reveals stale overwrite. [Check this case](#en-check3)

<a id="en-p31"></a>

### 31　Request sequence number · 请求序号

[中文](#zh-p31) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Monotonic operation ID.

![Request sequence number — Monotonic operation ID](figures/16-63.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Request sequence number” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Request sequence number”. Accept latest ID only.
Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Accept latest ID only. Provide minimal code and repeatable
tests including failure and stale-read prevention. Explain the choice of
“Request sequence number” and show where this rule could fail.
```

**Professional reasoning · Developer**　Completion order varies. [Check this case](#en-check3)

<a id="en-p32"></a>

### 32　State machine · 状态机

[中文](#zh-p32) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Allowed states and transitions.

![State machine — Allowed states and transitions](figures/16-64.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “State machine” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “State machine”. List idle loading success failure.
Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. List idle loading success failure. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “State machine” and show where this rule could fail.
```

**Professional reasoning · Developer**　Prevents contradictions. [Check this case](#en-check3)

<a id="en-p33"></a>

### 33　Error propagation · 异常传播

[中文](#zh-p33) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Errors travel through calls.

![Error propagation — Errors travel through calls](figures/16-65.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Error propagation” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Error propagation”. Choose error display layer.
Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Choose error display layer. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Error propagation” and show where this rule could fail.
```

**Professional reasoning · Developer**　Avoids duplicate messages. [Check this case](#en-check3)

<a id="en-p34"></a>

### 34　Unit test · 单元测试

[中文](#zh-p34) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Test of one component.

![Unit test — Test of one component](figures/16-66.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Unit test” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Unit test”. Isolate result-selection logic. Show
the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Isolate result-selection logic. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Unit test” and show where this rule could fail.
```

**Professional reasoning · Developer**　Localizes faults. [Check this case](#en-check3)

<a id="en-p35"></a>

### 35　Integration test · 集成测试

[中文](#zh-p35) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Check component interaction.

![Integration test — Check component interaction](figures/16-67.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Integration test” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Integration test”. Test picker with preview. Show
the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Test picker with preview. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Integration test” and show where this rule could fail.
```

**Professional reasoning · Developer**　Interfaces can disagree. [Check this case](#en-check3)

<a id="en-p36"></a>

### 36　End-to-end test · 端到端测试

[中文](#zh-p36) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Full user journey test.

![End-to-end test — Full user journey test](figures/16-68.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “End-to-end test” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “End-to-end test”. Check last visible filename.
Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Check last visible filename. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “End-to-end test” and show where this rule could fail.
```

**Professional reasoning · Developer**　Internal success can misrender. [Check this case](#en-check3)

<a id="en-p37"></a>

### 37　Test double · 测试替身

[中文](#zh-p37) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Substitute for a dependency.

![Test double — Substitute for a dependency](figures/16-69.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Test double” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Test double”. Use a controllable reader. Show the
key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Use a controllable reader. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Test double” and show where this rule could fail.
```

**Professional reasoning · Developer**　Makes timing repeatable. [Check this case](#en-check3)

<a id="en-p38"></a>

### 38　Dependency injection · 依赖注入

[中文](#zh-p38) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Dependencies supplied externally.

![Dependency injection — Dependencies supplied externally](figures/16-70.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Dependency injection” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Dependency injection”. Pass reader as argument.
Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Pass reader as argument. Provide minimal code and repeatable
tests including failure and stale-read prevention. Explain the choice of
“Dependency injection” and show where this rule could fail.
```

**Professional reasoning · Developer**　Simplifies substitution. [Check this case](#en-check3)

<a id="en-p39"></a>

### 39　Refactoring · 重构

[中文](#zh-p39) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Restructure without behavior change.

![Refactoring — Restructure without behavior change](figures/16-71.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Refactoring” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Refactoring”. Separate read and render. Show the
key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Separate read and render. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Refactoring” and show where this rule could fail.
```

**Professional reasoning · Developer**　Reduces coupling. [Check this case](#en-check3)

<a id="en-p40"></a>

### 40　Space complexity · 空间复杂度

[中文](#zh-p40) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　How memory scales with input.

![Space complexity — How memory scales with input](figures/16-72.png)

**Beginner**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Give a simple example of “Space complexity” here.
```

**Intermediate**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Focus on “Space complexity”. Compare whole and chunked
reading. Show the key step and its result.
```

**Advanced**

```text
Build a local CSV preview. Two sample files are selected and the second read
finishes first. Compare whole and chunked reading. Provide minimal code and
repeatable tests including failure and stale-read prevention. Explain the
choice of “Space complexity” and show where this rule could fail.
```

**Professional reasoning · Developer**　Large files strain memory. [Check this case](#en-check3)

[简体中文](#zh) · [Building a utility](README.md#english) · [TERMS](../../TERMS.md#en-t16) · [图解 · Visual guide](../../GUIDE.md#f16)
