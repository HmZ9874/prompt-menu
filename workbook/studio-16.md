<a id="start"></a>

# 16　三维建模与动画 · 3D modeling & animation　/　工作室 · Studio

[全部工作室 · All studios](STUDIOS.md)　/　[原分区 · Original](16.md)　/　[16 项练习 · Labs](#tasks)　/　[研究 · Research](#reading)　/　[评分 · Review](STUDIOS.md#review)

**装配关系 · Assembly**　遮住图底的结论，先写下 A、B 分别支持什么判断。
Cover the conclusion. What can you infer from A and B separately?

![装配关系 · Assembly — 外观相同 · Same surface · A 转轴可动 · Free pivot · B 转轴锁住 · Fixed pivot · 静帧看不出活动范围，另核对约束。 · A still leaves joint constraints unresolved.](figures/studio-16.png)

<a id="courses"></a>

## 两份资料怎样一起用 · Reading two teaching resources together

**卡内基梅隆大学 · Carnegie Mellon**　[计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。
Link spatial transformations, geometry, rendering and animation to implementation.

**麻省理工学院 · MIT**　[工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records.

**课程分析 · Analysis**

渲染会掩盖相交面，装配约束能暴露它。选一处运动关系，用轮廓、接触点和中间帧交叉检查。
Rendering can hide intersecting surfaces. Assembly constraints expose them. Check a moving pair by silhouette, contact and intermediate frames.

**课堂评议 · Critique**

锁定相机与灯光，只改变一个局部参数。换视角后轮廓、接缝和接触点是否仍然成立？
Lock camera and lighting and vary a local parameter. Do silhouettes, seams and contacts hold in a second view?

**两轮提交 · Two submissions**

1. 按制作顺序列出改动与预览检查位置。
   List changes in production order with preview checkpoints.
2. 检查近景、侧面和运动中间帧，区分模型问题与显示问题。
   Inspect close, side and in-between views to separate asset defects from display issues.

本页的变式、数据和评议由本项目设计。图示用于理解术语，练习可以另换场景。研究只提供方法参考。
The variants, data and critiques are original teaching examples. Diagrams illustrate concepts and may use a different scene. Readings inform the method.

<a id="tasks"></a>

## 选一项练习 · Choose a lab

| ID | 任务 · Task | 只改一件事 · Change one condition |
| --- | --- | --- |
| 16.01 | [参考图与比例设定 · Reference sheets and scale](#t16-01) | 单位从米变厘米 · Metres become centimetres |
| 16.02 | [硬表面与产品建模 · Hard-surface modeling](#t16-02) | 两面恰好共面 · Coplanar faces |
| 16.03 | [角色与生物雕刻 · Character and creature sculpting](#t16-03) | 一侧加独立伤痕 · Asymmetric surface detail |
| 16.04 | [场景搭建与模块化资产 · Modular environments](#t16-04) | 模块旋转九十度 · Module rotated 90 degrees |
| 16.05 | [拓扑整理与减面 · Retopology and optimization](#t16-05) | 关节弯曲到极限 · Joint at full bend |
| 16.06 | [UV 展开与贴图烘焙 · UV layouts and texture baking](#t16-06) | 接缝位于正面 · Visible front seam |
| 16.07 | [材质节点与着色器 · Materials and shaders](#t16-07) | 轮廓发生位移 · Silhouette shifts |
| 16.08 | [三维灯光与渲染 · Lighting and rendering](#t16-08) | 移除轮廓光 · Remove rim light |
| 16.09 | [骨骼绑定与蒙皮 · Rigging and skinning](#t16-09) | 相邻关节同时转动 · Two joints rotate |
| 16.10 | [动作关键帧与曲线 · Keyframes and motion curves](#t16-10) | 起止相同但时长减半 · Same endpoints, half duration |
| 16.11 | [二维逐帧与骨骼动画 · 2D frame and rig animation](#t16-11) | 去掉一个中间姿势 · One breakdown removed |
| 16.12 | [动态图形与片头 · Motion graphics and titles](#t16-12) | 跟踪特征离开画面 · Feature leaves frame |
| 16.13 | [布料、粒子与物理模拟 · Cloth, particles and simulation](#t16-13) | 外观与碰撞范围不符 · Hit area mismatch |
| 16.14 | [动作捕捉与清理 · Motion capture cleanup](#t16-14) | 细微抖动含有意动作 · Intentional small motion |
| 16.15 | [产品拆解与爆炸动画 · Product exploded views](#t16-15) | 零件路径相交 · Parts cross paths |
| 16.16 | [跨软件资产导出 · Asset interchange](#t16-16) | 同名资产来自两人 · Two creators, same filename |

<a id="reading"></a>

## 研究怎样改变练习 · Research into practice

先选一篇，写下你愿意借用的一种方法和不能套用的一个结论。把这两句附在高阶提示词后。
Choose a reading. Append one method you can borrow and one inference you would withhold to the advanced prompt.

- [R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　FrontierAnimation 把二维与三维的 115 个任务拆为可逐项判定的检查点。 **课堂应用与边界**　停帧和连续运动分别验收。通过几何检查不代表表演自然。
  - FrontierAnimation decomposes 115 tasks across 2D and 3D into individual test criteria. **Application and limits**　Check still frames and motion separately. Geometry alone cannot establish expressive quality.
- [R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　MATE-CAD 在保持参考结构的条件下比较不同描述，关注装配连接和运动关系。 **课堂应用与边界**　核对连接表与外观图。渲染正确无法证明装配或承载合格。
  - MATE-CAD varies descriptions against a fixed reference and examines assembly connections and motion. **Application and limits**　Compare connection records with renders. Appearance cannot establish fit or structural suitability.

---

<a id="t16-01"></a>

## 16.01　参考图与比例设定 · Reference sheets and scale

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-01) · [Original EN](16.md#en-16-01)　/　[课程对读 · Courses](#courses)

**比例基准 · Scale reference**　用真实物件锁定模型尺寸。 Lock model size with a real object.

![比例基准 · Scale reference — 用真实物件锁定模型尺寸。 Lock model size with a real object.](figures/16-01.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“比例基准”检查同一参照物的实际尺度。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Scale reference to examine reference object scale.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在场景里放一个标准人形并核对身高 | 单位从米变厘米 | 同一参照物的实际尺度 |
| Place a standard human figure and check its height | Metres become centimetres | reference object scale |

**初阶 · Beginner**

> 我在做「参考图与比例设定」。用一个虚构小例子教我什么是“比例基准”。在场景里放一个标准人形并核对身高。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Reference sheets and scale. Teach me “Scale reference” with a small fictional example. Place a standard human figure and check its height. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「参考图与比例设定」的比例基准。A 版先这样做。在场景里放一个标准人形并核对身高。B 版只改这个条件——单位从米变厘米。把变化与不变量分列。提交同一参照物的实际尺度。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Scale reference in Reference sheets and scale. Version A — Place a standard human figure and check its height. Change only this condition in B — Metres become centimetres. Compare what changes and what holds. Document reference object scale. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「参考图与比例设定」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查比例基准。在场景里放一个标准人形并核对身高。先记录原判断，再引入情境“单位从米变厘米”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核同一参照物的实际尺度。解释取舍时考虑这一点——没有参照物会让镜头透视失真。未实测的部分写成待验证假设。

> Review Reference sheets and scale in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Scale reference. Place a standard human figure and check its height. Record the initial decision before the change “Metres become centimetres”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify reference object scale. Justify your decision in light of this observation — Missing references distort camera perspective. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有参照物会让镜头透视失真。
Missing references distort camera perspective.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“单位从米变厘米”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Metres become centimetres”?


---

<a id="t16-02"></a>

## 16.02　硬表面与产品建模 · Hard-surface modeling

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-02) · [Original EN](16.md#en-16-02)　/　[课程对读 · Courses](#courses)

**布尔运算 · Boolean operation**　用几何体相加减生成形状。 Subtract or add solids to form shapes.

![布尔运算 · Boolean operation — 用几何体相加减生成形状。 Subtract or add solids to form shapes.](figures/16-02.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“布尔运算”检查共面处的重复面或孔洞。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Boolean operation to examine overlap or gap at the shared plane.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用切割体从外壳上挖出按键凹槽 | 两面恰好共面 | 共面处的重复面或孔洞 |
| Cut button recesses from the shell with a cutter | Coplanar faces | overlap or gap at the shared plane |

**初阶 · Beginner**

> 我在做「硬表面与产品建模」。用一个虚构小例子教我什么是“布尔运算”。用切割体从外壳上挖出按键凹槽。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Hard-surface modeling. Teach me “Boolean operation” with a small fictional example. Cut button recesses from the shell with a cutter. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「硬表面与产品建模」的布尔运算。A 版先这样做。用切割体从外壳上挖出按键凹槽。B 版只改这个条件——两面恰好共面。把变化与不变量分列。提交共面处的重复面或孔洞。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Boolean operation in Hard-surface modeling. Version A — Cut button recesses from the shell with a cutter. Change only this condition in B — Coplanar faces. Compare what changes and what holds. Document overlap or gap at the shared plane. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「硬表面与产品建模」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查布尔运算。用切割体从外壳上挖出按键凹槽。先记录原判断，再引入情境“两面恰好共面”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核共面处的重复面或孔洞。解释取舍时考虑这一点——手工拉顶点做孔洞会产生碎面。未实测的部分写成待验证假设。

> Review Hard-surface modeling in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Boolean operation. Cut button recesses from the shell with a cutter. Record the initial decision before the change “Coplanar faces”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify overlap or gap at the shared plane. Justify your decision in light of this observation — Hand-drawn holes leave messy geometry. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

手工拉顶点做孔洞会产生碎面。
Hand-drawn holes leave messy geometry.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“两面恰好共面”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Coplanar faces”?


---

<a id="t16-03"></a>

## 16.03　角色与生物雕刻 · Character and creature sculpting

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-03) · [Original EN](16.md#en-16-03)　/　[课程对读 · Courses](#courses)

**对称雕刻 · Symmetric sculpting**　镜像两侧同时塑造形体。 Shape both sides at once by mirroring.

![对称雕刻 · Symmetric sculpting — 镜像两侧同时塑造形体。 Shape both sides at once by mirroring.](figures/16-03.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“对称雕刻”检查伤痕所在侧的独立细节。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Symmetric sculpting to examine unique detail on the marked side.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 开启对称轴后雕刻一侧面部肌肉 | 一侧加独立伤痕 | 伤痕所在侧的独立细节 |
| Sculpt one side of the face with symmetry on | Asymmetric surface detail | unique detail on the marked side |

**初阶 · Beginner**

> 我在做「角色与生物雕刻」。用一个虚构小例子教我什么是“对称雕刻”。开启对称轴后雕刻一侧面部肌肉。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Character and creature sculpting. Teach me “Symmetric sculpting” with a small fictional example. Sculpt one side of the face with symmetry on. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「角色与生物雕刻」的对称雕刻。A 版先这样做。开启对称轴后雕刻一侧面部肌肉。B 版只改这个条件——一侧加独立伤痕。把变化与不变量分列。提交伤痕所在侧的独立细节。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Symmetric sculpting in Character and creature sculpting. Version A — Sculpt one side of the face with symmetry on. Change only this condition in B — Asymmetric surface detail. Compare what changes and what holds. Document unique detail on the marked side. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「角色与生物雕刻」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查对称雕刻。开启对称轴后雕刻一侧面部肌肉。先记录原判断，再引入情境“一侧加独立伤痕”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核伤痕所在侧的独立细节。解释取舍时考虑这一点——关闭对称会造成左右脸不一致。未实测的部分写成待验证假设。

> Review Character and creature sculpting in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Symmetric sculpting. Sculpt one side of the face with symmetry on. Record the initial decision before the change “Asymmetric surface detail”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify unique detail on the marked side. Justify your decision in light of this observation — Turning symmetry off makes faces uneven. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

关闭对称会造成左右脸不一致。
Turning symmetry off makes faces uneven.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“一侧加独立伤痕”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Asymmetric surface detail”?


---

<a id="t16-04"></a>

## 16.04　场景搭建与模块化资产 · Modular environments

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-04) · [Original EN](16.md#en-16-04)　/　[课程对读 · Courses](#courses)

**模块拼接 · Modular assembly**　用标准件组合成完整场景。 Build scenes from standard parts.

![模块拼接 · Modular assembly — 用标准件组合成完整场景。 Build scenes from standard parts.](figures/16-04.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“模块拼接”检查旋转后接口方向。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Modular assembly to examine connector direction after rotation.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把走廊段复制旋转拼成环形通道 | 模块旋转九十度 | 旋转后接口方向 |
| Duplicate and rotate corridor segments into a ring | Module rotated 90 degrees | connector direction after rotation |

**初阶 · Beginner**

> 我在做「场景搭建与模块化资产」。用一个虚构小例子教我什么是“模块拼接”。把走廊段复制旋转拼成环形通道。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Modular environments. Teach me “Modular assembly” with a small fictional example. Duplicate and rotate corridor segments into a ring. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「场景搭建与模块化资产」的模块拼接。A 版先这样做。把走廊段复制旋转拼成环形通道。B 版只改这个条件——模块旋转九十度。把变化与不变量分列。提交旋转后接口方向。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Modular assembly in Modular environments. Version A — Duplicate and rotate corridor segments into a ring. Change only this condition in B — Module rotated 90 degrees. Compare what changes and what holds. Document connector direction after rotation. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「场景搭建与模块化资产」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查模块拼接。把走廊段复制旋转拼成环形通道。先记录原判断，再引入情境“模块旋转九十度”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核旋转后接口方向。解释取舍时考虑这一点——每件都单独建会浪费且难以替换。未实测的部分写成待验证假设。

> Review Modular environments in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Modular assembly. Duplicate and rotate corridor segments into a ring. Record the initial decision before the change “Module rotated 90 degrees”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify connector direction after rotation. Justify your decision in light of this observation — Building every piece separately wastes time and breaks swaps. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

每件都单独建会浪费且难以替换。
Building every piece separately wastes time and breaks swaps.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“模块旋转九十度”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Module rotated 90 degrees”?


---

<a id="t16-05"></a>

## 16.05　拓扑整理与减面 · Retopology and optimization

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-05) · [Original EN](16.md#en-16-05)　/　[课程对读 · Courses](#courses)

**四边面 · Quad face**　由四个点围成的规则面。 A regular four-point polygon.

![四边面 · Quad face — 由四个点围成的规则面。 A regular four-point polygon.](figures/16-05.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“四边面”检查弯曲区域的拉伸位置。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Quad face to examine stretch at full bend.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 检查变形区的边流，按动作需要整理四边面，不强制合并所有三角面 | 关节弯曲到极限 | 弯曲区域的拉伸位置 |
| Inspect edge flow near joints and shape quads for deformation without merging every triangle | Joint at full bend | stretch at full bend |

**初阶 · Beginner**

> 我在做「拓扑整理与减面」。用一个虚构小例子教我什么是“四边面”。检查变形区的边流，按动作需要整理四边面，不强制合并所有三角面。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Retopology and optimization. Teach me “Quad face” with a small fictional example. Inspect edge flow near joints and shape quads for deformation without merging every triangle. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「拓扑整理与减面」的四边面。A 版先这样做。检查变形区的边流，按动作需要整理四边面，不强制合并所有三角面。B 版只改这个条件——关节弯曲到极限。把变化与不变量分列。提交弯曲区域的拉伸位置。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Quad face in Retopology and optimization. Version A — Inspect edge flow near joints and shape quads for deformation without merging every triangle. Change only this condition in B — Joint at full bend. Compare what changes and what holds. Document stretch at full bend. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「拓扑整理与减面」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查四边面。检查变形区的边流，按动作需要整理四边面，不强制合并所有三角面。先记录原判断，再引入情境“关节弯曲到极限”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核弯曲区域的拉伸位置。解释取舍时考虑这一点——三角面过多会让变形出现皱褶。未实测的部分写成待验证假设。

> Review Retopology and optimization in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Quad face. Inspect edge flow near joints and shape quads for deformation without merging every triangle. Record the initial decision before the change “Joint at full bend”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify stretch at full bend. Justify your decision in light of this observation — Too many triangles cause deformation wrinkles. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

三角面过多会让变形出现皱褶。
Too many triangles cause deformation wrinkles.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“关节弯曲到极限”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Joint at full bend”?


---

<a id="t16-06"></a>

## 16.06　UV 展开与贴图烘焙 · UV layouts and texture baking

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-06) · [Original EN](16.md#en-16-06)　/　[课程对读 · Courses](#courses)

**UV 岛 · UV island**　展开后一块不重叠的纹理区域。 One non-overlapping texture region.

![UV 岛 · UV island — 展开后一块不重叠的纹理区域。 One non-overlapping texture region.](figures/16-06.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“UV 岛”检查正面纹理跨缝对齐。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use UV island to examine front seam alignment.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给同一片连续展开的表面标出接缝，检查相邻 UV 岛的留白 | 接缝位于正面 | 正面纹理跨缝对齐 |
| Mark seams on a connected surface and check padding between neighboring UV islands | Visible front seam | front seam alignment |

**初阶 · Beginner**

> 我在做「UV 展开与贴图烘焙」。用一个虚构小例子教我什么是“UV 岛”。给同一片连续展开的表面标出接缝，检查相邻 UV 岛的留白。指出新手最容易看错的一处，用一句话教我检查。

> I am working on UV layouts and texture baking. Teach me “UV island” with a small fictional example. Mark seams on a connected surface and check padding between neighboring UV islands. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「UV 展开与贴图烘焙」的UV 岛。A 版先这样做。给同一片连续展开的表面标出接缝，检查相邻 UV 岛的留白。B 版只改这个条件——接缝位于正面。把变化与不变量分列。提交正面纹理跨缝对齐。缺少材料时写明怎样核实。

> Use [my material and goal] to practise UV island in UV layouts and texture baking. Version A — Mark seams on a connected surface and check padding between neighboring UV islands. Change only this condition in B — Visible front seam. Compare what changes and what holds. Document front seam alignment. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「UV 展开与贴图烘焙」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查UV 岛。给同一片连续展开的表面标出接缝，检查相邻 UV 岛的留白。先记录原判断，再引入情境“接缝位于正面”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核正面纹理跨缝对齐。解释取舍时考虑这一点——UV 岛太碎会浪费贴图分辨率。未实测的部分写成待验证假设。

> Review UV layouts and texture baking in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on UV island. Mark seams on a connected surface and check padding between neighboring UV islands. Record the initial decision before the change “Visible front seam”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify front seam alignment. Justify your decision in light of this observation — Fragmented islands waste texture resolution. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

UV 岛太碎会浪费贴图分辨率。
Fragmented islands waste texture resolution.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“接缝位于正面”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Visible front seam”?


---

<a id="t16-07"></a>

## 16.07　材质节点与着色器 · Materials and shaders

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C704　材质扫描与数字材料库 · Digital material library](prompts/cases-14.md#c704)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c704)

> 给[材质样本]分列底色、粗糙度、法线和跨光照检查。
>
> Describe albedo, roughness, normals and relighting for [material].

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-07) · [Original EN](16.md#en-16-07)　/　[课程对读 · Courses](#courses)

**置换贴图 · Displacement map**　用灰度图推动表面起伏。 Use grayscale to push surface relief.

![置换贴图 · Displacement map — 用灰度图推动表面起伏。 Use grayscale to push surface relief.](figures/16-07.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“置换贴图”检查位移前后的剪影差异。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Displacement map to examine silhouette shift.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 用已知高度图与足够细分的网格对照渲染，观察侧面轮廓 | 轮廓发生位移 | 位移前后的剪影差异 |
| Render a height map on a sufficiently subdivided mesh and inspect the silhouette | Silhouette shifts | silhouette shift |

**初阶 · Beginner**

> 我在做「材质节点与着色器」。用一个虚构小例子教我什么是“置换贴图”。用已知高度图与足够细分的网格对照渲染，观察侧面轮廓。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Materials and shaders. Teach me “Displacement map” with a small fictional example. Render a height map on a sufficiently subdivided mesh and inspect the silhouette. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「材质节点与着色器」的置换贴图。A 版先这样做。用已知高度图与足够细分的网格对照渲染，观察侧面轮廓。B 版只改这个条件——轮廓发生位移。把变化与不变量分列。提交位移前后的剪影差异。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Displacement map in Materials and shaders. Version A — Render a height map on a sufficiently subdivided mesh and inspect the silhouette. Change only this condition in B — Silhouette shifts. Compare what changes and what holds. Document silhouette shift. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「材质节点与着色器」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查置换贴图。用已知高度图与足够细分的网格对照渲染，观察侧面轮廓。先记录原判断，再引入情境“轮廓发生位移”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核位移前后的剪影差异。解释取舍时考虑这一点——法线贴图只改变着色，无法直接当作可靠的高度数据。未实测的部分写成待验证假设。

> Review Materials and shaders in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Displacement map. Render a height map on a sufficiently subdivided mesh and inspect the silhouette. Record the initial decision before the change “Silhouette shifts”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify silhouette shift. Justify your decision in light of this observation — Normal maps alter shading and do not provide reliable heights directly. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

法线贴图只改变着色，无法直接当作可靠的高度数据。
Normal maps alter shading and do not provide reliable heights directly.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“轮廓发生位移”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Silhouette shifts”?


---

<a id="t16-08"></a>

## 16.08　三维灯光与渲染 · Lighting and rendering

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-08) · [Original EN](16.md#en-16-08)　/　[课程对读 · Courses](#courses)

**三点布光 · Three-point lighting**　主光辅光轮廓光分工照明。 Key fill rim lights divide the work.

![三点布光 · Three-point lighting — 主光辅光轮廓光分工照明。 Key fill rim lights divide the work.](figures/16-08.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“三点布光”检查主体与背景分离边缘。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Three-point lighting to examine subject separation edge.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 先打主光再补辅光和轮廓光 | 移除轮廓光 | 主体与背景分离边缘 |
| Set key light then add fill and rim | Remove rim light | subject separation edge |

**初阶 · Beginner**

> 我在做「三维灯光与渲染」。用一个虚构小例子教我什么是“三点布光”。先打主光再补辅光和轮廓光。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Lighting and rendering. Teach me “Three-point lighting” with a small fictional example. Set key light then add fill and rim. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「三维灯光与渲染」的三点布光。A 版先这样做。先打主光再补辅光和轮廓光。B 版只改这个条件——移除轮廓光。把变化与不变量分列。提交主体与背景分离边缘。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Three-point lighting in Lighting and rendering. Version A — Set key light then add fill and rim. Change only this condition in B — Remove rim light. Compare what changes and what holds. Document subject separation edge. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「三维灯光与渲染」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查三点布光。先打主光再补辅光和轮廓光。先记录原判断，再引入情境“移除轮廓光”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核主体与背景分离边缘。解释取舍时考虑这一点——缺少轮廓光会让主体融进背景。未实测的部分写成待验证假设。

> Review Lighting and rendering in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Three-point lighting. Set key light then add fill and rim. Record the initial decision before the change “Remove rim light”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify subject separation edge. Justify your decision in light of this observation — Without rim light the subject blends into the background. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

缺少轮廓光会让主体融进背景。
Without rim light the subject blends into the background.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“移除轮廓光”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Remove rim light”?


---

<a id="t16-09"></a>

## 16.09　骨骼绑定与蒙皮 · Rigging and skinning

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-09) · [Original EN](16.md#en-16-09)　/　[课程对读 · Courses](#courses)

**权重绘制 · Weight painting**　手动调整顶点跟随骨骼的程度。 Adjust how strongly vertices follow bones.

![权重绘制 · Weight painting — 手动调整顶点跟随骨骼的程度。 Adjust how strongly vertices follow bones.](figures/16-09.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“权重绘制”检查两个关节共同影响的顶点。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Weight painting to examine vertices shared by two joints.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 逐个弯曲关节，在热力图上检查无关骨骼是否拉动了袖口 | 相邻关节同时转动 | 两个关节共同影响的顶点 |
| Bend each joint and inspect the weight map for unrelated bones pulling the cuff | Two joints rotate | vertices shared by two joints |

**初阶 · Beginner**

> 我在做「骨骼绑定与蒙皮」。用一个虚构小例子教我什么是“权重绘制”。逐个弯曲关节，在热力图上检查无关骨骼是否拉动了袖口。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Rigging and skinning. Teach me “Weight painting” with a small fictional example. Bend each joint and inspect the weight map for unrelated bones pulling the cuff. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「骨骼绑定与蒙皮」的权重绘制。A 版先这样做。逐个弯曲关节，在热力图上检查无关骨骼是否拉动了袖口。B 版只改这个条件——相邻关节同时转动。把变化与不变量分列。提交两个关节共同影响的顶点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Weight painting in Rigging and skinning. Version A — Bend each joint and inspect the weight map for unrelated bones pulling the cuff. Change only this condition in B — Two joints rotate. Compare what changes and what holds. Document vertices shared by two joints. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「骨骼绑定与蒙皮」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查权重绘制。逐个弯曲关节，在热力图上检查无关骨骼是否拉动了袖口。先记录原判断，再引入情境“相邻关节同时转动”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核两个关节共同影响的顶点。解释取舍时考虑这一点——权重冲突会让关节拉扯变形。未实测的部分写成待验证假设。

> Review Rigging and skinning in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Weight painting. Bend each joint and inspect the weight map for unrelated bones pulling the cuff. Record the initial decision before the change “Two joints rotate”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify vertices shared by two joints. Justify your decision in light of this observation — Conflicting weights stretch joints unnaturally. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

权重冲突会让关节拉扯变形。
Conflicting weights stretch joints unnaturally.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“相邻关节同时转动”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Two joints rotate”?


---

<a id="t16-10"></a>

## 16.10　动作关键帧与曲线 · Keyframes and motion curves

**[加练 M055　无缝循环动画的接缝 · Diagnose a motion loop seam · Practice](fieldbook/practice-10.md#m055)**

> 比对[循环片段]最后几帧和开头几帧的姿态、位移与速度方向，查首尾重复帧和跨缝停顿，给最小修改清单。

> Compare pose, displacement and velocity around [loop boundary]. Find duplicated endpoints or pauses and propose minimal changes.

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-10) · [Original EN](16.md#en-16-10)　/　[课程对读 · Courses](#courses)

**缓动曲线 · Easing curve**　控制速度随时间变化的轨迹。 The speed profile over time.

![缓动曲线 · Easing curve — 控制速度随时间变化的轨迹。 The speed profile over time.](figures/16-10.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“缓动曲线”检查中点速度与总时长。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Easing curve to examine midpoint speed and duration.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 把线性位移改成先慢后快的曲线 | 起止相同但时长减半 | 中点速度与总时长 |
| Change linear motion to slow-then-fast easing | Same endpoints, half duration | midpoint speed and duration |

**初阶 · Beginner**

> 我在做「动作关键帧与曲线」。用一个虚构小例子教我什么是“缓动曲线”。把线性位移改成先慢后快的曲线。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Keyframes and motion curves. Teach me “Easing curve” with a small fictional example. Change linear motion to slow-then-fast easing. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「动作关键帧与曲线」的缓动曲线。A 版先这样做。把线性位移改成先慢后快的曲线。B 版只改这个条件——起止相同但时长减半。把变化与不变量分列。提交中点速度与总时长。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Easing curve in Keyframes and motion curves. Version A — Change linear motion to slow-then-fast easing. Change only this condition in B — Same endpoints, half duration. Compare what changes and what holds. Document midpoint speed and duration. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「动作关键帧与曲线」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查缓动曲线。把线性位移改成先慢后快的曲线。先记录原判断，再引入情境“起止相同但时长减半”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核中点速度与总时长。解释取舍时考虑这一点——匀速运动看起来机械僵硬。未实测的部分写成待验证假设。

> Review Keyframes and motion curves in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Easing curve. Change linear motion to slow-then-fast easing. Record the initial decision before the change “Same endpoints, half duration”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify midpoint speed and duration. Justify your decision in light of this observation — Constant speed looks robotic. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

匀速运动看起来机械僵硬。
Constant speed looks robotic.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“起止相同但时长减半”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Same endpoints, half duration”?


---

<a id="t16-11"></a>

## 16.11　二维逐帧与骨骼动画 · 2D frame and rig animation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C706　二维逐帧动画生产 · Hand-drawn animation production](prompts/cases-14.md#c706)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c706)

> 把[动作]拆成关键姿势、中间帧和停顿，指定逐帧节奏。
>
> Break [movement] into poses, in-betweens and holds.

**[C707　二维骨骼与纸偶动画 · 2D puppet animation](prompts/cases-14.md#c707)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c707)

> 说明[纸偶]的部件层级、旋转轴与遮挡顺序。
>
> Specify [puppet] hierarchy, pivots and occlusion order.

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-11) · [Original EN](16.md#en-16-11)　/　[课程对读 · Courses](#courses)

**洋葱皮 · Onion skinning**　半透明显示前后帧辅助作画。 Show previous frames faintly for drawing.

![洋葱皮 · Onion skinning — 半透明显示前后帧辅助作画。 Show previous frames faintly for drawing.](figures/16-11.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“洋葱皮”检查相邻姿势最大间距。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Onion skinning to examine largest pose interval.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 打开洋葱皮对照上一帧画下一帧 | 去掉一个中间姿势 | 相邻姿势最大间距 |
| Enable onion skinning before drawing the next frame | One breakdown removed | largest pose interval |

**初阶 · Beginner**

> 我在做「二维逐帧与骨骼动画」。用一个虚构小例子教我什么是“洋葱皮”。打开洋葱皮对照上一帧画下一帧。指出新手最容易看错的一处，用一句话教我检查。

> I am working on 2D frame and rig animation. Teach me “Onion skinning” with a small fictional example. Enable onion skinning before drawing the next frame. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「二维逐帧与骨骼动画」的洋葱皮。A 版先这样做。打开洋葱皮对照上一帧画下一帧。B 版只改这个条件——去掉一个中间姿势。把变化与不变量分列。提交相邻姿势最大间距。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Onion skinning in 2D frame and rig animation. Version A — Enable onion skinning before drawing the next frame. Change only this condition in B — One breakdown removed. Compare what changes and what holds. Document largest pose interval. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「二维逐帧与骨骼动画」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查洋葱皮。打开洋葱皮对照上一帧画下一帧。先记录原判断，再引入情境“去掉一个中间姿势”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核相邻姿势最大间距。解释取舍时考虑这一点——不看前帧会导致动作跳脱。未实测的部分写成待验证假设。

> Review 2D frame and rig animation in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Onion skinning. Enable onion skinning before drawing the next frame. Record the initial decision before the change “One breakdown removed”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify largest pose interval. Justify your decision in light of this observation — Ignoring prior frames breaks motion continuity. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

不看前帧会导致动作跳脱。
Ignoring prior frames breaks motion continuity.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“去掉一个中间姿势”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “One breakdown removed”?


---

<a id="t16-12"></a>

## 16.12　动态图形与片头 · Motion graphics and titles

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-12) · [Original EN](16.md#en-16-12)　/　[课程对读 · Courses](#courses)

**跟踪点 · Tracking point**　画面中用于计算运动的标记。 A marker used to compute motion.

![跟踪点 · Tracking point — 画面中用于计算运动的标记。 A marker used to compute motion.](figures/16-12.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“跟踪点”检查最后可见的跟踪帧。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Tracking point to examine last trackable frame.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 在稳定背景角上放置跟踪点 | 跟踪特征离开画面 | 最后可见的跟踪帧 |
| Place tracking points on stable background corners | Feature leaves frame | last trackable frame |

**初阶 · Beginner**

> 我在做「动态图形与片头」。用一个虚构小例子教我什么是“跟踪点”。在稳定背景角上放置跟踪点。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Motion graphics and titles. Teach me “Tracking point” with a small fictional example. Place tracking points on stable background corners. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「动态图形与片头」的跟踪点。A 版先这样做。在稳定背景角上放置跟踪点。B 版只改这个条件——跟踪特征离开画面。把变化与不变量分列。提交最后可见的跟踪帧。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Tracking point in Motion graphics and titles. Version A — Place tracking points on stable background corners. Change only this condition in B — Feature leaves frame. Compare what changes and what holds. Document last trackable frame. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「动态图形与片头」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查跟踪点。在稳定背景角上放置跟踪点。先记录原判断，再引入情境“跟踪特征离开画面”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核最后可见的跟踪帧。解释取舍时考虑这一点——跟踪点选在晃动物体会算错。未实测的部分写成待验证假设。

> Review Motion graphics and titles in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Tracking point. Place tracking points on stable background corners. Record the initial decision before the change “Feature leaves frame”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify last trackable frame. Justify your decision in light of this observation — Points on moving objects produce wrong data. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

跟踪点选在晃动物体会算错。
Points on moving objects produce wrong data.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“跟踪特征离开画面”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Feature leaves frame”?


---

<a id="t16-13"></a>

## 16.13　布料、粒子与物理模拟 · Cloth, particles and simulation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C708　布料与粒子特效仿真 · Cloth and particle simulation](prompts/cases-14.md#c708)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c708)

> 用[效果参考]分开写布料约束、粒子寿命和缓存条件。
>
> Describe cloth constraints, particle lifetime and cache needs for [effect].

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-13) · [Original EN](16.md#en-16-13)　/　[课程对读 · Courses](#courses)

**碰撞体积 · Collision volume**　限制物体互相穿透的简化体。 A simplified body that prevents overlap.

![碰撞体积 · Collision volume — 限制物体互相穿透的简化体。 A simplified body that prevents overlap.](figures/16-13.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“碰撞体积”检查碰撞边界与外形的偏差。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Collision volume to examine collider-to-mesh gap.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 给布料添加刚体碰撞壳 | 外观与碰撞范围不符 | 碰撞边界与外形的偏差 |
| Add rigid collision shells around cloth | Hit area mismatch | collider-to-mesh gap |

**初阶 · Beginner**

> 我在做「布料、粒子与物理模拟」。用一个虚构小例子教我什么是“碰撞体积”。给布料添加刚体碰撞壳。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Cloth, particles and simulation. Teach me “Collision volume” with a small fictional example. Add rigid collision shells around cloth. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「布料、粒子与物理模拟」的碰撞体积。A 版先这样做。给布料添加刚体碰撞壳。B 版只改这个条件——外观与碰撞范围不符。把变化与不变量分列。提交碰撞边界与外形的偏差。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Collision volume in Cloth, particles and simulation. Version A — Add rigid collision shells around cloth. Change only this condition in B — Hit area mismatch. Compare what changes and what holds. Document collider-to-mesh gap. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「布料、粒子与物理模拟」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查碰撞体积。给布料添加刚体碰撞壳。先记录原判断，再引入情境“外观与碰撞范围不符”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核碰撞边界与外形的偏差。解释取舍时考虑这一点——没有碰撞壳会让布料穿过桌面。未实测的部分写成待验证假设。

> Review Cloth, particles and simulation in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Collision volume. Add rigid collision shells around cloth. Record the initial decision before the change “Hit area mismatch”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify collider-to-mesh gap. Justify your decision in light of this observation — Cloth passes through tables without collision shells. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

没有碰撞壳会让布料穿过桌面。
Cloth passes through tables without collision shells.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“外观与碰撞范围不符”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Hit area mismatch”?


---

<a id="t16-14"></a>

## 16.14　动作捕捉与清理 · Motion capture cleanup

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-14) · [Original EN](16.md#en-16-14)　/　[课程对读 · Courses](#courses)

**滤波平滑 · Filter smoothing**　去除捕捉数据里的抖动噪声。 Remove jitter noise from captured data.

![滤波平滑 · Filter smoothing — 去除捕捉数据里的抖动噪声。 Remove jitter noise from captured data.](figures/16-14.png)

**课程方法 · Course lens**　[卡内基梅隆大学 · Carnegie Mellon — 计算机图形学 · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

把空间变换、几何、渲染和动画与实际实现结合。 本题用“滤波平滑”检查平滑后丢失的动作峰值。
Link spatial transformations, geometry, rendering and animation to implementation. For this exercise, use Filter smoothing to examine motion peak lost to smoothing.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 对原始轨迹应用低通滤波 | 细微抖动含有意动作 | 平滑后丢失的动作峰值 |
| Apply low-pass filtering to raw tracks | Intentional small motion | motion peak lost to smoothing |

**初阶 · Beginner**

> 我在做「动作捕捉与清理」。用一个虚构小例子教我什么是“滤波平滑”。对原始轨迹应用低通滤波。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Motion capture cleanup. Teach me “Filter smoothing” with a small fictional example. Apply low-pass filtering to raw tracks. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「动作捕捉与清理」的滤波平滑。A 版先这样做。对原始轨迹应用低通滤波。B 版只改这个条件——细微抖动含有意动作。把变化与不变量分列。提交平滑后丢失的动作峰值。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Filter smoothing in Motion capture cleanup. Version A — Apply low-pass filtering to raw tracks. Change only this condition in B — Intentional small motion. Compare what changes and what holds. Document motion peak lost to smoothing. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「动作捕捉与清理」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查滤波平滑。对原始轨迹应用低通滤波。先记录原判断，再引入情境“细微抖动含有意动作”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核平滑后丢失的动作峰值。解释取舍时考虑这一点——直接播放原始数据会显得颤抖。未实测的部分写成待验证假设。

> Review Motion capture cleanup in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Filter smoothing. Apply low-pass filtering to raw tracks. Record the initial decision before the change “Intentional small motion”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify motion peak lost to smoothing. Justify your decision in light of this observation — Raw playback looks shaky. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

直接播放原始数据会显得颤抖。
Raw playback looks shaky.

**方法借鉴 · Method transfer**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　/　[研究原文 · Source](https://arxiv.org/abs/2612.33372)

停帧和连续运动分别验收。通过几何检查不代表表演自然。 哪一点也适用于“细微抖动含有意动作”的情境？
Check still frames and motion separately. Geometry alone cannot establish expressive quality. Which part transfers to the variation “Intentional small motion”?


---

<a id="t16-15"></a>

## 16.15　产品拆解与爆炸动画 · Product exploded views

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-15) · [Original EN](16.md#en-16-15)　/　[课程对读 · Courses](#courses)

**爆炸路径 · Exploded path**　零件分离时沿指定方向移动。 Parts move along set directions.

![爆炸路径 · Exploded path — 零件分离时沿指定方向移动。 Parts move along set directions.](figures/16-15.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“爆炸路径”检查两条路径首次相交点。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Exploded path to examine first path intersection.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 为每个零件设置向外散开的偏移 | 零件路径相交 | 两条路径首次相交点 |
| Set outward offsets for each part | Parts cross paths | first path intersection |

**初阶 · Beginner**

> 我在做「产品拆解与爆炸动画」。用一个虚构小例子教我什么是“爆炸路径”。为每个零件设置向外散开的偏移。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Product exploded views. Teach me “Exploded path” with a small fictional example. Set outward offsets for each part. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「产品拆解与爆炸动画」的爆炸路径。A 版先这样做。为每个零件设置向外散开的偏移。B 版只改这个条件——零件路径相交。把变化与不变量分列。提交两条路径首次相交点。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Exploded path in Product exploded views. Version A — Set outward offsets for each part. Change only this condition in B — Parts cross paths. Compare what changes and what holds. Document first path intersection. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「产品拆解与爆炸动画」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查爆炸路径。为每个零件设置向外散开的偏移。先记录原判断，再引入情境“零件路径相交”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核两条路径首次相交点。解释取舍时考虑这一点——所有零件朝同一方向飞会撞在一起。未实测的部分写成待验证假设。

> Review Product exploded views in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Exploded path. Set outward offsets for each part. Record the initial decision before the change “Parts cross paths”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify first path intersection. Justify your decision in light of this observation — Parts flying one way collide together. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

所有零件朝同一方向飞会撞在一起。
Parts flying one way collide together.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“零件路径相交”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Parts cross paths”?


---

<a id="t16-16"></a>

## 16.16　跨软件资产导出 · Asset interchange

[本章目录 · Tasks](#tasks)　/　[原课中文](16.md#zh-16-16) · [Original EN](16.md#en-16-16)　/　[课程对读 · Courses](#courses)

**命名规范 · Naming convention**　统一资产和节点的称呼规则。 Consistent labels for assets and nodes.

![命名规范 · Naming convention — 统一资产和节点的称呼规则。 Consistent labels for assets and nodes.](figures/16-16.png)

**课程方法 · Course lens**　[麻省理工学院 · MIT — 工程设计与快速原型作业 · Engineering design and rapid prototyping](https://ocw.mit.edu/courses/16-810-engineering-design-and-rapid-prototyping-january-iap-2007/pages/assignments/)

用手绘和初步尺寸探索构思，再用需求与接口文档连接各组件。 本题用“命名规范”检查重名资产的来源编号。
Explore concepts and rough dimensions by hand and connect components through requirements and interface records. For this exercise, use Naming convention to examine source IDs for namesakes.

| 原条件 A · Baseline | 变式 B · Change | 交给同伴核对 · Evidence |
| --- | --- | --- |
| 按项目前缀加类别重命名网格 | 同名资产来自两人 | 重名资产的来源编号 |
| Rename meshes with project prefix and category | Two creators, same filename | source IDs for namesakes |

**初阶 · Beginner**

> 我在做「跨软件资产导出」。用一个虚构小例子教我什么是“命名规范”。按项目前缀加类别重命名网格。指出新手最容易看错的一处，用一句话教我检查。

> I am working on Asset interchange. Teach me “Naming convention” with a small fictional example. Rename meshes with project prefix and category. Show one likely beginner mistake and a one-sentence check.

**中阶 · Intermediate**

> 用[我的材料与目标]练习「跨软件资产导出」的命名规范。A 版先这样做。按项目前缀加类别重命名网格。B 版只改这个条件——同名资产来自两人。把变化与不变量分列。提交重名资产的来源编号。缺少材料时写明怎样核实。

> Use [my material and goal] to practise Naming convention in Asset interchange. Version A — Rename meshes with project prefix and category. Change only this condition in B — Two creators, same filename. Compare what changes and what holds. Document source IDs for namesakes. Explain how to verify missing evidence.

**高阶 · Advanced**

> 仅用虚构或脱敏材料，以三维美术师的视角评审「跨软件资产导出」。材料为[参考尺寸、目标平台、镜头距离]。本题要检查命名规范。按项目前缀加类别重命名网格。先记录原判断，再引入情境“同名资产来自两人”。检查近景、侧面和运动中间帧，区分模型问题与显示问题。按制作顺序列出改动与预览检查位置。重点复核重名资产的来源编号。解释取舍时考虑这一点——乱名会让导入后找不到对应对象。未实测的部分写成待验证假设。

> Review Asset interchange in the role of the 3d artist using fictional or redacted material. Use [Reference size, target platform and shot distance]. Focus on Naming convention. Rename meshes with project prefix and category. Record the initial decision before the change “Two creators, same filename”. Inspect close, side and in-between views to separate asset defects from display issues. List changes in production order with preview checkpoints. Verify source IDs for namesakes. Justify your decision in light of this observation — Random names make imported objects hard to find. Label untested claims as hypotheses.

**专业人士为什么这样做 · Why professionals do this**

乱名会让导入后找不到对应对象。
Random names make imported objects hard to find.

**方法借鉴 · Method transfer**　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)　/　[研究原文 · Source](https://arxiv.org/abs/2612.24648)

核对连接表与外观图。渲染正确无法证明装配或承载合格。 哪一点也适用于“同名资产来自两人”的情境？
Compare connection records with renders. Appearance cannot establish fit or structural suitability. Which part transfers to the variation “Two creators, same filename”?

[回到本章 · Top](#start)　/　[全部工作室 · All studios](STUDIOS.md)　/　[**17　游戏与互动体验 · Games & interactive experiences**](studio-17.md)
