# DIC 用于振动模态分析：模态参数怎么识别、成立条件是什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 模态参数识别是一整条链路：散斑、采集、位移解算、时频分析、振型拼接、阻尼估计、算法拟合。本文按链路说明 DIC 能识别什么、何时成立。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [从散斑表面到位移时程：识别链路的前半段](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [时域与频域两条读取路径](#chinese-section-4)
- [振型提取：振幅加相对相位](#chinese-section-5)
- [阻尼比的时域与频域估法](#chinese-section-6)
- [参数识别算法：把多点数据交给拟合](#chinese-section-7)
- [测点能力、激励方式与采样参数](#chinese-section-8)
- [算法与传统方法的局限](#chinese-section-9)
- [交叉验证：结果出来之后怎么核对](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

DIC 做振动模态分析，靠的是非接触全场测量：高速相机追踪表面散斑的振动变形，从图像序列解出每个像素或子区的位移与应变，得到位移时程。时域上可直接看位移-时间曲线，频域上对选定点做 FFT 得到 FRF 或 PSD，峰值对应的频率就是固有频率。把各测点在固有频率处的振幅与相对相位拼起来，就是全场位移振型；位移数据处理还能给出应变模态振型。阻尼比可由对数衰减法或半功率带宽法估出，也可用 PolyMAX、ERA、SSI 同时拟合频率、阻尼比与振型。表面可给出五万个以上测点的位移时程，间距细到最小特征尺寸的十分之一。成立条件是采集、同步、散斑与参数设置都对得上；边界是它只给表面响应，内部状态读不到。

<a id="chinese-section-2"></a>

## 从散斑表面到位移时程：识别链路的前半段

DIC 不直接测模态，它先把振动变成可追踪的图像序列，再变成位移数字。第一步是在被测表面制备随机散斑，让子区有可匹配特征；第二步施加已知激励——冲击锤、激振器或环境激励，相机以远高于振动频率的帧率同步记录表面运动，采样满足奈奎斯特采样定理；第三步解算图像序列中每个像素或子区的位移，给出面内 X、Y 与面外 Z 的时程，Z 向需要立体或三维 DIC。到这里，后续参数才有可算的原料。

| 环节 | 做法 | 产出 |
|---|---|---|
| 表面准备 | 喷涂随机散斑 | 可追踪纹理 |
| 激励与采集 | 冲击锤、激振器或环境激励，高速相机同步记录 | 图像序列 |
| 位移解算 | 追踪每个像素或子区 | X、Y、Z 位移时程 |
| 采样条件 | 帧率远高于振动频率 | 满足奈奎斯特采样 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 非接触全场 | 高速相机与表面散斑 | 全场图像序列 |
| 面内与面外位移 | 立体或三维 DIC | X、Y、Z 位移时程 |
| 高密度测点 | 五万个以上测点 | 连续位移场 |
| 时频读取 | FFT，输出 FRF 或 PSD | 固有频率 |
| 参数拟合 | PolyMAX、ERA、SSI | 频率、阻尼比、振型 |
| 局部特征分辨 | 测点间距为最小特征尺寸的十分之一 | 焊点级振动可辨 |

<a id="chinese-section-4"></a>

## 时域与频域两条读取路径

拿到位移时程后，有两条路。时域这条路最直接：挑一个关心点或区域，看位移随时间怎么变，冲击后的自由衰减、阶跃后的瞬态都落在曲线上。频域这条路要过一遍 FFT：对选定点的位移时程做变换，得到 FRF 或 PSD，曲线峰值对应的频率即固有频率。已知激励时看 FRF，环境激励下看 PSD，两者都是从同一份时程换过来的。

| 路径 | 输入 | 读什么 | 适用场景 |
|---|---|---|---|
| 时域 | 位移-时间曲线 | 波形、衰减、瞬态 | 冲击与自由衰减 |
| 频域 | 选定点位移时程 | FFT 峰值 | 定固有频率 |
| FRF | 激励与响应 | 响应与激励之比 | 已知输入 |
| PSD | 响应时程 | 能量随频率分布 | 环境激励 |

<a id="chinese-section-5"></a>

## 振型提取：振幅加相对相位

振型提取是 DIC 在模态分析里被反复提到的一项优势。做法本身不复杂，难的是测点要够密：先锁定某一阶固有频率，把全部测点在该频率处的振动幅值取出来，幅值可以来自 FFT，也可以来自 PSD，再配上各点在同一频率处的相对相位。幅值决定该点振多大，相位决定它往哪边振，两者拼起来就是全场位移振型。对位移数据再作处理，还能得到应变模态振型，后者对局部应变集中更敏感。

| 拼图要素 | 来源 | 决定什么 |
|---|---|---|
| 各点幅值 | FFT 或 PSD 在该频率的取值 | 振型的大小 |
| 相对相位 | 同频率下的相位 | 振动方向的正负 |
| 全场测点 | 五万个以上测点 | 振型是否连续 |
| 位移求导 | 位移数据处理 | 应变模态振型 |

<a id="chinese-section-6"></a>

## 阻尼比的时域与频域估法

阻尼比在两条路径上各有一把常用尺子。时域用对数衰减法：让结构自由衰减，按相邻周期的幅值衰减比例算阻尼，冲击锤敲一下就能拿到衰减曲线。频域用半功率带宽法：在 FRF 共振峰附近看幅值降到一半处的频率宽度，带宽越宽，阻尼越大。前者依赖干净的衰减段，后者依赖共振峰与相邻峰分得开。

| 方法 | 所处域 | 依据 | 适用条件 |
|---|---|---|---|
| 对数衰减法 | 时域 | 自由衰减相邻周期幅值比 | 记录到完整衰减段 |
| 半功率带宽法 | 频域 | 共振峰半功率处带宽 | 峰孤立、噪声低 |

<a id="chinese-section-7"></a>

## 参数识别算法：把多点数据交给拟合

单点曲线能读出频率，却很难稳定地给出整阶振型和阻尼。更常见的做法是把全场多点的时域或频域数据一起送进成熟算法，典型如 PolyMAX、ERA、SSI，让算法同时拟合出频率、阻尼比与振型。数据越密，算法对振型的约束越强；反过来，如果输入时程本身就带混叠或相位错位，算法只会把这些错误一并拟合进去。

| 算法 | 常用域 | 输入数据 | 同时输出 |
|---|---|---|---|
| PolyMAX | 频域 | 多点频响 | 频率、阻尼、振型 |
| ERA | 时域 | 冲击或自由衰减响应 | 频率、阻尼、振型 |
| SSI | 时域 | 环境激励响应 | 频率、阻尼、振型 |

<a id="chinese-section-8"></a>

## 测点能力、激励方式与采样参数

测点能力决定 DIC 能看见多细的模态。表面可给出五万个以上测点的位移时程，测点间距能达到结构最小特征尺寸的十分之一，汽车板件上 5 mm 的焊点振动因此能被分辨。激励与采集参数同样要配套：随机激励适合 0–5 kHz 的宽带模态扫描，阶跃激励把能量集中在 100 Hz 以下的低频段，信噪比提升 40%；采样率取目标频率的 5 倍以上，测 10 kHz 振动就要 50 kHz 以上的采样；加汉宁窗抑制频谱泄漏，频率分辨率可到 0.01 Hz；遇到密集模态，用频域分解法把航天器太阳帆板 32 阶模态分离出来。

| 项目 | 设定 | 解决什么 |
|---|---|---|
| 测点数 | 五万个以上测点 | 局部模态不漏 |
| 测点间距 | 最小特征尺寸的十分之一 | 5 mm 焊点可辨 |
| 随机激励 | 0–5 kHz 宽带扫描 | 一次扫出宽带模态 |
| 阶跃激励 | 100 Hz 以下 | 信噪比提升 40% |
| 采样率 | 目标频率的 5 倍以上 | 10 kHz 需 50 kHz 以上 |
| 窗函数 | 汉宁窗 | 抑泄漏，分辨率 0.01 Hz |
| 密集模态 | 频域分解法 | 32 阶模态分离 |

<a id="chinese-section-9"></a>

## 算法与传统方法的局限

模态分析说到底是在求质量、阻尼、刚度三个矩阵，谁都要面对输入不全的问题。有限元仿真把边界条件作了简化，典型频率偏差超过 5%；实验模态分析（EMA）受激励点位置影响，选得不好容易丢掉局部模态。DIC 也有自己的短板：只看得到表面位移，内部应力与内部模态读不到；图像数据量大，处理链路长；散斑质量、照明与同步任一环掉链子，位移时程就会失真，后面的算法再成熟也补不回来。

| 方法 | 局限来源 | 典型后果 |
|---|---|---|
| 有限元仿真 | 边界条件简化 | 频率偏差＞5% |
| EMA | 激励点选择不当 | 局部模态丢失 |
| DIC | 仅测表面 | 内部响应不可见 |
| DIC | 散斑、照明、同步 | 位移时程失真 |

<a id="chinese-section-10"></a>

## 交叉验证：结果出来之后怎么核对

一套模态参数算出来，还得有旁证。DIC 数据可以与激光多普勒测振仪对比，看同一位置的位移时程、频率与振型是否对得上；也可以拿实测频率去修正有限元模型，某机床主轴刚度修正后，模态频率误差从 7.2% 降到 0.8%，说明模型偏差主要来自刚度参数，而非识别本身。这一步把实测数与计算数分开看，谁偏、偏在哪都摆上桌面。边界也在这里：只关心一个测点的单一频率时，整套全场识别与交叉验证并不必要；内部模态是主要矛盾时，表面数据替代不了内部测量。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确目标模态与频段

先想清楚要看哪几阶模态、频率到多少，再倒推帧率、采样率与测点密度，别先定设备再改目标。

### 2. 制备散斑与稳定照明

在被测表面喷涂随机散斑，布置稳定均匀的照明，确认高频曝光下图像仍能稳定匹配。

### 3. 施加激励并同步采集

按扫描需求选冲击锤、激振器或环境激励，把激励信号、相机触发与图像时间戳对齐。

### 4. 解算位移并做时频分析

从图像序列解出各点位移时程，时域看衰减与瞬态，频域做 FFT 取 FRF 或 PSD，读出固有频率。

### 5. 拟合参数并交叉核对

把多点数据送进 PolyMAX、ERA 或 SSI 拟合频率、阻尼比与振型，再用激光多普勒测振仪或有限元结果交叉核对。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在模态参数识别链路里，XTDIC 三维全场应变测量系统承担从图像到位移时程、再到全场振型的那一段：高速相机记录表面运动，子区匹配解出位移与应变，五万个以上测点的时程供分析与拟合使用。它的成立条件包括：表面散斑可稳定追踪，照明在高帧率曝光下足够，激励与图像同步，采样率对目标频率留出 5 倍以上余量，并按数据特点选对算法。

边界也要讲清楚：它给的是表面位移与由此导出的应变，内部应力与内部模态读不到；如果问题只是核对某一个点的振动频率，接触式加速度计已经够用，配一整套全场高速测量属于配置过剩；如果目标频段不高、常规帧率就能覆盖，高速配置并不划算。把这些认下来，再谈它能识别多少模态参数，结论才站得住。

<a id="chinese-section-13"></a>

## 常见问答

### 只做 FFT 峰值读取，还需要 PolyMAX 这类算法吗？

如果只要固有频率，FFT 或 PSD 的峰值通常够用。但要同时拿到阻尼比和可靠的整阶振型，多点多算法拟合更稳，尤其是模态密集、噪声较大的场合。

### 五万个以上测点的数据都要单独分析吗？

不必逐点手工处理。位移解算与后续拟合都是批量进行的，分析时通常先按区域或按关心的模态挑点，再看全场拼接结果。

### DIC 估出的阻尼比与加速度计结果会差很多吗？

两者原理不同，位移时程与加速度时程在高频段的权重不一样，阻尼对噪声也敏感。用激光多普勒测振仪或少量接触式传感器在同一位置对照，是比较稳妥的做法。

<a id="chinese-section-14"></a>

## 结语

DIC 识别模态参数的价值，是把振动从几个点的曲线变成整块表面的位移场，让频率、振型与阻尼比建立在同一份数据上。它成立与否，取决于链路前端的散斑、照明、同步与采样，也取决于后端算法与激励方式是否匹配。两端都交代清楚，再谈识别精度才有意义。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析准确识别模态参数](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# DIC for vibration modal analysis: how modal parameters are identified and when it holds

## Contents

- [Executive answer](#english-section-1)
- [From speckled surface to displacement history](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Reading paths in time and frequency](#english-section-4)
- [Mode shape extraction: amplitude plus phase](#english-section-5)
- [Estimating damping in time and frequency](#english-section-6)
- [Identification algorithms](#english-section-7)
- [Point capability, excitation and sampling](#english-section-8)
- [Limits of methods and algorithms](#english-section-9)
- [Cross-validation of results](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

DIC measures modes through non-contact full-field capture: a high-speed camera tracks surface speckle, each pixel or subset yielding displacement histories. The time domain reads curves directly; FFT gives FRF or PSD, where peaks mark natural frequencies. At one natural frequency, amplitude and relative phase assemble the full-field mode shape; displacement processing gives strain mode shapes. Damping uses the logarithmic decrement or half-power bandwidth; PolyMAX, ERA and SSI fit frequency, damping and mode shape jointly. Histories cover more than fifty thousand measurement points, spaced to one tenth of the smallest feature. It holds when capture, synchronisation, speckle and settings align; it stops at the surface.

<a id="english-section-2"></a>

## From speckled surface to displacement history

DIC turns vibration into traceable images, then into displacement. Random speckle gives subsets matchable features. With hammer, shaker or ambient excitation, the camera records far above the vibration frequency, meeting the Nyquist sampling theorem. Tracking each pixel or subset gives in-plane X and Y and out-of-plane Z displacement; Z needs stereo or 3D DIC.

| Stage | Action | Output |
|---|---|---|
| Surface | Random speckle | Traceable texture |
| Capture | Hammer, shaker or ambient | Image sequence |
| Solving | Track pixel or subset | X, Y, Z histories |
| Sampling | Far above vibration | Nyquist met |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Non-contact full field | High-speed camera, speckle | Image sequence |
| In-plane and out-of-plane | Stereo or 3D DIC | X, Y, Z histories |
| Dense points | More than fifty thousand measurement points | Continuous field |
| Time-frequency reading | FFT, FRF or PSD | Natural frequencies |
| Parameter fitting | PolyMAX, ERA, SSI | Frequency, damping, mode shape |
| Local resolution | One tenth of smallest feature | Solder-scale visible |

<a id="english-section-4"></a>

## Reading paths in time and frequency

The time domain is direct: watch displacement against time, and free decay or step transients appear. The frequency domain runs FFT on selected points for FRF or PSD, where peaks mark natural frequencies. Known input gives FRF, ambient excitation gives PSD.

| Path | Input | Readout | Use |
|---|---|---|---|
| Time domain | Displacement-time curve | Waveform, decay | Impact and free decay |
| Frequency domain | Selected history | FFT peaks | Natural frequency |
| FRF | Excitation and response | Response ratio | Known input |
| PSD | Response history | Energy by frequency | Ambient excitation |

<a id="english-section-5"></a>

## Mode shape extraction: amplitude plus phase

Mode shape extraction is the DIC advantage most often cited; point density is the hard part. Lock one natural frequency, read each point's amplitude from FFT or PSD there, and pair it with relative phase. Amplitude sets how far a point moves, phase sets which way; together they form the full-field displacement mode shape. Differentiating displacement gives strain mode shapes.

| Element | Source | Decides |
|---|---|---|
| Amplitude | FFT or PSD at that frequency | Size of motion |
| Relative phase | Phase at that frequency | Sign of motion |
| Points | More than fifty thousand measurement points | Shape continuity |
| Derivative | Displacement processing | Strain mode shape |

<a id="english-section-6"></a>

## Estimating damping in time and frequency

Damping has a ruler per domain. In time, the logarithmic decrement uses the amplitude ratio between adjacent decay cycles, available from one hammer tap. In frequency, the half-power bandwidth reads width near an FRF resonance peak; a wider band means higher damping. The first needs clean decay, the second an isolated peak.

| Method | Domain | Basis | Condition |
|---|---|---|---|
| Logarithmic decrement | Time | Adjacent cycle amplitude ratio | Full decay recorded |
| Half-power bandwidth | Frequency | Width at half power | Isolated peak, low noise |

<a id="english-section-7"></a>

## Identification algorithms

A single curve gives frequency but rarely a stable mode shape and damping. Practice feeds multi-point time or frequency data into PolyMAX, ERA or SSI, which fit frequency, damping ratio and mode shape together.

| Algorithm | Domain | Input | Joint output |
|---|---|---|---|
| PolyMAX | Frequency | Multi-point FRF | Frequency, damping, shape |
| ERA | Time | Impact or decay response | Frequency, damping, shape |
| SSI | Time | Ambient response | Frequency, damping, shape |

<a id="english-section-8"></a>

## Point capability, excitation and sampling

The surface gives histories at more than fifty thousand measurement points, spaced down to one tenth of the smallest feature, resolving a 5 mm solder joint on an automotive panel. Random excitation suits wideband scanning from 0 to 5 kHz; step excitation concentrates energy below 100 Hz and raises signal-to-noise ratio by 40%. Sampling runs above 5 times the target frequency: 10 kHz vibration needs 50 kHz. A Hanning window suppresses leakage at 0.01 Hz resolution, and frequency-domain decomposition separates 32 modes of a spacecraft solar array.

| Item | Setting | Solves |
|---|---|---|
| Point count | More than fifty thousand measurement points | Local modes not missed |
| Spacing | One tenth of smallest feature | 5 mm solder joint |
| Random | 0–5 kHz wideband | Wideband in one pass |
| Step | Below 100 Hz | Signal-to-noise up 40% |
| Sampling | Over 5 times target | 10 kHz needs 50 kHz |
| Window | Hanning | Leakage, 0.01 Hz resolution |
| Dense modes | Frequency-domain decomposition | 32 modes separated |

<a id="english-section-9"></a>

## Limits of methods and algorithms

Modal analysis solves mass, damping and stiffness matrices; methods face gaps. Finite element simulation simplifies boundary conditions, with typical frequency deviation above 5%. EMA depends on excitation point choice, where a poor choice loses local modes. DIC sees surface displacement only; internal stress and modes stay invisible, and poor speckle, lighting or sync distorts the history beyond recovery.

| Method | Source of limit | Consequence |
|---|---|---|
| Finite element | Simplified boundary conditions | Deviation above 5% |
| EMA | Poor excitation point | Local modes lost |
| DIC | Surface only | Internal response invisible |
| DIC | Speckle, lighting, sync | Distorted history |

<a id="english-section-10"></a>

## Cross-validation of results

Modal parameters need corroboration. DIC data can be compared with a laser Doppler vibrometer on displacement history, frequency and mode shape, or used to update a finite element model. After stiffness correction on a machine tool spindle, modal frequency error fell from 7.2% to 0.8%, pointing to stiffness rather than identification. Single-point checks need no full-field campaign.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix target modes and band

Set modes and upper frequency first, then derive frame rate, sampling rate and point density.

### 2. Prepare speckle and lighting

Apply random speckle and uniform lighting; confirm images match at short exposure.

### 3. Excite and capture in sync

Choose hammer, shaker or ambient excitation; align excitation, trigger and image timestamps.

### 4. Solve and analyse

Solve displacement histories, read decay in time, then FFT for FRF or PSD.

### 5. Fit and cross-check

Fit with PolyMAX, ERA or SSI, then cross-check against a laser Doppler vibrometer or simulation.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system covers images, displacement histories and mode shapes: a high-speed camera records surface motion, subset matching solves displacement and strain, and histories at more than fifty thousand measurement points feed analysis and fitting. Conditions include traceable speckle, short-exposure lighting, synchronised excitation and images, sampling 5 times the target, and a matched algorithm.

The boundary: it returns surface displacement and derived strain, not internal stress or modes. When one point's frequency is the question, a contact accelerometer suffices and the full-field setup is redundant; when the band suits a standard frame rate, the high-speed configuration is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Is PolyMAX needed if FFT peaks suffice?

For natural frequency alone, FFT or PSD peaks usually suffice. For damping and reliable mode shapes, multi-point fitting is steadier, especially with dense modes and noise.

### Must more than fifty thousand measurement points be analysed separately?

No manual point-by-point work. Solving and fitting run in batches; analysts pick points by region or mode and read the full-field result.

### How close is DIC damping to accelerometer damping?

The principles differ; displacement and acceleration weight high frequencies differently, and damping is noise-sensitive. Comparing with a laser Doppler vibrometer or contact sensors is steadier.

<a id="english-section-14"></a>

## Conclusion

DIC turns a few curves into a displacement field over a whole surface, so frequency, mode shape and damping rest on one dataset. It holds only when speckle, lighting, sync and sampling hold at the front, and algorithm and excitation at the back.

<a id="english-section-15"></a>

## References

[DIC technology for accurate modal parameter identification in vibration modal analysis](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
