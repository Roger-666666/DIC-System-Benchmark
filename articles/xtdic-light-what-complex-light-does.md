# 复杂光照怎么影响 DIC 精度：六种情形与误差机制

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [理想光照的四个条件](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [光照不足与过曝饱和](#chinese-section-4)
- [光照不均匀与虚假应变](#chinese-section-5)
- [光照不稳定与时间噪声](#chinese-section-6)
- [方向性强光与阴影](#chinese-section-7)
- [环境杂散光](#chinese-section-8)
- [误差进入算法的哪一环](#chinese-section-9)
- [光照控制的六条对策](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

复杂光照改动的是 DIC 赖以为输入的灰度，不是只给云图添些噪声。DIC 从散斑图案变形前后的灰度变化里提取位移，高质量而稳定的散斑图像才是精度与可靠性的基础。光照偏离理想状态后，误差顺着采集、亚像素插值、匹配计算逐段传递，既有系统性偏差，也有随机性抖动。

六类情形共用这条链路，落点却不同：亮度不足放大噪声，过曝抹掉细节，不均匀造出虚假应变，闪烁把灰度变化伪装成位移，强光与阴影污染散斑边缘，杂散光改写强度与均匀性。

<a id="chinese-section-2"></a>

## 理想光照的四个条件

把光照该做到什么说清楚，才谈得上判断它哪里没做到。理想状态拆成四条：散斑要有高对比度，图像要有高信噪比，灰度值要在序列里稳定，视野里不能出现额外的光斑、阴影与反射。前两条管单帧图像质量，后两条管图像之间能否只随变形而变化。

| 条件 | 单帧表现 | 序列表现 | 偏离后果 |
|---|---|---|---|
| 高对比度散斑 | 明暗差异清楚 | 散斑中心可辨认 | 匹配不确定性上升 |
| 高信噪比 | 噪声不淹没细节 | 低应变区可分辨 | 噪声标准差增大 |
| 灰度值稳定 | 亮度不跳变 | 同一物理点灰度一致 | 被误判为位移 |
| 无额外干扰 | 无光斑与阴影 | 无附加灰度梯度 | 系统性虚假应变 |

四条不是并列的加分项，而是同一条链路上的闸门。散斑中心认不出，亚像素插值就没有可靠起点；同一物理点在连续帧里灰度变了，匹配算法便没有理由把它认成没动过的点。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 散斑灰度可追踪 | 主动均匀照明 | 全场对比度接近，暗区不塌陷 |
| 抑制饱和与光晕 | 曝光与光源强度配合 | 灰度避开饱和上限 255 |
| 序列灰度稳定 | 稳光与采集同步 | 连续帧亮度不随时间起伏 |
| 排除外来光 | 光路封闭与遮光 | 现场杂散光不进入成像系统 |
| 图像进入解算 | XTDIC 系统采集与全场计算 | 输出位移场与应变场并做图像自检 |

前四行是照明侧的要求，最后一行把它们接进软件链路。照明配置并不替 XTDIC 增加新的测量原理，只是让散斑图像达到算法成立时假定的那类输入。相机设置与光源强度要一起调，只动一侧往往把问题从饱和推到噪声。

<a id="chinese-section-4"></a>

## 光照不足与过曝饱和

低亮度与过曝看起来是同一根曝光尺的两端，误差却不对称。光照不足时整体灰度偏低、对比度下降，信噪比明显降低，读出噪声与散粒噪声相对突出；散斑中心难识别、匹配不确定性增加，低应变区可能被噪声淹没，亚像素插值精度随之下降。信息还在，只是被噪声盖住。

过曝相反。灰度到达饱和上限（如 255）后散斑细节变成白块，饱和区完全无法匹配、局部数据缺失；未完全饱和也会因传感器非线性引入误差，高光区边缘还产生光晕伪影。信息被抹掉，补不回来。

| 情形 | 灰度表现 | 噪声 / 匹配 | 结果 |
|---|---|---|---|
| 光照不足 | 整体偏低、对比度下降 | 信噪比降低、标准差增大 | 低应变区被淹没 |
| 接近饱和 | 高光区非线性 | 插值精度下降 | 局部误差 |
| 完全饱和 | 达到 255 成白块 | 饱和区无法匹配 | 数据缺失 |
| 高光边缘 | 光晕伪影 | 边缘灰度被改写 | 邻近区受干扰 |

调曝光两端都要留余量，插值才有可用的灰度过渡。

<a id="chinese-section-5"></a>

## 光照不均匀与虚假应变

不均匀是六类里最隐蔽、危害也最大的一类。渐晕或斑块把视场分成明暗区：暗区对比度差、噪声高，亮区可能直接饱和。算法不分辨灰度梯度来自哪里，把光照不均造成的灰度梯度误判成变形梯度，于是引入系统性虚假应变场，整场规整、看不出异常点。

| 现象 | 灰度侧原因 | 算法侧读法 | 输出 |
|---|---|---|---|
| 明暗区并存 | 渐晕或斑块 | 表观特征不同 | 跨区匹配变难 |
| 暗区 | 对比度差 | 噪声占比上升 | 局部标准差增大 |
| 亮区 | 接近或达到饱和 | 细节丢失 | 缺失或非线性误差 |
| 灰度梯度 | 光照渐变 | 当成变形梯度 | 系统性虚假应变场 |

这类虚假应变随光照方向缓慢变化，真实应变却有加载方向性、局部集中与边界效应。同一块散斑落在不同光区表观特征不同，跨区匹配变难。

<a id="chinese-section-6"></a>

## 光照不稳定与时间噪声

交流电源的工频闪烁、LED 老化、环境光变化，都会让光源输出随时间起伏。同一个物理点在连续帧之间灰度改变，算法只认灰度变化，便把它误判为位移，引入时间相关噪声或漂移。

判断入口是静态序列：不加载时位移场仍随时间起伏，来源多半在光而不在力学。稳光与同步压住周期性成分，老化漂移要靠缩短序列或复核基准帧。

<a id="chinese-section-7"></a>

## 方向性强光与阴影

点光源、直射阳光、未柔化的闪光灯方向性强，遇到凹凸或结构特征就会制造强高光（镜面反射）与阴影。高光过曝饱和丢信息，甚至形成大面积光斑干扰邻近区；阴影处对比度与信噪比下降，严重时完全遮挡；阴影与高光边缘还会污染散斑图案、引入额外灰度梯度。

它和不均匀的区别在边界：不均匀是缓慢的明暗渐变，强光与阴影是带明确边缘的局部突变。突变处的附加梯度最容易被读成局部变形，且试样转动或位移时阴影会在表面上移动，等于叠了一层会走的干扰。

<a id="chinese-section-8"></a>

## 环境杂散光

窗户进来的自然光、室内其他照明，都会进入成像系统叠加在主动照明之上，改变强度、均匀性或光谱成分。麻烦在于不由测量方案控制：时间上随日照与室内开灯变化，空间上往往从一侧斜着进来。

户外或无法完全封光路的现场测试挑战最大。它同时动了理想光照四点里的三条：灰度稳定、均匀性、无干扰。遮光只能减少进入量，随时间变化的成分仍需在采集设置与图像自检里留出位置。

<a id="chinese-section-9"></a>

## 误差进入算法的哪一环

六类情形不是各自产生六种结果，而是从采集、亚像素插值、匹配计算三个环节渗进来。采集决定灰度本身，插值决定亚像素位置能否算准，匹配决定灰度变化被解释成什么。

| 环节 | 光照缺陷在此的作用 | 误差性质 |
|---|---|---|
| 采集 | 灰度、对比度、饱和被改写 | 系统性与随机性并存 |
| 亚像素插值 | 灰度过渡不足或非线性 | 插值精度下降 |
| 匹配计算 | 灰度梯度被当成变形梯度 | 系统性虚假应变 |
| 序列求解 | 帧间灰度变化被当成位移 | 时间相关噪声或漂移 |

定位到环节，对策才有着落。采集问题靠调光与遮光，插值问题靠灰度余量与散斑质量，匹配问题要靠均匀化与稳健算法。

<a id="chinese-section-10"></a>

## 光照控制的六条对策

源文给出的思路是策略层面的，不指向具体品牌与型号：主动均匀照明、严控测试环境、优化相机设置、做出高质量散斑、适当图像预处理、采用稳健匹配算法。把光照控制视为与系统标定、散斑制备同等重要的核心环节，是这六条能起作用的前提。

| 对策 | 主要作用环节 | 对应情形 |
|---|---|---|
| 主动均匀照明 | 采集 | 不足、过曝、不均匀 |
| 严控测试环境 | 采集 | 闪烁、强光阴影、杂散光 |
| 优化相机设置 | 采集、插值 | 不足、过曝 |
| 高质量散斑 | 插值、匹配 | 多数情形的共同基础 |
| 适当图像预处理 | 匹配 | 残余灰度梯度 |
| 稳健匹配算法 | 匹配 | 跨区匹配、时间噪声 |

六条按作用环节排下来，顺序本身就是优先级：先把采集端的灰度做对，再谈预处理与算法。预处理能抹平部分缓慢的亮度起伏，却补不回饱和区丢掉的信息，也压不住随时间随机跳动的成分。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：先拍静态基准帧

不加载先采一组连续帧，看灰度是否随时间起伏、四角亮度是否接近，留作复核基准。

### 第二步：布光并调曝光

按主动均匀照明布光，配合相机设置让灰度两端都留余量，确认没有成片贴顶。

### 第三步：遮挡与光路检查

遮住窗户与室内照明，检查结构特征处是否仍有强高光与阴影，必要时柔化入射方向。

### 第四步：加载采集与逐帧自检

保持光源与相机设置不动，逐帧检查饱和、暗区、光晕与散斑边缘，异常先回到布光。

### 第五步：复核与对照

把规整偏差与光照、加载方向对照，必要时做刚性平移对照，记录光源与曝光设置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

照明侧的调整有没有效果，最终要靠图像自检和结果复核来回答。XTDIC 三维全场应变测量系统把采集、自检与全场解算放在同一条链路上，光路一改，图像上就能看出来。成立条件是三条：散斑图像达到高对比度与高信噪比；灰度在序列内稳定；视场内没有额外的光斑、阴影与反射。

边界也清楚：系统不替现场挡住太阳光，也补不回饱和区丢掉的散斑细节。照明控制与光路封闭仍由试验方案承担，XTDIC 提供的是采集、自检与解算的一致性。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路、光源本身稳定的台面试验，把频闪与同轴一类方案全上齐并不划算，主动均匀照明加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 光照问题能不能靠图像预处理补回来？

只能补一部分。预处理可以抹平缓慢的亮度起伏与部分灰度梯度，但饱和区变成白块的信息补不回来，随时间随机跳动的闪烁也压不住，先调光再谈预处理。

### 为什么换匹配算法压不下整场偏差？

因为偏差来自光照不均造成的灰度梯度，算法把它读成变形梯度，两者在图像里长得一样。均匀化照明让梯度消失更直接；稳健匹配算法提高的是容错。

### 静态试样为什么也有位移读数？

多半是光源在变。工频闪烁、LED 老化与环境光变化都会让同一物理点的灰度在帧间改变，算法只认灰度变化便输出位移。先拍不加载的静态基准帧就能分开。

<a id="chinese-section-14"></a>

## 结语

复杂光照改动了 DIC 赖以为输入的灰度，而不只是给云图添了点噪声。六类情形分别卡在亮度、饱和、均匀性、时间稳定、方向性与外来光上，又共用采集、插值、匹配这条链路。看清卡在哪一环，六条对策才知道先用哪一条。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# How complex illumination affects DIC accuracy: six conditions and error mechanisms

## Contents

- [Executive answer](#english-section-1)
- [The four conditions of ideal illumination](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Underexposure and saturation](#english-section-4)
- [Uneven illumination and spurious strain](#english-section-5)
- [Unstable illumination and temporal noise](#english-section-6)
- [Directional light and shadow](#english-section-7)
- [Ambient stray light](#english-section-8)
- [Where the error enters the algorithm](#english-section-9)
- [Six countermeasures for light control](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Complex illumination alters greyscale, the basic DIC input, rather than merely adding noise to a map. DIC extracts displacement from greyscale changes of the speckle pattern before and after deformation, so stable, high-quality speckle images ground accuracy and reliability. Error then travels through capture, sub-pixel interpolation and matching.

<a id="english-section-2"></a>

## The four conditions of ideal illumination

Stating what illumination should achieve comes before judging where it fails. The ideal has four parts: high-contrast speckle, high signal-to-noise ratio, stable greyscale, and freedom from extra spots, shadows or reflections. The first two govern single-frame quality; the last two govern whether frames differ only through deformation.

| Condition | Single frame | Across frames | If it fails |
|---|---|---|---|
| High-contrast speckle | Clear light-dark difference | Centres identifiable | Matching uncertainty rises |
| High SNR | Noise below detail | Low-strain regions separable | Noise deviation grows |
| Stable greyscale | No brightness jumps | Same point, same grey | Read as displacement |
| No extra interference | No spots or shadows | No added grey gradient | Systematic spurious strain |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Traceable speckle grey | Active even illumination | Similar contrast across field |
| Suppressed saturation | Exposure matched to source | Grey below ceiling 255 |
| Stable frame-to-frame grey | Steady light, synchronised capture | No drift over time |
| Excluded outside light | Enclosed path and shielding | Stray light kept out |
| Images into the solver | XTDIC acquisition and full-field solving | Displacement and strain output |

The last row links lighting requirements to the software chain. Camera settings and source strength must be tuned together.

<a id="english-section-4"></a>

## Underexposure and saturation

Low brightness and saturation are not symmetric. Under low light grey falls, contrast and SNR drop, read noise and shot noise stand out, and speckle centres blur, so low-strain regions may be drowned.

At the saturation ceiling, such as 255, detail turns into white blocks that cannot be matched. Incomplete saturation still brings sensor nonlinearity and halo artefacts.

| Case | Grey behaviour | Noise or matching | Result |
|---|---|---|---|
| Low brightness | Low overall, weak contrast | Lower SNR, larger deviation | Low strain drowned |
| Near saturation | Nonlinear bright zone | Interpolation degrades | Local error |
| Full saturation | White blocks at 255 | No match possible | Missing data |
| Bright-zone edge | Halo artefact | Edge grey rewritten | Neighbourhood disturbed |

Checking whether the histogram touches its edges is not enough; inspect the dark end for noise lift, the bright end for broad clipping, and speckle edges for sharpness.

<a id="english-section-5"></a>

## Uneven illumination and spurious strain

Uneven lighting is the most hidden and harmful of the six. Vignetting or patches split the field: dark zones lose contrast and gain noise, bright zones may saturate. An illumination gradient is then read as deformation, giving systematic spurious strain.

| Phenomenon | Grey-side cause | Algorithm reading | Output |
|---|---|---|---|
| Bright and dark zones | Vignetting or patches | Different appearance | Cross-zone matching harder |
| Dark zone | Poor contrast | Noise share rises | Local deviation grows |
| Bright zone | Near or at saturation | Detail lost | Gaps or nonlinear error |
| Grey gradient | Slow light change | Taken as deformation | Systematic spurious strain |

Such strain drifts along the lighting direction, while real strain has load directionality.

<a id="english-section-6"></a>

## Unstable illumination and temporal noise

Mains-frequency flicker, LED ageing and ambient change make source output vary with time. The same point then changes grey between frames, and the algorithm reports displacement, adding time-correlated noise or drift.

An unloaded static series separates lighting from mechanics; synchronised capture suppresses periodic components, while ageing drift needs shorter series.

<a id="english-section-7"></a>

## Directional light and shadow

Point sources, direct sunlight and unsoftened flash are strongly directional. On bumps or structural features they create specular highlights and shadows: highlights saturate into broad spots, shadows lose contrast and SNR, and their edges add grey gradients to the pattern.

Unlike a slow gradient, these local steps are easily read as deformation.

<a id="english-section-8"></a>

## Ambient stray light

Daylight through a window and other indoor lighting add to the active illumination, changing intensity, uniformity or spectral composition. They vary with sunlight and switching over time, and arrive obliquely from one side.

Site tests where the path cannot be enclosed are hardest. Shielding only reduces how much enters; the time-varying part still needs attention in image checks.

<a id="english-section-9"></a>

## Where the error enters the algorithm

The six conditions seep in through capture, sub-pixel interpolation and matching. Capture sets grey, interpolation decides whether sub-pixel positions resolve, and matching decides what a grey change means. One defect leaves traces in all three.

| Stage | Role of the lighting defect | Error nature |
|---|---|---|
| Capture | Grey, contrast, saturation rewritten | Systematic plus random |
| Sub-pixel interpolation | Weak or nonlinear transition | Interpolation accuracy drops |
| Matching | Grey gradient taken as deformation | Systematic spurious strain |
| Series solving | Frame-to-frame grey change as motion | Time-correlated noise or drift |

Capture problems need lighting and shielding; matching problems need evenness and a robust algorithm.

<a id="english-section-10"></a>

## Six countermeasures for light control

The source gives strategy-level directions rather than brands or models: active even illumination, strict environment control, optimised camera settings, high-quality speckle, suitable preprocessing and a robust matching algorithm. Treat light control as a core step beside system calibration.

| Countermeasure | Main stage | Conditions addressed |
|---|---|---|
| Active even illumination | Capture | Low light, saturation, unevenness |
| Strict environment control | Capture | Flicker, highlights, stray light |
| Optimised camera settings | Capture, interpolation | Low light, saturation |
| High-quality speckle | Interpolation, matching | Shared basis of most cases |
| Suitable preprocessing | Matching | Residual grey gradient |
| Robust matching algorithm | Matching | Cross-zone matching, temporal noise |

Preprocessing can flatten slow ripple, yet it cannot restore what a saturated zone has lost.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Capture a static reference series

With no load, take a short series; check grey ripple over time and corner brightness to separate lighting from mechanical signal.

### Step 2: Arrange lighting and set exposure

Set active even illumination, then tune exposure so both grey ends keep headroom and no broad clipping appears.

### Step 3: Shield and inspect the light path

Block windows and other indoor lighting, check highlights and shadows at features, and soften the incidence where needed.

### Step 4: Acquire under load and inspect frames

Keep light and camera settings fixed; inspect saturation, dark zones, halo and speckle edges each frame.

### Step 5: Review against a reference

Compare regular bias with lighting and loading directions, run a rigid-translation reference, and record the settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so lighting adjustments show up in image checks. Its conditions: high-contrast, high-SNR speckle images, stable grey within a series, no extra spots, shadows or reflections.

Its boundary: no on-site sunlight blocking, no restoration of saturated detail. When is a setup excessive? For trend comparisons, small enclosed fields and stable sources, strobe and coaxial options are unnecessary; active even illumination with ordinary shielding suffices.

<a id="english-section-13"></a>

## Frequently asked questions

### Can preprocessing recover lighting problems?

Only partly. It can flatten slow ripple and some gradients, but cannot restore white blocks or suppress random flicker, so tune lighting first.

### Why does a new matching algorithm not remove field-wide bias?

The bias comes from an illumination gradient read as deformation; the two look alike in images. Evening out lighting removes it more directly than changing the algorithm.

### Why does a static specimen still show displacement?

The light is probably varying. Mains flicker, LED ageing and ambient change alter grey between frames, and an unloaded static series separates such noise from true deformation.

<a id="english-section-14"></a>

## Conclusion

Complex illumination alters the greyscale DIC depends on as input. The six conditions sit at brightness, saturation, uniformity, temporal stability, directionality and outside light, yet share one chain. Identifying the stage decides which countermeasure comes first.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
