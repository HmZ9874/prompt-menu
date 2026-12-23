<a id="zh"></a>

**简体中文** · [English ↓](#english)

[人物设计与动作](13-character.md) · [全部选项](README.md) · [材质表现](15-materials.md)

# 14　环境与天气

> [本页术语表](#zh-terms) · [直接看提示词](#zh-14-01) · [全库术语索引](../../../TERMS.md#zh-a14)

如何让不同距离的景物属于同一片天气？

**让空气和地形连贯**　[建筑](#zh-14-01) · [地形](#zh-14-02) · [植被](#zh-14-03) · [毛毛雨](#zh-14-04) · [暴雨](#zh-14-05) · [雨后薄雾](#zh-14-06) · [雨刚停、屋檐滴水](#zh-14-07) · [风把雨吹斜](#zh-14-08)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [建筑形态](#zh-14-01) | Architectural form | 用体块、屋顶和开口表达建筑特征。 | 建筑 |
| [地形起伏](#zh-14-02) | Relief | 空间中地面高度的变化。 | 地形 |
| [植被层次](#zh-14-03) | Vegetation layers | 用地被、灌木和乔木区分高度。 | 植被 |
| [毛毛雨](#zh-14-04) | Drizzle | 细小密集的水滴形成轻薄雨幕。 | 毛毛雨 |
| [雨幕](#zh-14-05) | Rain curtain | 密集雨丝共同降低远景可见度。 | 暴雨 |
| [薄雾](#zh-14-06) | Mist | 悬浮水滴让远景变浅、边缘变软。 | 雨后薄雾 |
| [残留水迹](#zh-14-07) | Residual moisture | 通过滴水和湿斑暗示刚刚结束的降雨。 | 雨刚停、屋檐滴水 |
| [风向线索](#zh-14-08) | Wind cues | 用雨丝、衣摆和树枝的共同倾向表达风向。 | 风把雨吹斜 |

<a id="zh-more"></a>

**相关术语**　用于补充条件或分辨近义概念。

| 补充概念 | English | 白话解释 |
| --- | --- | --- |
| 地平轮廓 | Skyline | 建筑或地形与天空交界的连续外形。 |
| 尺度参照 | Scale reference | 用已知大小的物体交代环境尺度。 |
| 能见度 | Visibility | 当前条件下可以辨识物体的距离。 |
| 积云 | Cumulus | 底部相对平坦、顶部呈团块的云。 |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../../TERMS.md#zh-a14)

## 河谷里的小村庄

高处远景看地形，降到桥头看雨滴。天气改变时一起检查能见度、地面含水和植物受风方向。地图用途应保留道路节点，浓雾只放远山。

> 让风向、影向、水位跨景别一致。做建筑说明时减弱浓雾。

<a id="zh-14-01"></a>

### 14-01　建筑

[English](#en-14-01) · [本章目录](#zh)

**建筑形态 · Architectural form**　用体块、屋顶和开口表达建筑特征。　[术语表](#zh-terms)

**怎么选**　石屋沿坡分层。想换成「河流沿谷底弯曲」，看[地形](14-environment.md#zh-14-02)。

**初阶**

```text
河谷里的小村庄。石屋沿坡分层。
```

**中阶**

```text
河谷里的小村庄。石屋沿坡分层。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
石屋沿坡分层。屋脊错落，门前台阶接山路，低处墙脚有水线。
```

**专业判断**　接地构件说明地势。台阶数量随高差变化，建筑才能显得嵌在山地上。

**调整与取舍**　房子悬空就补挡墙。

<a id="zh-14-02"></a>

### 14-02　地形

[English](#en-14-02) · [本章目录](#zh)

**地形起伏 · Relief**　空间中地面高度的变化。　[术语表](#zh-terms)

**怎么选**　河流沿谷底弯曲。想换成「石屋沿坡分层」，看[建筑](14-environment.md#zh-14-01)。

**初阶**

```text
河谷里的小村庄。河流沿谷底弯曲。
```

**中阶**

```text
河谷里的小村庄。河流沿谷底弯曲。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
河流沿谷底弯曲。外弯陡岸露岩，内弯浅滩积沙，山嘴相互遮挡。
```

**专业判断**　侵蚀和堆积暗示流向变化。近岸遮住下一道河弯能暗示地形在画外继续延伸。

**调整与取舍**　像水渠就打破等宽。

<a id="zh-14-03"></a>

### 14-03　植被

[English](#en-14-03) · [本章目录](#zh)

**植被层次 · Vegetation layers**　用地被、灌木和乔木区分高度。　[术语表](#zh-terms)

**怎么选**　柳树沿水岸成群。想换成「河流沿谷底弯曲」，看[地形](14-environment.md#zh-14-02)。

**初阶**

```text
河谷里的小村庄。柳树沿水岸成群。
```

**中阶**

```text
河谷里的小村庄。柳树沿水岸成群。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
柳树沿水岸成群。浅滩长芦苇，坡顶树疏，近叶有缺口，远林并为块面。
```

**专业判断**　水分和距离影响分布与细节。分组疏密比平均撒满树更能说明哪里有水源。

**调整与取舍**　像复制就改变树高。

<a id="zh-14-04"></a>

### 14-04　毛毛雨

[English](#en-14-04) · [本章目录](#zh)

**毛毛雨 · Drizzle**　细小密集的水滴形成轻薄雨幕。　[术语表](#zh-terms)

**怎么选**　暗树前有细短雨线。想换成「屋檐连成水帘」，看[暴雨](14-environment.md#zh-14-05)。

**初阶**

```text
河谷里的小村庄。暗树前有细短雨线。
```

**中阶**

```text
河谷里的小村庄。暗树前有细短雨线。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
暗树前有细短雨线。水面散落小圆纹，远山仍清楚，天空前几乎看不见雨。
```

**专业判断**　细雨靠背景反差。细雨在天空前亮度差太小，暗树才给水线提供背景。

**调整与取舍**　像雪就缩短并压暗亮点。

<a id="zh-14-05"></a>

### 14-05　暴雨

[English](#en-14-05) · [本章目录](#zh)

**雨幕 · Rain curtain**　密集雨丝共同降低远景可见度。　[术语表](#zh-terms)

**怎么选**　屋檐连成水帘。想换成「暗树前有细短雨线」，看[毛毛雨](14-environment.md#zh-14-04)。

**初阶**

```text
河谷里的小村庄。屋檐连成水帘。
```

**中阶**

```text
河谷里的小村庄。屋檐连成水帘。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
屋檐连成水帘。石桥远端在灰雨里消失，岸边溅白水，前景伞面仍清楚。
```

**专业判断**　遮挡随距离累积。从近伞到远桥要逐级减弱反差，暴雨的厚度才有尺度。

**调整与取舍**　全糊时恢复最近物体。

<a id="zh-14-06"></a>

### 14-06　雨后薄雾

[English](#en-14-06) · [本章目录](#zh)

**薄雾 · Mist**　悬浮水滴让远景变浅、边缘变软。　[术语表](#zh-terms)

**怎么选**　雾贴着河面飘。想换成「雨停后瓦尖仍滴水」，看[雨刚停、屋檐滴水](14-environment.md#zh-14-07)。

**初阶**

```text
河谷里的小村庄。雾贴着河面飘。
```

**中阶**

```text
河谷里的小村庄。雾贴着河面飘。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
雾贴着河面飘。桥墩底部隐去，桥栏还清楚，柳叶滴水，空中无雨线。
```

**专业判断**　雾高说明所在平面。露出的桥栏给雾层一个高度上限，水面与天空才分得开。

**调整与取舍**　像烟就拉平上沿。

<a id="zh-14-07"></a>

### 14-07　雨刚停、屋檐滴水

[English](#en-14-07) · [本章目录](#zh)

**残留水迹 · Residual moisture**　通过滴水和湿斑暗示刚刚结束的降雨。　[术语表](#zh-terms)

**怎么选**　雨停后瓦尖仍滴水。想换成「雾贴着河面飘」，看[雨后薄雾](14-environment.md#zh-14-06)。

**初阶**

```text
河谷里的小村庄。雨停后瓦尖仍滴水。
```

**中阶**

```text
河谷里的小村庄。雨停后瓦尖仍滴水。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
雨停后瓦尖仍滴水。只在檐角下出现连续水珠，其他地方是平静倒影。
```

**专业判断**　残留水迹交代时间。屋顶汇水在雨停后还会滴落，和静水面对照能说明先后。

**调整与取舍**　仍像下雨就限定落点。

<a id="zh-14-08"></a>

### 14-08　风把雨吹斜

[English](#en-14-08) · [本章目录](#zh)

**风向线索 · Wind cues**　用雨丝、衣摆和树枝的共同倾向表达风向。　[术语表](#zh-terms)

**怎么选**　雨向右下飞。想换成「暗树前有细短雨线」，看[毛毛雨](14-environment.md#zh-14-04)。

**初阶**

```text
河谷里的小村庄。雨向右下飞。
```

**中阶**

```text
河谷里的小村庄。雨向右下飞。环境概念图，前景柳树，中景石桥，远景山坡。
```

**高阶**

```text
河谷里的小村庄。环境概念图，前景柳树，中景石桥，远景山坡。
雨向右下飞。柳条和旗帜同向右偏，背风屋墙保持较干，近处雨线最长。
```

**专业判断**　同向线索证明风力。密集斜线会遮住建筑轮廓，背风墙可作为安静的对照面。

**调整与取舍**　若矛盾先统一旗向。

[人物设计与动作](13-character.md) · [全部选项](README.md) · [材质表现](15-materials.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Character and gesture](13-character.md#english) · [All options](README.md#english) · [Material studies](15-materials.md#english)

# 14　Place and weather

> [Glossary](#en-terms) · [Jump to prompts](#en-14-01) · [All terms](../../../TERMS.md#en-a14)

How do different distances share one climate?

**Connect terrain and atmosphere**　[Architecture](#en-14-01) · [Terrain](#en-14-02) · [Vegetation](#en-14-03) · [Drizzle](#en-14-04) · [Downpour](#en-14-05) · [Mist after rain](#en-14-06) · [Dripping eaves](#en-14-07) · [Windblown rain](#en-14-08)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Architectural form](#en-14-01) | 建筑形态 | Masses, roofs and openings identify a building. | Architecture |
| [Relief](#en-14-02) | 地形起伏 | Changes in ground elevation across space. | Terrain |
| [Vegetation layers](#en-14-03) | 植被层次 | Ground cover, shrubs and trees create height bands. | Vegetation |
| [Drizzle](#en-14-04) | 毛毛雨 | Fine closely spaced droplets form a light veil. | Drizzle |
| [Rain curtain](#en-14-05) | 雨幕 | Dense rain streaks obscure distant forms. | Downpour |
| [Mist](#en-14-06) | 薄雾 | Suspended droplets soften edges and lighten distant forms. | Mist after rain |
| [Residual moisture](#en-14-07) | 残留水迹 | Drips and damp patches suggest rain that has ended. | Dripping eaves |
| [Wind cues](#en-14-08) | 风向线索 | Rain, fabric and branches lean consistently to show wind. | Windblown rain |

<a id="en-more"></a>

**Related terms**　Use these to refine a prompt or distinguish nearby concepts.

| Related concept | 中文 | Plain meaning |
| --- | --- | --- |
| Skyline | 地平轮廓 | Boundary between the sky and buildings or terrain. |
| Scale reference | 尺度参照 | Show environmental scale through a familiar object. |
| Visibility | 能见度 | Distance at which objects remain discernible. |
| Cumulus | 积云 | Clouds with rounded tops and relatively flat bases. |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../../TERMS.md#en-a14)

## A village in a river valley

Map terrain from above and inspect rain at the bridge. Match visibility, moisture and wind. For maps keep junctions clear and restrict fog to distant hills.

> Match wind, shadow and water level across planes. Reduce haze for architectural studies.

<a id="en-14-01"></a>

### 14-01　Architecture

[中文](#zh-14-01) · [Chapter menu](#english)

**Architectural form · 建筑形态**　Masses, roofs and openings identify a building.　[Glossary](#en-terms)

**Choose by effect**　Step stone houses uphill. For “Wind the river along the valley floor” try [Terrain](14-environment.md#en-14-02).

**Beginner**

```text
A village in a river valley. Step stone houses uphill.
```

**Intermediate**

```text
A village in a river valley. Step stone houses uphill. Environment concept
with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Step stone houses uphill. Stagger ridges, link steps to path and stain lower
walls at flood level.
```

**Why it works**　Ground connections explain grade. Vary step count with elevation to embed buildings into a slope.

**Adjust or reconsider**　Add a retaining wall if floating.

<a id="en-14-02"></a>

### 14-02　Terrain

[中文](#zh-14-02) · [Chapter menu](#english)

**Relief · 地形起伏**　Changes in ground elevation across space.　[Glossary](#en-terms)

**Choose by effect**　Wind the river along the valley floor. For “Step stone houses uphill” try [Architecture](14-environment.md#en-14-01).

**Beginner**

```text
A village in a river valley. Wind the river along the valley floor.
```

**Intermediate**

```text
A village in a river valley. Wind the river along the valley floor.
Environment concept with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Wind the river along the valley floor. Expose steep outer banks, deposit sand
inside bends and overlap spurs.
```

**Why it works**　Erosion varies banks. A bank hiding the next bend implies terrain beyond the image.

**Adjust or reconsider**　Break uniform width if canal-like.

<a id="en-14-03"></a>

### 14-03　Vegetation

[中文](#zh-14-03) · [Chapter menu](#english)

**Vegetation layers · 植被层次**　Ground cover, shrubs and trees create height bands.　[Glossary](#en-terms)

**Choose by effect**　Cluster willows by the water. For “Wind the river along the valley floor” try [Terrain](14-environment.md#en-14-02).

**Beginner**

```text
A village in a river valley. Cluster willows by the water.
```

**Intermediate**

```text
A village in a river valley. Cluster willows by the water. Environment concept
with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Cluster willows by the water. Reeds in shallows, sparse hilltop trees, notched
near leaves and distant masses.
```

**Why it works**　Moisture and distance shape growth and detail. Uneven clusters imply water access better than uniform scattering.

**Adjust or reconsider**　Vary heights if cloned.

<a id="en-14-04"></a>

### 14-04　Drizzle

[中文](#zh-14-04) · [Chapter menu](#english)

**Drizzle · 毛毛雨**　Fine closely spaced droplets form a light veil.　[Glossary](#en-terms)

**Choose by effect**　Show short fine streaks against dark trees. For “Sheet water from eaves” try [Downpour](14-environment.md#en-14-05).

**Beginner**

```text
A village in a river valley. Show short fine streaks against dark trees.
```

**Intermediate**

```text
A village in a river valley. Show short fine streaks against dark trees.
Environment concept with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Show short fine streaks against dark trees. Scatter tiny rings below clear
hills. Lose streaks against sky.
```

**Why it works**　Drizzle depends on contrast. Fine drops need dark foliage to stand out against a bright sky.

**Adjust or reconsider**　Dim and shorten marks if snowy.

<a id="en-14-05"></a>

### 14-05　Downpour

[中文](#zh-14-05) · [Chapter menu](#english)

**Rain curtain · 雨幕**　Dense rain streaks obscure distant forms.　[Glossary](#en-terms)

**Choose by effect**　Sheet water from eaves. For “Show short fine streaks against dark trees” try [Drizzle](14-environment.md#en-14-04).

**Beginner**

```text
A village in a river valley. Sheet water from eaves.
```

**Intermediate**

```text
A village in a river valley. Sheet water from eaves. Environment concept with
near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Sheet water from eaves. Lose the far bridge in sheets, splash along banks and
retain a sharp near canopy.
```

**Why it works**　Rain obscures distance cumulatively. A contrast gradient from umbrella to bridge measures rain density.

**Adjust or reconsider**　Recover near objects if blurred.

<a id="en-14-06"></a>

### 14-06　Mist after rain

[中文](#zh-14-06) · [Chapter menu](#english)

**Mist · 薄雾**　Suspended droplets soften edges and lighten distant forms.　[Glossary](#en-terms)

**Choose by effect**　Float low mist above the river. For “Let tiles drip after rain stops” try [Dripping eaves](14-environment.md#en-14-07).

**Beginner**

```text
A village in a river valley. Float low mist above the river.
```

**Intermediate**

```text
A village in a river valley. Float low mist above the river. Environment
concept with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Float low mist above the river. Hide pier bases below sharp rails. Drip from
leaves in rain-free air.
```

**Why it works**　Fog height locates it. A visible railing caps the fog layer and separates river from sky.

**Adjust or reconsider**　Flatten the top if smoky.

<a id="en-14-07"></a>

### 14-07　Dripping eaves

[中文](#zh-14-07) · [Chapter menu](#english)

**Residual moisture · 残留水迹**　Drips and damp patches suggest rain that has ended.　[Glossary](#en-terms)

**Choose by effect**　Let tiles drip after rain stops. For “Float low mist above the river” try [Mist after rain](14-environment.md#en-14-06).

**Beginner**

```text
A village in a river valley. Let tiles drip after rain stops.
```

**Intermediate**

```text
A village in a river valley. Let tiles drip after rain stops. Environment
concept with near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Let tiles drip after rain stops. Place falling beads only beneath corners over
otherwise still reflections.
```

**Why it works**　Residual runoff tells time. Runoff outlasts rain, so a still surface dates the shower.

**Adjust or reconsider**　Localize drops if still raining.

<a id="en-14-08"></a>

### 14-08　Windblown rain

[中文](#zh-14-08) · [Chapter menu](#english)

**Wind cues · 风向线索**　Rain, fabric and branches lean consistently to show wind.　[Glossary](#en-terms)

**Choose by effect**　Slant rain down right. For “Show short fine streaks against dark trees” try [Drizzle](14-environment.md#en-14-04).

**Beginner**

```text
A village in a river valley. Slant rain down right.
```

**Intermediate**

```text
A village in a river valley. Slant rain down right. Environment concept with
near willow, middle bridge and distant slope.
```

**Advanced**

```text
A village in a river valley. Environment concept with near willow, middle
bridge and distant slope.
Slant rain down right. Bend branches and flags right, shelter lee walls and
lengthen near streaks.
```

**Why it works**　Shared vectors establish wind. A sheltered wall gives the eye relief from dense slanting streaks.

**Adjust or reconsider**　Align flags first.

[Character and gesture](13-character.md#english) · [All options](README.md#english) · [Material studies](15-materials.md#english)
