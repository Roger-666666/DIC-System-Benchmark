# 阻尼比三种估法：对数衰减、半功率带宽与算法拟合

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 阻尼比是模态参数里较难估准的一个：时域看衰减，频域看峰宽，算法做整体拟合。三条路各有适用条件，也各有被采集误差带偏的时候。本文把三种估法拆开，再讲怎么互相核对。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [阻尼比在模态参数里的位置](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [时域估法：对数衰减法](#chinese-section-4)
- [频域估法：半功率带宽法](#chinese-section-5)
- [算法拟合：PolyMAX、ERA 与 SSI](#chinese-section-6)
- [三种估法的适用条件](#chinese-section-7)
- [哪些采集因素会把阻尼带偏](#chinese-section-8)
- [交叉核对：让三种估法互证](#chinese-section-9)
- [局限与不适用场景](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

模态分析本质上是在求质量、阻尼、刚度三个矩阵，阻尼比与固有频率、振型一起构成一阶模态的完整描述。DIC 拿到位移时程后，阻尼比有三条估法：时域用对数衰减法，在自由衰减响应上按相邻周期的幅值衰减比例计算；频域用半功率带宽法，在 FRF 共振峰附近看幅值降到一半处的频率宽度；把多点时域或频域数据送进 PolyMAX、ERA、SSI，让算法同时拟合频率、阻尼比与振型。三条路前提不同：对数衰减要干净的自由衰减，半功率带宽要峰相对孤立且分辨率到 0.01 Hz，算法拟合要多点数据且不混叠。采集端的同步、噪声、采样率与窗函数，决定这三条路走得多稳。核对靠互证与外部参考，比如与激光多普勒测振仪对比。

<a id="chinese-section-2"></a>

## 阻尼比在模态参数里的位置

模态分析说到底是在解质量、阻尼、刚度三个矩阵，固有频率、振型、阻尼比对应这组矩阵的不同侧面：频率说结构在什么频段振，振型说它怎么变形，阻尼比说振动衰减得多快。阻尼比难估，是因为它对噪声、同步与截断比对频率更敏感，幅值稍有起伏，衰减比或峰宽就跟着变。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 完整衰减段 | 高速相机与冲击锤 | 位移-时间曲线 |
| 干净的共振峰 | 已知激励加 FFT | FRF 峰形 |
| 多阶同时拟合 | 五万个以上测点 | PolyMAX、ERA、SSI 输入 |
| 避免混叠 | 采样率 5 倍以上 | 10 kHz 振动用 50 kHz 以上 |
| 峰宽分辨 | 汉宁窗 | 0.01 Hz 分辨率 |
| 相位与衰减可信 | 激励与图像同步 | 时域与频域结果一致 |

<a id="chinese-section-4"></a>

## 时域估法：对数衰减法

对数衰减法用的是自由衰减响应。冲击锤敲一下，让结构不受持续激励地自由振动，位移-时间曲线上每个周期比上一个周期小一点，按相邻周期的幅值比就能算出阻尼。这条路看得见摸得着，设备也简单，但它挑数据：衰减段要干净，信噪比要够，模态不能挤在一起。振型耦合时，曲线上叠着好几阶衰减，按单一指数去算就会偏；噪声大了，尾部小幅值段更不能用来取比值。

| 步骤 | 做法 | 条件 |
|---|---|---|
| 施加激励 | 冲击锤敲击 | 单一或主导模态被激起 |
| 记录响应 | 位移-时间曲线 | 帧率满足采样要求 |
| 取相邻周期幅值 | 逐周期读峰值 | 衰减段干净、无混叠 |
| 计算阻尼 | 按幅值衰减比例 | 曲线接近单阶自由衰减 |

<a id="chinese-section-5"></a>

## 频域估法：半功率带宽法

半功率带宽法看的是 FRF 共振峰的形状。在固有频率附近，幅值从峰值降到一半处对应两个频率点，两点之间的宽度就是带宽，带宽相对中心频率越宽，阻尼越大。这条路依赖峰形完整：峰与相邻峰要分得开，信噪比要够，频率分辨率要到 0.01 Hz。模态密集时，两个峰叠在一起，带宽量不准，得先用频域分解法把密集模态拆开，航天器太阳帆板 32 阶模态分离靠的就是这类处理。

| 输入 | 依据 | 条件 |
|---|---|---|
| FRF | 共振峰半功率处带宽 | 峰孤立、噪声低 |
| 频率轴 | 峰值频率位置 | 分辨率 0.01 Hz |
| 密集段 | 频域分解法先分离 | 32 阶模态可拆 |

<a id="chinese-section-6"></a>

## 算法拟合：PolyMAX、ERA 与 SSI

比前两种单点、单峰的估法更完整的，是把全场多点的时域或频域数据一起送进成熟算法，典型如 PolyMAX、ERA、SSI。算法不止算阻尼，而是把频率、阻尼比与振型同时拟合出来，多点数据相互约束，不必依赖某一个峰或某一段衰减。它的前提是输入可靠：时程有混叠、相位错位，或频域曲线受泄漏干扰，算法会把错误一并拟合进阻尼里。测点足够密时，这种整体拟合的优势才明显，五万个以上测点、间距细到最小特征尺寸的十分之一，给算法提供了充分的约束。

| 算法 | 常用域 | 输入 | 同时输出 |
|---|---|---|---|
| PolyMAX | 频域 | 多点频响 | 频率、阻尼、振型 |
| ERA | 时域 | 冲击或自由衰减响应 | 频率、阻尼、振型 |
| SSI | 时域 | 环境激励响应 | 频率、阻尼、振型 |

<a id="chinese-section-7"></a>

## 三种估法的适用条件

三种估法不是谁替代谁，而是各管一段。对数衰减法适合冲击后能拿到完整自由衰减、且某一阶明显主导的场合；半功率带宽法适合 FRF 上共振峰相对孤立、频率分辨率足够的场合；算法拟合适合多点数据齐全、需要同时拿到多阶频率、阻尼与振型的场合。实际试验里常常两两搭着用：时域记录自由衰减，频域看峰形，再用算法做整体拟合。

| 估法 | 所处域 | 输入 | 适用 | 风险 |
|---|---|---|---|---|
| 对数衰减法 | 时域 | 自由衰减曲线 | 单阶主导、衰减干净 | 噪声、模态耦合 |
| 半功率带宽法 | 频域 | FRF 共振峰 | 峰孤立、分辨率足够 | 密集模态重叠 |
| 算法拟合 | 时域或频域 | 多点数据 | 多阶同时识别 | 输入混叠或相位错位 |

<a id="chinese-section-8"></a>

## 哪些采集因素会把阻尼带偏

阻尼读数对采集条件格外敏感。一是同步：激励、触发与图像时间戳对不齐，时域衰减起点和频域相位都会错，阻尼跟着偏。二是采样与混叠：采样率取目标频率的 5 倍以上，测 10 kHz 振动要 50 kHz 以上，不足时高频混叠，衰减曲线和峰形都失真。三是截断与泄漏：加汉宁窗抑制频谱泄漏，分辨率做到 0.01 Hz，半功率带宽才量得准。四是激励方式：随机激励适合 0–5 kHz 宽带模态扫描，阶跃激励聚焦 100 Hz 以下低频段，信噪比提升 40%，选对激励，衰减段和峰形都会干净很多。密集模态还要靠频域分解法先分离，32 阶模态的案例说明，不拆开就谈不上逐阶阻尼。

<a id="chinese-section-9"></a>

## 交叉核对：让三种估法互证

同一批数据，三种估法给出的阻尼比应大致对得上。对数衰减法与半功率带宽法可以互相参照：一个看时域衰减，一个看频域峰宽，方法不同、出错方式也不同，结果接近说明数据可靠；差得远，多半是某条路的前提没满足。外部核对则靠参考测量，DIC 数据可以与激光多普勒测振仪对比位移时程、频率与阻尼；实测结果还能用来修正有限元模型，某机床主轴刚度修正后，模态频率误差从 7.2% 降到 0.8%，说明模型偏差与识别偏差可以分开看。三者对不上时，先查同步与信噪比，再查分辨率与算法设置。

<a id="chinese-section-10"></a>

## 局限与不适用场景

阻尼估计的局限，一半来自 DIC 本身，一半来自传统方法的通病。DIC 只看得到表面位移，内部模态及其阻尼读不到；阻尼对噪声和同步最敏感，采集链路的任何松动都会体现在结果里。传统方法也有坑：有限元仿真因边界条件简化，典型频率偏差超过 5%，阻尼参数更需要实测标定；实验模态分析（EMA）激励点选择不当容易丢掉局部模态。另外，如果试验只关心固有频率，估阻尼并非必要；如果内部模态才是主要矛盾，表面位移数据也替代不了内部测量。

| 局限来源 | 表现 | 应对 |
|---|---|---|
| 仅测表面 | 内部模态阻尼不可见 | 结合其他测量 |
| 噪声与同步 | 阻尼离散、可重复性差 | 控制信噪比、对齐触发 |
| 采样不足 | 混叠、衰减与峰形失真 | 采样 5 倍以上 |
| 有限元简化 | 频率偏差＞5%，阻尼靠猜 | 实测数据标定 |
| EMA 激励点不当 | 局部模态丢失 | 全场多点测量 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 选激励并同步采集

按目标频段选冲击锤、激振器或环境激励，把激励信号、相机触发与图像时间戳对齐。

### 2. 解算位移时程

从图像序列解出各点位移，检查波形有无混叠、衰减段是否完整、起跳是否与激励同步。

### 3. 时域估阻尼

挑单阶主导、衰减干净的点，用对数衰减法按相邻周期幅值比计算阻尼比。

### 4. 频域估阻尼

对选定点做 FFT 取 FRF，在共振峰附近用半功率带宽法计算，密集段先用频域分解法分离。

### 5. 拟合与核对

把多点数据送进 PolyMAX、ERA、SSI 同时拟合，与两种单点估法及激光多普勒测振仪结果对照。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

阻尼估不准，往往不是算法不聪明，而是位移时程本身不够干净。XTDIC 三维全场应变测量系统提供的是可复核的位移数据：高速相机追踪表面散斑，子区匹配解出各点位移时程，五万个以上测点的数据既能看自由衰减曲线，也能做 FFT 得到 FRF，还能送进 PolyMAX、ERA、SSI 同时拟合频率、阻尼比与振型。成立条件包括：表面散斑稳定，照明在高帧率曝光下足够，激励与图像时间戳同步，采样率对目标频率留出 5 倍以上余量，并按 0.01 Hz 分辨率与汉宁窗处理截断。

边界同样明确：它给的是表面位移导出的阻尼估计，内部模态的阻尼读不到；如果只需要固有频率，估阻尼这一步可以省掉，不必为它专门配高速全场测量；如果目标频段不高、只需低阶模态的粗略阻尼，常规帧率与较稀测点就能应付，上高速配置并不划算。把这些前提和边界摆明，三种估法得到的数才值得相信。

<a id="chinese-section-13"></a>

## 常见问答

### 三种估法结果不一致，先信哪一个？

先看哪种估法的前提满足得最好：有干净的自由衰减就信对数衰减，FRF 峰孤立且分辨率够就信半功率带宽，多点数据齐全就看算法拟合。三者都不满足时，先别急着取舍，回去查同步与信噪比。

### 阻尼比为什么每次试验都不太一样？

阻尼对噪声、同步和截断最敏感，小幅值段的衰减比值尤其容易被噪声带偏。保持散斑、照明、激励与采样条件一致，再用两种方法互证，波动会小很多。

### 只有频域数据，还能用对数衰减法吗？

不能。对数衰减法要在时域自由衰减曲线上取相邻周期幅值比，没有位移-时间曲线就做不了。频域数据只能走半功率带宽或算法拟合这两条路。

<a id="chinese-section-14"></a>

## 结语

阻尼比的三条估法，分别对应时域衰减、频域峰宽与多点整体拟合，各有各的适用条件，也各有各的脆弱处。DIC 的价值在于同一份位移时程可以同时供三条路使用，让它们互相核对。先守住同步、采样、窗函数与激励方式这些前置条件，再谈阻尼精度，才不会把采集误差误读成结构特性。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析准确识别模态参数](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Three ways to estimate damping: logarithmic decrement, half-power bandwidth and fitting

## Contents

- [Executive answer](#english-section-1)
- [Where damping sits among modal parameters](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Time domain: logarithmic decrement](#english-section-4)
- [Frequency domain: half-power bandwidth](#english-section-5)
- [Algorithm fitting: PolyMAX, ERA and SSI](#english-section-6)
- [When each method applies](#english-section-7)
- [Capture factors that bias damping](#english-section-8)
- [Cross-checking the three estimates](#english-section-9)
- [Limits and unsuitable cases](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Modal analysis solves mass, damping and stiffness matrices, and damping ratio completes natural frequency and mode shape. From DIC histories, damping has three routes: the logarithmic decrement from amplitude ratios between free-decay cycles, the half-power bandwidth from where an FRF peak drops to half, and PolyMAX, ERA or SSI fitting frequency, damping and mode shape jointly. Premises differ: clean free decay, an isolated peak at 0.01 Hz resolution, or dense multi-point data without aliasing. Sync, noise, sampling and windows decide how steady these routes are.

<a id="english-section-2"></a>

## Where damping sits among modal parameters

Modal analysis solves mass, damping and stiffness matrices. Frequency says where it vibrates, mode shape how it deforms, damping how fast vibration dies. It is the hardest because noise, sync and truncation move it more: a small ripple in amplitude shifts the decay ratio or peak width.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Full decay segment | High-speed camera, impact hammer | Displacement-time curve |
| Clean resonance peak | Known excitation plus FFT | FRF peak |
| Joint fit | More than fifty thousand measurement points | PolyMAX, ERA, SSI |
| No aliasing | Sampling above 5 times | 10 kHz uses 50 kHz or more |
| Peak width | Hanning window | 0.01 Hz resolution |
| Trustworthy phase | Synchronised excitation | Time and frequency agree |

<a id="english-section-4"></a>

## Time domain: logarithmic decrement

The logarithmic decrement uses free decay. One hammer tap leaves the structure vibrating freely, and each cycle on the displacement-time curve is smaller than the last; damping follows from the amplitude ratio between adjacent cycles. The route is picky: decay must be clean, signal-to-noise sufficient, modes not crowded. Coupled modes stack several decays on one curve, and a noisy tail cannot supply ratios.

| Step | Action | Condition |
|---|---|---|
| Excite | Hammer tap | One dominant mode excited |
| Record | Displacement-time curve | Frame rate sufficient |
| Read | Adjacent cycle amplitudes | Clean decay, no aliasing |
| Compute | Amplitude decay ratio | Near single-mode decay |

<a id="english-section-5"></a>

## Frequency domain: half-power bandwidth

The half-power bandwidth reads an FRF resonance peak. Where amplitude drops to half its peak value at two frequency points, the width between them is the bandwidth; wider relative to centre frequency means higher damping. The route needs separated neighbours, sufficient signal-to-noise and 0.01 Hz resolution. Dense peaks overlap, so frequency-domain decomposition separates them first, as with 32 modes of a spacecraft solar array.

| Input | Basis | Condition |
|---|---|---|
| FRF | Width at half power | Isolated peak, low noise |
| Frequency axis | Peak position | 0.01 Hz resolution |
| Dense band | Frequency-domain decomposition first | 32 modes separable |

<a id="english-section-6"></a>

## Algorithm fitting: PolyMAX, ERA and SSI

Feeding multi-point time or frequency data into PolyMAX, ERA or SSI is more complete than single-point estimates. They fit frequency, damping ratio and mode shape together, with points constraining each other, so no single peak or decay carries the result. Reliable input is the premise: aliased histories, shifted phase or leaky spectra get fitted into damping too.

| Algorithm | Domain | Input | Joint output |
|---|---|---|---|
| PolyMAX | Frequency | Multi-point FRF | Frequency, damping, shape |
| ERA | Time | Impact or decay response | Frequency, damping, shape |
| SSI | Time | Ambient response | Frequency, damping, shape |

<a id="english-section-7"></a>

## When each method applies

The three methods each cover a range. Logarithmic decrement suits clean free decay with one dominant mode; half-power bandwidth an isolated peak with enough resolution; fitting complete multi-point data for several modes. In practice: record free decay, inspect peak shape, fit jointly.

| Method | Domain | Input | Applies when | Risk |
|---|---|---|---|---|
| Logarithmic decrement | Time | Free decay curve | One dominant mode, clean decay | Noise, mode coupling |
| Half-power bandwidth | Frequency | FRF resonance peak | Isolated peak, enough resolution | Dense peaks overlap |
| Algorithm fitting | Time or frequency | Multi-point data | Several modes at once | Aliased or phase-shifted input |

<a id="english-section-8"></a>

## Capture factors that bias damping

Damping reads are sensitive to capture. Misaligned excitation, trigger and timestamps shift decay start and phase. Sampling above 5 times the target, 50 kHz or more for 10 kHz vibration, keeps high content from folding into decay curves and peaks. A Hanning window at 0.01 Hz resolution lets bandwidth be measured. Random excitation suits wideband scanning from 0 to 5 kHz; step excitation concentrates energy below 100 Hz and raises signal-to-noise ratio by 40%. Dense modes need frequency-domain decomposition first, as with 32 orders.

<a id="english-section-9"></a>

## Cross-checking the three estimates

On one dataset the three estimates should agree. Logarithmic decrement and half-power bandwidth reference each other: one watches time decay, the other peak width, so close results reassure and large gaps point to a broken premise. DIC data can be compared with a laser Doppler vibrometer, and measured results update finite element models, as on a machine tool spindle where stiffness correction cut frequency error from 7.2% to 0.8%. When results disagree, check sync and signal-to-noise first.

<a id="english-section-10"></a>

## Limits and unsuitable cases

Limits come from DIC and shared habits. DIC sees surface displacement, so internal modes and their damping stay invisible; damping is the most noise- and sync-sensitive parameter. Finite element simulation simplifies boundary conditions with typical frequency deviation above 5%, and its damping needs measured calibration; EMA with a poor excitation point loses local modes. 

| Source | Symptom | Response |
|---|---|---|
| Surface only | Internal damping invisible | Other measurement |
| Noise and sync | Scattered, poorly repeatable damping | Control signal-to-noise, align trigger |
| Under-sampling | Aliasing, distorted decay and peaks | Sample above 5 times |
| Simplified simulation | Deviation above 5%, guessed damping | Calibrate with measured data |
| Poor EMA excitation point | Local modes lost | Full-field points |

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Excite and capture in sync

Pick hammer, shaker or ambient excitation for the band, and align excitation, trigger and timestamps.

### 2. Solve histories

Solve point histories and check for aliasing, complete decay and start alignment.

### 3. Estimate damping in time

Choose points with one dominant mode and clean decay; compute the logarithmic decrement from adjacent amplitude ratios.

### 4. Estimate damping in frequency

Run FFT for FRF and apply the half-power bandwidth near the peak, using frequency-domain decomposition for dense bands.

### 5. Fit and cross-check

Fit multi-point data with PolyMAX, ERA or SSI, then compare against single-point estimates and a reference sensor.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Poor damping often comes from an unclean history, not a weak algorithm. The XTDIC 3D full-field strain measurement system supplies checkable displacement data: a high-speed camera tracks surface speckle, subset matching solves point histories, and more than fifty thousand measurement points serve decay curves, FFT for FRF, and joint fitting with PolyMAX, ERA or SSI. Conditions include stable speckle, short-exposure lighting, synchronised excitation and timestamps, sampling above 5 times the target, and truncation handled at 0.01 Hz with a Hanning window.

The boundary: it returns damping from surface displacement, not internal modes; if frequency is all you need, damping estimation and a dedicated setup are unnecessary; if the band is low and rough damping suffices, a standard frame rate and sparser points cope and the high-speed setup is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### If the three estimates disagree, which one to trust?

Trust the method whose premise is best met: clean free decay, an isolated peak with enough resolution, or complete multi-point data. If none is met, check sync and signal-to-noise first.

### Why does damping vary from test to test?

Damping is most sensitive to noise, sync and truncation, and a noisy tail skews amplitude ratios. Keep speckle, lighting, excitation and sampling consistent, and cross-check two methods.

### Can frequency data alone feed the logarithmic decrement?

No. It needs a time-domain free-decay curve for adjacent amplitude ratios; frequency data allows only half-power bandwidth or fitting.

<a id="english-section-14"></a>

## Conclusion

The three damping estimates correspond to time decay, frequency peak width and joint fitting, each with its own premises and weak spots. DIC lets one displacement history serve all three, so they check each other. Hold synchronisation, sampling, window and excitation first, or capture error will be misread as structural behaviour.

<a id="english-section-15"></a>

## References

[DIC technology for accurate modal parameter identification in vibration modal analysis](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
