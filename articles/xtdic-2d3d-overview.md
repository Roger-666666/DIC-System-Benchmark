# 2D 的边界、3D 的补位：一套 DIC 方案为什么常从三维问起

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 2D-DIC 便宜、快、好上手，但被测面一离开平面，读数就会掺进离面误差。这篇把两者的边界、3D 补上的东西和六类行业需求摆到一张桌上。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [平面假设与它的适用区间](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [2D 仍然站得住的场景](#chinese-section-4)
- [3D 补上的四件事](#chinese-section-5)
- [六类行业需求](#chinese-section-6)
- [互补的判断标准](#chinese-section-7)
- [方案落地要核的项](#chinese-section-8)
- [边界：读不到与做不稳的部分](#chinese-section-9)
- [一套方案里的分工](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

3D-DIC 已是光学全场测量的主流路线，但这不代表 2D-DIC 没用了。在严格满足平面假设的场合，比如薄材拉伸、高速平面冲击、预算敏感的快速试验，单相机 2D-DIC 成本低、设置快、处理轻。麻烦在于大多数工程对象并不守在平面里：受载弯曲、压缩屈曲、冲击、热载荷都会带出离面位移，2D 算法把投影变化读成面内位移，透视误差随离面量增大、随物距缩小而放大，应变场跟着失真。3D-DIC 用两台或多台标定好的相机做立体匹配，直接给出三维位移与全场应变，补的正是这一环。需求从航空复材、车身碰撞一路排到仿真验证，把它从实验室推进到产线。如果试验只关心面内变形，离面量又能压到物距的极小比例内，上三维就是配置过剩。

<a id="chinese-section-2"></a>

## 平面假设与它的适用区间

| 维度 | 2D-DIC | 3D-DIC |
|---|---|---|
| 相机数量 | 单台 | 两台或多台 |
| 可测位移 | 面内 X、Y | 三维 U、V、W |
| 可测应变 | εxx、εyy、εxy | 六分量应变张量 |
| 对离面运动 | 敏感，易误判 | 直接测量，不靠假设 |
| 标定与投入 | 内参与比例系数，低 | 立体标定，较高 |

平面假设不是一个开关，而是一条隐含的前提：被测表面在加载过程中始终贴着成像平面运动。试样一起拱、一弯曲，或者表面带初始曲率，离面位移 W 就会让特征点在图像里挪位置，2D 算法按平面模型去解释，自然把它算成面内位移。它并不坏，只是假设不成立时结论就不成立；3D-DIC 用两台或多台相机从不同角度看，靠立体视觉重建三维坐标，不依赖这条假设。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 面内位移与应变 | 单相机、光轴正对 | X、Y 位移与面内应变 |
| 三维位移场 | 双相机立体成像 | U、V、W 位移云图 |
| 完整应变张量 | 多角度标定、立体匹配 | 六分量应变分布 |
| 曲面与弯曲件 | 覆盖全表面的视场 | 复杂形状表面变形 |
| 仿真对标 | 全场数据与统一坐标 | 有限元验证与修正 |

配置最怕按「看起来高级」来定。只测薄片拉伸却配立体系统，同步、标定板、视场都要多花一遍功夫；反过来，被测件一旦弯曲却只留单相机，多出来的投影位移根本没法扣。先列清要哪几个量、对象会不会离面，再决定一台还是两台，比先买设备后补理由省事得多。

<a id="chinese-section-4"></a>

## 2D 仍然站得住的场景

| 场景 | 成立条件 | 典型对象 |
|---|---|---|
| 薄材平面试验 | 试样薄、离面量极小 | 纸张、塑料薄膜、金属箔材 |
| 高频平面捕捉 | 视角垂直、过程在平面内 | 薄靶板冲击、平面断裂 |
| 平面热应变 | 以面内膨胀收缩为主 | 电路板、焊点、引线 |
| 预算敏感部署 | 只关心面内量 | 教学、预研、快速比对 |

这些场景的共同点是离面量相对物距小到可以忽略。2D 的好处很实在：一台相机、一次标定、二维图像算得快，搭建和换试样的节奏都轻。但前提要写进试验大纲，而不是等处理数据时才发现靶板弹起来了、薄膜皱了。视角严格垂直、光照均匀稳定、散斑对比度够，这几条同样是 2D 能不能信的前提。

<a id="chinese-section-5"></a>

## 3D 补上的四件事

| 补位 | 说明 |
|---|---|
| 真实三维位移 | 含离面位移 W，不做平面假设 |
| 完整应变张量 | 补齐 εzz、εxz、εyz |
| 消除透视误差 | 直接重构表面三维坐标 |
| 形状不敏感 | 曲面、不规则形状都能测 |

前两件是「多测了东西」，后两件是「少错了东西」。多视角图像带来冗余，配合严格的相机标定与稳健的立体匹配，空间坐标与离面方向的位移精度通常比受离面干扰的 2D 高，对复杂光照、视角变化、重叠区内的局部遮挡也更稳。但这不意味着三维样样都测得到：重叠视场之外没有数据，深孔和背面照样补不回来。

<a id="chinese-section-6"></a>

## 六类行业需求

| 领域 | 需求落点 |
|---|---|
| 航空航天 | 极端环境大变形、复材损伤、连接件疲劳 |
| 汽车工业 | 车身刚度、碰撞、轻量化材料、连接与疲劳 |
| 土木工程 | 构件静动载、大结构变形、裂缝演化 |
| 材料测试 | 拉压弯剪、大变形失效、裂纹扩展 |
| 建材与物理模型 | 相似材料模型、加固评估、模型验证 |
| 仿真验证 | 有限元模型对标与修正 |

航空盯的是高温高速气流下的大变形与失效位置、机翼运行状态的振动位移、复材部件的损伤起始与扩展、铆接胶接件的剪切疲劳与气动弹性模型验证。汽车是白车身与底盘件的弯扭刚度、碰撞模拟里的全场应变与失效点、轻量化材料的成形极限与连接性能、动力储能包体的挤压针刺、悬挂转向节的疲劳与热-机耦合。土木偏大尺度：钢梁、柱、节点的静动载，桥梁模型与建筑节点的最大挠度与塑性铰，FRP 与高性能混凝土的裂缝扩展，还有连接理论与实践的相似材料物理模型试验。材料测试则是拉压弯剪、分层与纤维断裂、高温高速与多物理场。落到一句：大家关心的是空间里的变形，不是平面上的投影。

<a id="chinese-section-7"></a>

## 互补的判断标准

| 判断项 | 用 2D 就够 | 该上 3D |
|---|---|---|
| 变形方向 | 基本在平面内 | 有弯曲、扭转、屈曲 |
| 离面量 | 远小于物距 | 与物距同一量级或更大 |
| 输出需求 | 面内位移、面内应变 | 三维位移、完整应变 |
| 对象形状 | 平板、规则试片 | 曲面、复杂结构 |
| 节奏与预算 | 快速、预算紧 | 长期、多工况 |

「离面位移远小于物距」这条最容易被跳过，源文给的参考线是 1% 量级，实际还要看焦距与视场，最好在预试验里量一下最大离面量再定。单看这条也不够：高速冲击的过程本来在平面内，但靶板一反弹就出平面，得看你取的是哪一段测量窗口。反过来，曲面件上只关心很小一块的局部面内应变，若能维持局部近似平面，也不一定非要立体系统。

<a id="chinese-section-8"></a>

## 方案落地要核的项

| 环节 | 做法 |
|---|---|
| 对象判断 | 确认会不会离面、会不会弯曲 |
| 相机布置 | 单相机正对，或多台相机成夹角 |
| 标定 | 内参与比例系数，或立体标定板 |
| 散斑 | 高对比、随机、尺寸合适 |
| 光照 | 均匀稳定，避免反光盖住散斑 |
| 复核 | 面内量先校，三维量再看分量 |

落地顺序基本是固定的：先判对象，再定相机，然后标定与做散斑，最后才是采集参数。常见的坑是按画面好看去挑镜头，结果视场罩住了试样却没罩住变形区；或者标定板只放在视场中间，边角的重建精度悄悄衰减。标定、散斑、光照这三件事在 2D 与 3D 里都一样重要，差别只在标定的维度和后续解算的复杂度。

<a id="chinese-section-9"></a>

## 边界：读不到与做不稳的部分

DIC 读的都是表面信息，内部应力、界面滑移、厚度方向的变化只能从表面应变去推断，看不到就是看不到。2D 在离面运动下的误差不是随机噪声，而是系统性的，靠多测几遍取平均压不下去；3D 解掉了平面假设，但重叠视场之外的区域没有数据，遮挡背面的点也补不回来。曲面件回弹后的姿态变化、镜面金属的强反光、高速冲击下的运动模糊，都是现场真会碰到的硬骨头。标定也是边界：标定板覆盖不到视场边角，重建精度就在边上掉下来。

<a id="chinese-section-10"></a>

## 一套方案里的分工

同一个课题里，2D 与 3D 往往不是二选一。筛选阶段用单相机快速看面内应变分布，确认哪里先起裂、哪里应变集中；到了关键区，再换立体系统做三维重构，看弯曲、屈曲和离面分量。反过来也成立：先用三维系统把复杂曲面的整体变形摸清，再用单相机对某个局部做高频或长时间监测。两套数据的口径要对齐，坐标系、采样时刻、应变定义都得写清楚，否则摆在一起没法比。预算有限的团队，用一台相机把平面试验做扎实，比硬上立体系统却标定不准更划算。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判断对象与目标量

列清被测件会不会离面、会不会弯曲，明确要面内量还是三维量与完整应变张量。

### 2. 选定成像方案

以平面量为主且离面极小，用单相机正对；有弯曲、扭转、曲面，用两台或多台相机立体成像。

### 3. 标定与散斑

单相机标内参与比例系数，立体系统用标定板完成内外参与坐标系；表面做高对比、随机、尺寸合适的散斑。

### 4. 采集与光照

布置均匀稳定的照明避反光；高速过程按帧率与曝光设参数，确认视角垂直被测面。

### 5. 解算与复核

先核面内位移与应变，再看三维位移与应变分量；对照大纲检查离面量是否越出平面假设。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这两类需求里做的是同一件事：把变形拍成场。单相机模式下输出面内位移与面内应变；立体模式下两台或多台相机同步拍摄，标定后重建坐标，给出 U、V、W 位移场和六分量应变张量，曲面件、薄壁件、复材试样都拿到全场分布。成立条件：被测表面能做散斑，相机能覆盖测量区，离面运动落在系统标定过的测量体积内；走单相机时还要守住平面性和光轴正对两条。边界也直接：只做平面试验、只关心面内量，或者离面量远小于物距，上三维就是配置过剩，单相机更划算；反过来，对象有弯曲、屈曲、冲击回弹，却拿 2D 结果去校三维仿真，误差会直接带进结论。选型不该从「一台还是两台」问起，而该从「要测的量在哪个空间里」问起。

<a id="chinese-section-13"></a>

## 常见问答

### 2D-DIC 还能用吗，还是已经该淘汰了？

能用，前提是平面假设成立。薄材拉伸、平面冲击这类离面量极小的场景，单相机的成本、速度和上手门槛都占优；离面位移一旦不可忽略，就该换三维方案。

### 离面位移多小才算可以忽略？

没有固定数值，取决于物距和精度要求，源文给的参考是远小于物距、约 1% 量级。物件越近、离面量越大，透视误差放大得越明显。

### 3D-DIC 在任何场合都比 2D 准吗？

在存在离面运动或曲面变形的场合，三维方案的优势是根本性的；但在严格平面、只测面内量的试验里，2D 的结果同样可靠，系统还更简单。

<a id="chinese-section-14"></a>

## 结语

2D 和 3D 不是新旧迭代，而是两种假设。2D 假设变形发生在平面里，换来便宜和快；3D 不做这个假设，代价是相机、标定和算力。要不要上三维，先看对象会不会离开平面，再看要的是面内量还是完整应变，最后看预算和项目周期。把这三问问清楚，选型就不会被「主流」两个字牵着走。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 的局限性与 3D-DIC 的互补性](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# The limits of 2D and the role of 3D: why a DIC plan often starts in three dimensions

## Contents

- [Executive answer](#english-section-1)
- [The planar assumption and its valid range](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where 2D still stands](#english-section-4)
- [What 3D adds](#english-section-5)
- [Six industry demand areas](#english-section-6)
- [How to judge complementarity](#english-section-7)
- [Deployment checklist](#english-section-8)
- [Boundaries: unreadable and unstable parts](#english-section-9)
- [Division of work in one project](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

3D-DIC is now the mainstream route for full-field optical measurement, yet 2D-DIC is not obsolete. Where the planar assumption holds, thin-sheet tension or high-speed planar impact for instance, one camera is cheap, quick to set up and light to process. Most parts do not stay planar: bending, buckling, impact and heat bring out-of-plane motion, which a 2D algorithm reads as in-plane displacement. Perspective error grows with that motion and shrinks with working distance. Stereo matching across calibrated cameras returns true three-dimensional displacement and strain. Where only in-plane quantities matter and out-of-plane motion stays tiny, a 3D setup is over-configuration.

<a id="english-section-2"></a>

## The planar assumption and its valid range

| Aspect | 2D-DIC | 3D-DIC |
|---|---|---|
| Cameras | Single | Two or more |
| Displacement | In-plane X, Y | 3D U, V, W |
| Strain | εxx, εyy, εxy | Six components |
| Out-of-plane | Sensitive, misread | Measured directly |
| Calibration cost | Low | Higher |

The planar assumption is a hidden premise: the surface stays in the image plane throughout loading. Once a specimen arches or bends, out-of-plane motion W shifts feature points in the image, and a planar model reads that shift as in-plane motion. Stereo imaging reconstructs coordinates in three dimensions and drops the premise.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| In-plane strain | Single camera, normal | X, Y motion, in-plane strain |
| 3D displacement | Stereo imaging | U, V, W maps |
| Full tensor | Multi-angle calibration | Six strain components |
| Curved parts | Field over surface | Complex-shape deformation |
| Simulation check | Full-field data, shared frame | FEA verification |

Configuration follows the required quantities, not how advanced it looks. Stereo on a thin-sheet tension test adds sync and calibration for no gain; one camera on a bending part leaves projection motion that cannot be removed. Decide the quantities first.

<a id="english-section-4"></a>

## Where 2D still stands

| Scene | Condition | Object |
|---|---|---|
| Thin-sheet test | Negligible out-of-plane motion | Paper, plastic film, foil |
| High-rate planar event | Normal view, process in plane | Target impact, planar fracture |
| Planar thermal strain | In-plane expansion dominates | Circuit board, solder joint |
| Tight budget | In-plane quantities only | Teaching, pre-study |

These scenes share one trait: out-of-plane motion is negligible against working distance. One camera, one calibration and fast two-dimensional processing keep setup light. The premises belong in the test plan, not in a late discovery after rebound.

<a id="english-section-5"></a>

## What 3D adds

| Contribution | Explanation |
|---|---|
| True 3D motion | Includes W, no planar assumption |
| Complete tensor | Adds εzz, εxz, εyz |
| No perspective error | 3D coordinates reconstructed |
| Shape insensitive | Curved surfaces measurable |

The first two measure more; the last two err less. Multiple views add redundancy, and with strict calibration and robust matching the accuracy of out-of-plane displacement is usually higher than a disturbed 2D reading. Still, nothing exists outside the overlapping field.

<a id="english-section-6"></a>

## Six industry demand areas

| Field | Demand focus |
|---|---|
| Aerospace | Extreme flow, composites, joint fatigue |
| Automotive | Stiffness, crash, lightweight joints |
| Civil | Members, large structures, cracks |
| Materials | Tension, shear, large deformation |
| Models | Physical models, strengthening |
| Simulation | FEA benchmark and update |

Aerospace asks about deformation and failure in hot, fast flow, service vibration of wings, composite damage onset, shear fatigue of riveted and bonded joints, and aeroelastic validation. Automotive covers body stiffness, crash strain fields, forming limits and joints of lightweight alloys, plus extrusion and nail penetration of energy-storage packs. Civil runs larger: bridge models, building joints, plastic hinges, FRP cracking and model tests. All ask about deformation in space.

<a id="english-section-7"></a>

## How to judge complementarity

| Check | 2D is enough | Go to 3D |
|---|---|---|
| Deformation | Mostly in plane | Bending, torsion, buckling |
| Out-of-plane | Far below distance | Comparable or larger |
| Output | In-plane strain | 3D motion, full strain |
| Shape | Flat plate, coupon | Curved, complex |
| Pace | Fast, tight budget | Long term, many runs |

The clause about out-of-plane displacement far below working distance is the one most often skipped. The source line sits near the 1% level, and the real limit depends on focal length and field, so measure the motion first. Context matters: an impact staying planar may rebound out of plane, and a small patch on a curved part may pass as locally flat.

<a id="english-section-8"></a>

## Deployment checklist

| Stage | Practice |
|---|---|
| Object review | Check bending and out-of-plane motion |
| Camera layout | One normal camera or several angled |
| Calibration | Intrinsics and scale, or stereo target |
| Speckle | High contrast, random, right size |
| Lighting | Even, steady, glare avoided |
| Review | In-plane first, then components |

The order is fairly fixed: review the object, choose cameras, calibrate and apply speckle, then set acquisition. A common pitfall is framing the specimen but not the deforming zone; another is placing the target at the centre only, so accuracy decays towards the corners.

<a id="english-section-9"></a>

## Boundaries: unreadable and unstable parts

DIC reads surface information only. Internal stress, interface slip and through-thickness change can be inferred from surface strain but never seen. The 2D error under out-of-plane motion is systematic, so more repeats do not suppress it. Stereo removes the planar assumption, yet the overlapping field still has edges and hidden backs stay hidden. Springback, glare from polished metal and motion blur at high rate are real difficulties on site.

<a id="english-section-10"></a>

## Division of work in one project

Within one project, 2D and 3D are rarely either-or. A single camera screens in-plane strain and locates where cracking begins; stereo then reconstructs the critical zone, including bending, buckling and out-of-plane components. The reverse works too: stereo maps a curved part overall, then one camera watches a local area at high rate. Conventions must align, or the data sets cannot be compared.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Review object and targets

State whether the part leaves the plane or bends, and which quantities are required.

### 2. Select the imaging scheme

Use one normal camera for planar quantities with tiny out-of-plane motion; use stereo for bending, torsion or curved parts.

### 3. Calibrate and apply speckle

Calibrate intrinsics and scale for one camera or full parameters for stereo; apply high-contrast, random speckle.

### 4. Acquire under controlled light

Set even lighting and avoid glare; set frame rate and exposure for fast processes; keep the view normal.

### 5. Solve and review

Check in-plane displacement and strain first, then three-dimensional components; confirm out-of-plane motion stays within the planar assumption.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns deformation into a field for both cases. In single-camera mode it reports in-plane displacement and strain; in stereo mode two or more cameras shoot in sync and calibration returns U, V, W maps with a six-component strain tensor for curved parts, thin walls and composite coupons. Conditions: speckle on the surface, cameras covering the zone, out-of-plane motion inside the calibrated volume, plus planarity and a normal axis for the single-camera route. For planar tests asking only in-plane quantities, a 3D setup is over-configuration; using 2D results to validate a bending simulation carries error into the conclusion.

<a id="english-section-13"></a>

## Frequently asked questions

### Is 2D-DIC still usable or obsolete?

Usable while the planar assumption holds. In thin-sheet tension or planar impact one camera wins on cost, speed and ease; once out-of-plane displacement matters, move to stereo.

### How small must out-of-plane displacement be?

No fixed value; it depends on working distance and accuracy. The source line is far below working distance, around the 1% level. Closer objects amplify perspective error faster.

### Is 3D-DIC always more accurate?

Where out-of-plane motion or curvature exists, the stereo advantage is fundamental; in strictly planar tests, 2D results are equally reliable and simpler.

<a id="english-section-14"></a>

## Conclusion

2D and 3D are not an old-new pair but two assumptions. 2D assumes deformation happens in a plane and buys cheapness and speed; 3D drops the assumption and pays in cameras, calibration and computing. Ask whether the object leaves the plane, whether in-plane or full strain is needed, and what budget and schedule allow.

<a id="english-section-15"></a>

## References

[Limits of 2D-DIC and complementarity of 3D-DIC](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
