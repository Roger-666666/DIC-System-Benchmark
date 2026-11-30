# 测电芯鼓胀要配什么：XTDIC-12M 的采集链路与输出清单

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [从测量对象反推配置约束](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [相机与视场：把整面电芯收进画幅](#chinese-section-4)
- [散斑与参考帧：动态追踪的两块地基](#chinese-section-5)
- [采集同步：充放电装置与相机的对表](#chinese-section-6)
- [三类输出清单：云图 / 3D 全局云图 / 特征点曲线](#chinese-section-7)
- [输出之间的依赖关系](#chinese-section-8)
- [静态侧补位：蓝光扫描在这套配置里的位置](#chinese-section-9)
- [配置清单表与常见缺项](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

测电芯鼓胀，先要回答的不是「买哪台设备」，而是「哪些环节必须打通」。电芯在充放电循环里壳体鼓胀、表面变形，关系到电池包结构设计、密封可靠性与安全评估；传统单点方案很难拿到完整全场动态变形信息。一条可用的配置链，要同时做到看得全、跟得住、不干扰。

XTDIC-12M 三维全场应变测量系统负责动态侧：以散斑与参考帧为起点，充放电装置与相机对表后连续采集，输出 Z 向位移左相机色谱云图、Z 位移 3D 全局色谱云图与特征点变化曲线；动态加载 Z 向最大位移约 0.143 mm。蓝光三维扫描在关键静置节点补上静态几何，静置形貌偏差最大值约 0.06 mm，与动态侧互证。整套非接触方案不对电芯引入额外约束，交付云图、三维模型、曲线、表格与视频。

<a id="chinese-section-2"></a>

## 从测量对象反推配置约束

从测量对象反推，配置约束有三条。

看得全。鼓胀高度非均匀：中部先出现两处相互独立的鼓胀高值中心，边角与极耳周边始终保持蓝、青色低位移区间。视场必须覆盖整面，否则「哪里不鼓」这个对照先丢掉。

跟得住。初期全场以蓝紫色为主、鼓胀微弱；中段两处中心向四周扩散；后期扩张并连通融合成中部连续高变形带；特征点曲线峰值后小幅波动，放电逐步回落却不归零。这些都要靠连续采集串起来。

不干扰。壳体不适合贴传感器或夹持，非接触光学测量绕开这一层。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置能力 | 本案例体现 |
| --- | --- | --- |
| 整面动态覆盖 | 非接触全场追踪 | 充放电全过程连续采集 |
| 位移与应变时序 | 三维全场应变测量 | Z 向位移云图按时序展开 |
| 局部鼓胀定位 | 全场空间分辨 | 中部两处独立高值中心 |
| 量级统计 | 标尺与统计结果 | Z 向最大位移约 0.143 mm |
| 残余判别 | 参考帧零位对照 | 曲线回落但不归零 |

动态侧配置按顺序是：制斑、建参考帧、相机对表、逐帧解算、三类输出。静态侧是另一套手段（XTOM 蓝光三维扫描仪），只在关键静置节点取几何模型，细节不在这里展开。

<a id="chinese-section-4"></a>

## 相机与视场：把整面电芯收进画幅

视场决定「全场」的边界。双目相机看的是电芯朝向镜头的一面，配置确认时先让整面入画，边角与极耳留在画面里，而不是只框住中部可能起鼓的位置。

视场偏小，后果很具体：边角与极耳的低位移区出画，非均匀性失去对照；后期两处中心扩张连通形成的大范围连续高变形带被截断，读不到完整形状；3D 全局云图上的中部隆起也只剩局部。

原文没有给出幅面或视场数值，这一项靠画面核对来定，不用数字代替判断。

<a id="chinese-section-5"></a>

## 散斑与参考帧：动态追踪的两块地基

散斑是相机能「认出」表面的前提。表面清洁后制备散斑，对比度与分布密度决定追踪质量；散斑太稀、过于均匀或局部脱落，对应区域的位移场就会出问题，而鼓胀恰好发生在中部，不能靠边角数据补。

参考帧是零位移基准。它取在充电初始状态，趁壳体还没明显鼓胀时建立，否则早期位移会被算丢，两处中心的萌生阶段就消失在记录里。参考帧还决定「回不回得去」怎么读：放电后特征点停在非零位置，正是相对这个基准才构成残余鼓胀。

两块地基没打好，后面再多层云图也补不回来。

<a id="chinese-section-6"></a>

## 采集同步：充放电装置与相机的对表

动态数据要能对上工况，靠的是同步。充放电装置与 DIC 采集同时运行，工况切换的时间点留档，充电与放电阶段才能在曲线上分清。

对表没做实，云图照出的是「某一帧」，却不知道它对应哪个充电状态：SOC 持续升高时两处中心何时开始扩散、后期何时连通融合、峰值出现在哪个阶段，都无法归因。反过来，同步留档后，特征点曲线上升、峰值后小幅波动、放电逐步回落但不归零这几段，才能和云图阶段一一对上。

同步不是附加项，是把时序数据变成证据的那一步。

<a id="chinese-section-7"></a>

## 三类输出清单：云图 / 3D 全局云图 / 特征点曲线

| 输出 | 回答的问题 | 数据形态 | 典型读法 |
| --- | --- | --- | --- |
| Z 向位移左相机色谱云图 | 某时刻整面位移如何分布 | 二维色谱图 | 比对两处中心与边角色带 |
| Z 位移 3D 全局色谱云图 | 鼓胀在空间上长什么样 | 三维变形视图 | 看中部向上隆起与连通高变形带 |
| 特征点变化曲线 | 位移随充放电如何变化 | 位移—进程曲线 | 读峰值后波动与放电不归零 |

三样来自同一场解算。云图给空间，曲线给时间；结合标尺与统计，动态加载 Z 向最大位移约 0.143 mm。交付时三样并列，少一样就少一个观察角度。

<a id="chinese-section-8"></a>

## 输出之间的依赖关系

| 前置环节 | 后继输出 | 依赖关系 |
| --- | --- | --- |
| 散斑与参考帧 | 左相机云图 | 无追踪特征与零位基准，位移场无解 |
| 逐帧左相机云图 | 3D 全局云图 | 立体形态由各帧全场结果呈现 |
| 两处中心的跟踪特征点 | 特征点曲线 | 点未落在高值中心，曲线读不到峰值 |
| 云图标尺与统计 | 0.143 mm 量值 | 量值来自全局位移云图统计 |

顺序不能倒置：先有全场，才有立体视图；曲线是全场上的点采样，不是全场的替代。三样也不是三套独立数据，它们共享同一次采集。

<a id="chinese-section-9"></a>

## 静态侧补位：蓝光扫描在这套配置里的位置

| 维度 | DIC 动态侧 | 蓝光静态侧 |
| --- | --- | --- |
| 回答 | 变形怎么演化 | 某静置节点是什么形状 |
| 数据 | 位移应变时序场 | 关键节点三维模型 |
| 量化 | Z 向峰值约 0.143 mm | 静置偏差约 0.06 mm |
| 角色 | 给出演化路径 | 校核位置与残余形貌 |

蓝光扫描在这套配置里是补位，不是主线：它在关键静置节点给出完整三维几何，其高偏差区与 DIC 的两处鼓胀中心位置吻合；放电后偏差区未回基准绿色，与曲线不归零同向。两套数据互证，把「看见」变成「被独立确认」。静态侧技术细节不在这里展开。

<a id="chinese-section-10"></a>

## 配置清单表与常见缺项

| 配置项 | 作用 | 确认点 |
| --- | --- | --- |
| 双目相机与视场 | 覆盖整面电芯 | 边角与极耳完整入画 |
| 散斑制备 | 提供追踪特征 | 对比度与密度可用 |
| 初始参考帧 | 定义零位移基准 | 建立在明显鼓胀之前 |
| 双目标定 | 建立立体测量关系 | 采集前完成 |
| 充放电装置联动 | 时序与工况对齐 | 切换点留档 |
| DIC 软件 | 解算并整理输出 | 云图、视图、曲线齐备 |
| 蓝光侧（可选） | 静置节点几何互证 | 关键节点安排采集 |

| 常见缺项 | 现场表现 | 后果 |
| --- | --- | --- |
| 视场没罩住整面 | 边角或极耳出画 | 非均匀性对照缺失 |
| 散斑不均或脱落 | 局部追踪中断 | 对应区域位移场不可用 |
| 参考帧取晚 | 初始状态已有鼓胀 | 萌生阶段被算丢 |
| 未做同步 | 切换点对不上 | 峰值时刻无法归因 |
| 只留末态一帧 | 没有演化记录 | 残余鼓胀缺少判据 |

缺项大多不是设备少了，而是链路某一环没落实；按环节逐项核对，比按设备清单核对更有效。

<a id="chinese-section-11"></a>

## 试验实施流程

### 视场预排与整面入画确认

先把电芯整面纳入画面，核对边角与极耳是否出画；视场不合适就调整，再进入制斑。

### 散斑制备、双目标定与初始参考帧

表面清洁后制斑，完成双目标定；在充电初始、壳体尚未明显鼓胀时建立参考帧，锁定零位基准。

### 充放电装置联动与工况节点留档

充放电装置与 DIC 采集同步运行，全程连续采集；工况切换时间点留档，便于曲线分段。

### 逐帧解算与三类输出整理

软件解算各帧位移与应变，输出左相机 Z 向位移色谱云图与 3D 全局色谱云图；在两处鼓胀中心设特征点，结合标尺统计给出 Z 向最大位移约 0.143 mm。

### 静置节点补位与交付清单

关键静置节点安排蓝光扫描，从位置与残余形貌互证；交付云图、三维模型、曲线、表格与视频。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

能做什么：把 XTDIC-12M 接入电芯充放电测试，连续拿到壳体全场位移与应变，并拆成可读的三类输出——左相机云图看分布、3D 全局云图看隆起形态、特征点曲线看时间；两处中心的萌生与融合、边角与极耳的低位移、峰值后波动与放电回落不归零，都在同一条记录里。

成立条件：散斑对比度与密度足够，视场覆盖整面且边角不出画，参考帧落在鼓胀之前，充放电与采集同步且切换点可追溯。

边界：这套配置给的是位移与应变时序场，不是静置节点的绝对几何形貌，后者由蓝光侧补足；案例没有给出安全或合格判定；云图色彩依附标尺，跨批次比较要先对齐标尺。

什么时候属于配置过剩、不划算：只关心末态总变形量，量具更直接；只需少数指定位置位移，单点传感器够用；电芯变形淹没在噪声里，全场分辨优势体现不出来；没有散斑条件或视场摆不开，光学链路无从建起。只有「过程＋全场＋非接触」同时需要，这套配置才站得住。

<a id="chinese-section-13"></a>

## 常见问答

### 没有蓝光扫描，只有 DIC 能不能做？

能做动态侧：连续采集、两处中心的演化与不归零的曲线照常输出。缺的是关键静置节点的绝对几何与尺寸偏差，互证少一条证据链；若后续需要几何评价，再在静置节点补一次扫描即可。

### 视场没把整面收进去会怎样？

边角与极耳的低位移区缺失，非均匀性就少了对照；后期两处中心连通形成的连续高变形带可能被截断，3D 全局云图只剩局部。全场结论的可信度随之下降，补采也要对齐同一参考帧。

### 特征点是不是设得越多越好？

案例是在两处鼓胀中心分别设跟踪特征点，用来读峰值时序和放电回落。点数应对应要回答的问题——把两条中心曲线读清楚，已经支撑残余判别；原文没有给出点数，不宜用数量代替解释。

<a id="chinese-section-14"></a>

## 结语

配置这件事，本质是让每条输出都有来路：视场决定场有多大，散斑与参考帧决定位移有没有基准，同步决定时序能不能对上工况，三类输出决定结果能不能被读出来，蓝光侧决定静态几何有没有第二份证据。缺一环，结论就少一块。按这条链路核一遍清单，再决定要不要上 XTDIC-12M 动态全场测量，比先看设备参数更稳。

<a id="chinese-section-15"></a>

## 参考资料

[XTDIC 高温应用资料](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC技术与蓝光3D扫描联合测试新能源汽车动力电池充放电变形](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# What Does Measuring Cell Swelling Require? XTDIC-12M Acquisition Chain and Output List

## Contents

- [Executive answer](#english-section-1)
- [Configuration constraints from the object](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Cameras and field of view: fitting the whole face](#english-section-4)
- [Speckle and reference frame: two foundations](#english-section-5)
- [Acquisition synchronisation: aligning rig and cameras](#english-section-6)
- [Three outputs: maps, 3D global map, curves](#english-section-7)
- [Dependencies between outputs](#english-section-8)
- [Where the static side fits](#english-section-9)
- [Configuration list and common gaps](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Cell swelling affects pack design, sealing and safety assessment, and single-point schemes struggle to capture full-field dynamic deformation. The configuration question is which links must work together: see the whole face, keep up with the process, add no constraint.

The XTDIC-12M covers the dynamic side — speckle and a reference frame, rig-camera alignment, continuous acquisition — returning the left-camera Z-displacement map, the 3D global map and feature-point curves; peak dynamic Z-displacement is about 0.143 mm. Blue-light scanning adds static geometry at rest nodes (peak deviation about 0.06 mm). Outputs include maps, models, curves, tables and videos.

<a id="english-section-2"></a>

## Configuration constraints from the object

Three constraints follow from the object.

See it all: swelling is non-uniform, with two independent centres mid-cell while corners and tabs stay in low-displacement bands. The field must cover the full face.

Keep up: the early field is blue-violet and weak, the centres spread and merge into a continuous high-deformation band, and curves fall back in discharge without returning to zero. Continuous acquisition joins these stages.

Do not interfere: a thin housing is a poor place for sensors or clamps; non-contact measurement adds no constraint.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | Case |
| --- | --- | --- |
| Full-face coverage | Non-contact tracking | Whole cycle |
| Field history | 3D full-field strain | Maps over time |
| Localisation | Full-field resolution | Two centres |
| Magnitude | Scale bar statistics | Z peak 0.143 mm |
| Residual | Reference datum | Short of zero |

The chain runs: speckle, reference, alignment, frame-wise solving, three outputs. The static side (XTOM blue-light 3D scanner) models key nodes only.

<a id="english-section-4"></a>

## Cameras and field of view: fitting the whole face

The field sets the boundary of "full field". Stereo cameras see the face toward the lens; confirm corners and tabs stay in frame rather than framing only the central bulge region.

A narrow field costs the low-displacement comparison at corners and tabs, cuts off the band formed when the two centres merge, and leaves only part of the mid-cell uplift in the 3D global map.

No frame-size figures are given, so this is settled by checking the image.

<a id="english-section-5"></a>

## Speckle and reference frame: two foundations

Speckle lets the cameras recognise the surface. Contrast and density decide tracking quality; sparse or detached speckle breaks tracking locally, and bulging occurs mid-cell where corner data cannot compensate.

The reference frame fixes the zero datum. Take it at the initial charge state, before visible swelling, or early displacement is lost. It also defines "return": after discharge the points stop short of this datum — residual swelling.

<a id="english-section-6"></a>

## Acquisition synchronisation: aligning rig and cameras

Dynamic data must be tied to conditions: the rig and acquisition run together, with switching times logged so charge and discharge phases separate on the curve.

Without alignment, a frame has no known state — onset of spreading, late merging and peak timing cannot be attributed. With it, the rising curve, post-peak fluctuation and partial fallback line up with the map stages. Synchronisation turns time-series data into evidence.

<a id="english-section-7"></a>

## Three outputs: maps, 3D global map, curves

| Output | Question | Form |
| --- | --- | --- |
| Left-camera Z-displacement colour map | Spatial distribution | 2D colour map |
| 3D global Z-displacement map | Uplift in space | 3D view |
| Feature-point curves | Change over cycling | Displacement chart |

All three share one solving pass: maps give space, curves give time; the scale bar yields peak Z-displacement about 0.143 mm.

<a id="english-section-8"></a>

## Dependencies between outputs

| Prerequisite | Result | Why |
| --- | --- | --- |
| Speckle and reference | Left-camera map | Need features and datum |
| Frame-wise maps | 3D global map | 3D view follows solving |
| Points at centres | Curves | Off-centre points miss peak |
| Scale bar statistics | 0.143 mm | Value from global map |

Order cannot reverse: the global view follows the full field; curves are point samples on it, not a substitute.

<a id="english-section-9"></a>

## Where the static side fits

| Aspect | DIC dynamic | Blue-light static |
| --- | --- | --- |
| Question | How it develops | Shape at rest |
| Data | Time-resolved fields | 3D models |
| Magnitude | Z peak 0.143 mm | Deviation 0.06 mm |
| Role | Supplies path | Checks position, residual |

Blue light complements rather than leads: high-deviation zones match the two centres; after discharge the zone does not return to datum green, agreeing with the curve. Two datasets cross-check. Scanning details are left aside.

<a id="english-section-10"></a>

## Configuration list and common gaps

| Item | Purpose | Check |
| --- | --- | --- |
| Cameras and field | Cover full face | Corners in frame |
| Speckle | Tracking features | Contrast and density |
| Reference | Zero datum | Before swelling |
| Stereo calibration | Link views | Before acquisition |
| Rig coupling | Align time and conditions | Switching logged |
| DIC software | Solve and sort | Maps, view, curves |
| Blue light, optional | Static cross-check | At key nodes |

| Gap | Sign | Consequence |
| --- | --- | --- |
| Narrow field | Corners cut off | No non-uniformity comparison |
| Patchy speckle | Tracking breaks | Local field unusable |
| Late reference | Already swollen | Onset lost |
| No sync | Switch points not logged | Peak unattributed |
| End frame only | No evolution | No residual basis |

Most gaps are missed links, not missing hardware; check the chain item by item.

<a id="english-section-11"></a>

## Test implementation workflow

### Field pre-check

Bring the whole face into frame, with corners and tabs inside; adjust before speckling.

### Speckle, calibration and reference

Clean and speckle the surface, complete stereo calibration, and set the reference before visible swelling.

### Rig coupling and node logging

Run rig and acquisition together, acquire continuously, and log switching times.

### Solving and output sorting

Solve per-frame fields; output the left-camera map and 3D global map. Place points at the two centres; the scale bar gives peak Z-displacement about 0.143 mm.

### Static complement and delivery

Scan at rest nodes for position and residual cross-check; deliver maps, models, curves, tables and videos.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

What it can do: the XTDIC-12M returns continuous full-field housing displacement and strain, sorted into three outputs — a map for distribution, a 3D view for uplift, curves for time. Onset and merging of two centres, low-displacement corners, post-peak fluctuation and a fallback short of zero share one record.

Conditions: adequate speckle contrast and density, a full-face field, a reference before swelling, synchronised acquisition with traceable switching.

Boundary: time-resolved fields, not absolute geometry at rest nodes — that comes from blue light. No safety verdict; map colours depend on the scale bar.

Excessive or not worth the cost: if only end-state deformation matters, gauges are simpler; if a few positions suffice, single-point sensors work; if deformation drowns in noise, full-field resolution pays nothing; without speckle or a workable field, the optical chain cannot be built.

<a id="english-section-13"></a>

## Frequently asked questions

### Can DIC work without blue-light scanning?

Yes on the dynamic side: continuous acquisition, centre evolution and curves short of zero remain. Missing is absolute geometry at rest nodes, so one evidence chain drops; a scan can be added later.

### What if the field misses part of the face?

Corners and tabs leave the non-uniformity comparison; the merged high band may be cut off. Confidence falls, and re-acquisition must align to the same reference.

### Are more feature points always better?

Points were placed at the two bulge centres to read peak timing and fallback. Count should match the question — two curves already support residual judgement; the source gives none.

<a id="english-section-14"></a>

## Conclusion

Configuration gives every output a path back: the field sets the view, speckle and reference set the datum, synchronisation ties time to conditions, outputs make results readable, and blue light supplies a second witness. Check the chain before choosing dynamic full-field measurement.

<a id="english-section-15"></a>

## References

[XTDIC high-temperature application](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC and blue-light 3D scanning for EV battery charge-discharge deformation](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>
