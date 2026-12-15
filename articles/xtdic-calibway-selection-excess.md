# 四种标定方式怎么选：单测头够用时，哪些属配置过剩

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四种方式各自的能力边界](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [需求分型与选择矩阵](#chinese-section-4)
- [什么情况只做常规标定](#chinese-section-5)
- [红外融合什么时候值得](#chinese-section-6)
- [360° 什么时候必要](#chinese-section-7)
- [配置过剩的三种典型](#chinese-section-8)
- [成本与收益怎么判断](#chinese-section-9)
- [决策清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

标定方式选得比需求重，多出来的步骤不会变成精度，只会变成配置过剩。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力可能超过 50%。四种主流方案各有各的前提：常规立体标定要两相机同时看清同一块标定板，3D-DIC 通常采 15~20 张；外部参数导入为共视不成立准备，靠一张共同照片与两点间已知距离补外参；红外融合要有一张三相机公共视野照片，分两步统一坐标系；360° 用 4 组测头、按三步拼出全周。选哪一种，看的是测量对象提出了什么要求，不是看哪一档更复杂。把这条记在前面，后面每多一格流程，都值得先问一句有没有对应前提。

<a id="chinese-section-2"></a>

## 四种方式各自的能力边界

把四种方式的能力边界摆开，判断就有了依据。常规立体标定解决的是双目直接共视时的内外参与相对位姿，一次成像、采 15~20 张；它管不了两相机拍不到同一块板的情况。外部参数导入解决的是共视不成立时外参从哪来，代价是把外参压在一张共同照片与一段已知距离上。红外融合解决的是第三个相机怎么并进同一坐标系，前提是三相机有一张公共视野照片。360° 全域多视角标定解决的是圆柱全周怎么覆盖与拼接，前提是相邻测头有公共部分。四条边界互不重叠，越界使用就会多出用不上的步骤。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应方式 | 配置要点 |
|---|---|---|
| 双相机共视同一标定板 | 常规立体标定 | 3D-DIC 采图通常 15~20 张 |
| 共视不成立、视场受限 | 外部参数导入标定 | 各自内参加共视照片与已知距离 |
| 并入红外相机 | 红外相机融合标定 | 15~20 步、共视图、两步计算 |
| 覆盖 360° 圆柱全周 | 360° 全域多视角标定 | 4 组测头、三步拼接 |
| 特殊成像工况 | 对应专门标定模型 | 短焦、大面片、隔玻璃或隔水、微距 |

被测对象都是 XTDIC 系统，四种入口共用一套坐标系输出，差别只在前提与步骤。入口选定之后，采图与解算按该方式的要求走，不再往别的入口借步骤。

<a id="chinese-section-4"></a>

## 需求分型与选择矩阵

需求可以分成四类：常规单测头、两相机不共视、加红外相机、全周拼接。每一类对应一个入口，判断时按类落位即可。矩阵的作用不是比较精度高低，而是把这场景需要什么前提先写清楚；前提没出现，对应的那一格就不必走。

| 需求分型 | 触发条件 | 对应方式 | 关键前提 |
|---|---|---|---|
| 常规单测头 | 双相机共视同一标定板 | 常规立体标定 | 一次成像、15~20 张 |
| 不共视 | 两相机无法同时看清同一块板 | 外部参数导入标定 | 共同照片与已知距离 |
| 加红外 | 红外相机要并入双目 | 红外相机融合标定 | 三相机公共视野照片 |
| 全周拼接 | 需要覆盖 360° 圆柱 | 360° 全域多视角标定 | 相邻测头公共部分 |

<a id="chinese-section-5"></a>

## 什么情况只做常规标定

两相机能同时看清同一块标定板、不需要红外相机、也不需要覆盖全周时，常规立体标定就够。采 15~20 张多角度图，一次解出内外参与相对位姿；标定结果较差时系统会自动排除偏差较大的图片。这时候再往外部导入、红外融合或 360° 上走，多出来的步骤并不改变外参来源，也不增加测量对象需要的信息。特殊成像工况另说：短焦镜头、大面片相机、隔玻璃或隔水、微距镜头要切到对应标定模型，但这仍是常规这一支内部的模型切换，不是换方式。停在常规，不代表省了校核，该做的筛图与复算仍要做。

| 条件 | 是否成立 | 处置 |
|---|---|---|
| 双相机共视同一标定板 | 是 | 常规立体标定 |
| 需要红外相机同场 | 否 | 不加红外融合 |
| 需要覆盖全周 | 否 | 不上 4 组测头 |
| 成像属于特殊工况 | 视现场 | 切对应标定模型 |
| 结果较差 | 视结果 | 系统自动筛图 |

<a id="chinese-section-6"></a>

## 红外融合什么时候值得

红外融合值得做，前提是测量确实要把红外相机并入双目，并且三相机能留出一张公共视野照片。做法按两步：标记与正常标定过程一样，拍 15~20 步、最少 5 张；先导入双目图片把坐标系调整到共视那张图上计算，再导入红外图片统一至同一坐标系。若试验里根本没有红外相机，这套流程就没有对象可并，多出来的一台相机与两步计算属于配置过剩。值得与不值得的分界，就在有没有那台红外相机和那张共视图。

| 判断 | 值得做 | 不必做 |
|---|---|---|
| 红外相机要并入双目 | 是 | 否 |
| 三相机有公共视野照片 | 是 | 否 |
| 能完成两步坐标系统一 | 是 | 否 |
| 只需双目测量 | 否 | 是 |

<a id="chinese-section-7"></a>

## 360° 什么时候必要

360° 全域多视角标定必要的前提很具体：被测对象是 360° 圆柱，单组测头看不全，需要四组数据拼出全周。这时才用 4 组测头、按三步走：分别标定四个测头、标定相邻两组之间参数、四测头分别拍照计算后在 3D Fusion 里拼接。只测一段局部弧面，单组测头就覆盖得了，四组测头与两两标定并不能换来对应信息，属于不划算的投入。

| 判断 | 走 360° | 留在常规 |
|---|---|---|
| 对象是 360° 圆柱全周 | 是 | 否 |
| 单组测头看不全 | 是 | 否 |
| 相邻测头有公共部分 | 是 | 否 |
| 只测局部弧面 | 否 | 是 |

<a id="chinese-section-8"></a>

## 配置过剩的三种典型

配置过剩大致有三种长相。第一种是双目明明共视，却绕去做外部参数导入，多一段外参步骤；第二种是试验里没有红外相机，却按三相机共视、两步统一坐标系布场；第三种是只测局部，却上 4 组测头与三步拼接。三者的共同点都是前提没提出要求，流程却先走重了，多出来的相机、照片与计算环节不会变成精度，只是多余。

| 典型 | 多出来的部分 | 为什么多余 |
|---|---|---|
| 共视却走外部导入 | 一段外参标定 | 常规一次已能解出 |
| 无红外却做融合 | 相机与两步计算 | 没有可并入的对象 |
| 局部却上四测头 | 测头与两两标定、拼接 | 单组测头已覆盖 |
| 共同点 | 相机、照片、计算环节 | 需求未提出该前提 |

<a id="chinese-section-9"></a>

## 成本与收益怎么判断

判断不看哪套流程更复杂，而看多出来的步骤有没有对应到测量对象提出的要求。常规够用就停在常规；需要共视不成立、加红外或全周拼接时，才往对应入口走一格。每多一格，布场、采图与解算都多一层，需求没到就走重，成本加了，收益没有跟着来。

| 需求 | 需要的步骤 | 多走一格带来什么 | 判断 |
|---|---|---|---|
| 常规共视 | 15~20 张、一次解算 | 无 | 停在常规 |
| 不共视 | 共视照片与已知距离 | 外参得以建立 | 值得 |
| 加红外 | 共视图与两步计算 | 三相机同一坐标系 | 视需求 |
| 全周 | 4 组测头与三步拼接 | 覆盖 360° 圆柱 | 视需求 |

<a id="chinese-section-10"></a>

## 决策清单

把选择收成清单，按顺序问四句：能不能共视、要不要红外、要不要全周、有没有特殊成像工况。四句问完，入口基本就定了；再回头看一遍有没有哪一格是没需求却先走了的。

| 顺序 | 问题 | 若是 | 若否 |
|---|---|---|---|
| 看共视 | 两相机能否同时看清同一块板 | 常规立体标定 | 外部参数导入 |
| 看红外 | 是否并入红外相机 | 红外相机融合标定 | 保持双目 |
| 看全周 | 是否覆盖 360° 圆柱 | 360° 多测头 | 单测头即可 |
| 看工况 | 是否特殊成像 | 切对应标定模型 | 保持常规模型 |
| 回看 | 有无没需求却走重的格 | 退回对应入口 | 保持 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定测量对象与共视条件

先确认被测物是什么、两相机能否同时看清同一块标定板、要不要并入红外相机、要不要覆盖全周，把需求记清楚，别凭印象选入口。

### 按需求分型选方式

按常规单测头、不共视、加红外、全周拼接四类落位，选到对应入口，别往复杂里多走一格，也别少走一格。

### 核对布场与关键照片

常规备 15~20 张多角度图；不共视备共同照片与两点间已知距离；加红外备三相机共视图；全周备 4 组测头与相邻公共部分，逐项确认齐备。

### 按方式完成标定与解算

分别完成常规一次解算、外部导入两段、红外两步统一坐标系或 360° 三步拼接，参数按方式记录，不混用别的入口。

### 复核是否属于配置过剩

回头检查有没有哪一格前提不成立却先走了；有就退回对应入口，把多余步骤去掉，再复算一次。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 提供四种入口，但入口多不等于每场试验都要走完。常规、外部导入、红外融合与 360° 共用一套坐标系输出，切换的是参数建立方式，不是测量原理；把需求判清楚，多数试验停在常规这一格就够。成立条件：先判明共视条件、是否并入红外相机、是否覆盖全周，再按对应方式备齐标定板图像、共同照片、公共视野图或相邻测头公共部分。边界是：配置判断只回答够不够用，不替代标定本身的质量校核；入口选对了，标定结果较差时仍要让系统排除偏差较大的图片并复算。配置过剩的情形前面已列了三种，本质上都是需求没到、流程先走重，多出来的相机、照片与计算环节属于不必要的投入，做完了也不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 双目能共视时还需要外部导入吗？

不必。常规立体标定一次就能解出内外参与相对位姿，外部导入是为共视不成立准备的，硬走只是多一段外参步骤，前提并没有变化。

### 什么时候红外融合才算用得上？

测量确实要把红外相机并入双目、且三相机能留出一张公共视野照片时才用得上；否则两步坐标系统一没有对象可并，白留一张共视图。

### 局部测量上 360° 多测头值不值？

不值。4 组测头与三步拼接是为 360° 圆柱全周准备的，局部弧面用常规路线即可，多出来的配置属于配置过剩，单组测头覆盖得了就不必换入口。

<a id="chinese-section-14"></a>

## 结语

四种方式按需求排，不按复杂度排。能共视就常规，不共视就外部导入，要并红外才融合，要全周才上四测头；单测头够用时，往复杂里多走的那几格就是配置过剩。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Choosing among the four calibration approaches: when one head suffices, what counts as excess

## Contents

- [Executive answer](#english-section-1)
- [Capability boundaries of the four approaches](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Requirement types and a selection matrix](#english-section-4)
- [When conventional calibration alone is enough](#english-section-5)
- [When infrared fusion is worth it](#english-section-6)
- [When the 360-degree route is necessary](#english-section-7)
- [Three typical cases of configuration excess](#english-section-8)
- [Weighing cost against benefit](#english-section-9)
- [A decision checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Choosing a calibration approach heavier than the demand turns extra steps into configuration excess, not into accuracy. Calibration is short, yet its influence on accuracy can exceed 50%. Conventional stereo calibration needs both cameras to see one target, with 15 to 20 images for 3D-DIC; external-parameter import covers the case where they cannot; infrared fusion needs one three-camera common-view photo and two steps; the 360-degree route uses 4 heads in three steps.

<a id="english-section-2"></a>

## Capability boundaries of the four approaches

Conventional stereo calibration solves intrinsics, extrinsics and relative pose when the two cameras share a target, with 15 to 20 images. External-parameter import supplies extrinsics when that shared view fails, from one shared photo and a known distance. Infrared fusion brings a third camera into one frame, needing a three-camera common-view photo. The 360-degree route covers a full cylinder and stitches data.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Approach | Configuration point |
|---|---|---|
| Same target seen by both cameras | Conventional stereo | 15 to 20 images for 3D-DIC |
| No shared view, restricted field | External-parameter import | Separate intrinsics, photo and distance |
| Infrared camera joins the pair | Infrared fusion | 15 to 20 steps, common view, two steps |
| Full 360-degree cylinder | 360-degree multi-view | 4 heads, three steps |
| Special imaging | Matching model | Short-focus, large-sensor, glass or water, macro |

The four entries share one coordinate output and differ in preconditions.

<a id="english-section-4"></a>

## Requirement types and a selection matrix

Demand falls into four types: routine single head, no shared view, an added infrared camera, and full-circumference stitching. Each maps to one entry.

| Type | Trigger | Approach | Key precondition |
|---|---|---|---|
| Routine single head | Same target seen by both cameras | Conventional stereo | One imaging pass, 15 to 20 images |
| No shared view | No common clear target | External-parameter import | Shared photo and known distance |
| Added infrared | Infrared camera joins the pair | Infrared fusion | Three-camera common-view photo |
| Full stitching | Covers a 360-degree cylinder | 360-degree multi-view | Shared part of adjacent heads |

<a id="english-section-5"></a>

## When conventional calibration alone is enough

When both cameras see one target, no infrared camera joins, and no full circumference is needed, conventional stereo calibration suffices. Capture 15 to 20 multi-angle images, solve intrinsics, extrinsics and relative pose at once, and let the system drop images with large deviation when results are poor.

| Condition | Holds | Handling |
|---|---|---|
| Same target seen by both cameras | Yes | Conventional stereo |
| Infrared camera in the same test | No | No infrared fusion |
| Full circumference needed | No | No 4 heads |
| Special imaging condition | Depends | Switch to its model |
| Poor results | Depends | Automatic screening |

<a id="english-section-6"></a>

## When infrared fusion is worth it

Infrared fusion is worth doing when an infrared camera truly joins the stereo pair and the three cameras can leave one common-view photo. Marking follows the normal procedure with 15 to 20 steps and at least 5 images; import the stereo images and move the frame onto the common view, then import the infrared images and unify into the same frame.

| Judgement | Worth doing | Not needed |
|---|---|---|
| Infrared camera joins the pair | Yes | No |
| Three-camera common-view photo exists | Yes | No |
| Two-step frame unification possible | Yes | No |
| Stereo-only measurement | No | Yes |

<a id="english-section-7"></a>

## When the 360-degree route is necessary

The 360-degree route is necessary when the object is a 360-degree cylinder, one head cannot cover it, and four data sets must form the full circumference. Then 4 heads run three steps: calibrate each apart, derive parameters between adjacent heads, and let the heads shoot apart before stitching in 3D Fusion.

| Judgement | Use 360-degree | Stay conventional |
|---|---|---|
| Full 360-degree cylinder | Yes | No |
| One head cannot cover it | Yes | No |
| Adjacent heads share a part | Yes | No |
| Only a local arc | No | Yes |

<a id="english-section-8"></a>

## Three typical cases of configuration excess

Three shapes recur. First, taking the external-import route when the two cameras clearly share a target. Second, laying out a three-camera common view and two-step unification with no infrared camera in the test. Third, using 4 heads and three-step stitching for a local area.

| Case | Extra part | Why it is redundant |
|---|---|---|
| Import with a shared view | One extrinsic stage | Conventional solving covers it |
| Fusion without infrared | Camera and two steps | Nothing to join |
| Four heads for a local area | Heads, pairwise work, stitching | One head already covers it |
| Common point | Cameras, photos, computation | Demand never asked for it |

<a id="english-section-9"></a>

## Weighing cost against benefit

Judge not by which flow is more elaborate, but by whether the extra steps answer a demand from the object. If conventional calibration suffices, stop there; move one entry further only for a missing shared view, an added infrared camera or full-circumference stitching.

| Demand | Steps needed | What one more entry gives | Judgement |
|---|---|---|---|
| Routine shared view | 15 to 20 images, one solve | Nothing | Stop at conventional |
| No shared view | Shared photo and distance | Extrinsics can be built | Worth it |
| Added infrared | Common view and two steps | One frame for three cameras | Depends |
| Full circumference | 4 heads and three steps | Covers the 360-degree cylinder | Depends |

<a id="english-section-10"></a>

## A decision checklist

Ask four questions in order: is there a shared view, is an infrared camera needed, is full circumference needed, and is imaging special.

| Order | Question | If yes | If no |
|---|---|---|---|
| Shared view | Both cameras see one target | Conventional stereo | External import |
| Infrared | Infrared camera joins | Infrared fusion | Keep stereo |
| Circumference | Covers a 360-degree cylinder | 360-degree multi-head | One head suffices |
| Imaging | Special condition | Switch to its model | Keep the standard model |
| Review | Any entry taken without demand | Step back | Keep |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the object and shared view

Identify the object, whether both cameras see one target, and whether an infrared camera or full circumference is needed.

### Select the approach by demand type

Map the case to routine single head, no shared view, added infrared or full stitching.

### Check layout and key photos

Prepare 15 to 20 multi-angle images conventionally, a shared photo and known distance for import, a three-camera common view for infrared, or 4 heads with shared parts for full circumference.

### Calibrate and solve by approach

Run one conventional solve, the two import stages, the two infrared steps, or the three 360-degree steps.

### Review for configuration excess

Check whether any entry was taken without its precondition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC offers four entries, but that does not mean every test must walk all of them. The four routes share one coordinate output. Preconditions: judge the shared view, whether an infrared camera joins, and whether full circumference is needed, then prepare the matching target images, shared photo, common-view photo or shared head region. Boundary: a configuration judgement answers only whether the setup suffices, and does not replace quality checks on calibration itself; even with the right entry, poor results still call for dropping deviating images and recomputing. Running heavier flows without the demand is configuration excess.

<a id="english-section-13"></a>

## Frequently asked questions

### Is external import still needed when both cameras share a view?

No. Conventional stereo calibration solves intrinsics, extrinsics and relative pose in one pass; import exists for a missing shared view.

### When is infrared fusion actually useful?

When an infrared camera truly joins the stereo pair and the three cameras can leave one common-view photo; otherwise the two-step frame unification has nothing to join.

### Is the 360-degree multi-head route worth it for a local measurement?

No. Four heads and three-step stitching are meant for a full 360-degree cylinder; a local arc uses the conventional route.

<a id="english-section-14"></a>

## Conclusion

Order the four approaches by demand, not by complexity. Share a view and stay conventional; lose it and use import; add infrared only to fuse; go multi-head only for full circumference.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
