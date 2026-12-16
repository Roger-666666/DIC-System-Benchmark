# 单相机加远心镜头，还是直接上双相机立体测量

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两条路线的能力剖面](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [单相机加远心：只解面内、依赖恒定放大率](#chinese-section-4)
- [双相机立体：直接给三维、但要标定与视角](#chinese-section-5)
- [离面位移本身要不要测](#chinese-section-6)
- [成本与工位复杂度对比](#chinese-section-7)
- [选型分界：面内为主还是三维为主](#chinese-section-8)
- [混合场景的折中做法](#chinese-section-9)
- [配置过剩的两种典型](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

单相机加远心镜头与双相机立体测量，不是精度高低之分，而是测量维度的分工不同。单相机只有一个视角，算法只解面内位移 U、V 与应变；远心镜头让物方主光线平行于光轴、入瞳位于无穷远，在景深内锁住放大率，使离面位移不再伪装成面内变形。双相机立体用两个视角的视差直接解出第三维，但要付出标定、视角与工位复杂度的代价。选哪条路，先看要不要离面位移数值，再看面内测量的精度需求与现场条件。

<a id="chinese-section-2"></a>

## 两条路线的能力剖面

两条路线的起点相同：DIC 都追踪表面散斑图案的亚像素位移。分歧在于视角数量。单相机只有一个视角，图像只能给出面内位移 U、V 及其应变；离面位移 W 沿光轴方向，在单幅图像里表现为尺度变化，无法被单独解出。远心镜头的作用是让这种尺度变化不发生，而不是把 W 测出来。

双相机立体有两个视角，同一物理点在两幅图中的位置差即视差，携带了深度信息，经标定与三维重建可以直接给出三维变形或离面位移。能力剖面因此很清晰：一条路线把面内量做稳，另一条路线把第三维测出来。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 单相机加远心 | 双相机立体 |
|---|---|---|
| 面内位移与应变 | 主要输出 | 也可以给出 |
| 离面位移 W | 不直接给出 | 由视差解出 |
| 放大率稳定 | 景深内恒定 | 由重建与标定处理 |
| 视场边缘形状 | 消除透视畸变 | 由标定与重建处理 |
| 工位复杂度 | 单相机，较简单 | 双相机，需同步与立体标定 |
| 适用场景 | 以高精度面内测量为主 | 需要三维变形或离面位移 |

表格把两条路线的输出与代价并排。具体相机、镜头与工位安排与试样尺寸、测量区域有关，需按现场确认；能确定的是两条路线对离面位移的处理方式不同。

<a id="chinese-section-4"></a>

## 单相机加远心：只解面内、依赖恒定放大率

| 特征 | 含义 | 前提或限制 |
|---|---|---|
| 输出 | U、V 与面内应变 | 只有面内量 |
| 离面位移 | 不感知、不测量 | 只有一个视角 |
| 误差来源 | 普通镜头放大率随距离改变 | 恒定放大率将其消掉 |
| 成立范围 | 景深内 | 超出景深失焦 |

单相机方案的核心是把成像几何固定住。普通镜头特别是有限共轭距镜头，放大率随物体到镜头的距离变化，试样受载后哪怕沿光轴挪一点，散斑图案在像面内整体缩放，算法便当成面内膨胀或收缩。远心镜头在景深内保持放大率恒定，视场边缘的形状也不畸变。它依赖的前提也明确：离面位移要落在景深内，测量目标要以面内量为主。

<a id="chinese-section-5"></a>

## 双相机立体：直接给三维、但要标定与视角

| 特征 | 含义 | 前提或限制 |
|---|---|---|
| 输出 | 三维变形、离面位移 | 两视角都要有有效图像 |
| 第三维来源 | 两视角视差 | 依赖立体标定与重建 |
| 对离面位移 | 直接解出 | 不再是干扰项 |
| 代价 | 双相机、同步、立体标定 | 工位更复杂 |

双相机立体把离面位移从干扰变成了被测对象。两个视角的视差经标定与三维重建解出第三维，试样沿光轴移动成为三维数据的一部分。代价在系统侧：两台相机需要同步采集，立体标定比单相机复杂，两个视角都要能看清测量区域，工位布置与遮挡也更费心思。镜头在双相机里只是精度因素之一，不再像单相机那样可能独自占满误差预算。

<a id="chinese-section-6"></a>

## 离面位移本身要不要测

| 问题 | 是 | 否 |
|---|---|---|
| 需要离面位移数值或三维变形吗 | 双相机立体 | 可走单相机加远心 |
| 只需要面内位移与应变吗 | 立体也可，但更复杂 | 单相机加远心更直接 |
| 离面位移只是干扰且在景深内吗 | 立体也可 | 远心镜头把影响消掉 |

这是两条路线最根本的分界。若报告里要出现 W 或三维变形场，单相机无论配什么镜头都给不出；若只关心面内位移与应变，离面位移只是需要被排除的干扰，远心镜头从成像源头把它对放大率的影响消掉，比上双目再从三维数据里取面内量更直接。

<a id="chinese-section-7"></a>

## 成本与工位复杂度对比

| 维度 | 单相机加远心 | 双相机立体 |
|---|---|---|
| 相机数量 | 一台 | 两台 |
| 标定 | 单相机标定 | 立体标定，含两视角关系 |
| 采集同步 | 无相机间同步问题 | 需两相机同步 |
| 工位空间 | 单视角布置 | 两视角同时看清测量区 |
| 镜头代价 | 远心视场与工作距离受限 | 两视角各配镜头 |
| 运维重点 | 镜头与景深 | 同步、标定与视角遮挡 |

成本不只看采购价格，还要看标定、同步与工位。单相机链路短，标定对象少，工位只需一个视角，但远心镜头的工作距离、景深与视场都有约束，空间未必省；双相机多一台相机与一套立体标定，两台相机要同步，两个视角都要看清测量区。哪边更合适要看目标与现场空间。

<a id="chinese-section-8"></a>

## 选型分界：面内为主还是三维为主

| 测量目标 | 建议路线 |
|---|---|
| 高精度面内位移与应变 | 单相机加远心镜头 |
| 需要离面位移或三维变形 | 双相机立体 |
| 面内为主，偶发离面位移超出景深 | 先估量级，再决定是否转立体 |
| 表面起伏大、边缘精度要求高 | 单相机加远心 |

分界可以浓缩成一句话：面内为主，远心单相机；三维为主，双相机立体。还有一个容易被忽略的条件，单相机加远心面向的是主要关注高精度面内测量的应用场景，离面位移被假定在景深内可控。若这一点不成立，恒定放大率的前提就没了，路线也应重新评估。

<a id="chinese-section-9"></a>

## 混合场景的折中做法

| 混合需求 | 折中做法 | 注意点 |
|---|---|---|
| 面内为主，偶尔要看离面 | 远心单相机另配位移传感器校核 W | 两套数据分别标定 |
| 三维为主，局部要更高面内精度 | 双相机立体，重点区域细看 | 关注局部视场与景深 |
| 不清楚离面位移有多大 | 先用双相机试拍或传感器粗估 | 据此定镜头路线 |
| 离面位移随载荷增长明显 | 评估是否超出景深 | 超出则立体更合适 |

折中不等于两头都占。单相机加远心再配一个位移传感器，只能给出个别点的离面位移，不能变成全场三维场；双相机立体也不能自动获得远心镜头那种与深度无关的放大率，局部面内精度仍要靠镜头、视场与照明去支撑。折中方案的价值在于先回答离面位移有多大，再决定主路线。

<a id="chinese-section-10"></a>

## 配置过剩的两种典型

| 典型 | 表现 | 更合适的做法 |
|---|---|---|
| 单相机路线过度加码 | 面内量不需要远心精度，却配远心并压缩视场 | 普通镜头配良好照明先评估 |
| 双相机路线过度加码 | 只需要面内量，却上双相机与立体标定 | 单相机加远心更直接 |

配置过剩有两种典型。一种是只需要面内位移与应变，却因为担心离面位移而直接上双相机立体，标定、同步与工位复杂度都是多余支出；另一种是面内量用普通镜头已能稳定出结果，却硬上远心镜头，把视场与工作距离压得很紧。判断标准回到最初那一问：离面位移要不要测，面内精度实际要到什么程度。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：确定要不要测离面位移

先明确报告里是否需要离面位移数值或三维变形场；需要则直接评估双相机立体，不需要则按面内路线评估远心镜头。

### 第二步：估计离面位移量级

用夹具状态、试样平整度与加载方式粗估最大载荷下沿光轴的移动量，判断是否落在远心镜头的景深范围内。

### 第三步：匹配镜头与工位

按测量区域定视场，按离面位移留景深余量，按工位空间定工作距离；若走立体路线，确认两个视角都能看清测量区域。

### 第四步：标定与同步检查

单相机路线重新标定后拍静态图检查四角清晰度；立体路线检查两相机同步、立体标定与两视角图像质量。

### 第五步：对照验证与记录

用刚性平移或小载荷对照，检查是否有全场均匀偏差或三维数据异常；记录镜头、工作距离、标定与同步设置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统的价值，不在于把某一种配置树成标准答案，而在于两条路线都能接进同一条采集与解算链路：单相机加远心镜头时，系统输出面内位移 U、V 与应变，成像几何误差在镜头端被挡住；走双相机立体时，两视角图像经三维重建给出三维变形与离面位移。成立条件不同：单相机路线要求测量目标以面内量为主、离面位移在景深内可控；立体路线要求两视角都能看清测量区并有可靠的立体标定。

边界要说明白：单相机路线不给离面位移数值，立体路线也不是什么都测，它在面内精度上并不自动优于远心单相机。配置过剩同样要防：只做面内量却上双相机是多余，面内量用普通镜头已足够却硬上远心也同样多余。按目标选路线，投入才会落在真正的短板上。

<a id="chinese-section-13"></a>

## 常见问答

### 单相机加远心镜头，和双相机立体哪个精度更高？

不能一概而论。远心单相机面向面内精度，双相机立体面向第三维；精度还取决于镜头、标定、照明与散斑，路线只是分工。

### 只想测面内应变，有必要上双相机吗？

不必要。此时离面位移只是干扰，远心镜头让放大率不随距离变化，比从三维数据里取面内量更直接。

### 已经装了双相机，还需要远心镜头吗？

不一定。双相机里镜头只是精度因素之一，远心镜头有助于局部面内精度，但并非每个视角都必须配。

<a id="chinese-section-14"></a>

## 结语

两条路线分的是测量维度，不是精度高低。远心单相机把成像几何固定住，让面内位移场与应变场更可靠；双相机立体用视差测出第三维，代价是标定与工位复杂度。先问离面位移要不要测，再问面内精度要到什么程度，路线自然就清楚了。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Single camera with a telecentric lens, or a stereo pair: choosing the measurement route

## Contents

- [Executive answer](#english-section-1)
- [Capability profile of the two routes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Single camera plus telecentric: in-plane only](#english-section-4)
- [Stereo: 3D directly, with calibration and views](#english-section-5)
- [Do you need to measure out-of-plane motion?](#english-section-6)
- [Cost and bench complexity](#english-section-7)
- [The divide: in-plane first or 3D first](#english-section-8)
- [Compromise options for mixed needs](#english-section-9)
- [Two typical over-specifications](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Single camera with a telecentric lens and a stereo pair are not ranked by accuracy; they divide the measurement dimensions. One camera has one view and solves only in-plane displacement U, V and strain; object-side telecentric optics hold magnification constant within the depth of field, so out-of-plane motion no longer poses as in-plane strain. A stereo pair solves the third dimension from parallax, at the cost of calibration and bench complexity.

<a id="english-section-2"></a>

## Capability profile of the two routes

Both routes track sub-pixel motion of the surface speckle pattern; they differ in views. With one view, images give in-plane displacement U, V and strain. Out-of-plane motion W along the optical axis appears only as a change of scale; a telecentric lens stops that scale change without measuring W.

A stereo pair uses parallax between two views: calibration and 3D reconstruction turn it into 3D deformation or out-of-plane values. One route makes in-plane quantities solid, the other measures the third dimension.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Single camera, telecentric lens | Stereo pair |
|---|---|---|
| In-plane displacement and strain | Main output | Also available |
| Out-of-plane W | Not given | From parallax |
| Stable magnification | Constant within depth | Reconstruction handles it |
| Edge shape | Distortion removed | Calibration handles it |
| Bench complexity | One camera, simpler | Two cameras, sync, calibration |
| Typical use | High-accuracy in-plane work | 3D or out-of-plane values |

Output and cost sit side by side; details depend on specimen and measurement area, while out-of-plane handling is fixed.

<a id="english-section-4"></a>

## Single camera plus telecentric: in-plane only

| Feature | Meaning | Limit |
|---|---|---|
| Output | U, V and in-plane strain | In-plane only |
| Out-of-plane motion | Not sensed, not measured | One view |
| Error source | Ordinary lens scales with distance | Constant magnification removes it |
| Valid range | Within depth of field | Defocus beyond |

An ordinary lens, especially a finite-conjugate design, changes magnification with distance, so a slight axial move scales the pattern and the algorithm reads in-plane expansion or contraction. A telecentric lens holds magnification constant within the depth of field. Conditions: motion inside the depth, targets mainly in-plane.

<a id="english-section-5"></a>

## Stereo: 3D directly, with calibration and views

| Feature | Meaning | Limit |
|---|---|---|
| Output | 3D deformation, out-of-plane values | Both views valid |
| Third dimension | Parallax between views | Stereo calibration, reconstruction |
| Out-of-plane motion | Solved directly | Not a disturbance |
| Cost | Two cameras, sync, calibration | More complex bench |

Stereo turns out-of-plane motion from a disturbance into a measured quantity. Two cameras need synchronised acquisition, stereo calibration is more involved, and both views must see the measurement area. The lens is one accuracy factor, not the sole owner of the error budget.

<a id="english-section-6"></a>

## Do you need to measure out-of-plane motion?

| Question | Yes | No |
|---|---|---|
| Out-of-plane or 3D values wanted? | Stereo pair | Telecentric single camera |
| Only in-plane displacement and strain? | Stereo works, more complex | Telecentric single camera |
| Motion only a disturbance within depth? | Stereo also works | Telecentric lens removes it |

If the report must show W or 3D fields, no lens on a single camera delivers them. If in-plane quantities are the target, out-of-plane motion is only a disturbance, and telecentric optics remove its effect on magnification at the source.

<a id="english-section-7"></a>

## Cost and bench complexity

| Dimension | Single camera, telecentric lens | Stereo pair |
|---|---|---|
| Cameras | One | Two |
| Calibration | Single-camera | Stereo, view relation |
| Sync | None between cameras | Both synchronised |
| Bench | One view | Both views see area |
| Lens | Telecentric field, distance limited | One lens per view |
| Focus | Lens and depth | Sync, calibration, occlusion |

Cost includes calibration, synchronisation and bench time, not purchase price alone. The single-camera chain is short, but telecentric working distance, depth and field constrain the bench. A stereo pair adds a camera, stereo calibration and occlusion concerns.

<a id="english-section-8"></a>

## The divide: in-plane first or 3D first

| Measurement target | Suggested route |
|---|---|
| High-accuracy in-plane displacement and strain | Single camera with telecentric lens |
| Out-of-plane values or 3D deformation | Stereo pair |
| In-plane mainly, motion beyond depth | Estimate motion, then decide |
| Rough surface, tight edge accuracy | Telecentric single camera |

The divide condenses to one line: in-plane first means telecentric single camera; 3D first means stereo. The single-camera route serves applications focused on high-accuracy in-plane measurement, with out-of-plane motion assumed controllable within the depth of field.

<a id="english-section-9"></a>

## Compromise options for mixed needs

| Mixed need | Compromise | Watch out for |
|---|---|---|
| In-plane mainly, occasional W check | Telecentric camera plus displacement sensor | Calibrate data sets separately |
| 3D mainly, higher local in-plane accuracy | Stereo with closer local viewing | Local field and depth |
| Unsure how large W is | Trial stereo capture or sensor estimate | Decide lens route from it |
| W grows clearly with load | Check against the depth limit | Beyond it stereo fits better |

A single camera plus a displacement sensor gives W at points, not a full-field map; stereo does not inherit depth-independent magnification. The compromise answers how large W is before committing.

<a id="english-section-10"></a>

## Two typical over-specifications

| Typical case | Sign | Better practice |
|---|---|---|
| Single-camera over-specification | Telecentric precision where ordinary imaging suffices | Assess ordinary lens first |
| Stereo over-specification | Stereo, calibration for in-plane values | Telecentric single camera is more direct |

One form buys stereo from worry about out-of-plane motion when only in-plane quantities are needed; calibration, synchronisation and bench complexity are excess. The other forces a telecentric lens onto in-plane work an ordinary lens handles steadily, squeezing field and working distance. Ask whether W is to be measured and how much in-plane accuracy is required.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Decide whether W is needed

Clarify whether the report needs out-of-plane values or 3D deformation; if so, assess stereo; if not, the telecentric route.

### Step 2: Estimate W

Use grip state, flatness and loading mode to bound axial motion at peak load and judge whether it stays within depth.

### Step 3: Match lens and bench

Set field from measurement area, depth margin from W, working distance from bench space; for stereo, confirm both views see the area.

### Step 4: Calibrate and check sync

Recalibrate and check corner sharpness on a static frame; for stereo, check synchronisation, stereo calibration and both images.

### Step 5: Reference and log

Run a rigid translation or small load reference, watch for bias or 3D anomalies, and log distance and calibration settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC 3D full-field strain measurement links both routes to the same acquisition and solving chain: with a single camera and telecentric lens it outputs in-plane displacement U, V and strain, with geometric error stopped at the lens; with a stereo pair, two views are reconstructed into 3D deformation and out-of-plane values. Conditions differ: in-plane targets and W within depth for the first, two clear views and reliable stereo calibration for the second.

Boundary: the single-camera route gives no W, and stereo is not automatically better at in-plane accuracy. Watch for over-specification both ways: stereo for in-plane-only work is excess, and a telecentric lens where an ordinary lens suffices is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Which is more accurate, telecentric single camera or stereo?

Neither is ranked in general. The telecentric single camera targets in-plane accuracy; stereo targets the third dimension. Accuracy depends on lens, calibration, lighting and speckle.

### If only in-plane strain is needed, is stereo necessary?

No. Out-of-plane motion is then only a disturbance; a telecentric lens keeps it from changing magnification.

### With stereo installed, is a telecentric lens still needed?

Not necessarily. In stereo the lens is one accuracy factor among calibration and reconstruction; telecentric optics help local in-plane accuracy but are not mandatory.

<a id="english-section-14"></a>

## Conclusion

The routes divide the measurement dimensions rather than compete on accuracy. A telecentric single camera makes in-plane fields dependable by holding geometry still; stereo measures the third dimension from parallax and accepts bench complexity. Ask whether W must be measured, then how much in-plane accuracy is needed.

<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
