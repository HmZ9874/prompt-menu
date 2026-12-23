<a id="zh"></a>

**简体中文** · [English ↓](#english)

[商业应用](18-briefs.md) · [全部选项](README.md) · [模型适配](20-tools.md)

# 19　负面提示与修正

> [本页术语表](#zh-terms) · [直接看提示词](#zh-19-01) · [全库术语索引](../../../TERMS.md#zh-a19)

画错以后先改哪一句？

**按错误类型修图**　[避免额外路人](#zh-19-01) · [避免乱码招牌](#zh-19-02) · [避免强烈光晕](#zh-19-03) · [避免过多杂物](#zh-19-04) · [避免关键部位被裁掉](#zh-19-05) · [手指与持物错误](#zh-19-06) · [冲突描述](#zh-19-07) · [局部修正](#zh-19-08)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [主体数量约束](#zh-19-01) | Subject count constraint | 明确画面中需要保留的主体个数。 | 避免额外路人 |
| [文字占位](#zh-19-02) | Text placeholder | 先留排字区域，待文字确认后再加入。 | 避免乱码招牌 |
| [光晕控制](#zh-19-03) | Bloom control | 限定亮区外溢范围，让轮廓仍可辨认。 | 避免强烈光晕 |
| [背景简化](#zh-19-04) | Background simplification | 移走与主体争夺注意力的细节。 | 避免过多杂物 |
| [安全区](#zh-19-05) | Safe area | 将关键信息放在预计裁切范围以内。 | 避免关键部位被裁掉 |
| [接触点](#zh-19-06) | Contact points | 手指与物体真实接触和遮挡的位置。 | 手指与持物错误 |
| [约束冲突](#zh-19-07) | Conflicting constraints | 同一位置或属性被要求同时满足不相容条件。 | 冲突描述 |
| [局部重绘](#zh-19-08) | Inpainting | 在限定区域重建内容，并检查边缘是否接得上。 | 局部修正 |

<a id="zh-more"></a>

**相关术语**　用于补充条件或分辨近义概念。

| 补充概念 | English | 白话解释 |
| --- | --- | --- |
| 遮罩 | Mask | 指定哪些区域应修改或保留。 |
| 扩图 | Outpainting | 在原有边框外补充场景。 |
| 透视一致性 | Perspective consistency | 同一空间的物体共享合理的视点与消失线。 |
| 解剖结构 | Anatomy | 检查关节位置、连接与活动方向。 |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../../TERMS.md#zh-a19)

## 舞台上一位小提琴手

先区分缺失、重复、遮挡和冲突。缺失要正面补充，重复可试排除，遮挡改机位，冲突改优先级。不要把希望保留的手和弓直接列入负面词。

> 先描述应出现的画面。专用负面栏仅在支持它的工具使用，短语见下方。修一次只改一个错误。

<a id="zh-19-01"></a>

### 19-01　避免额外路人

[English](#en-19-01) · [本章目录](#zh)

**主体数量约束 · Subject count constraint**　明确画面中需要保留的主体个数。　[术语表](#zh-terms)

**怎么选**　舞台只留独奏者。想换成「只留人物、琴与弓」，看[避免过多杂物](19-repairs.md#zh-19-04)。

**初阶**

```text
舞台上一位小提琴手。舞台只留独奏者。
```

**中阶**

```text
演出纪实。舞台上一位小提琴手。舞台只留独奏者。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
演出纪实。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
舞台只留独奏者。身后是连续幕布，前景空地板，画面之外才是观众席。
```

可选负面栏　`extra people, crowd`

**专业判断**　交代空位能防模型自动补人。把观众席安排在镜头背后，可以保留演出语境又避免画入听众。

**调整与取舍**　若仍多人，去掉乐团字样。

<a id="zh-19-02"></a>

### 19-02　避免乱码招牌

[English](#en-19-02) · [本章目录](#zh)

**文字占位 · Text placeholder**　先留排字区域，待文字确认后再加入。　[术语表](#zh-terms)

**怎么选**　背景是没有印字的布幕。想换成「只把深色琴盒移出舞台」，看[局部修正](19-repairs.md#zh-19-08)。

**初阶**

```text
舞台上一位小提琴手。背景是没有印字的布幕。
```

**中阶**

```text
节目宣传照。舞台上一位小提琴手。背景是没有印字的布幕。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
节目宣传照。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
背景是没有印字的布幕。节目单背面朝镜头，左侧留纯色给后期标题，去除任何可读字符。
```

可选负面栏　`text, signage`

**专业判断**　把文字移到排版阶段便于校对。告诉模型纸张背面朝外，比只说不许有字更具体地限定可见表面。

**调整与取舍**　仍有乱码就移走节目单。

<a id="zh-19-03"></a>

### 19-03　避免强烈光晕

[English](#en-19-03) · [本章目录](#zh)

**光晕控制 · Bloom control**　限定亮区外溢范围，让轮廓仍可辨认。　[术语表](#zh-terms)

**怎么选**　聚光灯不入镜。想换成「背景是没有印字的布幕」，看[避免乱码招牌](19-repairs.md#zh-19-02)。

**初阶**

```text
舞台上一位小提琴手。聚光灯不入镜。
```

**中阶**

```text
舞台肖像。舞台上一位小提琴手。聚光灯不入镜。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
舞台肖像。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
聚光灯不入镜。发丝边缘清楚，琴面只有一条窄反光，深蓝背景保持纯净。
```

可选负面栏　`bloom, flare`

**专业判断**　移除高亮源减少泛光。保留琴面的窄反光，才能在去掉眩光后仍看出清漆光泽。

**调整与取舍**　雾白时再删烟雾。

<a id="zh-19-04"></a>

### 19-04　避免过多杂物

[English](#en-19-04) · [本章目录](#zh)

**背景简化 · Background simplification**　移走与主体争夺注意力的细节。　[术语表](#zh-terms)

**怎么选**　只留人物、琴与弓。想换成「舞台只留独奏者」，看[避免额外路人](19-repairs.md#zh-19-01)。

**初阶**

```text
舞台上一位小提琴手。只留人物、琴与弓。
```

**中阶**

```text
极简舞台照。舞台上一位小提琴手。只留人物、琴与弓。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
极简舞台照。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
只留人物、琴与弓。舞台边无支架，脚下只有短影，幕布用三道宽褶概括。
```

可选负面栏　`music stands, chairs`

**专业判断**　限制物件数量比抽象整洁更具体。简化幕布的重复纹理可以降低视觉噪声，又不至于丢失舞台环境。

**调整与取舍**　仍杂乱就换无缝背景。

<a id="zh-19-05"></a>

### 19-05　避免关键部位被裁掉

[English](#en-19-05) · [本章目录](#zh)

**安全区 · Safe area**　将关键信息放在预计裁切范围以内。　[术语表](#zh-terms)

**怎么选**　弓尖和双脚都在画里。想换成「琴手清楚，观众席在画外」，看[冲突描述](19-repairs.md#zh-19-07)。

**初阶**

```text
舞台上一位小提琴手。弓尖和双脚都在画里。
```

**中阶**

```text
演出全身照。舞台上一位小提琴手。弓尖和双脚都在画里。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
演出全身照。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
弓尖和双脚都在画里。后退至琴弓最高点以上仍有一掌空白，鞋底下方留地板。
```

可选负面栏　`cropped feet, cropped bow`

**专业判断**　最远动作决定边界。取景应当包住整段动作会扫过的区域，尤其是伸出身体轮廓的长物。

**调整与取舍**　空间不足就换宽幅或扩图。

<a id="zh-19-06"></a>

### 19-06　手指与持物错误

[English](#en-19-06) · [本章目录](#zh)

**接触点 · Contact points**　手指与物体真实接触和遮挡的位置。　[术语表](#zh-terms)

**怎么选**　左手托琴颈，右手执弓。想换成「弓尖和双脚都在画里」，看[避免关键部位被裁掉](19-repairs.md#zh-19-05)。

**初阶**

```text
舞台上一位小提琴手。左手托琴颈，右手执弓。
```

**中阶**

```text
持弓动作研究。舞台上一位小提琴手。左手托琴颈，右手执弓。演奏者上半身近景，木质小提琴，深蓝幕布。
```

**高阶**

```text
持弓动作研究。舞台上一位小提琴手。演奏者上半身近景，木质小提琴，深蓝幕布。
左手托琴颈，右手执弓。弓根露出拇指弯曲处，指尖顺杆搭放，弓与琴弦相接，手腕自然。
```

可选负面栏　`extra fingers, duplicate bow`

**专业判断**　接触点比手指数更能约束握法。先辨认谁握琴谁握弓，再看关节，避免只修手指而留下错误演奏姿势。

**调整与取舍**　仍错就参考真实手型局部修。

<a id="zh-19-07"></a>

### 19-07　冲突描述

[English](#en-19-07) · [本章目录](#zh)

**约束冲突 · Conflicting constraints**　同一位置或属性被要求同时满足不相容条件。　[术语表](#zh-terms)

**怎么选**　琴手清楚，观众席在画外。想换成「左手托琴颈，右手执弓」，看[手指与持物错误](19-repairs.md#zh-19-06)。

**初阶**

```text
舞台上一位小提琴手。琴手清楚，观众席在画外。
```

**中阶**

```text
全身演奏照。舞台上一位小提琴手。琴手清楚，观众席在画外。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
全身演奏照。舞台上一位小提琴手。正面全身演出照，深蓝幕布，木地板，单盏柔光。
琴手清楚，观众席在画外。优先全身动作，琴弦只见走向，把琴弦纤维留给另一张微距图。
```

**专业判断**　一个画幅的细节预算有限。先写最重要的画面边界，细节只能在这个边界允许的尺度里展开。

**调整与取舍**　全景与大特写冲突时拆成两张。

<a id="zh-19-08"></a>

### 19-08　局部修正

[English](#en-19-08) · [本章目录](#zh)

**局部重绘 · Inpainting**　在限定区域重建内容，并检查边缘是否接得上。　[术语表](#zh-terms)

**怎么选**　只把深色琴盒移出舞台。想换成「只留人物、琴与弓」，看[避免过多杂物](19-repairs.md#zh-19-04)。

**初阶**

```text
编辑所附小提琴手原图。只把深色琴盒移出舞台。
```

**中阶**

```text
局部修图。编辑所附小提琴手原图。只把深色琴盒移出舞台。正面全身演出照，深蓝幕布，木地板，单盏柔光。
```

**高阶**

```text
局部修图。编辑所附小提琴手原图。正面全身演出照，深蓝幕布，木地板，单盏柔光。
只把深色琴盒移出舞台。基于原图沿木纹补齐琴盒下区域，保留人物姿态、琴弓和已有影子。
```

**专业判断**　列出保留项减少连带变化。去掉物体后还要补齐原来被挡住的线条和亮度过渡。

**调整与取舍**　边界明显就连同琴盒投影一起修。

[商业应用](18-briefs.md) · [全部选项](README.md) · [模型适配](20-tools.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Production briefs](18-briefs.md#english) · [All options](README.md#english) · [Adapting to tools](20-tools.md#english)

# 19　Exclusions and repairs

> [Glossary](#en-terms) · [Jump to prompts](#en-19-01) · [All terms](../../../TERMS.md#en-a19)

Which instruction should change first?

**Repair by failure type**　[Exclude bystanders](#en-19-01) · [Avoid garbled lettering](#en-19-02) · [Control excessive bloom](#en-19-03) · [Reduce clutter](#en-19-04) · [Prevent clipping](#en-19-05) · [Correct grip](#en-19-06) · [Resolve conflicting cues](#en-19-07) · [Targeted revision](#en-19-08)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Subject count constraint](#en-19-01) | 主体数量约束 | Specify how many subjects should remain visible. | Exclude bystanders |
| [Text placeholder](#en-19-02) | 文字占位 | Reserve space for verified lettering to be added later. | Avoid garbled lettering |
| [Bloom control](#en-19-03) | 光晕控制 | Limit luminous spill so edges remain readable. | Control excessive bloom |
| [Background simplification](#en-19-04) | 背景简化 | Remove details competing with the main subject. | Reduce clutter |
| [Safe area](#en-19-05) | 安全区 | Keep critical elements inside likely crop boundaries. | Prevent clipping |
| [Contact points](#en-19-06) | 接触点 | Where fingers physically meet or obscure an object. | Correct grip |
| [Conflicting constraints](#en-19-07) | 约束冲突 | Incompatible requirements target the same property or area. | Resolve conflicting cues |
| [Inpainting](#en-19-08) | 局部重绘 | Rebuild a selected region and check continuity at its boundary. | Targeted revision |

<a id="en-more"></a>

**Related terms**　Use these to refine a prompt or distinguish nearby concepts.

| Related concept | 中文 | Plain meaning |
| --- | --- | --- |
| Mask | 遮罩 | Select areas to change or preserve. |
| Outpainting | 扩图 | Extend the scene beyond its original edges. |
| Perspective consistency | 透视一致性 | Objects share a coherent viewpoint and perspective. |
| Anatomy | 解剖结构 | Check joint locations, connections and motion. |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../../TERMS.md#en-a19)

## A single violinist on stage

Separate omissions, duplication, occlusion and conflict. Specify missing details, exclude extras, move for visibility or reprioritize. Keep desired hands and bows out of exclusion lists.

> Describe the desired result first. Use the exclusion phrases below only in a supported negative field. Fix one issue per pass.

<a id="en-19-01"></a>

### 19-01　Exclude bystanders

[中文](#zh-19-01) · [Chapter menu](#english)

**Subject count constraint · 主体数量约束**　Specify how many subjects should remain visible.　[Glossary](#en-terms)

**Choose by effect**　Only the soloist occupies the stage. For “Keep performer, violin and bow” try [Reduce clutter](19-repairs.md#en-19-04).

**Beginner**

```text
A single violinist on stage. Only the soloist occupies the stage.
```

**Intermediate**

```text
Concert documentary. A single violinist on stage. Only the soloist occupies
the stage. Frontal full-length concert photograph, navy curtain, wooden floor,
one soft lamp.
```

**Advanced**

```text
Concert documentary. A single violinist on stage. Frontal full-length concert
photograph, navy curtain, wooden floor, one soft lamp.
Only the soloist occupies the stage. Keep uninterrupted curtains behind and
clear floor in front. Place audience outside frame.
```

Optional negative field　`extra people, crowd`

**Why it works**　Empty surfaces discourage extra figures. An audience behind the camera preserves the event without adding faces.

**Adjust or reconsider**　Drop orchestra cues if needed.

<a id="en-19-02"></a>

### 19-02　Avoid garbled lettering

[中文](#zh-19-02) · [Chapter menu](#english)

**Text placeholder · 文字占位**　Reserve space for verified lettering to be added later.　[Glossary](#en-terms)

**Choose by effect**　Use an unprinted cloth backdrop. For “Remove only the dark case from the stage” try [Targeted revision](19-repairs.md#en-19-08).

**Beginner**

```text
A single violinist on stage. Use an unprinted cloth backdrop.
```

**Intermediate**

```text
Event publicity photo. A single violinist on stage. Use an unprinted cloth
backdrop. Frontal full-length concert photograph, navy curtain, wooden floor,
one soft lamp.
```

**Advanced**

```text
Event publicity photo. A single violinist on stage. Frontal full-length
concert photograph, navy curtain, wooden floor, one soft lamp.
Use an unprinted cloth backdrop. Turn the program over, reserve plain color
for later titles and omit visible characters.
```

Optional negative field　`text, signage`

**Why it works**　Typesetting permits proofreading. Showing the reverse tells the model which surface is actually visible.

**Adjust or reconsider**　Remove the program if glyphs remain.

<a id="en-19-03"></a>

### 19-03　Control excessive bloom

[中文](#zh-19-03) · [Chapter menu](#english)

**Bloom control · 光晕控制**　Limit luminous spill so edges remain readable.　[Glossary](#en-terms)

**Choose by effect**　Keep the spotlight outside frame. For “Use an unprinted cloth backdrop” try [Avoid garbled lettering](19-repairs.md#en-19-02).

**Beginner**

```text
A single violinist on stage. Keep the spotlight outside frame.
```

**Intermediate**

```text
Stage portrait. A single violinist on stage. Keep the spotlight outside frame.
Frontal full-length concert photograph, navy curtain, wooden floor, one soft
lamp.
```

**Advanced**

```text
Stage portrait. A single violinist on stage. Frontal full-length concert
photograph, navy curtain, wooden floor, one soft lamp.
Keep the spotlight outside frame. Define hair edges, keep one thin violin
reflection and preserve clear navy behind.
```

Optional negative field　`bloom, flare`

**Why it works**　Keeping intense sources outside reduces spill. A thin instrument highlight preserves varnish once glare is gone.

**Adjust or reconsider**　Drop haze if milky.

<a id="en-19-04"></a>

### 19-04　Reduce clutter

[中文](#zh-19-04) · [Chapter menu](#english)

**Background simplification · 背景简化**　Remove details competing with the main subject.　[Glossary](#en-terms)

**Choose by effect**　Keep performer, violin and bow. For “Only the soloist occupies the stage” try [Exclude bystanders](19-repairs.md#en-19-01).

**Beginner**

```text
A single violinist on stage. Keep performer, violin and bow.
```

**Intermediate**

```text
Minimalist stage photo. A single violinist on stage. Keep performer, violin
and bow. Frontal full-length concert photograph, navy curtain, wooden floor,
one soft lamp.
```

**Advanced**

```text
Minimalist stage photo. A single violinist on stage. Frontal full-length
concert photograph, navy curtain, wooden floor, one soft lamp.
Keep performer, violin and bow. Clear stands from edges, keep a short shadow
below and simplify curtain to three folds.
```

Optional negative field　`music stands, chairs`

**Why it works**　A short inventory guides cleanup. Fewer curtain folds quiet the scene without erasing the stage.

**Adjust or reconsider**　Use seamless backing if busy.

<a id="en-19-05"></a>

### 19-05　Prevent clipping

[中文](#zh-19-05) · [Chapter menu](#english)

**Safe area · 安全区**　Keep critical elements inside likely crop boundaries.　[Glossary](#en-terms)

**Choose by effect**　Show bow tip and both feet. For “Keep musician sharp and audience off frame” try [Resolve conflicting cues](19-repairs.md#en-19-07).

**Beginner**

```text
A single violinist on stage. Show bow tip and both feet.
```

**Intermediate**

```text
Full-length stage photo. A single violinist on stage. Show bow tip and both
feet. Frontal full-length concert photograph, navy curtain, wooden floor, one
soft lamp.
```

**Advanced**

```text
Full-length stage photo. A single violinist on stage. Frontal full-length
concert photograph, navy curtain, wooden floor, one soft lamp.
Show bow tip and both feet. Step back for a palm of clearance above raised bow
and visible floor below shoes.
```

Optional negative field　`cropped feet, cropped bow`

**Why it works**　Gesture sets bounds. Frame the envelope of the gesture, especially long objects beyond the body.

**Adjust or reconsider**　Widen or extend the frame if tight.

<a id="en-19-06"></a>

### 19-06　Correct grip

[中文](#zh-19-06) · [Chapter menu](#english)

**Contact points · 接触点**　Where fingers physically meet or obscure an object.　[Glossary](#en-terms)

**Choose by effect**　Left hand on neck, right holding bow. For “Show bow tip and both feet” try [Prevent clipping](19-repairs.md#en-19-05).

**Beginner**

```text
A single violinist on stage. Left hand on neck, right holding bow.
```

**Intermediate**

```text
Bow grip study. A single violinist on stage. Left hand on neck, right holding
bow. Tight upper-body view, wooden violin, navy curtain.
```

**Advanced**

```text
Bow grip study. A single violinist on stage. Tight upper-body view, wooden
violin, navy curtain.
Left hand on neck, right holding bow. Reveal bent thumb at frog, curve
fingertips over stick, rest hair on strings and relax wrist.
```

Optional negative field　`extra fingers, duplicate bow`

**Why it works**　Contact constrains grip. Check hand roles before joints so finger repairs do not preserve a wrong pose.

**Adjust or reconsider**　Use a real hand reference for local repair.

<a id="en-19-07"></a>

### 19-07　Resolve conflicting cues

[中文](#zh-19-07) · [Chapter menu](#english)

**Conflicting constraints · 约束冲突**　Incompatible requirements target the same property or area.　[Glossary](#en-terms)

**Choose by effect**　Keep musician sharp and audience off frame. For “Left hand on neck, right holding bow” try [Correct grip](19-repairs.md#en-19-06).

**Beginner**

```text
A single violinist on stage. Keep musician sharp and audience off frame.
```

**Intermediate**

```text
Full-body performance. A single violinist on stage. Keep musician sharp and
audience off frame. Frontal full-length concert photograph, navy curtain,
wooden floor, one soft lamp.
```

**Advanced**

```text
Full-body performance. A single violinist on stage. Frontal full-length
concert photograph, navy curtain, wooden floor, one soft lamp.
Keep musician sharp and audience off frame. Prioritize full gesture. Show
string direction only and reserve fibers for another macro image.
```

**Why it works**　One frame has limited detail. State framing first and budget texture at a scale the frame supports.

**Adjust or reconsider**　Split full and extreme views.

<a id="en-19-08"></a>

### 19-08　Targeted revision

[中文](#zh-19-08) · [Chapter menu](#english)

**Inpainting · 局部重绘**　Rebuild a selected region and check continuity at its boundary.　[Glossary](#en-terms)

**Choose by effect**　Remove only the dark case from the stage. For “Keep performer, violin and bow” try [Reduce clutter](19-repairs.md#en-19-04).

**Beginner**

```text
Edit the supplied violinist photo. Remove only the dark case from the stage.
```

**Intermediate**

```text
Local edit. Edit the supplied violinist photo. Remove only the dark case from
the stage. Frontal full-length concert photograph, navy curtain, wooden floor,
one soft lamp.
```

**Advanced**

```text
Local edit. Edit the supplied violinist photo. Frontal full-length concert
photograph, navy curtain, wooden floor, one soft lamp.
Remove only the dark case from the stage. Edit the original. Continue floor
grain beneath the case while preserving pose, bow and existing performer
shadow.
```

**Why it works**　Preservation cues limit drift. Removing an object requires rebuilding hidden lines and tonal transitions.

**Adjust or reconsider**　Include case shadow if seams remain.

[Production briefs](18-briefs.md#english) · [All options](README.md#english) · [Adapting to tools](20-tools.md#english)
