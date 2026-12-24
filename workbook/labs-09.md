<a id="top"></a>

# 196–208　三维、美术与沉浸体验 · 3D art and immersive media

[全部项目 · Labs](LABS.md)　·　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[图解词库 · Vocabulary](LAB-INDEX.md)

- [196　游戏美术资产制作 · Game art assets](labs-09.md#l196)
- [197　三维角色制作与绑定 · 3D character rigging](labs-09.md#l197)
- [198　数字雕塑与手办原型 · Digital sculpting and figurines](labs-09.md#l198)
- [199　三维环境与场景搭建 · 3D environments](labs-09.md#l199)
- [200　产品三维可视化 · Product visualisation](labs-09.md#l200)
- [201　摄影测量与实物重建 · Photogrammetry](labs-09.md#l201)
- [202　动态字体与节目包装 · Motion graphics package](labs-09.md#l202)
- [203　定格动画制作 · Stop-motion production](labs-09.md#l203)
- [204　动作捕捉与表演重定向 · Motion capture and retargeting](labs-09.md#l204)
- [205　增强现实导览 · AR interpretation](labs-09.md#l205)
- [206　虚拟现实体验 · VR experience](labs-09.md#l206)
- [207　数字孪生演示 · Digital twin demonstration](labs-09.md#l207)
- [208　互动投影装置 · Interactive projection](labs-09.md#l208)

先做项目中的小样，再从下表选需要的技能。主词直达图解与三级提示词。点击小分区可展开辨析和专题词组，原课案例用于练习方法，应用时换成本项目的材料和交付目标。

Start with the project sample. Select skills as needed. Each focus term opens its diagram and three prompts. Open a unit for comparisons and topic vocabulary. Adapt the source exercise to the materials and deliverable of your project.

只使用自有、获准或虚构材料。涉及发布、账户或批量改动时，先做可回退的样本，记录版本和授权范围。

Use original, authorized or fictional materials. For publishing, accounts or bulk changes, make a reversible sample and keep version and permission records.

**入门练习 · Warm-up**

为同一张椅子留三种距离的视图和线框图，列轮廓、网格和接缝各一处缺陷。

Supply three viewing distances and a wireframe of a chair. Identify silhouette, mesh and seam defects.

**论文与适用范围 · Research and limits**　[DB-3DME: From Dataset to Benchmark for Human-aligned Automatic 3D Mesh Evaluation](https://arxiv.org/abs/2606.10142)

DB-3DME 对照自动网格评价和人的判断。按观察距离记录分歧，避免把一个分数当成装配证明。

DB-3DME compares mesh metrics with human judgments. Track disagreement by viewing distance. Scores alone cannot establish assembly fit.

<a id="l196"></a>

## 196　游戏美术资产制作 · Game art assets

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C709　实时渲染性能与画质优化 · Real-time rendering performance](prompts/cases-14.md#c709)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c709)

> 用[帧耗时表]区分几何、材质和灯光瓶颈，列画质取舍。
>
> Isolate geometry, shading and light costs in [timings]. List trade-offs.

**交付 · Deliverable**　可入引擎的低模、材质和性能记录 · Engine-ready meshes, materials and performance notes

17 个技能分区 · units　/　21 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“可入引擎的低模、材质和性能记录”缩成能单独检查的一个样本，用“细节层级”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Engine-ready meshes, materials and performance notes). Annotate the first decision involving Level of detail. Save the original.

3. **变式 · Stress test**　加入“远近切换轮廓突跳”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Silhouette pops with distance. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　固定相机轨迹比较轮廓与帧耗时。按同一方法完成其余部分，交付“可入引擎的低模、材质和性能记录”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Compare silhouette and frame time on one path. Apply the check across the full deliverable (Engine-ready meshes, materials and performance notes). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 细节层级 · Level of detail

按显示大小切换模型复杂度

Vary mesh detail with screen size

![细节层级 · Level of detail · 远近切换轮廓突跳 · Silhouette pops with distance → 固定相机轨迹比较轮廓与帧耗时 · Compare silhouette and frame time on one path](figures/lab-196.png)

**初阶 · Start**

我是第一次做「游戏美术资产制作」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“细节层级”（按显示大小切换模型复杂度），让我指出它在哪里起作用。说明离完成“可入引擎的低模、材质和性能记录”还差哪一步。

I am new to Game art assets. Ask who will use the result and what materials I have. Demonstrate Level of detail (Vary mesh detail with screen size) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Engine-ready meshes, materials and performance notes.

**中阶 · Compare**

为「游戏美术资产制作」准备两版“可入引擎的低模、材质和性能记录”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“远近切换轮廓突跳”。对照“细节层级”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Game art assets. Target — Engine-ready meshes, materials and performance notes. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Silhouette pops with distance. Use Level of detail to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「游戏美术资产制作」的交付评审，审查[我的样稿与原始记录]。验收对象为“可入引擎的低模、材质和性能记录”。先独立判断，再处理“远近切换轮廓突跳”。用“细节层级”复核这一方案——固定相机轨迹比较轮廓与帧耗时。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Game art assets. Deliverable — Engine-ready meshes, materials and performance notes. Record your judgment before testing this change — Silhouette pops with distance. Evaluate the following proposal using Level of detail — Compare silhouette and frame time on one path. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

远近切换轮廓突跳。固定相机轨迹比较轮廓与帧耗时。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Silhouette pops with distance. Compare silhouette and frame time on one path. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 196　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 02　[硬表面与产品建模 · Hard-surface modeling](unit-06.md#k16-02) | [布尔运算 · Boolean operation](atlas-14.md#k16-02) | [共面处的重复面或孔洞<br>overlap or gap at the shared plane](studio-16.md#t16-02) |
| 03　[角色与生物雕刻 · Character and creature sculpting](unit-06.md#k16-03) | [对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03) | [伤痕所在侧的独立细节<br>unique detail on the marked side](studio-16.md#t16-03) |
| 04　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 05　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 06　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 07　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 08　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 09　[布料、粒子与物理模拟 · Cloth, particles and simulation](unit-06.md#k16-13) | [碰撞体积 · Collision volume](atlas-15.md#k16-13) | [碰撞边界与外形的偏差<br>collider-to-mesh gap](studio-16.md#t16-13) |
| 10　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 11　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 12　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 13　[像素画与精灵图集 · Pixel art and sprite sheets](unit-06.md#k17-10) | [精灵帧 · Sprite frame](atlas-15.md#k17-10) | [循环接缝重复帧数<br>duplicate frames at loop boundary](studio-17.md#t17-10) |
| 14　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 15　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 16　[美术与精灵 · Game art](unit-19.md#k68-10) | [精灵帧 · Sprite frame](atlas-15.md#k17-10) <br>[调色板 · Palette](atlas-22.md#kx17-8a) <br>[色深 · Color depth](atlas-22.md#kx17-8b) <br>[游戏概念设计 · Game concept art](atlas-12.md#ko39-4) <br>[洋葱皮 · Onion skinning](atlas-15.md#k16-11) | [船只精灵表<br>boat sprites](project-68.md#s10) |
| 17　[场景和碰撞 · Scenes and collisions](unit-19.md#k68-11) | [碰撞体 · Collider](atlas-15.md#k17-11) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作间距 · Spacing](atlas-26.md#kt77-04) | [岸线碰撞图<br>coast bounds](project-68.md#s11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[斯坦福大学 · CS147 项目作业 · Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-08.md#l195)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l197)

---

<a id="l197"></a>

## 197　三维角色制作与绑定 · 3D character rigging

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C705　角色面部表情与口形驱动 · Facial rig and lip sync](prompts/cases-14.md#c705)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c705)

> 按[对白时间码]写口形、眉眼和闭唇关键帧，标穿插风险。
>
> Cue mouth, eyes and lip closures from [dialogue times].

**交付 · Deliverable**　可摆姿模型、控制器与动作测试 · Poseable rig, controls and motion tests

16 个技能分区 · units　/　45 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“可摆姿模型、控制器与动作测试”缩成能单独检查的一个样本，用“关节变形测试”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Poseable rig, controls and motion tests). Annotate the first decision involving Joint deformation test. Save the original.

3. **变式 · Stress test**　加入“屈肘时关节塌陷”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Elbow collapses when bent. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　分查拓扑和权重，静态姿势会掩盖缺陷。按同一方法完成其余部分，交付“可摆姿模型、控制器与动作测试”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Inspect mesh and weights beyond rest pose. Apply the check across the full deliverable (Poseable rig, controls and motion tests). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 关节变形测试 · Joint deformation test

用极端姿态检查网格变形

Inspect mesh at challenging poses

![关节变形测试 · Joint deformation test · 屈肘时关节塌陷 · Elbow collapses when bent → 分查拓扑和权重，静态姿势会掩盖缺陷 · Inspect mesh and weights beyond rest pose](figures/lab-197.png)

**初阶 · Start**

我是第一次做「三维角色制作与绑定」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“关节变形测试”（用极端姿态检查网格变形），让我指出它在哪里起作用。说明离完成“可摆姿模型、控制器与动作测试”还差哪一步。

I am new to 3D character rigging. Ask who will use the result and what materials I have. Demonstrate Joint deformation test (Inspect mesh at challenging poses) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Poseable rig, controls and motion tests.

**中阶 · Compare**

为「三维角色制作与绑定」准备两版“可摆姿模型、控制器与动作测试”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“屈肘时关节塌陷”。对照“关节变形测试”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for 3D character rigging. Target — Poseable rig, controls and motion tests. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Elbow collapses when bent. Use Joint deformation test to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「三维角色制作与绑定」的交付评审，审查[我的样稿与原始记录]。验收对象为“可摆姿模型、控制器与动作测试”。先独立判断，再处理“屈肘时关节塌陷”。用“关节变形测试”复核这一方案——分查拓扑和权重，静态姿势会掩盖缺陷。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for 3D character rigging. Deliverable — Poseable rig, controls and motion tests. Record your judgment before testing this change — Elbow collapses when bent. Evaluate the following proposal using Joint deformation test — Inspect mesh and weights beyond rest pose. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

屈肘时关节塌陷。分查拓扑和权重，静态姿势会掩盖缺陷。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Elbow collapses when bent. Inspect mesh and weights beyond rest pose. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 197　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 02　[硬表面与产品建模 · Hard-surface modeling](unit-06.md#k16-02) | [布尔运算 · Boolean operation](atlas-14.md#k16-02) | [共面处的重复面或孔洞<br>overlap or gap at the shared plane](studio-16.md#t16-02) |
| 03　[角色与生物雕刻 · Character and creature sculpting](unit-06.md#k16-03) | [对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03) | [伤痕所在侧的独立细节<br>unique detail on the marked side](studio-16.md#t16-03) |
| 04　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 05　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 06　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 07　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 08　[骨骼绑定与蒙皮 · Rigging and skinning](unit-06.md#k16-09) | [权重绘制 · Weight painting](atlas-14.md#k16-09) | [两个关节共同影响的顶点<br>vertices shared by two joints](studio-16.md#t16-09) |
| 09　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 10　[动作捕捉与清理 · Motion capture cleanup](unit-06.md#k16-14) | [滤波平滑 · Filter smoothing](atlas-15.md#k16-14) | [平滑后丢失的动作峰值<br>motion peak lost to smoothing](studio-16.md#t16-14) |
| 11　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 12　[造型和比例 · Character design](unit-19.md#k77-02) | [角色设定表 · Model sheet](atlas-26.md#kt77-02) <br>[比例基准 · Scale reference](atlas-14.md#k16-01) <br>[参考图 · Reference image](atlas-21.md#kx16-1a) <br>[比例尺 · Scale reference](atlas-21.md#kx16-1b) <br>[面部比例 · Facial proportions](atlas-11.md#ko34-1) <br>[面部表情 · Facial expression](atlas-11.md#ko34-2) <br>[剪影设计 · Silhouette design](atlas-11.md#ko34-3) <br>[服装设计 · Costume design](atlas-11.md#ko34-4) <br>[动态线 · Line of action](atlas-11.md#ko34-5) <br>[透视缩短 · Foreshortening](atlas-11.md#ko34-6) <br>[动作相位 · Action phase](atlas-11.md#ko34-7) <br>[躯干扭转 · Torso twist](atlas-11.md#ko34-8) <br>[动作分解 · Action breakdown](atlas-11.md#ko34-9) <br>[跟随动作 · Follow-through](atlas-11.md#ko34-10) <br>[角色转面图 · Character turnaround](atlas-11.md#ko34-11) <br>[设定表 · Model sheet](atlas-11.md#ko34-12) <br>[对立式平衡 · Contrapposto](atlas-11.md#ko34-13) <br>[预备动作 · Anticipation](atlas-11.md#ko34-14) <br>[重心 · Center of gravity](atlas-11.md#ko34-15) <br>[剪影测试 · Silhouette test](atlas-11.md#ko34-16) <br>[表情表 · Expression sheet](atlas-11.md#ko34-17) <br>[动作弧线 · Motion arc](atlas-11.md#ko34-18) <br>[负重褶皱 · Tension folds](atlas-11.md#ko34-19) | [正侧面设定图<br>model sheet](project-77.md#s02) |
| 13　[二维关键姿态 · Key poses](unit-20.md#k77-09) | [预备动作 · Anticipation](atlas-26.md#kt77-03) <br>[洋葱皮 · Onion skinning](atlas-15.md#k16-11) <br>[精灵帧 · Sprite frame](atlas-15.md#k17-10) <br>[动作幅度 · Motion magnitude](atlas-21.md#kx13-4a) | [蹲起关键帧<br>key poses](project-77.md#s09) |
| 14　[节奏与重量 · Timing and weight](unit-20.md#k77-10) | [动作间距 · Spacing](atlas-26.md#kt77-04) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) <br>[滤波平滑 · Filter smoothing](atlas-15.md#k16-14) <br>[运动模糊 · Motion blur](atlas-12.md#ko38-21) | [逐帧间距图<br>spacing chart](project-77.md#s10) |
| 15　[接触与脚步 · Foot contacts](unit-20.md#k77-11) | [脚滑 · Foot sliding](atlas-26.md#kt77-05) <br>[跟踪点 · Tracking point](atlas-15.md#k16-12) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作相位 · Movement phase](atlas-19.md#k48-08) | [支撑脚坐标表<br>planted foot trace](project-77.md#s11) |
| 16　[绑定和动作 · Rigging](unit-20.md#k77-14) | [权重绘制 · Weight painting](atlas-14.md#k16-09) <br>[运动跟踪 · Motion tracking](atlas-14.md#k13-12) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) | [关节活动测试<br>rig test](project-77.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[加州艺术学院角色动画本科 · CalArts Character Animation BFA](https://calarts.edu/academics/programs-and-degrees/bfa-character-animation)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[P77 AnimationBench: Are Video Models Good at Character-Centric Animation?](PROJECT-RESEARCH.md#p77)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l196)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l198)

---

<a id="l198"></a>

## 198　数字雕塑与手办原型 · Digital sculpting and figurines

**交付 · Deliverable**　数字雕塑、分件图和打印样件 · Sculpt, part breakdown and print sample

18 个技能分区 · units　/　29 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“数字雕塑、分件图和打印样件”缩成能单独检查的一个样本，用“分件线”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Sculpt, part breakdown and print sample). Annotate the first decision involving Parting seam. Save the original.

3. **变式 · Stress test**　加入“人脸中央出现拼缝”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Seam crosses face. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　移到造型转折处减少视觉干扰。按同一方法完成其余部分，交付“数字雕塑、分件图和打印样件”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Move join to a natural edge. Apply the check across the full deliverable (Sculpt, part breakdown and print sample). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 分件线 · Parting seam

模型拆分后重新连接的边界

Joint between separated pieces

![分件线 · Parting seam · 人脸中央出现拼缝 · Seam crosses face → 移到造型转折处减少视觉干扰 · Move join to a natural edge](figures/lab-198.png)

**初阶 · Start**

我是第一次做「数字雕塑与手办原型」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“分件线”（模型拆分后重新连接的边界），让我指出它在哪里起作用。说明离完成“数字雕塑、分件图和打印样件”还差哪一步。

I am new to Digital sculpting and figurines. Ask who will use the result and what materials I have. Demonstrate Parting seam (Joint between separated pieces) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Sculpt, part breakdown and print sample.

**中阶 · Compare**

为「数字雕塑与手办原型」准备两版“数字雕塑、分件图和打印样件”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“人脸中央出现拼缝”。对照“分件线”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Digital sculpting and figurines. Target — Sculpt, part breakdown and print sample. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Seam crosses face. Use Parting seam to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「数字雕塑与手办原型」的交付评审，审查[我的样稿与原始记录]。验收对象为“数字雕塑、分件图和打印样件”。先独立判断，再处理“人脸中央出现拼缝”。用“分件线”复核这一方案——移到造型转折处减少视觉干扰。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Digital sculpting and figurines. Deliverable — Sculpt, part breakdown and print sample. Record your judgment before testing this change — Seam crosses face. Evaluate the following proposal using Parting seam — Move join to a natural edge. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

人脸中央出现拼缝。移到造型转折处减少视觉干扰。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Seam crosses face. Move join to a natural edge. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 198　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 02　[硬表面与产品建模 · Hard-surface modeling](unit-06.md#k16-02) | [布尔运算 · Boolean operation](atlas-14.md#k16-02) | [共面处的重复面或孔洞<br>overlap or gap at the shared plane](studio-16.md#t16-02) |
| 03　[角色与生物雕刻 · Character and creature sculpting](unit-06.md#k16-03) | [对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03) | [伤痕所在侧的独立细节<br>unique detail on the marked side](studio-16.md#t16-03) |
| 04　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 05　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 06　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 07　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 08　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 09　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 10　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 11　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 12　[材料选型与成本比较 · Materials and cost trade-offs](unit-13.md#k41-06) | [材料牌号 · Material grade](atlas-18.md#k41-06) | [完整牌号和规格表出处<br>full grade and specification source](studio-41.md#t41-06) |
| 13　[3D 打印与切片预览 · 3D printing and slicing](unit-13.md#k41-07) | [支撑结构 · Support structure](atlas-18.md#k41-07) | [预览中的新增悬空范围<br>new overhang in preview](studio-41.md#t41-07) |
| 14　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 15　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |
| 16　[几何与参数 · Parametric design](unit-20.md#k84-05) | [倒角 · Chamfer](atlas-18.md#k41-01) <br>[特征树 · Feature tree](atlas-18.md#k41-03) <br>[布尔运算 · Boolean operation](atlas-14.md#k16-02) <br>[倒角 · Bevel](atlas-21.md#kx16-3a) <br>[圆角 · Fillet](atlas-21.md#kx16-3b) <br>[参数滑块 · Parameter slider](atlas-16.md#k28-14) | [参数草图<br>dimension sketch](project-84.md#s05) |
| 17　[装配和剖视 · Assembly](unit-20.md#k84-06) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) <br>[装配体 · Assembly](atlas-18.md#k41-05) <br>[爆炸图 · Exploded view](atlas-24.md#kx41-2a) <br>[剖视图 · Section view](atlas-24.md#kx41-2b) <br>[爆炸路径 · Exploded path](atlas-15.md#k16-15) | [装配顺序图<br>assembly order](project-84.md#s06) |
| 18　[尺寸公差 · Tolerances](unit-20.md#k84-07) | [公差叠加 · Tolerance stack-up](atlas-26.md#kt84-02) <br>[公称尺寸 · Nominal dimension](atlas-24.md#kx41-1a) <br>[极限尺寸 · Limit dimensions](atlas-24.md#kx41-1b) <br>[测量误差 · Measurement error](atlas-06.md#ko15-11) <br>[最小间隙 · Minimum clearance](atlas-06.md#ko15-28) <br>[尺寸图 · Dimension drawing](atlas-06.md#ko15-29) | [最大最小间隙表<br>clearance limits](project-84.md#s07) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[罗德岛设计学院 · 本科培养方案 · RISD · BFA curriculum](https://www.risd.edu/academics/graphic-design/bachelors-program)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R01 作者访谈 · Practitioner interviews](STUDIO-RESEARCH.md#r01)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l197)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l199)

---

<a id="l199"></a>

## 199　三维环境与场景搭建 · 3D environments

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C659　世界观概念美术设定集 · Visual world bible](prompts/cases-10.md#c659)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-10.md#c659)

> 依据[世界设定]约束地貌、建筑尺度与道具材质，写跨场景一致性规则。
>
> Set terrain, scale and material rules across [fictional world].

**交付 · Deliverable**　模块化场景、灯光与镜头漫游 · Modular set, lighting and walkthrough

15 个技能分区 · units　/　82 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“模块化场景、灯光与镜头漫游”缩成能单独检查的一个样本，用“模块套件”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Modular set, lighting and walkthrough). Annotate the first decision involving Modular kit. Save the original.

3. **变式 · Stress test**　加入“连续五段墙后门错位”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Door drifts after five walls. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　核查拼接基点，重复误差会累积。按同一方法完成其余部分，交付“模块化场景、灯光与镜头漫游”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check pivots to stop accumulated drift. Apply the check across the full deliverable (Modular set, lighting and walkthrough). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 模块套件 · Modular kit

按共用尺寸拼接的一组部件

Reusable parts on a shared grid

![模块套件 · Modular kit · 连续五段墙后门错位 · Door drifts after five walls → 核查拼接基点，重复误差会累积 · Check pivots to stop accumulated drift](figures/lab-199.png)

**初阶 · Start**

我是第一次做「三维环境与场景搭建」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“模块套件”（按共用尺寸拼接的一组部件），让我指出它在哪里起作用。说明离完成“模块化场景、灯光与镜头漫游”还差哪一步。

I am new to 3D environments. Ask who will use the result and what materials I have. Demonstrate Modular kit (Reusable parts on a shared grid) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Modular set, lighting and walkthrough.

**中阶 · Compare**

为「三维环境与场景搭建」准备两版“模块化场景、灯光与镜头漫游”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“连续五段墙后门错位”。对照“模块套件”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for 3D environments. Target — Modular set, lighting and walkthrough. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Door drifts after five walls. Use Modular kit to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「三维环境与场景搭建」的交付评审，审查[我的样稿与原始记录]。验收对象为“模块化场景、灯光与镜头漫游”。先独立判断，再处理“连续五段墙后门错位”。用“模块套件”复核这一方案——核查拼接基点，重复误差会累积。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for 3D environments. Deliverable — Modular set, lighting and walkthrough. Record your judgment before testing this change — Door drifts after five walls. Evaluate the following proposal using Modular kit — Check pivots to stop accumulated drift. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

连续五段墙后门错位。核查拼接基点，重复误差会累积。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Door drifts after five walls. Check pivots to stop accumulated drift. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 199　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 02　[硬表面与产品建模 · Hard-surface modeling](unit-06.md#k16-02) | [布尔运算 · Boolean operation](atlas-14.md#k16-02) | [共面处的重复面或孔洞<br>overlap or gap at the shared plane](studio-16.md#t16-02) |
| 03　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 04　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 05　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 06　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 07　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 08　[布料、粒子与物理模拟 · Cloth, particles and simulation](unit-06.md#k16-13) | [碰撞体积 · Collision volume](atlas-15.md#k16-13) | [碰撞边界与外形的偏差<br>collider-to-mesh gap](studio-16.md#t16-13) |
| 09　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 10　[世界与环境 · Environment](unit-19.md#k77-03) | [建筑形态 · Architectural form](atlas-11.md#ko35-1) <br>[地形起伏 · Relief](atlas-11.md#ko35-2) <br>[植被层次 · Vegetation layers](atlas-11.md#ko35-3) <br>[毛毛雨 · Drizzle](atlas-11.md#ko35-4) <br>[雨幕 · Rain curtain](atlas-11.md#ko35-5) <br>[薄雾 · Mist](atlas-11.md#ko35-6) <br>[残留水迹 · Residual moisture](atlas-11.md#ko35-7) <br>[风向线索 · Wind cues](atlas-11.md#ko35-8) <br>[地平轮廓 · Skyline](atlas-11.md#ko35-9) <br>[尺度参照 · Scale reference](atlas-11.md#ko35-10) <br>[能见度 · Visibility](atlas-11.md#ko35-11) <br>[积云 · Cumulus](atlas-11.md#ko35-12) <br>[层云 · Stratus](atlas-11.md#ko35-13) <br>[降水带 · Rain shaft](atlas-11.md#ko35-14) <br>[谷雾 · Valley fog](atlas-11.md#ko35-15) <br>[纹理梯度 · Texture gradient](atlas-11.md#ko35-16) <br>[环境主导构图 · Environmental framing](atlas-10.md#ko25-12) <br>[引导线 · Leading lines](atlas-10.md#ko25-24) <br>[消失点 · Vanishing point](atlas-10.md#ko25-29) <br>[平面化构图 · Planar composition](atlas-10.md#ko25-30) <br>[空间分层 · Depth planes](atlas-10.md#ko25-31) <br>[遮挡关系 · Occlusion](atlas-10.md#ko25-32) <br>[空气透视 · Atmospheric perspective](atlas-10.md#ko25-33) | [水洼尺度图<br>puddle scale](project-77.md#s03) |
| 11　[色彩脚本 · Colour script](unit-19.md#k77-05) | [互补色 · Complementary colors](atlas-11.md#ko32-1) <br>[类似色 · Analogous colors](atlas-11.md#ko32-2) <br>[分裂互补 · Split complement](atlas-11.md#ko32-3) <br>[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4) <br>[强调色 · Accent color](atlas-11.md#ko32-5) <br>[低明度配色 · Dark color palette](atlas-11.md#ko32-6) <br>[自然色系 · Earth tones](atlas-11.md#ko32-7) <br>[霓虹配色 · Neon palette](atlas-11.md#ko32-8) <br>[无彩色 · Achromatic palette](atlas-11.md#ko32-9) <br>[局部留色 · Selective color](atlas-11.md#ko32-10) <br>[近中性色 · Near neutrals](atlas-11.md#ko32-11) <br>[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12) <br>[色相 · Hue](atlas-11.md#ko32-15) <br>[明度 · Value](atlas-11.md#ko32-16) <br>[饱和度 · Saturation](atlas-11.md#ko32-17) <br>[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18) <br>[三等分配色 · Triadic scheme](atlas-11.md#ko32-19) <br>[双互补色 · Tetradic scheme](atlas-11.md#ko32-20) <br>[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21) <br>[色彩面积比 · Color proportion](atlas-11.md#ko32-22) <br>[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23) <br>[色域 · Color gamut](atlas-11.md#ko32-24) <br>[风格一致性 · Style consistency](atlas-12.md#k01-16) | [动作段配色板<br>scene palette](project-77.md#s05) |
| 12　[场景布局 · Layout](unit-19.md#k77-08) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) <br>[主体突出 · Subject emphasis](atlas-10.md#ko25-9) <br>[中心构图 · Central composition](atlas-10.md#ko25-13) <br>[三分法 · Rule of thirds](atlas-10.md#ko25-14) <br>[框中框 · Frame within a frame](atlas-10.md#ko25-18) <br>[负空间 · Negative space](atlas-10.md#ko25-19) <br>[视平线 · Horizon line](atlas-10.md#ko25-42) <br>[引导空间 · Lead room](atlas-10.md#ko25-43) <br>[大远景 · Extreme long shot · ELS](atlas-11.md#ko28-1) <br>[远景 · Long shot · LS](atlas-11.md#ko28-2) <br>[全景 · Full shot · FS](atlas-11.md#ko28-3) <br>[中景 · Medium shot · MS](atlas-11.md#ko28-4) <br>[近景 · Medium close-up · MCU](atlas-11.md#ko28-5) <br>[特写 · Close-up · CU](atlas-11.md#ko28-6) <br>[大特写 · Extreme close-up · ECU](atlas-11.md#ko28-7) | [跳跃路径图<br>jump path](project-77.md#s08) |
| 13　[分层和灯光 · Lighting layers](unit-20.md#k77-15) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) <br>[主光 · Key light](atlas-22.md#kx16-8a) <br>[补光 · Fill light](atlas-22.md#kx16-8b) <br>[硬光 · Hard light](atlas-11.md#ko31-1) <br>[柔光 · Soft light](atlas-11.md#ko31-2) <br>[漫射 · Diffusion](atlas-11.md#ko31-3) <br>[低反差 · Low contrast](atlas-11.md#ko31-4) <br>[中等反差 · Moderate contrast](atlas-11.md#ko31-5) <br>[高反差 · High contrast](atlas-11.md#ko31-6) <br>[高调 · High key](atlas-11.md#ko31-7) <br>[中间调 · Midtones](atlas-11.md#ko31-8) | [接触阴影图<br>contact shadows](project-77.md#s15) |
| 14　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 15　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[麻省理工学院 · 城市设计现场观察课 · MIT · Urban design field observation](https://ocw.mit.edu/courses/11-328j-urban-design-skills-observing-interpreting-and-representing-the-city-fall-2004/)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R57 街道实测与感知 · Street use and perception](STUDIO-RESEARCH.md#r57)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l198)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l200)

---

<a id="l200"></a>

## 200　产品三维可视化 · Product visualisation

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C589　三维模型查看与标注器 · 3D model viewer](prompts/cases-05.md#c589)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-05.md#c589)

> 对[三维装配]说明模型树命名、剖切方向和批注坐标如何跟随部件。
>
> Specify object names, section direction and attached annotation coordinates for [assembly].

**交付 · Deliverable**　棚拍级渲染、爆炸图和转台动画 · Renders, exploded view and turntable

17 个技能分区 · units　/　18 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“棚拍级渲染、爆炸图和转台动画”缩成能单独检查的一个样本，用“转台渲染”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Renders, exploded view and turntable). Annotate the first decision involving Turntable render. Save the original.

3. **变式 · Stress test**　加入“背面材质突然变化”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Surface changes on the back. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　固定灯光转满一周揭露贴图接缝。按同一方法完成其余部分，交付“棚拍级渲染、爆炸图和转台动画”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Rotate fully under fixed lights to expose seams. Apply the check across the full deliverable (Renders, exploded view and turntable). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 转台渲染 · Turntable render

绕物体连续展示各面

Show an object through a full rotation

![转台渲染 · Turntable render · 背面材质突然变化 · Surface changes on the back → 固定灯光转满一周揭露贴图接缝 · Rotate fully under fixed lights to expose seams](figures/lab-200.png)

**初阶 · Start**

我是第一次做「产品三维可视化」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“转台渲染”（绕物体连续展示各面），让我指出它在哪里起作用。说明离完成“棚拍级渲染、爆炸图和转台动画”还差哪一步。

I am new to Product visualisation. Ask who will use the result and what materials I have. Demonstrate Turntable render (Show an object through a full rotation) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Renders, exploded view and turntable.

**中阶 · Compare**

为「产品三维可视化」准备两版“棚拍级渲染、爆炸图和转台动画”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“背面材质突然变化”。对照“转台渲染”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Product visualisation. Target — Renders, exploded view and turntable. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Surface changes on the back. Use Turntable render to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「产品三维可视化」的交付评审，审查[我的样稿与原始记录]。验收对象为“棚拍级渲染、爆炸图和转台动画”。先独立判断，再处理“背面材质突然变化”。用“转台渲染”复核这一方案——固定灯光转满一周揭露贴图接缝。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Product visualisation. Deliverable — Renders, exploded view and turntable. Record your judgment before testing this change — Surface changes on the back. Evaluate the following proposal using Turntable render — Rotate fully under fixed lights to expose seams. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

背面材质突然变化。固定灯光转满一周揭露贴图接缝。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Surface changes on the back. Rotate fully under fixed lights to expose seams. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 200　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 02　[硬表面与产品建模 · Hard-surface modeling](unit-06.md#k16-02) | [布尔运算 · Boolean operation](atlas-14.md#k16-02) | [共面处的重复面或孔洞<br>overlap or gap at the shared plane](studio-16.md#t16-02) |
| 03　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 04　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 05　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 06　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 07　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 08　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 09　[产品拆解与爆炸动画 · Product exploded views](unit-06.md#k16-15) | [爆炸路径 · Exploded path](atlas-15.md#k16-15) | [两条路径首次相交点<br>first path intersection](studio-16.md#t16-15) |
| 10　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 11　[店铺结构与商品分类 · Storefront navigation](unit-10.md#k32-02) | [类目映射 · Category mapping](atlas-16.md#k32-02) | [两个类目的选择依据<br>category choice criteria](studio-32.md#t32-02) |
| 12　[多规格商品建档 · Variant catalogs](unit-10.md#k32-03) | [SKU · Stock keeping unit](atlas-16.md#k32-03) | [颜色与单品编号对应表<br>colour-to-SKU mapping](studio-32.md#t32-03) |
| 13　[商品上架与属性校验 · Listing checks](unit-10.md#k32-04) | [必填属性 · Required attributes](atlas-16.md#k32-04) | [缺少单位的商品字段<br>field lacking a unit](studio-32.md#t32-04) |
| 14　[商品主图与详情页编排 · Product galleries and detail pages](unit-10.md#k32-05) | [主图点击率 · Main image CTR](atlas-16.md#k32-05) | [同批曝光到下单的转化<br>orders per matched exposure](studio-32.md#t32-05) |
| 15　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |
| 16　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 17　[物料清单与版本控制 · Bills of materials and revisions](unit-13.md#k41-14) | [物料清单 · Bill of materials](atlas-18.md#k41-14) | [替代件编号和适用版本<br>substitute ID and applicable version](studio-41.md#t41-14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[哈佛商学院在线课程 · 数字营销战略 · Harvard Business School Online · Digital marketing strategy](https://online.hbs.edu/courses/digital-marketing-strategy)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R32 购物需求遗漏 · Missing shopping constraints](STUDIO-RESEARCH.md#r32)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l199)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l201)

---

<a id="l201"></a>

## 201　摄影测量与实物重建 · Photogrammetry

**交付 · Deliverable**　带尺度参照的实物数字模型 · Scaled digital replica

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“带尺度参照的实物数字模型”缩成能单独检查的一个样本，用“尺度约束”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Scaled digital replica). Annotate the first decision involving Scale constraint. Save the original.

3. **变式 · Stress test**　加入“形状正确尺寸翻倍”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Shape right but size doubled. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　另取已知距离复核，避免只验标定边。按同一方法完成其余部分，交付“带尺度参照的实物数字模型”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Verify against an independent distance. Apply the check across the full deliverable (Scaled digital replica). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 尺度约束 · Scale constraint

用已知距离确定模型比例

Use a known length to set scale

![尺度约束 · Scale constraint · 形状正确尺寸翻倍 · Shape right but size doubled → 另取已知距离复核，避免只验标定边 · Verify against an independent distance](figures/lab-201.png)

**初阶 · Start**

我是第一次做「摄影测量与实物重建」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“尺度约束”（用已知距离确定模型比例），让我指出它在哪里起作用。说明离完成“带尺度参照的实物数字模型”还差哪一步。

I am new to Photogrammetry. Ask who will use the result and what materials I have. Demonstrate Scale constraint (Use a known length to set scale) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Scaled digital replica.

**中阶 · Compare**

为「摄影测量与实物重建」准备两版“带尺度参照的实物数字模型”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“形状正确尺寸翻倍”。对照“尺度约束”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Photogrammetry. Target — Scaled digital replica. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Shape right but size doubled. Use Scale constraint to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「摄影测量与实物重建」的交付评审，审查[我的样稿与原始记录]。验收对象为“带尺度参照的实物数字模型”。先独立判断，再处理“形状正确尺寸翻倍”。用“尺度约束”复核这一方案——另取已知距离复核，避免只验标定边。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Photogrammetry. Deliverable — Scaled digital replica. Record your judgment before testing this change — Shape right but size doubled. Evaluate the following proposal using Scale constraint — Verify against an independent distance. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

形状正确尺寸翻倍。另取已知距离复核，避免只验标定边。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Shape right but size doubled. Verify against an independent distance. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 201　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[手机拍摄与参数选择 · Phone camera settings](unit-04.md#k12-01) | [曝光锁定 · Exposure lock](atlas-14.md#k12-01) | [阴影前后的主体亮度<br>subject brightness in shade](studio-12.md#t12-01) |
| 02　[相机曝光与对焦实操 · Exposure and focusing](unit-04.md#k12-02) | [手动对焦 · Manual focus](atlas-14.md#k12-02) | [目标与前景清晰度<br>subject versus foreground sharpness](studio-12.md#t12-02) |
| 03　[商品棚拍布光 · Studio product lighting](unit-04.md#k12-05) | [主光方位 · Key light position](atlas-14.md#k12-05) | [投影方向与反光位置<br>shadow direction and reflections](studio-12.md#t12-05) |
| 04　[建筑与室内实拍 · Architecture and interiors](unit-04.md#k12-07) | [垂直校正 · Vertical correction](atlas-14.md#k12-07) | [垂直线和校正裁边<br>verticals and crop loss](studio-12.md#t12-07) |
| 05　[风光与夜景摄影 · Landscape and night photography](unit-04.md#k12-08) | [包围曝光 · Bracketing](atlas-14.md#k12-08) | [合成时的重影位置<br>motion ghost location](studio-12.md#t12-08) |
| 06　[活动跟拍与必拍清单 · Event coverage](unit-04.md#k12-10) | [必拍镜头清单 · Must-have shot list](atlas-14.md#k12-10) | [未拍镜头与替代素材<br>missing shots and substitutes](studio-12.md#t12-10) |
| 07　[选片与系列编排 · Culling and sequencing](unit-04.md#k12-11) | [初选 · Culling](atlas-14.md#k12-11) | [眼部原尺寸焦点<br>eye focus at full size](studio-12.md#t12-11) |
| 08　[RAW 调色与批量统一 · RAW processing and color matching](unit-04.md#k12-12) | [白平衡 · White balance](atlas-14.md#k12-12) | [两种光源下的中性参照<br>neutral references in both lights](studio-12.md#t12-12) |
| 09　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 10　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 11　[UV 展开与贴图烘焙 · UV layouts and texture baking](unit-06.md#k16-06) | [UV 岛 · UV island](atlas-14.md#k16-06) | [正面纹理跨缝对齐<br>front seam alignment](studio-16.md#t16-06) |
| 12　[材质节点与着色器 · Materials and shaders](unit-06.md#k16-07) | [置换贴图 · Displacement map](atlas-14.md#k16-07) | [位移前后的剪影差异<br>silhouette shift](studio-16.md#t16-07) |
| 13　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 14　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 15　[零件尺寸与公差标注 · Dimensioning and tolerances](unit-13.md#k41-04) | [配合间隙 · Fit clearance](atlas-18.md#k41-04) | [极限组合下的间隙区间<br>clearance range at tolerance extremes](studio-41.md#t41-04) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[麻省理工学院 · 以摄影调查场所的作业 · MIT · Photography as inquiry assignments](https://ocw.mit.edu/courses/11-309j-sensing-place-photography-as-inquiry-fall-2012/pages/assignments/)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R12 构图问题定位 · Localising composition issues](STUDIO-RESEARCH.md#r12)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l200)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l202)

---

<a id="l202"></a>

## 202　动态字体与节目包装 · Motion graphics package

**交付 · Deliverable**　片头、字幕条、转场和模板 · Titles, lower thirds, transitions and templates

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“片头、字幕条、转场和模板”缩成能单独检查的一个样本，用“停留帧”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Titles, lower thirds, transitions and templates). Annotate the first decision involving Hold frames. Save the original.

3. **变式 · Stress test**　加入“标题刚入场就消失”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Title leaves as it arrives. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　扣除进出动画再计可读时间。按同一方法完成其余部分，交付“片头、字幕条、转场和模板”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Measure reading time apart from transitions. Apply the check across the full deliverable (Titles, lower thirds, transitions and templates). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 停留帧 · Hold frames

保留静止画面供阅读

Static frames for reading

![停留帧 · Hold frames · 标题刚入场就消失 · Title leaves as it arrives → 扣除进出动画再计可读时间 · Measure reading time apart from transitions](figures/lab-202.png)

**初阶 · Start**

我是第一次做「动态字体与节目包装」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“停留帧”（保留静止画面供阅读），让我指出它在哪里起作用。说明离完成“片头、字幕条、转场和模板”还差哪一步。

I am new to Motion graphics package. Ask who will use the result and what materials I have. Demonstrate Hold frames (Static frames for reading) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Titles, lower thirds, transitions and templates.

**中阶 · Compare**

为「动态字体与节目包装」准备两版“片头、字幕条、转场和模板”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“标题刚入场就消失”。对照“停留帧”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Motion graphics package. Target — Titles, lower thirds, transitions and templates. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Title leaves as it arrives. Use Hold frames to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「动态字体与节目包装」的交付评审，审查[我的样稿与原始记录]。验收对象为“片头、字幕条、转场和模板”。先独立判断，再处理“标题刚入场就消失”。用“停留帧”复核这一方案——扣除进出动画再计可读时间。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Motion graphics package. Deliverable — Titles, lower thirds, transitions and templates. Record your judgment before testing this change — Title leaves as it arrives. Evaluate the following proposal using Hold frames — Measure reading time apart from transitions. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

标题刚入场就消失。扣除进出动画再计可读时间。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Title leaves as it arrives. Measure reading time apart from transitions. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 202　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[中英文字体搭配 · Bilingual typography](unit-01.md#k01-05) | [字重 · Font weight](atlas-12.md#k01-05) | [双语笔画黑度对照<br>bilingual stroke density](studio-01.md#t01-05) |
| 02　[成套图标设计 · Icon sets](unit-01.md#k01-08) | [网格 · Grid](atlas-12.md#k01-08) | [单列阅读顺序<br>single-column reading order](studio-01.md#t01-08) |
| 03　[系列图一致性检查 · Consistency across a series](unit-01.md#k01-16) | [风格一致性 · Style consistency](atlas-12.md#k01-16) | [两位作者的同类线条<br>matching strokes across artists](studio-01.md#t01-16) |
| 04　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 05　[二维逐帧与骨骼动画 · 2D frame and rig animation](unit-06.md#k16-11) | [洋葱皮 · Onion skinning](atlas-15.md#k16-11) | [相邻姿势最大间距<br>largest pose interval](studio-16.md#t16-11) |
| 06　[动态图形与片头 · Motion graphics and titles](unit-06.md#k16-12) | [跟踪点 · Tracking point](atlas-15.md#k16-12) | [最后可见的跟踪帧<br>last trackable frame](studio-16.md#t16-12) |
| 07　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 08　[剧本拆成分镜与镜头表 · Shot lists from scripts](unit-05.md#k13-01) | [分镜脚本 · Storyboard script](atlas-14.md#k13-01) | [信息首次出现的镜号<br>first disclosure shot](studio-13.md#t13-01) |
| 09　[图生视频与首尾帧控制 · Image-to-video and keyframes](unit-05.md#k13-03) | [首尾帧 · Start and end frames](atlas-14.md#k13-03) | [起止运动方向<br>start and end directions](studio-13.md#t13-03) |
| 10　[粗剪到精剪 · Rough-to-fine editing](unit-05.md#k13-09) | [粗剪 · Rough cut](atlas-14.md#k13-09) | [删剪后动机可见的镜头<br>remaining motivation cue](studio-13.md#t13-09) |
| 11　[转场与变速设计 · Transitions and speed changes](unit-05.md#k13-11) | [速度曲线 · Speed ramp](atlas-14.md#k13-11) | [动作峰值帧的位置<br>peak action frame](studio-13.md#t13-11) |
| 12　[字幕校时与多语版本 · Caption timing and language versions](unit-05.md#k13-15) | [字幕轴 · Subtitle timing track](atlas-14.md#k13-15) | [跨切点字幕起止时间<br>caption times across the cut](studio-13.md#t13-15) |
| 13　[成片质检、压缩与导出 · Quality checks and encoding](unit-05.md#k13-16) | [交付规格 · Delivery spec](atlas-14.md#k13-16) | [竖屏安全区外的内容<br>content outside the portrait safe area](studio-13.md#t13-16) |
| 14　[屏幕阅读器体验走查 · Screen reader reviews](unit-17.md#k56-06) | [朗读断句 · Reader phrasing](atlas-20.md#k56-06) | [数字分组后的复述结果<br>restated grouped digits](studio-56.md#t56-06) |
| 15　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[纽约大学帝势艺术学院 · 开放艺术课程目录 · NYU Tisch · Open Arts course catalogue](https://tisch.nyu.edu/open-arts/OA_Courses_AcademicYear.html)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R13 视频编辑保真 · Video fidelity](STUDIO-RESEARCH.md#r13)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l201)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l203)

---

<a id="l203"></a>

## 203　定格动画制作 · Stop-motion production

**交付 · Deliverable**　实体角色、摄影台和逐帧样片 · Puppet, set and stop-motion short

18 个技能分区 · units　/　95 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“实体角色、摄影台和逐帧样片”缩成能单独检查的一个样本，用“逐格替换”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Puppet, set and stop-motion short). Annotate the first decision involving Replacement animation. Save the original.

3. **变式 · Stress test**　加入“表情一换头部跳位”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Head jumps on a face swap. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　固定定位点区分表情与意外位移。按同一方法完成其余部分，交付“实体角色、摄影台和逐帧样片”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use alignment pins to isolate expression. Apply the check across the full deliverable (Puppet, set and stop-motion short). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 逐格替换 · Replacement animation

逐帧换用不同造型部件

Swap physical parts between frames

![逐格替换 · Replacement animation · 表情一换头部跳位 · Head jumps on a face swap → 固定定位点区分表情与意外位移 · Use alignment pins to isolate expression](figures/lab-203.png)

**初阶 · Start**

我是第一次做「定格动画制作」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“逐格替换”（逐帧换用不同造型部件），让我指出它在哪里起作用。说明离完成“实体角色、摄影台和逐帧样片”还差哪一步。

I am new to Stop-motion production. Ask who will use the result and what materials I have. Demonstrate Replacement animation (Swap physical parts between frames) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Puppet, set and stop-motion short.

**中阶 · Compare**

为「定格动画制作」准备两版“实体角色、摄影台和逐帧样片”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“表情一换头部跳位”。对照“逐格替换”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Stop-motion production. Target — Puppet, set and stop-motion short. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Head jumps on a face swap. Use Replacement animation to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「定格动画制作」的交付评审，审查[我的样稿与原始记录]。验收对象为“实体角色、摄影台和逐帧样片”。先独立判断，再处理“表情一换头部跳位”。用“逐格替换”复核这一方案——固定定位点区分表情与意外位移。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Stop-motion production. Deliverable — Puppet, set and stop-motion short. Record your judgment before testing this change — Head jumps on a face swap. Evaluate the following proposal using Replacement animation — Use alignment pins to isolate expression. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

表情一换头部跳位。固定定位点区分表情与意外位移。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Head jumps on a face swap. Use alignment pins to isolate expression. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 203　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[手账设计与拼贴 · Journaling and collage](unit-15.md#k49-01) | [留白 · White space](atlas-19.md#k49-01) | [裁切后最近的边缘间距<br>nearest margin after crop](studio-49.md#t49-01) |
| 02　[纸艺折叠与贺卡 · Paper crafts and cards](unit-15.md#k49-02) | [折痕 · Crease](atlas-19.md#k49-02) | [折叠后边缘错位量<br>edge offset after folding](studio-49.md#t49-02) |
| 03　[模型、微缩景观与涂装 · Miniatures and painting](unit-16.md#k49-08) | [底漆 · Primer](atlas-19.md#k49-08) | [同色面层在两种底色上的差异<br>same finish over both grounds](studio-49.md#t49-08) |
| 04　[手机拍摄与参数选择 · Phone camera settings](unit-04.md#k12-01) | [曝光锁定 · Exposure lock](atlas-14.md#k12-01) | [阴影前后的主体亮度<br>subject brightness in shade](studio-12.md#t12-01) |
| 05　[相机曝光与对焦实操 · Exposure and focusing](unit-04.md#k12-02) | [手动对焦 · Manual focus](atlas-14.md#k12-02) | [目标与前景清晰度<br>subject versus foreground sharpness](studio-12.md#t12-02) |
| 06　[商品棚拍布光 · Studio product lighting](unit-04.md#k12-05) | [主光方位 · Key light position](atlas-14.md#k12-05) | [投影方向与反光位置<br>shadow direction and reflections](studio-12.md#t12-05) |
| 07　[RAW 调色与批量统一 · RAW processing and color matching](unit-04.md#k12-12) | [白平衡 · White balance](atlas-14.md#k12-12) | [两种光源下的中性参照<br>neutral references in both lights](studio-12.md#t12-12) |
| 08　[动作命题 · Action premise](unit-19.md#k77-01) | [核心冲突 · Central conflict](atlas-14.md#k15-01) <br>[动作提示 · Action line](atlas-14.md#k15-08) <br>[一句话梗概 · Logline](atlas-14.md#k15-16) <br>[设计意图 · Design intent](atlas-15.md#k17-02) | [三幅动作剪影<br>three silhouettes](project-77.md#s01) |
| 09　[造型和比例 · Character design](unit-19.md#k77-02) | [角色设定表 · Model sheet](atlas-26.md#kt77-02) <br>[比例基准 · Scale reference](atlas-14.md#k16-01) <br>[参考图 · Reference image](atlas-21.md#kx16-1a) <br>[比例尺 · Scale reference](atlas-21.md#kx16-1b) <br>[面部比例 · Facial proportions](atlas-11.md#ko34-1) <br>[面部表情 · Facial expression](atlas-11.md#ko34-2) <br>[剪影设计 · Silhouette design](atlas-11.md#ko34-3) <br>[服装设计 · Costume design](atlas-11.md#ko34-4) <br>[动态线 · Line of action](atlas-11.md#ko34-5) <br>[透视缩短 · Foreshortening](atlas-11.md#ko34-6) <br>[动作相位 · Action phase](atlas-11.md#ko34-7) <br>[躯干扭转 · Torso twist](atlas-11.md#ko34-8) <br>[动作分解 · Action breakdown](atlas-11.md#ko34-9) <br>[跟随动作 · Follow-through](atlas-11.md#ko34-10) <br>[角色转面图 · Character turnaround](atlas-11.md#ko34-11) <br>[设定表 · Model sheet](atlas-11.md#ko34-12) <br>[对立式平衡 · Contrapposto](atlas-11.md#ko34-13) <br>[预备动作 · Anticipation](atlas-11.md#ko34-14) <br>[重心 · Center of gravity](atlas-11.md#ko34-15) <br>[剪影测试 · Silhouette test](atlas-11.md#ko34-16) <br>[表情表 · Expression sheet](atlas-11.md#ko34-17) <br>[动作弧线 · Motion arc](atlas-11.md#ko34-18) <br>[负重褶皱 · Tension folds](atlas-11.md#ko34-19) | [正侧面设定图<br>model sheet](project-77.md#s02) |
| 10　[分镜与节拍 · Story beats](unit-19.md#k77-06) | [分镜脚本 · Storyboard script](atlas-14.md#k13-01) <br>[镜头表 · Shot list](atlas-21.md#kx13-1a) <br>[故事板 · Storyboard](atlas-21.md#kx13-1b) <br>[节拍表 · Beat sheet](atlas-02.md#ko6-5) <br>[银幕方向 · Screen direction](atlas-02.md#ko6-7) <br>[动作节拍 · Action beat](atlas-02.md#ko6-22) <br>[反应镜头 · Reaction shot](atlas-03.md#ko6-38) | [节拍分镜<br>timed boards](project-77.md#s06) |
| 11　[动态分镜 · Animatic](unit-19.md#k77-07) | [动态分镜 · Animatic](atlas-26.md#kt77-01) <br>[首尾帧 · Start and end frames](atlas-14.md#k13-03) <br>[时间码 · Timecode](atlas-03.md#ko6-63) <br>[帧率 · Frame rate](atlas-03.md#ko6-64) | [带时码预演<br>animatic](project-77.md#s07) |
| 12　[场景布局 · Layout](unit-19.md#k77-08) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) <br>[主体突出 · Subject emphasis](atlas-10.md#ko25-9) <br>[中心构图 · Central composition](atlas-10.md#ko25-13) <br>[三分法 · Rule of thirds](atlas-10.md#ko25-14) <br>[框中框 · Frame within a frame](atlas-10.md#ko25-18) <br>[负空间 · Negative space](atlas-10.md#ko25-19) <br>[视平线 · Horizon line](atlas-10.md#ko25-42) <br>[引导空间 · Lead room](atlas-10.md#ko25-43) <br>[大远景 · Extreme long shot · ELS](atlas-11.md#ko28-1) <br>[远景 · Long shot · LS](atlas-11.md#ko28-2) <br>[全景 · Full shot · FS](atlas-11.md#ko28-3) <br>[中景 · Medium shot · MS](atlas-11.md#ko28-4) <br>[近景 · Medium close-up · MCU](atlas-11.md#ko28-5) <br>[特写 · Close-up · CU](atlas-11.md#ko28-6) <br>[大特写 · Extreme close-up · ECU](atlas-11.md#ko28-7) | [跳跃路径图<br>jump path](project-77.md#s08) |
| 13　[二维关键姿态 · Key poses](unit-20.md#k77-09) | [预备动作 · Anticipation](atlas-26.md#kt77-03) <br>[洋葱皮 · Onion skinning](atlas-15.md#k16-11) <br>[精灵帧 · Sprite frame](atlas-15.md#k17-10) <br>[动作幅度 · Motion magnitude](atlas-21.md#kx13-4a) | [蹲起关键帧<br>key poses](project-77.md#s09) |
| 14　[节奏与重量 · Timing and weight](unit-20.md#k77-10) | [动作间距 · Spacing](atlas-26.md#kt77-04) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) <br>[滤波平滑 · Filter smoothing](atlas-15.md#k16-14) <br>[运动模糊 · Motion blur](atlas-12.md#ko38-21) | [逐帧间距图<br>spacing chart](project-77.md#s10) |
| 15　[接触与脚步 · Foot contacts](unit-20.md#k77-11) | [脚滑 · Foot sliding](atlas-26.md#kt77-05) <br>[跟踪点 · Tracking point](atlas-15.md#k16-12) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作相位 · Movement phase](atlas-19.md#k48-08) | [支撑脚坐标表<br>planted foot trace](project-77.md#s11) |
| 16　[分层和灯光 · Lighting layers](unit-20.md#k77-15) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) <br>[主光 · Key light](atlas-22.md#kx16-8a) <br>[补光 · Fill light](atlas-22.md#kx16-8b) <br>[硬光 · Hard light](atlas-11.md#ko31-1) <br>[柔光 · Soft light](atlas-11.md#ko31-2) <br>[漫射 · Diffusion](atlas-11.md#ko31-3) <br>[低反差 · Low contrast](atlas-11.md#ko31-4) <br>[中等反差 · Moderate contrast](atlas-11.md#ko31-5) <br>[高反差 · High contrast](atlas-11.md#ko31-6) <br>[高调 · High key](atlas-11.md#ko31-7) <br>[中间调 · Midtones](atlas-11.md#ko31-8) | [接触阴影图<br>contact shadows](project-77.md#s15) |
| 17　[声音与口型 · Sound and lip sync](unit-20.md#k77-17) | [口型同步 · Lip sync](atlas-14.md#k13-07) <br>[停顿标记 · Pause mark](atlas-14.md#k14-03) <br>[角色表 · Character sheet](atlas-14.md#k14-04) <br>[拟音点 · Foley cue](atlas-14.md#k14-08) <br>[声画同步 · Sound synchronization](atlas-02.md#ko6-9) <br>[拟音 · Foley](atlas-02.md#ko6-26) | [着地声对帧记录<br>landing sync](project-77.md#s17) |
| 18　[合成与剪辑 · Compositing](unit-20.md#k77-18) | [代理文件 · Proxy file](atlas-14.md#k13-08) <br>[粗剪 · Rough cut](atlas-14.md#k13-09) <br>[键控抠像 · Keying](atlas-14.md#k13-13) <br>[色彩匹配 · Color matching](atlas-14.md#k13-14) <br>[画面锁定 · Picture lock](atlas-26.md#kt76-04) | [粗剪与合成对照<br>composite comparison](project-77.md#s18) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[加州艺术学院角色动画本科 · CalArts Character Animation BFA](https://calarts.edu/academics/programs-and-degrees/bfa-character-animation)　·　[伦敦艺术大学切尔西艺术学院 · 手工装帧短课 · Chelsea College of Arts / UAL · Bookbinding short course](https://www.arts.ac.uk/subjects/fine-art/short-courses/book-arts/bookbinding-short-course-chelsea)

**延伸阅读 · Companion studies**　[P77 AnimationBench: Are Video Models Good at Character-Centric Animation?](PROJECT-RESEARCH.md#p77)　·　[R49 材料与创作 · Material dialogue](STUDIO-RESEARCH.md#r49)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l202)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l204)

---

<a id="l204"></a>

## 204　动作捕捉与表演重定向 · Motion capture and retargeting

**交付 · Deliverable**　清理后的表演数据和角色回放 · Clean motion data and character playback

15 个技能分区 · units　/　22 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“清理后的表演数据和角色回放”缩成能单独检查的一个样本，用“动作重定向”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Clean motion data and character playback). Annotate the first decision involving Motion retargeting. Save the original.

3. **变式 · Stress test**　加入“短腿角色踏不到台阶”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Short legs miss step. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　按目标骨架重核脚底接触以免悬空。按同一方法完成其余部分，交付“清理后的表演数据和角色回放”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Check foot contact on the target rig. Apply the check across the full deliverable (Clean motion data and character playback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 动作重定向 · Motion retargeting

把动作映射到另一骨架

Map motion to another skeleton

![动作重定向 · Motion retargeting · 短腿角色踏不到台阶 · Short legs miss step → 按目标骨架重核脚底接触以免悬空 · Check foot contact on the target rig](figures/lab-204.png)

**初阶 · Start**

我是第一次做「动作捕捉与表演重定向」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“动作重定向”（把动作映射到另一骨架），让我指出它在哪里起作用。说明离完成“清理后的表演数据和角色回放”还差哪一步。

I am new to Motion capture and retargeting. Ask who will use the result and what materials I have. Demonstrate Motion retargeting (Map motion to another skeleton) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Clean motion data and character playback.

**中阶 · Compare**

为「动作捕捉与表演重定向」准备两版“清理后的表演数据和角色回放”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“短腿角色踏不到台阶”。对照“动作重定向”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Motion capture and retargeting. Target — Clean motion data and character playback. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Short legs miss step. Use Motion retargeting to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「动作捕捉与表演重定向」的交付评审，审查[我的样稿与原始记录]。验收对象为“清理后的表演数据和角色回放”。先独立判断，再处理“短腿角色踏不到台阶”。用“动作重定向”复核这一方案——按目标骨架重核脚底接触以免悬空。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Motion capture and retargeting. Deliverable — Clean motion data and character playback. Record your judgment before testing this change — Short legs miss step. Evaluate the following proposal using Motion retargeting — Check foot contact on the target rig. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

短腿角色踏不到台阶。按目标骨架重核脚底接触以免悬空。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Short legs miss step. Check foot contact on the target rig. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 204　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[戏剧角色分析与试镜 · Character study and auditions](unit-06.md#k19-01) | [潜台词 · Subtext](atlas-15.md#k19-01) | [台词与真实目的的冲突<br>words versus intention](studio-19.md#t19-01) |
| 02　[台词节奏与表演排练 · Line delivery and rehearsal](unit-06.md#k19-02) | [节拍 · Beat](atlas-15.md#k19-02) | [目标转变的首句<br>first line of changed intention](studio-19.md#t19-02) |
| 03　[舞蹈编排与队形 · Choreography and formations](unit-06.md#k19-03) | [队形 · Formation](atlas-15.md#k19-03) | [缺位后的间距与重心<br>spacing and balance after absence](studio-19.md#t19-03) |
| 04　[舞台调度与走位图 · Blocking diagrams](unit-07.md#k19-04) | [走位图 · Blocking diagram](atlas-15.md#k19-04) | [替代入口到定位点的路径<br>alternate entry path](studio-19.md#t19-04) |
| 05　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 06　[拓扑整理与减面 · Retopology and optimization](unit-06.md#k16-05) | [四边面 · Quad face](atlas-14.md#k16-05) | [弯曲区域的拉伸位置<br>stretch at full bend](studio-16.md#t16-05) |
| 07　[骨骼绑定与蒙皮 · Rigging and skinning](unit-06.md#k16-09) | [权重绘制 · Weight painting](atlas-14.md#k16-09) | [两个关节共同影响的顶点<br>vertices shared by two joints](studio-16.md#t16-09) |
| 08　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 09　[动态图形与片头 · Motion graphics and titles](unit-06.md#k16-12) | [跟踪点 · Tracking point](atlas-15.md#k16-12) | [最后可见的跟踪帧<br>last trackable frame](studio-16.md#t16-12) |
| 10　[动作捕捉与清理 · Motion capture cleanup](unit-06.md#k16-14) | [滤波平滑 · Filter smoothing](atlas-15.md#k16-14) | [平滑后丢失的动作峰值<br>motion peak lost to smoothing](studio-16.md#t16-14) |
| 11　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 12　[二维关键姿态 · Key poses](unit-20.md#k77-09) | [预备动作 · Anticipation](atlas-26.md#kt77-03) <br>[洋葱皮 · Onion skinning](atlas-15.md#k16-11) <br>[精灵帧 · Sprite frame](atlas-15.md#k17-10) <br>[动作幅度 · Motion magnitude](atlas-21.md#kx13-4a) | [蹲起关键帧<br>key poses](project-77.md#s09) |
| 13　[节奏与重量 · Timing and weight](unit-20.md#k77-10) | [动作间距 · Spacing](atlas-26.md#kt77-04) <br>[缓动曲线 · Easing curve](atlas-14.md#k16-10) <br>[滤波平滑 · Filter smoothing](atlas-15.md#k16-14) <br>[运动模糊 · Motion blur](atlas-12.md#ko38-21) | [逐帧间距图<br>spacing chart](project-77.md#s10) |
| 14　[接触与脚步 · Foot contacts](unit-20.md#k77-11) | [脚滑 · Foot sliding](atlas-26.md#kt77-05) <br>[跟踪点 · Tracking point](atlas-15.md#k16-12) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) <br>[动作相位 · Movement phase](atlas-19.md#k48-08) | [支撑脚坐标表<br>planted foot trace](project-77.md#s11) |
| 15　[绑定和动作 · Rigging](unit-20.md#k77-14) | [权重绘制 · Weight painting](atlas-14.md#k16-09) <br>[运动跟踪 · Motion tracking](atlas-14.md#k13-12) <br>[碰撞体积 · Collision volume](atlas-15.md#k16-13) | [关节活动测试<br>rig test](project-77.md#s14) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[麻省理工学院 · 剧场灯光设计 · MIT · Lighting design for the theatre](https://ocw.mit.edu/courses/21m-734-lighting-design-for-the-theatre-fall-2003/)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R19 叙事展览 · Narrative exhibitions](STUDIO-RESEARCH.md#r19)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l203)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l205)

---

<a id="l205"></a>

## 205　增强现实导览 · AR interpretation

**交付 · Deliverable**　实景叠加展项和失去跟踪的替代路径 · AR exhibit with tracking fallback

15 个技能分区 · units　/　16 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“实景叠加展项和失去跟踪的替代路径”缩成能单独检查的一个样本，用“空间配准”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (AR exhibit with tracking fallback). Annotate the first decision involving Spatial registration. Save the original.

3. **变式 · Stress test**　加入“展牌漂到隔壁展品”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Label drifts to adjacent exhibit. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　失去定位改用编号列表，避免误导。按同一方法完成其余部分，交付“实景叠加展项和失去跟踪的替代路径”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Fall back to IDs when tracking fails. Apply the check across the full deliverable (AR exhibit with tracking fallback). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 空间配准 · Spatial registration

把虚拟内容对齐真实位置

Align virtual elements to physical space

![空间配准 · Spatial registration · 展牌漂到隔壁展品 · Label drifts to adjacent exhibit → 失去定位改用编号列表，避免误导 · Fall back to IDs when tracking fails](figures/lab-205.png)

**初阶 · Start**

我是第一次做「增强现实导览」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“空间配准”（把虚拟内容对齐真实位置），让我指出它在哪里起作用。说明离完成“实景叠加展项和失去跟踪的替代路径”还差哪一步。

I am new to AR interpretation. Ask who will use the result and what materials I have. Demonstrate Spatial registration (Align virtual elements to physical space) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — AR exhibit with tracking fallback.

**中阶 · Compare**

为「增强现实导览」准备两版“实景叠加展项和失去跟踪的替代路径”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“展牌漂到隔壁展品”。对照“空间配准”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for AR interpretation. Target — AR exhibit with tracking fallback. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Label drifts to adjacent exhibit. Use Spatial registration to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「增强现实导览」的交付评审，审查[我的样稿与原始记录]。验收对象为“实景叠加展项和失去跟踪的替代路径”。先独立判断，再处理“展牌漂到隔壁展品”。用“空间配准”复核这一方案——失去定位改用编号列表，避免误导。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for AR interpretation. Deliverable — AR exhibit with tracking fallback. Record your judgment before testing this change — Label drifts to adjacent exhibit. Evaluate the following proposal using Spatial registration — Fall back to IDs when tracking fails. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

展牌漂到隔壁展品。失去定位改用编号列表，避免误导。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Label drifts to adjacent exhibit. Fall back to IDs when tracking fails. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 205　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 02　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 03　[增强现实与虚拟现实体验 · AR and VR experiences](unit-06.md#k17-15) | [空间锚点 · Spatial anchor](atlas-15.md#k17-15) | [视点移动后的锚点偏移<br>anchor drift across viewpoints](studio-17.md#t17-15) |
| 04　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 05　[策展主题与展品选择 · Curation and exhibit selection](unit-07.md#k19-08) | [策展主线 · Curatorial throughline](atlas-15.md#k19-08) | [替代首件承担的叙事功能<br>narrative role of the substitute](studio-19.md#t19-08) |
| 06　[展线规划与观众动线 · Visitor flow and exhibit routes](unit-07.md#k19-09) | [展线 · Gallery route](atlas-15.md#k19-09) | [逆行时缺失的前置说明<br>context missing on reverse route](studio-19.md#t19-09) |
| 07　[展签、导览词与语音讲解 · Labels and audio guides](unit-07.md#k19-10) | [展签 · Label](atlas-15.md#k19-10) | [首行能独立传达的事实<br>fact conveyed by the first line](studio-19.md#t19-10) |
| 08　[互动装置与沉浸体验 · Interactive installations](unit-07.md#k19-11) | [交互响应 · Interaction response](atlas-15.md#k19-11) | [等待期间可见的状态<br>feedback during the wait](studio-19.md#t19-11) |
| 09　[用户旅程与服务蓝图 · Journey maps and service blueprints](unit-12.md#k37-02) | [触点清单 · Touchpoint inventory](atlas-17.md#k37-02) | [线上交接的确认信号<br>digital handover confirmation](studio-37.md#t37-02) |
| 10　[关键任务流程与线框图 · Task flows and wireframes](unit-12.md#k37-03) | [关键用户路径 · Critical user journey](atlas-17.md#k37-03) | [首次被要求登录的位置<br>first authentication prompt](studio-37.md#t37-03) |
| 11　[界面微文案与新手引导 · UX writing and onboarding](unit-12.md#k37-08) | [空状态 · Empty state](atlas-17.md#k37-08) | [加载中与无结果的不同提示<br>loading versus empty messages](studio-37.md#t37-08) |
| 12　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |
| 13　[影视口述影像 · Audio description](unit-17.md#k56-04) | [口述影像 · Audio description](atlas-20.md#k56-04) | [不遮挡对白的替代方案<br>description option preserving speech](studio-56.md#t56-04) |
| 14　[适老界面与大字版 · Large print and age-friendly interfaces](unit-17.md#k56-10) | [触控目标 · Touch target](atlas-20.md#k56-10) | [相邻目标的间距与误触记录<br>spacing and accidental hits](studio-56.md#t56-10) |
| 15　[无障碍活动与路线说明 · Accessible event and travel information](unit-17.md#k56-11) | [路线提示 · Route cues](atlas-20.md#k56-11) | [颜色之外的方向或地标<br>direction or landmark beyond colour](studio-56.md#t56-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[斯坦福大学 · CS147 项目作业 · Stanford University · CS147 project assignments](https://hci.stanford.edu/courses/cs147/2024/au/assignments.pdf)

**延伸阅读 · Companion studies**　[R37 模拟可用性测试 · Simulated usability](STUDIO-RESEARCH.md#r37)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l204)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l206)

---

<a id="l206"></a>

## 206　虚拟现实体验 · VR experience

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C690　360 度沉浸式纪录片 · Immersive documentary](prompts/cases-12.md#c690)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-12.md#c690)

> 给[全景纪录素材]安排初始朝向、视线提示与背后事件提醒。
>
> Cue orientation, gaze and offscreen events in [360 footage].

**[C695　空间音频体验评审 · Spatial audio review](prompts/cases-13.md#c695)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-13.md#c695)

> 把[试听反馈]分成方位、远近、遮挡和移动连续性问题。
>
> Sort [listening notes] by direction, distance, occlusion and movement.

**交付 · Deliverable**　可体验场景、移动方式与舒适度走查 · VR scene, locomotion and comfort review

16 个技能分区 · units　/　17 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“可体验场景、移动方式与舒适度走查”缩成能单独检查的一个样本，用“传送移动”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (VR scene, locomotion and comfort review). Annotate the first decision involving Teleport locomotion. Save the original.

3. **变式 · Stress test**　加入“落地后找不到来路”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Users lose orientation after teleport. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　预示落地方向以保留空间参照。按同一方法完成其余部分，交付“可体验场景、移动方式与舒适度走查”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Preview heading to preserve orientation. Apply the check across the full deliverable (VR scene, locomotion and comfort review). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 传送移动 · Teleport locomotion

选定落点后切换视点

Move view directly to a destination

![传送移动 · Teleport locomotion · 落地后找不到来路 · Users lose orientation after teleport → 预示落地方向以保留空间参照 · Preview heading to preserve orientation](figures/lab-206.png)

**初阶 · Start**

我是第一次做「虚拟现实体验」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“传送移动”（选定落点后切换视点），让我指出它在哪里起作用。说明离完成“可体验场景、移动方式与舒适度走查”还差哪一步。

I am new to VR experience. Ask who will use the result and what materials I have. Demonstrate Teleport locomotion (Move view directly to a destination) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — VR scene, locomotion and comfort review.

**中阶 · Compare**

为「虚拟现实体验」准备两版“可体验场景、移动方式与舒适度走查”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“落地后找不到来路”。对照“传送移动”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for VR experience. Target — VR scene, locomotion and comfort review. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Users lose orientation after teleport. Use Teleport locomotion to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「虚拟现实体验」的交付评审，审查[我的样稿与原始记录]。验收对象为“可体验场景、移动方式与舒适度走查”。先独立判断，再处理“落地后找不到来路”。用“传送移动”复核这一方案——预示落地方向以保留空间参照。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for VR experience. Deliverable — VR scene, locomotion and comfort review. Record your judgment before testing this change — Users lose orientation after teleport. Evaluate the following proposal using Teleport locomotion — Preview heading to preserve orientation. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

落地后找不到来路。预示落地方向以保留空间参照。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Users lose orientation after teleport. Preview heading to preserve orientation. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 206　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[核心玩法与循环 · Core mechanics and loops](unit-06.md#k17-01) | [核心循环 · Core loop](atlas-15.md#k17-01) | [行动到奖励的等待轮数<br>turns from action to reward](studio-17.md#t17-01) |
| 02　[游戏设计文档 · Game design documents](unit-06.md#k17-02) | [设计意图 · Design intent](atlas-15.md#k17-02) | [新目标对应的胜利条件<br>revised win condition](studio-17.md#t17-02) |
| 03　[纸面原型与试玩 · Paper prototypes and playtests](unit-06.md#k17-03) | [可玩性测试 · Playtest](atlas-15.md#k17-03) | [首轮首次停顿位置<br>first unaided hesitation](studio-17.md#t17-03) |
| 04　[关卡地图与难度曲线 · Levels and difficulty curves](unit-06.md#k17-04) | [难度曲线 · Difficulty curve](atlas-15.md#k17-04) | [首次遇见机制时的已有技能<br>skills available at introduction](studio-17.md#t17-04) |
| 05　[游戏界面与新手引导 · Game UI and onboarding](unit-06.md#k17-09) | [新手引导 · Onboarding tutorial](atlas-15.md#k17-09) | [跳过引导后的首次误操作<br>first error without tutorial](studio-17.md#t17-09) |
| 06　[游戏引擎场景与交互 · Engine scenes and interactions](unit-06.md#k17-11) | [碰撞体 · Collider](atlas-15.md#k17-11) | [图形外缘的未响应区<br>unresponsive visible edge](studio-17.md#t17-11) |
| 07　[增强现实与虚拟现实体验 · AR and VR experiences](unit-06.md#k17-15) | [空间锚点 · Spatial anchor](atlas-15.md#k17-15) | [视点移动后的锚点偏移<br>anchor drift across viewpoints](studio-17.md#t17-15) |
| 08　[试玩反馈与平衡迭代 · Playtest feedback and tuning](unit-06.md#k17-16) | [平衡迭代 · Balance iteration](atlas-15.md#k17-16) | [同一对局条件下胜负记录<br>outcomes under matched conditions](studio-17.md#t17-16) |
| 09　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 10　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 11　[听障字幕与声响标注 · Captions and sound labels](unit-17.md#k56-03) | [声响标注 · Sound cue labeling](atlas-20.md#k56-03) | [画外声的来源与时点<br>off-screen source and timing](studio-56.md#t56-03) |
| 12　[影视口述影像 · Audio description](unit-17.md#k56-04) | [口述影像 · Audio description](atlas-20.md#k56-04) | [不遮挡对白的替代方案<br>description option preserving speech](studio-56.md#t56-04) |
| 13　[键盘操作与焦点检查 · Keyboard and focus audits](unit-17.md#k56-05) | [焦点顺序 · Focus order](atlas-20.md#k56-05) | [关闭后实际返回的焦点<br>focus destination after dismissal](studio-56.md#t56-05) |
| 14　[色觉差异与对比度检查 · Color and contrast checks](unit-17.md#k56-07) | [对比度 · Contrast ratio](atlas-20.md#k56-07) | [去色后仍可辨认的状态<br>state recognisable without colour](studio-56.md#t56-07) |
| 15　[适老界面与大字版 · Large print and age-friendly interfaces](unit-17.md#k56-10) | [触控目标 · Touch target](atlas-20.md#k56-10) | [相邻目标的间距与误触记录<br>spacing and accidental hits](studio-56.md#t56-10) |
| 16　[无障碍活动与路线说明 · Accessible event and travel information](unit-17.md#k56-11) | [路线提示 · Route cues](atlas-20.md#k56-11) | [颜色之外的方向或地标<br>direction or landmark beyond colour](studio-56.md#t56-11) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[麻省理工学院 · 游戏设计方法 · MIT · Game design methods](https://ocw.mit.edu/courses/cms-301-introduction-to-game-design-methods-spring-2016/)　·　[华盛顿大学 · 无障碍计算课程 · University of Washington · Accessibility syllabus](https://courses.cs.washington.edu/courses/cse493e/24au/)

**延伸阅读 · Companion studies**　[R17 试玩现场记录 · Playtest reflection](STUDIO-RESEARCH.md#r17)　·　[R56 无视觉创作流程 · Nonvisual authoring](STUDIO-RESEARCH.md#r56)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l205)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l207)

---

<a id="l207"></a>

## 207　数字孪生演示 · Digital twin demonstration

**交付 · Deliverable**　实体状态驱动的三维仿真看板 · State-driven 3D simulation display

18 个技能分区 · units　/　45 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“实体状态驱动的三维仿真看板”缩成能单独检查的一个样本，用“状态映射”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (State-driven 3D simulation display). Annotate the first decision involving State mapping. Save the original.

3. **变式 · Stress test**　加入“设备停机模型还在转”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Model spins after shutdown. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　显示最近同步时刻以识别过期状态。按同一方法完成其余部分，交付“实体状态驱动的三维仿真看板”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Expose last sync to identify stale state. Apply the check across the full deliverable (State-driven 3D simulation display). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 状态映射 · State mapping

将设备读数对应到模型属性

Bind readings to model properties

![状态映射 · State mapping · 设备停机模型还在转 · Model spins after shutdown → 显示最近同步时刻以识别过期状态 · Expose last sync to identify stale state](figures/lab-207.png)

**初阶 · Start**

我是第一次做「数字孪生演示」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“状态映射”（将设备读数对应到模型属性），让我指出它在哪里起作用。说明离完成“实体状态驱动的三维仿真看板”还差哪一步。

I am new to Digital twin demonstration. Ask who will use the result and what materials I have. Demonstrate State mapping (Bind readings to model properties) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — State-driven 3D simulation display.

**中阶 · Compare**

为「数字孪生演示」准备两版“实体状态驱动的三维仿真看板”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“设备停机模型还在转”。对照“状态映射”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Digital twin demonstration. Target — State-driven 3D simulation display. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Model spins after shutdown. Use State mapping to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「数字孪生演示」的交付评审，审查[我的样稿与原始记录]。验收对象为“实体状态驱动的三维仿真看板”。先独立判断，再处理“设备停机模型还在转”。用“状态映射”复核这一方案——显示最近同步时刻以识别过期状态。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Digital twin demonstration. Deliverable — State-driven 3D simulation display. Record your judgment before testing this change — Model spins after shutdown. Evaluate the following proposal using State mapping — Expose last sync to identify stale state. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

设备停机模型还在转。显示最近同步时刻以识别过期状态。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Model spins after shutdown. Expose last sync to identify stale state. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 207　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[计算机辅助设计（CAD） · CAD drafting](unit-13.md#k41-03) | [特征树 · Feature tree](atlas-18.md#k41-03) | [受尺寸连带影响的特征<br>features downstream of the dimension](studio-41.md#t41-03) |
| 02　[机械装配与干涉检查 · Assembly and clearance checks](unit-13.md#k41-05) | [装配体 · Assembly](atlas-18.md#k41-05) | [缺少约束后的自由度<br>unconstrained degrees of freedom](studio-41.md#t41-05) |
| 03　[嵌入式软件与传感器 · Embedded software and sensors](unit-13.md#k41-10) | [采样率 · Sample rate](atlas-18.md#k41-10) | [相同时间内记录的样本数<br>sample counts over equal time](studio-41.md#t41-10) |
| 04　[物联网设备与状态设计 · IoT device states](unit-13.md#k41-11) | [状态指示 · Status indication](atlas-18.md#k41-11) | [同图标下补充的文字状态<br>text differentiating shared icons](studio-41.md#t41-11) |
| 05　[机器人运动与仿真 · Robot motion and simulation](unit-13.md#k41-12) | [工作包络 · Workspace envelope](atlas-18.md#k41-12) | [模拟包络与障碍重叠位置<br>simulated envelope overlap](studio-41.md#t41-12) |
| 06　[样机测试与改版记录 · Prototyping and test logs](unit-13.md#k41-13) | [失效模式 · Failure mode](atlas-18.md#k41-13) | [故障影响的下游功能<br>downstream functions affected](studio-41.md#t41-13) |
| 07　[参考图与比例设定 · Reference sheets and scale](unit-05.md#k16-01) | [比例基准 · Scale reference](atlas-14.md#k16-01) | [同一参照物的实际尺度<br>reference object scale](studio-16.md#t16-01) |
| 08　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 09　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 10　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 11　[产品拆解与爆炸动画 · Product exploded views](unit-06.md#k16-15) | [爆炸路径 · Exploded path](atlas-15.md#k16-15) | [两条路径首次相交点<br>first path intersection](studio-16.md#t16-15) |
| 12　[跨软件资产导出 · Asset interchange](unit-06.md#k16-16) | [命名规范 · Naming convention](atlas-15.md#k16-16) | [重名资产的来源编号<br>source IDs for namesakes](studio-16.md#t16-16) |
| 13　[来源与血缘 · Lineage](unit-20.md#k88-02) | [数据血缘 · Data lineage](atlas-26.md#kt88-01) <br>[数据溯源 · Data provenance](atlas-17.md#k34-11) <br>[字段映射 · Field mapping](atlas-14.md#k10-04) <br>[统计口径 · Statistical scope](atlas-14.md#k09-06) | [原始行到图表路径<br>row-to-chart trace](project-88.md#s02) |
| 14　[事实粒度 · Fact grain](unit-20.md#k88-03) | [数据粒度 · Data grain](atlas-26.md#kt88-02) <br>[维度建模 · Dimensional modeling](atlas-17.md#k38-03) <br>[事实表 · Fact table](atlas-23.md#kx38-3a) <br>[维度表 · Dimension table](atlas-24.md#kx38-3b) <br>[唯一键 · Unique key](atlas-08.md#ko18-22) <br>[复合键 · Composite key](atlas-08.md#ko18-118) | [六笔借阅事实表<br>loan fact table](project-88.md#s03) |
| 15　[采集与埋点 · Instrumentation](unit-20.md#k88-04) | [事件埋点 · Event tracking](atlas-17.md#k38-02) <br>[埋点方案 · Tracking plan](atlas-23.md#kx38-2a) <br>[埋点实现 · Instrumentation implementation](atlas-23.md#kx38-2b) <br>[连接器 · Connector](atlas-14.md#k11-01) | [事件样本<br>event sample](project-88.md#s04) |
| 16　[更新与历史 · Refresh and history](unit-20.md#k88-05) | [数据新鲜度 · Data freshness](atlas-26.md#kt88-04) <br>[数据断流 · Data outage](atlas-17.md#k38-04) <br>[刷新频率 · Refresh cadence](atlas-17.md#k38-06) <br>[拉链表 · Type 2 slowly changing dimension](atlas-24.md#kx38-4a) <br>[快照表 · Snapshot table](atlas-24.md#kx38-4b) | [最近刷新记录<br>refresh log](project-88.md#s05) |
| 17　[缺失和异常 · Data quality](unit-20.md#k88-06) | [缺失模式 · Missingness pattern](atlas-17.md#k38-05) <br>[脏数据标记 · Dirty flag](atlas-13.md#k06-15) <br>[零分母 · Zero denominator](atlas-08.md#ko18-6) <br>[非空计数 · COUNTA](atlas-08.md#ko18-36) <br>[空白计数 · COUNTBLANK](atlas-08.md#ko18-37) <br>[缺失值填补 · Imputation](atlas-08.md#ko18-120) | [空白和零对比<br>blank vs zero](project-88.md#s06) |
| 18　[仪表盘与下钻 · Drill-down](unit-20.md#k88-15) | [下钻 · Drill-down](atlas-26.md#kt88-05) <br>[用户仪表盘 · User dashboard](atlas-23.md#kx37-7b) <br>[空状态 · Empty state](atlas-17.md#k37-08) <br>[断点策略 · Breakpoint strategy](atlas-17.md#k37-09) <br>[组件变体 · Component variant](atlas-17.md#k37-10) <br>[图表转述 · Chart transcription](atlas-20.md#k56-02) <br>[对比度 · Contrast ratio](atlas-20.md#k56-07) | [筛选后原始明细<br>filtered rows](project-88.md#s15) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)　·　[麻省理工学院 · 家具制作作业 · MIT · Furniture Making](https://ocw.mit.edu/courses/4-296-furniture-making-spring-2005/pages/assignments/)

**延伸阅读 · Companion studies**　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)　·　[R41 装配与外观 · Assembly versus appearance](STUDIO-RESEARCH.md#r41)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l206)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-09.md#l208)

---

<a id="l208"></a>

## 208　互动投影装置 · Interactive projection

**情境加练 · More prompts**　[按场景查找 · Browse](prompts/CASES.md)

**[C710　多人互动展项与现场运维 · Multi-user exhibit operations](prompts/cases-14.md#c710)**　[三级提示词与图解 · Three levels and diagram](prompts/cases-14.md#c710)

> 为[互动装置]写多人抢占、无人超时与复位规则。
>
> Specify multi-user conflicts, timeout and reset for [installation].

**交付 · Deliverable**　空间映射、交互原型和现场校准图 · Projection map, interaction and calibration

16 个技能分区 · units　/　17 张主词卡 · focus cards　/　[课程与研究 · Seminar](LAB-RESEARCH.md#f09)

### 从零到交付 · From scratch to handover

1. **备料 · Prepare**　向使用者确认用途和交付形式。准备比例参照、观看距离和运行设备，把尚未取得的材料标为待补。<br>Agree on use and format. Gather the following and mark missing inputs — Scale reference, viewing distance and target device.

2. **试作 · Prototype**　把“空间映射、交互原型和现场校准图”缩成能单独检查的一个样本，用“投影映射”标出第一处关键决定，保存原版。<br>Create one checkable sample of the deliverable (Projection map, interaction and calibration). Annotate the first decision involving Projection mapping. Save the original.

3. **变式 · Stress test**　加入“平面图投上立柱变形”。先独立预测哪部分会失效，保存试验版，再看下方判断图。<br>Introduce this change — Image bends over a column. Predict what may fail. Keep the trial version before checking the diagram.

4. **验收 · Handover**　先投网格定位变形再换正式素材。按同一方法完成其余部分，交付“空间映射、交互原型和现场校准图”、前后版本、未解决项与复查人。请接手人按记录重做一次。<br>Use a grid to locate distortion before playback. Apply the check across the full deliverable (Projection map, interaction and calibration). Hand over both versions, open issues and a reviewer. Ask a peer to repeat the check.

### 投影映射 · Projection mapping

按不规则表面校正投影

Warp imagery onto shaped surfaces

![投影映射 · Projection mapping · 平面图投上立柱变形 · Image bends over a column → 先投网格定位变形再换正式素材 · Use a grid to locate distortion before playback](figures/lab-208.png)

**初阶 · Start**

我是第一次做「互动投影装置」。请先问我谁会使用成果、现在有哪些材料。用一个虚构小样演示“投影映射”（按不规则表面校正投影），让我指出它在哪里起作用。说明离完成“空间映射、交互原型和现场校准图”还差哪一步。

I am new to Interactive projection. Ask who will use the result and what materials I have. Demonstrate Projection mapping (Warp imagery onto shaped surfaces) with a small fictional example. Ask me to locate its effect and identify the next step toward this deliverable — Projection map, interaction and calibration.

**中阶 · Compare**

为「互动投影装置」准备两版“空间映射、交互原型和现场校准图”。先列所需材料（比例参照、观看距离和运行设备），缺项留空。A 按正常条件试作，B 只引入“平面图投上立柱变形”。对照“投影映射”逐项写出保留、修改和待核实的内容，给一条可复做的检查。

Prepare two versions for Interactive projection. Target — Projection map, interaction and calibration. Gather the inputs (Scale reference, viewing distance and target device) and mark gaps. Build a baseline, then vary only this condition — Image bends over a column. Use Projection mapping to identify what holds, what changes and what remains uncertain. Give a repeatable test.

**高阶 · Review**

请作为「互动投影装置」的交付评审，审查[我的样稿与原始记录]。验收对象为“空间映射、交互原型和现场校准图”。先独立判断，再处理“平面图投上立柱变形”。用“投影映射”复核这一方案——先投网格定位变形再换正式素材。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。给出另一可行方案、能推翻首选的证据、最小修正和复测记录。预测与实测分列，证据不足时写清暂缓交付的理由。

Review [my draft and sources] for Interactive projection. Deliverable — Projection map, interaction and calibration. Record your judgment before testing this change — Image bends over a column. Evaluate the following proposal using Projection mapping — Use a grid to locate distortion before playback. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost. Give a competing option, evidence that would reverse the choice, a minimal repair and a retest log. Separate predictions from observations and state when to withhold approval.

**专业判断 · Why it matters**

平面图投上立柱变形。先投网格定位变形再换正式素材。同时查线框和目标设备视图。单个漂亮角度会藏住背面穿插和性能代价。

Image bends over a column. Use a grid to locate distortion before playback. Review wireframe and target-device views. A flattering angle can hide intersections and runtime cost.

### 208　选词与作业 · Skills and exercises

| 小分区 · Unit | 主词 · Focus | 原课练习的检查材料 · Practice evidence |
|---|---|---|
| 01　[舞台调度与走位图 · Blocking diagrams](unit-07.md#k19-04) | [走位图 · Blocking diagram](atlas-15.md#k19-04) | [替代入口到定位点的路径<br>alternate entry path](studio-19.md#t19-04) |
| 02　[舞美与道具清单 · Scenery and props](unit-07.md#k19-05) | [道具清单 · Prop list](atlas-15.md#k19-05) | [道具侧别和接手人<br>prop side and recipient](studio-19.md#t19-05) |
| 03　[灯光与音响提示表 · Lighting and sound cue sheets](unit-07.md#k19-06) | [提示表 · Cue sheet](atlas-15.md#k19-06) | [动作与字幕的节拍差<br>action-to-caption beat offset](studio-19.md#t19-06) |
| 04　[排演日程与舞台监督 · Rehearsal and stage management](unit-07.md#k19-07) | [舞台监督 · Stage manager](atlas-15.md#k19-07) | [交班时未确认的提示<br>unconfirmed cue at handover](studio-19.md#t19-07) |
| 05　[策展主题与展品选择 · Curation and exhibit selection](unit-07.md#k19-08) | [策展主线 · Curatorial throughline](atlas-15.md#k19-08) | [替代首件承担的叙事功能<br>narrative role of the substitute](studio-19.md#t19-08) |
| 06　[展线规划与观众动线 · Visitor flow and exhibit routes](unit-07.md#k19-09) | [展线 · Gallery route](atlas-15.md#k19-09) | [逆行时缺失的前置说明<br>context missing on reverse route](studio-19.md#t19-09) |
| 07　[展签、导览词与语音讲解 · Labels and audio guides](unit-07.md#k19-10) | [展签 · Label](atlas-15.md#k19-10) | [首行能独立传达的事实<br>fact conveyed by the first line](studio-19.md#t19-10) |
| 08　[互动装置与沉浸体验 · Interactive installations](unit-07.md#k19-11) | [交互响应 · Interaction response](atlas-15.md#k19-11) | [等待期间可见的状态<br>feedback during the wait](studio-19.md#t19-11) |
| 09　[场景搭建与模块化资产 · Modular environments](unit-06.md#k16-04) | [模块拼接 · Modular assembly](atlas-14.md#k16-04) | [旋转后接口方向<br>connector direction after rotation](studio-16.md#t16-04) |
| 10　[三维灯光与渲染 · Lighting and rendering](unit-06.md#k16-08) | [三点布光 · Three-point lighting](atlas-14.md#k16-08) | [主体与背景分离边缘<br>subject separation edge](studio-16.md#t16-08) |
| 11　[动作关键帧与曲线 · Keyframes and motion curves](unit-06.md#k16-10) | [缓动曲线 · Easing curve](atlas-14.md#k16-10) | [中点速度与总时长<br>midpoint speed and duration](studio-16.md#t16-10) |
| 12　[动态图形与片头 · Motion graphics and titles](unit-06.md#k16-12) | [跟踪点 · Tracking point](atlas-15.md#k16-12) | [最后可见的跟踪帧<br>last trackable frame](studio-16.md#t16-12) |
| 13　[稳定、防抖与画面跟踪 · Stabilization and tracking](unit-05.md#k13-12) | [运动跟踪 · Motion tracking](atlas-14.md#k13-12) | [遮挡前后跟踪点位置<br>tracking coordinates across occlusion](studio-13.md#t13-12) |
| 14　[绿幕抠像与视觉特效 · Keying and visual effects](unit-05.md#k13-13) | [键控抠像 · Keying](atlas-14.md#k13-13) | [发丝边缘残色<br>edge spill at hair](studio-13.md#t13-13) |
| 15　[交互原型与微动效 · Prototypes and microinteractions](unit-12.md#k37-12) | [过渡时长 · Transition duration](atlas-17.md#k37-12) | [减动后剩余的状态反馈<br>state cue under reduced motion](studio-37.md#t37-12) |
| 16　[可用性测试与改版 · Usability studies and redesign](unit-12.md#k37-13) | [任务完成率 · Task success rate](atlas-17.md#k37-13) | [独立完成和求助完成的人数<br>assisted and independent completions](studio-37.md#t37-13) |

### 课程对读 · Study route

[课程与研究 · Seminar](LAB-RESEARCH.md#f09)　·　[麻省理工学院 · 剧场灯光设计 · MIT · Lighting design for the theatre](https://ocw.mit.edu/courses/21m-734-lighting-design-for-the-theatre-fall-2003/)　·　[卡内基梅隆大学 · 计算机图形学 · Carnegie Mellon · Computer graphics](https://www.csd.cs.cmu.edu/course/15362/s26)

**延伸阅读 · Companion studies**　[R19 叙事展览 · Narrative exhibitions](STUDIO-RESEARCH.md#r19)　·　[R16 动画验收 · Animation checks](STUDIO-RESEARCH.md#r16)

对照研究中的任务和本项目的试验条件。留下一个可以借用的测量方法和一个不能直接迁移的假设。

Compare the study task with the change tested here. Record a transferable measure and one assumption that must be tested again.

[上一项 · Previous](labs-09.md#l207)　·　[本章 · Chapter](#top)　·　[全部项目 · Labs](LABS.md)　·　[下一项 · Next](labs-10.md#l209)

---
