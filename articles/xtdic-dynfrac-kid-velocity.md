# 动态应力强度因子与裂纹扩展速度：从每帧尖端位置到断裂参量

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 每帧给出尖端位置，连起来是裂纹长度-时间曲线，微分得到扩展速度；把尖端位移场代入动态断裂力学公式，得到 KId 曲线。这篇讲这两条数据链怎么接、人工标记差在哪，以及装甲钢案例里 KId 为什么低 12%。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两个参量，两条数据链](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [从尖端位移场到 KId 曲线](#chinese-section-4)
- [裂纹长度-时间曲线怎么来](#chinese-section-5)
- [微分求速度：帧间追踪与噪声](#chinese-section-6)
- [人工标记的误差账](#chinese-section-7)
- [案例：装甲钢 KId 低 12%](#chinese-section-8)
- [速度曲线能读出什么](#chinese-section-9)
- [参量提取的前提与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

动态断裂要回答两个定量问题：材料在冲击下还能不能扛住，看动态应力强度因子 KId；裂纹跑得多快，看扩展速度。KId 由每一帧的裂纹尖端位移场结合动态断裂力学公式算出，是一条随时间变化的曲线，而不是一个数；扩展速度由逐帧追踪的尖端位置得到长度-时间曲线，再对时间微分。传统做法是在高速照片上人工标记尖端，效率低、误差大；用应变片测载荷-位移曲线按公式算 KId，又带着平面应变的假设，动态下未必成立。案例中 DIC 算出的 KId 比传统方法低 12%。

<a id="chinese-section-2"></a>

## 两个参量，两条数据链

两个量各自吃什么数据，先分清楚。KId 吃空间信息：尖端附近的位移场配合动态断裂力学公式逐帧算出。扩展速度吃位置信息：每帧尖端坐标串成裂纹长度随时间的变化，再微分。前者要求尖端附近测点够密，后者要求帧与帧之间的尖端能稳定认出来。两条链互相牵制：尖端位置飘了，长度曲线不光滑，微分出的速度全是毛刺；位移场算不稳，KId 曲线跟着抖。

| 参量 | 需要的数据 | 输出 | 主要难点 |
|---|---|---|---|
| KId | 每帧尖端位移场加动态公式 | 随时间变化的曲线 | 平面应变假设、位移场精度 |
| 扩展速度 | 每帧尖端位置 | 长度-时间曲线微分 | 尖端识别、帧间追踪 |
| 载荷-位移曲线 | 应变片或载荷传感器 | 传统公式算 KId | 单点测量、假设未必成立 |
| 高速照片 | 裂纹宏观形态 | 人工读长度 | 效率低、误差大 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 尖端逐帧定位 | 五万帧每秒以上，512×512 | 每帧尖端坐标 |
| 尖端位移场 | 全场解算配自适应子区 | 位移场与应变云图 |
| KId 曲线 | 位移场代入动态公式 | 随时间变化的 KId |
| 扩展速度 | 长度-时间曲线微分 | 速度随时间变化 |
| 过程完整 | 预触发循环记录 | 起裂前后帧序列 |

最容易忽略的是时间基准：帧率再高，载荷、位移和图像不在一条时间轴上，KId 曲线对应的时刻就是错的。另一个关键是尖端占的像素，视场稍大，尖端邻域的位移场就粗糙，KId 的抖动容易被误读成物理振荡。

<a id="chinese-section-4"></a>

## 从尖端位移场到 KId 曲线

KId 不是直接从照片上量出来的，要经过位移场这一步。每一帧解算出尖端附近的位移场，取尖端前方和两侧的位移分布，代入动态断裂力学公式，得到该帧的 KId；逐帧算下去就是一条曲线。

| 步骤 | 输入 | 输出 |
|---|---|---|
| 逐帧解算 | 高速散斑图像 | 尖端位移场 |
| 取尖端邻域 | 位移场 | 位移分布 |
| 代入动态公式 | 位移分布与时间 | 单帧 KId |
| 串成曲线 | 各帧 KId | KId-时间曲线 |
| 交叉核对 | 仿真与传统方法 | 偏差与不确定度 |

曲线比单值有用：冲击载荷下应力波来回反射，KId 随时间起伏，只看峰值或终值容易误判。传统方法用应变片测载荷-位移曲线按公式反推，带着平面应变假设；动态下该假设可能不成立，算出的 KId 可能偏高。

<a id="chinese-section-5"></a>

## 裂纹长度-时间曲线怎么来

长度-时间曲线看着简单，难在每帧都要认对尖端。裂纹识别逐帧给出尖端位置，按时间戳排开就是长度随时间的变化；要拿去微分，前提是位置连续、不跳点。

| 环节 | 做法 | 注意 |
|---|---|---|
| 尖端识别 | 逐帧自动检测 | 裂纹面附近散斑要连续 |
| 位置输出 | 每帧尖端坐标 | 像素当量换算成毫米 |
| 序列拼装 | 按时间戳排列 | 掉帧会让曲线断档 |
| 曲线检查 | 看有无跳点与平台 | 异常帧单独回看 |

裂纹路径曲折、分叉，或散斑在裂纹面附近失效，都会让某一帧的尖端突然偏出去。可用的曲线要剔除异常帧或轻度平滑，但平滑不能抹掉真实加速段，否则速度只是一条被磨圆的线。

<a id="chinese-section-6"></a>

## 微分求速度：帧间追踪与噪声

速度是长度的导数，误差也会被微分放大。相邻两帧的尖端位置差除以帧间隔，就是这段的平均速度；帧间隔越短，能分辨的速度突变越细。代价是每帧差一点，长度曲线看着平滑，微分后速度出现锯齿。

| 做法 | 怎么算 | 优点 | 代价 |
|---|---|---|---|
| 相邻帧差分 | 位置差除以帧间隔 | 时间分辨高 | 噪声放大明显 |
| 多点拟合斜率 | 一小段窗口拟合 | 曲线平滑 | 抹平速度突变 |
| 跳点剔除 | 先删异常帧再微分 | 去掉毛刺 | 可能删掉真实加速 |
| 人工读点后微分 | 高速照片逐个标点 | 不依赖算法 | 慢、误差大 |

帧间追踪的关键是「同一根裂纹、同一个尖端」：固定追踪起点，检查每帧识别点是否落在同一条路径上。图像模糊或裂纹面张开时，识别点可能跳到裂纹唇边，长度曲线出现台阶；遇到台阶先回看原始帧，别急用滤波压掉。

<a id="chinese-section-7"></a>

## 人工标记的误差账

传统方法要在高速照片上人工标出每帧的尖端，误差是叠加的。序列动辄数万帧，逐帧标记慢，标点带主观性：尖端在模糊边缘、分叉或被塑性区遮挡时，不同人标的位置能差出若干像素。

| 误差来源 | 表现 | 影响 |
|---|---|---|
| 主观判读 | 不同人标点不同 | 结果不可重复 |
| 边缘模糊 | 尖端位置漂移 | 长度曲线抖动 |
| 抽帧标记 | 帧间隔变大 | 短时速度被平均 |
| 路径曲折 | 人工跟丢 | 曲线断档 |
| 缺乏留痕 | 回溯找不到判读依据 | 结果难复核 |

位置误差进入长度曲线，再被微分放大成速度误差；隔几帧标一次，帧间隔变大，短时速度起伏被平均掉。人工标记还难复核，换个人曲线又不一样。自动追踪让这件事可重复，前提是散斑和图像撑得住，识别参数留痕可查。

<a id="chinese-section-8"></a>

## 案例：装甲钢 KId 低 12%

| 项目 | 内容 |
|---|---|
| 对象 | 高硬度装甲钢，三点弯曲试样 |
| 加载 | 落锤冲击 |
| 采集 | 五万帧每秒，512×512 像素 |
| 传统方法 | 应变片测载荷-位移，按公式算 KId，假设平面应变 |
| DIC 结果 | KId 比传统方法低 12%，更符合实际断裂行为 |

传统方法用应变片测载荷-位移曲线按公式计算 KId，前提是尖端处于平面应变状态，动态下未必成立。DIC 直接测尖端位移场，发现冲击瞬间出现明显应变振荡：几十微秒内先急剧上升、下降、再上升，与应力波在试样内部反射有关。由 DIC 数据算出的 KId 比传统方法低 12%，更符合实际断裂行为，数据被用于优化装甲钢的热处理工艺。

<a id="chinese-section-9"></a>

## 速度曲线能读出什么

| 阶段 | 曲线特征 | 含义 |
|---|---|---|
| 起裂 | 长度从零起跳 | 裂纹开始扩展的时刻 |
| 加速段 | 速度斜率高 | 驱动能量大于耗散 |
| 近稳态 | 速度出现平台 | 扩展相对稳定 |
| 减速与止裂 | 速度下降至零 | 进入低应力区或遇增韧层 |
| 波动 | 速度起伏 | 与应力波、试样振动有关 |

起裂点看长度曲线哪一帧离开零，加速段看速度曲线斜率，平台段对应相对稳定的扩展，速度回落到零提示止裂。动态加载下速度不一定单调增加，应力波反射会让它起伏。判断都靠逐帧位置可靠；帧间隔内速度变化剧烈时，曲线只能给区间平均。

<a id="chinese-section-10"></a>

## 参量提取的前提与边界

前提：尖端散斑在高速下可追踪、图像不拖影；帧同步和载荷时间戳对齐；视场与像素能把尖端位移场算稳，像素太少误差直接传进 KId；动态公式里的平面应变等假设在冲击下是否成立要单独讨论。DIC 测的是表面位移，尖端内部状态读不到。需求上也有边界：只要一个 KId 单值或最终裂纹长度时，逐帧曲线和速度微分就属多余，人工读点或按公式算一次更省事。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确要 KId 曲线还是速度曲线

先定目标参量，再决定帧率、视场和是否需要逐帧尖端追踪。

### 2. 按尖端尺度定视场与帧率

让尖端邻域占够像素，帧率按裂纹速率与观测尺度反推。

### 3. 制散斑、布光并完成标定

在裂纹路径附近做连续散斑，配高功率 LED 与微秒级曝光，完成标定。

### 4. 冲击采集并核对时间戳

启用触发与循环记录，冲击后核对载荷、位移与图像的时间戳对齐。

### 5. 逐帧解算与微分

解算位移场与 KId 曲线，输出尖端坐标、长度-时间曲线并微分求速度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这类试验里给的是两条能互相校验的数据链：逐帧位移场经动态断裂力学公式变成 KId 曲线，逐帧尖端位置经长度-时间曲线微分变成速度曲线。系统以五万帧每秒以上、512×512 像素级别的采集配合预触发记录，解算尖端位移场，用自适应子区让尖端附近点够密，输出曲线而不是孤立单值。成立条件：散斑在高速下可追踪，载荷与图像时间对齐，视场与像素撑得起尖端位移场。

边界也要说清：KId 由位移场代入动态公式得到，平面应变等假设不成立时曲线只能作对照；速度由长度曲线微分而来，尖端识别不稳或帧间隔过大时，瞬时速度没有意义。若只要一个 KId 单值或最终裂纹长度，全套逐帧追踪与微分属于配置过剩，用应变片载荷-位移曲线或人工读点更不划算。

<a id="chinese-section-13"></a>

## 常见问答

### KId 为什么给曲线而不是一个数？

应力波反射会让 KId 随时间起伏，单值只能代表某一时刻或某种平均。曲线能看出峰值、回落与再上升，也便于和仿真对照。

### 裂纹长度曲线有跳点，还能微分吗？

不能直接微。先回看跳点的原始帧，确认是识别点跳到裂纹唇边还是真实分叉；剔除或修正后再微分，并在报告里写明处理方式。

### 五万帧够不够测扩展速度？

看裂纹速率和观测尺度。五万帧每秒能分辨几十微秒级的过程，案例中用来记录应变振荡；速率更高或观测范围更大时，要重新核算帧间隔是否够细。

<a id="chinese-section-14"></a>

## 结语

KId 和扩展速度看似两个量，实际共用一条数据链：图像要清、尖端要认对、时间要齐。KId 多走一步位移场和动态公式，速度多走一步微分，后者对噪声更敏感，所以尖端追踪稳不稳决定速度曲线能不能用。装甲钢案例里 KId 低 12% 说明按准静态假设反推可能高估韧性；反过来，如果试验只需要一个单值或一条最终长度，逐帧曲线与微分就属多余。先想清楚要参量还是过程，再决定配置。

<a id="chinese-section-15"></a>

## 参考资料

[高速动态断裂—DIC技术如何捕捉毫秒级裂纹扩展的瞬态过程](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Dynamic stress intensity factor and crack velocity: from tip position per frame to fracture parameters

## Contents

- [Executive answer](#english-section-1)
- [Two parameters, two data chains](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [From tip displacement to a KId curve](#english-section-4)
- [Building the crack length-time curve](#english-section-5)
- [Differentiating for velocity](#english-section-6)
- [The error budget of manual marking](#english-section-7)
- [Case: KId 12 percent lower in armour steel](#english-section-8)
- [What the velocity curve tells](#english-section-9)
- [Premises and boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Dynamic fracture asks two questions: can the material carry load under impact, answered by KId, and how fast does the crack run, answered by velocity. KId comes from the tip field in each frame through dynamic formulas, giving a curve over time. Velocity comes from per-frame tip positions, turned into a length-time curve and differentiated. Manual marking is slow and error-prone; gauge formulas assume plane strain, running high. In the case, DIC gave KId 12 percent lower.

<a id="english-section-2"></a>

## Two parameters, two data chains

KId consumes space: the tip field through dynamic formulas, frame by frame. Velocity consumes position: tip coordinates per frame, strung into a length-time curve and differentiated. The chains constrain each other; a drifting tip makes differentiated velocity noisy, and an unstable field makes KId wobble.

| Parameter | Data needed | Output | Difficulty |
|---|---|---|---|
| KId | Tip field per frame, dynamic formulas | Curve over time | Plane strain, field accuracy |
| Velocity | Tip position per frame | Differentiated length curve | Tip recognition, tracking |
| Load-displacement | Strain gauge or load cell | Traditional KId | Single point, assumptions |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Tip position per frame | Above fifty thousand fps, 512×512 | Tip coordinate each frame |
| Tip displacement field | Full-field solving, adaptive subsets | Displacement and strain |
| KId curve | Field in dynamic formulas | KId over time |
| Growth velocity | Differentiated length-time curve | Velocity over time |

The time base is easy to overlook: misaligned load and images point KId at the wrong instant. Tip pixel coverage matters too; a wide field makes KId wobble look like physical oscillation.

<a id="english-section-4"></a>

## From tip displacement to a KId curve

KId passes through the displacement field. Each frame yields the tip field; displacement ahead and beside the tip enters dynamic formulas and returns one KId value, frame by frame a curve. A curve beats a single value because reflected waves make KId rise and fall; gauge formulas assume plane strain and run high.

| Step | Input | Output |
|---|---|---|
| Solve each frame | High-speed speckle images | Tip displacement field |
| Take tip neighbourhood | Displacement field | Displacement distribution |
| Apply dynamic formulas | Distribution and time | Single-frame KId |
| Chain frames | KId values | KId-time curve |

<a id="english-section-5"></a>

## Building the crack length-time curve

The hard part is recognising the tip in every frame. Positions ordered by timestamp give length against time; differentiating needs jump-free data. Curved paths, branches or lost speckle throw a frame off. Usable curves remove outliers or smooth lightly, without erasing real acceleration.

| Stage | Practice | Note |
|---|---|---|
| Tip recognition | Automatic detection per frame | Continuous speckle near crack faces |
| Position output | Tip coordinate per frame | Convert pixel scale to millimetres |
| Curve check | Look for jumps and plateaus | Review abnormal frames |

<a id="english-section-6"></a>

## Differentiating for velocity

Velocity is the derivative of length, and differentiation amplifies error. Adjacent positions over the frame interval give average velocity; shorter intervals resolve change but turn noise into spikes. Frame tracking must follow one crack and one tip: fix the start, check recognition stays on one path. A blurred frame can pull the point to the crack lip.

| Method | How | Strength | Cost |
|---|---|---|---|
| Adjacent difference | Position change over interval | Fine time resolution | Amplifies noise |
| Multi-point slope | Fit over a short window | Smooth curve | Blurs fast changes |
| Outlier removal | Drop bad frames, then differentiate | Removes spikes | May delete real acceleration |

<a id="english-section-7"></a>

## The error budget of manual marking

Marking the tip by eye adds errors. Sequences run to tens of thousands of frames; marking is slow and subjective, and near blur, branches or plastic zones operators differ by pixels. Position error enters the length curve and differentiation enlarges it; sampling every few frames averages out short fluctuations. Manual marks are hard to review; automatic tracking repeats the same rules if speckle holds.

| Error source | Sign | Effect |
|---|---|---|
| Subjective reading | Operators disagree | Not repeatable |
| Blurred edge | Tip position drifts | Length curve jitters |
| Sampled marking | Frame interval grows | Short changes averaged out |

<a id="english-section-8"></a>

## Case: KId 12 percent lower in armour steel

| Item | Content |
|---|---|
| Object | High-hardness armour steel, three-point bending |
| Loading | Drop-weight impact |
| Capture | Fifty thousand fps, 512×512 pixels |
| Traditional method | Strain gauge load-displacement, formula assuming plane strain |
| DIC result | KId 12 percent lower, closer to actual fracture |

Tradition measured load and displacement with strain gauges and computed KId by formula, assuming plane strain at the tip, which may not hold dynamically. DIC measured the tip field and found strain oscillation within tens of microseconds: rise, fall, rise, linked to reflected stress waves. KId came out 12 percent lower and fed heat treatment optimisation.

<a id="english-section-9"></a>

## What the velocity curve tells

| Stage | Curve feature | Meaning |
|---|---|---|
| Initiation | Length leaves zero | Crack starts to grow |
| Acceleration | Steep velocity slope | Driving energy exceeds dissipation |
| Deceleration, arrest | Velocity falls to zero | Low stress zone or toughening layer |
| Fluctuation | Velocity varies | Stress waves, specimen vibration |

Length leaves zero at initiation; the velocity slope marks acceleration; a plateau marks steady growth; a fall to zero marks arrest. Velocity need not rise monotonically; reflected waves make it fluctuate. Per-frame positions must be reliable; within one interval the curve gives an average, not an instant.

<a id="english-section-10"></a>

## Premises and boundaries

Premises: trackable speckle without smear; aligned frame and load timestamps; enough pixels on the tip; and scrutiny of formula assumptions such as plane strain. DIC reads surface displacement, not internal state. When only one KId or final length is needed, per-frame curves and differentiation are unnecessary; reading points or one formula costs less.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Decide between KId curve and velocity curve

Set the target parameter first, then frame rate, field and whether per-frame tip tracking is needed.

### 2. Set field and frame rate from the tip scale

Give the tip neighbourhood enough pixels; derive the rate from crack speed and observation scale.

### 3. Prepare speckle, lighting and calibration

Apply continuous speckle along the crack path, pair a high-power LED with microsecond exposure, and calibrate.

### 4. Impact, capture and check timestamps

Enable triggering and circular recording, then check load, displacement and image timestamps align.

### 5. Solve frame by frame and differentiate

Solve displacement and KId, output tip coordinates and the length-time curve, and differentiate for velocity.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC provides two cross-checkable chains: per-frame fields become KId curves through dynamic formulas, and per-frame tip positions become velocity curves through differentiation. Capture above fifty thousand fps at 512×512 with pre-trigger and adaptive subsets returns curves over time. Conditions: trackable speckle, aligned load and images, and field and pixels that support the tip field.

Boundary: KId inherits formula assumptions such as plane strain; unstable tip recognition or wide intervals make instantaneous velocity meaningless. When one KId or final length suffices, tracking and differentiation are overconfigured; gauge formulas or manual reading cost less.

<a id="english-section-13"></a>

## Frequently asked questions

### Why a KId curve instead of one number?

Reflected waves make KId rise and fall; a single value is one instant or an average. A curve shows peaks, dips and recovery and compares better with simulation.

### The length curve has jumps; can it be differentiated?

Not directly. Review raw frames at the jump for a lip slip or real branch, correct or remove, then differentiate and record the treatment.

### Is fifty thousand fps enough for velocity?

It depends on speed and scale. Fifty thousand fps resolves tens-of-microseconds processes; faster cracks or wider fields need a fresh frame interval check.

<a id="english-section-14"></a>

## Conclusion

KId and velocity share one data chain: clean images, per-frame tip recognition, aligned timing. KId adds a field and dynamic formulas; velocity adds differentiation and is more noise-sensitive. The 12 percent lower KId shows quasi-static assumptions can overestimate toughness; when one value or final length suffices, curves and differentiation are unnecessary.

<a id="english-section-15"></a>

## References

[High-speed dynamic fracture: capturing millisecond crack growth with DIC](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
