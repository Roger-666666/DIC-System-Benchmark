# 先校准再谈精度：高速 DIC 的标定、固定参考点与自适应运动补偿

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高速试验里，标定不是试验前花十分钟走个流程，而是决定数据能不能用的第一道关。这篇把内参、外参、畸变三笔账，试验前后的动态与静态校准，固定参考点的实时补偿，以及冲击载荷下的自适应运动补偿讲清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么高速试验的标定更麻烦](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [内参、外参、畸变：三笔账](#chinese-section-4)
- [试验前后：动态校准与静态校准](#chinese-section-5)
- [固定参考点：过程中的实时补偿](#chinese-section-6)
- [冲击载荷下的自适应运动补偿](#chinese-section-7)
- [测量成立的前提](#chinese-section-8)
- [边界：标定管不到的部分](#chinese-section-9)
- [校准与补偿的分工](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高速 DIC 的精度不是在解算阶段算出来的，而是在试验前标出来、在试验中补出来的。相机内参、外参、畸变决定了三维坐标的基准，基准一偏，后面算得再快也是整齐地错；高速试验里支架受冲击、试样高速变形、环境温度变化，都会让基准在过程中漂移，所以标定要分试验前后两次，必要时用固定参考点做实时补偿；冲击载荷下相机与试样的相对关系变化更剧烈，还要叠加自适应运动补偿。标定、参考点、自适应补偿这三层缺一层，微秒级应变场的可信度就要打折扣。反过来说，准静态试验按常规流程标定一次就够，堆上实时补偿反而是多余。

<a id="chinese-section-2"></a>

## 为什么高速试验的标定更麻烦

| 麻烦 | 来源 | 影响 |
|---|---|---|
| 时间窗口短 | 过程只有微秒到毫秒级 | 试验中没机会停下来重标 |
| 冲击扰动 | 冲击波、后坐力让支架微动 | 外参在试验中漂移 |
| 视场受限 | 高速镜头视场小、景深浅 | 标定板摆放受限 |
| 环境变化 | 温度、振动、粉尘 | 畸变与亮度变化 |

常规 DIC 试验，标定板摆好、拍一组图、算一遍，十分钟搞定，试验过程中相机稳稳当当。高速试验不一样：冲击台一响，支架跟着抖，相机与试样的相对位置可能挪了一点点；过程只有微秒量级，想中途停下来重标根本不现实；高速镜头视场窄、景深浅，标定板还不一定放得进去。这些因素叠在一起，决定了高速试验的标定必须前后夹住、中间盯住。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 三维坐标基准 | 内参、外参、畸变标定 | 坐标与尺度可信 |
| 试验中漂移可控 | 固定参考点实时补偿 | 漂移被拉回 |
| 冲击下精度 | 自适应运动补偿 | 位移测量更稳 |
| 标定时机 | 试验前后动态或静态校准 | 基准可追溯 |
| 窄视场可标 | 小尺寸标定板、快拆支架 | 小视场也能铺满 |

配置的顺序是先基准、再过程、后冲击。先用标定把内参、外参、畸变定下来，这一步是所有后续计算的底座；再在试验中布固定参考点，把过程中的漂移盯住；最后针对冲击载荷上自适应补偿。跳过第一步直接谈补偿，补偿量本身就没有参照，越补越乱。

<a id="chinese-section-4"></a>

## 内参、外参、畸变：三笔账

| 参数 | 描述什么 | 标不准的后果 |
|---|---|---|
| 内参 | 焦距、主点、像元尺度 | 尺度整体偏 |
| 外参 | 两台相机的相对位置与姿态 | 三维坐标错位 |
| 畸变 | 镜头的径向与切向变形 | 视场边缘弯曲 |
| 同步参数 | 触发延迟与帧对应 | 帧间错配 |

这三笔账要分开理解。内参描述相机自身的成像几何，焦距、主点、像元尺度定下来，像素才能换算成毫米；外参描述两台相机之间的相对位置与姿态，是双目三角测量的基础；畸变描述镜头把直线拍弯的程度，视场边缘最明显。高速镜头为了进光量往往光圈大、视场窄，畸变与景深的影响更集中，标定时要把标定板铺满有效视场，不能只拍中间一小块。

<a id="chinese-section-5"></a>

## 试验前后：动态校准与静态校准

| 时机 | 方式 | 作用 |
|---|---|---|
| 试验前 | 静态校准 | 定下初始内参、外参、畸变 |
| 试验前 | 动态校准 | 在实际运动状态下复核 |
| 试验后 | 静态校准 | 检查基准是否漂移 |
| 试验后 | 动态校准 | 复核冲击后的状态 |

静态校准是把标定板放在视场里，相机不动，拍一组图像解算参数；动态校准是在实际运动或加载状态下复核，看参数在真实工况下还成不成立。高速试验推荐前静后静、必要时加动的组合：试验前做一次静态校准定基准，试验后再做一次看漂移；如果冲击强烈、支架可能移位，试验前加一次动态校准，把工况下的真实状态也记下来。校准结果要存档并与试验数据绑定，出了问题能回头查。

<a id="chinese-section-6"></a>

## 固定参考点：过程中的实时补偿

| 做法 | 原理 | 适用 |
|---|---|---|
| 视场内放固定标记点 | 参考点不随试样变形 | 长时程采集 |
| 参考点参与解算 | 用其位移反推相机漂移 | 支架可能微动时 |
| 参考点实时补偿 | 逐帧修正坐标基准 | 冲击、振动工况 |
| 参考点复核 | 检查参考点自身是否稳定 | 试验前后对比 |

固定参考点的思路很朴素：在视场里放几个不随试样变形的点，它们理论上应该一动不动，如果解算出来动了，那多半是相机或支架在动。把这些点的位移当作漂移量，逐帧从全场位移里减掉，就是实时补偿。参考点要固定在刚性基底上，不能贴在试样表面，也不能放在会反光或易被遮挡的位置；数量不用多，但要在视场里分布开，覆盖不同区域。

<a id="chinese-section-7"></a>

## 冲击载荷下的自适应运动补偿

| 现象 | 成因 | 补偿思路 |
|---|---|---|
| 支架后坐 | 冲击反力推动相机 | 按冲击时序修正基准 |
| 视场微移 | 相机与试样相对位移 | 逐帧估计并扣除 |
| 局部失配 | 高速变形导致散斑变化 | 自适应调整相关窗口 |
| 漂移累积 | 多次冲击叠加 | 分段校准、分段补偿 |

冲击载荷和普通振动不一样，它是一次性、大幅值、极短的作用，支架在几毫秒内被推一下再回弹，相机与试样的相对位置在过程前后可能完全不同。自适应运动补偿要做的，是在这种非稳态条件下把每一帧的坐标基准重新对齐：先用参考点或背景特征估计整体位移，再从全场位移中扣除；同时根据局部散斑的变化调整相关窗口，避免大变形区域失配。补偿算法也有前提，它建立在整体运动能从背景或参考点估计出来之上。

<a id="chinese-section-8"></a>

## 测量成立的前提

标定与补偿要成立，有几条前提。标定板要铺满有效视场，图像清晰、无运动模糊，标定时的光圈、焦距、对焦距离与试验一致；参考点要刚性固定、不被遮挡；试验前后两次校准的环境条件要尽量一致；补偿算法要有足够的背景特征或参考点可用。任何一条不满足，校准参数或补偿量就会带进系统误差，而这种误差往往表现为整体偏移或缓慢漂移，不容易在单帧上看出来。

<a id="chinese-section-9"></a>

## 边界：标定管不到的部分

标定管的是坐标基准与镜头几何，管不了曝光拖影、管不了散斑脱落、管不了遮挡。试验中相机被碎片打中、镜头被闪光过曝，这些属于成像问题，补偿算法救不回来。参考点自身如果松动或被遮挡，补偿量会跟着错；冲击过大导致相机明显移位，超出补偿算法的估计范围，只能重做试验。还有一点常被忽略：标定与补偿都会让处理链路变长，任何一步参数设错，都会以系统误差的形式留在结果里。

<a id="chinese-section-10"></a>

## 校准与补偿的分工

标定、参考点、自适应补偿，三者不是越多越好。标定解决基准对不对，参考点解决过程中漂不漂，自适应补偿解决冲击下跑不跑。如果试验是准静态或低速，支架纹丝不动，参考点与自适应补偿就是多余；如果冲击很小、支架刚性足够，静态校准加试验后复核就能交代清楚，不必上实时补偿；只有冲击强、过程短、支架可能微动的工况，三者叠起来才划算。配置前先问一句：这次的漂移风险到底有多大？

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定基准

按试验的光圈、焦距与距离做静态校准，铺满视场，解出内参、外参、畸变。

### 2. 布参考点

在刚性基底上布置固定参考点，避开反光与遮挡，确认其不随试样变形。

### 3. 复核同步

核对双相机触发延迟与帧对应，确认同步状态稳定后再进入正式试验。

### 4. 冲击补偿

对冲击工况启用自适应运动补偿，用参考点估计整体位移并逐帧扣除。

### 5. 后校准与归档

试验后重做静态校准，对比前后基准，记录漂移量并归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在精度这条链上，XTDIC 三维全场应变测量系统承担的是把基准钉住、把漂移拉回的工作：试验前后各做一次动态或静态校准，确定内参、外参、畸变；视场里布固定参考点，逐帧估计并补偿相机或支架的微动；冲击工况下叠加自适应运动补偿，把冲击载荷带来的位移偏差修回去。它适用于冲击、侵彻、碰撞这类过程极短、支架可能微动的场景。成立条件有三条：标定板能铺满有效视场，参考点刚性固定且不被遮挡，整体运动可以从背景或参考点估计出来。

不过边界也得划出来：如果试验是准静态或低速加载，支架不会动，固定参考点与自适应补偿就属于配置过剩，做一次静态校准、试验后复核一遍即可，多上的补偿环节不划算。如果冲击大到相机明显移位，或参考点被碎片打飞、被闪光盖住，补偿算法也没有可靠的输入。这套配置解决的是基准漂移，不是成像缺陷。

<a id="chinese-section-13"></a>

## 常见问答

### 试验前标定一次还不够吗？

对常规准静态试验通常够用。高速试验里支架可能受冲击微动，建议试验前后各标一次，用两次结果的差异判断基准是否漂移。

### 固定参考点要放几个、放在哪？

数量不必多，关键在分布：放在刚性基底上，避开反光与易遮挡位置，覆盖视场不同区域，便于判断是整体漂移还是局部变形。

### 自适应运动补偿能替代标定吗？

不能。补偿是在标定基准之上做修正，基准本身不准，补偿只会把偏差一起放大。先标定，再谈补偿。

<a id="chinese-section-14"></a>

## 结语

高速 DIC 的精度，一半在标定，一半在补偿，剩下那一半靠成像本身撑住。内参、外参、畸变把基准钉牢，试验前后的两次校准看住漂移，固定参考点把过程中的微动逐帧拉回，自适应运动补偿处理冲击带来的非稳态偏差。四件事按顺序做，微秒级应变场才敢写进报告；如果试验本来就慢、支架本来就不动，就按常规流程来，不必为了"高速"两个字把补偿堆满。

<a id="chinese-section-15"></a>

## 参考资料

[高速 DIC 动态测量系统与微秒级应变场捕捉](https://www.xtop3d.com/faqdetail/gsdtcel.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Calibrate first, then talk accuracy: calibration, fixed reference points and adaptive compensation

## Contents

- [Executive answer](#english-section-1)
- [Why calibration is harder in high-speed tests](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Intrinsics, extrinsics and distortion: three accounts](#english-section-4)
- [Before and after the test: dynamic and static calibration](#english-section-5)
- [Fixed reference points for live compensation](#english-section-6)
- [Adaptive motion compensation under impact loading](#english-section-7)
- [Premises for a valid measurement](#english-section-8)
- [Boundaries: what calibration cannot cover](#english-section-9)
- [Dividing work between calibration and compensation](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Accuracy in high-speed DIC is calibrated before the test and compensated during it, not produced by the solver. Intrinsics, extrinsics and distortion set the 3D reference; once it shifts, fast solving only delivers a tidy error. Calibration brackets the test, reference points watch drift, adaptive compensation handles impact. Quasi-static tests need one routine calibration; live compensation there is redundant.

<a id="english-section-2"></a>

## Why calibration is harder in high-speed tests

| Difficulty | Source | Impact |
|---|---|---|
| Short window | Event lasts microseconds to milliseconds | No time to recalibrate |
| Shock disturbance | Shock waves, recoil move mounts | Extrinsics drift mid-test |
| Narrow view | Small field, shallow depth | Target placement limited |
| Environment | Temperature, vibration, dust | Distortion and brightness change |

An ordinary DIC test calibrates in minutes while cameras sit still. High-speed tests differ: when the impact rig fires, mounts shake and camera-to-specimen geometry shifts. With a microsecond event, stopping to recalibrate is impossible. Fast lenses have narrow fields, so calibration must bracket the test.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| 3D coordinate reference | Intrinsics, extrinsics, distortion | Trustworthy scale |
| Drift control mid-test | Fixed reference points | Drift pulled back |
| Accuracy under impact | Adaptive motion compensation | Steadier displacement |
| Calibration timing | Dynamic or static around test | Traceable reference |
| Narrow-view calibration | Small target, quick-release mount | Full field coverage |

Order runs reference, process, impact. Calibration fixes intrinsics, extrinsics and distortion as the base of every calculation. Reference points watch drift during the test, adaptive compensation addresses impact. Skipping the base leaves compensation nothing to refer to.

<a id="english-section-4"></a>

## Intrinsics, extrinsics and distortion: three accounts

| Parameter | Describes | If inaccurate |
|---|---|---|
| Intrinsics | Focal length, principal point, pixel scale | Global scale bias |
| Extrinsics | Relative position and attitude | Shifted 3D coordinates |
| Distortion | Radial and tangential lens error | Curved field edges |
| Sync parameters | Trigger delay and frame pairing | Frame mismatch |

Keep the three accounts separate. Intrinsics describe each camera's geometry; once focal length, principal point and pixel scale are fixed, pixels convert to millimetres. Extrinsics describe relative position and attitude, the basis of stereo triangulation. Distortion bends straight lines at field edges; fast lenses concentrate it, so fill the field.

<a id="english-section-5"></a>

## Before and after the test: dynamic and static calibration

| Timing | Mode | Function |
|---|---|---|
| Before test | Static calibration | Sets initial parameters |
| Before test | Dynamic calibration | Checks under real motion |
| After test | Static calibration | Detects reference drift |
| After test | Dynamic calibration | Reviews post-impact state |

Static calibration places a target in the field with cameras still and solves parameters from images. Dynamic calibration checks them under real motion or loading. High-speed tests favour static before and after, adding dynamic when needed. Archive calibration results with test data.

<a id="english-section-6"></a>

## Fixed reference points for live compensation

| Practice | Principle | Use |
|---|---|---|
| Markers in the field | Points do not deform with specimen | Long acquisitions |
| Points in the solution | Their motion reveals camera drift | Mounts may move |
| Live compensation | Correct reference frame per frame | Shock and vibration |
| Reference check | Verify markers stay stable | Before-and-after comparison |

The idea is simple. Place points in the field that do not deform with the specimen; if the solution shows movement, the camera or mount is moving. Treat their displacement as drift and subtract it frame by frame. Points must sit on a rigid base, away from glare or occlusion.

<a id="english-section-7"></a>

## Adaptive motion compensation under impact loading

| Effect | Cause | Compensation |
|---|---|---|
| Mount recoil | Impact reaction pushes cameras | Correct reference by shock timing |
| Field shift | Camera-to-specimen motion | Estimate and subtract per frame |
| Local mismatch | Fast deformation changes speckle | Adapt correlation windows |
| Accumulated drift | Repeated impacts add up | Calibrate and compensate in segments |

Impact loading is one large, very short push that recoils within milliseconds. Adaptive motion compensation realigns each image's reference frame, estimating global motion from reference points or background features and subtracting it, while adapting correlation windows to local speckle. Its premise: global motion must be estimable.

<a id="english-section-8"></a>

## Premises for a valid measurement

Calibration and compensation depend on premises. The target must fill the valid field, images must be sharp, and aperture, focal length and focus distance must match the test. Reference points must be rigid and visible, conditions before and after calibration similar, and the algorithm needs enough features. Miss one and systematic error enters as global offset or slow drift.

<a id="english-section-9"></a>

## Boundaries: what calibration cannot cover

Calibration covers the coordinate reference and lens geometry, not motion smear, peeling speckle or occlusion. A camera struck by debris or a lens washed out by flash is an imaging problem compensation cannot repair. Loose or occluded reference points corrupt corrections; shock beyond the algorithm's range means repeating the test. Wrong parameters leave systematic error in the result.

<a id="english-section-10"></a>

## Dividing work between calibration and compensation

Calibration, reference points and adaptive compensation are not a case of more being better. Calibration answers whether the reference is right, reference points whether it drifts, adaptive compensation whether impact pushes it off. For slow tests with steady mounts, reference points and adaptive compensation are unnecessary. Stack all three only where shock is strong and mounts may move.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the reference

Run static calibration at the test aperture, focal length and distance, filling the field to solve intrinsics, extrinsics and distortion.

### 2. Place reference points

Mount fixed markers on a rigid base, away from glare and occlusion, and confirm they do not deform with the specimen.

### 3. Review synchronisation

Check trigger delay and frame pairing between the two cameras before starting the formal test.

### 4. Compensate for impact

Enable adaptive motion compensation for impact cases, estimating global motion from reference points and subtracting it per frame.

### 5. Post-calibrate and archive

Repeat static calibration after the test, compare references, record drift and archive the results.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In the accuracy chain, XTDIC full-field strain measurement pins the reference and pulls drift back. Dynamic or static calibration before and after the test fixes intrinsics, extrinsics and distortion; fixed reference points estimate and compensate mount micro-motion frame by frame; adaptive compensation under impact corrects shock-induced bias. It suits short, fast tests where mounts may move. Three conditions hold: the target fills the field, markers stay rigid and visible, global motion is estimable.

The boundaries are clear. For quasi-static or slow loading with steady mounts, reference points and adaptive compensation are excessive; one static calibration plus a post-test check costs less. If shock shifts the camera beyond the estimation range, or markers are knocked away or washed out, compensation has no reliable input.

<a id="english-section-13"></a>

## Frequently asked questions

### Is one calibration before the test enough?

Usually for routine quasi-static tests. In high-speed tests mounts may shift under shock, so calibrate before and after and compare the two results to judge drift.

### How many reference points are needed, and where?

Few are needed, but spread matters: on a rigid base, away from glare and occlusion, covering different field regions to separate global drift from local deformation.

### Can adaptive compensation replace calibration?

No. Compensation corrects on top of a calibrated reference. With a biased reference it amplifies the bias. Calibrate first, then compensate.

<a id="english-section-14"></a>

## Conclusion

Accuracy in high-speed DIC is half calibration, half compensation, with imaging holding the rest. Intrinsics, extrinsics and distortion pin the reference; calibration before and after watches drift; reference points pull mid-test micro-motion back; adaptive compensation handles impact bias. For slow tests with steady mounts, the routine flow is enough.

<a id="english-section-15"></a>

## References

[High-speed DIC dynamic measurement and microsecond strain capture](https://www.xtop3d.com/faqdetail/gsdtcel.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
