# 数千到数万帧：弹道冲击与微秒断裂为什么偏爱单相机

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 帧率越高，同步越贵。弹道冲击、微秒断裂和面内模态都发生在一个平面里，单台高速相机正好接得住。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [高速平面过程要什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [一台高速相机省掉了什么](#chinese-section-4)
- [弹道冲击的平面视角](#chinese-section-5)
- [微秒级动态断裂](#chinese-section-6)
- [面内振动模态分析](#chinese-section-7)
- [高速采集的布置要点](#chinese-section-8)
- [边界：超高帧率下的现实限制](#chinese-section-9)
- [单相机高速试验的取舍](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高速过程不等人，也容不下第二台相机的同步麻烦。弹道冲击中弹丸撞击薄靶板的瞬态、微秒级材料动态断裂、结构在特定频率下的面内振动模态，都需要数千甚至数万 fps 才能拆开。这类过程的主体变形落在靶板或试样的平面内，单台高速相机就够用：省掉了多台相机在超高帧率下同步的技术挑战与成本上升，二维图像的数据量也相对较小，高速存储与处理更从容。代价是视角必须严格垂直，且只能取过程仍留在平面内的那一段。视角偏一点，离面运动就混进面内读数；靶板反弹出平面，后面的帧就要打问号；帧率、曝光、存储之间还要做取舍。平面高速试验用单相机是合适的；过程一旦三维化，就该让位给高速立体方案。

<a id="chinese-section-2"></a>

## 高速平面过程要什么

| 需求 | 含义 | 对测量的要求 |
|---|---|---|
| 高帧率 | 数千至数万 fps | 单台高速相机 |
| 短曝光 | 冻结瞬态，减少拖影 | 补光要足够 |
| 平面视角 | 变形留在靶板平面内 | 光轴严格垂直 |
| 数据管得住 | 帧数多、单帧不大 | 存储带宽与转存流程 |
| 时间对齐 | 冲击、断裂、激励时刻 | 触发与预触发帧 |

高速平面过程要的东西可以拆成四条：拍得够快、看得够正、抓得够准、存得下来。数千甚至数万 fps 用来分辨微秒级事件，短曝光用来冻结表面运动、减少拖影；光轴正对靶板平面，投影变化才不会被误读成面内变形。帧率、分辨率、曝光和记录时长彼此牵制，试验大纲里要写清楚究竟盯哪一段窗口。触发与预触发帧则用来接住冲击、启裂或激励的起点，不让它被漏掉。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 试验类型 | 测量需求 | 配置 |
|---|---|---|
| 弹道冲击薄靶板 | 面内变形波、裂纹扩展 | 单高速相机、正对靶面 |
| 微秒级动态断裂 | 裂尖启裂与扩展 | 单高速相机、近摄镜头 |
| 面内振动模态 | 模态振型 | 单高速相机、周期激励 |
| 采集控制 | 预触发与同步 | 触发单元、均匀补光 |

XTDIC 用单相机高速模式承接这些试验，分辨率与帧率要放在一起权衡。触发单元把采集与冲击、启裂或激励时刻对齐，预触发帧保留事件发生前的状态。解算按帧推进，输出每一帧的面内位移与应变场，裂尖位置、变形波前和模态振型都从这些场里读。相机、镜头与补光按试验窗口来配，不追求全程都拍得清楚，先把关键时段拍稳。

<a id="chinese-section-4"></a>

## 一台高速相机省掉了什么

| 项目 | 多台相机高速方案 | 单相机方案 |
|---|---|---|
| 同步 | 多路高速同步，难度高 | 无需相机间同步 |
| 成本 | 相机与同步成本上升 | 一台机身 |
| 数据 | 多路图像，量大 | 单路二维图像 |
| 布置 | 多机位、要对齐重叠视场 | 一个机位正对 |
| 调试 | 反复核对标定与同步 | 内参与比例系数 |

超高帧率下同步多台相机是件麻烦事：每一路都要触发对齐，帧时刻要一致，标定和重叠视场还要反复核对。单台高速相机把这一整层省掉了，没有多路同步要调，只有一路图像要存。数据量也相对较小，高速存储与处理压力轻一些，长时间记录更好安排。不过这份省心是有条件的：过程必须留在平面内、视角必须正对；一旦离面运动占主导，单相机的优势就变成了看不见第三维的盲区。

<a id="chinese-section-5"></a>

## 弹道冲击的平面视角

| 观测对象 | 关注现象 |
|---|---|
| 撞击瞬间 | 面内变形波传播 |
| 靶板裂纹 | 裂纹起裂与扩展 |
| 靶板边缘 | 边界反射与变形集中 |
| 视角 | 光轴垂直于靶板平面 |

弹道冲击试验里，弹丸撞上薄靶板，接触区附近的面内变形波向外传播，裂纹随之起裂、扩展。高速相机对着做好的散斑面逐帧记录，就能看到波前怎么走、裂纹从哪里起步。视角必须严格垂直于靶板平面，哪怕偏一点，靶板的弯曲和翘动也会被投影成面内位移，混进真实变形里。关注点应放在撞击后的早期窗口，此时靶板还算平；等到它反弹或撕裂出平面，后面的帧就要单独判断。薄靶板的支撑与夹持也要让平面尽量保持，减少边界反射造成的干扰。

<a id="chinese-section-6"></a>

## 微秒级动态断裂

| 环节 | 观测内容 |
|---|---|
| 启裂 | 裂纹在平面内起始 |
| 扩展 | 裂尖位置与前移 |
| 路径 | 裂纹在平面内的走向 |
| 时间尺度 | 微秒级事件 |

微秒级动态断裂说的是裂纹在材料平面内快速启裂与扩展的过程。要分辨启裂和最初一段扩展，需要数千甚至数万 fps，还要把曝光压短到足以冻结裂尖。试样要平、载荷要落在平面内，裂尖附近的散斑要足够细，才能读出局部应变集中。单相机记录整个可见表面，启裂后的头几帧往往面内数据最干净。若试样在断裂中明显弯曲或碎片飞离平面，应把分析窗口收窄到早期帧，或者改用高速立体成像。补光要跟上短曝光，否则裂尖区域会暗到无法匹配。

<a id="chinese-section-7"></a>

## 面内振动模态分析

| 项目 | 做法 |
|---|---|
| 激励 | 特定频率周期激励 |
| 观测 | 面内振动模态振型 |
| 采样 | 帧率覆盖关注频率 |
| 判读 | 全场面内位移分布 |

面内振动模态分析，是让结构在特定频率的激励下振动，再用高速相机记录表面的面内振动模态振型。每周期要有足够多的帧，散斑面把每一点的运动转成位移，模态形状就从全场分布里显现出来。单相机记录让布置保持简单，数据流连续，适合一次看整个可见面。这里读到的是面内模态；弯曲、扭转这类离面振动，需要立体布置或其他传感器，不能靠单相机硬读。帧率要覆盖关注的频率，同时留意曝光与补光的匹配。

<a id="chinese-section-8"></a>

## 高速采集的布置要点

| 要点 | 做法 |
|---|---|
| 正对 | 光轴垂直靶板或试样平面 |
| 补光 | 均匀、稳定、亮度足够 |
| 曝光 | 短到能冻结运动 |
| 触发 | 预触发帧加外触发同步 |
| 存储 | 高带宽写入，及时转存 |

高速采集的布置从视角开始：光轴垂直靶板或试样平面，变形区放在画面中部，镜头焦距按距离和区域大小来配。补光要均匀、稳定、够亮，因为曝光时间每缩短一档，进光量就少一截。触发设置里留几帧预触发，事件起点才不会漏掉。存储带宽与转存时间要在第一次打靶前算清楚，帧率、分辨率与记录时长三者只能取平衡。正式试验前做一次空打或低能量试拍，检查视角、亮度与触发时刻，比事后补拍省事得多。

<a id="chinese-section-9"></a>

## 边界：超高帧率下的现实限制

超高帧率下的现实限制，第一条来自几何：视角只要偏离正对一点，离面运动就会混进面内读数；靶板撞击后反弹、翘起或撕裂出平面，后面的帧就不可信。第二条来自采集本身：帧率越高，单帧曝光越短，补光压力越大，分辨率和记录时长也常常要跟着让步。第三条来自数据：高帧率产生的数据率高，机内缓存有限，能连续记录的时间窗口很短，转存与备份要提前安排。这些限制由物理和硬件决定，靠后处理补不回来。所以高速试验的第一件事，是老老实实界定哪一段还留在平面内。

<a id="chinese-section-10"></a>

## 单相机高速试验的取舍

单相机高速试验是一组取舍，不是省事的捷径。试验大纲要先点名测量窗口，再按窗口去定帧率、分辨率、曝光与补光，而不是指望把整个过程都拍清。预触发帧、刚性正对支架和一次已知时刻的试拍，能降低漏掉起点的概率。如果真正关心的行为已经离开平面，就把分析限制在早期平面窗口，或者引入高速立体成像。省下一台相机固然划算，但若关键帧糊了、读偏了，省下的成本会以重做试验的形式回来。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确瞬态过程与时间窗

说清事件是什么、持续多久、要盯哪一段，估算所需帧率与记录长度。

### 2. 选高速相机与镜头

在帧率、分辨率与感光之间取平衡，镜头按物距与变形区确定视场。

### 3. 标定与触发设置

确定内参与比例系数，设好外触发与预触发帧，用试拍核对时刻。

### 4. 布光与制备散斑

按短曝光需要布置均匀明亮的照明，散斑高对比且在高帧率下保持稳定。

### 5. 采集、解算与复核

拍下目标窗口，逐帧解算面内位移与应变，检查早期帧有无离面征兆。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这些试验里以单相机高速模式工作，高帧率相机接的是同一套标定与解算流程。成立条件包括过程留在靶板或试样平面内、光轴严格正对、补光足以支撑短曝光、触发可靠、散斑在高帧率下仍可匹配。边界方面的限制在于：强烈的离面弯曲、撞击后的反弹，或者需要离面位移与完整应变张量的场合，都不归它管。反向判断同样成立：给严格的平面冲击试验配高速立体系统属于配置过剩，同步风险和成本都白增；反过来，靶板明显飞出平面还坚持只用一台相机，得到的只是看起来完整的错误面内场，并不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 高速平面试验为什么不用两台相机？

两台相机要在超高帧率下做同步，难度和成本都上去，数据也翻倍。平面运动正对拍摄时，立体方案多出来的信息用不上。

### 帧率选多高才够？

高到关注的最快变化能被连续几帧抓住，低到曝光、补光和存储还撑得住。先看事件时间尺度，再定帧率。

### 靶板撞击后弹起来，后面的帧还能用吗？

离面之后透视误差就进来了。保留早期平面窗口；若反弹行为本身是研究对象，就改用立体高速方案。

<a id="chinese-section-14"></a>

## 结语

高速平面试验最能体现单相机 2D-DIC 的速度与经济性：数千到数万 fps、一个正对机位、一路数据流，加上一个留在平面内的事件，就组成一套跑得起来的方案。边界也一并写清楚：偏斜、反弹和离面运动随时会结束平面前提。把测量窗口说实话，把视角摆正，单相机在高速场景里的位置就稳了。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 测量系统在特定场景下的应用优势](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Thousands to tens of thousands of frames: why ballistic impact and microsecond fracture favour one camera

## Contents

- [Executive answer](#english-section-1)
- [What high-speed planar processes need](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [What one high-speed camera avoids](#english-section-4)
- [Planar view of ballistic impact](#english-section-5)
- [Microsecond dynamic fracture](#english-section-6)
- [In-plane vibration mode analysis](#english-section-7)
- [Layout points for high-speed acquisition](#english-section-8)
- [Boundary: real limits at ultra-high frame rates](#english-section-9)
- [Trade-offs in single-camera high-speed tests](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

High-speed processes leave little room for synchronising a second camera. Ballistic impact on a thin target, microsecond dynamic fracture and in-plane vibration modes need thousands to tens of thousands of fps. One high-speed camera meets that demand while avoiding the technical challenge and rising cost of multi-camera synchronisation at ultra-high frame rates. Two-dimensional data is also smaller to store and process. The view must stay strictly perpendicular to the target plane, because a small tilt mixes out-of-plane motion into the reading. Where the process leaves the plane, stereo takes over.

<a id="english-section-2"></a>

## What high-speed planar processes need

| Need | Meaning | Requirement |
|---|---|---|
| Frame rate | Thousands, tens of thousands fps | One camera |
| Short exposure | Freeze transients | Enough light |
| Planar view | In-plane event | Axis normal |
| Manageable data | Limited record length | Fast storage |
| Time alignment | Impact or excitation | Trigger, pre-trigger |

High-speed planar work asks for four things at once: enough frame rate, a square view, a reliable trigger and storage that keeps up. Thousands to tens of thousands of fps resolve microsecond events, while short exposure freezes the surface. Frame rate, resolution, exposure and record length pull against one another, so the plan must name the window that matters.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Test type | Measurement need | Configuration |
|---|---|---|
| Ballistic impact on thin target | In-plane wave, crack growth | One high-speed camera, normal view |
| Microsecond dynamic fracture | Crack onset, growth | One high-speed camera, close lens |
| In-plane vibration mode | Mode shape | One high-speed camera, periodic excitation |
| Acquisition control | Pre-trigger, sync | Trigger unit, even fill light |

XTDIC handles these tests in single-camera high-speed mode, setting resolution and frame rate together for the event. Triggering aligns acquisition with impact, fracture onset or excitation, while pre-trigger frames keep the state before it. Software solves frame by frame into in-plane displacement and strain.

<a id="english-section-4"></a>

## What one high-speed camera avoids

| Item | Multi-camera high-speed | Single camera |
|---|---|---|
| Synchronisation | Several channels, difficult | No sync needed |
| Cost | Cameras and sync cost rise | One body |
| Data | Several image streams | One two-dimensional stream |
| Layout | Several angled views | One normal station |
| Debug | Repeated calibration, sync | Intrinsics and scale |

At ultra-high frame rates, synchronising several cameras is technically demanding and pushes cost up. One camera avoids that layer: no multi-channel trigger to align, no stereo calibration to hold, one image stream to store. It holds only while the event stays in the plane and the view stays normal; once out-of-plane motion dominates, the advantage becomes a blind spot.

<a id="english-section-5"></a>

## Planar view of ballistic impact

| Observed item | Focus |
|---|---|
| Impact instant | In-plane deformation wave |
| Target crack | Onset and growth |
| Target edge | Boundary reflection |
| View | Axis normal to target plane |

In a ballistic impact test, a projectile strikes a thin target and an in-plane wave spreads from contact while cracks grow. A high-speed camera records the sequence frame by frame across the speckled face. The view must be strictly perpendicular to the target plane, since a small tilt projects bending into the reading. Attention belongs to the early window, before rebound or tearing.

<a id="english-section-6"></a>

## Microsecond dynamic fracture

| Step | Observed content |
|---|---|
| Initiation | Crack starts inside the plane |
| Growth | Tip position and advance |
| Path | Crack route in plane |
| Time scale | Microsecond events |

Microsecond dynamic fracture concerns a crack that starts and races through a material in its own plane. Resolving initiation and early growth needs thousands to tens of thousands of fps and exposure short enough to freeze the tip. The specimen stays flat and loaded in plane, with speckle fine near the crack path. One camera records the visible face, and the first frames after initiation are usually cleanest.

<a id="english-section-7"></a>

## In-plane vibration mode analysis

| Item | Practice |
|---|---|
| Excitation | Periodic drive at chosen frequency |
| Observation | In-plane vibration mode shape |
| Sampling | Frame rate above frequencies of interest |
| Reading | Full-field in-plane displacement |

In-plane vibration mode analysis drives a structure at a chosen frequency and maps its in-plane mode shape across the surface. A high-speed camera records enough frames per cycle, and the speckled surface turns motion into displacement at every point. One camera keeps the setup simple and the data stream continuous. These are in-plane modes only; out-of-plane vibration needs stereo.

<a id="english-section-8"></a>

## Layout points for high-speed acquisition

| Point | Practice |
|---|---|
| Square view | Axis normal to target |
| Fill light | Even, steady, bright |
| Exposure | Short enough to freeze |
| Trigger | Pre-trigger, external trigger |
| Storage | Fast capture, prompt offload |

High-speed layout starts with the view: the axis stays normal to the target plane, and the deforming zone sits near centre. Lighting must be even, steady and bright enough for short exposure, since halving exposure costs light. Trigger settings should capture pre-trigger frames so onset is not missed. 

<a id="english-section-9"></a>

## Boundary: real limits at ultra-high frame rates

A small deviation from normal mixes out-of-plane motion into the reading, and a target that rebounds or tears out of plane makes later frames unreliable. Frame rate, exposure, resolution and record length trade against one another: more frames per second mean shorter exposure, more light and often a smaller image or shorter recording. Data rates are high, so capture windows stay short.

<a id="english-section-10"></a>

## Trade-offs in single-camera high-speed tests

Single-camera high-speed testing is a trade. Name the measurement window, then fit frame rate, resolution, exposure and lighting to that window rather than the whole event. Pre-trigger frames, a rigid normal mount and a timed test shot reduce the chance of missing onset. If the behaviour leaves the plane, restrict analysis to the early window or bring in stereo.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the transient and window

State the event, its duration and measurement window, and estimate frame rate and record length.

### 2. Choose high-speed camera and lens

Balance frame rate, resolution and sensitivity; pick a lens framing the deforming zone at that distance.

### 3. Calibrate and set triggering

Fix intrinsics and scale factor, set external trigger and pre-trigger frames, test timing with a dry run.

### 4. Prepare light and speckle

Light the surface evenly and brightly enough for brief exposure; apply stable high-contrast speckle.

### 5. Acquire, solve and review

Capture the window, solve in-plane displacement and strain frame by frame, check early frames for out-of-plane signs.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC supports these tests in single-camera high-speed mode, pairing a high-frame-rate camera with the same solving flow. Conditions: the process stays in the target plane, the axis is normal, light suits short exposure, triggering is reliable and speckle holds at high rate. Boundaries: strong out-of-plane bending, rebound or any need for W and full tensor components exceed this mode. A stereo high-speed rig on a strictly planar impact test is over-configuration with extra sync risk; one camera on a target that leaves the plane is a poor bargain.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not use two cameras for a high-speed planar test?

Two cameras add synchronisation where sync is hard and costly, plus more data. For planar motion seen square-on, stereo adds nothing.

### How high should the frame rate be?

High enough that the fastest change of interest spans several frames, low enough to keep exposure, light and storage workable.

### The target rebounds after impact; are later frames still usable?

Once it leaves the plane, perspective error enters. Keep the early planar window; if rebound matters, use stereo.

<a id="english-section-14"></a>

## Conclusion

High-speed planar tests are where single-camera 2D-DIC shows its speed and economy most clearly. Thousands to tens of thousands of fps, one normal view, one data stream and a planar event add up to an affordable setup. The boundaries are clear: tilt, rebound and out-of-plane motion end the premise. Keep the window honest and the view square.

<a id="english-section-15"></a>

## References

[Advantages of 2D-DIC systems in specific scenarios](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
