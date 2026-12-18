# 风洞里的运动参数怎么测：飞机模型的接触式短板与 DIC 全场解算

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 风洞试验段里，模型在气流下一边转头一边振；接触式仪器既扰动流场又只给单点。这篇讲开放式与封闭式试验段的差别、六类运动参数的定义，以及从标记点到姿态角的解算链路。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [接触式测量在风洞里的三处短板](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [两类试验段与三类风速段](#chinese-section-4)
- [六类运动参数](#chinese-section-5)
- [从标记点到姿态角的解算路径](#chinese-section-6)
- [DIC 的四项能力](#chinese-section-7)
- [数据输出与工程用途](#chinese-section-8)
- [测量成立的前提](#chinese-section-9)
- [边界：读不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

风洞试验是气动性能验证、姿态稳定性分析与气动弹性研究的核心地面手段。模型在气流载荷下会产生姿态偏转、结构振动与微变形，参数抓不准，气动系数修正与设计迭代就站不住。接触式测量有三处硬伤：安装改变模型刚度与流场状态，单点通道只给局部数据，高速瞬态工况响应跟不上。DIC 用高速相机追模型表面的标记点，靠灰度相关匹配算出全场三维位移、转角与变形，无接触、不扰流场，同步覆盖机身、机翼、尾翼与旋翼，适配开放式与封闭式、低速到高超声速多类工况，角度到亚角级、位移到微米级。六类参数里，俯仰、偏航、滚转描述姿态，挥舞、摆振、扭转描述旋翼。

<a id="chinese-section-2"></a>

## 接触式测量在风洞里的三处短板

| 接触式问题 | 具体表现 | 造成的后果 |
|---|---|---|
| 安装扰动 | 传感器与走线改变局部刚度与外形 | 流场与力学状态被改写 |
| 测点稀疏 | 只能布单点或少数局部点 | 机翼、尾翼、旋翼的连续分布拿不到 |
| 响应滞后 | 高速、瞬态工况下跟不上 | 高频振动与瞬时姿态变化被错过 |

三处短板里，最容易被低估的是第一处：模型姿态与载荷对局部外形和刚度敏感，贴一片应变片、引一根线，流场就已不是原来那个流场。第二处体现在空间，机翼展向、尾翼、桨叶的变形各不相同，单点读数拼不出全场。第三处在时间，瞬态工况下姿态变化快，传感器只能给出滞后后的值。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 姿态角解算 | 双目标定与基准轴线识别 | 俯仰、偏航、滚转时程 |
| 旋翼运动 | 高速帧间匹配 | 挥舞、摆振、扭转角 |
| 全场变形 | 模型表面标记点与全场解算 | 机翼、尾翼连续变形 |
| 多工况适配 | 开放式、封闭式与各风速段 | 同一套系统换工况 |
| 高动态捕捉 | 高帧率采集与同步触发 | 高频振动与瞬时姿态 |

配置的关键不在堆参数。标记点要贴在能代表基准轴线与基准平面的位置；双目坐标系与水平面基准先标好，否则角度没有参照；帧率够高，挥舞与扭转的瞬时变化才不会被抹平。三件事里任何一件含糊，后面的角度数字都只是看起来对。

<a id="chinese-section-4"></a>

## 两类试验段与三类风速段

| 维度 | 开放式试验段 | 封闭式试验段 |
|---|---|---|
| 流场边界 | 无封闭壁面，自由射流 | 完全封闭，回流 |
| 阻塞与边界层 | 阻塞效应小、边界层干扰弱 | 存在洞壁与边界层影响 |
| 适用试验 | 低速静态、模型小幅姿态 | 高速与超高速稳态、瞬态 |
| 主要代价 | 易受环境气流干扰 | 流场封闭，腔体条件受限 |

风速按量级分三档：低速段模拟起飞、着陆与低空巡航，看低速气动特性、增升装置与姿态稳定性；跨声速与超声速段覆盖航空飞行器的跨、超声速气动性能；高超声速段面向高超声速航天飞行器，测极端工况下的气动载荷与结构响应。风速段不同，载荷与振动量级不同，对帧率与视场的要求也跟着变，同一套系统要按工况切换采集节奏。

<a id="chinese-section-5"></a>

## 六类运动参数

| 参数 | 定义 | 看什么 |
|---|---|---|
| 俯仰角 | 机体轴线与水平面的夹角，抬头为正 | 纵向姿态变化与升降特性 |
| 偏航角 | 实际航向与基准航向的偏差 | 航向偏移与横向稳定性 |
| 滚转角 | 机体绕机身前后轴线的转角 | 机翼载荷分布与姿态平衡 |
| 挥舞角 | 桨叶绕挥舞铰的上下摆角 | 气动振动与载荷波动 |
| 摆振角 | 叶片在旋转平面内的前后摆角 | 动态阻尼与运行稳定性 |
| 扭转角 | 桨叶截面自身的扭转角 | 有效攻角与气动输出 |

前三类归固定翼，后三类归旋翼。它们共用一套坐标基准，观测量却不同：姿态角反映刚体转动，旋翼三角度是随转速起伏的周期量，对帧率与相位更苛刻。定义上也有讲究：俯仰角以水平面为参照，偏航角是投影后的方位差，滚转角绕机身轴线，正负号必须先在方案里写死。

<a id="chinese-section-6"></a>

## 从标记点到姿态角的解算路径

| 环节 | 做什么 | 输出 |
|---|---|---|
| 坐标系标定 | 双目内外参与水平面基准 | 统一的测量坐标系 |
| 标记点追踪 | 灰度相关匹配帧间对应 | 标记点三维坐标时程 |
| 基准识别 | 机身基准轴线、机翼基准平面 | 姿态角解算输入 |
| 姿态解算 | 坐标变换求三个角度 | 俯仰、偏航、滚转 |
| 旋翼解算 | 高速帧间匹配追桨叶 | 挥舞、摆振、扭转 |

解算顺序不能颠倒：坐标系没统一，角度无从谈起；标记点没跟住，基准轴线就是断的。旋翼部分依赖高速帧间匹配，转速越高，对帧率与曝光的要求越紧。还有一个细节常被忽略：表面特征点在风洞照明下会反光，匹配容易跳点，标记点对比度与照明角度要在吹风前试拍确认。

<a id="chinese-section-7"></a>

## DIC 的四项能力

| 能力 | 含义 | 成立条件 |
|---|---|---|
| 无接触无干扰 | 不装传感器，不改流场 | 光路能进试验段 |
| 全域全场 | 同步取机身、机翼、尾翼、旋翼 | 视场覆盖全部关注区域 |
| 多工况适配 | 开放式、封闭式与各风速段 | 系统与标定可迁移 |
| 高精度高动态 | 亚角级角度、微米级位移 | 标记点与帧率到位 |

四项能力里最容易被打折的是第四项。亚角级与微米级不是参数表上的标签，是标定精度、标记点质量、帧率与曝光一起撑出来的；少一项，数据就只剩下看起来在动。第三项也常被误解为换个镜头就行，实际上开放式试验段的扰动与封闭式试验段的反光对成像要求不同，标定能否复用要在方案阶段定下来。

<a id="chinese-section-8"></a>

## 数据输出与工程用途

| 输出 | 内容 | 用途 |
|---|---|---|
| 姿态角时程 | 俯仰、偏航、滚转连续序列 | 气动系数修正、稳定性评估 |
| 旋翼角度 | 挥舞、摆振、扭转 | 气动弹性、载荷与阻尼分析 |
| 全场位移 | 机翼、尾翼连续变形 | 结构变形与气动外形校核 |
| 工况标签 | 与风速、姿态、时间对齐 | 数据追溯与复核 |

输出的价值在连续、可追溯、可量化。有了连续序列，姿态的微小漂移与瞬态工况下的突变都能读出来；有了工况标签，不同风速、不同姿态的数据才可对比。单点数据的问题恰恰在这里：它只能证明那个点当时是多少，证明不了全场在同一时刻是什么状态。气动团队要的，是把风洞数据与仿真模型对到同一张时间轴上。

<a id="chinese-section-9"></a>

## 测量成立的前提

| 前提 | 说明 | 缺了会怎样 |
|---|---|---|
| 标记点可追踪 | 位置合理、粘贴牢靠、对比清楚 | 数据断档 |
| 双目标定可靠 | 内外参与水平基准准确 | 角度基准偏 |
| 视场覆盖足够 | 关注区域全在视场内 | 旋翼或翼尖被裁掉 |
| 帧率与曝光匹配 | 能冻结高速旋转与颤抖 | 运动模糊，角度失真 |
| 同步与标签 | 图像与工况时间对齐 | 数据不可比 |

五条是串联关系：标记点决定能不能跟住，标定决定基准准不准，视场决定有没有被裁掉，帧率决定快速过程糊不糊，同步决定数据能不能与工况一起用。代价分布也不均：视场放大看得更细，覆盖的模型范围却变小；帧率提高抓得住瞬态，存储与光照压力跟着上来。这些账要在试验设计阶段算清。

<a id="chinese-section-10"></a>

## 边界：读不到的部分

DIC 测的是模型表面位移与转角，内部结构与气动载荷本身读不到，载荷数据还得靠天平或测压设备。相机在强气流与共振下会抖，外参变了角度就偏，抗振与动态定位要单独做。高速旋转部件的成像靠降频与短曝光配合，否则桨叶糊成一片。视场越大，单像素覆盖的实际尺寸越大，微米级位移越难保住。这几条边界说清楚，才不至于把姿态数据用过头。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确定观测目标与工况

明确要读姿态角、旋翼角度还是全场变形，列出风速段与开放式、封闭式工况表。

### 2. 布置标记点

在机身基准轴线、机翼基准平面与关键部件贴标记点，确认对比度与附着牢靠。

### 3. 标定与同步

标定双目内外参与水平面基准，接入触发与工况信号，核对时间轴。

### 4. 吹风采集

按工况顺序采集图像序列，记录风速、姿态与时间戳，实时查看帧率与丢帧。

### 5. 解算与复核

解算姿态角与变形序列，复核基准轴线、剔除异常帧，按工况整理输出。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里承担非接触的全场运动与变形测量：高速相机追踪模型表面标记点，经双目重建解算三维位移、转角与变形，姿态角到亚角级、位移到微米级，一套系统覆盖开放式与封闭式、低速到高超声速多类工况。成立条件有三条：标记点全程可追踪，双目坐标系与水平面基准稳定，视场与帧率够覆盖关注区域和动态过程。

边界同样要写明白：只要模型攻角或单轴角度，现成的编码器、惯导或天平数据更直接，全场配置属于多余；只做稳态气动载荷测量、不关心姿态与变形，DIC 不必要；激波或强振动下标记点保不住、光路进不去试验段，参数表再漂亮也落不了地。

<a id="chinese-section-13"></a>

## 常见问答

### 开放式与封闭式试验段对测量系统的要求差在哪？

开放式要抗环境气流扰动，数据波动大、需重复采样；封闭式流场稳定、精度高，但相机要面对腔体反光与壁面干扰，标定与光路要稳。

### 姿态角为什么非双目不可？

姿态角是三维空间中的转动，单台相机只给平面投影，俯仰、偏航、滚转会混在一起。双目标定出三维坐标系后，三个角才能分开解算。

### 标记点测量与散斑测量可以一起用吗？

可以。标记点负责定基准、解姿态角，散斑取构件表面的连续变形场，两者在同一坐标系下搭配，兼顾角度与全场变形。

<a id="chinese-section-14"></a>

## 结语

风洞测量的难处，是模型在气流中同时转头、振动、变形，接触式手段每加一个传感器就多一分干扰。DIC 用标记点和双目重建，把姿态角、旋翼角度与全场变形放到同一套时间轴上。要不要上这套系统，先问三个问题：测的是角度还是单点载荷，工况是稳态还是瞬态，标记点与光路在试验段里站不站得住。答案清楚了，配置自然能瘦下来。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Motion parameters in wind tunnel tests: where contact instruments fail and how DIC solves them

## Contents

- [Executive answer](#english-section-1)
- [Three weaknesses of contact measurement](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Two test-section types and three speed ranges](#english-section-4)
- [Six motion parameters](#english-section-5)
- [From markers to attitude angles](#english-section-6)
- [Four DIC capabilities](#english-section-7)
- [Data outputs and engineering use](#english-section-8)
- [Premises for a valid measurement](#english-section-9)
- [Boundaries: what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A wind tunnel test is the ground reference for aerodynamic performance, attitude stability and aeroelasticity. Under airflow a model pitches, vibrates and deforms, and weak capture undermines every correction that follows. Contact instruments fail in three ways: mounting changes stiffness and flow, each channel gives one point, and response lags transients. DIC tracks surface markers with high-speed cameras and solves three-dimensional displacement, rotation and deformation without contact, reaching sub-arc-second angles and micrometre displacement. Pitch, yaw and roll describe attitude; flap, lead-lag and torsion describe rotors.

<a id="english-section-2"></a>

## Three weaknesses of contact measurement

| Issue | How it shows | Consequence |
|---|---|---|
| Mounting disturbance | Sensors and cables alter stiffness | Flow state rewritten |
| Sparse points | One point or a few | Continuous fields lost |
| Slow response | Lags behind transients | Vibration jumps missed |

The first weakness is the most underrated: attitude and load are sensitive to local shape, so one gauge and one cable change the flow. The second shows in space, since spanwise wing, tail and blade deformation differ and one point cannot assemble a field. The third sits in time, where contact sensors return a lagged value.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Attitude angles | Stereo calibration | Pitch, yaw, roll histories |
| Rotor motion | Frame matching | Flap, lead-lag, torsion |
| Deformation | Surface markers | Wing and tail fields |
| Multi-condition | Open, closed, several speeds | One system across runs |
| Fast capture | High frame rate, trigger | Vibration and instant attitude |

Configuration is not about stacking specifications. Markers must sit where the reference axis and plane are represented, stereo parameters and the horizontal datum must be calibrated first, and frame rate must be high enough or flap transients are smoothed away. If any of the three is vague, the angles only look right.

<a id="english-section-4"></a>

## Two test-section types and three speed ranges

| Aspect | Open section | Closed section |
|---|---|---|
| Flow boundary | Free jet | Enclosed, return flow |
| Blockage, boundary layer | Weak | Wall and layer effects |
| Suitable tests | Low-speed static | High and hypersonic |
| Main cost | Ambient disturbance | Cavity conditions |

Speed falls into three bands: low speed for take-off, landing and cruise; transonic and supersonic for compressible-flow performance; hypersonic for extreme loads and response. Loads and vibration differ, so frame rate and field of view follow.

<a id="english-section-5"></a>

## Six motion parameters

| Parameter | Definition | What it reveals |
|---|---|---|
| Pitch angle | Body axis against horizontal plane | Attitude and climb |
| Yaw angle | Offset from reference heading | Heading drift, stability |
| Roll angle | Rotation about fore-aft body axis | Wing load, balance |
| Flap angle | Vertical swing about blade hinge | Vibration, load ripple |
| Lead-lag angle | Fore-aft swing in rotation plane | Damping, running stability |
| Torsion angle | Twist of blade section | Angle of attack, output |

The first three belong to fixed wings, the last three to rotors. They share one frame but measure different things: attitude is rigid rotation, rotor angles are periodic and tied to speed. Signs matter too: pitch refers to the horizontal plane, yaw is a projection, roll turns about the body axis, and all are fixed in the test plan.

<a id="english-section-6"></a>

## From markers to attitude angles

| Step | Action | Output |
|---|---|---|
| Calibration | Stereo parameters, horizontal datum | One frame |
| Marker tracking | Grey-level correlation | Coordinate histories |
| Reference recognition | Body axis, wing plane | Angle-solving inputs |
| Attitude solving | Coordinate transform | Pitch, yaw, roll |
| Rotor solving | Frame matching | Flap, lead-lag, torsion |

The order cannot be reversed: without a unified frame there is no angle, and without tracked markers the reference axis breaks. Rotor solving relies on frame matching, so higher speed demands tighter frame rate and exposure.

<a id="english-section-7"></a>

## Four DIC capabilities

| Capability | Meaning | Condition |
|---|---|---|
| Non-contact | No sensors, no flow change | Optical access |
| Full field | Fuselage, wing, tail, rotor | Field covers all regions |
| Multi-condition | Open, closed, all speeds | Calibration transferable |
| Precision and dynamics | Sub-arc-second, micrometre | Markers and frame rate |

The fourth capability is the easiest to discount. Sub-arc-second angles and micrometre displacement are not datasheet labels; calibration, marker quality, frame rate and exposure hold them up together. Drop one and the data only looks like motion.

<a id="english-section-8"></a>

## Data outputs and engineering use

| Output | Content | Use |
|---|---|---|
| Attitude histories | Pitch, yaw, roll series | Coefficient correction |
| Rotor angles | Flap, lead-lag, torsion | Aeroelastic study |
| Displacement | Wing and tail deformation | Structural checks |
| Condition labels | Aligned with speed, time | Traceability |

Value lies in being continuous, traceable and quantitative. A continuous series exposes small drift and sudden transients, and condition labels let runs at different speeds be compared. Single-point data proves one location at one moment; teams need a shared time axis for tunnel data and simulation.

<a id="english-section-9"></a>

## Premises for a valid measurement

| Premise | Explanation | If missing |
|---|---|---|
| Trackable markers | Good position, contrast | Data gaps |
| Stereo calibration | Accurate parameters, datum | Biased reference |
| Field of view | All regions inside | Rotor or tip clipped |
| Frame rate, exposure | Freezes rotation, flutter | Motion blur |
| Sync and labels | Aligned with conditions | Runs not comparable |

The five premises act in series: markers decide tracking, calibration decides the reference, field of view decides coverage, frame rate decides blur, synchronisation decides whether data match conditions.

<a id="english-section-10"></a>

## Boundaries: what cannot be read

DIC reads surface displacement and rotation. Internal structure and aerodynamic load stay outside its reach, and load data comes from a balance or pressure taps. Cameras shake under strong airflow, so damping and dynamic positioning are separate work. Fast rotors need derotation with short exposure, and a larger field weakens micrometre displacement.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the observation goals and conditions

Decide whether attitude, rotor angles or full-field deformation are needed, and list speed bands and section types.

### 2. Place the markers

Apply markers along the body axis, wing reference plane and key parts, checking contrast and adhesion.

### 3. Calibrate and synchronise

Calibrate stereo parameters against the horizontal datum, connect triggers and verify the time axis.

### 4. Run the blow-down

Capture sequences in condition order, logging speed, attitude and timestamps, watching dropped frames.

### 5. Solve and review

Solve attitude and deformation series, verify reference axes, reject bad frames, organise output by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC takes the role of non-contact full-field motion and deformation measurement. High-speed cameras track surface markers, stereo reconstruction yields three-dimensional displacement, rotation and deformation, angles reach a sub-arc-second level and displacement reaches micrometres, and one system spans open and closed sections. Three conditions apply: trackable markers, stable calibration, adequate field of view and frame rate.

Boundaries are plain: if only angle of attack or a single axis is needed, an encoder or balance is more direct and a full-field setup is redundant; if only steady loads matter, DIC is unnecessary; if shock destroys markers or blocks optical access, no specification will land.

<a id="english-section-13"></a>

## Frequently asked questions

### How do open and closed sections differ for the measurement system?

An open section fights ambient disturbance, so frames are noisy and need repeated sampling. A closed section is stable but exposes cameras to cavity reflections.

### Why do attitude angles need stereo vision?

Attitude is three-dimensional rotation; a single camera gives a planar projection where pitch, yaw and roll mix. Only a calibrated stereo frame separates them.

### Can marker measurement and speckle measurement be combined?

Yes. Markers set the reference and solve attitude angles, while speckle captures the continuous deformation field in the same frame.

<a id="english-section-14"></a>

## Conclusion

Wind tunnel measurement is hard because the model turns, vibrates and deforms at once, and every contact sensor adds disturbance. DIC combines markers with stereo reconstruction and puts attitude angles, rotor angles and deformation on one time axis. Before adopting it, ask whether the quantity is an angle or a point load, whether the run is steady or transient, and whether markers survive in the section.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
