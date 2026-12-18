# 六个角度怎么定义：俯仰、偏航、滚转与挥舞、摆振、扭转

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 六个运动参数常被列成一张清单，其实前三个是机体姿态，后三个是旋翼运动。这篇讲清每个角的定义、几何基准与正负号，以及固定翼和旋翼各自关心什么。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两组角，两套参照](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [姿态三角：俯仰、偏航、滚转](#chinese-section-4)
- [旋翼三角：挥舞、摆振、扭转](#chinese-section-5)
- [几何基准：水平面、轴线与平面](#chinese-section-6)
- [正负号怎么约定才不打架](#chinese-section-7)
- [固定翼与旋翼各关心什么](#chinese-section-8)
- [共用条件与不同侧重](#chinese-section-9)
- [边界：定义清楚也测不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

六个运动参数分两组。姿态三角里，俯仰角是机体轴线（机头方向）与水平面的夹角，抬头为正，看纵向姿态与升降特性；偏航角是实际航向与基准航向的偏差夹角，看航向偏移与横向稳定性；滚转角是绕机身前后轴线的旋转角，看机翼载荷分布与姿态平衡。旋翼三角里，挥舞角是叶片绕挥舞铰的上下摆角，看气动振动与载荷波动；摆振角是叶片在旋转平面内的前后摆角，看动态阻尼与运行稳定性；扭转角是桨叶截面的自身扭转角，决定有效攻角与气动输出。DIC 用标记点、高速相机与灰度相关匹配把它们放进同一套坐标，角度到亚角级、位移到微米级。

<a id="chinese-section-2"></a>

## 两组角，两套参照

六个角放在一起讲，容易让人以为出自同一套坐标；其实前三个是刚体姿态，后三个是旋翼运动。

姿态三角定义在机体与水平面、基准航向之间，靠机身基准轴线与机翼基准平面识别，变化跟着模型整体走。旋翼三角定义在桨叶与旋转平面之间，随转速周期起伏，靠高速帧间匹配追踪。两组可共用一套双目坐标系，但零位与参照物不同，混用会把基准误差带进另一组。

| 组别 | 描述对象 | 主要基准 | 变化特点 |
|---|---|---|---|
| 姿态三角 | 机体整体转动 | 水平面、基准航向、机身轴线 | 跟随模型整体 |
| 旋翼三角 | 桨叶相对旋转平面 | 挥舞铰、旋转平面、桨叶截面 | 随转速周期起伏 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

把六类参数列成表，配置上的共性与差异就出来了。

| 需求 | 对应配置 | 结果 |
|---|---|---|
| 姿态三角 | 双目标定、水平面基准 | 俯仰、偏航、滚转时程 |
| 旋翼三角 | 高速帧间匹配 | 挥舞、摆振、扭转 |
| 基准识别 | 机身基准轴线、机翼基准平面 | 零位与方向 |
| 多工况 | 适配开口、闭口与各风速段 | 同套系统换段 |
| 精度 | 亚角级角度、微米级位移 | 小角度与微变形可读 |

配置不必给六个角各配一套。一次双目标定、一套坐标、一批标记点就能覆盖两组；差别在旋翼部分对帧率与曝光更苛刻，姿态部分对基准与零位更敏感。基准标记点贴错位置，六个角会一起偏，而且偏得整齐，不容易从曲线里看出来。

<a id="chinese-section-4"></a>

## 姿态三角：俯仰、偏航、滚转

姿态三角描述整架模型怎么转，三个角各有参照。

俯仰角取机体轴线（机头方向）与水平面的夹角，抬头为正，对应纵向姿态变化与升降特性；偏航角取实际航向与基准航向的偏差，对应航向偏移与横向稳定性；滚转角取绕机身前后轴线的旋转，对应机翼载荷分布与姿态平衡。三者都用机身基准轴线，但一个对水平面、一个对基准航向、一个绕自身轴线，缺了哪条基准，那个角就没有零位。

| 角度 | 定义 | 看什么 |
|---|---|---|
| 俯仰角 | 机体轴线与水平面夹角，抬头为正 | 纵向姿态、升降特性 |
| 偏航角 | 实际航向与基准航向的偏差 | 航向偏移、横向稳定性 |
| 滚转角 | 绕机身前后轴线的旋转 | 机翼载荷分布、姿态平衡 |

<a id="chinese-section-5"></a>

## 旋翼三角：挥舞、摆振、扭转

旋翼三角描述桨叶相对旋转平面怎么动，量级小、频率高。

挥舞角是叶片绕挥舞铰的上下摆动，判断气动振动与载荷波动；摆振角是叶片在旋转平面内的前后摆动，反映动态阻尼与运行稳定性；扭转角是桨叶截面的自身扭转，决定有效攻角与气动输出。三个角都贴在桨叶上，根部与叶尖的摆动并不一致，单点读数只代表一处；要看完整分布，视场得覆盖整副旋翼，靠高速帧间匹配逐帧对位。

| 角度 | 定义 | 看什么 |
|---|---|---|
| 挥舞角 | 叶片绕挥舞铰上下摆动 | 气动振动、载荷波动 |
| 摆振角 | 叶片在旋转平面内前后摆动 | 动态阻尼、运行稳定性 |
| 扭转角 | 桨叶截面自身扭转 | 有效攻角、气动输出 |

<a id="chinese-section-6"></a>

## 几何基准：水平面、轴线与平面

六个角都靠基准立住，基准先于角度。

水平面基准给俯仰角零位，来自双目坐标系与水平面的标定；基准航向是偏航角的比较对象，由试验方案给定；机身基准轴线标出机头方向；机翼基准平面是滚转与机翼姿态的参照；旋翼一侧，旋转平面与桨叶截面是挥舞、摆振、扭转的参照。基准靠标记点被识别，标定与识别是一件事的两头。

| 基准 | 服务对象 | 如何建立 |
|---|---|---|
| 水平面基准 | 俯仰角零位 | 标定双目坐标系与水平面 |
| 基准航向 | 偏航角比较 | 试验方案给定 |
| 机身基准轴线 | 俯仰、偏航指向 | 机身标记点识别 |
| 机翼基准平面 | 滚转、机翼姿态 | 机翼标记点识别 |

<a id="chinese-section-7"></a>

## 正负号怎么约定才不打架

正负号不改变测量精度，却决定数据能不能直接用。

俯仰角的约定最明确：抬头为正。其余角的零位与正方向在方案里写死：偏航以基准航向为零、按给定方向取正；滚转以机翼基准平面为参照；旋翼三个角以旋转平面与桨叶基准截面为零位、按方案给定方向取正。同一试验的不同工况必须同一约定，报告随数据附说明。某个角整体反号，常见原因是基准方向取反或标记点序号对错。

| 约定项 | 做法 | 不做会怎样 |
|---|---|---|
| 俯仰正方向 | 抬头为正 | 与升降特性对不上 |
| 偏航零位 | 取基准航向 | 航向偏差符号相反 |
| 滚转零位 | 取机翼基准平面 | 左右滚转混判 |
| 旋翼零位 | 取旋转平面 | 挥舞、摆振方向混 |

<a id="chinese-section-8"></a>

## 固定翼与旋翼各关心什么

同一套系统测六个角，固定翼和旋翼关心的重点并不相同。

固定翼盯姿态三角：俯仰看纵向姿态与升降特性，偏航看航向偏移与横向稳定性，滚转看机翼载荷分布与姿态平衡；姿态变化较缓，瞬态工况才显出对帧率的要求。旋翼盯旋翼三角：挥舞看气动振动与载荷波动，摆振看动态阻尼与运行稳定性，扭转看有效攻角与气动输出；观测面是桨叶从根到尖，量小、周期短，对帧率与视场都更苛刻。两者共用一次标定、一套坐标与一批标记点，输出落在同一条时间轴上。

| 对象 | 主要关心 | 观测部位 | 工况特点 |
|---|---|---|---|
| 固定翼 | 俯仰、偏航、滚转 | 机身、机翼、尾翼 | 变化缓，瞬态看帧率 |
| 旋翼 | 挥舞、摆振、扭转 | 桨叶根到尖 | 量小、周期短 |
| 共性 | 坐标与基准统一 | 全部关注面 | 同套系统换工况 |

<a id="chinese-section-9"></a>

## 共用条件与不同侧重

六个角的条件要求可以分两组看。

姿态三角的基础是双目坐标系、水平面基准与机身基准轴线，精度落在亚角级，主要误差来自基准偏与反光跳点；旋翼三角还要加高帧率、足够曝光与整副旋翼的视场，主要误差来自帧间错配与运动模糊。共用的是灰度相关匹配与标记点，差的是采集节奏。

<a id="chinese-section-10"></a>

## 边界：定义清楚也测不到的部分

定义清楚不等于都测得到。

气动载荷与内部结构应力读不到，仍靠天平与测压；标记点被遮挡、反光跳点或贴不住时，对应角度会断档；强气流与设备共振让相机抖动，外参会漂，抗振与动态定位要另做；视场放大能保微米级位移，却可能裁掉桨尖；帧率提高能追高频，却压缩单帧曝光。哪些角非测不可、哪些可以后算，方案阶段就要分清。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定基准与零位

列出水平面、基准航向、机身基准轴线、机翼基准平面与桨叶截面，并在方案里约定正负号。

### 2. 布设标记点

在机身基准轴线、机翼基准平面与桨叶截面贴标记点，兼顾对比度、附着牢靠与遮挡风险。

### 3. 标定与同步

标定双目内外参与水平面基准，接入外部触发与风速信号，核对时间轴。

### 4. 分段采集

按开口或闭口、各风速段顺序采集，对姿态三角与旋翼三角分别确认帧率与曝光。

### 5. 解算与符号复核

解算六个角，核对零位与正负号，剔除跳点与模糊帧，按工况输出并附约定说明。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

六个角里真正要测的只有几个，先做这道取舍，再谈 XTDIC 的配置。三维全场应变测量系统用双目重建与灰度相关匹配输出三维位移、转角与变形：姿态三角靠水平面基准、基准航向与机身基准轴线分开解算，旋翼三角靠高速帧间匹配逐帧追踪桨叶，角度到亚角级、位移到微米级，一套系统适配两类试验段与各风速段。成立条件有三条：基准可识别，标记点可追踪，视场与帧率覆盖关注部位与动态过程。

不适用这条链路的边界也要写清：只要俯仰单角、变化缓慢，现有编码器或单点传感器已够用，六个角的全场配置属于多余；模型没有旋翼、只测固定翼姿态，按旋翼工况配高帧率就不必要；基准贴不住、桨叶反光压不住、视场放不下整副旋翼时，先改方案，别指望算法补。

<a id="chinese-section-13"></a>

## 常见问答

### 六个角能共用一套坐标定义吗？

可以共用双目坐标系，不能共用同一组零位。姿态三角对水平面、基准航向与机身轴线，旋翼三角对旋转平面与桨叶截面；坐标统一让数据对齐，零位分开才有意义。

### 挥舞角和摆振角怎么区分？

看摆动方向：挥舞是绕挥舞铰的上下摆动，对应气动振动与载荷波动；摆振是在旋转平面内的前后摆动，对应动态阻尼与运行稳定性。两者都随转速周期变化，靠帧间匹配在同一序列里分开解算。

### 扭转角为什么最容易被漏掉？

扭转是桨叶截面自身的转角，量级小、沿弦向分布，单点读数很难代表整片桨叶；要拿到有效攻角与气动输出所需的信息，标记点得覆盖截面，视场与分辨率也要跟得上。

<a id="chinese-section-14"></a>

## 结语

六个角，两组参照：姿态三角向水平面与基准航向看，旋翼三角向旋转平面与桨叶截面看。定义与基准写在前面，正负号定在方案里，测量才有可比性；DIC 把标记点、双目坐标与逐帧匹配串成一条链，亚角级与微米级是这条链跑通后的结果。六个角全测还是只测需要的，取决于试验要回答什么问题。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Six angles defined: pitch, yaw, roll and flap, lead-lag, torsion

## Contents

- [Executive answer](#english-section-1)
- [Two groups, two references](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Attitude trio: pitch, yaw, roll](#english-section-4)
- [Rotor trio: flap, lead-lag, torsion](#english-section-5)
- [References: level plane, axis, plane](#english-section-6)
- [Fixing sign conventions](#english-section-7)
- [What fixed wings and rotors care about](#english-section-8)
- [Shared conditions, different emphasis](#english-section-9)
- [Boundaries: defined but not measured](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Six parameters come in two groups. The attitude trio: pitch, body axis against the level plane, nose up positive, for longitudinal attitude and climb; yaw, actual heading against reference heading, for drift and lateral stability; roll, rotation about the fore-aft axis, for wing load and balance. The rotor trio: flap, lead-lag and torsion, for vibration, damping and blade output. DIC resolves all six with markers, high-speed cameras and grey-level correlation.

<a id="english-section-2"></a>

## Two groups, two references

Spoken together, the six angles seem one frame; actually the first three are rigid-body attitude and the last three rotor motion. The attitude trio lives between body and level plane or heading, recognised from the body axis and wing plane. The rotor trio lives between blade and rotation plane, periodic with speed and tracked by frame matching. They share a stereo frame, but zeros differ.

| Group | Object | Reference |
|---|---|---|
| Attitude trio | Whole-body rotation | Level plane, heading, body axis |
| Rotor trio | Blade vs rotation plane | Hinge, plane, section |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Laid out together, shared and different needs separate.

| Need | Configuration | Result |
|---|---|---|
| Attitude trio | Stereo calibration, level datum | Three attitude histories |
| Rotor trio | High-speed frame matching | Flap, lead-lag, torsion |
| Multi-condition | Open, closed, all speeds | One system across runs |
| Accuracy | Sub-arc-second, micrometre | Small angles readable |

One calibration, one frame and one marker set cover both groups; the rotor part is stricter on rate and exposure, the attitude part on reference and zero. A marker pair placed wrongly shifts all six together, neatly enough to pass unnoticed.

<a id="english-section-4"></a>

## Attitude trio: pitch, yaw, roll

The attitude trio describes how the whole model turns.

Pitch takes the body axis against the level plane, nose up positive, for longitudinal attitude and climb. Yaw compares actual and reference heading for drift and lateral stability. Roll turns the body about its fore-aft axis for wing load and balance. Each has its own zero; lose a reference and the angle goes blind.

| Angle | Definition | What it shows |
|---|---|---|
| Pitch | Body axis against level, nose up | Longitudinal attitude, climb |
| Yaw | Heading against reference | Drift, lateral stability |
| Roll | Rotation about fore-aft axis | Wing load, balance |

<a id="english-section-5"></a>

## Rotor trio: flap, lead-lag, torsion

The rotor trio describes blade motion against the rotation plane, small and fast.

Flap swings vertically about the hinge for vibration and load ripple. Lead-lag swings fore and aft for damping and running stability. Torsion is section twist and sets effective angle of attack and output. Root and tip move differently, so the view must hold the rotor and frame matching must follow a blade.

| Angle | Definition | What it shows |
|---|---|---|
| Flap | Vertical swing about hinge | Vibration, load ripple |
| Lead-lag | Fore-aft swing in plane | Damping, running stability |
| Torsion | Twist of blade section | Angle of attack, output |

<a id="english-section-6"></a>

## References: level plane, axis, plane

References come before angles.

The level plane gives pitch its zero through stereo calibration against the horizontal; the body axis marks the nose for pitch and yaw; the wing plane serves roll; the rotation plane and blade section serve the rotor trio; reference heading, set by the plan, is what yaw compares with. References are recognised from markers placed for them.

| Reference | Serves | How it is set |
|---|---|---|
| Level plane | Pitch zero | Stereo calibration to level |
| Body axis | Pitch, yaw | Body markers |
| Wing plane | Roll | Wing markers |
| Rotation plane | Rotor trio | Blade markers |

<a id="english-section-7"></a>

## Fixing sign conventions

Signs do not change accuracy, yet they decide whether data can be used directly. Pitch is settled: nose up positive. The rest are fixed in the plan: yaw zeroed at reference heading, roll against the wing plane, rotor angles at the rotation plane and blade section. One campaign keeps one convention, reported with the data.

| Item | Convention | If skipped |
|---|---|---|
| Pitch | Nose up positive | Climb trend mismatched |
| Yaw | Zero at reference heading | Sign reversed |
| Roll, rotor | Wing plane, rotation plane | Directions mixed |

<a id="english-section-8"></a>

## What fixed wings and rotors care about

A fixed wing watches the attitude trio: pitch for attitude and climb, yaw for drift and lateral stability, roll for wing load and balance, observed on body, wing and tail. A rotor watches the rotor trio: flap for vibration, lead-lag for damping, torsion for angle of attack and output, observed from root to tip, where amplitudes are small and periods short. Both share one calibration, frame and marker set.

| Object | Main interest | Observation |
|---|---|---|
| Fixed wing | Pitch, yaw, roll | Body, wing, tail |
| Rotor | Flap, lead-lag, torsion | Root to tip |

<a id="english-section-9"></a>

## Shared conditions, different emphasis

Requirements split by group. The attitude trio rests on the stereo frame, level datum and body axis; its main errors are reference bias and glare jumps. The rotor trio adds high frame rate, enough exposure and a view of the whole rotor; its main errors are frame mismatch and motion blur. Correlation and markers are shared.

<a id="english-section-10"></a>

## Boundaries: defined but not measured

Clear definitions do not put every angle within reach. Aerodynamic load and internal stress still need a balance and pressure taps. Hidden markers or glare jumps break the matching angle. Airflow and rig resonance shake the cameras, so damping is separate work. A wider view keeps micrometres but may clip blade tips; a higher rate cuts exposure.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix references and zeros

List what each angle refers to, and set signs in the plan.

### 2. Place markers

Put markers on the body axis, wing plane and blade sections, balancing contrast, adhesion and occlusion.

### 3. Calibrate, connect sync

Calibrate stereo parameters against the level datum, connect triggers, check the time axis.

### 4. Capture by condition

Run open or closed sections and speed bands in order, confirming rate and exposure.

### 5. Solve and check signs

Solve six angles, verify zeros and signs, reject jumps and blurred frames, report with conventions.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Whether all six angles are needed is XTDIC's first question here. The system outputs displacement, rotation and deformation through stereo reconstruction and grey-level correlation: the attitude trio against the level datum, heading and body axis, the rotor trio by high-speed frame matching, angles to a sub-arc-second level and displacement to micrometres. Three conditions apply: recognisable references, trackable markers, and a view and rate that cover the parts of interest.

If only slowly varying pitch is needed, an encoder or point sensor suffices and a six-angle setup is surplus; without a rotor, rotor-grade frame rate is unnecessary; where markers fail or the view cannot hold the rotor, revise the plan.

<a id="english-section-13"></a>

## Frequently asked questions

### Can six angles share one definition?

They share one stereo frame, not one set of zeros: the attitude trio refers to level plane, heading and body axis, the rotor trio to rotation plane and blade section. A common frame aligns data; separate zeros give meaning.

### Flap and lead-lag: how to tell them apart?

By direction: flap swings vertically about the hinge for vibration and load ripple; lead-lag swings fore and aft for damping and stability. Both vary with speed and are separated by frame matching.

### Why is torsion easiest to miss?

Torsion is section twist, small and spread along the chord, so one reading poorly represents a blade. Recovering angle of attack and output needs section-wide markers.

<a id="english-section-14"></a>

## Conclusion

Six angles, two sets of references: the attitude trio looks to the level plane and heading, the rotor trio to the rotation plane and blade section. References come first, signs are fixed in the plan, and only then is data comparable. DIC strings markers, stereo coordinates and frame matching into one chain; sub-arc-second angles and micrometres are what it returns.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
