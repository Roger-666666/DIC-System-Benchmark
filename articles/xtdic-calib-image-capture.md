# 标定图 15~25 张怎么拍：姿态、光圈、反光与刚性固定

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [姿态多样性不等于堆数量](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [15~25 张与 20°~30° 倾斜](#chinese-section-4)
- [光圈 f/5.6~f/11 与统一参数](#chinese-section-5)
- [反光与漫射光源、偏振片](#chinese-section-6)
- [刚性固定与基底材料](#chinese-section-7)
- [采集失败的典型信号](#chinese-section-8)
- [采集中断怎么处理](#chinese-section-9)
- [采集清单与重投影误差的衔接](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

标定图的关键不在张数，而在每张图能不能给解算补上一种新姿态。DIC 算法的理论像素测量精度可达 0.01 像素，可对标定板实测，三维重建误差却达数十微米，应变与位移云图里满是虚假误差；根源多不在图像匹配算法，而在相机标定——它建立像素坐标与现实物理坐标的映射，是全部位移、应变计算的数据基础，而采集图像正是标定的输入。规范可以压成四条：重姿态多样性、不堆数量，15~25 张多角度图像优于数十张近乎相同画面；缩小光圈到 f/5.6~f/11 拓展景深防散焦，标定与试验用统一光圈与对焦参数；用漫射光源或偏振片消反光；标定板与相机支架全程刚性固定。位置上，标定板均匀分布画面中心、四角、边缘，前后左右倾斜 20°~30°，倾角不超过 45°。拍完还要在单相机独立标定里筛删重投影误差过高的图像后重算，再做双目立体标定校验极线误差。以 XTDIC 三维全场应变测量系统为例，采集这一步把板与光学参数一起锁住。

<a id="chinese-section-2"></a>

## 姿态多样性不等于堆数量

采集规范第一条就写着：重姿态多样性，不堆数量。15~25 张多角度图像优于数十张近乎相同的画面。原因并不复杂：行业普遍采用张正友标定算法，多角度拍平面标定板图像，一次解算全部内参、外参、畸变参数；若每张图里板都在同一个位置、同一个角度，约束就集中在画面同一处，别处的畸变与外参没有信息可用。让板均匀分布画面中心、四角、边缘，再配合前后左右倾斜，等于把约束铺到整个画面。

这也是为什么数十张雷同画面不如十几张到位。采集不是凑数交差，而是给解算补信息；每拍一张，先想它比上一张多了哪种姿态。姿态够了，后面的单相机独立标定与双目立体标定才有稳定的输入。板型在这里也有影响：棋盘格靠角点识别，配亚像素优化可到 0.1 像素内定位精度；圆点阵列靠椭圆拟合提圆心，抗光照干扰强，大视场倾斜拍摄时圆投影成椭圆会产生微小系统偏差，需软件补偿。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 多姿态图像输入 | 多角度采集 | 15~25 张，覆盖中心、四角、边缘 |
| 清晰且稳定的成像 | 光圈与对焦统一 | f/5.6~f/11，标定与试验参数一致 |
| 无反光干扰 | 漫射光源或偏振片 | 避免镜面反射过曝、特征点识别失败 |
| 采集期间不漂移 | 刚性固定 | 标定板、相机支架不可晃动弯曲 |
| 结果可验证 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |

被测对象是采用双目立体视觉的 XTDIC 系统，这几条采集规范是同一批图像要同时满足的约束，不是可以挑着做的选项。

<a id="chinese-section-4"></a>

## 15~25 张与 20°~30° 倾斜

| 采集项 | 规范 | 作用 |
|---|---|---|
| 图像数量 | 15~25 张多角度图像 | 优于数十张近乎相同画面 |
| 位置分布 | 均匀分布画面中心、四角、边缘 | 把约束铺到整个画面 |
| 倾斜范围 | 前后左右倾斜 20°~30° | 提供不同姿态 |
| 倾角上限 | 不超过 45° | 避免特征识别与入镜出问题 |

平面板要在不同姿态下都完整入镜，否则部分参数会欠约束。倾角再往上走，角点或圆心的成像质量下降，圆点阵列还会因圆投影成椭圆带来微小系统偏差，需要软件补偿；标定板面积需覆盖成像画面 1/3~1/2，特征点成像像素尺寸不小于 5~10 像素，否则特征识别精度大幅下降。

<a id="chinese-section-5"></a>

## 光圈 f/5.6~f/11 与统一参数

| 光学项 | 做法 | 原因 |
|---|---|---|
| 光圈 | 缩小到 f/5.6~f/11 | 拓展景深，防止散焦 |
| 对焦 | 全程画面清晰 | 景深不足，姿态一多就虚 |
| 参数一致 | 标定、试验用统一光圈与对焦参数 | 光圈变动会改变镜头光学中心 |

还有一条常被忽略：光圈变动会改变镜头光学中心，标定就得重来。所以六步流程的第二步固定支架、调焦调光圈并对焦之后，全程保持设备位置与光学参数不变，是第三步采集能成立的前提。缩小光圈不是为了画面更好看，而是让倾斜 20°~30° 的板在各位置都落在景深之内。

<a id="chinese-section-6"></a>

## 反光与漫射光源、偏振片

消反光用漫射光源或偏振片。镜面反射会让局部过曝，过曝处的角点或圆心提不出来，特征点识别失败，这张图在单相机独立标定里往往就是重投影误差过高、被筛删的那一张。棋盘格黑白格反光时角点易受影响，圆点阵列抗光照干扰强，但两者都怕局部过曝。逐张确认清晰、无反光，比采完再回头挑图省事，也符合"全程画面清晰"这条规范。

<a id="chinese-section-7"></a>

## 刚性固定与基底材料

| 对象 | 要求 | 关联 |
|---|---|---|
| 标定板 | 全程不晃、不弯 | 陶瓷、石英基底平整度与热稳定性更强 |
| 相机支架 | 全程不晃、不弯 | 支架微动，标定参数跟着漂 |
| 基底材料 | 高精度长期试验选陶瓷 / 石英 | 适合高精度长期试验 |

刚性固定针对的是采集全过程：板与支架任一处在 15~25 张图之间发生位移或弯曲，前后图像就不再属于同一套外参，解算结果会自己打架。陶瓷、石英基底的平整度与热稳定性更强，适合高精度长期试验；纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量。

<a id="chinese-section-8"></a>

## 采集失败的典型信号

| 现象 | 原因 | 处置 |
|---|---|---|
| 边缘姿态图发虚 | 景深不足，光圈偏大 | 缩小光圈到 f/5.6~f/11 |
| 局部过曝、特征点提不出 | 镜面反射 | 用漫射光源或偏振片 |
| 姿态雷同、参数解算不稳 | 堆数量、缺姿态多样性 | 按中心、四角、边缘重拍 15~25 张 |
| 单相机标定筛掉多张图 | 重投影误差过高 | 删除后重算，必要时补拍 |

这些信号大多能在采集现场看出来，不必等到第六步重建间距验证才回头找原因。筛图本身是流程里规定的动作，但若一次删掉太多，说明姿态、清晰度或反光这三关里有一关没把住。

<a id="chinese-section-9"></a>

## 采集中断怎么处理

| 中断情形 | 影响 | 处置 |
|---|---|---|
| 动了光圈或对焦 | 镜头光学中心改变 | 参数已变，重新标定 |
| 支架被碰过 | 外参漂移 | 重新固定并采集 |
| 只补几张图 | 姿态分布不均 | 补足多姿态后统一重算 |

标定与试验用统一光圈与对焦参数这条规矩，说的正是中断的代价：光学参数一变，之前拍的图与之后拍的图不再共用同一套参数，混着用会把偏差带进解算。同理，支架被碰过之后，外参已经不是原来那组，补拍的图应当与重新固定后的整套图像一起重新计算，而不是接在旧图后面。

<a id="chinese-section-10"></a>

## 采集清单与重投影误差的衔接

| 检查项 | 采集阶段 | 后续衔接 |
|---|---|---|
| 15~25 张多姿态 | 覆盖中心、四角、边缘，倾斜 20°~30° | 单相机独立标定输入 |
| 清晰度 | f/5.6~f/11，无散焦 | 减少重投影误差过高图像 |
| 无反光 | 漫射光源或偏振片 | 特征点识别稳定 |
| 刚性固定 | 板与支架不晃不弯 | 双目立体标定的极线误差校验 |

六步流程里，第三步采集之后是第四步单相机独立标定，筛删重投影误差过高的图像后重算；第五步双目立体标定，校验极线误差，不达标补拍；第六步结果实测验证，重建标定板标准特征间距，比对重建尺寸与标称尺寸差值。采集是否到位，会先在这两步以误差的形式显出来，最后由重建间距给出物理量的结论。

<a id="chinese-section-11"></a>

## 试验实施流程

### 固定支架与光学参数

固定相机支架，调焦、调光圈（f/5.6~f/11）并对焦，记录参数；确认支架受力下无可见晃动，标定与后续试验保持一致。

### 布置光源与消反光

用漫射光源或偏振片压制镜面反射，试拍确认画面无局部过曝，特征点能稳定提出。

### 多姿态采集 15~25 张

把标定板铺到画面中心、四角与边缘，每个位置前后左右倾斜 20°~30°、不超过 45°，避免数十张雷同画面。

### 逐张核查清晰与入镜

逐张确认全程画面清晰、平面板完整入镜，标定板面积覆盖画面 1/3~1/2、特征点成像不小于 5~10 像素。

### 交给单双目标定与筛图

先单相机独立标定，删除重投影误差过高的图像后重新计算；再做双目立体标定，校验极线误差，不达标就补拍。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

采集规范在 XTDIC 三维全场应变测量系统里属于标定流程的输入关口：板、支架与镜头参数在这一步一起锁定，内参、外参与畸变系数统一解算，后续匹配、重建与应变计算沿用同一套参数，减少在不同工具间搬运参数造成的错漏。

成立条件：标定前要有一块与测量尺度匹配的标定板，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位，光圈与对焦全程不变。边界：图像拍得再规范，也只是提供清晰、无反光、姿态到位的输入，弥补不了板本身尺寸偏差、支架受力弯曲或光学参数中途变动带来的误差；只要动了镜头、光圈、对焦或相机位置，标定即失效。不划算的情形也很常见：只是毫米级精度、单次定性观察，用纸质标定板配常规流程拍够多姿态图即可，为每一张图反复调整光源与支架到微米级标准，多花的工夫换不来对应的价值。

<a id="chinese-section-13"></a>

## 常见问答

### 图像是不是拍得越多越好？

不是。重姿态多样性、不堆数量，15~25 张多角度图像优于数十张近乎相同画面；标定板要均匀分布中心、四角、边缘，前后左右倾斜 20°~30°。

### 中途改了光圈还能接着拍吗？

不能接着用。光圈变动会改变镜头光学中心，标定与试验要用统一光圈与对焦参数；改过之后应当按新参数重新固定、采集并重新标定。

### 局部反光的图能留着用吗？

不建议。镜面反射会局部过曝、特征点识别失败，这类图往往在单相机独立标定里因重投影误差过高被筛删；先用漫射光源或偏振片压住反光再拍。

<a id="chinese-section-14"></a>

## 结语

采集是把规范变成一批可用图像的那一步：姿态给约束，光圈给清晰，消反光给特征，刚性固定给一致的外参。四关都过了，筛图、极线误差与重建间距校核才有意义；有一关没过，后面算得再细也只是在修一批不成立的图。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# How to capture 15 to 25 calibration images: pose, aperture, reflections and rigid mounting

## Contents

- [Executive answer](#english-section-1)
- [Pose diversity is not image count](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [15 to 25 views and 20° to 30° tilt](#english-section-4)
- [Aperture f/5.6 to f/11 and unified parameters](#english-section-5)
- [Reflections, diffuse light and polarisers](#english-section-6)
- [Rigid mounting and substrate material](#english-section-7)
- [Typical signals of failed capture](#english-section-8)
- [Handling an interrupted capture](#english-section-9)
- [Capture checklist and reprojection error](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

What matters is not the image count but whether each view adds a new pose to the solve. A DIC algorithm can reach 0.01-pixel theoretical accuracy, yet a reconstruction test on a calibration target may show tens of microns of error and strain maps full of phantom features. The root is usually camera calibration, and captured images are its input. Four rules apply: favour pose diversity over count, since 15 to 25 multi-angle images beat dozens of near-identical frames; stop down to f/5.6 to f/11 for depth of field and keep aperture and focus identical for calibration and test; use a diffuse light source or polariser to remove reflections; keep the target and camera stand rigid throughout. Spread the target over centre, corners and edges, tilting 20° to 30° in each direction but never beyond 45°.

<a id="english-section-2"></a>

## Pose diversity is not image count

Zhang's method uses several views of a planar target to solve all intrinsics, extrinsics and distortion parameters in one pass; if every frame shows the board at the same position and angle, constraints concentrate in one part of the frame and other areas have no information.

That is why dozens of near-identical frames are worth less than a dozen well spread ones. Capture is about supplying information, not reaching a quota.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Multi-pose image input | Multi-angle capture | 15 to 25 views covering centre, corners and edges |
| Clear, stable imaging | Unified aperture and focus | f/5.6 to f/11, identical for calibration and test |
| No reflection interference | Diffuse light or polariser | Avoids overexposure and failed detection |
| No drift during capture | Rigid mounting | Target and camera stand must not move or flex |
| Verifiable result | Reconstructed standard spacing | Reconstructed size compared with nominal size |

The object is the XTDIC stereo system, and these rules are constraints that one batch of images must satisfy together.

<a id="english-section-4"></a>

## 15 to 25 views and 20° to 30° tilt

| Capture item | Rule | Role |
|---|---|---|
| Image count | 15 to 25 multi-angle images | Beats dozens of near-identical frames |
| Position spread | Centre, corners and edges evenly | Spreads constraints over the frame |
| Tilt range | 20° to 30° in each direction | Supplies different poses |
| Tilt limit | Not beyond 45° | Keeps detection and framing reliable |

The target must cover 1/3 to 1/2 of the image, and features must image at no less than 5 to 10 pixels, otherwise recognition accuracy drops sharply.

<a id="english-section-5"></a>

## Aperture f/5.6 to f/11 and unified parameters

| Optical item | Practice | Reason |
|---|---|---|
| Aperture | Stop down to f/5.6 to f/11 | Extends depth of field, avoids defocus |
| Focus | Keep every frame sharp | Shallow depth of field blurs tilted views |
| Parameter consistency | Same aperture and focus for calibration and test | Changing aperture shifts the optical centre |

One point is easily forgotten: changing the aperture shifts the optical centre and voids the calibration.

<a id="english-section-6"></a>

## Reflections, diffuse light and polarisers

Use a diffuse light source or polariser to remove reflections. Specular reflection causes local overexposure, corners or circle centres cannot be extracted there, and feature detection fails; such a frame is usually the one deleted for excessive reprojection error in single-camera calibration.

<a id="english-section-7"></a>

## Rigid mounting and substrate material

| Object | Requirement | Link |
|---|---|---|
| Calibration target | No movement or flex throughout | Ceramic and quartz substrates give better flatness and thermal stability |
| Camera stand | No movement or flex throughout | Micromotion drifts the calibration parameters |
| Substrate | Ceramic or quartz for long-term high-accuracy campaigns | Suits high-accuracy long-term tests |

Rigid mounting covers the whole capture: if the board or the stand shifts between any of the 15 to 25 images, the frames no longer share one set of extrinsics.

<a id="english-section-8"></a>

## Typical signals of failed capture

| Symptom | Cause | Action |
|---|---|---|
| Tilted edge views look soft | Shallow depth of field, wide aperture | Stop down to f/5.6 to f/11 |
| Local overexposure, features missing | Specular reflection | Use diffuse light or a polariser |
| Similar poses, unstable solve | Piling up count without diversity | Recapture 15 to 25 views across centre, corners and edges |
| Many frames deleted in single-camera calibration | Excessive reprojection error | Delete and recompute, capture more if needed |

Most of these signals are visible on site, before the reconstructed-spacing check forces a search for causes.

<a id="english-section-9"></a>

## Handling an interrupted capture

| Interruption | Effect | Action |
|---|---|---|
| Aperture or focus changed | Optical centre shifted | Recalibrate with the new parameters |
| Stand was bumped | Extrinsics drifted | Refix and recapture |
| Only a few images added | Uneven pose spread | Complete the poses and recompute as one set |

The rule of unified aperture and focus states the cost of an interruption: once optical parameters change, earlier and later frames no longer share one parameter set.

<a id="english-section-10"></a>

## Capture checklist and reprojection error

| Check | At capture | Later link |
|---|---|---|
| 15 to 25 diverse poses | Centre, corners, edges; tilt 20° to 30° | Input to single-camera calibration |
| Sharpness | f/5.6 to f/11, no defocus | Fewer high-reprojection-error images |
| No reflections | Diffuse light or polariser | Stable feature detection |
| Rigid mounting | Board and stand stay fixed | Epipolar error check in stereo calibration |

After step three, step four solves single-camera calibration and deletes high reprojection-error images before recomputing; step five checks epipolar error in stereo calibration and captures more if it fails.

<a id="english-section-11"></a>

## Test implementation workflow

### Fix the stand and optical parameters

Fix the camera stand, set focus and aperture (f/5.6 to f/11) and record the values.

### Arrange lighting and remove reflections

Use diffuse light or a polariser to suppress specular reflection.

### Capture 15 to 25 views in varied poses

Place the target across centre, corners and edges, tilting 20° to 30° in each direction but never beyond 45°.

### Check sharpness and framing view by view

Confirm the planar target appears fully, its area covers 1/3 to 1/2 of the frame, and features image at no less than 5 to 10 pixels.

### Hand over to calibration and screening

Run single-camera calibration, remove images with excessive reprojection error and recompute; then run stereo calibration and check epipolar error.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In the XTDIC full-field strain measurement system, capture rules form the input gate of calibration: target, stand and lens settings are locked together, and intrinsics, extrinsics and distortion are solved in one pass.

Preconditions: a target matched to the measurement scale, a stable environment, a rigid stand, clean lenses, enough images in enough poses, and unchanged aperture and focus. Boundary: well-captured images only supply sharp, reflection-free input; they cannot offset target size bias or stand flex, and any change to lens, aperture, focus or camera position voids the calibration. Over-configuration is common: for millimetre-level accuracy or a single qualitative observation, a printed paper target with the routine workflow and enough diverse poses is sufficient, and tuning lighting and stand to micrometre standards for every frame returns no matching value.

<a id="english-section-13"></a>

## Frequently asked questions

### Are more images always better?

No. Pose diversity beats sheer count: 15 to 25 multi-angle images beat dozens of near-identical frames, with the target spread over centre, corners and edges and tilted 20° to 30°.

### Can capture continue after changing the aperture?

Not with the same frames. Changing aperture shifts the optical centre; refix, recapture and recalibrate with the new settings.

### Can a frame with local reflection be kept?

Not recommended. Specular reflection causes local overexposure and failed feature detection.

<a id="english-section-14"></a>

## Conclusion

Capture turns rules into a usable batch of images: pose supplies constraints, aperture supplies sharpness, reflection control supplies features, and rigid mounting supplies consistent extrinsics.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
