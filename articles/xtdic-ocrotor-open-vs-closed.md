# 自由射流与封闭回流：开口、闭口风洞的干扰机理差在哪

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 同一个旋翼放进开口段和闭口段，读到的扰动常常不是一回事。这篇只讲干扰机理：哪些来自流场本身，哪些来自壁面与光路。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两类流场的脾气差在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [开口段：自由射流的自由与噪声](#chinese-section-4)
- [闭口段：封闭回流的稳与约束](#chinese-section-5)
- [干扰怎么落到图像上](#chinese-section-6)
- [阻塞与上洗：闭口段读到的到底是什么](#chinese-section-7)
- [精度因素在两段里的权重](#chinese-section-8)
- [两类段的选型判断](#chinese-section-9)
- [边界：机理清楚不等于测得稳](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

开口段是自由射流，没有固壁夹持，洞壁阻塞极低，也没有固壁边界层挤压，适合大前进比、大姿态角；代价是射流易受环境扰动、流场噪声高，图像还会被杂光与气流折射率波动干扰。闭口段是封闭回流，湍流度低、风速均匀、重复性优异，多用于稳态气动标定、高速颤振与刚度测试；但洞壁阻塞与诱导上洗绕不开，腔体反光和光路折射率变化成了主要干扰。一个怕流场脏，一个怕壁面反。干扰不同，采集参数、屏蔽手段和重复采样次数就得跟着变。只做一组稳态标定、只看一个总距角，就不必为两段都配全套动态能力。

<a id="chinese-section-2"></a>

## 两类流场的脾气差在哪

| 对比项 | 开口段 | 闭口段 |
|---|---|---|
| 试验段形态 | 自由射流 | 封闭回流 |
| 洞壁阻塞 | 极低 | 明显存在 |
| 边界层 | 无固壁挤压 | 洞壁边界层作用 |
| 湍流与均匀性 | 扰动多，噪声高 | 湍流度低，风速均匀 |
| 重复性 | 受环境左右 | 试验重复性优异 |
| 典型用途 | 大前进比、大姿态角 | 稳态标定、高速颤振 |

两类段不是精度高低，而是约束相反。开口段拿掉边界，换来姿态与前进比的自由，代价是射流一直和周围空气交换；闭口段用洞壁稳住流场，换来低湍流度和重复性，代价是旋翼在被约束的空间里工作。一个像敞开的场地，一个像关着门的回流回路，风在里面的脾气自然不同。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 不改桨叶边界 | 双目非接触成像 | 保留原始刚度与外形 |
| 两段兼容 | 参数配置切换 | 开口动态、闭口稳态 |
| 角度形变同测 | 高帧频采集与解算 | 四类数据同轴输出 |
| 叶根到叶尖 | 视场覆盖全桨叶 | 展向分布与扭转梯度 |
| 高速冻结 | 快门与帧率匹配转速 | 压低运动模糊 |

配置要服务干扰机理，而不是堆参数。开口段的噪声来自流场和折射率，靠短曝光、稳照明和鲁棒散斑匹配；闭口段的反光来自腔壁，靠避开反射角和光学屏蔽。两段共用一套双目系统，差异落在采集参数、重复次数和外参复用上。

<a id="chinese-section-4"></a>

## 开口段：自由射流的自由与噪声

| 分类 | 表现 |
|---|---|
| 好处 | 无洞壁挤压，阻塞极低 |
| 好处 | 适合大前进比、大姿态角 |
| 代价 | 射流受扰，流场噪声高 |
| 代价 | 杂光与折射率波动进图像 |

自由射流的好处直接：没有洞壁夹着，大前进比、大姿态角都能吹，阻塞修正负担轻，边界层也不会贴着桨尖挤压流场，响应更接近开阔空间。代价也直接：射流一路和环境交换，噪声高，容易被门窗和人员走动影响；气流密度与温度的脉动改变折射率，光路被轻微扰动，图像上表现为特征漂移、边缘发虚。这些不是桨叶在动，却会被算法读成位移，采集时得先把非模型运动压下去。

<a id="chinese-section-5"></a>

## 闭口段：封闭回流的稳与约束

| 分类 | 表现 |
|---|---|
| 强项 | 湍流度低，风速均匀 |
| 强项 | 重复性优异，适合稳态标定 |
| 约束 | 洞壁阻塞、诱导上洗 |
| 干扰 | 腔体反光、光路折射率变化 |

闭口段的强项是稳。封闭回流让湍流度低、风速均匀，同一工况吹两次结果容易对上，重复性优异，稳态气动标定、高速颤振与刚度测试多放在这里；稳态也允许多帧采样，把随机噪声平掉。但封闭空间有两类麻烦：流场层面，洞壁阻塞改变桨叶附近流速，诱导上洗让入流偏离自由飞行，最终体现在载荷与形变上；光学层面，内壁、观察窗和金属件反光，亮斑或反光带扫过画面，腔体内光路折射率也随气流变化。前者是待量化的真实响应，后者才是要压掉的噪声。

<a id="chinese-section-6"></a>

## 干扰怎么落到图像上

| 干扰来源 | 开口段 | 闭口段 |
|---|---|---|
| 流场噪声 | 射流脉动，特征漂移 | 湍流度低，随机扰动小 |
| 折射率变化 | 射流与环境交换引起 | 腔体内光路变化引起 |
| 反光与杂光 | 试验间杂光、外部光源 | 内壁与观察窗反光 |
| 边界约束 | 无固壁挤压 | 洞壁阻塞、诱导上洗 |
| 对测量影响 | 噪声掩盖真实振动 | 反光被误读为位移 |

看清这张表，就知道两段不能共用一套采集思路。开口段的问题在信噪比，靠短曝光、强照明和重复采样平均随机扰动；闭口段的问题在假特征，靠遮光、挡板和观察角让壁面反光避开散斑。洞壁阻塞与诱导上洗不污染图像，只改变桨叶真实运动，靠对照试验和数据处理修正。

<a id="chinese-section-7"></a>

## 阻塞与上洗：闭口段读到的到底是什么

有人担心闭口段的洞壁阻塞让测量失真，这要拆开看。DIC 测的是桨叶表面位移与转角，旋翼在洞壁影响下的载荷、扭转与挥舞变化都如实出现在形变里，它记录的是旋翼在有洞壁环境里的真实运动，并没有被洞壁骗。要做的是把洞壁干扰从自由飞行响应里分离：改洞壁距离或风速做对照，用扭转角与展向形变的差值量化修正量，再反馈回数据。开口段没有这层约束，也没有那种低湍流度与重复性，两类数据可互为参照，这也是两类段不能只看一套数据的原因。

<a id="chinese-section-8"></a>

## 精度因素在两段里的权重

| 因素 | 开口段 | 闭口段 |
|---|---|---|
| 散斑 | 怕杂光与漂移 | 怕反光盖住散斑 |
| 标定 | 盯远场精度衰减 | 标定板覆盖全视场 |
| 环境光 | 折射率脉动为主 | 内壁反光为主 |
| 帧率与曝光 | 短曝光冻结高速 | 稳态可多帧平均 |

四类因素在两段的权重不同。开口段里，折射率脉动和杂光让散斑对比度波动，帧率与快门要留余量，角度和位移才不会糊；闭口段里，标定板精度、视场覆盖和相机姿态更关键，稳态标定要的就是亚角级转角、微米级位移。大视场还要盯住远场，标定板没盖到的边缘，重建误差会悄悄放大。

<a id="chinese-section-9"></a>

## 两类段的选型判断

| 判断项 | 开口段 | 闭口段 |
|---|---|---|
| 工况特征 | 大前进比、大姿态角 | 稳态、高速颤振、刚度 |
| 首要目标 | 动态探索、包线扩展 | 高精度标定、重复性 |
| 测量关注 | 挥舞、摆振、动态扭转 | 稳态扭转、形变、颤振 |
| 采集策略 | 短曝光、重复采样 | 稳态多帧、标定优先 |
| 主要风险 | 噪声被当成振动 | 反光被当成位移 |

选段跟着试验目的走。想看大姿态、大前进比下的挥舞和摆振响应，开口段更顺；做稳态气动标定、高速颤振与刚度测试，闭口段的低湍流度和重复性更靠得住。风险也要提前写进方案：开口段容易把噪声当振动，闭口段容易把反光当位移，还容易漏掉洞壁修正。

<a id="chinese-section-10"></a>

## 边界：机理清楚不等于测得稳

机理清楚只是定性，不等于每帧都能用。开口段的射流噪声和折射率脉动会持续污染图像，强扰动下只能靠重复采样做统计平均；闭口段的反光扫过散斑，相关匹配会丢点甚至给出假位移，遮光做不干净就只能降置信度。DIC 读的是表面运动，桨毂内部载荷、杆系受力和洞壁压力仍要天平与压力传感器补。大视场与微小位移是一对矛盾，叶尖入画不等于看清；高速下反光位置一直在变，散斑对比度也跟着起伏。镜头畸变能标定，窗口不干净、支架微动带来的漂移只能靠固定与复核去防。两段的干扰也不会互相抵消，混着吹只会让修正更麻烦。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 先定试验段与工况

定开口或闭口，列清前进比、姿态角与转速范围，写明白要测的角度与形变。

### 2. 铺散斑并布好视场

桨叶表面做高对比散斑，调双目视场，让叶根到叶尖完整入画。

### 3. 标定并锁住基准

标定板覆盖全视场，记录外参，固定支架与窗口，换段前确认没被碰动。

### 4. 按段设定采集参数

按转速配帧率与快门，开口段短曝光加重复采样，闭口段先做稳态多帧。

### 5. 解算、复核与归档

解算角度与全场形变，查跟踪连续性，剔除反光和噪声帧，按段归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在干扰这件事上，XTDIC 三维全场应变测量系统不改造流场，而是用非接触成像把桨叶真实运动从噪声里分出来：双目相机隔空拍散斑，同步解算挥舞、摆振、扭转与展向形变；采集参数按开口段强扰动或闭口段稳态标定分别配置，外参在两段切换时直接复用。成立条件有三条：桨叶散斑附着稳定，视场覆盖叶根到叶尖，快门与帧率能冻住目标转速下的角度变化。边界也清楚：只吹闭口段做稳态气动标定、已有应变片或天平读数可信时，再上一整套动态全场采集就属配置过剩，划不划算要先算清；散斑反复脱落、腔体反光压不住，或视场大到远场分辨率不够，加设备也换不回稳定角度。先分清干扰来自流场还是壁面，再决定配什么。

<a id="chinese-section-13"></a>

## 常见问答

### 开口段噪声高，是不是就测不准了？

不是。射流扰动引入的是随机图像噪声，靠高快门、强照明与鲁棒相关算法能压掉大部分脉动，强扰动工况再增加重复采样做统计平均，角度和位移仍可解算。

### 闭口段的洞壁阻塞与诱导上洗，DIC 能直接测到吗？

能，但不会以图像干扰的形式出现。洞壁效应体现在桨叶载荷与形变上，DIC 捕捉的是旋翼真实运动响应，可用于洞壁干扰量化与试验数据修正。

### 两段干扰来源不同，采集参数要分开配吗？

要。开口段重点在短曝光与重复采样，闭口段重点在稳态多帧与标定覆盖；标定完成后外参可复用，但参数配置应按段切换。

<a id="chinese-section-14"></a>

## 结语

开口段去掉边界，射流就自由，也更喧闹，折射率和杂光跟着来；闭口段加上边界，流场安静、重复性好，可反光和洞壁干扰也躲不掉。方案若只背结论不拆机理，换段后照样出图，却说不清哪部分变化来自桨叶、哪部分来自环境。先问干扰从哪来，再问传感够不够，最后才谈怎么配。配置跟着干扰走，才不会白花钱。

<a id="chinese-section-15"></a>

## 参考资料

[开口与闭口风洞旋翼 DIC 测量方案](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Free jet versus closed return: where the interference mechanisms differ

## Contents

- [Executive answer](#english-section-1)
- [How the two flows differ](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Open section: freedom and noise of a free jet](#english-section-4)
- [Closed section: stability and constraint of return flow](#english-section-5)
- [How interference reaches the image](#english-section-6)
- [Blockage and upwash: what the closed section really measures](#english-section-7)
- [Weight of accuracy factors in each section](#english-section-8)
- [Choosing the right section](#english-section-9)
- [Boundaries: clear mechanisms are not stable data](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The open section is a free jet with minimal wall blockage and no boundary-layer squeezing, suiting large advance ratios and attitude angles; its price is flow noise, stray light and index drift. The closed section is closed return flow with low turbulence, uniform speed and excellent repeatability, serving steady calibration, high-speed flutter and stiffness tests. Wall blockage and induced upwash remain; cavity reflection and path index changes dominate. One section is noisy flow, the other reflected walls, so settings must follow.

<a id="english-section-2"></a>

## How the two flows differ

| Item | Open section | Closed section |
|---|---|---|
| Test section | Free jet | Closed return |
| Wall blockage | Very low | Clearly present |
| Boundary layer | No wall squeezing | Wall boundary layer |
| Turbulence | Disturbed, noisy | Low, uniform speed |
| Repeatability | Environment dependent | Excellent |
| Typical use | Large advance ratio | Steady calibration, flutter |

The sections differ in constraints, not accuracy. The open section removes boundaries, trading stability for freedom. The closed section holds flow with walls, trading freedom for low turbulence and repeatability.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Untouched blade boundary | Non-contact stereo imaging | Stiffness, shape kept |
| Both sections | Parameter switching | Dynamic open, steady closed |
| Angles and deformation | High frame rate solving | Four data sets together |
| Root to tip | Field over whole blade | Spanwise twist gradient |
| Freeze at speed | Exposure matched to rate | Less motion blur |

Configuration serves the mechanism, not stacked specifications. Open noise comes from flow and index, answered by short exposure, stable light and robust correlation. Closed reflection comes from cavity walls, answered by avoiding reflection angles and shielding. Both share one stereo system; settings and repeat counts differ.

<a id="english-section-4"></a>

## Open section: freedom and noise of a free jet

| Type | Behavior |
|---|---|
| Benefit | No wall squeezing, low blockage |
| Benefit | Large advance ratio, large attitude |
| Cost | Jet disturbed, flow noise high |
| Cost | Stray light, index drift |

A free jet helps directly: without walls, large advance ratios and attitude angles are reachable and no boundary layer squeezes the tip. Cost is direct too: the jet exchanges with the room, noise is high and drafts matter. Density and temperature pulsations shift the refractive index, so features drift and correlation may read it as motion.

<a id="english-section-5"></a>

## Closed section: stability and constraint of return flow

| Type | Behavior |
|---|---|
| Strength | Low turbulence, uniform speed |
| Strength | Excellent repeatability, steady work |
| Constraint | Wall blockage, induced upwash |
| Disturbance | Cavity reflection, index drift |

The closed section is stable. Return flow keeps turbulence low and speed uniform, and repeated runs agree, so steady calibration, high-speed flutter and stiffness tests sit here. The enclosure brings two troubles. Wall blockage changes speed near the blade and induced upwash shifts inflow, both visible in load and deformation. Cavity walls, windows and metal reflect light, while path index drifts. The first is response; the second noise.

<a id="english-section-6"></a>

## How interference reaches the image

| Source | Open section | Closed section |
|---|---|---|
| Flow noise | Jet pulsation, feature drift | Low turbulence, small jitter |
| Index change | Jet and room exchange | Cavity path change |
| Reflection | Room light, external lamps | Wall and window reflection |
| Boundary constraint | No wall squeezing | Wall blockage, upwash |
| Effect on data | Noise masks true vibration | Reflection read as motion |

One setting fits neither. Open problems live in signal-to-noise, answered by short exposure, strong lighting and repeated sampling. Closed problems are false features, answered by shading, baffles and viewing angle so reflection misses speckle. Blockage and upwash do not pollute images; they change real motion and are corrected by comparison runs.

<a id="english-section-7"></a>

## Blockage and upwash: what the closed section really measures

A common worry is that wall blockage distorts DIC data. DIC measures blade surface displacement and rotation, and load, torsion and flap changes caused by walls appear faithfully in deformation. It records a rotor inside a walled environment, not a fooled camera. Separation is the real task: vary wall distance or speed, quantify correction from torsion and spanwise differences, and feed it back. The open section lacks both constraint and repeatability.

<a id="english-section-8"></a>

## Weight of accuracy factors in each section

| Factor | Open section | Closed section |
|---|---|---|
| Speckle | Stray light and drift | Reflection covering speckle |
| Calibration | Watch far-field decay | Target covers full field |
| Ambient light | Index pulsation | Wall reflection |
| Rate and exposure | Short exposure freezes motion | Steady frames averaged |

The four factors weigh differently. In the open section, index pulsation and stray light make contrast fluctuate, so rate and exposure need margin before angles blur. In the closed section, target accuracy, coverage and camera pose matter more, because steady calibration needs sub-degree angles and micron displacement. Large fields must watch far regions.

<a id="english-section-9"></a>

## Choosing the right section

| Check | Open section | Closed section |
|---|---|---|
| Condition type | Large advance ratio, attitude | Steady, flutter, stiffness |
| Main goal | Dynamic exploration | Precise calibration, repeatability |
| Focus data | Flap, lead-lag, dynamic torsion | Steady torsion, deformation |
| Strategy | Short exposure, repeated runs | Steady frames, calibration first |
| Main risk | Noise taken as vibration | Reflection taken as motion |

Choice follows test purpose. For flap and lead-lag response at large attitude, the open section is smoother; for steady calibration, high-speed flutter and stiffness, the closed section is more dependable. Risks: open runs mistake noise for vibration, closed runs mistake reflection for motion.

<a id="english-section-10"></a>

## Boundaries: clear mechanisms are not stable data

Clear mechanisms qualify the problem, not every frame. Open noise and index pulsation persist, so disturbance is averaged over repeats, not cleaned from one frame. Closed reflection over speckle drops points or fakes displacement; poor shading lowers confidence. DIC reads surface motion only; hub loads and wall pressure need a balance or pressure sensors.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix section and conditions

Decide open or closed, list advance ratio, attitude and speed range, and state required angles.

### 2. Apply speckle and set field

Apply high-contrast speckle on blades and frame the stereo field from root to tip.

### 3. Calibrate and lock datum

Cover the field with the target, record external parameters, and lock mounts and window.

### 4. Set parameters by section

Match rate and exposure to speed; repeat runs open, steady frames first closed.

### 5. Solve, review and archive

Solve angles and deformation, check tracking continuity, drop bad frames and archive by section.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC does not modify flow; it separates real blade motion from noise by non-contact imaging. Stereo cameras view speckle and solve flap, lead-lag, torsion and spanwise deformation, with settings for open or closed runs and parameters reused across sections. Conditions: stable speckle, a full field, exposure freezing target speed. Boundary: with only closed-section steady calibration and trustworthy strain-gauge or balance data, a full dynamic setup is excess and poor value; peeling speckle, uncontrolled reflection or weak far-field resolution negate it.

<a id="english-section-13"></a>

## Frequently asked questions

### High noise in the open section means inaccurate data?

No. Jet disturbance adds random image noise, pressed down by short exposure, strong lighting and robust correlation; disturbed runs add repeated sampling.

### Can DIC measure closed-section blockage and upwash directly?

Yes, though not as image disturbance. Wall effects appear in blade load and deformation; DIC captures the real rotor response for wall-interference quantification and correction.

### Should acquisition settings be configured separately?

Yes. Open runs favor short exposure and repeated sampling; closed runs favor steady frames and full-field calibration. Parameters are reused; settings switch by section.

<a id="english-section-14"></a>

## Conclusion

The sections differ because one removes boundaries and the other trades freedom for stability. Without boundaries the jet is free but loud; with boundaries the flow is quiet but reflection and wall effects remain. Ask where interference comes from, whether sensors suffice, then how to configure.

<a id="english-section-15"></a>

## References

[Open and closed wind tunnel rotor DIC measurement](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
