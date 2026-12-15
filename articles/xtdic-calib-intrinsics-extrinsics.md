# 内参、外参、径向与切向畸变：针孔模型四类量各管什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [针孔模型全景](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [内参：焦距与主点](#chinese-section-4)
- [外参：旋转矩阵与平移向量](#chinese-section-5)
- [径向畸变与切向畸变](#chinese-section-6)
- [2D 只需比例、3D 需相对位姿](#chinese-section-7)
- [张正友一次解算与误差后果](#chinese-section-8)
- [四类量的关系](#chinese-section-9)
- [参数如何进入测量链](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把这四类量分开看，才明白标定到底在解什么。DIC 算法的理论像素测量精度可达 0.01 像素，可对标定板实测，三维重建误差却达数十微米，应变与位移云图充斥虚假误差；根源多不在图像匹配算法，而在相机标定——它建立像素坐标与现实物理坐标的映射，是全部位移、应变计算的数据基础。针孔成像模型描述三维空间点 (X,Y,Z) 到图像像素 (u,v) 的转换，参数按成因分两摊：内参是横向/纵向焦距与图像主点坐标，属镜头、感光芯片固有光学属性，配套径向、切向畸变系数；外参是旋转矩阵与平移向量，描述相机相对世界坐标系的空间位置与拍摄角度。径向畸变有广角桶形、长焦枕形两种长相，画面边缘直线弯，是影响精度的主要畸变；切向畸变来自镜头与感光芯片装配错位，量级更小，高精度试验不可忽略。单目 2D-DIC 仅需求解像素与实际尺寸换算比例，双目 3D-DIC 除各自内外参还需双相机相对位姿，任一参数偏差都会生成虚假变形数据。行业普遍采用张正友标定算法，多角度拍平面标定板图像，一次解算全部内参、外参、畸变参数。以 XTDIC 三维全场应变测量系统为例，这四类量落在同一套解算里。

<a id="chinese-section-2"></a>

## 针孔模型全景

针孔成像模型把三维空间点 (X,Y,Z) 映到图像像素 (u,v)，是像素坐标与现实物理坐标之间那层映射关系的写法。标定建立的就是这层映射，它是全部位移、应变计算的数据基础。参数按成因分成两摊：镜头与感光芯片决定的固有量算内参，相机架设位置与角度决定的空间量算外参，两者之外还有配套用来修正镜头成像弯曲失真的畸变系数。

这样分不是为了归类好看，而是为了出问题时知道往哪查：整体比例偏，多半在焦距与主点这一侧；画面越到边缘越不准，多半在畸变系数这一侧；三维坐标整体偏，则常出在外参与双相机相对位姿。四类量都由同一批多角度标定板图像解出，所以采集规范与板型选择会同时影响它们，不能只盯着其中一类调。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 像素到物理坐标的映射 | 针孔成像模型 | 三维空间点 (X,Y,Z) 到图像像素 (u,v) |
| 固有光学量解算 | 内参与畸变系数 | 焦距、主点、径向与切向畸变 |
| 相机空间位置解算 | 外参 | 旋转矩阵、平移向量 |
| 双目相对位姿 | 立体标定 | 左右图像拼成三维点云 |
| 结果可验证 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |

被测对象是采用双目立体视觉的 XTDIC 系统，这几类量在它的软件流程里统一解算，而不是分散在不同工具里各算一遍。

<a id="chinese-section-4"></a>

## 内参：焦距与主点

| 内参 | 归属 | 变化条件 |
|---|---|---|
| 横向/纵向焦距 | 镜头、感光芯片固有光学属性 | 光圈、对焦变动会改变等效关系 |
| 图像主点坐标 | 镜头、感光芯片固有光学属性 | 光圈变动会改变镜头光学中心 |
| 径向、切向畸变系数 | 配套修正镜头成像弯曲失真 | 随镜头状态一起解算 |

内参由镜头与芯片决定，装好就不该再变；它是在标定环节固定下来的：光圈和对焦一变，焦距与主点的等效关系也跟着变，所以标定之后镜头参数要锁住。这也是标定与试验要用统一光圈与对焦参数的原因——光圈变动会改变镜头光学中心，标定就得重来。

<a id="chinese-section-5"></a>

## 外参：旋转矩阵与平移向量

| 外参 | 描述 | 何时变化 |
|---|---|---|
| 旋转矩阵 | 相机相对世界坐标系的拍摄角度 | 动过相机支架就要重新求解 |
| 平移向量 | 相机相对世界坐标系的空间位置 | 相机位置改变就要重新求解 |

外参随架设位置与角度走，不像内参那样由镜头和芯片定死。采集规范要求标定板、相机支架全程刚性固定，正是为了不让外参在 15~25 张图之间悄悄漂移：支架微动，标定参数跟着漂，前后图像就不再属于同一套外参。

<a id="chinese-section-6"></a>

## 径向畸变与切向畸变

| 畸变类型 | 成因 | 表现 | 处理要点 |
|---|---|---|---|
| 径向畸变 | 广角镜头桶形畸变、长焦镜头枕形畸变 | 画面边缘直线成像弯曲 | 影响精度的主要畸变，必须修正 |
| 切向畸变 | 镜头与感光芯片装配错位 | 误差量级更小 | 高精度试验不可忽略 |

畸变不修正，画面边缘的像素位置就是错的，中心和边缘的应变读数会对不上。选型时把这两种畸变放在一起看，比只盯着焦距更接近实际使用；径向畸变是主要畸变，切向畸变量级更小，但高精度试验不能因为量级小就略过它。

<a id="chinese-section-7"></a>

## 2D 只需比例、3D 需相对位姿

| 配置 | 需求解的参数 | 参数偏差的后果 |
|---|---|---|
| 单目 2D-DIC | 像素与实际尺寸的换算比例 | 比例错了，全场面内读数整体缩放 |
| 双目 3D-DIC | 两台相机各自内外参 + 双相机相对位姿 | 任一参数偏差都会生成虚假变形数据 |

3D-DIC 比 2D 多出来的那组相对位姿，是把左右两张图拼成三维点云的关键。双目标定没做扎实，三维坐标就会整体性地偏；单目场景则不必解这组量，只把像素与实际尺寸的换算比例定准即可。

<a id="chinese-section-8"></a>

## 张正友一次解算与误差后果

行业普遍采用张正友标定算法：多角度拍平面标定板图像，一次解算全部内参、外参、畸变参数。一次解算的好处是四类量共用同一批输入，不会各自带着不同的光学状态。

| 参数类别 | 偏差长相 | 云图表现 |
|---|---|---|
| 内参（焦距、主点） | 像素与实际尺寸比例偏 | 位移与应变同时被放大或缩小 |
| 畸变系数 | 画面边缘像素位置错 | 中心与边缘读数对不上 |
| 外参（旋转、平移） | 相机位置与角度偏 | 三维坐标整体偏移 |
| 双相机相对位姿 | 左右图拼合关系偏 | 点云整体偏移或变形 |

算法门槛不算高，难的是板与图像别选错。多角度图像、标定板面积覆盖画面 1/3~1/2、特征点成像不小于 5~10 像素，这些输入条件决定四类量能不能被稳稳解出。

<a id="chinese-section-9"></a>

## 四类量的关系

| 量 | 归属 | 在测量链里的作用 |
|---|---|---|
| 内参 | 镜头与感光芯片固有属性 | 畸变校正、左右图像空间匹配 |
| 外参 | 相机架设位置与角度 | 三维点云重建的投影关系 |
| 径向畸变 | 影响精度的主要畸变 | 修正画面边缘直线弯曲 |
| 切向畸变 | 装配错位，量级更小 | 高精度试验不可忽略 |

四类量不是四套独立手续，而是同一套解算结果的不同侧面。它们从标定板的多姿态图像里一起出来，又在后续的畸变校正、空间匹配与点云重建里被反复调用，任何一类单独偏了，都会以虚假变形数据的形式落到云图上。

<a id="chinese-section-10"></a>

## 参数如何进入测量链

| 环节 | 用到什么 | 不做或做错的后果 |
|---|---|---|
| 畸变校正 | 径向、切向畸变系数 | 边缘像素位置错位 |
| 左右图像空间匹配 | 两相机内外参、相对位姿 | 匹配不上，或匹配到错误位置 |
| 三维点云重建 | 双目投影关系 | 点云整体偏移或变形 |
| 位移与应变计算 | 三维坐标序列 | 云图出现系统性虚假误差 |

标定不是一道一次性手续，它给出的参数会在这一整条链里被反复调用。六步流程的第六步因此要重建标定板标准特征间距，比对重建尺寸与标称尺寸差值：参数算出来了，不代表它算对了。

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定 2D 还是 3D

单目 2D-DIC 只需求解像素与实际尺寸换算比例，双目 3D-DIC 还要两台相机各自内外参与双相机相对位姿，据此确定要解哪些量。

### 固定光学参数并采集多姿态图

固定支架、调焦调光圈（f/5.6~f/11）并对焦，全程保持位置与光学参数不变；采 15~25 张多角度图，倾斜 20°~30°、不超过 45°。

### 一次解算四类量

按张正友标定算法，多角度平面标定板图像一次解算全部内参、外参、畸变参数，平面板在各姿态下完整入镜。

### 筛图与立体校验

先单相机独立标定，删除重投影误差过高的图像后重算；再做双目立体标定，校验极线误差，不达标补拍。

### 重建间距校核

重建标定板标准特征间距，与标称尺寸比对差值；不通过则回查标定板、支架与采集参数，重新标定。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把针孔模型的四类量放在同一套解算里：内参、外参与畸变系数统一从多姿态图像求出，后续匹配、重建与应变计算沿用同一套参数，减少在不同工具间搬运参数造成的错漏。

成立条件：标定前要有一块与测量尺度匹配的标定板，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位。边界：四类量只负责把像素位置换算成物理坐标，弥补不了支架晃动、光照突变、散斑质量差带来的误差，也替代不了重建间距这类物理量校核；镜头、光圈、对焦或相机位置一变，已解出的内参、外参与畸变系数就不再适用。多余的情形同样存在：单目 2D-DIC 只需求解像素与实际尺寸换算比例，若硬套双目立体标定那套相对位姿与微米级全套流程，多出来的参数换不来对应的价值。

<a id="chinese-section-13"></a>

## 常见问答

### 内参标定一次就不用再管了吗？

看的是状态，不是时间。内参由镜头与感光芯片决定，装好不该再变；但光圈、对焦一变，焦距与主点的等效关系也跟着变，镜头参数锁不住就得重新标定。

### 切向畸变量级更小，可以不管吗？

高精度试验不可忽略。切向畸变来自镜头与感光芯片装配错位，量级虽小于径向畸变，但画面边缘像素位置错，中心与边缘的应变读数会对不上。

### 2D-DIC 也要解外参吗？

不需要。单目 2D-DIC 仅需求解像素与实际尺寸换算比例；双目 3D-DIC 才需要两台相机各自内外参与双相机相对位姿。

<a id="chinese-section-14"></a>

## 结语

针孔模型给框架，内参、外参与两类畸变给参数，标定板与多姿态图像给输入，重建间距验证给结论。四类量各管一摊，却共用同一批图和同一套解算；把它们分开看懂，出错时才知道该回头查哪一步。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Intrinsics, extrinsics, radial and tangential distortion: what the four pinhole-model groups govern

## Contents

- [Executive answer](#english-section-1)
- [The pinhole model at a glance](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Intrinsics: focal length and principal point](#english-section-4)
- [Extrinsics: rotation matrix and translation vector](#english-section-5)
- [Radial and tangential distortion](#english-section-6)
- [2D needs scale, 3D needs relative pose](#english-section-7)
- [Zhang's one-pass solve and error consequences](#english-section-8)
- [How the four groups relate](#english-section-9)
- [How parameters enter the measurement chain](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Separating the four groups shows what calibration actually solves. A DIC algorithm can reach 0.01-pixel theoretical accuracy, yet a reconstruction test on a calibration target may show tens of microns of error and strain maps full of phantom features. The root is usually camera calibration. The pinhole model maps a 3D point (X,Y,Z) to an image pixel (u,v). Intrinsics are horizontal and vertical focal length and the principal point, fixed optical properties of lens and sensor, paired with radial and tangential distortion coefficients; extrinsics are a rotation matrix and a translation vector describing camera position and viewing angle in the world frame. Radial distortion is barrel in wide-angle lenses and pincushion in telephoto lenses, the dominant distortion; tangential distortion comes from lens-sensor misalignment and cannot be ignored in high-accuracy tests.

<a id="english-section-2"></a>

## The pinhole model at a glance

The pinhole model maps a 3D point (X,Y,Z) to an image pixel (u,v), and calibration builds this mapping as the data foundation for all displacement and strain values. Parameters split by origin: fixed optical quantities of lens and sensor are intrinsics, spatial quantities set by mounting position and angle are extrinsics, and distortion coefficients correct the bending introduced by the lens.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Pixel-to-physical mapping | Pinhole imaging model | 3D point (X,Y,Z) to image pixel (u,v) |
| Fixed optical quantities | Intrinsics and distortion coefficients | Focal length, principal point, radial and tangential terms |
| Camera position in space | Extrinsics | Rotation matrix, translation vector |
| Stereo relative pose | Stereo calibration | Left and right images become a 3D point cloud |
| Verifiable result | Reconstructed standard spacing | Reconstructed size compared with nominal size |

The object is the XTDIC stereo system, where these groups are solved together in one software workflow.

<a id="english-section-4"></a>

## Intrinsics: focal length and principal point

| Intrinsic | Belongs to | When it changes |
|---|---|---|
| Horizontal/vertical focal length | Fixed optical properties of lens and sensor | Aperture or focus changes the equivalent relation |
| Principal point | Fixed optical properties of lens and sensor | Changing aperture shifts the optical centre |
| Radial and tangential coefficients | Correction of lens bending | Solved together with the lens state |

Intrinsics are fixed by lens and sensor and should not change after installation.

<a id="english-section-5"></a>

## Extrinsics: rotation matrix and translation vector

| Extrinsic | Describes | When it changes |
|---|---|---|
| Rotation matrix | Viewing angle in the world frame | Any move of the camera stand requires solving again |
| Translation vector | Position in the world frame | Any change of camera position requires solving again |

Extrinsics follow the mounting position and angle rather than being fixed by the optics, which is why rigid mounting of target and stand is required throughout capture.

<a id="english-section-6"></a>

## Radial and tangential distortion

| Distortion type | Origin | Appearance | Handling point |
|---|---|---|---|
| Radial distortion | Barrel in wide-angle lenses, pincushion in telephoto lenses | Straight lines bend near the frame edge | The dominant distortion and must be corrected |
| Tangential distortion | Misalignment between lens and sensor | Smaller in magnitude | Cannot be ignored in high-accuracy tests |

Without distortion correction, pixel positions near the edge are wrong, and strain readings at the centre and the edge will not agree.

<a id="english-section-7"></a>

## 2D needs scale, 3D needs relative pose

| Setup | Parameters to solve | Consequence of error |
|---|---|---|
| Single-camera 2D-DIC | Scale between pixels and real size | A wrong scale shifts the whole in-plane reading |
| Stereo 3D-DIC | Intrinsics and extrinsics of each camera plus relative pose | Any parameter error generates phantom deformation data |

The relative pose added by 3D-DIC turns left and right images into a 3D point cloud.

<a id="english-section-8"></a>

## Zhang's one-pass solve and error consequences

Industry practice widely uses Zhang's method: several views of a planar target solve all intrinsics, extrinsics and distortion parameters in one pass, so all four groups share one input state.

| Parameter group | Shape of the bias | Effect on maps |
|---|---|---|
| Intrinsics (focal length, principal point) | Wrong pixel-to-size scale | Displacement and strain scaled together |
| Distortion coefficients | Edge pixels land wrong | Centre and edge readings disagree |
| Extrinsics (rotation, translation) | Camera position and angle biased | Systematic 3D coordinate offset |
| Stereo relative pose | Left-right joining relation biased | The cloud is shifted or deformed |

Multi-angle views, target area covering 1/3 to 1/2 of the image, and features imaged at no less than 5 to 10 pixels decide whether the four groups solve stably.

<a id="english-section-9"></a>

## How the four groups relate

| Group | Belongs to | Role in the chain |
|---|---|---|
| Intrinsics | Fixed lens and sensor properties | Distortion correction, left-right matching |
| Extrinsics | Mounting position and angle | Projection relation for 3D reconstruction |
| Radial distortion | Dominant distortion | Corrects bending of straight lines at the edge |
| Tangential distortion | Misalignment, smaller in magnitude | Cannot be ignored in high-accuracy tests |

<a id="english-section-10"></a>

## How parameters enter the measurement chain

| Link | What it uses | Consequence if missing or wrong |
|---|---|---|
| Distortion correction | Radial and tangential coefficients | Edge pixels land in the wrong place |
| Left-right image matching | Intrinsics, extrinsics and relative pose | Matching fails or lands at the wrong location |
| 3D point-cloud reconstruction | Stereo projection relation | The whole cloud is shifted or deformed |
| Displacement and strain | 3D coordinate series | Systematically phantom strain appears |

Calibration is not a one-off formality: step six of the workflow reconstructs the standard spacing on the target and compares reconstructed size with nominal size.

<a id="english-section-11"></a>

## Test implementation workflow

### Decide between 2D and 3D

Single-camera 2D-DIC needs only the pixel-to-size scale; stereo 3D-DIC also needs each camera's intrinsics, extrinsics and the relative pose.

### Fix optical parameters and capture varied poses

Fix the stand, set focus and aperture (f/5.6 to f/11), and take 15 to 25 views with tilts of 20° to 30°, never beyond 45°.

### Solve the four groups in one pass

Following Zhang's method, multi-angle planar-target images solve all intrinsics, extrinsics and distortion parameters.

### Screen images and verify stereo

Run single-camera calibration, delete high reprojection-error images and recompute; then run stereo calibration and check epipolar error.

### Check reconstructed spacing

Reconstruct the standard spacing on the target and compare with nominal size.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC puts the four pinhole-model groups into one solve: intrinsics, extrinsics and distortion come from the same multi-pose images, and matching, reconstruction and strain reuse that parameter set.

Preconditions: a target matched to the measurement scale, a stable environment, a rigid stand, clean lenses, and enough images in enough poses. Boundary: these groups only convert pixel positions into physical coordinates; they cannot offset stand motion or lighting change, nor replace a physical check, and any change to lens, aperture, focus or camera position makes them inapplicable. Over-configuration exists too: single-camera 2D-DIC needs only the pixel-to-size scale, so adding stereo relative pose and a full micrometre workflow yields no matching value.

<a id="english-section-13"></a>

## Frequently asked questions

### Is one intrinsic calibration enough forever?

Judge by state, not by time. Intrinsics are fixed by lens and sensor, but changing aperture or focus alters the equivalent relation, so the settings must stay locked.

### Can tangential distortion be ignored because it is smaller?

Not in high-accuracy tests. It comes from lens-sensor misalignment; wrong edge pixel positions make centre and edge strain readings disagree.

### Does 2D-DIC need extrinsics?

No. Single-camera 2D-DIC only needs the pixel-to-size scale; stereo 3D-DIC requires intrinsics, extrinsics and the relative pose.

<a id="english-section-14"></a>

## Conclusion

The pinhole model supplies the framework, intrinsics, extrinsics and two distortions supply the parameters, the target and multi-pose images supply the input, and reconstructed spacing supplies the verdict.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
