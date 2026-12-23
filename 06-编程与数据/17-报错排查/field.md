<a id="zh"></a>

[English](#english) · [报错排查](README.md#zh) · [TERMS](../../TERMS.md#zh-t17) · [图解 · Visual guide](../../GUIDE.md#f17)

# 报错排查 · 图解与专业术语 (43)

[Python 异常速查](#zh-g1) · [诊断手段](#zh-g2) · [复现与修复](#zh-g3)

![第二行为空。第一个数量变化出现在筛选步骤，是否应删还要查规则。](guide.svg)

第二行为空。第一个数量变化出现在筛选步骤，是否应删还要查规则。　[监视表达式](field.md#zh-p28)

先点分组，再按术语找练习。初阶从例子入手，中阶指定操作，高阶要求判断与取舍。复制任意一档时换成自己的材料。

延伸阅读　[Python · Built-in exceptions](https://docs.python.org/3.11/library/exceptions.html) · [Python · Error handling](https://docs.python.org/3.11/tutorial/errors.html)

<a id="zh-g1"></a>

## 1　Python 异常速查 · 23

**案例**　在临时目录用Python 3整理本地练习名单，示例数据为小林、空行和数字3。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [语法错误](#zh-p01) | SyntaxError | 代码无法按语法解析 |
| [缩进错误](#zh-p02) | IndentationError | 代码块缩进不合法 |
| [制表符错误](#zh-p03) | TabError | 混用制表符和空格导致缩进歧义 |
| [名称错误](#zh-p04) | NameError | 找不到指定名称 |
| [局部变量未绑定](#zh-p05) | UnboundLocalError | 局部变量赋值前被读 |
| [类型错误](#zh-p06) | TypeError | 操作与对象类型不合 |
| [值错误](#zh-p07) | ValueError | 类型合适但值不合要求 |
| [索引错误](#zh-p08) | IndexError | 序列位置越界 |
| [键错误](#zh-p09) | KeyError | 映射中缺键 |
| [属性错误](#zh-p10) | AttributeError | 对象没有所需属性 |
| [零除错误](#zh-p11) | ZeroDivisionError | 除数为零 |
| [文件未找到](#zh-p12) | FileNotFoundError | 请求的文件或目录不存在 |
| [目录误作文件](#zh-p13) | IsADirectoryError | 对目录执行文件操作 |
| [非目录错误](#zh-p14) | NotADirectoryError | 路径中应为目录的部分是文件 |
| [权限错误](#zh-p15) | PermissionError | 系统拒绝操作 |
| [解码错误](#zh-p16) | UnicodeDecodeError | 字节不能按指定编码读取 |
| [编码错误](#zh-p17) | UnicodeEncodeError | 目标编码无法表示字符 |
| [导入错误](#zh-p18) | ImportError | 导入过程失败 |
| [模块未找到](#zh-p19) | ModuleNotFoundError | 无法定位指定模块 |
| [断言错误](#zh-p20) | AssertionError | 启用的断言条件为假 |
| [迭代结束](#zh-p21) | StopIteration | 迭代器没有下一项 |
| [递归深度错误](#zh-p22) | RecursionError | 超出递归限制 |
| [输入结束](#zh-p23) | EOFError | 请求输入时已无可读内容 |

<a id="zh-check1"></a>

**专业核对**　模拟异常要注明触发条件。修好后再跑正常名单，确认未把有效行静默丢掉。

<a id="zh-g2"></a>

## 2　诊断手段 · 12

**案例**　本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [断点](#zh-p24) | Breakpoint | 运行暂停位置 |
| [条件断点](#zh-p25) | Conditional breakpoint | 条件成立才暂停 |
| [单步进入](#zh-p26) | Step into | 进入被调函数执行 |
| [单步跳过](#zh-p27) | Step over | 执行调用后停在下一行 |
| [监视表达式](#zh-p28) | Watch expression | 持续查看指定值 |
| [日志级别](#zh-p29) | Log level | 按用途或严重性区分记录 |
| [结构化日志](#zh-p30) | Structured logging | 固定字段的事件记录 |
| [二分定位](#zh-p31) | Bisection | 逐次缩小问题范围 |
| [差分测试](#zh-p32) | Differential testing | 比较两实现同输入输出 |
| [最小失败输入](#zh-p33) | Minimal failing input | 仍能暴露问题的最小样本 |
| [偏一错误](#zh-p34) | Off-by-one error | 边界多或少一步 |
| [橡皮鸭调试](#zh-p35) | Rubber duck debugging | 逐句解释代码找矛盾 |

<a id="zh-check2"></a>

**专业核对**　若只去空行，两行可能正确。保留三行非空再测，可帮助排查越界。

<a id="zh-g3"></a>

## 3　复现与修复 · 8

**案例**　本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。

| 术语 | English | 通俗解释 |
| --- | --- | --- |
| [偶发失败](#zh-p36) | Flaky test | 同一版本结果不稳定 |
| [共享可变状态](#zh-p37) | Shared mutable state | 多处能修改同一对象 |
| [测试隔离](#zh-p38) | Test isolation | 不同用例互不影响 |
| [清理阶段](#zh-p39) | Teardown | 测试结束释放资源 |
| [版本锁定](#zh-p40) | Version pinning | 固定依赖版本 |
| [随机种子](#zh-p41) | Random seed | 可复现伪随机序列的起点 |
| [超时](#zh-p42) | Timeout | 等待超过设定期限 |
| [根因分析](#zh-p43) | Root cause analysis | 追查导致现象的机制 |

<a id="zh-check3"></a>

**专业核对**　相同版本在隔离和共享目录下各跑多次。修复后仍保留失败路径检查。

<a id="zh-p01"></a>

### 01　语法错误 · SyntaxError

[English](#en-p01) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　代码无法按语法解析。

![语法错误示意图，代码无法按语法解析](figures/17-33.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 SyntaxError（语法错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 SyntaxError（语法错误）。给条件行漏冒号例，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 SyntaxError（语法错误）。给条件行漏冒号例。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　解析早于执行。 [核对本组案例](#zh-check1)

<a id="zh-p02"></a>

### 02　缩进错误 · IndentationError

[English](#en-p02) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　代码块缩进不合法。

![缩进错误示意图，代码块缩进不合法](figures/17-34.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 IndentationError（缩进错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 IndentationError（缩进错误）。
演示循环体未缩进，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 IndentationError（缩进错误）。
演示循环体未缩进。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　缩进决定语句归属。 [核对本组案例](#zh-check1)

<a id="zh-p03"></a>

### 03　制表符错误 · TabError

[English](#en-p03) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　混用制表符和空格导致缩进歧义。

![制表符错误示意图，混用制表符和空格导致缩进歧义](figures/17-35.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 TabError（制表符错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 TabError（制表符错误）。标出不可见字符，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 TabError（制表符错误）。标出不可见字符。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　对齐外观可能骗人。 [核对本组案例](#zh-check1)

<a id="zh-p04"></a>

### 04　名称错误 · NameError

[English](#en-p04) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　找不到指定名称。

![名称错误示意图，找不到指定名称](figures/17-36.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 NameError（名称错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 NameError（名称错误）。检查拼错的变量，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 NameError（名称错误）。检查拼错的变量。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　作用域也影响查找。 [核对本组案例](#zh-check1)

<a id="zh-p05"></a>

### 05　局部变量未绑定 · UnboundLocalError

[English](#en-p05) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　局部变量赋值前被读。

![局部变量未绑定示意图，局部变量赋值前被读](figures/17-37.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 UnboundLocalError（局部变量未绑定）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 UnboundLocalError（局部变量未绑定）。
复现空列表分支，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 UnboundLocalError（局部变量未绑定）。
复现空列表分支。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　赋值分支可能没走。 [核对本组案例](#zh-check1)

<a id="zh-p06"></a>

### 06　类型错误 · TypeError

[English](#en-p06) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　操作与对象类型不合。

![类型错误示意图，操作与对象类型不合](figures/17-38.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 TypeError（类型错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 TypeError（类型错误）。
比较文字3与数字3相加，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 TypeError（类型错误）。
比较文字3与数字3相加。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　相同外观类型不同。 [核对本组案例](#zh-check1)

<a id="zh-p07"></a>

### 07　值错误 · ValueError

[English](#en-p07) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　类型合适但值不合要求。

![值错误示意图，类型合适但值不合要求](figures/17-39.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 ValueError（值错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 ValueError（值错误）。把空串转整数，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 ValueError（值错误）。把空串转整数。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　需检查具体内容。 [核对本组案例](#zh-check1)

<a id="zh-p08"></a>

### 08　索引错误 · IndexError

[English](#en-p08) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　序列位置越界。

![索引错误示意图，序列位置越界](figures/17-40.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 IndexError（索引错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 IndexError（索引错误）。读空列表首项，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 IndexError（索引错误）。读空列表首项。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　空序列没有首项。 [核对本组案例](#zh-check1)

<a id="zh-p09"></a>

### 09　键错误 · KeyError

[English](#en-p09) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　映射中缺键。

![键错误示意图，映射中缺键](figures/17-41.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 KeyError（键错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 KeyError（键错误）。读缺少的姓名键，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 KeyError（键错误）。读缺少的姓名键。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　缺失和空值有别。 [核对本组案例](#zh-check1)

<a id="zh-p10"></a>

### 10　属性错误 · AttributeError

[English](#en-p10) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　对象没有所需属性。

![属性错误示意图，对象没有所需属性](figures/17-42.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 AttributeError（属性错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 AttributeError（属性错误）。
对整数调用strip，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 AttributeError（属性错误）。
对整数调用strip。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　需追踪对象来源。 [核对本组案例](#zh-check1)

<a id="zh-p11"></a>

### 11　零除错误 · ZeroDivisionError

[English](#en-p11) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　除数为零。

![零除错误示意图，除数为零](figures/17-43.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 ZeroDivisionError（零除错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 ZeroDivisionError（零除错误）。
算空班平均数，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 ZeroDivisionError（零除错误）。
算空班平均数。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　无结果不应写零。 [核对本组案例](#zh-check1)

<a id="zh-p12"></a>

### 12　文件未找到 · FileNotFoundError

[English](#en-p12) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　请求的文件或目录不存在。

![文件未找到示意图，请求的文件或目录不存在](figures/17-44.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 FileNotFoundError（文件未找到）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 FileNotFoundError（文件未找到）。
查名单路径，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 FileNotFoundError（文件未找到）。
查名单路径。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　起点会改变查找。 [核对本组案例](#zh-check1)

<a id="zh-p13"></a>

### 13　目录误作文件 · IsADirectoryError

[English](#en-p13) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　对目录执行文件操作。

![目录误作文件示意图，对目录执行文件操作](figures/17-45.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 IsADirectoryError（目录误作文件）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 IsADirectoryError（目录误作文件）。
比较目录和文件名，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 IsADirectoryError（目录误作文件）。
比较目录和文件名。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　存在也可能类型错。 [核对本组案例](#zh-check1)

<a id="zh-p14"></a>

### 14　非目录错误 · NotADirectoryError

[English](#en-p14) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　路径中应为目录的部分是文件。

![非目录错误示意图，路径中应为目录的部分是文件](figures/17-46.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 NotADirectoryError（非目录错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 NotADirectoryError（非目录错误）。
检查路径中间层，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 NotADirectoryError（非目录错误）。
检查路径中间层。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　末端名称可能没错。 [核对本组案例](#zh-check1)

<a id="zh-p15"></a>

### 15　权限错误 · PermissionError

[English](#en-p15) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　系统拒绝操作。

![权限错误示意图，系统拒绝操作](figures/17-47.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 PermissionError（权限错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 PermissionError（权限错误）。
用模拟异常测试提示是否易懂，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 PermissionError（权限错误）。
用模拟异常测试提示是否易懂。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　无需更改系统权限。 [核对本组案例](#zh-check1)

<a id="zh-p16"></a>

### 16　解码错误 · UnicodeDecodeError

[English](#en-p16) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　字节不能按指定编码读取。

![解码错误示意图，字节不能按指定编码读取](figures/17-48.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 UnicodeDecodeError（解码错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 UnicodeDecodeError（解码错误）。
用样本字节复现，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 UnicodeDecodeError（解码错误）。
用样本字节复现。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　盲目忽略会丢字。 [核对本组案例](#zh-check1)

<a id="zh-p17"></a>

### 17　编码错误 · UnicodeEncodeError

[English](#en-p17) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　目标编码无法表示字符。

![编码错误示意图，目标编码无法表示字符](figures/17-49.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 UnicodeEncodeError（编码错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 UnicodeEncodeError（编码错误）。
用ASCII保存中文示例，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 UnicodeEncodeError（编码错误）。
用ASCII保存中文示例。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　区分读入与写出。 [核对本组案例](#zh-check1)

<a id="zh-p18"></a>

### 18　导入错误 · ImportError

[English](#en-p18) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　导入过程失败。

![导入错误示意图，导入过程失败](figures/17-50.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 ImportError（导入错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 ImportError（导入错误）。
从模块导入不存在的名字，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 ImportError（导入错误）。
从模块导入不存在的名字。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　包存在也可能缺成员。 [核对本组案例](#zh-check1)

<a id="zh-p19"></a>

### 19　模块未找到 · ModuleNotFoundError

[English](#en-p19) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　无法定位指定模块。

![模块未找到示意图，无法定位指定模块](figures/17-51.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 ModuleNotFoundError（模块未找到）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 ModuleNotFoundError（模块未找到）。
比较解释器与安装环境，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 ModuleNotFoundError（模块未找到）。
比较解释器与安装环境。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　环境可能不一致。 [核对本组案例](#zh-check1)

<a id="zh-p20"></a>

### 20　断言错误 · AssertionError

[English](#en-p20) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　启用的断言条件为假。

![断言错误示意图，启用的断言条件为假](figures/17-52.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 AssertionError（断言错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 AssertionError（断言错误）。
比较预期与实际行数，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 AssertionError（断言错误）。
比较预期与实际行数。给最短可复现片段、修正和一条回归断言，禁止改真实文件。
与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　先核实预期。 [核对本组案例](#zh-check1)

<a id="zh-p21"></a>

### 21　迭代结束 · StopIteration

[English](#en-p21) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　迭代器没有下一项。

![迭代结束示意图，迭代器没有下一项](figures/17-53.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 StopIteration（迭代结束）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 StopIteration（迭代结束）。
对空迭代器调用next，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 StopIteration（迭代结束）。
对空迭代器调用next。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　正常结束也有信号。 [核对本组案例](#zh-check1)

<a id="zh-p22"></a>

### 22　递归深度错误 · RecursionError

[English](#en-p22) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　超出递归限制。

![递归深度错误示意图，超出递归限制](figures/17-54.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。
用一个小例子解释 RecursionError（递归深度错误）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 RecursionError（递归深度错误）。
检查嵌套名单停止条件，标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 RecursionError（递归深度错误）。
检查嵌套名单停止条件。给最短可复现片段、修正和一条回归断言，
禁止改真实文件。与一种相似错误对照，解释如何分辨。
```

**测试工程师为什么这样做**　缺终止条件会不断调用。 [核对本组案例](#zh-check1)

<a id="zh-p23"></a>

### 23　输入结束 · EOFError

[English](#en-p23) · [本组速查](#zh-g1) · [图解目录](#zh)

**通俗解释**　请求输入时已无可读内容。

![输入结束示意图，请求输入时已无可读内容](figures/17-55.png)

**初阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。用一个小例子解释 EOFError（输入结束）。
```

**中阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。演示 EOFError（输入结束）。模拟input无输入，
标出触发位置和当时的状态。
```

**高阶**

```text
在临时目录用Python 3整理本地练习名单，示例数据为小林、
空行和数字3。排查 EOFError（输入结束）。模拟input无输入。
给最短可复现片段、修正和一条回归断言，禁止改真实文件。与一种相似错误对照，
解释如何分辨。
```

**测试工程师为什么这样做**　空行与结束不同。 [核对本组案例](#zh-check1)

<a id="zh-p24"></a>

### 24　断点 · Breakpoint

[English](#en-p24) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　运行暂停位置。

![断点示意图，运行暂停位置](figures/17-56.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「断点」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「断点」，暂停在筛选前。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
暂停在筛选前。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「断点」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　保留原始状态。 [核对本组案例](#zh-check2)

<a id="zh-p25"></a>

### 25　条件断点 · Conditional breakpoint

[English](#en-p25) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　条件成立才暂停。

![条件断点示意图，条件成立才暂停](figures/17-57.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「条件断点」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「条件断点」，只停第二行。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
只停第二行。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「条件断点」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　减少无关暂停。 [核对本组案例](#zh-check2)

<a id="zh-p26"></a>

### 26　单步进入 · Step into

[English](#en-p26) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　进入被调函数执行。

![单步进入示意图，进入被调函数执行](figures/17-58.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「单步进入」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「单步进入」，进入清洗函数。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
进入清洗函数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「单步进入」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　定位转换过程。 [核对本组案例](#zh-check2)

<a id="zh-p27"></a>

### 27　单步跳过 · Step over

[English](#en-p27) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　执行调用后停在下一行。

![单步跳过示意图，执行调用后停在下一行](figures/17-59.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「单步跳过」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「单步跳过」，比较调用前后。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
比较调用前后。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「单步跳过」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　快速缩小范围。 [核对本组案例](#zh-check2)

<a id="zh-p28"></a>

### 28　监视表达式 · Watch expression

[English](#en-p28) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　持续查看指定值。

![监视表达式示意图，持续查看指定值](figures/17-60.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「监视表达式」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「监视表达式」，监看列表长度。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
监看列表长度。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「监视表达式」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　找到首次变化。 [核对本组案例](#zh-check2)

<a id="zh-p29"></a>

### 29　日志级别 · Log level

[English](#en-p29) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　按用途或严重性区分记录。

![日志级别示意图，按用途或严重性区分记录](figures/17-61.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「日志级别」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「日志级别」，区分调试与错误。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
区分调试与错误。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「日志级别」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　规则未知不宜报错。 [核对本组案例](#zh-check2)

<a id="zh-p30"></a>

### 30　结构化日志 · Structured logging

[English](#en-p30) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　固定字段的事件记录。

![结构化日志示意图，固定字段的事件记录](figures/17-62.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「结构化日志」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「结构化日志」，只记行号和状态。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
只记行号和状态。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「结构化日志」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　可筛查且少暴露内容。 [核对本组案例](#zh-check2)

<a id="zh-p31"></a>

### 31　二分定位 · Bisection

[English](#en-p31) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　逐次缩小问题范围。

![二分定位示意图，逐次缩小问题范围](figures/17-63.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「二分定位」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「二分定位」，从处理中段检查计数。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
从处理中段检查计数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「二分定位」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　定位首次丢行阶段。 [核对本组案例](#zh-check2)

<a id="zh-p32"></a>

### 32　差分测试 · Differential testing

[English](#en-p32) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　比较两实现同输入输出。

![差分测试示意图，比较两实现同输入输出](figures/17-64.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「差分测试」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「差分测试」，对比旧版结果。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
对比旧版结果。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「差分测试」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　差异仍需规格裁决。 [核对本组案例](#zh-check2)

<a id="zh-p33"></a>

### 33　最小失败输入 · Minimal failing input

[English](#en-p33) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　仍能暴露问题的最小样本。

![最小失败输入示意图，仍能暴露问题的最小样本](figures/17-65.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「最小失败输入」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「最小失败输入」，只留空行重试。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
只留空行重试。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「最小失败输入」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　排除无关变量。 [核对本组案例](#zh-check2)

<a id="zh-p34"></a>

### 34　偏一错误 · Off-by-one error

[English](#en-p34) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　边界多或少一步。

![偏一错误示意图，边界多或少一步](figures/17-66.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「偏一错误」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「偏一错误」，检查最后一行是否处理。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
检查最后一行是否处理。列两个竞争解释、最小区分实验和预期观察，
先不要改数据。结合本例解释为什么这样用「偏一错误」，
再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　少一行可能无关空行。 [核对本组案例](#zh-check2)

<a id="zh-p35"></a>

### 35　橡皮鸭调试 · Rubber duck debugging

[English](#en-p35) · [本组速查](#zh-g2) · [图解目录](#zh)

**通俗解释**　逐句解释代码找矛盾。

![橡皮鸭调试示意图，逐句解释代码找矛盾](figures/17-67.png)

**初阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
用「橡皮鸭调试」做一个简单示范。
```

**中阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
围绕「橡皮鸭调试」，口述每步行数。展示关键一步和预期结果。
```

**高阶**

```text
本地程序处理三行记录却只输出两行，第二行为空，需求文档未说明空行规则。
口述每步行数。列两个竞争解释、最小区分实验和预期观察，先不要改数据。
结合本例解释为什么这样用「橡皮鸭调试」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　隐含假设浮现。 [核对本组案例](#zh-check2)

<a id="zh-p36"></a>

### 36　偶发失败 · Flaky test

[English](#en-p36) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　同一版本结果不稳定。

![偶发失败示意图，同一版本结果不稳定](figures/17-68.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「偶发失败」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「偶发失败」，
记录重复运行结果。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。记录重复运行结果。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「偶发失败」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　一次通过不足以结案。 [核对本组案例](#zh-check3)

<a id="zh-p37"></a>

### 37　共享可变状态 · Shared mutable state

[English](#en-p37) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　多处能修改同一对象。

![共享可变状态示意图，多处能修改同一对象](figures/17-69.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「共享可变状态」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
围绕「共享可变状态」，跟踪文件写入方。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。跟踪文件写入方。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「共享可变状态」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　相互影响难复现。 [核对本组案例](#zh-check3)

<a id="zh-p38"></a>

### 38　测试隔离 · Test isolation

[English](#en-p38) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　不同用例互不影响。

![测试隔离示意图，不同用例互不影响](figures/17-70.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「测试隔离」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「测试隔离」，
为每例分配目录。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。为每例分配目录。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「测试隔离」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　防止文件重名。 [核对本组案例](#zh-check3)

<a id="zh-p39"></a>

### 39　清理阶段 · Teardown

[English](#en-p39) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　测试结束释放资源。

![清理阶段示意图，测试结束释放资源](figures/17-71.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「清理阶段」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「清理阶段」，
异常时也清理样例。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。异常时也清理样例。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「清理阶段」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　残留会污染下轮。 [核对本组案例](#zh-check3)

<a id="zh-p40"></a>

### 40　版本锁定 · Version pinning

[English](#en-p40) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　固定依赖版本。

![版本锁定示意图，固定依赖版本](figures/17-72.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「版本锁定」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「版本锁定」，
比较依赖清单。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。比较依赖清单。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「版本锁定」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　排除环境漂移。 [核对本组案例](#zh-check3)

<a id="zh-p41"></a>

### 41　随机种子 · Random seed

[English](#en-p41) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　可复现伪随机序列的起点。

![随机种子示意图，可复现伪随机序列的起点](figures/17-73.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「随机种子」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「随机种子」，
保留打乱顺序的种子。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
保留打乱顺序的种子。用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「随机种子」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　有助重现测试顺序。 [核对本组案例](#zh-check3)

<a id="zh-p42"></a>

### 42　超时 · Timeout

[English](#en-p42) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　等待超过设定期限。

![超时示意图，等待超过设定期限](figures/17-74.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「超时」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「超时」，
记录超时前最后步骤。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
记录超时前最后步骤。用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「超时」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　延长等待可能遮住问题。 [核对本组案例](#zh-check3)

<a id="zh-p43"></a>

### 43　根因分析 · Root cause analysis

[English](#en-p43) · [本组速查](#zh-g3) · [图解目录](#zh)

**通俗解释**　追查导致现象的机制。

![根因分析示意图，追查导致现象的机制](figures/17-75.png)

**初阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。
用「根因分析」做一个简单示范。
```

**中阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。围绕「根因分析」，
只换文件名重跑。展示关键一步和预期结果。
```

**高阶**

```text
本地导出测试单跑通过，整套偶尔失败，使用相同临时文件名。只换文件名重跑。
用隔离目录设计修复前后对照，记录失败次数和顺序。
结合本例解释为什么这样用「根因分析」，再给出一个做法需要改变的条件。
```

**测试工程师为什么这样做**　单改变量有助验证。 [核对本组案例](#zh-check3)

[English](#english) · [报错排查](README.md#zh) · [TERMS](../../TERMS.md#zh-t17) · [图解 · Visual guide](../../GUIDE.md#f17)

---

<a id="english"></a>

[简体中文](#zh) · [Debugging](README.md#english) · [TERMS](../../TERMS.md#en-t17) · [图解 · Visual guide](../../GUIDE.md#f17)

# Debugging · Illustrated terms (43)

[Python exceptions](#en-g1) · [Diagnostic techniques](#en-g2) · [Reproduction and repair](#en-g3)

![Row two is blank. The count first falls at filtering. Check the policy before calling it an error.](guide.svg)

Row two is blank. The count first falls at filtering. Check the policy before calling it an error.　[Watch expression](field.md#en-p28)

Choose a group and a term. Start with an example, specify the operation, then ask for a decision and its limits. Replace the practice material with your own.

Further reading　[Python · Built-in exceptions](https://docs.python.org/3.11/library/exceptions.html) · [Python · Error handling](https://docs.python.org/3.11/tutorial/errors.html)

<a id="en-g1"></a>

## 1　Python exceptions · 23

**Practice case**　Use Python 3 in a temporary folder for a practice list with a name, blank line and number 3.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [SyntaxError](#en-p01) | 语法错误 | Source cannot be parsed |
| [IndentationError](#en-p02) | 缩进错误 | Invalid indentation |
| [TabError](#en-p03) | 制表符错误 | Inconsistent tabs and spaces |
| [NameError](#en-p04) | 名称错误 | Unresolved name |
| [UnboundLocalError](#en-p05) | 局部变量未绑定 | Local read before assignment |
| [TypeError](#en-p06) | 类型错误 | Operation incompatible with type |
| [ValueError](#en-p07) | 值错误 | Right type, unsuitable value |
| [IndexError](#en-p08) | 索引错误 | Sequence index out of range |
| [KeyError](#en-p09) | 键错误 | Missing mapping key |
| [AttributeError](#en-p10) | 属性错误 | Object lacks requested attribute |
| [ZeroDivisionError](#en-p11) | 零除错误 | Division by zero |
| [FileNotFoundError](#en-p12) | 文件未找到 | Path component cannot be found |
| [IsADirectoryError](#en-p13) | 目录误作文件 | File operation on directory |
| [NotADirectoryError](#en-p14) | 非目录错误 | File where directory required |
| [PermissionError](#en-p15) | 权限错误 | Operation denied |
| [UnicodeDecodeError](#en-p16) | 解码错误 | Bytes invalid for selected decoding |
| [UnicodeEncodeError](#en-p17) | 编码错误 | Character unavailable in encoding |
| [ImportError](#en-p18) | 导入错误 | Import operation failed |
| [ModuleNotFoundError](#en-p19) | 模块未找到 | Module cannot be located |
| [AssertionError](#en-p20) | 断言错误 | Enabled assertion failed |
| [StopIteration](#en-p21) | 迭代结束 | Iterator exhausted |
| [RecursionError](#en-p22) | 递归深度错误 | Exceeded recursion limit |
| [EOFError](#en-p23) | 输入结束 | Input requested past end |

<a id="en-check1"></a>

**Case check**　State what triggers a simulated exception, then rerun valid input to check for silent loss.

<a id="en-g2"></a>

## 2　Diagnostic techniques · 12

**Practice case**　Local script turns three rows into two. The second is blank and the specification omits blank-row policy.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Breakpoint](#en-p24) | 断点 | Execution pause location |
| [Conditional breakpoint](#en-p25) | 条件断点 | Pause when condition holds |
| [Step into](#en-p26) | 单步进入 | Follow a function call |
| [Step over](#en-p27) | 单步跳过 | Run past a call |
| [Watch expression](#en-p28) | 监视表达式 | Expression inspected across stops |
| [Log level](#en-p29) | 日志级别 | Message severity or purpose |
| [Structured logging](#en-p30) | 结构化日志 | Events with stable fields |
| [Bisection](#en-p31) | 二分定位 | Halving the search interval |
| [Differential testing](#en-p32) | 差分测试 | Compare implementations on shared input |
| [Minimal failing input](#en-p33) | 最小失败输入 | Smallest case exhibiting failure |
| [Off-by-one error](#en-p34) | 偏一错误 | Boundary shifted by one |
| [Rubber duck debugging](#en-p35) | 橡皮鸭调试 | Explaining code to uncover contradictions |

<a id="en-check2"></a>

**Case check**　Two rows might be right after blank removal. Three nonblank rows help test boundary defects.

<a id="en-g3"></a>

## 3　Reproduction and repair · 8

**Practice case**　A local export test passes alone but sometimes fails in the suite using a shared temp name.

| Term | 中文 | Plain meaning |
| --- | --- | --- |
| [Flaky test](#en-p36) | 偶发失败 | Inconsistent outcome without code changes |
| [Shared mutable state](#en-p37) | 共享可变状态 | State writable from multiple places |
| [Test isolation](#en-p38) | 测试隔离 | Independent test state |
| [Teardown](#en-p39) | 清理阶段 | Post-test cleanup |
| [Version pinning](#en-p40) | 版本锁定 | Fixing dependency versions |
| [Random seed](#en-p41) | 随机种子 | Starting value for pseudorandom sequence |
| [Timeout](#en-p42) | 超时 | Wait exceeded a limit |
| [Root cause analysis](#en-p43) | 根因分析 | Tracing the mechanism behind failure |

<a id="en-check3"></a>

**Case check**　Repeat the same build in shared and isolated folders and retain failure-path checks.

<a id="en-p01"></a>

### 01　SyntaxError · 语法错误

[中文](#zh-p01) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Source cannot be parsed.

![SyntaxError — Source cannot be parsed](figures/17-33.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain SyntaxError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate SyntaxError. Omit an if colon. Point out the
line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose SyntaxError. Omit an if colon. Show minimal
reproduction, fix and regression assertion without touching original files.
Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Parsing precedes execution. [Check this case](#en-check1)

<a id="en-p02"></a>

### 02　IndentationError · 缩进错误

[中文](#zh-p02) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Invalid indentation.

![IndentationError — Invalid indentation](figures/17-34.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain IndentationError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate IndentationError. Show unindented loop body.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose IndentationError. Show unindented loop body.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Indentation defines blocks. [Check this case](#en-check1)

<a id="en-p03"></a>

### 03　TabError · 制表符错误

[中文](#zh-p03) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Inconsistent tabs and spaces.

![TabError — Inconsistent tabs and spaces](figures/17-35.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain TabError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate TabError. Expose whitespace. Point out the
line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose TabError. Expose whitespace. Show minimal
reproduction, fix and regression assertion without touching original files.
Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Visual alignment can mislead. [Check this case](#en-check1)

<a id="en-p04"></a>

### 04　NameError · 名称错误

[中文](#zh-p04) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Unresolved name.

![NameError — Unresolved name](figures/17-36.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain NameError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate NameError. Check misspelled variable. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose NameError. Check misspelled variable. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Scope also affects lookup. [Check this case](#en-check1)

<a id="en-p05"></a>

### 05　UnboundLocalError · 局部变量未绑定

[中文](#zh-p05) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Local read before assignment.

![UnboundLocalError — Local read before assignment](figures/17-37.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain UnboundLocalError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate UnboundLocalError. Trigger an empty-list path.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose UnboundLocalError. Trigger an empty-list path.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Assignment may be skipped. [Check this case](#en-check1)

<a id="en-p06"></a>

### 06　TypeError · 类型错误

[中文](#zh-p06) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Operation incompatible with type.

![TypeError — Operation incompatible with type](figures/17-38.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain TypeError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate TypeError. Try adding text to a number. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose TypeError. Try adding text to a number. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Identical display hides type. [Check this case](#en-check1)

<a id="en-p07"></a>

### 07　ValueError · 值错误

[中文](#zh-p07) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Right type, unsuitable value.

![ValueError — Right type, unsuitable value](figures/17-39.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain ValueError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate ValueError. Convert empty string to int. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose ValueError. Convert empty string to int. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Content matters. [Check this case](#en-check1)

<a id="en-p08"></a>

### 08　IndexError · 索引错误

[中文](#zh-p08) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Sequence index out of range.

![IndexError — Sequence index out of range](figures/17-40.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain IndexError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate IndexError. Read first empty-list item. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose IndexError. Read first empty-list item. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Empty sequences lack elements. [Check this case](#en-check1)

<a id="en-p09"></a>

### 09　KeyError · 键错误

[中文](#zh-p09) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Missing mapping key.

![KeyError — Missing mapping key](figures/17-41.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain KeyError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate KeyError. Read absent name key. Point out the
line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose KeyError. Read absent name key. Show minimal
reproduction, fix and regression assertion without touching original files.
Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Missing differs from empty. [Check this case](#en-check1)

<a id="en-p10"></a>

### 10　AttributeError · 属性错误

[中文](#zh-p10) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Object lacks requested attribute.

![AttributeError — Object lacks requested attribute](figures/17-42.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain AttributeError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate AttributeError. Call strip on an integer.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose AttributeError. Call strip on an integer. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Trace the input object. [Check this case](#en-check1)

<a id="en-p11"></a>

### 11　ZeroDivisionError · 零除错误

[中文](#zh-p11) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Division by zero.

![ZeroDivisionError — Division by zero](figures/17-43.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain ZeroDivisionError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate ZeroDivisionError. Average an empty class.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose ZeroDivisionError. Average an empty class. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Undefined differs from zero. [Check this case](#en-check1)

<a id="en-p12"></a>

### 12　FileNotFoundError · 文件未找到

[中文](#zh-p12) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Path component cannot be found.

![FileNotFoundError — Path component cannot be found](figures/17-44.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain FileNotFoundError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate FileNotFoundError. Check roster path. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose FileNotFoundError. Check roster path. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Base path matters. [Check this case](#en-check1)

<a id="en-p13"></a>

### 13　IsADirectoryError · 目录误作文件

[中文](#zh-p13) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　File operation on directory.

![IsADirectoryError — File operation on directory](figures/17-45.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain IsADirectoryError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate IsADirectoryError. Compare file and directory.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose IsADirectoryError. Compare file and directory.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Existence is insufficient. [Check this case](#en-check1)

<a id="en-p14"></a>

### 14　NotADirectoryError · 非目录错误

[中文](#zh-p14) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　File where directory required.

![NotADirectoryError — File where directory required](figures/17-46.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain NotADirectoryError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate NotADirectoryError. Inspect intermediate
components. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose NotADirectoryError. Inspect intermediate
components. Show minimal reproduction, fix and regression assertion without
touching original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Final filename may be fine. [Check this case](#en-check1)

<a id="en-p15"></a>

### 15　PermissionError · 权限错误

[中文](#zh-p15) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Operation denied.

![PermissionError — Operation denied](figures/17-47.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain PermissionError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate PermissionError. Simulate denial for error
copy. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose PermissionError. Simulate denial for error copy.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　No permission change is necessary. [Check this case](#en-check1)

<a id="en-p16"></a>

### 16　UnicodeDecodeError · 解码错误

[中文](#zh-p16) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Bytes invalid for selected decoding.

![UnicodeDecodeError — Bytes invalid for selected decoding](figures/17-48.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain UnicodeDecodeError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate UnicodeDecodeError. Reproduce with sample
bytes. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose UnicodeDecodeError. Reproduce with sample bytes.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Ignoring errors loses text. [Check this case](#en-check1)

<a id="en-p17"></a>

### 17　UnicodeEncodeError · 编码错误

[中文](#zh-p17) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Character unavailable in encoding.

![UnicodeEncodeError — Character unavailable in encoding](figures/17-49.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain UnicodeEncodeError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate UnicodeEncodeError. Encode a Chinese name as
ASCII. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose UnicodeEncodeError. Encode a Chinese name as
ASCII. Show minimal reproduction, fix and regression assertion without
touching original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Separates reading from writing. [Check this case](#en-check1)

<a id="en-p18"></a>

### 18　ImportError · 导入错误

[中文](#zh-p18) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Import operation failed.

![ImportError — Import operation failed](figures/17-50.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain ImportError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate ImportError. Import an absent symbol. Point
out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose ImportError. Import an absent symbol. Show
minimal reproduction, fix and regression assertion without touching original
files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Installed modules may lack symbols. [Check this case](#en-check1)

<a id="en-p19"></a>

### 19　ModuleNotFoundError · 模块未找到

[中文](#zh-p19) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Module cannot be located.

![ModuleNotFoundError — Module cannot be located](figures/17-51.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain ModuleNotFoundError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate ModuleNotFoundError. Compare interpreter and
installation. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose ModuleNotFoundError. Compare interpreter and
installation. Show minimal reproduction, fix and regression assertion
without touching original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Environments may differ. [Check this case](#en-check1)

<a id="en-p20"></a>

### 20　AssertionError · 断言错误

[中文](#zh-p20) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Enabled assertion failed.

![AssertionError — Enabled assertion failed](figures/17-52.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain AssertionError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate AssertionError. Compare expected and actual
rows. Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose AssertionError. Compare expected and actual
rows. Show minimal reproduction, fix and regression assertion without
touching original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Expectations may be wrong. [Check this case](#en-check1)

<a id="en-p21"></a>

### 21　StopIteration · 迭代结束

[中文](#zh-p21) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Iterator exhausted.

![StopIteration — Iterator exhausted](figures/17-53.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain StopIteration in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate StopIteration. Call next on an empty iterator.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose StopIteration. Call next on an empty iterator.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Exhaustion is a normal signal. [Check this case](#en-check1)

<a id="en-p22"></a>

### 22　RecursionError · 递归深度错误

[中文](#zh-p22) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Exceeded recursion limit.

![RecursionError — Exceeded recursion limit](figures/17-54.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain RecursionError in plain language with a tiny
example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate RecursionError. Inspect recursive base case.
Point out the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose RecursionError. Inspect recursive base case.
Show minimal reproduction, fix and regression assertion without touching
original files. Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Missing base case prolongs calls. [Check this case](#en-check1)

<a id="en-p23"></a>

### 23　EOFError · 输入结束

[中文](#zh-p23) · [Group index](#en-g1) · [Visual guide](#english)

**Plain meaning**　Input requested past end.

![EOFError — Input requested past end](figures/17-55.png)

**Beginner**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Explain EOFError in plain language with a tiny example.
```

**Intermediate**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Illustrate EOFError. Simulate exhausted input. Point out
the line that triggers it.
```

**Advanced**

```text
Use Python 3 in a temporary folder for a practice list with a name, blank
line and number 3. Diagnose EOFError. Simulate exhausted input. Show minimal
reproduction, fix and regression assertion without touching original files.
Distinguish it from one similar failure.
```

**Professional reasoning · Test engineer**　Blank lines differ from EOF. [Check this case](#en-check1)

<a id="en-p24"></a>

### 24　Breakpoint · 断点

[中文](#zh-p24) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Execution pause location.

![Breakpoint — Execution pause location](figures/17-56.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Breakpoint”
here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Breakpoint”. Pause before
filtering. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Pause before filtering. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Breakpoint” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Preserves prior state. [Check this case](#en-check2)

<a id="en-p25"></a>

### 25　Conditional breakpoint · 条件断点

[中文](#zh-p25) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Pause when condition holds.

![Conditional breakpoint — Pause when condition holds](figures/17-57.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Conditional
breakpoint” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Conditional breakpoint”.
Stop on row two. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Stop on row two. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Conditional breakpoint” and show where this rule
could fail.
```

**Professional reasoning · Test engineer**　Skips unrelated iterations. [Check this case](#en-check2)

<a id="en-p26"></a>

### 26　Step into · 单步进入

[中文](#zh-p26) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Follow a function call.

![Step into — Follow a function call](figures/17-58.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Step into”
here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Step into”. Enter cleaner.
Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Enter cleaner. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Step into” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Exposes transformations. [Check this case](#en-check2)

<a id="en-p27"></a>

### 27　Step over · 单步跳过

[中文](#zh-p27) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Run past a call.

![Step over — Run past a call](figures/17-59.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Step over”
here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Step over”. Compare before
and after. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Compare before and after. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Step over” and show where this rule
could fail.
```

**Professional reasoning · Test engineer**　Narrows scope quickly. [Check this case](#en-check2)

<a id="en-p28"></a>

### 28　Watch expression · 监视表达式

[中文](#zh-p28) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Expression inspected across stops.

![Watch expression — Expression inspected across stops](figures/17-60.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Watch
expression” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Watch expression”. Watch
list length. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Watch list length. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Watch expression” and show where this rule could
fail.
```

**Professional reasoning · Test engineer**　Finds first divergence. [Check this case](#en-check2)

<a id="en-p29"></a>

### 29　Log level · 日志级别

[中文](#zh-p29) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Message severity or purpose.

![Log level — Message severity or purpose](figures/17-61.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Log level”
here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Log level”. Separate debug
and error. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Separate debug and error. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Log level” and show where this rule
could fail.
```

**Professional reasoning · Test engineer**　Unknown policy may be valid. [Check this case](#en-check2)

<a id="en-p30"></a>

### 30　Structured logging · 结构化日志

[中文](#zh-p30) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Events with stable fields.

![Structured logging — Events with stable fields](figures/17-62.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Structured
logging” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Structured logging”. Log row
ID and status only. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Log row ID and status only. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Structured logging” and show where this
rule could fail.
```

**Professional reasoning · Test engineer**　Enables filtering with less exposure. [Check this case](#en-check2)

<a id="en-p31"></a>

### 31　Bisection · 二分定位

[中文](#zh-p31) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Halving the search interval.

![Bisection — Halving the search interval](figures/17-63.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Bisection”
here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Bisection”. Check midpoint
count. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Check midpoint count. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Bisection” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Narrows the loss stage. [Check this case](#en-check2)

<a id="en-p32"></a>

### 32　Differential testing · 差分测试

[中文](#zh-p32) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Compare implementations on shared input.

![Differential testing — Compare implementations on shared input](figures/17-64.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Differential
testing” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Differential testing”.
Compare older implementation. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Compare older implementation. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Differential testing” and show where
this rule could fail.
```

**Professional reasoning · Test engineer**　Differences need adjudication. [Check this case](#en-check2)

<a id="en-p33"></a>

### 33　Minimal failing input · 最小失败输入

[中文](#zh-p33) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Smallest case exhibiting failure.

![Minimal failing input — Smallest case exhibiting failure](figures/17-65.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Minimal
failing input” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Minimal failing input”.
Retry only blank row. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Retry only blank row. Give competing
hypotheses, a discriminating test and predicted observations before edits.
Explain the choice of “Minimal failing input” and show where this rule could
fail.
```

**Professional reasoning · Test engineer**　Removes distractions. [Check this case](#en-check2)

<a id="en-p34"></a>

### 34　Off-by-one error · 偏一错误

[中文](#zh-p34) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Boundary shifted by one.

![Off-by-one error — Boundary shifted by one](figures/17-66.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Off-by-one
error” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Off-by-one error”. Check
last row processing. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Check last row processing. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Off-by-one error” and show where this
rule could fail.
```

**Professional reasoning · Test engineer**　Missing one may be unrelated to blanks. [Check this case](#en-check2)

<a id="en-p35"></a>

### 35　Rubber duck debugging · 橡皮鸭调试

[中文](#zh-p35) · [Group index](#en-g2) · [Visual guide](#english)

**Plain meaning**　Explaining code to uncover contradictions.

![Rubber duck debugging — Explaining code to uncover contradictions](figures/17-67.png)

**Beginner**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Give a simple example of “Rubber duck
debugging” here.
```

**Intermediate**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Focus on “Rubber duck debugging”.
Narrate counts at each step. Show the key step and its result.
```

**Advanced**

```text
Local script turns three rows into two. The second is blank and the
specification omits blank-row policy. Narrate counts at each step. Give
competing hypotheses, a discriminating test and predicted observations
before edits. Explain the choice of “Rubber duck debugging” and show where
this rule could fail.
```

**Professional reasoning · Test engineer**　Surfaces assumptions. [Check this case](#en-check2)

<a id="en-p36"></a>

### 36　Flaky test · 偶发失败

[中文](#zh-p36) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Inconsistent outcome without code changes.

![Flaky test — Inconsistent outcome without code changes](figures/17-68.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Flaky test” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Flaky test”. Repeat and log outcomes. Show the
key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Repeat and log outcomes. Design before-and-after trials in
isolated directories and record order and failures. Explain the choice of
“Flaky test” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　One pass cannot close the issue. [Check this case](#en-check3)

<a id="en-p37"></a>

### 37　Shared mutable state · 共享可变状态

[中文](#zh-p37) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　State writable from multiple places.

![Shared mutable state — State writable from multiple places](figures/17-69.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Shared mutable state” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Shared mutable state”. Trace file writers. Show
the key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Trace file writers. Design before-and-after trials in
isolated directories and record order and failures. Explain the choice of
“Shared mutable state” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Interference depends on order. [Check this case](#en-check3)

<a id="en-p38"></a>

### 38　Test isolation · 测试隔离

[中文](#zh-p38) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Independent test state.

![Test isolation — Independent test state](figures/17-70.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Test isolation” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Test isolation”. Give each test a directory.
Show the key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give each test a directory. Design before-and-after trials
in isolated directories and record order and failures. Explain the choice of
“Test isolation” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Avoids name collisions. [Check this case](#en-check3)

<a id="en-p39"></a>

### 39　Teardown · 清理阶段

[中文](#zh-p39) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Post-test cleanup.

![Teardown — Post-test cleanup](figures/17-71.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Teardown” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Teardown”. Clean fixtures after failure. Show
the key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Clean fixtures after failure. Design before-and-after
trials in isolated directories and record order and failures. Explain the
choice of “Teardown” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Leftovers affect later runs. [Check this case](#en-check3)

<a id="en-p40"></a>

### 40　Version pinning · 版本锁定

[中文](#zh-p40) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Fixing dependency versions.

![Version pinning — Fixing dependency versions](figures/17-72.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Version pinning” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Version pinning”. Compare dependency lists. Show
the key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Compare dependency lists. Design before-and-after trials
in isolated directories and record order and failures. Explain the choice of
“Version pinning” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Controls drift. [Check this case](#en-check3)

<a id="en-p41"></a>

### 41　Random seed · 随机种子

[中文](#zh-p41) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Starting value for pseudorandom sequence.

![Random seed — Starting value for pseudorandom sequence](figures/17-73.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Random seed” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Random seed”. Record shuffle seed. Show the key
step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Record shuffle seed. Design before-and-after trials in
isolated directories and record order and failures. Explain the choice of
“Random seed” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Helps reproduce order. [Check this case](#en-check3)

<a id="en-p42"></a>

### 42　Timeout · 超时

[中文](#zh-p42) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Wait exceeded a limit.

![Timeout — Wait exceeded a limit](figures/17-74.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Timeout” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Timeout”. Log last completed step. Show the key
step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Log last completed step. Design before-and-after trials in
isolated directories and record order and failures. Explain the choice of
“Timeout” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Longer waits can hide faults. [Check this case](#en-check3)

<a id="en-p43"></a>

### 43　Root cause analysis · 根因分析

[中文](#zh-p43) · [Group index](#en-g3) · [Visual guide](#english)

**Plain meaning**　Tracing the mechanism behind failure.

![Root cause analysis — Tracing the mechanism behind failure](figures/17-75.png)

**Beginner**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Give a simple example of “Root cause analysis” here.
```

**Intermediate**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Focus on “Root cause analysis”. Change filenames only.
Show the key step and its result.
```

**Advanced**

```text
A local export test passes alone but sometimes fails in the suite using a
shared temp name. Change filenames only. Design before-and-after trials in
isolated directories and record order and failures. Explain the choice of
“Root cause analysis” and show where this rule could fail.
```

**Professional reasoning · Test engineer**　Isolates a candidate cause. [Check this case](#en-check3)

[简体中文](#zh) · [Debugging](README.md#english) · [TERMS](../../TERMS.md#en-t17) · [图解 · Visual guide](../../GUIDE.md#f17)
