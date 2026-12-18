# 看不见的分层：隐蔽性、多模式耦合与三维裂纹网络

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 分层监测的四个难点常被并列一笔带过，其实每条都有独立的成因和对付办法。这篇把隐蔽性、多模式耦合、弱信号与三维扩展拆开讲，说清它们各自怎么妨碍测量，以及表面应变场能提供哪一层证据。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个难点各从哪来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [隐蔽性：位置带来的遮挡](#chinese-section-4)
- [多模式耦合：三种损伤互相牵连](#chinese-section-5)
- [三维裂纹网络：沿厚度扩展](#chinese-section-6)
- [微应变级信号为什么难读](#chinese-section-7)
- [反演证据与强弱分级](#chinese-section-8)
- [案例：风电叶片层合板的应变集中岛](#chinese-section-9)
- [边界：推不出来的事](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

复合材料的分层难测，难在四件事叠在一起：裂纹藏在层间，表面没有迹象；基体开裂、纤维断裂、界面脱粘同时发生；初期表面应变只动几十个微应变；扩展还会沿厚度穿透，形成三维裂纹网络。四条不是同一回事：隐蔽性关乎可见性，耦合关乎可分辨性，弱信号关乎信噪比，三维效应关乎观测维度。DIC 不直接看内部，而是把表面应变场记稳，分层上方的局部应变抬高、梯度不连续、移动的高应变带，都是内部状态留在表面的痕迹。两千万像素级相机配微距镜头把视场缩到几毫米，双面测量判穿透，X 射线 CT 加 DVC 适用于透明或半透明材料。

<a id="chinese-section-2"></a>

## 四个难点各从哪来

四个难点常被并列着说，其实各有各的成因，掰开看才知道哪一条卡住了你的试验。

| 难点 | 成因 | 后果 |
|---|---|---|
| 隐蔽性 | 裂纹在层间，被外层铺层遮住 | 表面无迹象，显微镜只见表面 |
| 多模式耦合 | 基体、纤维、界面三种损伤同时演化 | 一个响应混着几种贡献 |
| 表面信号弱 | 初期表面应变变化只有几十个微应变 | 易被噪声掩埋 |
| 三维效应 | 扩展可沿平面，也可沿厚度穿透层间 | 平面观测装不下 |

隐蔽性来自位置：分层在两层之间，外层铺层完好时，肉眼和显微镜都看不到异常。多模式耦合来自演化顺序：基体先裂，纤维跟着断，界面同时脱开，传统方法测到的是一个综合响应。弱信号来自量级：初期只有几十个微应变，和噪声同一档。三维效应来自路径：裂纹还会沿厚度方向穿过层间。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 要回答的问题 | 配置 | 得到什么 |
|---|---|---|
| 有无异常、在哪 | 全场应变云图与表面散斑 | 热点位置 |
| 是不是早期前兆 | 两千万像素级相机加微距，视场几毫米 | 微应变级变化可分辨 |
| 耦合了哪几种损伤 | 云图形态与连续记录 | 线状区与片状区的消长 |
| 是否沿厚度穿透 | 正反两面同步测量 | 两侧应变场差异 |
| 内部三维裂纹网络 | X 射线 CT 加 DVC，限透明或半透明材料 | 内部三维场 |

配置跟着难点走。隐蔽性靠全场而非单点，表面一有异常就进云图；弱信号靠视场缩到几毫米、散斑和光照稳定；耦合靠连续记录看各形态谁先出现；三维效应单面不够，要么双面同步，要么对透明或半透明材料上 CT 加 DVC。四条按需组合，不必一次全上。

<a id="chinese-section-4"></a>

## 隐蔽性：位置带来的遮挡

隐蔽性最容易被低估。分层在层间，表面能看到的只有它投影出来的应变变化，这层变化还要先经过外层铺层的弯曲与剪切才传到表面。

| 因素 | 对表面信号的影响 |
|---|---|
| 外层铺层厚度 | 越厚，异常传到表面越平缓 |
| 约束与边界 | 夹持、支撑会叠加同量级应变 |
| 缺陷深度 | 离表面越远，投影越模糊 |

铺层越厚、约束越强，异常到表面越平缓，看起来越像均匀受载。显微镜再清楚也只是看表面形貌，看不到层间已经张开。无损检测同样卡在这：能确认分层存在，给不出扩展过程。

<a id="chinese-section-5"></a>

## 多模式耦合：三种损伤互相牵连

| 损伤模式 | 云图形态 | 耦合时的表现 |
|---|---|---|
| 基体开裂 | 沿纤维方向的线状高应变区 | 细线先出现，随载荷加密 |
| 界面脱粘 | 面积较大的圆形或椭圆形高应变区 | 在细线附近成片出现 |
| 纤维断裂 | 局部应变突变 | 往往落在细线端部附近 |

三种损伤互相喂料：基体裂纹给界面脱开提供入口，界面脱开后纤维失去支撑、更易断，纤维断裂又让邻近界面承担更多载荷。载荷-位移曲线是一个总和，分不出哪一段是谁的贡献。云图能在空间上分开：线状区对基体开裂，圆形或椭圆区对分层，两者叠在一起就是耦合活跃区。

<a id="chinese-section-6"></a>

## 三维裂纹网络：沿厚度扩展

| 观测手段 | 能回答 | 边界 |
|---|---|---|
| 单面 DIC | 表面应变异常的位置与演化 | 判不出是否穿透 |
| 双面 DIC | 两侧同时刻对照，是否贯穿厚度 | 给不出内部形貌 |
| X 射线 CT 加 DVC | 内部三维位移与应变场 | 限透明或半透明材料 |

三维效应最费配置。分层沿平面扩展时，单面云图的高应变带还能跟着走；一旦沿厚度穿透层间，表面看到的只是投影叠加，分不清是一层还是多层同时脱开。双面同步测量解决穿没穿：两侧同一时刻都异常，说明已经贯穿；只有一侧，说明还在单侧。要直接看内部三维裂纹网络，只能上 X 射线 CT 加 DVC，前提是材料透明或半透明；不透明的碳纤维层合板得另想办法。

<a id="chinese-section-7"></a>

## 微应变级信号为什么难读

| 噪声来源 | 表现 | 应对 |
|---|---|---|
| 散斑质量 | 对比度低、局部脱落 | 重新制斑避反光 |
| 光照波动 | 灰度整体漂移 | 稳定曝光 |
| 标定漂移 | 全场系统性偏移 | 前后复核 |
| 工况变化 | 夹持、温度低频漂移 | 记录工况，后处理分离 |

几十个微应变的信号，任何一项系统误差都能把它抹平。散斑不够，亚像素匹配在有限灰度里猜；标定一漂，位移场整体偏移。这些误差不像随机噪声那样能平均掉，而是成片出现，容易被误读成应变集中。制斑、稳光、标定复核，再配合连续记录看趋势，真实的前兆会随时间演化，噪声不会。

<a id="chinese-section-8"></a>

## 反演证据与强弱分级

| 表面证据 | 指向 | 证据强度 |
|---|---|---|
| 局部应变抬高 | 分层上方应力重分布 | 中，需排除约束与弯曲 |
| 梯度不连续 | 界面已经脱开 | 较强，需确认边界形态 |
| 移动的高应变带 | 分层尖端位置 | 强，连续追踪可验证 |
| 应变突然回落 | 刚度丧失、分层到临界 | 强，但只说明终态 |

反演证据有强弱。孤立的应变热点最弱，可能来自夹持、弯曲或铺层突变；梯度不连续强一些，更像界面张开的边界；移动的高应变带时间证据最足，只有裂纹在走，热点才会定向移动。应变回落标志刚度丧失、分层到临界尺寸，是终点信号而非过程信号。分级使用证据，结论才站得住。

<a id="chinese-section-9"></a>

## 案例：风电叶片层合板的应变集中岛

| 观察到的现象 | 数值或表现 | 说明 |
|---|---|---|
| 对象与采集 | 3D-DIC，1 Hz | 玻璃纤维/环氧树脂层合板 |
| 初始缺陷 | 层间预埋聚四氟乙烯薄膜 | 人为分层 |
| 前兆 | 直径约 5 mm 的应变集中岛 | 高出周围 30% |
| 演化 | 岛扩大并向一侧移动 | 对应分层推进 |
| 终点 | 表面应变突然下降 | 刚度丧失，试件随即断裂 |

风电叶片制造商的这组疲劳试验，把前兆、演化与临界都记了下来。层间预埋聚四氟乙烯薄膜制造初始分层，循环加载中以 1 Hz 采集。扩展前，表面先出现直径约 5 mm 的应变集中岛，应变比周围高 30%；随后岛扩大并朝一侧移动，对应分层推进；到临界尺寸，岛内应变突然下降，刚度丧失，试件随即断裂。这套记录建立了扩展速率与循环次数的关系。

<a id="chinese-section-10"></a>

## 边界：推不出来的事

把四个难点讲清楚，不等于 DIC 能把内部分层照出来。它给的是表面应变，厚度方向的位置、界面层号、裂纹面的实际形貌都推不出来；双面才能判穿透，DVC 才给内部三维场。多模式耦合上，云图能指出耦合活跃区，却分不开各模式各占多少贡献。弱信号上，散斑、光照、标定有一项不稳，几十个微应变的前兆就不可信。边界写明白，试验方案才不会许下做不到的承诺。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 按难点定目标

先判定这次主要怕哪一条：看不见、分不清、信号弱还是怕穿透，目标不同配置不同。

### 2. 制斑与布光

表面做高对比度散斑，光照与曝光稳定，避免反光、过曝把微弱异常抹平。

### 3. 标定与安装

完成标定后固定试件与相机，要判穿透时把另一面同步装好。

### 4. 加载与连续采集

按试验节奏连续采集，疲劳试验可用 1 Hz，图像与循环数对齐。

### 5. 证据分级判读

解算云图，分出热点、梯度边界、移动高应变带与应变回落，按证据强弱下结论。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统的位置，是把表面应变场稳定变成可判读的证据：非接触、全场、可连续记录，能追踪高应变带、对比不同铺层云图、给出尖端张开位移。它不负责看见分层，而是抓住隐蔽性、弱信号、耦合与三维效应留下的表面痕迹。成立条件有三条：散斑全程可追踪，光照与标定稳定，视场与像素能分辨几十个微应变的变化。

边界同样明确：内部三维裂纹网络要靠 X 射线 CT 加 DVC，且只适用于透明或半透明材料；不透明的碳纤维层合板、只想要分层位置与面积的试验，常规无损检测更直接，上高分辨配置就不划算了；只做单面却想判断穿透，配置再多也是多余。双面与 DVC 都走不通时，别急着加相机，先想清楚问题是否必须靠连续应变场。

<a id="chinese-section-13"></a>

## 常见问答

### 分层藏在内部，表面看不到，为什么还要在表面测？

分层会改变上方铺层受力，表面应变随之出现局部抬高或梯度不连续。测的是这个后果，再借位置和演化反推原因。

### 基体开裂和分层同时在云图上出现，怎么拆开看？

先看形态：沿纤维方向的线状区偏基体开裂，面积较大的圆形或椭圆区偏分层。再看时间顺序，配合双面测量或 DVC 旁证。

### 只有一面相机，能判断分层是否穿透厚度吗？

不能。单面只给投影，穿透要看两侧同一时刻的表现；碳纤维层合板不透明，走不了 DVC，只能配双面同步测量。

<a id="chinese-section-14"></a>

## 结语

四个难点拆开看，会发现它们卡的是不同的东西：位置决定看不看得见，耦合决定分不分得清，量级决定读不读得出，维度决定单面够不够。DIC 的办法始终是同一个：把表面应变场记稳，再让位置、形态、时序和证据强弱说话。方案设计时先对号入座，比先堆参数省事；不适用的场合，用常规手段反而可靠。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Invisible delamination: concealment, coupled damage modes and three-dimensional crack networks

## Contents

- [Executive answer](#english-section-1)
- [Where the four difficulties come from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Concealment: obstruction by position](#english-section-4)
- [Mode coupling: three damages feeding each other](#english-section-5)
- [Three-dimensional crack networks through thickness](#english-section-6)
- [Why microstrain signals are hard to read](#english-section-7)
- [Inversion evidence and its strength](#english-section-8)
- [Case: strain concentration island on a wind blade laminate](#english-section-9)
- [Boundaries: what cannot be inferred](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Delamination in composites is hard to measure because four problems stack: the crack hides between plies, matrix cracking, fibre fracture and debonding occur together, early surface strain moves by tens of microstrain, and growth may penetrate through thickness. Concealment concerns visibility, coupling separability, weak signal noise, three-dimensional growth dimension. DIC records the surface field, where strain jumps, broken gradients and moving bands stay as traces.

<a id="english-section-2"></a>

## Where the four difficulties come from

The four are usually listed together, yet each has its own cause.

| Difficulty | Cause | Consequence |
|---|---|---|
| Concealment | Crack hidden by outer plies | No surface sign |
| Mode coupling | Matrix, fibre, interface damage together | Mixed response |
| Weak signal | Early strain change: tens of microstrain | Buried in noise |
| Three-dimensional | Also crosses plies | Planar view misses it |

Concealment comes from position: delamination sits between plies, hidden while the outer ply is intact. Coupling comes from sequence: matrix cracks first, fibres follow, interfaces open meanwhile. The weak signal comes from magnitude, tens of microstrain sharing the noise range. Three-dimensional growth comes from path: cracks also cross plies.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Question | Configuration | Output |
|---|---|---|
| Any anomaly, where | Full-field contours, surface speckle | Hot spot location |
| Early precursor | Twenty-megapixel-class camera, macro lens, few-millimetre field | Microstrain resolved |
| Modes coupled | Contour shape, continuous recording | Linear and patch zones |
| Penetration | Front and back measured together | Two strain fields compared |
| 3D network | X-ray CT with DVC, transparent or translucent only | Internal 3D fields |

Configuration follows the difficulty. Concealment favours full-field over single points. Weak signals demand a few-millimetre field with stable speckle and lighting. Coupling needs continuous records to see which shape appears first. Three-dimensional growth needs dual-side capture, or CT with DVC on transparent or translucent materials.

<a id="english-section-4"></a>

## Concealment: obstruction by position

The surface only shows strain change projected from the opened interface.

| Factor | Effect on surface signal |
|---|---|
| Outer ply thickness | Thicker ply smooths anomaly |
| Constraints and edges | Clamping adds similar strain |
| Defect depth | Deeper defect projects blurred outline |

Thicker plies and stronger constraints flatten the anomaly, making it look like uniform loading. A microscope does not help, since it reads surface shape only. Non-destructive testing confirms existence, not growth.

<a id="english-section-5"></a>

## Mode coupling: three damages feeding each other

| Damage mode | Contour shape | Under coupling |
|---|---|---|
| Matrix cracking | Linear zone along fibres | Thin lines appear early |
| Interface debonding | Larger circular or elliptical zone | Patches near thin lines |
| Fibre fracture | Local strain jump | Often near line ends |

The three damages feed each other: matrix cracks open paths for interface debonding, opened interfaces leave fibres unsupported, fibre fracture loads neighbouring interfaces. A load-displacement curve sums them up. Contours separate them in space: linear zones for matrix cracking, circular or elliptical zones for delamination, overlap for active coupling.

<a id="english-section-6"></a>

## Three-dimensional crack networks through thickness

| Method | Can answer | Limit |
|---|---|---|
| Single-side DIC | Surface anomaly and evolution | No penetration judgement |
| Dual-side DIC | Anomaly on both sides | No internal shape |
| X-ray CT with DVC | Internal 3D fields | Transparent or translucent only |

Single-side contours track the high-strain band while delamination spreads in plane. Once it penetrates through thickness, the surface shows only a projected sum. Dual-side capture answers penetration: both sides together mean through-thickness growth, one side alone stays local. Seeing the network directly needs CT with DVC, closed to opaque carbon fibre laminates.

<a id="english-section-7"></a>

## Why microstrain signals are hard to read

| Noise source | Manifestation | Response |
|---|---|---|
| Speckle quality | Low contrast, flaking | Re-apply speckle |
| Lighting drift | Whole-field grey shift | Stable exposure |
| Calibration drift | Systematic offset | Check before and after |
| Working conditions | Clamping, temperature | Log conditions |

At tens of microstrain, any systematic error flattens the signal. These errors appear in patches rather than averaging out, and mimic strain concentration. No shortcut: speckle, stable light, calibration checks, then trends over continuous records. Real precursors evolve; noise does not.

<a id="english-section-8"></a>

## Inversion evidence and its strength

| Surface evidence | Points to | Strength |
|---|---|---|
| Local strain rise | Stress redistribution above | Medium, rule out constraints |
| Discontinuous gradient | Interface opened | Fairly strong |
| Moving high-strain band | Delamination tip | Strong, verifiable |
| Sudden strain drop | Lost stiffness, critical size | Strong, end state only |

An isolated hot spot is weakest, since clamping, bending or a ply change can cause it. A broken gradient looks like an opened interface. A moving band gives the strongest temporal evidence, because only a growing crack makes a spot travel. A strain drop marks the end state, not the process.

<a id="english-section-9"></a>

## Case: strain concentration island on a wind blade laminate

| Observation | Value or behaviour | Note |
|---|---|---|
| Object and capture | 3D-DIC at 1 Hz | Glass fibre/epoxy laminate |
| Initial defect | PTFE film between plies | Artificial delamination |
| Precursor | Island about 5 mm across | 30 percent above surroundings |
| Evolution | Island expands, moves sideways | Matches growth |
| End | Strain drops suddenly | Specimen fractures |

This fatigue test recorded three stages. Before growth, an island about 5 mm across appeared with strain 30 percent higher; then it widened and shifted to one side as delamination advanced. At critical size strain dropped suddenly, local stiffness was lost, and the specimen fractured. The record gave growth rate against cycles.

<a id="english-section-10"></a>

## Boundaries: what cannot be inferred

Explaining the four difficulties does not mean DIC images the interior. It measures surface strain; depth, interface number and crack face morphology stay out of reach. Dual-side capture judges penetration, and DVC gives internal 3D fields. Contours locate coupled zones but cannot split contributions; one unstable factor among speckle, lighting and calibration makes tens-of-microstrain precursors unreliable.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Set the target by difficulty

Decide which problem dominates: invisible, inseparable, weak or penetrating.

### 2. Prepare speckle and lighting

Apply high-contrast speckle and stable exposure, avoiding glare that flattens weak anomalies.

### 3. Calibrate and mount

Complete calibration, fix specimen and cameras, mount a second side if penetration matters.

### 4. Load and capture continuously

Capture at the test rhythm, 1 Hz for fatigue, aligning images with cycles.

### 5. Grade evidence in reading

Solve contours, separate hot spots, gradient edges, moving bands and drops, judge by evidence strength.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns the surface strain field into readable evidence: non-contact, full-field, continuous, it tracks high-strain bands, compares contours across layups and yields tip opening displacement. Its strength is catching the surface traces of concealment, weak signals, coupling and three-dimensional growth. Conditions: speckle stays trackable, lighting and calibration stay stable, and field resolves tens of microstrain.

Boundaries are explicit: an internal 3D network needs CT with DVC on transparent or translucent materials; for opaque laminates or final location and area, routine non-destructive testing is more direct and the high-resolution setup is poor value; single-side capture cannot judge penetration, and extra hardware will not fix that.

<a id="english-section-13"></a>

## Frequently asked questions

### The delamination is inside; why measure the surface?

Delamination changes load in the plies above, lifting local strain or breaking the gradient. The surface measures that consequence, then infers cause.

### Matrix cracking and delamination appear together; how to separate them?

Read shape first: linear zones along fibres suggest matrix cracking, larger circular or elliptical zones suggest delamination. Check timing, then back it with dual-side data or DVC.

### Can one camera judge whether delamination penetrated?

No. One side gives only a projection; penetration needs both sides at once, and opaque laminates cannot use DVC, so dual-side capture is required.

<a id="english-section-14"></a>

## Conclusion

Taken apart, the four difficulties block different things: position hides, coupling mixes, magnitude drowns, dimension defeats single-side viewing. DIC records the surface strain field steadily and lets position, shape, timing and evidence strength speak. Match method to problem first; where it does not fit, routine methods are more reliable.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
