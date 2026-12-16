# 欠曝与过曝：灰度、信噪比与饱和到底卡在哪条线

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [灰度直方图说明什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [低亮度：噪声占比上升](#chinese-section-4)
- [饱和：信息变白块](#chinese-section-5)
- [未饱和但接近上限的非线性](#chinese-section-6)
- [高光边缘的光晕伪影](#chinese-section-7)
- [曝光设置与光源强度的调法](#chinese-section-8)
- [一帧图像的自检指标](#chinese-section-9)
- [边界：什么场景无法靠调光解决](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

欠曝和过曝不是把同一个旋钮往两端拧那么简单，它们把散斑图像分别推向噪声淹没与信息抹除。DIC 从变形前后的灰度变化里提取位移，灰度落在哪一段、还剩多少可用过渡，决定亚像素插值与匹配能否算准。亮度不够时读出噪声与散粒噪声相对突出、信噪比降低；亮度过头时灰度撞上饱和上限（如 255），细节变成白块。

两端之间还有易被忽略的区间：未饱和却接近上限，传感器非线性开始改写灰度，高光区边缘生出光晕伪影。

<a id="chinese-section-2"></a>

## 灰度直方图说明什么

直方图把一帧图像里的灰度分布摊开，是判断曝光最直观的入口。它不指出哪些点是散斑、哪些是背景，却能显示灰度集中在低段还是高段、有没有成片贴顶、暗端是否被噪声抬起。理想状态是分布铺得开、两端都不贴边，中间的灰度过渡仍平滑。

| 直方图特征 | 说明的曝光状态 | 对灰度的影响 | 后续风险 |
|---|---|---|---|
| 分布挤在低段 | 亮度不足 | 对比度下降 | 信噪比降低 |
| 暗端被抬起 | 噪声占比上升 | 低应变区难分辨 | 噪声标准差增大 |
| 高段成片贴顶 | 饱和 | 细节成白块 | 局部数据缺失 |
| 两端均有余量 | 曝光合适 | 灰度过渡可用 | 插值精度有基础 |

看直方图有个前提：光源得先稳。若同一物理点在连续帧之间灰度本就在变，单帧的分布再漂亮也不能当作整个序列的基准。所以直方图要配合不加载的静态序列一起读，先分出时间噪声，再判断曝光。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 灰度分布落在可用区间 | 曝光设置与光源强度配合 | 两端都留余量 |
| 避开饱和 | 亮度不撞上限 | 灰度低于 255 |
| 暗端不被噪声抬起 | 主动均匀照明 | 对比度与信噪比兼顾 |
| 图像序列进入解算 | XTDIC 系统采集与全场计算 | 输出位移场并做图像自检 |
| 现场复核 | 逐帧灰度自检 | 异常帧回到布光 |

最后两行把图像接进解算与复核链路。照明配置并不替 XTDIC 增加新的测量原理，只是把灰度送回算法假定的那个区间。相机设置与光源强度要一起调，只动一侧往往把问题从饱和推到噪声。

<a id="chinese-section-4"></a>

## 低亮度：噪声占比上升

光照不足时整体灰度偏低、对比度下降、信噪比明显降低，读出噪声与散粒噪声相对突出。噪声不是把图像整体抬高，而是叠在原本就不大的灰度差异上：散斑中心难识别、匹配不确定性增加、噪声标准差增大，低应变区可能被噪声淹没。

亚像素插值靠的是散斑边缘那一段灰度过渡，过渡被噪声填平，插值精度就下降。这时云图未必出现明显的坏点，而是整场读数抖动变大，趋势还在、绝对值不可信。提高亮度或延长曝光能把信号抬起来，但要先确认光源稳定，否则等于把时间噪声一并放大。

| 低亮度的表现 | 灰度侧原因 | 算法侧后果 |
|---|---|---|
| 整体灰度偏低 | 信号幅度小 | 对比度下降 |
| 读出噪声突出 | 噪声占比上升 | 散斑中心难识别 |
| 散粒噪声突出 | 信号本身起伏 | 匹配不确定性增加 |
| 低应变区被淹没 | 噪声标准差增大 | 亚像素插值精度下降 |

<a id="chinese-section-5"></a>

## 饱和：信息变白块

过曝是另一回事。局部或整体灰度到达饱和上限（如 255）后，散斑细节直接变成白块，饱和区完全无法匹配、局部数据缺失。与欠曝不同，这里不是信息被噪声盖住，而是灰度被削平，白块内部没有任何可供匹配的灰度变化，后处理也无从恢复。

饱和还会向外扩散影响。大面积高光会形成光斑干扰邻近区，云图上表现为一块空洞，空洞边缘的匹配又容易失准。调光时先看亮端有没有成片贴顶，再看贴顶区域是不是落在要测的区域里。

| 饱和表现 | 灰度侧变化 | 对结果的影响 |
|---|---|---|
| 灰度达 255 | 细节变白块 | 饱和区完全无法匹配 |
| 局部成片贴顶 | 灰度过渡消失 | 局部数据缺失 |
| 大面积光斑 | 邻近区被干扰 | 边缘匹配失准 |
| 白块内部 | 无灰度变化 | 后处理无法恢复 |

<a id="chinese-section-6"></a>

## 未饱和但接近上限的非线性

没到饱和就万事大吉，是调光时常见的误判。未完全饱和的区间里，传感器响应已偏离线性，同样的亮度增量不再对应同样的灰度增量，散斑的明暗比例被悄悄改写。匹配算法假定灰度变化来自图案变形，这种改写便被当成额外的变形分量。

这段区域在直方图上看不出贴顶，云图上也未必有空洞，属于软性误差。

<a id="chinese-section-7"></a>

## 高光边缘的光晕伪影

高光区边缘还会产生光晕伪影，它不是散斑，却落在散斑图案旁边。光晕把边缘一段灰度整体抬高或压低，等于给图案叠了不属于变形的额外灰度梯度。阴影与高光的边缘同样会污染散斑图案，两者合在一起，最容易在局部读出并不存在的应变集中。

和饱和白块相比，光晕更隐蔽：它不造成数据缺失，匹配仍能得到结果，只是结果被带偏。检查时把注意力放在亮区与暗区的交界，看灰度过渡是不是突然多出一层缓慢变化的底，而不是只盯着贴顶的像素。

<a id="chinese-section-8"></a>

## 曝光设置与光源强度的调法

相机设置与光源强度要一起调，只动一侧往往把问题从饱和推到噪声，或者反过来。合理顺序是先把光源布匀、把入射方向柔化，再动曝光把灰度分布挪到两端都有余量的区间；光源本身不稳时，先把稳光与采集同步做起来，否则曝光调得再准也会被时间噪声盖过。

调完之后不要动光圈与对焦，一旦调整就要重新标定。每换一次光源位置或遮光方式，都该重新拍一组静态帧复核灰度分布，因为照明条件变了，之前的曝光基准就不再适用。

<a id="chinese-section-9"></a>

## 一帧图像的自检指标

自检不必等结果出来，一帧图像就能看出大半：暗端有没有被噪声抬高，亮端有没有成片贴顶，散斑边缘是否清楚，视场四角亮度是否接近，交界处有没有多出光晕或阴影。

| 自检项 | 看哪里 | 合格的表现 | 异常时的动作 |
|---|---|---|---|
| 暗端 | 低段灰度分布 | 未被噪声抬起 | 提高亮度或调曝光 |
| 亮端 | 高段是否贴顶 | 不成片达 255 | 降光源强度 |
| 散斑边缘 | 灰度过渡 | 清楚且平滑 | 复核散斑质量 |
| 四角亮度 | 视场均匀性 | 彼此接近 | 重新布光 |
| 交界处 | 亮暗过渡 | 无光晕与阴影 | 柔化入射方向 |

把这些指标固定成采集前的例行检查，比加载后逐帧排查省事。记录曝光设置与光源位置，一旦出现异常，能顺着记录回到同一组照明条件。

<a id="chinese-section-10"></a>

## 边界：什么场景无法靠调光解决

调光有它的边界。饱和区已经变成白块的信息补不回来，适当图像预处理能抹平缓慢的亮度起伏，却恢复不了被削平的灰度；光源闪烁带来的时间相关噪声，也不能靠一次曝光设置消除，需要稳光与采集同步。

户外或无法完全封光路的现场，窗户自然光与室内其他照明叠加进来，改变强度、均匀性或光谱成分，单次调光更难一路管用。这时要把严控测试环境、光路封闭与逐帧自检一起用上，并接受残余风险。

| 场景 | 调光能做到的 | 剩下的手段 |
|---|---|---|
| 饱和白块 | 避免继续扩大 | 无法恢复，只能重拍 |
| 缓慢亮度起伏 | 部分抹平 | 适当图像预处理 |
| 工频闪烁 | 不能靠一次设置消除 | 稳光与采集同步 |
| 现场杂散光 | 减少进入量 | 严控环境与光路封闭 |
| 散斑质量差 | 无法替代 | 重新制备高质量散斑 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：拍静态基准帧

不加载先采一组连续帧，记录灰度分布与四角亮度，把光源起伏与曝光问题分开。

### 第二步：布光与柔化入射

按主动均匀照明布置光源，柔化入射方向，检查结构特征处是否仍有强高光与阴影。

### 第三步：调曝光到两端留余量

配合相机设置把灰度挪出低段与贴顶区，确认高段过渡仍平滑，避免非线性区间。

### 第四步：逐帧自检与采集

保持光源、光圈与对焦不动，逐帧检查暗端、亮端、散斑边缘与交界处，异常先回到布光。

### 第五步：复核与对照

把云图上的规整偏差与光照方向对照，必要时做刚性平移对照，记录曝光与光源位置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

曝光和布光调得合不合适，不必等到出云图才知道。XTDIC 三维全场应变测量系统的采集与图像自检接在一起，灰度两端的余量当场就能看到。成立条件是三条：灰度分布两端都有余量；散斑图像达到高对比度与高信噪比；光源在序列内稳定。

边界也清楚：系统不会替饱和区补回已被削平的灰度，也不会把闪烁的光源变稳。照明控制、光路封闭与散斑制备仍由试验方案承担，XTDIC 给的是采集、自检与解算的一致性。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路、光源本身稳定的台面试验，为每一帧都配齐频闪与同轴一类方案并不划算，主动均匀照明加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 灰度没到 255 就说明曝光合适吗？

不一定。未完全饱和的区间里传感器响应已偏离线性，同样的亮度增量不再对应同样的灰度增量，散斑明暗比例被改写。还要看高段过渡是否平滑、暗端有没有被噪声抬高。

### 欠曝的图像能不能靠预处理救回来？

只能补一部分。适当图像预处理可以抹平缓慢的亮度起伏，但被噪声淹没的低应变区补不回细节，噪声标准差已经增大也不会凭空消失。先提高亮度或调曝光，再谈预处理。

### 为什么亮端贴顶会连累邻近区域？

饱和区成白块后，大面积高光会形成光斑干扰邻近区，空洞边缘匹配容易失准，高光区边缘还产生光晕伪影，影响范围比白块本身更大。

<a id="chinese-section-14"></a>

## 结语

欠曝与过曝的分界，不在云图好不好看，而在灰度里还剩多少可用的过渡。看清暗端的噪声、亮端的贴顶、接近上限的非线性与边缘的光晕，才知道该动光源、动曝光，还是该回到环境与散斑制备。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Underexposure and overexposure: where greyscale, SNR and saturation draw the line

## Contents

- [Executive answer](#english-section-1)
- [What a grey histogram tells you](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Low brightness: noise share rises](#english-section-4)
- [Saturation: detail turns into white blocks](#english-section-5)
- [Nonlinearity below the ceiling](#english-section-6)
- [Halo artefacts at bright-zone edges](#english-section-7)
- [Tuning exposure and source strength](#english-section-8)
- [Self-check indicators for one frame](#english-section-9)
- [Boundary: when light tuning is not enough](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Underexposure and overexposure are not two ends of one knob; they push speckle images toward noise drowning and information erasure. DIC extracts displacement from greyscale change, so the grey band and its usable transition decide interpolation and matching. Low light lifts noise share; saturation at 255 turns detail into white blocks.

<a id="english-section-2"></a>

## What a grey histogram tells you

A grey histogram spreads out the distribution of one frame and is the most direct entry point for judging exposure. It shows whether grey crowds at the low or high end, whether broad clipping occurs, and whether the dark end is lifted by noise. Ideally the distribution spreads with headroom at both ends.

| Histogram feature | Exposure state | Grey effect | Downstream risk |
|---|---|---|---|
| Crowded at low end | Low brightness | Contrast drops | SNR falls |
| Dark end lifted | Noise share rises | Low strain unresolved | Deviation grows |
| Broad clipping at top | Saturation | Detail becomes white | Missing data |
| Headroom at both ends | Suitable exposure | Usable grey transition | Interpolation grounded |


<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Grey in usable band | Exposure matched to source | Headroom at both ends |
| Saturation avoided | Brightness below ceiling | Grey under 255 |
| Dark end above noise | Active even illumination | Contrast and SNR together |
| Frames into the solver | XTDIC acquisition and solving | Displacement output |
| On-site review | Frame-by-frame grey check | Anomalies return to lighting |

The last rows link frames to solving and review; exposure and source strength must be tuned together.

<a id="english-section-4"></a>

## Low brightness: noise share rises

Under low light the overall grey falls, contrast drops and SNR falls clearly, while read noise and shot noise stand out relatively. Noise sits on top of already small grey differences: speckle centres become hard to identify, matching uncertainty and noise deviation grow, and low-strain regions may be drowned.

Sub-pixel interpolation relies on the grey transition at speckle edges. Once noise fills that transition, interpolation accuracy degrades and the map shows larger scatter rather than obvious bad points. Raising brightness or exposure helps, but the source must be steady first.

| Low-light symptom | Grey-side cause | Algorithm consequence |
|---|---|---|
| Low overall grey | Small signal | Contrast drops |
| Read noise stands out | Noise share rises | Centres hard to find |
| Shot noise stands out | Signal fluctuation | Matching uncertainty |
| Low strain drowned | Deviation grows | Interpolation degrades |

<a id="english-section-5"></a>

## Saturation: detail turns into white blocks

Saturation is different. Once grey reaches the ceiling, such as 255, speckle detail turns into white blocks and those regions cannot be matched at all, leaving gaps. Information is not hidden by noise but flattened, so no preprocessing can restore what is gone inside a white block.


| Saturation symptom | Grey change | Effect on results |
|---|---|---|
| Grey reaches 255 | Detail becomes white | No match in saturated zone |
| Broad local clipping | Transition gone | Missing local data |
| Large bright spot | Neighbourhood disturbed | Edge matching off |
| Inside white block | No grey variation | Preprocessing cannot recover |

<a id="english-section-6"></a>

## Nonlinearity below the ceiling

Reaching no clipping is not the whole story. Below the ceiling the sensor response already departs from linearity, so equal brightness steps no longer give equal grey steps and speckle contrast is quietly rewritten. The algorithm reads that rewrite as an extra deformation component, with no clipping to flag.


<a id="english-section-7"></a>

## Halo artefacts at bright-zone edges

Bright-zone edges produce halo artefacts that sit beside the speckle pattern without belonging to it. The halo lifts or lowers a band of grey, adding a gradient that looks like deformation, and highlight or shadow edges pollute the pattern in the same way. Unlike white blocks, a halo leaves no gap; matching still returns a biased result.


<a id="english-section-8"></a>

## Tuning exposure and source strength

Exposure and source strength must be tuned together; moving one side alone pushes the problem from saturation to noise. Even out and soften the light first, then set exposure for headroom at both ends, and stabilise the source before tuning. Keep aperture and focus fixed afterwards, since any change needs recalibration.


<a id="english-section-9"></a>

## Self-check indicators for one frame

A single frame reveals most of the story: whether the dark end is lifted by noise, the bright end broadly clipped, speckle edges sharp, corner brightness even, and transitions free of halo or shadow. Fix these as a pre-capture routine and record exposure and light position.

| Check | Where to look | Acceptable | If abnormal |
|---|---|---|---|
| Dark end | Low grey band | Not lifted by noise | Raise brightness |
| Bright end | Clipping at top | No broad 255 area | Lower source strength |
| Speckle edges | Grey transition | Sharp and smooth | Recheck speckle quality |
| Corner brightness | Field uniformity | Close to each other | Rearrange lighting |
| Transitions | Light-dark boundary | No halo or shadow | Soften incidence |

<a id="english-section-10"></a>

## Boundary: when light tuning is not enough

Light tuning has its boundary. What has become a white block cannot be restored; preprocessing flattens slow ripple but not clipped grey, and flicker needs steady light and synchronised capture rather than one exposure setting. On site, daylight and indoor lighting keep changing intensity, uniformity or spectral composition.

| Case | What tuning does | Remaining measure |
|---|---|---|
| Saturated white block | Stops further clipping | Retake the series |
| Slow brightness ripple | Partly flattened | Suitable preprocessing |
| Mains flicker | Not removed by one setting | Steady light, synchronised capture |
| Site stray light | Reduces how much enters | Environment control, shielding |
| Poor speckle | Cannot replace it | Prepare high-quality speckle |


<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Capture a static reference series

With no load, take a short series; record the grey distribution and corner brightness to separate source ripple from exposure.

### Step 2: Arrange lighting and soften incidence

Set active even illumination, soften the incidence direction, and check features for remaining highlights or shadows.

### Step 3: Set exposure with headroom

Tune exposure and camera settings so grey leaves the low band and the clipping zone, keeping the high-end transition smooth.

### Step 4: Inspect frames and acquire

Keep light, aperture and focus fixed; inspect dark end, bright end, speckle edges and transitions each frame.

### Step 5: Review against a reference

Compare regular bias with the lighting direction, run a rigid-translation reference, and record exposure and light position.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so exposure and lighting changes show up in image checks. Its conditions: headroom at both grey ends, high-contrast high-SNR speckle images, and a source stable within the series.

Its boundary: no restoration of flattened grey, no stabilisation of a flickering source. When is a setup excessive? For small enclosed fields and stable sources, strobe and coaxial options are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Does staying below 255 mean exposure is right?

Not necessarily. Below the ceiling the sensor departs from linearity, rewriting speckle contrast; check the high-end transition and dark-end noise.

### Can preprocessing rescue an underexposed image?

Only partly. Suitable preprocessing flattens slow brightness ripple, but cannot bring back detail drowned in low-strain regions or undo a grown noise deviation. Raise brightness or tune exposure first.

### Why does clipping at the top affect nearby zones?

A large highlight disturbs the neighbourhood, edge matching degrades, and bright-zone edges produce halo artefacts, so the affected area is larger than the block itself.

<a id="english-section-14"></a>

## Conclusion

Underexposure and overexposure part ways at how much usable grey transition remains. Check dark-end noise, bright-end clipping, near-ceiling nonlinearity and edge halo before deciding whether to move the light, the exposure, or the environment.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
