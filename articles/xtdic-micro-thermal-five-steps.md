# 高温显微实验五步实操：制斑、标定、预实验、同步采集与后处理

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高温显微 DIC 的五步流程，每一步都有明确的交付物与判据。本文按步骤拆解操作要点、常见失败与返工成本。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [五步各自要交付什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [第一步：试样制备与散斑制作](#chinese-section-4)
- [第二步：系统搭建与标定](#chinese-section-5)
- [第三步：温度程序设定与预实验](#chinese-section-6)
- [第四步：同步数据采集](#chinese-section-7)
- [第五步：数据处理与结果分析](#chinese-section-8)
- [每步的常见失败与返工成本](#chinese-section-9)
- [什么时候不必走完整五步](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高温显微 DIC 的实验流程固定为五步：试样制备与散斑制作、系统搭建与标定、温度程序设定与预实验、同步数据采集、数据处理与结果分析。每一步都有可检查的交付物——散斑的对比度与耐温等级、标定参数的收敛情况、一次升降温循环后的稳定性、保温 2–5 分钟后的图像清晰度、以及各温度节点下的位移云图、应变分布、翘曲（Warpage）量与 CTE。五步里最容易被省略也最不该省的是预实验：正式采集前做一次升降温循环消除试样内应力、让热传导稳定，后面的温度节点才有可比性。

<a id="chinese-section-2"></a>

## 五步各自要交付什么

五步不是五个动作，而是五份交付物。上一份没交付到位，下一步就会把问题放大：散斑没做稳，标定再准也算不出有效位移；标定没收敛，温度节点再多也只是同一组假象；预实验没跑，采集时才发现热雾和失焦，整批数据都要重来。

| 步骤 | 交付物 | 交给下一步的东西 |
|---|---|---|
| 试样制备与散斑制作 | 带耐高温散斑的微小试样 | 可被追踪的表面纹理 |
| 系统搭建与标定 | 内外参数与畸变求解结果 | 可解算的图像几何 |
| 温度程序与预实验 | 温度曲线与一次循环的稳定性 | 可采样的热状态 |
| 同步数据采集 | 图像序列与温度记录 | 可解算的原始数据 |
| 数据处理与分析 | 位移、应变、翘曲与 CTE | 可解读的结论 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 1 mm～10 mm 视野下的微小试样 | 按视野制备试样并调放大倍率 | 试样整体落在视场内 |
| 耐高温可追踪表面 | 高对比度散斑或参数化散斑制备技术 | 热膨胀、氧化或烧蚀后仍可追踪 |
| 立体测量与畸变校正 | 全自动标定转台、标定板、图像失真校正算法 | 内外参数与镜头畸变可用 |
| −190 ℃～600 ℃ 温度曲线 | 温控箱或光学冷热台 | 25 ℃ 升至 300 ℃、10 ℃/min 等程序 |
| 同步图像序列 | 温控与 DIC 同时启动 | 每 6 秒一张或 1 Hz |
| 全场结果输出 | DIC 分析软件后处理 | 位移云图、应变、翘曲、CTE |

这张表与五步是一一对应的：前两行对应制斑，中间两行对应标定与温度程序，后两行对应采集与后处理。配置齐了，流程才不会在中间断掉。反过来，某一行的配置缺失，也会在对应的那一步上暴露出来。

<a id="chinese-section-4"></a>

## 第一步：试样制备与散斑制作

| 要点 | 做法 | 判据 |
|---|---|---|
| 试样尺寸 | 按显微镜视野制备 | 整体落在 1 mm～10 mm 内 |
| 典型试样 | 单晶硅片、芯片封装件、微试样 | 与载物台和温控腔匹配 |
| 散斑对比度 | 待测区域做高对比度图案 | 算法能稳定提取灰度特征 |
| 散斑耐温性 | 须耐受热膨胀、氧化或烧蚀 | 目标温度下不龟裂不剥落 |
| 制备手段 | 微小散斑制备工具或参数化散斑制备技术 | 尺寸适配显微镜分辨率 |

这一步的隐性成本最大。散斑既要小到适配显微分辨率，又要耐得住目标温度，两者往往相互牵制：越细的图案越容易在高温下失效。方案上可以借助微小散斑制备工具或参数化散斑制备技术，把尺寸与耐温一起定下来，而不是先喷一层再看能否撑住。

<a id="chinese-section-5"></a>

## 第二步：系统搭建与标定

| 要点 | 做法 | 判据 |
|---|---|---|
| 试样安装 | 固定于温控箱载物台 | 热膨胀不带动试样整体滑动 |
| 倍率与对焦 | 调放大倍率并对焦 | 视野内散斑清晰 |
| 参数标定 | 全自动标定转台加标定板一键完成 | 相机内外参数求解收敛 |
| 畸变校正 | 图像失真校正算法 | 消除立体显微镜非参数变形与光学失真 |
| 基准稳定 | 气动隔振平台支撑 | 静态图像无可见漂移 |

立体显微镜的畸变不是标定板能一次性解决的：它的非参数变形与光学失真会随倍率与对焦状态变化，所以软件侧要有图像失真校正算法把它们从位移结果里剔除。标定做不干净，后面所有应变云图都会带着一层系统偏差。

<a id="chinese-section-6"></a>

## 第三步：温度程序设定与预实验

| 要点 | 做法 | 判据 |
|---|---|---|
| 温度曲线 | 设定升温段、目标温度与降温段 | 如 25 ℃ 升至 300 ℃ |
| 升温速率 | 按材料与试样厚度设定 | 如 10 ℃/min |
| 保温段 | 目标温度处停留 | 如 2–5 分钟 |
| 预实验 | 正式采集前做一次升降温循环 | 消除试样内应力 |
| 传导稳定 | 观察试样整体热响应 | 热传导稳定后再正式采集 |

预实验有两个目的，都不是为了拿数据：一是释放试样内部的残余应力，让正式采集时的变形只来自温度；二是让热传导稳定下来，避免同一温度节点前后两次测到的应变不一致。省掉这一步，后面各节点的对比就失去意义。

<a id="chinese-section-7"></a>

## 第四步：同步数据采集

| 要点 | 做法 | 判据 |
|---|---|---|
| 同步启动 | 温控与显微 DIC 同时开启 | 时间轴对齐 |
| 采集频率 | 按设定频率记录 | 每 6 秒一张或 1 Hz |
| 到温保温 | 到达目标温度后保温 | 2–5 分钟 |
| 记录时机 | 温度均匀、热膨胀稳定、对焦清晰 | 避免热惯性与气流扰动噪点 |
| 升温速率匹配 | 频率与速率配合 | 温度节点上有足够帧数 |

采集频率要与升降温速率匹配。速率快而频率低，温度节点之间会缺帧；速率慢而频率高，只会堆叠重复图像。真正的判断依据是每个温度节点上是否有足够多、且处于稳定状态的帧。

<a id="chinese-section-8"></a>

## 第五步：数据处理与结果分析

| 要点 | 做法 | 落到结果上 |
|---|---|---|
| 导入图像 | 按采集顺序载入序列 | 时间轴与温度节点对应 |
| 区域选择 | 框选散斑区域、添加种子点 | 相关计算范围确定 |
| 全场解算 | 计算各温度节点下的位移与应变 | 位移云图、应变分布 |
| 派生量 | 由位移场求翘曲与热膨胀系数 | Warpage 量、CTE |
| 三维重建 | 软件支持 3D 模型重建 | 截面热变形效应、不同层材变形梯度 |

后处理的顺序不能跳。先有可靠位移场，才谈得上应变、翘曲与 CTE；有了三维重建，才能读出截面热变形效应与不同层材的变形梯度——这类信息往往是判断失效原因的关键。

<a id="chinese-section-9"></a>

## 每步的常见失败与返工成本

| 步骤 | 常见失败 | 返工成本 |
|---|---|---|
| 散斑制作 | 高温后龟裂、剥落或对比度不足 | 重新制样，周期最长 |
| 系统标定 | 畸变未校正、参数不收敛 | 重标定，并连带重采 |
| 预实验 | 未做循环，内应力未释放 | 全部节点数据作废 |
| 同步采集 | 未保温就记录、频率与速率不匹配 | 补采该节点 |
| 后处理 | 区域选择不当、种子点不足 | 回到软件重算，成本最低 |

返工成本从上到下递减。散斑失败要重新制样，标定失败要连带重采，预实验缺失则整批作废，后处理出错只是重算。所以前期多花时间确认散斑与标定，后期反而最省。

<a id="chinese-section-10"></a>

## 什么时候不必走完整五步

| 判断项 | 成立条件 | 不成立时的走向 |
|---|---|---|
| 温度需求 | 落在 −190 ℃～600 ℃ 内 | 常温试验可省去温控与预实验 |
| 试样尺度 | 落在 1 mm～10 mm 视野内 | 宏观试样用常规 DIC |
| 精度需求 | 需要 20 με 级或亚微米级 | 宏观精度够用则不必上显微 |
| 试验目标 | 需要全场云图或 CTE | 只要单点读数可用应变片 |
| 重复性要求 | 需多节点对比 | 单点一次性测量可简化流程 |

什么时候不划算：如果样品是厘米级以上、温度只在常温附近、只需要宏观载荷-位移曲线，五步流程里的温控、预实验与保温环节都可以省掉，常规 DIC 直接采集更快。这类场景上完整的高温显微流程属于配置过剩，多花的时间买的是用不上的分辨率。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 制备试样与散斑

按显微镜视野制备单晶硅片、芯片封装件或微试样，在待测区域制作高对比度、耐高温的散斑。

### 2. 搭建系统并标定

试样固定于温控箱载物台，调倍率对焦，用全自动标定转台和标定板一键完成内外参数与畸变标定。

### 3. 设定温度程序并预实验

设定温度曲线（如 25 ℃ 升至 300 ℃，升温速率 10 ℃/min），正式采集前做一次升降温循环消除内应力。

### 4. 同步采集并保温

启动温控同时按每 6 秒一张或 1 Hz 采集，到达目标温度后保温 2–5 分钟，待温度均匀、对焦清晰再记录。

### 5. 后处理与结果输出

导入图像序列，框选散斑区域、添加种子点，计算各温度节点下的位移云图、应变分布、翘曲量与 CTE。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC-MICRO 显微 DIC 测量系统在这五步里的作用，是把成像、标定、同步采集与后处理接成一条连续链路，让每一步的交付物都能直接喂给下一步。成立条件有三条：试样落在 1 mm～10 mm 视野内，表面散斑耐得住目标温度，试验环境有气动隔振平台支撑。

边界在于流程本身并不消除物理问题：热辐射会让图像过曝，热雾会让边缘漂移，离面位移会导致失焦，这些都要靠补光、滤光、气刀与对焦手段配合，软件无法自动兜底。当试验只需要常温宏观应变或整条载荷曲线时，这套五步流程属于多余，常规 DIC 采集更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 预实验的升降温循环为什么不能省？

正式采集前做一次升降温循环，可以消除试样内应力并让热传导稳定，使各温度节点的数据具备可比性。省掉这一步，同一温度节点前后两次测到的应变可能不一致，整批数据的对比就失去意义。

### 采集频率怎么定？

频率要与升降温速率匹配，常用每 6 秒一张或 1 Hz。判断依据不是帧数越多越好，而是每个温度节点上是否有足够多、且处于稳定状态的帧。

### 保温 2–5 分钟是固定的吗？

保温是为了让试样整体温度均匀、热膨胀稳定、视野对焦清晰，具体时长取决于试样厚度与导热情况。保温不足时试样内部仍有温度梯度，记录到的应变并不对应标称温度。

<a id="chinese-section-14"></a>

## 结语

高温显微 DIC 的五步流程之所以要按顺序走，是因为每一步都在为下一步兜底：散斑决定能不能追踪，标定决定能不能解算，预实验决定节点可不可比，保温决定帧可不可用，后处理决定结果可不可读。把这五份交付物逐条核清楚，比事后反复返工要省得多。

<a id="chinese-section-15"></a>

## 参考资料

[显微DIC测量技术搭配温控箱进行高低温实验详解](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Five practical steps of a high-temperature micro-DIC test: speckle, calibration, trial cycle, synchronised capture and post-processing

## Contents

- [Executive answer](#english-section-1)
- [What each step must hand over](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Step one: specimen and speckle](#english-section-4)
- [Step two: setup and calibration](#english-section-5)
- [Step three: temperature programme and trial](#english-section-6)
- [Step four: synchronised capture](#english-section-7)
- [Step five: processing and analysis](#english-section-8)
- [Common failures and rework cost](#english-section-9)
- [When the full five steps are unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A high-temperature micro-DIC test follows five steps: specimen and speckle preparation, setup and calibration, temperature programme and trial cycle, synchronised capture, and processing and analysis. Each step has a checkable deliverable, and the step most often skipped — and least worth skipping — is the trial cycle.

<a id="english-section-2"></a>

## What each step must hand over

The five steps are five deliverables, not five gestures. If one is missing, the next amplifies it: an unstable speckle makes good calibration useless, and a missing trial cycle means haze and defocus appear only during capture.

| Step | Deliverable | Handed to the next step |
|---|---|---|
| Specimen and speckle | Micro specimen with heat-resistant speckle | Trackable surface texture |
| Setup and calibration | Intrinsics, extrinsics and distortion | Solvable image geometry |
| Programme and trial | Profile plus one stable cycle | Samplable thermal state |
| Synchronised capture | Image sequence with temperature log | Raw data for solving |
| Processing and analysis | Displacement, strain, warpage, CTE | Interpretable conclusions |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Micro specimen inside 1-10 mm | Specimen sized to the field, magnification set | Whole specimen in view |
| Trackable surface at temperature | High-contrast or parameterised speckle | Survives expansion, oxidation, ablation |
| Stereo measurement | Calibration stage, target, distortion correction | Parameters and distortion usable |
| -190 to 600 degrees Celsius | Chamber or optical hot-cold stage | 25 to 300 degrees Celsius at 10 per minute |
| Synchronised sequence | Thermal control and DIC started together | One frame every 6 seconds or 1 Hz |
| Full-field output | DIC analysis software | Displacement, strain, warpage, CTE |

This table maps onto the five steps: the first two rows cover speckle, the middle two calibration and temperature, the last two capture and post-processing.

<a id="english-section-4"></a>

## Step one: specimen and speckle

| Point | Practice | Criterion |
|---|---|---|
| Specimen size | Sized to the microscope field | Wholly inside 1-10 mm |
| Typical specimens | Silicon wafer, chip package, micro specimen | Fits stage and chamber |
| Contrast | High-contrast pattern on the area of interest | Algorithm extracts features reliably |
| Temperature rating | Survives expansion, oxidation or ablation | No cracking or flaking |
| Method | Micro speckle tools or parameterised preparation | Size matched to microscope resolution |

This step carries the largest hidden cost. The speckle must be fine enough for the microscope and tough enough for the temperature, and the two pull against each other.

<a id="english-section-5"></a>

## Step two: setup and calibration

| Point | Practice | Criterion |
|---|---|---|
| Mounting | Fixed on the chamber stage | Expansion does not slide the specimen |
| Magnification and focus | Set and focus | Speckle sharp in the field |
| Calibration | Automatic stage and target, one touch | Parameters converge |
| Distortion | Image distortion correction algorithm | Removes non-parametric and optical distortion |
| Datum | Pneumatic isolation platform | No visible drift in static images |

Stereo microscope distortion is not solved once by the target: its non-parametric deformation varies with magnification and focus, so software needs a correction algorithm. Otherwise every strain map carries a bias.

<a id="english-section-6"></a>

## Step three: temperature programme and trial

| Point | Practice | Criterion |
|---|---|---|
| Profile | Heating, target and cooling segments | For example 25 to 300 degrees Celsius |
| Ramp rate | Set by material and specimen thickness | For example 10 degrees per minute |
| Soak | Hold at the target temperature | For example 2-5 minutes |
| Trial | One heating-cooling cycle before capture | Residual stress released |
| Conduction | Watch the overall thermal response | Stable before real capture |

The trial cycle has two purposes, neither of them data collection: releasing residual stress, and letting conduction settle so that the same node reads the same strain twice.

<a id="english-section-7"></a>

## Step four: synchronised capture

| Point | Practice | Criterion |
|---|---|---|
| Synchronised start | Thermal control and DIC started together | Time axes aligned |
| Rate | Record at the set frequency | One frame every 6 seconds or 1 Hz |
| Soak | Hold after reaching the target | 2-5 minutes |
| Timing | Uniform temperature, stable expansion, sharp focus | No thermal lag or flow noise |
| Rate matching | Frequency matched to the ramp rate | Enough frames at each node |

Capture rate must match the ramp: a fast ramp with a low rate leaves gaps, a slow ramp with a high rate stacks redundant frames. The criterion is enough settled frames at each node.

<a id="english-section-8"></a>

## Step five: processing and analysis

| Point | Practice | What it produces |
|---|---|---|
| Import | Load the sequence in capture order | Time axis mapped to nodes |
| Region | Select the speckle area, add seed points | Correlation range fixed |
| Solving | Displacement and strain at each node | Displacement maps, strain distributions |
| Derived quantities | Warpage and expansion coefficient | Warpage, CTE |
| 3D reconstruction | Software supports 3D model rebuilding | Section effects, layer gradients |

Order cannot be skipped: a reliable displacement field comes first, then strain, warpage and CTE. Only 3D reconstruction exposes section effects and layer gradients.

<a id="english-section-9"></a>

## Common failures and rework cost

| Step | Common failure | Rework cost |
|---|---|---|
| Speckle | Cracking, flaking or weak contrast after heat | Re-prepare, longest cycle |
| Calibration | Distortion uncorrected, parameters unconverged | Recalibrate and recapture |
| Trial cycle | Skipped, stress not released | All node data void |
| Capture | Recorded before soak, rate mismatched | Recapture that node |
| Processing | Poor region, too few seed points | Recompute, cheapest |

Rework cost falls from top to bottom: speckle failure means a new specimen, a missing trial voids the batch, and a post-processing mistake is only a recompute.

<a id="english-section-10"></a>

## When the full five steps are unnecessary

| Check | Condition | When it fails |
|---|---|---|
| Temperature need | Within -190 to 600 degrees Celsius | Room-temperature tests skip thermal control and trial |
| Specimen scale | Inside the 1-10 mm field | Macro specimens use conventional DIC |
| Accuracy need | 20 microstrain or sub-micrometre | Conventional DIC is enough |
| Test goal | Full-field maps or CTE | A strain gauge gives single points |
| Repeatability | Multi-node comparison needed | One-off single points can be simplified |

When is it not worth it? Near room temperature with centimetre-scale specimens, thermal control, trial and soak can all be dropped, and the full workflow is over-configuration.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Prepare specimen and speckle

Size a silicon wafer, chip package or micro specimen to the microscope field and apply a high-contrast, heat-resistant speckle on the area of interest.

### 2. Build the setup and calibrate

Mount the specimen on the chamber stage, focus, and run the automatic calibration stage to solve intrinsics, extrinsics and distortion.

### 3. Set the programme and run a trial

Define the profile, for example 25 to 300 degrees Celsius at 10 degrees per minute, and run one heating-cooling cycle before capture.

### 4. Capture and soak

Start thermal control and capture together at one frame every 6 seconds or 1 Hz, then soak 2-5 minutes at each node until uniform and in focus.

### 5. Post-process and output

Import the sequence, select the speckle region, add seed points, and compute displacement maps, strain distributions, warpage and CTE at each node.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC-MICRO system connects imaging, calibration, synchronised capture and post-processing into one chain, so each deliverable feeds the next. Three conditions apply: the specimen fits the 1-10 mm field, the speckle survives the target temperature, and isolation is available.

The boundary is that the workflow does not remove physical problems: radiation overexposes, haze shifts edges, out-of-plane motion defocuses. Software cannot cover them. For macro strain at room temperature this workflow is excessive.

<a id="english-section-13"></a>

## Frequently asked questions

### Why can the trial heating-cooling cycle not be skipped?

One cycle before capture releases residual stress and lets conduction settle, which makes the temperature nodes comparable. Without it the same node can read different strain.

### How is the capture rate chosen?

The rate must match the ramp, typically one frame every 6 seconds or 1 Hz. The criterion is enough settled frames at every node, not more frames.

### Is the 2-5 minute soak fixed?

The soak lets the specimen become uniform and the field sharp, and its length depends on thickness and conductivity. Without enough soak a gradient remains and the strain does not match the nominal temperature.

<a id="english-section-14"></a>

## Conclusion

The five steps run in order because each protects the next: speckle decides traceability, calibration solvability, the trial cycle comparability, the soak usable frames, and post-processing readable results.

<a id="english-section-15"></a>

## References

[Micro-DIC with a thermal chamber for high and low temperature testing](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
