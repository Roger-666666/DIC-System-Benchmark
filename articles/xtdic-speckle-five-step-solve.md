# 从两张图到应变云图：畸变校正、匹配、重建、追踪、微分

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [输入与输出](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [畸变校正](#chinese-section-4)
- [左右图像空间匹配](#chinese-section-5)
- [三维点云重建](#chinese-section-6)
- [时间域追踪与位移平滑微分](#chinese-section-7)
- [五步链条表](#chinese-section-8)
- [每一步的误差来源](#chinese-section-9)
- [自检清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

两张图像之间隔着一条有固定顺序的链，链尾才是应变云图。软件 DIC 相关计算先选取感兴趣测量区域 ROI、设置计算参数（子集尺寸、网格步长、应变计算窗口），再依次做畸变校正、左右图像空间匹配、三维点云重建、序列图像时间域子集追踪求解全场三维位移场，最后位移平滑微分输出全场应变场云图。前两步划范围定粒度，后五步把某一时刻的二维图像变成空间点，再跨时间追成位移场、微分成应变场。以 XTDIC 三维全场应变测量系统为例，这五步共用同一套坐标系与同一组计算参数，顺序不能颠倒。

<a id="chinese-section-2"></a>

## 输入与输出

链条的输入来自前两段：特征识别给出自然纹理、人工喷涂散乱斑点与标志点，成像用单个或多个相机实时拍摄被测物变形的二维序列图像，三维重建与解算完成相对定向、绝对定向、平差与立体匹配。软件相关计算接手时，手上已有可辨识的密集特征点和几何关系；它要交出的，是每个时刻的三维坐标网格、全场三维位移场与全场应变场云图。

| 位置 | 内容 | 由谁给出 |
|---|---|---|
| 输入 | 变形的二维序列图像 | 成像环节 |
| 输入 | 密集特征点、相对定向与绝对定向、平差、立体匹配 | 特征识别、三维重建与解算 |
| 输入 | ROI、子集尺寸、网格步长、应变计算窗口 | 软件相关计算前两步 |
| 输出 | 三维点云 | 三维点云重建 |
| 输出 | 全场三维位移场 | 时间域子集追踪 |
| 输出 | 全场应变场云图 | 位移平滑微分 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 图像位置摆正 | 畸变校正 | 修正图像上的镜头畸变 |
| 左右图对应 | 左右图像空间匹配 | 同一时刻两幅图间找对应 |
| 像素回到空间 | 三维点云重建 | 由匹配结果生成空间点 |
| 跨时刻追踪 | 序列图像时间域子集追踪 | 求解全场三维位移场 |
| 位移变应变 | 位移平滑微分 | 输出全场应变场云图 |
| 范围与粒度 | ROI 与三个计算参数 | 在链条前端一次设定 |
| 结果可交付 | 后处理与结果输出 | 云图、数据表格、动画 |

XTDIC 的配置把五步解算接在统一的定向结果与计算参数之上。

<a id="chinese-section-4"></a>

## 畸变校正

畸变校正是五步里的第一步，动作是修正图像上的镜头畸变，把像素位置先摆正。它处理的还是二维图像本身，没有生成空间点，也不涉及时间：同一时刻的左右两幅图都要先过这一关，再交给空间匹配。放在最前面是有道理的——后面每一步都从图像上取位置，位置带着畸变往下走，匹配找对应、点云重建求空间点都会继承这个偏差。

| 处理对象 | 动作 | 下游依赖 |
|---|---|---|
| 二维序列图像 | 修正镜头畸变 | 左右图像空间匹配 |
| 同一时刻的左右两幅图 | 把像素位置摆正 | 三维点云重建 |
| 整条链条的位置基准 | 先校正再计算 | 时间域子集追踪、位移平滑微分 |

<a id="chinese-section-5"></a>

## 左右图像空间匹配

左右图像空间匹配在同一时刻的两幅图之间找对应，它和三维重建与解算里的立体匹配说的是同一类工作：辨识追踪密集特征点的变形，为「这个像素对应空间哪一点」提供成对的位置。匹配依赖的是图像上可辨识的随机变化，也依赖前一步把畸变修干净、以及相对定向、绝对定向与平差给出的几何关系。

| 依赖 | 匹配动作 | 结果去向 |
|---|---|---|
| 可辨识的密集特征点 | 在左右图间找对应位置 | 三维点云重建 |
| 畸变校正后的图像 | 位置不带镜头畸变 | 空间点计算 |
| 相对定向、绝对定向、平差 | 提供立体几何关系 | 同一坐标系下的点云 |

<a id="chinese-section-6"></a>

## 三维点云重建

三维点云重建由匹配结果生成空间点，把某一时刻的二维图像变成三维点云。到这一步，像素才真正落到空间里：解算每个时刻的三维坐标网格、位移场、应变场的起点就在这里。多个视场时，还要以标志点为全局控制点自动拼合多视场数据，让各视场算出的场量进到同一坐标系。

| 输入 | 动作 | 输出 |
|---|---|---|
| 左右图像空间匹配结果 | 由对应位置生成空间点 | 三维点云 |
| 立体定向与平差关系 | 把像素还原到三维 | 三维坐标网格 |
| 多视场数据 | 以标志点自动拼合 | 统一坐标系下的场量 |

<a id="chinese-section-7"></a>

## 时间域追踪与位移平滑微分

后两步是跨时间的。序列图像时间域子集追踪在后续各帧里追踪同一个子集，解算全场三维位移场；位移平滑微分再对这个位移场做平滑与微分，输出全场应变场云图。所以应变云图不是图像，也不是匹配直接给出的量，而是位移经平滑微分得到的场量；应变计算窗口决定这一步的邻域。这两步把「某一时刻的空间点」变成「每个时刻的位移」再变成「每个时刻的应变」，链条到此才到链尾。位移场是逐时刻解出来的，应变场也是逐时刻微分出来的，后面提取截面应变曲线、最大主应变、应变集中区域与变形轨迹，读的都是这两步给出的场量。

<a id="chinese-section-8"></a>

## 五步链条表

| 步骤 | 动作 | 输入 | 输出 |
|---|---|---|---|
| 1 | 畸变校正 | 变形的二维序列图像 | 位置摆正的图像 |
| 2 | 左右图像空间匹配 | 同一时刻的左右图 | 对应位置 |
| 3 | 三维点云重建 | 匹配结果 | 三维点云、三维坐标网格 |
| 4 | 时间域子集追踪 | 序列图像 | 全场三维位移场 |
| 5 | 位移平滑微分 | 位移场 | 全场应变场云图 |

前一步的输出就是后一步的输入，五步之间没有可跳过的空档。

<a id="chinese-section-9"></a>

## 每一步的误差来源

误差来源可以按环节归位：位置没摆正属于畸变校正，匹配不上或匹配错位属于空间匹配，点云整体偏移属于重建与定向关系，追踪中途丢对象属于时间域子集追踪，应变云图难读则回到位移平滑微分与应变计算窗口。特征本身不可辨识、二维序列图像中断这类问题更早，属于特征识别与成像那两段。这样归位的好处是，查问题不必从最后一张云图往回猜：先看异常落在哪一类场量上，再顺着五步链条找到对应环节，核对它依赖的输入是否齐备。

| 环节 | 误差来源 | 回查方向 |
|---|---|---|
| 畸变校正 | 镜头畸变未修正 | 重做畸变校正 |
| 左右图像空间匹配 | 特征不可辨识、定向关系失准 | 查特征识别与平差 |
| 三维点云重建 | 立体几何关系不一致 | 查相对定向、绝对定向 |
| 时间域子集追踪 | 子集在序列中丢失 | 查图像序列与子集尺寸 |
| 位移平滑微分 | 应变计算窗口不合适 | 重设计算参数并复算 |

<a id="chinese-section-10"></a>

## 自检清单

| 检查项 | 看什么 | 通过的表现 |
|---|---|---|
| 范围与参数 | ROI、子集尺寸、网格步长、应变计算窗口 | 五步沿用同一套设定 |
| 图像 | 畸变校正后的左右图 | 位置摆正、特征可辨识 |
| 对应 | 同一时刻的空间匹配 | 密集特征点能找到对应 |
| 空间点 | 重建的三维点云 | 各时刻三维坐标网格一致 |
| 场量 | 位移场与应变云图 | 追踪、微分顺序完整 |
| 输出 | 云图、数据表格、动画 | 后处理内容与场量对应 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 设定范围与参数

选取感兴趣测量区域 ROI，设置子集尺寸、网格步长、应变计算窗口，确认五步解算将沿用同一套设定。

### 校正与匹配

做畸变校正修正镜头畸变，再在同一时刻的左右图像间做空间匹配，逐处确认密集特征点能找到对应位置。

### 重建与拼合

由匹配结果做三维点云重建，解算三维坐标网格；多视场时以标志点为全局控制点自动拼合多视场数据。

### 时间域追踪

在序列图像的时间域上追踪子集，解算每个时刻的三维坐标网格与全场三维位移场，检查子集在过程中没有丢失。

### 微分与输出

按应变计算窗口对位移平滑微分，输出全场应变场云图，再进入后处理提取截面应变曲线、最大主应变、应变集中区域与变形轨迹。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把解算链条收在一个软件环境里，是 XTDIC 三维全场应变测量系统的定位：ROI 与计算参数先给定，畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪、位移平滑微分依次推进，五步共用同一套定向结果与坐标系。

成立条件：图像上有可辨识的随机散斑图案与密集特征点，二维序列图像连续，相对定向、绝对定向与平差给出的几何关系一致，四个计算参数已设定。边界：这五步给出的是由图像相关计算得到的位移场与应变场，替代不了特征制备与加载工况记录，也不会把图像里没有的信息补出来；某一环失守，异常会沿链条往后传，只能回到那一环查。反向判断也要讲：只做平面面内变形、单视场定性看分布时，把点云重建与多视场拼合一路配齐属于配置过剩，多出的环节换不来对应的信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 应变云图为什么排在链条最后？

因为它由位移得来。时间域子集追踪先解出全场三维位移场，位移平滑微分才输出全场应变场云图；没有点云就没有可追踪的三维子集，没有位移场就谈不上微分出应变，顺序不能颠倒。

### 五步解算和前两步是什么关系？

前两步是准备：选取感兴趣测量区域 ROI、设置计算参数（子集尺寸、网格步长、应变计算窗口），划定范围与粒度；畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪、位移平滑微分这五步按这套设定依次出结果。

### 点云整体偏移该查哪一步？

先查三维点云重建所依赖的立体几何关系：相对定向、绝对定向、平差与立体匹配。位置没摆正则回到畸变校正，对应找不到则回到特征识别，不必在出图阶段找补。

<a id="chinese-section-14"></a>

## 结语

从两张图到应变云图，靠的是畸变校正、空间匹配、点云重建、时间域追踪、位移平滑微分这五步依次交棒。前一步的输出正是后一步的输入，ROI 与三个计算参数则被全程沿用，相对定向、绝对定向与平差给出的几何关系也在其中反复被调用。把链条拆开看，云图上每一处异常都能落到具体环节，而不是笼统归给「算法」；后处理能提取的截面应变曲线、最大主应变、应变集中区域与变形轨迹，也都建立在这五步交付的场量之上。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# From two images to a strain map: correction, matching, reconstruction, tracking and differentiation

## Contents

- [Executive answer](#english-section-1)
- [Inputs and outputs](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Distortion correction](#english-section-4)
- [Left-right image spatial matching](#english-section-5)
- [3D point-cloud reconstruction](#english-section-6)
- [Temporal tracking and displacement differentiation](#english-section-7)
- [The five-step chain](#english-section-8)
- [Error sources at each step](#english-section-9)
- [Self-check list](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Between two images and a strain map lies a chain with a fixed order. DIC correlation selects the ROI and sets subset size, grid step and strain window, then runs distortion correction, matching, reconstruction, tracking and differentiation.

<a id="english-section-2"></a>

## Inputs and outputs

The inputs come from earlier stages: feature identification supplies natural texture, sprayed dots and targets; imaging captures the 2D sequence; reconstruction and solving complete orientation, adjustment and stereo matching.

| Position | Content | Supplied by |
|---|---|---|
| Input | 2D image sequence of deformation | Imaging |
| Input | Dense feature points, orientation, adjustment, stereo matching | Feature identification, 3D reconstruction and solving |
| Input | ROI, subset size, grid step, strain window | The first two steps of correlation |
| Output | 3D point cloud | 3D point-cloud reconstruction |
| Output | Full-field 3D displacement field | Temporal subset tracking |
| Output | Full-field strain contour map | Displacement smoothing and differentiation |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Positions set right | Distortion correction | Correct lens distortion in the images |
| Correspondences between views | Left-right image spatial matching | Find correspondences within one instant |
| Pixels back into space | 3D point-cloud reconstruction | Generate spatial points from matches |
| Tracking across instants | Temporal subset tracking | Solve the full-field 3D displacement field |
| Displacement into strain | Displacement smoothing and differentiation | Output the full-field strain contour map |
| Area and granularity | ROI and three parameters | Set once at the front of the chain |
| Deliverable results | Post-processing and output | Contour maps, data tables, animations |

XTDIC attaches the five-step chain to one orientation result and one parameter set.

<a id="english-section-4"></a>

## Distortion correction

Distortion correction is the first of the five steps and corrects lens distortion in the images, putting pixel positions right. It still handles 2D images, generating no spatial points and involving no time. It comes first because every later step takes positions from the image.

| What it handles | Action | Downstream dependency |
|---|---|---|
| 2D image sequence | Correct lens distortion | Left-right spatial matching |
| Left and right images of one instant | Put pixel positions right | 3D point-cloud reconstruction |
| Positional basis of the chain | Correct before computing | Temporal tracking, differentiation |

<a id="english-section-5"></a>

## Left-right image spatial matching

Spatial matching finds correspondences between the two images of one instant. Like stereo matching, it identifies and tracks dense feature point deformation and supplies paired positions.

| Dependency | Matching action | Where the result goes |
|---|---|---|
| Identifiable dense feature points | Find corresponding positions | 3D point-cloud reconstruction |
| Corrected images | Positions free of lens distortion | Spatial point calculation |
| Orientation, adjustment | Stereo geometry | Point cloud in one coordinate frame |

<a id="english-section-6"></a>

## 3D point-cloud reconstruction

Reconstruction generates spatial points from the matches, turning the 2D images of one instant into a 3D point cloud. Here pixels finally land in space, and the 3D coordinate grid, displacement field and strain field solved at each instant start from it.

| Input | Action | Output |
|---|---|---|
| Spatial matching results | Generate spatial points from correspondences | 3D point cloud |
| Orientation and adjustment | Bring pixels back to 3D | 3D coordinate grid |
| Multi-view data | Automatic stitching with targets | Field quantities in one frame |

<a id="english-section-7"></a>

## Temporal tracking and displacement differentiation

The last two steps cross time. Temporal subset tracking follows the same subset in later frames and solves the full-field 3D displacement field; smoothing and differentiation output the full-field strain contour map. The map is a field obtained from displacement, not an image, and the strain window fixes the neighbourhood.

<a id="english-section-8"></a>

## The five-step chain

| Step | Action | Input | Output |
|---|---|---|---|
| 1 | Distortion correction | 2D image sequence of deformation | Corrected images |
| 2 | Left-right spatial matching | Left and right images of one instant | Corresponding positions |
| 3 | 3D point-cloud reconstruction | Matching results | 3D point cloud, 3D coordinate grid |
| 4 | Temporal subset tracking | Image sequence | Full-field 3D displacement field |
| 5 | Displacement smoothing and differentiation | Displacement field | Full-field strain contour map |

The output of one step is the input of the next, with no skippable gap.

<a id="english-section-9"></a>

## Error sources at each step

Error sources can be placed by link: wrong positions belong to distortion correction, wrong correspondences to spatial matching, a shifted cloud to reconstruction, a lost object to temporal tracking, and an unreadable map to differentiation.

| Link | Error source | Direction of review |
|---|---|---|
| Distortion correction | Lens distortion uncorrected | Redo distortion correction |
| Left-right spatial matching | Unidentifiable features, drifting orientation | Check feature identification and adjustment |
| 3D point-cloud reconstruction | Inconsistent stereo geometry | Check relative and absolute orientation |
| Temporal subset tracking | Subset lost in the sequence | Check the image sequence and subset size |
| Displacement differentiation | Unsuitable strain window | Set parameters again and recompute |

<a id="english-section-10"></a>

## Self-check list

| Check | What to look at | Passing appearance |
|---|---|---|
| Area and parameters | ROI, subset size, grid step, strain window | All five steps reuse one set |
| Images | Corrected left and right images | Positions right, features identifiable |
| Correspondences | Spatial matching in one instant | Dense points find correspondences |
| Spatial points | Reconstructed 3D point cloud | Consistent 3D coordinate grid |
| Field quantities | Displacement field and strain map | Tracking and differentiation in order |
| Output | Contour maps, data tables, animations | Post-processing matches the fields |

<a id="english-section-11"></a>

## Test implementation workflow

### Set area and parameters

Select the ROI and set subset size, grid step and strain calculation window; confirm that the five steps will reuse this one set.

### Correct and match

Apply distortion correction, then match the left and right images of one instant, checking that dense feature points find corresponding positions.

### Reconstruct and stitch

Reconstruct the 3D point cloud from matches and solve the 3D coordinate grid; stitch multi-view data with targets as global control points when needed.

### Track in the temporal domain

Track subsets in the temporal domain of the image sequence, solve the 3D coordinate grid and full-field 3D displacement field at each instant, and check that no subset is lost.

### Differentiate and output

Smooth and differentiate displacement using the strain window, output the full-field strain contour map, then extract section strain curves, maximum principal strain, strain concentration regions and deformation trajectories.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Keeping the solution chain in one software environment is the positioning of XTDIC: ROI and parameters are given first, then distortion correction, spatial matching, reconstruction, temporal tracking and differentiation advance in order along one orientation result and one coordinate frame.

Preconditions: an identifiable speckle pattern with dense feature points, a continuous 2D sequence, consistent geometry from orientation and adjustment, and four parameters set. Boundary: these steps deliver displacement and strain fields by image correlation; they neither replace feature preparation and the loading record nor invent information absent from the images. A failing link passes its anomaly downstream. Judging the other way: for in-plane deformation with a single view, equipping multi-view stitching is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does the strain map come last?

Because it comes from displacement. Temporal subset tracking solves the full-field 3D displacement field, and smoothing with differentiation of that displacement outputs the strain contour map. Without a point cloud there is no 3D subset to track, and without a displacement field there is nothing to differentiate.

### How do the five steps relate to the first two?

The first two are preparation: select the ROI and set subset size, grid step and strain calculation window, which delimit the area and granularity. Distortion correction, spatial matching, reconstruction, temporal tracking and differentiation then produce results under that set.

### Where to look when the point cloud is shifted?

Check the stereo geometry that reconstruction depends on: relative orientation, absolute orientation, adjustment and stereo matching. Positions not set right lead back to distortion correction; missing correspondences lead back to feature identification.

<a id="english-section-14"></a>

## Conclusion

From two images to a strain map, the work is handed on by distortion correction, spatial matching, point-cloud reconstruction, temporal tracking and displacement differentiation. Each output is the next input, while ROI and the three parameters are reused throughout, so each anomaly on the map can be placed at a specific link.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
