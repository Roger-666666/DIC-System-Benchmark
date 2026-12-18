# 从标记点到姿态角：双目标定、基准轴线与帧间匹配的解算链路

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 标记点贴上去只是开始，真正决定角度准不准的是后面四道环节：标定、追踪、认基准、解算。这篇顺着链子走一遍，顺带说清反光跳点为什么最容易断链。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [一条链路，四个环节](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [第一环：双目坐标系与水平面基准](#chinese-section-4)
- [第二环：标记点追踪与灰度相关匹配](#chinese-section-5)
- [第三环：机身基准轴线与机翼基准平面](#chinese-section-6)
- [第四环：姿态三角的求解](#chinese-section-7)
- [并行支路：旋翼帧间匹配](#chinese-section-8)
- [反光跳点：链路里最常见的断点](#chinese-section-9)
- [链路校验与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

从标记点到姿态角，中间隔着一条四环链路。第一环是标定：双目视觉坐标系与水平面基准要准，否则后面的角度都没有参照。第二环是追踪：高速相机连续采集，灰度相关匹配逐帧算出标记点的三维位移与转角。第三环是识别：从标记点位置里认出机身基准轴线与机翼基准平面的实时空间位置。第四环是解算：由基准关系求出动态俯仰、偏航、滚转；旋翼模型则走高速帧间匹配支路，追踪桨叶求挥舞、摆振、扭转。任何一环发虚，最后的角度都只是看着像。

<a id="chinese-section-2"></a>

## 一条链路，四个环节

链路有顺序，顺序错了，后面补不回来。

标定给出测量坐标系与水平面基准；追踪把标记点变成逐帧的三维坐标；识别从这些坐标里提取基准轴线与基准平面；解算再把基准的空间关系翻译成角度。前一环的输出是后一环的输入，环环相扣；旋翼支路从追踪环节分出去，用帧间匹配追桨叶，再单独解出挥舞、摆振、扭转。

| 环节 | 输入 | 输出 |
|---|---|---|
| 标定 | 双目图像、水平面基准 | 统一坐标系 |
| 追踪 | 连续图像序列 | 标记点三维坐标 |
| 识别 | 标记点坐标 | 基准轴线、基准平面 |
| 解算 | 基准空间关系 | 俯仰、偏航、滚转 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

把链路摊开，配置该配什么就不含糊了。

| 需求 | 对应配置 | 结果 |
|---|---|---|
| 坐标系 | 双目标定、水平面基准 | 角度有统一参照 |
| 表面特征 | 标记点、灰度相关匹配 | 逐帧三维位移与转角 |
| 姿态三角 | 基准轴线与基准平面识别 | 俯仰、偏航、滚转 |
| 旋翼三角 | 高速帧间匹配 | 挥舞、摆振、扭转 |
| 稳健性 | 抗反光布置、跳点剔除 | 序列连续 |

配置的重心不在相机数量，而在链路每一环都有可校验的中间结果。标定残差、标记点匹配质量、基准识别结果、角度序列，其中任一项异常都要能回查。只有最终角度、没有中间量，出了问题只能整段重测。

<a id="chinese-section-4"></a>

## 第一环：双目坐标系与水平面基准

第一环决定所有角度的参照系。

双目视觉坐标系由两台相机的内外参与图像对应关系解出，把像素坐标变成空间坐标；水平面基准再把坐标系摆正，让机体轴线与水平面的夹角有零位可依。标定不是一次性仪式：视场换了、相机被碰了、试验段换了，坐标系就可能变，需要重新标定或至少复核。开口与闭口试验段的环境不同，前者防环境气流扰动，后者防腔体反光，标定时的成像条件要接近吹风时。

| 标定对象 | 作用 | 何时复核 |
|---|---|---|
| 双目内外参 | 像素到空间坐标 | 相机位置变化后 |
| 水平面基准 | 俯仰角零位 | 坐标系变化后 |
| 成像条件 | 匹配稳定性 | 换试验段或照明后 |

<a id="chinese-section-5"></a>

## 第二环：标记点追踪与灰度相关匹配

第二环把图像变成坐标。

高速相机连续采集表面标记点的图像序列，灰度相关匹配在相邻帧之间找同名点，再由双目重建出三维坐标，逐帧累积成位移与转角时程。这一环的质量取决于三件事：标记点在视场内、对比度够、帧与帧之间位移不超出匹配能锁定的范围。转速高、振动大时，帧间位移变大，匹配容易跟错；曝光过长会拖影，过短又压暗标记点，短曝光与补光的平衡要在吹风前试出来。

| 条件 | 满足时 | 不满足时 |
|---|---|---|
| 标记点在视场内 | 每帧都能匹配 | 序列断档 |
| 对比度足够 | 同名点稳定 | 跳点增多 |
| 帧间位移可控 | 匹配锁定 | 跟错目标 |

<a id="chinese-section-6"></a>

## 第三环：机身基准轴线与机翼基准平面

第三环从一堆点里认出几条线和一个面。

机身基准轴线由沿机身布置的标记点连成，机头方向由它给出；机翼基准平面由机翼上一组标记点确定，滚转以它为参照。识别不是每帧重新猜：标记点在机身上的位置固定，第一帧确定对应关系，后续帧跟踪同一组标记点，再按对应关系还原轴线与平面。标记点若不在基准上，识别结果再稳也只是另一条线、另一个面。

| 识别对象 | 靠什么标记点 | 用于 |
|---|---|---|
| 机身基准轴线 | 沿机身布置的点 | 机头方向、俯仰与偏航 |
| 机翼基准平面 | 机翼上的点组 | 滚转、机翼姿态 |

<a id="chinese-section-7"></a>

## 第四环：姿态三角的求解

第四环把基准的空间关系翻译成角。

机体轴线与水平面的夹角给出俯仰角，抬头为正；实际航向相对基准航向的偏转给出偏航角；机体绕机身前后轴线的旋转给出滚转角。三者来自同一帧的基准识别结果，同一时刻的三个角天然对齐；若分别来自不同时刻或不同来源，瞬态工况下就会对不上。输出是连续时程，不是单帧数字；配上风速与工况标签，才能与仿真对照。

| 输出 | 来源 | 用途 |
|---|---|---|
| 俯仰角 | 机体轴线与水平面 | 纵向姿态、升降特性 |
| 偏航角 | 航向与基准航向 | 航向偏移、横向稳定性 |
| 滚转角 | 绕机身轴线的旋转 | 机翼载荷、姿态平衡 |

<a id="chinese-section-8"></a>

## 并行支路：旋翼帧间匹配

旋翼走的是从追踪分出去的支路。

桨叶在高速旋转，帧与帧之间的转角大，靠高速帧间匹配在连续帧里追踪桨叶标记点，还原桨叶相对旋转平面的运动，解出挥舞角、摆振角与扭转角。挥舞是绕挥舞铰的上下摆动，对应气动振动与载荷波动；摆振是旋转平面内的前后摆动，对应动态阻尼与运行稳定性；扭转是桨叶截面的自身扭转，决定有效攻角与气动输出。支路对帧率、曝光与视场的要求都比姿态三角高，也更怕帧间错配。

| 角度 | 帧间追踪什么 | 对应问题 |
|---|---|---|
| 挥舞角 | 桨叶上下位移 | 气动振动、载荷波动 |
| 摆振角 | 旋转平面内前后位移 | 动态阻尼、运行稳定性 |
| 扭转角 | 截面相对转角 | 有效攻角、气动输出 |

<a id="chinese-section-9"></a>

## 反光跳点：链路里最常见的断点

整条链子最常断在反光跳点上。

模型表面、胶层或标记点在试验段照明下会反光，局部亮斑让灰度相关匹配把不是同一个点认成同名点，三维坐标瞬间跳一下，基准轴线跟着抖，角度时程上就是一个毛刺。它和真实的高频振动很像，区别在跳点往往单帧出现、彼此不连贯，而振动连续成串。处置分两头：事先控制，用哑光标记点、调整照明角度、避开正反射方向；事后剔除，用邻域一致性或序列连续性把孤立跳点剪掉，再插值补回。

| 表现 | 成因 | 处置 |
|---|---|---|
| 单帧孤立毛刺 | 反光亮斑被误匹配 | 按邻域一致性剔除 |
| 连续性抖动 | 真实振动 | 保留，不做平滑 |

<a id="chinese-section-10"></a>

## 链路校验与边界

链路要能被校验，也要承认边界。

标定后看残差，追踪后看匹配率，识别后看基准是否落在标记点上，解算后看三个角是否同一时刻。这套链路读的是表面标记点的位置与转角，内部结构与载荷读不到；强气流与设备共振会让相机抖动、外参漂移，抗振与动态定位要单独做；标记点被遮挡或反光压不住时，再好的解算也补不回真实值。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认测量对象与链路范围

明确要测姿态三角还是旋翼三角，据此确定标定哪些基准、追踪哪些部位的标记点。

### 2. 布点与照明试拍

在机身基准线、机翼基准面与桨叶截面布点，调整照明角度后试拍，检查反光、对比度与遮挡。

### 3. 标定与复核

标定双目内外参与水平面基准，换段或移动相机后重新复核，记录标定残差与时间戳。

### 4. 采集与工况标注

按工况采集连续图像，同步记录风速与触发信号，实时查看丢帧与匹配质量。

### 5. 解算与跳点处理

逐帧解算基准与角度，剔除孤立跳点，保留真实高频成分，按工况输出时程与约定说明。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

链路跑通之后，设备的位置才说得清——XTDIC 在这里承担的是从标记点到姿态角的全过程解算。三维全场应变测量系统以双目视觉与灰度相关匹配为基础：标定双目坐标系与水平面基准，连续采集表面标记点，识别机身基准轴线与机翼基准平面并解算俯仰、偏航、滚转；对旋翼模型用高速帧间匹配追踪桨叶，求挥舞、摆振、扭转；角度到亚角级、位移到微米级，适配两类试验段与各风速段。成立条件有三条：标定与基准稳，标记点可追踪，帧率、曝光与视场覆盖关注部位。

这条链路有边界：哪些情况不必跑它？若模型只要一个稳态角、或已有编码器与天平给出姿态与载荷，全套链路属于配置过剩，不必要也不划算；标记点反光压不住、视场放不下桨叶、相机在共振里稳不住的工况，先把试验条件改好，再谈配置。

<a id="chinese-section-13"></a>

## 常见问答

### 标定做好了，为什么角度还会偏？

常见原因是基准识别与标定的参照不一致：标定时用水平面，识别时基准轴线取错点组；或试验段换了、相机被碰了却没复核。标定与识别共用一套标记点与坐标系，任何一头变动都要一起复核。

### 反光跳点能不能全部靠算法美化掉？

不能。剔除只能去掉孤立、不符合邻域一致性的点；真实高频振动与跳点外形相似，过度平滑会把振动一起抹掉。先控制反光，再用一致性规则剔除剩余跳点。

### 旋翼支路为什么不能沿用姿态三角的采集节奏？

桨叶在高速旋转，帧间转角大、变化快，挥舞、摆振与扭转都以周期量出现。姿态三角的帧率与曝光够读模型姿态，却可能追不上桨叶，帧间匹配一错，三个旋翼角一起失真。

<a id="chinese-section-14"></a>

## 结语

从标记点到姿态角，中间是标定、追踪、识别、解算四道环节，旋翼另有一条帧间匹配支路。每一环都有输入、输出与可校验的中间量，链子才站得住；反光跳点是这条链上最常见的断点，靠布光与一致性规则两头压。要不要上这条链，先看试验是否真的需要同一时刻的多部位角度：需要，链子值得跑通；只差一个点、一个稳态角，换一种更直接的测法更划算。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# From markers to attitude angles: calibration, reference axes and frame matching

## Contents

- [Executive answer](#english-section-1)
- [One chain, four links](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Link one: stereo frame and level datum](#english-section-4)
- [Link two: marker tracking by correlation](#english-section-5)
- [Link three: body axis and wing plane](#english-section-6)
- [Link four: solving the attitude trio](#english-section-7)
- [Parallel branch: rotor frame matching](#english-section-8)
- [Glare jumps: the common break](#english-section-9)
- [Chain checks and boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

From markers to angles runs a chain of four links. Calibration settles the stereo frame and level datum, without which no angle has a reference. Tracking turns images into marker coordinates through grey-level correlation. Recognition extracts the body axis and wing plane; solving turns their relation into pitch, yaw and roll, while rotors branch into frame matching for flap, lead-lag and torsion.

<a id="english-section-2"></a>

## One chain, four links

The chain has an order that cannot be patched later.

Calibration gives one frame and level datum; tracking turns markers into coordinates; recognition pulls the axis and plane out of them; solving converts spatial geometry into angles.

| Link | Input | Output |
|---|---|---|
| Calibration | Stereo images, datum | One frame |
| Tracking | Image sequence | Marker coordinates |
| Recognition | Marker coordinates | Axis, plane |
| Solving | Reference geometry | Pitch, yaw, roll |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Laid out by link, configuration choices become clear.

| Need | Configuration | Result |
|---|---|---|
| Frame | Stereo calibration, datum | Shared reference |
| Surface features | Markers, correlation | Displacement per frame |
| Attitude trio | Axis, plane recognition | Pitch, yaw, roll |
| Rotor trio | Frame matching | Flap, lead-lag, torsion |

Configuration weighs not camera count but whether every link leaves a checkable intermediate: calibration residual, match quality, reference recognition, angle series. Without intermediates a fault forces a full rerun.

<a id="english-section-4"></a>

## Link one: stereo frame and level datum

Link one fixes the reference for every angle.

The stereo frame comes from two cameras' parameters and image correspondences; the level datum then rights it so the body axis against the horizontal has a zero. Calibration is no one-off: change the view, bump a camera or switch sections and the frame may shift, so recalibrate or recheck. Imaging conditions should match the run.

| Object | Role | Recheck when |
|---|---|---|
| Stereo parameters | Pixels to space | Camera moved |
| Level datum | Pitch zero | Frame changed |

<a id="english-section-5"></a>

## Link two: marker tracking by correlation

Link two turns images into coordinates.

Cameras capture marker images in sequence, correlation finds the same point between frames, and reconstruction gives coordinates over time. Quality rests on markers inside the view, enough contrast, and frame shift inside the matching range. High speed enlarges the shift and invites wrong matches; exposure must be balanced before the blow.

| Condition | Met | Missed |
|---|---|---|
| Markers in view | Matched each frame | Series breaks |
| Enough contrast | Stable correspondence | More jumps |
| Shift within range | Match locked | Wrong target tracked |

<a id="english-section-6"></a>

## Link three: body axis and wing plane

Link three identifies a line and a plane from a cloud of points.

The body axis is drawn through markers along the body for the nose direction; the wing plane is set by markers on the wing for roll and wing attitude. Recognition is not guessed each frame: positions are fixed, correspondence is set once, later frames track the same points and rebuild axis and plane.

| Target | Markers | Used for |
|---|---|---|
| Body axis | Along the body | Nose, pitch and yaw |
| Wing plane | Group on wing | Roll, wing attitude |

<a id="english-section-7"></a>

## Link four: solving the attitude trio

Link four turns spatial relations into angles.

The body axis against the level plane gives pitch, nose up positive; actual heading against reference heading gives yaw; rotation about the fore-aft body axis gives roll. All three come from one frame's recognition, so they align in time; drawn from different instants, they disagree in transients. Output is a continuous history with speed and condition labels.

| Output | Source | Use |
|---|---|---|
| Pitch | Body axis against level | Longitudinal attitude, climb |
| Yaw | Heading against reference | Drift, lateral stability |
| Roll | Rotation about body axis | Wing load, balance |

<a id="english-section-8"></a>

## Parallel branch: rotor frame matching

Rotors take the branch that leaves tracking.

Blades spin fast and turn far between frames, so frame matching follows blade markers across consecutive frames and recovers motion against the rotation plane: flap, lead-lag and torsion. This branch demands more rate, exposure and view.

| Angle | Tracked | Question |
|---|---|---|
| Flap | Vertical blade motion | Vibration, load ripple |
| Lead-lag | Fore-aft in rotation plane | Damping, stability |
| Torsion | Section rotation | Angle of attack, output |

<a id="english-section-9"></a>

## Glare jumps: the common break

Glare jumps are where the chain most often breaks.

Model surfaces, adhesive or markers reflect light in the section, and a bright patch makes correlation take one point for another; coordinates jump for a frame, the reference axis shakes and the angle history shows a spike. It resembles fast vibration, except jumps are isolated while vibration runs in coherent strings. Handle both ends: matte markers, adjusted lighting and no specular direction; then reject isolated jumps by neighbourhood consistency and interpolate.

| Appearance | Cause | Handling |
|---|---|---|
| Isolated spike | Glare mis-match | Reject by consistency |

<a id="english-section-10"></a>

## Chain checks and boundaries

The chain must be checkable, and its boundaries named.

After calibration read the residual, after tracking read the match rate, after recognition check the reference sits on markers, after solving check the three angles share an instant. The chain reads surface markers, not internal structure or load; resonance shakes cameras and drifts external parameters, so damping is separate work; hidden or glaring markers cannot be reconstructed.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix object and chain scope

Decide whether attitude or rotor angles are needed, then choose references to calibrate and markers to track.

### 2. Place markers, test lighting

Place markers on the body axis, wing plane and blade sections; test-shoot for glare and contrast.

### 3. Calibrate and recheck

Calibrate stereo parameters against the level datum; recheck after camera moves or section switches; record residuals.

### 4. Capture with condition labels

Record continuous sequences with speed and trigger signals, watching dropped frames and match quality.

### 5. Solve, clean jumps, report

Solve references and angles per frame, reject isolated jumps, keep real fast vibration, report histories with conventions.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC carries the path from markers to angles. The system uses stereo vision and grey-level correlation: calibrate the frame and level datum, capture surface markers, recognise the body axis and wing plane for pitch, yaw and roll; for rotors, frame matching follows blades for flap, lead-lag and torsion; angles reach a sub-arc-second level and displacement micrometres. Three conditions apply: stable references, trackable markers, and rate, exposure and view covering the parts.

If one steady angle is enough, or an encoder and balance already give attitude and load, the chain is surplus and poor value; where glare wins, the view cannot hold a blade or resonance shakes cameras, fix conditions first.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do angles drift when calibration was fine?

Often recognition and calibration disagree: the axis comes from the wrong marker group, or the section changed without a recheck. Both share one marker set and frame; a change calls for a joint recheck.

### Can jumps be smoothed away by algorithm?

No. Rejection removes isolated points that break consistency; real fast vibration looks similar, and heavy smoothing erases it too. Control glare first, then reject what remains.

### Why can't the rotor branch use attitude pacing?

Blades spin fast with large frame-to-frame rotation, and flap, lead-lag and torsion are periodic. Attitude pacing may read the model yet fail to follow blades, and one mismatch distorts all three angles.

<a id="english-section-14"></a>

## Conclusion

From markers to attitude angles lie four links: calibration, tracking, recognition and solving, plus a frame-matching branch for rotors. Each has an input, an output and a checkable intermediate; glare jumps are the common break, handled by lighting and consistency rules. Whether to run it depends on needing several parts' angles at one instant; if one steady angle suffices, a direct method is better value.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
