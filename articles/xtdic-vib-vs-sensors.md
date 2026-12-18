# 与加速度计、位移计对比：位移时程、峰值与相位的一致性怎么核

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 全场数据再密，也要有几个可信的单点做锚。加速度计和位移计就是这根锚：布在哪、怎么同步、时程和相位怎么对齐，决定了这次对比是走过场还是真核对。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [接触式对比的定位](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [关键位置怎么布点](#chinese-section-4)
- [同步采集：触发、时钟与时间戳](#chinese-section-5)
- [位移时程怎么对齐](#chinese-section-6)
- [峰值核对](#chinese-section-7)
- [相位核对](#chinese-section-8)
- [参考点振型分量、频率与阻尼](#chinese-section-9)
- [对不上时怎么查与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

接触式传感器对比在四条验证路径里扮演的是锚点角色。DIC 给出的是全场位移，加速度计与位移计给出的只是少数几个点的响应，但它们的溯源链清楚、时间轴独立，正好用来校验 DIC 的采集链路。做法是在结构关键位置布点，与相机同步采集，逐项对比位移时程曲线、峰值与相位；高度吻合，说明测量准确。再往深一层，还可以比较主要频率、阻尼比与参考点振型分量。这条路径的说服力来自「独立」二字：参考传感器不依赖同一套图像处理，对不上时才有诊断价值。需要提醒的是，参考传感器数量有限，它盖的是全场的章，不是全场的图。

<a id="chinese-section-2"></a>

## 接触式对比的定位

先摆正位置：接触式对比不是拿几个点去替代全场，而是拿少量独立测点给全场结果盖章。它管的是时间轴与幅值尺度，管不了全场振型的细节，也管不了传感器没布到的区域。

| 对比对象 | 参考传感器给什么 | 用来核对 |
|---|---|---|
| 位移时程 | 单点位移随时间变化 | 波形与时间轴 |
| 峰值 | 最大位移幅值 | 幅值尺度与标定 |
| 相位 | 峰值或过零时刻 | 触发与延迟 |
| 参考点振型分量 | 该点在振型中的幅值与方向 | 振型绝对量 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 对比需求 | 对应能力 | 落到结果上 |
|---|---|---|
| 单点位移对照 | 全场位移时程输出 | 任意测点可提取时程 |
| 峰值与幅值核对 | 位移分辨率与标定 | 幅值尺度可比 |
| 相位核对 | 触发与时间戳记录 | 峰值时刻可对齐 |
| 模态层面对照 | 频率、阻尼与振型 | 参考点分量可比 |
| 差异排查 | 原始图像与采集日志可回溯 | 区分同步与算法问题 |

<a id="chinese-section-4"></a>

## 关键位置怎么布点

布点不在多，在要害。优先选振型幅值较大的位置，比如叶片叶尖、板件中部、梁的跨中，这些地方位移信号强，信噪比好；同时留一两个靠近约束或节点的点，用来确认传感器没有装偏。方向要与 DIC 的主敏感方向一致，测面内位移用位移计，测加速度响应用加速度计。还有一条现实限制：接触式传感器有质量，布在轻薄件上会改变局部刚度，测点附近的振型可能被它带偏，布点前要掂量这个影响。

| 位置类型 | 选它的理由 | 注意 |
|---|---|---|
| 振型幅值大处 | 信号强、信噪比高 | 避免附加质量改变振型 |
| 约束或节点附近 | 响应当接近零 | 装偏容易被发现 |
| 主变形方向 | 与相机敏感方向一致 | 安装角度要准 |
| 构件中部与端部 | 覆盖弯曲与扭转 | 成对比较 |

<a id="chinese-section-5"></a>

## 同步采集：触发、时钟与时间戳

同步是这条路径的命门。力锤或激振器信号、相机触发、图像时间戳三者必须精确同步；参考传感器有自己的采样时钟，相机有自己的帧时钟，两套时钟只要差一点，相位对比就会失真。做法是让所有设备共用一个触发源，记录各自的采样起始时刻，并在采集结束后用同一个冲击或阶跃事件核对两条时程的起点。若两套系统采样率不同，比对前要重采样到同一时间网格，重采样带来的相位移动要记下来。

| 同步对象 | 要一致的是什么 | 不一致的后果 |
|---|---|---|
| 激励信号 | 起始时刻 | 时程整体平移 |
| 相机触发 | 首帧时刻 | 相位比较失真 |
| 图像时间戳 | 帧与时刻对应 | 频率换算偏差 |
| 参考传感器时钟 | 采样起点与采样率 | 重采样相位偏移 |

<a id="chinese-section-6"></a>

## 位移时程怎么对齐

两条时程放到同一张图上之前，先做三件对齐工作。第一是物理量与单位：加速度计输出加速度，要比位移就要经过积分，积分常数与基线漂移处理方式会直接影响低频段；位移计与 DIC 都是位移，可以直接比。第二是基线：去掉零漂与趋势项，避免整条曲线缓慢上漂。第三是滤波：两边用同一频带、同一类滤波器，否则滤波器本身的相位延迟会让峰值时刻错开。对齐之后再看波形走向，整体贴合、局部有差异，比单点数值更有信息量。

| 对齐项 | 做法 | 做不好会怎样 |
|---|---|---|
| 物理量与单位 | 加速度积分或直接位移 | 量纲对不上 |
| 基线 | 去零漂与趋势项 | 低频段失真 |
| 滤波 | 两边同频带同类型 | 相位错开 |
| 时间网格 | 重采样到同一采样率 | 波形错位 |

<a id="chinese-section-7"></a>

## 峰值核对

峰值对比最直观，也最容易误判。先确认取的是同一时段、同一方向、同一种峰值定义，绝对最大值还是峰峰值，口径不同结论就相反。峰值对得上，说明幅值尺度没问题，标定与比例尺可信；峰值系统性偏大或偏小，先查标定，再查参考传感器的灵敏度与安装角度。峰值只在个别时刻对不上，往往不是尺度问题，而是局部高频成分或噪声尖峰，回去看原始时程更容易判断。如果两边都有多只传感器，还可以交叉比较：同侧两只传感器之间的峰值比，与 DIC 在对应两点的峰值比应当接近，这个比值关系比单个峰值更抗标定误差。

| 现象 | 先怀疑 | 再查 |
|---|---|---|
| 峰值整体偏大 | 标定与比例尺 | 参考传感器灵敏度 |
| 峰值整体偏小 | 标定与比例尺 | 安装角度 |
| 个别时刻尖峰 | 噪声或高频成分 | 滤波与采样 |
| 绝对值与峰峰值混用 | 峰值定义 | 统一定义重算 |

<a id="chinese-section-8"></a>

## 相位核对

相位是接触式对比里最敏感的一项。比较方法很朴素：找同一次激励下的峰值时刻或过零点，看两条时程相差多少。相位一致，说明触发、时钟与滤波没有引入额外延迟；相位固定差一截，多半是触发延迟或滤波器相位；相位忽前忽后，则要怀疑两套系统采样不同步或存在丢帧。相位对不上时，先别改数据，回到采集记录里找时间戳，线索通常就在那里。还有一点常被忽略：不同频率成分的相位延迟不一样，宽带激励下两条曲线很难处处重合，比较时最好选定某一阶频率附近的分量，而不是整段波形的每个点。

<a id="chinese-section-9"></a>

## 参考点振型分量、频率与阻尼

除了逐点时程，接触式传感器还能在模态层面做核对：与参考传感器对比主要频率、阻尼比及参考点振型分量。频率与阻尼差得远，说明整套识别链路有问题；频率对得上而参考点分量对不上，可能是该点坐标映射错了，或者振型归一化方式不同。参考点分量比的是方向与相对大小，不是绝对数值，这一点先说清楚，后面少很多争论。

| 对比量 | 一致说明 | 不一致先查 |
|---|---|---|
| 主要频率 | 识别链路正常 | 采样与阶次 |
| 阻尼比 | 衰减特性一致 | 滤波与算法 |
| 参考点幅值 | 振型尺度合理 | 归一化方式 |
| 参考点方向 | 测点坐标正确 | 坐标映射与安装 |

<a id="chinese-section-10"></a>

## 对不上时怎么查与边界

对不上时按时间轴、幅值、模态的顺序查：先看同步，再看标定，最后看算法。接触式对比也有边界：传感器数量少，只能覆盖布点附近；传感器有质量，轻薄结构上会改变局部响应；加速度计对低频不敏感，位移计量程有限；参考点选得不好，结论的代表性就打折。它适合做锚点，不适合当作全场测量的替代品。经验上，先把同步与标定排除，再谈算法，能省掉大半争论；反过来一上来就怀疑模态识别算法，往往越调越乱。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 选参考点

按振型幅值、构件位置与安装条件挑出少量关键点，确定测位移还是测加速度。

### 2. 共触发采集

让激励、相机与参考传感器共用触发源，记下各自采样起点与采样率。

### 3. 对齐两条时程

统一物理量、去基线、同频带滤波，必要时重采样到同一时间网格。

### 4. 逐项核对

先比位移时程走向，再比峰值与相位，最后比参考点振型分量、频率与阻尼。

### 5. 记录差异

把对不上的时段、幅值与排查结论写进试验记录，作为不确定性评估的依据。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

接触式对比里，XTDIC 三维全场应变测量系统是被校验的一方：高帧率相机记录全场振动，亚像素算法给出位移，频域与时域算法提取频率、阻尼与振型，再拿关键点的结果去对加速度计与位移计。成立条件有三条：激励、相机触发与图像时间戳精确同步；参考点坐标与全场测点一一对应；两者在相近频带内都有足够信噪比。

边界同样清楚：只想要几个关键点的振动数据时，直接布接触式传感器更省事，全场配置属于多余；传感器会明显改变被测件动态特性时，接触式对比本身就不可信，这条路径不成立；参考传感器精度不够或没有溯源记录时，对上了也说明不了太多。

<a id="chinese-section-13"></a>

## 常见问答

### 加速度计和位移计该选哪个？

看要核对的量。关心位移时程与峰值，位移计直接给位移，省去积分；关心加速度响应或高频段，加速度计更合适，但要比位移就得积分并处理基线。两者都用时，注意频带与量程的衔接。

### 相位总是差一点怎么办？

先确认是不是固定延迟：固定差说明触发或滤波器相位没对齐，可以在处理时补偿并记录；忽前忽后说明两套系统时钟不同步或有丢帧，要回到采集环节解决，不要靠后期微调掩盖。

### 参考点振型分量怎么比？

比的是该点在振型中的相对幅值与方向，不是绝对位移。先把测点坐标与参考传感器位置对齐，再统一归一化方式；方向反了先查坐标轴定义，幅值差先查归一化，两者都排除后再怀疑测量。

<a id="chinese-section-14"></a>

## 结语

接触式传感器对比的意义，不在于把全场数据换成几个点，而在于用一条独立的测量链路去校验时间轴、幅值尺度与振型分量。布点选要害、同步做扎实、时程对齐后再看峰值与相位，几件事走顺了，结论自然清楚。它覆盖不了全场，但正因为独立，对不上时的诊断价值才高。把这套对比做扎实，后面再谈全场振型与仿真对照，底气会足很多。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析如何进行可靠性验证?](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Comparison with accelerometers and displacement gauges: checking displacement history, peaks and phase

## Contents

- [Executive answer](#english-section-1)
- [Positioning of contact comparison](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where to place the reference points](#english-section-4)
- [Synchronised capture: trigger, clock and timestamps](#english-section-5)
- [Aligning the displacement histories](#english-section-6)
- [Peak checks](#english-section-7)
- [Phase checks](#english-section-8)
- [Reference modal components, frequency and damping](#english-section-9)
- [Diagnosis and boundaries when results disagree](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Contact sensors act as anchors in the four validation paths. DIC returns full-field displacement while accelerometers and displacement gauges report only a few points, yet those points have a traceable chain and an independent time axis. Place them at key locations, capture synchronously, then compare history, peak and phase; close agreement indicates accurate measurement. Frequency, damping and reference-point components can also be compared. The value lies in independence: reference sensors share no image pipeline, so disagreement is diagnostic.

<a id="english-section-2"></a>

## Positioning of contact comparison

Contact comparison does not replace full-field data with a few points; it stamps the result with independent checks. It covers the time axis and amplitude scale, not full-field shape detail.

| Item | What reference sensors give | What it checks |
|---|---|---|
| Displacement history | Single-point displacement over time | Waveform and time axis |
| Peak | Maximum displacement | Amplitude scale and calibration |
| Phase | Peak or zero-crossing instants | Trigger and delay |
| Reference modal component | Amplitude, direction at that point | Absolute modal quantity |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Comparison need | Capability | Output |
|---|---|---|
| Single-point displacement check | Full-field displacement history | History at any point |
| Peak and amplitude check | Displacement resolution, calibration | Comparable amplitude scale |
| Phase check | Trigger and timestamp records | Alignable peak instants |
| Modal-level check | Frequency, damping, shapes | Comparable reference components |
| Discrepancy diagnosis | Traceable images, logs | Separate sync from algorithm issues |

<a id="english-section-4"></a>

## Where to place the reference points

Placement is about the right spots, not the count. Prefer locations with large modal amplitude, such as blade tips, panel centres or beam mid-spans, where displacement is strong; keep one or two points near constraints or nodes to expose bad mounting. Align directions with the camera's sensitive axes. Contact sensors carry mass and can stiffen thin parts, pulling the local shape away.

| Location | Reason | Note |
|---|---|---|
| Large modal amplitude | Strong signal | Added mass can shift the mode |
| Near constraints or nodes | Response should be near zero | Misalignment shows up |
| Main deformation direction | Matches camera sensitivity | Mounting angle matters |
| Mid-span and ends | Bending and torsion | Compare in pairs |

<a id="english-section-5"></a>

## Synchronised capture: trigger, clock and timestamps

Synchronisation is the weak point. Hammer or shaker signals, camera trigger and image timestamps must be precisely aligned; reference sensors have their own sampling clock, the camera its own frame clock, and any offset distorts phase comparison. Share one trigger source, record each sampling start, and verify both starts against the same impact event. With different sampling rates, resample to a common grid and record the phase shift.

| Object | What must agree | If it does not |
|---|---|---|
| Excitation signal | Start instant | History shifts |
| Camera trigger | First-frame instant | Phase distorted |
| Image timestamps | Frame-to-time map | Frequency offset |
| Sensor clock | Start and rate | Resampling shift |

<a id="english-section-6"></a>

## Aligning the displacement histories

Before overlaying two histories, align three things. First, quantity and unit: accelerometers output acceleration and need integration for displacement, where constants and baseline handling affect the low band; gauges and DIC give displacement directly. Second, remove zero drift and trend. Third, filter both sides in the same band and filter type, or phase delay separates peak instants. Then compare waveform trends.

| Alignment | Method | If done poorly |
|---|---|---|
| Quantity and unit | Integrate acceleration or use displacement | Units mismatch |
| Baseline | Remove drift and trend | Low band distorted |
| Filtering | Same band, same type | Phase separated |
| Time grid | Resample to one rate | Waveforms misaligned |

<a id="english-section-7"></a>

## Peak checks

Peaks are intuitive and easy to misread. Confirm the same window, direction and definition, absolute maximum or peak-to-peak, since definitions can reverse the verdict. Matching peaks show amplitude scale is sound and calibration credible. Systematic overshoot or undershoot points to calibration first, then reference sensitivity and mounting angle. Isolated mismatches are usually high-frequency content or noise spikes; check the raw history.

| Symptom | Suspect first | Check next |
|---|---|---|
| Peak systematically high | Calibration, scale | Reference sensitivity |
| Peak systematically low | Calibration, scale | Mounting angle |
| Isolated spikes | Noise, high frequency | Filter, sampling |
| Definition mixed up | Peak definition | Recompute |

<a id="english-section-8"></a>

## Phase checks

Phase is the most sensitive item in contact comparison. The method is plain: find peak instants or zero crossings under the same excitation and measure the offset between histories. Agreement means trigger, clock and filtering add no extra delay. A constant offset suggests trigger delay or filter phase; a wandering offset suggests unsynchronised clocks or dropped frames. Do not adjust data first; go back to timestamps in the log.

<a id="english-section-9"></a>

## Reference modal components, frequency and damping

Beyond point histories, contact sensors allow modal-level checks: main frequencies, damping ratios and reference-point modal components. A gap in frequency or damping indicates a problem in the identification chain; matching frequency with a mismatched component suggests wrong coordinate mapping or different normalisation. Reference components compare direction and relative size, not absolute values; state that early.

| Quantity | Agreement means | Check first if different |
|---|---|---|
| Main frequency | Identification chain is sound | Sampling and orders |
| Damping ratio | Decay behaviour agrees | Filtering and algorithm |
| Reference amplitude | Modal scale is plausible | Normalisation |
| Reference direction | Coordinates are correct | Mapping and mounting |

<a id="english-section-10"></a>

## Diagnosis and boundaries when results disagree

When results disagree, check time axis, amplitude, then modal parameters: synchronisation first, calibration second, algorithm last. Boundaries exist: few sensors cover only their neighbourhoods; sensor mass alters local response on thin structures; accelerometers are weak at low frequency and gauges have limited range; poor reference points weaken representativeness. Use it as an anchor, not a replacement.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Choose reference points

Pick a few key points by modal amplitude, location and mounting access, and decide between displacement and acceleration.

### 2. Capture with a shared trigger

Share one trigger among excitation, camera and reference sensors, recording start instants and sampling rates.

### 3. Align both histories

Unify quantities, remove baseline, filter in the same band and resample to one time grid if needed.

### 4. Check item by item

Compare history trends first, then peaks and phase, then reference modal components, frequency and damping.

### 5. Record differences

Write mismatched intervals, amplitudes and conclusions into the test record as uncertainty evidence.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In contact comparison, the XTDIC 3D full-field strain measurement system is the party checked: a high-frame-rate camera records vibration, sub-pixel matching yields displacement, algorithms extract frequency, damping and shapes, and key-point results are set against accelerometers and gauges. Three conditions apply: excitation, camera trigger and image timestamps are precisely synchronised; reference coordinates map one-to-one to full-field points; both sides carry enough signal-to-noise ratio in overlap bands.

The boundary is clear: for a few key points, contact sensors suffice and the full-field setup is redundant; when sensors noticeably change specimen dynamics, contact comparison fails; without traceable reference sensors, agreement says little.

<a id="english-section-13"></a>

## Frequently asked questions

### Accelerometer or displacement gauge?

It depends on the quantity checked. For displacement history and peaks, a gauge gives displacement without integration; for acceleration or the high band, an accelerometer fits, though displacement comparison needs integration.

### What if phase is always slightly off?

Check whether the offset is constant. A constant offset means trigger or filter phase is unaligned and can be compensated; a wandering offset means unsynchronised clocks or dropped frames, fixed at capture.

### How should reference modal components be compared?

Compare relative amplitude and direction in the mode shape, not absolute displacement. Align point coordinates with the sensor, then unify normalisation; check axis definitions for reversed direction and normalisation for amplitude gaps.

<a id="english-section-14"></a>

## Conclusion

Contact sensor comparison does not swap full-field data for a few points; it checks the time axis, amplitude scale and modal components through an independent chain. Choose the right points, synchronise carefully, align histories before reading peaks and phase. It cannot cover the field, but independence is why disagreement is informative.

<a id="english-section-15"></a>

## References

[DIC modal analysis reliability validation](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
