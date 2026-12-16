# 高光、阴影与杂散光：现场三大干扰源怎么认、怎么挡

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三类干扰的物理来源](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [镜面反射与高光斑](#chinese-section-4)
- [阴影与遮挡](#chinese-section-5)
- [阴影边缘的灰度梯度污染](#chinese-section-6)
- [现场杂散光路径](#chinese-section-7)
- [遮挡、柔化与偏振思路](#chinese-section-8)
- [相机侧的可用手段](#chinese-section-9)
- [无法封光路的现场怎么办](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

现场最难对付的不是光太暗或太亮，而是高光、阴影与杂散光这三类带方向、带边界、还会移动的干扰。方向性强的照明在凹凸或结构特征处制造镜面反射与阴影，高光过曝饱和丢信息甚至形成大面积光斑干扰邻近区，阴影处对比度与信噪比下降甚至完全遮挡；窗户自然光与室内其他照明则叠加进成像系统，改变强度、均匀性或光谱成分。

三类干扰最后都落到同一处：污染散斑图案、引入额外灰度梯度，让算法把照明的痕迹读成局部变形。

<a id="chinese-section-2"></a>

## 三类干扰的物理来源

三类干扰都来自光路之外多出来的那部分光，只是路径不同。点光源、直射阳光、未柔化闪光灯方向性强，照到凹凸或结构特征上便分出镜面反射的高光与被挡住的阴影；窗户自然光、室内其他照明则从侧后方进入成像系统，叠加在主动照明之上。前者改写局部灰度，后者改写整场的强度、均匀性或光谱成分。

| 干扰 | 物理来源 | 进入方式 | 灰度侧后果 |
|---|---|---|---|
| 强高光 | 镜面反射 | 方向性光直射 | 饱和成光斑 |
| 阴影 | 结构遮挡 | 光线被挡住 | 对比度与信噪比下降 |
| 明暗边缘 | 高光阴影交界 | 局部突变 | 额外灰度梯度 |
| 杂散光 | 窗户与室内照明 | 斜着叠加进系统 | 强度与均匀性改变 |

认出路径，才知道该挡哪一段光路，而不是只调亮度。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 压掉镜面反射 | 柔化入射与遮挡 | 高光不成片饱和 |
| 保住阴影区细节 | 主动均匀照明 | 对比度与信噪比不塌陷 |
| 边缘不污染散斑 | 光路封闭与遮光 | 无附加灰度梯度 |
| 排查进入路径 | 严控测试环境 | 杂散光不进入成像系统 |
| 图像进入解算 | XTDIC 系统采集与全场计算 | 输出应变场并做图像自检 |

前四行是光路侧的要求，最后一行把它们接进软件链路。遮挡与柔化并不替 XTDIC 增加新的测量原理，只是让散斑图案不被额外灰度梯度改写。相机设置与光源强度要一起调。

<a id="chinese-section-4"></a>

## 镜面反射与高光斑

镜面反射把方向性强的光集中送进相机，局部灰度到达饱和上限（如 255）后散斑细节变成白块，饱和区完全无法匹配、局部数据缺失；高光区边缘还产生光晕伪影。更麻烦的是大面积光斑会干扰邻近区，白块之外的一圈也跟着失准，云图上表现为一块空洞带着模糊的边界。

这类高光落在凹凸或结构特征上，试样一转动或位移，光斑就在表面上移动，等于给序列叠了一层会走的干扰。柔化入射方向、改变光源位置，比在结果里剔除异常点更接近根源。

| 表现 | 物理成因 | 灰度后果 | 对匹配的影响 |
|---|---|---|---|
| 局部白块 | 镜面反射集中 | 达到 255 饱和 | 饱和区无法匹配 |
| 大面积光斑 | 强光未柔化 | 邻近区被干扰 | 边缘匹配失准 |
| 光晕伪影 | 高光区边缘 | 边缘灰度被改写 | 附加灰度梯度 |
| 光斑移动 | 试样转动或位移 | 干扰随时间走 | 序列一致性下降 |

<a id="chinese-section-5"></a>

## 阴影与遮挡

阴影是同一束方向性光的另一面。结构特征把光挡住，阴影处对比度与信噪比下降，读出噪声与散粒噪声相对突出，散斑中心难识别、匹配不确定性增加，低应变区可能被噪声淹没；严重时表面被完全遮挡，那里连可供匹配的图案都没有。

阴影和不均匀的暗区不同：它有明确边界，且随试样转动或位移在表面上移动。遮挡区补不回信息，只能靠改变光源位置或补一路柔化的照明，让图案重新露出来。

| 阴影程度 | 灰度侧表现 | 匹配后果 | 可用手段 |
|---|---|---|---|
| 轻度变暗 | 对比度与信噪比下降 | 散斑中心难识别 | 主动均匀照明 |
| 明显变暗 | 噪声占比上升 | 低应变区被淹没 | 柔化入射方向 |
| 完全遮挡 | 无散斑图案 | 局部数据缺失 | 改变光源位置 |
| 阴影移动 | 边界随时间走 | 序列一致性下降 | 严控测试环境 |

<a id="chinese-section-6"></a>

## 阴影边缘的灰度梯度污染

阴影与高光的边缘最容易被低估。它不造成成片的数据缺失，却在散斑图案上叠了一层额外灰度梯度，污染图案本身；算法不分辨梯度来自变形还是照明，便把这层梯度读成局部变形，在交界处读出并不存在的应变集中。

检查时把注意力放在亮暗交界，看灰度过渡是不是突然多出一层缓慢变化的底。适当图像预处理能抹平一部分缓慢起伏，补不回完全遮挡或饱和白块的信息。

<a id="chinese-section-7"></a>

## 现场杂散光路径

杂散光的路径通常在测量方案之外。窗户自然光从一侧斜着进来，室内其他照明从上方或背后补进来，进入成像系统后叠加在主动照明之上，改变强度、均匀性或光谱成分。时间上随日照与室内开灯变化，空间上带方向，于是既带来类似闪烁的时间噪声，也带来类似不均匀的灰度梯度。

户外或无法完全封光路的现场测试挑战最大，因为进入量不由操作者控制。顺着路径去挡，比等结果出来再判断偏差来源省事：先看哪一侧亮、哪一帧亮，再决定遮哪里。

<a id="chinese-section-8"></a>

## 遮挡、柔化与偏振思路

应对这三类干扰，思路都在光路侧。遮挡是挡住不该进入的那部分光：遮光罩、光路封闭、挡住窗户与室内其他照明，减少杂散光的进入量。柔化是改变入射方向，把点光源、直射阳光、未柔化闪光灯那种方向性削平，从源头减少镜面反射与阴影。偏振思路则针对镜面反射，压掉一部分定向返回的光。

三者都作用在采集环节，顺序上先挡、再柔化、后考虑偏振；配合主动均匀照明，把暗区对比度与信噪比拉回来。

<a id="chinese-section-9"></a>

## 相机侧的可用手段

相机侧能做的是配合而不是替代：优化相机设置让灰度两端都留余量，避免高光区成片贴顶，也避免阴影区被噪声抬高；保持光圈与对焦不动，一旦调整就要重新标定。适当图像预处理与稳健匹配算法排在后面，前者抹平部分缓慢起伏，后者提高容错。

| 手段 | 作用环节 | 能改善的 | 补不回的 |
|---|---|---|---|
| 优化相机设置 | 采集 | 两端灰度余量 | 完全遮挡 |
| 保持光圈对焦 | 采集 | 序列一致性 | 饱和白块信息 |
| 适当图像预处理 | 匹配 | 缓慢亮度起伏 | 镜面反射本身 |
| 稳健匹配算法 | 匹配 | 跨区容错 | 额外灰度梯度 |
| 高质量散斑 | 插值、匹配 | 图案可辨认 | 光路干扰源 |

相机设置与光源强度要一起调，只动一侧往往把问题从饱和推到噪声。

<a id="chinese-section-10"></a>

## 无法封光路的现场怎么办

无法完全封光路时，目标从消除干扰改成把干扰压到可复核的范围。严控测试环境、遮住能挡的一侧、柔化入射方向，配合逐帧图像自检，把哪一侧亮、哪一帧亮记录下来；缩短单次序列、定期复核基准帧，能减少随时间变化的那部分成分。

残余风险要承认：户外或现场测试挑战最大，随时间变化的杂散光成分压不干净，但能靠记录与对照把它和真实变形分开。把光照控制视为与系统标定、散斑制备同等重要的核心环节，比指望一次遮光更接近实际。

| 现场条件 | 可用动作 | 复核方式 | 残余风险 |
|---|---|---|---|
| 一侧进自然光 | 遮挡与柔化 | 比较四角亮度 | 梯度仍可能残留 |
| 室内照明变化 | 严控测试环境 | 静态基准帧 | 时间噪声 |
| 光路无法封闭 | 缩短单次序列 | 定期复核基准帧 | 长期漂移 |
| 结构特征多 | 改变光源位置 | 逐帧图像自检 | 阴影移动 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：认出干扰路径

先拍一组静态帧，看哪一侧亮、哪一处有光斑与阴影，把三类干扰的路径分开记录。

### 第二步：遮挡与光路封闭

遮住窗户与室内其他照明，加上遮光罩，减少斜着进入成像系统的杂散光。

### 第三步：柔化入射与补匀照明

改变光源位置、柔化入射方向，配合主动均匀照明把阴影区的对比度与信噪比拉回来。

### 第四步：相机设置与逐帧自检

优化相机设置让两端留余量，保持光圈与对焦不动，逐帧检查饱和、暗区与亮暗交界。

### 第五步：复核与对照

把云图上的局部偏差与光源位置对照，必要时做刚性平移对照，记录遮光方式与曝光设置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

遮挡与柔化做没做到位，逐帧看图就能判断。XTDIC 三维全场应变测量系统把采集、自检与全场解算串起来，光斑和阴影压下去多少，图像自检里都有记录。成立条件是三条：视场内没有额外光斑、阴影与反射；散斑图像达到高对比度与高信噪比；灰度在序列内稳定。

边界也清楚：系统不会替现场挡住直射阳光，也不会把被完全遮挡的区域补出散斑图案，光路封闭与照明布置仍由试验方案承担。XTDIC 给的是采集、自检与解算的一致性。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路、试样表面平整的台面试验，为每处结构都配齐同轴与频闪一类方案并不划算，柔化入射加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 高光和阴影为什么总是一起出现？

因为它们来自同一束方向性强的光。点光源、直射阳光、未柔化闪光灯照到凹凸或结构特征上，一部分被镜面反射集中送进相机成高光，另一部分被挡住成阴影。柔化入射方向能同时削平两端。

### 相机设置能替掉遮挡吗？

不能替掉，只能配合。优化相机设置能让灰度两端留余量，避免高光成片贴顶或阴影被噪声抬高，但完全遮挡的区域没有散斑图案，饱和白块的信息也补不回。源头在光路，先遮挡与柔化。

### 现场杂散光挡不干净怎么办？

把目标改成可复核：严控测试环境、遮住能挡的一侧、缩短单次序列、定期复核基准帧，并逐帧记录哪一侧亮、哪一帧亮。随时间变化的成分压不干净，但能靠记录与对照和真实变形分开。

<a id="chinese-section-14"></a>

## 结语

高光、阴影与杂散光认起来靠路径，挡起来靠光路：先分清是镜面反射、结构遮挡还是斜着进来的外来光，再按遮挡、柔化、相机设置、逐帧自检的顺序处理。边缘那层额外灰度梯度最容易伪装成局部变形，值得单独看一眼。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Highlights, shadows and stray light: recognising and blocking three field interference sources

## Contents

- [Executive answer](#english-section-1)
- [Physical origins of three interference types](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Specular reflection and bright spots](#english-section-4)
- [Shadow and occlusion](#english-section-5)
- [Grey gradient pollution at shadow edges](#english-section-6)
- [Stray-light paths on site](#english-section-7)
- [Shielding, softening and polarisation ideas](#english-section-8)
- [Camera-side measures](#english-section-9)
- [When the light path cannot be enclosed](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

On site the hardest interference is not light that is too dim or too bright, but highlights, shadows and stray light: directional, edged and sometimes moving. Strongly directional light creates specular reflection and shadow at bumps or structural features, while daylight and indoor lighting add into the imaging system and change intensity, uniformity or spectral composition.

<a id="english-section-2"></a>

## Physical origins of three interference types

The three types come from light outside the intended path but take different routes. Point sources, direct sunlight and unsoftened flash are directional and split into specular highlights and blocked shadows; daylight and indoor lighting enter obliquely.

| Interference | Physical source | How it enters | Grey consequence |
|---|---|---|---|
| Strong highlight | Specular reflection | Directional incidence | Saturated spot |
| Shadow | Structural blocking | Light obstructed | Contrast and SNR fall |
| Light-dark edge | Highlight to shadow | Local step | Extra grey gradient |
| Stray light | Window and indoor lighting | Oblique addition | Intensity and uniformity shift |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Suppress specular reflection | Soften incidence, shield | No broad saturated highlight |
| Keep shadow detail | Active even illumination | Contrast and SNR hold |
| Clean edges | Enclosed path and shielding | No added grey gradient |
| Trace entry routes | Strict environment control | Stray light kept out |
| Frames into the solver | XTDIC acquisition and solving | Strain output and image checks |

Shielding adds no measuring principle; it keeps the speckle pattern free of extra grey gradients.

<a id="english-section-4"></a>

## Specular reflection and bright spots

Specular reflection concentrates directional light into the camera. Once local grey reaches the ceiling, such as 255, speckle detail becomes white blocks that cannot be matched, bright-zone edges produce halo artefacts, and a large bright spot disturbs neighbouring zones, so the unreliable area extends beyond the block itself.

A rotating specimen makes the spot travel like a moving interference layer.

| Symptom | Physical cause | Grey consequence | Effect on matching |
|---|---|---|---|
| Local white block | Concentrated specular reflection | Saturated at 255 | No match in saturated zone |
| Large bright spot | Unsoftened strong light | Neighbourhood disturbed | Edge matching off |
| Halo artefact | Bright-zone edge | Edge grey rewritten | Added grey gradient |
| Spot movement | Specimen rotation or shift | Interference travels | Series consistency drops |

<a id="english-section-5"></a>

## Shadow and occlusion

Shadow is the other face of the same directional light. Structural features block it: contrast and SNR fall, speckle centres blur, and low-strain regions may be drowned. Full occlusion leaves no pattern to match.

| Shadow degree | Grey behaviour | Matching consequence | Available measure |
|---|---|---|---|
| Slight dimming | Contrast and SNR fall | Centres hard to find | Active even illumination |
| Clear dimming | Noise share rises | Low strain drowned | Soften incidence |
| Full occlusion | No speckle pattern | Missing local data | Change light position |
| Moving shadow | Boundary travels | Series consistency drops | Strict environment control |

<a id="english-section-6"></a>

## Grey gradient pollution at shadow edges

Highlight and shadow edges are easily underestimated. They add an extra grey gradient on top of the speckle pattern without leaving a gap, and since the algorithm does not ask where a gradient came from, that layer is read as local deformation, giving false strain concentration at the boundary.


<a id="english-section-7"></a>

## Stray-light paths on site

Stray-light paths usually lie outside the measuring plan. Daylight through a window arrives obliquely from one side, other indoor lighting comes from above or behind, and both add to the active illumination, changing intensity, uniformity or spectral composition. They vary with sunlight and switching over time, so temporal noise and a grey gradient can share one source.

Where the path cannot be enclosed, block along the path: find which side and frame are bright.

<a id="english-section-8"></a>

## Shielding, softening and polarisation ideas

The countermeasures sit on the optical path. Shielding blocks light that should not enter, using hoods and covers over windows; softening changes the incidence direction to flatten directional light and cut specular reflection and shadow; polarisation ideas target reflection by suppressing part of the directional return.

<a id="english-section-9"></a>

## Camera-side measures

Camera-side work supports rather than replaces optics. Optimised settings keep headroom at both grey ends, avoiding clipping in highlights and noise lift in shadows, while aperture and focus stay fixed during a series.

| Measure | Stage | What improves | Cannot restore |
|---|---|---|---|
| Optimised camera settings | Capture | Headroom at both ends | Full occlusion |
| Fixed aperture and focus | Capture | Series consistency | Saturated white blocks |
| Suitable preprocessing | Matching | Slow brightness ripple | Specular reflection itself |
| Robust matching algorithm | Matching | Cross-zone tolerance | Extra grey gradient |
| High-quality speckle | Interpolation, matching | Identifiable pattern | Interference source |

<a id="english-section-10"></a>

## When the light path cannot be enclosed

Where the path cannot be enclosed, the goal shifts from eliminating interference to keeping it reviewable. Strict environment control, shielding the side that can be covered, softened incidence and frame-by-frame checks record which side and which frame are bright; shorter series and periodic reference checks reduce the time-varying part.

| Site condition | Available action | Review method | Residual risk |
|---|---|---|---|
| Daylight from one side | Shield and soften | Compare corner brightness | Gradient may remain |
| Indoor lighting changes | Strict environment control | Static reference series | Temporal noise |
| Path cannot be enclosed | Shorten the series | Periodic reference checks | Long-term drift |
| Many structural features | Change light position | Frame-by-frame checks | Moving shadow |


<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Identify interference paths

Capture a static series, note which side is bright and where spots and shadows sit, and record the three paths separately.

### Step 2: Shield and enclose the path

Block windows and other indoor lighting, add a hood, and reduce stray light entering obliquely.

### Step 3: Soften incidence and even the light

Change light position, soften the incidence direction, and use active even illumination to lift shadow contrast and SNR.

### Step 4: Set the camera and inspect frames

Optimise settings for headroom at both ends, keep aperture and focus fixed, and check saturation, dark zones and boundaries each frame.

### Step 5: Review against a reference

Compare local bias with light position, run a rigid-translation reference where needed, and record shielding and exposure settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so shielding and softening show up in frame-by-frame checks. Its conditions: no extra spots, shadows or reflections in the field, high-contrast high-SNR speckle images, and grey stable within a series.

Its boundary: no blocking of direct sunlight, no recreation of occluded patterns. When is a setup excessive? For small enclosed fields and flat specimens, coaxial and strobe options at every feature are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do highlights and shadows appear together?

They come from the same strongly directional light. Point sources, direct sunlight and unsoftened flash split at bumps or structural features into specular reflection sent to the camera and blocked shadow. Softening the incidence direction flattens both ends.

### Can camera settings replace shielding?

They only support it. Optimised settings keep headroom at both grey ends, but a fully occluded area has no speckle pattern and saturated white blocks cannot be restored. Work on the optical path first.

### What if site stray light cannot be fully blocked?

Make it reviewable: shield what can be covered, shorten the series, check reference frames, and record which side and frame are bright. Records separate the remaining time-varying part from true deformation.

<a id="english-section-14"></a>

## Conclusion

Highlights, shadows and stray light are recognised by their paths and blocked on the optical path. Separate reflection, blocking and oblique outside light, then shield, soften, set the camera and inspect frames. The extra gradient at edges fakes local deformation.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
