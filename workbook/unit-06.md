<a id="toc"></a>

# 分区练习与选词 · Unit exercises and term picker　6 / 20

[项目 · Labs](LABS.md)　·　[总索引 · Index](LAB-INDEX.md)　·　[上一卷 · Previous](unit-05.md)　·　[下一卷 · Next](unit-07.md)

[硬表面与产品建模 · Hard-surface modeling](#k16-02)　·　[角色与生物雕刻 · Character and creature sculpting](#k16-03)　·　[场景搭建与模块化资产 · Modular environments](#k16-04)　·　[拓扑整理与减面 · Retopology and optimization](#k16-05)　·　[UV 展开与贴图烘焙 · UV layouts and texture baking](#k16-06)　·　[材质节点与着色器 · Materials and shaders](#k16-07)　·　[三维灯光与渲染 · Lighting and rendering](#k16-08)　·　[骨骼绑定与蒙皮 · Rigging and skinning](#k16-09)　·　[动作关键帧与曲线 · Keyframes and motion curves](#k16-10)　·　[二维逐帧与骨骼动画 · 2D frame and rig animation](#k16-11)　·　[动态图形与片头 · Motion graphics and titles](#k16-12)　·　[布料、粒子与物理模拟 · Cloth, particles and simulation](#k16-13)　·　[动作捕捉与清理 · Motion capture cleanup](#k16-14)　·　[产品拆解与爆炸动画 · Product exploded views](#k16-15)　·　[跨软件资产导出 · Asset interchange](#k16-16)　·　[核心玩法与循环 · Core mechanics and loops](#k17-01)　·　[游戏设计文档 · Game design documents](#k17-02)　·　[纸面原型与试玩 · Paper prototypes and playtests](#k17-03)　·　[关卡地图与难度曲线 · Levels and difficulty curves](#k17-04)　·　[数值平衡与经济系统 · Balance and economies](#k17-05)　·　[战斗与技能系统 · Combat and abilities](#k17-06)　·　[分支剧情与任务设计 · Branching quests](#k17-07)　·　[非玩家角色行为 · NPC behavior](#k17-08)　·　[游戏界面与新手引导 · Game UI and onboarding](#k17-09)　·　[像素画与精灵图集 · Pixel art and sprite sheets](#k17-10)　·　[游戏引擎场景与交互 · Engine scenes and interactions](#k17-11)　·　[桌游与卡牌规则 · Board and card games](#k17-12)　·　[跑团模组与主持 · Tabletop role-playing sessions](#k17-13)　·　[解谜与密室体验 · Puzzles and escape rooms](#k17-14)　·　[增强现实与虚拟现实体验 · AR and VR experiences](#k17-15)　·　[试玩反馈与平衡迭代 · Playtest feedback and tuning](#k17-16)　·　[衣橱盘点与胶囊衣橱 · Wardrobe audits and capsules](#k18-01)　·　[通勤、旅行与场合穿搭 · Outfits by occasion](#k18-02)　·　[服装配色与面料搭配 · Color and fabric coordination](#k18-03)　·　[服装系列与设计草图 · Fashion collections and sketches](#k18-04)　·　[版型、尺码与试穿记录 · Fit and sizing notes](#k18-05)　·　[服装工艺单与样衣反馈 · Tech packs and sample feedback](#k18-06)　·　[发型设计与沟通图 · Hairstyle briefs](#k18-07)　·　[妆容分区与上镜造型 · Makeup charts and camera styling](#k18-08)　·　[美甲图案与配色 · Nail art and palettes](#k18-09)　·　[珠宝与配饰搭配 · Jewelry and accessories](#k18-10)　·　[舞台服装与角色造型 · Costume and character styling](#k18-11)　·　[服装拍摄与型录 · Fashion lookbooks](#k18-12)　·　[戏剧角色分析与试镜 · Character study and auditions](#k19-01)　·　[台词节奏与表演排练 · Line delivery and rehearsal](#k19-02)　·　[舞蹈编排与队形 · Choreography and formations](#k19-03)

<a id="k16-02"></a>

## 16.02　硬表面与产品建模 · Hard-surface modeling

[原课示范 · Original exercise](studio-16.md#t16-02)　·　[本卷目录 · Contents](#toc)

用切割体从外壳上挖出按键凹槽

Cut button recesses from the shell with a cutter

**检查材料 · Evidence**　共面处的重复面或孔洞 · overlap or gap at the shared plane

**本题重点 · Key decision**　[布尔运算 · Boolean operation](atlas-14.md#k16-02)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**规格与实测 · Specifications**　[适配性 · Fit](atlas-06.md#ko15-1)　·　[使用说明 · Usage instructions](atlas-06.md#ko15-3)　·　[使用场景 · Use case](atlas-06.md#ko15-4)　·　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[主张佐证 · Claim substantiation](atlas-06.md#ko15-10)　·　[测量误差 · Measurement error](atlas-06.md#ko15-11)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[使用限制 · Use limitations](atlas-06.md#ko15-14)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[统计范围 · Reporting scope](atlas-06.md#ko15-17)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[测试条件 · Test conditions](atlas-06.md#ko15-20)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[证据链 · Evidence trail](atlas-06.md#ko15-27)　·　[最小间隙 · Minimum clearance](atlas-06.md#ko15-28)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[使用前提 · Prerequisite for use](atlas-06.md#ko15-31)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**矢量与图形 · Vector artwork**　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[共用轮廓 · Shared contour](atlas-01.md#ko3-5)　·　[负形 · Negative space](atlas-01.md#ko3-6)　·　[视觉居中 · Optical centering](atlas-01.md#ko3-7)　·　[轮廓简化 · Silhouette simplification](atlas-01.md#ko3-11)　·　[图底关系 · Figure–ground relationship](atlas-01.md#ko3-13)　·　[遮罩 · Mask](atlas-01.md#ko3-15)　·　[字偶距 · Kerning](atlas-01.md#ko3-24)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[视觉补偿 · Optical correction](atlas-01.md#ko3-28)　·　[内白 · Counter](atlas-01.md#ko3-29)　·　[贝塞尔曲线 · Bézier curve](atlas-01.md#ko3-31)　·　[像素对齐 · Pixel alignment](atlas-01.md#ko3-32)　·　[平滑点 · Smooth point](atlas-01.md#ko3-43)　·　[角点 · Corner point](atlas-01.md#ko3-44)　·　[开放路径 · Open path](atlas-01.md#ko3-45)　·　[闭合路径 · Closed path](atlas-01.md#ko3-46)　·　[复合路径 · Compound path](atlas-01.md#ko3-47)　·　[描边对齐 · Stroke alignment](atlas-01.md#ko3-48)　·　[端帽 · Line cap](atlas-01.md#ko3-49)　·　[斜接 · Miter join](atlas-01.md#ko3-50)　·　[扩展描边 · Outline stroke](atlas-01.md#ko3-51)　·　[衬线 · Serif](atlas-01.md#ko3-52)　·　[字腔开口 · Aperture](atlas-01.md#ko3-53)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)

<a id="k16-03"></a>

## 16.03　角色与生物雕刻 · Character and creature sculpting

[原课示范 · Original exercise](studio-16.md#t16-03)　·　[本卷目录 · Contents](#toc)

开启对称轴后雕刻一侧面部肌肉

Sculpt one side of the face with symmetry on

**检查材料 · Evidence**　伤痕所在侧的独立细节 · unique detail on the marked side

**本题重点 · Key decision**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**人物动态 · Body mechanics**　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

<a id="k16-04"></a>

## 16.04　场景搭建与模块化资产 · Modular environments

[原课示范 · Original exercise](studio-16.md#t16-04)　·　[本卷目录 · Contents](#toc)

把走廊段复制旋转拼成环形通道

Duplicate and rotate corridor segments into a ring

**检查材料 · Evidence**　旋转后接口方向 · connector direction after rotation

**本题重点 · Key decision**　[模块拼接 · Modular assembly](atlas-14.md#k16-04)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**环境表现 · Environmental cues**　[建筑形态 · Architectural form](atlas-11.md#ko35-1)　·　[地形起伏 · Relief](atlas-11.md#ko35-2)　·　[植被层次 · Vegetation layers](atlas-11.md#ko35-3)　·　[毛毛雨 · Drizzle](atlas-11.md#ko35-4)　·　[雨幕 · Rain curtain](atlas-11.md#ko35-5)　·　[薄雾 · Mist](atlas-11.md#ko35-6)　·　[残留水迹 · Residual moisture](atlas-11.md#ko35-7)　·　[风向线索 · Wind cues](atlas-11.md#ko35-8)　·　[地平轮廓 · Skyline](atlas-11.md#ko35-9)　·　[尺度参照 · Scale reference](atlas-11.md#ko35-10)　·　[能见度 · Visibility](atlas-11.md#ko35-11)　·　[积云 · Cumulus](atlas-11.md#ko35-12)　·　[层云 · Stratus](atlas-11.md#ko35-13)　·　[降水带 · Rain shaft](atlas-11.md#ko35-14)　·　[谷雾 · Valley fog](atlas-11.md#ko35-15)　·　[纹理梯度 · Texture gradient](atlas-11.md#ko35-16)

**构图 · Composition**　[主体突出 · Subject emphasis](atlas-10.md#ko25-9)　·　[建筑立面构图 · Facade composition](atlas-10.md#ko25-10)　·　[静物构图 · Still-life composition](atlas-10.md#ko25-11)　·　[环境主导构图 · Environmental framing](atlas-10.md#ko25-12)　·　[中心构图 · Central composition](atlas-10.md#ko25-13)　·　[三分法 · Rule of thirds](atlas-10.md#ko25-14)　·　[对称构图 · Symmetry](atlas-10.md#ko25-15)　·　[对角线构图 · Diagonal composition](atlas-10.md#ko25-16)　·　[三角构图 · Triangular composition](atlas-10.md#ko25-17)　·　[框中框 · Frame within a frame](atlas-10.md#ko25-18)　·　[负空间 · Negative space](atlas-10.md#ko25-19)　·　[反射构图 · Reflection composition](atlas-10.md#ko25-20)　·　[节奏与破格 · Repetition and interruption](atlas-10.md#ko25-21)　·　[开放式构图 · Open composition](atlas-10.md#ko25-22)　·　[黄金螺旋 · Golden spiral](atlas-10.md#ko25-23)　·　[引导线 · Leading lines](atlas-10.md#ko25-24)　·　[S形构图 · S-curve](atlas-10.md#ko25-25)　·　[明度对比 · Value contrast](atlas-10.md#ko25-26)　·　[色彩对比 · Color contrast](atlas-10.md#ko25-27)　·　[视线引导 · Gaze cueing](atlas-10.md#ko25-28)　·　[消失点 · Vanishing point](atlas-10.md#ko25-29)　·　[平面化构图 · Planar composition](atlas-10.md#ko25-30)　·　[空间分层 · Depth planes](atlas-10.md#ko25-31)　·　[遮挡关系 · Occlusion](atlas-10.md#ko25-32)　·　[空气透视 · Atmospheric perspective](atlas-10.md#ko25-33)　·　[上方负空间 · Upper negative space](atlas-10.md#ko25-34)　·　[侧向负空间 · Lateral negative space](atlas-10.md#ko25-35)　·　[满版构图 · Full bleed](atlas-10.md#ko25-36)　·　[视觉重心 · Visual center of gravity](atlas-10.md#ko25-37)　·　[视觉重量 · Visual weight](atlas-10.md#ko25-38)　·　[一点透视 · One-point perspective](atlas-10.md#ko25-39)　·　[两点透视 · Two-point perspective](atlas-10.md#ko25-40)　·　[三点透视 · Three-point perspective](atlas-10.md#ko25-41)　·　[视平线 · Horizon line](atlas-10.md#ko25-42)　·　[引导空间 · Lead room](atlas-10.md#ko25-43)　·　[切线 · Tangency](atlas-10.md#ko25-44)　·　[非对称平衡 · Asymmetrical balance](atlas-10.md#ko25-45)　·　[黄金分割 · Golden section](atlas-10.md#ko25-46)　·　[放射构图 · Radial composition](atlas-10.md#ko25-47)　·　[层叠构图 · Layering](atlas-10.md#ko25-48)　·　[明暗块面 · Notan](atlas-10.md#ko25-49)

**空间与视角 · Camera position**　[视平机位 · Eye level](atlas-12.md#ko42-1)　·　[肩高机位 · Shoulder level](atlas-12.md#ko42-2)　·　[胸高机位 · Chest level](atlas-12.md#ko42-3)　·　[腰高机位 · Waist level](atlas-12.md#ko42-4)　·　[胯高机位 · Hip level](atlas-12.md#ko42-5)　·　[膝高机位 · Knee level](atlas-12.md#ko42-6)　·　[踝高机位 · Ankle level](atlas-12.md#ko42-7)　·　[贴地机位 · Ground level](atlas-12.md#ko42-8)　·　[高机位 · High camera position](atlas-12.md#ko42-9)　·　[低机位 · Low camera position](atlas-12.md#ko42-10)　·　[平拍 · Level angle](atlas-12.md#ko42-11)　·　[仰拍 · Low angle](atlas-12.md#ko42-12)　·　[俯拍 · High angle](atlas-12.md#ko42-13)　·　[虫视／极低仰角 · Worm’s-eye view](atlas-12.md#ko42-14)　·　[鸟瞰 · Bird’s-eye view](atlas-12.md#ko42-15)　·　[垂直顶拍／正俯拍 · Top shot · overhead](atlas-12.md#ko42-16)　·　[垂直仰拍 · Straight-up shot](atlas-12.md#ko42-17)　·　[荷兰角／斜角镜头 · Dutch angle · canted frame](atlas-12.md#ko42-18)　·　[正面机位 · Frontal view](atlas-12.md#ko42-19)　·　[前侧机位／四分之三正面 · Front three-quarter view](atlas-12.md#ko42-20)　·　[正侧机位／侧面像 · Profile view](atlas-12.md#ko42-21)　·　[后侧机位／四分之三背面 · Rear three-quarter view](atlas-12.md#ko42-22)　·　[正背机位 · Rear view · back view](atlas-12.md#ko42-23)　·　[沿轴机位 · On-axis view](atlas-12.md#ko42-24)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

<a id="k16-05"></a>

## 16.05　拓扑整理与减面 · Retopology and optimization

[原课示范 · Original exercise](studio-16.md#t16-05)　·　[本卷目录 · Contents](#toc)

检查变形区的边流，按动作需要整理四边面，不强制合并所有三角面

Inspect edge flow near joints and shape quads for deformation without merging every triangle

**检查材料 · Evidence**　弯曲区域的拉伸位置 · stretch at full bend

**本题重点 · Key decision**　[四边面 · Quad face](atlas-14.md#k16-05)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**矢量与图形 · Vector artwork**　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[共用轮廓 · Shared contour](atlas-01.md#ko3-5)　·　[负形 · Negative space](atlas-01.md#ko3-6)　·　[视觉居中 · Optical centering](atlas-01.md#ko3-7)　·　[轮廓简化 · Silhouette simplification](atlas-01.md#ko3-11)　·　[图底关系 · Figure–ground relationship](atlas-01.md#ko3-13)　·　[遮罩 · Mask](atlas-01.md#ko3-15)　·　[字偶距 · Kerning](atlas-01.md#ko3-24)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[视觉补偿 · Optical correction](atlas-01.md#ko3-28)　·　[内白 · Counter](atlas-01.md#ko3-29)　·　[布尔运算 · Boolean operations](atlas-01.md#ko3-30)　·　[贝塞尔曲线 · Bézier curve](atlas-01.md#ko3-31)　·　[像素对齐 · Pixel alignment](atlas-01.md#ko3-32)　·　[平滑点 · Smooth point](atlas-01.md#ko3-43)　·　[角点 · Corner point](atlas-01.md#ko3-44)　·　[开放路径 · Open path](atlas-01.md#ko3-45)　·　[闭合路径 · Closed path](atlas-01.md#ko3-46)　·　[复合路径 · Compound path](atlas-01.md#ko3-47)　·　[描边对齐 · Stroke alignment](atlas-01.md#ko3-48)　·　[端帽 · Line cap](atlas-01.md#ko3-49)　·　[斜接 · Miter join](atlas-01.md#ko3-50)　·　[扩展描边 · Outline stroke](atlas-01.md#ko3-51)　·　[衬线 · Serif](atlas-01.md#ko3-52)　·　[字腔开口 · Aperture](atlas-01.md#ko3-53)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)

**画面修正 · Image repair**　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[文字占位 · Text placeholder](atlas-12.md#ko40-2)　·　[光晕控制 · Bloom control](atlas-12.md#ko40-3)　·　[背景简化 · Background simplification](atlas-12.md#ko40-4)　·　[安全区 · Safe area](atlas-12.md#ko40-5)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[约束冲突 · Conflicting constraints](atlas-12.md#ko40-7)　·　[局部重绘 · Inpainting](atlas-12.md#ko40-8)　·　[扩图 · Outpainting](atlas-12.md#ko40-10)　·　[透视一致性 · Perspective consistency](atlas-12.md#ko40-11)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[接缝融合 · Seam blending](atlas-12.md#ko40-13)　·　[局部对比 · Local contrast](atlas-12.md#ko40-14)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[分步修复 · Sequential editing](atlas-12.md#ko40-16)　·　[边缘锐度 · Acutance](atlas-11.md#ko33-5)　·　[胶片颗粒 · Film grain](atlas-11.md#ko33-6)　·　[白平衡 · White balance](atlas-11.md#ko33-9)　·　[色偏 · Color cast](atlas-11.md#ko33-10)　·　[暗部压死 · Crushed blacks](atlas-11.md#ko33-16)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k16-06"></a>

## 16.06　UV 展开与贴图烘焙 · UV layouts and texture baking

[原课示范 · Original exercise](studio-16.md#t16-06)　·　[本卷目录 · Contents](#toc)

给同一片连续展开的表面标出接缝，检查相邻 UV 岛的留白

Mark seams on a connected surface and check padding between neighboring UV islands

**检查材料 · Evidence**　正面纹理跨缝对齐 · front seam alignment

**本题重点 · Key decision**　[UV 岛 · UV island](atlas-14.md#k16-06)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**画面修正 · Image repair**　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[文字占位 · Text placeholder](atlas-12.md#ko40-2)　·　[光晕控制 · Bloom control](atlas-12.md#ko40-3)　·　[背景简化 · Background simplification](atlas-12.md#ko40-4)　·　[安全区 · Safe area](atlas-12.md#ko40-5)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[约束冲突 · Conflicting constraints](atlas-12.md#ko40-7)　·　[局部重绘 · Inpainting](atlas-12.md#ko40-8)　·　[遮罩 · Mask](atlas-12.md#ko40-9)　·　[扩图 · Outpainting](atlas-12.md#ko40-10)　·　[透视一致性 · Perspective consistency](atlas-12.md#ko40-11)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[接缝融合 · Seam blending](atlas-12.md#ko40-13)　·　[局部对比 · Local contrast](atlas-12.md#ko40-14)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[分步修复 · Sequential editing](atlas-12.md#ko40-16)　·　[边缘锐度 · Acutance](atlas-11.md#ko33-5)　·　[胶片颗粒 · Film grain](atlas-11.md#ko33-6)　·　[白平衡 · White balance](atlas-11.md#ko33-9)　·　[色偏 · Color cast](atlas-11.md#ko33-10)　·　[暗部压死 · Crushed blacks](atlas-11.md#ko33-16)

**成像与调色 · Grading**　[胶片模拟 · Film emulation](atlas-11.md#ko33-1)　·　[去饱和 · Desaturation](atlas-11.md#ko33-2)　·　[反差曲线 · Contrast curve](atlas-11.md#ko33-3)　·　[青橙调色 · Teal and orange grading](atlas-11.md#ko33-4)　·　[柔焦 · Soft focus](atlas-11.md#ko33-7)　·　[褪色 · Color fading](atlas-11.md#ko33-8)　·　[黑位 · Black level](atlas-11.md#ko33-11)　·　[分离色调 · Split toning](atlas-11.md#ko33-12)　·　[查找表 · Look-up table · LUT](atlas-11.md#ko33-13)　·　[色调映射 · Tone mapping](atlas-11.md#ko33-14)　·　[胶片晕光 · Halation](atlas-11.md#ko33-15)　·　[镜头匹配 · Shot matching](atlas-11.md#ko33-17)

<a id="k16-07"></a>

## 16.07　材质节点与着色器 · Materials and shaders

[原课示范 · Original exercise](studio-16.md#t16-07)　·　[本卷目录 · Contents](#toc)

用已知高度图与足够细分的网格对照渲染，观察侧面轮廓

Render a height map on a sufficiently subdivided mesh and inspect the silhouette

**检查材料 · Evidence**　位移前后的剪影差异 · silhouette shift

**本题重点 · Key decision**　[置换贴图 · Displacement map](atlas-14.md#k16-07)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**光质与反射 · Light quality**　[硬光 · Hard light](atlas-11.md#ko31-1)　·　[柔光 · Soft light](atlas-11.md#ko31-2)　·　[漫射 · Diffusion](atlas-11.md#ko31-3)　·　[低反差 · Low contrast](atlas-11.md#ko31-4)　·　[中等反差 · Moderate contrast](atlas-11.md#ko31-5)　·　[高反差 · High contrast](atlas-11.md#ko31-6)　·　[高调 · High key](atlas-11.md#ko31-7)　·　[中间调 · Midtones](atlas-11.md#ko31-8)　·　[低调 · Low key](atlas-11.md#ko31-9)　·　[暖色光 · Warm light](atlas-11.md#ko31-10)　·　[冷色光 · Cool light](atlas-11.md#ko31-11)　·　[混合色温 · Mixed color temperatures](atlas-11.md#ko31-12)　·　[色片布光 · Gelled lighting](atlas-11.md#ko31-13)　·　[体积光 · Volumetric lighting](atlas-11.md#ko31-14)　·　[镜面反射 · Specular reflection](atlas-11.md#ko31-15)　·　[散景 · Bokeh](atlas-11.md#ko31-16)　·　[辉光 · Bloom](atlas-11.md#ko31-17)　·　[镜头眩光 · Lens flare](atlas-11.md#ko31-18)　·　[图案投影 · Gobo projection](atlas-11.md#ko31-19)　·　[剪影 · Silhouette](atlas-11.md#ko31-20)　·　[光比 · Lighting ratio](atlas-11.md#ko31-21)　·　[半影 · Penumbra](atlas-11.md#ko31-22)　·　[高光 · Specular highlight](atlas-11.md#ko31-23)　·　[焦散 · Caustics](atlas-11.md#ko31-24)　·　[边缘暗角 · Vignetting](atlas-11.md#ko31-25)　·　[平方反比定律（逆平方定律） · Inverse-square law](atlas-11.md#ko31-26)　·　[遮光旗 · Flag](atlas-11.md#ko31-27)　·　[光束扩散角 · Beam angle](atlas-11.md#ko31-28)　·　[过曝 · Overexposure](atlas-11.md#ko31-29)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

<a id="k16-08"></a>

## 16.08　三维灯光与渲染 · Lighting and rendering

[原课示范 · Original exercise](studio-16.md#t16-08)　·　[本卷目录 · Contents](#toc)

先打主光再补辅光和轮廓光

Set key light then add fill and rim

**检查材料 · Evidence**　主体与背景分离边缘 · subject separation edge

**本题重点 · Key decision**　[三点布光 · Three-point lighting](atlas-14.md#k16-08)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**布光 · Lighting setups**　[伦勃朗光 · Rembrandt lighting](atlas-11.md#ko30-1)　·　[蝴蝶光／派拉蒙光 · Butterfly · Paramount lighting](atlas-11.md#ko30-2)　·　[分割光 · Split lighting](atlas-11.md#ko30-3)　·　[环形光／环状鼻影 · Loop lighting](atlas-11.md#ko30-4)　·　[顺光 · Frontal lighting](atlas-11.md#ko30-6)　·　[前侧光 · Three-quarter front light](atlas-11.md#ko30-7)　·　[正侧光 · Side lighting](atlas-11.md#ko30-8)　·　[侧逆光 · Three-quarter backlight](atlas-11.md#ko30-9)　·　[逆光 · Backlighting](atlas-11.md#ko30-10)　·　[顶光 · Top lighting](atlas-11.md#ko30-11)　·　[底光 · Underlighting](atlas-11.md#ko30-12)　·　[轮廓光 · Rim lighting](atlas-11.md#ko30-13)　·　[主光 · Key light](atlas-11.md#ko30-14)　·　[辅光 · Fill light](atlas-11.md#ko30-15)　·　[背景光 · Background light](atlas-11.md#ko30-16)　·　[发丝光 · Hair light](atlas-11.md#ko30-17)　·　[眼神光 · Catchlight](atlas-11.md#ko30-18)　·　[宽面光 · Broad lighting](atlas-11.md#ko30-19)　·　[窄面光 · Short lighting](atlas-11.md#ko30-20)　·　[贝壳光 · Clamshell lighting](atlas-11.md#ko30-21)　·　[交叉布光 · Cross lighting](atlas-11.md#ko30-22)　·　[硬质侧逆光 · Hard kicker](atlas-11.md#ko30-23)　·　[遮扉 · Barn doors](atlas-11.md#ko30-24)　·　[柔光箱 · Softbox](atlas-11.md#ko30-25)　·　[蜂巢控光 · Grid](atlas-11.md#ko30-26)

**光质与反射 · Light quality**　[硬光 · Hard light](atlas-11.md#ko31-1)　·　[柔光 · Soft light](atlas-11.md#ko31-2)　·　[漫射 · Diffusion](atlas-11.md#ko31-3)　·　[低反差 · Low contrast](atlas-11.md#ko31-4)　·　[中等反差 · Moderate contrast](atlas-11.md#ko31-5)　·　[高反差 · High contrast](atlas-11.md#ko31-6)　·　[高调 · High key](atlas-11.md#ko31-7)　·　[中间调 · Midtones](atlas-11.md#ko31-8)　·　[低调 · Low key](atlas-11.md#ko31-9)　·　[暖色光 · Warm light](atlas-11.md#ko31-10)　·　[冷色光 · Cool light](atlas-11.md#ko31-11)　·　[混合色温 · Mixed color temperatures](atlas-11.md#ko31-12)　·　[色片布光 · Gelled lighting](atlas-11.md#ko31-13)　·　[体积光 · Volumetric lighting](atlas-11.md#ko31-14)　·　[镜面反射 · Specular reflection](atlas-11.md#ko31-15)　·　[散景 · Bokeh](atlas-11.md#ko31-16)　·　[辉光 · Bloom](atlas-11.md#ko31-17)　·　[镜头眩光 · Lens flare](atlas-11.md#ko31-18)　·　[图案投影 · Gobo projection](atlas-11.md#ko31-19)　·　[剪影 · Silhouette](atlas-11.md#ko31-20)　·　[光比 · Lighting ratio](atlas-11.md#ko31-21)　·　[半影 · Penumbra](atlas-11.md#ko31-22)　·　[高光 · Specular highlight](atlas-11.md#ko31-23)　·　[焦散 · Caustics](atlas-11.md#ko31-24)　·　[边缘暗角 · Vignetting](atlas-11.md#ko31-25)　·　[平方反比定律（逆平方定律） · Inverse-square law](atlas-11.md#ko31-26)　·　[遮光旗 · Flag](atlas-11.md#ko31-27)　·　[光束扩散角 · Beam angle](atlas-11.md#ko31-28)　·　[过曝 · Overexposure](atlas-11.md#ko31-29)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**成像与调色 · Grading**　[胶片模拟 · Film emulation](atlas-11.md#ko33-1)　·　[去饱和 · Desaturation](atlas-11.md#ko33-2)　·　[反差曲线 · Contrast curve](atlas-11.md#ko33-3)　·　[青橙调色 · Teal and orange grading](atlas-11.md#ko33-4)　·　[边缘锐度 · Acutance](atlas-11.md#ko33-5)　·　[胶片颗粒 · Film grain](atlas-11.md#ko33-6)　·　[柔焦 · Soft focus](atlas-11.md#ko33-7)　·　[褪色 · Color fading](atlas-11.md#ko33-8)　·　[白平衡 · White balance](atlas-11.md#ko33-9)　·　[色偏 · Color cast](atlas-11.md#ko33-10)　·　[黑位 · Black level](atlas-11.md#ko33-11)　·　[分离色调 · Split toning](atlas-11.md#ko33-12)　·　[查找表 · Look-up table · LUT](atlas-11.md#ko33-13)　·　[色调映射 · Tone mapping](atlas-11.md#ko33-14)　·　[胶片晕光 · Halation](atlas-11.md#ko33-15)　·　[暗部压死 · Crushed blacks](atlas-11.md#ko33-16)　·　[镜头匹配 · Shot matching](atlas-11.md#ko33-17)

<a id="k16-09"></a>

## 16.09　骨骼绑定与蒙皮 · Rigging and skinning

[原课示范 · Original exercise](studio-16.md#t16-09)　·　[本卷目录 · Contents](#toc)

逐个弯曲关节，在热力图上检查无关骨骼是否拉动了袖口

Bend each joint and inspect the weight map for unrelated bones pulling the cuff

**检查材料 · Evidence**　两个关节共同影响的顶点 · vertices shared by two joints

**本题重点 · Key decision**　[权重绘制 · Weight painting](atlas-14.md#k16-09)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k16-10"></a>

## 16.10　动作关键帧与曲线 · Keyframes and motion curves

[原课示范 · Original exercise](studio-16.md#t16-10)　·　[本卷目录 · Contents](#toc)

把线性位移改成先慢后快的曲线

Change linear motion to slow-then-fast easing

**检查材料 · Evidence**　中点速度与总时长 · midpoint speed and duration

**本题重点 · Key decision**　[缓动曲线 · Easing curve](atlas-14.md#k16-10)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**连续性与剪辑 · Continuity and editing**　[插入镜头 · Insert shot](atlas-02.md#ko6-6)　·　[银幕方向 · Screen direction](atlas-02.md#ko6-7)　·　[短版剪辑 · Cutdown](atlas-02.md#ko6-12)　·　[轴线原则 · 180-degree rule](atlas-02.md#ko6-14)　·　[无缝循环 · Seamless loop](atlas-02.md#ko6-18)　·　[重新取景 · Reframing](atlas-02.md#ko6-20)　·　[辅助画面 · B-roll](atlas-02.md#ko6-23)　·　[动作匹配剪辑 · Match on action](atlas-02.md#ko6-24)　·　[跳切 · Jump cut](atlas-02.md#ko6-28)　·　[剪辑余量 · Handles](atlas-02.md#ko6-29)　·　[定格 · Freeze frame](atlas-02.md#ko6-31)　·　[建立镜头 · Establishing shot](atlas-03.md#ko6-41)　·　[再建立镜头 · Re-establishing shot](atlas-03.md#ko6-42)　·　[主观镜头 · Point-of-view shot](atlas-03.md#ko6-43)　·　[越肩镜头 · Over-the-shoulder shot](atlas-03.md#ko6-44)　·　[场记连续性 · Continuity logging](atlas-03.md#ko6-45)　·　[视线匹配 · Eyeline match](atlas-03.md#ko6-46)　·　[三十度原则 · 30-degree rule](atlas-03.md#ko6-47)　·　[图形匹配 · Graphic match](atlas-03.md#ko6-48)　·　[交叉剪辑 · Cross-cutting](atlas-03.md#ko6-49)　·　[蒙太奇段落 · Montage sequence](atlas-03.md#ko6-50)　·　[硬切 · Straight cut](atlas-03.md#ko6-51)　·　[叠化 · Dissolve](atlas-03.md#ko6-52)　·　[淡出 · Fade-out](atlas-03.md#ko6-53)　·　[甩镜转场 · Whip-pan transition](atlas-03.md#ko6-54)　·　[遮挡转场 · Wipe by occlusion](atlas-03.md#ko6-55)　·　[长镜头 · Long take](atlas-03.md#ko6-56)　·　[时间码 · Timecode](atlas-03.md#ko6-63)　·　[帧率 · Frame rate](atlas-03.md#ko6-64)　·　[变速坡度 · Speed ramp](atlas-03.md#ko6-65)　·　[离线剪辑 · Offline editing](atlas-03.md#ko6-66)　·　[粗剪 · Rough cut](atlas-03.md#ko6-67)　·　[锁画 · Picture lock](atlas-03.md#ko6-68)

**摄影机运动 · Camera motion**　[航拍 · Aerial shot](atlas-12.md#ko42-41)　·　[水面机位 · Water-level shot](atlas-12.md#ko42-42)　·　[水下机位 · Underwater shot](atlas-12.md#ko42-43)　·　[半水面摄影 · Split-level shot · over-under](atlas-12.md#ko42-44)　·　[载具固定机位 · Vehicle-mounted camera](atlas-12.md#ko42-45)　·　[身体固定机位 · Body-mounted camera](atlas-12.md#ko42-46)　·　[肩扛摄影 · Shoulder-mounted camera](atlas-12.md#ko42-47)　·　[手持摄影 · Handheld camera](atlas-12.md#ko42-48)　·　[固定镜头 · Locked-off shot](atlas-12.md#ko42-49)　·　[水平摇镜 · Pan](atlas-12.md#ko42-50)　·　[垂直摇镜 · Tilt](atlas-12.md#ko42-51)　·　[推轨／推镜头 · Dolly in](atlas-12.md#ko42-52)　·　[拉轨／拉镜头 · Dolly out](atlas-12.md#ko42-53)　·　[横移镜头 · Truck · lateral tracking](atlas-12.md#ko42-54)　·　[跟拍 · Tracking shot · follow shot](atlas-12.md#ko42-55)　·　[环绕镜头 · Arc shot · orbit](atlas-12.md#ko42-56)　·　[升降镜头 · Pedestal up/down](atlas-12.md#ko42-57)　·　[摇臂镜头 · Crane · jib shot](atlas-12.md#ko42-58)　·　[变焦推近 · Zoom in](atlas-12.md#ko42-59)　·　[滑动变焦 · Dolly zoom](atlas-12.md#ko42-60)　·　[追随摇拍 · Panning photography](atlas-12.md#ko38-13)　·　[焦点转移 · Rack focus](atlas-12.md#ko38-19)　·　[运动模糊 · Motion blur](atlas-12.md#ko38-21)　·　[对焦跟踪 · Focus tracking](atlas-12.md#ko38-24)

<a id="k16-11"></a>

## 16.11　二维逐帧与骨骼动画 · 2D frame and rig animation

[原课示范 · Original exercise](studio-16.md#t16-11)　·　[本卷目录 · Contents](#toc)

打开洋葱皮对照上一帧画下一帧

Enable onion skinning before drawing the next frame

**检查材料 · Evidence**　相邻姿势最大间距 · largest pose interval

**本题重点 · Key decision**　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**媒介与笔触 · Media and marks**　[透明水彩 · Transparent watercolor](atlas-10.md#ko23-1)　·　[油画 · Oil painting](atlas-10.md#ko23-2)　·　[水粉 · Gouache](atlas-10.md#ko23-3)　·　[彩色铅笔 · Colored pencil](atlas-10.md#ko23-4)　·　[炭笔素描 · Charcoal drawing](atlas-10.md#ko23-5)　·　[木刻凸版 · Woodcut](atlas-10.md#ko23-6)　·　[数字绘画 · Digital painting](atlas-10.md#ko23-7)　·　[显性笔触 · Visible brushwork](atlas-10.md#ko23-8)　·　[纸纹 · Paper grain](atlas-10.md#ko23-9)　·　[钢笔淡彩 · Pen and wash](atlas-10.md#ko23-10)　·　[水墨渲染 · Ink wash](atlas-10.md#ko23-11)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)　·　[逐帧手绘 · Hand-drawn animation](atlas-10.md#ko23-13)　·　[网点 · Halftone](atlas-10.md#ko23-14)　·　[像素艺术 · Pixel art](atlas-10.md#ko23-15)　·　[剪纸拼贴 · Cut-paper collage](atlas-10.md#ko23-16)　·　[黏土定格 · Clay animation](atlas-10.md#ko23-17)　·　[微缩布景 · Miniature set](atlas-10.md#ko23-18)　·　[基于物理的渲染 · Physically based rendering · PBR](atlas-10.md#ko23-19)　·　[湿画法 · Wet-on-wet](atlas-10.md#ko23-20)　·　[干笔 · Drybrush](atlas-10.md#ko23-21)　·　[厚涂 · Impasto](atlas-10.md#ko23-22)　·　[罩染 · Glazing](atlas-10.md#ko23-23)　·　[排线 · Hatching](atlas-10.md#ko23-24)　·　[交叉排线 · Cross-hatching](atlas-10.md#ko23-25)　·　[留白液 · Masking fluid](atlas-10.md#ko23-26)　·　[晕涂法 · Sfumato](atlas-10.md#ko23-27)　·　[刮刀画 · Palette knife painting](atlas-10.md#ko23-28)　·　[单版画 · Monotype](atlas-10.md#ko23-29)　·　[丝网印刷 · Screen printing](atlas-10.md#ko23-30)　·　[白描 · Baimiao line drawing](atlas-10.md#ko23-31)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

<a id="k16-12"></a>

## 16.12　动态图形与片头 · Motion graphics and titles

[原课示范 · Original exercise](studio-16.md#t16-12)　·　[本卷目录 · Contents](#toc)

在稳定背景角上放置跟踪点

Place tracking points on stable background corners

**检查材料 · Evidence**　最后可见的跟踪帧 · last trackable frame

**本题重点 · Key decision**　[跟踪点 · Tracking point](atlas-15.md#k16-12)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**节奏与冲突 · Dramatic beats**　[冷开场 · Cold open](atlas-02.md#ko6-4)　·　[节拍表 · Beat sheet](atlas-02.md#ko6-5)　·　[无缝循环 · Seamless loop](atlas-02.md#ko6-18)　·　[视觉叙事 · Visual storytelling](atlas-02.md#ko6-19)　·　[开场钩子 · Hook](atlas-02.md#ko6-21)　·　[动作节拍 · Action beat](atlas-02.md#ko6-22)　·　[分镜图 · Storyboard](atlas-02.md#ko6-27)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)　·　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[潜台词 · Subtext](atlas-02.md#ko4-56)

**矢量与图形 · Vector artwork**　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[共用轮廓 · Shared contour](atlas-01.md#ko3-5)　·　[负形 · Negative space](atlas-01.md#ko3-6)　·　[视觉居中 · Optical centering](atlas-01.md#ko3-7)　·　[轮廓简化 · Silhouette simplification](atlas-01.md#ko3-11)　·　[图底关系 · Figure–ground relationship](atlas-01.md#ko3-13)　·　[遮罩 · Mask](atlas-01.md#ko3-15)　·　[字偶距 · Kerning](atlas-01.md#ko3-24)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[视觉补偿 · Optical correction](atlas-01.md#ko3-28)　·　[内白 · Counter](atlas-01.md#ko3-29)　·　[布尔运算 · Boolean operations](atlas-01.md#ko3-30)　·　[贝塞尔曲线 · Bézier curve](atlas-01.md#ko3-31)　·　[像素对齐 · Pixel alignment](atlas-01.md#ko3-32)　·　[平滑点 · Smooth point](atlas-01.md#ko3-43)　·　[角点 · Corner point](atlas-01.md#ko3-44)　·　[开放路径 · Open path](atlas-01.md#ko3-45)　·　[闭合路径 · Closed path](atlas-01.md#ko3-46)　·　[复合路径 · Compound path](atlas-01.md#ko3-47)　·　[描边对齐 · Stroke alignment](atlas-01.md#ko3-48)　·　[端帽 · Line cap](atlas-01.md#ko3-49)　·　[斜接 · Miter join](atlas-01.md#ko3-50)　·　[扩展描边 · Outline stroke](atlas-01.md#ko3-51)　·　[衬线 · Serif](atlas-01.md#ko3-52)　·　[字腔开口 · Aperture](atlas-01.md#ko3-53)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)

**文字排印 · Typography**　[双语排版 · Bilingual typography](atlas-01.md#ko2-18)　·　[字距 · Tracking](atlas-01.md#ko2-21)　·　[行距 · Leading](atlas-01.md#ko2-22)　·　[基线网格 · Baseline grid](atlas-01.md#ko2-28)　·　[孤行 · Orphan line](atlas-01.md#ko2-32)　·　[字体家族 · Typeface family](atlas-01.md#ko2-33)　·　[字重 · Font weight](atlas-01.md#ko2-34)　·　[字宽 · Type width](atlas-01.md#ko2-35)　·　[字号 · Type size](atlas-01.md#ko2-36)　·　[小写字高 · x-height](atlas-01.md#ko2-37)　·　[行长 · Line length](atlas-01.md#ko2-38)　·　[段前距 · Space before](atlas-01.md#ko2-39)　·　[齐左 · Flush left](atlas-01.md#ko2-40)　·　[两端对齐 · Justification](atlas-01.md#ko2-41)　·　[悬挂标点 · Hanging punctuation](atlas-01.md#ko2-42)　·　[避头尾 · Line breaking rules](atlas-01.md#ko2-43)　·　[字标 · Wordmark](atlas-01.md#ko3-14)

**连续性与剪辑 · Continuity and editing**　[插入镜头 · Insert shot](atlas-02.md#ko6-6)　·　[银幕方向 · Screen direction](atlas-02.md#ko6-7)　·　[短版剪辑 · Cutdown](atlas-02.md#ko6-12)　·　[轴线原则 · 180-degree rule](atlas-02.md#ko6-14)　·　[重新取景 · Reframing](atlas-02.md#ko6-20)　·　[辅助画面 · B-roll](atlas-02.md#ko6-23)　·　[动作匹配剪辑 · Match on action](atlas-02.md#ko6-24)　·　[跳切 · Jump cut](atlas-02.md#ko6-28)　·　[剪辑余量 · Handles](atlas-02.md#ko6-29)　·　[定格 · Freeze frame](atlas-02.md#ko6-31)　·　[建立镜头 · Establishing shot](atlas-03.md#ko6-41)　·　[再建立镜头 · Re-establishing shot](atlas-03.md#ko6-42)　·　[主观镜头 · Point-of-view shot](atlas-03.md#ko6-43)　·　[越肩镜头 · Over-the-shoulder shot](atlas-03.md#ko6-44)　·　[场记连续性 · Continuity logging](atlas-03.md#ko6-45)　·　[视线匹配 · Eyeline match](atlas-03.md#ko6-46)　·　[三十度原则 · 30-degree rule](atlas-03.md#ko6-47)　·　[图形匹配 · Graphic match](atlas-03.md#ko6-48)　·　[交叉剪辑 · Cross-cutting](atlas-03.md#ko6-49)　·　[蒙太奇段落 · Montage sequence](atlas-03.md#ko6-50)　·　[硬切 · Straight cut](atlas-03.md#ko6-51)　·　[叠化 · Dissolve](atlas-03.md#ko6-52)　·　[淡出 · Fade-out](atlas-03.md#ko6-53)　·　[甩镜转场 · Whip-pan transition](atlas-03.md#ko6-54)　·　[遮挡转场 · Wipe by occlusion](atlas-03.md#ko6-55)　·　[长镜头 · Long take](atlas-03.md#ko6-56)　·　[时间码 · Timecode](atlas-03.md#ko6-63)　·　[帧率 · Frame rate](atlas-03.md#ko6-64)　·　[变速坡度 · Speed ramp](atlas-03.md#ko6-65)　·　[离线剪辑 · Offline editing](atlas-03.md#ko6-66)　·　[粗剪 · Rough cut](atlas-03.md#ko6-67)　·　[锁画 · Picture lock](atlas-03.md#ko6-68)

<a id="k16-13"></a>

## 16.13　布料、粒子与物理模拟 · Cloth, particles and simulation

[原课示范 · Original exercise](studio-16.md#t16-13)　·　[本卷目录 · Contents](#toc)

给布料添加刚体碰撞壳

Add rigid collision shells around cloth

**检查材料 · Evidence**　碰撞边界与外形的偏差 · collider-to-mesh gap

**本题重点 · Key decision**　[碰撞体积 · Collision volume](atlas-15.md#k16-13)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k16-14"></a>

## 16.14　动作捕捉与清理 · Motion capture cleanup

[原课示范 · Original exercise](studio-16.md#t16-14)　·　[本卷目录 · Contents](#toc)

对原始轨迹应用低通滤波

Apply low-pass filtering to raw tracks

**检查材料 · Evidence**　平滑后丢失的动作峰值 · motion peak lost to smoothing

**本题重点 · Key decision**　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**画面修正 · Image repair**　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[文字占位 · Text placeholder](atlas-12.md#ko40-2)　·　[光晕控制 · Bloom control](atlas-12.md#ko40-3)　·　[背景简化 · Background simplification](atlas-12.md#ko40-4)　·　[安全区 · Safe area](atlas-12.md#ko40-5)　·　[约束冲突 · Conflicting constraints](atlas-12.md#ko40-7)　·　[局部重绘 · Inpainting](atlas-12.md#ko40-8)　·　[遮罩 · Mask](atlas-12.md#ko40-9)　·　[扩图 · Outpainting](atlas-12.md#ko40-10)　·　[透视一致性 · Perspective consistency](atlas-12.md#ko40-11)　·　[接缝融合 · Seam blending](atlas-12.md#ko40-13)　·　[局部对比 · Local contrast](atlas-12.md#ko40-14)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[分步修复 · Sequential editing](atlas-12.md#ko40-16)　·　[边缘锐度 · Acutance](atlas-11.md#ko33-5)　·　[胶片颗粒 · Film grain](atlas-11.md#ko33-6)　·　[白平衡 · White balance](atlas-11.md#ko33-9)　·　[色偏 · Color cast](atlas-11.md#ko33-10)　·　[暗部压死 · Crushed blacks](atlas-11.md#ko33-16)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)

<a id="k16-15"></a>

## 16.15　产品拆解与爆炸动画 · Product exploded views

[原课示范 · Original exercise](studio-16.md#t16-15)　·　[本卷目录 · Contents](#toc)

为每个零件设置向外散开的偏移

Set outward offsets for each part

**检查材料 · Evidence**　两条路径首次相交点 · first path intersection

**本题重点 · Key decision**　[爆炸路径 · Exploded path](atlas-15.md#k16-15)

**同组术语 · Related terms**　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[命名规范 · Naming convention](atlas-15.md#k16-16)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**商业图像 · Commercial imagery**　[商品展示照 · Packshot](atlas-12.md#ko39-1)　·　[主视觉 · Key visual · KV](atlas-12.md#ko39-2)　·　[细节图 · Detail shot](atlas-12.md#ko39-3)　·　[排字空间 · Copy space](atlas-12.md#ko39-6)　·　[创意简报 · Creative brief](atlas-12.md#ko39-7)　·　[品牌一致性 · Brand consistency](atlas-12.md#ko39-8)　·　[出血 · Bleed](atlas-12.md#ko39-9)　·　[视觉焦点 · Focal point](atlas-12.md#ko39-10)　·　[品牌色 · Brand color](atlas-12.md#ko39-11)　·　[主图与场景图 · Hero and lifestyle images](atlas-12.md#ko39-12)　·　[交付规格 · Delivery specifications](atlas-12.md#ko39-13)　·　[样张校对 · Proof review](atlas-12.md#ko39-14)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[主图 · Hero image](atlas-07.md#ko15-59)　·　[场景图 · Lifestyle image](atlas-07.md#ko15-60)

**空间与视角 · Camera position**　[视平机位 · Eye level](atlas-12.md#ko42-1)　·　[肩高机位 · Shoulder level](atlas-12.md#ko42-2)　·　[胸高机位 · Chest level](atlas-12.md#ko42-3)　·　[腰高机位 · Waist level](atlas-12.md#ko42-4)　·　[胯高机位 · Hip level](atlas-12.md#ko42-5)　·　[膝高机位 · Knee level](atlas-12.md#ko42-6)　·　[踝高机位 · Ankle level](atlas-12.md#ko42-7)　·　[贴地机位 · Ground level](atlas-12.md#ko42-8)　·　[高机位 · High camera position](atlas-12.md#ko42-9)　·　[低机位 · Low camera position](atlas-12.md#ko42-10)　·　[平拍 · Level angle](atlas-12.md#ko42-11)　·　[仰拍 · Low angle](atlas-12.md#ko42-12)　·　[俯拍 · High angle](atlas-12.md#ko42-13)　·　[虫视／极低仰角 · Worm’s-eye view](atlas-12.md#ko42-14)　·　[鸟瞰 · Bird’s-eye view](atlas-12.md#ko42-15)　·　[垂直顶拍／正俯拍 · Top shot · overhead](atlas-12.md#ko42-16)　·　[垂直仰拍 · Straight-up shot](atlas-12.md#ko42-17)　·　[荷兰角／斜角镜头 · Dutch angle · canted frame](atlas-12.md#ko42-18)　·　[正面机位 · Frontal view](atlas-12.md#ko42-19)　·　[前侧机位／四分之三正面 · Front three-quarter view](atlas-12.md#ko42-20)　·　[正侧机位／侧面像 · Profile view](atlas-12.md#ko42-21)　·　[后侧机位／四分之三背面 · Rear three-quarter view](atlas-12.md#ko42-22)　·　[正背机位 · Rear view · back view](atlas-12.md#ko42-23)　·　[沿轴机位 · On-axis view](atlas-12.md#ko42-24)　·　[消失点 · Vanishing point](atlas-10.md#ko25-29)　·　[空间分层 · Depth planes](atlas-10.md#ko25-31)　·　[遮挡关系 · Occlusion](atlas-10.md#ko25-32)

**摄影机运动 · Camera motion**　[航拍 · Aerial shot](atlas-12.md#ko42-41)　·　[水面机位 · Water-level shot](atlas-12.md#ko42-42)　·　[水下机位 · Underwater shot](atlas-12.md#ko42-43)　·　[半水面摄影 · Split-level shot · over-under](atlas-12.md#ko42-44)　·　[载具固定机位 · Vehicle-mounted camera](atlas-12.md#ko42-45)　·　[身体固定机位 · Body-mounted camera](atlas-12.md#ko42-46)　·　[肩扛摄影 · Shoulder-mounted camera](atlas-12.md#ko42-47)　·　[手持摄影 · Handheld camera](atlas-12.md#ko42-48)　·　[固定镜头 · Locked-off shot](atlas-12.md#ko42-49)　·　[水平摇镜 · Pan](atlas-12.md#ko42-50)　·　[垂直摇镜 · Tilt](atlas-12.md#ko42-51)　·　[推轨／推镜头 · Dolly in](atlas-12.md#ko42-52)　·　[拉轨／拉镜头 · Dolly out](atlas-12.md#ko42-53)　·　[横移镜头 · Truck · lateral tracking](atlas-12.md#ko42-54)　·　[跟拍 · Tracking shot · follow shot](atlas-12.md#ko42-55)　·　[环绕镜头 · Arc shot · orbit](atlas-12.md#ko42-56)　·　[升降镜头 · Pedestal up/down](atlas-12.md#ko42-57)　·　[摇臂镜头 · Crane · jib shot](atlas-12.md#ko42-58)　·　[变焦推近 · Zoom in](atlas-12.md#ko42-59)　·　[滑动变焦 · Dolly zoom](atlas-12.md#ko42-60)　·　[追随摇拍 · Panning photography](atlas-12.md#ko38-13)　·　[焦点转移 · Rack focus](atlas-12.md#ko38-19)　·　[运动模糊 · Motion blur](atlas-12.md#ko38-21)　·　[对焦跟踪 · Focus tracking](atlas-12.md#ko38-24)

**规格与实测 · Specifications**　[适配性 · Fit](atlas-06.md#ko15-1)　·　[使用说明 · Usage instructions](atlas-06.md#ko15-3)　·　[使用场景 · Use case](atlas-06.md#ko15-4)　·　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[主张佐证 · Claim substantiation](atlas-06.md#ko15-10)　·　[测量误差 · Measurement error](atlas-06.md#ko15-11)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[使用限制 · Use limitations](atlas-06.md#ko15-14)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[统计范围 · Reporting scope](atlas-06.md#ko15-17)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[测试条件 · Test conditions](atlas-06.md#ko15-20)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[证据链 · Evidence trail](atlas-06.md#ko15-27)　·　[最小间隙 · Minimum clearance](atlas-06.md#ko15-28)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[使用前提 · Prerequisite for use](atlas-06.md#ko15-31)

<a id="k16-16"></a>

## 16.16　跨软件资产导出 · Asset interchange

[原课示范 · Original exercise](studio-16.md#t16-16)　·　[本卷目录 · Contents](#toc)

按项目前缀加类别重命名网格

Rename meshes with project prefix and category

**检查材料 · Evidence**　重名资产的来源编号 · source IDs for namesakes

**本题重点 · Key decision**　[命名规范 · Naming convention](atlas-15.md#k16-16)

**同组术语 · Related terms**　[比例基准 · Scale reference](atlas-14.md#k16-01)　·　[布尔运算 · Boolean operation](atlas-14.md#k16-02)　·　[对称雕刻 · Symmetric sculpting](atlas-14.md#k16-03)　·　[模块拼接 · Modular assembly](atlas-14.md#k16-04)　·　[四边面 · Quad face](atlas-14.md#k16-05)　·　[UV 岛 · UV island](atlas-14.md#k16-06)　·　[置换贴图 · Displacement map](atlas-14.md#k16-07)　·　[三点布光 · Three-point lighting](atlas-14.md#k16-08)　·　[权重绘制 · Weight painting](atlas-14.md#k16-09)　·　[缓动曲线 · Easing curve](atlas-14.md#k16-10)　·　[洋葱皮 · Onion skinning](atlas-15.md#k16-11)　·　[跟踪点 · Tracking point](atlas-15.md#k16-12)　·　[碰撞体积 · Collision volume](atlas-15.md#k16-13)　·　[滤波平滑 · Filter smoothing](atlas-15.md#k16-14)　·　[爆炸路径 · Exploded path](atlas-15.md#k16-15)

**术语辨析 · Compare terms**　[参考图 · Reference image](atlas-21.md#kx16-1a)　·　[比例尺 · Scale reference](atlas-21.md#kx16-1b)　·　[硬表面 · Hard surface](atlas-21.md#kx16-2a)　·　[有机形 · Organic form](atlas-21.md#kx16-2b)　·　[倒角 · Bevel](atlas-21.md#kx16-3a)　·　[圆角 · Fillet](atlas-21.md#kx16-3b)　·　[减面 · Decimation](atlas-21.md#kx16-5a)　·　[重拓扑 · Retopology](atlas-21.md#kx16-5b)　·　[UV 展开 · UV unwrap](atlas-21.md#kx16-6a)　·　[贴图烘焙 · Bake](atlas-21.md#kx16-6b)　·　[基于物理的渲染（PBR） · Physically based rendering](atlas-21.md#kx16-7a)　·　[卡通着色 · Toon shading](atlas-21.md#kx16-7b)　·　[主光 · Key light](atlas-22.md#kx16-8a)　·　[补光 · Fill light](atlas-22.md#kx16-8b)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

**复现与验证 · Reproducible tests**　[逻辑错误 · Logic error](atlas-07.md#ko17-3)　·　[实际行为 · Actual behavior](atlas-07.md#ko17-4)　·　[最小可复现示例 · Minimal reproducible example · MRE](atlas-07.md#ko17-6)　·　[输入歧义 · Ambiguous input](atlas-07.md#ko17-7)　·　[输入校验 · Input validation](atlas-07.md#ko17-8)　·　[复现步骤 · Steps to reproduce](atlas-07.md#ko17-10)　·　[假设检验 · Hypothesis testing in debugging](atlas-07.md#ko17-11)　·　[堆栈回溯 · Traceback](atlas-07.md#ko17-12)　·　[快速失败 · Fail fast](atlas-07.md#ko17-16)　·　[不变量 · Invariant](atlas-07.md#ko17-20)　·　[断言 · Assertion](atlas-07.md#ko17-31)　·　[二分定位 · Bisection](atlas-08.md#ko17-63)　·　[差分测试 · Differential testing](atlas-08.md#ko17-64)　·　[最小失败输入 · Minimal failing input](atlas-08.md#ko17-65)　·　[偏一错误 · Off-by-one error](atlas-08.md#ko17-66)　·　[橡皮鸭调试 · Rubber duck debugging](atlas-08.md#ko17-67)　·　[偶发失败 · Flaky test](atlas-08.md#ko17-68)　·　[共享可变状态 · Shared mutable state](atlas-08.md#ko17-69)　·　[测试隔离 · Test isolation](atlas-08.md#ko17-70)　·　[版本锁定 · Version pinning](atlas-08.md#ko17-72)　·　[随机种子 · Random seed](atlas-08.md#ko17-73)　·　[超时 · Timeout](atlas-08.md#ko17-74)　·　[根因分析 · Root cause analysis](atlas-08.md#ko17-75)

<a id="k17-01"></a>

## 17.01　核心玩法与循环 · Core mechanics and loops

[原课示范 · Original exercise](studio-17.md#t17-01)　·　[本卷目录 · Contents](#toc)

列出收集资源、升级装备、挑战副本三步并验证动机闭环

List gather, upgrade, and raid steps then verify the motivation closes the loop

**检查材料 · Evidence**　行动到奖励的等待轮数 · turns from action to reward

**本题重点 · Key decision**　[核心循环 · Core loop](atlas-15.md#k17-01)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**真实需求 · User needs**　[问题访谈 · Problem interview](atlas-05.md#ko13-1)　·　[转换成本 · Switching cost](atlas-05.md#ko13-2)　·　[支付意愿 · Willingness to pay · WTP](atlas-05.md#ko13-3)　·　[招募标准 · Recruitment criteria](atlas-05.md#ko13-4)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[早期采用者 · Early adopter](atlas-06.md#ko13-21)　·　[现有替代方案 · Status quo](atlas-06.md#ko13-22)　·　[待办任务 · Jobs to be done](atlas-06.md#ko13-33)　·　[触发事件 · Trigger event](atlas-06.md#ko13-34)　·　[问题频率 · Problem frequency](atlas-06.md#ko13-35)　·　[痛点强度 · Pain severity](atlas-06.md#ko13-36)　·　[绕行方案 · Workaround](atlas-06.md#ko13-37)　·　[滩头市场 · Beachhead market](atlas-06.md#ko13-38)　·　[使用者与付费者 · User and payer](atlas-06.md#ko13-39)　·　[反向筛选 · Exclusion screening](atlas-06.md#ko13-40)　·　[机会成本 · Opportunity cost](atlas-06.md#ko13-41)　·　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[价格感知 · Price perception](atlas-06.md#ko14-2)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[根因分析 · Root cause analysis](atlas-06.md#ko13-27)

**界面状态 · Interface states**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[过期状态 · Stale state](atlas-07.md#ko16-6)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[响应式更新 · Reactive update](atlas-07.md#ko16-13)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[无障碍访问 · Accessibility](atlas-07.md#ko16-20)　·　[空状态 · Empty state](atlas-07.md#ko16-23)　·　[只读控件 · Read-only control](atlas-07.md#ko16-26)　·　[事件驱动 · Event-driven design](atlas-07.md#ko16-30)　·　[语义化标记 · Semantic HTML](atlas-07.md#ko16-31)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[线框图 · Wireframe](atlas-07.md#ko16-34)　·　[交互原型 · Interactive prototype](atlas-07.md#ko16-35)　·　[可发现性 · Discoverability](atlas-07.md#ko16-36)　·　[焦点管理 · Focus management](atlas-07.md#ko16-37)　·　[焦点指示器 · Focus indicator](atlas-07.md#ko16-38)　·　[可访问名称 · Accessible name](atlas-07.md#ko16-39)　·　[动态播报区 · ARIA live region](atlas-07.md#ko16-40)　·　[内联校验 · Inline validation](atlas-07.md#ko16-41)　·　[乐观更新 · Optimistic update](atlas-07.md#ko16-42)　·　[防抖 · Debounce](atlas-07.md#ko16-43)　·　[节流 · Throttle](atlas-07.md#ko16-44)

<a id="k17-02"></a>

## 17.02　游戏设计文档 · Game design documents

[原课示范 · Original exercise](studio-17.md#t17-02)　·　[本卷目录 · Contents](#toc)

在文档开头写明本作追求紧张抉择而非无脑刷怪

State at the top that this game seeks tense choices not mindless grinding

**检查材料 · Evidence**　新目标对应的胜利条件 · revised win condition

**本题重点 · Key decision**　[设计意图 · Design intent](atlas-15.md#k17-02)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)　·　[线索链 · Clue chain](atlas-15.md#k17-14)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**写作结构 · Writing structure**　[说明文 · Expository writing](atlas-01.md#ko4-1)　·　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[中心论点 · Thesis statement](atlas-01.md#ko4-5)　·　[导语 · Lead · lede](atlas-01.md#ko4-6)　·　[过渡句 · Transition](atlas-01.md#ko4-7)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[反向提纲 · Reverse outline](atlas-01.md#ko4-10)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[价值主张 · Value proposition](atlas-01.md#ko4-12)　·　[删冗 · Trimming redundancy](atlas-01.md#ko4-13)　·　[倒金字塔 · Inverted pyramid](atlas-01.md#ko4-14)　·　[标题准确性 · Headline accuracy](atlas-02.md#ko4-18)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[主题句 · Topic sentence](atlas-02.md#ko4-24)　·　[首尾呼应 · Circular structure](atlas-02.md#ko4-27)　·　[平行结构 · Parallelism](atlas-02.md#ko4-31)　·　[小标题 · Subheading](atlas-02.md#ko4-32)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

<a id="k17-03"></a>

## 17.03　纸面原型与试玩 · Paper prototypes and playtests

[原课示范 · Original exercise](studio-17.md#t17-03)　·　[本卷目录 · Contents](#toc)

请三位新手各玩十分钟并记录每次停顿原因

Ask three novices to play ten minutes and note every pause cause

**检查材料 · Evidence**　首轮首次停顿位置 · first unaided hesitation

**本题重点 · Key decision**　[可玩性测试 · Playtest](atlas-15.md#k17-03)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[净重 · Net weight](atlas-09.md#ko20-13)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

**访谈技巧 · Interviewing**　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[筛选题 · Screener question](atlas-06.md#ko14-4)　·　[知情同意 · Informed consent](atlas-06.md#ko14-5)　·　[记忆线索 · Recall cue](atlas-06.md#ko14-6)　·　[诱导性问题 · Leading question](atlas-06.md#ko14-7)　·　[跳题逻辑 · Skip logic](atlas-06.md#ko14-8)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[中性追问 · Neutral probe](atlas-06.md#ko14-14)　·　[复合问题 · Double-barreled question](atlas-06.md#ko14-15)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[参与者说明 · Participant information](atlas-06.md#ko14-22)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[社会赞许偏差 · Social desirability bias](atlas-06.md#ko14-24)　·　[追问 · Probe](atlas-06.md#ko14-25)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[访谈提纲 · Discussion guide](atlas-06.md#ko14-28)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[破冰题 · Warm-up question](atlas-06.md#ko14-42)　·　[漏斗式提问 · Funneling](atlas-06.md#ko14-43)　·　[镜像追问 · Mirroring](atlas-06.md#ko14-44)　·　[阶梯追问 · Laddering](atlas-06.md#ko14-45)　·　[沉默探问 · Silent probe](atlas-06.md#ko14-46)　·　[对比提问 · Contrast question](atlas-06.md#ko14-47)　·　[澄清探问 · Clarification probe](atlas-06.md#ko14-48)　·　[关键时间线 · Event timeline](atlas-06.md#ko14-49)　·　[假设性提问 · Hypothetical question](atlas-06.md#ko14-50)　·　[双重否定 · Double negative](atlas-06.md#ko14-51)　·　[流失访谈 · Churn interview](atlas-06.md#ko14-3)

<a id="k17-04"></a>

## 17.04　关卡地图与难度曲线 · Levels and difficulty curves

[原课示范 · Original exercise](studio-17.md#t17-04)　·　[本卷目录 · Contents](#toc)

画出每关的尝试次数，在突增点回看试玩记录

Plot attempts per level and review playtest notes at sudden jumps

**检查材料 · Evidence**　首次遇见机制时的已有技能 · skills available at introduction

**本题重点 · Key decision**　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)　·　[线索链 · Clue chain](atlas-15.md#k17-14)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**学习任务设计 · Learning design**　[独立表现 · Independent performance](atlas-04.md#ko11-1)　·　[分解练习 · Part practice](atlas-04.md#ko11-2)　·　[模拟考核 · Mock assessment](atlas-04.md#ko11-3)　·　[学习成果 · Learning outcome](atlas-04.md#ko11-4)　·　[诊断性评价 · Diagnostic assessment](atlas-04.md#ko11-5)　·　[先备技能 · Prerequisite skill](atlas-04.md#ko11-6)　·　[刻意练习 · Deliberate practice](atlas-04.md#ko11-7)　·　[形成性反馈 · Formative feedback](atlas-04.md#ko11-8)　·　[间隔练习 · Spaced practice](atlas-04.md#ko11-9)　·　[任务分析 · Task analysis](atlas-04.md#ko11-11)　·　[单项练习 · Practice item](atlas-05.md#ko11-14)　·　[补救教学 · Remedial instruction](atlas-05.md#ko11-16)　·　[支架渐撤 · Scaffold fading](atlas-05.md#ko11-18)　·　[错误分析 · Error analysis](atlas-05.md#ko11-19)　·　[迁移测验 · Transfer test](atlas-05.md#ko11-20)　·　[达标标准 · Mastery criterion](atlas-05.md#ko11-21)　·　[起点水平 · Baseline performance](atlas-05.md#ko11-22)　·　[技能层级 · Skill hierarchy](atlas-05.md#ko11-23)　·　[评分量规 · Rubric](atlas-05.md#ko11-27)　·　[示范例题 · Worked example](atlas-05.md#ko11-28)　·　[交错练习 · Interleaving](atlas-05.md#ko11-29)　·　[自我解释 · Self-explanation](atlas-05.md#ko11-30)　·　[认知负荷 · Cognitive load](atlas-05.md#ko11-31)　·　[掌握学习 · Mastery learning](atlas-05.md#ko11-32)　·　[任务链 · Task chain](atlas-05.md#ko11-33)　·　[示范教学 · Modeling](atlas-05.md#ko11-35)　·　[出声思考 · Think-aloud](atlas-05.md#ko11-36)　·　[认知学徒制 · Cognitive apprenticeship](atlas-05.md#ko11-37)　·　[分块 · Chunking](atlas-05.md#ko11-38)　·　[整体练习 · Whole practice](atlas-05.md#ko11-39)　·　[集中练习 · Massed practice](atlas-05.md#ko11-40)　·　[变式练习 · Variable practice](atlas-05.md#ko11-41)　·　[过度学习 · Overlearning](atlas-05.md#ko11-42)　·　[行为塑造 · Shaping](atlas-05.md#ko11-34)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**漏斗与留存 · Funnels and retention**　[转化漏斗 · Conversion funnel](atlas-05.md#ko13-8)　·　[流失分析 · Drop-off analysis](atlas-05.md#ko13-10)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[履约率 · Fulfillment rate](atlas-05.md#ko13-13)　·　[分析单位 · Unit of analysis](atlas-05.md#ko13-15)　·　[留存率 · Retention rate](atlas-05.md#ko13-16)　·　[未应答 · Nonresponse](atlas-05.md#ko13-17)　·　[分母 · Denominator](atlas-05.md#ko13-18)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[激活事件 · Activation event](atlas-06.md#ko13-29)　·　[同期群 · Cohort](atlas-06.md#ko13-30)　·　[单位服务成本 · Cost per service](atlas-06.md#ko13-32)　·　[曝光转化率 · Exposure conversion](atlas-06.md#ko13-51)　·　[到场率 · Show rate](atlas-06.md#ko13-52)　·　[爽约率 · No-show rate](atlas-06.md#ko13-53)　·　[端到端转化率 · End-to-end conversion](atlas-06.md#ko13-55)　·　[复用率 · Repeat usage rate](atlas-06.md#ko13-56)　·　[流失人数 · Drop-off count](atlas-06.md#ko13-57)　·　[转化瓶颈 · Conversion bottleneck](atlas-06.md#ko13-58)　·　[新奇效应 · Novelty effect](atlas-06.md#ko13-59)　·　[最小可检测效应 · Minimum detectable effect](atlas-06.md#ko13-60)

<a id="k17-05"></a>

## 17.05　数值平衡与经济系统 · Balance and economies

[原课示范 · Original exercise](studio-17.md#t17-05)　·　[本卷目录 · Contents](#toc)

统计每周金币流入流出并调整商店售价

Track weekly gold inflow and outflow then adjust shop prices

**检查材料 · Evidence**　每轮资源净增量 · net resources per turn

**本题重点 · Key decision**　[经济通胀 · Economy inflation](atlas-15.md#k17-05)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**计算与推理 · Quantitative reasoning**　[连续折扣 · Successive discounts](atlas-04.md#ko10-1)　·　[等效折扣 · Equivalent discount](atlas-04.md#ko10-2)　·　[差额 · Shortfall](atlas-04.md#ko10-3)　·　[均分模型 · Equal sharing model](atlas-04.md#ko10-4)　·　[加权算术平均数 · Weighted arithmetic mean](atlas-04.md#ko10-5)　·　[等权平均 · Unweighted mean](atlas-04.md#ko10-6)　·　[敏感性分析 · Sensitivity analysis](atlas-04.md#ko10-7)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[顺序统计量 · Order statistic](atlas-04.md#ko10-14)　·　[偶数样本中位数 · Even-sample median](atlas-04.md#ko10-15)　·　[超阈值计数 · Exceedance count](atlas-04.md#ko10-16)　·　[增长率 · Growth rate](atlas-04.md#ko10-18)　·　[降幅 · Percentage decrease](atlas-04.md#ko10-19)　·　[累计变化率 · Cumulative change](atlas-04.md#ko10-20)　·　[算术平均数 · Arithmetic mean](atlas-04.md#ko10-21)　·　[总和 · Sum](atlas-04.md#ko10-22)　·　[中位数 · Median](atlas-04.md#ko10-23)　·　[自变量 · Independent variable](atlas-04.md#ko10-59)　·　[常数项 · Constant term](atlas-04.md#ko10-60)　·　[斜率 · Slope](atlas-04.md#ko10-61)　·　[定义域 · Domain](atlas-04.md#ko10-62)　·　[值域 · Range of a function](atlas-04.md#ko10-63)　·　[正比例 · Direct proportion](atlas-04.md#ko10-64)　·　[量纲分析 · Dimensional analysis](atlas-04.md#ko10-65)　·　[离散变量 · Discrete variable](atlas-04.md#ko10-66)　·　[逆向求解 · Inverse problem](atlas-04.md#ko10-67)

**分布与统计量 · Descriptive statistics**　[离群值 · Outlier](atlas-04.md#ko10-24)　·　[样本量 · Sample size](atlas-04.md#ko10-25)　·　[分位数 · Quantile](atlas-04.md#ko10-26)　·　[众数 · Mode](atlas-04.md#ko10-27)　·　[极差 · Range](atlas-04.md#ko10-28)　·　[四分位距 · Interquartile range](atlas-04.md#ko10-29)　·　[总体方差 · Population variance](atlas-04.md#ko10-30)　·　[经验累积分布 · Empirical cumulative distribution](atlas-04.md#ko10-31)　·　[截尾均值 · Trimmed mean](atlas-04.md#ko10-32)　·　[描述性统计 · Descriptive statistics](atlas-05.md#ko12-1)　·　[均值差 · Mean difference](atlas-05.md#ko12-7)　·　[标准差 · Standard deviation · SD](atlas-05.md#ko12-14)　·　[置信区间 · Confidence interval](atlas-05.md#ko12-24)　·　[中间秩次 · Central ranks](atlas-04.md#ko10-17)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

<a id="k17-06"></a>

## 17.06　战斗与技能系统 · Combat and abilities

[原课示范 · Original exercise](studio-17.md#t17-06)　·　[本卷目录 · Contents](#toc)

把大招冷却设为八秒并显示倒计时

Set the ultimate cooldown to eight seconds and show a countdown

**检查材料 · Evidence**　同一时间窗内可用次数 · uses within a fixed window

**本题重点 · Key decision**　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**数据结构 · Data structures**　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[本地持久化 · Local persistence](atlas-07.md#ko16-15)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[内存状态 · In-memory state](atlas-07.md#ko16-25)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[数组 · Array](atlas-07.md#ko16-47)　·　[对象 · Object](atlas-07.md#ko16-48)　·　[映射表 · Map](atlas-07.md#ko16-49)　·　[集合 · Set](atlas-07.md#ko16-50)　·　[不可变更新 · Immutable update](atlas-07.md#ko16-51)　·　[派生状态 · Derived state](atlas-07.md#ko16-52)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

<a id="k17-07"></a>

## 17.07　分支剧情与任务设计 · Branching quests

[原课示范 · Original exercise](studio-17.md#t17-07)　·　[本卷目录 · Contents](#toc)

在选项后标注该决定关闭哪条支线

Tag each option with which side quest it closes

**检查材料 · Evidence**　分支汇合前保留的差异 · consequences before convergence

**本题重点 · Key decision**　[分支后果 · Branch consequence](atlas-15.md#k17-07)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)　·　[线索链 · Clue chain](atlas-15.md#k17-14)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**小说叙述 · Fiction techniques**　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[第一人称 · First person](atlas-02.md#ko4-46)　·　[第三人称限知 · Third-person limited](atlas-02.md#ko4-47)　·　[全知视角 · Omniscient narration](atlas-02.md#ko4-48)　·　[不可靠叙述者 · Unreliable narrator](atlas-02.md#ko4-49)　·　[倒叙 · Flashback](atlas-02.md#ko4-50)　·　[预叙 · Flashforward](atlas-02.md#ko4-51)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[戏剧反讽 · Dramatic irony](atlas-02.md#ko4-53)　·　[场景 · Scene](atlas-02.md#ko4-54)　·　[叙事概述 · Narrative summary](atlas-02.md#ko4-55)　·　[潜台词 · Subtext](atlas-02.md#ko4-56)　·　[母题 · Motif](atlas-02.md#ko4-57)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)

**节奏与冲突 · Dramatic beats**　[冷开场 · Cold open](atlas-02.md#ko6-4)　·　[节拍表 · Beat sheet](atlas-02.md#ko6-5)　·　[无缝循环 · Seamless loop](atlas-02.md#ko6-18)　·　[视觉叙事 · Visual storytelling](atlas-02.md#ko6-19)　·　[开场钩子 · Hook](atlas-02.md#ko6-21)　·　[动作节拍 · Action beat](atlas-02.md#ko6-22)　·　[分镜图 · Storyboard](atlas-02.md#ko6-27)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k17-08"></a>

## 17.08　非玩家角色行为 · NPC behavior

[原课示范 · Original exercise](studio-17.md#t17-08)　·　[本卷目录 · Contents](#toc)

为守卫添加巡逻、警戒、追击三个子节点

Add patrol, alert, and chase child nodes to the guard

**检查材料 · Evidence**　冲突条件的执行顺序 · priority under simultaneous conditions

**本题重点 · Key decision**　[行为树 · Behavior tree](atlas-15.md#k17-08)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)　·　[线索链 · Clue chain](atlas-15.md#k17-14)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[精灵帧 · Sprite frame](atlas-15.md#k17-10)　·　[碰撞体 · Collider](atlas-15.md#k17-11)　·　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**数据结构 · Data structures**　[类型转换 · Type conversion](atlas-07.md#ko16-3)　·　[本地持久化 · Local persistence](atlas-07.md#ko16-15)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[内存状态 · In-memory state](atlas-07.md#ko16-25)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[数据模型 · Data model](atlas-07.md#ko16-45)　·　[唯一标识符 · Unique identifier](atlas-07.md#ko16-46)　·　[数组 · Array](atlas-07.md#ko16-47)　·　[对象 · Object](atlas-07.md#ko16-48)　·　[映射表 · Map](atlas-07.md#ko16-49)　·　[集合 · Set](atlas-07.md#ko16-50)　·　[不可变更新 · Immutable update](atlas-07.md#ko16-51)　·　[派生状态 · Derived state](atlas-07.md#ko16-52)　·　[序列化 · Serialization](atlas-07.md#ko16-53)　·　[反序列化 · Deserialization](atlas-07.md#ko16-54)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)

**事件与并发 · Events and concurrency**　[过期状态 · Stale state](atlas-07.md#ko16-6)　·　[响应式更新 · Reactive update](atlas-07.md#ko16-13)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[事件驱动 · Event-driven design](atlas-07.md#ko16-30)　·　[乐观更新 · Optimistic update](atlas-07.md#ko16-42)　·　[防抖 · Debounce](atlas-07.md#ko16-43)　·　[节流 · Throttle](atlas-07.md#ko16-44)　·　[事件冒泡 · Event bubbling](atlas-07.md#ko16-55)　·　[事件委托 · Event delegation](atlas-07.md#ko16-56)　·　[闭包 · Closure](atlas-07.md#ko16-57)　·　[文档对象模型 · DOM](atlas-07.md#ko16-58)　·　[异步任务 · Async task](atlas-07.md#ko16-59)　·　[异步结果对象 · Promise](atlas-07.md#ko16-60)　·　[异步等待 · Async/await](atlas-07.md#ko16-61)　·　[竞态条件 · Race condition](atlas-07.md#ko16-62)　·　[请求序号 · Request sequence number](atlas-07.md#ko16-63)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[轮询分配 · Round-robin assignment](atlas-07.md#ko16-7)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

<a id="k17-09"></a>

## 17.09　游戏界面与新手引导 · Game UI and onboarding

[原课示范 · Original exercise](studio-17.md#t17-09)　·　[本卷目录 · Contents](#toc)

用第一个敌人演示移动、攻击、闪避

Use the first enemy to demonstrate move, attack, and dodge

**检查材料 · Evidence**　跳过引导后的首次误操作 · first error without tutorial

**本题重点 · Key decision**　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[精灵帧 · Sprite frame](atlas-15.md#k17-10)　·　[碰撞体 · Collider](atlas-15.md#k17-11)　·　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**界面状态 · Interface states**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[过期状态 · Stale state](atlas-07.md#ko16-6)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[响应式更新 · Reactive update](atlas-07.md#ko16-13)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[无障碍访问 · Accessibility](atlas-07.md#ko16-20)　·　[空状态 · Empty state](atlas-07.md#ko16-23)　·　[只读控件 · Read-only control](atlas-07.md#ko16-26)　·　[事件驱动 · Event-driven design](atlas-07.md#ko16-30)　·　[语义化标记 · Semantic HTML](atlas-07.md#ko16-31)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[线框图 · Wireframe](atlas-07.md#ko16-34)　·　[交互原型 · Interactive prototype](atlas-07.md#ko16-35)　·　[可发现性 · Discoverability](atlas-07.md#ko16-36)　·　[焦点管理 · Focus management](atlas-07.md#ko16-37)　·　[焦点指示器 · Focus indicator](atlas-07.md#ko16-38)　·　[可访问名称 · Accessible name](atlas-07.md#ko16-39)　·　[动态播报区 · ARIA live region](atlas-07.md#ko16-40)　·　[内联校验 · Inline validation](atlas-07.md#ko16-41)　·　[乐观更新 · Optimistic update](atlas-07.md#ko16-42)　·　[防抖 · Debounce](atlas-07.md#ko16-43)　·　[节流 · Throttle](atlas-07.md#ko16-44)

**无障碍体验 · Accessibility**　[替代文本 · Alt text](atlas-02.md#ko5-30)　·　[远距可读性 · Distance legibility](atlas-01.md#ko2-1)　·　[明度对比 · Luminance contrast](atlas-01.md#ko2-8)　·　[对比度 · Contrast ratio](atlas-01.md#ko2-25)　·　[焦点顺序 · Focus order](atlas-04.md#ko8-57)　·　[阅读顺序 · Reading order](atlas-04.md#ko8-58)　·　[冗余编码 · Redundant encoding](atlas-04.md#ko8-59)　·　[导视测试 · Wayfinding test](atlas-01.md#ko2-20)

**学习任务设计 · Learning design**　[独立表现 · Independent performance](atlas-04.md#ko11-1)　·　[分解练习 · Part practice](atlas-04.md#ko11-2)　·　[模拟考核 · Mock assessment](atlas-04.md#ko11-3)　·　[学习成果 · Learning outcome](atlas-04.md#ko11-4)　·　[诊断性评价 · Diagnostic assessment](atlas-04.md#ko11-5)　·　[先备技能 · Prerequisite skill](atlas-04.md#ko11-6)　·　[刻意练习 · Deliberate practice](atlas-04.md#ko11-7)　·　[形成性反馈 · Formative feedback](atlas-04.md#ko11-8)　·　[间隔练习 · Spaced practice](atlas-04.md#ko11-9)　·　[任务分析 · Task analysis](atlas-04.md#ko11-11)　·　[单项练习 · Practice item](atlas-05.md#ko11-14)　·　[补救教学 · Remedial instruction](atlas-05.md#ko11-16)　·　[支架渐撤 · Scaffold fading](atlas-05.md#ko11-18)　·　[错误分析 · Error analysis](atlas-05.md#ko11-19)　·　[迁移测验 · Transfer test](atlas-05.md#ko11-20)　·　[达标标准 · Mastery criterion](atlas-05.md#ko11-21)　·　[起点水平 · Baseline performance](atlas-05.md#ko11-22)　·　[技能层级 · Skill hierarchy](atlas-05.md#ko11-23)　·　[评分量规 · Rubric](atlas-05.md#ko11-27)　·　[示范例题 · Worked example](atlas-05.md#ko11-28)　·　[交错练习 · Interleaving](atlas-05.md#ko11-29)　·　[自我解释 · Self-explanation](atlas-05.md#ko11-30)　·　[认知负荷 · Cognitive load](atlas-05.md#ko11-31)　·　[掌握学习 · Mastery learning](atlas-05.md#ko11-32)　·　[任务链 · Task chain](atlas-05.md#ko11-33)　·　[示范教学 · Modeling](atlas-05.md#ko11-35)　·　[出声思考 · Think-aloud](atlas-05.md#ko11-36)　·　[认知学徒制 · Cognitive apprenticeship](atlas-05.md#ko11-37)　·　[分块 · Chunking](atlas-05.md#ko11-38)　·　[整体练习 · Whole practice](atlas-05.md#ko11-39)　·　[集中练习 · Massed practice](atlas-05.md#ko11-40)　·　[变式练习 · Variable practice](atlas-05.md#ko11-41)　·　[过度学习 · Overlearning](atlas-05.md#ko11-42)　·　[行为塑造 · Shaping](atlas-05.md#ko11-34)

<a id="k17-10"></a>

## 17.10　像素画与精灵图集 · Pixel art and sprite sheets

[原课示范 · Original exercise](studio-17.md#t17-10)　·　[本卷目录 · Contents](#toc)

把奔跑动画拆成八帧并保持脚底对齐

Split the run cycle into eight frames and align the feet

**检查材料 · Evidence**　循环接缝重复帧数 · duplicate frames at loop boundary

**本题重点 · Key decision**　[精灵帧 · Sprite frame](atlas-15.md#k17-10)

**同组术语 · Related terms**　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[碰撞体 · Collider](atlas-15.md#k17-11)　·　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**矢量与图形 · Vector artwork**　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[共用轮廓 · Shared contour](atlas-01.md#ko3-5)　·　[负形 · Negative space](atlas-01.md#ko3-6)　·　[视觉居中 · Optical centering](atlas-01.md#ko3-7)　·　[轮廓简化 · Silhouette simplification](atlas-01.md#ko3-11)　·　[图底关系 · Figure–ground relationship](atlas-01.md#ko3-13)　·　[遮罩 · Mask](atlas-01.md#ko3-15)　·　[字偶距 · Kerning](atlas-01.md#ko3-24)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[视觉补偿 · Optical correction](atlas-01.md#ko3-28)　·　[内白 · Counter](atlas-01.md#ko3-29)　·　[布尔运算 · Boolean operations](atlas-01.md#ko3-30)　·　[贝塞尔曲线 · Bézier curve](atlas-01.md#ko3-31)　·　[像素对齐 · Pixel alignment](atlas-01.md#ko3-32)　·　[平滑点 · Smooth point](atlas-01.md#ko3-43)　·　[角点 · Corner point](atlas-01.md#ko3-44)　·　[开放路径 · Open path](atlas-01.md#ko3-45)　·　[闭合路径 · Closed path](atlas-01.md#ko3-46)　·　[复合路径 · Compound path](atlas-01.md#ko3-47)　·　[描边对齐 · Stroke alignment](atlas-01.md#ko3-48)　·　[端帽 · Line cap](atlas-01.md#ko3-49)　·　[斜接 · Miter join](atlas-01.md#ko3-50)　·　[扩展描边 · Outline stroke](atlas-01.md#ko3-51)　·　[衬线 · Serif](atlas-01.md#ko3-52)　·　[字腔开口 · Aperture](atlas-01.md#ko3-53)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)

**媒介与笔触 · Media and marks**　[透明水彩 · Transparent watercolor](atlas-10.md#ko23-1)　·　[油画 · Oil painting](atlas-10.md#ko23-2)　·　[水粉 · Gouache](atlas-10.md#ko23-3)　·　[彩色铅笔 · Colored pencil](atlas-10.md#ko23-4)　·　[炭笔素描 · Charcoal drawing](atlas-10.md#ko23-5)　·　[木刻凸版 · Woodcut](atlas-10.md#ko23-6)　·　[数字绘画 · Digital painting](atlas-10.md#ko23-7)　·　[显性笔触 · Visible brushwork](atlas-10.md#ko23-8)　·　[纸纹 · Paper grain](atlas-10.md#ko23-9)　·　[钢笔淡彩 · Pen and wash](atlas-10.md#ko23-10)　·　[水墨渲染 · Ink wash](atlas-10.md#ko23-11)　·　[逐帧手绘 · Hand-drawn animation](atlas-10.md#ko23-13)　·　[网点 · Halftone](atlas-10.md#ko23-14)　·　[像素艺术 · Pixel art](atlas-10.md#ko23-15)　·　[剪纸拼贴 · Cut-paper collage](atlas-10.md#ko23-16)　·　[黏土定格 · Clay animation](atlas-10.md#ko23-17)　·　[微缩布景 · Miniature set](atlas-10.md#ko23-18)　·　[基于物理的渲染 · Physically based rendering · PBR](atlas-10.md#ko23-19)　·　[湿画法 · Wet-on-wet](atlas-10.md#ko23-20)　·　[干笔 · Drybrush](atlas-10.md#ko23-21)　·　[厚涂 · Impasto](atlas-10.md#ko23-22)　·　[罩染 · Glazing](atlas-10.md#ko23-23)　·　[排线 · Hatching](atlas-10.md#ko23-24)　·　[交叉排线 · Cross-hatching](atlas-10.md#ko23-25)　·　[留白液 · Masking fluid](atlas-10.md#ko23-26)　·　[晕涂法 · Sfumato](atlas-10.md#ko23-27)　·　[刮刀画 · Palette knife painting](atlas-10.md#ko23-28)　·　[单版画 · Monotype](atlas-10.md#ko23-29)　·　[丝网印刷 · Screen printing](atlas-10.md#ko23-30)　·　[白描 · Baimiao line drawing](atlas-10.md#ko23-31)

<a id="k17-11"></a>

## 17.11　游戏引擎场景与交互 · Engine scenes and interactions

[原课示范 · Original exercise](studio-17.md#t17-11)　·　[本卷目录 · Contents](#toc)

给门框设置触发器使玩家进入时开门

Place a trigger on the door frame so entry opens it

**检查材料 · Evidence**　图形外缘的未响应区 · unresponsive visible edge

**本题重点 · Key decision**　[碰撞体 · Collider](atlas-15.md#k17-11)

**同组术语 · Related terms**　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[精灵帧 · Sprite frame](atlas-15.md#k17-10)　·　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**界面状态 · Interface states**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[过期状态 · Stale state](atlas-07.md#ko16-6)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[响应式更新 · Reactive update](atlas-07.md#ko16-13)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[无障碍访问 · Accessibility](atlas-07.md#ko16-20)　·　[空状态 · Empty state](atlas-07.md#ko16-23)　·　[只读控件 · Read-only control](atlas-07.md#ko16-26)　·　[事件驱动 · Event-driven design](atlas-07.md#ko16-30)　·　[语义化标记 · Semantic HTML](atlas-07.md#ko16-31)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[线框图 · Wireframe](atlas-07.md#ko16-34)　·　[交互原型 · Interactive prototype](atlas-07.md#ko16-35)　·　[可发现性 · Discoverability](atlas-07.md#ko16-36)　·　[焦点管理 · Focus management](atlas-07.md#ko16-37)　·　[焦点指示器 · Focus indicator](atlas-07.md#ko16-38)　·　[可访问名称 · Accessible name](atlas-07.md#ko16-39)　·　[动态播报区 · ARIA live region](atlas-07.md#ko16-40)　·　[内联校验 · Inline validation](atlas-07.md#ko16-41)　·　[乐观更新 · Optimistic update](atlas-07.md#ko16-42)　·　[防抖 · Debounce](atlas-07.md#ko16-43)　·　[节流 · Throttle](atlas-07.md#ko16-44)

**事件与并发 · Events and concurrency**　[幂等性 · Idempotence](atlas-07.md#ko16-29)　·　[事件冒泡 · Event bubbling](atlas-07.md#ko16-55)　·　[事件委托 · Event delegation](atlas-07.md#ko16-56)　·　[闭包 · Closure](atlas-07.md#ko16-57)　·　[文档对象模型 · DOM](atlas-07.md#ko16-58)　·　[异步任务 · Async task](atlas-07.md#ko16-59)　·　[异步结果对象 · Promise](atlas-07.md#ko16-60)　·　[异步等待 · Async/await](atlas-07.md#ko16-61)　·　[竞态条件 · Race condition](atlas-07.md#ko16-62)　·　[请求序号 · Request sequence number](atlas-07.md#ko16-63)　·　[状态机 · State machine](atlas-07.md#ko16-64)　·　[异常传播 · Error propagation](atlas-07.md#ko16-65)　·　[轮询分配 · Round-robin assignment](atlas-07.md#ko16-7)

**工程交付 · Software delivery**　[纵向切片 · Vertical slice](atlas-07.md#ko16-4)　·　[验收测试 · Acceptance testing](atlas-07.md#ko16-10)　·　[范围裁剪 · Scope reduction](atlas-07.md#ko16-11)　·　[边界值分析 · Boundary value analysis](atlas-07.md#ko16-18)　·　[最小可行产品 · Minimum viable product · MVP](atlas-07.md#ko16-21)　·　[测试用例 · Test case](atlas-07.md#ko16-27)　·　[纯函数 · Pure function](atlas-07.md#ko16-28)　·　[时间复杂度 · Time complexity](atlas-07.md#ko16-32)　·　[单元测试 · Unit test](atlas-07.md#ko16-66)　·　[集成测试 · Integration test](atlas-07.md#ko16-67)　·　[端到端测试 · End-to-end test](atlas-07.md#ko16-68)　·　[测试替身 · Test double](atlas-07.md#ko16-69)　·　[依赖注入 · Dependency injection](atlas-07.md#ko16-70)　·　[重构 · Refactoring](atlas-07.md#ko16-71)　·　[空间复杂度 · Space complexity](atlas-07.md#ko16-72)　·　[回归测试 · Regression testing](atlas-07.md#ko17-9)　·　[测试夹具 · Test fixture](atlas-07.md#ko17-26)　·　[回滚 · Rollback](atlas-07.md#ko17-27)　·　[前置条件 · Precondition](atlas-07.md#ko17-28)　·　[清理阶段 · Teardown](atlas-08.md#ko17-71)　·　[取余 · Remainder](atlas-07.md#ko16-24)

<a id="k17-12"></a>

## 17.12　桌游与卡牌规则 · Board and card games

[原课示范 · Original exercise](studio-17.md#t17-12)　·　[本卷目录 · Contents](#toc)

把先攻值写入计分板并在每轮更新

Write initiative onto the scoreboard and update each round

**检查材料 · Evidence**　同速时的判定规则 · tie-break rule

**本题重点 · Key decision**　[回合顺序 · Turn order](atlas-15.md#k17-12)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)　·　[线索链 · Clue chain](atlas-15.md#k17-14)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**概率与不确定性 · Probability**　[样本空间 · Sample space](atlas-04.md#ko10-47)　·　[事件 · Event](atlas-04.md#ko10-48)　·　[互斥事件 · Mutually exclusive events](atlas-04.md#ko10-49)　·　[独立事件 · Independent events](atlas-04.md#ko10-50)　·　[条件概率 · Conditional probability](atlas-04.md#ko10-51)　·　[联合概率 · Joint probability](atlas-04.md#ko10-52)　·　[边缘概率 · Marginal probability](atlas-04.md#ko10-53)　·　[全概率公式 · Law of total probability](atlas-04.md#ko10-54)　·　[贝叶斯公式 · Bayes’ rule](atlas-04.md#ko10-55)　·　[随机变量 · Random variable](atlas-04.md#ko10-56)　·　[期望值 · Expected value](atlas-04.md#ko10-57)　·　[补事件 · Complementary event](atlas-04.md#ko10-58)　·　[混杂 · Confounding](atlas-05.md#ko12-8)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[置信区间 · Confidence interval](atlas-05.md#ko12-24)　·　[选择偏差 · Selection bias](atlas-05.md#ko12-25)

<a id="k17-13"></a>

## 17.13　跑团模组与主持 · Tabletop role-playing sessions

[原课示范 · Original exercise](studio-17.md#t17-13)　·　[本卷目录 · Contents](#toc)

在废墟里留一封提到失踪矿工的信

Leave a letter in the ruins mentioning a missing miner

**检查材料 · Evidence**　观众可辨的首个目标 · first discernible goal

**本题重点 · Key decision**　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[线索链 · Clue chain](atlas-15.md#k17-14)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**小说叙述 · Fiction techniques**　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[第一人称 · First person](atlas-02.md#ko4-46)　·　[第三人称限知 · Third-person limited](atlas-02.md#ko4-47)　·　[全知视角 · Omniscient narration](atlas-02.md#ko4-48)　·　[不可靠叙述者 · Unreliable narrator](atlas-02.md#ko4-49)　·　[倒叙 · Flashback](atlas-02.md#ko4-50)　·　[预叙 · Flashforward](atlas-02.md#ko4-51)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[戏剧反讽 · Dramatic irony](atlas-02.md#ko4-53)　·　[场景 · Scene](atlas-02.md#ko4-54)　·　[叙事概述 · Narrative summary](atlas-02.md#ko4-55)　·　[潜台词 · Subtext](atlas-02.md#ko4-56)　·　[母题 · Motif](atlas-02.md#ko4-57)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)

**访谈技巧 · Interviewing**　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[筛选题 · Screener question](atlas-06.md#ko14-4)　·　[知情同意 · Informed consent](atlas-06.md#ko14-5)　·　[记忆线索 · Recall cue](atlas-06.md#ko14-6)　·　[诱导性问题 · Leading question](atlas-06.md#ko14-7)　·　[跳题逻辑 · Skip logic](atlas-06.md#ko14-8)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[中性追问 · Neutral probe](atlas-06.md#ko14-14)　·　[复合问题 · Double-barreled question](atlas-06.md#ko14-15)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[参与者说明 · Participant information](atlas-06.md#ko14-22)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[社会赞许偏差 · Social desirability bias](atlas-06.md#ko14-24)　·　[追问 · Probe](atlas-06.md#ko14-25)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[访谈提纲 · Discussion guide](atlas-06.md#ko14-28)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[破冰题 · Warm-up question](atlas-06.md#ko14-42)　·　[漏斗式提问 · Funneling](atlas-06.md#ko14-43)　·　[镜像追问 · Mirroring](atlas-06.md#ko14-44)　·　[阶梯追问 · Laddering](atlas-06.md#ko14-45)　·　[沉默探问 · Silent probe](atlas-06.md#ko14-46)　·　[对比提问 · Contrast question](atlas-06.md#ko14-47)　·　[澄清探问 · Clarification probe](atlas-06.md#ko14-48)　·　[关键时间线 · Event timeline](atlas-06.md#ko14-49)　·　[假设性提问 · Hypothetical question](atlas-06.md#ko14-50)　·　[双重否定 · Double negative](atlas-06.md#ko14-51)　·　[流失访谈 · Churn interview](atlas-06.md#ko14-3)

**节奏与冲突 · Dramatic beats**　[冷开场 · Cold open](atlas-02.md#ko6-4)　·　[节拍表 · Beat sheet](atlas-02.md#ko6-5)　·　[无缝循环 · Seamless loop](atlas-02.md#ko6-18)　·　[视觉叙事 · Visual storytelling](atlas-02.md#ko6-19)　·　[开场钩子 · Hook](atlas-02.md#ko6-21)　·　[动作节拍 · Action beat](atlas-02.md#ko6-22)　·　[分镜图 · Storyboard](atlas-02.md#ko6-27)

<a id="k17-14"></a>

## 17.14　解谜与密室体验 · Puzzles and escape rooms

[原课示范 · Original exercise](studio-17.md#t17-14)　·　[本卷目录 · Contents](#toc)

把钥匙位置藏在密码解出的抽屉里

Hide the key in the drawer opened by the solved code

**检查材料 · Evidence**　漏线索后仍可到达的路径 · remaining solvable path

**本题重点 · Key decision**　[线索链 · Clue chain](atlas-15.md#k17-14)

**同组术语 · Related terms**　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[分支后果 · Branch consequence](atlas-15.md#k17-07)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[回合顺序 · Turn order](atlas-15.md#k17-12)　·　[叙事钩子 · Narrative hook](atlas-15.md#k17-13)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**概念与边界 · Concepts and logic**　[空集 · Empty set](atlas-04.md#ko10-8)　·　[范围检验 · Range check](atlas-04.md#ko10-9)　·　[知识迁移 · Transfer of learning](atlas-04.md#ko10-10)　·　[置换不变性 · Permutation invariance](atlas-04.md#ko10-11)　·　[平移等变性 · Translation equivariance](atlas-04.md#ko10-12)　·　[反例法 · Disproof by counterexample](atlas-04.md#ko10-13)　·　[内涵 · Intension](atlas-04.md#ko10-33)　·　[外延 · Extension](atlas-04.md#ko10-34)　·　[上位概念 · Superordinate concept](atlas-04.md#ko10-35)　·　[种差 · Differentia](atlas-04.md#ko10-36)　·　[必要条件 · Necessary condition](atlas-04.md#ko10-37)　·　[充分条件 · Sufficient condition](atlas-04.md#ko10-38)　·　[充要条件 · Necessary and sufficient condition](atlas-04.md#ko10-39)　·　[全称命题 · Universal statement](atlas-04.md#ko10-40)　·　[存在命题 · Existential statement](atlas-04.md#ko10-41)　·　[逆命题 · Converse](atlas-04.md#ko10-42)　·　[逆否命题 · Contrapositive](atlas-04.md#ko10-43)　·　[交集 · Intersection](atlas-04.md#ko10-44)　·　[并集 · Union](atlas-04.md#ko10-45)　·　[补集 · Complement](atlas-04.md#ko10-46)

**小说叙述 · Fiction techniques**　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[第一人称 · First person](atlas-02.md#ko4-46)　·　[第三人称限知 · Third-person limited](atlas-02.md#ko4-47)　·　[全知视角 · Omniscient narration](atlas-02.md#ko4-48)　·　[不可靠叙述者 · Unreliable narrator](atlas-02.md#ko4-49)　·　[倒叙 · Flashback](atlas-02.md#ko4-50)　·　[预叙 · Flashforward](atlas-02.md#ko4-51)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[戏剧反讽 · Dramatic irony](atlas-02.md#ko4-53)　·　[场景 · Scene](atlas-02.md#ko4-54)　·　[叙事概述 · Narrative summary](atlas-02.md#ko4-55)　·　[潜台词 · Subtext](atlas-02.md#ko4-56)　·　[母题 · Motif](atlas-02.md#ko4-57)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

<a id="k17-15"></a>

## 17.15　增强现实与虚拟现实体验 · AR and VR experiences

[原课示范 · Original exercise](studio-17.md#t17-15)　·　[本卷目录 · Contents](#toc)

把虚拟奖杯锚定在桌面中心并校准

Anchor the virtual trophy at the table center and calibrate

**检查材料 · Evidence**　视点移动后的锚点偏移 · anchor drift across viewpoints

**本题重点 · Key decision**　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)

**同组术语 · Related terms**　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[精灵帧 · Sprite frame](atlas-15.md#k17-10)　·　[碰撞体 · Collider](atlas-15.md#k17-11)　·　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**空间与视角 · Camera position**　[视平机位 · Eye level](atlas-12.md#ko42-1)　·　[肩高机位 · Shoulder level](atlas-12.md#ko42-2)　·　[胸高机位 · Chest level](atlas-12.md#ko42-3)　·　[腰高机位 · Waist level](atlas-12.md#ko42-4)　·　[胯高机位 · Hip level](atlas-12.md#ko42-5)　·　[膝高机位 · Knee level](atlas-12.md#ko42-6)　·　[踝高机位 · Ankle level](atlas-12.md#ko42-7)　·　[贴地机位 · Ground level](atlas-12.md#ko42-8)　·　[高机位 · High camera position](atlas-12.md#ko42-9)　·　[低机位 · Low camera position](atlas-12.md#ko42-10)　·　[平拍 · Level angle](atlas-12.md#ko42-11)　·　[仰拍 · Low angle](atlas-12.md#ko42-12)　·　[俯拍 · High angle](atlas-12.md#ko42-13)　·　[虫视／极低仰角 · Worm’s-eye view](atlas-12.md#ko42-14)　·　[鸟瞰 · Bird’s-eye view](atlas-12.md#ko42-15)　·　[垂直顶拍／正俯拍 · Top shot · overhead](atlas-12.md#ko42-16)　·　[垂直仰拍 · Straight-up shot](atlas-12.md#ko42-17)　·　[荷兰角／斜角镜头 · Dutch angle · canted frame](atlas-12.md#ko42-18)　·　[正面机位 · Frontal view](atlas-12.md#ko42-19)　·　[前侧机位／四分之三正面 · Front three-quarter view](atlas-12.md#ko42-20)　·　[正侧机位／侧面像 · Profile view](atlas-12.md#ko42-21)　·　[后侧机位／四分之三背面 · Rear three-quarter view](atlas-12.md#ko42-22)　·　[正背机位 · Rear view · back view](atlas-12.md#ko42-23)　·　[沿轴机位 · On-axis view](atlas-12.md#ko42-24)　·　[消失点 · Vanishing point](atlas-10.md#ko25-29)　·　[空间分层 · Depth planes](atlas-10.md#ko25-31)　·　[遮挡关系 · Occlusion](atlas-10.md#ko25-32)

**摄影机运动 · Camera motion**　[航拍 · Aerial shot](atlas-12.md#ko42-41)　·　[水面机位 · Water-level shot](atlas-12.md#ko42-42)　·　[水下机位 · Underwater shot](atlas-12.md#ko42-43)　·　[半水面摄影 · Split-level shot · over-under](atlas-12.md#ko42-44)　·　[载具固定机位 · Vehicle-mounted camera](atlas-12.md#ko42-45)　·　[身体固定机位 · Body-mounted camera](atlas-12.md#ko42-46)　·　[肩扛摄影 · Shoulder-mounted camera](atlas-12.md#ko42-47)　·　[手持摄影 · Handheld camera](atlas-12.md#ko42-48)　·　[固定镜头 · Locked-off shot](atlas-12.md#ko42-49)　·　[水平摇镜 · Pan](atlas-12.md#ko42-50)　·　[垂直摇镜 · Tilt](atlas-12.md#ko42-51)　·　[推轨／推镜头 · Dolly in](atlas-12.md#ko42-52)　·　[拉轨／拉镜头 · Dolly out](atlas-12.md#ko42-53)　·　[横移镜头 · Truck · lateral tracking](atlas-12.md#ko42-54)　·　[跟拍 · Tracking shot · follow shot](atlas-12.md#ko42-55)　·　[环绕镜头 · Arc shot · orbit](atlas-12.md#ko42-56)　·　[升降镜头 · Pedestal up/down](atlas-12.md#ko42-57)　·　[摇臂镜头 · Crane · jib shot](atlas-12.md#ko42-58)　·　[变焦推近 · Zoom in](atlas-12.md#ko42-59)　·　[滑动变焦 · Dolly zoom](atlas-12.md#ko42-60)　·　[追随摇拍 · Panning photography](atlas-12.md#ko38-13)　·　[焦点转移 · Rack focus](atlas-12.md#ko38-19)　·　[运动模糊 · Motion blur](atlas-12.md#ko38-21)　·　[对焦跟踪 · Focus tracking](atlas-12.md#ko38-24)

**界面状态 · Interface states**　[表单重置 · Form reset](atlas-07.md#ko16-1)　·　[过期状态 · Stale state](atlas-07.md#ko16-6)　·　[可撤销操作 · Undoable action](atlas-07.md#ko16-9)　·　[响应式更新 · Reactive update](atlas-07.md#ko16-13)　·　[降级方案 · Graceful degradation](atlas-07.md#ko16-16)　·　[状态一致性 · State consistency](atlas-07.md#ko16-17)　·　[无障碍访问 · Accessibility](atlas-07.md#ko16-20)　·　[空状态 · Empty state](atlas-07.md#ko16-23)　·　[只读控件 · Read-only control](atlas-07.md#ko16-26)　·　[事件驱动 · Event-driven design](atlas-07.md#ko16-30)　·　[语义化标记 · Semantic HTML](atlas-07.md#ko16-31)　·　[用户故事 · User story](atlas-07.md#ko16-33)　·　[线框图 · Wireframe](atlas-07.md#ko16-34)　·　[交互原型 · Interactive prototype](atlas-07.md#ko16-35)　·　[可发现性 · Discoverability](atlas-07.md#ko16-36)　·　[焦点管理 · Focus management](atlas-07.md#ko16-37)　·　[焦点指示器 · Focus indicator](atlas-07.md#ko16-38)　·　[可访问名称 · Accessible name](atlas-07.md#ko16-39)　·　[动态播报区 · ARIA live region](atlas-07.md#ko16-40)　·　[内联校验 · Inline validation](atlas-07.md#ko16-41)　·　[乐观更新 · Optimistic update](atlas-07.md#ko16-42)　·　[防抖 · Debounce](atlas-07.md#ko16-43)　·　[节流 · Throttle](atlas-07.md#ko16-44)

**无障碍体验 · Accessibility**　[替代文本 · Alt text](atlas-02.md#ko5-30)　·　[远距可读性 · Distance legibility](atlas-01.md#ko2-1)　·　[明度对比 · Luminance contrast](atlas-01.md#ko2-8)　·　[对比度 · Contrast ratio](atlas-01.md#ko2-25)　·　[焦点顺序 · Focus order](atlas-04.md#ko8-57)　·　[阅读顺序 · Reading order](atlas-04.md#ko8-58)　·　[冗余编码 · Redundant encoding](atlas-04.md#ko8-59)　·　[导视测试 · Wayfinding test](atlas-01.md#ko2-20)

<a id="k17-16"></a>

## 17.16　试玩反馈与平衡迭代 · Playtest feedback and tuning

[原课示范 · Original exercise](studio-17.md#t17-16)　·　[本卷目录 · Contents](#toc)

按玩家经验分层比较胜率，一次只修改一个参数再复测

Compare win rates by experience, then change one value at a time and retest

**检查材料 · Evidence**　同一对局条件下胜负记录 · outcomes under matched conditions

**本题重点 · Key decision**　[平衡迭代 · Balance iteration](atlas-15.md#k17-16)

**同组术语 · Related terms**　[核心循环 · Core loop](atlas-15.md#k17-01)　·　[设计意图 · Design intent](atlas-15.md#k17-02)　·　[可玩性测试 · Playtest](atlas-15.md#k17-03)　·　[难度曲线 · Difficulty curve](atlas-15.md#k17-04)　·　[经济通胀 · Economy inflation](atlas-15.md#k17-05)　·　[技能冷却 · Ability cooldown](atlas-15.md#k17-06)　·　[新手引导 · Onboarding tutorial](atlas-15.md#k17-09)　·　[行为树 · Behavior tree](atlas-15.md#k17-08)　·　[精灵帧 · Sprite frame](atlas-15.md#k17-10)　·　[碰撞体 · Collider](atlas-15.md#k17-11)　·　[空间锚点 · Spatial anchor](atlas-15.md#k17-15)

**术语辨析 · Compare terms**　[操作手感 · Game feel](atlas-22.md#kx17-1a)　·　[响应延迟 · Input latency](atlas-22.md#kx17-1b)　·　[成长曲线 · Progression curve](atlas-22.md#kx17-2a)　·　[资源产出率 · Resource yield rate](atlas-22.md#kx17-2b)　·　[状态效果 · Status effect](atlas-22.md#kx17-3a)　·　[触发器 · Trigger](atlas-22.md#kx17-3b)　·　[任务目标 · Quest objective](atlas-22.md#kx17-4a)　·　[任务奖励 · Quest reward](atlas-22.md#kx17-4b)　·　[对话选项 · Dialogue choice](atlas-22.md#kx17-5a)　·　[好感度阈值 · Affinity threshold](atlas-22.md#kx17-5b)　·　[AI巡逻路径 · Patrol path](atlas-22.md#kx17-6a)　·　[感知范围 · Detection range](atlas-22.md#kx17-6b)　·　[UI层级 · UI layer](atlas-22.md#kx17-7a)　·　[交互热区 · Interaction hotspot](atlas-22.md#kx17-7b)　·　[调色板 · Palette](atlas-22.md#kx17-8a)　·　[色深 · Color depth](atlas-22.md#kx17-8b)

**定性证据 · Qualitative evidence**　[定性编码 · Qualitative coding](atlas-06.md#ko14-9)　·　[反例分析 · Negative case analysis](atlas-06.md#ko14-10)　·　[幸存者偏差 · Survivorship bias](atlas-06.md#ko14-11)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[异议案例 · Deviant case](atlas-06.md#ko14-17)　·　[亲和图 · Affinity diagram](atlas-06.md#ko14-18)　·　[可执行建议 · Actionable recommendation](atlas-06.md#ko14-19)　·　[研究发现 · Research finding](atlas-06.md#ko14-20)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[主题分析 · Thematic analysis](atlas-06.md#ko14-27)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[编码本 · Codebook](atlas-06.md#ko14-30)　·　[反思备忘录 · Reflexive memo](atlas-06.md#ko14-31)　·　[资料三角验证 · Data triangulation](atlas-06.md#ko14-32)　·　[现场笔记 · Field notes](atlas-06.md#ko14-52)　·　[匿名化 · Anonymization](atlas-06.md#ko14-53)　·　[原词编码 · In vivo coding](atlas-06.md#ko14-54)　·　[开放编码 · Open coding](atlas-06.md#ko14-55)　·　[演绎编码 · Deductive coding](atlas-06.md#ko14-56)　·　[持续比较法 · Constant comparison](atlas-06.md#ko14-57)　·　[资料饱和 · Data saturation](atlas-06.md#ko14-58)　·　[分析轨迹 · Audit trail](atlas-06.md#ko14-59)　·　[用户旅程图 · Journey map](atlas-06.md#ko14-60)

**漏斗与留存 · Funnels and retention**　[转化漏斗 · Conversion funnel](atlas-05.md#ko13-8)　·　[决策阈值 · Decision threshold](atlas-05.md#ko13-9)　·　[流失分析 · Drop-off analysis](atlas-05.md#ko13-10)　·　[抽样偏差 · Sampling bias](atlas-05.md#ko13-11)　·　[履约率 · Fulfillment rate](atlas-05.md#ko13-13)　·　[分析单位 · Unit of analysis](atlas-05.md#ko13-15)　·　[留存率 · Retention rate](atlas-05.md#ko13-16)　·　[未应答 · Nonresponse](atlas-05.md#ko13-17)　·　[分母 · Denominator](atlas-05.md#ko13-18)　·　[覆盖偏差 · Coverage bias](atlas-05.md#ko13-19)　·　[行为指标 · Behavioral metric](atlas-06.md#ko13-25)　·　[激活事件 · Activation event](atlas-06.md#ko13-29)　·　[同期群 · Cohort](atlas-06.md#ko13-30)　·　[护栏指标 · Guardrail metric](atlas-06.md#ko13-31)　·　[单位服务成本 · Cost per service](atlas-06.md#ko13-32)　·　[曝光转化率 · Exposure conversion](atlas-06.md#ko13-51)　·　[到场率 · Show rate](atlas-06.md#ko13-52)　·　[爽约率 · No-show rate](atlas-06.md#ko13-53)　·　[任务成功率 · Task success rate](atlas-06.md#ko13-54)　·　[端到端转化率 · End-to-end conversion](atlas-06.md#ko13-55)　·　[复用率 · Repeat usage rate](atlas-06.md#ko13-56)　·　[流失人数 · Drop-off count](atlas-06.md#ko13-57)　·　[转化瓶颈 · Conversion bottleneck](atlas-06.md#ko13-58)　·　[新奇效应 · Novelty effect](atlas-06.md#ko13-59)　·　[最小可检测效应 · Minimum detectable effect](atlas-06.md#ko13-60)

**原型试验 · Prototyping**　[替代方案 · Alternative solution](atlas-05.md#ko13-5)　·　[关键假设 · Critical assumption](atlas-05.md#ko13-6)　·　[原型测试 · Prototype testing](atlas-05.md#ko13-7)　·　[需求假设 · Demand hypothesis](atlas-05.md#ko13-12)　·　[阶段性投入 · Staged investment](atlas-05.md#ko13-20)　·　[可证伪性 · Falsifiability](atlas-06.md#ko13-23)　·　[人工服务原型 · Concierge prototype](atlas-06.md#ko13-24)　·　[停止规则 · Stopping rule](atlas-06.md#ko13-26)　·　[烟雾测试 · Smoke test](atlas-06.md#ko13-28)　·　[概念测试 · Concept test](atlas-06.md#ko13-42)　·　[纸面原型 · Paper prototype](atlas-06.md#ko13-43)　·　[可点击原型 · Clickable prototype](atlas-06.md#ko13-44)　·　[幕后人工原型 · Wizard of Oz prototype](atlas-06.md#ko13-45)　·　[假门测试 · Fake-door test](atlas-06.md#ko13-46)　·　[候补名单 · Waitlist](atlas-06.md#ko13-47)　·　[最小可行产品 · Minimum viable product](atlas-06.md#ko13-48)　·　[可用性测试 · Usability test](atlas-06.md#ko13-49)　·　[概念验证 · Proof of concept](atlas-06.md#ko13-50)　·　[可复现性 · Reproducibility](atlas-05.md#ko11-17)

**统计推断 · Inference**　[描述性统计 · Descriptive statistics](atlas-05.md#ko12-1)　·　[均值差 · Mean difference](atlas-05.md#ko12-7)　·　[混杂 · Confounding](atlas-05.md#ko12-8)　·　[标准差 · Standard deviation · SD](atlas-05.md#ko12-14)　·　[异质性 · Heterogeneity](atlas-05.md#ko12-19)　·　[研究假设 · Research hypothesis](atlas-05.md#ko12-21)　·　[因变量 · Dependent variable](atlas-05.md#ko12-23)　·　[置信区间 · Confidence interval](atlas-05.md#ko12-24)　·　[选择偏差 · Selection bias](atlas-05.md#ko12-25)　·　[效应量 · Effect size](atlas-05.md#ko12-27)　·　[协变量 · Covariate](atlas-05.md#ko12-28)　·　[缺失机制 · Missingness mechanism](atlas-05.md#ko12-29)　·　[预注册 · Preregistration](atlas-05.md#ko12-30)　·　[稳健性检验 · Robustness check](atlas-05.md#ko12-31)　·　[实际意义 · Practical significance](atlas-05.md#ko12-32)　·　[零假设 · Null hypothesis](atlas-05.md#ko12-46)　·　[备择假设 · Alternative hypothesis](atlas-05.md#ko12-47)　·　[显著性水平 · Significance level](atlas-05.md#ko12-48)　·　[p 值 · p-value](atlas-05.md#ko12-49)　·　[一类错误 · Type I error](atlas-05.md#ko12-50)　·　[二类错误 · Type II error](atlas-05.md#ko12-51)　·　[统计功效 · Power](atlas-05.md#ko12-52)　·　[标准误 · Standard error](atlas-05.md#ko12-53)　·　[多重比较 · Multiple comparisons](atlas-05.md#ko12-54)　·　[邦费罗尼校正 · Bonferroni correction](atlas-05.md#ko12-55)　·　[交互作用 · Interaction](atlas-05.md#ko12-56)　·　[非劣效界值 · Noninferiority margin](atlas-05.md#ko12-57)　·　[预测区间 · Prediction interval](atlas-05.md#ko12-58)

<a id="k18-01"></a>

## 18.01　衣橱盘点与胶囊衣橱 · Wardrobe audits and capsules

[原课示范 · Original exercise](studio-18.md#t18-01)　·　[本卷目录 · Contents](#toc)

列出常穿的十件并删掉从不搭的

List ten worn pieces and drop the ones never styled together

**检查材料 · Evidence**　单件衣物的复用场次 · uses per garment

**本题重点 · Key decision**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)

**同组术语 · Related terms**　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

**多方案选择 · Comparing options**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[条件推荐 · Conditional recommendation](atlas-09.md#ko20-10)　·　[权重 · Criterion weight](atlas-09.md#ko20-11)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[情景分析 · Scenario analysis](atlas-09.md#ko20-19)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[优先级排序 · Prioritization](atlas-09.md#ko20-24)　·　[决策反转 · Preference reversal](atlas-09.md#ko20-27)　·　[决策矩阵 · Decision matrix](atlas-09.md#ko20-33)　·　[效益型指标 · Benefit criterion](atlas-09.md#ko20-34)　·　[成本型指标 · Cost criterion](atlas-09.md#ko20-35)　·　[极差归一化 · Min-max scaling](atlas-09.md#ko20-36)　·　[加权评分 · Weighted scoring](atlas-09.md#ko20-37)　·　[等权法 · Equal weighting](atlas-09.md#ko20-38)　·　[支配关系 · Dominance](atlas-09.md#ko20-39)　·　[帕累托前沿 · Pareto frontier](atlas-09.md#ko20-40)　·　[字典序法 · Lexicographic rule](atlas-09.md#ko20-41)　·　[满意化决策 · Satisficing](atlas-09.md#ko20-42)　·　[敏感性分析 · Sensitivity analysis](atlas-09.md#ko20-43)　·　[权衡曲线 · Trade-off curve](atlas-09.md#ko20-44)　·　[单位性能成本 · Cost per performance unit](atlas-09.md#ko20-45)　·　[对比表 · Comparison table](atlas-02.md#ko5-2)　·　[风险提示 · Cautionary note](atlas-02.md#ko5-3)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

<a id="k18-02"></a>

## 18.02　通勤、旅行与场合穿搭 · Outfits by occasion

[原课示范 · Original exercise](studio-18.md#t18-02)　·　[本卷目录 · Contents](#toc)

查清晚宴要正装还是商务休闲

Confirm whether the gala asks for formal or business casual

**检查材料 · Evidence**　场地变化后不适用的单品 · items unsuited to the new venue

**本题重点 · Key decision**　[场合着装 · Dress code](atlas-15.md#k18-02)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

<a id="k18-03"></a>

## 18.03　服装配色与面料搭配 · Color and fabric coordination

[原课示范 · Original exercise](studio-18.md#t18-03)　·　[本卷目录 · Contents](#toc)

对比亮橙配深蓝和米色配深蓝，保持版型与光线不变

Compare orange with navy against beige with navy under the same light and cut

**检查材料 · Evidence**　主色与强调色面积比 · base-to-accent area ratio

**本题重点 · Key decision**　[撞色 · Clashing colors](atlas-15.md#k18-03)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**光质与反射 · Light quality**　[硬光 · Hard light](atlas-11.md#ko31-1)　·　[柔光 · Soft light](atlas-11.md#ko31-2)　·　[漫射 · Diffusion](atlas-11.md#ko31-3)　·　[低反差 · Low contrast](atlas-11.md#ko31-4)　·　[中等反差 · Moderate contrast](atlas-11.md#ko31-5)　·　[高反差 · High contrast](atlas-11.md#ko31-6)　·　[高调 · High key](atlas-11.md#ko31-7)　·　[中间调 · Midtones](atlas-11.md#ko31-8)　·　[低调 · Low key](atlas-11.md#ko31-9)　·　[暖色光 · Warm light](atlas-11.md#ko31-10)　·　[冷色光 · Cool light](atlas-11.md#ko31-11)　·　[混合色温 · Mixed color temperatures](atlas-11.md#ko31-12)　·　[色片布光 · Gelled lighting](atlas-11.md#ko31-13)　·　[体积光 · Volumetric lighting](atlas-11.md#ko31-14)　·　[镜面反射 · Specular reflection](atlas-11.md#ko31-15)　·　[散景 · Bokeh](atlas-11.md#ko31-16)　·　[辉光 · Bloom](atlas-11.md#ko31-17)　·　[镜头眩光 · Lens flare](atlas-11.md#ko31-18)　·　[图案投影 · Gobo projection](atlas-11.md#ko31-19)　·　[剪影 · Silhouette](atlas-11.md#ko31-20)　·　[光比 · Lighting ratio](atlas-11.md#ko31-21)　·　[半影 · Penumbra](atlas-11.md#ko31-22)　·　[高光 · Specular highlight](atlas-11.md#ko31-23)　·　[焦散 · Caustics](atlas-11.md#ko31-24)　·　[边缘暗角 · Vignetting](atlas-11.md#ko31-25)　·　[平方反比定律（逆平方定律） · Inverse-square law](atlas-11.md#ko31-26)　·　[遮光旗 · Flag](atlas-11.md#ko31-27)　·　[光束扩散角 · Beam angle](atlas-11.md#ko31-28)　·　[过曝 · Overexposure](atlas-11.md#ko31-29)

<a id="k18-04"></a>

## 18.04　服装系列与设计草图 · Fashion collections and sketches

[原课示范 · Original exercise](studio-18.md#t18-04)　·　[本卷目录 · Contents](#toc)

先画正面背面再标注领口袖长

Sketch front and back then mark neckline and sleeve length

**检查材料 · Evidence**　背面待补的接缝 · missing back seam

**本题重点 · Key decision**　[设计草图 · Fashion sketch](atlas-15.md#k18-04)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**媒介与笔触 · Media and marks**　[透明水彩 · Transparent watercolor](atlas-10.md#ko23-1)　·　[油画 · Oil painting](atlas-10.md#ko23-2)　·　[水粉 · Gouache](atlas-10.md#ko23-3)　·　[彩色铅笔 · Colored pencil](atlas-10.md#ko23-4)　·　[炭笔素描 · Charcoal drawing](atlas-10.md#ko23-5)　·　[木刻凸版 · Woodcut](atlas-10.md#ko23-6)　·　[数字绘画 · Digital painting](atlas-10.md#ko23-7)　·　[显性笔触 · Visible brushwork](atlas-10.md#ko23-8)　·　[纸纹 · Paper grain](atlas-10.md#ko23-9)　·　[钢笔淡彩 · Pen and wash](atlas-10.md#ko23-10)　·　[水墨渲染 · Ink wash](atlas-10.md#ko23-11)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)　·　[逐帧手绘 · Hand-drawn animation](atlas-10.md#ko23-13)　·　[网点 · Halftone](atlas-10.md#ko23-14)　·　[像素艺术 · Pixel art](atlas-10.md#ko23-15)　·　[剪纸拼贴 · Cut-paper collage](atlas-10.md#ko23-16)　·　[黏土定格 · Clay animation](atlas-10.md#ko23-17)　·　[微缩布景 · Miniature set](atlas-10.md#ko23-18)　·　[基于物理的渲染 · Physically based rendering · PBR](atlas-10.md#ko23-19)　·　[湿画法 · Wet-on-wet](atlas-10.md#ko23-20)　·　[干笔 · Drybrush](atlas-10.md#ko23-21)　·　[厚涂 · Impasto](atlas-10.md#ko23-22)　·　[罩染 · Glazing](atlas-10.md#ko23-23)　·　[排线 · Hatching](atlas-10.md#ko23-24)　·　[交叉排线 · Cross-hatching](atlas-10.md#ko23-25)　·　[留白液 · Masking fluid](atlas-10.md#ko23-26)　·　[晕涂法 · Sfumato](atlas-10.md#ko23-27)　·　[刮刀画 · Palette knife painting](atlas-10.md#ko23-28)　·　[单版画 · Monotype](atlas-10.md#ko23-29)　·　[丝网印刷 · Screen printing](atlas-10.md#ko23-30)　·　[白描 · Baimiao line drawing](atlas-10.md#ko23-31)

**艺术风格 · Art styles**　[印象派 · Impressionism](atlas-10.md#ko22-1)　·　[表现主义 · Expressionism](atlas-10.md#ko22-2)　·　[巴洛克 · Baroque](atlas-10.md#ko22-3)　·　[新艺术运动 · Art Nouveau](atlas-10.md#ko22-4)　·　[斯堪的纳维亚设计 · Scandinavian design](atlas-10.md#ko22-5)　·　[年代美术设计 · Period production design](atlas-10.md#ko22-6)　·　[绘本插画 · Picture-book illustration](atlas-10.md#ko22-7)　·　[赛博朋克 · Cyberpunk](atlas-10.md#ko22-8)　·　[超现实主义 · Surrealism](atlas-10.md#ko22-9)　·　[写实主义 · Realism](atlas-10.md#ko22-10)　·　[立体主义 · Cubism](atlas-10.md#ko22-11)　·　[野兽派 · Fauvism](atlas-10.md#ko22-12)　·　[点彩主义 · Pointillism](atlas-10.md#ko22-13)　·　[包豪斯 · Bauhaus](atlas-10.md#ko22-14)　·　[装饰艺术 · Art Deco](atlas-10.md#ko22-15)　·　[极简主义 · Minimalism](atlas-10.md#ko22-16)　·　[浮世绘 · Ukiyo-e](atlas-10.md#ko22-17)　·　[波普艺术 · Pop art](atlas-10.md#ko22-18)　·　[未来主义 · Futurism](atlas-10.md#ko22-19)　·　[浪漫主义 · Romanticism](atlas-10.md#ko22-20)　·　[新古典主义 · Neoclassicism](atlas-10.md#ko22-21)　·　[达达拼贴 · Dada collage](atlas-10.md#ko22-22)　·　[构成主义 · Constructivism](atlas-10.md#ko22-23)　·　[新印象派分色法 · Divisionism](atlas-10.md#ko22-24)　·　[象征主义 · Symbolism](atlas-10.md#ko22-25)

<a id="k18-05"></a>

## 18.05　版型、尺码与试穿记录 · Fit and sizing notes

[原课示范 · Original exercise](studio-18.md#t18-05)　·　[本卷目录 · Contents](#toc)

绕胸最丰满处水平量一圈

Wrap the tape horizontally around the fullest part of the chest

**检查材料 · Evidence**　两次围度的测量位置 · landmarks in both measurements

**本题重点 · Key decision**　[围度 · Body measurement](atlas-15.md#k18-05)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**规格与实测 · Specifications**　[适配性 · Fit](atlas-06.md#ko15-1)　·　[使用说明 · Usage instructions](atlas-06.md#ko15-3)　·　[使用场景 · Use case](atlas-06.md#ko15-4)　·　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[主张佐证 · Claim substantiation](atlas-06.md#ko15-10)　·　[测量误差 · Measurement error](atlas-06.md#ko15-11)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[使用限制 · Use limitations](atlas-06.md#ko15-14)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[统计范围 · Reporting scope](atlas-06.md#ko15-17)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[测试条件 · Test conditions](atlas-06.md#ko15-20)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[证据链 · Evidence trail](atlas-06.md#ko15-27)　·　[最小间隙 · Minimum clearance](atlas-06.md#ko15-28)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[使用前提 · Prerequisite for use](atlas-06.md#ko15-31)

**对照实测 · Controlled comparison**　[最低要求 · Minimum requirement](atlas-09.md#ko20-2)　·　[可维护性 · Maintainability](atlas-09.md#ko20-3)　·　[需求规格 · Requirements specification](atlas-09.md#ko20-4)　·　[净空 · Clearance](atlas-09.md#ko20-5)　·　[可比性 · Comparability](atlas-09.md#ko20-6)　·　[非补偿性规则 · Noncompensatory rule](atlas-09.md#ko20-7)　·　[可用性测试 · Usability test](atlas-09.md#ko20-8)　·　[外廓尺寸 · Overall dimensions](atlas-09.md#ko20-12)　·　[净重 · Net weight](atlas-09.md#ko20-13)　·　[否决条件 · Veto criterion](atlas-09.md#ko20-14)　·　[观察期 · Observation period](atlas-09.md#ko20-15)　·　[配对比较 · Paired comparison](atlas-09.md#ko20-17)　·　[使用频率 · Usage frequency](atlas-09.md#ko20-21)　·　[兼容性 · Compatibility](atlas-09.md#ko20-22)　·　[标准化比较 · Like-for-like comparison](atlas-09.md#ko20-23)　·　[交叉试验 · Crossover design](atlas-09.md#ko20-25)　·　[有效产出成本 · Cost per usable unit](atlas-09.md#ko20-32)　·　[基准测试 · Benchmark](atlas-09.md#ko20-46)　·　[控制变量 · Controlled variable](atlas-09.md#ko20-47)　·　[重复测量 · Repeated measures](atlas-09.md#ko20-48)　·　[顺序效应 · Order effect](atlas-09.md#ko20-49)　·　[盲测 · Blind test](atlas-09.md#ko20-50)　·　[主观量表 · Rating scale](atlas-09.md#ko20-51)　·　[失效模式 · Failure mode](atlas-09.md#ko20-52)　·　[耐久性 · Durability](atlas-09.md#ko20-53)　·　[维修周期 · Repair turnaround](atlas-09.md#ko20-54)　·　[备件可得性 · Spare parts availability](atlas-09.md#ko20-55)

<a id="k18-06"></a>

## 18.06　服装工艺单与样衣反馈 · Tech packs and sample feedback

[原课示范 · Original exercise](studio-18.md#t18-06)　·　[本卷目录 · Contents](#toc)

把缝份线距和扣位标进工艺单

Put seam allowances stitch spacing and button positions into the tech pack

**检查材料 · Evidence**　新面料需复核的工艺项 · fabric-dependent specifications

**本题重点 · Key decision**　[工艺单 · Tech pack](atlas-15.md#k18-06)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**规格与实测 · Specifications**　[适配性 · Fit](atlas-06.md#ko15-1)　·　[使用说明 · Usage instructions](atlas-06.md#ko15-3)　·　[使用场景 · Use case](atlas-06.md#ko15-4)　·　[净尺寸 · Clear dimension](atlas-06.md#ko15-5)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[规格限制 · Specification limit](atlas-06.md#ko15-9)　·　[主张佐证 · Claim substantiation](atlas-06.md#ko15-10)　·　[测量误差 · Measurement error](atlas-06.md#ko15-11)　·　[标称容量 · Nominal capacity](atlas-06.md#ko15-12)　·　[使用限制 · Use limitations](atlas-06.md#ko15-14)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[型号核对 · Model identification](atlas-06.md#ko15-16)　·　[统计范围 · Reporting scope](atlas-06.md#ko15-17)　·　[计量单位换算 · Unit conversion](atlas-06.md#ko15-18)　·　[测试条件 · Test conditions](atlas-06.md#ko15-20)　·　[公差 · Tolerance](atlas-06.md#ko15-22)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[证据链 · Evidence trail](atlas-06.md#ko15-27)　·　[最小间隙 · Minimum clearance](atlas-06.md#ko15-28)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[包装清单 · Package contents](atlas-06.md#ko15-30)　·　[使用前提 · Prerequisite for use](atlas-06.md#ko15-31)

**交接与责任 · Handoffs**　[交接记录 · Handoff note](atlas-03.md#ko7-1)　·　[完成定义 · Definition of done](atlas-03.md#ko7-5)　·　[授权范围 · Scope of authority](atlas-03.md#ko7-9)　·　[可追溯性 · Traceability](atlas-03.md#ko7-10)　·　[状态更新 · Status update](atlas-03.md#ko7-11)　·　[外部依赖 · External dependency](atlas-03.md#ko7-17)　·　[阻塞项 · Blocker](atlas-03.md#ko7-19)　·　[变更记录 · Change log](atlas-03.md#ko7-20)　·　[利益相关方 · Stakeholder](atlas-03.md#ko7-21)　·　[交付物 · Deliverable](atlas-03.md#ko7-22)　·　[决策人 · Decision maker](atlas-03.md#ko7-26)　·　[行动项 · Action item](atlas-03.md#ko7-27)　·　[里程碑 · Milestone](atlas-03.md#ko7-30)　·　[剩余工作量 · Remaining work](atlas-03.md#ko7-31)　·　[升级机制 · Escalation path](atlas-03.md#ko7-32)　·　[问题日志 · Issue log](atlas-03.md#ko7-54)　·　[决策日志 · Decision log](atlas-03.md#ko7-59)　·　[责任分配矩阵 · RACI matrix](atlas-03.md#ko7-60)　·　[关键依赖 · Critical dependency](atlas-03.md#ko7-61)　·　[上下文恢复 · Context recap](atlas-04.md#ko9-56)　·　[闭环沟通 · Closed-loop communication](atlas-04.md#ko9-57)　·　[行动摘要 · Action recap](atlas-04.md#ko9-58)　·　[响应时限 · Response time](atlas-04.md#ko9-59)　·　[升级沟通 · Escalation](atlas-04.md#ko9-60)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

<a id="k18-07"></a>

## 18.07　发型设计与沟通图 · Hairstyle briefs

[原课示范 · Original exercise](studio-18.md#t18-07)　·　[本卷目录 · Contents](#toc)

挑三张长度层次一致的图给理发师

Show the stylist three photos with matching length and layering

**检查材料 · Evidence**　侧后方未给出的轮廓 · unknown side and rear contours

**本题重点 · Key decision**　[发型参考图 · Hair reference image](atlas-15.md#k18-07)

**同组术语 · Related terms**　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**空间与视角 · Camera position**　[视平机位 · Eye level](atlas-12.md#ko42-1)　·　[肩高机位 · Shoulder level](atlas-12.md#ko42-2)　·　[胸高机位 · Chest level](atlas-12.md#ko42-3)　·　[腰高机位 · Waist level](atlas-12.md#ko42-4)　·　[胯高机位 · Hip level](atlas-12.md#ko42-5)　·　[膝高机位 · Knee level](atlas-12.md#ko42-6)　·　[踝高机位 · Ankle level](atlas-12.md#ko42-7)　·　[贴地机位 · Ground level](atlas-12.md#ko42-8)　·　[高机位 · High camera position](atlas-12.md#ko42-9)　·　[低机位 · Low camera position](atlas-12.md#ko42-10)　·　[平拍 · Level angle](atlas-12.md#ko42-11)　·　[仰拍 · Low angle](atlas-12.md#ko42-12)　·　[俯拍 · High angle](atlas-12.md#ko42-13)　·　[虫视／极低仰角 · Worm’s-eye view](atlas-12.md#ko42-14)　·　[鸟瞰 · Bird’s-eye view](atlas-12.md#ko42-15)　·　[垂直顶拍／正俯拍 · Top shot · overhead](atlas-12.md#ko42-16)　·　[垂直仰拍 · Straight-up shot](atlas-12.md#ko42-17)　·　[荷兰角／斜角镜头 · Dutch angle · canted frame](atlas-12.md#ko42-18)　·　[正面机位 · Frontal view](atlas-12.md#ko42-19)　·　[前侧机位／四分之三正面 · Front three-quarter view](atlas-12.md#ko42-20)　·　[正侧机位／侧面像 · Profile view](atlas-12.md#ko42-21)　·　[后侧机位／四分之三背面 · Rear three-quarter view](atlas-12.md#ko42-22)　·　[正背机位 · Rear view · back view](atlas-12.md#ko42-23)　·　[沿轴机位 · On-axis view](atlas-12.md#ko42-24)　·　[消失点 · Vanishing point](atlas-10.md#ko25-29)　·　[空间分层 · Depth planes](atlas-10.md#ko25-31)　·　[遮挡关系 · Occlusion](atlas-10.md#ko25-32)

**读者与语气 · Audience and register**　[读者分析 · Audience analysis](atlas-01.md#ko4-4)　·　[句子节奏 · Sentence rhythm](atlas-01.md#ko4-9)　·　[受众转换 · Audience adaptation](atlas-01.md#ko4-11)　·　[语域 · Register](atlas-02.md#ko4-16)　·　[指代消解 · Reference resolution](atlas-02.md#ko4-17)　·　[目标读者 · Target audience](atlas-02.md#ko4-21)　·　[转述 · Paraphrase](atlas-02.md#ko4-25)　·　[主动语态 · Active voice](atlas-02.md#ko4-26)　·　[限定语 · Qualifier](atlas-02.md#ko4-30)　·　[礼貌策略 · Politeness strategy](atlas-04.md#ko9-5)　·　[消歧 · Disambiguation](atlas-04.md#ko9-10)　·　[收件人分析 · Recipient analysis](atlas-04.md#ko9-12)　·　[称谓 · Form of address](atlas-04.md#ko9-22)　·　[歧义 · Ambiguity](atlas-04.md#ko9-27)　·　[缓和语 · Mitigator](atlas-04.md#ko9-28)

<a id="k18-08"></a>

## 18.08　妆容分区与上镜造型 · Makeup charts and camera styling

[原课示范 · Original exercise](studio-18.md#t18-08)　·　[本卷目录 · Contents](#toc)

在同一灯光下对比定妆前后的反光区域，记录质感差异

Compare reflective areas before and after setting under the same light

**检查材料 · Evidence**　日光与棚灯下同一区域色差 · colour shift at the same spot

**本题重点 · Key decision**　[定妆 · Setting makeup](atlas-15.md#k18-08)

**同组术语 · Related terms**　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**布光 · Lighting setups**　[伦勃朗光 · Rembrandt lighting](atlas-11.md#ko30-1)　·　[蝴蝶光／派拉蒙光 · Butterfly · Paramount lighting](atlas-11.md#ko30-2)　·　[分割光 · Split lighting](atlas-11.md#ko30-3)　·　[环形光／环状鼻影 · Loop lighting](atlas-11.md#ko30-4)　·　[三点布光 · Three-point lighting](atlas-11.md#ko30-5)　·　[顺光 · Frontal lighting](atlas-11.md#ko30-6)　·　[前侧光 · Three-quarter front light](atlas-11.md#ko30-7)　·　[正侧光 · Side lighting](atlas-11.md#ko30-8)　·　[侧逆光 · Three-quarter backlight](atlas-11.md#ko30-9)　·　[逆光 · Backlighting](atlas-11.md#ko30-10)　·　[顶光 · Top lighting](atlas-11.md#ko30-11)　·　[底光 · Underlighting](atlas-11.md#ko30-12)　·　[轮廓光 · Rim lighting](atlas-11.md#ko30-13)　·　[主光 · Key light](atlas-11.md#ko30-14)　·　[辅光 · Fill light](atlas-11.md#ko30-15)　·　[背景光 · Background light](atlas-11.md#ko30-16)　·　[发丝光 · Hair light](atlas-11.md#ko30-17)　·　[眼神光 · Catchlight](atlas-11.md#ko30-18)　·　[宽面光 · Broad lighting](atlas-11.md#ko30-19)　·　[窄面光 · Short lighting](atlas-11.md#ko30-20)　·　[贝壳光 · Clamshell lighting](atlas-11.md#ko30-21)　·　[交叉布光 · Cross lighting](atlas-11.md#ko30-22)　·　[硬质侧逆光 · Hard kicker](atlas-11.md#ko30-23)　·　[遮扉 · Barn doors](atlas-11.md#ko30-24)　·　[柔光箱 · Softbox](atlas-11.md#ko30-25)　·　[蜂巢控光 · Grid](atlas-11.md#ko30-26)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

<a id="k18-09"></a>

## 18.09　美甲图案与配色 · Nail art and palettes

[原课示范 · Original exercise](studio-18.md#t18-09)　·　[本卷目录 · Contents](#toc)

只在无名指涂一枚深红其余留裸色

Paint only the ring finger deep red and keep the rest nude

**检查材料 · Evidence**　跳色所在指位 · accent nail positions

**本题重点 · Key decision**　[跳色 · Accent color](atlas-15.md#k18-09)

**同组术语 · Related terms**　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

**矢量与图形 · Vector artwork**　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[共用轮廓 · Shared contour](atlas-01.md#ko3-5)　·　[负形 · Negative space](atlas-01.md#ko3-6)　·　[视觉居中 · Optical centering](atlas-01.md#ko3-7)　·　[轮廓简化 · Silhouette simplification](atlas-01.md#ko3-11)　·　[图底关系 · Figure–ground relationship](atlas-01.md#ko3-13)　·　[遮罩 · Mask](atlas-01.md#ko3-15)　·　[字偶距 · Kerning](atlas-01.md#ko3-24)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[视觉补偿 · Optical correction](atlas-01.md#ko3-28)　·　[内白 · Counter](atlas-01.md#ko3-29)　·　[布尔运算 · Boolean operations](atlas-01.md#ko3-30)　·　[贝塞尔曲线 · Bézier curve](atlas-01.md#ko3-31)　·　[像素对齐 · Pixel alignment](atlas-01.md#ko3-32)　·　[平滑点 · Smooth point](atlas-01.md#ko3-43)　·　[角点 · Corner point](atlas-01.md#ko3-44)　·　[开放路径 · Open path](atlas-01.md#ko3-45)　·　[闭合路径 · Closed path](atlas-01.md#ko3-46)　·　[复合路径 · Compound path](atlas-01.md#ko3-47)　·　[描边对齐 · Stroke alignment](atlas-01.md#ko3-48)　·　[端帽 · Line cap](atlas-01.md#ko3-49)　·　[斜接 · Miter join](atlas-01.md#ko3-50)　·　[扩展描边 · Outline stroke](atlas-01.md#ko3-51)　·　[衬线 · Serif](atlas-01.md#ko3-52)　·　[字腔开口 · Aperture](atlas-01.md#ko3-53)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[矢量图形 · Vector graphics](atlas-10.md#ko23-12)

**媒介与笔触 · Media and marks**　[透明水彩 · Transparent watercolor](atlas-10.md#ko23-1)　·　[油画 · Oil painting](atlas-10.md#ko23-2)　·　[水粉 · Gouache](atlas-10.md#ko23-3)　·　[彩色铅笔 · Colored pencil](atlas-10.md#ko23-4)　·　[炭笔素描 · Charcoal drawing](atlas-10.md#ko23-5)　·　[木刻凸版 · Woodcut](atlas-10.md#ko23-6)　·　[数字绘画 · Digital painting](atlas-10.md#ko23-7)　·　[显性笔触 · Visible brushwork](atlas-10.md#ko23-8)　·　[纸纹 · Paper grain](atlas-10.md#ko23-9)　·　[钢笔淡彩 · Pen and wash](atlas-10.md#ko23-10)　·　[水墨渲染 · Ink wash](atlas-10.md#ko23-11)　·　[逐帧手绘 · Hand-drawn animation](atlas-10.md#ko23-13)　·　[网点 · Halftone](atlas-10.md#ko23-14)　·　[像素艺术 · Pixel art](atlas-10.md#ko23-15)　·　[剪纸拼贴 · Cut-paper collage](atlas-10.md#ko23-16)　·　[黏土定格 · Clay animation](atlas-10.md#ko23-17)　·　[微缩布景 · Miniature set](atlas-10.md#ko23-18)　·　[基于物理的渲染 · Physically based rendering · PBR](atlas-10.md#ko23-19)　·　[湿画法 · Wet-on-wet](atlas-10.md#ko23-20)　·　[干笔 · Drybrush](atlas-10.md#ko23-21)　·　[厚涂 · Impasto](atlas-10.md#ko23-22)　·　[罩染 · Glazing](atlas-10.md#ko23-23)　·　[排线 · Hatching](atlas-10.md#ko23-24)　·　[交叉排线 · Cross-hatching](atlas-10.md#ko23-25)　·　[留白液 · Masking fluid](atlas-10.md#ko23-26)　·　[晕涂法 · Sfumato](atlas-10.md#ko23-27)　·　[刮刀画 · Palette knife painting](atlas-10.md#ko23-28)　·　[单版画 · Monotype](atlas-10.md#ko23-29)　·　[丝网印刷 · Screen printing](atlas-10.md#ko23-30)　·　[白描 · Baimiao line drawing](atlas-10.md#ko23-31)

<a id="k18-10"></a>

## 18.10　珠宝与配饰搭配 · Jewelry and accessories

[原课示范 · Original exercise](studio-18.md#t18-10)　·　[本卷目录 · Contents](#toc)

细链叠两条不同长度的项链

Layer two necklaces of different lengths

**检查材料 · Evidence**　剩余饰品的间距 · remaining accessory spacing

**本题重点 · Key decision**　[叠戴 · Stacking](atlas-15.md#k18-10)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**表面材质 · Surfaces**　[表面湿润度 · Surface wetness](atlas-11.md#ko36-1)　·　[粗糙度 · Roughness](atlas-11.md#ko36-2)　·　[透射散射 · Diffuse transmission](atlas-11.md#ko36-3)　·　[折射 · Refraction](atlas-11.md#ko36-4)　·　[木纹 · Wood grain](atlas-11.md#ko36-5)　·　[金属反射 · Metallic reflection](atlas-11.md#ko36-6)　·　[织纹 · Weave](atlas-12.md#ko36-7)　·　[各向异性高光 · Anisotropic highlights](atlas-12.md#ko36-8)　·　[次表面散射 · Subsurface scattering](atlas-12.md#ko36-9)　·　[菲涅耳效应 · Fresnel effect](atlas-12.md#ko36-10)　·　[反照率 · Albedo](atlas-12.md#ko36-11)　·　[法线贴图 · Normal map](atlas-12.md#ko36-12)　·　[置换贴图 · Displacement map](atlas-12.md#ko36-13)　·　[透明度 · Transparency](atlas-12.md#ko36-14)　·　[半透明 · Translucency](atlas-12.md#ko36-15)　·　[漫反射 · Diffuse reflection](atlas-12.md#ko36-16)　·　[釉层 · Clear coat](atlas-12.md#ko36-17)　·　[凹凸贴图 · Bump mapping](atlas-12.md#ko36-18)　·　[环境遮蔽 · Ambient occlusion · AO](atlas-12.md#ko36-19)

**配色 · Color relationships**　[互补色 · Complementary colors](atlas-11.md#ko32-1)　·　[类似色 · Analogous colors](atlas-11.md#ko32-2)　·　[分裂互补 · Split complement](atlas-11.md#ko32-3)　·　[冷暖对比 · Warm–cool contrast](atlas-11.md#ko32-4)　·　[强调色 · Accent color](atlas-11.md#ko32-5)　·　[低明度配色 · Dark color palette](atlas-11.md#ko32-6)　·　[自然色系 · Earth tones](atlas-11.md#ko32-7)　·　[霓虹配色 · Neon palette](atlas-11.md#ko32-8)　·　[无彩色 · Achromatic palette](atlas-11.md#ko32-9)　·　[局部留色 · Selective color](atlas-11.md#ko32-10)　·　[近中性色 · Near neutrals](atlas-11.md#ko32-11)　·　[饱和度对比 · Saturation contrast](atlas-11.md#ko32-12)　·　[固有色 · Local color](atlas-11.md#ko32-13)　·　[高饱和度 · High saturation](atlas-11.md#ko32-14)　·　[色相 · Hue](atlas-11.md#ko32-15)　·　[明度 · Value](atlas-11.md#ko32-16)　·　[饱和度 · Saturation](atlas-11.md#ko32-17)　·　[单色配色 · Monochromatic scheme](atlas-11.md#ko32-18)　·　[三等分配色 · Triadic scheme](atlas-11.md#ko32-19)　·　[双互补色 · Tetradic scheme](atlas-11.md#ko32-20)　·　[固有色与环境色 · Local and reflected color](atlas-11.md#ko32-21)　·　[色彩面积比 · Color proportion](atlas-11.md#ko32-22)　·　[同时对比 · Simultaneous contrast](atlas-11.md#ko32-23)　·　[色域 · Color gamut](atlas-11.md#ko32-24)

**商业图像 · Commercial imagery**　[商品展示照 · Packshot](atlas-12.md#ko39-1)　·　[主视觉 · Key visual · KV](atlas-12.md#ko39-2)　·　[细节图 · Detail shot](atlas-12.md#ko39-3)　·　[排字空间 · Copy space](atlas-12.md#ko39-6)　·　[创意简报 · Creative brief](atlas-12.md#ko39-7)　·　[品牌一致性 · Brand consistency](atlas-12.md#ko39-8)　·　[出血 · Bleed](atlas-12.md#ko39-9)　·　[视觉焦点 · Focal point](atlas-12.md#ko39-10)　·　[品牌色 · Brand color](atlas-12.md#ko39-11)　·　[主图与场景图 · Hero and lifestyle images](atlas-12.md#ko39-12)　·　[交付规格 · Delivery specifications](atlas-12.md#ko39-13)　·　[样张校对 · Proof review](atlas-12.md#ko39-14)　·　[视差误差 · Parallax error](atlas-06.md#ko15-8)　·　[正对取景 · Straight-on view](atlas-06.md#ko15-15)　·　[参照物 · Scale reference](atlas-06.md#ko15-25)　·　[尺寸图 · Dimension drawing](atlas-06.md#ko15-29)　·　[主图 · Hero image](atlas-07.md#ko15-59)　·　[场景图 · Lifestyle image](atlas-07.md#ko15-60)

<a id="k18-11"></a>

## 18.11　舞台服装与角色造型 · Costume and character styling

[原课示范 · Original exercise](studio-18.md#t18-11)　·　[本卷目录 · Contents](#toc)

根据剧本年代和角色身份选择造型依据，记录换场时的延续细节

Choose references based on period and character and log details for continuity

**检查材料 · Evidence**　近景可见的妆面边缘 · visible makeup edges in close-up

**本题重点 · Key decision**　[角色妆 · Character makeup](atlas-15.md#k18-11)

**同组术语 · Related terms**　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[平铺图 · Flat lay](atlas-15.md#k18-12)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**角色造型 · Character design**　[面部比例 · Facial proportions](atlas-11.md#ko34-1)　·　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[服装设计 · Costume design](atlas-11.md#ko34-4)　·　[角色转面图 · Character turnaround](atlas-11.md#ko34-11)　·　[设定表 · Model sheet](atlas-11.md#ko34-12)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[表情表 · Expression sheet](atlas-11.md#ko34-17)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[主体数量约束 · Subject count constraint](atlas-12.md#ko40-1)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)　·　[结构锁定 · Structure preservation](atlas-12.md#ko40-15)　·　[游戏概念设计 · Game concept art](atlas-12.md#ko39-4)　·　[概念关键帧 · Concept keyframe](atlas-12.md#ko39-5)

**人物动态 · Body mechanics**　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)

**视觉叙事 · Visual storytelling**　[情绪照明 · Mood lighting](atlas-12.md#ko37-1)　·　[视觉隔离 · Visual isolation](atlas-12.md#ko37-2)　·　[静态构图 · Static composition](atlas-12.md#ko37-3)　·　[信息延迟 · Withholding information](atlas-12.md#ko37-4)　·　[柔化处理 · Softening](atlas-12.md#ko37-5)　·　[视觉密度 · Visual density](atlas-12.md#ko37-6)　·　[梦境意象 · Dream imagery](atlas-12.md#ko37-7)　·　[紧凑取景 · Tight framing](atlas-12.md#ko37-8)　·　[视觉隐喻 · Visual metaphor](atlas-12.md#ko37-9)　·　[视觉张力 · Visual tension](atlas-12.md#ko37-10)　·　[潜台词 · Subtext](atlas-12.md#ko37-11)　·　[伏笔 · Foreshadowing](atlas-12.md#ko37-12)　·　[母题 · Motif](atlas-12.md#ko37-13)　·　[并置 · Juxtaposition](atlas-12.md#ko37-14)　·　[画外空间 · Offscreen space](atlas-12.md#ko37-15)　·　[时间省略 · Ellipsis](atlas-12.md#ko37-16)　·　[悬念 · Suspense](atlas-12.md#ko37-17)　·　[视觉反差 · Visual contrast](atlas-12.md#ko37-18)

<a id="k18-12"></a>

## 18.12　服装拍摄与型录 · Fashion lookbooks

[原课示范 · Original exercise](studio-18.md#t18-12)　·　[本卷目录 · Contents](#toc)

把衬衫熨平后从正上方拍摄

Steam the shirt flat then shoot straight from above

**检查材料 · Evidence**　深色背景下的商品边界 · product outline on dark ground

**本题重点 · Key decision**　[平铺图 · Flat lay](atlas-15.md#k18-12)

**同组术语 · Related terms**　[胶囊衣橱 · Capsule wardrobe](atlas-15.md#k18-01)　·　[场合着装 · Dress code](atlas-15.md#k18-02)　·　[撞色 · Clashing colors](atlas-15.md#k18-03)　·　[设计草图 · Fashion sketch](atlas-15.md#k18-04)　·　[围度 · Body measurement](atlas-15.md#k18-05)　·　[工艺单 · Tech pack](atlas-15.md#k18-06)　·　[叠戴 · Stacking](atlas-15.md#k18-10)　·　[发型参考图 · Hair reference image](atlas-15.md#k18-07)　·　[定妆 · Setting makeup](atlas-15.md#k18-08)　·　[跳色 · Accent color](atlas-15.md#k18-09)　·　[角色妆 · Character makeup](atlas-15.md#k18-11)

**术语辨析 · Compare terms**　[廓形 · Silhouette](atlas-22.md#kx18-1a)　·　[结构线 · Seam line](atlas-22.md#kx18-1b)　·　[克重 · Fabric weight](atlas-22.md#kx18-2a)　·　[垂坠感 · Drape](atlas-22.md#kx18-2b)　·　[腮红 · Blush](atlas-22.md#kx18-5a)　·　[修容 · Contour](atlas-22.md#kx18-5b)　·　[耳坠 · Earrings](atlas-22.md#kx18-7a)　·　[耳钉 · Ear studs](atlas-22.md#kx18-7b)　·　[定妆喷雾 · Setting spray](atlas-22.md#kx18-8a)　·　[散粉 · Loose powder](atlas-22.md#kx18-8b)

**品牌规范 · Brand applications**　[远距识别 · Distance recognition](atlas-01.md#ko3-1)　·　[小尺寸可辨性 · Small-size legibility](atlas-01.md#ko3-2)　·　[标志保护区 · Clear space](atlas-01.md#ko3-3)　·　[品牌联想 · Brand association](atlas-01.md#ko3-4)　·　[响应式标志 · Responsive logo](atlas-01.md#ko3-8)　·　[反白标志 · Reversed logo](atlas-01.md#ko3-9)　·　[视觉识别规范 · Visual identity guidelines](atlas-01.md#ko3-10)　·　[品类线索 · Category cue](atlas-01.md#ko3-12)　·　[字标 · Wordmark](atlas-01.md#ko3-14)　·　[样机展示 · Mockup](atlas-01.md#ko3-17)　·　[无提示识别 · Open-ended identification](atlas-01.md#ko3-18)　·　[版本冻结 · Design freeze](atlas-01.md#ko3-20)　·　[最小使用尺寸 · Minimum size](atlas-01.md#ko3-25)　·　[单色稿 · One-color artwork](atlas-01.md#ko3-26)　·　[矢量源文件 · Vector master](atlas-01.md#ko3-27)　·　[粗细对比 · Stroke contrast](atlas-01.md#ko3-54)　·　[横式组合 · Horizontal lockup](atlas-01.md#ko3-55)　·　[竖式组合 · Stacked lockup](atlas-01.md#ko3-56)　·　[品牌标准色 · Primary brand color](atlas-01.md#ko3-57)　·　[反差版 · High-contrast variant](atlas-01.md#ko3-58)　·　[烫箔 · Foil stamping](atlas-01.md#ko3-59)　·　[压凹 · Debossing](atlas-01.md#ko3-60)　·　[刺绣数字化 · Embroidery digitizing](atlas-01.md#ko3-61)　·　[图标母版 · Master icon](atlas-01.md#ko3-62)　·　[栅格化 · Rasterization](atlas-01.md#ko3-63)　·　[主视觉 · Key visual · KV](atlas-12.md#ko39-2)　·　[创意简报 · Creative brief](atlas-12.md#ko39-7)　·　[品牌一致性 · Brand consistency](atlas-12.md#ko39-8)　·　[品牌色 · Brand color](atlas-12.md#ko39-11)　·　[版本控制 · Version control](atlas-01.md#ko2-10)　·　[受众细分 · Audience segmentation](atlas-01.md#ko2-11)　·　[传播语境 · Distribution context](atlas-01.md#ko2-12)

**摄影表达 · Photographic styles**　[自然主义摄影 · Naturalistic photography](atlas-10.md#ko24-1)　·　[纪实摄影 · Documentary photography](atlas-10.md#ko24-2)　·　[场面调度 · Mise-en-scène](atlas-10.md#ko24-3)　·　[黑色电影 · Film noir](atlas-10.md#ko24-4)　·　[高明度配色 · High-value palette](atlas-10.md#ko24-5)　·　[商业摄影 · Commercial photography](atlas-10.md#ko24-6)　·　[时装摄影 · Fashion photography](atlas-10.md#ko24-7)　·　[环境肖像 · Environmental portrait](atlas-10.md#ko24-8)　·　[街头摄影 · Street photography](atlas-10.md#ko24-9)　·　[静物摄影 · Still-life photography](atlas-10.md#ko24-10)　·　[微缩摄影 · Miniature photography](atlas-10.md#ko24-11)　·　[建筑摄影 · Architectural photography](atlas-10.md#ko24-12)　·　[纪实肖像 · Documentary portrait](atlas-10.md#ko24-13)　·　[生活方式摄影 · Lifestyle photography](atlas-10.md#ko24-14)　·　[平铺摄影 · Flat lay](atlas-10.md#ko24-15)　·　[长曝光夜景 · Night light trails](atlas-10.md#ko24-16)　·　[远距离观察 · Distant viewpoint](atlas-11.md#ko27-1)　·　[斜侧机位 · Oblique view](atlas-11.md#ko27-2)　·　[背面机位 · Rear view](atlas-11.md#ko27-3)　·　[过肩镜头 · Over-the-shoulder shot · OTS](atlas-11.md#ko27-4)　·　[主观镜头 · Point-of-view shot · POV](atlas-11.md#ko27-5)　·　[由内向外取景 · Interior looking out](atlas-11.md#ko27-6)　·　[水面机位 · Water-level shot](atlas-11.md#ko27-7)　·　[视平机位 · Eye level](atlas-11.md#ko27-8)　·　[仰拍 · Low angle](atlas-11.md#ko27-9)　·　[俯拍 · High angle](atlas-11.md#ko27-10)　·　[垂直顶拍 · Overhead shot](atlas-11.md#ko27-11)　·　[贴地平拍 · Level ground shot](atlas-11.md#ko27-12)　·　[荷兰角 · Dutch angle](atlas-11.md#ko27-13)

**布光 · Lighting setups**　[伦勃朗光 · Rembrandt lighting](atlas-11.md#ko30-1)　·　[蝴蝶光／派拉蒙光 · Butterfly · Paramount lighting](atlas-11.md#ko30-2)　·　[分割光 · Split lighting](atlas-11.md#ko30-3)　·　[环形光／环状鼻影 · Loop lighting](atlas-11.md#ko30-4)　·　[三点布光 · Three-point lighting](atlas-11.md#ko30-5)　·　[顺光 · Frontal lighting](atlas-11.md#ko30-6)　·　[前侧光 · Three-quarter front light](atlas-11.md#ko30-7)　·　[正侧光 · Side lighting](atlas-11.md#ko30-8)　·　[侧逆光 · Three-quarter backlight](atlas-11.md#ko30-9)　·　[逆光 · Backlighting](atlas-11.md#ko30-10)　·　[顶光 · Top lighting](atlas-11.md#ko30-11)　·　[底光 · Underlighting](atlas-11.md#ko30-12)　·　[轮廓光 · Rim lighting](atlas-11.md#ko30-13)　·　[主光 · Key light](atlas-11.md#ko30-14)　·　[辅光 · Fill light](atlas-11.md#ko30-15)　·　[背景光 · Background light](atlas-11.md#ko30-16)　·　[发丝光 · Hair light](atlas-11.md#ko30-17)　·　[眼神光 · Catchlight](atlas-11.md#ko30-18)　·　[宽面光 · Broad lighting](atlas-11.md#ko30-19)　·　[窄面光 · Short lighting](atlas-11.md#ko30-20)　·　[贝壳光 · Clamshell lighting](atlas-11.md#ko30-21)　·　[交叉布光 · Cross lighting](atlas-11.md#ko30-22)　·　[硬质侧逆光 · Hard kicker](atlas-11.md#ko30-23)　·　[遮扉 · Barn doors](atlas-11.md#ko30-24)　·　[柔光箱 · Softbox](atlas-11.md#ko30-25)　·　[蜂巢控光 · Grid](atlas-11.md#ko30-26)

**版式与信息层次 · Layout and hierarchy**　[远距可读性 · Distance legibility](atlas-01.md#ko2-1)　·　[裁切安全区 · Crop-safe area](atlas-01.md#ko2-2)　·　[独立文案 · Self-contained copy](atlas-01.md#ko2-3)　·　[信息层级 · Visual hierarchy](atlas-01.md#ko2-4)　·　[网格系统 · Grid system](atlas-01.md#ko2-5)　·　[视觉隐喻 · Visual metaphor](atlas-01.md#ko2-6)　·　[视觉动线 · Visual flow](atlas-01.md#ko2-7)　·　[明度对比 · Luminance contrast](atlas-01.md#ko2-8)　·　[行动号召 · Call to action · CTA](atlas-01.md#ko2-9)　·　[版式适配 · Layout adaptation](atlas-01.md#ko2-14)　·　[灰度校样 · Grayscale proof](atlas-01.md#ko2-15)　·　[双语排版 · Bilingual typography](atlas-01.md#ko2-18)　·　[留白 · White space](atlas-01.md#ko2-24)　·　[对比度 · Contrast ratio](atlas-01.md#ko2-25)　·　[基线网格 · Baseline grid](atlas-01.md#ko2-28)　·　[孤行 · Orphan line](atlas-01.md#ko2-32)　·　[分栏 · Columns](atlas-01.md#ko2-44)　·　[栏间距 · Gutter](atlas-01.md#ko2-45)　·　[版心 · Type area](atlas-01.md#ko2-46)　·　[模块网格 · Modular grid](atlas-01.md#ko2-47)　·　[跨栏 · Column span](atlas-01.md#ko2-48)　·　[邻近原则 · Proximity](atlas-01.md#ko2-49)　·　[相似原则 · Similarity](atlas-01.md#ko2-50)　·　[视觉节奏 · Visual rhythm](atlas-01.md#ko2-51)　·　[方向线索 · Directional cue](atlas-01.md#ko2-52)　·　[焦点顺序 · Focus order](atlas-04.md#ko8-57)　·　[阅读顺序 · Reading order](atlas-04.md#ko8-58)　·　[冗余编码 · Redundant encoding](atlas-04.md#ko8-59)　·　[标注线 · Leader line](atlas-04.md#ko8-60)　·　[强调色 · Accent color](atlas-04.md#ko8-61)

<a id="k19-01"></a>

## 19.01　戏剧角色分析与试镜 · Character study and auditions

[原课示范 · Original exercise](studio-19.md#t19-01)　·　[本卷目录 · Contents](#toc)

对照人物目标找出每句台词背后的真实意图

Match each line to the character’s objective and hidden intent

**检查材料 · Evidence**　台词与真实目的的冲突 · words versus intention

**本题重点 · Key decision**　[潜台词 · Subtext](atlas-15.md#k19-01)

**同组术语 · Related terms**　[节拍 · Beat](atlas-15.md#k19-02)　·　[队形 · Formation](atlas-15.md#k19-03)　·　[走位图 · Blocking diagram](atlas-15.md#k19-04)　·　[道具清单 · Prop list](atlas-15.md#k19-05)　·　[提示表 · Cue sheet](atlas-15.md#k19-06)　·　[舞台监督 · Stage manager](atlas-15.md#k19-07)

**术语辨析 · Compare terms**　[角色弧光 · Character arc](atlas-22.md#kx19-1a)　·　[人物小传 · Character biography](atlas-22.md#kx19-1b)　·　[台词重音 · Emphasis](atlas-22.md#kx19-2a)　·　[语气色彩 · Vocal coloration](atlas-22.md#kx19-2b)　·　[排练稿 · Rehearsal script](atlas-22.md#kx19-3a)　·　[演出本 · Performance script](atlas-22.md#kx19-3b)　·　[道具 · Prop](atlas-22.md#kx19-5a)　·　[布景 · Set scenery](atlas-22.md#kx19-5b)　·　[灯光提示 · Lighting cue](atlas-22.md#kx19-6a)　·　[音响提示 · Audio cue](atlas-22.md#kx19-6b)　·　[借展 · Loan exhibition](atlas-22.md#kx19-7a)　·　[巡回展 · Touring exhibition](atlas-22.md#kx19-7b)　·　[展签 · Label](atlas-22.md#kx19-8a)　·　[导览词 · Docent script](atlas-22.md#kx19-8b)

**小说叙述 · Fiction techniques**　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[第一人称 · First person](atlas-02.md#ko4-46)　·　[第三人称限知 · Third-person limited](atlas-02.md#ko4-47)　·　[全知视角 · Omniscient narration](atlas-02.md#ko4-48)　·　[不可靠叙述者 · Unreliable narrator](atlas-02.md#ko4-49)　·　[倒叙 · Flashback](atlas-02.md#ko4-50)　·　[预叙 · Flashforward](atlas-02.md#ko4-51)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[戏剧反讽 · Dramatic irony](atlas-02.md#ko4-53)　·　[场景 · Scene](atlas-02.md#ko4-54)　·　[叙事概述 · Narrative summary](atlas-02.md#ko4-55)　·　[母题 · Motif](atlas-02.md#ko4-57)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**访谈技巧 · Interviewing**　[行为回溯 · Retrospective probing](atlas-06.md#ko14-1)　·　[筛选题 · Screener question](atlas-06.md#ko14-4)　·　[知情同意 · Informed consent](atlas-06.md#ko14-5)　·　[记忆线索 · Recall cue](atlas-06.md#ko14-6)　·　[诱导性问题 · Leading question](atlas-06.md#ko14-7)　·　[跳题逻辑 · Skip logic](atlas-06.md#ko14-8)　·　[退出权 · Right to withdraw](atlas-06.md#ko14-12)　·　[回忆偏差 · Recall bias](atlas-06.md#ko14-13)　·　[中性追问 · Neutral probe](atlas-06.md#ko14-14)　·　[复合问题 · Double-barreled question](atlas-06.md#ko14-15)　·　[转录缺口 · Transcript gap](atlas-06.md#ko14-16)　·　[参与者说明 · Participant information](atlas-06.md#ko14-22)　·　[关键事件法 · Critical incident technique](atlas-06.md#ko14-23)　·　[社会赞许偏差 · Social desirability bias](atlas-06.md#ko14-24)　·　[追问 · Probe](atlas-06.md#ko14-25)　·　[逐字稿 · Verbatim transcript](atlas-06.md#ko14-26)　·　[访谈提纲 · Discussion guide](atlas-06.md#ko14-28)　·　[受访者核对 · Member checking](atlas-06.md#ko14-29)　·　[破冰题 · Warm-up question](atlas-06.md#ko14-42)　·　[漏斗式提问 · Funneling](atlas-06.md#ko14-43)　·　[镜像追问 · Mirroring](atlas-06.md#ko14-44)　·　[阶梯追问 · Laddering](atlas-06.md#ko14-45)　·　[沉默探问 · Silent probe](atlas-06.md#ko14-46)　·　[对比提问 · Contrast question](atlas-06.md#ko14-47)　·　[澄清探问 · Clarification probe](atlas-06.md#ko14-48)　·　[关键时间线 · Event timeline](atlas-06.md#ko14-49)　·　[假设性提问 · Hypothetical question](atlas-06.md#ko14-50)　·　[双重否定 · Double negative](atlas-06.md#ko14-51)　·　[流失访谈 · Churn interview](atlas-06.md#ko14-3)

<a id="k19-02"></a>

## 19.02　台词节奏与表演排练 · Line delivery and rehearsal

[原课示范 · Original exercise](studio-19.md#t19-02)　·　[本卷目录 · Contents](#toc)

在台词下标出每次目标转换的位置

Mark every point where the character’s goal shifts

**检查材料 · Evidence**　目标转变的首句 · first line of changed intention

**本题重点 · Key decision**　[节拍 · Beat](atlas-15.md#k19-02)

**同组术语 · Related terms**　[潜台词 · Subtext](atlas-15.md#k19-01)　·　[队形 · Formation](atlas-15.md#k19-03)　·　[走位图 · Blocking diagram](atlas-15.md#k19-04)　·　[道具清单 · Prop list](atlas-15.md#k19-05)　·　[提示表 · Cue sheet](atlas-15.md#k19-06)　·　[舞台监督 · Stage manager](atlas-15.md#k19-07)

**术语辨析 · Compare terms**　[角色弧光 · Character arc](atlas-22.md#kx19-1a)　·　[人物小传 · Character biography](atlas-22.md#kx19-1b)　·　[台词重音 · Emphasis](atlas-22.md#kx19-2a)　·　[语气色彩 · Vocal coloration](atlas-22.md#kx19-2b)　·　[排练稿 · Rehearsal script](atlas-22.md#kx19-3a)　·　[演出本 · Performance script](atlas-22.md#kx19-3b)　·　[道具 · Prop](atlas-22.md#kx19-5a)　·　[布景 · Set scenery](atlas-22.md#kx19-5b)　·　[灯光提示 · Lighting cue](atlas-22.md#kx19-6a)　·　[音响提示 · Audio cue](atlas-22.md#kx19-6b)　·　[借展 · Loan exhibition](atlas-22.md#kx19-7a)　·　[巡回展 · Touring exhibition](atlas-22.md#kx19-7b)　·　[展签 · Label](atlas-22.md#kx19-8a)　·　[导览词 · Docent script](atlas-22.md#kx19-8b)

**小说叙述 · Fiction techniques**　[悬念式开头 · Curiosity lead](atlas-02.md#ko4-23)　·　[第一人称 · First person](atlas-02.md#ko4-46)　·　[第三人称限知 · Third-person limited](atlas-02.md#ko4-47)　·　[全知视角 · Omniscient narration](atlas-02.md#ko4-48)　·　[不可靠叙述者 · Unreliable narrator](atlas-02.md#ko4-49)　·　[倒叙 · Flashback](atlas-02.md#ko4-50)　·　[预叙 · Flashforward](atlas-02.md#ko4-51)　·　[伏笔 · Foreshadowing](atlas-02.md#ko4-52)　·　[戏剧反讽 · Dramatic irony](atlas-02.md#ko4-53)　·　[场景 · Scene](atlas-02.md#ko4-54)　·　[叙事概述 · Narrative summary](atlas-02.md#ko4-55)　·　[潜台词 · Subtext](atlas-02.md#ko4-56)　·　[母题 · Motif](atlas-02.md#ko4-57)　·　[前提 · Premise](atlas-02.md#ko6-33)　·　[诱发事件 · Inciting incident](atlas-02.md#ko6-34)　·　[悬念 · Suspense](atlas-02.md#ko6-35)　·　[转折点 · Turning point](atlas-03.md#ko6-36)　·　[铺垫与兑现 · Setup and payoff](atlas-03.md#ko6-37)　·　[反应镜头 · Reaction shot](atlas-03.md#ko6-38)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)

**声画关系 · Picture and sound**　[画外解说 · Voice-over · VO](atlas-02.md#ko6-3)　·　[字幕安全区 · Title-safe area](atlas-02.md#ko6-8)　·　[声画同步 · Sound synchronization](atlas-02.md#ko6-9)　·　[口播时长 · Read time](atlas-02.md#ko6-15)　·　[现场声 · Production sound](atlas-02.md#ko6-16)　·　[字幕时长 · Caption duration](atlas-02.md#ko6-25)　·　[拟音 · Foley](atlas-02.md#ko6-26)　·　[声音先入 · J-cut](atlas-03.md#ko6-57)　·　[声音延续 · L-cut](atlas-03.md#ko6-58)　·　[声音桥 · Sound bridge](atlas-03.md#ko6-59)　·　[环境底声 · Room tone](atlas-03.md#ko6-60)　·　[画内声 · Onscreen sound](atlas-03.md#ko6-61)　·　[画外声 · Offscreen sound](atlas-03.md#ko6-62)　·　[时间码 · Timecode](atlas-03.md#ko6-63)　·　[帧率 · Frame rate](atlas-03.md#ko6-64)　·　[锁画 · Picture lock](atlas-03.md#ko6-68)

**演讲与答疑 · Speaking and Q&A**　[论证链 · Chain of reasoning](atlas-03.md#ko8-5)　·　[结论式标题 · Action title](atlas-03.md#ko8-6)　·　[时间分配 · Time budget](atlas-03.md#ko8-9)　·　[备用页 · Backup slides](atlas-03.md#ko8-10)　·　[告知型演示 · Informative presentation](atlas-03.md#ko8-11)　·　[听众分析 · Audience analysis](atlas-03.md#ko8-12)　·　[回扣主旨 · Bridging](atlas-03.md#ko8-16)　·　[不确定性披露 · Uncertainty disclosure](atlas-03.md#ko8-17)　·　[决策摘要 · Executive summary](atlas-03.md#ko8-21)　·　[金字塔结构 · Pyramid structure](atlas-03.md#ko8-22)　·　[讲者备注 · Speaker notes](atlas-03.md#ko8-26)　·　[附录 · Appendix](atlas-03.md#ko8-27)　·　[渐进呈现 · Progressive disclosure](atlas-03.md#ko8-31)　·　[无提示回忆测试 · Unaided recall test](atlas-03.md#ko8-32)　·　[情境冲突问题答案 · SCQA](atlas-03.md#ko8-33)　·　[故事线 · Storyline](atlas-03.md#ko8-34)　·　[故事板 · Storyboard](atlas-03.md#ko8-35)　·　[路标语 · Signposting](atlas-03.md#ko8-36)　·　[关键问题 · Governing question](atlas-03.md#ko8-37)　·　[执行建议 · Recommendation](atlas-03.md#ko8-38)　·　[反事实情景 · Counterfactual scenario](atlas-03.md#ko8-39)　·　[问答预演 · Q&A rehearsal](atlas-03.md#ko8-40)　·　[电梯陈述 · Elevator pitch](atlas-03.md#ko8-41)　·　[讲义版 · Handout](atlas-04.md#ko8-63)

<a id="k19-03"></a>

## 19.03　舞蹈编排与队形 · Choreography and formations

[原课示范 · Original exercise](studio-19.md#t19-03)　·　[本卷目录 · Contents](#toc)

用俯视图画出每个八拍的站位变化

Draw top-view diagrams for position changes in each eight-count

**检查材料 · Evidence**　缺位后的间距与重心 · spacing and balance after absence

**本题重点 · Key decision**　[队形 · Formation](atlas-15.md#k19-03)

**同组术语 · Related terms**　[潜台词 · Subtext](atlas-15.md#k19-01)　·　[节拍 · Beat](atlas-15.md#k19-02)　·　[走位图 · Blocking diagram](atlas-15.md#k19-04)　·　[道具清单 · Prop list](atlas-15.md#k19-05)　·　[提示表 · Cue sheet](atlas-15.md#k19-06)　·　[舞台监督 · Stage manager](atlas-15.md#k19-07)

**术语辨析 · Compare terms**　[角色弧光 · Character arc](atlas-22.md#kx19-1a)　·　[人物小传 · Character biography](atlas-22.md#kx19-1b)　·　[台词重音 · Emphasis](atlas-22.md#kx19-2a)　·　[语气色彩 · Vocal coloration](atlas-22.md#kx19-2b)　·　[排练稿 · Rehearsal script](atlas-22.md#kx19-3a)　·　[演出本 · Performance script](atlas-22.md#kx19-3b)　·　[道具 · Prop](atlas-22.md#kx19-5a)　·　[布景 · Set scenery](atlas-22.md#kx19-5b)　·　[灯光提示 · Lighting cue](atlas-22.md#kx19-6a)　·　[音响提示 · Audio cue](atlas-22.md#kx19-6b)　·　[借展 · Loan exhibition](atlas-22.md#kx19-7a)　·　[巡回展 · Touring exhibition](atlas-22.md#kx19-7b)　·　[展签 · Label](atlas-22.md#kx19-8a)　·　[导览词 · Docent script](atlas-22.md#kx19-8b)

**人物动态 · Body mechanics**　[面部表情 · Facial expression](atlas-11.md#ko34-2)　·　[剪影设计 · Silhouette design](atlas-11.md#ko34-3)　·　[动态线 · Line of action](atlas-11.md#ko34-5)　·　[透视缩短 · Foreshortening](atlas-11.md#ko34-6)　·　[动作相位 · Action phase](atlas-11.md#ko34-7)　·　[躯干扭转 · Torso twist](atlas-11.md#ko34-8)　·　[动作分解 · Action breakdown](atlas-11.md#ko34-9)　·　[跟随动作 · Follow-through](atlas-11.md#ko34-10)　·　[对立式平衡 · Contrapposto](atlas-11.md#ko34-13)　·　[预备动作 · Anticipation](atlas-11.md#ko34-14)　·　[重心 · Center of gravity](atlas-11.md#ko34-15)　·　[剪影测试 · Silhouette test](atlas-11.md#ko34-16)　·　[动作弧线 · Motion arc](atlas-11.md#ko34-18)　·　[负重褶皱 · Tension folds](atlas-11.md#ko34-19)　·　[接触点 · Contact points](atlas-12.md#ko40-6)　·　[解剖结构 · Anatomy](atlas-12.md#ko40-12)

**构图 · Composition**　[主体突出 · Subject emphasis](atlas-10.md#ko25-9)　·　[建筑立面构图 · Facade composition](atlas-10.md#ko25-10)　·　[静物构图 · Still-life composition](atlas-10.md#ko25-11)　·　[环境主导构图 · Environmental framing](atlas-10.md#ko25-12)　·　[中心构图 · Central composition](atlas-10.md#ko25-13)　·　[三分法 · Rule of thirds](atlas-10.md#ko25-14)　·　[对称构图 · Symmetry](atlas-10.md#ko25-15)　·　[对角线构图 · Diagonal composition](atlas-10.md#ko25-16)　·　[三角构图 · Triangular composition](atlas-10.md#ko25-17)　·　[框中框 · Frame within a frame](atlas-10.md#ko25-18)　·　[负空间 · Negative space](atlas-10.md#ko25-19)　·　[反射构图 · Reflection composition](atlas-10.md#ko25-20)　·　[节奏与破格 · Repetition and interruption](atlas-10.md#ko25-21)　·　[开放式构图 · Open composition](atlas-10.md#ko25-22)　·　[黄金螺旋 · Golden spiral](atlas-10.md#ko25-23)　·　[引导线 · Leading lines](atlas-10.md#ko25-24)　·　[S形构图 · S-curve](atlas-10.md#ko25-25)　·　[明度对比 · Value contrast](atlas-10.md#ko25-26)　·　[色彩对比 · Color contrast](atlas-10.md#ko25-27)　·　[视线引导 · Gaze cueing](atlas-10.md#ko25-28)　·　[消失点 · Vanishing point](atlas-10.md#ko25-29)　·　[平面化构图 · Planar composition](atlas-10.md#ko25-30)　·　[空间分层 · Depth planes](atlas-10.md#ko25-31)　·　[遮挡关系 · Occlusion](atlas-10.md#ko25-32)　·　[空气透视 · Atmospheric perspective](atlas-10.md#ko25-33)　·　[上方负空间 · Upper negative space](atlas-10.md#ko25-34)　·　[侧向负空间 · Lateral negative space](atlas-10.md#ko25-35)　·　[满版构图 · Full bleed](atlas-10.md#ko25-36)　·　[视觉重心 · Visual center of gravity](atlas-10.md#ko25-37)　·　[视觉重量 · Visual weight](atlas-10.md#ko25-38)　·　[一点透视 · One-point perspective](atlas-10.md#ko25-39)　·　[两点透视 · Two-point perspective](atlas-10.md#ko25-40)　·　[三点透视 · Three-point perspective](atlas-10.md#ko25-41)　·　[视平线 · Horizon line](atlas-10.md#ko25-42)　·　[引导空间 · Lead room](atlas-10.md#ko25-43)　·　[切线 · Tangency](atlas-10.md#ko25-44)　·　[非对称平衡 · Asymmetrical balance](atlas-10.md#ko25-45)　·　[黄金分割 · Golden section](atlas-10.md#ko25-46)　·　[放射构图 · Radial composition](atlas-10.md#ko25-47)　·　[层叠构图 · Layering](atlas-10.md#ko25-48)　·　[明暗块面 · Notan](atlas-10.md#ko25-49)

**分镜规划 · Shot planning**　[出镜口播 · Piece to camera](atlas-02.md#ko6-1)　·　[俯拍演示 · Overhead demonstration](atlas-02.md#ko6-2)　·　[画外解说 · Voice-over · VO](atlas-02.md#ko6-3)　·　[节拍表 · Beat sheet](atlas-02.md#ko6-5)　·　[插入镜头 · Insert shot](atlas-02.md#ko6-6)　·　[银幕方向 · Screen direction](atlas-02.md#ko6-7)　·　[拍摄清单 · Shot list](atlas-02.md#ko6-10)　·　[动作调度 · Blocking](atlas-02.md#ko6-11)　·　[固定顶拍 · Locked overhead shot](atlas-02.md#ko6-13)　·　[轴线原则 · 180-degree rule](atlas-02.md#ko6-14)　·　[保底主镜头 · Master shot](atlas-02.md#ko6-17)　·　[视觉叙事 · Visual storytelling](atlas-02.md#ko6-19)　·　[重新取景 · Reframing](atlas-02.md#ko6-20)　·　[动作节拍 · Action beat](atlas-02.md#ko6-22)　·　[辅助画面 · B-roll](atlas-02.md#ko6-23)　·　[分镜图 · Storyboard](atlas-02.md#ko6-27)　·　[场记板信息 · Slate metadata](atlas-02.md#ko6-32)　·　[场面调度 · Mise-en-scène](atlas-03.md#ko6-39)　·　[视觉省略 · Visual ellipsis](atlas-03.md#ko6-40)　·　[建立镜头 · Establishing shot](atlas-03.md#ko6-41)　·　[再建立镜头 · Re-establishing shot](atlas-03.md#ko6-42)　·　[主观镜头 · Point-of-view shot](atlas-03.md#ko6-43)　·　[越肩镜头 · Over-the-shoulder shot](atlas-03.md#ko6-44)　·　[场记连续性 · Continuity logging](atlas-03.md#ko6-45)
