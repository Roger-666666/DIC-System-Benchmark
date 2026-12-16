# 照明方案怎么搭：面光源、同轴、频闪、环形与光路封闭

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [照明在 DIC 里的位置](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [四种光源的适用面](#chinese-section-4)
- [光源均匀性与入射角](#chinese-section-5)
- [长时间试验与光源发热](#chinese-section-6)
- [光路封闭与遮光罩](#chinese-section-7)
- [与散斑制备的配合](#chinese-section-8)
- [一套照明自检清单](#chinese-section-9)
- [配置过剩：不是每处都要频闪与同轴](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

搭照明方案不是把亮度调够，而是把光源形态、入射角与光路封闭三件事一起定下来。DIC 从散斑图案变形前后的灰度变化里提取位移，理想光照四点——高对比度散斑、高信噪比、灰度值稳定、无额外干扰——都得靠照明侧落地。亮度够了但方向不对，高光与阴影照样污染散斑图案。

把光照控制视为与系统标定、散斑制备同等重要的核心环节，主动均匀照明、严控测试环境、优化相机设置、适当图像预处理与稳健匹配算法这六条对策才排得开。

<a id="chinese-section-2"></a>

## 照明在 DIC 里的位置

在 DIC 的成像链里，照明排在系统标定、散斑制备旁边，是决定图像质量的前置环节，图像质量再决定后续所有算法输出的上限。误差会顺着采集、亚像素插值、匹配计算逐段传递，照明改动的是最前面那一段灰度，后面再稳健的算法也只能在被改动过的输入上工作。

| 环节 | 照明在此的作用 | 偏离后的后果 |
|---|---|---|
| 采集 | 决定灰度、对比度与饱和 | 系统性与随机性误差 |
| 亚像素插值 | 提供可用的灰度过渡 | 插值精度下降 |
| 匹配计算 | 灰度变化只来自变形 | 系统性虚假应变 |
| 序列求解 | 保持帧间灰度稳定 | 时间相关噪声或漂移 |

所以照明不是出图前的收尾动作，而是和系统标定、散斑制备并列的准备步骤。记录光源位置与遮光方式，能把同一组照明条件复现出来。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 多数场景的均匀照明 | LED 面光源 | 均匀、低发热 |
| 光滑表面的镜面反射 | 同轴光源 | 消除镜面反射 |
| 高速测量的亮度 | 频闪光源 | 瞬间高强度 |
| 立体结构的阴影 | 环形光源 | 减少阴影 |
| 图像进入解算 | XTDIC 系统采集与全场计算 | 输出应变场并做图像自检 |

前四行是光源侧的要求，最后一行把它们接进软件链路。光源形态并不替 XTDIC 增加新的测量原理，只是让散斑图像达到算法成立时假定的那类输入。相机设置与光源强度要一起调。

<a id="chinese-section-4"></a>

## 四种光源的适用面

四种光源各有各的适用面，不是互相替代的档位。LED 面光源均匀、低发热，覆盖多数场景；同轴光源针对光滑表面，消除镜面反射带来的强高光；频闪光源提供瞬间高强度，配合高速测量里很短的曝光窗口；环形光源从多方向补光，减少立体结构处的阴影。

选型的依据回到干扰类型：怕饱和与光晕，先看入射方向；怕阴影与遮挡，看补光方向；怕时间噪声，看稳光与同步。光源形态解决的是照明条件，散斑质量与光路封闭仍要各自做到位。

| 光源 | 主要特点 | 适用面 | 仍需注意 |
|---|---|---|---|
| LED 面光源 | 均匀、低发热 | 多数场景 | 入射角与遮挡 |
| 同轴光源 | 消除镜面反射 | 光滑表面 | 亮度分布 |
| 频闪光源 | 瞬间高强度 | 高速测量 | 稳光与同步 |
| 环形光源 | 减少阴影 | 立体结构 | 高光边缘 |

<a id="chinese-section-5"></a>

## 光源均匀性与入射角

均匀性决定明暗区，入射角决定高光与阴影。光源没布匀会有渐晕与斑块，暗区对比度差、噪声高，亮区可能直接饱和，算法还会把光照渐变造成的灰度梯度误判成变形梯度，引入系统性虚假应变场。方向性强的照明则在凹凸或结构特征处制造镜面反射与阴影，边缘再叠一层额外灰度梯度。

柔化入射方向、改变光源位置、配合优化相机设置让两端留余量，是这一层的主要动作。

| 检查项 | 看哪里 | 合格表现 | 异常动作 |
|---|---|---|---|
| 亮度均匀性 | 视场四角与中心 | 彼此接近 | 重新布光 |
| 入射方向 | 凹凸与结构特征 | 无强高光与阴影 | 柔化入射 |
| 灰度梯度 | 明暗过渡 | 平滑无突变 | 调整光源位置 |
| 两端余量 | 暗端与亮端 | 不塌陷不贴顶 | 优化相机设置 |

<a id="chinese-section-6"></a>

## 长时间试验与光源发热

长时间试验要看光源随时间稳不稳。LED 面光源低发热，适合把持续照明带来的漂移压小；光源老化仍会让输出缓慢变暗，灰度基准长期下移，长期静态测量便积累出本不存在的漂移曲线。环境光变化也会叠加进来，改变强度、均匀性或光谱成分。

应对上靠稳光与采集同步、缩短单次序列、定期复核基准帧，并记录光源状态与遮光方式。逐帧图像自检也能及早发现亮度基准的缓慢偏移。

<a id="chinese-section-7"></a>

## 光路封闭与遮光罩

光路封闭是挡住外来光的那一层。窗户自然光、室内其他照明进入成像系统后叠加在主动照明之上，改变强度、均匀性或光谱成分；户外或无法完全封光路的现场测试挑战最大。遮光罩与遮光布置减少斜着进来的成分，严控测试环境把能挡的一侧先挡住。

封闭做不彻底时，目标改成可复核：逐帧图像自检记录哪一侧亮、哪一帧亮，缩短单次序列、定期复核基准帧，把随时间变化的成分与真实变形分开。遮光只减少进入量，不改变已进入那部分的作用方式。

<a id="chinese-section-8"></a>

## 与散斑制备的配合

照明和散斑制备是同一条链路上的两件事。高质量散斑给亚像素插值与匹配计算提供可辨认的图案，照明让这图案有高对比度、高信噪比且灰度稳定；任一侧不到位，另一侧补不回来。光照不足时散斑中心难识别，过曝时散斑细节变白块，不均匀时同一块散斑在不同光区表观特征不同，跨区匹配变难。

所以布光之后要复核散斑质量，而不是只看亮度够不够；高质量散斑、适当图像预处理与稳健匹配算法，都排在照明条件做对之后。任一侧的条件变了，都要重新拍一组静态帧复核。

<a id="chinese-section-9"></a>

## 一套照明自检清单

自检清单把上面的要求落成采集前的固定动作：先拍不加载的静态序列，看灰度是否随时间起伏，再逐项核对亮度均匀性、入射方向、两端余量、光路封闭与散斑边缘。

| 自检项 | 看哪里 | 合格表现 | 异常动作 |
|---|---|---|---|
| 静态序列 | 同一物理点灰度 | 不随时间起伏 | 稳光与同步 |
| 亮度均匀性 | 四角与中心 | 彼此接近 | 重新布光 |
| 入射方向 | 结构特征 | 无强高光与阴影 | 柔化入射 |
| 两端余量 | 暗端与亮端 | 不达 255 贴顶 | 优化相机设置 |
| 光路封闭 | 侧后方来光 | 已被遮挡 | 加遮光罩 |
| 散斑边缘 | 灰度过渡 | 清楚且平滑 | 复核散斑质量 |

记录光源位置、遮光方式与曝光设置，异常时能回到同一组照明条件。

<a id="chinese-section-10"></a>

## 配置过剩：不是每处都要频闪与同轴

配置过剩常出现在把四种光源全上齐的方案里。台面试验、变形过程不快、表面平整、可完全封光路时，LED 面光源加常规遮光就已够用；为每处结构都配同轴、为每帧都配频闪，代价是工位复杂度与调试动作增加，收益却有限。

判断回到三个问题：怕的是镜面反射、阴影还是时间噪声；现场能不能封光路；要不要很短的曝光窗口。答案落在哪一分支，就只配那一支的光源，环形与频闪不必同时到场。

| 场景特征 | 够用的配置 | 配置过剩的表现 | 判断依据 |
|---|---|---|---|
| 平整台面试验 | LED 面光源加遮光 | 叠加同轴与频闪 | 无镜面反射与高速需求 |
| 可完全封光路 | 常规遮光 | 加严控环境多重遮挡 | 无外来光进入 |
| 立体结构多 | 环形光源 | 再叠同轴 | 主要怕阴影 |
| 高速测量 | 频闪光源 | 同时配齐其余三类 | 曝光窗口很短 |
| 长时间静态 | 稳光与同步 | 上频闪压漂移 | 漂移来自老化 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：列干扰清单

先认出怕的是饱和与光晕、阴影与遮挡，还是时间噪声，把干扰类型写清楚再选光源。

### 第二步：选光源形态

按适用面定 LED 面光源、同轴、频闪或环形，不把四类一次配齐，记录选型依据。

### 第三步：布光与调入射角

柔化入射方向、调整光源位置，配合相机设置让暗端不塌陷、亮端不贴顶。

### 第四步：光路封闭与静态自检

加遮光罩、遮住窗户与室内其他照明，拍不加载的静态序列核对灰度是否随时间起伏。

### 第五步：复核与对照

改变光源位置再拍一组，做刚性平移对照，记录光源形态、遮光方式与曝光设置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

光源形态和遮光方式选得对不对，要靠图像自检和结果复核来验证。XTDIC 三维全场应变测量系统把采集、自检与全场解算放在同一条链路上，让照明方案的差别可以被比对。成立条件是三条：散斑图像达到高对比度与高信噪比；灰度在序列内稳定；视场内没有额外光斑、阴影与反射。

边界也清楚：系统不替现场挡住窗户来光，也不替操作者决定哪一种光源形态，照明方案与光路封闭仍由试验方案承担。XTDIC 给的是采集、自检与解算的一致性。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路、变形过程不快的台面试验，把同轴、频闪与环形全配齐并不划算，LED 面光源加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 四种光源要不要全配？

不必。LED 面光源覆盖多数场景，同轴针对光滑表面的镜面反射，频闪针对很短的曝光窗口，环形针对立体结构的阴影。按实际怕的干扰选一支，其余配齐只会增加工位复杂度与调试动作。

### 光路封闭和光源形态先做哪个？

先封闭光路。窗户自然光与室内其他照明叠加进成像系统后，改变强度、均匀性或光谱成分，光源形态再合适也压不住这层外来变化；之后再按入射角与均匀性选光源、调布光。

### 照明方案和散斑制备怎么配合？

两侧并列做。高质量散斑给插值与匹配可辨认的图案，照明让图案有高对比度、高信噪比且灰度稳定；布光后要复核散斑质量，光照不足、过曝或不均匀都会让同一块散斑变得难匹配。

<a id="chinese-section-14"></a>

## 结语

照明方案搭得好不好，看的是光源形态、入射角、光路封闭与散斑制备能不能凑成同一组条件。按干扰类型选光源，按自检清单逐项复核，再把配置过剩的部分减掉，理想光照四点才真正落到图像上。光源形态按干扰选，遮光按现场条件定，两者不必一起加码。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# How to build a lighting scheme: area, coaxial, strobe, ring sources and an enclosed light path

## Contents

- [Executive answer](#english-section-1)
- [Where lighting sits in DIC](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where four light sources fit](#english-section-4)
- [Source uniformity and incidence angle](#english-section-5)
- [Long tests and source heat](#english-section-6)
- [Enclosing the light path and hoods](#english-section-7)
- [Coordination with speckle preparation](#english-section-8)
- [A lighting self-check list](#english-section-9)
- [Over-configuration: strobe and coaxial are not needed everywhere](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Building a lighting scheme is not about reaching enough brightness, but about fixing source form, incidence angle and path enclosure together. DIC extracts displacement from greyscale change of the speckle pattern, and all four ideal conditions depend on the lighting side: high-contrast speckle, high SNR, stable grey and freedom from extra interference.

<a id="english-section-2"></a>

## Where lighting sits in DIC

In the DIC imaging chain, lighting sits beside system calibration and speckle preparation as the step that sets image quality, which bounds all later output. Error passes through capture, interpolation and matching; lighting alters the first grey input.

| Stage | Role of lighting | Consequence of deviation |
|---|---|---|
| Capture | Sets grey, contrast, saturation | Systematic and random error |
| Sub-pixel interpolation | Gives usable grey transition | Interpolation accuracy drops |
| Matching | Keeps grey change to deformation | Systematic spurious strain |
| Series solving | Holds grey stable between frames | Time-correlated noise or drift |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Even lighting for most scenes | LED area source | Uniform, low heat |
| Specular reflection on smooth surfaces | Coaxial source | Removes specular reflection |
| Brightness at high capture speed | Strobe source | Instant high intensity |
| Shadows on solid structures | Ring source | Reduces shadow |
| Frames into the solver | XTDIC acquisition and solving | Strain output and image checks |

Source form adds no measuring principle; it brings speckle images to the input the algorithm assumes.

<a id="english-section-4"></a>

## Where four light sources fit

Four source forms each have their own place rather than replacing one another. An LED area source is uniform and low in heat for most scenes; a coaxial source removes specular reflection on smooth surfaces; a strobe source gives instant high intensity for short exposure windows; a ring source adds light from several directions to reduce shadow on solid structures.


| Source | Main feature | Where it fits | Still to watch |
|---|---|---|---|
| LED area source | Uniform, low heat | Most scenes | Incidence angle, shielding |
| Coaxial source | Removes specular reflection | Smooth surfaces | Brightness distribution |
| Strobe source | Instant high intensity | High-speed measurement | Steady light, synchronisation |
| Ring source | Reduces shadow | Solid structures | Highlight edges |

<a id="english-section-5"></a>

## Source uniformity and incidence angle

Uniformity sets bright and dark zones; incidence angle sets highlights and shadows. Uneven sources give vignetting and patches, with poor contrast in dark zones and possible saturation in bright ones, and an illumination gradient read as deformation yields systematic spurious strain.

| Check | Where to look | Acceptable | If abnormal |
|---|---|---|---|
| Brightness uniformity | Corners and centre | Close to each other | Rearrange lighting |
| Incidence direction | Bumps and features | No strong highlight or shadow | Soften incidence |
| Grey gradient | Light-dark transition | Smooth, no step | Change light position |
| Headroom | Dark and bright ends | No collapse or clipping | Optimise camera settings |

<a id="english-section-6"></a>

## Long tests and source heat

Long tests depend on source stability. An LED area source has low heat, yet ageing still dims output slowly, shifting the grey baseline into a drift curve that never happened mechanically. Steady light, synchronised capture, shorter series and reference checks carry this.

<a id="english-section-7"></a>

## Enclosing the light path and hoods

An enclosed path is the layer that blocks outside light. Daylight through a window and other indoor lighting add to the active illumination and change intensity, uniformity or spectral composition; site tests where the path cannot be enclosed are hardest. Hoods and shielding reduce the oblique component, and strict environment control covers the side that can be blocked.


<a id="english-section-8"></a>

## Coordination with speckle preparation

Lighting and speckle preparation are two parts of one chain. High-quality speckle gives an identifiable pattern, while lighting gives high contrast, high SNR and stable grey; neither side can replace the other. Under low light centres blur, under saturation detail becomes white blocks.

<a id="english-section-9"></a>

## A lighting self-check list

A self-check list turns requirements into fixed pre-capture actions: capture an unloaded static series for grey ripple, then check uniformity, incidence, headroom, enclosure and speckle edges.

| Check | Where to look | Acceptable | If abnormal |
|---|---|---|---|
| Static series | Grey of one point | No ripple with time | Steady light, synchronisation |
| Brightness uniformity | Corners and centre | Close to each other | Rearrange lighting |
| Incidence direction | Structural features | No strong highlight or shadow | Soften incidence |
| Headroom | Dark and bright ends | No clipping at 255 | Optimise camera settings |
| Path enclosure | Light from side or rear | Already blocked | Add a hood |
| Speckle edges | Grey transition | Sharp and smooth | Recheck speckle quality |


<a id="english-section-10"></a>

## Over-configuration: strobe and coaxial are not needed everywhere

Over-configuration often appears when all four sources are specified at once. For bench tests with slow deformation, flat surfaces and an enclosed path, an LED area source with ordinary shielding suffices.

| Scenario | Sufficient setup | Over-configuration | Basis |
|---|---|---|---|
| Flat bench test | LED area source, shielding | Coaxial plus strobe added | No reflection or speed need |
| Fully enclosed path | Ordinary shielding | Multiple extra covers | No outside light enters |
| Many solid structures | Ring source | Coaxial stacked on top | Shadow is the main issue |
| High-speed measurement | Strobe source | All four sources together | Exposure window is short |
| Long static test | Steady light, synchronisation | Strobe used against drift | Drift comes from ageing |

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: List the interference types

Decide whether the concern is saturation and halo, shadow and occlusion, or temporal noise before choosing any source.

### Step 2: Choose the source form

Pick an LED area, coaxial, strobe or ring source by its fit, without specifying all four, and record the reason.

### Step 3: Arrange lighting and incidence

Soften incidence, change light position, and tune camera settings so the dark end holds contrast and the bright end stays below the ceiling.

### Step 4: Enclose the path and check at rest

Add a hood, block windows and other indoor lighting, and capture an unloaded static series for grey ripple.

### Step 5: Review against a reference

Rearrange the light and capture again, run a rigid-translation reference, and record source form, shielding and exposure settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so source form and shielding choices can be verified in image checks and result review. Its conditions: high-contrast high-SNR speckle images, grey stable within a series, and no extra spots, shadows or reflections.

Its boundary: no blocking of window light, no decision on source form. When is a setup excessive? For small enclosed fields and slow deformation, coaxial, strobe and ring options together are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Do all four sources need to be configured?

No. An LED area source covers most scenes, coaxial addresses reflection on smooth surfaces, strobe addresses short exposure windows, and ring addresses shadow on solid structures. Choose by the interference actually present; the rest add bench complexity.

### Which comes first, path enclosure or source form?

Enclose the path first. Daylight and indoor lighting add into the imaging system and change intensity, uniformity or spectral composition, which no source form can press down; then choose the source by incidence and uniformity.

### How do lighting and speckle preparation coordinate?

Do both sides together. High-quality speckle gives an identifiable pattern, while lighting gives high contrast, high SNR and stable grey; recheck speckle quality after lighting.

<a id="english-section-14"></a>

## Conclusion

A lighting scheme works when source form, incidence, path enclosure and speckle preparation form one consistent set. Choose the source by interference type, check the list, then remove over-configured parts.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
