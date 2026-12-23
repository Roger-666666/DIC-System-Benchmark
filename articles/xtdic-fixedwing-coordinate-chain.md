# 从十字标尺到风洞坐标系：标定、转换板与标记点重构链路

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 姿态角要能用，前提是它落在说清楚的坐标系里。从双相机标定、十字标尺标定板、坐标转换板，到机身翼面标记点和双目视差重构，这条链路每一环都有产出，也都能断。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [坐标系不统一会怎样](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [双相机畸变校正与内外参](#chinese-section-4)
- [十字标尺标定板怎么用](#chinese-section-5)
- [坐标转换板与风洞基准](#chinese-section-6)
- [机身、机翼、尾翼标记点](#chinese-section-7)
- [双目视差与三维重构](#chinese-section-8)
- [从姿态矩阵到五类输出](#chinese-section-9)
- [链路断在哪：误差排查](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定翼风洞的姿态角要能用，前提是它落在说清楚的坐标系里。源文的链路从标定开始：双相机做畸变校正、求内外参，建立双目三维测量坐标系；坐标转换板把测量系列到风洞试验基准；机身、机翼、尾翼关键位置粘贴高稳定标记点；吹风时双测头同步采集，经双目视差重构标记点三维坐标，生成姿态矩阵，再解出姿态角和翼面变形。每一环都有产出，也都能断：标定偏、基准歪、掉点、不同步，最后的角度都会失真。只测单点角度或已有可信基准时，这条链路可以简化。

<a id="chinese-section-2"></a>

## 坐标系不统一会怎样

| 链路环节 | 断了会怎样 |
|---|---|
| 畸变校正 | 边缘标记点被拉偏 |
| 内外参 | 三维坐标比例、方向错 |
| 坐标转换板 | 姿态角整体偏置 |
| 标记点 | 掉点、矩阵缺支撑 |
| 双目视差 | 深度方向误差放大 |
| 同步采集 | 两时刻拼成一个姿态 |

最常见的困惑是角度曲线平滑，换一个工况却整体偏几度。原因往往不是算法，而是坐标系没统一：标定得到测量系，风洞关心试验系，两者差一个刚体变换，没对齐，所有姿态都带同一偏置。另一类是标定板只覆盖视场中心，边缘畸变没被约束，模型一做姿态，翼尖就飘。链条哪一环松动，后面算得再细也只是把偏差分得更匀。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 产出 |
|---|---|---|
| 消除镜头畸变 | 双相机畸变校正 | 像素到三维映射 |
| 建立测量系 | 内外参标定 | 双目三维测量坐标系 |
| 对齐风洞基准 | 坐标转换板 | 统一姿态解算基准 |
| 提供求解特征 | 机身、机翼、尾翼标记点 | 空间与姿态特征 |
| 三维坐标重构 | 双目视差算法 | 标记点三维坐标 |
| 同步记录姿态 | 双测头同步采集 | 各攻角、侧滑角图像 |

配置里没有一样能省。畸变校正和内参决定像素到光线的映射；外参决定左右相机的相对位置和姿态，直接影响深度；转换板是测量系到试验系的桥；标记点是模型上的物理基准，没有它，图像只是图像；视差把同名点变成三维坐标；同步采集让多姿态时序一致。源文说流程标准化、可落地，指的就是分工明确、每步都有能检验的产出。

<a id="chinese-section-4"></a>

## 双相机畸变校正与内外参

| 参数 | 含义 | 作用 |
|---|---|---|
| 畸变系数 | 镜头成像偏差 | 校正边缘像素位置 |
| 内参 | 焦距、主点等成像参数 | 像素到视线方向 |
| 外参 | 左右相机相对位姿 | 双目立体关系 |
| 双目测量系 | 标定建立的坐标系 | 三维坐标基准 |

标定第一步是畸变校正。镜头成像不是理想针孔，视场边缘像素会被拉偏，不校正，边缘标记点的三维坐标就带系统误差，大姿态时翼尖最明显。校正后求内参，把像素对应到视线方向；再求外参，定出左右相机的相对位置与旋转，双目才能由两条视线交会出三维点。内参和外参共同建立双目测量系，后面所有坐标都相对它算。标定板要摆足够姿态、覆盖整个工作视场，不能只拍中部。

<a id="chinese-section-5"></a>

## 十字标尺标定板怎么用

| 标定件 | 作用 | 产出 |
|---|---|---|
| 十字标尺标定板 | 提供已知几何约束 | 畸变、内参、外参 |
| 坐标转换板 | 连接测量系与试验系 | 风洞试验基准 |

十字标尺标定板承担双相机内外参标定。板上的十字标尺提供亚像素级几何特征，板子转到不同位置和角度，算法能同时约束镜头畸变、内参和外参。几个讲究：覆盖相机整个工作区域，尤其是翼尖常出现的视场边缘；板面带转角，深度参数才解得稳；标定后相机、镜头、支架都不能再动。

<a id="chinese-section-6"></a>

## 坐标转换板与风洞基准

坐标转换板解决两套坐标系的对齐。双目标出的是测量系，原点在标定位置；风洞关心的是模型相对来流的姿态，基准取风洞试验坐标系。转换板带已知几何关系的基准点，放进视场由双相机测出它们在测量系里的坐标，就能解出测量系到试验系的转换，把姿态解算统一到风洞基准。没有这一步，俯仰、偏航、滚转只是相对某次标定位置的角度，换套安装就得重来。

转换板自身精度和摆放也要紧：基准点几何关系已知并复核，板子固定好、不随吹风振动；转换后用已知尺寸件回检，确认两套系读数对得上再正式采集。

<a id="chinese-section-7"></a>

## 机身、机翼、尾翼标记点

| 部位 | 标记点作用 | 布点注意 |
|---|---|---|
| 机身 | 俯仰、偏航刚体约束 | 覆盖前后左右 |
| 机翼 | 滚转、弯曲、扭转 | 展向多站对应 |
| 尾翼 | 偏航、扭转约束 | 不被机身长期遮挡 |
| 翼面局部 | 位移场与应变场 | 密度照顾变形梯度 |

标记点是姿态求解、空间定位、三维重构的核心特征。源文要求在机身、机翼、尾翼关键位置粘贴高稳定标记点。布点看三条：覆盖三轴，机身前后看俯仰、左右看偏航与滚转，尾翼补偏航约束；机翼沿展向布多个对应站，才能算截面扭转和弯曲挠度；避开被遮挡处，大攻角时翼根和机身侧面常被挡住。高速下还要贴得住，掉一个点，对应段落的矩阵就少一个约束，变形曲线出现缺口。

<a id="chinese-section-8"></a>

## 双目视差与三维重构

源文第四步是识别左右视图标记点像素坐标，通过双目视差重构标记点真实三维空间坐标。原理不复杂：同一标记点在左右相机上的成像位置有横向差异，差异大小与空间位置有关，已知内外参和像素坐标就能反推空间坐标。难在同名点匹配和精度控制：两路都要看到同一个点，遮挡或视场不重叠就配不上；像素定位精度按比例传到三维坐标，距离越远误差越大；同步采集让同名点描述同一时刻。重构出的坐标序列，就是姿态矩阵和翼面变形的原料。

<a id="chinese-section-9"></a>

## 从姿态矩阵到五类输出

坐标有了，第五步由坐标变化解算姿态角和翼面数据。刚体部分给出模型相对基准的旋转与平移，姿态矩阵和俯仰、偏航、滚转从这里来；非刚体部分看各点相对刚体的残差，机翼展向位移、扭转角和连续应变场从残差解出。源文列五类输出：翼面三维位移场、截面扭转角分布、姿态角时序、全场应变场、振动模态与时频数据。它们共用一条链路，取用的坐标变化不同：整体运动取姿态矩阵，局部变形取残差，动态特性取时序频谱。链路对了互相印证，链路错了五类一起偏。

<a id="chinese-section-10"></a>

## 链路断在哪：误差排查

| 症状 | 可能断点 | 处理 |
|---|---|---|
| 所有工况同向偏置 | 转换板或基准 | 重新对齐试验系 |
| 翼尖角度发散 | 畸变校正覆盖不足 | 扩大覆盖、重标 |
| 翼面曲线出现缺口 | 标记点掉落或遮挡 | 补点、调视角 |
| 深度方向跳动 | 外参不稳或同步差 | 查支架与触发 |
| 姿态角平滑但不对 | 像素到三维映射错 | 查内参与标定板 |

排查按链路顺序走，别一上来就调算法。所有工况同向偏，先查转换板和基准；翼尖发散，查标定是否覆盖到边缘；个别截面缺口，查标记点和遮挡；深度方向跳，查外参和同步；整体平滑但数值不对，回头查内参和标定板质量。每步都能用标定残差、重投影误差或已知尺寸件独立核对，把问题锁在某一环，比全链路一起改省时间。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 布点与视场规划

在机身、机翼、尾翼定标记点位置，按双测头视场确认关键点能被两路看到。

### 2. 双相机标定

十字标尺标定板多姿态覆盖全视场，求畸变、内参和外参，记录标定残差。

### 3. 坐标转换与基准统一

把坐标转换板放进视场，测出基准点，求测量系到风洞试验系的转换。

### 4. 同步采集与重构

双测头按姿态同步采集，识别左右视图同名标记点，视差算法求三维坐标。

### 5. 姿态解算与输出归档

由坐标变化求姿态矩阵、姿态角和翼面变形，复核五类输出并按工况归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这条链路里，把图像上的点变成风洞坐标系里可追溯的三维数据：双相机畸变校正与内外参标定建立测量系，十字标尺标定板提供几何约束，坐标转换板把基准对到风洞试验系，机身、机翼、尾翼的标记点经双目视差重构成三维坐标，再解出姿态矩阵和五类翼面数据。成立条件有三个：标定板覆盖整个工作视场且标定后支架不动；转换板能在视场内被稳定识别，基准点几何关系已知可复核；标记点贴得牢，左右视图重叠足够。边界也要说清：链路读的是表面标记点的空间变化，不测内部应力、天平载荷和气动系数；标定与转换只传递已知位置关系，标定板或转换板自身误差会原样进入结果；遮挡造成的同名点缺失，视差算法补不出来。若只用一个已知支架角度、只测单点位移，或天平已能给出所需姿态与载荷，这套链路就显得配置过剩，不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 标定板为什么不能只在画面中央拍几张？

畸变和边缘精度靠覆盖来约束。只拍中央，视场边缘的误差没被测到，模型做大姿态时翼尖先偏；标定板要摆到各角并带转角。

### 坐标转换板能不能省掉？

看角度相对谁。同一安装位置下做相对比较，测量系内部自洽也行；一旦要对应风洞试验基准、做气动数据修正，就必须转换过去。

### 标记点掉了一个，还能算姿态吗？

能算，但约束少一个，靠近该点的翼面变形缺一块。整体角度可能还行，局部扭转和位移场先出现缺口，最好补点或换姿态重测。

<a id="chinese-section-14"></a>

## 结语

从十字标尺到风洞坐标系，这条链路没有哪一步是装饰。标定决定像素能不能变成准的三维坐标，转换板决定三维坐标落在哪个基准上，标记点决定模型上有没有足够的物理约束，双目视差和姿态矩阵把这些约束变成角度与变形。链路越长，越要逐步核对残差；环节越全，越要问一句是否真需要。只测单点、基准固定、读数已可信时，简化链路比堆齐整套更合适。

<a id="chinese-section-15"></a>

## 参考资料

[固定翼风洞三轴姿态 DIC 光学测试方案](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# From cross-scale target to the tunnel frame: calibration, plate and marker reconstruction

## Contents

- [Executive answer](#english-section-1)
- [What happens when coordinate frames disagree](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Distortion correction and camera parameters](#english-section-4)
- [Using the cross-scale target](#english-section-5)
- [Conversion plate and tunnel datum](#english-section-6)
- [Markers on fuselage, wing and tail](#english-section-7)
- [Stereo disparity and 3D reconstruction](#english-section-8)
- [From attitude matrix to five outputs](#english-section-9)
- [Where the chain breaks](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A solved attitude is only useful in a clearly defined frame. The source chain starts with calibration: two cameras correct distortion and solve parameters to build a stereo frame; a conversion plate aligns it to the tunnel datum; stable markers go on fuselage, wing and tail; synchronised heads capture; disparity reconstructs coordinates, forms the attitude matrix, and yields angles and wing deformation. Every link can break, biasing the final angle. For one point with a trusted datum, a simpler chain suffices.

<a id="english-section-2"></a>

## What happens when coordinate frames disagree

| Chain link | If it breaks |
|---|---|
| Distortion correction | Edge markers pulled off |
| Internal, external parameters | Wrong scale and direction |
| Conversion plate | Whole attitude set biased |
| Markers | Drop-outs, weak support |
| Stereo disparity | Depth error amplified |
| Synchronised capture | Two instants in one attitude |

The common puzzle is a smooth angle curve that shifts degrees between conditions. The cause is often a frame mismatch: a rigid transform between measurement and test frames sits unaligned and biases every attitude alike. A target covering only the centre leaves edge distortion free, so wing tips drift. 

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| Remove lens distortion | Two-camera distortion correction | Pixel-to-3D mapping |
| Build measurement frame | Internal, external calibration | Stereo measurement frame |
| Align tunnel datum | Conversion plate | Unified solving datum |
| Solving features | Fuselage, wing, tail markers | Spatial and attitude features |
| 3D reconstruction | Stereo disparity | Marker coordinates |
| Synchronised records | Dual-head capture | Angle, sideslip images |

Distortion correction and internal parameters map pixels to rays; external parameters set relative camera pose and drive depth; the plate bridges frames; markers are the physical reference; disparity turns matches into coordinates; sync keeps attitudes on one clock. 

<a id="english-section-4"></a>

## Distortion correction and camera parameters

| Parameter | Meaning | Role |
|---|---|---|
| Distortion coefficients | Lens imaging deviation | Correct edge pixel positions |
| Internal parameters | Focal length, principal point | Pixel to viewing ray |
| External parameters | Relative camera pose | Stereo geometry |
| Measurement frame | Frame built at calibration | 3D coordinate datum |

Calibration begins with distortion: lens edges shift pixels, and uncorrected, edge markers carry systematic error, worst at wing tips. Internal parameters map pixels to rays; external parameters fix relative pose so two rays intersect in 3D. Together they build the measurement frame. Show the target at enough poses to cover the whole working field.

<a id="english-section-5"></a>

## Using the cross-scale target

| Item | Role | Output |
|---|---|---|
| Cross-scale target | Known geometric constraints | Distortion, internal, external |
| Conversion plate | Links measurement, test frames | Tunnel datum |

The cross-scale target supplies sub-pixel features: turned to different poses, it constrains distortion, internal parameters and relative pose at once. Cover the whole working area, especially the edge where wing tips sit. Tilt it off normal so depth solves stably. Once calibrated, leave cameras, lenses and mounts untouched.

<a id="english-section-6"></a>

## Conversion plate and tunnel datum

The conversion plate aligns measurement and test frames. It carries reference points with known geometry; placed in the field and measured by both cameras, they yield the transform onto the tunnel datum. Without it, attitudes are relative to a calibration position, and any remount starts over.

Verify plate geometry, fix it against vibration, and check the transform against a known-size item.

<a id="english-section-7"></a>

## Markers on fuselage, wing and tail

| Location | Marker role | Layout note |
|---|---|---|
| Fuselage | Rigid constraints, pitch and yaw | Cover fore-aft, left-right |
| Wing | Roll, bending, twist | Multiple spanwise stations |
| Tail | Yaw, twist constraint | Not hidden by body |
| Wing surface | Displacement, strain fields | Density follows gradients |

Three rules: cover all axes, with fore-aft body for pitch and left-right for yaw and roll; give the wing several spanwise stations for twist and bending; avoid spots the body hides at large angle of attack. Markers must hold at wind speed; lose one and the curve shows a gap.

<a id="english-section-8"></a>

## Stereo disparity and 3D reconstruction

The fourth step identifies marker pixels in both views and reconstructs true 3D coordinates by disparity. One marker images at different lateral positions, the difference depends on its position in space, and known parameters plus pixels give coordinates back. Matching and accuracy are the hard parts: both views must see the same marker, pixel error propagates with distance, and sync keeps a pair at one instant.

<a id="english-section-9"></a>

## From attitude matrix to five outputs

The fifth step solves attitude from coordinate change. Rigid rotation and translation give the attitude matrix with pitch, yaw and roll; residuals against the rigid body give spanwise displacement, twist and continuous strain. The five outputs share one chain: rigid motion for attitude, residuals for deformation, spectra for dynamics. A sound chain lets them cross-check; a broken one biases all five.

<a id="english-section-10"></a>

## Where the chain breaks

| Symptom | Likely break | Action |
|---|---|---|
| All conditions biased alike | Conversion plate or datum | Re-align the test frame |
| Wing-tip angles drift | Thin distortion coverage | Widen coverage, redo |
| Gaps in wing curves | Lost marker or occlusion | Re-place, adjust view |
| Depth jitter | Weak parameters or sync | Check mounts, trigger |
| Smooth but wrong angles | Pixel-to-3D mapping | Check internals, target |

Troubleshoot in chain order. A common bias points to plate and datum; drifting tips to calibration coverage; a gap to markers and occlusion; depth jitter to external parameters and sync; smooth but wrong values to internals and target quality. Each link checks alone with residuals, reprojection error or a known-size item.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Plan markers and fields

Set marker positions on fuselage, wing and tail, and confirm both heads see the key points.

### 2. Calibrate both cameras

Show the cross-scale target at many poses across the field; solve distortion and parameters, log residuals.

### 3. Convert coordinates to tunnel datum

Place the conversion plate in the field, measure its reference points, and solve the frame transform.

### 4. Capture in sync and reconstruct

Capture each attitude with both heads, match markers across views, and solve 3D coordinates by disparity.

### 5. Solve attitudes and archive outputs

Derive the attitude matrix, angles and wing deformation; review five outputs and archive by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns image points into traceable 3D data in the tunnel frame: distortion correction and parameter solving build the measurement frame, the cross-scale target supplies constraints, the conversion plate aligns the datum, markers reconstruct through disparity, and the attitude matrix plus five wing datasets follow. Conditions: the target covers the field and mounts stay fixed; the plate is stably recognised with verified geometry; markers hold and views overlap. Boundaries: the chain reads surface markers, not internal stress, balance loads or coefficients; target or plate errors enter results unchanged; occlusion gaps cannot be reconstructed. For one angle, one displacement, or trusted balance data, the chain is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Why can the target not be shown only at frame centre?

Edge accuracy depends on coverage. Centre-only shots leave edge error unmeasured, and wing tips drift first; show the target at corners, tilted.

### Can the conversion plate be dropped?

It depends on the frame. Under one mounting, a self-consistent measurement frame works; for tunnel datum and aerodynamic correction, the transform is required.

### One marker is lost, can attitude still be solved?

Yes, with one constraint fewer and a gap near that point. Overall angles may hold, while local twist and displacement show the gap first; re-place or repeat.

<a id="english-section-14"></a>

## Conclusion

From cross-scale target to tunnel frame, no link is decoration. Calibration decides whether pixels become accurate 3D coordinates, the conversion plate decides which datum they sit in, markers decide whether the model carries enough constraints, and disparity with the attitude matrix turns them into angles and deformation. Longer chains deserve stepwise residual checks; fuller chains deserve one question, is all of it needed.

<a id="english-section-15"></a>

## References

[Fixed-wing wind tunnel three-axis attitude DIC measurement](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
