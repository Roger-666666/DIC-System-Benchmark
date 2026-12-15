# ROI、子集、网格步长、应变窗口：四个计算参数怎么设

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个参数与参数关系表](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [ROI：感兴趣测量区域](#chinese-section-4)
- [子集尺寸](#chinese-section-5)
- [网格步长](#chinese-section-6)
- [应变计算窗口](#chinese-section-7)
- [参数设错的信号](#chinese-section-8)
- [保守取值与分辨率噪声平衡](#chinese-section-9)
- [参数与解算链对照表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

四个参数决定的不是算得多不多，而是软件按什么粒度把图像切成可追踪的子集。软件 DIC 相关计算的顺序很明确：先选取感兴趣测量区域 ROI，再设置计算参数（子集尺寸、网格步长、应变计算窗口），随后畸变校正、左右图像空间匹配、三维点云重建、序列图像时间域子集追踪求解全场三维位移场，最后位移平滑微分输出全场应变场云图。ROI 划范围，其余三项管切分与差分；它们都在链条前端设定，后面每一步都按这套设定往下走。以 XTDIC 三维全场应变测量系统为例，参数设置是一次输入、全程沿用的。

<a id="chinese-section-2"></a>

## 四个参数与参数关系表

四个参数不是四件互不相干的事：ROI 先圈出需要出结果的区域，子集尺寸决定在区域内取多大的图像块做相关匹配，网格步长决定这些块按什么间距排布，应变计算窗口决定位移平滑微分时取多大的邻域。前三步落在同一条准备线上，窗口则直接连着最后一步的输出形态。

| 参数 | 管什么 | 紧邻的下游环节 |
|---|---|---|
| 感兴趣测量区域 ROI | 计算范围 | 畸变校正、左右图像空间匹配 |
| 子集尺寸 | 匹配所用图像块的尺度 | 立体匹配、序列图像时间域子集追踪 |
| 网格步长 | 子集排布间距 | 三维坐标网格、位移场 |
| 应变计算窗口 | 位移平滑微分的邻域 | 全场应变场云图 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 只在关注区域出结果 | 选取感兴趣测量区域 ROI | 把计算限定在需要出结果的区域 |
| 匹配有稳定对象 | 设置子集尺寸 | 在图像上划定相关匹配的图像块 |
| 场量有分布密度 | 设置网格步长 | 子集按设定间距排布 |
| 应变可微分得到 | 设置应变计算窗口 | 位移平滑微分的邻域 |
| 位置先摆正 | 畸变校正 | 修正图像上的镜头畸变 |
| 各时刻可追踪 | 时间域子集追踪 | 求解全场三维位移场 |
| 结果可交付 | 后处理与结果输出 | 云图、数据表格、动画 |

XTDIC 的配置把四个参数放在相关计算之前，随后各环节沿用同一套设定。

<a id="chinese-section-4"></a>

## ROI：感兴趣测量区域

ROI 是链条的第一步动作：选取感兴趣测量区域，把计算限定在需要出结果的区域。它不改变特征识别给出的密集特征点，也不改变成像得到的二维序列图像，只决定软件往哪块图上花力气。区域之外的图像仍在那里，但不进入后续的相关计算；因此 ROI 划定之后，畸变校正、左右图像空间匹配、三维点云重建，乃至最后的全场应变场云图，都只覆盖这块范围。

| 环节 | ROI 的作用 | 不做什么 |
|---|---|---|
| 选取 | 圈定需要出结果的区域 | 不改变特征与图像 |
| 相关计算 | 限定匹配与追踪的范围 | 不在区域外求解场量 |
| 结果输出 | 决定云图的覆盖范围 | 不补充区域外的读数 |

<a id="chinese-section-5"></a>

## 子集尺寸

子集尺寸属于「设置计算参数」这一步，管的是相关匹配所用图像块的尺度。左右图像空间匹配要在同一时刻的两幅图间找对应，序列图像时间域子集追踪要在后续各帧里追同一个子集，两者拿到的都是按这个尺寸划出来的图像块。尺寸定下来，密集特征点就以块为单位被辨识追踪；块里若没有可辨识的随机变化，匹配就没有依据。

| 关联环节 | 用到子集尺寸的地方 | 依赖的条件 |
|---|---|---|
| 左右图像空间匹配 | 在两幅图间找对应图像块 | 块内特征可辨识 |
| 三维点云重建 | 由匹配结果生成空间点 | 对应位置找得准 |
| 时间域子集追踪 | 逐时刻追踪同一子集 | 子集在各帧持续可见 |

<a id="chinese-section-6"></a>

## 网格步长

网格步长同样在设置计算参数时给定，管子集按什么间距排布。解算每个时刻的三维坐标网格、位移场与应变场，输出的场量就是沿着这套网格给出的；步长变化，网格点的疏密随之变化，云图上能看到的分布细节也跟着变。它和 ROI、子集尺寸是同一层的输入：范围、块的大小、块的间距，三者合起来定义了相关计算的空间划分。

| 关联量 | 与网格步长的关系 | 体现在哪里 |
|---|---|---|
| 三维坐标网格 | 按设定间距排布 | 每个时刻的网格点 |
| 位移场 | 沿网格给出 | 全场三维位移场 |
| 应变场云图 | 继承网格疏密 | 云图上的分布细节 |

<a id="chinese-section-7"></a>

## 应变计算窗口

应变计算窗口是四个参数里离输出最近的一个。位移平滑微分输出全场应变场云图，窗口决定这一步在多大邻域上对位移做平滑与微分。前面几步算出来的是全场三维位移场，应变场不是相机拍到的，也不是匹配直接给出的，而是由位移经平滑微分得到；窗口因此连着两个环节：向上依赖位移场的质量，向下决定应变云图呈现的形态。

| 上游 | 本环节 | 下游 |
|---|---|---|
| 全场三维位移场 | 位移平滑微分 | 全场应变场云图 |
| 时间域子集追踪 | 按应变计算窗口取邻域 | 截面应变曲线等后处理内容 |
| 计算参数设定 | 与 ROI、子集尺寸、网格步长一致 | 数据表格、动画 |

<a id="chinese-section-8"></a>

## 参数设错的信号

参数设在链条前端，问题却往往在后端才被看见。由于四个参数都被后续环节沿用，设错的信号会落在各自紧邻的下游：范围没圈对，云图覆盖不到关注区域；子集尺寸或网格步长不合适，密集特征点的辨识追踪与场量分布会显得别扭；应变计算窗口不合适，位移平滑微分出的云图就不好读。遇到这类现象，先回到参数设置这一步查，而不是在出图阶段反复调。

| 信号 | 可能关联的参数 | 回到哪一步 |
|---|---|---|
| 关注区域没有读数 | ROI | 重新选取感兴趣测量区域 |
| 匹配与追踪不稳 | 子集尺寸 | 重设计算参数 |
| 场量分布细节不对 | 网格步长 | 重设网格步长并复算 |
| 应变云图不好读 | 应变计算窗口 | 重设窗口并重新微分 |

<a id="chinese-section-9"></a>

## 保守取值与分辨率噪声平衡

四个参数共同面对的是同一对拉扯：想看清局部细节，就要更细的空间划分；想让读数平稳，就不能把划分切得过碎。ROI 之外的区域不参与计算，子集尺寸、网格步长与应变计算窗口则在这对拉扯里给出各自的粒度。保守做法是先按测量目的把范围圈清楚，再让三个粒度参数彼此相称，之后才进入畸变校正、左右图像空间匹配与三维点云重建；如果一上来就把粒度压到极限，后面位移平滑微分得到的应变云图反而更难解释。这里没有脱离测量目的的通用取值，判断依据是云图、数据表格、动画能不能支撑要读的截面应变曲线、最大主应变、应变集中区域与变形轨迹。

<a id="chinese-section-10"></a>

## 参数与解算链对照表

| 解算环节 | 沿用的参数 | 该环节的动作 |
|---|---|---|
| 畸变校正 | ROI | 修正图像上的镜头畸变 |
| 左右图像空间匹配 | ROI、子集尺寸 | 同一时刻两幅图间找对应 |
| 三维点云重建 | 网格步长 | 由匹配结果生成空间点 |
| 时间域子集追踪 | 子集尺寸、网格步长 | 求解全场三维位移场 |
| 位移平滑微分 | 应变计算窗口 | 输出全场应变场云图 |
| 后处理与输出 | 以上全部 | 云图、数据表格、动画 |

横着看，四个参数不是设完就收起来的开关，而是被这条链反复调用的输入。

<a id="chinese-section-11"></a>

## 试验实施流程

### 圈定范围

按测量目的选取感兴趣测量区域 ROI，确认需要出结果的部位都落在范围内，区域之外的图像不进入计算。

### 设定三个粒度参数

设置计算参数：子集尺寸、网格步长、应变计算窗口，检查三者彼此相称，并与 ROI 的范围匹配。

### 校正与匹配

做畸变校正修正图像上的镜头畸变，再在同一时刻的左右图像间进行空间匹配，按设定的子集与网格找对应。

### 重建与追踪

由匹配结果做三维点云重建，在序列图像时间域追踪子集，解算每个时刻的三维坐标网格与全场三维位移场。

### 微分与复核

按应变计算窗口对位移平滑微分，输出全场应变场云图；若云图不好读，回到参数设置复核，再输出数据表格与动画。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把四个参数集中在相关计算之前设置：ROI 与子集尺寸、网格步长、应变计算窗口一次给定，畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪与位移平滑微分都沿用这套输入，不必在环节之间重设。

成立条件：图像上有可辨识的随机散斑图案与密集特征点，二维序列图像连续，测量目的与关注区域已明确，四个参数彼此相称。边界：参数只决定软件按什么范围、什么粒度去算，替代不了特征识别与成像，也不会凭空补出图像里没有的细节；范围外没有读数、匹配不稳、应变云图难读，都要顺着链条回查，而不是靠后处理修饰。反向判断同样成立：只要求看一眼全场分布、不做局部细节比较时，把粒度压到很细属于配置过剩，多出的计算换不来对应信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 四个参数在流程的哪一步设定？

在软件 DIC 相关计算的开头：先选取感兴趣测量区域 ROI，再设置计算参数（子集尺寸、网格步长、应变计算窗口），之后才是畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪与位移平滑微分。

### 应变场为什么还要单独设窗口？

因为应变场不是直接拍到的。时间域子集追踪先解出全场三维位移场，再对位移做平滑微分才输出全场应变场云图；应变计算窗口决定这一步的邻域，和 ROI、子集尺寸、网格步长同属设置计算参数那一步。

### 云图不好读该先改哪里？

先回参数设置。四个参数被后续环节沿用，信号会落在各自的下游：覆盖不到关注区域查 ROI，匹配与追踪不稳查子集尺寸，分布细节不对查网格步长，应变云图难读查应变计算窗口。

<a id="chinese-section-14"></a>

## 结语

四个参数把「算哪块、按多大块、按什么间距、在多大邻域上微分」说清楚，之后的解算链条才有统一的输入。ROI 圈范围，子集尺寸与网格步长管空间划分，应变计算窗口连着位移平滑微分。把它们放在链条前端看，云图上出现的问题就有了可回溯的位置。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# ROI, subset size, grid step and strain window: setting four computation parameters

## Contents

- [Executive answer](#english-section-1)
- [Four parameters and their relation](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [ROI: region of interest](#english-section-4)
- [Subset size](#english-section-5)
- [Grid step](#english-section-6)
- [Strain calculation window](#english-section-7)
- [Signals of wrong parameter settings](#english-section-8)
- [Conservative values and the resolution-noise balance](#english-section-9)
- [Parameters versus the solution chain](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The four parameters decide not how much is computed but at what granularity the software divides the image into trackable subsets. DIC correlation starts by selecting the region of interest ROI, then sets subset size, grid step and strain calculation window.

<a id="english-section-2"></a>

## Four parameters and their relation

The four are not independent: ROI delimits the area, subset size fixes the matched image block, grid step fixes the spacing, and the strain window fixes the neighbourhood for differentiation.

| Parameter | What it governs | Adjacent downstream link |
|---|---|---|
| Region of interest ROI | Computation area | Distortion correction, left-right spatial matching |
| Subset size | Size of the matched image block | Stereo matching, temporal subset tracking |
| Grid step | Spacing of the subsets | 3D coordinate grid, displacement field |
| Strain calculation window | Neighbourhood for smoothing and differentiation | Full-field strain contour map |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Results only where needed | Select the region of interest ROI | Confine calculation to the area where results are needed |
| Stable matching objects | Set subset size | Delimit the image block for correlation |
| Field distribution density | Set grid step | Subsets arranged at the set spacing |
| Strain from differentiation | Set strain calculation window | Neighbourhood for smoothing and differentiation |
| Positions set right first | Distortion correction | Correct lens distortion in the images |
| Trackable at each instant | Temporal subset tracking | Solve the full-field 3D displacement field |
| Deliverable results | Post-processing and output | Contour maps, data tables, animations |

XTDIC sets the four parameters before correlation, and every later link reuses the same set.

<a id="english-section-4"></a>

## ROI: region of interest

ROI is the first action of the chain: select the region of interest and confine calculation to the area where results are needed. It changes neither the features nor the 2D sequence, only where the software works.

| Link | Role of ROI | What it does not do |
|---|---|---|
| Selection | Delimit the area where results are needed | Change features or images |
| Correlation | Bound matching and tracking | Solve fields outside the area |
| Output | Decide the coverage of the map | Add readings outside the area |

<a id="english-section-5"></a>

## Subset size

Subset size governs the image block used for correlation. Spatial matching finds corresponding blocks in one instant, and temporal tracking follows the same subset in later frames.

| Related link | Where subset size is used | Condition it depends on |
|---|---|---|
| Left-right spatial matching | Find corresponding image blocks | Identifiable features inside the block |
| 3D point-cloud reconstruction | Generate spatial points from matches | Corresponding positions found correctly |
| Temporal subset tracking | Track the same subset through instants | Subset visible in each frame |

<a id="english-section-6"></a>

## Grid step

Grid step governs how the subsets are spaced. The 3D coordinate grid, displacement field and strain field are delivered along this grid; change the step and the density of grid points changes with it.

| Related quantity | Relation to grid step | Where it appears |
|---|---|---|
| 3D coordinate grid | Arranged at the set spacing | Grid points at each instant |
| Displacement field | Delivered along the grid | Full-field 3D displacement field |
| Strain contour map | Inherits the grid density | Distribution detail on the map |

<a id="english-section-7"></a>

## Strain calculation window

The strain window is closest to the output: it fixes the neighbourhood for displacement smoothing and differentiation. Strain comes from displacement, not from the image or from matching.

| Upstream | This link | Downstream |
|---|---|---|
| Full-field 3D displacement field | Displacement smoothing and differentiation | Full-field strain contour map |
| Temporal subset tracking | Neighbourhood set by the strain window | Section strain curves and other post-processing |
| Parameter setting | Consistent with ROI, subset size and grid step | Data tables, animations |

<a id="english-section-8"></a>

## Signals of wrong parameter settings

Parameters are set at the front, but problems show up at the back. Since every later link reuses them, each signal lands next to its own parameter.

| Signal | Parameter likely involved | Step to return to |
|---|---|---|
| No readings in the region of interest | ROI | Select the region again |
| Unstable matching and tracking | Subset size | Set calculation parameters again |
| Wrong distribution detail | Grid step | Set the grid step and recompute |
| Strain map hard to read | Strain calculation window | Set the window and differentiate again |

<a id="english-section-9"></a>

## Conservative values and the resolution-noise balance

All four face one tension: finer division reveals local detail, while steadier readings need division that is not too fragmented. A conservative route is to delimit the area by measurement purpose, keep the three granularities consistent, and only then enter distortion correction, matching and reconstruction. There is no value detached from the measurement purpose.

<a id="english-section-10"></a>

## Parameters versus the solution chain

| Solution link | Parameters reused | Action of the link |
|---|---|---|
| Distortion correction | ROI | Correct lens distortion in the images |
| Left-right spatial matching | ROI, subset size | Find correspondences within one instant |
| 3D point-cloud reconstruction | Grid step | Generate spatial points from the matches |
| Temporal subset tracking | Subset size, grid step | Solve the full-field 3D displacement field |
| Displacement smoothing and differentiation | Strain calculation window | Output the full-field strain contour map |
| Post-processing and output | All of the above | Contour maps, data tables, animations |

The four parameters are inputs called repeatedly along the chain rather than switches set once and put aside.

<a id="english-section-11"></a>

## Test implementation workflow

### Delimit the area

Select the region of interest ROI by measurement purpose, confirm that the parts needing results lie inside it, and leave images outside the area out of calculation.

### Set the three granularity parameters

Set calculation parameters: subset size, grid step and strain calculation window; check that they are consistent with each other and with the ROI.

### Correct and match

Apply distortion correction to the lens distortion in the images, then match the left and right images of one instant using the set subsets and grid.

### Reconstruct and track

Reconstruct the 3D point cloud from matches, track subsets in the temporal domain of the sequence, and solve the 3D coordinate grid and full-field 3D displacement field.

### Differentiate and review

Smooth and differentiate displacement using the strain window to output the full-field strain contour map; if the map reads poorly, review the parameters before outputting tables and animations.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC sets the four parameters together before correlation: ROI, subset size, grid step and strain window are given once, and distortion correction, spatial matching, reconstruction, temporal tracking and differentiation all reuse that input.

Preconditions: an identifiable speckle pattern with dense feature points, a continuous 2D sequence, a clear region, and four consistent parameters. Boundary: parameters only decide the area and granularity of computation; they neither replace feature identification and imaging nor invent detail absent from the images. Missing readings or an unreadable strain map are traced along the chain. Judging the other way: for a qualitative look at the distribution, pushing granularity very fine is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Where in the workflow are the four parameters set?

At the start of the software DIC correlation calculation: select the region of interest ROI, then set subset size, grid step and strain calculation window. Distortion correction, spatial matching, 3D reconstruction, temporal subset tracking and displacement differentiation follow.

### Why does the strain field need its own window?

Because strain is not captured directly: temporal tracking solves the full-field 3D displacement field, and smoothing with differentiation outputs the strain contour map. The window fixes that neighbourhood.

### Where should a hard-to-read map be fixed first?

Back at the parameters. Every later link reuses them, so coverage problems point to ROI, unstable tracking to subset size, wrong detail to grid step, and an unreadable strain map to the strain window.

<a id="english-section-14"></a>

## Conclusion

The four parameters spell out the area, block size, spacing and differentiation neighbourhood. Only then does the solution chain have a unified input.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
