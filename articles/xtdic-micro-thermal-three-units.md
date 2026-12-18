# 测量头、冷热台与隔振平台：高温显微 DIC 的工位怎么搭

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高温显微 DIC 的难点不在仪器单件，而在测量头、冷热台与隔振平台三者的互相约束。本文按单元参数、光路与搭建顺序展开。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [工位要同时满足哪三件事](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [测量头：显微镜、双相机与光源](#chinese-section-4)
- [冷热台：温度范围、绝热罩与观察窗](#chinese-section-5)
- [隔振平台与自动标定转台](#chinese-section-6)
- [三单元之间的互相约束](#chinese-section-7)
- [光路与热流的物理路径](#chinese-section-8)
- [搭建顺序与验收检查](#chinese-section-9)
- [什么时候不必搭这套工位](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高温显微 DIC 的工位由三块拼成：显微 DIC 测量头（高倍体式显微镜、双工业相机、高精度光源、DIC 分析软件，测量视野 1 mm～10 mm，应变测量精度可达 20 με）；温控加载单元（温控箱或光学冷热台，−190 ℃～600 ℃ 可定制，配绝热罩、观察窗与高精度温度控制模块，控温精度可达 ±0.1 ℃）；隔振与辅助平台（气动隔振平台加自动标定转台）。搭工位的关键不是把三件摆在一起，而是处理它们之间的约束：倍率决定视野与景深，温度上限决定绝热与散斑耐温等级，隔振水平决定 20 με 能不能兑现。顺序上先定温度与尺度，再定倍率，最后才谈相机与光源。

<a id="chinese-section-2"></a>

## 工位要同时满足哪三件事

一个可用的高温显微 DIC 工位，必须在同一张光学平台上同时满足三件事：看得见（试样表面在 1 mm～10 mm 的视野里有足够对比度的散斑）、控得住（试样处在可编程的温度场里，−190 ℃～600 ℃，控温精度 ±0.1 ℃）、站得稳（气动隔振平台把环境振动压到显微量级以下）。三件事里任何一件没到位，另外两件做得再细也拿不到可信数据。工位验收时最好逐条对着这张表核一遍，而不是只看仪器是否通电、能否出图。

| 工位要求 | 承担单元 | 不到位的后果 |
|---|---|---|
| 看得见 | 显微 DIC 测量头 | 散斑糊成一片灰，无法追踪 |
| 控得住 | 温控加载单元 | 温度节点不可复现，应变对不上标称温度 |
| 站得稳 | 隔振与辅助平台 | 振动变成虚假位移 |
| 算得出 | 标定转台加解算软件 | 内外参数与畸变无从求解 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 微米尺度全场位移与应变 | 测量头（体式显微镜加双工业相机） | 2D/3D 测量、位移与应变云图 |
| 1 mm～10 mm 视野 | 显微镜倍率与相机靶面配合 | 试样尺寸与视场匹配 |
| 20 με 应变精度 | 高精度光源加高对比度散斑 | 灰度质量支撑亚像素解算 |
| −190 ℃～600 ℃ 温度场 | 温控箱或光学冷热台 | 可编程升降温曲线 |
| ±0.1 ℃ 控温 | 高精度温度控制模块 | 温度节点可复现 |
| 稳定测量基准 | 气动隔振平台加自动标定转台 | 立体参数一次标定到位 |

这张表读下来的顺序就是搭工位的顺序。需求里最硬的两条是温度范围和视野：它们一旦定下，绝热设计、观察窗尺寸、倍率与散斑方案就都被锁定了，剩下的配置只是在这个框架里填空。

<a id="chinese-section-4"></a>

## 测量头：显微镜、双相机与光源

| 组成 | 作用 | 显微与高温下的注意点 |
|---|---|---|
| 高倍体式显微镜 | 把微米细节放大到像素 | 倍率越高景深越浅 |
| 双工业相机 | 提供视差，支持 2D/3D 测量 | 双目参数须与倍率配套 |
| 高精度光源 | 提供稳定照明 | 高温下需配合滤光方案 |
| DIC 分析软件 | 子集匹配与应变解算 | 含图像失真校正算法 |

测量视野通常 1 mm～10 mm，应变测量精度可达 20 με。体式显微镜带来一个特有的问题：它的非参数变形与光学失真会混进图像里，所以软件侧要有图像失真校正算法把这些干扰消掉，否则解出的位移里既有真实变形也有光学假象。

<a id="chinese-section-5"></a>

## 冷热台：温度范围、绝热罩与观察窗

| 组成 | 作用 | 约束 |
|---|---|---|
| 温控箱或光学冷热台 | 提供温度场 | 范围 −190 ℃～600 ℃，可定制 |
| 绝热罩 | 阻隔热量向光路扩散 | 决定镜头能靠多近 |
| 观察窗 | 让光路穿过腔体 | 窗口材料与镀膜影响成像 |
| 温度控制模块 | 控温与程序化升降温 | 控温精度可达 ±0.1 ℃ |

观察窗是工位里最容易被低估的一环。镜头隔着它成像，窗口两侧温差会诱发热空气对流，光路被偏折后图像边缘漂移；窗口本身的透过特性还会改变照明效率。所以绝热罩与观察窗不是附件，而是和测量头同等重要的光学元件。

<a id="chinese-section-6"></a>

## 隔振平台与自动标定转台

| 组成 | 作用 | 缺了会怎样 |
|---|---|---|
| 气动隔振平台 | 提供稳定测量基准 | 振动在显微量级下被放大成像素位移 |
| 自动标定转台 | 带动标定板完成多姿态成像 | 内外参数与镜头畸变无法求解 |
| 标定板 | 提供已知几何特征 | 立体测量失去基准 |
| 载物台 | 固定试样于温控腔内 | 试样位移与热膨胀混在一起 |

显微量级下，隔振不是「有更好」，而是前提。1 mm～10 mm 的视野里，几十纳米的环境振动就足以在图像上留下可辨识的像素偏移，而这类偏移在解算后会被当成真实位移。自动标定转台的价值同样直接：手动摆姿态既慢又难重复，全自动转台把标定变成一键动作。

<a id="chinese-section-7"></a>

## 三单元之间的互相约束

| 约束关系 | 一端 | 另一端 | 后果 |
|---|---|---|---|
| 倍率与景深 | 放大倍率提高 | 景深变浅 | 离面位移更容易导致失焦 |
| 温度与绝热 | 目标温度提高 | 绝热与观察窗要求提高 | 镜头可达距离缩短 |
| 温度与散斑 | 目标温度提高 | 散斑耐温等级提高 | 普通喷漆可能龟裂剥落 |
| 振动与精度 | 振动水平升高 | 应变精度下降 | 20 με 无法兑现 |
| 视野与试样 | 视野收窄 | 试样尺寸上限收紧 | 超出需拼接或换方案 |

这五条约束说明：工位不是三件设备的清单，而是一个需要联立求解的方程。改任何一个参数，都会沿着这张表传到另外两个单元上。实际搭建中最常见的返工，就是先定了倍率再补温度——那时工作距离和散斑方案都得推倒重来。

<a id="chinese-section-8"></a>

## 光路与热流的物理路径

| 路径 | 起点 | 终点 | 引起的现象 |
|---|---|---|---|
| 光路 | 光源 | 相机靶面 | 成像与灰度质量 |
| 热传导 | 温控腔 | 试样内部 | 温度梯度与热惯性 |
| 热辐射 | 试样表面 | 镜头 | 过曝、散斑对比度下降 |
| 热对流 | 观察窗外 | 光路 | 图像漂移与失真 |
| 振动 | 地面与设备 | 测量基准 | 虚假位移 |

理清这五条路径，就知道每一项应对措施在防什么：窄带滤光片挡的是热辐射，气刀吹散的是热对流，保温 2–5 分钟等的是热传导，隔离平台压的是振动。措施和物理路径一一对应，工位才不会靠反复试错搭出来。

<a id="chinese-section-9"></a>

## 搭建顺序与验收检查

| 顺序 | 动作 | 验收判据 |
|---|---|---|
| 1 | 按温度范围选温控单元与绝热罩 | 腔体与观察窗满足目标温度 |
| 2 | 按试样尺度定倍率与视野 | 试样落在 1 mm～10 mm 内 |
| 3 | 架设测量头并调焦 | 散斑清晰、灰度分布稳定 |
| 4 | 落位气动隔振平台 | 静态图像无可见漂移 |
| 5 | 用自动标定转台完成标定 | 内外参数与畸变求解收敛 |
| 6 | 空腔跑一次升降温循环 | 图像无漂移、对焦不丢失 |

顺序不能倒。先搭温控再定倍率，是因为温度上限会改变可用的镜头距离与散斑方案；先落隔振再做标定，是因为标定结果本身会被振动污染。空腔先跑一遍循环，是把热雾与离面失焦的问题暴露在装试样之前。

<a id="chinese-section-10"></a>

## 什么时候不必搭这套工位

| 判断项 | 成立条件 | 不成立时的走向 |
|---|---|---|
| 试样尺度 | 落在 1 mm～10 mm 视野内 | 超出则需拼接或换方案 |
| 温度需求 | 落在 −190 ℃～600 ℃ 内 | 超范围要定制或换路线 |
| 精度需求 | 需要 20 με 级或亚微米级 | 宏观精度够用则不必上显微 |
| 空间与预算 | 有独立光学平台与气浮隔振条件 | 装不下隔振平台则数据不稳 |
| 试验频次 | 长期反复做同类微尺度试验 | 偶尔一次可考虑外部测试资源 |

什么时候不划算：如果试样是厘米级以上、温度只在常温附近、只需要宏观载荷-位移曲线，那么常规 DIC 加普通温控箱已经够用，显微量级的倍率、景深与隔振约束反而成了负担。这类场景属于配置过剩，多花的钱买的是用不上的分辨率。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定温度范围与试样尺度

先明确目标温度是否落在 −190 ℃～600 ℃ 内、试样是否落在 1 mm～10 mm 视野内，据此锁定温控单元与倍率。

### 2. 架设测量头并调焦

装好体式显微镜、双工业相机与高精度光源，把试样放到载物台上，调倍率对焦，确认散斑清晰。

### 3. 落位隔振平台并做标定

把整套光路放在气动隔振平台上，用自动标定转台和标定板一键完成相机内外参数与镜头畸变标定。

### 4. 空腔跑一次升降温循环

设定温度曲线（如从 25 ℃ 升至 300 ℃，升温速率 10 ℃/min），空腔跑一遍，确认图像不漂移、对焦不丢。

### 5. 同步采集与后处理

启动温控同时按每 6 秒一张或 1 Hz 采集，到温后保温 2–5 分钟再记录，随后解算云图、翘曲与 CTE。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC-MICRO 显微 DIC 测量系统在这套工位里的位置，是把体式显微镜、双工业相机、高精度光源与 DIC 分析软件做成一个可直接对接冷热台的测量头，让工位搭建从「拼装光学件」变成「按参数对接接口」。成立条件有三条：试样尺度落在 1 mm～10 mm 视野内，表面散斑能耐受目标温度，工位具备气动隔振平台与自动标定转台。

边界在于三单元的互相约束——倍率与景深、温度与绝热、振动与精度，任何一条没配平，数据都会先在成像端失真，而不是在解算端报错。当试验只需要常温下的宏观应变或整条载荷曲线时，这套工位属于多余，常规 DIC 方案更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 温控箱和光学冷热台怎么选？

两者都提供 −190 ℃～600 ℃ 的温度范围并可定制，差别主要在腔体形式与试样尺寸适配。选型时看试样尺度、是否需要搭配微小力值试验机，以及镜头到试样的可达距离。

### 为什么必须配气动隔振平台？

1 mm～10 mm 的视野下，环境振动会被直接放大成像素位移，解算后变成虚假应变。要兑现 20 με 的应变精度，稳定的测量基准是前提，不是加分项。

### 观察窗外为什么要处理热气流？

观察窗两侧温差会形成热空气对流，使光路偏折，造成图像漂移或失真。可以在镜头与视窗之间引入气刀吹惰性气体，或用横向风扇驱散热气流。

<a id="chinese-section-14"></a>

## 结语

搭一套高温显微 DIC 工位，本质上是在解一组联立约束：倍率与景深、温度与绝热、振动与精度。三块单元各自都不是新东西，难的是把它们配平到同一张光学平台上。先定温度与尺度，再定倍率，最后落隔振与标定——顺序对了，后面的采集与解算才不至于反复返工。

<a id="chinese-section-15"></a>

## 参考资料

[显微DIC测量技术搭配温控箱进行高低温实验详解](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Measurement head, hot-cold stage and isolation platform: building a high-temperature micro-DIC station

## Contents

- [Executive answer](#english-section-1)
- [Three things the station must satisfy](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [The measurement head](#english-section-4)
- [Hot-cold stage, hood and window](#english-section-5)
- [Isolation platform and calibration stage](#english-section-6)
- [How the three units constrain each other](#english-section-7)
- [Optical and thermal paths](#english-section-8)
- [Build order and acceptance checks](#english-section-9)
- [When this station is unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A high-temperature micro-DIC station has three blocks: a measurement head with stereo microscope, two cameras, light source and software; a thermal unit spanning -190 to 600 degrees Celsius with hood, window and control to ±0.1 degrees Celsius; and a pneumatic isolation platform with an automatic calibration stage. The work is resolving their mutual constraints, not placing three boxes side by side.

<a id="english-section-2"></a>

## Three things the station must satisfy

A usable station must satisfy visibility, control and stability on one optical table: a specimen with enough speckle contrast inside a 1-10 mm field, a programmable temperature field, and vibration held below the micro scale. If one fails, the other two cannot deliver trustworthy data.

| Requirement | Unit responsible | If missing |
|---|---|---|
| Visible | Micro-DIC head | Speckle blurs flat, nothing to track |
| Controllable | Thermal loading unit | Temperature nodes not reproducible |
| Stable | Isolation platform | Vibration becomes false displacement |
| Solvable | Calibration stage plus software | Parameters and distortion unknown |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Micro full-field displacement and strain | Head with microscope and two cameras | 2D/3D measurement, strain maps |
| 1-10 mm field | Magnification matched to sensor size | Field matched to specimen |
| 20 microstrain accuracy | Precision light source plus contrast | Greyscale quality for sub-pixel solving |
| -190 to 600 degrees Celsius | Chamber or optical hot-cold stage | Programmable profiles |
| ±0.1 degrees Celsius control | Temperature control module | Reproducible temperature nodes |
| Stable datum | Pneumatic platform plus calibration stage | Stereo parameters solved once |

This table is also the build order. Once temperature range and field are fixed, insulation, window, magnification and speckle scheme are locked.

<a id="english-section-4"></a>

## The measurement head

| Component | Function | Note under heat and magnification |
|---|---|---|
| Stereo microscope | Enlarges micrometre detail to pixels | Higher magnification, shallower depth |
| Two industrial cameras | Parallax for 2D/3D measurement | Stereo parameters matched to magnification |
| Precision light source | Stable illumination | Needs filtering at high temperature |
| DIC software | Subset matching and strain solving | Includes image distortion correction |

The field is typically 1-10 mm with strain accuracy to 20 microstrain. A stereo microscope adds non-parametric deformation and optical distortion, so the software needs a correction algorithm to remove them.

<a id="english-section-5"></a>

## Hot-cold stage, hood and window

| Component | Function | Constraint |
|---|---|---|
| Chamber or optical stage | Provides the temperature field | -190 to 600 degrees Celsius, customisable |
| Insulation hood | Blocks heat from the optical path | Sets how close the lens can sit |
| Viewing window | Lets the optical path cross the chamber | Material and coating affect imaging |
| Control module | Programmable heating and cooling | Control to ±0.1 degrees Celsius |

The viewing window is the most underestimated part. The lens images through it, the temperature difference across it drives convection that bends the optical path, and its transmission changes illumination efficiency. The hood and window are optical components, not accessories.

<a id="english-section-6"></a>

## Isolation platform and calibration stage

| Component | Function | If missing |
|---|---|
| Pneumatic isolation platform | Stable measurement datum | Vibration magnified into pixel motion |
| Automatic calibration stage | Moves the target through multiple poses | Parameters and distortion unsolvable |
| Calibration target | Known geometry | Stereo measurement loses its reference |
| Specimen stage | Holds the specimen inside the chamber | Motion and thermal expansion mix |

At micro scale, isolation is a precondition: inside a 1-10 mm field, ambient vibration leaves a pixel shift that is read as real displacement.

<a id="english-section-7"></a>

## How the three units constrain each other

| Coupling | One end | Other end | Consequence |
|---|---|---|---|
| Magnification and depth | Higher magnification | Shallower depth | Out-of-plane motion defocuses sooner |
| Temperature and insulation | Higher target temperature | Stricter hood and window | Shorter working distance |
| Temperature and speckle | Higher target temperature | Higher speckle rating | Ordinary paint may flake |
| Vibration and accuracy | More vibration | Lower strain accuracy | 20 microstrain unreachable |
| Field and specimen | Narrower field | Tighter specimen size limit | Stitching or another route |

A station is not a shopping list but a set of simultaneous equations: change any parameter and it propagates to the other two units.

<a id="english-section-8"></a>

## Optical and thermal paths

| Path | From | To | Effect |
|---|---|---|---|
| Optical | Light source | Sensor | Imaging and greyscale quality |
| Conduction | Chamber | Specimen interior | Temperature gradient and thermal lag |
| Radiation | Specimen surface | Lens | Overexposure, lower contrast |
| Convection | Outside the window | Optical path | Image drift and distortion |
| Vibration | Floor and equipment | Datum | False displacement |

Each countermeasure then has a target: a narrowband filter blocks radiation, an air knife clears convection, a soak waits for conduction, and isolation suppresses vibration.

<a id="english-section-9"></a>

## Build order and acceptance checks

| Order | Action | Acceptance criterion |
|---|---|---|
| 1 | Choose thermal unit and hood by temperature range | Chamber and window meet the target |
| 2 | Fix magnification by specimen scale | Specimen inside 1-10 mm |
| 3 | Mount the head and focus | Speckle sharp, greyscale stable |
| 4 | Place the isolation platform | No visible drift in static images |
| 5 | Calibrate with the automatic stage | Parameters and distortion converge |
| 6 | Run one empty heating-cooling cycle | No drift, focus retained |

The order cannot be reversed: thermal first because the upper temperature changes working distance, isolation before calibration because vibration contaminates it. The empty cycle exposes haze and defocus early.

<a id="english-section-10"></a>

## When this station is unnecessary

| Check | Condition | When it fails |
|---|---|---|
| Specimen scale | Inside the 1-10 mm field | Stitching or another route |
| Temperature need | Within -190 to 600 degrees Celsius | Custom unit or other route |
| Accuracy need | 20 microstrain or sub-micrometre | Conventional DIC is enough |
| Space and budget | Optical table plus pneumatic isolation | Unstable data without isolation |
| Test frequency | Repeated micro-scale testing | Occasional work can be outsourced |

When is it not worth it? For centimetre-scale specimens near room temperature, conventional DIC answers the question and the extra cost buys resolution nobody uses.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix temperature range and specimen scale

Confirm the target temperature sits within -190 to 600 degrees Celsius and the specimen within the 1-10 mm field, then lock the thermal unit and magnification.

### 2. Mount the head and focus

Fit the microscope, two cameras and light source, place the specimen on the stage, and focus until the speckle is sharp.

### 3. Isolate and calibrate

Put the optical path on the pneumatic platform and run the automatic stage to solve intrinsics, extrinsics and distortion.

### 4. Run one empty cycle

Set the profile, for example 25 to 300 degrees Celsius at 10 degrees per minute, run it empty, and confirm no drift and no focus loss.

### 5. Capture and post-process

Start the programme and capture together at one frame every 6 seconds or 1 Hz, soak 2-5 minutes, then solve maps, warpage and CTE.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC-MICRO system turns the microscope, two cameras, light source and software into one head that docks onto a hot-cold stage, so building the station becomes matching interfaces rather than assembling optics. Three conditions apply: the specimen fits the 1-10 mm field, the speckle survives the target temperature, and isolation is available.

The boundary lies in those couplings: an unbalanced pair distorts the image rather than raising a solver error. For macro strain at room temperature this station is excessive.

<a id="english-section-13"></a>

## Frequently asked questions

### Chamber or optical hot-cold stage?

Both cover -190 to 600 degrees Celsius and can be customised; they differ in chamber form and specimen fit. Choose on specimen scale, whether a micro-force tester is needed, and how close the lens must get.

### Why is a pneumatic isolation platform required?

Inside a 1-10 mm field, ambient vibration is magnified into pixel motion and then into false strain. A stable datum is a precondition for 20 microstrain accuracy, not an upgrade.

### Why treat the air outside the viewing window?

The temperature difference across the window drives convection that bends the optical path and distorts the image. An air knife with inert gas, or a cross fan, clears it.

<a id="english-section-14"></a>

## Conclusion

Building a high-temperature micro-DIC station means balancing magnification and depth, temperature and insulation, vibration and accuracy on one optical table. Fix temperature and scale first, then magnification, then isolation and calibration — with the right order, capture and solving need no rework.

<a id="english-section-15"></a>

## References

[Micro-DIC with a thermal chamber for high and low temperature testing](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
