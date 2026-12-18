# 热辐射、热雾、离面失焦与散斑剥落：高温显微 DIC 四大难点怎么破

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高温显微 DIC 的四项难点各有物理成因，应对手段也各不相同。本文按成因、措施与排查顺序逐条拆开。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个难点各自来自哪一层](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [热辐射与图像干扰](#chinese-section-4)
- [热流扰动（热雾）](#chinese-section-5)
- [离面位移与失焦](#chinese-section-6)
- [散斑稳定性](#chinese-section-7)
- [四项应对的组合与代价](#chinese-section-8)
- [难点出现的先后顺序与排查](#chinese-section-9)
- [什么时候不必为这些难点投入](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高温显微 DIC 的四项核心挑战分别来自三个层面：热辐射与热流扰动来自温度场，离面位移与失焦来自显微光学，散斑稳定性来自表面处理。应对方式也各不相同——热辐射用蓝光或紫外 LED 补光并在镜头前加窄带滤光片滤除热辐射波段；热雾在镜头与视窗之间引入气刀吹惰性气体，或用横向风扇驱散热气流；离面失焦靠算法优化与特定显微配置控制离面位移对面内应变计算的影响，必要时结合自动对焦模块；散斑剥落则改用耐高温涂料或特殊表面预处理，如微刻蚀、贵金属喷镀。前两项修的是图像，后两项修的是数据本身。

<a id="chinese-section-2"></a>

## 四个难点各自来自哪一层

把四项难点按来源分层，就能理解为什么不能用同一套办法解决。温度场带来的是「成像端被污染」：试样自己发光、空气自己流动；显微光学带来的是「测量端被扰动」：景深太浅，一点离面位移就糊；表面处理带来的是「信息载体失效」：散斑没了，算法无从追踪。分层之后还有一个好处：排查时能快速定位问题出在哪一层，不必把四项措施全部重做一遍。

| 难点 | 来源层 | 表现 | 伤害对象 |
|---|---|---|---|
| 热辐射与图像干扰 | 温度场 | 过曝、散斑对比度下降 | 图像灰度 |
| 热流扰动（热雾） | 温度场 | 图像漂移或失真 | 图像几何 |
| 离面位移与失焦 | 显微光学 | 视野模糊 | 位移解算 |
| 散斑稳定性 | 表面处理 | 龟裂、剥落 | 可追踪性 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 高温下可用的图像灰度 | 蓝光或紫外 LED 补光加窄带滤光片 | 滤除热辐射波段，对比度恢复 |
| 稳定的光路 | 气刀吹惰性气体或横向风扇 | 驱散热气流，图像不漂移 |
| 面内应变可信 | 算法优化加特定显微配置 | 离面位移不污染面内结果 |
| 视野保持清晰 | 自动对焦模块（必要时） | 升温过程中不丢焦 |
| 表面可追踪 | 耐高温涂料、微刻蚀或贵金属喷镀 | 目标温度下散斑不失效 |
| 稳定测量基准 | 气动隔振平台 | 振动不与热扰动叠加 |

前两行解决「看得清」，中间两行解决「算得准」，后两行解决「追得动」。三组条件缺一组，结果都会在某个温度节点上突然变差，而且变差的位置通常就对应缺的那一组。

<a id="chinese-section-4"></a>

## 热辐射与图像干扰

| 成因链条 | 细节 |
|---|---|
| 温度升高 | 试样表面发出红光与红外热辐射 |
| 辐射进入镜头 | 与散斑反射光叠加 |
| 图像响应 | 局部过曝，灰度动态范围被压缩 |
| 算法后果 | 散斑对比度下降，相关峰变宽 |

应对思路是换波段而不是加光量：改用蓝光或紫外 LED 补光，同时在镜头前加窄带滤光片，把热辐射所在波段挡在镜头之外。补光波长相、滤光片带宽窄，两者配合才能把散斑信号从热辐射背景里分离出来；单纯加大照明只会让过曝更严重。

<a id="chinese-section-5"></a>

## 热流扰动（热雾）

| 成因链条 | 细节 |
|---|---|
| 观察窗两侧温差 | 窗外形成热空气对流 |
| 折射率不均 | 光线穿过时被偏折 |
| 图像响应 | 边缘漂移、整体扭曲 |
| 算法后果 | 位移场里出现随时间晃动的假象 |

热雾和热辐射的症状容易被混在一起，但机理不同：一个是叠加在图像上的多余光，一个是改变光路方向。应对方式是在镜头与视窗之间引入气刀，吹惰性气体形成稳定气幕，或用横向风扇把热气流驱离光路。气刀的价值在于它同时隔绝了氧化与扰动。判断热雾是否被压住，最直接的观察是升温阶段图像边缘是否还在缓慢移动。

<a id="chinese-section-6"></a>

## 离面位移与失焦

| 成因链条 | 细节 |
|---|---|
| 显微景深极浅 | 1 mm～10 mm 视野下景深只有很小一段 |
| 热膨胀 | 试样沿 Z 向产生离面位移 |
| 图像响应 | 散斑边缘变虚，灰度梯度下降 |
| 算法后果 | 面内应变计算被离面位移污染 |

这一条不能靠硬件一次性消除，只能靠算法与配置共同压制：用算法优化与特定显微配置控制离面位移对面内应变计算的影响，温度变化幅度大时再结合自动对焦模块跟踪焦面。需要说明的是，离面位移本身是真实的物理量，目标是让它不要混进面内结果。

<a id="chinese-section-7"></a>

## 散斑稳定性

| 成因链条 | 细节 |
|---|---|
| 普通喷漆 | 有机成分在高温下分解 |
| 热膨胀与氧化 | 涂层与基体变形不一致 |
| 表面响应 | 龟裂、剥落、图案局部消失 |
| 算法后果 | 子集内纹理不足，相关计算失效 |

应对方式是换材料或换工艺：改用耐高温涂料，或先做特殊表面预处理，例如微刻蚀、贵金属喷镀。微刻蚀把图案做进基体，贵金属喷镀则让涂层与基体的热行为更接近，两者都比普通喷漆更耐得住升降温循环。制斑时还要同时确认尺寸适配显微镜分辨率：过细的图案在高温下更容易连成一片，过粗则子集内纹理不足。

<a id="chinese-section-8"></a>

## 四项应对的组合与代价

| 应对手段 | 针对难点 | 代价 |
|---|---|---|
| 蓝光或紫外 LED 补光 | 热辐射 | 照明成本与波段匹配 |
| 窄带滤光片 | 热辐射 | 进光量下降 |
| 气刀（惰性气体） | 热雾 | 气源与持续消耗 |
| 横向风扇 | 热雾 | 气流可能带来新的扰动 |
| 算法优化加显微配置 | 离面失焦 | 需要前期标定与验证 |
| 自动对焦模块 | 离面失焦 | 机构复杂度提高 |
| 耐高温涂料或微刻蚀 | 散斑稳定性 | 制样周期拉长 |

四项应对之间存在取舍。窄带滤光片会减少进光量，气刀的气流本身也可能造成扰动，自动对焦增加机构复杂度。实际配置时要按目标温度段排序：温度段越高，热辐射与散斑稳定性越优先；温度段不高时，气刀与对焦的投入可以更轻。四项不必一次配齐。

<a id="chinese-section-9"></a>

## 难点出现的先后顺序与排查

| 排查顺序 | 现象 | 指向 |
|---|---|---|
| 1 | 图像局部发白、对比度整体下降 | 热辐射 |
| 2 | 图像边缘缓慢漂移、形状扭曲 | 热雾 |
| 3 | 升温后整体变虚、细节丢失 | 离面失焦 |
| 4 | 局部图案缺失、出现裂纹 | 散斑剥落 |
| 5 | 温度不变时图像仍在晃动 | 振动或气流 |

排查顺序按「由外到内」排：先看图像是否被多余光污染，再看光路是否被偏折，然后看焦点是否还在，最后看图案本身是否完整。若温度保持不变时图像仍在晃动，问题多半不在温度，而在振动或气流。这张表适合在预实验阶段逐条过一遍，把四项难点在正式采集前暴露出来。

<a id="chinese-section-10"></a>

## 什么时候不必为这些难点投入

| 判断项 | 成立条件 | 不成立时的走向 |
|---|---|---|
| 温度需求 | 落在 −190 ℃～600 ℃ 内且高于常温 | 常温试验四项难点都不出现 |
| 试样尺度 | 落在 1 mm～10 mm 视野内 | 宏观试样景深充裕，失焦不敏感 |
| 精度需求 | 需要 20 με 级或亚微米级 | 宏观精度够用则不必上显微 |
| 表面状态 | 高温下图案能保持 | 已有天然纹理可省去制斑 |
| 试验频次 | 长期反复做高温试验 | 偶尔一次可考虑外部测试资源 |

什么时候不划算：如果试验只在常温附近进行，四项难点基本都不会出现，配套的补光、滤光、气刀与对焦模块都属于多余投入；如果样品是厘米级以上，景深足够、失焦不敏感，也不必为此增加机构复杂度。这类场景属于配置过剩。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 按目标温度段列难点清单

先明确目标温度落在 −190 ℃～600 ℃ 的哪一段，据此判断热辐射、热雾、离面失焦与散斑稳定性哪几项需要投入。

### 2. 制备耐高温散斑

按显微镜分辨率制作高对比度图案，改用耐高温涂料，或采用微刻蚀、贵金属喷镀等表面预处理。

### 3. 配置补光与滤光

把照明换成蓝光或紫外 LED，并在镜头前加窄带滤光片，滤除试样发出的热辐射波段。

### 4. 处理热气流并校准对焦

在镜头与视窗之间引入气刀吹惰性气体或用横向风扇驱散热气流，再结合算法优化与显微配置控制离面位移的影响。

### 5. 保温后采集与核查

到温后保温 2–5 分钟再记录，逐帧核查对比度、边缘漂移、清晰度与图案完整性，确认无异常再进入后处理。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC-MICRO 显微 DIC 测量系统在这四道关里的定位，是提供成像、标定与解算这一侧的支撑：蓝光或紫外 LED 补光与窄带滤光片解决灰度质量，算法优化与特定显微配置压制离面位移对面内应变的影响。成立条件有三条：试样落在 1 mm～10 mm 视野内，目标温度落在 −190 ℃～600 ℃ 内，试验环境有气动隔振平台支撑。

边界在于这套设备替代不了物理手段：热雾要靠气刀或风扇驱散，散斑剥落要靠耐高温涂料或表面预处理解决，自动对焦模块是否必要取决于温度幅度。当试验只在常温附近进行时，补光、滤光与气刀这组投入属于不必要，常规 DIC 配置更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么高温下图像会过曝？

高温下试样表面会发出红光与红外热辐射，与散斑的反射光叠加后造成过曝，并压缩散斑对比度。应对方式是改用蓝光或紫外 LED 补光，并在镜头前加窄带滤光片滤除热辐射波段，而不是单纯加大照明。

### 气刀和风扇怎么选？

两者都用来驱散观察窗外的热空气对流。气刀吹惰性气体形成稳定气幕，同时能隔绝氧化；横向风扇结构简单，但气流本身可能带来新的扰动，需要注意与光路的相对位置。

### 离面位移为什么不能直接忽略？

热膨胀带来的离面位移是真实的物理量，但在景深极浅的显微视野下，它会先造成失焦，再污染面内应变计算。做法是用算法优化与特定显微配置控制其影响，温度幅度大时结合自动对焦模块。

<a id="chinese-section-14"></a>

## 结语

四项难点对应三层来源：温度场污染图像，显微光学扰动测量，表面处理决定可追踪性。应对时不必一次性全上，按目标温度段排序更实际——高温段优先解决热辐射与散斑稳定性，中低温段则把重心放在热雾与对焦上。先分层，再排序，最后才是采购与搭建。

<a id="chinese-section-15"></a>

## 参考资料

[显微DIC测量技术搭配温控箱进行高低温实验详解](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Thermal radiation, heat haze, out-of-plane defocus and speckle flaking: solving the four challenges of high-temperature micro-DIC

## Contents

- [Executive answer](#english-section-1)
- [Which layer each challenge comes from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Thermal radiation and image interference](#english-section-4)
- [Heat flow disturbance](#english-section-5)
- [Out-of-plane motion and defocus](#english-section-6)
- [Speckle stability](#english-section-7)
- [Combining the countermeasures and their cost](#english-section-8)
- [Order of appearance and diagnosis](#english-section-9)
- [When these countermeasures are unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The four core challenges of high-temperature micro-DIC come from three layers: radiation and heat flow from the temperature field, defocus from micro optics, speckle stability from surface treatment. Each has its own countermeasure: blue or UV LED with a narrowband filter blocks the radiation band; an air knife or cross fan clears hot air; algorithm tuning and microscope configuration contain out-of-plane motion; heat-resistant paint, micro-etching or sputtering keeps the speckle alive.

<a id="english-section-2"></a>

## Which layer each challenge comes from

Sorting the challenges by source explains why one fix cannot solve them all: the temperature field pollutes imaging, micro optics disturb measurement, and surface treatment can destroy the carrier itself.

| Challenge | Source layer | Symptom | What it damages |
|---|---|---|---|
| Thermal radiation | Temperature field | Overexposure, lower contrast | Image greyscale |
| Heat flow disturbance | Temperature field | Drift or distortion | Image geometry |
| Out-of-plane motion | Micro optics | Blurred field | Displacement solving |
| Speckle stability | Surface treatment | Cracking, flaking | Trackability |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Usable greyscale at temperature | Blue or UV LED plus narrowband filter | Radiation band removed, contrast restored |
| Stable optical path | Air knife with inert gas, or cross fan | Hot air cleared, no drift |
| Trustworthy in-plane strain | Algorithm tuning plus microscope configuration | Out-of-plane motion kept out of in-plane results |
| Sharp field throughout | Autofocus module when needed | No focus loss during heating |
| Trackable surface | Heat-resistant paint, micro-etching, sputtering | Speckle survives the target temperature |
| Stable datum | Pneumatic isolation platform | Vibration not added to thermal disturbance |

The first two rows keep the image clear, the middle two keep solving accurate, the last two keep the pattern trackable.

<a id="english-section-4"></a>

## Thermal radiation and image interference

| Chain | Detail |
|---|---|
| Temperature rises | Specimen emits red and infrared radiation |
| Radiation enters the lens | Adds to reflected speckle light |
| Image response | Local overexposure, compressed greyscale range |
| Solver consequence | Lower contrast, wider correlation peak |

The fix is changing band rather than adding light: switch to blue or UV LED and put a narrowband filter in front of the lens. A short wavelength and narrow bandwidth separate speckle signal from thermal background; adding light only worsens overexposure.

<a id="english-section-5"></a>

## Heat flow disturbance

| Chain | Detail |
|---|---|
| Temperature difference across the window | Convection outside the window |
| Uneven refractive index | Rays are bent as they pass |
| Image response | Edges drift, shape warps |
| Solver consequence | Time-varying artefacts in the displacement field |

Heat haze and radiation are easily confused: one adds unwanted light, the other redirects the optical path. An air knife with inert gas forms a stable curtain, a cross fan pushes hot air away, and the air knife also limits oxidation.

<a id="english-section-6"></a>

## Out-of-plane motion and defocus

| Chain | Detail |
|---|---|
| Very shallow depth of field | Small range inside a 1-10 mm field |
| Thermal expansion | Specimen moves along Z |
| Image response | Speckle edges soften, gradients drop |
| Solver consequence | In-plane strain contaminated |

Hardware alone cannot remove it. Algorithm tuning and microscope configuration contain the effect on in-plane strain, and an autofocus module tracks the focal plane when swings are large.

<a id="english-section-7"></a>

## Speckle stability

| Chain | Detail |
|---|---|
| Ordinary spray paint | Organic components decompose at heat |
| Expansion and oxidation | Coating and substrate deform differently |
| Surface response | Cracking, flaking, pattern partly lost |
| Solver consequence | Subsets lack texture, correlation fails |

The fix is a different material or process: heat-resistant paint, micro-etching or precious metal sputtering. Micro-etching puts the pattern into the substrate; sputtering makes the coating behave more like it under heat.

<a id="english-section-8"></a>

## Combining the countermeasures and their cost

| Countermeasure | Target | Cost |
|---|---|---|
| Blue or UV LED illumination | Radiation | Illumination cost and band matching |
| Narrowband filter | Radiation | Less light reaches the sensor |
| Air knife with inert gas | Heat haze | Gas supply and consumption |
| Cross fan | Heat haze | Airflow may add new disturbance |
| Algorithm tuning plus configuration | Defocus | Upfront calibration and validation |
| Autofocus module | Defocus | More mechanical complexity |
| Heat-resistant paint or micro-etching | Speckle stability | Longer specimen preparation |

The countermeasures trade against each other: filters cut light, airflow can disturb, autofocus adds mechanics. Order them by target temperature — radiation and speckle stability first at high ranges.

<a id="english-section-9"></a>

## Order of appearance and diagnosis

| Order | Symptom | Points to |
|---|---|---|
| 1 | Local white-out, overall contrast drop | Radiation |
| 2 | Slow edge drift, distorted shape | Heat haze |
| 3 | Field goes soft after heating | Out-of-plane defocus |
| 4 | Missing pattern areas, cracks | Speckle flaking |
| 5 | Image shakes at constant temperature | Vibration or airflow |

Diagnose from outside in: unwanted light, bent optical path, focus, pattern integrity. If the image shakes while temperature is held, the cause is usually vibration or airflow.

<a id="english-section-10"></a>

## When these countermeasures are unnecessary

| Check | Condition | When it fails |
|---|---|---|
| Temperature need | Above room temperature, within -190 to 600 degrees Celsius | None of the four appear at room temperature |
| Specimen scale | Inside the 1-10 mm field | Macro specimens have ample depth |
| Accuracy need | 20 microstrain or sub-micrometre | Conventional DIC is enough |
| Surface state | Pattern survives at temperature | Natural texture removes the need |
| Test frequency | Repeated high-temperature testing | Occasional work can be outsourced |

When is it not worth it? Near room temperature none of the four appears, so illumination, filtering, air knife and autofocus are unnecessary. Macro specimens also have ample depth of field.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List challenges by temperature range

Locate the target temperature within -190 to 600 degrees Celsius and decide which of the four challenges actually needs investment.

### 2. Prepare a heat-resistant speckle

Make a high-contrast pattern matched to the microscope resolution, using heat-resistant paint, micro-etching or precious metal sputtering.

### 3. Configure illumination and filtering

Switch to blue or UV LED illumination and add a narrowband filter in front of the lens to block the radiation band.

### 4. Clear hot air and control focus

Introduce an air knife with inert gas or a cross fan, then use algorithm tuning and microscope configuration to contain out-of-plane motion.

### 5. Soak, capture and check

Soak 2-5 minutes at each node before recording, then check contrast, edge drift, sharpness and pattern integrity frame by frame.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC-MICRO system supports the imaging, calibration and solving side: blue or UV LED with a narrowband filter restores greyscale quality, and algorithm tuning with microscope configuration keeps out-of-plane motion out of in-plane strain. Three conditions apply: the specimen fits the 1-10 mm field, the temperature sits within -190 to 600 degrees Celsius, and isolation is available.

The boundary is that equipment does not replace physical measures: haze needs an air knife, flaking needs heat-resistant paint, and autofocus depends on temperature swing. Near room temperature the whole set is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do images overexpose at high temperature?

The specimen emits red and infrared radiation that adds to reflected speckle light, causing overexposure and compressing contrast. Use blue or UV LED with a narrowband filter.

### Air knife or cross fan?

Both clear convection outside the window. An air knife forms a stable curtain and limits oxidation; a cross fan is simpler but its airflow can add disturbance.

### Why can out-of-plane motion not be ignored?

Thermal expansion produces real out-of-plane motion, but in a shallow depth of field it first defocuses the image and then contaminates in-plane strain. Use algorithm tuning and configuration, with autofocus when swings are large.

<a id="english-section-14"></a>

## Conclusion

The four challenges come from three layers: temperature pollutes images, micro optics disturb measurement, surface treatment decides trackability. Order the countermeasures by target temperature rather than applying them all at once.

<a id="english-section-15"></a>

## References

[Micro-DIC with a thermal chamber for high and low temperature testing](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
