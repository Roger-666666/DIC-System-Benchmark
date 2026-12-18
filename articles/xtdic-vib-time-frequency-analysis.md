# 从位移时程到频响函数：时域与频域两条读取路径

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 位移时程是原料，时域和频域是两种切法：一种直接看波形，一种换到频域找峰。两条路各自适合什么、何时读数才可靠，本文顺着数据流拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [位移时程：两条读取路径的共同起点](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [时域读法：位移-时间曲线上能看什么](#chinese-section-4)
- [从 FFT 到 FRF 与 PSD](#chinese-section-5)
- [峰值定频率：分辨率与密集模态](#chinese-section-6)
- [频域结果还能给出振型与阻尼](#chinese-section-7)
- [激励、采样与窗函数的前置作用](#chinese-section-8)
- [频域方法的局限](#chinese-section-9)
- [两条路径怎么配合、怎么核对](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

DIC 给出的是位移时程，时域与频域由此分叉。时域读法直接：对某点或区域看位移-时间曲线，冲击后的自由衰减、阶跃后的瞬态都写在波形里，对数衰减法估阻尼也在这里做。频域读法多一步：对选定点做 FFT 得到 FRF 或 PSD，峰值对应固有频率；已知激励看 FRF，环境激励看 PSD。峰能不能分开取决于分辨率，0.01 Hz 下邻近峰才容易辨认，密集模态交给频域分解法，航天器太阳帆板 32 阶模态就是这样分离的。频域结果还能往下走：取各点幅值与相对相位拼出全场位移振型，用半功率带宽法估阻尼，或把多点数据送进 PolyMAX、ERA、SSI 同时拟合。两条路径共享同一份位移时程与同一组前提：帧率、采样、同步与散斑。

<a id="chinese-section-2"></a>

## 位移时程：两条读取路径的共同起点

无论时域还是频域，起点都是同一份位移时程。高速相机追踪表面散斑，帧率远高于振动频率，满足奈奎斯特采样定理；结构受已知激励——冲击锤、激振器或环境激励——图像序列被解算成每个像素或子区的位移，给出面内 X、Y 与面外 Z 时程，Z 向需要立体或三维 DIC。时域直接读它，频域对它做变换。

| 环节 | 做法 | 产出 |
|---|---|---|
| 表面准备 | 喷涂随机散斑 | 可追踪纹理 |
| 激励与采集 | 冲击锤、激振器或环境激励 | 图像序列 |
| 位移解算 | 追踪像素或子区 | X、Y、Z 时程 |
| 数据出口 | 直接读或做 FFT | 时域或频域曲线 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 位移时程 | 高速相机与表面散斑 | X、Y、Z 随时间变化 |
| 面外分量 | 立体或三维 DIC | Z 向位移 |
| 时域观察 | 逐点时程输出 | 位移-时间曲线 |
| 频域变换 | FFT | FRF 或 PSD |
| 全场景读取 | 五万个以上测点 | 各点幅值与相位 |
| 参数拟合 | PolyMAX、ERA、SSI | 频率、阻尼比、振型 |

<a id="chinese-section-4"></a>

## 时域读法：位移-时间曲线上能看什么

时域读法不绕弯：选一个关心点或区域，画出位移随时间的变化。冲击锤敲一下，曲线起跳后逐周期衰减，衰减快慢反映阻尼，对数衰减法按相邻周期幅值比计算；阶跃激励后的瞬态过程也清清楚楚。时域还是检查数据质量的第一道关：波形是否平滑、有无混叠、起跳与激励是否对得上。局限同样明显：一条曲线告诉你有振动，却不告诉你有几阶模态、各在什么频率。

| 时域能读 | 观察依据 | 用途 |
|---|---|---|
| 自由衰减 | 相邻周期幅值变化 | 对数衰减法估阻尼 |
| 阶跃瞬态 | 阶跃后的波形 | 看瞬态响应 |
| 数据质量 | 波形平滑度、起跳时刻 | 判断混叠与同步 |
| 单点频率 | 数周期估频率 | 粗判，精度有限 |

<a id="chinese-section-5"></a>

## 从 FFT 到 FRF 与 PSD

要把频率读准，得换到频域。对选定点位移时程做 FFT，得到 FRF 或 PSD：已知激励时看响应与激励之比的 FRF，环境激励下看响应自身的 PSD。两者都从同一份时程变换而来，横轴是频率，峰值对应固有频率。变换前先处理两件事：采集不能混叠，采样率取目标频率的 5 倍以上，测 10 kHz 振动要 50 kHz 以上；截断要抑制泄漏，加汉宁窗后分辨率可到 0.01 Hz。

| 量 | 输入 | 反映什么 | 何时用 |
|---|---|---|---|
| 位移时程 | 图像解算 | 位移随时间变化 | 原始数据 |
| FFT | 位移时程 | 频率与幅值分布 | 通用变换 |
| FRF | 激励与响应 | 响应与激励之比 | 已知激励 |
| PSD | 响应时程 | 能量随频率分布 | 环境激励 |
| 汉宁窗 | 截断后的时程 | 抑制频谱泄漏 | 变换前处理 |

<a id="chinese-section-6"></a>

## 峰值定频率：分辨率与密集模态

频域读法的核心动作很简单：在 FRF 或 PSD 上找峰，峰值对应的频率即固有频率。难的是峰与峰挨得近时还分不分得开：分辨率做到 0.01 Hz，邻近两峰才有机会各自露头；密集模态下普通读峰会糊成一片，用频域分解法能逐阶拆开，航天器太阳帆板 32 阶模态分离就是例子。另一头是采样率：低于目标频率 5 倍的采样会让高频混叠，峰位直接失真，这类错误在频域里看不出来。

| 条件 | 设定 | 影响 |
|---|---|---|
| 频率分辨率 | 0.01 Hz | 邻近峰可分辨 |
| 采样率 | 目标频率的 5 倍以上 | 避免混叠，10 kHz 用 50 kHz 以上 |
| 窗函数 | 汉宁窗 | 抑制泄漏 |
| 密集模态 | 频域分解法 | 32 阶模态分离 |

<a id="chinese-section-7"></a>

## 频域结果还能给出振型与阻尼

频率只是第一层产出。锁定某阶固有频率，把全部测点在该频率处的幅值取出来，幅值来自 FFT 或 PSD，配上同一频率处的相对相位，就拼出全场位移振型；对位移数据再处理，还能得到应变模态振型。阻尼可在频域用半功率带宽法从 FRF 共振峰附近读出，也可回时域用对数衰减法；更完整的做法是把多点数据送进 PolyMAX、ERA、SSI 同时拟合频率、阻尼比与振型。测点密度决定振型的连续程度：五万个以上测点、间距细到最小特征尺寸的十分之一，局部模态才不容易漏。

| 结果 | 从哪里读 | 前提 |
|---|---|---|
| 固有频率 | FRF 或 PSD 峰值 | 分辨率足够 |
| 全场位移振型 | 各点幅值与相对相位 | 五万个以上测点 |
| 应变模态振型 | 位移数据处理 | 位移场连续 |
| 阻尼比 | 半功率带宽法 | 共振峰相对孤立 |
| 多参数拟合 | PolyMAX、ERA、SSI | 多点数据完整 |

<a id="chinese-section-8"></a>

## 激励、采样与窗函数的前置作用

频域曲线好不好读，一半在采集阶段就定了。相机帧率要远高于振动频率，采样、窗函数与激励方式三者共同决定曲线能不能读。激励要跟目标频段匹配：随机激励适合 0–5 kHz 宽带模态扫描，一次扫出宽带内的模态；阶跃激励把能量压在 100 Hz 以下，信噪比提升 40%。采样率取目标频率 5 倍以上，10 kHz 振动对应 50 kHz 以上采样。汉宁窗抑制频谱泄漏，频率分辨率做到 0.01 Hz；密集模态用频域分解法逐阶分离，航天器太阳帆板 32 阶模态就是这样拆出来的。

<a id="chinese-section-9"></a>

## 频域方法的局限

频域读法并非万能。DIC 测的是表面位移，内部应力与内部模态不会出现在频谱上；FFT 基于截断后的时程，截断与泄漏处理不好，峰位与峰宽都会受影响，汉宁窗和 0.01 Hz 分辨率解决的是这类问题。模态密集时单看峰值容易把两阶并成一阶，需要频域分解法。往外看，传统手段也有坑：有限元仿真因边界条件简化，典型频率偏差超过 5%；EMA 激励点选得不好，容易丢掉局部模态。

| 局限 | 表现 | 应对 |
|---|---|---|
| 仅测表面 | 内部模态不出现 | 结合其他测量 |
| 截断与泄漏 | 峰位、峰宽受干扰 | 汉宁窗，0.01 Hz 分辨率 |
| 密集模态 | 相邻峰混在一起 | 频域分解法 |
| 有限元简化 | 频率偏差＞5% | 实测数据修正模型 |
| EMA 激励点不当 | 局部模态丢失 | 全场多点测量 |

<a id="chinese-section-10"></a>

## 两条路径怎么配合、怎么核对

时域和频域不是二选一。合理顺序是先用时域看数据质量与瞬态，确认波形没混叠、起跳与激励对得上，再进频域定频率、取振型、算阻尼；频域发现某频段峰值异常，也可以回时域看对应时段。核对用两条路径互证：对数衰减法与半功率带宽法的阻尼比可以对照；DIC 结果可与激光多普勒测振仪比对；实测频率还能修正有限元模型，某机床主轴刚度修正后，模态频率误差从 7.2% 降到 0.8%。两条路径的结果若对不上，先查采集与同步，再查算法设置，先易后难，读起来才顺。边界也在这里：只想知道单点频率时，接触式加速度计就够了，上全场高速测量属于配置过剩；只看稳态频率、不关心振型与瞬态时，高频全场配置也不划算。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确目标频率与读取路径

先定要看的频率上限与关心的模态，再决定时域看瞬态、频域定频率，以及两者的先后。

### 2. 制备散斑并同步采集

喷涂随机散斑，布置稳定照明，把激励信号、相机触发与图像时间戳对齐。

### 3. 解算位移时程并检查质量

从图像序列解出各点 X、Y 位移与需要时的 Z 位移，先看时域波形是否混叠、起跳是否同步。

### 4. 做 FFT 取 FRF 或 PSD

按目标频率 5 倍以上采样，加汉宁窗，已知激励算 FRF、环境激励取 PSD，分辨率做到 0.01 Hz。

### 5. 读峰值并核对参数

在曲线上定固有频率，密集段用频域分解法，再用半功率带宽或拟合算法取阻尼与振型，并与参考测量核对。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

如果任务是把振动换算成可读的频率、振型与阻尼，XTDIC 三维全场应变测量系统承担前半段：高速相机记录表面运动，子区匹配给出各点位移时程，五万个以上测点的数据既能直接看时域曲线，也能做 FFT 得到 FRF 或 PSD。成立条件包括：散斑可稳定追踪，照明在高帧率曝光下足够，激励与图像同步，采样率对目标频率留出 5 倍以上余量，并按激励类型选对 FRF 与 PSD 的读法。

边界同样要说清楚：它输出的是表面位移，内部模态读不到；若需求只是单点频率，接触式传感器已经能回答，配全场高速系统属于多余；若目标频段不高、常规帧率即可覆盖，高速配置并不划算。前提不成立时，频域曲线上的峰可能只是噪声起伏。把这些摆明，再谈读数，才不会把设备用错地方。

<a id="chinese-section-13"></a>

## 常见问答

### 时域已经能看到振动，为什么还要做 FFT？

时域能看衰减、瞬态和波形质量，却很难把多阶模态的频率分清楚。FFT 把时程换成频域曲线，峰值直接对应固有频率，密集模态还能靠频域分解法拆开。

### FRF 和 PSD 到底该用哪一个？

看激励是否已知。激励可测时用响应与激励之比得到 FRF；只有环境激励、测不到输入时看响应自身的 PSD。两者都来自同一份位移时程。

### 位移时程有噪声，频域峰值就一定准吗？

不一定。噪声会让峰变宽、位置漂移，采样不足还会混叠出假峰。先保时程干净、采样够 5 倍，再用汉宁窗与 0.01 Hz 分辨率读峰，并用激光多普勒测振仪核对。

<a id="chinese-section-14"></a>

## 结语

从位移时程到 FRF 或 PSD，DIC 的数据链路并不长，难的是每一环守住条件：时域看波形与瞬态，频域定频率、取振型、算阻尼，两条路径互相印证。峰准不准，取决于采样、窗函数与分辨率这些琐碎设置。时域与频域各读一遍，异常处自然会露头。把读取路径和前提一起讲清楚，频域曲线上的每个峰才有意义。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析准确识别模态参数](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# From displacement history to frequency response: reading in time and frequency

## Contents

- [Executive answer](#english-section-1)
- [Displacement history: shared starting point](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Time-domain reading](#english-section-4)
- [From FFT to FRF and PSD](#english-section-5)
- [Locating peaks: resolution and dense modes](#english-section-6)
- [Mode shapes and damping](#english-section-7)
- [Excitation, sampling and windows](#english-section-8)
- [Limits of frequency-domain reading](#english-section-9)
- [Combining and cross-checking](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

DIC delivers displacement histories, from which time and frequency readings branch. The time domain plots displacement against time, where free decay and step transients show and the logarithmic decrement estimates damping. FFT gives FRF or PSD, where peaks mark natural frequencies; known excitation gives FRF, ambient excitation gives PSD. Resolution decides peak separation at 0.01 Hz, and frequency-domain decomposition separated 32 modes of a spacecraft solar array. Frequency data also yields mode shapes from amplitude and phase, damping by half-power bandwidth, and joint fits with PolyMAX, ERA or SSI. Both paths share one history and one set of premises: frame rate, sampling, sync and speckle.

<a id="english-section-2"></a>

## Displacement history: shared starting point

Both readings start from the same displacement history. A high-speed camera tracks surface speckle far above the vibration frequency, meeting the Nyquist sampling theorem. Under hammer, shaker or ambient excitation, each pixel or subset is solved for in-plane X and Y and out-of-plane Z, the latter needing stereo or 3D DIC.

| Stage | Action | Output |
|---|---|---|
| Surface | Random speckle | Traceable texture |
| Capture | Hammer, shaker or ambient | Image sequence |
| Solving | Track pixel or subset | X, Y, Z histories |
| Outlet | Read or FFT | Time or frequency data |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Displacement history | High-speed camera, speckle | X, Y, Z over time |
| Out-of-plane component | Stereo or 3D DIC | Z displacement |
| Time observation | Point-wise history | Displacement-time curve |
| Frequency transform | FFT | FRF or PSD |
| Full-field reading | More than fifty thousand measurement points | Amplitude and phase |
| Parameter fitting | PolyMAX, ERA, SSI | Frequency, damping, shape |

<a id="english-section-4"></a>

## Time-domain reading

The time domain is direct: plot displacement against time at a point or region. One hammer tap leaves a decay curve, and the logarithmic decrement computes damping from adjacent amplitude ratios. It is the first quality gate for smoothness, aliasing and start alignment, yet never says how many modes exist or where.

| Readable in time | Basis | Use |
|---|---|---|
| Free decay | Adjacent amplitude change | Damping estimate |
| Step transient | Waveform after the step | Transient response |
| Data quality | Smoothness, start instant | Aliasing and sync check |
| Rough frequency | Counting cycles | First estimate only |

<a id="english-section-5"></a>

## From FFT to FRF and PSD

FFT on a selected history gives FRF or PSD: known excitation gives the response-to-excitation ratio, ambient excitation gives the response PSD. Both share frequency horizontal and peaks at natural frequencies. Sampling runs above 5 times the target against aliasing, 10 kHz needing 50 kHz or more; a Hanning window suppresses leakage at 0.01 Hz resolution.

| Quantity | Input | Role |
|---|---|---|
| Displacement history | Solved images | Raw data |
| FFT | History | Spectrum |
| FRF | Excitation, response | Known excitation |
| PSD | Response history | Ambient excitation |

<a id="english-section-6"></a>

## Locating peaks: resolution and dense modes

Peaks on FRF or PSD mark natural frequencies; close peaks are the hard case. Resolution rests on window length and sampling; at 0.01 Hz neighbouring peaks can separate. Dense modes blur into one under ordinary peak reading; frequency-domain decomposition splits them, as with 32 modes of a spacecraft solar array.

| Condition | Setting | Effect |
|---|---|---|
| Resolution | 0.01 Hz | Neighbouring peaks resolved |
| Sampling | Over 5 times target | No aliasing, 10 kHz uses 50 kHz |
| Window | Hanning window | Leakage suppressed |
| Dense modes | Frequency-domain decomposition | 32 modes separated |

<a id="english-section-7"></a>

## Mode shapes and damping

Frequency is the first output. Lock a natural frequency, take each point's amplitude from FFT or PSD, pair it with relative phase, and the full-field mode shape emerges; processing displacement gives strain mode shapes. Damping reads by half-power bandwidth near an FRF peak, or by logarithmic decrement in time; PolyMAX, ERA or SSI fit frequency, damping and shape jointly. Point density sets continuity: more than fifty thousand measurement points at one tenth of the smallest feature.

| Result | Read from | Premise |
|---|---|---|
| Natural frequency | FRF or PSD peak | Enough resolution |
| Displacement mode shape | Amplitude, relative phase | More than fifty thousand measurement points |
| Strain mode shape | Processing displacement | Continuous field |
| Damping ratio | Half-power bandwidth | Isolated peak |

<a id="english-section-8"></a>

## Excitation, sampling and windows

Random excitation suits wideband scanning from 0 to 5 kHz in one pass; step excitation concentrates energy below 100 Hz and raises signal-to-noise ratio by 40%. Sampling runs above 5 times the target, so 10 kHz vibration needs 50 kHz or more. A Hanning window suppresses leakage at 0.01 Hz resolution, and frequency-domain decomposition separates adjacent peaks.

<a id="english-section-9"></a>

## Limits of frequency-domain reading

The frequency domain is not universal. DIC measures surface displacement, so internal stress and modes never appear. Truncation disturbs peak position and width; the Hanning window at 0.01 Hz addresses that, and dense modes merge without frequency-domain decomposition. Conventional methods have gaps: finite element simulation simplifies boundary conditions with typical deviation above 5%, and EMA with a poor excitation point loses local modes.

| Limit | Symptom | Response |
|---|---|---|
| Surface only | Internal modes absent | Other measurement |
| Truncation and leakage | Peak position and width | Hanning window, 0.01 Hz |
| Dense modes | Adjacent peaks merged | Frequency-domain decomposition |
| Simplified simulation | Deviation above 5% | Measured data update |
| Poor EMA excitation point | Local modes lost | Full-field multi-point data |

<a id="english-section-10"></a>

## Combining and cross-checking

Read time first for quality and transients, confirming no aliasing and aligned start, then move to frequency for natural frequencies, shapes and damping. Cross-checks use both: logarithmic decrement against half-power bandwidth, DIC against a laser Doppler vibrometer, and model updating on a machine tool spindle where stiffness correction cut frequency error from 7.2% to 0.8%. If results disagree, check capture first. For single-point frequency, a contact accelerometer suffices and the full-field setup is redundant.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix target frequency and path

Set the upper frequency and modes first, then decide what each path answers.

### 2. Prepare speckle and capture in sync

Apply random speckle and stable lighting; align excitation, camera trigger and image timestamps.

### 3. Solve histories and check quality

Solve X and Y, plus Z where needed, and check the waveform for aliasing and start alignment.

### 4. Run FFT for FRF or PSD

Sample above 5 times the target, apply the Hanning window, compute FRF or PSD at 0.01 Hz resolution.

### 5. Read peaks and verify

Read natural frequencies, split dense bands by frequency-domain decomposition, take damping and mode shapes, then cross-check.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system covers the first half of turning vibration into frequency, mode shape and damping: high-speed images yield histories at more than fifty thousand measurement points, feeding time curves and FFT for FRF or PSD. Conditions: traceable speckle, short-exposure lighting, synchronised excitation and images, sampling above 5 times the target, and the right FRF or PSD choice.

The boundary: it outputs surface displacement, not internal modes; for single-point frequency a contact sensor answers and the full-field setup is redundant; for a low band a standard frame rate covers, the high-speed setup is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Why run FFT if the time curve shows vibration?

Time shows decay, transients and waveform quality but rarely separates several modes. FFT gives a spectrum where peaks mark natural frequencies, and frequency-domain decomposition splits dense modes.

### Should FRF or PSD be used?

It depends on whether excitation is known. With measured input, take the response-to-excitation ratio for FRF; with ambient excitation, read the response PSD.

### If the history is noisy, are spectral peaks still reliable?

Not always. Noise broadens and shifts peaks, and under-sampling aliases false peaks. Sample above 5 times, read peaks at 0.01 Hz with a Hanning window, then cross-check with a laser Doppler vibrometer.

<a id="english-section-14"></a>

## Conclusion

From displacement history to FRF or PSD, the DIC chain is short; the difficulty is holding every condition. The time domain watches waveform and transients; the frequency domain fixes frequencies and yields mode shapes and damping. Whether a peak is trustworthy depends on sampling, window and resolution, so state path and premise together.

<a id="english-section-15"></a>

## References

[DIC technology for accurate modal parameter identification in vibration modal analysis](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
