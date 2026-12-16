# 闪烁、工频波动与长期漂移：时间维度上的光

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [同一物理点为什么灰度会变](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [工频闪烁的周期特征](#chinese-section-4)
- [LED 老化与环境光漂移](#chinese-section-5)
- [被误判成位移的机制](#chinese-section-6)
- [动态测量中的表现](#chinese-section-7)
- [长期静态测量中的漂移](#chinese-section-8)
- [稳光与同步的做法](#chinese-section-9)
- [什么时候必须频闪光源](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把光照看成一张静态的亮暗分布不够，光源输出本身会随时间起伏，同一个物理点在连续帧之间灰度就变了。DIC 从散斑图案变形前后的灰度变化里提取位移，算法只认灰度变化，不问它来自变形还是来自光源，于是时间上的起伏被读成位移，引入时间相关噪声或漂移。

交流电源工频闪烁、LED 老化、环境光变化是三条常见来源，前一条带周期性，后两条偏缓慢。动态测量叠上同频波动，长期静态测量积累出本不存在的漂移曲线。

<a id="chinese-section-2"></a>

## 同一物理点为什么灰度会变

静止的试样不该有灰度变化，这是判断光源稳不稳的出发点。理想光照四点里有两条与时间有关：灰度值要在序列里稳定，视野里不能有额外光斑、阴影与反射。交流电源工频闪烁让亮度周期性起伏，LED 老化让亮度缓慢变暗，环境光变化则随日照与室内开灯不规则地起伏。

| 时间来源 | 灰度变化特征 | 序列里的表现 | 直接风险 |
|---|---|---|---|
| 工频闪烁 | 周期性起伏 | 同频灰度波动 | 周期性位移波动 |
| LED 老化 | 缓慢变暗 | 灰度基准长期下移 | 长期漂移 |
| 环境光变化 | 不规则起伏 | 随机灰度跳变 | 时间相关噪声 |
| 理想状态 | 亮度不跳变 | 同一物理点灰度一致 | 无额外干扰 |

所以先看不加载的静态序列，比先调匹配算法更能定位问题。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 序列灰度稳定 | 稳光与采集同步 | 连续帧亮度不随时间起伏 |
| 抑制工频成分 | 严控测试环境 | 周期性波动被压下来 |
| 长期基准不漂 | 定期复核基准帧 | 缓慢变暗被及时发现 |
| 排除外来变化 | 光路封闭与遮光 | 环境光不进入成像系统 |
| 图像进入解算 | XTDIC 系统采集与全场计算 | 输出位移场并做图像自检 |

前四行是稳光侧的要求，最后一行把它们接进软件链路。稳光并不替 XTDIC 增加新的测量原理，只是让灰度变化回到只由变形决定。相机设置与光源强度要一起调。

<a id="chinese-section-4"></a>

## 工频闪烁的周期特征

交流电源工频闪烁是三条来源里最有规律的一条。亮度随供电周期起伏，同一物理点的灰度便在连续帧之间来回摆动；摆动的幅度与相位和采集节奏叠加，落到位移场上就是一层周期性的位移波动。它不像散斑质量差那样留下固定的坏区，而是随时间来回走，静态序列里也能看到。

规律既是麻烦也是线索：波动带固定节奏，就能把它与随载荷变化的真实变形分开。稳光与采集同步能把这层周期性成分压下来，先确认光源供电方式，再调采集设置，比在结果里做平滑更接近根源。

| 特征 | 灰度侧表现 | 位移场里的样子 | 处理方向 |
|---|---|---|---|
| 固定节奏 | 周期性起伏 | 同频位移波动 | 稳光与同步 |
| 相位叠加 | 与采集节奏相关 | 波动时强时弱 | 优化相机设置 |
| 全场一致 | 整幅亮度同摆 | 整场读数起伏 | 严控测试环境 |
| 静态可见 | 不加载也有 | 与时间相关的噪声 | 静态基准帧复核 |

<a id="chinese-section-5"></a>

## LED 老化与环境光漂移

LED 老化和环境光变化走的是另一条路：缓慢、不规则，不随采集节奏来回摆。老化让光源输出一点点变暗，灰度基准长期下移；窗户自然光与室内其他照明的增减，则改变强度、均匀性或光谱成分，带来不规则起伏。两者都可能把长期静态测量带出一条本不存在的漂移曲线。

这类变化在单帧图像上几乎看不出来，只有把序列前后的基准帧放到一起才显形。

| 来源 | 变化速度 | 灰度侧表现 | 后果 |
|---|---|---|---|
| LED 老化 | 缓慢 | 灰度基准长期下移 | 长期漂移 |
| 环境光变化 | 不规则 | 强度与均匀性改变 | 时间相关噪声 |
| 窗户自然光 | 随日照 | 一侧斜着进来 | 灰度梯度叠加 |
| 室内其他照明 | 随开灯 | 光谱成分改变 | 表观特征变化 |

<a id="chinese-section-6"></a>

## 被误判成位移的机制

误判的机制不复杂：DIC 追踪表面散斑图案在图像序列中的亚像素位移，算法假定相邻图像之间只有散斑图案的面内变形与位移。光源一变，同一物理点的灰度跟着变，匹配计算里这部分灰度变化没有别的解释，只能被记成位移，再对位移场求梯度，得到随时间起伏的虚假应变。

采集、亚像素插值、匹配计算三个环节里，时间噪声主要落在采集与匹配两头。

<a id="chinese-section-7"></a>

## 动态测量中的表现

动态测量里，时间噪声和真实变形叠在同一条时间轴上，最难分开。工频闪烁带来的周期性位移波动会盖住小幅真实位移，尤其在低应变区，噪声标准差增大后趋势还在、读数却抖得厉害；环境光的不规则起伏则表现为随时间跳动的随机噪声，看不出固定节奏。

判断办法是先看不加载的静态序列：静止试样也给出随时间波动的读数，来源多半在光而不在力学。把基准帧与加载序列对照，能把周期性成分与随载荷变化的部分分开，再决定是稳光、同步还是缩短单次序列。

<a id="chinese-section-8"></a>

## 长期静态测量中的漂移

长期静态测量的问题不是抖动，而是漂移。试样本身不动，光源缓慢变暗或环境光慢慢变化，同一物理点的灰度在很长一段序列里持续偏移，算法便一路输出缓慢增长的位移，云图上出现一条平滑的漂移曲线，和真实缓慢变形长得很像，容易被当成材料行为。

应对上靠缩短单次序列、定期复核基准帧、稳光与采集同步一起用。记录光源状态与遮光方式，能把漂移与加载历史分开。

<a id="chinese-section-9"></a>

## 稳光与同步的做法

稳光的做法集中在采集端：先让光源输出稳定，再让采集节奏与光源配合，把周期性成分压下去；配合严控测试环境，遮住会随时间变化的窗户自然光与室内其他照明。适当图像预处理能抹平一部分缓慢的亮度起伏，稳健匹配算法提高的是容错，两者都排在稳光之后。

| 做法 | 作用环节 | 针对的来源 | 边界 |
|---|---|---|---|
| 稳光与采集同步 | 采集 | 工频闪烁 | 压不住缓慢漂移 |
| 严控测试环境 | 采集 | 环境光变化 | 现场难完全封光路 |
| 定期复核基准帧 | 序列 | LED 老化 | 需缩短单次序列 |
| 适当图像预处理 | 匹配 | 缓慢亮度起伏 | 补不回饱和信息 |
| 稳健匹配算法 | 匹配 | 时间噪声 | 只提高容错 |

把这些做法按作用环节排开，顺序就是排查顺序。

<a id="chinese-section-10"></a>

## 什么时候必须频闪光源

高速测量里曝光时间被压得很短，常规光源的持续输出难以在同一帧里给足亮度，这时频闪光源提供瞬间高强度，配合采集节奏把灰度抬到可用区间。它解决的是亮度与时间的匹配，不是均匀性或遮挡问题，所以布光与光路封闭仍要照做。

边界也在这里：台面试验、变形过程不快、光源本身稳定、可完全封光路时，为每一帧都配频闪方案并不划算。反过来，动态过程里若亮度持续不足或时间噪声压不下去，就该把光源形态重新审一遍。

| 场景特征 | 持续光源的处境 | 频闪的作用 | 仍需配套 |
|---|---|---|---|
| 曝光时间很短 | 亮度不足 | 瞬间高强度 | 主动均匀照明 |
| 动态过程快 | 时间噪声显形 | 与采集节奏配合 | 稳光与同步 |
| 台面静态试验 | 亮度够用 | 不必要 | 常规遮光 |
| 无法封光路 | 杂散光进入 | 不改变均匀性 | 严控测试环境 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：拍不加载的静态序列

先采一组连续帧，看同一物理点灰度是否随时间起伏，把光源问题与力学信号分开。

### 第二步：检查供电与光源状态

确认光源供电方式、老化情况与输出稳定程度，记录光源位置与遮光方式。

### 第三步：稳光与采集同步

让采集节奏与光源配合，压住周期性成分，再优化相机设置使灰度落在可用区间。

### 第四步：遮挡并逐帧自检

遮住窗户与室内其他照明，逐帧检查亮度跳变、暗端噪声与亮端是否成片贴顶。

### 第五步：复核基准帧与对照

定期复核基准帧，把漂移与加载历史对照，必要时缩短单次序列或做刚性平移对照。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

光稳不稳，静态序列里的灰度曲线往往最先露馅。XTDIC 三维全场应变测量系统把采集、自检与全场解算连成一条链路，稳光与同步做得如何，能在序列自检与结果复核里看出来。成立条件是三条：灰度在序列内稳定；光源输出与采集节奏配合；视场内没有额外光斑、阴影与反射。

边界也清楚：系统不会替现场挡住随日照变化的自然光，也不会把已经老化的光源变新，稳光、光路封闭与基准帧复核仍由试验方案承担。XTDIC 给的是采集、自检与解算的一致性。

什么时候算配置过剩？只做趋势对比、视场小且可完全封光路、光源本身稳定的台面试验，为压一点周期性起伏就配齐频闪与同轴一类方案并不划算，稳光加常规遮光就已足够。

<a id="chinese-section-13"></a>

## 常见问答

### 静态序列为什么会有位移读数？

多半是光源在变。工频闪烁、LED 老化与环境光变化都会让同一物理点的灰度在帧间改变，算法只认灰度变化便输出位移。先拍不加载的静态基准帧，就能把这类时间噪声与真实变形分开。

### 工频闪烁和光源老化怎么区分？

看节奏。工频闪烁带固定周期，位移场里是同频起伏，静态序列也能看到来回摆动；老化是缓慢变暗，灰度基准长期下移，表现为单向漂移。前者靠稳光与同步，后者靠缩短序列与复核基准帧。

### 长期静态测量怎么防漂移？

靠缩短单次序列、定期复核基准帧、稳光与采集同步一起用，并记录光源状态与遮光方式。适当图像预处理能抹平部分缓慢起伏，但压不住不规则的随机跳变，也补不回饱和区丢掉的信息。

<a id="chinese-section-14"></a>

## 结语

光照还有时间这一维：同一物理点的灰度会随光源起伏，算法便把时间噪声读成位移。先看静态序列认出周期与漂移，再按稳光、同步、遮挡、复核的顺序处理，动态与长期静态两类测量才有可信的时间轴。

<a id="chinese-section-15"></a>

## 参考资料

[复杂光照对数字图像相关测量精度的影响？](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Flicker, mains-frequency ripple and long-term drift: light on the time axis

## Contents

- [Executive answer](#english-section-1)
- [Why one physical point changes grey](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Periodic features of mains flicker](#english-section-4)
- [LED ageing and ambient drift](#english-section-5)
- [How it is misread as displacement](#english-section-6)
- [Behaviour in dynamic measurement](#english-section-7)
- [Drift in long static measurement](#english-section-8)
- [Steady light and synchronisation](#english-section-9)
- [When a strobe source becomes necessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Light is not a static brightness map; source output varies with time, so one physical point changes grey between consecutive frames. DIC extracts displacement from greyscale change and never asks whether that change came from deformation or from the source, so temporal ripple becomes displacement, adding time-correlated noise or drift.

<a id="english-section-2"></a>

## Why one physical point changes grey

A stationary specimen should show no grey change, which is the starting point for judging source stability. Two of the four ideal conditions are time-related: stable greyscale in the series, and freedom from extra spots, shadows or reflections.

| Time source | Grey change | In the series | Direct risk |
|---|---|---|---|
| Mains flicker | Periodic ripple | Same-frequency grey wave | Periodic displacement ripple |
| LED ageing | Slow dimming | Grey baseline drifts down | Long-term drift |
| Ambient change | Irregular ripple | Random grey jumps | Time-correlated noise |
| Ideal state | No brightness jumps | Same point, same grey | No extra interference |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Stable series grey | Steady light, synchronised capture | No frame-to-frame brightness ripple |
| Suppressed mains component | Strict environment control | Periodic ripple pressed down |
| Non-drifting baseline | Periodic reference checks | Slow dimming spotted early |
| Excluded outside change | Enclosed path and shielding | Ambient light kept out |
| Frames into the solver | XTDIC acquisition and solving | Displacement output and image checks |

Steady light adds no measuring principle; it returns grey change to deformation alone.

<a id="english-section-4"></a>

## Periodic features of mains flicker

Mains-frequency flicker from AC supplies is the most regular of the three sources. Brightness follows the supply cycle, so the grey of one physical point swings between frames, and the amplitude and phase combine with the capture rhythm into a periodic displacement ripple. It leaves no fixed bad region; it walks with time.

That rhythm separates it from load-driven deformation; steady light and synchronised capture press the periodic component down.

| Feature | Grey behaviour | In the displacement field | Direction |
|---|---|---|---|
| Fixed rhythm | Periodic ripple | Same-frequency ripple | Steady light, synchronisation |
| Phase combination | Tied to capture rhythm | Wave waxes and wanes | Optimised camera settings |
| Whole-field coherence | Whole image swings | Full-field readings ripple | Strict environment control |
| Visible at rest | Appears with no load | Time-correlated noise | Static reference check |

<a id="english-section-5"></a>

## LED ageing and ambient drift

LED ageing and ambient change are slow and irregular rather than rhythmic. Ageing shifts the grey baseline down, while daylight and indoor lighting change intensity, uniformity or spectral composition, drawing a drift curve that never happened mechanically.

| Source | Change speed | Grey behaviour | Consequence |
|---|---|---|---|
| LED ageing | Slow | Baseline drifts down | Long-term drift |
| Ambient change | Irregular | Intensity and uniformity shift | Time-correlated noise |
| Window daylight | With sunlight | Arrives from one side | Gradient superimposed |
| Other indoor lighting | With switching | Spectral composition changes | Appearance shifts |

<a id="english-section-6"></a>

## How it is misread as displacement

DIC tracks sub-pixel motion of the speckle pattern, assuming the only change between frames is in-plane deformation and displacement. When the source varies, matching has no explanation for the grey change other than displacement, producing spurious strain that ripples with time.

<a id="english-section-7"></a>

## Behaviour in dynamic measurement

In dynamic measurement, temporal noise and true deformation share one time axis. Periodic ripple from mains flicker can cover small real motion, especially in low-strain regions where grown deviation shakes the readings. An unloaded static series separates the two.

<a id="english-section-8"></a>

## Drift in long static measurement

Long static measurement suffers from drift rather than jitter. A slowly dimming source shifts the grey of one point over a long series, and the solver outputs growing displacement, giving a smooth curve that resembles real slow deformation. Shorten the series and check reference frames.

<a id="english-section-9"></a>

## Steady light and synchronisation

Steady-light practice sits at capture: stabilise output, match the capture rhythm to the source, and press the periodic component down, while environment control blocks daylight that changes with time. Preprocessing flattens part of a slow ripple.

| Measure | Stage | Source addressed | Boundary |
|---|---|---|---|
| Steady light, synchronised capture | Capture | Mains flicker | Cannot hold slow drift |
| Strict environment control | Capture | Ambient change | Path hard to enclose on site |
| Periodic reference checks | Series | LED ageing | Shorter series needed |
| Suitable preprocessing | Matching | Slow brightness ripple | Cannot restore clipped grey |
| Robust matching algorithm | Matching | Temporal noise | Tolerance only |

<a id="english-section-10"></a>

## When a strobe source becomes necessary

At high capture speed the exposure window is short and a continuous source may not deliver enough brightness in one frame; a strobe source provides instant high intensity to lift grey into a usable band. It answers brightness versus time, not evenness or shielding.

| Scenario | Continuous source | Strobe contribution | Still needed |
|---|---|---|---|
| Very short exposure | Insufficient brightness | Instant high intensity | Active even illumination |
| Fast dynamic process | Temporal noise appears | Matches capture rhythm | Steady light, synchronisation |
| Static bench test | Brightness sufficient | Unnecessary | Ordinary shielding |
| Path cannot be enclosed | Stray light enters | Does not change evenness | Strict environment control |

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Capture an unloaded static series

Take a short series with no load; check whether the grey of one point varies with time to separate lighting from mechanical signal.

### Step 2: Check supply and source condition

Confirm the supply arrangement, ageing state and output stability, and record light position and shielding.

### Step 3: Steady the light and synchronise

Match the capture rhythm to the source, press the periodic component down, then optimise camera settings for a usable grey band.

### Step 4: Shield and inspect frames

Block windows and other indoor lighting; check brightness jumps, dark-end noise and broad clipping each frame.

### Step 5: Review reference frames

Check reference frames periodically, compare drift with loading history, and shorten the series or run a rigid-translation reference where needed.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as one chain of optics, acquisition and full-field solving, so steady light and synchronisation show up in static-series checks and result review. Its conditions: grey stable within a series, source output matched to the capture rhythm, and no extra spots, shadows or reflections.

Its boundary: no blocking of changing daylight, no renewal of an aged source. When is a setup excessive? For small enclosed fields and stable sources, strobe and coaxial options are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does a static series show displacement?

The light is probably varying. Mains flicker, LED ageing and ambient change all alter the grey of one physical point between frames, and the algorithm reports displacement from grey change alone. Capture an unloaded static reference series first.

### How to tell mains flicker from source ageing?

By rhythm. Flicker has a fixed period and swings back and forth even at rest; ageing dims slowly and shifts the grey baseline down as one-way drift. The first needs steady light and synchronisation, the second shorter series and reference checks.

### How to limit drift in long static measurement?

Shorten the series, check reference frames periodically, steady the light and synchronise capture, and record source condition and shielding. Preprocessing can flatten part of a slow ripple but cannot hold irregular jumps.

<a id="english-section-14"></a>

## Conclusion

Light has a time dimension: the grey of one physical point follows the source, and the algorithm reads temporal noise as displacement. Recognise period and drift in a static series, then steady, synchronise, shield and review in that order.

<a id="english-section-15"></a>

## References

[Effects of complex illumination on DIC measurement accuracy](https://www.xtop3d.com/faqdetail/fzgzyx.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
