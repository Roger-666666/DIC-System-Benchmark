# 交棒点在哪：同一试验里 2D 与 3D 的结果怎么对比与衔接

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 同一根试件、同一次加载，单相机和立体系统各出一套数据，结论却未必对得上。问题多半不在设备，而在口径与时机。这篇把交棒的位置、比对的项目和升级的信号拆开来讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [一套试验为什么出现两套数据](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [同一加载下的面内量比对](#chinese-section-4)
- [从面内升级到三维的时机](#chinese-section-5)
- [坐标与口径怎么统一](#chinese-section-6)
- [数据对不上的常见原因](#chinese-section-7)
- [衔接流程的关键节点](#chinese-section-8)
- [边界：两套数据都解释不了的部分](#chinese-section-9)
- [什么时候只留一套就够](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

同一场试验跑出两套结果，先别急着判定谁对谁错，先看它们在回答哪一层问题。2D-DIC 擅长快筛：单相机、面内位移与面内应变，把应变集中区和起裂位置先圈出来；3D-DIC 擅长精测：两台或多台相机立体匹配，给出 U、V、W 与完整应变张量，把弯曲、起拱和离面分量补上。两者要摆在一起谈，前提是同一坐标系、同采样时刻、同应变定义、同滤波口径；口径不齐，对不上的是账本，不是材料。数据差得离谱时，按离面位移、标定覆盖、散斑质量、同步触发四项顺序排查。何时只留一套，看试验目标是否只关心面内量、以及对象守不守得住平面。

<a id="chinese-section-2"></a>

## 一套试验为什么出现两套数据

| 差异来源 | 2D 一侧 | 3D 一侧 |
|---|---|---|
| 成像方式 | 单相机正对 | 两台或多台成夹角 |
| 输出量 | U、V 与面内应变 | U、V、W 与六分量 |
| 解算假设 | 默认表面在平面内 | 不做平面假设 |
| 常见角色 | 高速筛查、全程记录 | 关键工况、精测 |

一套试验出现两套数据，通常是因为分工不同：前期用单相机高帧率把整个过程录下来，看应变往哪里集中；到了关键工况，再让立体系统在重点区域做精测。两套数据的时间窗口、视场范围、解算假设都不一样，天然会对不上号；若还把 2D 的面内应变直接当三维结果去用，差异会更大。先承认它们是两种工具，再谈怎么接。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 衔接中的角色 |
|---|---|---|
| 快速筛选 | 单相机、较高帧率 | 圈出应变集中区 |
| 关键区精测 | 双相机立体成像 | 给出三维位移与应变 |
| 起拱与屈曲判断 | 立体测量离面位移 | 确认升级信号 |
| 同场对照 | 立体系统加辅助单相机 | 两套数据同刻比对 |
| 统一口径 | 共用坐标系与触发 | 时间与坐标对齐 |

把两套数据放进同一份报告，配置阶段就要埋好接口。单相机负责筛选时，记录帧率、曝光与视场边界；立体系统接手后，沿用同一套加载时序与触发信号，标定板覆盖到重点区域。若条件允许，可以让立体系统的一台相机兼做单相机视角，或在同一夹具上保留可复用的标记点，比对时省去换算坐标的麻烦。

<a id="chinese-section-4"></a>

## 同一加载下的面内量比对

| 比对项 | 要求 | 不一致时的含义 |
|---|---|---|
| 位移分量 | 同为 U、V | 坐标轴未对齐 |
| 应变定义 | 同一工程应变或对数应变 | 数值天然不同 |
| 采样时刻 | 同一加载步 | 曲线错位 |
| 空间位置 | 同一物理点 | 视场映射偏差 |
| 平滑参数 | 同一滤波与窗长 | 峰值被抹平 |

同一加载步下比对，先从面内量开始。位移取同一方向的 U、V，应变取同一定义下的 εxx、εyy、εxy，注意工程应变与对数应变在大变形阶段差别明显，别拿一套的工程应变去对另一套的对数应变。采样时刻要对到同一载荷步，必要时用载荷信号或触发脉冲插值对齐。再往细处看，两套系统的平滑窗长和滤波设置不同，峰值会被抹出高低差，比较前先统一。

<a id="chinese-section-5"></a>

## 从面内升级到三维的时机

| 升级信号 | 现象 | 建议动作 |
|---|---|---|
| 起拱 | 面内应变突降、云图异常 | 切立体测量 |
| 屈曲 | 面外鼓包出现 | 增加离面分量 |
| 局部翘起 | 边角位移与中间不一致 | 检查边界条件 |
| 曲面试件 | 初始深度不均 | 直接上立体 |
| 数据矛盾 | 2D 与理论差随载荷拉大 | 立体复核 |

从 2D 切到 3D 的时机，往往有迹象可循。加载中期面内应变突然整体回落，云图上出现对称的异常带，多半是试件起拱了；薄壁件在压缩中听到响声或载荷曲线掉头，对应面外鼓包已经出现；夹具附近的点位移与中间区域对不上，可能是局部翘起或夹持滑移。曲面件从第一帧起就不该用 2D。真拿不准时，用立体系统在一两个加载步上做抽样复核，比全流程返工便宜。

<a id="chinese-section-6"></a>

## 坐标与口径怎么统一

| 项目 | 统一做法 | 不统一的后果 |
|---|---|---|
| 坐标系 | 以试件标记点建系 | U、V 方向混用 |
| 时间轴 | 共用触发或载荷信号 | 峰值错位 |
| 应变定义 | 统一工程或对数应变 | 大变形下偏差明显 |
| 滤波与窗长 | 同一参数处理 | 峰值高低不一 |
| 单位与符号 | 统一拉伸为正 | 图像镜像 |

坐标统一最省事的办法，是用同一套标记点或试件棱边建立坐标系，两套软件都导到这个坐标系下再出云图。时间轴靠共用触发脉冲或同步采集的载荷信号对齐，回放时按同一加载步截取。应变定义要写在报告里，工程应变与对数应变在数个百分点以内的变形下接近，进入大变形阶段差距拉开。滤波、窗长、位移步长这些处理参数也列成表，两套数据用同一张表跑一遍，再谈差异。

<a id="chinese-section-7"></a>

## 数据对不上的常见原因

| 原因 | 表现 | 排查顺序 |
|---|---|---|
| 离面位移 | 2D 应变被放大或漂移 | 先查 |
| 标定覆盖不足 | 边缘重建偏差大 | 再查 |
| 散斑质量差 | 局部噪点、跳点 | 再看 |
| 同步偏差 | 峰值时刻错开 | 核对触发 |
| 视场错位 | 同一测点对不上 | 核映射 |
| 处理参数不同 | 云图形态相似、数值不同 | 最后统一 |

对上号以后再找差异来源，顺序大概是：离面位移、标定覆盖、散斑质量、同步触发。离面排第一，因为 2D 的透视误差是系统性的，试件一翘，面内应变就会成片偏大或漂移，而立体结果不受影响；标定板若只放在视场中央，边角的重建误差会慢慢冒出来；散斑对比度不够或颗粒过大，局部匹配会跳点；两台或多台相机的触发延迟哪怕很小，动态过程的峰值也会错开。按顺序排除，比同时怀疑所有环节快得多。

<a id="chinese-section-8"></a>

## 衔接流程的关键节点

| 节点 | 要做的事 | 交付物 |
|---|---|---|
| 试验前 | 定分工、统一坐标与触发 | 测试大纲 |
| 筛选中 | 单相机记录全程 | 面内应变时程 |
| 判定点 | 识别升级信号 | 升级决定记录 |
| 交接时 | 立体系统同工况补测 | 三维位移应变场 |
| 收尾时 | 两套数据同口径比对 | 对照报告 |

衔接的关键节点，说白了就三个：什么时候交、交什么、怎么验收。交之前把坐标系、采样率、应变定义写成一张表；交的时候让立体系统覆盖 2D 圈出的重点区域，最好保留一段重叠视场；交完做一次同加载步对照，看面内量差多少、差在哪里、是否落在不确定度范围内。重叠视场里两边都有的区域，是判断两套结果是否自洽的直接依据。

<a id="chinese-section-9"></a>

## 边界：两套数据都解释不了的部分

两套数据摆在一起，也补不齐所有空白。无论 2D 还是 3D，读的都是表面，内部应力、界面滑移、厚度方向的真实应变只能从表面量推断；遮挡背面、夹具压住的区域、重叠视场之外的边角，立体系统同样没有数。还有一类分歧来自定义本身：2D 的面内应变是在平面假设下算的，3D 的应变张量是在三维表面算的，在大变形、大转动阶段，两者本来就不是同一个量，此时争论谁更准没有意义。承认这些盲区，比对才有边。

<a id="chinese-section-10"></a>

## 什么时候只留一套就够

只留一套就行的情况，判断标准很朴素。第一，试验目标从头到尾只关心面内量，比如薄材拉伸的横向收缩、电路板的面内热应变，不需要 W、也不看 εzz、εxz、εyz；第二，试件在加载全程守住平面，预试验里最大离面量相对物距小到可以忽略；第三，预算和周期只够把一套做扎实。三条同时满足，单相机一套就够，另一套留着反而多一份要解释的数据。反过来，只要试验中有一项要报离面位移、或者对象有起拱屈曲风险，3D 就是主线，2D 只做辅助筛查，别把先后关系写反。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确两套数据的分工

写清 2D 负责筛选什么、3D 负责精测什么，列出各自要输出的量与工况段。

### 2. 预先统一口径

确定共用坐标系、触发信号、采样率与应变定义，处理参数列成同一张表。

### 3. 单相机全程筛查

按较高帧率记录加载全程，圈出应变集中区与数据异常的加载时刻。

### 4. 关键工况立体补测

在识别出的升级信号与重点区域用立体系统补测，保留与 2D 的重叠视场。

### 5. 同口径比对与归档

按同一加载步对照面内量，记录差异与排查结论，连同原始数据归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在衔接场景里的价值，不在于两套设备各测一遍，而在于同一套口径下完成从筛查到精测的过渡。单相机模式以面内位移和面内应变做快速筛查，立体模式下两台或多台相机同步拍摄，输出 U、V、W 与六分量应变张量，重点区域的三维变形接得住前面的筛查结论。成立条件：两套数据共用坐标系与触发、重点区域落在立体标定的测量体积内、表面散斑在两种视角下都可用。边界也要说明：重叠视场之外没有对照数据，遮挡区与内部状态只能推断；试验只做面内量、对象全程守平面时，配立体系统属于配置过剩，多出的标定与同步工作并不划算；反过来，明知试件会起拱，只留 2D 数据，升级信号出现了也无从确认。

<a id="chinese-section-13"></a>

## 常见问答

### 两套数据差多少才算一致？

没有统一阈值，取决于应变水平与精度目标。先排除口径差异，再看差异是否随载荷单调增大；若只在某加载步之后突然拉开，优先怀疑离面或起拱。

### 2D 筛查结果能直接当 3D 的初值吗？

可以作为重点区域的定位依据，不能作为三维量的初值。两者假设不同，把面内应变直接嵌进三维场会引入系统偏差。

### 一台相机能不能既做 2D 又参与立体？

可以。立体系统中的一台相机若光轴接近正对，可同时保存单视角画面用于对照，但要接受视场与角度上的折中。

<a id="chinese-section-14"></a>

## 结语

2D 与 3D 的交接，本质是把快速筛查和三维精测接成一条链，而不是让两套结果打擂台。把口径在试验前写清，把升级信号在看数据时认准，把并行的那一段留在重叠视场里，比对才不会变成扯皮。能用一套解决的试验不必硬凑两套，需要交棒的时候，交得干脆比留得暧昧更有价值。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 应用局限性与 3D-DIC 的互补性](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Where to hand off: comparing and connecting 2D and 3D results in one test

## Contents

- [Executive answer](#english-section-1)
- [Why one test yields two data sets](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Comparing in-plane quantities at one load step](#english-section-4)
- [When to upgrade from in-plane to 3D](#english-section-5)
- [Aligning coordinates and conventions](#english-section-6)
- [Common causes of mismatch](#english-section-7)
- [Key nodes in the handoff](#english-section-8)
- [Boundaries: what neither set explains](#english-section-9)
- [When one set is enough](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Two data sets from one test need no winner; they answer different questions. Single-camera 2D-DIC screens fast, marking strain concentrations and crack onset with in-plane data. Stereo 3D-DIC adds W and a full strain tensor, so bending, arching and out-of-plane parts appear. Comparing them requires one coordinate frame, sampling instant, strain definition and filter setting; otherwise the mismatch sits in bookkeeping, not the material. When data diverge, check out-of-plane motion, calibration coverage, speckle quality and trigger sync in order.

<a id="english-section-2"></a>

## Why one test yields two data sets

| Aspect | 2D side | 3D side |
|---|---|---|
| Imaging | One normal camera | Two or more angled |
| Output | U, V, in-plane strain | U, V, W, full tensor |
| Assumption | Surface stays planar | No planar assumption |
| Role | Fast screening, full record | Critical steps, precision |

One test yields two sets because the work is divided: one camera records everything at high rate to find strain concentrations; stereo then details the critical zone. Their windows, fields and assumptions differ, so they never match automatically.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Role in handoff |
|---|---|---|
| Fast screening | Single camera, high rate | Locate concentrations |
| Critical zone | Stereo imaging | 3D motion, strain |
| Arching check | Stereo out-of-plane reading | Confirm upgrade signals |
| Same-scene check | Stereo plus auxiliary camera | Match same instant |
| Shared conventions | Common frame, trigger | Align time, space |

Putting both sets in one report means building the interface early. The single camera logs frame rate, exposure and field edges. Stereo then keeps the same load sequence and trigger, with the target covering the critical zone.

<a id="english-section-4"></a>

## Comparing in-plane quantities at one load step

| Check | Requirement | Mismatch meaning |
|---|---|---|
| Displacement | Same U, V | Axes unaligned |
| Strain definition | Same engineering or true | Values differ |
| Sampling instant | Same load step | Curves shifted |
| Physical point | Same location | Mapping error |
| Smoothing | Same filter, window | Peaks flattened |

Start with in-plane quantities at one load step. Match U and V on the same axes and εxx, εyy, εxy under one strain definition; engineering and logarithmic strain separate as deformation grows, so never pair them. Align triggers to the same step. Smoothing windows and filters move peak values, so unify them before judging.

<a id="english-section-5"></a>

## When to upgrade from in-plane to 3D

| Signal | Observation | Action |
|---|---|---|
| Arching | Sudden strain drop, odd pattern | Switch to stereo |
| Buckling | Outward bulge appears | Add out-of-plane component |
| Local lift | Edge differs from centre | Check boundary conditions |
| Curved part | Uneven initial depth | Start with stereo |
| Data conflict | 2D drifts from theory | Stereo recheck |

The switch usually announces itself. If in-plane strain falls overall mid-load and the map grows a symmetric band, the specimen is arching. A thin wall that clicks in compression is bulging out of plane. Displacement near the grip disagreeing with the centre suggests local lift. Curved parts should start with stereo.

<a id="english-section-6"></a>

## Aligning coordinates and conventions

| Item | Aligned practice | If not |
|---|---|---|
| Coordinate frame | Built on specimen targets | U, V directions mixed |
| Time axis | Shared trigger or load signal | Peaks offset |
| Strain definition | One engineering or true | Gap at large strain |
| Filter, window | Same processing settings | Peak heights differ |
| Units, sign | Tension positive | Mirrored maps |

Align coordinates with shared targets or specimen edges, then export both routes into that frame. Cut frames at the same load step through a shared trigger or synchronised load signal. State the strain definition in the report, and run both sets through one table of filter and window settings.

<a id="english-section-7"></a>

## Common causes of mismatch

| Cause | Symptom | Check order |
|---|---|---|
| Out-of-plane motion | 2D strain inflated, drifting | First |
| Calibration coverage | Larger edge error | Second |
| Poor speckle | Local noise, jumps | Third |
| Sync offset | Peaks at different times | Trigger check |
| Field mismatch | Same point disagrees | Mapping check |

Check out-of-plane motion, calibration coverage, speckle quality and trigger sync in order. Out-of-plane comes first because 2D perspective error is systematic: once the part lifts, in-plane strain shifts across the field while stereo stays unaffected. A centred target lets edge error creep in; low speckle contrast causes jumps; a small trigger delay separates peaks.

<a id="english-section-8"></a>

## Key nodes in the handoff

| Node | Action | Deliverable |
|---|---|---|
| Before test | Fix roles, frame, trigger | Test plan |
| During screening | Single camera records all | Strain history |
| Decision point | Recognise upgrade signals | Upgrade record |
| Handoff | Stereo repeats key conditions | 3D displacement, strain |
| Close-out | Compare under one convention | Comparison report |

A handoff has three practical nodes: when, what and how to accept. Write frame, sampling rate and strain definition into one table beforehand. Let stereo cover the zone marked by 2D, keeping an overlap view. Then run one same-step comparison and ask whether the gap sits inside uncertainty; overlap is the direct evidence both sets agree.

<a id="english-section-9"></a>

## Boundaries: what neither set explains

Neither set fills every blank. Both read the surface only, so internal stress, interface slip and true through-thickness strain stay inferred. Hidden backs, clamped areas and corners outside the overlap carry no stereo data. Some disagreement is definitional: 2D strain assumes a plane, the 3D tensor lives in space, and at large deformation they are different quantities.

<a id="english-section-10"></a>

## When one set is enough

One set suffices on plain grounds. The test only asks in-plane quantities such as lateral contraction of a sheet or thermal strain on a circuit board, with no need for W, εzz, εxz or εyz. The specimen holds the plane throughout, with W negligible against working distance in a pilot. Budget and schedule support one route done well. When all three hold, keep one camera. If any output needs out-of-plane displacement, stereo leads.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the roles

State what 2D screens and what 3D details, listing outputs and load segments for each.

### 2. Fix conventions early

Agree on coordinate frame, trigger, sampling rate and strain definition; put processing settings in one table.

### 3. Screen with one camera

Record the full loading history at high rate and mark strain concentrations and abnormal load steps.

### 4. Recheck critical steps

Measure upgrade signals and critical zones with stereo, keeping an overlapping view with the 2D field.

### 5. Compare and archive

Compare in-plane quantities at the same load step, record the gap and causes, and archive raw data.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC earns its place in a handoff by carrying one set of conventions from screening to precision. Single-camera mode returns in-plane displacement and strain for fast screening; in stereo mode, two or more cameras shoot in sync and return U, V, W plus a six-component strain tensor, so the critical zone inherits the screening result. Conditions: shared frame and trigger, the critical zone inside the calibrated stereo volume, speckle readable from both views. Boundaries: outside the overlap no comparison exists, and hidden or internal regions stay inferred. For in-plane-only tests a stereo setup is over-configuration and its calibration work does not pay off; keeping only 2D data on a part that may arch leaves upgrade signals unconfirmed.

<a id="english-section-13"></a>

## Frequently asked questions

### How close should the two sets agree?

No universal threshold; it depends on strain level and accuracy target. Rule out convention differences first, then watch whether the gap grows with load. A gap opening after one step suggests arching.

### Can 2D screening seed a 3D field?

It can locate the zone of interest, not initialise a three-dimensional field. The assumptions differ, so embedding in-plane strain in a 3D map adds bias.

### Can one camera screen and join stereo?

Yes. A stereo camera near the normal direction can also save a single view for comparison, accepting a compromise in field and angle.

<a id="english-section-14"></a>

## Conclusion

A handoff links fast screening to precise three-dimensional measurement; it is not a contest. Write conventions before the test, recognise upgrade signals while reading data, and keep the parallel segment inside the overlap. When one set answers the question, do not force two.

<a id="english-section-15"></a>

## References

[Application limits of 2D-DIC and complementarity of 3D-DIC](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
