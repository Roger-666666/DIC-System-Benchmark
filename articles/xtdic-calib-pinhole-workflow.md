# DIC 系统标定深度解析：从针孔模型到重建验证的完整流程

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [标定为什么决定全场精度](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [针孔成像模型与内外参](#chinese-section-4)
- [径向畸变与切向畸变](#chinese-section-5)
- [2D-DIC 与 3D-DIC 对标定的不同要求](#chinese-section-6)
- [张正友标定与标定板选型](#chinese-section-7)
- [标定图像采集四条规范](#chinese-section-8)
- [六步标准流程与重建验证](#chinese-section-9)
- [标定参数如何进入测量链](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

标定没做对，后面全是假的。DIC 算法的理论像素精度可以到 0.01 像素，可对标定板实测，三维重建误差却可能到数十微米——云图上的虚假误差，大多不是匹配算法的问题，而是标定这一环埋下的。标定用针孔成像模型把像素坐标与物理坐标连起来：内参管焦距、主点与畸变，外参管相机的位置与角度，双目还要双相机相对位姿。板要选对（棋盘格或圆点阵列，纸质或石英光刻），图要拍够（15~25 张多姿态），单双目标定之后还要拿重建间距做实测验证。以 XTDIC 三维全场应变测量系统为例，这条链一步都省不得。

<a id="chinese-section-2"></a>

## 标定为什么决定全场精度

很多实验室遇到过一类共性问题：算法指标写得漂亮，实际拿标定板一测，三维重建误差就是数十微米，做出来的应变、位移云图布满虚假误差。追到源头，多数不是图像匹配算法的缺陷，而是相机标定环节没做扎实。

标定建立像素坐标与现实物理坐标的映射关系，是全部位移、应变计算的数据基础。标定精度直接决定全场测量的可靠性——输入端的坐标就不准，后端算得再精细，也只是把错误放大成云图。遇到这类问题，先别急着怀疑算法，回头看看标定是怎么做的。标定不准的后果通常有两种长相：一种是整体比例偏，量出来的位移和应变同时被放大或缩小；另一种是局部扭曲，画面中心还凑合，越到边缘读数和真实值差得越远。前者多指向标尺与换算关系的问题，后者往往说明畸变没修干净。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 像素到物理坐标的映射 | 针孔成像模型 | 内参、外参、畸变系数一次解算 |
| 多角度图像输入 | 多姿态采集 | 15~25 张，覆盖中心、四角、边缘 |
| 清晰且稳定的成像 | 光圈与对焦统一 | f/5.6~f/11，标定与试验参数一致 |
| 与精度匹配的标定板 | 棋盘格 / 圆点阵列 / 石英光刻 | 图案尺寸误差 ±1μm 以内 |
| 结果可验证 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |

被测对象是采用双目立体视觉的 XTDIC 系统，标定环节把它的像素读数锚定到真实尺寸上。

<a id="chinese-section-4"></a>

## 针孔成像模型与内外参

DIC 通用的针孔成像模型，描述三维空间点 (X,Y,Z) 到图像像素 (u,v) 的转换关系。参数分两类，各管一摊事：

| 参数类别 | 包含量 | 作用 |
|---|---|---|
| 内参 | 横向/纵向焦距、图像主点坐标 | 表征镜头与感光芯片的固有光学属性 |
| 畸变系数 | 径向畸变、切向畸变 | 修正镜头成像的弯曲失真 |
| 外参 | 旋转矩阵、平移向量 | 描述相机相对测量世界坐标系的位置与拍摄角度 |

内参由镜头与芯片决定，装好就不该再变；外参随架设位置与角度走，动过相机支架就要重新求解。内参是在标定环节固定下来的：光圈和对焦一变，焦距与主点的等效关系也跟着变，所以标定之后镜头参数就要锁住。

<a id="chinese-section-5"></a>

## 径向畸变与切向畸变

镜头畸变分两种，成因与量级都不同：

| 畸变类型 | 成因 | 表现 | 处理要点 |
|---|---|---|---|
| 径向畸变 | 广角镜头桶形畸变、长焦镜头枕形畸变 | 画面边缘直线成像弯曲 | 影响精度的主要畸变，必须修正 |
| 切向畸变 | 镜头与感光芯片装配错位 | 误差量级更小 | 高精度试验不可忽略 |

畸变不修正，画面边缘的像素位置就是错的，中心和边缘的应变读数会对不上。选型时把这两种畸变放在一起看，比只盯着焦距更接近实际使用。

<a id="chinese-section-6"></a>

## 2D-DIC 与 3D-DIC 对标定的不同要求

| 配置 | 需求解的参数 | 参数偏差的后果 |
|---|---|---|
| 单目 2D-DIC | 像素与实际尺寸的换算比例 | 比例错了，全场面内读数整体缩放 |
| 双目 3D-DIC | 两台相机各自内外参 + 双相机相对位姿 | 任一参数偏差都会生成虚假变形数据 |

3D-DIC 比 2D 多出来的那组相对位姿，是把左右两张图拼成三维点云的关键。双目标定没做扎实，三维坐标就会整体性地偏。

<a id="chinese-section-7"></a>

## 张正友标定与标定板选型

行业普遍采用张正友标定算法：只需多角度拍摄平面标定板图像，即可一次性解算全部内参、外参、畸变参数。算法门槛不算高，难的是板与图像别选错。

| 标定板 | 识别方式 | 优势 | 局限 |
|---|---|---|---|
| 棋盘格 | 角点识别成熟稳定，亚像素优化可到 0.1 像素内定位 | 通用性强，适配绝大多数常规 DIC 试验 | 黑白格反光时角点易受影响 |
| 圆点阵列 | 椭圆拟合提取圆心 | 抗光照干扰能力更强 | 大视场倾斜拍摄时圆形投影成椭圆，产生微小系统偏差，需软件补偿 |

板本身也分档。普通纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量必须选石英光刻标定板，图案尺寸误差可控制在 ±1μm 以内。尺寸上，标定板面积要覆盖成像画面 1/3~1/2，特征点成像像素尺寸不小于 5~10 像素，否则特征识别精度大幅下降。让张正友算法解算稳定，平面板要在不同姿态下都完整入镜，否则部分参数会欠约束。常规试验选 7×10 或 9×12 棋盘格即可，微米级高精度测试用光刻圆点板；陶瓷、石英基底的平整度与热稳定性更强，适合高精度长期试验。

<a id="chinese-section-8"></a>

## 标定图像采集四条规范

标定图不是越多越好，也不是随手拍几张就能交差：

| 规范 | 具体做法 | 原因 |
|---|---|---|
| 姿态多样 | 15~25 张多角度图像；标定板均匀分布画面中心、四角、边缘；前后左右倾斜 20°~30°，不超过 45° | 姿态多样比堆数量有用，数十张雷同画面不如十几张到位 |
| 画面清晰 | 缩小光圈到 f/5.6~f/11 拓展景深，防止散焦 | 景深不足，姿态一多就虚 |
| 消除反光 | 用漫射光源或偏振片 | 镜面反射会局部过曝，特征点识别失败 |
| 刚性固定 | 标定板与相机支架全程不晃、不弯 | 支架微动，标定参数跟着漂 |

还有一条常被忽略：标定与试验要采用统一的光圈与对焦参数——光圈变动会改变镜头光学中心，标定就得重来。

<a id="chinese-section-9"></a>

## 六步标准流程与重建验证

| 步骤 | 动作 | 要点 |
|---|---|---|
| 1 | 按需选板 | 常规 7×10 / 9×12 棋盘格，微米级用光刻圆点板 |
| 2 | 固定支架，调焦、调光圈、对焦 | 全程保持设备位置与光学参数不变 |
| 3 | 采 15~25 张多角度图 | 画面清晰、无反光、覆盖各区域 |
| 4 | 单相机独立标定 | 筛删重投影误差过高的图像后重算 |
| 5 | 双目立体标定 | 校验极线误差，不达标补拍 |
| 6 | 结果实测验证 | 重建标定板标准特征间距，比对重建尺寸与标称尺寸 |

前五步是常规操作，第六步才见真章——参数算出来了，不代表它算对了。

<a id="chinese-section-10"></a>

## 标定参数如何进入测量链

| 环节 | 用到什么 | 不做或做错的后果 |
|---|---|---|
| 畸变校正 | 径向、切向畸变系数 | 边缘像素位置错位 |
| 左右图像空间匹配 | 两相机内外参、相对位姿 | 匹配不上，或匹配到错误位置 |
| 三维点云重建 | 双目投影关系 | 点云整体偏移或变形 |
| 位移与应变计算 | 三维坐标序列 | 云图出现系统性虚假误差 |

标定不是一道一次性手续，它给出的参数会在这一整条链里被反复调用。四步共用同一套标定参数，是 DIC 流程能自洽的前提；只要其中一步换了参数，云图上就会出现说不清的偏差。

<a id="chinese-section-11"></a>

## 试验实施流程

### 选板与准备

按测量尺度选板：常规选 7×10 或 9×12 棋盘格，微米级选石英光刻圆点板；检查板面平整度与图案完好，确认标定板面积覆盖画面 1/3~1/2、特征点成像不小于 5~10 像素。

### 固定相机与光学参数

固定相机支架，调节焦距、光圈（f/5.6~f/11）并对焦，记录参数，标定与后续试验保持一致；确认支架受力下无可见晃动。

### 多姿态采集

拍 15~25 张：标定板铺满画面中心、四角与边缘，每个位置前后左右倾斜 20°~30°、不超过 45°；用漫射光源或偏振片压制反光，逐张确认清晰。

### 单双目标定与筛图

先单相机独立标定，删除重投影误差过高的图像后重新计算；再做双目立体标定，校验极线误差，不达标就补拍并重算。

### 重建间距校核

重建标定板上已知的标准特征间距，与标称尺寸比对差值；不通过则回查标定板、支架与采集参数，重新标定。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把标定放在软件流程的前端：内参、外参与畸变系数统一解算，后续匹配、重建与应变计算沿用同一套参数，减少在不同工具间搬运参数造成的错漏。

成立条件：标定前要有一块与测量尺度匹配的标定板，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位。边界：标定能管的只是坐标映射正确，弥补不了支架晃动、光照突变、散斑质量差带来的误差；只要动了镜头、光圈、对焦或相机位置，标定即失效。配置过剩的情形也很常见：只是毫米级精度、单次定性观察，用纸质标定板配常规流程即可，硬上石英光刻板和微米级全套标定，多花钱也换不来对应的价值。

<a id="chinese-section-13"></a>

## 常见问答

### 标定做一次能管多久？

看的是状态，不是时间。相机位置、镜头、光圈、对焦有任何变动，或支架被碰过，就要重新标定；长期试验应定期用重建标准间距复核。

### 重投影误差合格，还要做重建验证吗？

要。重投影误差是图像平面的统计量，重建间距是对物理量的实测校核，两者不是一回事，微米级测量尤其要对得上标称尺寸。

### 标定板一定要用石英的吗？

看尺度。纸质打印板有热胀与打印偏差，只适合毫米级低精度测量；到微米级显微测量，就得用石英光刻板，图案尺寸误差控制在 ±1μm 以内。要求不高的场景，纸质板更省。

<a id="chinese-section-14"></a>

## 结语

标定是把像素变成尺寸的那一步。针孔模型给框架，内外参与畸变给参数，标定板与多姿态图像给输入，重建间距验证给结论。这几道关口都过了，云图才可信；有一道没过，后面算得再漂亮也只是自我安慰。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# DIC system calibration in depth: from the pinhole model to reconstruction verification

## Contents

- [Executive answer](#english-section-1)
- [Why calibration decides full-field accuracy](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Pinhole model: intrinsics and extrinsics](#english-section-4)
- [Radial and tangential distortion](#english-section-5)
- [What 2D-DIC and 3D-DIC require from calibration](#english-section-6)
- [Zhang's method and calibration-target selection](#english-section-7)
- [Four rules for calibration image capture](#english-section-8)
- [Six-step standard workflow and reconstruction check](#english-section-9)
- [How calibration parameters enter the measurement chain](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

If calibration is wrong, everything downstream is wrong. A DIC algorithm may claim 0.01-pixel accuracy, yet a reconstruction test on a calibration target can show errors of tens of microns.

<a id="english-section-2"></a>

## Why calibration decides full-field accuracy

Many labs meet the same problem: the algorithm specification looks good, but a test on a calibration target reveals tens of microns of reconstruction error, and the resulting displacement and strain maps are full of phantom features.

Calibration builds the mapping between pixel coordinates and real-world coordinates, and every displacement and strain value depends on that mapping.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Pixel-to-physical mapping | Pinhole imaging model | Intrinsics, extrinsics and distortion solved in one pass |
| Multi-angle image input | Multi-pose capture | 15 to 25 images covering centre, corners and edges |
| Clear, stable imaging | Unified aperture and focus | f/5.6 to f/11, identical for calibration and test |
| Target matched to accuracy | Checkerboard / dot array / quartz lithography | Pattern error within ±1μm |
| Verifiable result | Reconstructed standard spacing | Reconstructed size compared with nominal size |

The object here is the XTDIC stereo system; calibration anchors its pixel readings to real dimensions.

<a id="english-section-4"></a>

## Pinhole model: intrinsics and extrinsics

The pinhole model used in DIC maps a 3D point (X,Y,Z) to an image pixel (u,v). Its parameters fall into two groups:

| Parameter group | Contents | Role |
|---|---|---|
| Intrinsics | Horizontal/vertical focal length, principal point | Fixed optical properties of lens and sensor |
| Distortion coefficients | Radial distortion, tangential distortion | Correct bending introduced by the lens |
| Extrinsics | Rotation matrix, translation vector | Camera position and viewing angle in the world frame |

Intrinsics are fixed by lens and sensor and should not change after installation; extrinsics follow your mounting position and angle, so any move of the camera stand requires solving them again.

<a id="english-section-5"></a>

## Radial and tangential distortion

Lens distortion comes in two kinds, with different origins and magnitudes:

| Distortion type | Origin | Appearance | Handling point |
|---|---|---|---|
| Radial distortion | Barrel in wide-angle lenses, pincushion in telephoto lenses | Straight lines bend near the frame edge | The dominant distortion and must be corrected |
| Tangential distortion | Misalignment between lens and sensor | Smaller in magnitude | Cannot be ignored in high-accuracy tests |

Without distortion correction, pixel positions near the edge are wrong, and strain readings at the centre and the edge will not agree.

<a id="english-section-6"></a>

## What 2D-DIC and 3D-DIC require from calibration

| Setup | Parameters to solve | Consequence of error |
|---|---|---|
| Single-camera 2D-DIC | Scale between pixels and real size | A wrong scale shifts the whole in-plane reading |
| Stereo 3D-DIC | Intrinsics and extrinsics of each camera plus relative pose | Any parameter error generates phantom deformation data |

The relative pose that 3D-DIC adds is what turns the left and right images into a 3D point cloud. With a weak stereo calibration, the 3D coordinates are systematically biased.

<a id="english-section-7"></a>

## Zhang's method and calibration-target selection

Industry practice widely uses Zhang's method: several views of a planar target are enough to solve all intrinsics, extrinsics and distortion parameters in one pass.

| Target type | Recognition method | Strength | Limitation |
|---|---|---|---|
| Checkerboard | Mature corner detection; subpixel refinement reaches 0.1-pixel localisation | Highly versatile, suits most routine DIC tests | Corners are sensitive to reflections on black-and-white squares |
| Dot array | Ellipse fitting to locate circle centres | More resistant to lighting variation | Tilted large-field imaging turns circles into ellipses, creating a small systematic bias that software must compensate |

Targets also come in grades. Ordinary printed paper expands with heat and carries printing-size errors, so it suits only millimetre-level, low-accuracy measurement; micrometre-level microscopy needs a quartz lithography target whose pattern error stays within ±1μm.

<a id="english-section-8"></a>

## Four rules for calibration image capture

More images do not automatically mean better calibration:

| Rule | Practice | Reason |
|---|---|---|
| Pose diversity | 15 to 25 views; target spread over centre, corners and edges; tilt 20° to 30°, not beyond 45° | Diverse poses beat sheer count; dozens of near-identical frames are worth less than a dozen well spread ones |
| Sharp images | Stop down to f/5.6 to f/11 for depth of field | Shallow depth of field blurs tilted views |
| Remove reflections | Diffuse light source or polariser | Specular reflection causes local overexposure and failed detection |
| Rigid mounting | Target and camera stand must not move or flex | Micromotion drifts the calibration parameters |

One point is easily forgotten: calibration and testing must share the same aperture and focus, because changing the aperture shifts the optical centre and voids the calibration.

<a id="english-section-9"></a>

## Six-step standard workflow and reconstruction check

| Step | Action | Key point |
|---|---|---|
| 1 | Choose the target | 7×10 / 9×12 checkerboard routinely; lithography dot target for micrometre work |
| 2 | Fix the stand, set focus and aperture | Keep position and optical parameters unchanged throughout |
| 3 | Capture 15 to 25 multi-angle images | Sharp, reflection-free, covering all areas |
| 4 | Solve single-camera calibration | Delete high reprojection-error images and recompute |
| 5 | Solve stereo calibration | Check epipolar error; capture more images if it fails |
| 6 | Verify on real spacing | Reconstruct the standard spacing and compare with nominal size |

The first five steps are routine; the sixth is where truth shows. Parameters being computed does not prove they are right.

<a id="english-section-10"></a>

## How calibration parameters enter the measurement chain

| Link | What it uses | Consequence if missing or wrong |
|---|---|---|
| Distortion correction | Radial and tangential coefficients | Edge pixels land in the wrong place |
| Left-right image matching | Intrinsics, extrinsics and relative pose | Matching fails or lands at the wrong location |
| 3D point-cloud reconstruction | Stereo projection relation | The whole cloud is shifted or deformed |
| Displacement and strain | 3D coordinate series | Systematically phantom strain appears |

Calibration is not a one-off formality: its parameters are called again and again along this chain.

<a id="english-section-11"></a>

## Test implementation workflow

### Target selection and preparation

Pick the target by measurement scale: a 7×10 or 9×12 checkerboard for routine work, a quartz lithography dot target for micrometre work.

### Camera fixing and optical parameters

Fix the camera stand, set focus and aperture (f/5.6 to f/11), record the values, and keep them identical for calibration and test.

### Multi-pose capture

Take 15 to 25 images: place the target across centre, corners and edges, tilting 20° to 30° in each direction but never beyond 45°.

### Single and stereo calibration with image screening

Run single-camera calibration first, remove images with excessive reprojection error and recompute. Then run stereo calibration, check epipolar error, and capture additional images if it fails.

### Reconstructed spacing check

Reconstruct a known standard spacing on the target and compare with the nominal value. If it fails, trace back to the target, the stand and the capture settings, then recalibrate.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC puts calibration at the front of its software workflow: intrinsics, extrinsics and distortion are solved together, and matching, reconstruction and strain calculation reuse the same parameter set, reducing the chance of errors from moving parameters between tools.

Preconditions: a target matched to the measurement scale, a stable environment, a rigid stand, clean lenses, and enough images in enough poses.

<a id="english-section-13"></a>

## Frequently asked questions

### How long does one calibration last?

Judge by state, not by time. Any change in camera position, lens, aperture or focus, or any bump to the stand, calls for recalibration; long campaigns should be checked regularly with a reconstructed standard spacing.

### If reprojection error passes, is reconstruction verification still needed?

Yes. Reprojection error is a statistic in the image plane, while reconstructed spacing is a physical check, and the two are not the same thing.

### Does the calibration target have to be quartz?

It depends on scale. A printed paper target has thermal expansion and printing bias and suits millimetre-level, low-accuracy work; micrometre microscopy needs a quartz lithography target with pattern error within ±1μm.

<a id="english-section-14"></a>

## Conclusion

Calibration is the step that turns pixels into dimensions.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
