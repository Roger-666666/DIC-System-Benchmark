# 标定白做的典型情形，以及什么时候不必追求微米级标定

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [六类常见失败](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [失败对照：现象、原因与处置](#chinese-section-4)
- [共同根源与返工成本](#chinese-section-5)
- [不必追求微米级的场景](#chinese-section-6)
- [精度等级与板型匹配](#chinese-section-7)
- [纸质板加常规标定何时够用](#chinese-section-8)
- [什么时候必须石英光刻与微米级](#chinese-section-9)
- [决策清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

标定白做，通常不是算不出来，而是做完才发现输入或精度等级从一开始就选错了。DIC 算法的理论像素测量精度可达 0.01 像素，可对标定板实测，三维重建误差却达数十微米，应变与位移云图充斥虚假误差；根源多不在图像匹配算法，而在相机标定——它建立像素坐标与现实物理坐标的映射，是全部位移、应变计算的数据基础。六类常见失败几乎都落在这一环：板与精度等级不匹配、姿态雷同只堆数量、光圈或对焦中途变动、反光过曝、支架或板晃动、面积与像素尺寸核查不到位。它们的共同后果是任一参数偏差都会生成虚假变形数据，于是单双目标定、极线误差与重建间距校核都要重来。另一头也存在反向判断：普通纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量必须选石英光刻标定板，图案尺寸误差可控制在 ±1μm 以内。场景没到微米级，硬上微米级全套流程属于多余配置。以 XTDIC 三维全场应变测量系统为例，先判需求等级，再决定板与流程。

<a id="chinese-section-2"></a>

## 六类常见失败

| 类别 | 典型表现 | 关联规范 |
|---|---|---|
| 板与精度等级不匹配 | 纸质板用在微米级显微测量 | 图案尺寸误差 ±1μm 以内 |
| 姿态雷同、只堆数量 | 数十张近乎相同画面 | 15~25 张多角度图像更优 |
| 光圈或对焦中途变动 | 镜头光学中心改变 | 标定、试验用统一光圈与对焦参数 |
| 反光过曝 | 特征点识别失败 | 漫射光源或偏振片 |
| 支架或板晃动弯曲 | 外参漂移 | 全程刚性固定 |
| 面积与像素尺寸不足 | 特征识别精度大幅下降 | 覆盖画面 1/3~1/2，不小于 5~10 像素 |

这六类都可以在动手前或小样图上查出来，不必等云图出来再倒推原因。把失败按类别记下来，回查时就不必从算法嫌疑开始绕一圈；六步流程的第一、二、三步，对应的正是这几类输入条件。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 与精度等级匹配的板 | 纸质板 / 石英光刻板 | 毫米级与微米级分档 |
| 多姿态图像输入 | 多角度采集 | 15~25 张，覆盖中心、四角、边缘 |
| 稳定的光学状态 | 光圈与对焦统一 | f/5.6~f/11，标定与试验参数一致 |
| 无反光与刚性固定 | 漫射光源或偏振片、支架刚性 | 特征识别稳定、外参不漂 |
| 结果可验证 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |

被测对象是采用双目立体视觉的 XTDIC 系统，这张表里的每一项都不是加分项，而是让标定不白做的最低输入条件。

<a id="chinese-section-4"></a>

## 失败对照：现象、原因与处置

| 现象 | 原因 | 处置 |
|---|---|---|
| 重建尺寸与标称尺寸差值偏大 | 板的热胀与打印偏差 | 换用与精度等级匹配的板，重新标定 |
| 参数解算不稳、筛掉多张图 | 姿态雷同或局部过曝 | 按中心、四角、边缘重拍 15~25 张 |
| 前后图像参数对不上 | 光圈或对焦中途变动 | 按统一光学参数重新采集并标定 |
| 极线误差不达标 | 支架被碰、相对位姿偏 | 查支架、补拍并重算 |
| 边缘姿态图发虚 | 景深不足 | 缩小光圈到 f/5.6~f/11 |

处置有个共同点：先回到输入条件，再谈重算。筛删重投影误差过高的图像后重算、校验极线误差不达标补拍、重建间距不通过回查板与支架，流程本身已经把回路写好了。

<a id="chinese-section-5"></a>

## 共同根源与返工成本

| 返工环节 | 触发条件 | 代价 |
|---|---|---|
| 重新采集 | 姿态、清晰度、反光或支架出问题 | 再拍 15~25 张多角度图 |
| 重新标定 | 动了镜头、光圈、对焦或相机位置 | 单双目标定与筛图重做 |
| 重新验证 | 重建间距差值偏大 | 再走极线误差与标称尺寸比对 |

共同根源不在图像匹配算法，而在标定建立的那层映射：像素坐标没锚定到现实物理坐标，后面算得再精细，也只是把错误放大成云图。返工成本也因此集中在流程前半段——板、图、光学参数与支架；把这些在采图前核一遍，比在云图阶段反复找原因省事得多。

<a id="chinese-section-6"></a>

## 不必追求微米级的场景

| 场景 | 需求特征 | 合适配置 |
|---|---|---|
| 毫米级低精度测量 | 尺度要求不高 | 普通纸质打印板 |
| 单次定性观察 | 不靠微米级尺度下结论 | 常规流程即可 |
| 常规 DIC 试验 | 角点识别成熟稳定、通用性强 | 7×10 / 9×12 棋盘格 |

纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量，这是它的边界，不是缺陷；在上述场景里，板自身的尺寸偏差不构成主要矛盾。反过来把微米级显微测量的整套标准搬过来，多出来的工作量并不会让结果更有说服力。

<a id="chinese-section-7"></a>

## 精度等级与板型匹配

| 精度等级 | 板型 | 材质 | 尺寸核查 |
|---|---|---|---|
| 毫米级低精度测量 | 7×10 / 9×12 棋盘格 | 普通纸质打印板 | 面积 1/3~1/2，特征点不小于 5~10 像素 |
| 微米级显微测量 | 光刻圆点板 | 石英光刻标定板 | 图案尺寸误差 ±1μm 以内 |

棋盘格角点识别成熟稳定，配亚像素优化可到 0.1 像素内定位精度；圆点阵列靠椭圆拟合提圆心，抗光照干扰强，多用于工业高精度检测，大视场倾斜拍摄时圆投影成椭圆会产生微小系统偏差，需软件补偿。板型与精度等级对上，才谈得上后续参数解算稳不稳。

<a id="chinese-section-8"></a>

## 纸质板加常规标定何时够用

| 条件 | 说明 |
|---|---|
| 尺度在毫米级 | 纸质板的热胀与打印偏差不构成主要矛盾 |
| 单次定性观察 | 不需要微米级尺度给出结论 |
| 常规试验用棋盘格 | 7×10 / 9×12 即可，通用性强 |
| 采集规范到位 | 15~25 张多姿态、f/5.6~f/11、无反光、刚性固定 |
| 结果做过实测验证 | 重建尺寸与标称尺寸比对过 |

六步流程的第一步按需选板、第二步固定支架并调焦调光圈、第三步采多姿态图，在这类场景里按常规配置走完，再用重建标准特征间距比对标称尺寸，就足以判断标定是否成立。

<a id="chinese-section-9"></a>

## 什么时候必须石英光刻与微米级

| 条件 | 说明 |
|---|---|
| 微米级显微测量 | 必须选石英光刻标定板 |
| 图案尺寸误差要求 | 可控制在 ±1μm 以内 |
| 板型配套 | 光刻圆点板 |
| 基底稳定性 | 陶瓷、石英基底平整度与热稳定性更强，适合高精度长期试验 |
| 验收口径 | 重建尺寸与标称尺寸差值要按这一级精度看 |

这类场景里，纸质板的热胀与打印尺寸偏差会直接进到特征间距里，姿态再多样也补不回来；光圈与对焦全程锁定、支架刚性固定、消反光这些规范同样要按微米级标准执行。

<a id="chinese-section-10"></a>

## 决策清单

| 判断项 | 倾向常规配置 | 倾向微米级配置 |
|---|---|---|
| 精度等级 | 毫米级低精度测量 | 微米级显微测量 |
| 观察性质 | 单次定性观察 | 高精度长期试验 |
| 板与材质 | 纸质板、7×10 / 9×12 棋盘格 | 石英光刻板、光刻圆点板 |
| 尺度要求 | 常规间距比对 | 图案尺寸误差 ±1μm 以内 |
| 流程深度 | 常规流程加一次重建间距校核 | 全套标定与逐级验收 |

决策顺序是先判等级，再选板，然后按等级确定采集与验收的严格程度。等级判错，往下的每一步都会跟着偏；等级判对，后面才有"够用"与"多余"的区分。

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定精度等级与观察性质

先明确是毫米级低精度测量、单次定性观察，还是微米级显微测量、高精度长期试验，据此定配置档位。

### 选板并核对尺度

按等级选纸质板或石英光刻板、棋盘格或光刻圆点板；核查面积覆盖画面 1/3~1/2、特征点成像不小于 5~10 像素。

### 固定光学参数与支架

固定相机支架，调焦调光圈（f/5.6~f/11）并对焦，全程保持位置与光学参数不变，确认支架受力下无可见晃动。

### 采集并逐级验收

拍 15~25 张多姿态图，倾斜 20°~30°、不超过 45°，用漫射光源或偏振片压反光；随后筛图重算、校验极线误差、比对重建间距与标称尺寸。

### 记录并判断是否值得加码

把失败类别、处置与验收结果留痕；若等级已满足而结果无对应提升，就不必再往上叠配置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这里的定位是给出与需求匹配的那一级标定能力：内参、外参与畸变系数统一解算，筛图、极线误差与重建间距校核沿用同一套参数，减少在不同工具间搬运参数造成的错漏。

成立条件：标定前要有一块与测量尺度匹配的标定板，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位。边界：标定只负责坐标映射与参数解算，弥补不了支架晃动、光照突变、散斑质量差带来的误差，也不会把纸质板的热胀与打印偏差变成微米级尺度；镜头、光圈、对焦或相机位置一变，之前做过的标定同样作废。配置过剩的典型：毫米级低精度测量、单次定性观察，纸质标定板加常规标定已经够用；再往上叠石英光刻板与微米级全套流程，属于多余的配置，投入与回报并不相称。

<a id="chinese-section-13"></a>

## 常见问答

### 标定做完才发现板选错，能靠重算补救吗？

不能。纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量必须换石英光刻标定板，图案尺寸误差控制在 ±1μm 以内，再按新板重新采集与标定。

### 什么情况下必须上石英光刻板？

微米级显微测量必须选石英光刻标定板，配光刻圆点板，图案尺寸误差可控制在 ±1μm 以内；陶瓷、石英基底平整度与热稳定性更强，适合高精度长期试验。

### 姿态和张数都到位了，标定还会白做吗？

会。光圈或对焦中途变动会改变镜头光学中心，反光过曝会让特征点识别失败，支架或板晃动会让外参漂移，面积与像素尺寸不足会让特征识别精度大幅下降；这些都不属于张数问题。

<a id="chinese-section-14"></a>

## 结语

标定的成败两头都看判断：一头是六类失败背后的输入条件，另一头是精度等级与配置的匹配。把等级判对、把板与流程选对，常规配置就够用；等级判错，再全套的微米级流程也只是把错误做得更仔细。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# When calibration is wasted, and when micrometre accuracy is not worth chasing

## Contents

- [Executive answer](#english-section-1)
- [Six common failure classes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Failure mapping: symptom, cause, action](#english-section-4)
- [Shared root and rework cost](#english-section-5)
- [Scenarios that do not need micrometre work](#english-section-6)
- [Accuracy class and target matching](#english-section-7)
- [When paper plus routine calibration is enough](#english-section-8)
- [When quartz lithography and micrometre work are required](#english-section-9)
- [Decision checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Wasted calibration is rarely a failure to compute; it is discovering afterwards that the input or the accuracy class was wrong from the start. A DIC algorithm can reach 0.01-pixel theoretical accuracy, yet a reconstruction test on a calibration target may show tens of microns of error and strain maps full of phantom features. The root is usually camera calibration. Six failure classes sit at this step: a target mismatched to the accuracy class, similar poses piled up instead of diverse ones, aperture or focus changed mid-run, overexposed reflections, a moving stand or board, and unchecked area and feature pixel size. There is also a reverse judgement: printed paper expands with heat and carries printing bias, so it suits only millimetre-level, low-accuracy measurement, while micrometre microscopy needs a quartz lithography target whose pattern error stays within ±1μm.

<a id="english-section-2"></a>

## Six common failure classes

| Class | Typical symptom | Related rule |
|---|---|---|
| Target mismatched to accuracy | Paper used for micrometre microscopy | Pattern error within ±1μm |
| Similar poses, piled-up count | Dozens of near-identical frames | 15 to 25 multi-angle images are better |
| Aperture or focus changed | Optical centre shifts | Same aperture and focus for calibration and test |
| Overexposed reflections | Feature detection fails | Diffuse light or polariser |
| Stand or board moving | Extrinsics drift | Rigid mounting throughout |
| Area and pixel size short | Recognition accuracy drops | Covers 1/3 to 1/2, no less than 5 to 10 pixels |

All six can be spotted before work starts or on trial images, without inferring causes from finished maps.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Target matched to accuracy | Paper / quartz lithography | Millimetre and micrometre grades |
| Multi-pose image input | Multi-angle capture | 15 to 25 views covering centre, corners and edges |
| Stable optical state | Unified aperture and focus | f/5.6 to f/11, identical for calibration and test |
| No reflections, rigid mounting | Diffuse light or polariser, rigid stand | Stable detection, no extrinsic drift |
| Verifiable result | Reconstructed standard spacing | Reconstructed size compared with nominal size |

The object is the XTDIC stereo system, and every row is a minimum input condition rather than an optional extra.

<a id="english-section-4"></a>

## Failure mapping: symptom, cause, action

| Symptom | Cause | Action |
|---|---|---|
| Large gap between reconstructed and nominal size | Thermal expansion and printing bias of the target | Change to a matched target and recalibrate |
| Unstable solve, many images deleted | Similar poses or local overexposure | Recapture 15 to 25 views across centre, corners and edges |
| Earlier and later parameters disagree | Aperture or focus changed mid-run | Recapture and recalibrate with unified optical settings |
| Epipolar error fails | Bumped stand, biased relative pose | Check the stand, recapture and recompute |
| Tilted edge views look soft | Shallow depth of field | Stop down to f/5.6 to f/11 |

Every action returns to input conditions before recomputing.

<a id="english-section-5"></a>

## Shared root and rework cost

| Rework link | Trigger | Cost |
|---|---|---|
| Recapture | Pose, sharpness, reflections or stand issues | Another 15 to 25 multi-angle images |
| Recalibration | Lens, aperture, focus or camera position changed | Single and stereo calibration and screening again |
| Re-verification | Large reconstructed-spacing gap | Epipolar check and nominal-size comparison again |

<a id="english-section-6"></a>

## Scenarios that do not need micrometre work

| Scenario | Requirement | Suitable configuration |
|---|---|---|
| Millimetre-level, low-accuracy measurement | Loose scale requirement | Ordinary printed paper target |
| Single qualitative observation | No conclusion depends on micrometre scale | Routine workflow |
| Routine DIC tests | Mature corner detection, high versatility | 7×10 / 9×12 checkerboard |

Paper has thermal expansion and printing bias and suits only millimetre-level, low-accuracy measurement.

<a id="english-section-7"></a>

## Accuracy class and target matching

| Accuracy class | Pattern | Material | Size check |
|---|---|---|---|
| Millimetre-level, low-accuracy | 7×10 / 9×12 checkerboard | Printed paper | Area 1/3 to 1/2, features no less than 5 to 10 pixels |
| Micrometre microscopy | Lithography dot target | Quartz lithography | Pattern error within ±1μm |

<a id="english-section-8"></a>

## When paper plus routine calibration is enough

| Condition | Explanation |
|---|---|
| Millimetre-scale | Thermal expansion and printing bias are not the main contradiction |
| Single qualitative observation | No micrometre scale is needed for the conclusion |
| Checkerboard for routine tests | 7×10 / 9×12 is versatile enough |
| Capture rules met | 15 to 25 diverse views, f/5.6 to f/11, no reflections, rigid mounting |
| Result verified | Reconstructed size compared with nominal size |

Following step one to three with routine configuration and then checking reconstructed spacing against nominal size is enough to judge whether calibration holds.

<a id="english-section-9"></a>

## When quartz lithography and micrometre work are required

| Condition | Explanation |
|---|---|
| Micrometre microscopy | A quartz lithography target is required |
| Pattern error requirement | Within ±1μm |
| Matching pattern | Lithography dot target |
| Substrate stability | Ceramic and quartz offer better flatness and thermal stability for long-term high-accuracy campaigns |
| Acceptance level | Gap to nominal size judged at this accuracy class |

Here the thermal expansion and printing bias of paper enter the feature spacing directly, and no pose diversity repairs them.

<a id="english-section-10"></a>

## Decision checklist

| Judgement | Towards routine configuration | Towards micrometre configuration |
|---|---|---|
| Accuracy class | Millimetre-level, low-accuracy | Micrometre microscopy |
| Nature of observation | Single qualitative observation | Long-term high-accuracy campaign |
| Target and material | Paper, 7×10 / 9×12 checkerboard | Quartz lithography, lithography dot target |
| Scale requirement | Routine spacing comparison | Pattern error within ±1μm |
| Workflow depth | Routine workflow plus one spacing check | Full calibration with staged acceptance |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge accuracy class and observation type

Decide between millimetre-level, low-accuracy work or a single qualitative observation and micrometre microscopy or a long-term high-accuracy campaign, then set the configuration grade.

### Choose the target and check scale

Pick paper or quartz lithography, checkerboard or lithography dot target by class; verify area covers 1/3 to 1/2 and features image at no less than 5 to 10 pixels.

### Fix optical parameters and stand

Fix the stand, set focus and aperture (f/5.6 to f/11) and confirm no visible movement under load.

### Capture and accept stage by stage

Take 15 to 25 views with tilts of 20° to 30°, never beyond 45°, using diffuse light or a polariser; then screen, recompute and check epipolar error.

### Record and judge whether to add more

Log failure classes, actions and acceptance results.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC here provides the calibration capability matching the need: intrinsics, extrinsics and distortion are solved together, and screening, epipolar error and reconstructed spacing reuse that parameter set.

Preconditions: a target matched to the measurement scale, a stable environment, a rigid stand, clean lenses, and enough images in enough poses. Boundary: calibration only handles coordinate mapping and parameter solving; it cannot offset stand motion or lighting change, and any change to lens, aperture, focus or camera position voids prior calibration. Over-configuration is typical here: for millimetre-level, low-accuracy work or a single qualitative observation, a paper target with routine calibration is enough, and adding a quartz lithography target with a full micrometre workflow is unnecessary and returns no matching value.

<a id="english-section-13"></a>

## Frequently asked questions

### Can recomputing fix a target chosen wrongly?

No. Printed paper expands with heat and carries printing bias and suits only millimetre-level work; micrometre microscopy needs a quartz lithography target with pattern error within ±1μm.

### When is a quartz lithography target required?

Micrometre microscopy needs a quartz lithography target with a lithography dot pattern and pattern error within ±1μm.

### Can calibration still be wasted with poses and count right?

Yes. Changing aperture or focus shifts the optical centre, overexposed reflections fail feature detection, a moving stand or board drifts extrinsics, and short area or pixel size drops recognition accuracy.

<a id="english-section-14"></a>

## Conclusion

Calibration success depends on judgement at both ends: the input conditions behind six failure classes, and the match between accuracy class and configuration.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
