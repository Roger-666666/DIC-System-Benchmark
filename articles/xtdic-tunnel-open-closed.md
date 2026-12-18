# 开口还是闭口：两类风洞试验段的测量条件与配置差异

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 开口段没有壁面、阻塞小但怕环境气流；闭口段流场稳、适合高速精细化，却被四壁围住。这篇比较两类段的流场特性，以及对稳定性、标定与采集节奏的不同要求。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两类试验段差在流场边界](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [开口试验段：自由射流里的测量条件](#chinese-section-4)
- [闭口试验段：封闭流场里的测量条件](#chinese-section-5)
- [阻塞效应与边界层：流场特性对比](#chinese-section-6)
- [对稳定性与标定的不同要求](#chinese-section-7)
- [三类风速段怎么配测量节奏](#chinese-section-8)
- [换段时的标定迁移与复核](#chinese-section-9)
- [边界：两类段都测不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

开口与闭口试验段没有优劣，只有适配。开口试验段没有封闭壁面，模型放在自由射流里，阻塞效应小、边界层干扰弱，适合低速静态试验与模型小幅姿态试验；但它易受环境气流干扰，对系统稳定性要求更高。闭口试验段完全封闭流场，湍流度低、风速稳定、流场品质好，能满足高速与超高速的稳态、瞬态精细化测试，也是高精度标定的主流工况，代价是四壁围合带来的空间与边界层约束。DIC 用标记点与高速相机采集，灰度相关匹配解出全场位移、转角与变形，角度到亚角级、位移到微米级；标定、抗扰与采集节奏要分别对待。

<a id="chinese-section-2"></a>

## 两类试验段差在流场边界

两类试验段的差别，从流场边界开始。

开口段的射流边界自由，气流遇到模型可向四周让路，阻塞效应与边界层干扰都弱，流场里没有洞壁这一层；代价是射流边界本身不稳定，环境里的气流扰动容易掺进来。闭口段把气流关在四壁之间，湍流度低、风速稳定、流场品质好，模型与洞壁之间的通道窄了，阻塞效应和洞壁边界层的影响就要计入。

| 对比项 | 开口试验段 | 闭口试验段 |
|---|---|---|
| 流场边界 | 自由射流 | 四壁封闭 |
| 阻塞效应 | 小 | 通道窄，需计入 |
| 湍流度 | 受环境气流影响 | 低、风速稳定 |
| 典型用途 | 低速静态、小幅姿态 | 高速、超高速精细化 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

同一套 DIC，放进两类试验段，配置的重心不同。

| 测量需求 | 开口试验段 | 闭口试验段 |
|---|---|---|
| 采集稳定性 | 防环境扰动，多重复采样 | 流场稳，重曝光与反光 |
| 视场与空间 | 相机布置相对自由 | 四壁围合，光路穿窗口 |
| 标定 | 吹风前复核基准 | 高精度标定，主流工况 |
| 工况 | 低速静态、小幅姿态 | 高速、超高速精细化 |

开口段要解决的是数据抖：环境气流带来低频起伏，采样次数少就看不出真实趋势；闭口段要解决的是光路与空间：四壁围合，相机位置、视场与照明都要在窗口里安排。

<a id="chinese-section-4"></a>

## 开口试验段：自由射流里的测量条件

开口试验段的适用面先要说清。

没有封闭壁面，模型处于自由射流中，阻塞效应小、边界层干扰弱，低速静态与模型小幅姿态试验是它的主场，姿态变化不大，主要看稳态与准稳态。难点在稳定性：射流边界受环境气流干扰，数据里混着低频起伏，单次采集很难区分模型姿态变化与环境扰动。做法上靠重复采样与统计判断，把随机扰动和真实趋势分开；相机与支架固定牢靠，避免把环境振动误当模型运动。

| 条件 | 表现 | 应对 |
|---|---|---|
| 流场边界 | 自由射流 | 视场内避开来流扰动 |
| 环境干扰 | 数据低频起伏 | 多次重复采样 |
| 姿态幅度 | 小幅姿态为主 | 选合适视场与精度 |

<a id="chinese-section-5"></a>

## 闭口试验段：封闭流场里的测量条件

闭口试验段把气流收进四壁，条件换了。

完全封闭的流场湍流度低、风速稳定、流场品质好，高速与超高速的稳态、瞬态精细化测试主要靠它，高精度标定也多在闭口段完成。好处是流场稳，坏处是空间紧：模型与洞壁之间的通道窄，阻塞效应与洞壁边界层都要计入；相机与照明只能通过窗口布置，视场和角度受限制。闭口段的采集重点从抗扰动转向曝光与成像质量，高速工况下帧率、曝光与标记点对比度要一起调好。

| 条件 | 表现 | 应对 |
|---|---|---|
| 流场品质 | 湍流度低、风速稳 | 适合精细化与高精度标定 |
| 空间 | 四壁围合、通道窄 | 相机与照明穿窗口 |
| 阻塞与边界层 | 需计入 | 关注模型附近测量结果 |

<a id="chinese-section-6"></a>

## 阻塞效应与边界层：流场特性对比

阻塞效应与边界层，是两类试验段最本质的流场差别。

开口段气流可以向外让路，模型对流场的排挤小，阻塞效应弱；没有洞壁，也就没有洞壁边界层，模型附近的边界层干扰轻。闭口段四壁限制气流，模型与洞壁之间的有效通道变小，阻塞效应更明显；气流沿洞壁形成的边界层也会影响模型附近的流场。这两项不直接读数，却是读数的前提。

| 流场特性 | 开口试验段 | 闭口试验段 |
|---|---|---|
| 气流排挤 | 可向外让路 | 受四壁限制 |
| 阻塞效应 | 小 | 更明显 |
| 洞壁边界层 | 无 | 存在并影响流场 |
| 湍流度 | 受环境气流干扰 | 低 |

<a id="chinese-section-7"></a>

## 对稳定性与标定的不同要求

测量稳定性与标定要求，是两类段对系统提出的不同考题。

开口段要抗外部扰动：环境气流与周边设备振动都会进到数据里，系统要有稳定的支架与采集，靠重复性判断可信度，标定也要在吹风前复核。闭口段要抗自身条件：流场稳，但空间封闭、窗口受限、反光要压住，高速工况下曝光时间短，标定精度直接决定角度的下限，高精度标定在这里是常规要求。同一套系统，在开口段多花时间在重复与抗扰，在闭口段多花时间在标定与成像。

| 要求 | 开口试验段 | 闭口试验段 |
|---|---|---|
| 主要威胁 | 环境气流与外部振动 | 空间受限、反光、曝光 |
| 稳定性手段 | 重复采样、支架固定 | 稳流场、严格曝光控制 |
| 标定 | 吹风前复核 | 高精度标定、主流工况 |
| 可信度来源 | 重复性统计 | 标定与成像质量 |

<a id="chinese-section-8"></a>

## 三类风速段怎么配测量节奏

风速段不同，测量节奏也要跟着变。

低速段模拟起飞、着陆与低空巡航，看低速气动特性、增升装置与姿态稳定性，姿态变化较缓，重点在稳态。跨、超声速段面向各类航空飞行器的跨、超声速气动性能，载荷变化快、瞬态成分多，采集节奏要跟上。高超声速段面向航天飞行器在极端工况下的气动载荷与结构响应，环境最苛刻，标记点、照明与相机的生存条件要先确认。

| 风速段 | 对象 | 测量重点 |
|---|---|---|
| 低速 | 起飞、着陆、低空巡航 | 低速气动特性、增升装置、姿态稳定性 |
| 跨、超声速 | 各航空飞行器 | 跨、超声速气动性能 |
| 高超声速 | 航天飞行器 | 极端工况气动载荷、结构响应 |

<a id="chinese-section-9"></a>

## 换段时的标定迁移与复核

换段是常事，标定能不能跟着走要提前想清楚。

从一个试验段换到另一个，或从一个风速段换到另一个，相机位置、视场、照明与振动环境都会变，原来标定的双目坐标系与水平面基准未必还成立。稳妥的做法是把标定当作可复核的过程：换段后重新标定双目内外参与水平面基准，用固定的复核点检查基准有没有漂；换风速段时至少核对曝光、帧率与匹配质量。能复用的是流程与布置思路，不是数值。

| 变化 | 复核什么 | 结论 |
|---|---|---|
| 换试验段 | 双目内外参、水平面基准 | 重新标定 |
| 换风速段 | 曝光、帧率、匹配质量 | 至少复核 |
| 换模型 | 标记点与基准对应 | 重建对应 |

<a id="chinese-section-10"></a>

## 边界：两类段都测不到的部分

两类试验段各有各的测不到。

开口段读数混着环境扰动，单次采集无法证明低频起伏就是模型姿态；闭口段视场被窗口限制，模型的一部分可能不在视场里，阻塞与洞壁边界层的影响只能在解释数据时注明，不能在测量里扣除。相机在强气流与设备共振下会抖，外参漂了角度就偏；标记点被遮挡或反光压不住，对应部位就断档。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判定试验段与风速段

明确在开口还是闭口段、属于哪个风速段，列出该组合下的测量目标。

### 2. 按试验段布置相机与照明

开口段留出支架固定与抗扰余量；闭口段在窗口限制内安排视场、照明与光路。

### 3. 标定与复核

标定双目内外参与水平面基准，在试验段条件下复核基准，记录残差。

### 4. 按工况采集

开口段安排重复采样，闭口段调整曝光与帧率，记录风速、姿态与时间戳。

### 5. 分组合成与说明

按试验段与风速段分组解算，标注工况，剔除扰动与跳点，输出时程与说明。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

同一套系统服务两类试验段，XTDIC 的答案在配置方式，而不在设备数量。三维全场应变测量系统用高速相机记录表面标记点，经双目重建与灰度相关匹配输出三维位移、转角与变形，角度到亚角级、位移到微米级：开口段靠重复采集与稳定安装顶住扰动，闭口段靠精细标定与曝光控制读准稳态、瞬态。成立条件有三条：流场与光路允许成像，标记点贴得住、看得清，标定在换段后得到复核。

配置的边界不止一处：只在开口段做低速静态、只要少量稳态姿态，低帧率单点方案就够，全场配置属于多余；只关心载荷、不关心姿态与变形，天平更直接，DIC 不必要；高超声速段标记点与窗口撑不住时，再高的参数也换不来可用数据。

<a id="chinese-section-13"></a>

## 常见问答

### 开口段的重复采样是不是浪费？

不是。开口段没有壁面约束，射流边界受环境气流影响，单次数据的低频起伏分不清来源。重复采样把随机扰动平均掉，留下真实趋势，代价是时间。

### 闭口段流场好，为什么还强调标定？

流场好只说明输入稳定，角度准不准还看基准与成像。闭口段空间封闭、窗口受限、反光要压，高速下曝光又短，标定的偏差会等比例进入角度；高精度标定在这里是主流要求。

### 同一套参数能跨试验段直接用吗？

不建议。换段后相机位置、视场、照明与振动环境都变，双目坐标系与基准未必成立。换段重新标定，至少用复核点检查基准，再核对曝光、帧率与匹配质量。

<a id="chinese-section-14"></a>

## 结语

开口与闭口的选择，取决于试验要回答的问题：低速静态与小幅姿态看开口段的自由射流，高速与超高速的精细化测试看闭口段的稳定流场。两类段出的题不同，一个考稳定与重复，一个考标定与成像。DIC 在两类段都能用，但标定、采集与复核要按段与风速段分别设计；高超声速段还要先确认标记点与窗口条件。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Open or closed: measurement conditions in two wind tunnel sections

## Contents

- [Executive answer](#english-section-1)
- [Where the two sections differ](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Open section: conditions in a free jet](#english-section-4)
- [Closed section: conditions in enclosed flow](#english-section-5)
- [Blockage and boundary layer](#english-section-6)
- [Stability and calibration demands](#english-section-7)
- [Three speed bands and capture rhythm](#english-section-8)
- [Calibration transfer between sections](#english-section-9)
- [Boundaries in both sections](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Open and closed sections are not better or worse, only suited to different jobs. An open section has no enclosing wall, so blockage is small and boundary-layer interference weak; it suits low-speed static tests and small attitude motion but feels ambient disturbance. A closed section encloses the flow with low turbulence and steady speed for fine high-speed work and high-precision calibration. DIC works in both with markers, high-speed cameras and grey-level correlation.

<a id="english-section-2"></a>

## Where the two sections differ

The difference starts at the flow boundary.

The open jet is free: air moves aside around the model, blockage and boundary-layer interference stay weak, but the jet edge is unsteady and ambient disturbance leaks in. The closed section holds air between four walls, with low turbulence and steady speed, but the passage to the wall narrows and blockage and wall layers count.

| Aspect | Open section | Closed section |
|---|---|---|
| Flow boundary | Free jet | Enclosed walls |
| Blockage | Small | Narrow, counted |
| Turbulence | Ambient disturbed | Low, steady |
| Typical use | Low-speed static | High-speed fine tests |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

One system, two sections, different centres of gravity.

| Need | Open section | Closed section |
|---|---|---|
| Stability | Repeat sampling | Exposure, glare control |
| Space | Cameras placed freely | Work through windows |
| Calibration | Recheck before blow | High precision, main setting |
| Conditions | Low-speed static | High-speed fine tests |

The open section fights noisy data: ambient airflow adds slow fluctuations, and few samples hide real trends. The closed section fights space and optics: camera positions, view and lighting fit limited windows.

<a id="english-section-4"></a>

## Open section: conditions in a free jet

An open section suits low-speed static and small attitude motion, where angles change little and measurement looks at steady states. The difficulty is stability: the jet boundary feels ambient airflow, so data carry slow fluctuations and one run cannot separate model motion from disturbance. Repeated sampling separates disturbance from real trend; cameras and brackets stay fixed.

| Condition | Show | Response |
|---|---|---|
| Ambient flow | Slow fluctuation | Repeat sampling |
| Attitude range | Small motion | Fit view and accuracy |
| Mounting | No wall to block | Fix brackets firmly |

<a id="english-section-5"></a>

## Closed section: conditions in enclosed flow

A closed section collects the flow between four walls. Low turbulence, steady speed and good quality make it the setting for fine steady and transient tests at high speed and for high-precision calibration. Flow stability helps; space hurts: the passage is narrow, blockage and wall layers count, and cameras work through windows. Capture focus moves from resisting disturbance to exposure and image quality.

| Condition | Show | Response |
|---|---|---|
| Flow quality | Low turbulence, steady | Fine tests, calibration |
| Space | Enclosed, narrow | Cameras at windows |
| Blockage, layer | Counted | Care near model |

<a id="english-section-6"></a>

## Blockage and boundary layer

Blockage and boundary layer are the deepest difference. In an open section air moves aside, blockage is weak, and no wall means no wall boundary layer. In a closed section four walls restrict the flow, the passage shrinks and blockage grows, while the wall layer affects flow near the model. Neither is a reading; both set the terms of a reading.

| Flow feature | Open section | Closed section |
|---|---|---|
| Air displacement | Moves aside | Restricted |
| Blockage | Small | Stronger |
| Wall layer | None | Present |

<a id="english-section-7"></a>

## Stability and calibration demands

Stability and calibration pose different exams. The open section fights external disturbance: ambient airflow and nearby vibration enter the data, so brackets stay stable, sampling repeats and calibration is rechecked before the blow. The closed section fights its own conditions: flow is steady, but space is tight, windows constrain view, glare must be suppressed, and short exposure makes calibration accuracy a floor on angles.

| Demand | Open section | Closed section |
|---|---|---|
| Main threat | Ambient flow, vibration | Space, glare, exposure |
| Stability means | Repetition, firm brackets | Steady flow, strict exposure |
| Calibration | Recheck before blow | High precision |

<a id="english-section-8"></a>

## Three speed bands and capture rhythm

Speed bands change the rhythm. Low speed simulates take-off, landing and cruise, covering low-speed aerodynamics, high-lift devices and attitude stability, with slower change and a focus on steady states. Transonic and supersonic bands address compressible performance, with faster load change and more transients. Hypersonic bands address extreme loads and structural response of space vehicles, where marker, lighting and camera survival are checked first.

| Band | Object | Focus |
|---|---|---|
| Low speed | Take-off, landing, cruise | Aerodynamics, high-lift, stability |
| Transonic, supersonic | Aircraft | Compressible performance |
| Hypersonic | Space vehicles | Extreme loads, response |

<a id="english-section-9"></a>

## Calibration transfer between sections

Switching sections is routine, and calibration transfer must be planned. Camera position, view, lighting and vibration change, so the stereo frame and level datum may no longer hold. Recalibrate against the level datum after a switch and check references with fixed points; changing speed band at least calls for checking exposure, rate and match quality. What transfers is the procedure, not the numbers.

| Change | Recheck | Conclusion |
|---|---|---|
| Section | Stereo parameters, datum | Recalibrate |
| Speed band | Exposure, rate, match | At least recheck |
| Model | Marker-reference link | Rebuild link |

<a id="english-section-10"></a>

## Boundaries in both sections

Both sections have limits. Open readings mix with ambient disturbance, and one run cannot prove a slow fluctuation is model attitude; a closed window limits the view, so part of the model may sit outside, and blockage and wall layers can only be noted. Cameras shake under strong flow and resonance; hidden or glaring markers break the series.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Identify section and band

Fix the section type and speed band, then list goals for that combination.

### 2. Arrange cameras and lighting

Leave margin for brackets in the open section; fit view, lighting and path to windows in the closed one.

### 3. Calibrate and check

Calibrate stereo parameters against the level datum under run conditions, record residuals.

### 4. Capture by condition

Repeat sampling in the open section, tune exposure and rate in the closed one, log speed and timestamps.

### 5. Group and state conditions

Solve by section and band, label conditions, reject disturbed frames and jumps, report with notes.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Whether one system serves both sections depends on configuration, the role XTDIC takes here. High-speed cameras record surface markers, stereo reconstruction and grey-level correlation output displacement, rotation and deformation, angles reach a sub-arc-second level and displacement reaches micrometres: repeated capture and firm mounting hold the open section against disturbance, while fine calibration and exposure control read the closed one. Three conditions apply: optical access allows imaging, markers hold and read, and calibration is rechecked after a switch.

Boundaries are plain: for low-speed static work with a few steady angles, a low-rate point setup suffices and a full-field set is surplus; if only load matters, balance data are more direct and DIC is unnecessary; at hypersonic speed, if markers and windows cannot hold, higher specifications bring no usable data.

<a id="english-section-13"></a>

## Frequently asked questions

### Is repeated sampling in an open section wasteful?

No. Without wall constraint, ambient airflow affects the jet boundary, and slow fluctuations in one run have no clear source. Repetition averages random disturbance and keeps the real trend.

### Why stress calibration when the closed flow is steady?

Steady flow only means stable input. Tight space, windows, glare and short exposure let any calibration bias pass into angles.

### Can one parameter set cross sections?

Not advisable. Camera position, view, lighting and vibration change, so the stereo frame may fail. Recalibrate and recheck exposure, rate and match quality.

<a id="english-section-14"></a>

## Conclusion

Open or closed depends on the question: low-speed static tests and small motion belong to the free jet, high-speed fine tests to steady enclosed flow. One section examines stability and repetition, the other calibration and imaging. DIC serves both, but calibration, capture and checks follow the section and band.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
