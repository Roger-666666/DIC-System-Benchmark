# 顶部加侧壁两个测头：遮挡盲区、毫秒同步与三轴解算

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 固定翼模型一动就是三轴耦合，一个视角被机身挡掉半边，解出的姿态就缺一维；两路图像不同步，时间差还会被当成角度差。这篇聊双测头怎么分工、相移触发怎么同步、三轴姿态矩阵怎么拼。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [单视角为什么会漏](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [顶部与侧壁的分工](#chinese-section-4)
- [遮挡盲区怎么互补](#chinese-section-5)
- [硬件相移触发与毫秒同步](#chinese-section-6)
- [不同步如何放大误差](#chinese-section-7)
- [三轴姿态矩阵怎么拼](#chinese-section-8)
- [双测头布置的取舍](#chinese-section-9)
- [适配工况与常见误判](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定翼模型又大又软，姿态变化多，单视角相机摆在哪个方向都有遮挡：从上往下看，横向偏移和滚转不明显；从侧壁看，机身挡住另一侧机翼。双测头用顶部加侧壁两路视角互补，硬件相移触发做毫秒级同步曝光，让同一姿态的两路图像落在同一时刻。顶部测头看机身竖向姿态与翼面整体挠度，侧壁测头校正横向偏移与滚转，两路融合后再由标记点三维坐标生成姿态矩阵。代价是多一路测头和一整套同步链路；只关心单轴转角、模型基本不动的试验，配双测头就铺张。

<a id="chinese-section-2"></a>

## 单视角为什么会漏

| 单视角问题 | 画面里看到 | 解算后果 |
|---|---|---|
| 机身遮挡 | 另一侧机翼或尾翼缺失 | 横向位移、滚转缺信息 |
| 视线压缩 | 俯视时横向位移缩短 | 该轴灵敏度不足 |
| 透视投影 | 离面运动改变表观角度 | 姿态角带系统偏差 |
| 单路时序 | 只有一组时间戳 | 无法交叉校验 |

单视角的毛病不只是画面少一半。模型同时有俯仰、偏航、滚转和翼面挠度，从某一方向看，总有一两个运动分量落在视线上，投影后很小；被机身挡住的地方干脆没有像素。遮挡还会随攻角、侧滑角转移，今天挡左翼，明天挡尾翼，单相机很难靠固定机位躲开全部工况。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 解决什么 |
|---|---|---|
| 机身与翼面同框 | 顶部与侧壁双测头 | 单边遮挡 |
| 姿态时序一致 | 硬件相移触发 | 两路时间偏差 |
| 竖向姿态与挠度 | 顶部测头 | 俯仰、翼面整体弯曲 |
| 横向偏移与滚转 | 侧壁测头 | 滚转与侧向位移 |
| 三维姿态解算 | 标记点、双目重构 | 姿态矩阵 |
| 稳态姿态数据 | 定点批量采样 | 微气流扰动 |

两台相机各接一路不算双测头。两路要有足够重叠视场，才能把同一批标记点拍进各自画面；触发要走硬件相移，不能靠软件时间戳；采集节点要同步落盘两路序列，才能按同一姿态成对解算。缺了同步，两路只是各说各话，摆得再对称也合不成一张姿态矩阵。

<a id="chinese-section-4"></a>

## 顶部与侧壁的分工

| 测头 | 看什么 | 补什么 |
|---|---|---|
| 顶部测头 | 机身竖向姿态、翼面整体挠度 | 俯仰与弯曲 |
| 侧壁测头 | 横向偏移、滚转姿态 | 侧向与扭转 |

顶部测头从上方看，俯仰带来的竖向位移、机翼整体弯曲挠度最清楚；侧壁测头从侧面看，补上顶部看不清的横向偏移和滚转。源文把顶部叫主测头、侧壁叫副测头，解算时两路权重一样，谁丢了目标，姿态矩阵就少一块支撑。分工也决定标记点怎么贴：上下翼面照顾顶部，左右机翼对应点和机头机尾侧面照顾侧壁。

<a id="chinese-section-5"></a>

## 遮挡盲区怎么互补

遮挡在风洞里很常见：大攻角时翼面或尾翼转到机身后面，侧壁窗口附近还有支架、线缆和投影。顶部被挡住的部分，侧壁往往还能看到；侧壁看不到的机翼背面，顶部也留有像素。融合的前提是两路有足够重叠，能对应到同一批物理点；重叠太小，遮挡只能补一部分，剩下要靠调整安装角度或增补视角，不能靠算法硬猜。

吹风前可以拿大攻角做一轮静态检查：列出顶部能测、侧壁能测和两路都能测的标记点，两路都看不到的就是真盲区。盲区落在中段还好，落在翼尖或尾翼，滚转和偏航就会飘。

<a id="chinese-section-6"></a>

## 硬件相移触发与毫秒同步

| 同步检查项 | 做法 | 目的 |
|---|---|---|
| 触发链路 | 硬件相移分路 | 曝光时刻一致 |
| 时间戳 | 逐帧成对比对 | 发现漂移 |
| 空风试采 | 连续采一段检查 | 确认偏差稳定 |

源文用硬件相移触发：两路按固定相位关系出触发信号，曝光时刻由硬件决定，不经过软件排队，能做到毫秒级同步。软件触发受调度、网络和缓存影响，两路可能差出一段时间，模型一偏转，时间差就变成姿态差。同步还让两路图像落在同一条时间轴上，做姿态角时序和振动模态时不必先对齐。

触发线太长、分线器质量差、一台相机自动增益导致帧周期漂移，都会让毫秒级同步变成纸面指标。试验前逐帧核对时间戳，空风工况连采一段，确认偏差稳定再进正式吹风。

<a id="chinese-section-7"></a>

## 不同步如何放大误差

三轴姿态是耦合的。模型俯仰时，机翼前后缘高度在变；滚转和侧移也同时发生。两路图像若差半个节拍，重构出的标记点坐标有的来自前一时刻、有的来自后一时刻，姿态矩阵把它们当成同一瞬间的刚体运动，俯仰与滚转就互相串扰，翼面挠度也可能被算成整体位移。

同步看着是时间问题，实际是解算维度的前提。两路各自解算、事后按相近时间戳插值，是常见折中，但插值会抹平姿态微调：稳态多帧影响不大，连续机动就不合适。能在采集端用硬件解决的事，别留给后处理。源文把相移触发写进控制逻辑，就是不让两路各跑各的时钟。

<a id="chinese-section-8"></a>

## 三轴姿态矩阵怎么拼

| 姿态轴 | 主要看哪些点 | 用途 |
|---|---|---|
| 俯仰 | 机身前后、机翼上下翼面 | 攻角相关姿态 |
| 偏航 | 机身左右、尾翼左右 | 侧滑相关姿态 |
| 滚转 | 左右机翼对应点 | 翼面倾斜与扭转 |
| 翼面挠度 | 展向各站标记点 | 弯曲变形 |

姿态矩阵来自标记点三维坐标的变化。双目视差先求出各点在测量系里的坐标，再由刚体假设解出模型相对基准的旋转与平移，俯仰、偏航、滚转从旋转分量里取出。源文说这套姿态是真实物理角度，比在图像上直接量可靠，可直接用于气动数据修正与姿态误差补偿。机翼上的点偏少，滚转和扭转就容易混在一起。

<a id="chinese-section-9"></a>

## 双测头布置的取舍

双测头不是随便找两个窗口挂上去。顶部要避开风洞照明和支架，侧壁要保持窗口干净、视线不被大姿态挡死；两路的视场、景深和标记点尺度要匹配，否则一路清晰一路发虚，融合反而拖后腿。位置吹风前定好就不能再碰，碰了要重新标定和校核基准。

视场也要分。两路都框整机，单路分辨率下降，远处翼尖标记点可能只剩几个像素；让顶部主看机身与翼面、侧壁主看侧面与尾翼，重叠集中在机身中段，配对更稳，但翼尖滚转约束变弱。怎么分，看试验更在意姿态角还是翼面变形。视场一分，标定也要覆盖两路各自的全部工作区，漏掉边角，融合时边缘点先丢。

<a id="chinese-section-10"></a>

## 适配工况与常见误判

| 工况或场景 | 双测头侧重 | 常见误判 |
|---|---|---|
| 开口风洞 | 频闪压扰动，两路同步 | 把光影当位移 |
| 闭口风洞 | 固定基准，稳态多帧 | 把反光当标记点 |
| 大攻角姿态 | 侧壁补遮挡 | 顶部丢点硬补 |
| 高速段 | 连续时序，注意翼面振动 | 把振动当姿态漂移 |

开口、闭口、高低速都要双测头，但侧重点不同。开口段扰动大，两路都容易抖，频闪与批量采样一起上；闭口段反光多，窗口和照明角度提前调好；大攻角遮挡最重，正好体现双视角价值；高速段翼面振动明显，连续时序里要分清整体姿态变化和翼面局部变形。写进试验大纲，比现场凭经验切参数稳当。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定姿态轴与遮挡风险

列出要解的俯仰、偏航、滚转档位，标出大攻角下可能被机身挡住的区域。

### 2. 选顶部与侧壁安装位

按遮挡区域选位置，留足重叠视场，确认窗口干净、支架不挡光路。

### 3. 标定并统一基准

十字标尺标定板求两路内外参，坐标转换板对齐风洞基准，固定全部支架。

### 4. 同步触发与批量采集

设硬件相移触发，检查两路时间戳一致，每个姿态连采多帧再进下一档。

### 5. 融合解算并核对

两路标记点配对重构，生成三轴姿态矩阵，抽查遮挡区数据是否缺帧。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

对 XTDIC 来说，双测头是一套同步采集与联合解算的台架：顶部和侧壁两路隔空拍摄带标记点的模型，按同一时刻重构三维坐标，输出俯仰、偏航、滚转和翼面变形。成立条件不宽松：两路要有足够重叠视场并同时看清同一批标记点；支架、窗口和触发链路在吹风期间不能松动；大攻角下关键标记点不能被全部挡死，否则再融合也缺一维。边界同样清楚：只读表面标记点与翼面形貌，不测天平载荷与内部应力；同步曝光消除时序偏差，消不掉气流折射和镜面反光带来的噪声；两路都看不到的地方就是盲区。只测一个准静态姿态角、只需要俯仰或单点位移时，多配一路测头和同步链路就是配置过剩，省下这笔更划算。

<a id="chinese-section-13"></a>

## 常见问答

### 遮挡不算严重，还需要侧壁测头吗？

看测什么。只测俯仰或整体弯曲，顶部一路可能够用；要同时给滚转和横向偏移，侧壁那一路就省不掉。遮挡轻不等于维度够，先列清要解哪几轴。

### 两路图像差几毫秒，影响真有那么大？

有。姿态矩阵要求同一时刻的刚体坐标，时间差在模型偏转时直接变成角度偏差，三轴还会互相串扰。硬件相移触发就是为了把这时间差压到毫秒级。

### 双测头数据融合，标记点对不上怎么办？

先查重叠视场够不够、标定是否覆盖全视场、两路时间戳是否一致；再查遮挡区是否有标记点只在一路出现。对不上的点不能硬配，宁可标为缺测，也别拿错配点拉偏姿态矩阵。

<a id="chinese-section-14"></a>

## 结语

双测头的价值不在多一台相机，而在把遮挡、同步和维度一起解决。顶部管竖向与挠度，侧壁管横向与滚转，硬件触发让两路落在同一毫秒，融合后的坐标再解出姿态矩阵。要不要上，先看三轴是否都要、遮挡是否严重、单路时序够不够；答案都是否，单视角加稳态多帧更省事。

<a id="chinese-section-15"></a>

## 参考资料

[固定翼风洞三轴姿态 DIC 光学测试方案](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Top plus side-wall heads: occlusion, millisecond sync and three-axis solving

## Contents

- [Executive answer](#english-section-1)
- [Why a single view misses data](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Duties of the top and side-wall heads](#english-section-4)
- [How the blind zones complement](#english-section-5)
- [Hardware phase-shift triggering](#english-section-6)
- [How a time gap becomes an angle error](#english-section-7)
- [Building the three-axis attitude matrix](#english-section-8)
- [Trade-offs in head placement](#english-section-9)
- [Conditions and common misreads](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A fixed-wing model is large, flexible and often moved through many attitudes. A single view meets occlusion: from above, lateral shift and roll are weak; from the side, the fuselage hides the far wing. Two heads, top and side wall, complement each other and fire in millisecond sync through hardware phase-shift triggering. The top head reads vertical attitude and wing deflection; the side-wall head corrects lateral shift and roll. Fused marker coordinates form the attitude matrix.

<a id="english-section-2"></a>

## Why a single view misses data

| Single-view issue | Frame content | Solving result |
|---|---|---|
| Body occlusion | Far wing or tail missing | Weak shift, roll |
| Foreshortening | Lateral shift looks short | Low axis sensitivity |
| Projection | Out-of-plane motion shifts angles | Systematic angle bias |
| One stream | Only one timestamp | No cross-check |

A single view loses more than half the picture. Pitch, yaw, roll and wing deflection happen at once, and some component always lies along the line of sight, projecting small. Occlusion also moves with angle of attack, so one fixed camera cannot dodge every condition.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Solves |
|---|---|---|
| Model and wing together | Top plus side-wall heads | One-side occlusion |
| Consistent timing | Hardware phase-shift trigger | Head-to-head gap |
| Vertical attitude | Top head | Pitch, overall bending |
| Lateral shift, roll | Side-wall head | Roll, side displacement |
| Three-axis solving | Markers, stereo reconstruction | Attitude matrix |
| Steady data | Fixed-point batch sampling | Flow disturbance |

Two cameras wired separately are not a dual-head system. Both need overlapping field for the same markers, hardware triggering instead of software stamps, and one node recording both streams. Without sync, two heads tell separate stories that never form one matrix.

<a id="english-section-4"></a>

## Duties of the top and side-wall heads

| Head | Reads | Adds |
|---|---|---|
| Top head | Vertical attitude, wing deflection | Pitch and bending |
| Side-wall head | Lateral shift, roll | Side motion, twist |

From above, the top head sees vertical displacement from pitch and wing bending. From the side, the side-wall head adds lateral shift and roll. Main and secondary are names; lose either target and the matrix loses support.

<a id="english-section-5"></a>

## How the blind zones complement

At high angle of attack a wing or tail swings behind the fuselage, and windows carry brackets and shadows. What one head misses the other often sees. Fusion needs enough overlapping markers; thin overlap leaves real blind zones that better mounting angles must cover.

A static check before the blow lists markers seen by the top head, the side-wall head and both. Where neither sees is a true blind zone; a gap at the wing tip or tail makes roll and yaw drift.

<a id="english-section-6"></a>

## Hardware phase-shift triggering

| Sync check | Practice | Purpose |
|---|---|---|
| Trigger chain | Hardware phase split | Same exposure instant |
| Timestamps | Frame-by-frame pairs | Catch drift |
| No-flow capture | Continuous short run | Confirm stable offset |

Hardware phase-shift triggering emits both triggers in fixed phase, so exposure instants come from hardware, not a software queue, reaching millisecond sync. Software triggering suffers scheduling and buffer delay, and a small gap becomes attitude error. Sync also puts both streams on one time axis, easing attitude series and modal work.

Long cables, weak splitters or auto-gain drifting the frame period turn millisecond sync into a paper figure. Check timestamp pairs frame by frame, capture a no-flow segment, and confirm the offset stays stable before the run.

<a id="english-section-7"></a>

## How a time gap becomes an angle error

The axes couple: pitching changes wing edge heights while roll and shift occur. If heads differ by half a beat, reconstructed markers mix instants, and the matrix reads pitch and roll cross-talk plus false wing deflection.

Sync is a premise for solving dimensions, not just timing. Solving separately and interpolating smooths away fine trim, acceptable for steady frames, poor for manoeuvres.

<a id="english-section-8"></a>

## Building the three-axis attitude matrix

| Axis | Markers that carry it | Use |
|---|---|---|
| Pitch | Fore-aft body, upper and lower wing | Angle-of-attack attitude |
| Yaw | Left-right body, left-right tail | Sideslip attitude |
| Roll | Matching left-right wing points | Wing tilt, twist |
| Deflection | Spanwise station markers | Bending deformation |

The matrix comes from marker coordinate change. Stereo disparity locates each marker, rigid-body assumption solves rotation and translation, and pitch, yaw and roll come from rotation. These are true physical angles, ready for aerodynamic data correction; few wing points let roll and twist blur.

<a id="english-section-9"></a>

## Trade-offs in head placement

The top head must clear tunnel lighting and brackets; the side-wall head needs a clean window and unblocked sight. Fields, depth and marker scale must match, or one clear stream and one soft stream drag fusion down.

Framing the whole model in both heads lowers resolution and shrinks far tip markers. Letting the top head watch fuselage and wing, the side wall watch body side and tail, concentrates overlap mid-body but weakens tip roll constraint.

<a id="english-section-10"></a>

## Conditions and common misreads

| Condition | Dual-head focus | Common misread |
|---|---|---|
| Open tunnel | Strobe, both streams in sync | Shadow read as displacement |
| Closed tunnel | Fixed datum, steady frames | Reflection read as marker |
| Large angle of attack | Side wall covers occlusion | Top drop-out filled blindly |
| High speed | Continuous series, wing vibration | Vibration read as drift |

Open, closed, low and high speed use two heads apart. Open sections shake both streams, so strobe and batch sampling run together; closed sections reflect, so window and lighting angles are set early; at high speed, continuous series must separate attitude change from wing deformation.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix attitude axes and occlusion risk

List pitch, yaw and roll steps to solve and mark areas the body may hide.

### 2. Choose top and side-wall positions

Pick clear positions by occlusion zones, keep enough overlap, and check windows, brackets and sight.

### 3. Calibrate and align the datum

Solve both heads on the cross-scale target, align the tunnel datum with the conversion plate.

### 4. Trigger in sync and capture in batches

Set hardware phase-shift triggering, verify both timestamps agree frame by frame, capture several frames per attitude.

### 5. Fuse, solve and check

Pair markers across heads, build the attitude matrix, spot-check occlusion zones for missing frames.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For XTDIC, two heads mean a synchronised rig, not two cameras: top and side-wall views film the marked model, reconstruct coordinates at one instant, and output pitch, yaw, roll and wing deformation. Conditions are tight: enough overlap to see the same markers, fixed mounts, windows and trigger lines, and no attitude that hides all key markers. Heads read surface markers, not balance loads or stress; sync removes timing bias, not refraction or glare; a spot both miss stays blind. For one quasi-static angle or a single displacement, the extra head is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Is a side-wall head needed when occlusion is mild?

It depends on the target. Pitch or bending may need only the top head; roll and lateral shift cannot be had without the second view. Mild occlusion does not mean enough dimensions.

### Does a few milliseconds really matter?

Yes. The matrix needs rigid-body coordinates at one instant; a gap becomes angle bias when the model turns, with cross-talk between axes.

### What if markers do not pair across heads?

Check overlap, calibration coverage and timestamps, then whether some markers appear in one stream only. Never force a pair; label the point missing instead.

<a id="english-section-14"></a>

## Conclusion

Two heads matter less for the extra camera than for solving occlusion, timing and dimension together. The top head takes vertical attitude and deflection, the side-wall head takes lateral shift and roll, hardware triggering lands both in the same millisecond, and fused coordinates yield the attitude matrix. Before ordering, ask whether all three axes are needed and whether occlusion is serious.

<a id="english-section-15"></a>

## References

[Fixed-wing wind tunnel three-axis attitude DIC measurement](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
