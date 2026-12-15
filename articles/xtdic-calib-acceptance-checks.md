# 标定结果怎么验收：重投影误差、极线误差与重建间距校核

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [验收的三道关](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [重投影误差筛图](#chinese-section-4)
- [极线误差](#chinese-section-5)
- [重建间距与标称尺寸](#chinese-section-6)
- [三关对照](#chinese-section-7)
- [不达标怎么处置](#chinese-section-8)
- [验收记录与一次通过的条件](#chinese-section-9)
- [与六步流程的衔接](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

参数解出来不等于解对了，验收就是把这句话落到可查的三道关上。DIC 算法的理论像素测量精度可达 0.01 像素，可对标定板实测，三维重建误差却达数十微米，应变与位移云图充斥虚假误差；根源多不在图像匹配算法，而在相机标定——它建立像素坐标与现实物理坐标的映射，是全部位移、应变计算的数据基础。六步标准流程里，前三步是选板、固定与采集，第四步单相机独立标定要筛删重投影误差过高的图像后重算，第五步双目立体标定要校验极线误差、不达标补拍，第六步才是结果实测验证：重建标定板标准特征间距，对比重建尺寸与标称尺寸差值。三道关各有各的管辖范围：重投影误差看图像平面，极线误差看双目拼合，重建间距看物理量。前五步算得再顺，第六步不过关，仍然不能把参数交给位移、应变计算。以 XTDIC 三维全场应变测量系统为例，验收是标定流程交出结果前的最后一道口子。

<a id="chinese-section-2"></a>

## 验收的三道关

把验收拆成三道关，是因为三类误差长在不同地方。重投影误差属于图像平面的统计量，反映标定参数把特征点投回图像时差了多少；极线误差属于双目立体关系，反映左右两张图的拼合是否对得上；重建间距是实测校核，拿重建出来的标准特征间距与标称尺寸比差值，直接看物理量准不准。

三道关顺序也不能颠倒：先筛图再重算，参数才稳定；单相机参数稳了，双目立体标定的极线误差才有意义；双目关系对了，重建间距的比对才是在检验标定本身，而不是在替前面的错误背锅。任一参数偏差都会生成虚假变形数据，所以验收不是走过场的签字，而是把参数放进三个不同层面各查一遍。把三道关拆开，也方便在不达标时按层回查，不至于把所有偏差都归到算法上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 图像层面的筛图 | 单相机独立标定 | 删除重投影误差过高图像后重算 |
| 双目层面的校验 | 双目立体标定 | 校验极线误差，不达标补拍 |
| 物理量的实测校核 | 重建标准特征间距 | 重建尺寸与标称尺寸比对 |
| 与精度匹配的板 | 纸质板 / 石英光刻板 | 图案尺寸误差 ±1μm 以内 |
| 可追溯的过程 | 验收记录 | 补拍、重标、换板、查支架留痕 |

被测对象是采用双目立体视觉的 XTDIC 系统，三道关都围绕它解出的同一套内参、外参与畸变系数展开。

<a id="chinese-section-4"></a>

## 重投影误差筛图

| 环节 | 动作 | 判据与后果 |
|---|---|---|
| 单相机独立标定 | 逐图看重投影误差 | 误差过高的图像筛删 |
| 筛删之后 | 重新计算参数 | 不重算等于白筛 |
| 筛掉太多图 | 回查采集规范 | 姿态、清晰度或反光有一关没把住 |

这是第一道关，也是流程里明确写出的动作：单相机独立标定，筛删重投影误差过高的图像后重算。局部过曝、特征点识别失败的图，往往就是在这里被剔掉的。要留意的是，筛图只能改善参数解算的输入，不能替代后面两道关；判据是误差高低，不是张数够不够，留下来的图要重新参与同一套参数解算。

<a id="chinese-section-5"></a>

## 极线误差

| 环节 | 动作 | 判据与后果 |
|---|---|---|
| 双目立体标定 | 校验极线误差 | 不达标就补拍 |
| 补拍之后 | 重新计算 | 与整套图一起重算 |
| 相对位姿偏差 | 回查支架与相机位置 | 三维坐标会整体性地偏 |

3D-DIC 比 2D 多出来的那组双相机相对位姿，是把左右两张图拼成三维点云的关键。极线误差校验的正是这层拼合关系；双目标定没做扎实，三维坐标就会整体性地偏，点云也会整体偏移或变形；极线误差合格，说明左右图能按同一套相对位姿拼起来，但还没回答尺寸准不准。

<a id="chinese-section-6"></a>

## 重建间距与标称尺寸

| 环节 | 动作 | 判据与后果 |
|---|---|---|
| 结果实测验证 | 重建标定板标准特征间距 | 与标称尺寸比对差值 |
| 差值偏大 | 回查板、支架与采集参数 | 重新标定 |
| 尺度本身不准 | 核对板型与材质 | 纸质板热胀、打印偏差 |

第六步才见真章：参数算出来了，不代表它算对了。重建间距是在物理量层面做的实测校核，与重投影误差这类图像平面统计量不是一回事。微米级显微测量若用错板，图案尺寸误差没有控制在 ±1μm 以内，重建尺寸与标称尺寸自然对不上。

<a id="chinese-section-7"></a>

## 三关对照

| 关口 | 看什么层面 | 不达标时的动作 |
|---|---|---|
| 重投影误差 | 图像平面统计量 | 筛删过高图像后重算 |
| 极线误差 | 双目拼合关系 | 不达标补拍 |
| 重建间距 | 物理量实测 | 比对标称尺寸差值，重新标定 |

三关共用同一批多角度图像与同一套解算结果，但回答的是三个不同问题：特征投回去准不准、左右图拼得对不对、重建出来的尺寸真不真。只用其中一关下结论，容易漏掉另外两类偏差。

<a id="chinese-section-8"></a>

## 不达标怎么处置

| 不达标表现 | 可能原因 | 处置 |
|---|---|---|
| 重投影误差过高图像多 | 散焦、反光、姿态雷同 | 补拍后筛图重算 |
| 极线误差不达标 | 支架微动、相对位姿偏 | 查支架、补拍并重算 |
| 重建尺寸与标称尺寸差值偏大 | 板型或材质不匹配 | 换板后重新标定 |
| 各关反复不过 | 采集参数中途变动 | 回查光圈与对焦，重新标定 |

处置顺序按关口往回走：能靠筛图和补拍修的，不动板；差值出在尺度上，才考虑换板；只要动了镜头、光圈、对焦或相机位置，先前的结果就不再适用，应当重新标定而不是接着修补；处置记进验收记录，下一次遇到同类不达标就能直接定位到对应的关口。

<a id="chinese-section-9"></a>

## 验收记录与一次通过的条件

| 记录项 | 内容 | 作用 |
|---|---|---|
| 筛图记录 | 删除了哪些图、重算次数 | 判断采集规范是否到位 |
| 极线误差记录 | 是否补拍、补拍后结果 | 追溯双目拼合状态 |
| 重建间距记录 | 重建尺寸与标称尺寸差值 | 给出物理量的结论 |
| 光学参数记录 | 光圈与对焦是否全程不变 | 判定标定是否仍有效 |

一次通过的条件并不神秘：15~25 张多姿态图、标定板面积覆盖画面 1/3~1/2、特征点成像不小于 5~10 像素、光圈 f/5.6~f/11 且标定与试验参数一致、板与支架全程刚性固定。这些输入条件成立，三道关才更可能一次过；记录的价值在于不通过时能按项回查，也是判断这套参数还能不能沿用的依据。

<a id="chinese-section-10"></a>

## 与六步流程的衔接

| 六步 | 动作 | 对应关口 |
|---|---|---|
| 1 | 按需选板 | 板型与尺度决定重建间距能否对上 |
| 2 | 固定支架，调焦调光圈并对焦 | 光学参数不变是结果有效的前提 |
| 3 | 采 15~25 张多角度图 | 筛图与极线误差的输入 |
| 4 | 单相机独立标定 | 重投影误差筛图 |
| 5 | 双目立体标定 | 极线误差校验 |
| 6 | 结果实测验证 | 重建间距与标称尺寸比对 |

六步里前三步管输入，第四、五步管参数，第六步给结论。验收不是额外加出来的一步手续，而是把流程后半段的三处判据串起来看：哪一处不达标，就回到它对应的输入条件去修。

<a id="chinese-section-11"></a>

## 试验实施流程

### 准备并核对板与参数

按测量尺度选板，记录标定板规格、材质与基底；确认光圈 f/5.6~f/11 且标定与试验用统一光圈与对焦参数。

### 完成单目标定与筛图

先单相机独立标定，逐图看重投影误差，筛删过高图像后重新计算；筛掉太多就回查姿态、清晰度与反光。

### 完成双目标定与极线校验

再做双目立体标定，校验极线误差，不达标就补拍，并让补拍图与整套图一起重算。

### 重建间距校核

重建标定板标准特征间距，与标称尺寸比对差值；差值偏大则回查板、支架与采集参数，重新标定。

### 填写验收记录

把筛图、极线误差、重建间距与光学参数各项结果留痕，作为后续试验是否沿用这套参数的依据。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把验收放在标定流程的末端：参数在同一套软件流程里解算，筛图、极线误差与重建间距校核沿同一套参数展开，减少在不同工具间搬运参数造成的错漏，也让不达标时能按关口回查。

成立条件：标定前要有一块与测量尺度匹配的标定板，环境稳定、支架刚性、镜头洁净，图像数量与姿态到位。边界：三道关校核的是标定给出的坐标映射与重建尺寸，弥补不了支架晃动、光照突变、散斑质量差带来的误差，也不能替试验本身的采集规范把关；镜头、光圈、对焦或相机位置一变，已通过的结果同样失效。不划算的情形同样常见：毫米级精度、单次定性观察，走完常规流程并做一次重建间距比对即可，为每一关反复补拍、换板、重标到微米级标准，多花的工夫换不来对应的价值。

<a id="chinese-section-13"></a>

## 常见问答

### 极线误差不达标该先动哪里？

先按流程补拍，并让补拍图与整套图一起重算；同时回查支架是否被碰过、相机位置有没有变，因为双相机相对位姿一偏，三维坐标会整体性地偏。

### 重建尺寸对不上标称尺寸，一定是参数算错了吗？

不一定。第六步比对的是物理量，差值可能来自板本身：纸质打印板有热胀与打印尺寸偏差，只适合毫米级低精度测量；微米级显微测量要选石英光刻标定板，图案尺寸误差控制在 ±1μm 以内。

### 筛掉重投影误差过高的图之后还要做什么？

要重新计算参数，然后继续第五步双目立体标定校验极线误差、第六步重建标准特征间距比对标称尺寸；三道关各有各的层面，不能互相替代。

<a id="chinese-section-14"></a>

## 结语

标定的结论不由解算完成来给，而由验收来给。重投影误差管图像平面，极线误差管双目拼合，重建间距管物理量；三关都过，参数才能交给位移与应变计算。任一一关不过，回查对应的输入条件比反复重算更省事；三关分别对应图像、立体关系与物理量，缺一关，结论就少一层支撑。

<a id="chinese-section-15"></a>

## 参考资料

[DIC系统标定深度解析：相机成像模型与提升全场测量精度核心流程](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# How to accept a calibration result: reprojection error, epipolar error and reconstructed spacing

## Contents

- [Executive answer](#english-section-1)
- [The three acceptance gates](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Screening by reprojection error](#english-section-4)
- [Epipolar error](#english-section-5)
- [Reconstructed spacing and nominal size](#english-section-6)
- [A comparison of the three gates](#english-section-7)
- [What to do when a gate fails](#english-section-8)
- [Acceptance records and first-pass conditions](#english-section-9)
- [Link to the six-step workflow](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Parameters being solved does not prove they are solved correctly, and acceptance turns that into three checkable gates. A DIC algorithm can reach 0.01-pixel theoretical accuracy, yet a reconstruction test on a calibration target may show tens of microns of error and strain maps full of phantom features. The root is usually camera calibration. In the six-step workflow, step four solves single-camera calibration and deletes high reprojection-error images before recomputing; step five checks epipolar error in stereo calibration and captures more images if it fails; step six reconstructs the standard spacing on the target and compares reconstructed size with nominal size. Reprojection error is a statistic in the image plane, epipolar error concerns stereo joining, and reconstructed spacing is a physical check.

<a id="english-section-2"></a>

## The three acceptance gates

Three gates exist because the errors live in different places. Reprojection error is an image-plane statistic, epipolar error concerns the stereo relation between left and right views, and reconstructed spacing is a physical check against nominal size.

The order matters too: screen images before recomputing, verify stereo joining only after single-camera parameters are stable, and compare reconstructed spacing only after both are sound.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Image-level screening | Single-camera calibration | Delete high reprojection-error images and recompute |
| Stereo-level check | Stereo calibration | Check epipolar error, capture more if it fails |
| Physical verification | Reconstructed standard spacing | Reconstructed size compared with nominal size |
| Target matched to accuracy | Paper / quartz lithography | Pattern error within ±1μm |
| Traceable process | Acceptance records | Recapture, recalibration, target change, stand check |

The object is the XTDIC stereo system, and all three gates examine one set of intrinsics, extrinsics and distortion coefficients.

<a id="english-section-4"></a>

## Screening by reprojection error

| Link | Action | Criterion and consequence |
|---|---|---|
| Single-camera calibration | Check reprojection error per image | Delete images with excessive error |
| After deletion | Recompute the parameters | Screening without recomputing is wasted |
| Too many deletions | Review the capture rules | Pose, sharpness or reflection rule failed |

This is the first gate and a prescribed action: solve single-camera calibration, delete high reprojection-error images and recompute.

<a id="english-section-5"></a>

## Epipolar error

| Link | Action | Criterion and consequence |
|---|---|---|
| Stereo calibration | Check epipolar error | Capture more images if it fails |
| After recapture | Recompute | Recompute the whole batch together |
| Relative pose bias | Review stand and camera position | 3D coordinates shift systematically |

The relative pose added by 3D-DIC turns left and right images into a 3D point cloud, and the epipolar check examines that joining relation.

<a id="english-section-6"></a>

## Reconstructed spacing and nominal size

| Link | Action | Criterion and consequence |
|---|---|---|
| Result verification | Reconstruct the standard spacing | Compare the difference with nominal size |
| Large difference | Review target, stand and capture settings | Recalibrate |
| Wrong scale itself | Check pattern and material | Paper expands with heat and carries printing bias |

If micrometre microscopy uses the wrong target and pattern error is not within ±1μm, reconstructed size cannot agree with nominal size.

<a id="english-section-7"></a>

## A comparison of the three gates

| Gate | Level it examines | Action if it fails |
|---|---|---|
| Reprojection error | Image-plane statistic | Delete high-error images and recompute |
| Epipolar error | Stereo joining relation | Capture more images |
| Reconstructed spacing | Physical measurement | Compare with nominal size, recalibrate |

<a id="english-section-8"></a>

## What to do when a gate fails

| Failure | Likely cause | Action |
|---|---|---|
| Many high reprojection-error images | Defocus, reflections, similar poses | Recapture, then screen and recompute |
| Epipolar error fails | Stand motion, biased relative pose | Check the stand, recapture and recompute |
| Large gap to nominal size | Mismatched pattern or material | Change the target and recalibrate |
| Repeated failures | Optical parameters changed mid-run | Review aperture and focus, recalibrate |

Work backwards through the gates: fix what screening and recapture can fix before touching the target; consider a target change only when the scale itself is wrong.

<a id="english-section-9"></a>

## Acceptance records and first-pass conditions

| Record | Content | Role |
|---|---|---|
| Screening record | Which images were deleted, recompute count | Judges whether capture rules held |
| Epipolar record | Whether recapture happened, later result | Traces the stereo joining state |
| Spacing record | Difference from nominal size | Gives the physical verdict |
| Optical record | Whether aperture and focus stayed fixed | Decides if calibration remains valid |

First-pass conditions are plain: 15 to 25 diverse views, target area covering 1/3 to 1/2 of the image, features imaged at no less than 5 to 10 pixels, aperture f/5.6 to f/11 with identical calibration and test settings, and rigid target and stand throughout.

<a id="english-section-10"></a>

## Link to the six-step workflow

| Step | Action | Related gate |
|---|---|---|
| 1 | Choose the target | Pattern and scale decide whether spacing agrees |
| 2 | Fix the stand, set focus and aperture | Unchanged optical parameters keep results valid |
| 3 | Capture 15 to 25 multi-angle images | Input for screening and epipolar check |
| 4 | Solve single-camera calibration | Reprojection error screening |
| 5 | Solve stereo calibration | Epipolar error check |
| 6 | Verify on real spacing | Reconstructed size versus nominal size |

The first three steps govern input, steps four and five govern parameters, and step six gives the verdict.

<a id="english-section-11"></a>

## Test implementation workflow

### Prepare and check target and parameters

Choose the target by measurement scale, record its specification, material and substrate, and confirm aperture f/5.6 to f/11 with identical calibration and test settings.

### Complete single-camera calibration and screening

Solve single-camera calibration, delete high-error images and recompute; if too many go, review pose, sharpness and reflections.

### Complete stereo calibration and epipolar check

Run stereo calibration and check epipolar error; if it fails, capture more images and recompute the whole batch.

### Check reconstructed spacing

Reconstruct the standard spacing on the target and compare with nominal size; if the gap is large, review the settings and recalibrate.

### Fill the acceptance record

Record screening, epipolar error, reconstructed spacing and optical parameters as the basis for reusing this parameter set later.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC places acceptance at the end of its calibration workflow: parameters are solved in one software flow, and screening, epipolar error and reconstructed spacing examine the same set.

Preconditions: a target matched to the measurement scale, a stable environment, a rigid stand, clean lenses, and enough images in enough poses. Boundary: these gates check the coordinate mapping and reconstructed dimensions; they cannot offset stand motion, lighting change or poor speckle quality, nor replace the capture rules of the test, and any change to lens, aperture, focus or camera position voids an already accepted result. Over-configuration is common: for millimetre-level accuracy or a single qualitative observation, the routine workflow plus one reconstructed-spacing comparison is enough, and repeating recapture, target change and recalibration to micrometre standards returns no matching value.

<a id="english-section-13"></a>

## Frequently asked questions

### Where to start when epipolar error fails?

Capture more images as the workflow prescribes and recompute the whole batch; also check whether the stand was bumped or the camera position changed.

### Does a gap to nominal size always mean wrong parameters?

Not always. Step six compares physical quantities, and the gap may come from the target itself: printed paper has thermal expansion and printing bias and suits only millimetre-level work, while micrometre microscopy needs a quartz lithography target with pattern error within ±1μm.

### What follows deleting high reprojection-error images?

Recompute the parameters, then continue to the epipolar check in step five and the reconstructed-spacing comparison in step six.

<a id="english-section-14"></a>

## Conclusion

The verdict on calibration comes from acceptance, not from completing a solve. Reprojection error covers the image plane, epipolar error covers stereo joining, and reconstructed spacing covers physical quantities.

<a id="english-section-15"></a>

## References

[DIC system calibration in depth: camera imaging model and the core workflow for improving full-field measurement accuracy](https://www.xtop3d.com/faqdetail/biandjdjs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
