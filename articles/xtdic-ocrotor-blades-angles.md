# 挥舞、摆振、扭转：旋翼三个角度各自反映什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 旋翼桨叶上的角度不止一个，每个角度都对应一类力学问题。这篇把挥舞、摆振、扭转拆开讲，再看它们怎么和全场形变拼在一起。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三个角度为何要一起看](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [挥舞角：竖向摆动的幅值、频率与相位](#chinese-section-4)
- [摆振角：旋转平面内的失稳与阻尼](#chinese-section-5)
- [扭转角：动态扭转与攻角](#chinese-section-6)
- [三个角度的平面与指向](#chinese-section-7)
- [全场形变：把角度放回桨叶](#chinese-section-8)
- [四类因素如何影响角度可信度](#chinese-section-9)
- [边界：角度能读，力学量读不到](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

旋翼桨叶薄壁柔性，贴在表面的接触式传感器会改局部刚度与气动外形，测点也拼不出沿展向的连续分布。DIC 用非接触成像，从叶根到叶尖同步解出全场位移与转角，落到三组角度上：挥舞角看绕挥舞铰的竖向摆动，幅值、频率、相位对应悬停与前飞下的挥舞振动、共振边界和疲劳载荷；摆振角看旋转平面内的前后摆动，用来识别摆振失稳、评估桨毂阻尼、排查高速下的动载荷放大；扭转角看各截面的动态扭转，直接对应气动攻角沿展向的实时变化，是洞壁干扰修正与气动弹性耦合分析的核心参数。再加上展向、弦向的全场形变云图，四类数据互相印证。角度本身好读，前提是散斑、标定、环境光与帧率曝光四关都过去。

<a id="chinese-section-2"></a>

## 三个角度为何要一起看

旋翼的难，不在某一个角度难算，而在于三个角度同时变、还互相牵动。挥舞绕着挥舞铰上下摆，摆振在旋转平面里前后摆，扭转让剖面迎角沿展向改变，三者叠在高速旋转、薄壁柔性、大形变的桨叶上。接触式测点只能贴在有限位置，还会改局部刚度与气动外形；要看清这些角度随展向怎么分布、相位怎么错开，就得用非接触的全场成像，一次拍到叶根到叶尖。换句话说，三角度像一套坐标系里的三个方向，拆开测容易对不上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 非接触保留边界 | 双目成像、不贴传感器 | 原刚度与气动外形不变 |
| 三角度同步 | 高帧频采集、转角解算 | 挥舞、摆振、扭转 |
| 沿展向分布 | 视场覆盖叶根到叶尖 | 扭转梯度、形变差异 |
| 高速跟踪 | 鲁棒散斑匹配 | 追踪瞬态运动 |
| 稳态标定 | 标定外参复用 | 亚角级转角、微米级位移 |

三组角度不是三套设备各测各的，而是同一批图像解出来的。视场先罩住叶根到叶尖，帧率与快门按转速定，散斑要经得住大形变，算法要能在高转速下稳稳追踪桨叶的瞬态运动。闭口风洞做稳态标定时，双目系统还要能给出亚角级转角与微米级位移。

<a id="chinese-section-4"></a>

## 挥舞角：竖向摆动的幅值、频率与相位

| 项目 | 内容 |
|---|---|
| 读什么 | 绕挥舞铰竖向摆动 |
| 三要素 | 幅值、频率、相位 |
| 评什么 | 悬停、前飞下的挥舞振动 |
| 再往前 | 共振边界、疲劳载荷 |

挥舞角是绕挥舞铰的竖向摆动，幅值告诉你摆多大，频率告诉你摆得快不快，相位告诉你它和旋转周期差多少。这三项放在一起，才能判断悬停或前飞状态下挥舞振动处在什么水平，离共振边界还有多远，以及载荷循环多少次会累成疲劳。只看幅值容易被转速和工况骗过去，频率与相位才是识别共振和预估疲劳的关键。

<a id="chinese-section-5"></a>

## 摆振角：旋转平面内的失稳与阻尼

| 项目 | 内容 |
|---|---|
| 方向 | 旋转平面内前后摆动 |
| 关注 | 摆振失稳 |
| 评估 | 桨毂阻尼特性 |
| 排查 | 高速旋转下的动载荷放大 |

摆振角是桨叶在旋转平面内的前后摆动。它和挥舞不在一个平面里，别把两者混成同一个量：挥舞上下，摆振前后。摆振角主要用来识别摆振失稳，评估桨毂阻尼能不能把这些摆动压住，还要排查高速旋转下动载荷是否被放大。摆振响应一旦和转速、桨毂阻尼对不上，往往意味着动稳定性有问题，这类信息单点应变片很难完整给出。

<a id="chinese-section-6"></a>

## 扭转角：动态扭转与攻角

| 项目 | 内容 |
|---|---|
| 读什么 | 各截面动态扭转角 |
| 直接对应 | 气动攻角沿展向实时变化 |
| 用于 | 洞壁干扰修正 |
| 用于 | 桨叶气动弹性耦合分析 |

扭转角是桨叶各截面的动态扭转角，它最直接地连着气动攻角：剖面扭多少，当地实际攻角就变多少，而且沿展向还不一样。正因为这条链路短，扭转角成了洞壁干扰修正的核心参数——闭口段的洞壁阻塞与诱导上洗改变了入流，攻角跟着变，扭转角会如实记下来；它也是桨叶气动弹性耦合分析的核心参数，弯曲与扭转互相带动，靠单点测点看不清沿展向的扭转梯度。配合全场的亚角级转角输出，展向每一段的扭转差异都能分辨。

<a id="chinese-section-7"></a>

## 三个角度的平面与指向

| 角度 | 所在平面 | 主要指向 |
|---|---|---|
| 挥舞角 | 竖直方向绕挥舞铰 | 挥舞振动、共振、疲劳 |
| 摆振角 | 旋转平面内前后 | 失稳、桨毂阻尼、动载荷 |
| 扭转角 | 各截面相对转动 | 动攻角、洞壁修正、气弹耦合 |

三个角度各有各的平面，也各有各的指向。挥舞与摆振都是整片桨叶的刚体式摆动，扭转则是剖面相对剖面的转动，量纲上都是角，物理含义差得远。读数时把三者分开归档，再回到同一时间轴上看相位，才能发现振动、失稳和攻角变化之间是怎么互相引动的。

<a id="chinese-section-8"></a>

## 全场形变：把角度放回桨叶

| 项目 | 内容 |
|---|---|
| 输出 | 展向、弦向形变云图 |
| 反映 | 结构弹性变形 |
| 支撑 | 载荷重构 |
| 支撑 | 气动弹性耦合机理分析 |

全场形变是同步拿到的展向、弦向形变云图，它把三个角度放回桨叶的空间位置里。单看角度，知道桨叶摆了多少、扭了多少；叠上云图，才知道哪一段先变形、变形沿展向怎么累积、弦向哪个区域最吃劲。这些信息用于结构弹性变形评估、载荷重构和气动弹性耦合机理分析，也能反过来检查角度解算有没有异常。叶根到叶尖的位移与转角分布一次给全，沿展向的扭转梯度和形变差异就有了依据。角度和形变对不上时，先查散斑与标定，别急着下结论。

<a id="chinese-section-9"></a>

## 四类因素如何影响角度可信度

| 因素 | 对角度的影响 |
|---|---|
| 散斑 | 颗粒、对比度、附着力不足会掉斑断档 |
| 标定 | 标定板精度、视场覆盖、相机姿态定重建 |
| 环境光 | 折射率脉动、内壁反光、照明不匀引入噪声 |
| 帧率与曝光 | 快门不足造成运动模糊，角度解算变粗 |

四类因素里，散斑决定能不能连续追，标定决定追出来的角度准不准，环境光和帧率曝光决定数据稳不稳。掉斑造成断档，运动模糊让叶片边缘和散斑一起糊，角度解算精度跟着掉。大视场下还要盯远场衰减；开口段加重复采样压脉动，闭口段先把标定板覆盖全视场、把稳定照明和光学屏蔽做足。

<a id="chinese-section-10"></a>

## 边界：角度能读，力学量读不到

三组角度能读，不等于旋翼的全部力学量都能读。DIC 拿到的是桨叶表面的位移与转角，桨毂内部的载荷、杆系受力、桨叶剖面的弯矩与剪力要靠天平、应变片或载荷重构去推，角度只是入口。散斑在高速旋转和大形变下会掉，掉点帧只能剔除或靠重复采样补；快门不够时运动模糊先把小角度抹平，扭转角尤其吃亏。洞壁干扰修正也需要对照工况，单靠一组闭口数据分不出哪部分攻角变化来自洞壁。把边界写在前面，才不会把全场角度当成所有问题的答案。角度之外的东西，交给别的传感器更省事。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确要读的角度

按试验目的定挥舞、摆振、扭转里哪几项是重点，列清转速、姿态与工况。

### 2. 桨叶制斑与视场布置

薄壁桨叶表面做高对比、附着牢的散斑，双目视场罩住叶根到叶尖。

### 3. 标定与基准固定

标定板覆盖全视场，记录相机外参，固定支架与观察窗，换段前确认未动。

### 4. 按转速设置采集

帧率与快门跟着转速走，开口段加重复采样，闭口段先做稳态标定采集。

### 5. 解算三角度与形变

同步解算挥舞、摆振、扭转与全场形变，查跟踪连续性，剔除掉点帧后归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把三个角度放在一张全场图里看，是 XTDIC 三维全场应变测量系统在这类试验里最实在的贡献：相机不碰桨叶，靠散斑匹配追踪高速旋转中的瞬态运动，同一批图像解出挥舞、摆振、扭转角，再叠加展向、弦向形变云图，叶根到叶尖的分布一次拿到。成立条件有三条：桨叶散斑附着牢、对比度够，视场与景深罩住全桨叶，帧率与快门跟得上目标转速；闭口稳态标定时还要有覆盖全视场的标定，才能输出亚角级转角与微米级位移。边界也摆在这里：只想看一个稳态总距角，或桨毂阻尼、动载荷已有编码器、应变片和天平给出可信读数，再上三角度全场解算就多余，不划算；散斑反复脱落、反光压不住，或者转速高到快门追不上，角度照样读不稳。先确定要回答哪个力学问题，再决定读几个角。

<a id="chinese-section-13"></a>

## 常见问答

### 挥舞角和摆振角都是角度，能不能只测一个？

不建议省。两者一个在竖直平面、一个在旋转平面，指向的失效模式不同：挥舞连着振动、共振与疲劳，摆振连着失稳、桨毂阻尼与动载荷放大，单测一个会漏掉另一类问题。

### 扭转角为什么被说成洞壁干扰修正的核心参数？

因为扭转角直接对应气动攻角沿展向的实时变化。闭口段的洞壁阻塞与诱导上洗改变入流，攻角变化会落在各截面的扭转上，DIC 记下这些扭转，就为量化洞壁干扰、修正试验数据提供了依据。

### 有了三个角度，还需要全场形变吗？

需要。角度描述整片桨叶摆了多少、扭了多少，形变云图回答哪一段先变形、载荷沿展向怎么分布。角度加形变才能做载荷重构与气动弹性耦合分析，只看角度会丢掉空间分布。

<a id="chinese-section-14"></a>

## 结语

三个角度，说的是三件不同的事：挥舞管竖直方向的振动与疲劳，摆振管旋转平面里的失稳与动载荷，扭转管剖面攻角与气弹耦合。它们都长在薄壁柔性桨叶上，靠接触式测点既贴不全也贴不真，只能交给非接触的全场成像。读角度之前先问清楚要回答哪个问题，再决定要不要把展向、弦向的形变云图一起拿上。

<a id="chinese-section-15"></a>

## 参考资料

[开口与闭口风洞旋翼 DIC 测量方案](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Flap, lead-lag and torsion: what each rotor angle reveals

## Contents

- [Executive answer](#english-section-1)
- [Why the three angles belong together](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Flap angle: amplitude, frequency and phase](#english-section-4)
- [Lead-lag angle: instability and hub damping](#english-section-5)
- [Torsion angle: dynamic twist and angle of attack](#english-section-6)
- [Planes and targets of the three angles](#english-section-7)
- [Full-field deformation: putting angles back on the blade](#english-section-8)
- [Four factors behind angle credibility](#english-section-9)
- [Boundaries: angles read, loads do not](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Rotor blades are thin-walled and flexible; bonded sensors alter local stiffness and shape while sampling a few points. DIC images the blade without contact and solves root-to-tip displacement and rotation in three angles. Flap covers vertical swing about the hinge, where amplitude, frequency and phase indicate vibration, resonance margin and fatigue. Lead-lag covers fore-aft motion in the rotation plane, identifying instability, hub damping and dynamic load rise. Torsion tracks section twist, hence spanwise angle of attack, central to wall correction and aeroelastic coupling.

<a id="english-section-2"></a>

## Why the three angles belong together

The hard part is not one angle; all three move at once and pull on each other. Flap swings about the hinge, lead-lag in the rotation plane, and torsion changes section incidence along the span, all on a fast, thin, flexible, deforming blade. Bonded points sit sparsely and change local stiffness. Spanwise distribution and phase offset call for non-contact full-field imaging.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Untouched boundary | Stereo, no bonded sensor | Stiffness, shape kept |
| Three angles together | High rate, angle solving | Flap, lead-lag, torsion |
| Spanwise distribution | Field covers root to tip | Twist gradient, differences |
| Tracking at speed | Robust speckle matching | Transient motion tracked |
| Steady calibration | Calibration reused | Sub-degree angle, micron shift |

All three angles come from one image set. Frame root to tip, set rate and exposure by speed, make speckle survive large deformation, and track transient motion at high speed. Steady closed-section calibration also needs sub-degree angles and micron displacement.

<a id="english-section-4"></a>

## Flap angle: amplitude, frequency and phase

| Item | Content |
|---|---|
| Reads | Swing about flap hinge |
| Three values | Amplitude, frequency, phase |
| Evaluates | Hover, forward-flight vibration |
| Extends to | Resonance, fatigue |

Flap is vertical swing about the flap hinge. Amplitude says how far it swings, frequency how fast, and phase how far it sits from the rotation cycle. Together they show vibration level in hover or forward flight, margin to resonance, and cycles accumulating into fatigue. Amplitude alone misleads across speed and condition; frequency and phase identify resonance.

<a id="english-section-5"></a>

## Lead-lag angle: instability and hub damping

| Item | Content |
|---|---|
| Direction | Fore-aft swing in plane |
| Concern | Lead-lag instability |
| Evaluates | Hub damping |
| Checks | Load rise at speed |

Lead-lag is fore-aft swing in the rotation plane. Keep it apart from flap: flap moves up and down, lead-lag fore and aft. The angle identifies lead-lag instability, shows whether hub damping holds the swing down, and checks dynamic load growth at high speed. Disagreement with speed and damping points to stability trouble that sparse gauges rarely reveal.

<a id="english-section-6"></a>

## Torsion angle: dynamic twist and angle of attack

| Item | Content |
|---|---|
| Reads | Twist per section |
| Maps to | Spanwise incidence, real time |
| Used for | Wall correction |
| Used for | Aeroelastic coupling |

Torsion is the dynamic twist of each section, tied most directly to angle of attack: twist a section and local incidence changes, differently along the span. Because the link is short, torsion is central to wall interference correction: blockage and induced upwash shift inflow, incidence follows, and twist records it. It is equally central to aeroelastic coupling, where bending and twisting drive each other and single points miss the spanwise gradient.

<a id="english-section-7"></a>

## Planes and targets of the three angles

| Angle | Plane | Points to |
|---|---|---|
| Flap | Vertical about hinge | Vibration, resonance, fatigue |
| Lead-lag | Fore-aft in rotation plane | Instability, hub damping, load |
| Torsion | Section-to-section rotation | Incidence, wall correction, coupling |

Each angle has its own plane and target. Flap and lead-lag swing the whole blade like a rigid body, while torsion rotates sections against each other; both are angles, but their meaning differs widely. Archive the three separately, then align them on one time axis to see how vibration, instability and incidence changes drive one another.

<a id="english-section-8"></a>

## Full-field deformation: putting angles back on the blade

| Item | Content |
|---|---|
| Output | Spanwise, chordwise maps |
| Reflects | Elastic deformation |
| Supports | Load reconstruction |
| Supports | Aeroelastic coupling |

Full-field deformation is the spanwise and chordwise map captured alongside the angles, placing them back into blade space. Angles say how far the blade swings and twists; the map says which span deforms first, how deformation builds, and where chordwise load bites. This serves elastic deformation assessment, load reconstruction and aeroelastic coupling analysis, and checks angle solving too.

<a id="english-section-9"></a>

## Four factors behind angle credibility

| Factor | Effect on angles |
|---|---|
| Speckle | Weak size, contrast, adhesion drops out |
| Calibration | Target accuracy, coverage, pose set reconstruction |
| Ambient light | Index pulsation, reflection, uneven light add noise |
| Rate and exposure | Short exposure missing blurs, coarsens angles |

Speckle decides whether tracking continues, calibration whether solved angles are accurate, and light plus exposure whether data stay stable. Drop-out cuts the series; motion blur smears edge and speckle together and coarsens angles. Large fields watch far-field decay; open runs add repeated sampling, closed runs cover the field with the target and stabilize lighting and shielding.

<a id="english-section-10"></a>

## Boundaries: angles read, loads do not

Reading three angles does not read every mechanical quantity. DIC captures surface displacement and rotation; hub loads, linkage forces and section bending come from a balance, gauges or reconstruction, with angles as entry points. Speckle drops at speed and large deformation, and lost frames are dropped or covered by repeats. Short exposure flattens small angles first, torsion most of all. Wall correction also needs comparison conditions.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Decide which angles matter

Choose flap, lead-lag or torsion as focus, and list speed, attitude and conditions.

### 2. Apply blade speckle and set field

Apply high-contrast, well-adhered speckle on blades and frame root to tip.

### 3. Calibrate and lock datum

Cover the field with the target, record external parameters, lock mounts and window.

### 4. Set acquisition by speed

Match rate and exposure to speed; repeat runs open, steady frames first closed.

### 5. Solve angles and deformation

Solve three angles and deformation, check continuity, drop lost frames and archive.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Viewing three angles on one full-field map is the practical contribution of XTDIC: cameras never touch the blade, robust speckle matching follows transient motion at speed, and one image set yields all three angles plus deformation maps from root to tip. Conditions: stable speckle, a field and depth holding the blade, rate and exposure matching speed, and full-field calibration for sub-degree angles and micron displacement. Boundary: if one steady collective angle suffices, or hub damping and dynamic load already have trustworthy encoder, gauge and balance readings, three-angle solving is redundant and poor value; peeling speckle, uncontrolled reflection or speed beyond exposure still leaves angles unstable.

<a id="english-section-13"></a>

## Frequently asked questions

### Flap and lead-lag are both angles; can one be skipped?

Better not. One sits in the vertical plane, the other in the rotation plane, pointing to different failures: flap to vibration and fatigue, lead-lag to instability and dynamic load.

### Why is torsion called central to wall correction?

Torsion maps directly to spanwise angle of attack. Closed-section blockage and induced upwash shift inflow, and incidence changes appear as section twist, which supports wall-interference quantification and correction.

### With three angles measured, is full-field deformation still needed?

Yes. Angles say how far the blade swings and twists; deformation maps show which span deforms first and how load spreads. Together they support load reconstruction and coupling analysis; angles alone lose distribution.

<a id="english-section-14"></a>

## Conclusion

Three angles answer three questions: flap covers vertical vibration and fatigue, lead-lag covers instability and dynamic load, torsion covers section incidence and aeroelastic coupling. All live on a thin, flexible blade where bonded points sit sparsely and alter structure, so non-contact full-field imaging takes over. Ask what question needs answering first.

<a id="english-section-15"></a>

## References

[Open and closed wind tunnel rotor DIC measurement](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
