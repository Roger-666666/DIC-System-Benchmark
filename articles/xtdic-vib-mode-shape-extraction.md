# 振型提取：振幅与相对相位怎么拼出全场振型

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 振型图不是某一帧的变形照片，而是在固有频率处把各点振幅与相对相位对齐后拼出的空间分布。本文讲 DIC 怎么拼位移振型与应变模态振型，以及测点密度为何决定能看见多细的结构。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [振型是怎么拼出来的](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [振幅：各点在固有频率处动多大](#chinese-section-4)
- [相对相位：决定往哪边动](#chinese-section-5)
- [位移振型与应变模态振型](#chinese-section-6)
- [测点密度：五万个以上测点与十分之一间距](#chinese-section-7)
- [振型从哪里来：FFT、PSD 与拟合算法](#chinese-section-8)
- [局限与常见误判](#chinese-section-9)
- [振型怎么核对](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

振型提取被看作 DIC 在振动模态分析里的强项，原理不神秘：锁定某一阶固有频率，把全部测点在该频率处的振动幅值取出来，幅值来自 FFT 或 PSD，再配上各点在同一频率处的相对相位，幅值定振多大、相位定往哪边，拼起来就是全场位移振型。对位移数据再作处理，还能得到应变模态振型，后者对局部应变集中更敏感。能拼出多细的振型取决于测点：表面可给出五万个以上测点的位移时程，间距能达到结构最小特征尺寸的十分之一，汽车板件上 5 mm 的焊点振动也能分辨。多点数据送进 PolyMAX、ERA、SSI，也能把频率、阻尼比与振型一起拟合出来。成立条件是同步与信噪比不破坏相位关系；边界是只看得到表面，内部振型读不到。

<a id="chinese-section-2"></a>

## 振型是怎么拼出来的

一张振型图看起来像结构在某个瞬间的变形，实际由两组数拼成：每个测点的振幅，以及每个测点在同一频率处的相对相位。振幅回答动多大，相位回答往哪边动，缺一组，空间形状就立不起来。DIC 的做法是先拿到全场位移时程，再在固有频率处把这两组数取齐。所以振型的质量，取决于时程解算、频率选取与相位保持这三件事。

| 拼图要素 | 来源 | 决定什么 |
|---|---|---|
| 各点幅值 | FFT 或 PSD 在该频率的取值 | 振动的大小 |
| 相对相位 | 同一频率下的相位 | 振动的方向 |
| 测点集合 | 五万个以上测点 | 振型的连续性 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 全场位移振型 | 高速相机与表面散斑 | 各点位移时程 |
| 面外振型分量 | 立体或三维 DIC | Z 向位移 |
| 幅值读取 | FFT 或 PSD | 固有频率处幅值 |
| 相位可信 | 激励与图像同步 | 相对相位 |
| 应变模态振型 | 位移数据处理 | 应变场分布 |
| 细节分辨 | 测点间距为最小特征尺寸的十分之一 | 焊点级特征可辨 |

<a id="chinese-section-4"></a>

## 振幅：各点在固有频率处动多大

振幅告诉你在选定的固有频率上，每个测点各动多远。它从 FFT 或 PSD 上该频率处的取值来，所以选对峰很要紧：分辨率做到 0.01 Hz，邻近的两个峰才不至于取串；密集模态下普通峰读会糊在一起，要用频域分解法逐阶拆开，航天器太阳帆板 32 阶模态分离就是例子。幅值取错一阶，拼出来的振型轮廓就张冠李戴。取值时宁可在密集段多花时间拆分，也不要把两阶的幅值混在一起。

| 步骤 | 做法 | 注意 |
|---|---|---|
| 定频 | 在 FRF 或 PSD 上找峰 | 分辨率 0.01 Hz |
| 取幅值 | 读该频率处 FFT 或 PSD 的值 | 别取到邻近峰 |
| 密集段 | 用频域分解法 | 32 阶模态分离 |

<a id="chinese-section-5"></a>

## 相对相位：决定往哪边动

相位决定方向。相位一致的点同向振动，相位相反的点反向振动；同一阶振型里，各点幅值有大小，方向则由相对相位决定。相位也是最容易被破坏的量：激励与图像没同步、噪声偏大、采样不足造成混叠，都会让相位错乱，而此时振幅看着可能还正常，拼出的振型却已经扭曲。所以振型质量不只取决于幅值精度，也取决于整条链路的同步与信噪比。

| 相位状态 | 含义 | 被什么破坏 |
|---|---|---|
| 同相 | 各点同向振动 | 同步误差 |
| 反相 | 各点反向振动 | 噪声 |
| 错乱 | 振型扭曲 | 混叠、触发不同步 |

<a id="chinese-section-6"></a>

## 位移振型与应变模态振型

同样是振型，位移振型和应变模态振型看的东西不一样。位移振型由固有频率处的幅值与相对相位拼成，反映整体变形形态；应变模态振型由位移数据再作处理得到，对局部应变集中更敏感。两者都来自表面测量，都依赖测点密度：测点够密，应变场才连续，局部细节才留得住。应变模态振型的用处正在这里，它把局部应变集中放大给读数；但它同样只来自表面，内部应变读不到。

| 类型 | 来源 | 看什么 |
|---|---|---|
| 位移振型 | 各点幅值与相对相位 | 整体变形形态 |
| 应变模态振型 | 位移数据处理 | 局部应变集中 |
| 共同前提 | 五万个以上测点 | 空间连续 |

<a id="chinese-section-7"></a>

## 测点密度：五万个以上测点与十分之一间距

测点密度直接决定振型的空间分辨率。DIC 表面可给出五万个以上测点的位移时程，测点间距能达到结构最小特征尺寸的十分之一，汽车板件上 5 mm 的焊点振动因此能被分辨出来。测点稀，局部模态和细节容易被平均掉；测点密，幅值与相位才有足够多的采样点去勾勒形状。振型是一点一点拼出来的，拼图的颗粒度就是测点间距。

| 测点指标 | 设定 | 例子 |
|---|---|---|
| 测点数 | 五万个以上测点 | 全场连续位移 |
| 测点间距 | 最小特征尺寸的十分之一 | 汽车板件 5 mm 焊点 |
| 单点输出 | 位移时程 | 幅值与相位 |

<a id="chinese-section-8"></a>

## 振型从哪里来：FFT、PSD 与拟合算法

振型的原料是各点在固有频率处的幅值与相位，来源有两条。第一条是变换：对选定点位移时程做 FFT 得到 FRF 或 PSD，在某阶峰处取幅值，相位也从同一份变换结果里读。第二条是拟合：把多点时域或频域数据送进 PolyMAX、ERA、SSI，算法同时给出频率、阻尼比与振型。两条都吃采集条件：随机激励适合 0–5 kHz 宽带模态扫描，阶跃激励聚焦 100 Hz 以下低频段，信噪比提升 40%；采样率取目标频率的 5 倍以上，10 kHz 振动需 50 kHz 以上采样；汉宁窗抑制频谱泄漏，分辨率做到 0.01 Hz；密集模态交给频域分解法，32 阶也能逐阶分开。

<a id="chinese-section-9"></a>

## 局限与常见误判

振型提取的坑，一半在数据，一半在方法认知。同步没做好、噪声压不住，相位先乱，振型跟着变形；采样不足引起混叠，频率都可能认错；DIC 只能测表面，内部振型看不到。换成传统手段也有各自的问题：EMA 激励点选得不好，局部模态容易丢失；有限元仿真因边界条件简化，典型频率偏差超过 5%。把振型与别的结果放在一起比对时，MAC 可以定量说明两个振型向量有多接近，或实测振型与参考模型是否对得上。

| 问题 | 后果 | 应对 |
|---|---|---|
| 同步误差 | 相位错乱、振型扭曲 | 激励与触发对齐 |
| 噪声偏大 | 小振幅点相位失真 | 控制信噪比 |
| 采样不足 | 混叠、峰认错 | 采样取 5 倍以上 |
| 仅测表面 | 内部振型不可见 | 结合其他测量 |
| EMA 激励点不当 | 局部模态丢失 | 全场多点测量 |
| 有限元简化 | 频率偏差＞5% | 实测数据修正 |

<a id="chinese-section-10"></a>

## 振型怎么核对

振型拼出来，不能只看图好不好看，还要有对照。DIC 数据可以与激光多普勒测振仪对比，看同一位置的位移时程、幅值与相位是否吻合；振型向量之间、或实测振型与参考模型之间，可用 MAC 定量比对；实测频率还能用来修正有限元模型，某机床主轴刚度修正后，模态频率误差从 7.2% 降到 0.8%。核对的意义在于分清是测量链路出了问题，还是模型本身有偏差；若对不上，先查同步与信噪比，再查模型假设，顺序别倒。边界也在这里：如果只关心一个点的振幅大小，单点接触式测量就够了，不必上全场拼图。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定目标模态与频率

先定要看哪几阶模态、频率在什么范围，再倒推测点密度、帧率与采样率。

### 2. 制备散斑并同步采集

喷涂随机散斑，布置稳定照明，施加激励并把激励信号、触发与图像时间戳对齐。

### 3. 解算位移时程

从图像序列解出各点 X、Y 位移与需要时的 Z 位移，检查波形有无混叠、同步是否到位。

### 4. 取幅值与相对相位

在 FRF 或 PSD 的固有频率处取各点幅值，读出同一频率处的相对相位，密集段用频域分解法。

### 5. 拼装振型并核对

把幅值与相位拼成全场位移振型，必要时处理位移数据得应变模态振型，再用参考测量或 MAC 核对。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

若任务是把结构在某一阶固有频率下的变形画成一张全场图，XTDIC 三维全场应变测量系统提供的是从图像到振型的那条链路：高速相机追踪表面散斑，子区匹配给出五万个以上测点的位移时程，幅值与相对相位在频域里取齐，位移数据再处理还可得到应变模态振型。成立条件包括：散斑在振动中稳定可追踪，照明在高帧率曝光下足够，激励与图像时间戳同步，采样率对目标频率留出 5 倍以上余量，采集不混叠、相位不被噪声淹没。

边界同样明确：它给的是表面位移振型与表面应变模态振型，内部振型读不到；如果只需要知道某一点振得厉害不厉害，单点接触式传感器已经够用，做整套全场拼图属于多余；如果目标频段不高、只需要了解整体低阶形态，常规帧率与稀疏测点就能应付，上高速配置并不划算。把成立条件与边界放一起看，再决定要不要拼这张全场振型图。

<a id="chinese-section-13"></a>

## 常见问答

### 振型图和某一帧的变形图有什么区别？

某一帧只记录那一刻的位移场，混着多阶模态的叠加；振型是在某一阶固有频率处把各点的幅值与相对相位取出来拼成的，对应单一阶次。前者看现象，后者用来认清结构怎么振。

### 相位对振型的影响有多大？

很大。幅值决定各点动多大，相位决定各点往哪边动，相位错乱时振型会扭曲，甚至把该反相的点画成同相。所以同步和信噪比要先守住。

### 测点是不是越多越好？

在能分辨结构细节的前提下，测点越密，振型越连续，5 mm 焊点这类局部特征才不容易漏。五万个以上测点、间距到最小特征尺寸的十分之一，是 DIC 在这件事上的能力描述；用不用得上，取决于你要看的细节有多小。

<a id="chinese-section-14"></a>

## 结语

振型是一张用数据拼出来的图，不是照片。振型提取的功夫，在于把幅值和相位在正确的频率上对齐，再用足够密的测点把它们铺满整个表面。DIC 的优势是测点密、非接触、位移与应变可以一起读；它的前提是同步、散斑、照明与采样都不掉链子。把这张振型图是怎么拼出来的讲清楚，比只放一张彩色云图更有说服力。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析准确识别模态参数](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Mode shape extraction: how amplitude and relative phase build a full-field shape

## Contents

- [Executive answer](#english-section-1)
- [How a mode shape is assembled](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Amplitude at the natural frequency](#english-section-4)
- [Relative phase: which way each point moves](#english-section-5)
- [Displacement and strain mode shapes](#english-section-6)
- [Point density: more than fifty thousand measurement points](#english-section-7)
- [Where mode shapes come from](#english-section-8)
- [Limits and common misreadings](#english-section-9)
- [Checking a mode shape](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Mode shape extraction is a cited DIC strength: lock one natural frequency, take every point's amplitude from FFT or PSD, and pair it with relative phase. Amplitude sets how far a point moves, phase sets which way, forming the full-field displacement mode shape. Processing displacement gives strain mode shapes, more sensitive to local strain concentration. The surface yields histories at more than fifty thousand measurement points, spaced to one tenth of the smallest feature, resolving a 5 mm solder joint on an automotive panel. PolyMAX, ERA or SSI fit shapes from multi-point data too. It holds when sync and signal-to-noise keep phase intact, and stops at the surface.

<a id="english-section-2"></a>

## How a mode shape is assembled

A mode shape looks like a snapshot of deformation, but it is assembled from two columns: amplitude per point and relative phase at the same frequency. Amplitude answers how far a point moves; phase answers which way. Miss either and the spatial shape will not stand up.

| Element | Source | Decides |
|---|---|---|
| Point amplitude | FFT or PSD value at that frequency | Size of motion |
| Relative phase | Phase at the same frequency | Direction of motion |
| Point set | More than fifty thousand measurement points | Continuity of shape |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Full-field displacement shape | High-speed camera, speckle | Histories per point |
| Out-of-plane component | Stereo or 3D DIC | Z displacement |
| Amplitude reading | FFT or PSD | Value at natural frequency |
| Trustworthy phase | Synchronised excitation and images | Relative phase |
| Strain mode shape | Processing displacement | Strain field |
| Detail resolution | Spacing one tenth of smallest feature | Solder-scale detail |

<a id="english-section-4"></a>

## Amplitude at the natural frequency

Amplitude tells how far each point moves at the chosen natural frequency. It comes from FFT or PSD there, so picking the right peak matters: at 0.01 Hz resolution neighbouring peaks stay apart, while dense bands need frequency-domain decomposition, as with 32 modes of a spacecraft solar array. 

| Step | Action | Watch |
|---|---|---|
| Fix frequency | Find the peak on FRF or PSD | 0.01 Hz resolution |
| Read amplitude | Take FFT or PSD value there | Not the neighbour peak |
| Dense band | Frequency-domain decomposition | 32 modes separated |

<a id="english-section-5"></a>

## Relative phase: which way each point moves

Phase decides direction. Points in phase move together; points in opposite phase move against each other. Phase is the most fragile quantity: poor synchronisation, noise and aliasing all scramble it while amplitudes still look fine, so shape quality rests on sync and signal-to-noise.

| Phase state | Meaning | Broken by |
|---|---|---|
| In phase | Points move together | Sync error |
| Opposite phase | Points move against each other | Noise |
| Scrambled | Distorted mode shape | Aliasing, trigger drift |

<a id="english-section-6"></a>

## Displacement and strain mode shapes

Displacement and strain mode shapes look at different things. The displacement shape comes from amplitude and relative phase at one natural frequency, showing overall deformation; the strain mode shape comes from processing displacement data, more sensitive to local strain concentration. 

| Type | Source | Shows |
|---|---|---|
| Displacement shape | Amplitude and relative phase | Overall deformation |
| Strain mode shape | Processing displacement | Local strain concentration |
| Shared premise | More than fifty thousand measurement points | Spatial continuity |

<a id="english-section-7"></a>

## Point density: more than fifty thousand measurement points

Point density sets the spatial resolution of a mode shape. The surface gives histories at more than fifty thousand measurement points, spaced down to one tenth of the smallest feature size, resolving a 5 mm solder joint on an automotive panel. Sparse points average local modes away; dense points give enough samples to trace the shape.

| Metric | Setting | Example |
|---|---|---|
| Point count | More than fifty thousand measurement points | Continuous field |
| Spacing | One tenth of smallest feature | 5 mm solder joint |
| Output per point | Displacement history | Amplitude and phase |

<a id="english-section-8"></a>

## Where mode shapes come from

Mode shape material is amplitude and phase at the natural frequency, obtained two ways. FFT on selected histories gives FRF or PSD, with amplitude read at the peak and phase from the same transform; alternatively, PolyMAX, ERA or SSI fit frequency, damping and shape jointly from multi-point data. Capture must support this: random excitation for wideband scanning from 0 to 5 kHz, step excitation below 100 Hz raising signal-to-noise ratio by 40%, sampling above 5 times the target, 10 kHz needing 50 kHz, a Hanning window at 0.01 Hz, and frequency-domain decomposition for 32 dense modes.

<a id="english-section-9"></a>

## Limits and common misreadings

Pitfalls sit in the data and in method. Poor sync or noise scrambles phase first, and the shape warps; under-sampling aliases frequencies; DIC sees the surface only. Conventional routes have issues too: EMA with a poor excitation point loses local modes, and finite element simulation simplifies boundary conditions with typical frequency deviation above 5%. 

| Problem | Consequence | Response |
|---|---|---|
| Sync error | Scrambled phase, warped shape | Align excitation and trigger |
| Under-sampling | Aliasing, wrong peak | Sample above 5 times |
| Surface only | Internal shapes invisible | Other measurement |
| Poor EMA excitation point | Local modes lost | Full-field points |
| Simplified simulation | Deviation above 5% | Measured data update |

<a id="english-section-10"></a>

## Checking a mode shape

A shape needs comparison, not inspection. DIC data can be checked against a laser Doppler vibrometer at the same points for history, amplitude and phase; MAC compares shapes against a reference; measured frequencies update a model, as on a machine tool spindle where stiffness correction cut modal frequency error from 7.2% to 0.8%. For one point's amplitude, a contact sensor is enough.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix target modes and band

Decide target modes and frequency range, then derive point density, frame rate and sampling rate.

### 2. Prepare speckle and capture in sync

Apply random speckle and stable lighting; align excitation, trigger and image timestamps.

### 3. Solve displacement histories

Solve X and Y, plus Z where needed, and check aliasing and sync.

### 4. Read amplitude and relative phase

Take amplitudes on FRF or PSD at the natural frequency and read phase there, using frequency-domain decomposition for dense bands.

### 5. Assemble and verify

Assemble the displacement shape, derive strain mode shapes if needed, verify with a reference or MAC.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system supplies the chain from images to a full-field mode shape: a high-speed camera tracks surface speckle, subset matching gives histories at more than fifty thousand measurement points, amplitude and relative phase are read in the frequency domain, and processing adds strain mode shapes. Conditions include speckle traceable under vibration, enough lighting at short exposure, synchronised excitation and timestamps, sampling above 5 times the target, and phase not buried by noise.

The boundary: it returns surface shapes, not internal ones; when one point's level is all you need, a contact sensor suffices and the full-field picture is redundant; when the band is low and only overall form matters, sparse points at standard frame rate cope and the high-speed setup is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### How is a mode shape different from a frame of deformation?

A single frame records displacement at one instant, mixing several modes; a mode shape is assembled at one natural frequency from amplitude and relative phase.

### How much does phase affect the shape?

A lot. Amplitude sets size, phase sets direction; scrambled phase warps the shape, even drawing opposite points as moving together.

### Are more points always better?

Denser points keep the shape continuous and preserve features such as a 5 mm solder joint. More than fifty thousand measurement points at one tenth of the smallest feature is DIC capability; need decides use.

<a id="english-section-14"></a>

## Conclusion

Mode shape extraction aligns amplitude and phase at the right frequency, then spreads them over a surface with dense points. DIC brings dense, non-contact points and reads displacement and strain together; its premises are sync, speckle, lighting and sampling. 

<a id="english-section-15"></a>

## References

[DIC technology for accurate modal parameter identification in vibration modal analysis](https://www.xtop3d.com/faqdetail/zdmtzq.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
