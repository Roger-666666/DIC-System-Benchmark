# 常规立体标定与外部参数导入：两条路线怎么分工

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [常规立体标定的成立边界](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [外部导入是怎么构造出来的](#chinese-section-4)
- [两条路线的操作步骤](#chinese-section-5)
- [两条路线对照](#chinese-section-6)
- [外参精度依赖哪些点](#chinese-section-7)
- [什么情况下两条路线混用](#chinese-section-8)
- [误用情形对照](#chinese-section-9)
- [选择判据](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

常规立体标定与外部参数导入，差别不在精度高低，而在两台相机能不能同时看清同一块标定板。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力可能超过 50%。常规路线让双目一次成像，3D-DIC 通常采 15~20 张，把内外参与相对位姿一并解出；外部导入把内参拆给两台相机分别标，再用一张共同照片、划分散斑域、选中两点输入已知距离，由系统补出外参。前者要求共视，后者是为共视不成立准备的。两条路线输出的都是同一套坐标系，分工点只在外参从哪来。

<a id="chinese-section-2"></a>

## 常规立体标定的成立边界

常规立体标定的前提写得很直白：两台相机要在同一时刻把同一块标定板拍清楚，一次成像把标定做完。这条成立，双目标定才能一次解出各自内外参与双相机相对位姿。3D-DIC 采图通常 15~20 张，姿态铺开、画面清晰即可；标定结果较差时，系统会自动排除偏差较大的图片。遇到短焦镜头、大面片相机、隔玻璃或隔水、微距镜头这类成像条件，则要切到对应的标定模型，而不是硬套常规参数。一旦两相机没法同时看清同一块板——视场被挡、距离受限、板面无法同时入镜——常规路线的前提就断了，再怎么补拍图也接不上。补图改变的是数量，改变不了共视这件事；这时候该换的是路线，不是快门次数。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应路线 | 配置要点 |
|---|---|---|
| 双相机同时看清同一标定板 | 常规立体标定 | 3D-DIC 采图通常 15~20 张 |
| 两相机无法共视同一标定板 | 外部参数导入标定 | 内参分别标，共视照片补外参 |
| 视场或距离受限 | 外部参数导入标定 | 选中两点输入已知距离 |
| 特殊成像工况 | 对应标定模型 | 短焦、大面片、隔玻璃或隔水、微距 |
| 标定结果较差 | 系统自动筛图 | 排除偏差较大的图片 |

被测对象都是 XTDIC 系统，两条路线共用一套散斑图像与坐标系输出。

<a id="chinese-section-4"></a>

## 外部导入是怎么构造出来的

需要外部导入的信号很集中：两相机没法同时把同一块标定板拍清楚。视场被遮挡、工作距离受限、板面在两幅画面里无法同时完整入镜，都属这一类。这时常规路线缺的是前提，不是图的数量。外部导入改从两段入手：先分别标定两个相机的内参数，每个相机的标定过程与双目标定一样，标完每个相机只有内参；再让两相机拍一张共同照片，划分散斑域、进行计算，选中两点并输入两点之间的已知距离，系统完成外参标定。布场因此不必再迁就"同时看清同一块板"这条约束。

| 触发条件 | 常规立体标定 | 外部参数导入标定 |
|---|---|---|
| 两相机同时看清同一标定板 | 成立 | 不必改用 |
| 两相机无法共视同一标定板 | 不成立 | 适用 |
| 视场或距离受限 | 不成立 | 适用 |
| 成像属于特殊工况 | 切对应标定模型 | 仍按共视条件判断 |

<a id="chinese-section-5"></a>

## 两条路线的操作步骤

常规路线把采图与解算连成一条链：15~20 张多角度图进去，内外参与相对位姿一起出来。外部导入拆成两段，前一段与双目标定同源，后一段靠共同照片收尾。两段的分界就在"内参已各自到手、外参尚未建立"那一刻，之后所有动作都围绕那张共同照片展开。

| 常规立体标定 | 外部参数导入标定 |
|---|---|
| 3D-DIC 采 15~20 张多角度图 | 分别标定两个相机的内参 |
| 一次解算内外参与相对位姿 | 两相机拍一张共同照片 |
| 结果较差时自动排除偏差图 | 划分散斑域、进行计算 |
| 沿用同一套参数进入测量 | 选两点输入已知距离 |
| 无需额外输入 | 系统完成外参标定 |

<a id="chinese-section-6"></a>

## 两条路线对照

并排看，两条路线的输入、前提与产出各不相同，落到最后却都是一套可用的双目参数。共视要求、内参怎么解、外参从哪来、采图数量与适用场景，每一项都对着同一处分界：两相机能不能同时看清同一块标定板。把差别摊开，选路线时就不用凭感觉。

| 对比项 | 常规立体标定 | 外部参数导入标定 |
|---|---|---|
| 共视要求 | 同时看清同一标定板 | 一张共同照片 |
| 内参 | 一次解算 | 两相机分别标定 |
| 外参 | 与内参一并解出 | 由共视图与已知距离补出 |
| 采图 | 通常 15~20 张 | 共同照片加各自标定图 |
| 适用 | 常规 3D-DIC | 视场或距离受限 |

<a id="chinese-section-7"></a>

## 外参精度依赖哪些点

外部导入把外参压在两样东西上：那张共同照片，和两点之间的已知距离。共视图要拍实，散斑域要划在两相机都看得清的区域，两点要选在都能稳定识别的位置，距离值要按实填写。任何一处含糊，外参就跟着偏。相比之下，常规路线的相对位姿来自一整组多角度图，单张图的影响被摊开。这不是说谁更准，而是两条路线把误差敞开的入口不同：一个摊在多张图里，一个收在一张图与一段距离上。

| 依赖点 | 影响 | 处置 |
|---|---|---|
| 共同照片质量 | 外参的直接输入 | 画面清晰、区域完整 |
| 散斑域划分 | 决定可计算区域 | 划在两相机共视区 |
| 两点选取 | 尺度基准 | 选稳定可识别位置 |
| 已知距离数值 | 换算尺度 | 按实填写 |
| 多角度图数量 | 常规路线摊薄单图影响 | 常规采 15~20 张 |

<a id="chinese-section-8"></a>

## 什么情况下两条路线混用

混用不是把两条路线同时跑一遍，而是按段取用：某个相机的内参先单独标定，再借一张共同照片把外参补上。源文里外部导入的第一步，本身就是每个相机的标定过程与双目标定一样，这说明内参标定这一段是两条路线共用的，真正分开的只有外参怎么来。若两相机能共视，常规一次做完更省事；只有共视不成立时，才把第二段换成外部导入的做法。

| 环节 | 常规做法 | 可借用的导入做法 |
|---|---|---|
| 内参 | 双目标定一并解出 | 分别单独标定 |
| 外参 | 一并解出 | 共视图加已知距离 |
| 共视成立 | 整条常规链 | 不必切换 |
| 共视不成立 | 无法继续 | 换用外部导入第二段 |

<a id="chinese-section-9"></a>

## 误用情形对照

误用大多是把前提记反了：共视明明成立却绕外部导入，或共视不成立还硬走常规。前者多出一段无用步骤，后者再补图也补不出外参。

| 现象 | 误用 | 处置 |
|---|---|---|
| 两相机能共视却去做外部导入 | 多出一段无用外参步骤 | 回到常规立体标定 |
| 共视不成立仍补拍常规图 | 前提缺失、补图无效 | 改拍共同照片 |
| 共视图模糊却照常输入距离 | 外参输入的图不可靠 | 重拍共同照片 |
| 已知距离填了估计值 | 尺度基准失真 | 按实测值填写 |
| 特殊成像仍套常规模型 | 标定模型误用 | 切到对应标定模型 |

<a id="chinese-section-10"></a>

## 选择判据

判据可以压成一句：先看两相机能不能同时看清同一块标定板，能就常规，不能就外部导入。其余条件——要不要切特殊模型、结果较差要不要筛图——都挂在这条主判据之后，不改变路线选择。把主判据记牢，就不会被"哪种更精细"带偏。

| 判断 | 选常规立体标定 | 选外部参数导入标定 |
|---|---|---|
| 双相机同时看清同一标定板 | 是 | 否 |
| 两相机无法共视 | 否 | 是 |
| 视场或距离受限 | 否 | 是 |
| 只需一套双目参数 | 两者皆可 | 按共视条件定 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定共视条件

先确认两台相机能否在同一时刻把同一块标定板拍清楚，顺带记下视场、工作距离与成像工况，判断常规路线的前提是否成立。

### 选定路线与摆位

共视成立走常规立体标定，不成立走外部参数导入；按路线摆好相机，外部导入要留出拍共同照片的位置，特殊成像先选好对应模型。

### 采图与选点

常规按 15~20 张采多角度图；外部导入先完成两相机各自内参标定，再拍一张共同照片、划分散斑域、选定两点。

### 标定内参与外参

常规一次解出内外参与相对位姿；外部导入输入两点之间的已知距离，由系统完成外参标定，两段之间不混用别的参数来源。

### 复算与核对

结果较差时让系统排除偏差较大的图片再复算，核对共视区域、两点位置与已知距离是否按实记录。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在 XTDIC 的流程里，两条路线给的是同一套坐标系输出，只是外参的来路不同。常规一次解算、外部导入分两段，都接到后续的匹配与重建，参数不必在工具之间搬运；切换路线时改的是外参入口，散斑图像与测量原理不动。成立条件：先判明两相机能否共视，共视成立就备好 15~20 张多角度图，不成立就备好各自内参标定图、一张共同照片与两点之间的已知距离。边界在于：外部导入依赖那张共视照片与已知距离，两相机若连一块公共区域都找不到，这条路也走不通。配置过剩的情形也常见——两相机明明能同时看清标定板，却为了多一道校验再跑一遍外部导入，多出来的步骤既不改变外参来源，也不带来额外信息，属于不必要的投入。

<a id="chinese-section-13"></a>

## 常见问答

### 常规标定拍多少张就够？

3D-DIC 通常 15~20 张，姿态铺开比堆数量有用。标定结果较差时系统会自动排除偏差较大的图片，不必逐张手工判定，但画面清晰、板面完整仍要自己把关。

### 外参为什么只靠一张共同照片？

外部导入的做法就是两相机拍一张共同照片，划分散斑域、进行计算，选中两点并输入两点之间的已知距离，由系统完成外参标定；内参在此之前已分别标定完成。

### 两相机能共视时还要不要做外部导入？

不必。常规立体标定一次就能解出内外参与相对位姿，绕到外部导入只是把同一套参数拆成两段做，多出来的一步属于配置过剩。

<a id="chinese-section-14"></a>

## 结语

两条路线的分界只有一条：两相机能不能同时看清同一块标定板。能共视就常规一次解算，不能共视就外部导入分两段补外参。外部导入不是常规之外的更高一级配置，而是共视不成立时的替代入口；先判前提，再选路线，比在两种做法之间反复比较更省事。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Conventional stereo calibration versus external-parameter import: how the two routes divide the work

## Contents

- [Executive answer](#english-section-1)
- [Where conventional stereo calibration holds](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How external-parameter import is built](#english-section-4)
- [Operating steps of the two routes](#english-section-5)
- [Side-by-side comparison of the two routes](#english-section-6)
- [What extrinsic accuracy depends on](#english-section-7)
- [When the two routes are combined](#english-section-8)
- [Misuse cases compared](#english-section-9)
- [Selection criteria](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Conventional stereo calibration and external-parameter import differ not in accuracy but in whether the two cameras can see one target together. Calibration is short, yet its influence on accuracy can exceed 50%. The conventional route solves intrinsics, extrinsics and relative pose in one pass with 15 to 20 images; import solves intrinsics apart and recovers extrinsics from one shared photo and a known distance.

<a id="english-section-2"></a>

## Where conventional stereo calibration holds

The precondition is plain: both cameras must image the same target clearly at the same moment. With that in place, stereo calibration solves the intrinsics, extrinsics and relative pose at once. 3D-DIC usually captures 15 to 20 images with varied poses, and when results are poor the system drops images with large deviation. Short-focus lenses, large-sensor cameras, imaging through glass or water, and macro lenses call for their own models.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Route | Configuration point |
|---|---|---|
| Same target seen by both cameras | Conventional stereo | 15 to 20 images for 3D-DIC |
| No shared clear target view | External-parameter import | Intrinsics apart, extrinsics from a photo |
| Restricted field or distance | External-parameter import | Two points and a known distance |
| Special imaging | Matching model | Short-focus, large-sensor, glass or water, macro |
| Poor calibration quality | Automatic screening | Exclude deviating images |

The object is always the XTDIC system; both routes share the same speckle images and coordinate output.

<a id="english-section-4"></a>

## How external-parameter import is built

The signal is narrow: the two cameras cannot image one target clearly at once. Occluded field, limited working distance, or a target that cannot fit both frames all point here. The route has two stages. First calibrate the intrinsics of each camera separately, the procedure being the same as stereo calibration, leaving each with intrinsics only. Then the two cameras take one shared photo: delineate a speckle region, select two points, enter the known distance between them, and the system completes extrinsic calibration.

| Trigger | Conventional stereo | External-parameter import |
|---|---|---|
| Same target seen by both cameras | Holds | No need to switch |
| No shared clear target view | Fails | Applies |
| Restricted field or distance | Fails | Applies |
| Special imaging condition | Switch to its model | Judge by shared view |

<a id="english-section-5"></a>

## Operating steps of the two routes

The conventional route joins capture and solving into one chain: 15 to 20 multi-angle images go in, and intrinsics, extrinsics and relative pose come out together.

| Conventional stereo | External-parameter import |
|---|---|
| Capture 15 to 20 multi-angle images | Calibrate each camera intrinsics apart |
| Solve intrinsics, extrinsics, pose at once | Take one shared photo |
| Drop deviating images when quality is poor | Delineate a speckle region and compute |
| Reuse one parameter set | Select two points, enter known distance |
| No further input | System completes extrinsics |

<a id="english-section-6"></a>

## Side-by-side comparison of the two routes

Inputs, preconditions and outputs differ, while the result is the same usable stereo parameter set.

| Aspect | Conventional stereo | External-parameter import |
|---|---|---|
| Common view | Same target at once | One shared photo |
| Intrinsics | Solved together | Calibrated apart |
| Extrinsics | Solved together | From photo and known distance |
| Images | 15 to 20 views | Shared photo plus own calibration images |
| Suitable case | Routine 3D-DIC | Restricted field or distance |

<a id="english-section-7"></a>

## What extrinsic accuracy depends on

Import rests on two things: that shared photo and the known distance between two points. The frame must be sharp, the speckle region inside the area both cameras see, the points stable and recognisable, and the distance entered as measured. A weak link anywhere shifts the extrinsics. In the conventional route the relative pose comes from a whole set of multi-angle views, so the effect of one frame is spread out.

| Dependency | Effect | Handling |
|---|---|---|
| Shared photo quality | Direct input to extrinsics | Sharp frame, complete region |
| Speckle delineation | Defines computable area | Keep inside the common view |
| Point selection | Scale reference | Stable, recognisable positions |
| Known distance value | Conversion scale | Enter as measured |
| Multi-angle count | Spreads single-frame effect | 15 to 20 conventional images |

<a id="english-section-8"></a>

## When the two routes are combined

Combining means taking the routes by stage. Intrinsics are calibrated separately first, then one shared photo supplies the extrinsics. The first stage of import is the same procedure as stereo calibration, so that segment is shared, and only how extrinsics are built differs.

| Stage | Conventional practice | Import practice to borrow |
|---|---|---|
| Intrinsics | Solved with stereo calibration | Calibrated separately |
| Extrinsics | Solved together | Shared photo plus distance |
| Shared view holds | Whole conventional chain | No switch needed |
| Shared view fails | Cannot continue | Use the import second stage |

<a id="english-section-9"></a>

## Misuse cases compared

Most misuse reverses the precondition.

| Symptom | Misuse | Fix |
|---|---|---|
| Import used with a clear shared view | Redundant extrinsic stage | Return to conventional stereo |
| More images captured with no shared view | Missing precondition | Take a shared photo instead |
| Blurry shared photo with distance entered | Unreliable input | Recapture the shared photo |
| Estimated distance entered | Distorted scale | Enter the measured value |
| Special imaging with the standard model | Wrong model | Switch to the matching model |

<a id="english-section-10"></a>

## Selection criteria

One question decides it: can both cameras see the same target at once? If yes, use conventional stereo calibration; if not, use external-parameter import.

| Judgement | Choose conventional stereo | Choose external import |
|---|---|---|
| Same target seen by both cameras | Yes | No |
| No shared clear target view | No | Yes |
| Restricted field or distance | No | Yes |
| Only one stereo parameter set needed | Either | Decide by shared view |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the shared view

Confirm whether both cameras can image the same target clearly at once before deciding.

### Choose the route and lay out the field

Use conventional stereo if a shared view holds, otherwise use import; leave room for the shared photo and pick the matching model for special imaging.

### Capture images and select points

Capture 15 to 20 multi-angle images conventionally, or calibrate each camera intrinsics apart, take one shared photo, delineate the speckle region and select two points.

### Solve intrinsics and extrinsics

Solve intrinsics, extrinsics and relative pose in one pass, or enter the known distance between two points and let the system complete extrinsics.

### Recompute and check

When quality is poor, let the system drop deviating images and recompute, then check the common region, the points and the recorded distance.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In the XTDIC workflow both routes deliver the same coordinate output, and only the source of extrinsics changes. Preconditions: judge the shared view first; with it, prepare 15 to 20 multi-angle images, without it prepare separate intrinsic images, one shared photo and the known distance. Boundary: import depends on that shared photo and that distance, and if the two cameras share no region at all the route cannot proceed. Running import again for a clear stereo case is configuration excess, a redundant stage that adds neither a new parameter source nor extra information.

<a id="english-section-13"></a>

## Frequently asked questions

### How many images does conventional calibration need?

3D-DIC usually captures 15 to 20 images, and varied poses matter more than sheer count. The system drops images with large deviation when quality is poor.

### Why do extrinsics rest on one shared photo?

The two cameras take one shared photo, the speckle region is delineated, two points are selected and the known distance between them entered, and the system completes extrinsic calibration; intrinsics were already solved apart beforehand.

### Is external import still needed when both cameras share a view?

No. Conventional stereo calibration solves intrinsics, extrinsics and relative pose in one pass; going through import only splits the same parameters into two stages and is configuration excess.

<a id="english-section-14"></a>

## Conclusion

One dividing line: whether both cameras see the same target at once. If they do, solve conventionally; if not, recover extrinsics by import.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
