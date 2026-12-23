# 空气—玻璃—水：三层介质折射怎么改写成像比例

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 隔窗做水下 DIC，光要穿过空气、玻璃、水体。折射率一层层不同，图像畸变和成像比例变化就出在这里。这篇只算折射这一笔账：畸变从哪来、标定板为什么要入水、玻璃平行度与厚度怎么挑、高压形变又添了多少变量。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三层介质里，成像比例在哪一步被改写](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [折射率差异与图像畸变](#chinese-section-4)
- [标定板入水与同介质标定](#chinese-section-5)
- [玻璃平行度、厚度均匀性与窗口选型](#chinese-section-6)
- [高压形变怎样改变光路](#chinese-section-7)
- [常见误判与修正思路](#chinese-section-8)
- [边界：折射能修正到什么程度](#chinese-section-9)
- [把折射账写进试验预算](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

隔玻璃拍水里的试样，光路从两层变成三层。折射率差异会把光线掰弯，图像出现畸变，成像比例也跟着改写；这个变化靠算法猜不出来，只能在与试验一致的介质里标定出来。标定板放进水体内部，把折射畸变纳入标定模型，是修正系统误差的关键一步。玻璃的平行度、厚度均匀性，以及高压下玻璃与腔体的微形变，都会再动一次光路。折射这笔账能算清，前提是窗口稳定、介质一致、标定跟着工况走；算不清时，再高的分辨率也补不回来。

<a id="chinese-section-2"></a>

## 三层介质里，成像比例在哪一步被改写

| 介质层 | 折射率差异带来的变化 | 图像上的表现 |
|---|---|---|
| 空气到玻璃 | 入射角改变、光程偏移 | 边缘轻微错位 |
| 玻璃到水体 | 再次折射、比例改写 | 尺度整体偏移 |
| 高压腔体 | 窗口受压微变形 | 光路状态漂移 |

常规测量只有空气一层，相机到试样基本是一条直线；隔窗水下测量多出玻璃和水体，光线在每个界面都要折一次。折射率差异越大、界面越不平行，图像畸变越明显，原本等距的特征点在图像上被拉近或推远，成像比例随之改变。DIC 靠散斑特征点之间的距离算位移和应变，比例一旦偏，位移计算就会整体失准，散斑识别也容易漂移。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置动作 | 解决什么 |
|---|---|---|
| 还原真实比例 | 标定板置于水体内部 | 折射畸变进入标定模型 |
| 控制窗口畸变 | 选平整度高、厚度均匀的玻璃 | 减少界面引入的偏差 |
| 高压下可用 | 评估最大工作压力下玻璃形变 | 掌握光路随压力的变化 |
| 介质一致 | 标定与试验用同一窗口、同一液体 | 修正系统误差 |

配置的先后顺序是先窗口、再介质、后标定。窗口玻璃的平行度与厚度均匀性决定折射的规则程度，液体与试验一致决定折射的大小，标定板入水决定这些影响能不能被模型收进去。三者缺一，成像比例都对不上。压力工况还要多走一步，把最大工作压力下的玻璃形变单独评估。

<a id="chinese-section-4"></a>

## 折射率差异与图像畸变

| 畸变来源 | 机理 | 可处理性 |
|---|---|---|
| 界面折射 | 空气、玻璃、水折射率不同 | 同介质标定可纳入 |
| 窗口不平 | 平行度差、厚度不均 | 选好玻璃可降低 |
| 高压形变 | 玻璃受压改变光路 | 按压力点评估 |
| 扰动叠加 | 水体流动使局部折射率变化 | 先稳住流场 |

四类来源里，界面折射是规则的那一类，只要介质和窗口固定，它每次都以同样的方式改写图像，标定能把它收进模型。窗口不平行、厚度不均带来的是随位置变化的偏差，标定板只能照顾它摆过的范围。高压形变和流场扰动属于会变的偏差，前者按压力点评估，后者要先让水体静下来。

<a id="chinese-section-5"></a>

## 标定板入水与同介质标定

| 标定位置 | 得到的比例 | 用于水下试验 |
|---|---|---|
| 舱外空气 | 空气链路比例 | 尺度整体偏 |
| 水体内部 | 含折射的真实链路 | 系统误差被修正 |
| 舱外加水槽对比 | 只覆盖部分界面 | 易漏掉玻璃一层 |

有人图省事，在舱外把标定板摆好、拍完、算完，再把相机对准水箱。此时标定模型里只有空气，实际光路却多了玻璃和水，成像比例对不上，位移与应变整体偏。更稳妥的做法是把标定板放进水体内部，在与试验相同的液体、窗口和观察距离下完成标定，让折射畸变进入模型。标定环境与真实试验的介质、窗口保持一致，这一步省不得。

<a id="chinese-section-6"></a>

## 玻璃平行度、厚度均匀性与窗口选型

| 窗口指标 | 影响 | 选型建议 |
|---|---|---|
| 平行度 | 两侧面不平行引入楔形偏差 | 优先高平整度 |
| 厚度均匀性 | 局部厚度差改变光程 | 选厚度均匀的板 |
| 表面质量 | 划痕污渍散射成像光 | 保持洁净 |
| 受压形变 | 高压下弯曲改变折射 | 评估最大工作压力 |

窗口玻璃是这条光路上少有的由人来选的器件，它的平行度与厚度均匀性对测量精度至关重要。两侧面不平行，光穿过时就像过了一块楔形板，图像被系统性推偏；厚度忽厚忽薄，不同位置的成像比例还不一样，标定只能取折中。选型时优先平整度高、厚度均匀的玻璃，再结合最大工作压力评估受压形变，别等装上去才发现图像怎么调都不匀。

<a id="chinese-section-7"></a>

## 高压形变怎样改变光路

| 压力阶段 | 发生什么 | 对光路的影响 |
|---|---|---|
| 升压 | 玻璃与腔体微形变 | 折射状态改变 |
| 稳压 | 形变趋于稳定 | 可在此状态复核 |
| 卸压 | 形变回弹 | 需确认是否复原 |

高压密闭舱里，压力不只作用在试样上，也作用在窗口玻璃和腔体上。玻璃受压形变，腔体出现微形变，两者都会间接改变光路，折射状态与常压不同，成像比例也跟着动。只在常压标定一次、再拿到高压下用，等于拿旧尺子量新长度。可行的做法是在最大工作压力下评估玻璃形变，把压力点写进标定或复核计划，等压力稳住后再采集。

<a id="chinese-section-8"></a>

## 常见误判与修正思路

| 误判 | 实际原因 | 修正思路 |
|---|---|---|
| 算法不准 | 成像比例偏 | 重做同介质标定 |
| 镜头畸变 | 窗口玻璃不平 | 换平整均匀窗口 |
| 试样在变形 | 压力改变光路 | 按压力点复核 |
| 散斑在漂移 | 玻璃反光或水浊 | 先查光路洁净度 |

同一批数据出问题，归因常常归错。看到位移曲线整体平移，先怀疑算法，其实更可能是标定介质不对；看到图像边缘发虚，先怪镜头，其实窗口玻璃不平也会这样。排查顺序建议反过来：先看窗口是否洁净平整，再看标定是否在介质里完成，最后才查算法参数。顺序对了，很多问题不用重拍。

<a id="chinese-section-9"></a>

## 边界：折射能修正到什么程度

同介质标定能把稳定的、可重复的折射影响收进模型，但它不是橡皮擦。玻璃局部厚度不均、表面划痕、气泡与污渍带来的畸变随位置变化，标定板只能覆盖它摆过的区域；高压下光路随压力漂移，一组参数管不了所有压力点；水体流动让局部折射率动态变化，标定也追不上。遇到这些情况，先把窗口、介质和压力状态管住，再谈精度。液体内部的流场与压力分布，DIC 读不到，得靠别的传感器。标定收得住规则的偏差，收不住随机的偏差，这一点要在试验前想明白。

<a id="chinese-section-10"></a>

## 把折射账写进试验预算

折射不是最后一个环节，它该在方案阶段就进预算。窗口玻璃按平行度与厚度均匀性挑，观察距离和相机角度尽早固定，标定板入水的工装提前做好，压力点列成清单。这样到了现场，补光与曝光只在已定的光路上微调，不用边拍边猜比例。折射、补光、扰动三笔账里，折射是最容易提前算清的一笔，也是返工代价较大的一笔，值得在试验前多花半天。不少返工不是设备不行，而是窗口和标定凑合了事；这两项按规矩做，现场调试会顺很多。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 锁定光路与窗口

确定相机、镜头与观察玻璃的相对位置，检查玻璃平行度与厚度均匀性，记录窗口参数。

### 2. 同介质布置

把试样、液体与窗口按真实试验状态摆好，保持观察距离和角度不变，静置待气泡排净。

### 3. 标定板入水标定

将标定板置于水体内部，在与试验一致的介质与窗口条件下完成标定，保存标定结果。

### 4. 压力点复核

按试验压力逐点评估玻璃与腔体形变，在稳压状态复核成像比例，记录各压力点偏差。

### 5. 数据核验与归档

解算位移与应变场，检查散斑跟踪连续性，对照常压与高压结果，按工况归档备查。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

折射这一环，XTDIC 三维全场应变测量系统能做的，是把标定与测量放进同一条真实光路：标定板置于水体内部，折射畸变随标定模型一起被记录，位移与应变场仍由隔窗采集的散斑图像解算。相机与镜头全部布置在腔体外部，与水体和腐蚀介质隔离。

成立条件有三条：窗口玻璃平整、厚度均匀，光路穿过窗口不产生明显局部畸变；标定与试验的介质、窗口、观察距离一致；高压工况下玻璃形变已被评估，标定状态与采集状态对得上。

边界同样要说清：如果试样在干燥环境、相机能直接对准，三层介质折射这套修正就是多余；只要单点应变或终态尺寸，应变片与后续量测更直接；窗口玻璃平行度差、厚度不均，或者压力变化无法评估，标定做得再细也收不住系统偏差。把隔玻璃配置套到不需要的场景，属于配置过剩，钱和工期都不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么多一层玻璃，成像比例就变了？

光从空气进玻璃、再从玻璃进水，每个界面都按折射率差异折一次，原本等距的散斑点在图像上被拉近或推远。比例变了，位移与应变就跟着整体偏。

### 标定板放进水里，和舱外标定差在哪？

舱外标定只记录空气链路，模型里没有玻璃和水两层，拿到水下用尺度对不上。入水标定把真实折射路径纳入模型，系统误差才能被修正。

### 高压下玻璃变形，标定一次够不够？

不够。压力变化会让玻璃与腔体微形变，光路折射状态跟着变。建议在最大工作压力下评估形变，并在关键压力点复核成像比例。

<a id="chinese-section-14"></a>

## 结语

三层介质折射这件事，说到底是把“光走过的路”如实交代给标定模型。窗口玻璃挑平整均匀的，标定板放进水里，压力点逐一对账，成像比例才站得住。反过来，试样能在空气里直接拍、只需要单点数据，就别硬套隔玻璃这一套。先算折射，再谈精度。折射账算清了，后面的补光、曝光与散斑才有意义。

<a id="chinese-section-15"></a>

## 参考资料

[水下隔玻璃 DIC 的折射与标定](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Air, glass, water: how three-layer refraction rewrites the imaging scale

## Contents

- [Executive answer](#english-section-1)
- [Where the scale changes across three media](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Index mismatch and image distortion](#english-section-4)
- [Calibration target in water and same-medium calibration](#english-section-5)
- [Glass parallelism, thickness uniformity and window choice](#english-section-6)
- [How pressure deformation alters the optical path](#english-section-7)
- [Common misdiagnoses and fixes](#english-section-8)
- [Boundary: how far refraction correction reaches](#english-section-9)
- [Writing refraction into the test budget](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Viewing a specimen through glass in water turns a two-layer path into three. Index differences bend light, distort the image and rewrite the imaging scale, and software cannot guess that change; only calibration in the same medium captures it. Placing the target inside the water brings distortion into the model. Glass parallelism, thickness uniformity and pressure flex shift the path again.

<a id="english-section-2"></a>

## Where the scale changes across three media

| Layer | Index effect | Visible result |
|---|---|---|
| Air to glass | Angle and path shift | Slight edge offset |
| Glass to water | Second refraction | Scale offset |
| Pressure chamber | Window flex under load | Path state drift |

Ordinary measurement crosses air alone. Through-glass work adds glass and water, and light bends at every interface. Larger index differences and less parallel faces mean stronger distortion: evenly spaced features look pulled closer or pushed apart. DIC derives displacement from distances between speckle features, so a wrong scale biases everything.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration step | What it solves |
|---|---|---|
| True scale | Target placed in water | Distortion enters model |
| Window distortion | Flat, uniform glass | Less interface bias |
| Pressure service | Assess flex at maximum pressure | Track path change |
| Medium match | Same window and liquid | Correct systematic error |

Order runs window first, medium second, calibration last. Parallelism and thickness uniformity decide how regular refraction is; matching the liquid decides its size; placing the target in water decides whether the model captures it. Pressure adds a step: assess glass deformation at maximum working pressure separately.

<a id="english-section-4"></a>

## Index mismatch and image distortion

| Source | Mechanism | Handling |
|---|---|---|
| Interface refraction | Different indices | Same-medium calibration |
| Uneven window | Poor parallelism, thickness drift | Better glass |
| Pressure flex | Glass bends, path shifts | Assess per pressure point |
| Flow disturbance | Local index shifts | Settle water first |

Interface refraction is the regular part: with medium and window fixed, it reshapes the image the same way each time, so calibration absorbs it. Poor parallelism and uneven thickness create position-dependent bias a target covers only where it sat. Pressure flex and flow vary, so assess the former per pressure point and calm the water.

<a id="english-section-5"></a>

## Calibration target in water and same-medium calibration

| Target position | Scale obtained | Use underwater |
|---|---|---|
| Air outside chamber | Air-path scale | Overall bias |
| Inside the water | Real refracted path | Systematic error corrected |
| Outside with tank only | Partial interfaces | Glass layer missed |

Calibrating outside the chamber and then aiming at the tank leaves air as the only medium in the model. The real path adds glass and water, so scale no longer matches. The sound approach places the target inside the water and calibrates under the same liquid, window and viewing distance.

<a id="english-section-6"></a>

## Glass parallelism, thickness uniformity and window choice

| Window property | Effect | Selection advice |
|---|---|---|
| Parallelism | Wedge bias | Favour high flatness |
| Thickness uniformity | Local path varies | Choose uniform plate |
| Surface quality | Scratches scatter light | Keep it clean |
| Flex under load | Bending shifts refraction | Assess at maximum pressure |

The window is the one optical part the test team chooses, and its parallelism and thickness uniformity matter directly. Non-parallel faces act like a wedge and push the image sideways; uneven thickness gives different scales across the view. Pick flat, uniform glass first, then check flex at maximum working pressure.

<a id="english-section-7"></a>

## How pressure deformation alters the optical path

| Stage | What happens | Path effect |
|---|---|---|
| Pressurising | Glass and chamber flex | Refraction state shifts |
| Holding | Flex settles | Recheck here |
| Releasing | Flex springs back | Confirm recovery |

In a pressure chamber, pressure acts on the window glass and chamber wall as well as the specimen. Glass flex and slight chamber deformation change the path indirectly, so refraction differs from ambient and the imaging scale moves. One ambient calibration reused at pressure is an old ruler on a new length. Assess flex at maximum working pressure and acquire after pressure settles.

<a id="english-section-8"></a>

## Common misdiagnoses and fixes

| Misdiagnosis | Real cause | Fix |
|---|---|---|
| Poor algorithm | Biased imaging scale | Recalibrate in medium |
| Lens distortion | Uneven window glass | Replace with flat plate |
| Specimen deforming | Pressure shifted the path | Recheck per pressure point |
| Speckle drifting | Glare or turbid water | Clean the optical path |

When a dataset misbehaves, the first guess is often wrong. A uniform displacement shift points at calibration medium before algorithm; soft edges point at window glass before the lens. Reverse the check order: window first, calibration medium second, algorithm last.

<a id="english-section-9"></a>

## Boundary: how far refraction correction reaches

Same-medium calibration absorbs stable, repeatable refraction, but it cannot erase everything. Local thickness variation, scratches, bubbles and stains distort unevenly, and the target covers only where it sat. Pressure moves the path, so one parameter set cannot serve every pressure point. Flow changes the local index faster than calibration can follow. Control window, medium and pressure first, then discuss accuracy.

<a id="english-section-10"></a>

## Writing refraction into the test budget

Refraction belongs in the plan stage, not the last step. Choose window glass by parallelism and thickness uniformity, fix viewing distance and camera angle early, prepare tooling for the target in water, and list pressure points. On site, lighting and exposure need only fine tuning on a settled path. Refraction is the easiest account to settle early and costly to redo.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix path and window

Set camera, lens and window positions, check glass parallelism and thickness uniformity, record window data.

### 2. Arrange the medium

Place specimen, liquid and window as in the test, keep distance and angle fixed, let bubbles clear.

### 3. Calibrate with target in water

Place the target inside the water, calibrate under matching medium and window, save the result.

### 4. Recheck at pressure points

Assess glass and chamber flex per pressure point, recheck scale at steady pressure, log deviations.

### 5. Verify and archive

Solve displacement and strain, check tracking, compare ambient and pressure results, archive by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For refraction, XTDIC full-field strain measurement puts calibration and measurement on one real optical path. The target sits inside the water, distortion enters the calibration model, and displacement and strain come from speckle images through the window. Cameras and lenses stay outside the chamber.

Three conditions hold. The window is flat and uniform; calibration and test share medium, window and distance; pressure flex is assessed so both states agree.

The boundary is plain. If the specimen sits in dry air with a direct view, three-layer correction is redundant. If single-point strain or final size is enough, gauges are simpler. If the window is uneven or flex is unknown, finer calibration cannot hold bias. A through-glass setup where it is not needed is over-configuration, wasteful in money and schedule.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does one glass layer change the imaging scale?

Light bends at each interface by index difference, so evenly spaced speckle features land closer or farther apart. Scale shifts and displacement and strain follow.

### How does in-water calibration differ from outside?

Outside calibration records only the air path and misses glass and water. Inside calibration captures the real refracted path so systematic error is corrected.

### Is one calibration enough under pressure?

No. Pressure flexes glass and chamber, changing the refraction state. Assess deformation at maximum working pressure and recheck scale at key pressure points.

<a id="english-section-14"></a>

## Conclusion

Three-layer refraction is about telling the calibration model what path the light actually took. Choose flat, uniform window glass, put the target in the water, and settle each pressure point, and the imaging scale holds. If the specimen can be viewed directly, skip the through-glass setup.

<a id="english-section-15"></a>

## References

[Refraction and calibration for DIC behind glass in water](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
