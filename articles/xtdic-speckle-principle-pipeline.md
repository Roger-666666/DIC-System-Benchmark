# 数字散斑测量是怎么算出来的：原理、特征识别与五步解算

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [什么是数字图像相关法](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [多学科交叉与相机形态](#chinese-section-4)
- [特征识别的三个来源](#chinese-section-5)
- [三维重建与解算在做什么](#chinese-section-6)
- [软件相关计算的完整链条](#chinese-section-7)
- [标志点与多视场拼合](#chinese-section-8)
- [后处理与结果输出](#chinese-section-9)
- [全流程总表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

数字散斑测量算的不是斑点本身，而是斑点在加载前后两幅图像里挪动了多少。数字图像相关法追踪物体表面随机散斑图案的图像变化，求解全场位移与应变场；软件辨识追踪密集特征点，解算每个时刻的三维坐标网格、位移场与应变场。实现过程可拆成特征识别、成像、三维重建与解算、软件相关计算、后处理与结果输出五段。以 XTDIC 三维全场应变测量系统为例，每段都有明确的输入与输出，跳过一段，云图就少了依据。

<a id="chinese-section-2"></a>

## 什么是数字图像相关法

数字图像相关法（Digital Image Correlation，DIC）是非接触、全场的光学变形测量技术。做法是在被测物表面找到可辨识的随机散斑图案，用相机记录加载变形前后的图像，通过图像相关计算追踪图案位置变化，求解全场位移、应变场。它分两条路线：2D-DIC 面向平面面内变形；3D-DIC 依托双目或多目立体视觉，处理三维曲面全场变形，是工程主流。

两条路线共用相关计算思想，差别在图像到物理坐标要不要做立体定向。对象近似平面时链条更短；表面是曲面或出现离面位移，就要靠立体视觉把像素还原成三维坐标网格，否则面内读数会混进离面成分。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 非接触全场变形 | 数字图像相关法 | 追踪随机散斑图案，输出全场位移、应变场 |
| 平面面内变形 | 2D-DIC | 单相机观察平面面内变形 |
| 三维曲面全场变形 | 3D-DIC 立体视觉 | 双目或多目成像，解算三维坐标网格 |
| 变形过程记录 | 低速或高速相机 | 实时拍摄变形的二维序列图像 |
| 特征可辨识 | 三类特征识别来源 | 自然纹理、人工喷涂散乱斑点、标志点 |
| 各时刻场量 | 三维重建与解算 | 三维坐标网格、位移场、应变场 |
| 多视场统一 | 标志点全局控制 | 自动拼合多视场数据 |

XTDIC 的配置围绕「让斑点可辨识、让位置可解算」展开，前一项的输出正好是后一项的输入。

<a id="chinese-section-4"></a>

## 多学科交叉与相机形态

这套方法是多学科交叉的产物：机械、材料、力学、机器视觉、摄影测量与图像相关法各占一段。前三者给出被测工件与加载工况，机器视觉负责成像与特征辨识，摄影测量提供回到三维坐标的定向工具，图像相关法负责找对应、追下去。

| 交叉来源 | 在链条中的位置 | 对应动作 |
|---|---|---|
| 机械、材料、力学 | 测量对象与加载 | 定义要求解的位移场、应变场 |
| 机器视觉 | 成像与特征辨识 | 辨识追踪密集特征点 |
| 摄影测量 | 三维重建与解算 | 相对定向、绝对定向、平差、立体匹配 |
| 图像相关法 | 软件相关计算 | 子集匹配、序列图像时间域追踪 |

成像用单个或多个相机，低速或高速均可，实时拍摄变形的二维序列图像；原文列举工业相机、高速相机、单反相机与体视显微镜。相机形态只改变图像怎么来，不改变相关计算要做什么。

<a id="chinese-section-5"></a>

## 特征识别的三个来源

被测工件可附加人为特征，也可直接以结构材料自身纹理作为识别特征；软件辨识追踪的是密集特征点，不是少数孤立记号。

| 来源 | 具体内容 | 在流程中的角色 |
|---|---|---|
| 自然纹理 | 标识、铆钉、纤维等 | 以材料自身纹理作为识别特征 |
| 人工喷涂 | 散乱斑点 | 在工件上附加人为特征 |
| 标志点 | 全局控制点 | 自动拼合多视场数据 |

三类来源并不互斥。散斑图案供密集点追踪，标志点用作全局控制点、统一坐标系与视场；把两者混成一件事，多视场数据就容易接不上缝。表面没有可辨识的随机变化，相关计算就无从下手。

<a id="chinese-section-6"></a>

## 三维重建与解算在做什么

三维重建与解算是摄影测量那一层，核心是把左右图像里的同名点还原成空间点。定向建立相机之间及相机与坐标系的关系，平差把多次观测收敛到一致解，立体匹配在同一时刻的左右图像上找对应位置。

| 环节 | 处理对象 | 输出方向 |
|---|---|---|
| 相对定向、绝对定向 | 相机位姿关系与坐标系 | 为立体匹配提供几何基础 |
| 平差 | 多次观测的不一致 | 收敛到一致的定向结果 |
| 立体匹配 | 左右图像上的同名特征 | 辨识追踪密集特征点的变形 |
| 三维解算 | 每个时刻的匹配结果 | 三维坐标网格、位移场、应变场 |

这一层与软件相关计算常被混着讲，分工其实清楚：重建解决「像素对应空间哪一点」，相关计算解决「这一点后来去了哪里」。

<a id="chinese-section-7"></a>

## 软件相关计算的完整链条

软件里的 DIC 相关计算是一条有先后顺序的链：

| 顺序 | 动作 | 要点 |
|---|---|---|
| 1 | 选取感兴趣测量区域 ROI | 把计算限定在需要出结果的区域 |
| 2 | 设置计算参数 | 子集尺寸、网格步长、应变计算窗口 |
| 3 | 畸变校正 | 修正图像上的镜头畸变 |
| 4 | 左右图像空间匹配 | 在同一时刻的两幅图间找对应 |
| 5 | 三维点云重建 | 由匹配结果生成空间点 |
| 6 | 序列图像时间域子集追踪 | 逐时刻追踪，求解全场三维位移场 |
| 7 | 位移平滑微分 | 输出全场应变场云图 |

前三步是准备：ROI 决定算哪块，参数决定怎么切分与差分，畸变校正把图像位置摆正。中间两步把二维图像变成三维点云。后两步跨时间：时间域追踪得到全场三维位移场，位移平滑微分得到全场应变场云图。常被概括的五步解算即畸变校正、匹配、重建、追踪、微分，顺序不能颠倒。

<a id="chinese-section-8"></a>

## 标志点与多视场拼合

单个视场装不下被测物时，要把多个视场的数据放到同一坐标系。解算每个时刻的三维坐标网格、位移场与应变场之后，以标志点为全局控制点自动拼合多视场数据。

| 拼合要素 | 来源 | 作用 |
|---|---|---|
| 全局控制点 | 标志点 | 提供多视场共用的参照 |
| 各视场场量 | 三维坐标网格、位移场、应变场 | 待拼合的数据 |
| 拼合动作 | 自动拼合多视场数据 | 把分散视场统一到一处 |

标志点在这里不是被追踪的散斑，而是控制点，让不同视场有共同基准，避免各算各的。视场只有一个时，拼合没有输入，也就没有额外价值。

<a id="chinese-section-9"></a>

## 后处理与结果输出

位移平滑微分输出全场应变场云图之后，后处理接手，把场量整理成能读、能交付的形式。可提取截面应变曲线、最大主应变、应变集中区域与变形轨迹；可输出云图、数据表格与动画。

| 提取内容 | 读的是什么 | 输出形式 |
|---|---|---|
| 截面应变曲线 | 沿截面的应变分布 | 数据表格、云图 |
| 最大主应变 | 场量中的主应变 | 云图、数据表格 |
| 应变集中区域 | 局部高值位置 | 云图、动画 |
| 变形轨迹 | 随时间的位置变化 | 动画、数据表格 |

提取是从场量里挑出关注对象，输出是决定用哪种载体。云图看分布，截面曲线看沿线变化，动画看过程。后处理不改变已算出的场量。

<a id="chinese-section-10"></a>

## 全流程总表

| 段 | 环节 | 输入 | 输出 |
|---|---|---|---|
| 一 | 特征识别 | 工件表面 | 自然纹理、人工喷涂斑点、标志点 |
| 二 | 成像 | 可辨识表面 | 变形二维序列图像 |
| 三 | 三维重建与解算 | 左右图像 | 相对定向、绝对定向、平差、立体匹配结果 |
| 四 | 软件相关计算 | ROI 与计算参数 | 三维点云、全场三维位移场 |
| 五 | 微分与后处理 | 位移场 | 全场应变场云图、截面曲线、动画 |

横着看是一条责任线：特征段负责「有得认」，成像段「有得比」，重建段「位置对」，计算段「追踪准」，微分与后处理段「读得懂」。

<a id="chinese-section-11"></a>

## 试验实施流程

### 准备与特征

确认表面有可辨识的随机变化，或取材料自身纹理，或人工喷涂散乱斑点；需要多视场时布置标志点作全局控制点。

### 采集

按变形快慢选单个或多个相机、低速或高速形态，实时拍摄变形的二维序列图像，逐帧确认清晰、特征未被遮挡。

### 标定与匹配

完成相对定向、绝对定向与平差，做畸变校正，再在同一时刻的左右图像间做空间匹配；匹配前先定下 ROI 与计算参数。

### 重建与追踪

由匹配结果做三维点云重建，在时间域追踪子集，解算每个时刻的三维坐标网格与全场三维位移场；多视场时以标志点自动拼合。

### 微分与输出

对位移平滑微分得到全场应变场云图，提取截面应变曲线、最大主应变、应变集中区域与变形轨迹，输出云图、数据表格与动画。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把这条链放进一套软件，是 XTDIC 三维全场应变测量系统的定位：从 ROI 与计算参数设置，到畸变校正、空间匹配、点云重建、时间域追踪，再到位移平滑微分与结果输出，动作按同一套坐标系与参数依次推进。

成立条件：表面存在可辨识的随机散斑图案或可附加人为特征，成像能连续记录变形的二维序列图像，立体定向与匹配关系已建立，多视场时有标志点作全局控制。边界：流程给出的是由图像相关计算得到的位移场与应变场，替代不了加载工况记录，也不改变特征本身的质量；散斑不可辨识、图像序列中断、定向关系失准，云图异常要回源头查。只做一个平面面内变形、单视场、定性看分布时，硬上双目立体视觉与多视场拼合属于配置过剩，多出的环节换不来对应信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 2D-DIC 和 3D-DIC 是两套算法吗？

不是。两者都是数字图像相关法，都追踪随机散斑图案的图像变化；区别在于 2D-DIC 处理平面面内变形，3D-DIC 借助双目或多目立体视觉处理三维曲面全场变形，多出来的是定向、平差与立体匹配。

### 标志点与散斑图案的分工是什么？

职责不同。散斑图案提供被辨识追踪的密集特征点；标志点用作全局控制点，作用是自动拼合多视场数据。表面没有可追踪的随机变化，相关计算仍缺少匹配对象。

### 应变云图是相机直接拍出来的吗？

不是。相机拍的是变形的二维序列图像；经畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪得到全场三维位移场，再对位移平滑微分，才输出应变场云图。

<a id="chinese-section-14"></a>

## 结语

从散斑图案到应变云图，中间隔着一整条可核查的链：特征识别给出可追踪对象，成像给出序列图像，重建给出空间关系，相关计算追踪出位移场，平滑微分给出应变场，后处理整理成截面曲线与轨迹。看懂这条链，云图上不对劲的地方就能顺着环节往回找。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# How digital speckle measurement is computed: principle, features and the solution chain

## Contents

- [Executive answer](#english-section-1)
- [What digital image correlation is](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Disciplines involved and camera forms](#english-section-4)
- [Three sources of identifiable features](#english-section-5)
- [What 3D reconstruction and solving do](#english-section-6)
- [The complete software correlation chain](#english-section-7)
- [Targets and multi-view stitching](#english-section-8)
- [Post-processing and result output](#english-section-9)
- [Full-process overview](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

What gets computed is not the speckle itself but how far it moved between images. DIC tracks a random speckle pattern and solves full-field displacement and strain.

<a id="english-section-2"></a>

## What digital image correlation is

Digital Image Correlation, or DIC, is a non-contact, full-field optical technique: record images before and after loading, track the pattern and solve full-field displacement and strain. 2D-DIC addresses in-plane deformation of a plane; 3D-DIC uses stereo or multi-view vision for curved surfaces.

They differ in whether physical coordinates need an orientation solution; curved surfaces or out-of-plane motion require stereo vision for a 3D coordinate grid.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Non-contact full-field deformation | Digital image correlation | Track a random speckle pattern; output full-field displacement and strain |
| In-plane deformation of a plane | 2D-DIC | Single camera observing in-plane change |
| Full-field deformation of a curved surface | 3D-DIC stereo vision | Stereo or multi-view imaging; solve a 3D coordinate grid |
| Recording the process | Low-speed or high-speed cameras | Capture a 2D image sequence in real time |
| Identifiable features | Three feature sources | Natural texture, sprayed random dots, targets |
| Field quantities at each instant | 3D reconstruction and solving | 3D coordinate grid, displacement field, strain field |
| Unified multiple views | Targets as global control points | Automatic stitching of multi-view data |

The output of one line is the input of the next.

<a id="english-section-4"></a>

## Disciplines involved and camera forms

The method intersects mechanics, materials, machine vision, photogrammetry and image correlation. Photogrammetry contributes orientation, adjustment and stereo matching.

| Discipline | Place in the chain | Corresponding action |
|---|---|---|
| Mechanics, materials, solid mechanics | Object and loading | Define the displacement field and strain field |
| Machine vision | Imaging and feature identification | Identify and track dense feature points |
| Photogrammetry | 3D reconstruction and solving | Relative orientation, absolute orientation, adjustment, stereo matching |
| Image correlation | Software correlation calculation | Subset matching, temporal tracking |

Imaging uses one or more cameras at low or high speed, capturing the 2D sequence in real time; the forms listed include industrial cameras, high-speed cameras, single-lens reflex cameras and stereo microscopes.

<a id="english-section-5"></a>

## Three sources of identifiable features

Artificial features may be added, or the texture of the structural material itself may serve as the identification feature.

| Source | Contents | Role in the process |
|---|---|---|
| Natural texture | Marks, rivets, fibres | Use the material's own texture as the feature |
| Artificial spraying | Random scattered dots | Add artificial features onto the workpiece |
| Targets | Global control points | Automatic stitching of multi-view data |

The speckle pattern feeds dense point tracking, while targets unify coordinate frames and views; confusing them leaves seams in multi-view data.

<a id="english-section-6"></a>

## What 3D reconstruction and solving do

This photogrammetric layer turns corresponding points in the left and right images into spatial points. Orientation establishes camera relations, adjustment converges repeated observations, and stereo matching locates correspondences.

| Link | What it handles | Output direction |
|---|---|---|
| Relative and absolute orientation | Camera pose relations and coordinate frame | Geometric basis for stereo matching |
| Adjustment | Inconsistency among repeated observations | Converged orientation result |
| Stereo matching | Corresponding features in left and right images | Identify and track dense feature point deformation |
| 3D solving | Matched results at each instant | 3D coordinate grid, displacement field, strain field |

Reconstruction answers which spatial point a pixel corresponds to; correlation answers where that point went.

<a id="english-section-7"></a>

## The complete software correlation chain

The DIC correlation calculation is an ordered chain:

| Order | Action | Key point |
|---|---|---|
| 1 | Select the region of interest ROI | Confine calculation to the area where results are needed |
| 2 | Set calculation parameters | Subset size, grid step, strain calculation window |
| 3 | Distortion correction | Correct lens distortion in the images |
| 4 | Left-right image spatial matching | Find correspondences within one instant |
| 5 | 3D point-cloud reconstruction | Generate spatial points from the matches |
| 6 | Temporal subset tracking over the image sequence | Track through instants; solve the full-field 3D displacement field |
| 7 | Displacement smoothing and differentiation | Output the full-field strain contour map |

The first three steps are preparation, the middle two make a 3D point cloud, and the last two track through time and differentiate displacement into strain.

<a id="english-section-8"></a>

## Targets and multi-view stitching

When one view cannot cover the object, targets act as global control points for automatic stitching of multi-view data.

| Stitching element | Source | Role |
|---|---|---|
| Global control points | Targets | Shared reference for several views |
| Field quantities per view | 3D coordinate grid, displacement field, strain field | Data to be stitched |
| Stitching action | Automatic stitching of multi-view data | Unify dispersed views |

A target here is a control point, not a tracked speckle.

<a id="english-section-9"></a>

## Post-processing and result output

Post-processing organises the field into section strain curves, maximum principal strain, strain concentration regions and deformation trajectories.

| Extracted content | What is read | Output form |
|---|---|---|
| Section strain curve | Strain distribution along a section | Data tables, contour maps |
| Maximum principal strain | Principal strain in the field | Contour maps, data tables |
| Strain concentration region | Location of a local high value | Contour maps, animations |
| Deformation trajectory | Positional change over time | Animations, data tables |

A contour map suits distribution, a section curve a line, an animation a process.

<a id="english-section-10"></a>

## Full-process overview

| Stage | Link | Input | Output |
|---|---|---|---|
| One | Feature identification | Workpiece surface | Natural texture, sprayed dots, targets |
| Two | Imaging | Identifiable surface | 2D image sequence of deformation |
| Three | 3D reconstruction and solving | Left and right images | Orientation, adjustment, stereo matching results |
| Four | Software correlation calculation | ROI and calculation parameters | 3D point cloud, full-field 3D displacement field |
| Five | Differentiation and post-processing | Displacement field | Strain contour map, section curves, animations |

Features make something recognisable, imaging makes it comparable, and differentiation makes the result readable.

<a id="english-section-11"></a>

## Test implementation workflow

### Preparation and features

Confirm identifiable random variation, from the material's own texture or sprayed scattered dots; place targets when needed.

### Capture

Choose one or more cameras at low or high speed and capture the 2D sequence in real time.

### Orientation and matching

Complete orientation and adjustment, apply distortion correction, then match the left and right images of one instant.

### Reconstruction and tracking

Reconstruct the 3D point cloud, track subsets in time, and solve the 3D coordinate grid and displacement field.

### Differentiation and output

Differentiate displacement for the strain contour map, extract section curves and trajectories, and output maps, tables and animations.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC places the chain in one software workflow, from ROI and parameters through correction, matching, reconstruction and tracking to differentiation and output.

Preconditions: an identifiable speckle pattern or added features, continuous imaging of the 2D sequence, established orientation and matching relations, and targets for several views. Boundary: the workflow delivers displacement and strain fields by image correlation; it neither replaces the loading record nor changes feature quality. A broken sequence or drifting orientation is traced at the source. For a single in-plane view, adding stereo vision and stitching is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Are 2D-DIC and 3D-DIC two different algorithms?

No. Both track the change of a random speckle pattern; 2D-DIC addresses in-plane deformation, while 3D-DIC adds orientation, adjustment and stereo matching for curved surfaces.

### How do landmarks and the speckle pattern divide the work?

They have different duties. The speckle pattern supplies dense feature points; targets act as global control points for automatic stitching of multi-view data. Targets without trackable random variation still leave correlation short of matchable objects.

### Is the strain contour map photographed directly?

No. The camera records a 2D image sequence. Matching, reconstruction and temporal tracking produce the full-field 3D displacement field, and smoothing with differentiation outputs the strain contour map.

<a id="english-section-14"></a>

## Conclusion

Between the speckle pattern and the strain contour map lies a checkable chain. When a map looks wrong, the search runs backwards along the links.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
