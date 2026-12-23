<a id="zh"></a>

**简体中文** · [English ↓](#english)

[布光与方向](09-lighting.md) · [全部选项](README.md) · [色彩理论](11-color.md)

# 10　光质与光效

> [本页术语表](#zh-terms) · [扩展术语 · 9 项](#zh-more) · [直接看提示词](#zh-10-01) · [全库术语索引](../../../TERMS.md#zh-a10)

怎样区分影子的软硬、明暗反差和整体亮度？

**分离三个独立控制项**　[硬光](#zh-10-01) · [柔光](#zh-10-02) · [漫射光](#zh-10-03) · [低反差](#zh-10-04) · [中反差](#zh-10-05) · [高反差](#zh-10-06) · [高调](#zh-10-07) · [中间调为主](#zh-10-08) · [低调](#zh-10-09)

**让光效服从空间**　[暖光](#zh-10-10) · [冷光](#zh-10-11) · [冷暖混合](#zh-10-12) · [彩色光](#zh-10-13) · [体积光](#zh-10-14) · [湿地反射](#zh-10-15) · [散景光斑](#zh-10-16) · [辉光](#zh-10-17) · [镜头眩光](#zh-10-18) · [投影图案](#zh-10-19) · [剪影](#zh-10-20)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [硬光](#zh-10-01) | Hard light | 影子从亮到暗过渡很窄，边界清楚。 | 硬光 |
| [柔光](#zh-10-02) | Soft light | 影缘过渡宽，常来自相对主体较大的光源。 | 柔光 |
| [漫射](#zh-10-03) | Diffusion | 让光向更多方向分散，改变光源表观大小和分布。 | 漫射光 |
| [低反差](#zh-10-04) | Low contrast | 亮暗差异较小，细节集中在接近的明度中。 | 低反差 |
| [中等反差](#zh-10-05) | Moderate contrast | 亮部和暗部能分辨，同时保留丰富过渡。 | 中反差 |
| [高反差](#zh-10-06) | High contrast | 相邻或主要明暗区域差异明显。 | 高反差 |
| [高调](#zh-10-07) | High key | 整幅以亮调为主，仍可保留暗色细节。 | 高调 |
| [中间调](#zh-10-08) | Midtones | 落在深暗和高亮之间的明度区域。 | 中间调为主 |
| [低调](#zh-10-09) | Low key | 深色面积占主导，局部亮区突出重点。 | 低调 |
| [暖色光](#zh-10-10) | Warm light | 相对于参照白色呈黄橙倾向的光。 | 暖光 |
| [冷色光](#zh-10-11) | Cool light | 相对参照白色偏蓝的光。 | 冷光 |
| [混合色温](#zh-10-12) | Mixed color temperatures | 不同冷暖倾向的光同时落在场景里。 | 冷暖混合 |
| [色片布光](#zh-10-13) | Gelled lighting | 在灯前加彩色滤片或模拟其着色效果。 | 彩色光 |
| [体积光](#zh-10-14) | Volumetric lighting | 雾尘散射让空气中的光路显形。 | 体积光 |
| [镜面反射](#zh-10-15) | Specular reflection | 光在较光滑表面沿特定方向集中反射。 | 湿地反射 |
| [散景](#zh-10-16) | Bokeh | 焦外区域的呈现质感，亮点可能化成光斑。 | 散景光斑 |
| [辉光](#zh-10-17) | Bloom | 画面高亮周围出现柔和外溢的亮晕。 | 辉光 |
| [镜头眩光](#zh-10-18) | Lens flare | 强光进入镜头后产生鬼影或降低局部反差。 | 镜头眩光 |
| [图案投影](#zh-10-19) | Gobo projection | 用遮片限定光束形状，投出窗格等图案。 | 投影图案 |
| [剪影](#zh-10-20) | Silhouette | 以亮背景衬托缺少内部明亮细节的暗轮廓。 | 剪影 |

<a id="zh-more"></a>

**扩展术语 · 9 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 |
| --- | --- | --- |
| [光比](#zh-x01) | Lighting ratio | 指定亮暗两侧或主辅光之间的比例，先说明测量对象。 |
| [半影](#zh-x02) | Penumbra | 只有部分光源被挡住的过渡区域。 |
| [高光](#zh-x03) | Specular highlight | 光源在表面反射形成的局部亮区。 |
| [焦散](#zh-x04) | Caustics | 反射或折射的光聚集形成亮纹。 |
| [边缘暗角](#zh-x05) | Vignetting | 画面边缘亮度低于中心。 |
| [平方反比定律（逆平方定律）](#zh-x06) | Inverse-square law | 理想点光照度与距离平方成反比。 |
| [遮光旗](#zh-x07) | Flag | 阻挡部分入射光的不透明板。 |
| [光束扩散角](#zh-x08) | Beam angle | 光束展开的角度范围。 |
| [过曝](#zh-x09) | Overexposure | 曝光偏高造成亮部层次变少。 |

延伸阅读 · [光照与距离 · Inverse-square law](https://www.scantips.com/lights/flashbasics1.html)

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../../TERMS.md#zh-a10)

## 桌上一只白瓷杯

把大窗靠近杯子可让边缘软，右边加黑卡仍能保住深影。换白背景会增加浅色面积。做陶瓷目录时先让杯口从背景分出来，再追求高调。

> 看杯影边缘判断软硬，看最亮最暗差距判断反差。柔光也能有深暗部。

<a id="zh-10-01"></a>

### 10-01　硬光

[English](#en-10-01) · [本章目录](#zh)

**硬光 · Hard light**　影子从亮到暗过渡很窄，边界清楚。　[术语表](#zh-terms)

![硬光示意图，影子从亮到暗过渡很窄，边界清楚](figures/10-01.png)

**怎么选**　小而远的灯投出清楚杯影。想换成「近处大窗让明暗缓慢过渡」，看[柔光](10-quality.md#zh-10-02)。

**初阶**

```text
硬光。桌上一只白瓷杯。
```

**中阶**

```text
硬光。桌上一只白瓷杯。小而远的灯投出清楚杯影。
```

**高阶**

```text
硬光。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
小而远的灯投出清楚杯影。左上单灯，杯柄孔在桌面投出清晰亮洞，杯口一道窄亮线。
```

**专业判断**　光源视角小，半影窄。杯柄的狭缝最先被大半影填平，因此可拿来比较光源的相对大小。

**调整与取舍**　细节刺眼就加扩散。

<a id="zh-10-02"></a>

### 10-02　柔光

[English](#en-10-02) · [本章目录](#zh)

**柔光 · Soft light**　影缘过渡宽，常来自相对主体较大的光源。　[术语表](#zh-terms)

![柔光示意图，影缘过渡宽，常来自相对主体较大的光源](figures/10-02.png)

**怎么选**　近处大窗让明暗缓慢过渡。想换成「透过整幅亮纱帘照杯」，看[漫射光](10-quality.md#zh-10-03)。

**初阶**

```text
柔光。桌上一只白瓷杯。
```

**中阶**

```text
柔光。桌上一只白瓷杯。近处大窗让明暗缓慢过渡。
```

**高阶**

```text
柔光。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
近处大窗让明暗缓慢过渡。杯腹有宽反光，杯底接触影深，越远越模糊。
```

**专业判断**　大光源扩大半影。物体离桌面越远，桌上看到部分光源的范围越宽，影边就越软。

**调整与取舍**　杯子漂浮就恢复贴地暗线。

<a id="zh-10-03"></a>

### 10-03　漫射光

[English](#en-10-03) · [本章目录](#zh)

**漫射 · Diffusion**　让光向更多方向分散，改变光源表观大小和分布。　[术语表](#zh-terms)

![漫射示意图，让光向更多方向分散，改变光源表观大小和分布](figures/10-03.png)

**怎么选**　透过整幅亮纱帘照杯。想换成「小而远的灯投出清楚杯影」，看[硬光](10-quality.md#zh-10-01)。

**初阶**

```text
漫射光。桌上一只白瓷杯。
```

**中阶**

```text
漫射光。桌上一只白瓷杯。透过整幅亮纱帘照杯。
```

**高阶**

```text
漫射光。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
透过整幅亮纱帘照杯。整扇窗成为发光面，杯身不见太阳形亮点，右边保留淡灰。
```

**专业判断**　扩散面要足够大才柔。如果只有一小块帘布发亮，它仍可能表现得像小光源。

**调整与取舍**　仍有硬影就遮住漏光。

<a id="zh-10-04"></a>

### 10-04　低反差

[English](#en-10-04) · [本章目录](#zh)

**低反差 · Low contrast**　亮暗差异较小，细节集中在接近的明度中。　[术语表](#zh-terms)

![低反差示意图，亮暗差异较小，细节集中在接近的明度中](figures/10-04.png)

**怎么选**　亮面与暗面很接近。想换成「白色亮面贴着深影」，看[高反差](10-quality.md#zh-10-06)。

**初阶**

```text
低反差。桌上一只白瓷杯。
```

**中阶**

```text
低反差。桌上一只白瓷杯。亮面与暗面很接近。
```

**高阶**

```text
低反差。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
亮面与暗面很接近。白墙回光提亮右侧，只在杯口内侧留一圈浅灰。
```

**专业判断**　邻近明度安静。白墙把主光送进暗面，能缩小亮度差而不改变杯子的朝向。

**调整与取舍**　轮廓消失时稍压背景。

<a id="zh-10-05"></a>

### 10-05　中反差

[English](#en-10-05) · [本章目录](#zh)

**中等反差 · Moderate contrast**　亮部和暗部能分辨，同时保留丰富过渡。　[术语表](#zh-terms)

![中等反差示意图，亮部和暗部能分辨，同时保留丰富过渡](figures/10-05.png)

**怎么选**　暗面有细节，亮面有纹理。想换成「亮面与暗面很接近」，看[低反差](10-quality.md#zh-10-04)。

**初阶**

```text
中反差。桌上一只白瓷杯。
```

**中阶**

```text
中反差。桌上一只白瓷杯。暗面有细节，亮面有纹理。
```

**高阶**

```text
中反差。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
暗面有细节，亮面有纹理。杯腹由白转中灰，手柄内缘更深，暗影里看得见木纹。
```

**专业判断**　可同时读出材质与形体。木纹在阴影中还能辨认，说明读者仍能得到桌面材质信息。

**调整与取舍**　灰平就收一点补光。

<a id="zh-10-06"></a>

### 10-06　高反差

[English](#en-10-06) · [本章目录](#zh)

**高反差 · High contrast**　相邻或主要明暗区域差异明显。　[术语表](#zh-terms)

![高反差示意图，相邻或主要明暗区域差异明显](figures/10-06.png)

**怎么选**　白色亮面贴着深影。想换成「暗面有细节，亮面有纹理」，看[中反差](10-quality.md#zh-10-05)。

**初阶**

```text
高反差。桌上一只白瓷杯。
```

**中阶**

```text
高反差。桌上一只白瓷杯。白色亮面贴着深影。
```

**高阶**

```text
高反差。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
白色亮面贴着深影。右侧黑卡吸光，仅杯沿切出一段白弧，背景接近黑色。
```

**专业判断**　明暗相邻强调形状。黑卡减少侧面反射，比把整个画面压暗更能保住白边。

**调整与取舍**　柄消失就加局部反射。

<a id="zh-10-07"></a>

### 10-07　高调

[English](#en-10-07) · [本章目录](#zh)

**高调 · High key**　整幅以亮调为主，仍可保留暗色细节。　[术语表](#zh-terms)

![高调示意图，整幅以亮调为主，仍可保留暗色细节](figures/10-07.png)

**怎么选**　大部分画面是浅色。想换成「暗室里只照亮一角」，看[低调](10-quality.md#zh-10-09)。

**初阶**

```text
高调。桌上一只白瓷杯。
```

**中阶**

```text
高调。桌上一只白瓷杯。大部分画面是浅色。
```

**高阶**

```text
高调。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
大部分画面是浅色。墙和桌都趋近白色，杯沿用窄灰线分开，最亮处仍见釉纹。
```

**专业判断**　浅色面积决定轻盈感。大面积白和局部灰边能同时表达洁净和厚度，适合浅色产品。

**调整与取舍**　过曝时先找回釉面。

<a id="zh-10-08"></a>

### 10-08　中间调为主

[English](#en-10-08) · [本章目录](#zh)

**中间调 · Midtones**　落在深暗和高亮之间的明度区域。　[术语表](#zh-terms)

![中间调示意图，落在深暗和高亮之间的明度区域](figures/10-08.png)

**怎么选**　灰墙木桌占主要面积。想换成「大部分画面是浅色」，看[高调](10-quality.md#zh-10-07)。

**初阶**

```text
中间调为主。桌上一只白瓷杯。
```

**中阶**

```text
中间调为主。桌上一只白瓷杯。灰墙木桌占主要面积。
```

**高阶**

```text
中间调为主。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
灰墙木桌占主要面积。桌面和墙面明度接近，白杯只占四分之一，最深处在杯内。
```

**专业判断**　中灰作比较基准。把最深色留在杯口内侧，就能说明这是一只空心器皿。

**调整与取舍**　沉闷就加窄亮边。

<a id="zh-10-09"></a>

### 10-09　低调

[English](#en-10-09) · [本章目录](#zh)

**低调 · Low key**　深色面积占主导，局部亮区突出重点。　[术语表](#zh-terms)

![低调示意图，深色面积占主导，局部亮区突出重点](figures/10-09.png)

**怎么选**　暗室里只照亮一角。想换成「大部分画面是浅色」，看[高调](10-quality.md#zh-10-07)。

**初阶**

```text
低调。桌上一只白瓷杯。
```

**中阶**

```text
低调。桌上一只白瓷杯。暗室里只照亮一角。
```

**高阶**

```text
低调。桌上一只白瓷杯。侧面静物，杯柄向右，背景为灰墙，桌沿水平。
暗室里只照亮一角。深灰墙吞没桌沿，杯柄与杯口各留一线光，暗部保留细纹。
```

**专业判断**　暗面占比影响气氛。让两条不连续弧线勾出器型，观众会主动补全消失在暗处的部分。

**调整与取舍**　看不清就扩大局部亮区。

## 骑车人停在雨夜的隧道口

光束出现在有雾的空气里，倒影贴在地面，眩光跟着镜头走。三者都穿过人物或延伸进干地时会露馅。优先选择能解释空间的一种。

> 只加入一种光效试拍，确认灯仍有来处。写实场景避免所有边缘一起发亮。

<a id="zh-10-10"></a>

### 10-10　暖光

[English](#en-10-10) · [本章目录](#zh)

**暖色光 · Warm light**　相对于参照白色呈黄橙倾向的光。　[术语表](#zh-terms)

![暖色光示意图，相对于参照白色呈黄橙倾向的光](figures/10-10.png)

**怎么选**　琥珀灯照到脸上。想换成「蓝白路灯落在头盔上」，看[冷光](10-quality.md#zh-10-11)。

**初阶**

```text
暖光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
暖光。骑车人停在雨夜的隧道口。琥珀灯照到脸上。
```

**高阶**

```text
暖光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
琥珀灯照到脸上。近侧皮肤偏金，车把反射小块橙色，隧道尽头保持中性。
```

**专业判断**　局部暖色拉近距离。把暖色限制在灯能照到的位置，背景才能留作色温参照。

**调整与取舍**　肤色发橙就减弱染色。

<a id="zh-10-11"></a>

### 10-11　冷光

[English](#en-10-11) · [本章目录](#zh)

**冷色光 · Cool light**　相对参照白色偏蓝的光。　[术语表](#zh-terms)

![冷色光示意图，相对参照白色偏蓝的光](figures/10-11.png)

**怎么选**　蓝白路灯落在头盔上。想换成「琥珀灯照到脸上」，看[暖光](10-quality.md#zh-10-10)。

**初阶**

```text
冷光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
冷光。骑车人停在雨夜的隧道口。蓝白路灯落在头盔上。
```

**高阶**

```text
冷光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
蓝白路灯落在头盔上。银色车架映淡青，肤色留一点红，暗处灰蓝。
```

**专业判断**　参照肤色才显冷。保留一点血色能把寒冷的环境与失去生命感的皮肤区分开。

**调整与取舍**　过蓝先中和脸。

<a id="zh-10-12"></a>

### 10-12　冷暖混合

[English](#en-10-12) · [本章目录](#zh)

**混合色温 · Mixed color temperatures**　不同冷暖倾向的光同时落在场景里。　[术语表](#zh-terms)

![混合色温示意图，不同冷暖倾向的光同时落在场景里](figures/10-12.png)

**怎么选**　隧道暖，出口冷。想换成「洋红灯在车架上反射」，看[彩色光](10-quality.md#zh-10-13)。

**初阶**

```text
冷暖混合。骑车人停在雨夜的隧道口。
```

**中阶**

```text
冷暖混合。骑车人停在雨夜的隧道口。隧道暖，出口冷。
```

**高阶**

```text
冷暖混合。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
隧道暖，出口冷。脸朝冷光，肩后有琥珀亮边，两色在下颌缓慢交接。
```

**专业判断**　分区交代空间。两面由不同光源控制，适合表现人物正从隧道进入室外。

**调整与取舍**　若显脏就减少交叠。

<a id="zh-10-13"></a>

### 10-13　彩色光

[English](#en-10-13) · [本章目录](#zh)

**色片布光 · Gelled lighting**　在灯前加彩色滤片或模拟其着色效果。　[术语表](#zh-terms)

![色片布光示意图，在灯前加彩色滤片或模拟其着色效果](figures/10-13.png)

**怎么选**　洋红灯在车架上反射。想换成「隧道暖，出口冷」，看[冷暖混合](10-quality.md#zh-10-12)。

**初阶**

```text
彩色光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
彩色光。骑车人停在雨夜的隧道口。洋红灯在车架上反射。
```

**高阶**

```text
彩色光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
洋红灯在车架上反射。只染湿钢管和靠灯的袖口，其余区域保留中性灰。
```

**专业判断**　受光面限制颜色范围。湿钢管会比粗糙墙面更明确地反映灯管形状。

**调整与取舍**　若全屏染色就指定未照区域。

<a id="zh-10-14"></a>

### 10-14　体积光

[English](#en-10-14) · [本章目录](#zh)

**体积光 · Volumetric lighting**　雾尘散射让空气中的光路显形。　[术语表](#zh-terms)

![体积光示意图，雾尘散射让空气中的光路显形](figures/10-14.png)

**怎么选**　斜光穿过薄雾。想换成「远车灯虚成圆斑」，看[散景光斑](10-quality.md#zh-10-16)。

**初阶**

```text
体积光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
体积光。骑车人停在雨夜的隧道口。斜光穿过薄雾。
```

**高阶**

```text
体积光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
斜光穿过薄雾。光束被车轮遮断，空气里仅亮起少量水汽，灯外仍透明。
```

**专业判断**　散射让路径可见。遮挡物要在光束里留下暗缺口，否则车轮像贴在雾前面。

**调整与取舍**　像实体柱就减雾。

<a id="zh-10-15"></a>

### 10-15　湿地反射

[English](#en-10-15) · [本章目录](#zh)

**镜面反射 · Specular reflection**　光在较光滑表面沿特定方向集中反射。　[术语表](#zh-terms)

![镜面反射示意图，光在较光滑表面沿特定方向集中反射](figures/10-15.png)

**怎么选**　灯影沿路面延伸。想换成「壁灯周围一层微晕」，看[辉光](10-quality.md#zh-10-17)。

**初阶**

```text
湿地反射。骑车人停在雨夜的隧道口。
```

**中阶**

```text
湿地反射。骑车人停在雨夜的隧道口。灯影沿路面延伸。
```

**高阶**

```text
湿地反射。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
灯影沿路面延伸。亮带对准光源，被粗石和涟漪切碎，干处停止。
```

**专业判断**　反射跟随表面。亮带要随观察位置和地面坡度变化，不能直接复制一遍灯牌。

**调整与取舍**　像镜子就增加微小扰动。

<a id="zh-10-16"></a>

### 10-16　散景光斑

[English](#en-10-16) · [本章目录](#zh)

**散景 · Bokeh**　焦外区域的呈现质感，亮点可能化成光斑。　[术语表](#zh-terms)

![散景示意图，焦外区域的呈现质感，亮点可能化成光斑](figures/10-16.png)

**怎么选**　远车灯虚成圆斑。想换成「斜光穿过薄雾」，看[体积光](10-quality.md#zh-10-14)。

**初阶**

```text
散景光斑。骑车人停在雨夜的隧道口。
```

**中阶**

```text
散景光斑。骑车人停在雨夜的隧道口。远车灯虚成圆斑。
```

**高阶**

```text
散景光斑。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
远车灯虚成圆斑。对焦刹把，近灯边缘尚清，最远小灯化成分离的柔圆。
```

**专业判断**　离焦改变点光形状。小而亮的远灯更容易形成可辨的散景，大片亮墙只会变成柔亮背景。

**调整与取舍**　满屏光斑就减少远灯。

<a id="zh-10-17"></a>

### 10-17　辉光

[English](#en-10-17) · [本章目录](#zh)

**辉光 · Bloom**　画面高亮周围出现柔和外溢的亮晕。　[术语表](#zh-terms)

![辉光示意图，画面高亮周围出现柔和外溢的亮晕](figures/10-17.png)

**怎么选**　壁灯周围一层微晕。想换成「逆向车灯在镜头里留下淡斑」，看[镜头眩光](10-quality.md#zh-10-18)。

**初阶**

```text
辉光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
辉光。骑车人停在雨夜的隧道口。壁灯周围一层微晕。
```

**高阶**

```text
辉光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
壁灯周围一层微晕。光晕只漫过灯罩一小圈，车身边缘仍利落。
```

**专业判断**　亮部扩散提示强度。灯附近的细节会被光晕遮住，因此不要把关键文字塞在亮边上。

**调整与取舍**　蒙灰就缩窄光晕。

<a id="zh-10-18"></a>

### 10-18　镜头眩光

[English](#en-10-18) · [本章目录](#zh)

**镜头眩光 · Lens flare**　强光进入镜头后产生鬼影或降低局部反差。　[术语表](#zh-terms)

![镜头眩光示意图，强光进入镜头后产生鬼影或降低局部反差](figures/10-18.png)

**怎么选**　逆向车灯在镜头里留下淡斑。想换成「远车灯虚成圆斑」，看[散景光斑](10-quality.md#zh-10-16)。

**初阶**

```text
镜头眩光。骑车人停在雨夜的隧道口。
```

**中阶**

```text
镜头眩光。骑车人停在雨夜的隧道口。逆向车灯在镜头里留下淡斑。
```

**高阶**

```text
镜头眩光。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
逆向车灯在镜头里留下淡斑。沿车灯与画心连线安排两枚半透明斑，避开脸部。
```

**专业判断**　镜内反射提示强光入镜。眩光随镜头变化，适合强调摄影者正迎着强光看过去。

**调整与取舍**　遮脸时移动光源。

<a id="zh-10-19"></a>

### 10-19　投影图案

[English](#en-10-19) · [本章目录](#zh)

**图案投影 · Gobo projection**　用遮片限定光束形状，投出窗格等图案。　[术语表](#zh-terms)

![图案投影示意图，用遮片限定光束形状，投出窗格等图案](figures/10-19.png)

**怎么选**　格栅将灯切成条纹。想换成「亮出口前只见骑车人轮廓」，看[剪影](10-quality.md#zh-10-20)。

**初阶**

```text
投影图案。骑车人停在雨夜的隧道口。
```

**中阶**

```text
投影图案。骑车人停在雨夜的隧道口。格栅将灯切成条纹。
```

**高阶**

```text
投影图案。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
格栅将灯切成条纹。条纹在墙上笔直，遇手臂随体积弯折，在地面拉长。
```

**专业判断**　变形交代承影面。花纹跨过墙角时方向改变，能借光把两个平面分出来。

**调整与取舍**　像贴图就让条纹越过转角。

<a id="zh-10-20"></a>

### 10-20　剪影

[English](#en-10-20) · [本章目录](#zh)

**剪影 · Silhouette**　以亮背景衬托缺少内部明亮细节的暗轮廓。　[术语表](#zh-terms)

![剪影示意图，以亮背景衬托缺少内部明亮细节的暗轮廓](figures/10-20.png)

**怎么选**　亮出口前只见骑车人轮廓。想换成「格栅将灯切成条纹」，看[投影图案](10-quality.md#zh-10-19)。

**初阶**

```text
剪影。骑车人停在雨夜的隧道口。
```

**中阶**

```text
剪影。骑车人停在雨夜的隧道口。亮出口前只见骑车人轮廓。
```

**高阶**

```text
剪影。骑车人停在雨夜的隧道口。夜景侧拍，湿路，远处汽车，近处有一盏壁灯。
亮出口前只见骑车人轮廓。手臂与腰间留亮缝，车轮孔透出天空，正面压至深黑。
```

**专业判断**　负形替代内部细节。纯黑区域内部没有纹理可读，辨识任务全部落在轮廓外缘。

**调整与取舍**　形体粘连先改姿势。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　光比 · Lighting ratio

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　指定亮暗两侧或主辅光之间的比例，先说明测量对象。

![光比示意图，指定亮暗两侧或主辅光之间的比例，先说明测量对象](figures/10-21.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光比」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光比」。对比明暗差小和大的两幅。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光比」。对比明暗差小和大的两幅。
保持主光不动，只降低暗侧反光。
```

**灯光师为什么这样做**　单独改变补光能看出反差从何而来。

<a id="zh-x02"></a>

### 扩展 02　半影 · Penumbra

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　只有部分光源被挡住的过渡区域。

![半影示意图，只有部分光源被挡住的过渡区域](figures/10-22.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「半影」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「半影」。杯底影实，远端柔化。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「半影」。杯底影实，远端柔化。
模拟有面积的窗光，影缘连续变宽。
```

**灯光师为什么这样做**　离开遮挡物后影缘常更软。

<a id="zh-x03"></a>

### 扩展 03　高光 · Specular highlight

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　光源在表面反射形成的局部亮区。

![高光示意图，光源在表面反射形成的局部亮区](figures/10-23.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「高光」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「高光」。杯口有一道白亮细线。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「高光」。杯口有一道白亮细线。
最亮处在迎窗侧，侧壁留灰阶。
```

**灯光师为什么这样做**　整圈纯白会压平圆柱体。

<a id="zh-x04"></a>

### 扩展 04　焦散 · Caustics

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　反射或折射的光聚集形成亮纹。

![焦散示意图，反射或折射的光聚集形成亮纹](figures/10-24.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「焦散」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「焦散」。杯影内出现弯曲亮纹。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「焦散」。杯影内出现弯曲亮纹。
亮纹靠近水体投影边界，桌外不要重复。
```

**灯光师为什么这样做**　折射亮纹应依赖透光物的位置。

<a id="zh-x05"></a>

### 扩展 05　边缘暗角 · Vignetting

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　画面边缘亮度低于中心。

![边缘暗角示意图，画面边缘亮度低于中心](figures/10-25.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「边缘暗角」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「边缘暗角」。轻压四角。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「边缘暗角」。轻压四角。暗角平滑过渡，
桌子本来的投影不变。
```

**灯光师为什么这样做**　明显黑圈会像额外物体。

<a id="zh-x06"></a>

### 扩展 06　平方反比定律（逆平方定律） · Inverse-square law

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　理想点光照度与距离平方成反比。

![平方反比定律（逆平方定律）示意图，理想点光照度与距离平方成反比](figures/10-26.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「平方反比定律（逆平方定律）」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「平方反比定律（逆平方定律）」。
改用小灯照两张白卡。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「平方反比定律（逆平方定律）」。
改用小灯照两张白卡。距离一倍和两倍，同朝向无反射，标后者约四分之一照度。
```

**灯光师为什么这样做**　限定点光条件才能使用该估算。

<a id="zh-x07"></a>

### 扩展 07　遮光旗 · Flag

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　阻挡部分入射光的不透明板。

![遮光旗示意图，阻挡部分入射光的不透明板](figures/10-27.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「遮光旗」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「遮光旗」。挡住杯后多余亮斑。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「遮光旗」。挡住杯后多余亮斑。
保留杯口亮线，只压暗背景。
```

**灯光师为什么这样做**　局部遮光比全图变暗更能保住主体。

<a id="zh-x08"></a>

### 扩展 08　光束扩散角 · Beam angle

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　光束展开的角度范围。

![光束扩散角示意图，光束展开的角度范围](figures/10-28.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光束扩散角」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光束扩散角」。
用射灯对照宽窄两种光池。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「光束扩散角」。
用射灯对照宽窄两种光池。灯距固定，检查亮区是否越过桌沿。
```

**灯光师为什么这样做**　距离也会改变覆盖面积。

<a id="zh-x09"></a>

### 扩展 09　过曝 · Overexposure

[English](#en-x09) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　曝光偏高造成亮部层次变少。

![过曝示意图，曝光偏高造成亮部层次变少](figures/10-29.png)

**初阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「过曝」。
```

**中阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「过曝」。对比两幅白桌纹理。
```

**高阶**

```text
画光线穿过玻璃水杯照到白桌上。重点表现「过曝」。对比两幅白桌纹理。
第一幅仅杯口亮，第二幅让白桌局部失纹。
```

**灯光师为什么这样做**　重要表面的细节决定曝光取舍。

[布光与方向](09-lighting.md) · [全部选项](README.md) · [色彩理论](11-color.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Lighting patterns and direction](09-lighting.md#english) · [All options](README.md#english) · [Color relationships](11-color.md#english)

# 10　Light quality and effects

> [Glossary](#en-terms) · [9 additional terms](#en-more) · [Jump to prompts](#en-10-01) · [All terms](../../../TERMS.md#en-a10)

How do edge softness, contrast and overall brightness differ?

**Separate three controls**　[Hard light](#en-10-01) · [Soft light](#en-10-02) · [Diffused light](#en-10-03) · [Low contrast](#en-10-04) · [Moderate contrast](#en-10-05) · [High contrast](#en-10-06) · [High key](#en-10-07) · [Midtone dominant](#en-10-08) · [Low key](#en-10-09)

**Place effects in space**　[Warm light](#en-10-10) · [Cool light](#en-10-11) · [Mixed temperatures](#en-10-12) · [Colored light](#en-10-13) · [Volumetric light](#en-10-14) · [Wet reflections](#en-10-15) · [Bokeh](#en-10-16) · [Bloom](#en-10-17) · [Lens flare](#en-10-18) · [Patterned shadows](#en-10-19) · [Silhouette](#en-10-20)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Hard light](#en-10-01) | 硬光 | A narrow transition creates crisp shadow edges. | Hard light |
| [Soft light](#en-10-02) | 柔光 | A broad shadow transition often comes from a large apparent source. | Soft light |
| [Diffusion](#en-10-03) | 漫射 | Scatter light across directions to change its apparent spread. | Diffused light |
| [Low contrast](#en-10-04) | 低反差 | Small tonal differences keep values close. | Low contrast |
| [Moderate contrast](#en-10-05) | 中等反差 | Light and dark separate with intermediate tones intact. | Moderate contrast |
| [High contrast](#en-10-06) | 高反差 | Major light and dark areas differ strongly. | High contrast |
| [High key](#en-10-07) | 高调 | Light tones dominate with some dark details retained. | High key |
| [Midtones](#en-10-08) | 中间调 | Values between deep shadows and bright highlights. | Midtone dominant |
| [Low key](#en-10-09) | 低调 | Dark values dominate with selective bright accents. | Low key |
| [Warm light](#en-10-10) | 暖色光 | Illumination appears yellow or orange relative to neutral. | Warm light |
| [Cool light](#en-10-11) | 冷色光 | Illumination appears blue relative to neutral. | Cool light |
| [Mixed color temperatures](#en-10-12) | 混合色温 | Sources with different warm and cool casts coexist. | Mixed temperatures |
| [Gelled lighting](#en-10-13) | 色片布光 | Colored filters tint a source or inspire its simulated tint. | Colored light |
| [Volumetric lighting](#en-10-14) | 体积光 | Scattering in mist or dust reveals a beam in air. | Volumetric light |
| [Specular reflection](#en-10-15) | 镜面反射 | A smooth surface reflects light strongly in particular directions. | Wet reflections |
| [Bokeh](#en-10-16) | 散景 | The character of defocus, including blurred highlights. | Bokeh |
| [Bloom](#en-10-17) | 辉光 | A soft spill surrounds intense highlights. | Bloom |
| [Lens flare](#en-10-18) | 镜头眩光 | Stray lens light creates ghosts or reduces contrast. | Lens flare |
| [Gobo projection](#en-10-19) | 图案投影 | A patterned mask shapes light into motifs such as window bars. | Patterned shadows |
| [Silhouette](#en-10-20) | 剪影 | A dark outline with little internal detail stands against light. | Silhouette |

<a id="en-more"></a>

**9 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning |
| --- | --- | --- |
| [Lighting ratio](#en-x01) | 光比 | Specify what is compared, such as lit and shadow sides or key and fill. |
| [Penumbra](#en-x02) | 半影 | Transition where a source is partly blocked. |
| [Specular highlight](#en-x03) | 高光 | A bright reflection of a source on a surface. |
| [Caustics](#en-x04) | 焦散 | Bright patterns from concentrated reflected or refracted light. |
| [Vignetting](#en-x05) | 边缘暗角 | Light falls off toward the frame edges. |
| [Inverse-square law](#en-x06) | 平方反比定律（逆平方定律） | Ideal point-source illuminance varies with inverse distance squared. |
| [Flag](#en-x07) | 遮光旗 | Opaque panel blocking selected light. |
| [Beam angle](#en-x08) | 光束扩散角 | Angular spread of a light beam. |
| [Overexposure](#en-x09) | 过曝 | Excess exposure reduces highlight detail. |

Further reading · [光照与距离 · Inverse-square law](https://www.scantips.com/lights/flashbasics1.html)

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../../TERMS.md#en-a10)

## A white porcelain cup on a table

A large close window softens edges while black card opposite preserves deep shade. White backing increases pale area. For a catalog separate rim from background before pursuing high key.

> Read softness at the shadow edge and contrast across extremes. Soft light can still give deep shadows.

<a id="en-10-01"></a>

### 10-01　Hard light

[中文](#zh-10-01) · [Chapter menu](#english)

**Hard light · 硬光**　A narrow transition creates crisp shadow edges.　[Glossary](#en-terms)

![Hard light — A narrow transition creates crisp shadow edges.](figures/10-01.png)

**Choose by effect**　Cast a sharp shadow from a small distant lamp. For “Wrap form in broad light from a nearby window” try [Soft light](10-quality.md#en-10-02).

**Beginner**

```text
Hard light. A white porcelain cup on a table.
```

**Intermediate**

```text
Hard light. A white porcelain cup on a table. Cast a sharp shadow from a small
distant lamp.
```

**Advanced**

```text
Hard light. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Cast a sharp shadow from a small distant lamp. One upper-left light. Resolve
the handle opening in shadow and a narrow rim glint.
```

**Why it works**　A small angular source narrows penumbra. The handle gap fills early with penumbra, making it a useful softness test.

**Adjust or reconsider**　Diffuse if brittle.

<a id="en-10-02"></a>

### 10-02　Soft light

[中文](#zh-10-02) · [Chapter menu](#english)

**Soft light · 柔光**　A broad shadow transition often comes from a large apparent source.　[Glossary](#en-terms)

![Soft light — A broad shadow transition often comes from a large apparent source.](figures/10-02.png)

**Choose by effect**　Wrap form in broad light from a nearby window. For “Light through a glowing sheer curtain” try [Diffused light](10-quality.md#en-10-03).

**Beginner**

```text
Soft light. A white porcelain cup on a table.
```

**Intermediate**

```text
Soft light. A white porcelain cup on a table. Wrap form in broad light from a
nearby window.
```

**Advanced**

```text
Soft light. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Wrap form in broad light from a nearby window. Broaden the reflection and
feather the shadow away from a dark contact base.
```

**Why it works**　A broad source widens penumbra. Greater separation from the table widens the area seeing only part of the source.

**Adjust or reconsider**　Anchor the contact line if floating.

<a id="en-10-03"></a>

### 10-03　Diffused light

[中文](#zh-10-03) · [Chapter menu](#english)

**Diffusion · 漫射**　Scatter light across directions to change its apparent spread.　[Glossary](#en-terms)

![Diffusion — Scatter light across directions to change its apparent spread.](figures/10-03.png)

**Choose by effect**　Light through a glowing sheer curtain. For “Cast a sharp shadow from a small distant lamp” try [Hard light](10-quality.md#en-10-01).

**Beginner**

```text
Diffused light. A white porcelain cup on a table.
```

**Intermediate**

```text
Diffused light. A white porcelain cup on a table. Light through a glowing
sheer curtain.
```

**Advanced**

```text
Diffused light. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Light through a glowing sheer curtain. Turn the whole window into a source.
Remove the solar hotspot and retain a gray right edge.
```

**Why it works**　A large lit diffuser softens. A small illuminated patch of curtain may still behave like a small source.

**Adjust or reconsider**　Block direct leaks if hard edges remain.

<a id="en-10-04"></a>

### 10-04　Low contrast

[中文](#zh-10-04) · [Chapter menu](#english)

**Low contrast · 低反差**　Small tonal differences keep values close.　[Glossary](#en-terms)

![Low contrast — Small tonal differences keep values close.](figures/10-04.png)

**Choose by effect**　Keep bright and shaded planes close in value. For “Set white porcelain against deep shadow” try [High contrast](10-quality.md#en-10-06).

**Beginner**

```text
Low contrast. A white porcelain cup on a table.
```

**Intermediate**

```text
Low contrast. A white porcelain cup on a table. Keep bright and shaded planes
close in value.
```

**Advanced**

```text
Low contrast. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Keep bright and shaded planes close in value. Bounce into the right side,
leaving a pale gray line inside the lip.
```

**Why it works**　Close values feel quiet. Wall bounce narrows the brightness gap without turning the cup.

**Adjust or reconsider**　Darken backing if contours vanish.

<a id="en-10-05"></a>

### 10-05　Moderate contrast

[中文](#zh-10-05) · [Chapter menu](#english)

**Moderate contrast · 中等反差**　Light and dark separate with intermediate tones intact.　[Glossary](#en-terms)

![Moderate contrast — Light and dark separate with intermediate tones intact.](figures/10-05.png)

**Choose by effect**　Hold texture in both light and shade. For “Keep bright and shaded planes close in value” try [Low contrast](10-quality.md#en-10-04).

**Beginner**

```text
Moderate contrast. A white porcelain cup on a table.
```

**Intermediate**

```text
Moderate contrast. A white porcelain cup on a table. Hold texture in both
light and shade.
```

**Advanced**

```text
Moderate contrast. A white porcelain cup on a table. Side-on still life,
handle right, gray wall, level table edge.
Hold texture in both light and shade. Roll white into midgray, deepen the
handle recess and retain wood grain in shadow.
```

**Why it works**　Texture and volume coexist. Visible grain in shade preserves information about the support.

**Adjust or reconsider**　Reduce fill if flat.

<a id="en-10-06"></a>

### 10-06　High contrast

[中文](#zh-10-06) · [Chapter menu](#english)

**High contrast · 高反差**　Major light and dark areas differ strongly.　[Glossary](#en-terms)

![High contrast — Major light and dark areas differ strongly.](figures/10-06.png)

**Choose by effect**　Set white porcelain against deep shadow. For “Hold texture in both light and shade” try [Moderate contrast](10-quality.md#en-10-05).

**Beginner**

```text
High contrast. A white porcelain cup on a table.
```

**Intermediate**

```text
High contrast. A white porcelain cup on a table. Set white porcelain against
deep shadow.
```

**Advanced**

```text
High contrast. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Set white porcelain against deep shadow. Use black negative fill on the right.
Cut one white rim arc against near black.
```

**Why it works**　Adjacent extremes emphasize shape. Removing stray bounce with black card protects the white edge better than global dimming.

**Adjust or reconsider**　Reflect a strip onto a lost handle.

<a id="en-10-07"></a>

### 10-07　High key

[中文](#zh-10-07) · [Chapter menu](#english)

**High key · 高调**　Light tones dominate with some dark details retained.　[Glossary](#en-terms)

![High key — Light tones dominate with some dark details retained.](figures/10-07.png)

**Choose by effect**　Fill most of the frame with pale values. For “Light a small corner of a dim room” try [Low key](10-quality.md#en-10-09).

**Beginner**

```text
High key. A white porcelain cup on a table.
```

**Intermediate**

```text
High key. A white porcelain cup on a table. Fill most of the frame with pale
values.
```

**Advanced**

```text
High key. A white porcelain cup on a table. Side-on still life, handle right,
gray wall, level table edge.
Fill most of the frame with pale values. Lighten wall and table nearly to
white. Separate the rim in gray and retain glaze detail.
```

**Why it works**　Pale area conveys lightness. Broad whites and a gray rim combine cleanliness with thickness for pale products.

**Adjust or reconsider**　Restore glaze if clipped.

<a id="en-10-08"></a>

### 10-08　Midtone dominant

[中文](#zh-10-08) · [Chapter menu](#english)

**Midtones · 中间调**　Values between deep shadows and bright highlights.　[Glossary](#en-terms)

![Midtones — Values between deep shadows and bright highlights.](figures/10-08.png)

**Choose by effect**　Let gray wall and wood dominate. For “Fill most of the frame with pale values” try [High key](10-quality.md#en-10-07).

**Beginner**

```text
Midtone dominant. A white porcelain cup on a table.
```

**Intermediate**

```text
Midtone dominant. A white porcelain cup on a table. Let gray wall and wood
dominate.
```

**Advanced**

```text
Midtone dominant. A white porcelain cup on a table. Side-on still life, handle
right, gray wall, level table edge.
Let gray wall and wood dominate. Match wall and table values, reserve a
quarter for white and place the darkest tone inside.
```

**Why it works**　Midgray provides a reference. A dark interior lip distinguishes a hollow vessel from a solid form.

**Adjust or reconsider**　Add a narrow highlight if dull.

<a id="en-10-09"></a>

### 10-09　Low key

[中文](#zh-10-09) · [Chapter menu](#english)

**Low key · 低调**　Dark values dominate with selective bright accents.　[Glossary](#en-terms)

![Low key — Dark values dominate with selective bright accents.](figures/10-09.png)

**Choose by effect**　Light a small corner of a dim room. For “Fill most of the frame with pale values” try [High key](10-quality.md#en-10-07).

**Beginner**

```text
Low key. A white porcelain cup on a table.
```

**Intermediate**

```text
Low key. A white porcelain cup on a table. Light a small corner of a dim room.
```

**Advanced**

```text
Low key. A white porcelain cup on a table. Side-on still life, handle right,
gray wall, level table edge.
Light a small corner of a dim room. Lose the table edge into charcoal gray.
Trace rim and handle with light over subtle dark texture.
```

**Why it works**　Dark area sets mood. Two interrupted arcs let viewers complete the vessel in darkness.

**Adjust or reconsider**　Widen the lit patch if illegible.

## A cyclist pausing at a tunnel mouth in rain

Beams occupy mist, reflections lie on wet ground and flare follows the camera. Test each against occlusion and dry surfaces. Favor the effect that explains depth.

> Test one effect and trace it to a source. Resist glowing every edge for realism.

<a id="en-10-10"></a>

### 10-10　Warm light

[中文](#zh-10-10) · [Chapter menu](#english)

**Warm light · 暖色光**　Illumination appears yellow or orange relative to neutral.　[Glossary](#en-terms)

![Warm light — Illumination appears yellow or orange relative to neutral.](figures/10-10.png)

**Choose by effect**　Cast amber on the face. For “Cast icy streetlight on helmet” try [Cool light](10-quality.md#en-10-11).

**Beginner**

```text
Warm light. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Warm light. A cyclist pausing at a tunnel mouth in rain. Cast amber on the
face.
```

**Advanced**

```text
Warm light. A cyclist pausing at a tunnel mouth in rain. Night side view with
a wet road, distant cars and a nearby wall lamp.
Cast amber on the face. Warm near skin, reflect orange on the bar and keep the
exit neutral.
```

**Why it works**　Local warmth feels close. Restrict warmth to illuminated surfaces to keep the background as reference.

**Adjust or reconsider**　Reduce tint if skin turns orange.

<a id="en-10-11"></a>

### 10-11　Cool light

[中文](#zh-10-11) · [Chapter menu](#english)

**Cool light · 冷色光**　Illumination appears blue relative to neutral.　[Glossary](#en-terms)

![Cool light — Illumination appears blue relative to neutral.](figures/10-11.png)

**Choose by effect**　Cast icy streetlight on helmet. For “Cast amber on the face” try [Warm light](10-quality.md#en-10-10).

**Beginner**

```text
Cool light. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Cool light. A cyclist pausing at a tunnel mouth in rain. Cast icy streetlight
on helmet.
```

**Advanced**

```text
Cool light. A cyclist pausing at a tunnel mouth in rain. Night side view with
a wet road, distant cars and a nearby wall lamp.
Cast icy streetlight on helmet. Reflect cyan on silver tubing, retain some
blush and shade in slate.
```

**Why it works**　Natural skin provides contrast. A blush separates cold surroundings from lifeless skin.

**Adjust or reconsider**　Neutralize the face if too blue.

<a id="en-10-12"></a>

### 10-12　Mixed temperatures

[中文](#zh-10-12) · [Chapter menu](#english)

**Mixed color temperatures · 混合色温**　Sources with different warm and cool casts coexist.　[Glossary](#en-terms)

![Mixed color temperatures — Sources with different warm and cool casts coexist.](figures/10-12.png)

**Choose by effect**　Warm tunnel, cool exit. For “Reflect magenta along the frame” try [Colored light](10-quality.md#en-10-13).

**Beginner**

```text
Mixed temperatures. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Mixed temperatures. A cyclist pausing at a tunnel mouth in rain. Warm tunnel,
cool exit.
```

**Advanced**

```text
Mixed temperatures. A cyclist pausing at a tunnel mouth in rain. Night side
view with a wet road, distant cars and a nearby wall lamp.
Warm tunnel, cool exit. Turn the face to cool light. Rim the shoulder in amber
and blend at the jaw.
```

**Why it works**　Zoning shows space. Separate sources on opposite sides suggest transition out of the tunnel.

**Adjust or reconsider**　Reduce mixing if muddy.

<a id="en-10-13"></a>

### 10-13　Colored light

[中文](#zh-10-13) · [Chapter menu](#english)

**Gelled lighting · 色片布光**　Colored filters tint a source or inspire its simulated tint.　[Glossary](#en-terms)

![Gelled lighting — Colored filters tint a source or inspire its simulated tint.](figures/10-13.png)

**Choose by effect**　Reflect magenta along the frame. For “Warm tunnel, cool exit” try [Mixed temperatures](10-quality.md#en-10-12).

**Beginner**

```text
Colored light. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Colored light. A cyclist pausing at a tunnel mouth in rain. Reflect magenta
along the frame.
```

**Advanced**

```text
Colored light. A cyclist pausing at a tunnel mouth in rain. Night side view
with a wet road, distant cars and a nearby wall lamp.
Reflect magenta along the frame. Tint only wet tubing and the near cuff
against neutral gray.
```

**Why it works**　Surface boundaries localize color. Wet tubing preserves a lamp shape more distinctly than rough wall.

**Adjust or reconsider**　Specify unlit zones if flooded.

<a id="en-10-14"></a>

### 10-14　Volumetric light

[中文](#zh-10-14) · [Chapter menu](#english)

**Volumetric lighting · 体积光**　Scattering in mist or dust reveals a beam in air.　[Glossary](#en-terms)

![Volumetric lighting — Scattering in mist or dust reveals a beam in air.](figures/10-14.png)

**Choose by effect**　Send a diagonal beam through mist. For “Blur distant headlights into discs” try [Bokeh](10-quality.md#en-10-16).

**Beginner**

```text
Volumetric light. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Volumetric light. A cyclist pausing at a tunnel mouth in rain. Send a diagonal
beam through mist.
```

**Advanced**

```text
Volumetric light. A cyclist pausing at a tunnel mouth in rain. Night side view
with a wet road, distant cars and a nearby wall lamp.
Send a diagonal beam through mist. Interrupt the beam at the wheel. Reveal
sparse vapor and clear air elsewhere.
```

**Why it works**　Scattering reveals the path. A break in the beam places the wheel inside the mist.

**Adjust or reconsider**　Thin mist if solid.

<a id="en-10-15"></a>

### 10-15　Wet reflections

[中文](#zh-10-15) · [Chapter menu](#english)

**Specular reflection · 镜面反射**　A smooth surface reflects light strongly in particular directions.　[Glossary](#en-terms)

![Specular reflection — A smooth surface reflects light strongly in particular directions.](figures/10-15.png)

**Choose by effect**　Stretch lamp reflections over asphalt. For “Soften the wall lamp with a halo” try [Bloom](10-quality.md#en-10-17).

**Beginner**

```text
Wet reflections. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Wet reflections. A cyclist pausing at a tunnel mouth in rain. Stretch lamp
reflections over asphalt.
```

**Advanced**

```text
Wet reflections. A cyclist pausing at a tunnel mouth in rain. Night side view
with a wet road, distant cars and a nearby wall lamp.
Stretch lamp reflections over asphalt. Align streaks with lamps, break them
over grit and ripples and stop at dry patches.
```

**Why it works**　Reflections follow surfaces. The streak depends on viewpoint and slope, unlike a copied sign.

**Adjust or reconsider**　Add ripples if mirrorlike.

<a id="en-10-16"></a>

### 10-16　Bokeh

[中文](#zh-10-16) · [Chapter menu](#english)

**Bokeh · 散景**　The character of defocus, including blurred highlights.　[Glossary](#en-terms)

![Bokeh — The character of defocus, including blurred highlights.](figures/10-16.png)

**Choose by effect**　Blur distant headlights into discs. For “Send a diagonal beam through mist” try [Volumetric light](10-quality.md#en-10-14).

**Beginner**

```text
Bokeh. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Bokeh. A cyclist pausing at a tunnel mouth in rain. Blur distant headlights
into discs.
```

**Advanced**

```text
Bokeh. A cyclist pausing at a tunnel mouth in rain. Night side view with a wet
road, distant cars and a nearby wall lamp.
Blur distant headlights into discs. Focus on brake lever. Keep near edges
legible and distant lights as separate soft discs.
```

**Why it works**　Defocus spreads points. Small lights make distinct discs. A broad wall becomes a soft field.

**Adjust or reconsider**　Thin distant lights if crowded.

<a id="en-10-17"></a>

### 10-17　Bloom

[中文](#zh-10-17) · [Chapter menu](#english)

**Bloom · 辉光**　A soft spill surrounds intense highlights.　[Glossary](#en-terms)

![Bloom — A soft spill surrounds intense highlights.](figures/10-17.png)

**Choose by effect**　Soften the wall lamp with a halo. For “Let oncoming headlights leave faint ghosts” try [Lens flare](10-quality.md#en-10-18).

**Beginner**

```text
Bloom. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Bloom. A cyclist pausing at a tunnel mouth in rain. Soften the wall lamp with
a halo.
```

**Advanced**

```text
Bloom. A cyclist pausing at a tunnel mouth in rain. Night side view with a wet
road, distant cars and a nearby wall lamp.
Soften the wall lamp with a halo. Limit spill to the shade margin. Keep bike
edges crisp.
```

**Why it works**　Spill suggests intensity. Bloom obscures nearby detail. Keep important lettering away from the halo.

**Adjust or reconsider**　Tighten it if hazy.

<a id="en-10-18"></a>

### 10-18　Lens flare

[中文](#zh-10-18) · [Chapter menu](#english)

**Lens flare · 镜头眩光**　Stray lens light creates ghosts or reduces contrast.　[Glossary](#en-terms)

![Lens flare — Stray lens light creates ghosts or reduces contrast.](figures/10-18.png)

**Choose by effect**　Let oncoming headlights leave faint ghosts. For “Blur distant headlights into discs” try [Bokeh](10-quality.md#en-10-16).

**Beginner**

```text
Lens flare. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Lens flare. A cyclist pausing at a tunnel mouth in rain. Let oncoming
headlights leave faint ghosts.
```

**Advanced**

```text
Lens flare. A cyclist pausing at a tunnel mouth in rain. Night side view with
a wet road, distant cars and a nearby wall lamp.
Let oncoming headlights leave faint ghosts. Place two translucent ghosts along
the light-to-center axis away from the face.
```

**Why it works**　Internal reflections imply stray light. View-dependent ghosts imply the photographer faces intense light.

**Adjust or reconsider**　Move the source if obscuring eyes.

<a id="en-10-19"></a>

### 10-19　Patterned shadows

[中文](#zh-10-19) · [Chapter menu](#english)

**Gobo projection · 图案投影**　A patterned mask shapes light into motifs such as window bars.　[Glossary](#en-terms)

![Gobo projection — A patterned mask shapes light into motifs such as window bars.](figures/10-19.png)

**Choose by effect**　Stripe the light through a grille. For “Silhouette the cyclist against the exit” try [Silhouette](10-quality.md#en-10-20).

**Beginner**

```text
Patterned shadows. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Patterned shadows. A cyclist pausing at a tunnel mouth in rain. Stripe the
light through a grille.
```

**Advanced**

```text
Patterned shadows. A cyclist pausing at a tunnel mouth in rain. Night side
view with a wet road, distant cars and a nearby wall lamp.
Stripe the light through a grille. Keep stripes straight on wall, bend over
arms and stretch across ground.
```

**Why it works**　Warp reveals receiving planes. A pattern that turns a corner distinguishes two receiving planes.

**Adjust or reconsider**　Cross a corner to avoid a decal.

<a id="en-10-20"></a>

### 10-20　Silhouette

[中文](#zh-10-20) · [Chapter menu](#english)

**Silhouette · 剪影**　A dark outline with little internal detail stands against light.　[Glossary](#en-terms)

![Silhouette — A dark outline with little internal detail stands against light.](figures/10-20.png)

**Choose by effect**　Silhouette the cyclist against the exit. For “Stripe the light through a grille” try [Patterned shadows](10-quality.md#en-10-19).

**Beginner**

```text
Silhouette. A cyclist pausing at a tunnel mouth in rain.
```

**Intermediate**

```text
Silhouette. A cyclist pausing at a tunnel mouth in rain. Silhouette the
cyclist against the exit.
```

**Advanced**

```text
Silhouette. A cyclist pausing at a tunnel mouth in rain. Night side view with
a wet road, distant cars and a nearby wall lamp.
Silhouette the cyclist against the exit. Separate arm from waist with light.
Show sky through wheels and blacken the front.
```

**Why it works**　Gaps replace detail. Once internal texture disappears all recognition depends on the outline.

**Adjust or reconsider**　Adjust pose if merged.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Lighting ratio · 光比

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Specify what is compared, such as lit and shadow sides or key and fill.

![Lighting ratio — Specify what is compared, such as lit and shadow sides or key and fill.](figures/10-21.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on Lighting
ratio.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on Lighting
ratio. Show low and high contrast variants.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on Lighting
ratio. Show low and high contrast variants. Hold the key fixed and reduce
shadow-side bounce.
```

**Professional reasoning · Lighting artist**　Changing only fill isolates contrast.

<a id="en-x02"></a>

### Extension 02　Penumbra · 半影

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Transition where a source is partly blocked.

![Penumbra — Transition where a source is partly blocked.](figures/10-22.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on
Penumbra.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on
Penumbra. Keep contact sharp and soften the far shadow.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on
Penumbra. Keep contact sharp and soften the far shadow. Use a broad window and
widen the transition gradually.
```

**Professional reasoning · Lighting artist**　Penumbra often widens away from an occluder.

<a id="en-x03"></a>

### Extension 03　Specular highlight · 高光

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A bright reflection of a source on a surface.

![Specular highlight — A bright reflection of a source on a surface.](figures/10-23.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on Specular
highlight.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on Specular
highlight. Put a thin highlight on the rim.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on Specular
highlight. Put a thin highlight on the rim. Reserve peak brightness for the
window side and grade the wall.
```

**Professional reasoning · Lighting artist**　A white outline flattens the cylinder.

<a id="en-x04"></a>

### Extension 04　Caustics · 焦散

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Bright patterns from concentrated reflected or refracted light.

![Caustics — Bright patterns from concentrated reflected or refracted light.](figures/10-24.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on
Caustics.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on
Caustics. Curve bright traces inside the shadow.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on
Caustics. Curve bright traces inside the shadow. Keep patterns near the water
projection only.
```

**Professional reasoning · Lighting artist**　Caustics depend on the transmitting object.

<a id="en-x05"></a>

### Extension 05　Vignetting · 边缘暗角

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Light falls off toward the frame edges.

![Vignetting — Light falls off toward the frame edges.](figures/10-25.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on
Vignetting.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on
Vignetting. Darken corners gently.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on
Vignetting. Darken corners gently. Fade smoothly without altering the cast
shadow.
```

**Professional reasoning · Lighting artist**　A dark ring can read as an object.

<a id="en-x06"></a>

### Extension 06　Inverse-square law · 平方反比定律（逆平方定律）

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Ideal point-source illuminance varies with inverse distance squared.

![Inverse-square law — Ideal point-source illuminance varies with inverse distance squared.](figures/10-26.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on
Inverse-square law.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on
Inverse-square law. Light two white cards with a small lamp.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on
Inverse-square law. Light two white cards with a small lamp. Double one
distance at equal incidence without bounce and mark quarter illuminance.
```

**Professional reasoning · Lighting artist**　The estimate depends on a point source.

<a id="en-x07"></a>

### Extension 07　Flag · 遮光旗

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Opaque panel blocking selected light.

![Flag — Opaque panel blocking selected light.](figures/10-27.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on Flag.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on Flag.
Block glare behind the glass.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on Flag.
Block glare behind the glass. Darken only the backdrop and preserve the rim.
```

**Professional reasoning · Lighting artist**　Blocking spill preserves subject exposure.

<a id="en-x08"></a>

### Extension 08　Beam angle · 光束扩散角

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Angular spread of a light beam.

![Beam angle — Angular spread of a light beam.](figures/10-28.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on Beam
angle.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on Beam
angle. Compare narrow and wide pools from a spotlight.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on Beam
angle. Compare narrow and wide pools from a spotlight. Fix distance and check
coverage at the table edge.
```

**Professional reasoning · Lighting artist**　Distance also affects coverage.

<a id="en-x09"></a>

### Extension 09　Overexposure · 过曝

[简体中文](#zh-x09) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Excess exposure reduces highlight detail.

![Overexposure — Excess exposure reduces highlight detail.](figures/10-29.png)

**Beginner**

```text
Draw light passing through a water glass onto a white table. Focus on
Overexposure.
```

**Intermediate**

```text
Draw light passing through a water glass onto a white table. Focus on
Overexposure. Compare texture in two bright tabletops.
```

**Advanced**

```text
Draw light passing through a water glass onto a white table. Focus on
Overexposure. Compare texture in two bright tabletops. Clip only the rim first
and lose local table texture second.
```

**Professional reasoning · Lighting artist**　Important surfaces determine acceptable clipping.

[Lighting patterns and direction](09-lighting.md#english) · [All options](README.md#english) · [Color relationships](11-color.md#english)
