# 标定板怎么选：棋盘格与圆点阵列、纸质与石英的边界

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两种板型怎么工作](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [圆点阵列：椭圆拟合与抗光照](#chinese-section-4)
- [两种板型的对照](#chinese-section-5)
- [纸质板与石英光刻板的分界](#chinese-section-6)
- [面积覆盖与特征点像素尺寸](#chinese-section-7)
- [7×10 与 9×12 怎么挑](#chinese-section-8)
- [基底材料与长期稳定性](#chinese-section-9)
- [选板决策清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

先把精度等级定下来，再谈图案长什么样。DIC 算法的理论像素测量精度可达 0.01 像素，可对标定板实测，三维重建误差却达数十微米，应变与位移云图里满是虚假误差；根源多不在图像匹配算法，而在相机标定——它建立像素坐标与现实物理坐标的映射，是全部位移、应变计算的数据基础，而板就是这套映射的输入端。主流板型两种：棋盘格靠角点识别，成熟稳定，配亚像素优化可到 0.1 像素内定位精度，通用性强；圆点阵列靠椭圆拟合提圆心，抗光照干扰强，多用于工业高精度检测。材质上的分界同样清楚：普通纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量必须选石英光刻标定板，图案尺寸误差可控制在 ±1μm 以内。尺寸上，标定板面积需覆盖成像画面 1/3~1/2，特征点成像像素尺寸不小于 5~10 像素。以 XTDIC 三维全场应变测量系统为例，选板属于流程第一步，后面所有采集与解算都建立在这块板上。

<a id="chinese-section-2"></a>

## 两种板型怎么工作

行业普遍采用张正友标定算法：多角度拍平面标定板图像，一次解算全部内参、外参、畸变参数。算法本身对图案没有额外偏好，差别在于特征怎么被提出来。棋盘格给出的是黑白格交界处的角点，圆点阵列给出的是每个圆的圆心；前者是交点定位，后者是轮廓拟合。选板其实是在选特征提取方式，也就决定了后续多姿态采集里，哪些画面更容易被稳定识别。

标定板不是越精细越好。特征找得到、找得准，才谈得上参数解算；图案再密，若在画面里只有几个像素，识别精度一样大幅下降。六步标准流程把「按需选板」放在第一位，正是因为板型、材质与尺寸一旦定错，后面固定支架、采集图像、单双目标定乃至重建验证，都只是在错误输入上反复计算。标定板的选择因此不是动手前随手定的小事，而是精度链条上第一道能核查的关口。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 稳定的特征提取 | 棋盘格角点识别 | 成熟稳定，亚像素优化可到 0.1 像素内定位 |
| 抗光照干扰 | 圆点阵列椭圆拟合 | 提圆心，抗光照干扰强 |
| 与精度匹配的尺度 | 纸质板 / 石英光刻板 | 图案尺寸误差 ±1μm 以内 |
| 足够的特征尺寸 | 面积与像素尺寸核查 | 覆盖画面 1/3~1/2，特征点不小于 5~10 像素 |
| 结果可验证 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |

被测对象是采用双目立体视觉的 XTDIC 系统，选板环节决定它的特征输入是否可靠。棋盘格把角点交给亚像素优化，通用性强，适配绝大多数常规 DIC 试验，只是黑白格面对反光时角点容易受影响，需要靠漫射光源或偏振片把镜面反射压下去；圆点阵列把圆心交给椭圆拟合，两条路线最终都汇入同一套内参、外参与畸变参数的解算。配置表里的几条需求不是并列可挑的选项，而是同一块板要同时满足的约束。

<a id="chinese-section-4"></a>

## 圆点阵列：椭圆拟合与抗光照

圆点阵列走另一条路：用椭圆拟合提取圆心，抗光照干扰强，多用于工业高精度检测。它的代价出现在大视场倾斜拍摄时——圆的投影变成椭圆，会产生微小系统偏差，需要软件补偿。换句话说，圆点板把光照这道坎变矮了，却把倾斜姿态下的补偿要求提了上来；微米级高精度测试用光刻圆点板，说的正是这种配套关系。把光照与倾斜两件事一起权衡，才知道圆点阵列在现场条件下是不是合适的输入。

<a id="chinese-section-5"></a>

## 两种板型的对照

把识别方式、优势与局限摆在一起，选择依据就比较直观：

| 标定板 | 识别方式 | 优势 | 局限 |
|---|---|---|---|
| 棋盘格 | 角点识别，配亚像素优化 | 成熟稳定，通用性强 | 黑白格反光时角点易受影响 |
| 圆点阵列 | 椭圆拟合提取圆心 | 抗光照干扰强 | 大视场倾斜时圆投影成椭圆，产生微小系统偏差，需软件补偿 |

两类板都服务于同一套张正友标定算法，都要在多角度图像里完整入镜。差别不在谁能算出参数，而在哪种现场条件下特征更不容易丢。视场倾斜大、光照又不稳定时，这一点尤其要提前想清楚。

<a id="chinese-section-6"></a>

## 纸质板与石英光刻板的分界

板本身分档，精度等级决定材质：

| 材质 | 尺寸误差来源 | 图案尺寸误差 | 适用精度 |
|---|---|---|---|
| 普通纸质打印板 | 热胀、打印尺寸偏差 | 难以约束 | 毫米级低精度测量 |
| 石英光刻标定板 | 光刻工艺控制 | ±1μm 以内 | 微米级显微测量 |

这条分界不能靠"多拍几张"跨过去。纸质板的热胀与打印偏差属于板自身的尺寸问题，姿态再多样也补不回来；反过来，微米级显微测量若不换石英光刻板，特征间距本身就不准，重建尺寸与标称尺寸自然对不上。材质选错，后面每一步都在校正一个错的尺度。

<a id="chinese-section-7"></a>

## 面积覆盖与特征点像素尺寸

板的图案对了，还要在画面里占够位置：

| 检查项 | 要求 | 不满足的后果 |
|---|---|---|
| 标定板面积 | 覆盖成像画面 1/3~1/2 | 姿态约束不足，参数欠约束 |
| 特征点成像像素尺寸 | 不小于 5~10 像素 | 特征识别精度大幅下降 |
| 各姿态下的入镜 | 平面板完整入镜 | 部分参数解算不稳 |

这两项属于采集前的静态核查，靠调整板与相机的距离、以及板的物理尺寸就能处理。把它们放在选板环节核一遍，比采完图再回头补拍省事；两项都能在采图前直接看出来，不必等参数解算完才发现。

<a id="chinese-section-8"></a>

## 7×10 与 9×12 怎么挑

常规试验选 7×10 或 9×12 棋盘格即可，微米级高精度测试用光刻圆点板。规格的选择跟着视场走：板面要在画面中心、四角与边缘的分布里都保持完整，同时让特征点成像不小于 5~10 像素。

| 常规规格 | 对应做法 | 关联要求 |
|---|---|---|
| 7×10 棋盘格 | 常规 DIC 试验 | 面积覆盖画面 1/3~1/2 |
| 9×12 棋盘格 | 视场较大时增加特征点 | 特征点成像不小于 5~10 像素 |
| 光刻圆点板 | 微米级高精度测试 | 图案尺寸误差 ±1μm 以内 |

<a id="chinese-section-9"></a>

## 基底材料与长期稳定性

采集规范要求全程刚性固定：标定板、相机支架不可晃动弯曲。基底材料在这里起作用——陶瓷、石英基底平整度与热稳定性更强，适合高精度长期试验。板在倾斜 20°~30° 时若自身有弯曲，姿态数据里就混进了板形的偏差；支架与板同时刚性，多姿态图像才只反映板的位置变化。

| 基底 | 特性 | 适用场景 |
|---|---|---|
| 陶瓷 | 平整度、热稳定性更强 | 高精度长期试验 |
| 石英 | 平整度、热稳定性更强，可光刻 | 微米级显微测量 |
| 普通纸质 | 有热胀与打印尺寸偏差 | 毫米级低精度测量 |

<a id="chinese-section-10"></a>

## 选板决策清单

| 精度等级 | 板型 | 材质 | 尺寸核查 |
|---|---|---|---|
| 毫米级低精度测量 | 7×10 / 9×12 棋盘格 | 普通纸质打印板 | 面积 1/3~1/2，特征点不小于 5~10 像素 |
| 微米级显微测量 | 光刻圆点板 | 石英光刻标定板 | 图案尺寸误差 ±1μm 以内 |

六步流程的第一步是按需选板，第二步才固定支架、调焦调光圈并对焦。把这张清单在动手前走一遍，第三步采 15~25 张多角度图时才不会发现板根本不合适；清单核完再进入固定与调焦，能把返工压在采集之前。

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定精度等级

先明确是毫米级低精度测量还是微米级显微测量，据此确定材质档位，避免用板精度去猜测量结果。

### 确定板型与材质

常规选 7×10 或 9×12 棋盘格，微米级选光刻圆点板；检查陶瓷或石英基底是否平整、图案是否完好。

### 核对视场与尺度

把板放进画面，确认多姿态下平面板完整入镜，并让标定板面积覆盖成像画面 1/3~1/2。

### 核查面积与像素尺寸

逐姿态看特征点成像像素尺寸是否不小于 5~10 像素；不满足就调整板与相机的距离或更换规格。

### 记录并锁定板与参数

记录板型、规格、材质与基底，随后固定支架、调焦调光圈并对焦，全程保持位置与光学参数不变。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把选板作为标定流程的起点：图案类型、材质与尺度先定下来，多姿态采集与参数解算才有共同的输入，内参、外参与畸变系数沿同一套输入统一解算，减少在不同工具间搬运参数造成的错漏。

成立条件：标定前要有一块与测量尺度匹配的标定板，板面平整、图案完好，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位。边界：板选得再合适，也只是提供可信的特征输入，弥补不了支架晃动、光照突变、散斑质量差带来的误差；镜头、光圈、对焦或相机位置一旦变动，这套特征输入便与标定时的状态脱开。配置过剩的情形也很常见：只是毫米级精度、单次定性观察，用纸质标定板配常规流程即可，硬上石英光刻板和微米级全套标定，多花钱也换不来对应的价值。

<a id="chinese-section-13"></a>

## 常见问答

### 圆点阵列一定比棋盘格更准吗？

不一定。圆点阵列抗光照干扰强，但大视场倾斜拍摄时圆投影成椭圆，会产生微小系统偏差，需软件补偿；棋盘格角点识别成熟稳定，通用性更强。按现场光照与视场条件选更稳妥。

### 纸质板能不能靠多拍图补到微米级？

不能。纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量必须选石英光刻标定板，图案尺寸误差控制在 ±1μm 以内。

### 板面在画面里占多少才合适？

标定板面积需覆盖成像画面 1/3~1/2，特征点成像像素尺寸不小于 5~10 像素，否则特征识别精度大幅下降。

<a id="chinese-section-14"></a>

## 结语

选板是把精度等级翻译成一块具体的板：板型决定特征怎么提，材质决定尺度准不准，面积与像素尺寸决定特征找不找得到。这三件事在采图之前定下来，后面的固定、采集、解算与重建验证才有意义；板的分档、图案的识别方式与尺寸的核查，共同决定这套映射能落到哪一级精度。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Choosing a calibration target: checkerboard and dot array, paper and quartz boundaries

## Contents

- [Executive answer](#english-section-1)
- [How the two target types work](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Dot array: ellipse fitting and lighting resistance](#english-section-4)
- [A comparison of the two target types](#english-section-5)
- [Where paper ends and quartz lithography begins](#english-section-6)
- [Area coverage and feature pixel size](#english-section-7)
- [Choosing between 7×10 and 9×12](#english-section-8)
- [Substrate material and long-term stability](#english-section-9)
- [A target-selection checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Set the accuracy class first, then argue about the pattern. A DIC algorithm can reach 0.01-pixel theoretical accuracy, yet a reconstruction test on a calibration target may show tens of microns of error and strain maps full of phantom features. The root is usually camera calibration, which maps pixel coordinates to real-world coordinates and underpins every displacement and strain value, with the target as its input. Two mainstream patterns exist: the checkerboard uses mature corner detection reaching 0.1-pixel localisation with subpixel refinement; the dot array uses ellipse fitting for circle centres, resists lighting variation, and suits industrial high-accuracy inspection. Ordinary printed paper expands with heat and carries printing bias, so it suits only millimetre-level, low-accuracy measurement; micrometre microscopy needs a quartz lithography target whose pattern error stays within ±1μm. The target must cover 1/3 to 1/2 of the image, and features must image at no less than 5 to 10 pixels.

<a id="english-section-2"></a>

## How the two target types work

Industry practice widely uses Zhang's method: several views of a planar target solve all intrinsics, extrinsics and distortion parameters in one pass. What differs between patterns is how features are extracted: a checkerboard offers corners at black-and-white boundaries, a dot array offers circle centres. Choosing a target is choosing a feature-extraction route.

A finer pattern is not automatically better. Features must be found accurately before solving begins; a dense pattern imaged at only a few pixels still loses recognition accuracy, which is why the six-step workflow puts target selection first.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Stable feature detection | Checkerboard corners | Mature and stable, 0.1-pixel localisation with subpixel refinement |
| Resistance to lighting | Dot-array ellipse fitting | Circle centres, resistant to lighting variation |
| Scale matched to accuracy | Paper / quartz lithography target | Pattern error within ±1μm |
| Adequate feature size | Area and pixel-size check | Covers 1/3 to 1/2 of the frame, features no less than 5 to 10 pixels |
| Verifiable result | Reconstructed standard spacing | Reconstructed size compared with nominal size |

The object is the XTDIC stereo system, and target selection decides whether its feature input can be trusted.

<a id="english-section-4"></a>

## Dot array: ellipse fitting and lighting resistance

The dot array takes another route: ellipse fitting locates circle centres, resists lighting variation, and is used in industrial high-accuracy inspection. Its cost appears in tilted large-field imaging, where circles project into ellipses and create a small systematic bias that software must compensate.

<a id="english-section-5"></a>

## A comparison of the two target types

Placing recognition method, strength and limitation side by side makes the choice straightforward:

| Target | Recognition | Strength | Limitation |
|---|---|---|---|
| Checkerboard | Corner detection with subpixel refinement | Mature, stable, versatile | Corners sensitive to reflections on black-and-white squares |
| Dot array | Ellipse fitting for circle centres | More resistant to lighting variation | Tilted large-field imaging turns circles into ellipses, creating a small systematic bias software must compensate |

<a id="english-section-6"></a>

## Where paper ends and quartz lithography begins

Targets come in grades, and the accuracy class decides the material:

| Material | Source of size error | Pattern size error | Accuracy class |
|---|---|---|---|
| Printed paper | Thermal expansion, printing bias | Hard to constrain | Millimetre-level, low-accuracy measurement |
| Quartz lithography | Controlled lithography process | Within ±1μm | Micrometre microscopy |

This boundary cannot be crossed by capturing more images, since thermal expansion and printing bias belong to the target itself. A wrong material means every later step corrects a wrong scale.

<a id="english-section-7"></a>

## Area coverage and feature pixel size

The pattern can be right yet occupy too little of the frame:

| Check | Requirement | Consequence if unmet |
|---|---|---|
| Target area | Covers 1/3 to 1/2 of the image | Weak pose constraints, under-constrained parameters |
| Feature pixel size | No less than 5 to 10 pixels | Feature recognition accuracy drops sharply |
| Appearance in each pose | Planar target fully in frame | Some parameters solve unstably |

<a id="english-section-8"></a>

## Choosing between 7×10 and 9×12

Routine work uses a 7×10 or 9×12 checkerboard; micrometre high-accuracy testing uses a lithography dot target. The specification follows the field of view.

| Routine specification | Usage | Related requirement |
|---|---|---|
| 7×10 checkerboard | Routine DIC tests | Area covers 1/3 to 1/2 of the image |
| 9×12 checkerboard | More features for a larger field | Features image at no less than 5 to 10 pixels |
| Lithography dot target | Micrometre high-accuracy testing | Pattern error within ±1μm |

<a id="english-section-9"></a>

## Substrate material and long-term stability

Capture rules call for rigid mounting throughout: the target and camera stand must not move or flex. Ceramic and quartz substrates offer better flatness and thermal stability for long-term high-accuracy campaigns.

| Substrate | Property | Suitable scenario |
|---|---|---|
| Ceramic | Better flatness and thermal stability | Long-term high-accuracy campaigns |
| Quartz | Better flatness and thermal stability, lithography capable | Micrometre microscopy |
| Printed paper | Thermal expansion and printing bias | Millimetre-level, low-accuracy measurement |

<a id="english-section-10"></a>

## A target-selection checklist

| Accuracy class | Pattern | Material | Size check |
|---|---|---|---|
| Millimetre-level, low-accuracy | 7×10 / 9×12 checkerboard | Printed paper | Area 1/3 to 1/2, features no less than 5 to 10 pixels |
| Micrometre microscopy | Lithography dot target | Quartz lithography | Pattern error within ±1μm |

Step one of the six-step workflow is choosing the target; step two fixes the stand, sets focus and aperture.

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the accuracy class

Decide between millimetre-level, low-accuracy measurement and micrometre microscopy, then set the material grade.

### Fix pattern and material

Use a 7×10 or 9×12 checkerboard routinely and a lithography dot target for micrometre work; check that the substrate is flat.

### Check field of view and scale

Confirm the planar target appears fully across poses, covering 1/3 to 1/2 of the image.

### Verify area and pixel size

Check pose by pose that features image at no less than 5 to 10 pixels; if not, change the target distance.

### Record and lock the target and parameters

Record pattern, specification, material and substrate, then fix the stand, set focus and aperture, and keep optical parameters unchanged.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC makes target selection the starting point of its calibration workflow: with pattern, material and scale settled, capture and parameter solving share one input, and intrinsics, extrinsics and distortion are solved together.

Preconditions: a target matched to the measurement scale, a flat board, a stable environment, a rigid stand and clean lenses. Boundary: a well-chosen target only supplies trustworthy feature input; it cannot offset stand motion or lighting change, and any change to lens, aperture, focus or camera position voids the calibration. Over-configuration is common: for millimetre-level accuracy or a single qualitative observation, a printed paper target with the routine workflow is enough, and forcing a quartz lithography target costs more without matching value.

<a id="english-section-13"></a>

## Frequently asked questions

### Is a dot array always more accurate than a checkerboard?

Not necessarily. A dot array resists lighting variation, but tilted large-field imaging turns circles into ellipses and creates a small systematic bias software must compensate; checkerboard corners are more versatile.

### Can a paper target reach micrometre accuracy by capturing more images?

No. Printed paper expands with heat and carries printing bias, so it suits only millimetre-level work; micrometre microscopy needs a quartz lithography target with pattern error within ±1μm.

### How much of the frame should the target occupy?

The target area must cover 1/3 to 1/2 of the image, and features must image at no less than 5 to 10 pixels, otherwise recognition accuracy drops sharply.

<a id="english-section-14"></a>

## Conclusion

Target selection translates an accuracy class into a concrete board: the pattern decides how features are extracted, the material decides whether the scale is right, and area plus pixel size decide whether features can be found at all.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
