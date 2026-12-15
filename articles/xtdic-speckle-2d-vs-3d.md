# 2D-DIC 与 3D-DIC：什么时候平面测量就够

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两条路线的定义](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [两条路线的差别表](#chinese-section-4)
- [2D-DIC 的适用场景](#chinese-section-5)
- [3D-DIC 的适用场景](#chinese-section-6)
- [什么时候 2D 就够](#chinese-section-7)
- [曲面与离面位移的坑](#chinese-section-8)
- [切换条件](#chinese-section-9)
- [选择表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

选 2D 还是 3D，先看被测表面是不是真的待在一个平面里。数字图像相关法是非接触、全场的光学变形测量技术，靠追踪物体表面随机散斑图案在变形前后的图像变化，求解全场位移与应变场；它分 2D-DIC 与 3D-DIC 两条路线，前者面向平面面内变形，后者依托双目或多目立体视觉处理三维曲面全场变形，是工程主流。两者共用特征识别、成像与相关计算的思想，差别集中在图像到物理坐标要不要做立体定向。以 XTDIC 三维全场应变测量系统为例，配置判断的顺序是：看表面形状、看有没有离面位移、看视场数量，再决定要不要上立体视觉。

<a id="chinese-section-2"></a>

## 两条路线的定义

2D-DIC 处理平面面内变形，观察对象近似平面，链条里不需要把二维像素还原成三维坐标网格；单个相机记录变形的二维序列图像即可支撑面内读数。3D-DIC 借助双目或多目立体视觉，处理三维曲面上的全场变形：成像仍是二维序列图像，但三维重建与解算多出相对定向、绝对定向、平差与立体匹配，软件相关计算里也有明确的左右图像空间匹配与三维点云重建。

| 路线 | 定义 | 多出来的环节 |
|---|---|---|
| 2D-DIC | 平面面内变形 | 不需要立体定向与点云重建 |
| 3D-DIC | 双目或多目立体视觉，三维曲面全场变形 | 相对定向、绝对定向、平差、立体匹配 |
| 共同部分 | 追踪随机散斑图案的图像变化 | 特征识别、成像、位移平滑微分 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 平面面内变形 | 2D-DIC | 单相机观察平面面内变化 |
| 三维曲面全场变形 | 3D-DIC 立体视觉 | 双目或多目成像 |
| 图像回到空间 | 三维重建与解算 | 相对定向、绝对定向、平差、立体匹配 |
| 各时刻场量 | 三维坐标网格、位移场、应变场 | 每个时刻依次解算 |
| 多视场统一 | 标志点全局控制 | 自动拼合多视场数据 |
| 变形过程记录 | 低速或高速、单个或多个相机 | 实时拍摄二维序列图像 |
| 结果可交付 | 后处理与结果输出 | 云图、数据表格、动画 |

XTDIC 的配置落在立体视觉那一侧：需要曲面与三维场量时，定向、匹配、重建这些环节才进入流程。

<a id="chinese-section-4"></a>

## 两条路线的差别表

| 比较项 | 2D-DIC | 3D-DIC |
|---|---|---|
| 变形对象 | 平面面内变形 | 三维曲面全场变形 |
| 视觉配置 | 单个相机 | 双目或多目立体视觉 |
| 定向需求 | 不需求立体定向 | 相对定向、绝对定向、平差 |
| 匹配与重建 | 不作左右图像空间匹配 | 左右图像空间匹配、三维点云重建 |
| 解算结果 | 面内读数 | 各时刻三维坐标网格、位移场、应变场 |
| 工程位置 | 适用于平面条件 | 工程主流 |

<a id="chinese-section-5"></a>

## 2D-DIC 的适用场景

判断 2D 够不够，看的是三个条件能否同时成立：被测对象近似平面、只关心面内变形、加载过程中不出现离面位移。成立时，特征识别给出的密集特征点在二维序列图像里被辨识追踪，相关计算直接给面内读数，不必引入双目立体视觉，也不必做相对定向、绝对定向、平差与立体匹配。配置短，需要维护的几何关系也少。

| 条件 | 为什么支撑 2D | 不成立时的走向 |
|---|---|---|
| 对象近似平面 | 像素与平面位置直接对应 | 转向立体视觉 |
| 只关心面内变形 | 不需求三维坐标网格 | 需要解算各时刻场量 |
| 无离面位移 | 面内读数不被混入其他成分 | 需立体定向还原空间位置 |

<a id="chinese-section-6"></a>

## 3D-DIC 的适用场景

3D-DIC 对应三维曲面全场变形，也对应「要每个时刻三维坐标网格、位移场、应变场」这类需求。双目或多目立体视觉提供左右图像，相对定向、绝对定向与平差建立相机之间及相机与坐标系的关系，立体匹配辨识追踪密集特征点的变形；软件相关计算再按畸变校正、左右图像空间匹配、三维点云重建、时间域子集追踪、位移平滑微分的顺序往下走。多个视场时，还要以标志点为全局控制点自动拼合多视场数据。

| 需求 | 3D 侧的动作 | 输出 |
|---|---|---|
| 曲面上全场变形 | 双目或多目成像、立体匹配 | 密集特征点的变形 |
| 像素回到空间 | 定向、平差、三维点云重建 | 三维坐标网格 |
| 逐时刻场量 | 时间域子集追踪、位移平滑微分 | 位移场、应变场云图 |
| 多视场统一 | 标志点全局控制 | 自动拼合多视场数据 |

<a id="chinese-section-7"></a>

## 什么时候 2D 就够

配置判断可以从「多出来的环节有没有输入」入手。相对定向、绝对定向、平差、立体匹配、左右图像空间匹配、三维点云重建，以及标志点自动拼合多视场数据，都是为曲面、三维场量与多视场准备的；观察对象是平面、只读面内变形、又只有一个视场时，这些环节没有对应的输入，加进来也不会产出新的信息，反而让流程多出需要维护的几何关系。反过来，只要其中任一条不成立，链条就需要立体视觉那一层。这也是 3D-DIC 被称作工程主流的原因：真实构件往往同时带曲面与离面位移，还常要把多个视场的数据放到同一坐标系里看。

<a id="chinese-section-8"></a>

## 曲面与离面位移的坑

平面条件下省掉的定向环节，在曲面或出现离面位移时正是关键。若仍按 2D 路线把二维图像直接读成面内量，像素位置里包含的空间变化就无法被还原，面内读数会混进离面成分；后续相关计算、位移平滑微分与云图输出都建立在这个读数上，异常会一路往后传。这类问题不是靠后处理能修的，它出在「图像到物理坐标」这一步的选择上。

| 情形 | 按 2D 处理的结果 | 应补的环节 |
|---|---|---|
| 表面是曲面 | 二维像素无法对应三维位置 | 相对定向、绝对定向、平差 |
| 加载中出现离面位移 | 面内读数混入离面成分 | 立体匹配、三维点云重建 |
| 多视场数据 | 各视场场量不在同一坐标系 | 标志点自动拼合 |

<a id="chinese-section-9"></a>

## 切换条件

从 2D 切到 3D，触发点是三处：变形对象从平面变成三维曲面；关注量从面内变形变成每个时刻的三维坐标网格、位移场与应变场；视场从单个变成多个、需要自动拼合。切换不是换一套相关计算思想，而是把立体视觉那一层接上：相机由单个变成双目或多目，定向、平差、立体匹配、左右图像空间匹配、三维点云重建依次进入流程，后续时间域子集追踪与位移平滑微分照旧。

| 触发点 | 变化 | 流程上多出什么 |
|---|---|---|
| 曲面 | 平面面内变形变三维曲面全场变形 | 定向、平差、立体匹配 |
| 三维场量需求 | 面内读数变各时刻场量 | 三维点云重建、三维坐标网格 |
| 多视场 | 单视场变多个视场 | 标志点自动拼合多视场数据 |

<a id="chinese-section-10"></a>

## 选择表

| 条件 | 选哪条路线 | 判断依据 |
|---|---|---|
| 平面、只关心面内变形 | 2D-DIC | 立体定向没有输入 |
| 三维曲面全场变形 | 3D-DIC | 需求立体视觉与定向 |
| 要各时刻三维坐标网格与位移场 | 3D-DIC | 需求三维点云重建 |
| 多个视场要统一 | 3D-DIC 并布标志点 | 需求全局控制点 |
| 曲面且出现离面位移 | 3D-DIC | 面内读数会混入离面成分 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 判表面与关注量

确认被测对象是近似平面还是三维曲面，明确只关心面内变形，还是要每个时刻的三维坐标网格、位移场与应变场。

### 定视觉配置

按上一步选单个相机还是双目或多目立体视觉；曲面与多视场情形把相对定向、绝对定向、平差与立体匹配纳入流程。

### 特征与采集

取自然纹理或人工喷涂散乱斑点作识别特征，需要拼合时布标志点；用低速或高速相机实时拍摄变形的二维序列图像。

### 匹配重建与追踪

做畸变校正，曲面情形做左右图像空间匹配与三维点云重建；多视场时以标志点自动拼合，再在时间域追踪子集解算位移场。

### 微分与输出

对位移平滑微分输出全场应变场云图，按所选路线核对读数是否覆盖关注区域，再输出云图、数据表格与动画。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在 2D 与 3D 的分工上，XTDIC 三维全场应变测量系统对应的是立体视觉那一侧：双目或多目成像接相对定向、绝对定向、平差与立体匹配，再进入左右图像空间匹配、三维点云重建、时间域子集追踪与位移平滑微分，把曲面上的全场变形整理成各时刻场量。

成立条件：被测对象存在需要立体视觉处理的三维曲面全场变形，成像能连续记录二维序列图像，定向与匹配所需关系已建立，多视场时有标志点作全局控制。边界：立体视觉解决的是像素到三维坐标的还原，替代不了特征识别与加载工况记录，也不会让平面条件下的面内读数变得更丰富；定向关系失准、图像序列中断，异常要回源头查。反向判断同样成立：对象近似平面、只关心面内变形、又是单视场时，配双目立体视觉与多视场拼合属于配置过剩，多出的定向与重建环节换不来对应的信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 2D-DIC 与 3D-DIC 用的是两套方法吗？

不是。两者都是数字图像相关法，都追踪随机散斑图案在变形前后的图像变化。差别在 2D-DIC 面向平面面内变形，3D-DIC 借助双目或多目立体视觉处理三维曲面全场变形，后者多出相对定向、绝对定向、平差、立体匹配与三维点云重建。

### 为什么 3D-DIC 是工程主流？

因为工程中的被测物常带三维曲面，加载中也可能出现离面位移，还常需要把多个视场的数据统一起来。这些情形都要立体视觉那一层，也只有它能给出每个时刻的三维坐标网格、位移场与应变场。

### 曲面却按 2D 做，问题出在哪？

出在图像到物理坐标这一步。二维像素没有还原成三维坐标网格，面内读数会混进离面成分，后面相关计算、位移平滑微分与云图输出都建立在这个读数上，异常会一路往后传。

<a id="chinese-section-14"></a>

## 结语

2D 与 3D 的分界不在算法名称，而在要不要把二维像素还原成三维坐标。平面面内变形用 2D-DIC，三维曲面全场变形交给 3D-DIC 的立体视觉；判断顺序是看表面、看离面位移、看视场数量。把这三个条件摆清楚，配置就不会多配，也不会少一层。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# 2D-DIC and 3D-DIC: when a plane measurement is enough

## Contents

- [Executive answer](#english-section-1)
- [Definitions of the two routes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Differences between the routes](#english-section-4)
- [Where 2D-DIC applies](#english-section-5)
- [Where 3D-DIC applies](#english-section-6)
- [When 2D-DIC is enough](#english-section-7)
- [The trap of curved surfaces and out-of-plane motion](#english-section-8)
- [Switching conditions](#english-section-9)
- [Selection table](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The choice starts with whether the surface lies in one plane. DIC is a non-contact, full-field optical technique tracking a random speckle pattern. 2D-DIC addresses in-plane deformation of a plane; 3D-DIC uses stereo or multi-view vision for curved surfaces and is the engineering mainstream.

<a id="english-section-2"></a>

## Definitions of the two routes

2D-DIC addresses in-plane deformation of a plane and needs no step from 2D pixels to a 3D coordinate grid; a single camera recording the 2D sequence supports the in-plane reading. 3D-DIC relies on stereo or multi-view vision for full-field deformation on curved surfaces.

| Route | Definition | Additional links |
|---|---|---|
| 2D-DIC | In-plane deformation of a plane | No orientation or point-cloud reconstruction |
| 3D-DIC | Stereo or multi-view vision, curved-surface full-field deformation | Relative orientation, absolute orientation, adjustment, stereo matching |
| Shared part | Track the image change of a random speckle pattern | Feature identification, imaging, displacement differentiation |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| In-plane deformation of a plane | 2D-DIC | Single camera observing in-plane change |
| Full-field deformation of a curved surface | 3D-DIC stereo vision | Stereo or multi-view imaging |
| Images back into space | 3D reconstruction and solving | Relative orientation, absolute orientation, adjustment, stereo matching |
| Field quantities at each instant | 3D coordinate grid, displacement field, strain field | Solved at each instant |
| Unified multiple views | Targets as global control points | Automatic stitching of multi-view data |
| Recording the process | Low or high speed, one or more cameras | Capture a 2D sequence in real time |
| Deliverable results | Post-processing and output | Contour maps, data tables, animations |

XTDIC sits on the stereo side: orientation, matching and reconstruction enter the workflow when curved surfaces and 3D fields are needed.

<a id="english-section-4"></a>

## Differences between the routes

| Aspect | 2D-DIC | 3D-DIC |
|---|---|---|
| Deformation object | In-plane deformation of a plane | Full-field deformation of a curved surface |
| Vision setup | Single camera | Stereo or multi-view vision |
| Orientation | No orientation needed | Relative orientation, absolute orientation, adjustment |
| Matching and reconstruction | No left-right spatial matching | Left-right spatial matching, 3D point-cloud reconstruction |
| Solved result | In-plane reading | 3D coordinate grid, displacement field, strain field |
| Position in engineering | Suits planar conditions | Engineering mainstream |

<a id="english-section-5"></a>

## Where 2D-DIC applies

Three conditions have to hold together: the object is close to a plane, only in-plane deformation matters, and no out-of-plane motion appears during loading. Then dense feature points are tracked in the 2D sequence and correlation gives the in-plane reading directly.

| Condition | Why it supports 2D | Where it leads otherwise |
|---|---|---|
| Object close to a plane | Pixels correspond to planar positions | Move to stereo vision |
| Only in-plane deformation | No 3D coordinate grid needed | Solve field quantities at each instant |
| No out-of-plane motion | In-plane reading stays unmixed | Restore spatial positions by orientation |

<a id="english-section-6"></a>

## Where 3D-DIC applies

3D-DIC corresponds to curved-surface deformation and to field quantities at each instant. Stereo or multi-view vision supplies the images; orientation and adjustment establish camera relations; stereo matching tracks dense feature point deformation.

| Need | Action on the 3D side | Output |
|---|---|---|
| Full-field deformation on a curve | Stereo or multi-view imaging, stereo matching | Dense feature point deformation |
| Pixels back into space | Orientation, adjustment, 3D point-cloud reconstruction | 3D coordinate grid |
| Field quantities per instant | Temporal subset tracking, displacement differentiation | Displacement field, strain contour map |
| Unified multiple views | Targets as global control | Automatic stitching of multi-view data |

<a id="english-section-7"></a>

## When 2D-DIC is enough

Ask whether the additional links have any input. Orientation, adjustment, stereo matching, reconstruction and target-based stitching exist for curved surfaces, 3D fields and several views. With a plane, in-plane deformation and one view, they have no input. Real components often bring curves and out-of-plane motion together.

<a id="english-section-8"></a>

## The trap of curved surfaces and out-of-plane motion

The orientation links skipped under planar conditions become essential on a curve. Reading 2D images directly as in-plane quantities leaves the spatial change inside the pixel positions unresolved, so the in-plane reading carries an out-of-plane component. Later correlation, differentiation and map output all build on that reading.

| Situation | Result of treating it as 2D | Links to add |
|---|---|---|
| Curved surface | 2D pixels cannot match 3D positions | Relative and absolute orientation, adjustment |
| Out-of-plane motion during loading | In-plane reading mixed with out-of-plane component | Stereo matching, 3D point-cloud reconstruction |
| Multi-view data | Fields not in one coordinate frame | Automatic stitching with targets |

<a id="english-section-9"></a>

## Switching conditions

Three triggers move a test from 2D to 3D: a curved surface, field quantities at each instant, and several views. Switching connects the stereo layer; temporal tracking and displacement differentiation continue as before.

| Trigger | Change | What the workflow adds |
|---|---|---|
| Curved surface | In-plane deformation to curved-surface full-field deformation | Orientation, adjustment, stereo matching |
| Need for 3D fields | In-plane reading to field quantities | 3D point-cloud reconstruction, 3D coordinate grid |
| Multiple views | Single view to several views | Automatic stitching of multi-view data |

<a id="english-section-10"></a>

## Selection table

| Condition | Route | Basis |
|---|---|---|
| Plane, only in-plane deformation | 2D-DIC | Orientation has no input |
| Full-field deformation of a curved surface | 3D-DIC | Stereo vision and orientation needed |
| 3D coordinate grid and displacement field at each instant | 3D-DIC | 3D point-cloud reconstruction needed |
| Several views to unify | 3D-DIC with targets | Global control points needed |
| Curved surface with out-of-plane motion | 3D-DIC | In-plane reading would mix components |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the surface and the quantity

Confirm whether the object is close to a plane or a curved surface, and whether only in-plane deformation matters or field quantities at each instant are needed.

### Set the vision configuration

Choose a single camera or stereo and multi-view vision accordingly; for curves and multiple views, bring orientation, adjustment and stereo matching into the workflow.

### Features and capture

Take natural texture or sprayed scattered dots as the feature, place targets when stitching is needed, and capture the 2D sequence at low or high speed.

### Matching, reconstruction and tracking

Apply distortion correction; for curves, perform left-right spatial matching and 3D point-cloud reconstruction; stitch with targets if needed, then track subsets in time to solve the displacement field.

### Differentiation and output

Smooth and differentiate displacement for the full-field strain contour map, check that readings cover the area of interest, and output maps, data tables and animations.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In the division between 2D and 3D, XTDIC corresponds to the stereo side: stereo or multi-view imaging connects to orientation, adjustment and stereo matching, then to spatial matching, reconstruction, temporal tracking and differentiation, organising curved-surface deformation into field quantities.

Preconditions: curved-surface deformation needing stereo vision, continuous imaging of the 2D sequence, established orientation and matching relations, and targets for several views. Boundary: stereo vision restores pixels to 3D coordinates; it neither replaces feature identification and the loading record nor enriches an in-plane reading. Drifting orientation or a broken sequence is traced at the source. Judging the other way: with a plane and one view, stereo vision and stitching are over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Do 2D-DIC and 3D-DIC use different methods?

No. Both are digital image correlation and both track the image change of a random speckle pattern. 2D-DIC addresses in-plane deformation of a plane; 3D-DIC uses stereo or multi-view vision for curved surfaces, adding orientation, adjustment, stereo matching and 3D point-cloud reconstruction.

### Why is 3D-DIC the engineering mainstream?

Engineering objects often have curved surfaces, may show out-of-plane motion, and often need several views unified. Those cases require the stereo layer to deliver field quantities at each instant.

### What goes wrong if a curve is treated as 2D?

The step from image to physical coordinates. Pixels are not restored to a 3D coordinate grid, so the in-plane reading carries an out-of-plane component, and correlation, differentiation and map output all build on that reading.

<a id="english-section-14"></a>

## Conclusion

The dividing line is whether 2D pixels have to be restored to 3D coordinates. In-plane deformation goes to 2D-DIC; curved-surface deformation goes to the stereo vision of 3D-DIC.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
