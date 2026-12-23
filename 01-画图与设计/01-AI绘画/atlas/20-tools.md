<a id="zh"></a>

**简体中文** · [English ↓](#english)

[负面提示与修正](19-repairs.md) · [全部选项](README.md)

# 20　模型适配

> [本页术语表](#zh-terms) · [扩展术语 · 8 项](#zh-more) · [直接看提示词](#zh-20-01) · [全库术语索引](../../../TERMS.md#zh-a20)

同一个创意，怎样写成不同工具接受的输入？

**适用范围**　以下参数仅用于标明的工具。Stable Diffusion 示例以 Hugging Face Diffusers 的 StableDiffusionPipeline 为准。实验值供对照，未逐平台实测。

[OpenAI · Image prompting](https://developers.openai.com/api/docs/guides/image-prompting) · [Midjourney · Aspect ratio](https://docs.midjourney.com/hc/en-us/articles/31894244298125-Aspect-Ratio) · [Midjourney · No](https://docs.midjourney.com/hc/en-us/articles/32173351982093-No) · [Diffusers · Stable Diffusion](https://huggingface.co/docs/diffusers/api/pipelines/stable_diffusion/text2img)

**让不同工具执行同一构图**　[GPT Image 文生图](#zh-20-01) · [GPT Image 参考图编辑](#zh-20-02) · [Midjourney 画幅](#zh-20-03) · [Midjourney 排除项](#zh-20-04) · [Stable Diffusion 正向提示](#zh-20-05) · [Stable Diffusion 负向提示](#zh-20-06) · [引导强度对照](#zh-20-07) · [随机种子对照](#zh-20-08)

<a id="zh-terms"></a>

## 专业术语速查

点术语看对应练习。右栏是使用情境，同一概念也能用于其他情境。

| 术语 | English | 白话解释 | 对应练习 |
| --- | --- | --- | --- |
| [文本生成图像](#zh-20-01) | Text-to-image | 从文字描述生成一幅新图。 | GPT Image 文生图 |
| [参考图编辑](#zh-20-02) | Reference-guided editing | 以已有图像为依据，指定保留和改变的部分。 | GPT Image 参考图编辑 |
| [宽高比](#zh-20-03) | Aspect ratio | 画面宽度与高度之比，与实际像素数分开指定。 | Midjourney 画幅 |
| [排除参数](#zh-20-04) | Exclusion parameter | 在支持的工具中指定想减少的元素。 | Midjourney 排除项 |
| [正向提示词](#zh-20-05) | Positive prompt | 描述希望生成的内容和外观。 | Stable Diffusion 正向提示 |
| [负向提示词](#zh-20-06) | Negative prompt | 在支持的流程里描述希望弱化的特征。 | Stable Diffusion 负向提示 |
| [引导强度](#zh-20-07) | Guidance scale | 控制提示条件对生成过程影响的参数，过强可能损伤细节。 | 引导强度对照 |
| [随机种子](#zh-20-08) | Random seed | 初始化伪随机过程的数值，复现还依赖其他设置。 | 随机种子对照 |

<a id="zh-more"></a>

**扩展术语 · 8 项**　点第一列的术语，查看中英文解释、三档独立提示词和专业判断。

| 扩展术语 | English | 白话解释 |
| --- | --- | --- |
| [图生图](#zh-x01) | Image-to-image | 根据输入图像生成相关的新版本。 |
| [条件控制](#zh-x02) | Conditioning | 用文字或参考信息引导生成。 |
| [采样步数](#zh-x03) | Sampling steps | 在支持的生成流程中执行的迭代次数。 |
| [消融对照](#zh-x04) | Ablation | 只移除一个条件观察它的影响。 |
| [采样器](#zh-x05) | Sampler | 生成流程逐步更新样本所用的方法。 |
| [降噪强度](#zh-x06) | Denoising strength | 部分图生图流程中影响改动幅度的设置。 |
| [种子组](#zh-x07) | Seed sweep | 保持其他设置不变只换多个随机种子。 |
| [盲评](#zh-x08) | Blind evaluation | 隐藏方案身份后再评价结果。 |

[回到本页目录](#zh) · [切换到英文术语表](#en-terms) · [全库术语索引](../../../TERMS.md#zh-a20)

## 窗台上的蓝瓷壶

比较工具时保持壶的位置、朝向、背景和比例一致。先检查轮廓是否完整，再比较质感。若使用编辑模式，先附有权使用的原图，纯文生图不自动继承原图。

> 模型名是操作标签。复制内容时区分提示词、参数和操作步骤。界面与版本不同，先查本页官方文档。

<a id="zh-20-01"></a>

### 20-01　GPT Image 文生图

[English](#en-20-01) · [本章目录](#zh)

**文本生成图像 · Text-to-image**　从文字描述生成一幅新图。　[术语表](#zh-terms)

![文本生成图像示意图，从文字描述生成一幅新图](figures/20-01.png)

**怎么选**　画一张横向静物，光从左侧来。想换成「只把背景改为薄雾山谷」，看[GPT Image 参考图编辑](20-tools.md#zh-20-02)。

**初阶**

```text
窗台上的蓝瓷壶。画一张横向静物，光从左侧来。
```

**中阶**

```text
窗台上的蓝瓷壶。画一张横向静物，光从左侧来。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
画一张横向静物，光从左侧来。把壶放在左三分处，反光沿壶腹弯曲。右半边只保留浅灰墙，不加文字。
```

把提示词作为一段自然语言输入。横幅尺寸在可用输出设置里选，随后查看壶嘴是否完整。

**专业判断**　自然语言交代空间关系。把用途和右侧空墙写在一起，方便下一轮只调整排版余量。

**调整与取舍**　留白不足时写清哪一半空出。

<a id="zh-20-02"></a>

### 20-02　GPT Image 参考图编辑

[English](#en-20-02) · [本章目录](#zh)

**参考图编辑 · Reference-guided editing**　以已有图像为依据，指定保留和改变的部分。　[术语表](#zh-terms)

![参考图编辑示意图，以已有图像为依据，指定保留和改变的部分](figures/20-02.png)

**怎么选**　只把背景改为薄雾山谷。想换成「画一张横向静物，光从左侧来」，看[GPT Image 文生图](20-tools.md#zh-20-01)。

**初阶**

```text
编辑所附的蓝壶照片。窗台上的蓝瓷壶。只把背景改为薄雾山谷。
```

**中阶**

```text
编辑所附的蓝壶照片。窗台上的蓝瓷壶。只把背景改为薄雾山谷。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
只把背景改为薄雾山谷。使用所附参考图，保留把手开口、原有取景和壶身反光，只在窗外出现远山。
```

先上传原图，再发送指令。检查壶盖、把手开口、接触影，漂移时退回原图。

**专业判断**　列出不变量便于比对。编辑条件里区分可变背景与不可变的产品细节，复核时逐项对照。

**调整与取舍**　若壶形变化，回原图缩小修改范围。

<a id="zh-20-03"></a>

### 20-03　Midjourney 画幅

[English](#en-20-03) · [本章目录](#zh)

**宽高比 · Aspect ratio**　画面宽度与高度之比，与实际像素数分开指定。　[术语表](#zh-terms)

![宽高比示意图，画面宽度与高度之比，与实际像素数分开指定](figures/20-03.png)

**怎么选**　横向取景，壶放左边。想换成「窗台上只有一只壶」，看[Midjourney 排除项](20-tools.md#zh-20-04)。

**初阶**

```text
窗台上的蓝瓷壶。横向取景，壶放左边。 --ar 3:2
```

**中阶**

```text
窗台上的蓝瓷壶。横向取景，壶放左边。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。 --ar 3:2
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
横向取景，壶放左边。石窗台向右延伸，完整壶嘴远离裁边，右侧空墙。 --ar 3:2
```

末尾的 `--ar 3:2` 控制比例。只换成 `--ar 4:5` 再试，检查右侧留白还有多少。

**专业判断**　比例决定画布边界，位置仍需文字交代。画布变窄时先让出背景空间，避免把手因居中裁切而消失。

**调整与取舍**　裁边时加安全空间。

<a id="zh-20-04"></a>

### 20-04　Midjourney 排除项

[English](#en-20-04) · [本章目录](#zh)

**排除参数 · Exclusion parameter**　在支持的工具中指定想减少的元素。　[术语表](#zh-terms)

![排除参数示意图，在支持的工具中指定想减少的元素](figures/20-04.png)

**怎么选**　窗台上只有一只壶。想换成「横向取景，壶放左边」，看[Midjourney 画幅](20-tools.md#zh-20-03)。

**初阶**

```text
窗台上的蓝瓷壶。窗台上只有一只壶。 --ar 3:2 --no flowers, books, lettering
```

**中阶**

```text
窗台上的蓝瓷壶。窗台上只有一只壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。 --ar 3:2 --no flowers, books, lettering
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
窗台上只有一只壶。素色墙、空台面，壶与投影完整，窗外只有漫射天光。 --ar 3:2 --no flowers, books, lettering
```

`--no` 后各词会分别处理。只写希望移走的名词，先试去掉整段参数，再比较花和书是否减少。

**专业判断**　短名词可独立排除。若排除整个短语时某个名词也是主角的一部分，排除效果可能反过来伤及主体。

**调整与取舍**　若误删主体，检查排除列表是否含主体词。

<a id="zh-20-05"></a>

### 20-05　Stable Diffusion 正向提示

[English](#en-20-05) · [本章目录](#zh)

**正向提示词 · Positive prompt**　描述希望生成的内容和外观。　[术语表](#zh-terms)

![正向提示词示意图，描述希望生成的内容和外观](figures/20-05.png)

**怎么选**　蓝釉瓷壶，静物，侧光。想换成「干净的窗台，单只壶」，看[Stable Diffusion 负向提示](20-tools.md#zh-20-06)。

**初阶**

```text
窗台上的蓝瓷壶。蓝釉瓷壶，静物，侧光。
```

**中阶**

```text
窗台上的蓝瓷壶。蓝釉瓷壶，静物，侧光。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
蓝釉瓷壶，静物，侧光。哑光浅墙、弧状高光、清晰壶嘴、短接触影，构图偏左。
```

以上放入兼容的 `prompt` 字段。先固定模型、分辨率和随机种子。比较时只改最后一个构图要求。

**专业判断**　把关键物件放在简短描述里。把主体、材质和空间关系放在同一条短描述中，便于单独替换其中一项。

**调整与取舍**　风格压过产品就删装饰词。

<a id="zh-20-06"></a>

### 20-06　Stable Diffusion 负向提示

[English](#en-20-06) · [本章目录](#zh)

**负向提示词 · Negative prompt**　在支持的流程里描述希望弱化的特征。　[术语表](#zh-terms)

![负向提示词示意图，在支持的流程里描述希望弱化的特征](figures/20-06.png)

**怎么选**　干净的窗台，单只壶。想换成「蓝釉瓷壶，静物，侧光」，看[Stable Diffusion 正向提示](20-tools.md#zh-20-05)。

**初阶**

```text
窗台上的蓝瓷壶。干净的窗台，单只壶。
```

**中阶**

```text
窗台上的蓝瓷壶。干净的窗台，单只壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
干净的窗台，单只壶。壶嘴完整露出，提手与壶身间有清晰空隙，墙面无字。
```

以上是正向栏。另在兼容的 `negative_prompt` 栏试 `duplicate pot, letters, cropped spout`。仅列已观察到的错误。

**专业判断**　负面栏分离已见错误。只对已经发生的错误做负面对照，才能看出该词是否也伤及产品轮廓。

**调整与取舍**　若不起效先核实管线是否启用引导。

<a id="zh-20-07"></a>

### 20-07　引导强度对照

[English](#en-20-07) · [本章目录](#zh)

**引导强度 · Guidance scale**　控制提示条件对生成过程影响的参数，过强可能损伤细节。　[术语表](#zh-terms)

![引导强度示意图，控制提示条件对生成过程影响的参数，过强可能损伤细节](figures/20-07.png)

**怎么选**　只让壶呈蓝色。想换成「画一张左侧光静物」，看[随机种子对照](20-tools.md#zh-20-08)。

**初阶**

```text
窗台上的蓝瓷壶。只让壶呈蓝色。
```

**中阶**

```text
窗台上的蓝瓷壶。只让壶呈蓝色。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
只让壶呈蓝色。窗台与墙均为浅灰，壶面青蓝，最亮处仍看得见浅色釉斑。
```

在 Diffusers 的 StableDiffusionPipeline 中，固定其他设置，只比较 `guidance_scale=4` 和 `guidance_scale=7`。检查壶形、背景串色和釉斑。这是实验值。

**专业判断**　引导过强可能损失质感。两版都满足构图时，比较釉面细节和边缘是否自然，比只看颜色强度更有用。

**调整与取舍**　若颜色溢出，对照较低值。

<a id="zh-20-08"></a>

### 20-08　随机种子对照

[English](#en-20-08) · [本章目录](#zh)

**随机种子 · Random seed**　初始化伪随机过程的数值，复现还依赖其他设置。　[术语表](#zh-terms)

![随机种子示意图，初始化伪随机过程的数值，复现还依赖其他设置](figures/20-08.png)

**怎么选**　画一张左侧光静物。想换成「只让壶呈蓝色」，看[引导强度对照](20-tools.md#zh-20-07)。

**初阶**

```text
窗台上的蓝瓷壶。画一张左侧光静物。
```

**中阶**

```text
窗台上的蓝瓷壶。画一张左侧光静物。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
```

**高阶**

```text
窗台上的蓝瓷壶。产品静物，左窗光，右侧留白，保留壶盖与弧形提手。
画一张左侧光静物。一束侧光沿壶腹形成窄亮弧，墙上有向右的投影，背景留白。
```

以 Diffusers 为例。每次用相同种子重新建立 generator，例如 `torch.Generator(device="cpu").manual_seed(42)`。把左光改右光并同步翻转影向。不同硬件、版本仍可能有差异。

**专业判断**　锁定初始随机条件方便比较。固定种子也要固定采样流程和分辨率，否则结果差异无法只归因于光向。

**调整与取舍**　换模型后相同种子不保证同图。

## 扩展术语分级练习

<a id="zh-x01"></a>

### 扩展 01　图生图 · Image-to-image

[English](#en-x01) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　根据输入图像生成相关的新版本。

![图生图示意图，根据输入图像生成相关的新版本](figures/20-09.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「图生图」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「图生图」。以原图为起点。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「图生图」。以原图为起点。对比小改和大改两版，逐项核对壶嘴角度。
```

**图像制作师为什么这样做**　变化幅度过大可能偏离原结构。

<a id="zh-x02"></a>

### 扩展 02　条件控制 · Conditioning

[English](#en-x02) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　用文字或参考信息引导生成。

![条件控制示意图，用文字或参考信息引导生成](figures/20-10.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「条件控制」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「条件控制」。给轮廓和颜色分配参考。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「条件控制」。给轮廓和颜色分配参考。若工具支持，先只用轮廓再加颜色，
记录冲突。
```

**图像制作师为什么这样做**　分步加条件能找到冲突来源。

<a id="zh-x03"></a>

### 扩展 03　采样步数 · Sampling steps

[English](#en-x03) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　在支持的生成流程中执行的迭代次数。

![采样步数示意图，在支持的生成流程中执行的迭代次数](figures/20-11.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样步数」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样步数」。设计三档步数。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样步数」。设计三档步数。在支持的流程中固定模型、采样器和种子，
比较细节与耗时。
```

**图像制作师为什么这样做**　更多迭代的收益可能递减。

<a id="zh-x04"></a>

### 扩展 04　消融对照 · Ablation

[English](#en-x04) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　只移除一个条件观察它的影响。

![消融对照示意图，只移除一个条件观察它的影响](figures/20-12.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「消融对照」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「消融对照」。只撤掉一项要求。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「消融对照」。只撤掉一项要求。比较有无保留壶嘴这句时的轮廓差异。
```

**图像制作师为什么这样做**　同时改两处无法定位影响。

<a id="zh-x05"></a>

### 扩展 05　采样器 · Sampler

[English](#en-x05) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　生成流程逐步更新样本所用的方法。

![采样器示意图，生成流程逐步更新样本所用的方法](figures/20-13.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样器」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样器」。比较两种可用采样器。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「采样器」。比较两种可用采样器。保持步数和尺寸，
记录不同方法耗时与形变。
```

**图像制作师为什么这样做**　同一步数未必意味着同等计算量。

<a id="zh-x06"></a>

### 扩展 06　降噪强度 · Denoising strength

[English](#en-x06) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　部分图生图流程中影响改动幅度的设置。

![降噪强度示意图，部分图生图流程中影响改动幅度的设置](figures/20-14.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「降噪强度」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「降噪强度」。设计弱、中、强三档。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「降噪强度」。设计弱、中、强三档。注明仅限支持此设置的工具，
评估壶嘴和背景各自变化。
```

**图像制作师为什么这样做**　改得多与保得准需要分别评价。

<a id="zh-x07"></a>

### 扩展 07　种子组 · Seed sweep

[English](#en-x07) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　保持其他设置不变只换多个随机种子。

![种子组示意图，保持其他设置不变只换多个随机种子](figures/20-15.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「种子组」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「种子组」。用三组种子复测。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「种子组」。用三组种子复测。每个候选写法用同一组种子，保留失败例。
```

**图像制作师为什么这样做**　单个幸运结果不能说明稳定性。

<a id="zh-x08"></a>

### 扩展 08　盲评 · Blind evaluation

[English](#en-x08) · [扩展术语表](#zh-more) · [本页目录](#zh)

**通俗解释**　隐藏方案身份后再评价结果。

![盲评示意图，隐藏方案身份后再评价结果](figures/20-16.png)

**初阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「盲评」。
```

**中阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「盲评」。打乱两组结果顺序。
```

**高阶**

```text
为一张自制蓝壶参考图设计生成对照实验，目标是换背景并保留壶嘴，只列方案。
重点表现「盲评」。打乱两组结果顺序。先判壶嘴是否一致再评背景，
结束后揭晓分组。
```

**图像制作师为什么这样做**　知道参数容易产生预期偏差。

[负面提示与修正](19-repairs.md) · [全部选项](README.md)

---

<a id="english"></a>

[简体中文 ↑](#zh) · **English**

[Exclusions and repairs](19-repairs.md#english) · [All options](README.md#english)

# 20　Adapting to tools

> [Glossary](#en-terms) · [8 additional terms](#en-more) · [Jump to prompts](#en-20-01) · [All terms](../../../TERMS.md#en-a20)

How do you translate one brief across tools?

**Scope**　Use parameters only in their named tools. Stable Diffusion examples refer to Hugging Face Diffusers StableDiffusionPipeline. These experiments have not been run across all platforms.

[OpenAI · Image prompting](https://developers.openai.com/api/docs/guides/image-prompting) · [Midjourney · Aspect ratio](https://docs.midjourney.com/hc/en-us/articles/31894244298125-Aspect-Ratio) · [Midjourney · No](https://docs.midjourney.com/hc/en-us/articles/32173351982093-No) · [Diffusers · Stable Diffusion](https://huggingface.co/docs/diffusers/api/pipelines/stable_diffusion/text2img)

**Carry one layout across tools**　[GPT Image generation](#en-20-01) · [GPT Image reference edit](#en-20-02) · [Midjourney aspect ratio](#en-20-03) · [Midjourney exclusions](#en-20-04) · [Stable Diffusion positive prompt](#en-20-05) · [Stable Diffusion negative prompt](#en-20-06) · [Guidance scale test](#en-20-07) · [Seed comparison](#en-20-08)

<a id="en-terms"></a>

## Terminology at a glance

Select a term for its exercise. The last column shows one application of the concept.

| Term | 中文 | Plain meaning | Exercise |
| --- | --- | --- | --- |
| [Text-to-image](#en-20-01) | 文本生成图像 | Generate a new image from written instructions. | GPT Image generation |
| [Reference-guided editing](#en-20-02) | 参考图编辑 | Use a supplied image to define what stays and what changes. | GPT Image reference edit |
| [Aspect ratio](#en-20-03) | 宽高比 | The ratio of width to height, separate from pixel count. | Midjourney aspect ratio |
| [Exclusion parameter](#en-20-04) | 排除参数 | Name elements to discourage in a tool supporting exclusions. | Midjourney exclusions |
| [Positive prompt](#en-20-05) | 正向提示词 | Describe desired content and appearance. | Stable Diffusion positive prompt |
| [Negative prompt](#en-20-06) | 负向提示词 | Describe unwanted features in workflows that support negative conditioning. | Stable Diffusion negative prompt |
| [Guidance scale](#en-20-07) | 引导强度 | A parameter controlling prompt influence. Excess can harm detail. | Guidance scale test |
| [Random seed](#en-20-08) | 随机种子 | Initializes pseudorandomness. Reproduction also depends on other settings. | Seed comparison |

<a id="en-more"></a>

**8 additional terms**　Select a term in the first column for bilingual definitions, three standalone prompts and professional reasoning.

| Additional term | 中文 | Plain meaning |
| --- | --- | --- |
| [Image-to-image](#en-x01) | 图生图 | Generate a variant conditioned on a source image. |
| [Conditioning](#en-x02) | 条件控制 | Guide generation with text or other references. |
| [Sampling steps](#en-x03) | 采样步数 | Iteration count in a compatible generation process. |
| [Ablation](#en-x04) | 消融对照 | Remove one condition to examine its effect. |
| [Sampler](#en-x05) | 采样器 | Method for updating a sample across generation steps. |
| [Denoising strength](#en-x06) | 降噪强度 | Setting affecting edit amount in some image workflows. |
| [Seed sweep](#en-x07) | 种子组 | Compare multiple seeds under fixed settings. |
| [Blind evaluation](#en-x08) | 盲评 | Hide variant identity before judging. |

[Contents](#english) · [Chinese glossary](#zh-terms) · [All terms](../../../TERMS.md#en-a20)

## A blue ceramic pot on a windowsill

Hold placement, orientation, ground and ratio constant. Check the silhouette before texture. Attach an authorized source for edits. Text generation alone does not inherit that image.

> Tool names label workflows. Separate prompt, settings and actions. Check linked documentation for your version.

<a id="en-20-01"></a>

### 20-01　GPT Image generation

[中文](#zh-20-01) · [Chapter menu](#english)

**Text-to-image · 文本生成图像**　Generate a new image from written instructions.　[Glossary](#en-terms)

![Text-to-image — Generate a new image from written instructions.](figures/20-01.png)

**Choose by effect**　Make a horizontal still life lit from the left. For “Replace only the background with a misty valley” try [GPT Image reference edit](20-tools.md#en-20-02).

**Beginner**

```text
A blue ceramic pot on a windowsill. Make a horizontal still life lit from the
left.
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. Make a horizontal still life lit from the
left. Product still, left window light, copy space right, intact lid and
curved handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Make a horizontal still life lit from the left. Place the pot on the left
third with curved reflections. Reserve the right half for a plain gray wall
without text.
```

Paste as prose. Select an available landscape size and check the spout.

**Why it works**　Spatial language specifies layout. Link the blank wall to its use so later edits can target the margin alone.

**Adjust or reconsider**　Name the empty half if cramped.

<a id="en-20-02"></a>

### 20-02　GPT Image reference edit

[中文](#zh-20-02) · [Chapter menu](#english)

**Reference-guided editing · 参考图编辑**　Use a supplied image to define what stays and what changes.　[Glossary](#en-terms)

![Reference-guided editing — Use a supplied image to define what stays and what changes.](figures/20-02.png)

**Choose by effect**　Replace only the background with a misty valley. For “Make a horizontal still life lit from the left” try [GPT Image generation](20-tools.md#en-20-01).

**Beginner**

```text
Edit the supplied blue pot photograph. A blue ceramic pot on a windowsill.
Replace only the background with a misty valley.
```

**Intermediate**

```text
Edit the supplied blue pot photograph. A blue ceramic pot on a windowsill.
Replace only the background with a misty valley. Product still, left window
light, copy space right, intact lid and curved handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Replace only the background with a misty valley. Use the supplied reference.
Preserve handle opening, crop and reflections. Put hills only beyond the
window.
```

Attach the source first. Check the lid, handle gap and contact shadow. Restart from the original if these drift.

**Why it works**　Invariants allow comparison. Separate editable scenery from product invariants for review.

**Adjust or reconsider**　Restart from the source with a smaller change if shape drifts.

<a id="en-20-03"></a>

### 20-03　Midjourney aspect ratio

[中文](#zh-20-03) · [Chapter menu](#english)

**Aspect ratio · 宽高比**　The ratio of width to height, separate from pixel count.　[Glossary](#en-terms)

![Aspect ratio — The ratio of width to height, separate from pixel count.](figures/20-03.png)

**Choose by effect**　Wide framing with pot on the left. For “One pot alone on the sill” try [Midjourney exclusions](20-tools.md#en-20-04).

**Beginner**

```text
A blue ceramic pot on a windowsill. Wide framing with pot on the left. --ar
3:2
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. Wide framing with pot on the left. Product
still, left window light, copy space right, intact lid and curved handle. --ar
3:2
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Wide framing with pot on the left. Extend stone sill to the right with
complete spout inside frame and blank wall on the right. --ar 3:2
```

The trailing `--ar 3:2` sets aspect. Test `--ar 4:5` alone and inspect remaining space on the right.

**Why it works**　Ratio sets boundaries. Give up background before losing the handle to a centered crop.

**Adjust or reconsider**　State placement and add clearance if clipped.

<a id="en-20-04"></a>

### 20-04　Midjourney exclusions

[中文](#zh-20-04) · [Chapter menu](#english)

**Exclusion parameter · 排除参数**　Name elements to discourage in a tool supporting exclusions.　[Glossary](#en-terms)

![Exclusion parameter — Name elements to discourage in a tool supporting exclusions.](figures/20-04.png)

**Choose by effect**　One pot alone on the sill. For “Wide framing with pot on the left” try [Midjourney aspect ratio](20-tools.md#en-20-03).

**Beginner**

```text
A blue ceramic pot on a windowsill. One pot alone on the sill. --ar 3:2 --no
flowers, books, lettering
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. One pot alone on the sill. Product still,
left window light, copy space right, intact lid and curved handle. --ar 3:2
--no flowers, books, lettering
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
One pot alone on the sill. Plain wall, clear ledge, entire pot and shadow,
diffuse sky beyond. --ar 3:2 --no flowers, books, lettering
```

Words after `--no` are interpreted independently. List unwanted nouns. Compare with a run without that parameter.

**Why it works**　Independent nouns target extras. An exclusion containing part of the subject can inadvertently suppress it.

**Adjust or reconsider**　Check for subject terms if it disappears.

<a id="en-20-05"></a>

### 20-05　Stable Diffusion positive prompt

[中文](#zh-20-05) · [Chapter menu](#english)

**Positive prompt · 正向提示词**　Describe desired content and appearance.　[Glossary](#en-terms)

![Positive prompt — Describe desired content and appearance.](figures/20-05.png)

**Choose by effect**　Blue glazed pot, still life, side light. For “One pot on a clear ledge” try [Stable Diffusion negative prompt](20-tools.md#en-20-06).

**Beginner**

```text
A blue ceramic pot on a windowsill. Blue glazed pot, still life, side light.
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. Blue glazed pot, still life, side light.
Product still, left window light, copy space right, intact lid and curved
handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Blue glazed pot, still life, side light. Matte pale wall, curved highlight,
defined spout, short contact shadow, left-weighted composition.
```

Use the `prompt` field. Hold model, resolution and seed constant. Change only the final composition instruction.

**Why it works**　A short brief keeps the product prominent. A compact subject, material and layout brief makes one-factor swaps easier.

**Adjust or reconsider**　Drop decorative cues if style dominates.

<a id="en-20-06"></a>

### 20-06　Stable Diffusion negative prompt

[中文](#zh-20-06) · [Chapter menu](#english)

**Negative prompt · 负向提示词**　Describe unwanted features in workflows that support negative conditioning.　[Glossary](#en-terms)

![Negative prompt — Describe unwanted features in workflows that support negative conditioning.](figures/20-06.png)

**Choose by effect**　One pot on a clear ledge. For “Blue glazed pot, still life, side light” try [Stable Diffusion positive prompt](20-tools.md#en-20-05).

**Beginner**

```text
A blue ceramic pot on a windowsill. One pot on a clear ledge.
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. One pot on a clear ledge. Product still,
left window light, copy space right, intact lid and curved handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
One pot on a clear ledge. Show the whole spout and a clear gap inside the
handle against a blank wall.
```

The examples go in the positive field. Try `duplicate pot, letters, cropped spout` in a compatible `negative_prompt` field, limiting it to observed faults.

**Why it works**　The negative field targets observed faults. Target observed failures to detect unwanted changes to the product outline.

**Adjust or reconsider**　Check guidance support if ineffective.

<a id="en-20-07"></a>

### 20-07　Guidance scale test

[中文](#zh-20-07) · [Chapter menu](#english)

**Guidance scale · 引导强度**　A parameter controlling prompt influence. Excess can harm detail.　[Glossary](#en-terms)

![Guidance scale — A parameter controlling prompt influence. Excess can harm detail.](figures/20-07.png)

**Choose by effect**　Keep only the pot blue. For “Light the still life from the left” try [Seed comparison](20-tools.md#en-20-08).

**Beginner**

```text
A blue ceramic pot on a windowsill. Keep only the pot blue.
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. Keep only the pot blue. Product still,
left window light, copy space right, intact lid and curved handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Keep only the pot blue. Pale gray sill and wall, cyan-blue glaze with pale
flecks visible even in highlights.
```

With Diffusers StableDiffusionPipeline compare `guidance_scale=4` and `guidance_scale=7` alone. Check shape, color spill and glaze texture. Treat these as tests.

**Why it works**　Excess guidance may hurt texture. Once both compositions work, compare glaze detail and edge quality over color intensity.

**Adjust or reconsider**　Compare a lower value if blue spills.

<a id="en-20-08"></a>

### 20-08　Seed comparison

[中文](#zh-20-08) · [Chapter menu](#english)

**Random seed · 随机种子**　Initializes pseudorandomness. Reproduction also depends on other settings.　[Glossary](#en-terms)

![Random seed — Initializes pseudorandomness. Reproduction also depends on other settings.](figures/20-08.png)

**Choose by effect**　Light the still life from the left. For “Keep only the pot blue” try [Guidance scale test](20-tools.md#en-20-07).

**Beginner**

```text
A blue ceramic pot on a windowsill. Light the still life from the left.
```

**Intermediate**

```text
A blue ceramic pot on a windowsill. Light the still life from the left.
Product still, left window light, copy space right, intact lid and curved
handle.
```

**Advanced**

```text
A blue ceramic pot on a windowsill. Product still, left window light, copy
space right, intact lid and curved handle.
Light the still life from the left. Draw a thin arc of side light and a
rightward shadow against an empty wall.
```

In Diffusers reset the generator for each run, e.g. `torch.Generator(device="cpu").manual_seed(42)`. Flip light and its shadow together. Hardware and version changes may still alter results.

**Why it works**　A shared initial condition aids comparison. Hold sampling process and resolution too before attributing changes to light direction.

**Adjust or reconsider**　Seeds do not guarantee matches across models.

## Additional terms in practice

<a id="en-x01"></a>

### Extension 01　Image-to-image · 图生图

[简体中文](#zh-x01) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Generate a variant conditioned on a source image.

![Image-to-image — Generate a variant conditioned on a source image.](figures/20-09.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Image-to-image.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Image-to-image. Start from the
supplied image.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Image-to-image. Start from the
supplied image. Compare subtle and strong edits and inspect spout angle.
```

**Professional reasoning · Image producer**　Large edits can drift from the source.

<a id="en-x02"></a>

### Extension 02　Conditioning · 条件控制

[简体中文](#zh-x02) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Guide generation with text or other references.

![Conditioning — Guide generation with text or other references.](figures/20-10.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Conditioning.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Conditioning. Specify shape
and color references.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Conditioning. Specify shape
and color references. Where supported add color after contour and note
conflicts.
```

**Professional reasoning · Image producer**　Staging constraints identifies conflict sources.

<a id="en-x03"></a>

### Extension 03　Sampling steps · 采样步数

[简体中文](#zh-x03) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Iteration count in a compatible generation process.

![Sampling steps — Iteration count in a compatible generation process.](figures/20-11.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampling steps.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampling steps. Test three
step counts.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampling steps. Test three
step counts. Fix model, sampler and seed where supported and compare detail
and runtime.
```

**Professional reasoning · Image producer**　Iteration gains may diminish.

<a id="en-x04"></a>

### Extension 04　Ablation · 消融对照

[简体中文](#zh-x04) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Remove one condition to examine its effect.

![Ablation — Remove one condition to examine its effect.](figures/20-12.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Ablation.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Ablation. Remove one
instruction.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Ablation. Remove one
instruction. Compare outlines with and without spout preservation.
```

**Professional reasoning · Image producer**　Two changes confound attribution.

<a id="en-x05"></a>

### Extension 05　Sampler · 采样器

[简体中文](#zh-x05) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Method for updating a sample across generation steps.

![Sampler — Method for updating a sample across generation steps.](figures/20-13.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampler.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampler. Compare two supported
samplers.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Sampler. Compare two supported
samplers. Match steps and size and log time and deformation.
```

**Professional reasoning · Image producer**　Step counts need not imply equal compute.

<a id="en-x06"></a>

### Extension 06　Denoising strength · 降噪强度

[简体中文](#zh-x06) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Setting affecting edit amount in some image workflows.

![Denoising strength — Setting affecting edit amount in some image workflows.](figures/20-14.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Denoising strength.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Denoising strength. Plan low,
middle and high settings.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Denoising strength. Plan low,
middle and high settings. Limit to supported tools and score spout and
backdrop separately.
```

**Professional reasoning · Image producer**　Change and preservation need separate scores.

<a id="en-x07"></a>

### Extension 07　Seed sweep · 种子组

[简体中文](#zh-x07) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Compare multiple seeds under fixed settings.

![Seed sweep — Compare multiple seeds under fixed settings.](figures/20-15.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Seed sweep.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Seed sweep. Retest with three
seeds.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Seed sweep. Retest with three
seeds. Pair prompts on the same seeds and retain failures.
```

**Professional reasoning · Image producer**　One lucky output cannot establish consistency.

<a id="en-x08"></a>

### Extension 08　Blind evaluation · 盲评

[简体中文](#zh-x08) · [Extended glossary](#en-more) · [Contents](#english)

**Plain meaning**　Hide variant identity before judging.

![Blind evaluation — Hide variant identity before judging.](figures/20-16.png)

**Beginner**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Blind evaluation.
```

**Intermediate**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Blind evaluation. Shuffle
outputs from two variants.
```

**Advanced**

```text
Plan a generation comparison for an original blue pot reference, changing
background while preserving the spout. Focus on Blind evaluation. Shuffle
outputs from two variants. Score spout first, then background and reveal
labels last.
```

**Professional reasoning · Image producer**　Settings can bias expectations.

[Exclusions and repairs](19-repairs.md#english) · [All options](README.md#english)
