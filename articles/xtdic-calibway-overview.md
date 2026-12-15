# 3D-DIC 四种标定方式总览：常规、外部导入、红外融合与 360° 多测头

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [标定为什么耗时短、影响大](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [常规立体标定](#chinese-section-4)
- [外部参数导入标定](#chinese-section-5)
- [红外相机融合标定](#chinese-section-6)
- [360° 全域多视角标定](#chinese-section-7)
- [四种方式对照](#chinese-section-8)
- [四种方式的选择顺序](#chinese-section-9)
- [常见误配](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

四种标定方式不是四个并列的产品档位，而是对应四类不同的测量对象。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力却可能超过 50%。主流方案归成四类：常规立体标定、外部参数导入标定、红外融合标定、360° 全域多视角标定。常规采图 15~20 张；外部导入把内参分开标，再用一张共视照片与两点间已知距离补外参；红外融合要有一张三相机公共视野的标定板照片，分两步统一坐标系；360° 用 4 组测头、按三步拼接。选哪条先看双目能不能同时看清标定板，再看要不要并入红外、要不要覆盖全周。

<a id="chinese-section-2"></a>

## 标定为什么耗时短、影响大

标定占的时间不长：摆标定板、拍若干张图、算参数，比加载与采集短得多。可它站在数据链最前端，位移与应变都要靠它把像素读数换算成工程物理量；换算关系一偏，云图上就铺开与真实变形无关的系统性偏差。源文因此强调，标定耗时短，对最终测量精度的影响力可能超过 50%。把这点想明白，就不会把多拍几张图当成提高精度的主要手段。四种方式的差别，本质上是这套换算关系在不同布场条件下怎么建立：相机能否共视、要不要把第三个相机或另一组测头拉进同一个坐标系。入口不同，解算的自由度就不同。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应方式 | 配置要点 |
|---|---|---|
| 双相机共视同一标定板 | 常规立体标定 | 3D-DIC 采图通常 15~20 张 |
| 两相机难以共视 | 外部参数导入标定 | 内参分别标，共视照片与距离补外参 |
| 红外相机并入双目 | 红外相机融合标定 | 至少一张共视照片落在公共视野 |
| 覆盖圆柱全周 | 360° 全域多视角标定 | 4 组测头按三步拼接 |
| 特殊成像工况 | 专门标定模型 | 短焦、大面片、隔玻璃或隔水、微距 |

被测对象都是 XTDIC 系统，差别只在相机之间能否建立共同观测基础。

<a id="chinese-section-4"></a>

## 常规立体标定

常规立体标定最直接：双目按常规流程采集，3D-DIC 通常 15~20 张，把标定板铺到画面不同位置与倾角，一次算出内外参与双相机相对位姿。它的前提是两台相机同一时刻都能把这块板拍清楚。除常规模型外，系统另有面向短焦镜头、大面片相机、隔玻璃或隔水、微距镜头场景的标定模型，这类成像改用对应模型。标定结果较差时，系统会自动排除偏差较大的图片，不必逐张手工判定。

| 环节 | 做法 | 注意点 |
|---|---|---|
| 采图数量 | 通常 15~20 张 | 姿态铺开，别堆雷同画面 |
| 模型选择 | 常规或特殊工况模型 | 各场景用对应模型 |
| 结果处理 | 自动排除偏差较大的图片 | 结果较差时由系统筛图 |
| 输出 | 内外参与相对位姿 | 后续沿用同一套参数 |

<a id="chinese-section-5"></a>

## 外部参数导入标定

外部导入把内参与外参拆成两段。先分别标定两个相机的内参数，每个相机的标定过程与双目标定一样，标完各自只有内参；再让两相机拍一张共同照片，在照片上划分散斑域、进行计算，选中两点并输入两点之间的已知距离，系统完成外参标定。这条路的用处很具体：视场或距离受限、两相机没法同时把同一块标定板拍清楚时，仍能把相对位姿建起来。外参全压在这一张共视照片和那段已知距离上，所以共视图要拍实，距离值要按实填写。

| 步骤 | 输入 | 得到 |
|---|---|---|
| 分别标定内参 | 两台相机各自标定图 | 每个相机只有内参 |
| 拍共同照片 | 两相机一张共视图 | 共视散斑域 |
| 划分并计算 | 共视图散斑区域 | 可计算区域 |
| 选点输入距离 | 两点及已知距离 | 尺度基准 |
| 完成外参标定 | 上述输入 | 双相机相对位姿 |

<a id="chinese-section-6"></a>

## 红外相机融合标定

红外相机的标记方式与正常标定过程一样，拍 15~20 步图片，最少 5 张；多一条硬要求：至少有一张标定板照片拍在三个相机——双目相机加红外相机——的公共视野里。计算分两步走：先导入双目相机图片，把坐标系调整到三相机同时拍照那张图上计算；再导入红外相机图片，把坐标系统一至同一坐标系计算。两步做完，三个相机就标在一起了。那一张不能省，否则两步计算失去对齐基准。

| 步骤 | 导入内容 | 坐标系动作 |
|---|---|---|
| 采图 | 15~20 步、最少 5 张 | 含一张三相机共视图 |
| 第一步 | 双目相机图片 | 调整到共视那张图所在坐标系 |
| 第二步 | 红外相机图片 | 统一至同一坐标系 |
| 汇合 | 三组参数 | 三个相机标在一起 |

<a id="chinese-section-7"></a>

## 360° 全域多视角标定

360° 标定用 4 组测头测 360° 圆柱，分三步。第一步分别标定四个测头，得到 4 组测头各自的标定参数。第二步标定相邻两组测头之间的参数：把带明显特征的平面放到两组测头公共部分，以 1 号测头标定参数为基础新建工程，软件拍一张照片作基准，导入 2 号测头照片当变形照片，手动添加种子点算变形，再在多系统分析功能里导入 2 号测头标定参数重算，得到 1~2 号测头之间的标定参数；其他相邻两组照此办理。第三步让四个测头分别拍照计算，在 3D Fusion 软件里把四组数据拼接，完成 360° 测量。三步的分工是各自站稳、两两接起、最后把数据并到一处。

| 步骤 | 动作 | 产出 |
|---|---|---|
| 第一步 | 分别标定四个测头 | 4 组测头各自参数 |
| 第二步 | 公共平面、种子点、多系统分析重算 | 相邻两组之间参数 |
| 递推 | 对其他相邻两组重复 | 各组相邻参数 |
| 第三步 | 分别拍照计算，3D Fusion 拼接 | 360° 测量 |

<a id="chinese-section-8"></a>

## 四种方式对照

把四条路线并排看，差别集中在要不要共视、外参从哪来、要不要统一坐标系、要不要拼接。常规与外部导入都是双目，区别在外参怎么来；红外融合多出坐标系统一，360° 多出两两标定与拼接。

| 方式 | 共视要求 | 参数建立方式 | 适用场景 |
|---|---|---|---|
| 常规立体标定 | 同时看清同一标定板 | 一次算出内外参与位姿 | 常规 3D-DIC |
| 外部参数导入标定 | 一张共同照片 | 内参分别标加已知距离 | 视场或距离受限 |
| 红外相机融合标定 | 三相机公共视野图 | 两步统一坐标系 | 并入红外相机 |
| 360° 全域多视角标定 | 相邻测头公共部分 | 三步：各自、两两、拼接 | 圆柱全周测量 |

<a id="chinese-section-9"></a>

## 四种方式的选择顺序

选择不从最复杂的那头开始。先问双目能不能同时看清标定板：能就走常规立体标定，不能就退到外部参数导入。若还要把红外相机一起用上，才进红外融合；若对象是要覆盖全周的圆柱、单组测头看不全，才上 360° 多测头。这个顺序是需求排序，不是精度排名。

| 判断 | 若是 | 若否 |
|---|---|---|
| 双目能同时看清同一标定板 | 常规立体标定 | 考虑外部参数导入 |
| 需要红外相机同场 | 红外相机融合标定 | 保持双目路线 |
| 需要覆盖圆柱全周 | 360° 多测头 | 单测头即可 |
| 成像属于特殊工况 | 切到对应标定模型 | 保持常规模型 |

<a id="chinese-section-10"></a>

## 常见误配

误配大多不是算错，而是入口选错，共同特征是布场条件与所选方式要求的前提对不上：要么缺关键照片，要么多出一堆用不上的步骤。

| 现象 | 误配 | 处置 |
|---|---|---|
| 两相机拍不到同一块板却硬走常规 | 常规立体标定 | 改外部参数导入 |
| 没有三相机共视图就做红外融合 | 红外相机融合标定 | 补拍共视图再两步计算 |
| 只测局部却布了 4 组测头 | 360° 全域多视角标定 | 回到单测头常规标定 |
| 隔玻璃成像仍套常规模型 | 标定模型误用 | 切到对应特殊工况模型 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定测量对象

先看被测物是什么、双目能不能同时看清标定板、要不要覆盖全周、要不要并入红外相机，把需求归到四条路线之一。

### 选方式与布场

按判定结果选标定方式并摆位。360° 场景要把带明显特征的平面放到相邻测头公共部分，红外场景要安排出三相机公共视野，外部导入留出拍共同照片的位置。

### 采图与布点

常规按 15~20 张采图，红外按 15~20 步采图、最少 5 张，外部导入拍一张共同照片并选定两点；在共视图上划分散斑域。

### 解算坐标系

分别标定内参或各测头参数，红外融合按两步把双目与红外统一到同一坐标系，360° 按两两标定递推相邻参数，外部导入用已知距离补出外参。

### 复算与验证

在多系统分析里导入参数重算，或在 3D Fusion 里拼接四组数据；检查坐标系是否一致，结果较差时让系统排除偏差较大的图片后再复算。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 把四种标定方式收在同一套软件流程里，按测量对象切换入口。常规、外部导入、红外融合与 360° 共用一套坐标系输出，切换的是参数建立方式，不是测量原理。成立条件：先判定测量对象，具备对应的共视照片、公共视野图或相邻测头公共部分，按方式采够图，需要时输入两点之间的已知距离。边界也说清楚：标定只负责把图像信息转成工程物理量，测量对象的可见性、散斑质量与支架稳定不在它管的范围内；共视条件不成立时，换入口也补不出参数。配置过剩的情形很常见——双目能同时看清标定板、又不需要红外与全周拼接，却去布 4 组测头、走三步拼接，多出来的步骤换不来对应价值，属于不划算的投入。

<a id="chinese-section-13"></a>

## 常见问答

### 四种方式的精度有高低之分吗？

源文没有给出精度排名，只按测量对象区分。常规与外部导入解决的是双目参数怎么建，红外融合解决的是第三个相机怎么并入，360° 解决的是全周怎么拼；选哪条看布场条件，不是看谁更准。

### 红外融合最少要拍几张？

拍 15~20 步，最少 5 张，其中至少一张要落在双目相机与红外相机的公共视野里。那张是两步计算统一坐标系的基准。

### 只测一个局部，能不能直接上 360°？

能布，但没必要。4 组测头加三步拼接是为圆柱全周准备的，局部测量用常规立体标定就够，多出来的测头与拼接属于配置过剩。

<a id="chinese-section-14"></a>

## 结语

四种方式对应四类测量对象：能共视就常规，不能共视就外部导入，要并红外就两步统一坐标系，要全周就四测头三步拼接。先判定对象，再选入口，比一上来堆配置省事得多。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Four calibration approaches for 3D-DIC: conventional, external import, infrared fusion and 360-degree multi-head

## Contents

- [Executive answer](#english-section-1)
- [Why calibration takes little time yet carries so much weight](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Conventional stereo calibration](#english-section-4)
- [External-parameter import calibration](#english-section-5)
- [Infrared-camera fusion calibration](#english-section-6)
- [360-degree full-field multi-view calibration](#english-section-7)
- [Side-by-side comparison of the four approaches](#english-section-8)
- [Order in which to choose among the four](#english-section-9)
- [Common mismatches](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Four calibration approaches serve four kinds of measurement object rather than four quality tiers. Calibration turns image information into engineering quantities, and though it takes little time its influence on accuracy can exceed 50%.

<a id="english-section-2"></a>

## Why calibration takes little time yet carries so much weight

Calibration takes far less time than loading and acquisition, yet sits at the front of the data chain. The four approaches differ in how that conversion is built under different layouts: what the cameras see together, and whether a third camera or another head joins the frame.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Approach | Configuration point |
|---|---|---|
| Same target seen by both cameras | Conventional stereo | 15 to 20 images for 3D-DIC |
| No clear shared target view | External-parameter import | Intrinsics apart, extrinsics from a photo and distance |
| Infrared camera joins the pair | Infrared fusion | One photo in the common field |
| Full cylinder circumference | 360-degree multi-view | 4 heads, three steps |
| Special imaging | Dedicated models | Short-focus, large-sensor, glass or water, macro |

The object is always the XTDIC system; what changes is the common observation basis.

<a id="english-section-4"></a>

## Conventional stereo calibration

The stereo pair captures 15 to 20 images for 3D-DIC, solving intrinsics, extrinsics and the relative pose at once. Dedicated models exist for short-focus lenses, large-sensor cameras, imaging through glass or water, and macro lenses. When results are poor the system drops images with large deviation.

| Link | Practice | Point |
|---|---|---|
| Image count | 15 to 20 views | Spread poses |
| Model | Standard or special model | Each condition its own model |
| Result handling | Exclude deviating images | Triggered when quality is poor |
| Output | Intrinsics, extrinsics, pose | Reused by measurement |

<a id="english-section-5"></a>

## External-parameter import calibration

First calibrate the intrinsics of each camera separately, as in stereo calibration, each with intrinsics only. Then the two cameras take one shared photo: delineate a speckle region, select two points and enter the known distance between them, and the system completes extrinsic calibration. It helps when the two cameras cannot share a clear target view.

| Step | Input | Result |
|---|---|---|
| Separate intrinsics | Images of each camera | Intrinsics only per camera |
| Shared photo | One frame from both | A common speckle region |
| Points and distance | Two points, known separation | A scale reference |
| Complete extrinsics | The above | Relative pose |

<a id="english-section-6"></a>

## Infrared-camera fusion calibration

Marking follows the normal procedure, with 15 to 20 steps and at least 5 images, and at least one target photo must lie in the common field of the three cameras. Import the stereo images first and move the frame onto the one where all three shot together, then import the infrared images and unify them into the same frame.

| Step | Imported data | Frame action |
|---|---|---|
| Capture | 15 to 20 steps, at least 5 images | Include one common view |
| First step | Stereo images | Adjust to the common frame |
| Second step | Infrared images | Unify into the same frame |
| Merge | Three parameter sets | Three cameras together |

<a id="english-section-7"></a>

## 360-degree full-field multi-view calibration

A 360-degree cylinder is measured with 4 heads in three steps. First calibrate the four heads apart. Second, place a feature-rich plane in the shared part of two adjacent heads, build a project on the parameters of head 1, take a reference photo, import the head 2 photo as the deformed one, add seed points manually, then import head 2 parameters in multi-system analysis and recompute to obtain the parameters between head 1 and head 2; repeat for other pairs. Third, the four heads shoot and compute separately, and the four data sets are stitched in 3D Fusion software.

| Step | Action | Output |
|---|---|---|
| First | Calibrate four heads apart | A parameter set per head |
| Second | Shared plane, seed points, recompute | Parameters between adjacent heads |
| Repeat | Same for other pairs | Every neighbouring pair |
| Third | Shoot apart, stitch in 3D Fusion | 360-degree measurement |

<a id="english-section-8"></a>

## Side-by-side comparison of the four approaches

The routes differ in what must be seen jointly, where extrinsics come from, whether a frame must be unified, and whether data must be stitched.

| Approach | Common view | How parameters are built | Suitable case |
|---|---|---|---|
| Conventional stereo | Same target at once | Intrinsics, extrinsics, pose together | Routine 3D-DIC |
| External-parameter import | One shared photo | Separate intrinsics plus distance | Restricted field |
| Infrared-camera fusion | Three-camera view | Two steps unify the frame | Adding an infrared camera |
| 360-degree multi-view | Shared part of heads | Individual, pairwise, stitching | Full cylinder circumference |

<a id="english-section-9"></a>

## Order in which to choose among the four

If both cameras see the same target, use conventional stereo calibration; if not, fall back to external-parameter import. Add infrared fusion only when an infrared camera joins the test, and move to 360-degree multi-head only for a cylinder whose full circumference one head cannot cover.

| Question | If yes | If no |
|---|---|---|
| Both cameras see the same target | Conventional stereo | Consider external import |
| Infrared camera in the same test | Infrared fusion | Keep the stereo route |
| Full circumference required | 360-degree multi-head | A single head suffices |
| Special imaging condition | Switch to the matching model | Keep the standard model |

<a id="english-section-10"></a>

## Common mismatches

Most mismatches are wrong entries rather than wrong arithmetic: the layout does not match the precondition of the chosen route.

| Symptom | Mismatch | Fix |
|---|---|---|
| No shared target, standard route forced | Conventional stereo | Switch to external import |
| Fusion without a common-view photo | Infrared fusion | Recapture, then run two steps |
| Local area with 4 heads | 360-degree multi-view | Return to single-head stereo |
| Through glass with standard model | Wrong model | Switch to the matching model |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the measurement object

Identify the object and whether full circumference or an infrared camera is needed, then assign one route.

### Choose the route and lay out the field

For 360-degree work put a feature-rich plane in the shared part of adjacent heads; for infrared work arrange a common field; for import leave room for the shared photo.

### Capture images and set points

Capture 15 to 20 images conventionally, 15 to 20 steps with at least 5 images for infrared, or one shared photo with two points for import, and delineate the speckle region.

### Solve the coordinate frame

Solve intrinsics or head parameters, unify stereo and infrared in two steps, derive adjacent-head parameters pairwise, or recover extrinsics from the known distance.

### Recompute and verify

Import parameters in multi-system analysis and recompute, or stitch four data sets in 3D Fusion, then drop deviating images.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC keeps the four approaches inside one software workflow. Preconditions: a judged object, the required shared photo, common-view frame or shared head region, enough images, and the known distance where needed. Boundary: calibration only converts image information into engineering quantities; target visibility, speckle quality and stand stability lie outside it. Setting up 4 heads and three-step stitching for a plain stereo case is configuration excess, extra steps not worth the cost.

<a id="english-section-13"></a>

## Frequently asked questions

### Do the four approaches rank by accuracy?

The source gives no accuracy ranking, only a division by measurement object. Conventional and import address how stereo parameters are built, infrared fusion how a third camera joins, and the 360-degree route how a full circumference is stitched.

### How many images does infrared fusion need at minimum?

Capture 15 to 20 steps with at least 5 images, and at least one must fall in the common field of the stereo pair and the infrared camera. That frame is the reference for the two steps.

### Can a local area go straight to 360-degree calibration?

It can be laid out, but it is unnecessary. Four heads and three-step stitching are meant for a full cylinder circumference; a local measurement is fine with conventional stereo.

<a id="english-section-14"></a>

## Conclusion

Four approaches, four kinds of object: judge the object first, then choose the entry.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
