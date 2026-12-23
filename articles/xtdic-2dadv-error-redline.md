# 2D-DIC 的误差红线：离面超过 1%、光轴没正对就别硬撑

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 四条红线守不住，再漂亮的应变云图也只是投影误差的彩绘。先自查，再决定是修布置还是转三维。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [红线一：离面量相对物距](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [红线二：光轴偏斜](#chinese-section-4)
- [红线三：光照与散斑](#chinese-section-5)
- [三种红线同时失守会怎样](#chinese-section-6)
- [红线自查怎么做](#chinese-section-7)
- [触线之后的两条路](#chinese-section-8)
- [边界：红线内也有误差](#chinese-section-9)
- [别把误差当结论](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

2D-DIC 的结果不是每次都能信，先看四条红线有没有守住。第一条是离面量相对物距，离面位移要远小于物距，源文给的参考线在 1% 量级；第二条是光轴尽量垂直于被测面，角度偏差越大误差越大；第三条是光照均匀稳定；第四条是散斑高对比、随机、尺寸合适。任何一条失守，透视误差、偏斜误差或匹配噪声就会进入应变场，而且偏的是系统性误差，多测几遍取平均压不下去。触线之后只有两条路：修布置，或者转三维，没有第三条靠调参数硬出图的捷径。即便四条都在红线内，标定误差与算法误差仍然存在，输出也仍然只有面内量。读云图之前，先问红线过没过；给平面试验硬配立体是配置过剩，触线之后还硬撑单相机同样不划算。

<a id="chinese-section-2"></a>

## 红线一：离面量相对物距

| 判据 | 要求 | 越线后的表现 |
|---|---|---|
| 离面量 | 远小于物距 | 投影位移被读成面内位移 |
| 参考线 | 约 1% 量级 | 误差随比值上升 |
| 表面形态 | 平直、不起拱 | 弯曲、翘曲混入 |
| 检查方式 | 预试验先量离面 | 事后才发现失真 |

第一条红线盯的是离面位移与物距的比值。2D 算法默认被测面始终留在成像平面里；物体沿光轴方向一移动，表面的特征点在图像里就会挪位置，这份投影变化被当成面内位移读走。源文给的参考线是离面位移远小于物距，通常在 1% 量级；实际还能松紧多少，要看焦距、视场和精度要求。越线之后，误差是系统性的，多测几遍、换个算法都压不下去。起拱、受热翘起、冲击回弹是最常见的触发方式；物距越近，同样的离面量占比越大，越容易越线。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 平面内位移应变 | 单相机、正对、离面可控 | X、Y 与面内应变 |
| 离面量评估 | 预试验、侧视观察与标尺 | 判断是否触线 |
| 光轴对准 | 可调机位、水平仪 | 减小偏斜 |
| 光照与散斑 | 均匀补光、合格散斑 | 匹配稳定 |
| 触线之后 | 立体标定、双相机成像 | 三维位移与完整应变 |

XTDIC 把单相机路线留给四条红线都通过的平面量，把立体路线留给线外的需求。配置之前先做红线检查：量离面位移、确认光轴、看光照与散斑；四项都过，单相机数据才有准入资格。若某一条线因为物理原因过不去，比如试样真的会弯曲，立体模式能给出 U、V、W 与完整应变分量，而不是一张带系统偏差的平面图。两条路线共用同一套软件思路，切换时重做的是标定与相机布置。

<a id="chinese-section-4"></a>

## 红线二：光轴偏斜

| 偏斜情况 | 后果 | 处理 |
|---|---|---|
| 光轴偏离法线 | 面内量混入投影 | 调整机位 |
| 斜视取景 | 变形被投影到像面 | 重新正对 |
| 表面倾斜 | 视场与比例不均 | 校正布置 |
| 发现方式 | 标定残差、已知量对照 | 复核 |

第二条红线是光轴。光轴越接近被测面的法线，面内读数越干净；角度偏差越大，透视误差就越大。斜着看过去，面内运动与离面运动都被投影到像面上，视场内不同位置的比例还可能不一致，本来简单的位移也会被读出梯度。判断办法不复杂：用水平仪、直角参照，或者看标定残差和已知尺寸的复测结果。布置阶段多花几分钟把机位调正，比在数据里分离投影误差省事得多。如果结构限制实在摆不正，就别强求单相机，转立体是更诚实的选择。

<a id="chinese-section-5"></a>

## 红线三：光照与散斑

| 红线 | 要求 | 越线症状 |
|---|---|---|
| 光照均匀 | 全场亮度一致 | 局部过曝或过暗 |
| 光照稳定 | 采集期间不闪不变 | 帧间对比漂移 |
| 散斑对比 | 明暗分明 | 匹配跳点 |
| 随机性 | 无规则纹理 | 误匹配 |
| 散斑尺寸 | 与像素、视场匹配 | 细节糊或不足 |

第三条红线管的是光照与散斑，这是所有 DIC 测量的基础。光照要均匀覆盖全场，并在采集期间保持稳定，因为反光、阴影和闪烁会让散斑对比在帧与帧之间变化。散斑要满足高对比度、随机性和尺寸合适：规则纹理会诱发误匹配，太细的纹理会糊成一片，太粗又跟不上变形。透明薄膜和光亮表面反光会盖住图案，需要先调灯位或做可移除的哑光处理。检查要在加载前看图，别等云图出来再猜；光照与散斑的问题常常不声不响，只给匹配添误差。

<a id="chinese-section-6"></a>

## 三种红线同时失守会怎样

| 失守组合 | 叠加效应 | 结果 |
|---|---|---|
| 离面加偏斜 | 投影与透视叠加 | 位移场整体失真 |
| 离面加散斑差 | 误匹配叠加投影 | 应变场噪声大且偏 |
| 偏斜加光照不均 | 比例与对比漂移 | 云图之间不可比 |
| 三条同时 | 系统误差与随机误差耦合 | 结论不可用 |

几条红线同时失守时，误差不是简单相加，而是互相耦合。离面运动让位移场整体偏，偏斜再叠上一层随位置变化的梯度，光照不均和散斑差又添上匹配噪声。应变由位移求导得到，局部噪声还会被进一步放大。更麻烦的是外观：彩色云图可能依旧平滑、依旧好看，数值却已经偏了。这时该停下来查布置，而不是在软件里换平滑参数、换滤波窗口。系统误差不会被后处理洗掉，只会被包装得更隐蔽。

<a id="chinese-section-7"></a>

## 红线自查怎么做

| 检查项 | 做法 | 通过标准 |
|---|---|---|
| 离面量 | 预试验、侧向观察 | 远小于物距，约 1% 量级 |
| 光轴 | 水平仪、标定残差 | 接近垂直 |
| 光照 | 看全场亮度与多帧对比 | 均匀稳定 |
| 散斑 | 看对比、随机性、尺寸 | 匹配稳定 |
| 结果 | 已知量复测 | 偏差可接受 |

红线自查花不了多少时间，却能挡掉后面大多数争论。正式试验前，先用预试验量最大离面量，用水平仪和标定残差确认光轴，再检查画面各处的亮度以及不同帧之间的对比是否稳定。随后施加一个已知位移，或者复测一个已知尺寸，看整条链路解回来的值对不对。每一项检查都记下结果，因为换夹具、换镜头或改灯光之后，原本通过的线可能又悄悄打开。自查表不需要复杂，关键是每次布置变动后都重新走一遍。

<a id="chinese-section-8"></a>

## 触线之后的两条路

| 情形 | 第一条路 | 第二条路 |
|---|---|---|
| 离面略超 | 压平夹具、加背板、拉大物距 | 改用立体成像 |
| 光轴偏斜 | 调整机位、重新对中 | 立体标定 |
| 光照散斑差 | 重布光、重做散斑 | 多视角匹配 |
| 试样起拱 | 改夹具或加载方式 | 切换三维 |
| 升级之后 | 重做标定与流程 | 重新规划试验 |

触线之后有两条路。第一条是修布置：压平夹具、加背板、拉大物距、把机位调正、重新布光或重做散斑，然后重做标定。第二条是转三维：增加一台相机，做立体标定，输出 U、V、W 位移与完整应变分量。选哪条，先问线是怎么破的。若是夹具、灯光或机位没安排好，修布置就能回到线内；若试样本身就弯曲、起拱、扭转，再好的夹具也救不回平面假设，立体系统才是对的工具。两条路都不丢人，硬撑才是。

<a id="chinese-section-9"></a>

## 边界：红线内也有误差

四条红线都过了，误差也不会归零。标定会留下内参与比例系数的残差，图像匹配有亚像素精度的极限，应变由位移求导得到，会放大局部噪声，镜头畸变与轻微振动也会各添一份。散斑整体合格，画面不同位置的匹配质量也可能有差异。红线定义的是准入资格，不是精度证书：一次试验可以按红线走完，结果里依然带着需要说明的不确定度。把红线当成进入分析的门槛，进门之后还要老实交代剩余误差，这样的数据才有讨论价值。

<a id="chinese-section-10"></a>

## 别把误差当结论

一张干净的云图，不等于一个可靠的结论。红线内的误差通常可以接受，触线后的偏差却常常藏在平滑的颜色渐变里。判别方法很朴素：对已知位移、重复试验、看残差、说明输出只含面内量。反向判断在这里同样重要：严格平面的试验硬上立体，是配置过剩；红线已经破了还坚持单相机，则是不划算，最后多半以返工收场。工具没有好坏，只有合不合对象、合不合问题。先看红线，再看数字，顺序别倒过来。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出红线检查项

把四项写成清单：离面量与物距之比、光轴对准、光照均匀稳定、散斑质量。

### 2. 预试验量离面与视角

估出最大离面位移并与物距比较，用水平仪或参照物核对光轴是否接近垂直。

### 3. 检查光照与散斑

看全场亮度是否一致、多帧之间是否稳定，再看散斑的对比度、随机性与尺寸。

### 4. 用已知量做复核

施加已知位移或复测已知尺寸，把解算结果与预期值比较，记录偏差。

### 5. 触线后选路并记录

有一项不通过就修布置或转立体，把判断依据与处理方式写进试验记录。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在红线这套框架里，XTDIC 不是裁判，而是提供两条可走的路。单相机模式承接四项全过的试验：变形留在平面内、光轴正对、光照均匀、散斑合格，输出 X、Y 位移与面内应变。成立条件说得明白：离面量远小于物距，视线接近法线，试样不弯曲、不起拱。边界在于：物理性的红线一旦越过，单相机读数就带系统误差，后处理修不回来。反向判断也摆在这里：明明只做平面试验却配立体系统，属于配置过剩；红线已破还硬用单相机，省下的投入抵不过返工，并不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 离面量多少算越线？

没有固定数字。源文给的参考是远小于物距，约 1% 量级；实际限值取决于焦距、视场和精度要求，最好在预试验里量出来再判断。

### 光轴差一点真的会影响结果吗？

会。误差随角度偏差增大，偏斜会把离面运动耦合进面内读数，还会让视场内的比例发生变化。偏差越小越安心。

### 触线之后修布置还是直接上三维？

夹具、灯光、机位的问题先修布置；若试样本身会弯曲、起拱或扭转，修布置救不回平面假设，直接转立体更省事。

<a id="chinese-section-14"></a>

## 结语

红线是保护测量结果的一道低成本防线：先查离面比值、光轴、光照与散斑，再决定信不信一张云图。线内还有标定与算法误差，要如实说明；线外没有哪种平滑能救回带系统偏差的场。修布置或者转三维，两条路都让 2D-DIC 用得踏实，不必假装它能测到平面之外。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 测量系统在特定场景下的应用优势](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# The red lines of 2D-DIC error: past 1% out-of-plane or a tilted axis, stop forcing it

## Contents

- [Executive answer](#english-section-1)
- [Red line one: out-of-plane motion versus distance](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Red line two: tilted optical axis](#english-section-4)
- [Red line three: light and speckle](#english-section-5)
- [When three red lines fail together](#english-section-6)
- [How to run a red-line self-check](#english-section-7)
- [Two paths after crossing a line](#english-section-8)
- [Boundary: error exists inside the red lines too](#english-section-9)
- [Do not sell error as conclusion](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A 2D-DIC result is only as good as the red lines it stayed inside. Four lines matter: out-of-plane motion far below working distance, around the 1% level; an optical axis close to normal; even, steady light; and good speckle. Cross one and perspective, tilt or matching error enters the strain field; the bias is systematic, not random. After a breach there are two honest paths: fix the layout or move to stereo. Even inside the lines, calibration and algorithm errors remain.

<a id="english-section-2"></a>

## Red line one: out-of-plane motion versus distance

| Criterion | Requirement | After crossing |
|---|---|---|
| Out-of-plane | Far below distance | Projection read as in-plane |
| Reference line | Around 1% level | Error grows with ratio |
| Surface form | Flat, no arching | Bending, warping |
| Check method | Pre-test | Distortion found late |

Red line one watches out-of-plane motion against working distance. A 2D algorithm assumes one plane; motion along the optical axis shifts image features, read as in-plane displacement. The source line sits near 1%; the real limit depends on focal length, field and accuracy target. Once crossed, the error is systematic, not averaged away.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Planar quantities | One camera, square | X, Y, in-plane strain |
| Motion check | Pre-test, side view | Pass or fail |
| Light and speckle | Even lamps, good speckle | Stable matching |
| Lines crossed | Stereo calibration | 3D motion, full strain |

XTDIC keeps single-camera mode for planar quantities, stereo for what lies beyond. Run the red-line check: measure out-of-plane motion, confirm axis, inspect light and speckle. If all four pass, single-camera data is admissible; if one fails physically, stereo returns full three-dimensional output, not a biased planar view.

<a id="english-section-4"></a>

## Red line two: tilted optical axis

| Tilt case | Consequence | Response |
|---|---|---|
| Axis off normal | Projection mixed in-plane | Reposition camera |
| Oblique view | Deformation projected | Square up |
| Surface tilted | Uneven field, scale | Correct layout |
| Detection | Residuals, known values | Review |

The second red line is the optical axis. Error grows with angular deviation, and a tilted view projects both in-plane and out-of-plane motion onto the image while scale varies across the field. Use a level, a square reference or residuals to catch drift, then reposition before collecting data. If the angle cannot be fixed, use stereo.

<a id="english-section-5"></a>

## Red line three: light and speckle

| Red line | Requirement | Symptom |
|---|---|---|
| Even light | Uniform brightness | Hot spots, dark zones |
| Steady light | No flicker, drift | Contrast shifts |
| Speckle contrast | Clear light and dark | Matching jumps |
| Speckle size | Suits pixel and field | Blurred detail |

The third red line covers light and speckle, the base of all DIC measurement. Light should be even across the field and steady through capture, since glare, shadow and flicker shift contrast. Speckle needs high contrast, randomness and a size matched to pixels and field; regular patterns invite false matches. Check the image before loading.

<a id="english-section-6"></a>

## When three red lines fail together

| Failed lines | Combined effect | Outcome |
|---|---|---|
| Out-of-plane and tilt | Projection plus perspective | Displacement biased |
| Out-of-plane, poor speckle | Mis-match plus projection | Noisy strain |
| Tilt, uneven light | Scale and contrast drift | Maps incomparable |
| All three | Systematic plus random | Conclusion unusable |

When several red lines fail, errors couple rather than add. Out-of-plane motion biases the displacement field, tilt adds a gradient, weak light or speckle adds matching noise. Strain differentiates displacement, amplifying local noise. The map can look smooth and plausible while being wrong. A breach should stop the test.

<a id="english-section-7"></a>

## How to run a red-line self-check

| Check | Method | Pass criterion |
|---|---|---|
| Out-of-plane | Pre-test, side view | Far below distance, around 1% |
| Axis | Level, residuals | Close to normal |
| Light and speckle | Brightness, contrast, frames | Even, steady, stable |
| Result | Re-measure known value | Deviation acceptable |

A red-line self-check takes little time. Before the formal run, measure out-of-plane motion in a pre-test, confirm axis with a level and residuals, inspect brightness and contrast across field and frames. Apply a known displacement or re-measure a known dimension. Record each check; later changes can reopen a line.

<a id="english-section-8"></a>

## Two paths after crossing a line

| Situation | First path | Second path |
|---|---|---|
| Slight out-of-plane | Flatten fixture, more distance | Move to stereo |
| Axis tilted | Reposition, re-centre | Stereo calibration |
| Specimen arches | Change fixture, loading | Switch to 3D |
| After upgrade | Redo calibration, flow | Re-plan the test |

Two paths follow a breach. Repair the layout: flatten the fixture, add backing, increase distance, reposition, relight or redo speckle, recalibrate. Or move to 3D: a second camera, stereo calibration and full U, V, W and strain output. Fix a layout fault; if the specimen genuinely bends or twists, stereo is the tool.

<a id="english-section-9"></a>

## Boundary: error exists inside the red lines too

Even inside the red lines, error remains. Calibration leaves residuals; matching has subpixel limits; strain differentiates displacement and amplifies noise; lens distortion and vibration add their share. Speckle passing inspection can still vary across the field. The red lines define admissibility, not accuracy: a test can be legitimate and still carry uncertainty that should be reported. Treat them as a gate to analysis, then report remaining error.

<a id="english-section-10"></a>

## Do not sell error as conclusion

Do not mistake a clean map for a conclusion. Error inside the red lines can be tolerable, but error from a breach hides behind smooth colour gradients. Compare against known displacements, repeat runs, inspect residuals, state what is in-plane only. Reverse judgement matters too: a stereo rig on a strictly planar test is over-configuration, while forcing 2D after a breach is a poor bargain.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the red-line checks

Write down four checks: out-of-plane ratio, axis, light evenness and stability, speckle.

### 2. Pre-test motion and view

Measure peak out-of-plane motion against working distance, and check the axis with a level.

### 3. Inspect light and speckle

Review brightness across field and frames, and judge contrast, randomness and speckle size.

### 4. Verify with a known quantity

Apply a known displacement or re-measure a known dimension, compare solved and expected values.

### 5. Choose a path and record

If a line failed, fix the layout or move to stereo; log it and redo checks after changes.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC is not a judge here but a provider of two roads. Single-camera mode covers tests where all four pass: planar motion, normal axis, even light, sound speckle, outputting X, Y and in-plane strain. Conditions: out-of-plane motion stays far below working distance, the view stays near normal, the object does not bend. Boundaries: once a physical red line is crossed, single-camera readings carry systematic error processing cannot repair. A stereo rig on a planar test is over-configuration; pushing 2D past a line is a poor bargain.

<a id="english-section-13"></a>

## Frequently asked questions

### How much out-of-plane motion crosses?

No fixed number; the source says around the 1% level of working distance, while the real limit depends on focal length, field and accuracy target.

### Does a small tilt change results?

Yes. Error grows with angular deviation, and a small tilt couples out-of-plane motion into the in-plane reading and tilts scale across the field.

### After a breach, fix layout or go to 3D?

Fix the layout if the cause is fixture, lighting or camera position. Go to 3D if the specimen bends or twists; no layout change restores the planar premise.

<a id="english-section-14"></a>

## Conclusion

Red lines protect a measurement cheaply: check out-of-plane ratio, axis, light and speckle before trusting a map. Inside the lines, calibration and algorithm error still demand honest reporting; outside, no smoothing rescues a biased field. The two exits, repair the layout or move to stereo, keep 2D-DIC useful without pretending it measures more than it does.

<a id="english-section-15"></a>

## References

[Advantages of 2D-DIC systems in specific scenarios](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
