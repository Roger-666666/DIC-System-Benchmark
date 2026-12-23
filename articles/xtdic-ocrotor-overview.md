# 开口还是闭口：旋翼风洞 DIC 测量怎么兼顾两类试验段

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 旋翼风洞试验里，开口段和闭口段的流场脾气完全不同，一套接触式传感器很难两边都顾上。这篇把两段差异、四类测量数据、四类精度因素和标定复用讲清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两类试验段的流场差异](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [四类测量数据](#chinese-section-4)
- [四类精度影响因素](#chinese-section-5)
- [标定复用与工况切换](#chinese-section-6)
- [测量成立的前提](#chinese-section-7)
- [硬件布置思路](#chinese-section-8)
- [边界：读不到与做不稳的部分](#chinese-section-9)
- [一次吹风里分清两类段](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

旋翼风洞是直升机与大型无人机气动、气动弹性、结构动力学研究的地面依据。开口段是自由射流，洞壁阻塞极低，适合大前进比、大姿态角；闭口段封闭回流，湍流度低、风速均匀，适合稳态标定与高速颤振。两类段对测量系统的要求相反：开口怕环境扰动和折射率波动，闭口怕腔体反光和洞壁诱导上洗。接触式传感器贴在薄壁柔性桨叶上会改局部刚度与气动外形，测点稀疏还拼不出展向分布。DIC 用非接触成像，一次拿到叶根到叶尖的位移与转角，挥舞、摆振、扭转与全场形变同轴输出；两段切换时外参可复用，标定不必重来。如果只测一个稳态总距角，或已有编码器、应变片能给出可信读数，这套配置就是多余的。

<a id="chinese-section-2"></a>

## 两类试验段的流场差异

| 维度 | 开口段 | 闭口段 |
|---|---|---|
| 流场形态 | 自由射流 | 封闭回流 |
| 阻塞与边界层 | 阻塞极低，无固壁挤压 | 洞壁阻塞，诱导上洗 |
| 湍流与均匀性 | 易受环境扰动，噪声高 | 湍流度低，风速均匀 |
| 典型任务 | 大前进比、大姿态角 | 稳态标定、高速颤振 |

两段差异不是哪个更高级，而是干扰来源不同。开口段的主要噪声来自射流本身和周边环境，气流折射率还会波动；闭口段的主要噪声来自壁面和腔体反光，光路折射率同样在变。测量方案若只按其中一段调好，换段之后往往还能出图，但角度和位移已经掺进了新的系统误差。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 非接触保留边界 | 双目成像、不贴传感器 | 不改桨叶刚度与外形 |
| 挥舞、摆振、扭转 | 高帧频采集、转角解算 | 三角度及相位 |
| 叶根到叶尖分布 | 视场覆盖全桨叶 | 展向位移与形变 |
| 两段兼容 | 参数配置、外参复用 | 开口动态、闭口稳态 |
| 高频动态 | 足够快门与帧率 | 压低运动模糊 |

配置堆得高不等于测得准。双目视场要同时罩住叶根和叶尖，快门要冻住高速旋转的桨尖，散斑要经得住大形变，三者缺一不可。开口段的强扰动靠高快门、强光照明和鲁棒相关算法压，闭口段的反光靠入射角与稳定照明避；如果只按帧率挑相机，视场和景深不够，叶尖照样算丢。

<a id="chinese-section-4"></a>

## 四类测量数据

| 数据 | 看什么 | 用途 |
|---|---|---|
| 挥舞角 | 绕挥舞铰竖向摆动的幅值、频率、相位 | 悬停前飞挥舞振动、共振边界、疲劳载荷 |
| 摆振角 | 旋转平面内前后摆动角度 | 摆振失稳、桨毂阻尼、动载荷放大 |
| 扭转角 | 各截面动态扭转角 | 动攻角展向变化、洞壁干扰修正、气弹耦合 |
| 全场形变 | 展向、弦向形变云图 | 结构弹性变形、载荷重构 |

四个量里，挥舞和摆振都是角度，但一个在竖直平面、一个在旋转平面，相位关系不能混；扭转角直接连着气动攻角，是洞壁干扰修正和气动弹性分析最敏感的一项。全场形变像一张底图，把角度放回桨叶空间位置里看，载荷沿展向怎么分布、哪一段先出现大变形，比单点读数清楚得多。

<a id="chinese-section-5"></a>

## 四类精度影响因素

| 因素 | 作用方式 | 处理 |
|---|---|---|
| 散斑 | 颗粒尺度、对比度、附着力影响匹配 | 优化工艺，防掉斑断档 |
| 标定 | 标定板精度、视场覆盖、相机姿态 | 覆盖全视场，控制远场衰减 |
| 环境光 | 开口折射率脉动、闭口内壁反光 | 光学屏蔽与稳定照明 |
| 帧率与曝光 | 转速越高要求帧率与快门越高 | 快门不足会造成运动模糊 |

这四项里，散斑和标定决定能不能测，环境光和曝光决定测得稳不稳。散斑一旦在高速旋转或大形变下脱落，相关计算就断档，后面算法再好也接不回来；大视场测量还要盯住远场区域的精度衰减，标定板覆盖不到的地方，重建误差会悄悄放大。帧率不够或快门偏长，叶片边缘先糊，角度解算跟着偏。

<a id="chinese-section-6"></a>

## 标定复用与工况切换

开口段和闭口段来回切换时，重新布测点是最费时间的一步。DIC 的相机位置和标定参数在两段间可以复用，切换工况只需改参数配置，不必反复拆装传感器、重新找基准。标定复用有个前提：相机支架、镜头和窗口位置在换段时没有被动过；只要动过，外参就得重新标，不能拿旧参数硬套。把这一条守住，多工况对比的周期能明显缩短。开口与闭口切换越频繁，复用带来的收益越大；反过来，只吹一个试验段、只做一组工况时，复用就谈不上价值。

<a id="chinese-section-7"></a>

## 测量成立的前提

| 前提 | 说明 | 缺了会怎样 |
|---|---|---|
| 散斑稳 | 颗粒、对比度、附着力够 | 高速旋转掉斑，数据断档 |
| 视场全 | 叶根到叶尖都在画面内 | 展向分布缺段 |
| 标定准 | 标定板精度与视场覆盖够 | 三维重建偏，远场更差 |
| 帧率够 | 快门与帧率匹配转速 | 运动模糊，角度失准 |
| 光路净 | 避开反光与强扰动 | 特征被盖住，匹配失败 |

五条前提是串联的，哪一条松动都会以噪声大的面貌出现。视场全但标定板没覆盖远场，远场精度仍然会掉；散斑附着力差，换段后振动一大就掉块；光路不干净，开口段的反光或闭口段的腔体反射会把散斑盖住。试验前逐条核对，比事后加算法省事。

<a id="chinese-section-8"></a>

## 硬件布置思路

| 环节 | 做法 |
|---|---|
| 试验段确认 | 先定开口还是闭口，列清姿态与转速 |
| 散斑与视场 | 桨叶表面做散斑，调视场覆盖叶根至叶尖 |
| 标定 | 标定板覆盖全视场，记录外参与远场精度 |
| 采集 | 按工况设帧率与快门，开口段加重复采样 |
| 复核 | 查跟踪连续性，掉点帧剔除，按段归档 |

实施顺序不能反：先定试验段和工况，再决定视场与帧率，最后才谈采样重复次数。开口段的强扰动适合多采几组做统计平均，闭口段的稳态标定则要把标定板和坐标系先固定好；两种段的采集节奏不同，混在同一套参数里往往两边都不讨好。

<a id="chinese-section-9"></a>

## 边界：读不到与做不稳的部分

DIC 读的是桨叶表面位移与转角，桨毂内部载荷、杆系受力、洞壁压力分布都读不到，需要天平、压力传感器补。开口段的射流噪声和闭口段的反光会持续污染图像，强扰动下只能靠重复采样降噪，不能指望单帧干净。大视场和微小位移是一对矛盾，叶尖看得见不一定看得清；高转速下叶片表面反光位置一直在变，散斑对比度也会波动。镜头畸变可以标定，但窗口不干净、支架微动带来的漂移，只能靠固定和复核去防。

<a id="chinese-section-10"></a>

## 一次吹风里分清两类段

| 判断项 | 开口段 | 闭口段 |
|---|---|---|
| 主要干扰 | 射流噪声、折射率脉动 | 腔体反光、洞壁阻塞 |
| 测量重点 | 大姿态、动态挥舞与摆振 | 稳态标定、高速颤振、刚度 |
| 采集策略 | 高快门、重复采样 | 标定优先、稳态多帧 |
| 常见误判 | 把噪声当真实振动 | 把反光当成位移 |

最容易犯的错，是把段的干扰记到模型头上。开口段里图像抖动、特征点漂移，有时是折射率在变，不是桨叶真的在抖；闭口段里内壁反光扫过画面，相关算法可能把它当成纹理，算出虚假位移。分清来源再定采样策略，比一味提高帧率有用。把这些判断写进试验大纲，采集时按段切换参数，比事后从数据里猜干扰来源靠谱得多。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认试验段与工况

定开口或闭口，列清前进比、姿态角与转速范围，明确要测的角度与形变。

### 2. 制作散斑并布置视场

桨叶表面做高对比散斑，调双目视场，让叶根到叶尖完整入画。

### 3. 标定并固定基准

标定板覆盖全视场，记录外参，固定支架与窗口，换段前确认未被碰动。

### 4. 设定采集参数

按转速设帧率与快门，开口段加重复采样，闭口段先做稳态标定采集。

### 5. 解算与复核

解算三角度与形变场，检查跟踪连续性，剔除掉点帧，按试验段归档结果。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在两段旋翼试验里承担非接触的全场运动与形变测量：双目相机隔空拍摄桨叶散斑，解算挥舞、摆振、扭转与展向形变，标定结果在开口、闭口切换时可复用，一套设备同时照顾动态探索和稳态标定。成立条件有三：桨叶能做出稳定附着的散斑，双目视场覆盖叶根到叶尖，快门和帧率足以冻住高转速下的角度变化。边界同样直接：只关心单一稳态总距或桨毂载荷，已有编码器、应变片或天平能给出可信读数时，上全场 DIC 就不必要；散斑在高速下反复脱落、观察窗反光无法控制，或者视场大到远场分辨率不够，配置再多也换不回稳定角度。两段兼容不等于任何试验都值得上，先看量、再看工况，最后才配设备。

<a id="chinese-section-13"></a>

## 常见问答

### 一套系统真的能兼顾开口和闭口吗？

可以按段改参数配置，开口段走强扰动动态采集，闭口段走稳态标定；标定完成后外参保留，工况切换不用重来，但支架动过就得重标。

### 开口气流折射率波动会不会带偏角度？

会有影响。气流扰动引入图像噪声，靠高快门、强照明和鲁棒相关算法压掉大部分脉动，强扰动工况再加重复采样做统计平均。

### 闭口段的洞壁阻塞会不会让测量失真？

DIC 测的是旋翼真实运动响应，洞壁效应体现在桨叶载荷与形变上，系统直接捕捉这些响应，可用于洞壁干扰量化和试验数据修正。

<a id="chinese-section-14"></a>

## 结语

旋翼风洞的难，在于桨叶又薄又软、转得又快，开口和闭口还各有一套干扰。DIC 的价值是把接触式测点换成整幅画面的位移与转角，让挥舞、摆振、扭转和全场形变落在同一套坐标里。要不要上，先问三个问题：测的是不是全场分布，转速和姿态是否超出单点传感器的响应，散斑和视场能不能在试验段里稳住。答案清楚，配置自然清楚。

<a id="chinese-section-15"></a>

## 参考资料

[开口与闭口风洞旋翼 DIC 测量方案](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Open or closed: how DIC covers both rotor wind tunnel sections

## Contents

- [Executive answer](#english-section-1)
- [Flow differences between the two sections](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Four measured quantities](#english-section-4)
- [Four accuracy factors](#english-section-5)
- [Calibration reuse and condition switching](#english-section-6)
- [Premises for a valid measurement](#english-section-7)
- [Hardware layout approach](#english-section-8)
- [Boundaries: what cannot be read](#english-section-9)
- [Telling the two sections apart in one campaign](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A rotor wind tunnel is the ground reference for helicopter and large UAV aerodynamics, aeroelasticity and structural dynamics. The open section is a free jet with low wall blockage, for large advance ratios and attitude; the closed section is a closed return with low turbulence, for steady calibration and flutter. Bonded gauges alter blade stiffness and miss spanwise detail. DIC returns tip-to-root displacement and rotation, with flap, lead-lag, torsion and deformation on one axis, and calibration reused across sections. Premises are stable speckle, full field and enough frame rate; for one steady collective angle or trusted encoder data, the setup is redundant.

<a id="english-section-2"></a>

## Flow differences between the two sections

| Aspect | Open section | Closed section |
|---|---|---|
| Flow form | Free jet | Closed return |
| Blockage | Very low | Wall blockage, upwash |
| Turbulence | Ambient noise | Low turbulence, uniform |
| Typical task | Large advance ratio | Steady calibration, flutter |

The difference is not which section is better, but where disturbance comes from. The open section suffers jet noise and a fluctuating refractive index; the closed section suffers wall reflections and a drifting optical path index. A setup tuned for one still images the other, with fresh systematic error.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Non-contact boundary | Stereo imaging, no bonded sensor | Blade stiffness untouched |
| Three angles | High frame rate, angle solving | Flap, lead-lag, torsion |
| Root-to-tip | Field over whole blade | Spanwise distribution |
| Both sections | Parameters, calibration reuse | Dynamic open, steady closed |
| Fast motion | Short exposure, matched rate | Less blur |

Stacked specifications do not buy accuracy. The stereo field must hold root and tip, exposure must freeze the fast tip, and speckle must survive large deformation. Open-section disturbance yields to short exposure, strong lighting and robust correlation; closed-section reflection is avoided by incidence angle and steady lighting. Frame rate alone leaves field or depth short.

<a id="english-section-4"></a>

## Four measured quantities

| Data | What it reads | Use |
|---|---|---|
| Flap angle | Amplitude, frequency, phase | Flap vibration, resonance, fatigue |
| Lead-lag angle | Fore-aft swing | Instability, hub damping, load rise |
| Torsion angle | Dynamic twist per section | Angle of attack, wall correction, coupling |
| Deformation | Spanwise and chordwise maps | Elastic deformation, load reconstruction |

Flap lies in the vertical plane and lead-lag in the rotation plane, so their phases must not mix. Torsion links directly to aerodynamic angle of attack and is most sensitive for wall correction and aeroelastic analysis. The deformation map shows where load concentrates and which span deforms first.

<a id="english-section-5"></a>

## Four accuracy factors

| Factor | Mechanism | Treatment |
|---|---|---|
| Speckle | Particle size, contrast, adhesion | Better process, prevent drop-out |
| Calibration | Target accuracy, coverage, pose | Cover full field, limit far-field decay |
| Ambient light | Index fluctuation, wall reflection | Optical shielding, stable lighting |
| Rate and exposure | Higher speed needs shorter exposure | Short exposure, matched rate |

Speckle and calibration decide whether measurement is possible; light and exposure decide whether it stays stable. Once speckle peels at speed, correlation breaks. Large-field tests must watch far-field decay where the target never reached, and long exposure blurs the blade edge first.

<a id="english-section-6"></a>

## Calibration reuse and condition switching

Switching sections, the slowest step is re-placing sensors. DIC keeps camera position and calibration, so switching only changes parameters instead of dismantling gauges. Reuse requires mounts, lenses and window to stay fixed; if they move, external parameters need recalibration. This shortens multi-condition campaigns.

<a id="english-section-7"></a>

## Premises for a valid measurement

| Premise | Explanation | If missing |
|---|---|---|
| Stable speckle | Size, contrast, adhesion adequate | Drop-out at speed, gaps |
| Complete field | Root to tip inside frame | Spanwise data missing |
| Accurate calibration | Target covers whole field | Biased reconstruction, worse far-field |
| Enough frame rate | Exposure and rate matched | Motion blur, wrong angles |
| Clean path | Reflection and disturbance avoided | Features masked, matching fails |

The premises work in series; any loose item appears as noisy data. Calibration that misses the far region still loses far-field accuracy; weak adhesion peels as vibration rises; a dirty path lets glare mask speckle.

<a id="english-section-8"></a>

## Hardware layout approach

| Stage | Practice |
|---|---|
| Section choice | Decide open or closed, list attitude and speed |
| Speckle and field | Apply speckle, frame root to tip |
| Calibration | Target covers field, record external parameters |
| Acquisition | Set rate and exposure, repeat open |
| Review | Check continuity, drop bad frames, archive |

Order matters: fix section and conditions, then field and frame rate, then repeats. The disturbed open section suits repeated sampling for averaging; the closed section wants target and frame locked before steady calibration. The two rhythms do not fit one parameter set.

<a id="english-section-9"></a>

## Boundaries: what cannot be read

DIC reads blade surface displacement and rotation. Hub loads, linkage forces and wall pressure need a balance or pressure sensors. Jet noise and cavity reflection keep polluting images; strong disturbance is averaged down over repeats, not removed from one frame. Large field and small displacement conflict: a visible tip is not always resolved. At speed, reflection moves across the blade and speckle contrast fluctuates. Lens distortion can be calibrated, but a dirty window or drifting mount must be fixed and re-checked.

<a id="english-section-10"></a>

## Telling the two sections apart in one campaign

| Check | Open section | Closed section |
|---|---|---|
| Main disturbance | Jet noise, index fluctuation | Cavity reflection, wall blockage |
| Focus | Large attitude, flap and lead-lag | Steady calibration, flutter, stiffness |
| Acquisition | Short exposure, repeated sampling | Calibration first, steady frames |
| Common misread | Noise taken as vibration | Reflection taken as displacement |

The commonest mistake is blaming the model for the section's disturbance. In the open section, marker drift may come from a changing refractive index, not blade motion; in the closed section, a reflection may be read as texture and turned into false displacement. Identify the source before setting the sampling strategy.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm section and conditions

Decide open or closed, list advance ratio, attitude and speed, and state required outputs.

### 2. Prepare speckle and field

Apply high-contrast speckle on blades and frame stereo field so root and tip both fit.

### 3. Calibrate and lock datum

Cover the field with the target, record external parameters, keep mounts and window untouched.

### 4. Set acquisition parameters

Set frame rate and exposure by speed, repeat in open section, calibrate steady first in closed.

### 5. Solve and review

Solve angles and deformation, check tracking continuity, drop bad frames and archive by section.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC serves non-contact motion and deformation measurement in both rotor sections: stereo cameras view blade speckle and solve flap, lead-lag, torsion and spanwise deformation; calibration is reused across sections, covering dynamic exploration and steady calibration. Three conditions hold: stable speckle, a stereo field covering root to tip, and exposure and frame rate freezing angle changes at speed. Where only one steady collective or hub load matters and an encoder, strain gauge or balance reads reliably, a full-field setup is unnecessary; where speckle peels, window reflection cannot be controlled, or far-field resolution falls short, more hardware restores no stable angle.

<a id="english-section-13"></a>

## Frequently asked questions

### Can one system really serve open and closed sections?

Parameters change per section: disturbed dynamic acquisition open, steady calibration closed. Calibration is retained after the switch, though a moved mount needs recalibration.

### Does refractive-index fluctuation in the open jet bias angles?

Yes. Flow disturbance adds image noise, pressed down by short exposure, strong lighting and robust correlation, plus repeated sampling for averaging.

### Does wall blockage in the closed section distort measurement?

DIC measures real rotor motion. Wall effects appear in blade load and deformation, which the system captures directly for wall correction.

<a id="english-section-14"></a>

## Conclusion

Rotor wind tunnels are hard because blades are thin, flexible, fast and disturbed. DIC replaces contact points with a full-frame field of displacement and rotation, placing flap, lead-lag, torsion and deformation in one frame. Ask three questions first: is the quantity a field rather than a point, do speed and attitude exceed single-point sensors, and can speckle and field hold inside the section.

<a id="english-section-15"></a>

## References

[Open and closed wind tunnel rotor DIC measurement](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
