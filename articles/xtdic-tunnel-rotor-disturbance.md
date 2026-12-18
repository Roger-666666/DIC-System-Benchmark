# 开口气流与闭口反光：旋翼测量里的两类干扰怎么压

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 开口风洞吹的是自由射流，画面在抖；闭口风洞流场稳，洞壁和桨叶表面却在反光。两类干扰来源不同，压法也不同，但都冲着同一件事去：亚角级与微米级还能不能维持。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两类干扰的来源不同](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [开口风洞：气流扰动怎么进画面](#chinese-section-4)
- [闭口风洞：腔体反光从哪来](#chinese-section-5)
- [干扰怎么落到角度与位移上](#chinese-section-6)
- [精度是维持出来的](#chinese-section-7)
- [采集参数与照明怎么配](#chinese-section-8)
- [现场怎么判断干扰已经压住](#chinese-section-9)
- [边界与不适用](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

旋翼风洞测量的干扰，大体分两类：开口风洞的自由射流带来气流扰动，图像会抖、信噪比会降；闭口风洞流场稳定，却要面对洞壁与桨叶表面的腔体反光，高光会把表面特征吃掉。源文说这套系统可抵抗开口风洞气流扰动与闭口风洞腔体反光干扰，在低速到跨超声速工况下维持亚角级与微米级精度。关键词是维持：精度不是标定一次就锁死的，吹风过程中的照明变化、支架微振、转速切换都会把它拉低。压干扰的办法，一半在成像与采集参数，一半在试验现场的组织。

<a id="chinese-section-2"></a>

## 两类干扰的来源不同

| 干扰类型 | 主要来源 | 直接后果 |
|---|---|---|
| 气流扰动 | 开口风洞自由射流 | 图像抖动、信噪比下降 |
| 腔体反光 | 闭口风洞洞壁与桨叶表面 | 高光吃掉表面特征 |
| 旋转模糊 | 桨叶高速扫过视场 | 边缘拖影 |
| 结构振动 | 强载荷与共振 | 相机与支架微动 |

前两类是源文点名的，后两类是它们在不同试验段里的伴随物。气流扰动和反光看似无关，作用点却一样：都在削弱桨叶表面特征的对比度与稳定性。特征一弱，帧间匹配就跳点，角度与位移跟着偏。所以压干扰的目标不是把画面拍好看，而是让特征在每一帧里都可靠。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置要点 | 落到结果 |
|---|---|---|
| 抗气流扰动 | 稳定支架、短曝光、多帧统计 | 角度时程稳定 |
| 抗腔体反光 | 控制照明角度、抑制高光 | 表面特征连续 |
| 抗旋转模糊 | 高帧率与同步触发 | 桨叶边缘清晰 |
| 多工况精度 | 低速到跨超声速一套基准 | 亚角级、微米级 |
| 连续批量测试 | 标定后连续采集 | 减少人工干预 |

配置要围绕特征来定：曝光短一点，抖动在单帧里留下的位移就小；照明角度偏一点，高光就离开桨叶关键区域；帧率与触发跟得上，旋转模糊就不会糊掉截面。每一项都不复杂，难的是在吹风过程中同时守住。

<a id="chinese-section-4"></a>

## 开口风洞：气流扰动怎么进画面

| 扰动来源 | 画面上的表现 | 压制方向 |
|---|---|---|
| 自由射流脉动 | 边缘抖动、纹理漂移 | 短曝光冻结单帧 |
| 环境气流 | 低频晃动、亮度起伏 | 多帧统计取稳 |
| 支架受气流冲击 | 相机整体微动 | 刚性安装与基准复核 |
| 特征随气流变形 | 匹配窗口错位 | 稳健匹配与窗口调整 |

开口风洞没有封闭壁面，气流阻塞小、边界层干扰弱，这是它的优点；代价是测量更容易受环境气流干扰。对旋翼测量来说，桨叶本身在高速旋转，气流扰动再叠上去，画面里同时有真实运动与干扰抖动。短曝光把单帧冻住，多帧统计把随机抖动平均掉，两者配合，才能把真实摆动从扰动里分出来。

<a id="chinese-section-5"></a>

## 闭口风洞：腔体反光从哪来

| 反光来源 | 出现位置 | 压制方向 |
|---|---|---|
| 洞壁反射 | 视场背景与边缘 | 控制照明角度与遮挡 |
| 桨叶表面高光 | 前缘与曲面转折处 | 抑制高光、调整入射角 |
| 观察窗反射 | 光路经过的窗面 | 光路布局避开反射角 |
| 多光源叠加 | 整幅画面亮度不均 | 照明布局与曝光匹配 |

闭口风洞流场封闭、湍流度低、风速稳定，适合做高精度测试；但腔体里到处是会反光的表面，桨叶曲面在旋转中还会不断改变高光位置。反光的麻烦在于它是移动的：这一帧高光在桨叶中段，下一帧可能就跑到前缘，匹配窗口跟着失效。压制思路是让照明角度与观测角度错开，把高光赶出关键区域，再靠匹配算法的稳健性兜底。

<a id="chinese-section-6"></a>

## 干扰怎么落到角度与位移上

| 干扰 | 误差形式 | 数据里的表现 |
|---|---|---|
| 图像抖动 | 随机位移叠加 | 时程毛刺、重复性差 |
| 高光饱和 | 局部特征丢失 | 截面扭转解算断点 |
| 运动模糊 | 边缘位置偏移 | 角度幅值被低估 |
| 支架微动 | 基准漂移 | 系统性偏置 |

不同干扰留下的痕迹不一样，这也是现场判断的依据。随机抖动表现为时程毛刺，重复采集对不上；高光饱和表现为局部断点，往往集中在某一截面；运动模糊让幅值整体偏低；支架微动则给出系统性偏置，换工况也消不掉。分清是哪一种，才知道该调曝光、调照明还是查支架。

<a id="chinese-section-7"></a>

## 精度是维持出来的

| 精度目标 | 依赖条件 | 松动后的表现 |
|---|---|---|
| 亚角级角度 | 标定稳定、特征连续、帧率够 | 角度漂移或跳变 |
| 微米级位移 | 像素覆盖合理、照明均匀 | 小位移被噪声淹没 |
| 全工况一致 | 一套基准、同一批参数 | 不同工况不可比 |
| 连续批量 | 标定后流程不被打断 | 中途重标、数据分段 |

源文把精度写成亚角级与微米级，但这两个词背后是一串条件：标定要稳，特征要连续，帧率与曝光要匹配转速，像素覆盖要合理，照明要均匀。任何一项松动，精度就往下掉一档。所谓维持，就是在吹风全程把这些条件看住，而不是在报告里补一句精度指标。

<a id="chinese-section-8"></a>

## 采集参数与照明怎么配

曝光、帧率、照明三者是联动的。曝光短，单帧抖动小，但进光量少，得靠照明补；照明强，反光风险上来，又得改角度或加遮挡；帧率提高，抓得住高频，存储与光照压力也跟着涨。配的时候先定转速与要看的频率，再定帧率；先定关键截面在哪，再定照明从哪打。开口工况优先保曝光，闭口工况优先控反光，这是两条不同的起手式。源文提到系统兼容开口、闭口与低速、高速各类风洞工况，兼容的前提是这些参数能按工况切换，而不是一套参数打天下。

<a id="chinese-section-9"></a>

## 现场怎么判断干扰已经压住

| 判断项 | 合格表现 | 不合格先查 |
|---|---|---|
| 重复性 | 同工况多次采集吻合 | 气流扰动、支架 |
| 特征连续性 | 关键截面全程有匹配 | 高光、曝光 |
| 时程平滑度 | 毛刺在可接受范围 | 曝光、触发 |
| 基准稳定 | 静止基准点不漂 | 安装、标定 |

现场判断不需要复杂设备，靠重复性与静止基准点就能看出大半。同一工况连采几次，时程叠不上，先怀疑气流与支架；关键截面断断续续，先查高光与曝光；静止基准点在漂，先查安装与标定。把这几项做成吹风前的检查清单，比事后修数据省事得多。

<a id="chinese-section-10"></a>

## 边界与不适用

边界有三条：光路进不去试验段，或观察窗反光无法避开，成像质量撑不起亚角级与微米级，方案不成立；桨叶表面特征在高速旋转与气流冲刷下保不住，角度与应变解算会断档；视场装不下整副旋翼，只能退回分区，多支桨叶同步性打折。需求边界也要说：只测整机升力、扭矩或桨毂载荷，测力天平更直接，抗干扰做得再好也属于配置过剩；只关心稳态单点挥舞幅值，单点传感够用，不必为它配一套大视场高速系统。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判定试验段类型

确认是开口还是闭口，列出主要干扰来源与工况表。

### 2. 预设采集参数

按转速与关注频率定帧率，按关键截面位置定曝光与照明角度。

### 3. 布置表面特征

在桨叶表面制作散斑场或布置标记，确认关键截面在预期照明下对比清楚。

### 4. 试吹与干扰排查

低转速试吹，检查重复性、特征连续性与基准稳定，逐项压干扰。

### 5. 正式采集与复核

按工况连续采集，复核时程毛刺、断点与漂移，异常帧单独标注。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里的定位，是在干扰存在的前提下把数据做稳：高速相机短曝光冻结桨叶，稳定安装与基准复核压住抖动，照明角度与稳健匹配压住高光，系统可抵抗开口风洞气流扰动与闭口风洞腔体反光干扰，在低速到跨超声速工况下维持亚角级与微米级精度；同步解算挥舞、摆振、扭转三类角度并输出位移、应变与振动形变，标定完成后可连续批量测试。成立条件：光路能进试验段且避开反射角，桨叶表面特征在旋转中可追踪，标定与安装稳定，帧率与曝光匹配转速。

边界也要摆明：只测整机载荷或桨毂力，天平更直接，为抗干扰配一套全场光学系统就是多余；只测稳态单点挥舞幅值，单点传感足够，大视场不必要；若反光或气流扰动强到特征始终保不住，再好的匹配算法也只是在噪声里找信号，这套配置不划算。它真正值钱的地方，是既要三角度又要全域变形、还要在开口或闭口工况里连续跑的时候。

<a id="chinese-section-13"></a>

## 常见问答

### 开口风洞的抖动，靠提高帧率能压住吗？

帧率解决的是拍得到，不是拍得稳。抖动要靠在单帧里缩短曝光、在多帧里做统计，再把支架与基准稳住；帧率再高，曝光长了照样糊、照样抖。

### 闭口风洞反光主要出现在哪，怎么避开？

多在洞壁、观察窗和桨叶曲面转折处。做法是让照明与观测角度错开，必要时遮挡或调整光源位置，把高光赶出关键截面；再靠稳健匹配兜底，但别指望算法去救饱和的画面。

### 亚角级和微米级精度，吹风过程中靠什么维持？

靠标定稳定、特征连续、帧率与曝光匹配转速、照明均匀这几条同时成立。任何一条在吹风中松动，精度就掉档，所以要在试吹阶段就把它们逐项查一遍。

<a id="chinese-section-14"></a>

## 结语

开口与闭口，干扰的名字不同，本质都是让桨叶表面特征变得不可靠：气流让它在帧间抖，反光让它在局部丢。压干扰的思路也就两条：在成像上把单帧冻住、把高光赶走，在流程上把支架、标定与基准看住。亚角级与微米级不是写在参数表上的承诺，是这些条件在吹风全程同时成立的结果。要不要为旋翼配这套抗干扰能力，回到需求本身：要三角度与全域数据就值得，只要整机载荷或单点幅值，就该把配置减下来。

<a id="chinese-section-15"></a>

## 参考资料

[高速 3D-DIC 技术用于重型机翼旋翼风洞试验高精度动态参数测量](https://www.xtop3d.com/faqdetail/gsdiczxxy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Open-jet airflow and closed-section reflection: taming two disturbances in rotor tests

## Contents

- [Executive answer](#english-section-1)
- [Two disturbance families with different sources](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Open section: how airflow enters the image](#english-section-4)
- [Closed section: where cavity reflection comes from](#english-section-5)
- [How disturbance reaches angles and displacement](#english-section-6)
- [Accuracy is maintained, not declared](#english-section-7)
- [Matching capture settings and lighting](#english-section-8)
- [Checking on site that disturbance is controlled](#english-section-9)
- [Boundaries and poor fits](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Disturbance in rotor tunnel tests falls into two families: an open section's free jet shakes the image and lowers signal quality, while a closed section's stable flow brings cavity reflection off walls and blades, where highlights eat surface features. The system resists both and holds sub-arc-second and micrometre accuracy from low speed to trans-supersonic conditions. The word is holding: lighting changes, mount vibration and speed switching pull accuracy down during a run.

<a id="english-section-2"></a>

## Two disturbance families with different sources

| Disturbance | Main source | Direct effect |
|---|---|---|
| Airflow | Open-section free jet | Image shake, lower signal quality |
| Cavity reflection | Walls and blade surfaces | Highlights eat features |
| Rotation blur | Fast blades across the view | Edge smearing |
| Structural vibration | Strong load and resonance | Camera and mount micro-motion |

The first two are named in the source; the last two accompany them in either section. Airflow and reflection look unrelated yet act on the same point: they weaken the contrast and stability of blade surface features. Weak features make frame matching jump, and angles and displacement drift with it.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Airflow resistance | Stable mount, short exposure | Steady angle histories |
| Reflection control | Lighting angle, highlight suppression | Continuous features |
| Blur control | High frame rate, sync trigger | Sharp blade edges |
| Accuracy across runs | One reference, all speeds | Sub-arc-second, micrometre |
| Batch testing | Capture after calibration | Less manual work |

Configuration follows the features. Shorter exposure leaves less shake per frame; a shifted lighting angle moves highlights off key areas; adequate frame rate stops blur smearing a section. Holding all at once is the hard part.

<a id="english-section-4"></a>

## Open section: how airflow enters the image

| Source | On the image | Direction |
|---|---|---|
| Free-jet pulsation | Edge shake, texture drift | Short exposure |
| Ambient airflow | Sway, brightness ripple | Frame statistics |
| Mount under jet load | Whole-camera micro-motion | Rigid mount, reference checks |
| Feature moving with flow | Mismatched windows | Robust matching, window tuning |

An open section has no enclosing wall, so blockage is small and boundary-layer interference weak; the price is sensitivity to ambient airflow. For a rotor, rotation and disturbance stack in one image. Short exposure freezes one frame, frame statistics average shake; together they separate real flap from disturbance.

<a id="english-section-5"></a>

## Closed section: where cavity reflection comes from

| Reflection source | Where | Direction |
|---|---|---|
| Wall reflection | Background and edges | Lighting angle, shading |
| Blade highlights | Leading edge, curves | Highlight control, incidence |
| Window reflection | Windows on the path | Path avoids reflection angle |
| Overlapping sources | Uneven brightness | Lighting layout, exposure |

A closed section has enclosed flow, low turbulence and steady speed, which suits precision work; but the cavity is full of reflective surfaces, and blade curvature keeps moving the highlight. Mid-blade in one frame, leading edge the next, breaking the matching window. Shift lighting away from viewing angles.

<a id="english-section-6"></a>

## How disturbance reaches angles and displacement

| Disturbance | Error form | In the data |
|---|---|---|
| Image shake | Random displacement | Spikes, poor repeatability |
| Highlight saturation | Local features lost | Gaps in section twist |
| Motion blur | Edge position shifted | Amplitude underestimated |
| Mount micro-motion | Reference drift | Systematic offset |

Each disturbance leaves a different trace, which is how to diagnose it on site. Random shake gives spikes that fail to repeat; saturation gives local gaps on one section; blur lowers amplitude; mount motion gives a systematic offset across conditions. Identify the type before tuning.

<a id="english-section-7"></a>

## Accuracy is maintained, not declared

| Target | Depends on | When it slips |
|---|---|---|
| Sub-arc-second angles | Stable calibration, continuous features | Angle drift or jumps |
| Micrometre displacement | Sensible pixel footprint, even light | Small motion buried in noise |
| Cross-run consistency | One reference, one parameter set | Runs not comparable |
| Batch continuity | Undisturbed flow after calibration | Recalibration, split data |

Sub-arc-second and micrometre stand on a chain: stable calibration, continuous features, frame rate and exposure matched to speed, sensible pixel footprint, even lighting. Let one slip and accuracy drops a grade. Holding means watching these through the run.

<a id="english-section-8"></a>

## Matching capture settings and lighting

Exposure, frame rate and lighting move together. Short exposure cuts shake but admits less light, so lighting compensates; stronger lighting raises reflection risk, so angle or shading changes; higher frame rate catches fast components but raises storage demand. Open sections prioritise exposure, closed sections reflection control.

<a id="english-section-9"></a>

## Checking on site that disturbance is controlled

| Check | Passes when | Inspect first |
|---|---|---|
| Repeatability | Repeated runs agree | Airflow, mount |
| Feature continuity | Key sections matched throughout | Highlights, exposure |
| History smoothness | Spikes within limits | Exposure, trigger |
| Reference stability | Static points do not drift | Mounting, calibration |

Site checks need no elaborate equipment: repeatability and static reference points reveal most. If repeated runs do not overlay, suspect airflow and mount; if key sections drop in and out, check highlights; if static points drift, check mounting and calibration.

<a id="english-section-10"></a>

## Boundaries and poor fits

Three boundaries: if optical access is blocked or window reflection cannot be avoided, image quality cannot support sub-arc-second and micrometre results; if blade features cannot survive rotation and airflow, angle and strain break; if the field cannot hold the rotor, segments return and synchrony is discounted. Demand matters too: for lift, torque or hub load a balance is more direct and anti-disturbance optics is redundant; for a steady single-point amplitude, one sensor suffices.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Identify the section type

Confirm open or closed, and list main disturbance sources and conditions.

### 2. Preset capture parameters

Set frame rate from speed and frequency, exposure and lighting angle from key sections.

### 3. Prepare surface features

Apply a speckle field or markers on blades; confirm key sections read clearly under expected lighting.

### 4. Trial run and disturbance sweep

Run at low speed; check repeatability, feature continuity and reference stability, fixing each item.

### 5. Capture and review

Capture conditions continuously; review spikes, gaps and drift, flagging bad frames separately.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC keeps data stable while disturbance is present: short exposure freezes blades, stable mounting suppresses shake, lighting angle and robust matching suppress highlights, resisting open-section airflow and closed-section reflection, holding sub-arc-second and micrometre accuracy across speeds while solving three angles. Conditions: optical access avoids reflection angles, blade features track, calibration stays stable, frame rate matches speed.

Boundaries: for whole-aircraft load or hub force a balance is more direct and an anti-disturbance optical setup is superfluous; for a steady single-point amplitude one sensor suffices; if reflection keeps features from holding, matching searches noise, poor value. It earns its keep where three angles, full-field deformation and continuous runs are all required.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a higher frame rate suppress open-section shake?

Frame rate decides whether the blade is caught, not whether the frame is steady. Shake needs shorter exposure, frame statistics and a stable mount; long exposure shakes at any rate.

### Where does reflection appear, and how is it avoided?

Mostly on walls, windows and curved blade turns. Offset lighting from viewing angles, shade or move sources to push highlights off key sections, and treat matching as backup, not a rescue for saturated images.

### What keeps sub-arc-second and micrometre accuracy through a run?

Stable calibration, continuous features, frame rate and exposure matched to speed, even lighting holding at once. If one slips during the run, accuracy drops a grade, so check each in the trial.

<a id="english-section-14"></a>

## Conclusion

Open and closed sections name disturbance differently, yet both make blade features unreliable: airflow shakes them between frames, reflection erases them locally. Handling follows two lines: freeze one frame and move highlights away in imaging; watch mount, calibration and reference in process. Sub-arc-second and micrometre results are conditions holding together through the run. For load-only goals, trim the setup.

<a id="english-section-15"></a>

## References

[High-speed 3D-DIC for heavy rotor wind tunnel tests](https://www.xtop3d.com/faqdetail/gsdiczxxy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
