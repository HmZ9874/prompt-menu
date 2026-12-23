<a id="zh"></a>

**简体中文** · [English ↓](#english)

[环境与天气](14-environment.md) · [全部选项](README.md) · [情绪与叙事](16-mood.md)

# 15　材质表现

> [本页术语表](#zh-terms) · [扩展术语 · 9 项](#zh-more) · [直接看提示词](#zh-15-01) · [全库术语索引](../../../TERMS.md#zh-a15)

不用写材质名，靠什么让人认出表面？

**从磨损辨认材料**　[湿润石板](#zh-15-01) · [粗糙红砖](#zh-15-02) · [磨砂玻璃](#zh-15-03) · [透明玻璃](#zh-15-04) · [旧木门](#zh-15-05) · [光滑金属](#zh-15-06)

**比较柔软、透光与折射**　[柔软织物](#zh-15-07) · [丝绸](#zh-15-08) · [皮肤](#zh-15-09) · [水面](#zh-15-10)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [表面湿润度](#zh-15-01) | Surface wetness | 用局部深色与反光变化表现水膜分布。 | 湿润石板 |
| [粗糙度](#zh-15-02) | Roughness | 微小表面起伏影响反光的宽窄和清晰度。 | 粗糙红砖 |
| [透射散射](#zh-15-03) | Diffuse transmission | 光穿过材料后扩散，让背后轮廓模糊。 | 磨砂玻璃 |
| [折射](#zh-15-04) | Refraction | 光穿过不同介质时可能偏折，改变后方物体外观。 | 透明玻璃 |
| [木纹](#zh-15-05) | Wood grain | 木材纤维和生长结构形成的方向纹理。 | 旧木门 |
| [金属反射](#zh-15-06) | Metallic reflection | 金属外观很大程度取决于周围环境的反射。 | 光滑金属 |
| [织纹](#zh-15-07) | Weave | 纱线交错形成可见的重复细节。 | 柔软织物 |
| [各向异性高光](#zh-15-08) | Anisotropic highlights | 高光沿不同表面方向呈现不同宽度。 | 丝绸 |
| [次表面散射](#zh-15-09) | Subsurface scattering | 光进入表面，在内部散射后从邻近位置透出。 | 皮肤 |
| [菲涅耳效应](#zh-15-10) | Fresnel effect | 水面反射强度随观察角度变化，掠视时往往更强。 | 水面 |

<a id="zh-more"></a>

**扩展术语 · 9 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 |
| --- | --- | --- |
| [反照率](#zh-x01) | Albedo | 入射光中被表面反射的比例。 |
| [法线贴图](#zh-x02) | Normal map | 改变局部表面朝向的着色计算来模拟细节。 |
| [置换贴图](#zh-x03) | Displacement map | 用贴图数据改变实际表面几何高度。 |
| [透明度](#zh-x04) | Transparency | 能透过材料看到后方景物的程度。 |
| [半透明](#zh-x05) | Translucency | 能透光但不能清楚看见后方细节。 |
| [漫反射](#zh-x06) | Diffuse reflection | 光向多个方向反射。 |
| [釉层](#zh-x07) | Clear coat | 底材上额外覆盖的透明反光层。 |
| [凹凸贴图](#zh-x08) | Bump mapping | 依据高度变化模拟表面细小起伏。 |
| [环境遮蔽](#zh-x09) | Ambient occlusion · AO | 狭缝接收环境光较少而显暗。 |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../../TERMS.md#zh-a15)

## 旧作坊入口

从同一扇窗获取反射参照。金属映出窗形，砖墙只有颗粒小影，玻璃要看到一部分窗后物。展示商品新品时删掉年代痕迹，保留材料本身的反光。

> 先判断高光是宽是窄，再写磨损集中在哪里。材质展示避免过浅景深。

<a id="zh-15-01"></a>

### 15-01　湿润石板

[English](#en-15-01) · [本章目录](#zh)

**表面湿润度 · Surface wetness**　用局部深色与反光变化表现水膜分布。　[术语表](#zh-terms)

![表面湿润度示意图，用局部深色与反光变化表现水膜分布](figures/15-01.png)

**怎么选**　板面映窗，石缝发暗。想换成「侧光照出砂粒和灰缝」，看[粗糙红砖](15-materials.md#zh-15-02)。

**初阶**

```text
作坊门前的湿石板。板面映窗，石缝发暗。
```

**中阶**

```text
作坊门前的湿石板。板面映窗，石缝发暗。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
作坊门前的湿石板。门口近景，左侧窗光斜擦表面，保留接缝。
板面映窗，石缝发暗。凹处积水连成亮片，凸起处粗糙断光，踏步前缘干涩。
```

**专业判断**　局部水膜决定反光。湿表面只有局部积水能映出完整窗形，其他部分会因石纹打散。

**调整与取舍**　像镜面就增加干斑。

<a id="zh-15-02"></a>

### 15-02　粗糙红砖

[English](#en-15-02) · [本章目录](#zh)

**粗糙度 · Roughness**　微小表面起伏影响反光的宽窄和清晰度。　[术语表](#zh-terms)

![粗糙度示意图，微小表面起伏影响反光的宽窄和清晰度](figures/15-02.png)

**怎么选**　侧光照出砂粒和灰缝。想换成「板面映窗，石缝发暗」，看[湿润石板](15-materials.md#zh-15-01)。

**初阶**

```text
旧作坊入口的红砖。侧光照出砂粒和灰缝。
```

**中阶**

```text
旧作坊入口的红砖。侧光照出砂粒和灰缝。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
旧作坊入口的红砖。门口近景，左侧窗光斜擦表面，保留接缝。
侧光照出砂粒和灰缝。砖角有小崩口，凹缝投细影，向地面逐渐返潮变深。
```

**专业判断**　微阴影比均匀噪声更显粗糙。砖墙下部深浅不一的潮痕让人推测屋外的排水环境。

**调整与取舍**　太规则就错开崩角。

<a id="zh-15-03"></a>

### 15-03　磨砂玻璃

[English](#en-15-03) · [本章目录](#zh)

**透射散射 · Diffuse transmission**　光穿过材料后扩散，让背后轮廓模糊。　[术语表](#zh-terms)

![透射散射示意图，光穿过材料后扩散，让背后轮廓模糊](figures/15-03.png)

**怎么选**　透光但只见背后人影。想换成「同时见窗内工具和淡倒影」，看[透明玻璃](15-materials.md#zh-15-04)。

**初阶**

```text
旧作坊的玻璃门。透光但只见背后人影。
```

**中阶**

```text
旧作坊的玻璃门。透光但只见背后人影。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
旧作坊的玻璃门。门口近景，左侧窗光斜擦表面，保留接缝。
透光但只见背后人影。贴玻璃的指尖轮廓较实，远处脸化成色团，表面水滴清楚。
```

**专业判断**　距离扩大散射模糊。同一玻璃上近实远虚的轮廓比均匀打糊更能解释磨砂效果。

**调整与取舍**　像透明窗就抹去远处五官。

<a id="zh-15-04"></a>

### 15-04　透明玻璃

[English](#en-15-04) · [本章目录](#zh)

**折射 · Refraction**　光穿过不同介质时可能偏折，改变后方物体外观。　[术语表](#zh-terms)

![折射示意图，光穿过不同介质时可能偏折，改变后方物体外观](figures/15-04.png)

**怎么选**　同时见窗内工具和淡倒影。想换成「透光但只见背后人影」，看[磨砂玻璃](15-materials.md#zh-15-03)。

**初阶**

```text
旧作坊的玻璃门。同时见窗内工具和淡倒影。
```

**中阶**

```text
旧作坊的玻璃门。同时见窗内工具和淡倒影。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
旧作坊的玻璃门。门口近景，左侧窗光斜擦表面，保留接缝。
同时见窗内工具和淡倒影。边缘微绿，斜看处反光较强，窗框截断反射。
```

**专业判断**　透射与反射共存。窗框的遮挡是分清反射与穿透的依据，尤其适合橱窗效果图。

**调整与取舍**　像镜子就提亮室内。

<a id="zh-15-05"></a>

### 15-05　旧木门

[English](#en-15-05) · [本章目录](#zh)

**木纹 · Wood grain**　木材纤维和生长结构形成的方向纹理。　[术语表](#zh-terms)

![木纹示意图，木材纤维和生长结构形成的方向纹理](figures/15-05.png)

**怎么选**　门板顺纹开裂。想换成「门把反射长条窗光」，看[光滑金属](15-materials.md#zh-15-06)。

**初阶**

```text
旧作坊的木门。门板顺纹开裂。
```

**中阶**

```text
旧作坊的木门。门板顺纹开裂。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
旧作坊的木门。门口近景，左侧窗光斜擦表面，保留接缝。
门板顺纹开裂。把手旁被磨亮，底边漆皮卷起，木纹在板缝处改变。
```

**专业判断**　使用频率解释磨损。频繁摩擦使门把周围和少人碰到的高处形成可读的光泽差。

**调整与取舍**　像贴图就打断连续木纹。

<a id="zh-15-06"></a>

### 15-06　光滑金属

[English](#en-15-06) · [本章目录](#zh)

**金属反射 · Metallic reflection**　金属外观很大程度取决于周围环境的反射。　[术语表](#zh-terms)

![金属反射示意图，金属外观很大程度取决于周围环境的反射](figures/15-06.png)

**怎么选**　门把反射长条窗光。想换成「门板顺纹开裂」，看[旧木门](15-materials.md#zh-15-05)。

**初阶**

```text
作坊门口的金属把手。门把反射长条窗光。
```

**中阶**

```text
作坊门口的金属把手。门把反射长条窗光。门口近景，左侧窗光斜擦表面，保留接缝。
```

**高阶**

```text
作坊门口的金属把手。门口近景，左侧窗光斜擦表面，保留接缝。
门把反射长条窗光。亮带随曲面收窄，旁边紧贴暗带，指腹接触处有淡油痕。
```

**专业判断**　明暗映出周围环境。曲面上相邻亮带和暗带的宽度变化是判断弯曲程度的线索。

**调整与取舍**　像灰塑料就加强深色反射。

## 手托丝巾和水杯

用指尖作为尺度。褶皱方向解释受力，亮带宽度表现光泽，水线下的位移说明折射。微距若只剩纹理，后退让手掌与道具的连接重新入画。

> 让光源位置一致，只改材质响应。看哪一处反光最集中。

<a id="zh-15-07"></a>

### 15-07　柔软织物

[English](#en-15-07) · [本章目录](#zh)

**织纹 · Weave**　纱线交错形成可见的重复细节。　[术语表](#zh-terms)

![织纹示意图，纱线交错形成可见的重复细节](figures/15-07.png)

**怎么选**　布从掌缘自然垂落。想换成「光带绕过褶峰」，看[丝绸](15-materials.md#zh-15-08)。

**初阶**

```text
掌心托一块棉布。布从掌缘自然垂落。
```

**中阶**

```text
掌心托一块棉布。布从掌缘自然垂落。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
```

**高阶**

```text
掌心托一块棉布。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
布从掌缘自然垂落。受压处密褶，自由端宽弧，布边细绒截住侧光。
```

**专业判断**　褶距说明受力。重力让无支撑的布垂下，接触手掌的地方则应改变方向。

**调整与取舍**　像纸板就柔化折角。

<a id="zh-15-08"></a>

### 15-08　丝绸

[English](#en-15-08) · [本章目录](#zh)

**各向异性高光 · Anisotropic highlights**　高光沿不同表面方向呈现不同宽度。　[术语表](#zh-terms)

![各向异性高光示意图，高光沿不同表面方向呈现不同宽度](figures/15-08.png)

**怎么选**　光带绕过褶峰。想换成「布从掌缘自然垂落」，看[柔软织物](15-materials.md#zh-15-07)。

**初阶**

```text
手托丝巾和水杯。光带绕过褶峰。
```

**中阶**

```text
手托丝巾和水杯。光带绕过褶峰。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
```

**高阶**

```text
手托丝巾和水杯。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
光带绕过褶峰。顺织向拉长反光，亮带在谷底消失，边缘薄而微透。
```

**专业判断**　方向性光泽区别于棉。丝光亮带会跨过局部色彩变化，顺着纹理在弧面上移动。

**调整与取舍**　像金属就减暗带反差。

<a id="zh-15-09"></a>

### 15-09　皮肤

[English](#en-15-09) · [本章目录](#zh)

**次表面散射 · Subsurface scattering**　光进入表面，在内部散射后从邻近位置透出。　[术语表](#zh-terms)

![次表面散射示意图，光进入表面，在内部散射后从邻近位置透出](figures/15-09.png)

**怎么选**　指腹受压发浅。想换成「杯中水线微弯」，看[水面](15-materials.md#zh-15-10)。

**初阶**

```text
手托丝巾和水杯。指腹受压发浅。
```

**中阶**

```text
手托丝巾和水杯。指腹受压发浅。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
```

**高阶**

```text
手托丝巾和水杯。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
指腹受压发浅。关节保留横纹，指缘透暖红，只有隆起处有细微油光。
```

**专业判断**　透光和受压色差提示活体。关节纹路会在屈指的一侧变密，能同时交代皮肤和动作。

**调整与取舍**　蜡感重就降低均匀高光。

<a id="zh-15-10"></a>

### 15-10　水面

[English](#en-15-10) · [本章目录](#zh)

**菲涅耳效应 · Fresnel effect**　水面反射强度随观察角度变化，掠视时往往更强。　[术语表](#zh-terms)

![菲涅耳效应示意图，水面反射强度随观察角度变化，掠视时往往更强](figures/15-10.png)

**怎么选**　杯中水线微弯。想换成「指腹受压发浅」，看[皮肤](15-materials.md#zh-15-09)。

**初阶**

```text
手托丝巾和水杯。杯中水线微弯。
```

**中阶**

```text
手托丝巾和水杯。杯中水线微弯。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
```

**高阶**

```text
手托丝巾和水杯。静物特写，侧窗，灰桌，清晰的指尖与杯沿。
杯中水线微弯。靠杯壁处水面微升，杯后织纹在水线下错位，桌面有弯曲亮斑。
```

**专业判断**　折射让透明水可见。隔着水看背景时只让穿过水的部分错位，水线以上要恢复原状。

**调整与取舍**　像实心块就保留透视背景。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　反照率 · Albedo

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　入射光中被表面反射的比例。

![反照率示意图，入射光中被表面反射的比例](figures/15-11.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「反照率」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「反照率」。比较浅砖和深砖。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「反照率」。比较浅砖和深砖。
锁定粗糙度和照度，只调漫反射底色。
```

**材质艺术家为什么这样做**　不锁照明就难分清颜色与阴影。

<a id="zh-x02"></a>

### 扩展 02　法线贴图 · Normal map

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　改变局部表面朝向的着色计算来模拟细节。

![法线贴图示意图，改变局部表面朝向的着色计算来模拟细节](figures/15-12.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「法线贴图」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「法线贴图」。给砖面模拟细坑。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「法线贴图」。给砖面模拟细坑。
掠射光下有明暗但边缘轮廓保持平直。
```

**材质艺术家为什么这样做**　法线影响着色，不改变几何外形。

<a id="zh-x03"></a>

### 扩展 03　置换贴图 · Displacement map

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　用贴图数据改变实际表面几何高度。

![置换贴图示意图，用贴图数据改变实际表面几何高度](figures/15-13.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「置换贴图」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「置换贴图」。把砖雕花纹做成立体。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「置换贴图」。把砖雕花纹做成立体。
侧视可见轮廓起伏和小投影。
```

**材质艺术家为什么这样做**　从边缘能直接检验是否真有高度。

<a id="zh-x04"></a>

### 扩展 04　透明度 · Transparency

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　能透过材料看到后方景物的程度。

![透明度示意图，能透过材料看到后方景物的程度](figures/15-14.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「透明度」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「透明度」。换成透明玻璃砖。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「透明度」。换成透明玻璃砖。
背后方格能辨认，边缘允许折射位移。
```

**材质艺术家为什么这样做**　参照线能展示透过材料看清细节的程度。

<a id="zh-x05"></a>

### 扩展 05　半透明 · Translucency

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　能透光但不能清楚看见后方细节。

![半透明示意图，能透光但不能清楚看见后方细节](figures/15-15.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「半透明」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「半透明」。换成乳白透光砖。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「半透明」。换成乳白透光砖。
后方灯亮而方格消失。
```

**材质艺术家为什么这样做**　透光与看清图案是两种能力。

<a id="zh-x06"></a>

### 扩展 06　漫反射 · Diffuse reflection

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　光向多个方向反射。

![漫反射示意图，光向多个方向反射](figures/15-16.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「漫反射」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「漫反射」。未上釉砖面光泽弱。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「漫反射」。未上釉砖面光泽弱。
保留宽阔明暗变化，不画清楚灯影。
```

**材质艺术家为什么这样做**　漫反射仍会受表面朝向影响。

<a id="zh-x07"></a>

### 扩展 07　釉层 · Clear coat

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　底材上额外覆盖的透明反光层。

![釉层示意图，底材上额外覆盖的透明反光层](figures/15-17.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「釉层」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「釉层」。半块上釉半块未上釉。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「釉层」。半块上釉半块未上釉。
跨边界花色连续，窗影只在釉面清晰。
```

**材质艺术家为什么这样做**　同底色便于看出表层差异。

<a id="zh-x08"></a>

### 扩展 08　凹凸贴图 · Bump mapping

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　依据高度变化模拟表面细小起伏。

![凹凸贴图示意图，依据高度变化模拟表面细小起伏](figures/15-18.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「凹凸贴图」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「凹凸贴图」。做细砂质感。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「凹凸贴图」。做细砂质感。
只让局部明暗起伏，保持砖边笔直。
```

**材质艺术家为什么这样做**　细节无需改变整体外形。

<a id="zh-x09"></a>

### 扩展 09　环境遮蔽 · Ambient occlusion · AO

[English](#en-x09) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　狭缝接收环境光较少而显暗。

![环境遮蔽示意图，狭缝接收环境光较少而显暗](figures/15-19.png)

**初阶**

```text
做一组同灯位的陶砖材质样片。重点表现「环境遮蔽」。
```

**中阶**

```text
做一组同灯位的陶砖材质样片。重点表现「环境遮蔽」。压暗砖缝与接触角。
```

**高阶**

```text
做一组同灯位的陶砖材质样片。重点表现「环境遮蔽」。压暗砖缝与接触角。
缝心最暗，宽面不加均匀黑边。
```

**材质艺术家为什么这样做**　遮蔽随空间封闭程度变化。

[环境与天气](14-environment.md) · [全部选项](README.md) · [情绪与叙事](16-mood.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Place and weather](14-environment.md#english) · [All options](README.md#english) · [Mood and visual storytelling](16-mood.md#english)

# 15　Material studies

> [Glossary](#en-terms) · [9 additional terms](#en-more) · [Jump to prompts](#en-15-01) · [All terms](../../../TERMS.md#en-a15)

Which visual clues identify a surface?

**Identify material through wear**　[Wet slate](#en-15-01) · [Rough red brick](#en-15-02) · [Frosted glass](#en-15-03) · [Clear glass](#en-15-04) · [Weathered wood](#en-15-05) · [Polished metal](#en-15-06)

**Compare softness, transmission and refraction**　[Soft textile](#en-15-07) · [Silk](#en-15-08) · [Skin](#en-15-09) · [Water](#en-15-10)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Surface wetness](#en-15-01) | 表面湿润度 | Patches of darker tone and reflection suggest surface water. | Wet slate |
| [Roughness](#en-15-02) | 粗糙度 | Microscopic irregularity affects reflection spread and clarity. | Rough red brick |
| [Diffuse transmission](#en-15-03) | 透射散射 | Passing light scatters and blurs forms behind a material. | Frosted glass |
| [Refraction](#en-15-04) | 折射 | Light bending between media can shift apparent shapes. | Clear glass |
| [Wood grain](#en-15-05) | 木纹 | Directional patterns follow wood fibers and growth. | Weathered wood |
| [Metallic reflection](#en-15-06) | 金属反射 | Reflected surroundings strongly shape a metal's appearance. | Polished metal |
| [Weave](#en-15-07) | 织纹 | Interlaced threads form repeating surface detail. | Soft textile |
| [Anisotropic highlights](#en-15-08) | 各向异性高光 | Highlights spread differently along different surface directions. | Silk |
| [Subsurface scattering](#en-15-09) | 次表面散射 | Light scatters within a material and emerges nearby. | Skin |
| [Fresnel effect](#en-15-10) | 菲涅耳效应 | Water reflections generally strengthen at grazing viewing angles. | Water |

<a id="en-more"></a>

**9 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning |
| --- | --- | --- |
| [Albedo](#en-x01) | 反照率 | Fraction of incident light reflected by a surface. |
| [Normal map](#en-x02) | 法线贴图 | Alter shading normals to simulate small surface detail. |
| [Displacement map](#en-x03) | 置换贴图 | Modify surface geometry using mapped height data. |
| [Transparency](#en-x04) | 透明度 | How clearly objects can be seen through material. |
| [Translucency](#en-x05) | 半透明 | Light passes through without a clear view beyond. |
| [Diffuse reflection](#en-x06) | 漫反射 | Light scatters in many directions. |
| [Clear coat](#en-x07) | 釉层 | A reflective transparent layer over a base. |
| [Bump mapping](#en-x08) | 凹凸贴图 | Use height variation to perturb surface shading. |
| [Ambient occlusion · AO](#en-x09) | 环境遮蔽 | Recesses receive less ambient illumination. |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../../TERMS.md#en-a15)

## An old workshop entrance

Use one reflected window. Metal retains its shape, brick shows tiny shadows and glass reveals objects behind. For new stock remove age marks and preserve material response.

> Read highlight width and localize wear. Avoid very shallow focus for material records.

<a id="en-15-01"></a>

### 15-01　Wet slate

[中文](#zh-15-01) · [Chapter menu](#english)

**Surface wetness · 表面湿润度**　Patches of darker tone and reflection suggest surface water.　[Glossary](#en-terms)

![Surface wetness — Patches of darker tone and reflection suggest surface water.](figures/15-01.png)

**Choose by effect**　Reflect a window above dark joints. For “Rake grit and mortar seams with light” try [Rough red brick](15-materials.md#en-15-02).

**Beginner**

```text
Wet slate at a workshop entrance. Reflect a window above dark joints.
```

**Intermediate**

```text
Wet slate at a workshop entrance. Reflect a window above dark joints. Close
doorway study with raking window light from the left and visible joints.
```

**Advanced**

```text
Wet slate at a workshop entrance. Close doorway study with raking window light
from the left and visible joints.
Reflect a window above dark joints. Pool glints in hollows, break reflections
on high grain and dry the step lip.
```

**Why it works**　A water film changes sheen. Only pooled areas show an intact window, broken elsewhere by slate grain.

**Adjust or reconsider**　Add dry islands if mirrorlike.

<a id="en-15-02"></a>

### 15-02　Rough red brick

[中文](#zh-15-02) · [Chapter menu](#english)

**Roughness · 粗糙度**　Microscopic irregularity affects reflection spread and clarity.　[Glossary](#en-terms)

![Roughness — Microscopic irregularity affects reflection spread and clarity.](figures/15-02.png)

**Choose by effect**　Rake grit and mortar seams with light. For “Reflect a window above dark joints” try [Wet slate](15-materials.md#en-15-01).

**Beginner**

```text
Red brick at a workshop entrance. Rake grit and mortar seams with light.
```

**Intermediate**

```text
Red brick at a workshop entrance. Rake grit and mortar seams with light. Close
doorway study with raking window light from the left and visible joints.
```

**Advanced**

```text
Red brick at a workshop entrance. Close doorway study with raking window light
from the left and visible joints.
Rake grit and mortar seams with light. Chip corners, cast thin seam shadows
and darken damp courses near ground.
```

**Why it works**　Micro shadows imply relief. Uneven tide marks near the foot imply how the doorway drains.

**Adjust or reconsider**　Vary chipped corners if regular.

<a id="en-15-03"></a>

### 15-03　Frosted glass

[中文](#zh-15-03) · [Chapter menu](#english)

**Diffuse transmission · 透射散射**　Passing light scatters and blurs forms behind a material.　[Glossary](#en-terms)

![Diffuse transmission — Passing light scatters and blurs forms behind a material.](figures/15-03.png)

**Choose by effect**　Transmit light and blur the figure behind. For “Show tools through a faint reflection” try [Clear glass](15-materials.md#en-15-04).

**Beginner**

```text
The glazed door of an old workshop. Transmit light and blur the figure behind.
```

**Intermediate**

```text
The glazed door of an old workshop. Transmit light and blur the figure behind.
Close doorway study with raking window light from the left and visible joints.
```

**Advanced**

```text
The glazed door of an old workshop. Close doorway study with raking window
light from the left and visible joints.
Transmit light and blur the figure behind. Resolve touching fingertips above a
diffuse face and crisp surface beads.
```

**Why it works**　Distance increases blur through frosting. Varying clarity with distance explains frosting better than uniform blur.

**Adjust or reconsider**　Suppress facial detail if clear.

<a id="en-15-04"></a>

### 15-04　Clear glass

[中文](#zh-15-04) · [Chapter menu](#english)

**Refraction · 折射**　Light bending between media can shift apparent shapes.　[Glossary](#en-terms)

![Refraction — Light bending between media can shift apparent shapes.](figures/15-04.png)

**Choose by effect**　Show tools through a faint reflection. For “Transmit light and blur the figure behind” try [Frosted glass](15-materials.md#en-15-03).

**Beginner**

```text
The glazed door of an old workshop. Show tools through a faint reflection.
```

**Intermediate**

```text
The glazed door of an old workshop. Show tools through a faint reflection.
Close doorway study with raking window light from the left and visible joints.
```

**Advanced**

```text
The glazed door of an old workshop. Close doorway study with raking window
light from the left and visible joints.
Show tools through a faint reflection. Tint the edge green, strengthen
glancing reflections and stop them at the frame.
```

**Why it works**　Transmission competes with reflection. Frame occlusion helps separate transmitted and reflected views in a storefront.

**Adjust or reconsider**　Brighten interior if mirrored.

<a id="en-15-05"></a>

### 15-05　Weathered wood

[中文](#zh-15-05) · [Chapter menu](#english)

**Wood grain · 木纹**　Directional patterns follow wood fibers and growth.　[Glossary](#en-terms)

![Wood grain — Directional patterns follow wood fibers and growth.](figures/15-05.png)

**Choose by effect**　Split planks along the grain. For “Stretch window light along the handle” try [Polished metal](15-materials.md#en-15-06).

**Beginner**

```text
Wooden door of an old workshop. Split planks along the grain.
```

**Intermediate**

```text
Wooden door of an old workshop. Split planks along the grain. Close doorway
study with raking window light from the left and visible joints.
```

**Advanced**

```text
Wooden door of an old workshop. Close doorway study with raking window light
from the left and visible joints.
Split planks along the grain. Polish wood near the grip. Peel paint at the
foot and change grain at joints.
```

**Why it works**　Contact explains wear. Repeated handling contrasts polished grip areas with untouched upper boards.

**Adjust or reconsider**　Break grain across boards if tiled.

<a id="en-15-06"></a>

### 15-06　Polished metal

[中文](#zh-15-06) · [Chapter menu](#english)

**Metallic reflection · 金属反射**　Reflected surroundings strongly shape a metal's appearance.　[Glossary](#en-terms)

![Metallic reflection — Reflected surroundings strongly shape a metal's appearance.](figures/15-06.png)

**Choose by effect**　Stretch window light along the handle. For “Split planks along the grain” try [Weathered wood](15-materials.md#en-15-05).

**Beginner**

```text
Metal handle at a workshop entrance. Stretch window light along the handle.
```

**Intermediate**

```text
Metal handle at a workshop entrance. Stretch window light along the handle.
Close doorway study with raking window light from the left and visible joints.
```

**Advanced**

```text
Metal handle at a workshop entrance. Close doorway study with raking window
light from the left and visible joints.
Stretch window light along the handle. Taper a highlight beside a dark band
and smudge fingerprints at contact.
```

**Why it works**　Reflected surroundings reveal metal. Changes in reflected band width reveal surface curvature.

**Adjust or reconsider**　Add dark bands if plastic.

## Hands holding a scarf and tumbler

Use fingertips for scale. Folds show force, highlight width reveals sheen and offsets indicate refraction. Pull back if macro loses the connection between hand and prop.

> Keep the same source and change surface response. Locate the tightest highlights.

<a id="en-15-07"></a>

### 15-07　Soft textile

[中文](#zh-15-07) · [Chapter menu](#english)

**Weave · 织纹**　Interlaced threads form repeating surface detail.　[Glossary](#en-terms)

![Weave — Interlaced threads form repeating surface detail.](figures/15-07.png)

**Choose by effect**　Drape cloth from the palm. For “Wrap ribbons of sheen over folds” try [Silk](15-materials.md#en-15-08).

**Beginner**

```text
Cotton cloth resting on an open palm. Drape cloth from the palm.
```

**Intermediate**

```text
Cotton cloth resting on an open palm. Drape cloth from the palm. Still-life
detail by a side window, gray table, sharp fingertips and rim.
```

**Advanced**

```text
Cotton cloth resting on an open palm. Still-life detail by a side window, gray
table, sharp fingertips and rim.
Drape cloth from the palm. Bunch compressed folds, widen hanging curves and
rim loose fibers.
```

**Why it works**　Fold spacing shows force. Gravity draws free cloth downward while the palm redirects it.

**Adjust or reconsider**　Round creases if stiff.

<a id="en-15-08"></a>

### 15-08　Silk

[中文](#zh-15-08) · [Chapter menu](#english)

**Anisotropic highlights · 各向异性高光**　Highlights spread differently along different surface directions.　[Glossary](#en-terms)

![Anisotropic highlights — Highlights spread differently along different surface directions.](figures/15-08.png)

**Choose by effect**　Wrap ribbons of sheen over folds. For “Drape cloth from the palm” try [Soft textile](15-materials.md#en-15-07).

**Beginner**

```text
Hands holding a scarf and tumbler. Wrap ribbons of sheen over folds.
```

**Intermediate**

```text
Hands holding a scarf and tumbler. Wrap ribbons of sheen over folds.
Still-life detail by a side window, gray table, sharp fingertips and rim.
```

**Advanced**

```text
Hands holding a scarf and tumbler. Still-life detail by a side window, gray
table, sharp fingertips and rim.
Wrap ribbons of sheen over folds. Stretch glints along weave, lose them in
valleys and transmit light at hems.
```

**Why it works**　Directional sheen distinguishes cotton from silk. Silk glints follow weave and curvature across changes of local color.

**Adjust or reconsider**　Soften dark bands if metallic.

<a id="en-15-09"></a>

### 15-09　Skin

[中文](#zh-15-09) · [Chapter menu](#english)

**Subsurface scattering · 次表面散射**　Light scatters within a material and emerges nearby.　[Glossary](#en-terms)

![Subsurface scattering — Light scatters within a material and emerges nearby.](figures/15-09.png)

**Choose by effect**　Pale fingertips under pressure. For “Curve the waterline slightly” try [Water](15-materials.md#en-15-10).

**Beginner**

```text
Hands holding a scarf and tumbler. Pale fingertips under pressure.
```

**Intermediate**

```text
Hands holding a scarf and tumbler. Pale fingertips under pressure. Still-life
detail by a side window, gray table, sharp fingertips and rim.
```

**Advanced**

```text
Hands holding a scarf and tumbler. Still-life detail by a side window, gray
table, sharp fingertips and rim.
Pale fingertips under pressure. Retain knuckle lines, warm translucent edges
and slight sheen on raised skin.
```

**Why it works**　Transmission and pressure suggest living tissue. Compressed joint creases reveal both skin and grip.

**Adjust or reconsider**　Vary sheen if waxy.

<a id="en-15-10"></a>

### 15-10　Water

[中文](#zh-15-10) · [Chapter menu](#english)

**Fresnel effect · 菲涅耳效应**　Water reflections generally strengthen at grazing viewing angles.　[Glossary](#en-terms)

![Fresnel effect — Water reflections generally strengthen at grazing viewing angles.](figures/15-10.png)

**Choose by effect**　Curve the waterline slightly. For “Pale fingertips under pressure” try [Skin](15-materials.md#en-15-09).

**Beginner**

```text
Hands holding a scarf and tumbler. Curve the waterline slightly.
```

**Intermediate**

```text
Hands holding a scarf and tumbler. Curve the waterline slightly. Still-life
detail by a side window, gray table, sharp fingertips and rim.
```

**Advanced**

```text
Hands holding a scarf and tumbler. Still-life detail by a side window, gray
table, sharp fingertips and rim.
Curve the waterline slightly. Raise the meniscus at glass, offset visible
threads below it and bend light onto the table.
```

**Why it works**　Refraction reveals clear water. Offset only what is seen through water, restoring the background above the line.

**Adjust or reconsider**　Restore the visible background if solid.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Albedo · 反照率

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Fraction of incident light reflected by a surface.

![Albedo — Fraction of incident light reflected by a surface.](figures/15-11.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Albedo.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Albedo. Compare
pale and dark tiles.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Albedo. Compare
pale and dark tiles. Hold roughness and light fixed and change diffuse base
color.
```

**Professional reasoning · Material artist**　Light changes confound surface color.

<a id="en-x02"></a>

### Extension 02　Normal map · 法线贴图

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Alter shading normals to simulate small surface detail.

![Normal map — Alter shading normals to simulate small surface detail.](figures/15-12.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Normal map.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Normal map.
Simulate small surface pits.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Normal map.
Simulate small surface pits. Show relief under grazing light with a straight
silhouette.
```

**Professional reasoning · Material artist**　Normals affect shading without moving geometry.

<a id="en-x03"></a>

### Extension 03　Displacement map · 置换贴图

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Modify surface geometry using mapped height data.

![Displacement map — Modify surface geometry using mapped height data.](figures/15-13.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Displacement map.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Displacement map.
Raise a relief pattern.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Displacement map.
Raise a relief pattern. Show profile changes and small cast shadows.
```

**Professional reasoning · Material artist**　The silhouette tests geometric height.

<a id="en-x04"></a>

### Extension 04　Transparency · 透明度

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　How clearly objects can be seen through material.

![Transparency — How clearly objects can be seen through material.](figures/15-14.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Transparency.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Transparency.
Switch to transparent glass tiles.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Transparency.
Switch to transparent glass tiles. Keep a grid visible behind with edge
refraction.
```

**Professional reasoning · Material artist**　A reference grid reveals clarity.

<a id="en-x05"></a>

### Extension 05　Translucency · 半透明

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Light passes through without a clear view beyond.

![Translucency — Light passes through without a clear view beyond.](figures/15-15.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Translucency.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Translucency. Use
milky translucent tile.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Translucency. Use
milky translucent tile. Transmit lamp glow while obscuring grid lines.
```

**Professional reasoning · Material artist**　Light transmission differs from image clarity.

<a id="en-x06"></a>

### Extension 06　Diffuse reflection · 漫反射

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Light scatters in many directions.

![Diffuse reflection — Light scatters in many directions.](figures/15-16.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Diffuse
reflection.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Diffuse
reflection. Use matte unglazed clay.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Diffuse
reflection. Use matte unglazed clay. Retain broad shading without a sharp lamp
image.
```

**Professional reasoning · Material artist**　Orientation still affects diffuse shading.

<a id="en-x07"></a>

### Extension 07　Clear coat · 釉层

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　A reflective transparent layer over a base.

![Clear coat — A reflective transparent layer over a base.](figures/15-17.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Clear coat.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Clear coat. Glaze
only half the tile.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Clear coat. Glaze
only half the tile. Continue pigment across the boundary and reflect windows
on glaze.
```

**Professional reasoning · Material artist**　Matched pigment reveals coating behavior.

<a id="en-x08"></a>

### Extension 08　Bump mapping · 凹凸贴图

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Use height variation to perturb surface shading.

![Bump mapping — Use height variation to perturb surface shading.](figures/15-18.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Bump mapping.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Bump mapping.
Simulate fine grit.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Bump mapping.
Simulate fine grit. Vary local shading without breaking edges.
```

**Professional reasoning · Material artist**　Fine relief can be suggested without geometry.

<a id="en-x09"></a>

### Extension 09　Ambient occlusion · AO · 环境遮蔽

[简体中文](#zh-x09) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Recesses receive less ambient illumination.

![Ambient occlusion · AO — Recesses receive less ambient illumination.](figures/15-19.png)

**Beginner**

```text
Make ceramic tile studies under identical lighting. Focus on Ambient occlusion
· AO.
```

**Intermediate**

```text
Make ceramic tile studies under identical lighting. Focus on Ambient occlusion
· AO. Darken joints and inside corners.
```

**Advanced**

```text
Make ceramic tile studies under identical lighting. Focus on Ambient occlusion
· AO. Darken joints and inside corners. Deepen narrow recesses without
outlining flat faces.
```

**Professional reasoning · Material artist**　Occlusion follows enclosure.

[Place and weather](14-environment.md#english) · [All options](README.md#english) · [Mood and visual storytelling](16-mood.md#english)
