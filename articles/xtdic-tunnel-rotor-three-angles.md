# 挥舞、摆振、扭转：旋翼三角度各看什么、各自对应什么失效风险

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 三个角度不是三个并列的读数。挥舞连着共振与结构重量，摆振连着阻尼与传动负载，扭转连着攻角与升力分布；每个角度背后都有一条失效链，测量的重点也就各不相同。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三个角度对应三条失效链](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [挥舞角：幅值、频率、相位](#chinese-section-4)
- [挥舞失稳：从气流波动到共振](#chinese-section-5)
- [摆振角：偏移、趋势、动态阻尼](#chinese-section-6)
- [摆振隐患：受力不均与传动异常](#chinese-section-7)
- [扭转角：滞后与梯度形变](#chinese-section-8)
- [扭转后果：攻角、效率与载荷](#chinese-section-9)
- [同帧解算的理由与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

重型旋翼的挥舞角、摆振角、扭转角，看着都是角度，背后的失效风险并不相同。挥舞角要连续给出幅值、振动频率与波动规律，用来识别不同风速、转速下的挥舞失稳；摆振角要给出偏移量与变化趋势，用来量化动态阻尼、排查高速工况的摆振隐患；扭转角要看全截面扭转分布、滞后与梯度形变，因为它直接改变气动攻角与升力分布。三者对数据的要求也不一样：挥舞重频率与相位，摆振重趋势与阻尼，扭转重分布与细节。DIC 用高速相机同帧解算三类角度，并输出位移、应变与振动形变，让失效链上的每一环都有数据可查。

<a id="chinese-section-2"></a>

## 三个角度对应三条失效链

| 角度 | 主要观测量 | 对应的失效风险 |
|---|---|---|
| 挥舞角 | 幅值、振动频率、波动规律 | 挥舞失稳、共振、结构偏重 |
| 摆振角 | 偏移量、变化趋势、动态阻尼 | 受力不均、传动负载异常、高速失稳 |
| 扭转角 | 全截面扭转分布、滞后、梯度形变 | 攻角漂移、效率衰减、载荷失衡 |

三条失效链的起点不同，终点也不同。挥舞从气流波动起步，走到共振与结构重量；摆振从旋转平面内的偏移起步，走到传动负载与高速失稳；扭转从截面微小扭转变形起步，走到攻角与升力分布。把它们混在一起看，最容易犯的错是用一个角度的指标去评价另一个角度的风险。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置要点 | 落到结果 |
|---|---|---|
| 挥舞幅值与频率 | 高帧率连续采集 | 幅值、频率、波动规律 |
| 摆振趋势与阻尼 | 全域点位动态比对 | 偏移量、变化趋势 |
| 扭转分布 | 桨叶表面散斑场与全场匹配 | 全截面扭转分布云图 |
| 多角度同步 | 同帧同基准解算 | 三角度相位一致 |
| 多工况连续测 | 标定后批量采集 | 不同风速、转速可比 |

三个角度对采集的要求并不同：挥舞要频率，帧率与记录长度要够；摆振要趋势，时间序列不能断；扭转要分布，视场内桨叶截面要看得清。一套配置要同时满足三种要求，通常得在大视场、高帧率与表面特征质量之间取平衡。

<a id="chinese-section-4"></a>

## 挥舞角：幅值、频率、相位

| 观测量 | 回答什么问题 | 缺失的后果 |
|---|---|---|
| 幅值 | 摆动有多大 | 看不出载荷波动量级 |
| 振动频率 | 摆动多快、是否接近共振 | 分辨不了受迫与自激 |
| 相位 | 与转速、气流波动怎么对应 | 耦合关系读不出来 |

挥舞角看三样：幅值、频率、相位。幅值说明摆动多大，频率说明摆动多快，相位说明它跟转速、跟气流波动怎么对上的。重型旋翼惯性大、载荷高，气流稍有波动就激出大幅挥舞振动，只看幅值会漏掉失稳的早期信号——频率漂移与相位突变往往先于幅值失控出现。

<a id="chinese-section-5"></a>

## 挥舞失稳：从气流波动到共振

挥舞失稳不是一步到位的。气流波动先激出摆动，摆动又改变局部攻角与载荷，载荷反过来加大摆动，到某个风速与转速组合，响应就压不住了。要识别这种过程，数据得在不同风速、转速下连续可比：同一套基准、同一段记录长度、同一批解算参数。频率漂移说明刚度或阻尼变了，相位突变说明激励与响应的关系变了，两者都比幅值更早报警。源文把挥舞角的价值落在阻尼优化、共振抑制与结构轻量化上，这三件事都要求先看清频率与波形，而不是一个峰值。

<a id="chinese-section-6"></a>

## 摆振角：偏移、趋势、动态阻尼

| 观测量 | 回答什么问题 | 缺失的后果 |
|---|---|---|
| 偏移量 | 旋转平面内偏了多少 | 受力不均程度说不清 |
| 变化趋势 | 偏移是在收敛还是发散 | 隐患无法提前预警 |
| 动态阻尼 | 扰动后多久能稳住 | 高速工况稳定性无从判断 |

摆振角看偏移量、变化趋势与动态阻尼。旋转惯性强，摆振偏移一旦起来，桨叶受力不均、传动结构负载异常就跟着来，转速越高越容易失稳。DIC 靠全域点位的动态比对解算偏移量与趋势，再量化动态阻尼特性；这比在桨毂处测一个力更接近源头，因为偏移是原因，负载异常是结果。

<a id="chinese-section-7"></a>

## 摆振隐患：受力不均与传动异常

摆振的隐患往往不在单次试验里爆发，而在转速逐档升高时一点点积累。偏移量随转速的趋势如果发散，说明阻尼压不住；如果收敛，才谈得上稳定。趋势要从多个周期里才看得出来，所以同一档位的记录得够长。传统测量只能给几个离散点的摆幅，趋势线画不出来，更别提量化阻尼。摆振角与挥舞角还会互相激励：挥舞改变升力分布，升力变化又推动摆振偏移，所以两者的记录必须同帧，否则耦合的先后顺序都分不清。

<a id="chinese-section-8"></a>

## 扭转角：滞后与梯度形变

| 观测量 | 回答什么问题 | 缺失的后果 |
|---|---|---|
| 全截面扭转 | 一个截面扭了多少 | 攻角变化算不准 |
| 扭转滞后 | 载荷变了扭转跟不跟得上 | 动态气动特性失真 |
| 梯度形变 | 沿展向扭转怎么变 | 升力分布与型面优化缺依据 |

扭转角看全截面扭转分布、扭转滞后与梯度形变。桨叶微小弹性扭转会改变气动攻角与升力分布，造成气动效率衰减、载荷失衡；重载工况下还容易出现扭转滞后与梯度形变，不同截面不同步，沿展向还有梯度。传统测量抓不住这种细微差异，因为它既要求空间上的分布，又要求时间上的跟随。

<a id="chinese-section-9"></a>

## 扭转后果：攻角、效率与载荷

| 后果 | 在数据里怎么显现 | 工程上的用处 |
|---|---|---|
| 攻角偏移 | 截面扭转角偏离设计值 | 修正气动模型 |
| 效率衰减 | 扭转分布与升力不匹配 | 桨叶型面优化 |
| 载荷失衡 | 沿展向扭转梯度异常 | 刚度匹配 |
| 扭转滞后 | 扭转角落后于载荷变化 | 动态气动评估 |

扭转角的工程价值在于它把变形和气动连了起来。挥舞与摆振更多是整体运动与稳定性问题，扭转则直接改攻角。源文说 DIC 能生成桨叶全截面扭转分布云图，支撑桨叶型面优化、刚度匹配与气动性能升级——云图的价值在于分布，而不是某个截面的单点值。

<a id="chinese-section-10"></a>

## 同帧解算的理由与边界

| 项目 | 同帧解算 | 分开测量 |
|---|---|---|
| 相位关系 | 三角度相位可直接比对 | 对时误差混进耦合分析 |
| 时间基准 | 共用一套时间轴 | 各系统时钟不一致 |
| 空间基准 | 共用双目坐标系 | 坐标转换再引入误差 |
| 工况标签 | 同一条记录 | 需人工对齐 |

边界也要说清：DIC 给的是桨叶表面位移、转角与应变，桨叶内部应力与气动载荷读不到，整机升力、扭矩仍靠天平。视场装不下整副旋翼、表面特征保不住、光路受限，这三条不成立时，三角度解算就缺数据基础。若试验只关心整机载荷或单一截面的稳态挥舞幅值，铺大视场高速系统属于配置过剩。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定角度与风险点

明确本次要查哪条失效链：挥舞失稳、摆振隐患还是扭转滞后，据此定记录长度与工况表。

### 2. 布置桨叶表面

在桨叶表面制作散斑场或布置标记，重点确认截面区域的对比度与附着。

### 3. 标定与同帧核对

标定双目内外参与旋翼基准，接入同步触发，确认三角度出自同一帧。

### 4. 分风速分转速采集

按风速、转速逐档采集，让同一档位有足够长的连续记录。

### 5. 解算与趋势复核

解三角度时程与扭转分布云图，画趋势线，复核异常帧后归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里承担三角度与全域力学量的同步测量：高速相机同帧采集，双目重建与帧间匹配解算挥舞角、摆振角、扭转角，并输出桨叶全域位移、应变与振动形变，可生成全截面扭转分布云图；兼容开口与闭口、低速与高速工况，标定完成后可连续批量测试。成立条件：视场能装下关注的桨叶区域，表面特征在高速旋转下可追踪，双目基准与标定稳定，帧率与曝光满足频率与相位的分辨需要。

边界要摆在前面：只查整机载荷或桨毂力，测力天平更直接，再加全场光学测量就是多余；只查单一截面的稳态挥舞幅值，单点位移传感足够，大视场不必要；若目标是扭转滞后这类动态细节，帧率与表面特征跟不上，这套配置也不划算。三角度同帧解算真正值钱的场景，是挥舞、摆振、扭转的耦合关系需要逐帧对照的时候。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么挥舞角非要看频率和相位，幅值不够吗？

幅值只说明摆得多大。挥舞失稳往往先在频率漂移与相位突变上露头，幅值失控是结果。要在不同风速、转速下识别失稳特征、区分受迫与自激，频率和相位缺一不可。

### 摆振角的动态阻尼是怎么从图像里得到的？

靠全域点位的动态比对：同一批标记或散斑在连续帧中的偏移量构成时程，从偏移的收敛或发散趋势里量化阻尼特性，再结合转速分档判断高速工况有没有隐患。

### 扭转角的滞后和梯度，单点传感器为什么测不到？

滞后是时间上的不同步，梯度是空间上的分布，两者都要求同一截面多点、同一时刻成像。单点传感器只有一条时程，既拼不出截面分布，也看不出各截面谁先谁后。

<a id="chinese-section-14"></a>

## 结语

挥舞、摆振、扭转，三个角度各管一条失效链：挥舞管上下方向的失稳与共振，摆振管旋转平面内的阻尼与传动负载，扭转管截面攻角与升力分布。它们对测量的要求也不同——频率、趋势、分布——所以方案设计要先想清楚查哪条链，再定帧率、记录长度与视场。DIC 把三者放进同一帧、同一坐标基准，让耦合关系可以被逐帧比对。至于要不要上，回到那句：只测载荷或稳态单点，配置就该减。

<a id="chinese-section-15"></a>

## 参考资料

[高速 3D-DIC 技术用于重型机翼旋翼风洞试验高精度动态参数测量](https://www.xtop3d.com/faqdetail/gsdiczxxy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Flap, lead-lag and torsion: what each rotor angle shows and which failure it tracks

## Contents

- [Executive answer](#english-section-1)
- [Three angles, three failure chains](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Flap angle: amplitude, frequency, phase](#english-section-4)
- [Flap instability: from gust to resonance](#english-section-5)
- [Lead-lag angle: offset, trend, damping](#english-section-6)
- [Lead-lag risk: uneven load and drive stress](#english-section-7)
- [Torsion angle: lag and gradient deformation](#english-section-8)
- [Torsion consequences: attack, efficiency, load](#english-section-9)
- [Why same-frame solving, and its boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Flap, lead-lag and torsion look like three angles, yet each carries a different failure chain. Flap needs amplitude, vibration frequency and fluctuation pattern to expose instability across wind and rotational speeds. Lead-lag needs offset and trend to quantify dynamic damping and high-speed risk. Torsion needs full-section twist distribution, lag and gradient deformation, because it shifts angle of attack and lift. DIC solves all three in the same frame and adds displacement, strain and vibration data.

<a id="english-section-2"></a>

## Three angles, three failure chains

| Angle | Observable | Failure risk |
|---|---|---|
| Flap | Amplitude, frequency, pattern | Instability, resonance, excess weight |
| Lead-lag | Offset, trend, damping | Uneven load, drive stress |
| Torsion | Twist, lag, gradient | Attack drift, efficiency loss |

The three chains start and end differently. Flap starts with airflow fluctuation and ends at resonance and weight; lead-lag starts with in-plane offset and ends at drive-train load and instability; torsion starts with small section twist and ends at attack and lift. Judging one risk with another angle's metric is the usual mistake.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Flap amplitude, frequency | High frame rate, long record | Amplitude, frequency, pattern |
| Lead-lag trend, damping | Full-field comparison | Offset, trend |
| Torsion distribution | Speckle field matching | Section twist contours |
| Three angles together | One frame, one reference | Consistent phase |
| Continuous runs | Batch after calibration | Cross-speed comparison |

The three ask different things of capture: flap needs frame rate and record length, lead-lag an unbroken series, torsion sections resolved in the field. One setup balances field size, frame rate and surface quality.

<a id="english-section-4"></a>

## Flap angle: amplitude, frequency, phase

| Quantity | Question it answers | If missing |
|---|---|---|
| Amplitude | How large the swing is | Load ripple unquantified |
| Frequency | How fast, near resonance? | Forced and self-excited mixed |
| Phase | How it aligns with speed, gust | Coupling unreadable |

Flap is read through amplitude, frequency and phase: amplitude gives size, frequency pace, phase ties motion to speed and airflow. Heavy rotors carry large inertia and high loads, so modest gusts excite large swings; peak-only records miss early signs, since frequency drift and phase jumps come first.

<a id="english-section-5"></a>

## Flap instability: from gust to resonance

Flap instability builds in steps. A gust excites a swing, the swing changes local angle of attack and load, the load enlarges the swing, and at some wind and speed combination the response no longer settles. Reading that process needs comparable records across speeds: one reference, one record length, one set of solving settings. Damping optimisation, resonance suppression and lightweight design depend on frequency and waveform.

<a id="english-section-6"></a>

## Lead-lag angle: offset, trend, damping

| Quantity | Question it answers | If missing |
|---|---|---|
| Offset | How far it moved in plane | Load imbalance unclear |
| Trend | Converging or diverging? | Risk not flagged early |
| Dynamic damping | How fast it settles | High-speed stability unknown |

Lead-lag is read through offset, trend and dynamic damping. With strong inertia, an offset produces uneven blade loading and abnormal drive-train load, and instability grows with speed. DIC compares full-field points to solve offset and trend, then quantifies damping. A hub measurement gives the result; offset is the cause.

<a id="english-section-7"></a>

## Lead-lag risk: uneven load and drive stress

Lead-lag risk rarely erupts in a single run; it accumulates as speed steps up. A diverging trend means damping cannot hold the motion, a converging one suggests stability. Contact sensors return a few discrete amplitudes, so no trend line and no damping figure. Flap and lead-lag also excite each other, so both records must share a frame.

<a id="english-section-8"></a>

## Torsion angle: lag and gradient deformation

| Quantity | Question it answers | If missing |
|---|---|---|
| Section twist | How much one section twisted | Attack change miscalculated |
| Torsion lag | Does twist follow load | Dynamic aerodynamics distorted |
| Gradient | How twist varies along span | Shape tuning lacks basis |

Torsion is read through full-section twist, torsion lag and gradient deformation. Small elastic twist changes angle of attack and lift distribution, costing aerodynamic efficiency and unbalancing load. Heavy-load runs bring torsion lag and gradient deformation, with sections out of step along the span. Contact measurement misses such detail: it demands spatial distribution and temporal following at once.

<a id="english-section-9"></a>

## Torsion consequences: attack, efficiency, load

| Consequence | How it shows in data | Engineering use |
|---|---|---|
| Attack shift | Section twist departs from design | Aerodynamic model correction |
| Efficiency loss | Twist mismatched with lift | Shape optimisation |
| Load imbalance | Abnormal spanwise gradient | Stiffness matching |
| Torsion lag | Twist trails load change | Dynamic aerodynamic review |

Torsion links deformation to aerodynamics. Flap and lead-lag are mostly rigid motion and stability; torsion changes attack directly. Twist contour maps matter for the distribution, not one section value: they support shape optimisation, stiffness matching and aerodynamic tuning.

<a id="english-section-10"></a>

## Why same-frame solving, and its boundaries

| Aspect | Same-frame solving | Separate measurement |
|---|---|---|
| Phase | Angles compared directly | Alignment error enters coupling |
| Time base | One shared time axis | Clocks disagree |
| Space base | One stereo frame | Extra coordinate transforms |
| Condition label | One record | Manual matching |

Boundaries are plain: DIC reads surface displacement, rotation and strain, not internal stress or aerodynamic load, so lift and torque come from a balance. If the field cannot hold the rotor, features cannot hold, or optical access is limited, solving lacks its data base. For load-only or steady single-section flap goals, the wide-field setup is redundant.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Pick angles and risk points

Decide which chain to examine, flap instability, lead-lag risk or torsion lag, then set record length.

### 2. Prepare blade surfaces

Apply a speckle field or markers, checking contrast and adhesion around blade sections.

### 3. Calibrate and check same-frame

Calibrate stereo parameters to the rotor reference, connect triggers, confirm angles share one frame.

### 4. Step wind and speed

Capture at each wind and speed step, keeping records long enough.

### 5. Solve and review trends

Solve angle histories and twist contours, plot trends, reject bad frames, archive.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC measures three angles and full-field mechanics together: high-speed cameras capture one frame, stereo reconstruction and frame matching solve flap, lead-lag and torsion, the same run yields displacement, strain and vibration data and twist contour maps, with batch runs after calibration. Conditions: field covers the blades, features track at speed, calibration is stable, frame rate resolves frequency and phase.

Boundaries first: for whole-aircraft load or hub force a balance is more direct and an optical setup is superfluous; for a steady single-section flap amplitude a single-point sensor suffices; for torsion lag, a frame rate that cannot keep up makes the setup poor value. Same-frame solving earns its cost where coupling among three angles must be compared frame by frame.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do flap angles need frequency and phase, not just amplitude?

Amplitude only gives swing size. Flap instability shows first as frequency drift and phase jumps, with runaway amplitude as the result. Separating forced from self-excited motion needs both.

### How is dynamic damping obtained for lead-lag from images?

Through full-field comparison: marker or speckle offsets across frames form a history; converging or diverging trends quantify damping at each speed step.

### Why can a single-point sensor not see torsion lag and gradient?

Lag is a time offset, gradient a spatial distribution; both need several points on one section at one instant. A single-point sensor gives one history, no section distribution.

<a id="english-section-14"></a>

## Conclusion

Flap, lead-lag and torsion each guard a failure chain: vertical instability and resonance, in-plane damping and drive-train load, section attack and lift. Their demands differ, frequency, trend, distribution, so pick the chain before fixing frame rate, record length and field. DIC puts all three in one frame, so coupling is comparable. For load-only or steady single-point goals, trim the setup.

<a id="english-section-15"></a>

## References

[High-speed 3D-DIC for heavy rotor wind tunnel tests](https://www.xtop3d.com/faqdetail/gsdiczxxy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
