# 固定翼风洞里的三轴姿态与翼面变形：双测头 DIC 怎么测

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 固定翼模型个头大、姿态调得勤、翼面又软，单靠一个视角和单点传感器，很难把俯仰、偏航、滚转与翼面变形一起说清。这篇按源文顺序拆：硬件怎么配、双测头怎么摆、一个姿态为什么采多帧、五步解算怎么走、最后拿到哪五类数据。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [固定翼风洞测量难在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [硬件组合与分工](#chinese-section-4)
- [顶部与侧壁双测头](#chinese-section-5)
- [定点批量采样](#chinese-section-6)
- [五步解算链路](#chinese-section-7)
- [五类输出数据](#chinese-section-8)
- [三维重构与图像角度的差别](#chinese-section-9)
- [适配工况与试验边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定翼飞机模型的风洞试验，要看姿态角变化、翼面弹性变形和气动耦合偏移，它们支撑气动性能、姿态稳定性与气动弹性评估。单点测量一次只给一个位置、一个时刻的读数，难以满足多姿态、全域、同步动态采集。源文的方案是专用工业相机配高帧频、定焦工业镜头、脉冲触发频闪光源、顶部加侧壁双测头毫秒级同步，每个姿态定点连采多帧，经五步解算得到俯仰、偏航、滚转与翼面全场数据。若只关心单轴准静态角度，或单点与天平数据已够用，双测头配置就多余。

<a id="chinese-section-2"></a>

## 固定翼风洞测量难在哪

| 对比项 | 传统单点测量 | 双测头 DIC |
|---|---|---|
| 空间覆盖 | 单点或少量测点 | 机身、机翼、尾翼 |
| 姿态维度 | 单轴为主 | 俯仰、偏航、滚转 |
| 时间同步 | 各通道独立 | 测头间毫秒同步 |
| 动态变形 | 难以覆盖 | 位移、扭转、应变 |

固定翼模型的难处有四：尺寸大，一个视角难同时装下机身与翼面；姿态变化多，攻角、侧滑角逐档调，节拍密；翼面柔性，吹风时弯曲与弹性扭转明显；风洞环境光干扰强，气流还带来光影起伏。单点传感器测点稀疏，拼不出展向分布，还可能改动翼面局部刚度；相机只摆一个方向，被挡住的一侧就丢了信息。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 拿到什么 |
|---|---|---|
| 姿态微调、微风扰 | 高帧频采集 | 清晰序列图像 |
| 整机与翼面入画 | 定焦工业镜头 | 大视场、低畸变、景深足 |
| 环境杂光与光影 | 脉冲触发频闪光源 | 亮度均匀、对比度稳定 |
| 遮挡与视角局限 | 顶部加侧壁双测头 | 双视角互补、同步曝光 |
| 坐标系统一 | 十字标尺标定板、坐标转换板 | 内外参数、风洞基准 |
| 稳态姿态数据 | 定点批量采样 | 多帧平均后的可信姿态 |

每样硬件对着一个痛点，不是堆参数。高帧频抓姿态微调、微风扰偏移和微小弹性形变；定焦镜头在远距离、大视场下框全整机与翼面，兼顾畸变小、景深足；频闪管环境光与气流光影；两块标定件分别管双相机内外参和风洞坐标换算。缺哪一项，误差就从对应环节渗进来。

<a id="chinese-section-4"></a>

## 硬件组合与分工

| 硬件 | 应对特点 | 承担任务 |
|---|---|---|
| 专用工业相机 | 姿态微调、微风扰 | 高帧频连续采集 |
| 定焦工业镜头 | 模型大、距离远 | 覆盖机身翼面、控畸变 |
| 脉冲触发频闪光源 | 环境光干扰强 | 同步补光、压制杂光 |
| 十字标尺标定板 | 三维重构精度 | 双相机内外参标定 |
| 坐标转换板 | 基准不统一 | 测量系与试验系转换 |

分工按模型特点配。模型大、距离远，视场和景深先过关，否则翼尖先糊；姿态调得勤、角度步距小，帧频与曝光得跟上，不然微调被模糊吃掉；环境光乱，靠同步频闪拉齐每次曝光的照明；内外参靠十字标尺标定板，风洞基准靠坐标转换板。

<a id="chinese-section-5"></a>

## 顶部与侧壁双测头

| 测头 | 位置 | 主要职责 |
|---|---|---|
| 顶部测头 | 模型上方 | 竖向姿态、翼面整体挠度 |
| 侧壁测头 | 风洞侧壁 | 横向偏移、滚转姿态 |

双测头不是多摆一台相机。顶部测头看机身竖向姿态与翼面整体挠度，侧壁测头补横向偏移与滚转姿态，硬件相移触发做毫秒级同步曝光，同一时刻的姿态不会被拆成两个时间点。单视角的麻烦是遮挡与视线压缩：俯视看不清横向位移，侧视时机身挡住另一侧机翼，三轴里总有一轴解不准。

双视角融合后，盲区互补，姿态时序一致。三轴姿态本身耦合，俯仰变化常伴随滚转与横向偏移；两路图像若不同步，姿态矩阵会把时间差误读成角度差。

<a id="chinese-section-6"></a>

## 定点批量采样

固定翼姿态一档一档调，每到一个角度，模型需要时间稳定，风洞里还有微气流和轻抖。定点批量采样是：每到一个姿态，系统自动连采多帧高清序列图像，稳态数据采完再进下一档；多帧平均压掉气流扰动、模型轻抖、光影噪声等随机误差，让该姿态的运动参数更可重复。

这是稳态工况的节拍。姿态连续扫描、快速机动时，多帧平均会抹平真实变化，应改为连续采集加时序跟踪。源文把批量采样定位为稳态试验的常规工艺，前提是模型在每个姿态停得住。

<a id="chinese-section-7"></a>

## 五步解算链路

| 步骤 | 做什么 | 产出 |
|---|---|---|
| 标定与基准 | 畸变校正、内外参求解，转换板对齐基准 | 双目测量坐标系 |
| 标记点布设 | 机身、机翼、尾翼关键位置贴标记点 | 姿态求解特征点 |
| 同步采集 | 双测头在各姿态同步拍序列图像 | 各攻角、侧滑角图像 |
| 坐标重构 | 识别左右视图坐标，视差算法求三维点 | 实时姿态矩阵 |
| 参数求解 | 由坐标变化解算姿态角与翼面变形 | 姿态角与全场数据 |

第一步定基准，第二步定特征，后三步定数据。基准没对齐，算出的姿态角再平滑也带系统偏置；标记点不稳，吹风先掉点，姿态矩阵就断；双测头不同步，重构坐标会把两个时刻的模型拼在一起。顺序跳不得，后处理也补不回。

<a id="chinese-section-8"></a>

## 五类输出数据

| 数据 | 读什么 | 用途 |
|---|---|---|
| 翼面三维位移场 | 展向、弦向位移时序 | 量化弯曲挠度 |
| 截面扭转角分布 | 沿展向各截面扭转角 | 攻角修正、气弹耦合 |
| 姿态角时序 | 俯仰、滚转、偏航角 | 姿态监测、系数修正 |
| 全场应变场 | 翼面连续应变分布 | 找应力集中、辅助强度评估 |
| 振动模态与时频数据 | 固有频率、振型、阻尼 | 判定颤振临界边界 |

五类数据分三层：位移场与扭转角分布答翼面怎么变形，姿态角时序答模型整体怎么动，应变场与模态答结构还能不能扛。扭转角沿展向直接连着气动载荷诱发的弹性扭转，是攻角修正的输入；模态数据多用于颤振试验，常规测姿态角不必强求。

<a id="chinese-section-9"></a>

## 三维重构与图像角度的差别

照片上量出的角度与标记点重构的角度不是一回事。图像角度是二维投影，受相机倾角、镜头透视和离面运动影响，模型一偏转表观角度就变；三维重构先算各点在测量系里的空间坐标，再由坐标变化求姿态，得到真实物理角度，精度高、可溯源，可直接用于气动数据修正与姿态误差补偿。

所以标定与坐标转换不能省：内外参标得准，风洞基准对得齐，重构才可信。

<a id="chinese-section-10"></a>

## 适配工况与试验边界

| 工况 | 关注点 | 采集要点 |
|---|---|---|
| 开口风洞 | 气流扰动、光影起伏 | 频闪同步、多帧平均 |
| 闭口风洞 | 壁面反光、稳态标定 | 稳态多帧、基准固定 |
| 低速段 | 姿态微调、小幅形变 | 高帧频、短曝光 |
| 高速段 | 翼面弹性变形、振动 | 时序连续、模态提取 |

源文说流程贴合风洞试验规范，适配开口、闭口与高低速全工况。拆开看：开口段扰动大，靠频闪与批量采样压噪声；闭口段反光多，靠入射角与固定基准；高速段翼面变形与振动更突出，连续时序比单档平均更有价值。工况变了，参数得跟着换。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确姿态工况表

列出攻角、侧滑角档位与风速，确认要解算的姿态轴和翼面数据，定好稳态采样节拍。

### 2. 布设标记点与视场

在机身、机翼、尾翼关键位置贴标记点，调整顶部与侧壁测头，让整机和翼面完整入画。

### 3. 标定并对齐风洞基准

十字标尺标定板求双相机内外参，坐标转换板对齐风洞基准，固定支架与窗口。

### 4. 设置频闪与批量采样

按风速和姿态步距设帧频、曝光与频闪同步，每个姿态连采多帧，稳态采完再进下一档。

### 5. 解算、复核与归档

同步解算双测头图像，重构标记点坐标并求姿态矩阵，检查多帧离散度，按工况归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

放到固定翼风洞试验里，XTDIC 三维全场应变测量系统的角色是把姿态与翼面变形放进同一套三维坐标：双测头同步拍摄带标记点的模型，解算俯仰、偏航、滚转，同时给出位移场、扭转角分布、应变场和模态数据，一套流程覆盖开口、闭口与高低速。成立条件有三个：模型关键位置能贴稳标记点且不显著改动气动外形；双测头视场能同时罩住机身与翼面，支架和窗口在试验中不被动过；帧频、曝光与频闪足以冻结姿态微调和微小弹性变形。边界也要说清：双测头读的是表面标记点与翼面形貌，天平载荷、铰链力矩、内部结构应力读不到；多帧平均只适用于稳态姿态，连续机动会抹平真实变化；强反光或气流光影压不住时，再堆配置也换不回干净图像。只测单轴准静态角度、只要单点读数，或者天平与现有传感器已够用时，上双测头全场 DIC 就不划算，属于配置过剩。

<a id="chinese-section-13"></a>

## 常见问答

### 双测头布局比单相机强在哪？

双视角互补遮挡盲区，同步触发让姿态时序完全一致；单目在遮挡和透视下精度与解算维度都不够，三轴姿态变化需要两路视角一起看。

### 每个姿态连采多帧图什么？

多帧平均过滤气流微扰动、模型轻抖和环境光影噪声，提升单姿态数据重复性，是稳态试验的常规采样工艺；动态过程不该这么用。

### 高功率脉冲频闪到底帮什么忙？

瞬间补光并冻结姿态运动，消除运动模糊，同时把风洞环境杂光挡在有效曝光之外，使每次采集的亮度与对比度一致。

<a id="chinese-section-14"></a>

## 结语

固定翼风洞测量是块硬骨头，难在模型大、姿态密、翼面软、光又乱。源文方案的思路不神秘：高帧频和定焦镜头解决看得见、看得清，脉冲频闪解决亮度稳，顶部加侧壁双测头解决看得全、时序齐，定点多帧解决数据稳，最后靠标记点三维重构把角度变成可追溯的物理量。上手之前先别急着配齐，先问清楚要测哪几轴、姿态是稳态还是连续、翼面要位移还是要模态；答案不同，测头数量和采样方式就该不同。

<a id="chinese-section-15"></a>

## 参考资料

[固定翼风洞三轴姿态 DIC 光学测试方案](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Three-axis attitude and wing deformation in the fixed-wing wind tunnel

## Contents

- [Executive answer](#english-section-1)
- [Where fixed-wing tunnel measurement gets hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Hardware mix and division of work](#english-section-4)
- [Top and side-wall heads](#english-section-5)
- [Fixed-point batch sampling](#english-section-6)
- [Five-step solving chain](#english-section-7)
- [Five output datasets](#english-section-8)
- [3D reconstruction versus image angles](#english-section-9)
- [Applicable conditions and test boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A fixed-wing tunnel test rests on three things: attitude change, wing elastic deformation and aerodynamic coupling shift. These support aerodynamic performance, attitude stability and aeroelastic assessment. Single-point gauges give one location at one instant, short of multi-attitude, full-field, synchronised capture. The source pairs industrial cameras at high frame rate, fixed-focus lenses, pulsed strobe and top plus side-wall heads in millisecond sync, samples several frames per attitude, and solves pitch, yaw, roll and wing data in five steps. Where one quasi-static axis or a trusted balance reading suffices, the dual-head setup is surplus.

<a id="english-section-2"></a>

## Where fixed-wing tunnel measurement gets hard

| Aspect | Single-point | Dual-head DIC |
|---|---|---|
| Coverage | Few points | Fuselage, wing, tail |
| Axes | One axis | Pitch, yaw, roll |
| Timing | Independent channels | Millisecond sync |
| Deformation | Hard to cover | Displacement, twist, strain |

Four traits make fixed-wing models hard: large size, dense attitude steps in angle of attack and sideslip, a flexible wing that bends and twists, and strong tunnel ambient light with flow shadows. Bonded points are sparse and may alter stiffness; one camera direction loses what the body blocks.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Output |
|---|---|---|
| Trim, light gust | High frame rate | Sharp sequences |
| Whole model | Fixed-focus industrial lens | Wide field, low distortion |
| Stray light | Pulsed triggered strobe | Even brightness |
| Occlusion | Top plus side-wall heads | Complementary views |
| One datum | Cross-scale target, conversion plate | Parameters, tunnel datum |
| Steady data | Fixed-point batch sampling | Repeatable attitude |

Each item answers one pain. High frame rate catches trim, gust drift and small elastic wing change. The fixed-focus lens frames the model at distance with low distortion and depth. The strobe handles ambient light and shadows; the target and plate solve camera parameters and tunnel conversion.

<a id="english-section-4"></a>

## Hardware mix and division of work

| Hardware | Model trait | Task |
|---|---|---|
| Industrial camera | Trim, gust drift | High-rate capture |
| Fixed-focus lens | Large model, far | Cover model, low distortion |
| Pulsed strobe | Strong ambient light | Sync fill, reject stray |
| Cross-scale target | Reconstruction accuracy | Camera parameters |
| Conversion plate | Datum mismatch | Frame conversion |

Size and distance put field and depth first, or wing tips blur. Dense attitude steps demand frame rate and short exposure, or trim is lost.

<a id="english-section-5"></a>

## Top and side-wall heads

| Head | Position | Duty |
|---|---|---|
| Top head | Above model | Vertical attitude, wing deflection |
| Side-wall head | Tunnel side | Lateral shift, roll |

Two heads are not an extra camera. The top head reads vertical body attitude and overall wing deflection; the side-wall head supplies lateral shift and roll. Phase-shift triggering fires both in millisecond sync. A single view suffers occlusion: one of three axes stays poorly solved.

Fused, the views fill blind zones and keep timing identical. The axes couple: pitch change brings roll and shift, and asynchronous streams turn a time gap into angle error.

<a id="english-section-6"></a>

## Fixed-point batch sampling

Attitude is stepped one position at a time; the model needs a moment to settle, and the tunnel keeps light gusts and shake. At each attitude the system captures several high-definition frames, finishes that steady step and moves on. Averaging suppresses random errors from flow, shake and shadow.

This cadence is for steady conditions. During continuous sweeps or manoeuvres, averaging smooths away real change, so continuous capture fits better. Batch sampling is standard for steady tests only.

<a id="english-section-7"></a>

## Five-step solving chain

| Step | Action | Output |
|---|---|---|
| Calibration | Distortion, camera parameters, tunnel datum | Stereo frame |
| Markers | Markers on fuselage, wing, tail | Attitude features |
| Capture | Both heads shoot each attitude | Angle, sideslip images |
| Reconstruction | Match pixels, solve 3D coordinates | Attitude matrix |
| Solving | Coordinates to attitudes, wing deformation | Attitude, field data |

The first step sets the datum, the second the features, the last three the data. A misaligned datum biases every attitude; loose markers drop in flow; asynchronous heads mix two instants in one coordinate set. The order cannot be skipped.

<a id="english-section-8"></a>

## Five output datasets

| Data | Reads | Use |
|---|---|---|
| Wing displacement | Spanwise, chordwise series | Bending deflection |
| Section twist | Twist per span section | Angle correction, coupling |
| Attitude series | Pitch, roll, yaw | Monitoring, coefficient correction |
| Full-field strain | Continuous wing strain | Stress concentration, strength |
| Modes, spectra | Frequency, shape, damping | Flutter boundary |

The five form three layers: displacement and twist show wing deformation; attitude series shows model motion; strain and modes show whether the structure holds. Spanwise twist links to elastic twist; modal data matters in flutter tests.

<a id="english-section-9"></a>

## 3D reconstruction versus image angles

An angle measured on a photo is not one solved from markers. Image angles are 2D projections, shifted by camera tilt, lens perspective and out-of-plane motion. Marker reconstruction first places each point in the measurement frame, then derives attitude from coordinate change. The result is a true physical angle, accurate, traceable and ready for data correction.

So calibration and frame conversion cannot be skipped: correct camera parameters plus an aligned tunnel datum make reconstruction credible.

<a id="english-section-10"></a>

## Applicable conditions and test boundaries

| Condition | Focus | Acquisition |
|---|---|---|
| Open tunnel | Flow disturbance, shadows | Strobe sync, frame averaging |
| Closed tunnel | Wall reflection, steady calibration | Steady frames, fixed datum |
| Low speed | Attitude trim, small deformation | High frame rate, short exposure |
| High speed | Wing deformation, vibration | Continuous series, modal extraction |

Open sections are disturbed, so strobe and batch sampling press noise down. Closed sections reflect, so incidence angle and a fixed datum matter. At high speed, wing deformation stands out, and continuous series tells more than one averaged step. Change condition, change parameters.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the attitude test matrix

List angle of attack, sideslip steps and wind speeds, confirm attitude axes and wing outputs, and set the steady cadence.

### 2. Place markers and set fields

Bond markers on fuselage, wing and tail, then aim top and side-wall heads so model and wing fit.

### 3. Calibrate and align the tunnel datum

Solve camera parameters with the cross-scale target, align the measurement frame to the tunnel datum, lock mounts and window.

### 4. Set strobe and batch sampling

Match frame rate, exposure and strobe sync to wind speed and attitude steps; capture several frames per attitude.

### 5. Solve, review and archive

Process both heads together, reconstruct marker coordinates and attitude matrix, check scatter, archive the five datasets.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC puts attitude and wing deformation in one frame: two synchronised heads view the marked model, solve pitch, yaw and roll, and return displacement, twist, strain and modal data across open, closed and high or low speed runs. Three conditions must hold: markers sit firmly without changing aerodynamic shape; both fields cover fuselage and wing with mounts untouched; frame rate, exposure and strobe freeze trim and small elastic deformation. Heads read surface markers, not balance loads or internal stress; averaging suits steady attitudes only; where reflection persists, extra hardware restores no clean image. For one quasi-static axis or trusted balance data, the dual-head setup is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do two heads beat a single camera?

The views fill blind zones and synchronised triggering keeps attitude timing identical; one view loses accuracy and dimension under occlusion.

### What does multi-frame capture at each attitude buy?

Averaging filters flow disturbance, model shake and shadow noise, raising repeatability per attitude; it suits steady tests, not moving ones.

### What does a high-power pulsed strobe really do?

It fills light instantly, freezes motion and keeps tunnel stray light out, so brightness and contrast stay consistent.

<a id="english-section-14"></a>

## Conclusion

Fixed-wing tunnel measurement is hard because the model is large, attitudes dense, the wing soft and light messy. Frame rate and fixed-focus lenses make it visible; strobe steadies brightness; top and side-wall heads complete view and timing; fixed-point frames steady data; marker reconstruction yields traceable angles. Ask which axes, steady or continuous, displacement or modes.

<a id="english-section-15"></a>

## References

[Fixed-wing wind tunnel three-axis attitude DIC measurement](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
