# 红外相机与双目怎么标在一起：三相机共视那一步

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三相机共视是怎么要求的](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [拍 15~20 步、最少 5 张](#chinese-section-4)
- [两步计算怎么走](#chinese-section-5)
- [公共视野那张的作用](#chinese-section-6)
- [失败信号与处置](#chinese-section-7)
- [坐标系一致性检查](#chinese-section-8)
- [与普通标定有什么不同](#chinese-section-9)
- [采图与计算清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

红外相机要并进双目系统，关键不在多拍几张，而在有没有那张三相机共视的标定板照片。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力可能超过 50%。红外相机标定的标记与正常标定过程一样，拍 15~20 步图片、最少 5 张；多出来的硬要求是至少有一张标定板照片拍在三个相机——双目相机加红外相机——的公共视野中。计算分两步：先导入双目相机图片，把坐标系调整到三相机同时拍照那张图上计算；再导入红外相机图片，把坐标系统一至同一坐标系计算，三个相机就标在一起了。共视那张是整套做法的支点。

<a id="chinese-section-2"></a>

## 三相机共视是怎么要求的

三个相机指双目相机加红外相机。所谓公共视野，是同一块标定板同时落进这三台相机的画面里，而且那一张照片要被单独留下来，作为后面两步计算的基准。这不是多一台相机、多拍一组图那么简单：双目自己有双目的坐标系，红外相机自己有红外的坐标系，两边若没有同一时刻、同一块板的共同观测，就找不到把它们对齐的依据。布置时先确定三台相机能同时看到哪块区域，再把标定板摆进去；共视区域找不出来，后面两步就无从算起。这条要求与采图数量无关，拍得再多也替代不了那一张。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应做法 | 配置要点 |
|---|---|---|
| 红外相机并入双目 | 红外相机融合标定 | 三个相机留一张公共视野照片 |
| 标记与采图 | 与正常标定过程一样 | 拍 15~20 步、最少 5 张 |
| 坐标系对齐 | 两步计算 | 先双目、后红外，统一坐标系 |
| 基准照片 | 三相机同时拍照那张 | 坐标系调整到这张图上计算 |
| 结果 | 三个相机标在一起 | 共用同一坐标系 |

被测对象都是 XTDIC 系统，红外相机是并入双目，不是另起一套测量链。

<a id="chinese-section-4"></a>

## 拍 15~20 步、最少 5 张

红外相机的标记方式与正常标定过程一样，采图按 15~20 步走，最少 5 张。步数说的是标定过程中的姿态与位置变化，张数说的是实际留下的图像；两者都要满足，别把最少 5 张理解成只拍这一点就够。多姿态的意义与常规标定一致：让标定板在不同位置、不同倾角下都进入画面。在这批图里，要专门确认至少一张落在三相机公共视野中，并把这张标出来，供两步计算调用。其余图片按正常流程处理即可，不必为红外相机另设一套标记。

| 项目 | 要求 | 说明 |
|---|---|---|
| 标记方式 | 与正常标定过程一样 | 不另设标记 |
| 采图步数 | 15~20 步 | 姿态与位置铺开 |
| 最少张数 | 5 张 | 不少于这个数 |
| 共视图 | 至少一张 | 三相机公共视野 |
| 共视图用途 | 坐标系基准 | 两步计算都对着它 |

<a id="chinese-section-5"></a>

## 两步计算怎么走

两步计算的顺序不能颠倒。第一步导入双目相机图片，把坐标系调整至三相机同时拍照那张图上计算，也就是先把双目这一侧的参数，落到共视图所在的坐标系里。第二步再导入红外相机图片，把坐标系统一至同一坐标系计算。两步做完，三个相机标在一起。换句话说，第一步定基准，第二步并进来；红外那一侧不是独立算完再拼，而是在同一个坐标系里被解算出来。顺序错了，双目与红外就会各留一套坐标，后面拼接无从谈起。

| 步骤 | 导入内容 | 坐标系动作 | 结果 |
|---|---|---|---|
| 第一步 | 双目相机图片 | 调整到三相机共视那张图所在坐标系 | 双目参数落到公共坐标系 |
| 第二步 | 红外相机图片 | 统一至同一坐标系计算 | 红外相机并入 |
| 汇合 | 三组参数 | 同一坐标系 | 三个相机标在一起 |

<a id="chinese-section-6"></a>

## 公共视野那张的作用

共视那张图在流程里只承担一件事：给坐标系一个共同的落点。第一步调整到三相机同时拍照那张图上计算，调整的目标就是它；第二步统一至同一坐标系，统一的参照也是它。少了这张，第一步就没有可调整的目标，第二步也没有可统一的对象，双目与红外只能各自算各自的。它不必是姿态最好看的一张，但必须是三台相机都拍到标定板、且能用于计算的那一张。采图时把它单独留出来，比事后在一堆图里翻找省事。

| 环节 | 共视图的角色 | 缺失后果 |
|---|---|---|
| 第一步 | 坐标系调整的目标 | 双目参数无落点 |
| 第二步 | 坐标系统一的参照 | 红外侧无对齐对象 |
| 汇合 | 三组参数的共同基准 | 三个相机标不到一起 |
| 采图 | 需单独确认并留出 | 补拍普通图无效 |

<a id="chinese-section-7"></a>

## 失败信号与处置

失败信号集中在两处：一是三相机公共视野里根本没有可用照片，二是两步计算之后坐标系仍对不齐。前者回布场补拍共视图，后者回头核第一步有没有把坐标系调整到共视那张图上、第二步有没有统一到同一坐标系。红外相机单独多采图、或者把第二步提前，都不解决对齐问题。标定结果较差时按常规做法重拍与复算，先把共视条件补齐再谈别的。

| 信号 | 可能原因 | 处置 |
|---|---|---|
| 没有三相机共视图 | 布场时未安排公共视野 | 重摆标定板补拍 |
| 第一步坐标系没落对 | 未调整到共视那张图 | 重新按共视图计算 |
| 第二步仍各算各的 | 未统一至同一坐标系 | 重做第二步 |
| 红外图多但拼不上 | 把采图数量当成对齐手段 | 回到共视那张基准 |

<a id="chinese-section-8"></a>

## 坐标系一致性检查

检查的问题很朴素：三个相机是不是真的落在同一套坐标里。看第一步的坐标系是否以共视图为准，看第二步红外图片是否被统一到同一坐标系，再看三组参数能否一起被调用。只要有一组还留在自己的坐标系里，三个相机标在一起就没成立。这一步不做，后面的数据拼接会把两套坐标当成一套用。

| 检查项 | 看什么 | 不通过怎么办 |
|---|---|---|
| 基准 | 是否以三相机共视图为准 | 回到第一步重算 |
| 双目侧 | 是否落到公共坐标系 | 重新调整坐标系 |
| 红外侧 | 是否统一至同一坐标系 | 重做第二步 |
| 汇合 | 三组参数能否共用 | 补齐共视条件重算 |

<a id="chinese-section-9"></a>

## 与普通标定有什么不同

与常规双目标定比，红外融合多出来的不是算法层级，而是两件事：一张三相机共视图，和一次坐标系统一。标记方式、采图步数与正常标定过程一样，双目那一侧的计算也照常；差别在于要把第三个相机拉进同一个坐标系，所以要按两步走。常规标定只管双目相对位姿，红外融合还要回答红外相机相对这套坐标在哪。

| 对比项 | 常规双目标定 | 红外相机融合标定 |
|---|---|---|
| 相机 | 双目 | 双目加红外相机 |
| 共视要求 | 两相机同时看清标定板 | 至少一张三相机公共视图 |
| 计算 | 一次立体标定 | 分两步统一坐标系 |
| 坐标系 | 双目一套 | 三个相机同一套 |
| 标记与采图 | 正常过程 | 与正常过程一样 |

<a id="chinese-section-10"></a>

## 采图与计算清单

把整条流程收成清单，逐项打勾即可：布场先看公共视野，采图留出共视图，计算按两步顺序，最后核对坐标系。任何一项没落实，就回到那一项，不必整条重来。

| 序号 | 项目 | 确认 |
|---|---|---|
| 布场 | 三相机存在公共视野 | 是或否 |
| 采图 | 15~20 步、最少 5 张 | 是或否 |
| 共视图 | 至少一张且可用 | 是或否 |
| 第一步 | 双目调整到共视图坐标系 | 是或否 |
| 第二步 | 红外统一至同一坐标系 | 是或否 |
| 汇合 | 三个相机标在一起 | 是或否 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 布置三相机公共视野

先确定双目相机与红外相机能同时看到哪块区域，把标定板摆进去，确认有一张照片落在三相机公共视野中。

### 按标记流程采图

标记与正常标定过程一样，拍 15~20 步图片、最少 5 张，姿态铺开，并把共视那张单独留出来。

### 导入双目图片并调整坐标系

先导入双目相机图片，把坐标系调整至三相机同时拍照那张图上计算，让双目参数落到公共坐标系。

### 导入红外图片并统一坐标系

再导入红外相机图片，把坐标系统一至同一坐标系计算，使红外相机并入同一套坐标。

### 核对三相机是否在同一坐标系

检查三组参数能否一起被调用；对不齐就回查共视图与两步顺序，重算后再确认。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 把三相机共视那一步做成坐标系统一的操作，而不是额外增加一套独立参数。双目与红外在同一套流程里按两步并入，后续匹配、重建与计算沿用同一坐标系，参数不用来回搬运；红外相机不是被单独标完再硬拼，而是在同一坐标系里解算出来。成立条件：三台相机存在公共视野并留下至少一张可用照片，标记与采图按正常过程完成 15~20 步、最少 5 张，两步计算顺序不颠倒。边界是：没有那张公共视野照片，两步计算里的坐标系统一就失去基准，红外相机再多采图也并不到同一坐标系。配置过剩的情形也存在——测量只需要双目、根本用不上红外相机，却按三相机流程布场采图，多出来的一台相机与两步计算属于不必要的投入。

<a id="chinese-section-13"></a>

## 常见问答

### 三相机共视那张照片为什么不能省？

它是两步计算的基准：第一步要把坐标系调整到三相机同时拍照那张图上，第二步要把红外图片统一至同一坐标系。少了这张，两次调整都没有参照，三个相机标不到一起。

### 红外标定最少要拍几张？

拍 15~20 步图片，最少 5 张，标记方式与正常标定过程一样；其中至少一张要落在双目相机与红外相机的公共视野中。

### 只做双目测量时要不要走红外融合？

不必。红外融合是为把红外相机并入双目准备的，双目测量用常规立体标定即可，多布一台相机、多两步计算属于配置过剩。

<a id="chinese-section-14"></a>

## 结语

红外相机并进双目，靠的不是多采图，而是那张三相机共视照片加两步坐标系统一。先留共视图，再按先双目、后红外算，三个相机才落在同一套坐标里。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Calibrating an infrared camera together with the stereo pair: the three-camera common-view step

## Contents

- [Executive answer](#english-section-1)
- [The three-camera common-view requirement](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Capturing 15 to 20 steps with at least 5 images](#english-section-4)
- [The two-step calculation](#english-section-5)
- [Role of the common-view photo](#english-section-6)
- [Failure signals and handling](#english-section-7)
- [Checking coordinate-frame consistency](#english-section-8)
- [How it differs from ordinary calibration](#english-section-9)
- [Capture and computation checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Joining an infrared camera to a stereo system hinges on one target photo in the common field of all three cameras. Calibration is short, yet its influence on accuracy can exceed 50%. Marking follows the normal procedure with 15 to 20 steps and at least 5 images; two steps then unify the frame.

<a id="english-section-2"></a>

## The three-camera common-view requirement

The three cameras are the stereo pair plus the infrared camera. A common field means the same target falls into all three frames at once, and that photo is the reference for the two steps. Without a shared observation, stereo and infrared have no basis for alignment; more images cannot replace that one frame.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Practice | Configuration point |
|---|---|---|
| Infrared camera joins the stereo pair | Infrared fusion calibration | One photo in the three-camera common field |
| Marking and capture | As in the normal procedure | 15 to 20 steps, at least 5 images |
| Frame alignment | Two-step calculation | Stereo first, infrared second |
| Reference photo | The frame all three shot together | Move the frame onto it |
| Result | Three cameras calibrated together | One shared frame |

The object is always the XTDIC system; the infrared camera joins the stereo pair rather than starting a separate chain.

<a id="english-section-4"></a>

## Capturing 15 to 20 steps with at least 5 images

Marking is the same as in the normal calibration procedure, with 15 to 20 steps and at least 5 images. Steps describe pose and position changes, images describe the frames actually kept, and both matter. Among them, confirm that at least one lies in the three-camera common field and set it aside for the two steps.

| Item | Requirement | Note |
|---|---|---|
| Marking | As in the normal procedure | No separate marks |
| Steps | 15 to 20 | Spread pose and position |
| Minimum images | 5 | Not fewer than this |
| Common-view photo | At least one | Three-camera shared field |
| Its use | Frame reference | Used by both steps |

<a id="english-section-5"></a>

## The two-step calculation

The order of the two steps cannot be swapped. First import the stereo images and move the frame onto the photo where all three cameras shot together, placing the stereo parameters in that frame. Then import the infrared images and unify them into the same frame. The three cameras end up calibrated together.

| Step | Imported data | Frame action | Result |
|---|---|---|---|
| First | Stereo images | Adjust to the common-view frame | Stereo parameters on the shared frame |
| Second | Infrared images | Unify into the same frame | Infrared camera joins |
| Merge | Three parameter sets | One shared frame | Three cameras together |

<a id="english-section-6"></a>

## Role of the common-view photo

That photo gives the frame one common landing point. Moving the frame onto the photo where all three shot together aims at it, and unifying into the same frame refers to it as well. Without it the first step has no target and the second no object to align, so stereo and infrared compute apart.

| Link | Role of the photo | If missing |
|---|---|---|
| First step | Target for frame adjustment | No landing point for stereo |
| Second step | Reference for unification | Nothing to align infrared to |
| Merge | Common basis for three sets | Cameras not calibrated together |
| Capture | Confirm and keep it aside | Ordinary extra views do not help |

<a id="english-section-7"></a>

## Failure signals and handling

Two signals dominate: no usable photo in the three-camera common field, or a frame that still does not agree after both steps. Recapture the common view, or check whether the first step moved the frame onto that photo and the second unified into the same frame.

| Signal | Likely cause | Handling |
|---|---|---|
| No common-view photo | No shared field laid out | Reposition the target and recapture |
| First-step frame wrong | Not moved onto the photo | Recompute on the common view |
| Second step still apart | Not unified into the same frame | Redo the second step |
| Many infrared views, no join | Count treated as alignment | Return to the common-view basis |

<a id="english-section-8"></a>

## Checking coordinate-frame consistency

Check that the three cameras are in one frame: the first step uses the common view as its basis, that the infrared images are unified into the same frame, and that all three parameter sets can be called together.

| Check | What to look at | If it fails |
|---|---|---|
| Basis | The three-camera common view | Return to the first step |
| Stereo side | Landed on the shared frame | Readjust the frame |
| Infrared side | Unified into the same frame | Redo the second step |
| Merge | Three sets usable together | Restore the common view and recompute |

<a id="english-section-9"></a>

## How it differs from ordinary calibration

Compared with conventional stereo calibration, infrared fusion adds two things: one three-camera common-view photo and one frame unification. Marking, capture steps and the stereo-side calculation stay normal.

| Aspect | Conventional stereo | Infrared fusion |
|---|---|---|
| Cameras | Stereo pair | Stereo pair plus infrared camera |
| Common view | Same target seen by two | At least one three-camera photo |
| Calculation | One stereo calibration | Two steps unify the frame |
| Frame | One stereo frame | One frame for three cameras |
| Marking and capture | Normal procedure | The same normal procedure |

<a id="english-section-10"></a>

## Capture and computation checklist

Reduce the flow to a checklist: find the shared field, keep the common-view photo, run the two steps in order, then check the frame.

| Item | Check | Confirm |
|---|---|---|
| Layout | Three cameras share a field | Yes or no |
| Capture | 15 to 20 steps, at least 5 images | Yes or no |
| Common view | At least one usable photo | Yes or no |
| First step | Stereo moved onto that frame | Yes or no |
| Second step | Infrared unified into the same frame | Yes or no |
| Merge | Three cameras calibrated together | Yes or no |

<a id="english-section-11"></a>

## Test implementation workflow

### Lay out the three-camera common field

Find the region all three cameras see, place the target there, and confirm one photo falls in that shared field.

### Capture with the normal marking procedure

Mark as usual, capture 15 to 20 steps with at least 5 images, spread the poses, and keep the common-view photo aside.

### Import stereo images and adjust the frame

Import the stereo images first and move the frame onto the photo where all three shot together.

### Import infrared images and unify the frame

Then import the infrared images and unify them into the same frame, bringing the infrared camera into that coordinate system.

### Verify the three cameras share one frame

Check that all three parameter sets can be called together; if not, revisit the common view and recompute.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC treats the three-camera common view as a frame-unification step rather than a separate parameter set. Preconditions: a shared field with at least one usable photo, marking and capture of 15 to 20 steps with at least 5 images, and the two steps in the right order. Boundary: without that common-view photo, frame unification in the two steps loses its basis, and extra infrared images cannot bring the cameras into one frame. Running a three-camera layout for a stereo-only measurement is configuration excess.

<a id="english-section-13"></a>

## Frequently asked questions

### Why can the three-camera common-view photo not be skipped?

It is the basis of both steps: the first moves the frame onto the photo where all three shot together, and the second unifies the infrared images into the same frame.

### How many images does infrared calibration need at minimum?

Capture 15 to 20 steps with at least 5 images, with marking as in the normal procedure, and at least one must lie in the common field of the stereo pair and the infrared camera.

### Is infrared fusion needed for a stereo-only measurement?

No. Infrared fusion exists to join an infrared camera to the stereo pair; a stereo-only test uses conventional stereo calibration.

<a id="english-section-14"></a>

## Conclusion

Joining an infrared camera rests on one three-camera common-view photo plus two steps of frame unification, not on capturing more images.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
