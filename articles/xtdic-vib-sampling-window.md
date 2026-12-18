# 采样率、窗函数与频域分解：5 倍采样、0.01 Hz 分辨率与密集模态

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 频域曲线上的峰准不准，多半在采集参数里就定了：采样率够不够、窗函数加没加、分辨率到不到、激励选得对不对。本文围绕 5 倍采样、0.01 Hz 分辨率与频域分解法，把参数与密集模态的分离讲清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [奈奎斯特与 5 倍采样](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [帧率与采样率：避免混叠的底线](#chinese-section-4)
- [汉宁窗：抑制泄漏的办法](#chinese-section-5)
- [0.01 Hz 分辨率：邻近峰能不能分开](#chinese-section-6)
- [激励方式：随机宽带与阶跃低频](#chinese-section-7)
- [频域分解法：32 阶密集模态分离](#chinese-section-8)
- [参数之间的牵连与局限](#chinese-section-9)
- [交叉核对与适用边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

频域读数的质量，大半在采集阶段就已决定。相机帧率要远高于振动频率，满足奈奎斯特采样定理；采样率取目标频率的 5 倍以上，测 10 kHz 振动就要 50 kHz 以上的采样，低于这条线，高频成分会混叠成假峰，后处理救不回来。截断有限长时程会带来频谱泄漏，加汉宁窗抑制泄漏，频率分辨率做到 0.01 Hz，邻近峰才有机会分开。激励方式要与目标频段匹配：随机激励适合 0–5 kHz 的宽带模态扫描，阶跃激励聚焦 100 Hz 以下的低频段，信噪比提升 40%。遇到密集模态，普通数峰容易糊成一片，用频域分解法可把航天器太阳帆板 32 阶模态分离出来。这些参数服务于 FFT、FRF 与 PSD 的计算，峰值定下固有频率，再往后才是振型与阻尼。

<a id="chinese-section-2"></a>

## 奈奎斯特与 5 倍采样

奈奎斯特采样定理要求采样率高于信号中目标频率，否则高频成分会折叠到低频，变成看不出破绽的假峰。工程上取目标频率的 5 倍以上，是给抗混叠和窗函数留余量，也让截断后的峰形更容易读。5 倍不是拍脑袋定的数字，它对应着一条实用底线：测 10 kHz 振动，采样就要 50 kHz 以上；低于这条线，频谱上出现的峰可能是混叠的产物，而不是结构真实的模态。

| 概念 | 要求 | 不满足会怎样 |
|---|---|---|
| 奈奎斯特采样 | 采样率高于目标频率 | 高频折叠成假峰 |
| 5 倍采样 | 目标频率的 5 倍以上 | 10 kHz 需 50 kHz 以上 |
| 帧率 | 远高于振动频率 | 图像序列混叠 |
| 同步 | 激励与图像时间戳对齐 | 相位与衰减错乱 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 高频振动采集 | 高速相机，帧率远高于振动频率 | 完整图像序列 |
| 避免混叠 | 采样率 5 倍以上 | 10 kHz 用 50 kHz 以上 |
| 抑制泄漏 | 汉宁窗 | 峰形干净 |
| 邻近峰分辨 | 0.01 Hz 分辨率 | 密集峰可分 |
| 宽带模态扫描 | 随机激励 | 0–5 kHz 模态一次扫出 |
| 低频模态聚焦 | 阶跃激励 | 100 Hz 以下，信噪比提升 40% |
| 密集模态分离 | 频域分解法 | 32 阶模态可拆 |

<a id="chinese-section-4"></a>

## 帧率与采样率：避免混叠的底线

帧率与采样率守的是不同环节。相机以远高于振动频率的帧率记录表面运动，满足奈奎斯特采样定理；采样率按目标频率的 5 倍以上设定，测 10 kHz 振动就配 50 kHz 以上的采样。两者任意一个低于底线，后果都是混叠：高频成分折叠到低频，FRF 或 PSD 上多出几个看似合理的峰，若不回到采集阶段核对，很容易把它们当成结构模态。采集前先算清目标频率上限，再倒推帧率与采样；先算后采，比事后补救省事。

| 参数 | 设定 | 目的 |
|---|---|---|
| 帧率 | 远高于振动频率 | 满足奈奎斯特 |
| 采样率 | 目标频率的 5 倍以上 | 避免混叠 |
| 示例 | 10 kHz 振动用 50 kHz 以上 | 高频模态可信 |
| 同步 | 激励、触发与时间戳对齐 | 相位可信 |

<a id="chinese-section-5"></a>

## 汉宁窗：抑制泄漏的办法

实际记录总是有限长的，截断会在频域造成频谱泄漏，让峰底抬高、邻近峰被掩住。汉宁窗的作用就是抑制这种泄漏，使 FRF 或 PSD 上的峰形更干净。窗函数要和分辨率一起看：分辨率做到 0.01 Hz，邻近峰才有分开的可能；峰形干净了，半功率带宽与峰值频率才读得准。窗函数与分辨率是一对搭档，裁掉哪一头，另一头也立不住。

| 处理 | 作用 | 配合条件 |
|---|---|---|
| 时程截断 | 取有限长记录 | 激励与记录同步 |
| 汉宁窗 | 抑制频谱泄漏 | 变换前施加 |
| 频率分辨率 | 0.01 Hz | 邻近峰可分辨 |

<a id="chinese-section-6"></a>

## 0.01 Hz 分辨率：邻近峰能不能分开

分辨率决定两个挨得近的峰能不能各自露头。分辨率做到 0.01 Hz，邻近峰才有机会分开；分辨率不够时，两阶模态会并成一个宽峰，峰值频率和带宽都读偏。密集模态让这个问题更突出：航天器太阳帆板的 32 阶模态挤在一起，普通峰值读取会糊成一片，需要频域分解法逐阶拆开。参数之间不是各自独立，改一处，其余几处都要回头核对。

| 项目 | 设定 | 影响 |
|---|---|---|
| 频率分辨率 | 0.01 Hz | 邻近峰能否分开 |
| 窗函数 | 汉宁窗 | 抑制泄漏、稳住峰形 |
| 密集模态 | 频域分解法 | 32 阶模态分离 |

<a id="chinese-section-7"></a>

## 激励方式：随机宽带与阶跃低频

激励决定能量落在哪个频段。随机激励适合 0–5 kHz 的宽带模态扫描，一次把宽带内的模态扫出来；阶跃激励把能量集中在 100 Hz 以下的低频段，信噪比提升 40%，低频模态看得更清楚。选激励要看目标：想一次覆盖宽频带，用随机激励；只关心低频几阶，阶跃激励更划算。激励频段与目标模态对不上，靠加采样率补不回来。

| 激励 | 适用频段 | 作用 |
|---|---|---|
| 随机激励 | 0–5 kHz 宽带 | 一次扫出宽带模态 |
| 阶跃激励 | 100 Hz 以下 | 信噪比提升 40% |

<a id="chinese-section-8"></a>

## 频域分解法：32 阶密集模态分离

密集模态是频域读数里最难缠的情况：几阶频率挨得很近，峰值叠在一起，靠肉眼数峰只会得到一阶模糊的宽峰。频域分解法专门处理这种局面，把密集的模态逐阶分离，航天器太阳帆板 32 阶模态就是靠它拆开的。分开是前提，读数是结果，顺序不能反；这一步不做，后面的 PolyMAX、ERA、SSI 拟合也会被混在一起的峰带偏。

| 场景 | 方法 | 结果 |
|---|---|---|
| 模态密集 | 频域分解法 | 逐阶分离 |
| 典型案例 | 航天器太阳帆板 | 32 阶模态分离 |
| 后续处理 | 取振型、估阻尼、算法拟合 | 每阶独立读取 |

<a id="chinese-section-9"></a>

## 参数之间的牵连与局限

采集参数是一套联动设置：采样率 5 倍以上避免混叠，汉宁窗抑制泄漏，0.01 Hz 分辨率分开邻近峰，随机或阶跃激励匹配目标频段，频域分解法处理密集模态；空间上还要有五万个以上测点、间距到最小特征尺寸的十分之一，才能把局部特征留在振型里。局限也要认：DIC 只看得到表面，内部模态读不到；采样不足产生的假峰在频域里看不出破绽；有限元仿真因边界条件简化，典型频率偏差超过 5%；EMA 激励点选得不当，容易丢掉局部模态。

| 问题 | 表现 | 应对 |
|---|---|---|
| 采样不足 | 假峰、峰位失真 | 采样 5 倍以上 |
| 截断泄漏 | 峰底抬高、邻近峰被掩 | 汉宁窗，0.01 Hz |
| 模态密集 | 峰叠成一片 | 频域分解法 |
| 仅测表面 | 内部模态不可见 | 结合其他测量 |
| 有限元简化 | 频率偏差＞5% | 实测数据修正 |

<a id="chinese-section-10"></a>

## 交叉核对与适用边界

参数设对没有，要靠核对来确认。DIC 数据可以与激光多普勒测振仪对比，看同一位置的位移时程、频率与振型是否吻合；实测频率还能用来修正有限元模型，某机床主轴刚度修正后，模态频率误差从 7.2% 降到 0.8%，说明模型偏差与采集误差可以分开看。时域曲线也能当旁证：波形是否平滑、衰减是否完整，往往能暴露混叠或同步问题。边界同样清楚：如果只需单点振动频率，接触式加速度计已经够用，配高速全场系统属于配置过剩；如果目标频段不高、常规帧率就能覆盖，高速配置并不划算；如果只关心稳态低阶模态，32 阶级别的密集分离也用不上。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定目标频率与密集程度

先确认关心的频率上限与模态是否密集，再定采样率、帧率、窗函数与是否需要频域分解法。

### 2. 制备散斑并同步采集

喷涂随机散斑，布置稳定照明，施加匹配频段的激励，把激励、触发与图像时间戳对齐。

### 3. 设定采样与窗函数

采样率取目标频率 5 倍以上，截断时程加汉宁窗抑制泄漏，频率分辨率做到 0.01 Hz。

### 4. 做 FFT 取 FRF 或 PSD

已知激励算 FRF，环境激励取 PSD，按 0.01 Hz 分辨率读峰值，定下各阶固有频率。

### 5. 密集段分离并核对

密集模态用频域分解法逐阶分离，再取振型与阻尼、做算法拟合，并与激光多普勒测振仪结果核对。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

频域曲线能不能读，取决于采集这一关。XTDIC 三维全场应变测量系统在这里提供的是符合采样要求的位移时程：相机帧率远高于振动频率，采样率按目标频率 5 倍以上配置，截断时程经汉宁窗处理，频率分辨率做到 0.01 Hz，密集模态交给频域分解法；五万个以上测点的时程同时喂给 FFT 与 PolyMAX、ERA、SSI 等算法。它的成立条件包括：散斑与照明在高帧率曝光下仍可匹配，激励与图像时间戳同步，采样不混叠，激励方式与目标频段匹配。

边界也要讲明：它给的是表面位移导出的频域结果，内部模态看不到；若只需要单点频率，接触式传感器更直接，全套高速采集属于多余；若目标频段不高、常规帧率足够，高速配置并不划算；若模态不密集、只做粗略定频，频域分解法这一步也可以省掉。条件不齐时，宁可回头检查采集，也不要急着解释曲线；参数与条件对上了，频域里的每个峰才有意义。

<a id="chinese-section-13"></a>

## 常见问答

### 采样率取 5 倍就够了吗，再高有什么用？

5 倍是目标频率与采样率之间的底线关系，测 10 kHz 振动就要 50 kHz 以上。再高当然更安全，但代价是数据量上升；先守住不低于 5 倍，再看是否要覆盖更高的目标频率。

### 加了汉宁窗，峰的位置会变吗？

汉宁窗是用来抑制截断造成的频谱泄漏，让峰形更干净，配合 0.01 Hz 分辨率读峰。窗函数本身不改变结构的固有频率，但如果分辨率不够或采样混叠，读到的峰位本来就不对。

### 密集模态为什么不能直接数峰值？

几阶频率挨得近时，峰值会叠成一个宽峰，直接数只能数出一阶。航天器太阳帆板 32 阶模态就是密集模态的例子，要靠频域分解法逐阶分离后，再读频率、振型与阻尼。

<a id="chinese-section-14"></a>

## 结语

采样率、窗函数、分辨率与激励方式，看起来是采集阶段的小设置，实际决定了频域曲线能读到什么。5 倍采样防混叠，汉宁窗抑泄漏，0.01 Hz 分辨率分开邻近峰，随机与阶跃激励各管一段频段，频域分解法处理 32 阶这样的密集模态。采集参数定得对，频域曲线才读得下去。参数与条件配齐，频域里的峰才可信；缺一项，曲线就会给出好看的错答案。把这些参数和前提一起交代清楚，再谈频域读数才踏实。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析准确识别模态参数](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Sampling rate, windows and frequency-domain decomposition: 5 times sampling, 0.01 Hz and dense modes

## Contents

- [Executive answer](#english-section-1)
- [Nyquist and 5 times sampling](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Frame rate and sampling rate: the anti-aliasing floor](#english-section-4)
- [Hanning window: suppressing leakage](#english-section-5)
- [0.01 Hz resolution: separating neighbours](#english-section-6)
- [Excitation: random wideband and step low band](#english-section-7)
- [Frequency-domain decomposition: 32 dense modes](#english-section-8)
- [Interactions and limits](#english-section-9)
- [Cross-checking and boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Frequency-domain peaks are largely decided at capture. Frame rate stays far above vibration to meet the Nyquist sampling theorem, and sampling runs above 5 times the target, so 10 kHz vibration needs 50 kHz or more; below that, high content aliases into false peaks. A Hanning window suppresses leakage from truncation at 0.01 Hz resolution, letting neighbouring peaks separate. Random excitation suits wideband scanning from 0 to 5 kHz; step excitation focuses below 100 Hz and raises signal-to-noise ratio by 40%. Dense modes go to frequency-domain decomposition, which separated 32 modes of a spacecraft solar array. These settings serve FFT, FRF and PSD.

<a id="english-section-2"></a>

## Nyquist and 5 times sampling

The Nyquist sampling theorem requires sampling above the target frequency, or high content folds into false peaks with no visible flaw. In practice 5 times the target leaves margin for anti-aliasing and windowing: 10 kHz vibration means 50 kHz or more. Below that floor, a spectral peak may be an aliasing product.

| Concept | Requirement | If missed |
|---|---|---|
| Nyquist sampling | Sampling above target frequency | High content folds into false peaks |
| 5 times sampling | Above 5 times target | 10 kHz needs 50 kHz |
| Frame rate | Far above vibration | Image sequence aliases |
| Sync | Excitation and image timestamps aligned | Phase and decay scrambled |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| High-frequency capture | High-speed camera, frame rate far above vibration | Complete image sequence |
| Anti-aliasing | Sampling above 5 times | 10 kHz uses 50 kHz or more |
| Leakage control | Hanning window | Clean peak shape |
| Neighbour separation | 0.01 Hz resolution | Dense peaks resolved |
| Wideband sweep | Random excitation | 0–5 kHz modes in one pass |
| Low-band focus | Step excitation | Below 100 Hz, signal-to-noise up 40% |
| Dense mode separation | Frequency-domain decomposition | 32 modes separable |

<a id="english-section-4"></a>

## Frame rate and sampling rate: the anti-aliasing floor

Frame rate and sampling rate guard different steps. The camera records far above the vibration frequency, meeting Nyquist; sampling is set above 5 times the target, 50 kHz or more for 10 kHz vibration. Either below its floor causes aliasing: high content folds down and extra plausible peaks appear on FRF or PSD. 

| Parameter | Setting | Purpose |
|---|---|---|
| Frame rate | Far above vibration | Meets Nyquist |
| Sampling rate | Above 5 times target | Avoids aliasing |
| Example | 10 kHz uses 50 kHz or more | Trustworthy high modes |
| Sync | Excitation, trigger, timestamps aligned | Trustworthy phase |

<a id="english-section-5"></a>

## Hanning window: suppressing leakage

Records are finite, and truncation causes spectral leakage that raises the peak floor and masks neighbours. A Hanning window suppresses that leakage, leaving FRF or PSD peaks clean. At 0.01 Hz resolution neighbouring peaks can separate, and clean shapes let peak frequency and half-power bandwidth be read.

| Step | Action | Condition |
|---|---|---|
| Truncate | Take a finite record | Excitation and recording synced |
| Hanning window | Suppress spectral leakage | Applied before transform |
| Resolution | 0.01 Hz | Neighbouring peaks resolved |

<a id="english-section-6"></a>

## 0.01 Hz resolution: separating neighbours

Resolution decides whether two close peaks show separately. At 0.01 Hz they can; below that, two modes merge into one broad peak and peak frequency and bandwidth drift. Dense modes sharpen the problem: 32 modes of a spacecraft solar array crowd together, so frequency-domain decomposition splits them order by order.

| Item | Setting | Effect |
|---|---|---|
| Frequency resolution | 0.01 Hz | Neighbours separate |
| Window | Hanning window | Leakage suppressed, shape steady |
| Dense modes | Frequency-domain decomposition | 32 modes separated |

<a id="english-section-7"></a>

## Excitation: random wideband and step low band

Excitation decides where energy lands. Random excitation suits wideband scanning from 0 to 5 kHz in one pass; step excitation concentrates energy below 100 Hz and raises signal-to-noise ratio by 40%. 

| Excitation | Band | Role |
|---|---|---|
| Random | 0–5 kHz wideband | Wideband modes in one pass |
| Step | Below 100 Hz | Signal-to-noise up 40% |

<a id="english-section-8"></a>

## Frequency-domain decomposition: 32 dense modes

Dense modes are the hardest case: several frequencies sit close, peaks overlap, and counting gives one blurred hump. Frequency-domain decomposition splits them order by order, as with 32 modes of a spacecraft solar array. Only after splitting can each frequency, mode shape and damping be read separately.

| Case | Method | Result |
|---|---|---|
| Dense modes | Frequency-domain decomposition | Order-by-order split |
| Example | Spacecraft solar array | 32 modes separated |
| Next step | Mode shapes, damping, fitting | Independent per-order reading |

<a id="english-section-9"></a>

## Interactions and limits

Capture settings move together: sampling above 5 times avoids aliasing, a Hanning window at 0.01 Hz keeps peaks readable, random or step excitation matches the band, and frequency-domain decomposition handles dense modes; spatially, more than fifty thousand measurement points at one tenth of the smallest feature keep local detail. Limits remain: DIC sees the surface only, aliased false peaks look flawless in a spectrum, finite element simulation simplifies boundary conditions with typical deviation above 5%, and EMA with a poor excitation point loses local modes.

| Problem | Symptom | Response |
|---|---|---|
| Under-sampling | False peaks, shifted frequency | Sample above 5 times |
| Truncation leakage | Raised floor, masked neighbours | Hanning window, 0.01 Hz |
| Dense modes | Peaks merged | Frequency-domain decomposition |
| Surface only | Internal modes invisible | Other measurement |
| Simplified simulation | Deviation above 5% | Measured data update |

<a id="english-section-10"></a>

## Cross-checking and boundaries

Whether settings are right shows in cross-checks. DIC data can be compared with a laser Doppler vibrometer at the same points for history, frequency and mode shape; measured frequencies update models, as on a machine tool spindle where stiffness correction cut frequency error from 7.2% to 0.8%.  For single-point frequency, a contact accelerometer suffices and the high-speed full-field setup is redundant; for a low band a standard frame rate covers, the high-speed configuration is not worth it.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix target frequency and density

Confirm the upper frequency and whether modes are dense, then set sampling, frame rate and window.

### 2. Prepare speckle and capture in sync

Apply random speckle and stable lighting, excite for the band, align excitation, trigger and timestamps.

### 3. Set sampling and window

Sample above 5 times the target and apply a Hanning window to truncated histories at 0.01 Hz.

### 4. Run FFT for FRF or PSD

Compute FRF for known excitation or PSD for ambient, read peaks at 0.01 Hz, fix natural frequencies.

### 5. Split dense bands and verify

Use frequency-domain decomposition for dense modes, read shapes and damping, fit, then cross-check.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Whether a spectrum can be read depends on capture. The XTDIC 3D full-field strain measurement system supplies histories that meet sampling needs: frame rate far above vibration, sampling above 5 times the target, truncated records windowed at 0.01 Hz resolution, dense modes handled by frequency-domain decomposition, and more than fifty thousand measurement points feeding FFT and PolyMAX, ERA or SSI. Conditions include speckle and lighting holding at high frame rate exposure, synchronised excitation and timestamps, no aliasing, and excitation matched to the band.

The boundary: it returns frequency-domain results from surface displacement, not internal modes; for single-point frequency a contact sensor is more direct and a full high-speed setup is redundant; for a low band a standard frame rate suffices and the high-speed configuration is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Is 5 times sampling enough, and what does more buy?

5 times is the floor between target frequency and sampling: 10 kHz vibration needs 50 kHz or more. Higher is safer but raises data volume; hold 5 times first, then check the higher target.

### Does a Hanning window move the peak?

It suppresses leakage from truncation and keeps peak shapes clean at 0.01 Hz. The window does not change natural frequency, but poor resolution or aliasing already puts the peak in the wrong place.

### Why not simply count peaks for dense modes?

When frequencies sit close, peaks merge into one broad hump. The 32 modes of a spacecraft solar array are such a case; decomposition splits them before frequency, shape and damping are read.

<a id="english-section-14"></a>

## Conclusion

Sampling rate, window, resolution and excitation look like small capture settings, yet they decide what a spectrum can show. 5 times sampling stops aliasing, a Hanning window stops leakage, 0.01 Hz separates neighbours, and frequency-domain decomposition handles 32 dense modes. State settings and premises together before trusting a frequency reading.

<a id="english-section-15"></a>

## References

[DIC technology for accurate modal parameter identification in vibration modal analysis](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
