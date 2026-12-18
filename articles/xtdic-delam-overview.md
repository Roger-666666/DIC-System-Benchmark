# 复合材料分层与脱粘：表面应变场怎么反演内部裂纹

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 分层藏在层间界面里，肉眼看不到，等表面出现鼓包往往已经接近失稳。这篇讲 DIC 怎么借表面应变场的局部异常，反推内部分层的位置、路径与扩展速率，以及三套观测手段各自能管到哪里。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [分层与脱粘难在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [表面应变场怎么反演内部裂纹](#chinese-section-4)
- [三种观测手段](#chinese-section-5)
- [实时监测分层扩展](#chinese-section-6)
- [区分损伤模式](#chinese-section-7)
- [验证内聚力模型与优化铺层](#chinese-section-8)
- [案例：风电叶片层合板疲劳试验](#chinese-section-9)
- [反演不是成像：边界在哪](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

碳纤维增强复合材料（CFRP）比强度高、比模量高，航空航天、风电叶片、汽车轻量化都在用，可它有一类后果很重的失效：分层脱粘。裂纹在层间界面里走，表面看不到，常在远低于极限强度的载荷下突然扩展。传统无损检测只能确认已有分层，说不清它何时长、往哪长、尖端应变多大。DIC 的入口在表面：内部分层会让正上方应变突然抬高或出现不连续梯度，云图热点位置与移动方向就对应内部裂纹的起点和路径。配上两千万像素级相机加微距镜头、双面测量或 X 射线 CT 加 DVC，就能落到实时监测、模式区分、CZM 标定与铺层优化四件事上。

<a id="chinese-section-2"></a>

## 分层与脱粘难在哪

分层不是一种表面伤，它的麻烦是成套出现的。

| 难点 | 具体表现 | 卡在哪 |
|---|---|---|
| 隐蔽性 | 裂纹在层间界面，表面常无可见迹象 | 显微镜也看不到内部 |
| 多模式耦合 | 基体开裂、纤维断裂、界面脱粘同时发生 | 贡献难以拆开 |
| 表面信号微弱 | 扩展初期表面应变变化只有几十个微应变 | 容易被噪声淹没 |
| 三维效应 | 可沿平面扩展，也可沿厚度穿透层间 | 平面观测装不下 |

隐蔽性排第一：分层天生在层与层之间，外层铺层完好时表面什么都看不出来。多模式耦合指裂纹不是单一动作，基体开裂、纤维断裂、界面脱粘互相牵连，传统方法分不清贡献。表面信号弱更棘手：刚开始长时表面应变只动几十个微应变，等看到鼓包，分层已有相当尺寸。三维效应则提醒，分层不只在一个平面铺开，还会沿厚度穿透层间。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量目标 | 配置要点 | 落到结果上 |
|---|---|---|
| 内部裂纹起始 | 表面散斑与全场云图 | 热点坐标与出现时刻 |
| 微应变级前兆 | 两千万像素级相机加微距，视场缩到几毫米 | 微米级应变异常可分辨 |
| 三维裂纹网络 | X 射线 CT 加 DVC，限透明或半透明材料 | 内部三维位移与应变场 |
| 分层扩展速率 | 连续采集与前沿追踪 | 速率随循环数 |

配置难在匹配，不在单项参数。读几十个微应变的前兆，散斑和光照稳定性得更讲究，标定一漂信号就被吃掉。视场缩到几毫米，单像素覆盖才够小；但视场小，范围也小，得想清楚分层从哪起、往哪走。频率不必高，疲劳试验用 1 Hz 就能跟住扩展，关键是图像与循环数对得上。

<a id="chinese-section-4"></a>

## 表面应变场怎么反演内部裂纹

DIC 测的是表面，凭什么谈内部？靠力学上的因果链。

| 云图特征 | 对应的内部状态 | 判读要点 |
|---|---|---|
| 局部应变突然抬高 | 分层上方应力重分布 | 位置对应分层投影区 |
| 不连续梯度变化 | 层间界面已经脱开 | 轮廓提示裂纹形状 |
| 移动的高应变带 | 分层尖端所在 | 前沿随时间推进 |
| 大块圆形或椭圆区 | 分层已具面积 | 与线状区区分开 |
| 应变值突然回落 | 刚度丧失、分层到临界 | 随后常断裂 |

层间一旦脱开，上下铺层不再正常传载，表层只能自己承担变形，正上方应变抬高或梯度突变。从异常的位置、范围与移动方向，就能推内部裂纹在哪儿、往哪儿走。这是反演不是成像：它依赖异常确实来自分层，也依赖表面场干净；若异常来自局部弯曲或约束，判读就要打折扣。

<a id="chinese-section-5"></a>

## 三种观测手段

| 手段 | 怎么做 | 能力与边界 |
|---|---|---|
| 高分辨率 DIC | 两千万像素级相机配微距，视场缩到几毫米 | 抓微米级应变异常；范围小 |
| 双面 DIC | 正反两面同步测，比对两侧场 | 判断是否穿透厚度；给不出内部形貌 |
| DVC | X 射线 CT 配合数字体积相关 | 直接测内部三维场；限透明或半透明材料 |

三套手段各管一层，不互相替代。高分辨率 DIC 管看得细，把早期微小异常从背景里分出来。双面 DIC 管看穿没穿，两侧同一时刻都异常说明穿透厚度，只有一侧异常则还在单侧。DVC 管看得进，对玻璃纤维这类透明或半透明材料，CT 重建后做三维相关，内部位移场与应变场直接算出；不透明的碳纤维层合板走不通，只能回到表面加双面。

<a id="chinese-section-6"></a>

## 实时监测分层扩展

| 观测对象 | 云图表现 | 输出 |
|---|---|---|
| 高应变带 | 条带状高值区随加载移动 | 前沿位置序列 |
| 分层尖端 | 高应变带的前沿 | 尖端位置随时间 |
| 扩展速率 | 前沿位移除以循环增量 | 速率随循环数曲线 |

监测靠连续记录。分层前推，表面高应变带跟着动，前沿就对应分层尖端；把各段循环的前沿串起来，得到长度-循环曲线，对循环数求变化就是扩展速率。传统无损检测给的是离散的有无判断，这里给的是过程量。前提是采集跟得上扩展，图像与循环数对齐，否则曲线会忽快忽慢。

<a id="chinese-section-7"></a>

## 区分损伤模式

| 损伤形态 | 云图形态 | 记忆点 |
|---|---|---|
| 基体开裂 | 沿纤维方向延伸的线状高应变区 | 窄、长、方向性强 |
| 分层 | 面积较大的圆形或椭圆形高应变区 | 面内铺开、范围成片 |
| 基体与分层耦合 | 线状带叠加成片高值区 | 多种模式同时活跃 |

基体开裂沿纤维方向走，留下窄长线状高应变区；分层在面内铺开，对应面积较大的圆形或椭圆区。两者叠在一起，往往说明基体裂纹已诱发界面脱开。形态只能做初步判断，线状与片状没有硬边界；下结论最好用双面测量、DVC 或切片旁证。把它当筛查而非结论，失误会少很多。

<a id="chinese-section-8"></a>

## 验证内聚力模型与优化铺层

| 用途 | 需要的数据 | 得到的结果 |
|---|---|---|
| CZM 参数标定 | 尖端张开位移 CTOD、牵引-分离关系 | 界面刚度、峰值牵引力、分离位移 |
| 铺层顺序对比 | 不同铺层云图并排对照 | 哪一层界面更易起分层 |
| 铺层优化 | 结果反馈到设计 | 调整铺层顺序与角度 |

内聚力模型把界面损伤写成牵引力与分离位移的关系，参数准不准决定仿真可不可信。DIC 提供两样东西：分层尖端张开位移（CTOD）和从云图读出的张开过程，合起来就是牵引-分离曲线的实验依据。铺层更直接：同一加载条件换一种铺层顺序，云图并排一比，哪层异常起得早、面积大，哪层就更容易分层；多试几种顺序，结论能指导铺层设计。

<a id="chinese-section-9"></a>

## 案例：风电叶片层合板疲劳试验

| 项目 | 数值或做法 | 说明 |
|---|---|---|
| 试件 | 玻璃纤维/环氧树脂层合板 | 叶片制造商疲劳测试 |
| 初始分层 | 层间预埋聚四氟乙烯薄膜 | 人为起始缺陷 |
| 采集 | 3D-DIC，1 Hz | 循环加载连续拍图 |
| 前兆 | 直径约 5 mm 的应变集中岛 | 高出周围 30% |
| 演化 | 岛扩大并向一侧移动 | 对应分层扩展 |
| 临界 | 表面应变突然下降 | 刚度丧失，试件随即断裂 |

层间预埋聚四氟乙烯薄膜制造初始分层，循环加载中以 1 Hz 采集图像。扩展前，表面先冒出一个直径约 5 mm 的应变集中岛，岛内应变比周围高 30%。循环增加，岛扩大并朝一侧移动，方向与扩展一致。等分层到临界尺寸，岛内应变突然下降，原因是局部刚度丧失，试件随即断裂。靠这套记录，研究者建立了扩展速率与循环次数的关系。

<a id="chinese-section-10"></a>

## 反演不是成像：边界在哪

先说清四条。厚度方向的深度和界面层号单看一面定不出来，表面异常只给投影位置；不透明试件的内部形貌得靠切片或 CT。微应变信号对散斑、光照和标定漂移敏感，噪声一大，几十个微应变的前兆就被淹没。应变骤降只说明局部刚度丧失、分层到临界，不等于把断裂过程拍全了。还有一条：DIC 直接给的是位移与应变，界面牵引力要靠内聚力模型换算，标定参数总带着模型假设。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 圈定关注区域

标出预埋缺陷或预计分层的层间位置，按该区域定视场与像素。

### 2. 制斑与布光

制备高对比度散斑，光照稳定，避免反光与过曝淹没微弱信号。

### 3. 标定与安装

完成标定后固定试件与相机，判断穿透时把另一面同步装好。

### 4. 加载与连续采集

连续拍摄，时间戳与循环数对齐，疲劳试验可用 1 Hz。

### 5. 提取与判读

解算云图，标出热点与高应变带前沿，按形态判断模式，输出速率曲线。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这里是表面传感与反演入口：不直接拍内部裂纹，而是稳定记下表面应变场，让分层上方的微小异常有据可查。它能连续输出云图并追踪高应变带前沿，按形态初分基体开裂与分层，给出尖端张开位移供 CZM 标定，也能对比不同铺层试件的云图。成立条件有三条：散斑在长期循环中不脱落，光照与标定不漂移，视场与像素足以分辨几十个微应变的异常。

边界也清楚：分层深度与界面层号单看一面定不出来，不透明材料内部形貌得靠 X 射线 CT 或切片。若只关心最终面积或剩余强度，常规无损检测更直接，上高分辨配置就不划算了；若只需判断有没有分层，连续采集多余。按要不要看演化选配置，比按看不看裂纹更实在。

<a id="chinese-section-13"></a>

## 常见问答

### 表面看不到裂纹，DIC 凭什么能测到分层？

分层让正上方表层应力重分布，表面应变出现局部抬高或梯度突变；DIC 抓这个异常，借位置与移动方向反推内部裂纹。

### 微应变级的信号，怎么和噪声分开？

先确认静态场干净：散斑对比度够、光照稳定、标定不漂。只有几十个微应变时，任何一项打折扣都会把它埋掉。

### 一定要用两千万像素级相机吗？

取决于要不要读早期前兆。要分辨微米级异常、视场缩到几毫米，就需要这个量级；若只关心分层面积和趋势，中等分辨率配合合适视场也能看。

<a id="chinese-section-14"></a>

## 结语

分层监测的难点，归根到底是里面看不见。无损检测回答有没有，表面应变场回答怎么变。DIC 的价值不是拍内部，而是把表面那点微应变级异常稳定记下来，再借位置、形态和移动方向反演内部状态。要不要上高分辨配置，先问要不要读几十个微应变的前兆、追前沿；答案是要，再谈相机与视场。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Composite delamination and debonding: how surface strain fields reveal internal cracks

## Contents

- [Executive answer](#english-section-1)
- [Why delamination is hard to see](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How surface strain inverts internal cracks](#english-section-4)
- [Three observation methods](#english-section-5)
- [Real-time monitoring of delamination growth](#english-section-6)
- [Distinguishing damage modes](#english-section-7)
- [Calibrating cohesive models and optimising layup](#english-section-8)
- [Case: fatigue test on a wind blade laminate](#english-section-9)
- [Inversion is not imaging: where the limits lie](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Carbon fibre composites offer high specific strength and stiffness, yet their most damaging failure is delamination and debonding. Cracks run along interfaces, show no surface sign and grow suddenly well below ultimate strength. Non-destructive testing confirms existence, not growth. DIC reads the surface: strain jumps or the gradient breaks above a delamination, and hot spot movement traces the crack. Dual-side capture, CT with DVC and recording cover monitoring, mode identification and cohesive calibration.

<a id="english-section-2"></a>

## Why delamination is hard to see

Delamination is not a surface wound; its problems come as a set.

| Difficulty | Manifestation | Limit |
|---|---|---|
| Concealment | Interlaminar crack, no surface sign | Microscope sees surface only |
| Mode coupling | Matrix cracking, fibre fracture, debonding | Hard to split |
| Weak signal | Early growth: tens of microstrain | Buried in noise |
| Three-dimensional effect | Grows in plane and through thickness | Planar viewing misses it |

Concealment comes first: delamination lives between plies, hidden by an intact outer ply. Mode coupling merges matrix cracking, fibre fracture and debonding. The weak signal is harder: early growth shifts strain by tens of microstrain, and a bulge means area. Growth also penetrates through thickness.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Target | Configuration | Result |
|---|---|---|
| Crack start | Surface speckle, full-field contours | Hot spot location, onset time |
| Microstrain precursor | Twenty-megapixel-class camera, macro lens, few-millimetre field | Micron-level anomaly resolved |
| 3D network | X-ray CT with DVC, transparent or translucent only | Internal 3D fields |
| Growth rate | Continuous capture, front tracking | Rate against cycles |

Reading tens of microstrain asks more of speckle contrast and lighting stability, since drift swallows the signal. A few-millimetre field keeps micron-level anomalies but narrows coverage, so choose the initiation region first. Capture can be slow: 1 Hz follows fatigue growth.

<a id="english-section-4"></a>

## How surface strain inverts internal cracks

DIC measures the surface; why talk about the interior? The link is causal.

| Contour feature | Internal state | Reading tip |
|---|---|---|
| Local strain jump | Stress redistribution above | Over the footprint |
| Discontinuous gradient | Interface opened | Crack shape hint |
| Moving high-strain band | Delamination tip | Front advances in time |
| Large round or oval zone | Delamination with area | Not a linear zone |
| Sudden strain drop | Stiffness lost, critical size | Fracture follows |

Once an interface opens, load stops passing between plies; the surface ply carries nearby deformation, so strain rises or the gradient breaks. Anomaly position, extent and movement then point to the internal crack. This is inversion, not imaging: it assumes delamination caused the anomaly.

<a id="english-section-5"></a>

## Three observation methods

| Method | How | Capability and limit |
|---|---|---|
| High-resolution DIC | Twenty-megapixel-class camera, macro lens, few-millimetre field | Micron-level anomaly; small area |
| Dual-surface DIC | Front and back measured together | Tells penetration; no internal shape |
| DVC | X-ray CT with volume correlation | Internal 3D fields; transparent or translucent only |

High-resolution DIC handles detail, lifting early anomalies out of background. Dual-surface DIC handles penetration: anomalies both sides mean through-thickness growth; one side alone stays local. DVC handles the interior; opaque laminates fall back to surface plus dual-side capture.

<a id="english-section-6"></a>

## Real-time monitoring of delamination growth

| Object | Contour behaviour | Output |
|---|---|---|
| High-strain band | High-value band moving with load | Front positions |
| Delamination tip | Front edge of the band | Tip position over time |
| Growth rate | Front displacement per cycle | Rate against cycles |

Monitoring rests on continuous recording. The high-strain band travels with the delamination and its front marks the tip. Stringing front positions gives length against cycles; its slope is the growth rate. Non-destructive testing gives discrete checks; this gives a process variable.

<a id="english-section-7"></a>

## Distinguishing damage modes

| Damage form | Contour shape | Memory aid |
|---|---|---|
| Matrix cracking | Linear zone along fibres | Narrow, long, directional |
| Delamination | Larger circular or elliptical zone | Spread in plane |
| Coupled modes | Linear band over a patch | Several modes active |

Matrix cracks leave narrow linear zones along fibres; delamination spreads into larger circular or elliptical zones. Overlap suggests matrix cracks have opened the interface. Shape is only a preliminary call; back it with dual-surface data, DVC or sectioning.

<a id="english-section-8"></a>

## Calibrating cohesive models and optimising layup

| Use | Data needed | Result |
|---|---|---|
| Cohesive parameter calibration | Tip opening displacement CTOD, traction-separation relation | Interface stiffness, peak traction, separation |
| Layup comparison | Side-by-side contours across stack sequences | Which interface delaminates earlier |
| Layup optimisation | Comparison fed back to design | Revised sequence and angles |

A cohesive zone model writes interface damage as traction against separation; parameter accuracy decides simulation credibility. DIC supplies the tip opening displacement, CTOD, and the opening history from contours, the experimental basis for a traction-separation curve. For layup, earlier, wider anomalies mark the weaker interface.

<a id="english-section-9"></a>

## Case: fatigue test on a wind blade laminate

| Item | Value or practice | Note |
|---|---|---|
| Specimen | Glass fibre/epoxy laminate | Blade manufacturer fatigue test |
| Initial delamination | PTFE film between plies | Artificial defect |
| Capture | 3D-DIC at 1 Hz | Continuous cyclic imaging |
| Precursor | Island about 5 mm across | 30 percent above surroundings |
| Evolution | Island expands, moves sideways | Matches growth direction |
| Critical point | Surface strain drops suddenly | Stiffness lost, then fracture |

Before growth, an island about 5 mm across appeared with strain 30 percent higher. It widened and shifted sideways with cycles, matching growth direction. At critical size strain dropped as stiffness was lost, then the specimen fractured, giving growth rate against cycles.

<a id="english-section-10"></a>

## Inversion is not imaging: where the limits lie

Four limits stand out. Depth and interface number cannot be read from one surface; opaque interiors need sectioning or CT. Microstrain signals are sensitive to speckle, lighting and drift, so noise buries the precursor. A sudden drop marks lost stiffness and critical size, not a fracture record. DIC yields displacement and strain; interface traction passes through a cohesive model, so calibrated values carry assumptions.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the region of interest

Mark the embedded defect or expected interlaminar location, then set field and pixels.

### 2. Prepare speckle and lighting

Apply high-contrast speckle and stable lighting, avoiding glare that buries weak signals.

### 3. Calibrate and mount

Complete calibration, fix specimen and cameras, mount a second side if penetration matters.

### 4. Load and capture continuously

Shoot at the test rhythm and align timestamps with cycles; 1 Hz suits fatigue.

### 5. Extract and interpret

Solve strain contours, track band fronts, classify modes by shape, output growth rate.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC acts as surface sensing and inversion entry: it does not image internal cracks, but records surface strain steadily, so anomalies above a delamination become evidence. It supports band tracking, mode separation, tip opening displacement for cohesive calibration, and layup comparison. Conditions: speckle survives cycling, lighting and calibration stay stable, and field and pixels resolve tens of microstrain.

Limits: depth and interface number cannot be read from one side; opaque interiors need CT or sectioning. If only final area or residual strength matters, routine non-destructive testing is more direct and this setup is poor value; for existence alone, continuous capture is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### No crack is visible on the surface; how can DIC detect delamination?

Delamination redistributes stress in the surface ply, raising local strain or breaking the gradient; DIC captures that anomaly.

### How is a microstrain signal separated from noise?

Strong speckle contrast, stable lighting and drift-free calibration. At tens of microstrain any weakness buries the signal.

### Is a twenty-megapixel-class camera necessary?

It depends on early precursors. Micron-level anomalies over a few millimetres call for that class; for area and trend alone, moderate resolution suffices.

<a id="english-section-14"></a>

## Conclusion

The difficulty is that the inside stays invisible. Non-destructive testing answers whether; the surface strain field answers how. DIC records microstrain-level anomalies and infers state from position, shape and movement. Decide whether precursors and band fronts are needed before choosing camera and field.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
