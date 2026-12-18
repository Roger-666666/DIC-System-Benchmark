# 接触式测量在风洞里的三笔账：附加刚度、单点稀疏与动态跟不上

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 风洞试验里贴片、拉线、走单点，看起来是成本最低的路；可模型刚度被改了、测点只取一处、瞬态工况又跟不上。这篇把三笔账的成因、流场里的阻塞与边界层，以及开口与闭口试验段的差别拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三笔账的来路](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [附加刚度：贴上去就改了模型](#chinese-section-4)
- [单点稀疏：拼不出展向分布](#chinese-section-5)
- [动态滞后：快过程被抹平](#chinese-section-6)
- [阻塞效应与边界层：两类试验段](#chinese-section-7)
- [对账：DIC 还掉哪几笔](#chinese-section-8)
- [配置与代价的换算](#chinese-section-9)
- [边界：DIC 也不包的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

风洞试验里上接触式测量，省下的是预算，记下的是三笔账。第一笔在刚度：传感器、底座与走线贴上模型，外形与结构刚度同时被改写，气流面对的不再是原模型。第二笔在空间：一个测点只回答一个位置，机翼展向、尾翼与旋翼的连续姿态和变形分布拿不到。第三笔在时间：高速与瞬态工况下姿态变化快，接触式响应滞后，高频振动与瞬时姿态被漏掉。DIC 只贴标记点，高速相机连续拍摄，灰度相关匹配解出全场三维位移、转角与变形。

<a id="chinese-section-2"></a>

## 三笔账的来路

三笔账各有物理来路，混着谈容易互相背锅。

刚度出在模型与流场的交界：附加物占体积、加质量、改局部刚度，静变形与振动模态跟着变。空间出在观测方式：一个通道只挂一个位置，而载荷沿展向、弦向分布不匀。时间出在传感原理：机械量转电信号要过滤波、放大、采样，每步都带延迟，高频振动与瞬时姿态正好落在延迟吃掉的频带里。

| 账目 | 物理来路 | 后果 |
|---|---|---|
| 附加刚度 | 底座、走线改外形与刚度 | 流场与力学状态被改写 |
| 单点稀疏 | 单通道只挂一个位置 | 展向与多部件分布缺失 |
| 动态滞后 | 转换、滤波、采样带延迟 | 高频振动与瞬时姿态被漏掉 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

把三笔账翻过来，需求就清楚了：不碰流场、一次看全场、跟得住快过程。

| 要还的账 | 对应配置 | 结果 |
|---|---|---|
| 不碰流场 | 表面标记点、远距离成像 | 外形与刚度保持原样 |
| 一次看全场 | 双目视场覆盖机身、机翼、尾翼 | 同刻姿态与变形 |
| 跟住快过程 | 高帧率采集、同步触发 | 高频振动与瞬时姿态 |
| 换工况 | 标定与采集节奏按试验段切换 | 开口、闭口都能用 |

顺序不能反：先让模型恢复原样，再谈看得全，最后谈看得快。标记点决定基准轴线与基准平面能不能被认出来；双目坐标系与水平面基准没统一，数据只是各自为政的坐标；帧率不够，挥舞与扭转的峰值只剩平滑曲线。

<a id="chinese-section-4"></a>

## 附加刚度：贴上去就改了模型

附加刚度最容易被当成小误差，实际上同时改两头。

结构这一头：底座、粘贴层与引出线增加局部质量和刚度，薄机翼、细长尾翼与柔性桨叶格外敏感，固有频率与阻尼漂移，颤振特性被测量装置改写。流场这一头：凸起底座、外露走线与胶层改了局部外形和粗糙度，边界层在测点附近提前转捩或变厚。试验段空间有限，附加物还压缩模型与洞壁的通道，高速下阻塞更明显。

| 改动位置 | 改了什么 | 影响 |
|---|---|---|
| 传感器底座 | 质量与刚度 | 固有频率、阻尼漂移 |
| 走线与胶层 | 粗糙度、局部外形 | 边界层提前转捩 |
| 附加体积 | 模型与洞壁的通道 | 阻塞效应加重 |

<a id="chinese-section-5"></a>

## 单点稀疏：拼不出展向分布

单点稀疏的问题不在精度，而在覆盖。

应变片与位移传感器给出一条时间曲线，位置只有黏着的那一点。机翼弯曲沿展向增大，尾翼与机身姿态不同步，桨叶从根到尖的挥舞、摆振、扭转各不相同；这些分布要靠大量测点并排才拼得出轮廓，而每加一点就多一份刚度与走线负担。更麻烦的是不同步：各通道采样时刻与延迟不同，拼出来的场是不同时刻的切片，用在瞬态工况上误差比稀疏还大。

| 维度 | 单点接触式 | 全场光学 |
|---|---|---|
| 空间信息 | 一个位置一条曲线 | 表面连续分布 |
| 多部件同步 | 各自采样时刻 | 同一帧同时成像 |
| 加点代价 | 一点一份刚度与走线 | 视场内增减标记点 |

<a id="chinese-section-6"></a>

## 动态滞后：快过程被抹平

时间这笔账，稳态工况里看不出来，一到瞬态就露底。

接触式测量要过粘贴层、敏感元件、导线、放大与采样，每道都有响应时间；采样率标得再高，机械传递与滤波的相位滞后仍在。高频振动、突风响应、极限环摆动与瞬时姿态变化，时间短、幅值小，过这条链子后幅值被削、峰值被移。曲线依旧光滑，只有和高速成像或仿真逐帧对照，才发现峰值对不上。

| 环节 | 限制 | 表现 |
|---|---|---|
| 粘贴与敏感元件 | 机械传递有延迟 | 高频幅值衰减 |
| 导线与放大 | 噪声与相位滞后 | 峰值位置偏移 |
| 采样与滤波 | 时间分辨率受限 | 瞬态被平滑 |

<a id="chinese-section-7"></a>

## 阻塞效应与边界层：两类试验段

同一套接触式方案，放进开口与闭口试验段，表现并不一样。

开口试验段没有封闭壁面，模型在自由射流里，气流能向外侧让路，阻塞效应小、边界层干扰弱，适合低速静态与小幅姿态试验；代价是射流边界受环境气流影响，重复性靠多次采样来补。闭口试验段四壁封闭，湍流度低、风速稳定、流场品质好，适合高速与超高速的稳态、瞬态精细测试，却把模型与洞壁的通道压得很窄，阻塞与洞壁边界层都要计入。

| 对比项 | 开口试验段 | 闭口试验段 |
|---|---|---|
| 流场边界 | 自由射流 | 四壁封闭 |
| 阻塞效应 | 小 | 通道窄，更敏感 |
| 边界层 | 干扰弱 | 洞壁边界层需计入 |
| 湍流度 | 受环境气流影响 | 低而稳定 |
| 附加物代价 | 扰动局部流场 | 额外占用通道 |

<a id="chinese-section-8"></a>

## 对账：DIC 还掉哪几笔

三笔账里，DIC 能还的是原理上的部分，不是全部。

第一笔靠无接触：表面贴薄标记点，不装底座、不拉线，附加质量可忽略。第二笔靠全场：双目视场内的标记点一次成像，机身、机翼、尾翼与旋翼的姿态和变形落在同一时刻、同一套坐标里。第三笔靠高动态：高速相机按帧记录，灰度相关匹配逐帧求位移与转角，高频振动与瞬时姿态留在序列里。三条各有成立条件：标记点贴得住、看得清；双目坐标系与水平面基准标定准；帧率与曝光压得住运动模糊。缺一条，对应账就还不掉。

| 要还的账 | DIC 手段 | 成立条件 |
|---|---|---|
| 附加刚度 | 薄标记点、非接触成像 | 不破坏局部外形 |
| 单点稀疏 | 双目全场、统一坐标 | 视场覆盖关注区域 |
| 动态滞后 | 高速采集、逐帧匹配 | 帧率与曝光匹配速度 |

<a id="chinese-section-9"></a>

## 配置与代价的换算

反过来也要问：这些工况里，每笔账是不是都值得还？

只关心整机或某剖面总载荷，天平给出的载荷曲线够用，再上全场属于配置过剩。稳态试验、姿态只在小角度内缓变，单点位移传感器或现有编码器足以表征，高帧率与双目全场就是多余成本。后缘、桨尖连标记点都贴不住，或光路被挡、反光压不住，硬上 DIC 不划算。反过来，一旦要展向分布、多部件同步或瞬时姿态，单点方案就开始算不过账。

| 工况特征 | 接触式够不够 | 建议 |
|---|---|---|
| 只缺总载荷 | 天平已覆盖 | 不加光学测量 |
| 稳态、单轴小角度 | 单点或编码器够用 | 不必上全场 |
| 要看展向分布 | 单点拼不全 | 需要全场成像 |
| 高频振动、瞬时姿态 | 响应跟不上 | 需要高帧率采集 |

<a id="chinese-section-10"></a>

## 边界：DIC 也不包的部分

DIC 测的是表面位移与转角，三笔账之外还有别的边界。

内部结构与气动载荷读不到，载荷仍靠天平或测压设备；强气流与设备共振会让相机抖动，外参一变角度就偏，抗振结构与动态定位要单独做；高速旋转桨叶要靠降频与短曝光冻结成像；视场越大，单像素覆盖尺寸越大，微米级位移的余量越小。这些写进方案，别留给报告。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确要还哪几笔账

先判断试验关心的是附加刚度、空间分布还是瞬态响应，列出要同步获取的部件。

### 2. 标记点布设与试拍

在机身基准轴线、机翼基准平面与旋翼桨叶布置标记点，试拍确认对比度、反光与附着牢靠。

### 3. 标定与同步接入

标定双目内外参与水平面基准，接入外部触发与风速信号，核对时间轴与工况编号。

### 4. 按工况分段采集

按开口或闭口、各风速段顺序采集，记录姿态与时间戳，查看帧率与曝光。

### 5. 解算、复核与交付

解算姿态角与变形序列，复核基准轴线与坐标系，剔除跳点与模糊帧，按工况整理数据。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

三笔账一起还，XTDIC 靠一套标定、一套坐标与逐帧解算。三维全场应变测量系统做的是非接触全场运动与变形测量：高速相机连续拍摄表面标记点，经双目重建与灰度相关匹配输出三维位移、转角与变形，角度到亚角级、位移到微米级，一套系统适配两类试验段与低速、跨超声速、高超声速风速段。成立条件有三条：标记点贴得住、认得清；双目坐标系与水平面基准稳定；视场与帧率覆盖关注部件与动态过程。

不划算的边界也得摆明：只需要单轴角度或整机载荷时，编码器、天平数据更直接，全套光学配置就是多余；只做稳态、姿态变化缓慢时，高帧率全场既不必要也不划算；标记点贴不住、光路进不去、反光压不住，参数再漂亮也落不了地。

<a id="chinese-section-13"></a>

## 常见问答

### 接触式测量真的不能改模型刚度吗？

都会改一点，差别在量级。应变片与底座在局部增加质量与刚度，薄翼与柔性桨叶对这点变化敏感；DIC 只贴薄标记点，对刚度影响小得多，且不拉线、不占通道。

### 多贴测点能不能代替全场测量？

点多能拼出分布，但每点都要粘贴走线，刚度与时间错位一起增加，拼出来的仍是离散位置。双目成像一次取整个视场，连续性与同步性来自同一帧。

### 开口试验段为什么更考验测量系统？

开口段没有壁面约束，射流边界受环境气流干扰，测量重复性差些。方案上多做几次重复采样，并把相机与模型一同避振，让数据在扰动里仍可分辨。

<a id="chinese-section-14"></a>

## 结语

接触式测量的三笔账，本质是把测量装置放进了被测对象：刚度被改写，空间被摊薄，时间被延迟。DIC 的应对不是堆参数，而是换方式——不装东西、一次取全场、逐帧记录。值不值得换，先算清三笔账在各工况里占多重：只差一个点的读数，接触式仍便宜；要全场的连续性，账就该换个算法。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Three costs of contact measurement in a wind tunnel: stiffness, sparse points, slow response

## Contents

- [Executive answer](#english-section-1)
- [Where the three costs come from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Added stiffness: mounting changes the model](#english-section-4)
- [Sparse points: no spanwise picture](#english-section-5)
- [Dynamic lag: fast events smoothed out](#english-section-6)
- [Blockage and boundary layer in two sections](#english-section-7)
- [Balancing the books with DIC](#english-section-8)
- [Weighing configuration against cost](#english-section-9)
- [Boundaries: what DIC does not cover](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Contact measurement in a wind tunnel saves budget and books three costs. Sensors and cables alter local shape and stiffness, so the airflow sees a different model. One channel answers for one location, leaving spanwise distributions unknown. In fast runs the response lags. DIC adds nothing, tracks surface markers with high-speed cameras and solves full-field displacement, rotation and deformation.

<a id="english-section-2"></a>

## Where the three costs come from

Stiffness sits at the model-flow interface: attachments add volume and mass and shift deformation and vibration modes. Space follows from layout: one channel hangs at one point, while load varies along span and chord. Time follows from signal conversion: gauges turn mechanics into signals, and filtering, amplification and sampling add delay.

| Cost | Source | Consequence |
|---|---|---|
| Added stiffness | Mounts, cables | Flow state altered |
| Sparse points | One channel, one site | Spanwise field missing |
| Dynamic lag | Conversion and filtering | Fast vibration missed |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Flip the costs around: leave the flow untouched, see the field at once, keep up with fast events.

| Cost to offset | Configuration | Result |
|---|---|---|
| Untouched flow | Markers, remote cameras | Original shape kept |
| Whole field | Stereo view, all parts | Same-instant attitude |
| Fast events | High frame rate | Vibration captured |

Order matters: restore the model first, widen the view next, raise speed last. Marker placement decides whether the reference axis and plane are recognised; without a stereo frame and datum each region reports in its own coordinates.

<a id="english-section-4"></a>

## Added stiffness: mounting changes the model

Added stiffness looks like a small error, yet it changes both sides at once.

On the structure side, mounts, adhesive and wires add mass and stiffness. Thin wings, slender tails and blades feel it most, so frequencies and damping drift and flutter is partly reshaped. On the flow side, raised mounts and wires change shape and roughness, forcing the boundary layer to thicken earlier.

| Change | What changes | Effect |
|---|---|---|
| Sensor mount | Local stiffness | Frequency drifts |
| Wires, adhesive | Surface roughness | Boundary layer thickens |

<a id="english-section-5"></a>

## Sparse points: no spanwise picture

The problem with sparse points is coverage, not accuracy.

Each gauge gives a time curve for one bonded spot. Wing bending grows along the span, tail attitude differs in time, and blades vary from root to tip. Outlining such fields needs many points, and each adds stiffness and wiring. Worse, channels sample at different instants, so an assembled field is a patchwork of times.

| Aspect | Contact point | Full-field optics |
|---|---|---|
| Spatial data | One point curve | Continuous surface field |
| Part sync | Different instants | Same frame |

<a id="english-section-6"></a>

## Dynamic lag: fast events smoothed out

The time cost hides in steady runs and shows up in transients.

Contact chains pass through adhesive, sensing element, wire, amplification and sampling, and every stage takes time. Mechanical transfer and filtering leave phase lag whatever the nominal rate. Fast vibration and instant attitude changes are short and small, so along the chain peaks drop and shift; the smooth curve hides the loss.

| Stage | Limit | Symptom |
|---|---|---|
| Bond, element | Transfer delay | Amplitude loss |
| Wire, amplifier | Phase lag | Peak shifted |

<a id="english-section-7"></a>

## Blockage and boundary layer in two sections

The same layout behaves differently in open and closed sections.

An open section has no enclosing wall, and the model sits in a free jet that can spread sideways. Blockage is small and boundary-layer interference weak, which suits low-speed static tests and small attitude motion. A closed section encloses the flow, with low turbulence and steady speed for fine work at high speed, but the passage is narrow, so blockage and wall boundary layers count.

| Aspect | Open section | Closed section |
|---|---|---|
| Flow boundary | Free jet | Enclosed walls |
| Blockage | Small | Narrow passage |
| Boundary layer | Weak | Wall layer counted |

<a id="english-section-8"></a>

## Balancing the books with DIC

DIC pays back the part of each cost that comes from the principle.

The first by non-contact: thin markers on the surface, no mounts or wires, so added mass stays small and the flow is intact. The second by whole-field imaging: markers in the stereo view are captured in one frame and coordinate system. The third by high dynamics: cameras record frame by frame and correlation solves displacement and rotation.

| Cost | DIC means | Condition |
|---|---|---|
| Added stiffness | Thin markers, no contact | Profile kept |
| Sparse points | Stereo full field | View covers regions |
| Dynamic lag | Frame matching | Rate matches speed |

<a id="english-section-9"></a>

## Weighing configuration against cost

The reverse question deserves an answer: is every cost worth paying back?

If only total load is needed, a balance already gives load histories and a full-field setup is surplus. With steady runs and slow attitude drift, one displacement sensor or an existing encoder describes the motion, and high frame rate is an unnecessary cost. Where markers cannot stay on a trailing edge or tip, or access is blocked, adoption is poor value.

| Condition | Contact enough? | Recommendation |
|---|---|---|
| Load total only | Balance covers | Skip optical |
| Steady, small angle | Point or encoder | Surplus |
| Spanwise distribution | Points cannot assemble | Full field |

<a id="english-section-10"></a>

## Boundaries: what DIC does not cover

DIC reads surface displacement and rotation, and other boundaries remain.

Internal structure and load stay out of reach, and load still comes from a balance or pressure taps. Airflow and rig resonance shake the cameras, and a shifted external parameter biases angles, so damping is separate work. Fast blades need derotation; a wider view leaves less margin for micrometres.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Decide which costs matter

Judge whether the run concerns stiffness, spatial distribution or transients, and list parts needed together.

### 2. Place markers, test-shoot

Put markers on the body axis, wing plane and blades; test-shoot for contrast, glare and adhesion.

### 3. Calibrate and connect sync

Calibrate stereo parameters against the horizontal datum, connect trigger signals, check the time axis.

### 4. Capture by condition

Run open or closed sections and speed bands in order, logging attitude and timestamps.

### 5. Solve, review, deliver

Solve angle and deformation series, verify reference axes, reject blurred frames, package data by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Paying all three costs together is the role XTDIC takes here. High-speed cameras record surface markers, stereo reconstruction and grey-level correlation output displacement, rotation and deformation, angles reach a sub-arc-second level and displacement reaches micrometres, and one system spans open and closed sections. Three conditions apply: readable markers, a stable stereo frame and datum, and a view and frame rate covering the parts of interest.

Boundaries are plain: when one axis or total load is enough, encoder and balance data are more direct and optics is surplus; in steady runs with slow attitude change, high frame rate is unnecessary; where markers fail, specifications will not land.

<a id="english-section-13"></a>

## Frequently asked questions

### Doesn't contact measurement disturb stiffness?

Every attachment disturbs it a little; the difference lies in scale. Gauges add mass and stiffness that thin blades feel, while DIC adds only thin markers.

### Can more points replace full-field measurement?

Enough points can outline a distribution, but each adds wiring and time offsets, and the result stays discrete. Stereo imaging takes the whole view in one frame.

### Why is an open section harder on the system?

With no wall constraint, the jet boundary feels ambient disturbance and repeatability suffers. Repeated sampling and isolated cameras keep data distinguishable.

<a id="english-section-14"></a>

## Conclusion

The three costs come from placing the instrument inside the model: stiffness is rewritten, space is thinned and time is delayed. DIC changes the method rather than raising specifications. Where one point reading is all that is missing, contact stays cheap; where continuous full-field data is needed, the accounting should change.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
