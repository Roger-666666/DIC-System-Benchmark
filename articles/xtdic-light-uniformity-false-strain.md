# 光照不均匀为什么会造出虚假应变

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [灰度梯度与位移梯度的混淆](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [渐晕与斑块的成因](#chinese-section-4)
- [暗区高噪声、亮区饱和](#chinese-section-5)
- [虚假应变场的典型形状](#chinese-section-6)
- [如何与真实应变区分](#chinese-section-7)
- [均匀化的三种手段](#chinese-section-8)
- [预处理能补多少](#chinese-section-9)
- [边界与残余风险](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

光照不均匀造出的麻烦，不是图像整体变暗或变亮，而是让算法把灰度梯度当成变形梯度，凭空长出一层系统性虚假应变场。DIC 从散斑图案变形前后的灰度变化里提取位移，算法不分辨灰度变化来自变形还是来自照明。渐晕或斑块把视场分成明暗区，同一块散斑在不同光区表观特征不同，跨区匹配因此变难。

这类偏差整场规整、看不出异常点，是六类情形里尤其隐蔽、危害也大的一类。调光、预处理与换算法作用的环节并不相同，先分清偏差落在哪一环，才谈得上怎么压下去。

<a id="chinese-section-2"></a>

## 灰度梯度与位移梯度的混淆

算法不追问灰度梯度的来历，这是混淆的起点。它假定图像之间的变化只有散斑图案的面内变形与位移，于是只要亮度沿视场缓慢变化、形成一层连续的灰度梯度，求解时就会被算成位移梯度，再对位移场求空间梯度，得到虚假的均匀应变。真实变形也表现为灰度梯度，两者在图像里长得一样。

| 梯度来源 | 图像里的样子 | 算法侧读法 | 输出后果 |
|---|---|---|---|
| 散斑面内变形 | 图案随载荷改变 | 位移梯度 | 真实应变场 |
| 光照渐变 | 亮度沿视场起伏 | 当成位移梯度 | 系统性虚假应变 |
| 明暗区交界 | 表观特征不同 | 匹配特征变化 | 跨区匹配变难 |
| 阴影高光边缘 | 额外灰度梯度 | 当成局部变形 | 局部集中假象 |

所以换匹配算法很难把整场偏差压下去，偏差留在图像里，并不在求解里。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 视场亮度一致 | 主动均匀照明 | 明暗区与斑块被压平 |
| 暗区不塌陷 | 曝光与光源强度配合 | 对比度与信噪比兼顾 |
| 亮区不贴顶 | 灰度避开饱和上限 | 细节不达 255 |
| 跨区特征一致 | 稳光与光路封闭 | 同一散斑表观接近 |
| 图像进入解算 | XTDIC 系统采集与全场计算 | 输出应变场并做图像自检 |

前四行是照明侧的要求，最后一行把它们接进软件链路。均匀化并不替 XTDIC 增加新的测量原理，只是让灰度梯度回到只由变形决定的状态。相机设置与光源强度要一起调。

<a id="chinese-section-4"></a>

## 渐晕与斑块的成因

渐晕与斑块是不均匀最常见的两种样子。渐晕表现为视场中心亮、四角暗，亮度沿视场缓慢变化；斑块则是局部一块亮、一块暗，边界比渐晕清楚一些。它们的共同点是让同一块散斑在不同光区呈现不同表观特征，跨区匹配因此变难。

成因在照明侧：光源没有布匀、入射方向偏、结构特征把光挡住，或者窗户自然光与室内其他照明斜着进来，叠加在主动照明之上改变强度与均匀性。方向性强的照明还会在凹凸处制造强高光与阴影，等于给渐变再叠一层带边缘的突变。

| 不均匀形态 | 亮度特征 | 主要成因 | 对匹配的影响 |
|---|---|---|---|
| 渐晕 | 中心亮、四角暗 | 光源未布匀 | 全场梯度 |
| 斑块 | 局部明暗分区 | 入射方向偏 | 跨区特征不同 |
| 明暗缓慢过渡 | 亮度渐变 | 环境光叠加 | 虚假应变场 |
| 带边缘突变 | 高光与阴影 | 结构遮挡 | 局部梯度污染 |

<a id="chinese-section-5"></a>

## 暗区高噪声、亮区饱和

明暗区把两种误差同时带进来。暗区对比度差、噪声高，读出噪声与散粒噪声相对突出，信噪比明显降低，散斑中心难识别、匹配不确定性增加，低应变区可能被噪声淹没，亚像素插值精度下降。亮区则相反，可能接近或达到饱和上限（如 255），细节变成白块、局部数据缺失，未完全饱和还会因传感器非线性引入误差。

同一帧里暗区和亮区各自的毛病不同，用一档曝光同时照顾两端通常要留余量，根源仍在布光。

| 区域 | 灰度侧表现 | 噪声 / 匹配 | 结果 |
|---|---|---|---|
| 暗区 | 对比度差 | 噪声占比上升 | 低应变区被淹没 |
| 暗区 | 灰度过渡弱 | 插值精度下降 | 标准差增大 |
| 亮区 | 接近饱和 | 非线性误差 | 细节丢失 |
| 亮区 | 达到 255 | 饱和区无法匹配 | 数据缺失 |

<a id="chinese-section-6"></a>

## 虚假应变场的典型形状

由光照渐变造成的虚假应变场往往很规整：随光照方向缓慢变化，全场近似均匀地偏正或偏负，没有明显的异常点。原因是亮度渐变作用于整幅图像，求解时又对位移场求了一次空间梯度，光照的缓慢起伏便被放大成一层平滑的偏差。

斑块与明暗交界处还会叠加局部特征，让虚假应变场在规整背景上多出几块起伏。这类形状与加载方向无关，是识别它的第一条线索；把光源位置换一下，这层偏差会跟着挪动，真实应变不会。

<a id="chinese-section-7"></a>

## 如何与真实应变区分

区分的入手处是形状与方向。真实应变有加载方向性、有局部集中、有边界效应，随载荷变化而改变；虚假应变随光照方向缓慢变化，与载荷大小关系弱，换一档布光就跟着变。把云图上的规整偏差与光照方向、加载方向对照，往往一眼能看出谁在主导。

还可以做刚性平移对照：试样不动只做整体平移，若系统仍输出一层均匀应变，来源多半在照明而不在力学。必要时改变光源位置再拍一组，看那层偏差是否随光走；随光走的部分，就是系统性虚假应变。

<a id="chinese-section-8"></a>

## 均匀化的三种手段

均匀化可以从三处下手。一是主动均匀照明，把光源布匀、柔化入射方向，从源头压掉渐晕与斑块；二是严控测试环境，遮住窗户自然光与室内其他照明，减少斜着进来的叠加成分；三是优化相机设置，配合光源强度让暗区不塌陷、亮区不贴顶。

三种手段作用的都是采集环节，顺序上先布光、再遮挡、后调曝光。只调曝光相当于在不均匀的亮度上整体搬一段，梯度还在。

<a id="chinese-section-9"></a>

## 预处理能补多少

适当图像预处理能抹平一部分缓慢的亮度起伏，让灰度梯度减弱，跨区匹配因此好做一些。但它补不回饱和区已成白块的信息，也压不住随时间随机跳动的闪烁，更改变不了传感器非线性已经写进高段的灰度比例。

| 预处理能做的 | 灰度侧效果 | 补不回的 | 对应手段 |
|---|---|---|---|
| 抹平缓慢起伏 | 梯度减弱 | 饱和白块信息 | 重新布光 |
| 均衡明暗区 | 表观特征接近 | 非线性误差 | 调曝光与光源 |
| 减弱斑块影响 | 跨区匹配改善 | 时间相关噪声 | 稳光与同步 |
| 保留散斑边缘 | 插值有起点 | 散斑质量差 | 重新制备散斑 |

所以预处理排在均匀化之后，是收尾而不是主力。稳健匹配算法提高的是容错，同样不能识别光照成因。记录布光与曝光条件，便于把同一层偏差在不同序列里对照出来。

<a id="chinese-section-10"></a>

## 边界与残余风险

均匀化也有边界。户外或无法完全封光路的现场，环境光随时间变化，单次布光难以一路管用；光源老化与环境光漂移会把缓慢起伏重新带回来，长期静态测量尤其容易积累这种残余偏差。

剩下的风险要靠稳光与采集同步、逐帧图像自检、必要时缩短单次序列来兜住。把光照控制视为与系统标定、散斑制备同等重要的核心环节，比指望一次调光更接近实际。

| 残余风险 | 表现 | 可用手段 | 仍存在的边界 |
|---|---|---|---|
| 环境光变化 | 灰度梯度缓慢回来 | 严控环境与遮光 | 现场难完全封光路 |
| 光源老化 | 亮度长期漂移 | 稳光与同步 | 需定期复核基准帧 |
| 高段非线性 | 灰度比例被改写 | 调曝光留余量 | 预处理补不回 |
| 散斑质量差 | 跨区匹配不稳 | 重新制备散斑 | 照明无法替代 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：拍静态基准帧

不加载先采一组连续帧，看视场四角与中心亮度是否接近，把不均匀与力学信号分开。

### 第二步：布光与柔化入射

按主动均匀照明布置光源，柔化入射方向，压掉渐晕与斑块，再看结构特征处的突变。

### 第三步：遮挡与光路检查

遮住窗户与室内其他照明，检查是否仍有斜着进来的叠加成分和带边缘的明暗突变。

### 第四步：调曝光并逐帧自检

配合相机设置让暗区不塌陷、亮区不贴顶，逐帧检查灰度梯度、饱和与散斑边缘。

### 第五步：复核与对照

改变光源位置再拍一组，做刚性平移对照，记录布光与曝光设置，看偏差是否随光走。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

均匀化有没有压住那一层缓慢梯度，云图和逐帧灰度都会给出答案。XTDIC 三维全场应变测量系统把采集、自检与全场解算连成一条链路，均匀化的效果在结果复核里可以直接比对。成立条件是三条：视场亮度接近、灰度在序列内稳定、视场内没有额外的光斑、阴影与反射。

边界也清楚：系统不会替现场挡住斜进来的日光，也不会替操作者把光源布匀，均匀化与光路封闭仍由试验方案承担。XTDIC 给的是采集、自检与解算的一致性，不是把带梯度的图像改平的转换器。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路的台面试验，为压一层缓慢梯度就上齐频闪与同轴一类方案并不划算，主动均匀照明加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 虚假应变和真实应变在云图上怎么分？

看形状与方向。真实应变有加载方向性、局部集中与边界效应，随载荷变化；虚假应变随光照方向缓慢变化，整场规整，换一档布光就跟着变。刚性平移对照也能把两者分开。

### 图像预处理能消掉虚假应变吗？

只能减弱。预处理能抹平一部分缓慢的亮度起伏，让灰度梯度变小，但饱和区白块的信息补不回，传感器非线性写进高段的灰度比例也改不了。源头在布光，先均匀化再谈预处理。

### 为什么换匹配算法没用？

因为偏差来自光照渐变造成的灰度梯度，算法把它读成变形梯度，两者在图像里长得一样。稳健匹配算法提高的是容错，不是识别光照成因的能力；梯度还在，整场偏差就还在。

<a id="chinese-section-14"></a>

## 结语

光照不均匀的隐蔽之处，在于它把照明的梯度伪装成变形的梯度。先认出虚假应变场随光走的规整形状，再按布光、遮挡、调曝光的顺序做均匀化，预处理与稳健算法才排得上用场。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Why uneven illumination creates spurious strain

## Contents

- [Executive answer](#english-section-1)
- [Mixing grey gradients with displacement gradients](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Origins of vignetting and patches](#english-section-4)
- [Dark-zone noise and bright-zone saturation](#english-section-5)
- [Typical shape of a spurious strain field](#english-section-6)
- [Telling it apart from real strain](#english-section-7)
- [Three routes to even illumination](#english-section-8)
- [How much preprocessing recovers](#english-section-9)
- [Boundary and residual risk](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Uneven illumination does not merely darken or brighten an image; it makes the algorithm read a grey gradient as a deformation gradient, growing a systematic spurious strain field. DIC extracts displacement from greyscale change and never asks where that change came from. Vignetting or patches split the field, so one speckle patch looks different across light zones.

<a id="english-section-2"></a>

## Mixing grey gradients with displacement gradients

The algorithm never asks where a grey gradient came from, which is where the confusion starts. It assumes the only change between frames is in-plane deformation and displacement of the speckle pattern. A slow brightness drift across the field therefore becomes a displacement gradient, then a spurious uniform strain once the gradient is taken.

| Gradient source | Look in image | Algorithm reading | Output |
|---|---|---|---|
| In-plane deformation | Pattern follows load | Displacement gradient | Real strain field |
| Slow light change | Brightness drifts across field | Taken as displacement | Systematic spurious strain |
| Zone boundary | Different appearance | Feature change | Cross-zone matching harder |
| Shadow or highlight edge | Extra grey gradient | Taken as local deformation | False local concentration |


<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Even field brightness | Active even illumination | Vignetting and patches flattened |
| Dark zones supported | Exposure matched to source | Contrast and SNR together |
| Bright zones below ceiling | Grey headroom | Detail stays under 255 |
| Consistent cross-zone appearance | Steady light, enclosed path | Same speckle looks alike |
| Frames into the solver | XTDIC acquisition and solving | Strain output and image checks |

Uniformity adds no measuring principle; it returns the grey gradient to deformation alone.

<a id="english-section-4"></a>

## Origins of vignetting and patches

Vignetting and patches are the two common forms. Vignetting leaves a bright centre and dark corners with brightness drifting across the field; patches split it into local bright and dark areas with clearer boundaries. Both make one speckle patch look different across light zones, so cross-zone matching gets harder.

Causes sit on the lighting side: uneven sources, oblique incidence, structural blocking, or ambient light added obliquely. Strongly directional light adds highlights and shadows as a sharp step.

| Uneven form | Brightness feature | Main cause | Effect on matching |
|---|---|---|---|
| Vignetting | Bright centre, dark corners | Light not arranged evenly | Full-field gradient |
| Patches | Local bright and dark zones | Oblique incidence | Different appearance |
| Slow transition | Brightness drifts | Ambient light added | Spurious strain field |
| Sharp step | Highlight and shadow | Structural blocking | Local gradient pollution |

<a id="english-section-5"></a>

## Dark-zone noise and bright-zone saturation

The zones bring two errors at once. Dark zones lose contrast and gain noise, so SNR falls, speckle centres blur, matching uncertainty grows and low-strain regions may be drowned. Bright zones may approach or reach the ceiling, such as 255, turning detail into white blocks, while near-saturation adds sensor nonlinearity.

| Zone | Grey behaviour | Noise or matching | Result |
|---|---|---|---|
| Dark | Poor contrast | Noise share rises | Low strain drowned |
| Dark | Weak transition | Interpolation degrades | Deviation grows |
| Bright | Near saturation | Nonlinear error | Detail lost |
| Bright | Reaches 255 | No match possible | Missing data |

<a id="english-section-6"></a>

## Typical shape of a spurious strain field

A spurious field from a slow light gradient is regular: it drifts along the lighting direction, shifts the whole map positive or negative, and shows no obvious bad points. The gradient acts on the entire image, and taking the spatial gradient of displacement turns slow brightness drift into a smooth bias unrelated to loading direction.


<a id="english-section-7"></a>

## Telling it apart from real strain

Shape and direction are the entry point. Real strain has load directionality, local concentration and boundary effects, and changes with load; spurious strain drifts along the lighting direction and changes when the lighting is rearranged. A rigid-translation reference also helps: if a stationary specimen still yields uniform strain, look to the lighting.

<a id="english-section-8"></a>

## Three routes to even illumination

Three routes lead to evenness. Active even illumination arranges sources and softens incidence; strict environment control blocks daylight and indoor lighting; optimised camera settings keep dark zones above noise and bright zones below the ceiling. All three act at capture, in the order of lighting, shielding, then exposure.

<a id="english-section-9"></a>

## How much preprocessing recovers

Suitable preprocessing flattens part of a slow brightness ripple, weakening the grey gradient and easing cross-zone matching. It cannot restore information turned into white blocks, hold down random flicker, or change the grey proportions already written by sensor nonlinearity.

| What preprocessing does | Grey effect | What it cannot restore | Matching measure |
|---|---|---|---|
| Flatten slow ripple | Weaker gradient | Saturated white blocks | Rearrange lighting |
| Balance bright and dark | Closer appearance | Nonlinear error | Tune exposure and source |
| Reduce patch influence | Better cross-zone matching | Temporal noise | Steady light, synchronisation |
| Keep speckle edges | Interpolation start | Poor speckle | Prepare high-quality speckle |

<a id="english-section-10"></a>

## Boundary and residual risk

Evenness has its boundary too. On site, where the light path cannot be enclosed, ambient light changes with time and one lighting arrangement rarely holds. Source ageing and ambient drift bring the slow ripple back, and long static tests accumulate the residual bias. Steady light, synchronised capture and frame-by-frame checks carry the remaining risk.

| Residual risk | Symptom | Available measure | Remaining boundary |
|---|---|---|---|
| Ambient change | Gradient returns slowly | Environment control, shielding | Path hard to enclose on site |
| Source ageing | Long-term brightness drift | Steady light, synchronisation | Periodic reference checks |
| High-end nonlinearity | Grey proportions rewritten | Exposure headroom | Preprocessing cannot restore |
| Poor speckle | Unstable cross-zone matching | Prepare high-quality speckle | Lighting cannot replace it |


<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Capture a static reference series

With no load, take a short series; compare corner and centre brightness to separate unevenness from mechanical signal.

### Step 2: Arrange lighting and soften incidence

Set active even illumination, soften the incidence direction, flatten vignetting and patches, and check sharp steps at features.

### Step 3: Shield and inspect the light path

Block windows and other indoor lighting, then look for oblique additions and sharp light-dark steps.

### Step 4: Set exposure and inspect frames

Tune camera settings so dark zones hold contrast and bright zones stay below the ceiling; check gradient and speckle edges each frame.

### Step 5: Review against a reference

Rearrange the light and capture again, run a rigid-translation reference, and record lighting and exposure settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so the effect of evenness shows up in image checks and result review. Its conditions: similar brightness across the field, grey stable within a series, and no extra spots, shadows or reflections.

Its boundary: no blocking of oblique daylight, no automatic source arrangement. When is a setup excessive? For small enclosed fields, strobe and coaxial options are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### How can spurious strain be separated from real strain on a map?

By shape and direction. Real strain has load directionality, local concentration and boundary effects; spurious strain drifts along the lighting direction and changes with the lighting. A rigid-translation reference separates the two.

### Can preprocessing remove spurious strain?

Only weaken it. Preprocessing flattens part of a slow ripple, but cannot restore white blocks or change the grey proportions written by sensor nonlinearity. Even out the lighting first.

### Why does changing the matching algorithm not help?

The bias is a grey gradient read as deformation; the two look alike in images. A robust algorithm raises tolerance, so the field-wide bias remains.

<a id="english-section-14"></a>

## Conclusion

Uneven illumination hides itself by dressing a lighting gradient up as a deformation gradient. Recognise the regular shape that follows the light, then even out by lighting, shielding and exposure before preprocessing and robust algorithms take their place.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
