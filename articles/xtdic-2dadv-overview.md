# 一台相机也能干正事：2D-DIC 的四项优势与三类场景

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 主流讨论都围着三维转，可有些试验只需要面内位移与应变。单相机 2D-DIC 的成本、节奏与门槛，值得单独算一遍。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [单相机怎么算出面内量](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [四项优势逐条看](#chinese-section-4)
- [严格平面内变形](#chinese-section-5)
- [高速动态平面过程](#chinese-section-6)
- [远距离大面积监测](#chinese-section-7)
- [四条使用前提](#chinese-section-8)
- [边界：单相机读不到什么](#chinese-section-9)
- [一台相机的定位](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把 2D-DIC 当成三维系统的简配版，容易低估它的用处。它用一台相机追踪表面散斑在变形前后的灰度分布变化，直接算出面内 X、Y 方向位移和 εxx、εyy、εxy 三个面内应变分量。代价是只认平面：被测面一旦离面，读数里就掺进投影误差。换来的是四项实打实的好处——系统成本低、设置与标定快、数据轻量能近实时出结果、操作门槛低。三类场景最吃这一套：严格平面内的变形测量、数千到数万 fps 的高速平面过程、远距离大面积宏观监测。四条前提也要一起记：守住平面性、相机正对、光照均匀稳定、散斑高对比且尺寸合适。场景与前提对得上，单相机给出的面内数据准确可靠；对不上，就该考虑三维方案。

<a id="chinese-section-2"></a>

## 单相机怎么算出面内量

| 环节 | 2D-DIC 的做法 |
|---|---|
| 图像来源 | 单台相机拍摄散斑图 |
| 追踪对象 | 表面灰度分布变化 |
| 位移输出 | 面内 X、Y 方向 |
| 应变输出 | εxx、εyy、εxy |
| 前提 | 变形留在物面内 |

单相机测变形，靠的不是测距，而是追踪表面灰度图案在图像里的移动。相机可以是高速的，也可以是高分辨率的，拍下变形前后的散斑图，按亚像素精度匹配同一小块图案的位置，就得到面内位移场；再对位移求导，得到面内应变。整个链条里只有二维图像，没有第二视角，所以输出天然限定在物面内。高分辨率适合看细微应变，高帧率适合拆瞬态过程。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 面内位移 | 单台相机、镜头正对 | X、Y 位移场 |
| 面内应变 | 同一套图像解算 | εxx、εyy、εxy |
| 薄材拉伸弯曲 | 高分辨率相机 | 表面应变分布 |
| 瞬态平面过程 | 高帧率相机 | 逐帧面内变形 |
| 大尺度远距监测 | 长焦镜头、远距离布置 | 宏观面内变形 |

配置按要测的量来定，不按设备数量来定。XTDIC 既有单相机模式，也保留立体模式：只关心面内量时用一台相机正对试样，标定内参与比例系数即可；对象一旦出现弯曲或扭转，再切到双相机立体成像。这样的好处是同一套软件覆盖两类需求，不必为平面试验单独养一套系统。模式切换不改变散斑与光照的基本要求，变的是相机数量与解算维度。

<a id="chinese-section-4"></a>

## 四项优势逐条看

| 优势 | 具体表现 |
|---|---|
| 成本更低 | 一台相机、一个镜头、配套软件 |
| 设置标定更快 | 内参与比例系数，搭建调试短 |
| 数据更轻 | 只算二维图像，近实时出结果 |
| 上手更易 | 学习曲线平缓，人员易熟悉 |

成本这一项最直观：一台相机、一个镜头加配套软件，没有双相机同步标定系统，硬件投入与维护都低于三维方案。标定也简单，主要确定相机内参与比例系数，搭建和调试时间短，换试样、换场景都不拖节奏。数据侧只处理二维图像，计算量小、对计算机硬件要求低，初步结果甚至近实时结果出得快。操作上学习曲线平缓，新人经过简短培训就能独立跑完一轮平面试验。

<a id="chinese-section-5"></a>

## 严格平面内变形

| 对象 | 关注的面内量 |
|---|---|
| 纸张、塑料薄膜 | 拉伸、弯曲、撕裂应变 |
| 金属箔材 | 薄试样面内变形 |
| 印刷电路板 | 温度循环下膨胀收缩 |
| 焊点、引线 | 循环载荷下局部变形 |
| 皮肤、血管切片 | 平面拉伸应变 |

严格平面内变形的前提，是被测物体在测试中始终限制在二维平面内运动，离面位移极小或可以忽略。纸张、塑料薄膜和金属箔材厚度薄，拉伸、弯曲、撕裂时的离面量影响微乎其微；印刷电路板在温度循环下以面内热膨胀和收缩为主，应变分布正好落在 2D 的视野里；微电子封装的焊点与引线，从特定视角观察循环载荷下的局部面内变形；皮肤、血管切片这类生物组织的平面拉伸，同样适合单相机。这些对象的共同点是变形主分量落在平面内，厚度方向的变化对表面读数影响有限。

<a id="chinese-section-6"></a>

## 高速动态平面过程

| 场景 | 观测重点 |
|---|---|
| 弹道冲击薄靶板 | 面内变形波、裂纹扩展 |
| 微秒级动态断裂 | 裂纹在平面内启裂扩展 |
| 高频激励结构 | 面内振动模态振型 |
| 采集要求 | 数千至数万 fps、视角垂直 |

高速平面过程要的是帧率，不是视角数量。弹道冲击里弹丸撞上薄靶板的瞬间，面内变形波向外传播、裂纹随之扩展，需要数千甚至数万 fps 才能拆开这个过程；微秒级动态断裂的启裂与扩展、结构在特定频率激励下的面内振动模态振型，也都是同一类需求。单台高速相机就能满足，避开多台相机同步在超高帧率下的技术挑战和成本上升；二维图像的数据量相对较小，高速存储与处理也轻松一些。视角必须严格垂直于靶板平面，偏一点就会把离面运动读进来。帧率越高，单帧曝光越短，补光要跟上，否则散斑会暗到难以匹配。

<a id="chinese-section-7"></a>

## 远距离大面积监测

| 对象 | 监测内容 |
|---|---|
| 桥梁面板 | 宏观面内变形 |
| 建筑外墙 | 大尺度表面位移与应变 |
| 风力发电机叶片局部 | 局部宏观面内变形 |

大面积、远距离的平面监测，是 2D-DIC 门槛最低的应用形态。桥梁面板、建筑外墙、风力发电机叶片局部，这些对象尺度大、观测距离远，关心的又是宏观面内变形，一台相机配长焦镜头就能架起来。它让高校教学实验室和中小企业第一次负担得起光学全场测量。现场布置时，相机要架在视线不被遮挡、又尽量正对外墙或面板的一侧，焦距按观测距离与目标区域来配。

<a id="chinese-section-8"></a>

## 四条使用前提

| 前提 | 要求 | 失守后果 |
|---|---|---|
| 平面性 | 表面平坦，离面量远小于物距，约 1% 量级 | 透视误差混入 |
| 相机正对 | 光轴尽量垂直被测面 | 角度越大误差越大 |
| 光照 | 均匀稳定 | 散斑对比下降 |
| 散斑 | 高对比、随机、尺寸合适 | 匹配不稳 |

四条前提里，平面性最容易被跳过。被测表面尽量平坦，离面位移要远小于物距，按源文口径通常在 1% 量级以内，否则离面运动引入的透视误差会明显改变读数。相机要严格正对，光轴尽量垂直于被测物平面，角度偏差越大误差越大。光照均匀稳定是所有 DIC 测量的基础，散斑则要满足高对比度、随机性和尺寸合适三条。四项里任何一项松动，后面的解算都补不回来。

<a id="chinese-section-9"></a>

## 边界：单相机读不到什么

单相机丢掉的不是精度，而是第三维：离面位移、厚度方向应变与平面外分量都不在它的输出里。试样一起拱、受热一翘，或者冲击后靶板回弹，图像里的投影变化就会被当成面内位移；偏斜视角还会放大这种混淆。它同样读不到内部应力、界面滑移和背面信息，镜面反光与散斑脱落也会让匹配变差。这些不是多算几遍能压下去的随机噪声，而是布置阶段就要防住的系统问题。若试验只取撞击后的最初一段，离面尚未发展，数据仍可用；靶板一反弹、试样一起拱，后面的帧就要谨慎。

<a id="chinese-section-10"></a>

## 一台相机的定位

一台相机的定位，不是三维系统的廉价替代，而是面内测量这条线上的专用工具。它适合变形方向清楚、离面量可控、试样更换频繁的场合：材料筛选、工艺比对、教学演示、现场快速排查。放到一个完整课题里，它常常承担前段筛查：先用单相机把面内应变集中区找出来，再决定要不要对关键区上立体系统。预算有限时，把平面试验做扎实，比勉强凑一套标定不稳的三维系统更有价值。团队已有立体系统时，单相机也能作为补充机位，专门盯高速或长时间的面内过程。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判断变形是否留在平面内

看清被测件在加载中会不会弯曲、起拱或受热翘起，估计最大离面量，与物距比较后再决定是否用单相机。

### 2. 选定相机与镜头

按试样尺寸和变形区定视场，按变形速度选帧率与分辨率，镜头光轴对准被测面中心。

### 3. 完成单相机标定

用标定板确定相机内参与比例系数，记录物距与视场，确认镜头焦点落在试样表面。

### 4. 做散斑与布光

表面做高对比、随机、尺寸合适的散斑，布置均匀稳定的照明，避开镜面反光盖住图案。

### 5. 采集、解算与复核

按设定帧率采集变形过程，解算面内位移与应变，复核离面量是否仍在允许范围。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

单相机模式是 XTDIC 的入口形态，也是不少实验室第一次接触全场测量的方式。它用一台相机配镜头与软件，输出面内位移 X、Y 与 εxx、εyy、εxy 应变场，标定只涉及内参与比例系数，换试样、换场景都能快速重来。成立条件写得很具体：被测面在加载中保持近似平面，离面量远小于物距，相机正对，光照均匀，散斑质量过关。边界要说明白：对象一弯曲、一起拱，或者需要离面位移与完整应变张量，这些量单相机给不出，硬用就是把投影误差当结论。反过来，只做平面试验、只关心面内量，却配一套双相机立体系统，同步、标定、算力都多花一遍，属于配置过剩，并不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 只用一台相机，结果靠什么站得住？

靠平面性、正对、光照与散斑四条前提同时成立。四项都在，面内位移与应变就能稳定解算；任何一项失守，读数就会混入投影误差。

### 四项优势里，现场最先感受到的是哪一项？

通常是设置与标定。单相机只需内参与比例系数，搭建调试短，换试样不用重新折腾同步和立体标定，频繁试验的团队体会最深。

### 三类场景之外，单相机还能派什么用场？

还可以做预试验筛查和长时间监测：先用它找应变集中区，再决定关键区是否上三维；或者固定机位，对平面试样做慢速加载的全过程记录。

<a id="chinese-section-14"></a>

## 结语

单相机 2D-DIC 的价值不在和三维比谁测得全，而在把面内测量这件事做得便宜、快、稳。四项优势对应的是成本、时间、算力与人员，三类场景对应的是薄材、高速与远距，四条前提则是它能被信任的底线。选型时先问变形会不会离开平面、要的是不是面内量，再看预算和节奏，答案往往就清楚了。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 测量系统在特定场景下的应用优势](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# One camera can still do real work: four advantages and three scenarios of 2D-DIC

## Contents

- [Executive answer](#english-section-1)
- [How one camera computes in-plane quantities](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Four advantages in detail](#english-section-4)
- [Strictly in-plane deformation](#english-section-5)
- [High-speed planar processes](#english-section-6)
- [Large-area monitoring at a distance](#english-section-7)
- [Four preconditions](#english-section-8)
- [Boundary: what one camera cannot read](#english-section-9)
- [Positioning of a single camera](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Treating 2D-DIC as a stripped-down stereo system underrates it. One camera tracks how surface speckle changes its grey-level pattern and reports in-plane displacement along X and Y plus εxx, εyy and εxy. The price is a planar premise: once the surface leaves the plane, projection error enters the reading. Four gains come in exchange: lower cost, faster setup and calibration, lighter processing, and an easier learning curve. Three scenes fit: strictly in-plane deformation, high-speed planar processes at thousands to tens of thousands of fps, and distant large-area monitoring. Four preconditions apply: planarity, a normal axis, even light and good speckle.

<a id="english-section-2"></a>

## How one camera computes in-plane quantities

| Stage | 2D-DIC practice |
|---|---|
| Image source | One camera, speckle pattern |
| Tracked feature | Grey-level distribution change |
| Displacement | In-plane X and Y |
| Strain | εxx, εyy, εxy |
| Premise | Deformation stays in plane |

A single camera tracks how the grey-level pattern of surface speckle shifts inside the image, not distance. Matching the pattern before and after loading gives in-plane displacement along X and Y; differentiating it gives εxx, εyy and εxy. The camera may be high-speed or high-resolution, yet one view keeps output in plane.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| In-plane displacement | One normal camera | X, Y fields |
| In-plane strain | Same image set | εxx, εyy, εxy |
| Thin-sheet test | High-resolution camera | Surface strain maps |
| Transient planar event | High-frame-rate camera | Frame-by-frame deformation |
| Large-area remote | Long lens, distant view | Macro in-plane motion |

Configuration follows the quantities, not the camera count. XTDIC offers single-camera mode and keeps stereo: one camera faces the specimen for in-plane quantities, with calibration covering intrinsics and scale. If bending or torsion appears, switch to two-camera stereo imaging in the same software.

<a id="english-section-4"></a>

## Four advantages in detail

| Advantage | In practice |
|---|---|
| Lower cost | Camera, lens, software |
| Faster setup | Intrinsics and scale only |
| Lighter data | Two-dimensional processing, near real time |
| Easier operation | Gentle learning curve |

Cost is the most visible gain: one camera, one lens and software, no dual-camera sync calibration, so hardware and maintenance stay below stereo. Calibration mainly sets intrinsics and a scale factor, keeping build and debug short when specimens change often. Two-dimensional images need less computing and return preliminary or near real-time results.

<a id="english-section-5"></a>

## Strictly in-plane deformation

| Object | In-plane focus |
|---|---|
| Paper, plastic film | Tension, bending, tearing |
| Metal foil | Thin-specimen deformation |
| Printed circuit board | Thermal expansion, shrink |
| Solder joints, leads | Local cyclic deformation |
| Skin, vessel slices | Planar tension |

Strict in-plane deformation keeps the object in a two-dimensional plane during loading, with out-of-plane motion tiny or negligible. Paper, plastic films and foils are thin, so out-of-plane movement barely matters in tension, bending or tearing. Printed circuit boards expand and shrink mainly in plane under thermal cycling. Solder joints, leads, skin and vessel slices fit planar tension from a chosen view.

<a id="english-section-6"></a>

## High-speed planar processes

| Event | Observation focus |
|---|---|
| Ballistic impact on thin target | In-plane wave, crack growth |
| Microsecond fracture | Crack onset inside plane |
| High-frequency excitation | In-plane vibration modes |
| Acquisition | Thousands of fps, normal view |

High-speed planar processes ask for frame rate, not extra views. When a projectile strikes a thin target, an in-plane deformation wave spreads and cracks grow, and thousands to tens of thousands of fps are needed to resolve it. One high-speed camera suffices, avoiding the technical challenge and rising cost of synchronising several cameras at ultra-high frame rates. Two-dimensional data is also smaller for high-speed storage and processing, and the view must stay normal to the target plane.

<a id="english-section-7"></a>

## Large-area monitoring at a distance

| Object | Monitored quantity |
|---|---|
| Bridge panel | Macro in-plane deformation |
| Building exterior wall | Large-surface displacement, strain |
| Wind turbine blade section | Local macro in-plane motion |

Large-area monitoring from a distance is the lowest-threshold entry into DIC. Bridge panels, building exterior walls and local areas of wind turbine blades are large, viewed from afar, and judged by macro in-plane deformation; one camera with a long lens can watch them. It lets teaching labs and small firms afford optical full-field measurement.

<a id="english-section-8"></a>

## Four preconditions

| Precondition | Requirement | If broken |
|---|---|---|
| Planarity | Out-of-plane motion far below distance, around 1% | Perspective error enters |
| Normal view | Optical axis perpendicular to surface | Error grows with angle |
| Lighting | Even and steady | Speckle contrast drops |
| Speckle | High contrast, random, right size | Matching becomes unstable |

Planarity is most often skipped. Keep the surface flat and hold out-of-plane motion far below working distance, around the 1% level, or perspective error shifts the reading. The camera should face the surface squarely, since error grows with angular deviation. Lighting must stay even and steady, and speckle needs high contrast, randomness and suitable size.

<a id="english-section-9"></a>

## Boundary: what one camera cannot read

One camera gives up the third dimension: out-of-plane displacement, through-thickness strain and out-of-plane components never appear in its output. When a specimen arches, warps under heat or rebounds after impact, the projection change is read as in-plane motion. Internal stress, hidden backs, glare and flaking speckle stay out of reach. These are systematic problems set at layout, not random noise reduced by repeated runs.

<a id="english-section-10"></a>

## Positioning of a single camera

A single camera is not a cheap substitute for stereo; it is a dedicated tool for in-plane work. It suits cases where deformation direction is clear, out-of-plane motion stays controlled and specimens change often: material screening, process comparison, teaching and quick checks. In a project it usually screens first, locating strain concentration before deciding whether the critical zone needs stereo.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Check whether deformation stays planar

See whether the part bends, arches or warps, estimate peak out-of-plane motion and compare with working distance.

### 2. Choose camera and lens

Set the field by specimen size, pick frame rate by speed, aim the axis at the centre.

### 3. Calibrate the single camera

Use a calibration target for intrinsics and scale factor; record working distance and focus on the surface.

### 4. Apply speckle and light

Apply high-contrast random speckle, set even lighting, and avoid glare over the pattern.

### 5. Acquire, solve and review

Record at the chosen frame rate, solve in-plane displacement and strain, check out-of-plane motion.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Single-camera mode is the entry form of XTDIC. One camera, lens and software return in-plane displacement X, Y and strain εxx, εyy, εxy; calibration covers intrinsics and a scale factor, so specimens and scenes change quickly. Conditions: the surface stays near-planar, out-of-plane motion is far below working distance, the camera faces it squarely, light is even and speckle is sound. Boundaries: for bending, arching or full tensor needs, one camera cannot deliver. Conversely, fitting stereo to a strictly planar test adds sync, calibration and computing for nothing; that is over-configuration and poor value.

<a id="english-section-13"></a>

## Frequently asked questions

### With only one camera, what makes the result stand?

All four preconditions: planarity, a square view, even light and sound speckle. Break one and projection error enters.

### Which of the four advantages shows first on site?

Usually setup and calibration. Intrinsics and a scale factor take little time, and changing specimens needs no synchronisation or stereo calibration.

### Beyond the three scenes, where else can one camera help?

Preliminary screening and long monitoring: find strain concentration first, then decide on stereo, or keep a fixed camera on a planar specimen.

<a id="english-section-14"></a>

## Conclusion

The value of single-camera 2D-DIC is not beating stereo on completeness; it is making in-plane measurement cheap, fast and steady. Four advantages map to cost, time, computing and people; three scenes map to thin sheets, high speed and long distance; four preconditions set the trust line. Ask first whether deformation leaves the plane.

<a id="english-section-15"></a>

## References

[Advantages of 2D-DIC systems in specific scenarios](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
