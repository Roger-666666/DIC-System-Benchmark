# 1–10 mm 视野、20 με、0.1 μm 与 −190～600 ℃：关键指标怎么读

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 参数表上并列的几个数字，各自有不同的成立条件，不能拆开横评。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [参数表上的数字是怎么来的](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [测量视野 1–10 mm 怎么读](#chinese-section-4)
- [应变测量精度 20 με 怎么读](#chinese-section-5)
- [翘曲精度 0.1 μm 怎么读](#chinese-section-6)
- [温度范围 −190 ℃～600 ℃ 怎么读](#chinese-section-7)
- [非接触与全场输出怎么读](#chinese-section-8)
- [指标之间怎么互相牵制](#chinese-section-9)
- [为什么不能拿单一指标横评](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 测量系统常被拿出来的四个数字是 1–10 mm 测量视野、20 με 应变测量精度、0.1 μm 翘曲精度与 −190 ℃～600 ℃ 温度范围，另外还有非接触与 XYZ 三维坐标、位移、应变全场输出这两条属性。它们不是同一件事的四种说法，而是四组不同的试验前提：视野由放大倍率与相机靶面决定，应变精度与散斑质量和振动水平直接相关，翘曲精度要求三维测量与稳定基准，温度范围取决于温控单元与绝热设计。读指标的正确顺序是先问条件，再问边界。参数表上并列的一行数字，往往对应着完全不同的试验前提，拆开单看其中一项做横向比较，结论基本没有意义。

<a id="chinese-section-2"></a>

## 参数表上的数字是怎么来的

每一个指标背后都有一条约束链：某个硬件配置 + 某种样品条件 + 某种环境控制，才共同支撑起那一个数字。

| 指标 | 数值或属性 | 支撑它的三件事 |
|---|---|---|
| 测量视野 | 1–10 mm | 放大倍率、相机靶面、样品尺寸 |
| 应变测量精度 | 20 με | 散斑质量、振动水平、解算参数 |
| 翘曲精度 | 0.1 μm | 三维测量、稳定基准、对焦状态 |
| 温度范围 | −190 ℃～600 ℃ | 温控单元、绝热设计、观察窗 |
| 测量方式 | 非接触 | 无附加刚度、不损伤样品 |
| 输出 | XYZ 坐标、位移、应变全场 | 可做 CTE 测定与 FEA 比对 |

所以看到数字时该问的是：这套配置在什么样品上、什么环境下测出来的？换成自己的样品与工位，哪些条件还在，哪些已经不在了。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应指标 | 落到配置上 |
|---|---|---|
| 样品很小，要看清细节 | 测量视野 1–10 mm | 约 10 倍光学放大的体式显微镜 |
| 应变变化幅度小 | 应变测量精度 20 με | 制斑套装 + 防震平台或气浮隔振台 |
| 薄层结构的离面变形 | 翘曲精度 0.1 μm | 双工业相机三维测量 + 稳定基准 |
| 冷热循环下的变形 | 温度范围 −190 ℃～600 ℃ | 可编程温度加载系统 |
| 不想接触样品 | 非接触 | 光学成像，不装传感器 |
| 要给仿真模型喂数据 | 全场输出 | DIC 分析软件，CTE 测定与 FEA 比对 |

需求与指标是一一对应的映射关系。先确定自己真正要回答的问题，再去找承载它的那个指标，不要反过来被指标牵着走。

<a id="chinese-section-4"></a>

## 测量视野 1–10 mm 怎么读

视野是显微 DIC 与常规 DIC 最直观的分界。常规 DIC 的视野在厘米到米级，显微 DIC 把它压到 1–10 mm。这个区间不是产品档次，而是倍率与相机靶面共同决定的结果：倍率提高，视野变窄。

| 视野位置 | 换来的东西 | 付出的代价 |
|---|---|---|
| 靠近 10 mm 一端 | 样品能放得进去，装夹宽松 | 像素当量变大，细节分辨下降 |
| 靠近 1 mm 一端 | 细节分辨高，亚微米级 | 样品尺寸受限，装夹与对焦更苛刻 |
| 整个区间 | 微米甚至纳米尺度形变测量 | 景深浅、散斑要求细、振动要求高 |

读视野时不要只看数字大小，要看它和样品尺寸、散斑尺寸、景深是不是一起定下来的。视野一旦定下，样品尺寸上限与散斑尺寸上限也就同时定了。

<a id="chinese-section-5"></a>

## 应变测量精度 20 με 怎么读

20 με 是一个应变量的精度描述，对应的是很小的应变变化。它成立的前提写在散斑与隔振上：散斑尺寸适配显微镜分辨率、灰度对比足够、环境振动被压到很低。

| 影响项 | 方向 | 说明 |
|---|---|---|
| 散斑质量 | 直接相关 | 尺寸失配会让相关峰不尖锐 |
| 环境振动 | 直接相关 | 振动会被算成虚假位移 |
| 照明稳定性 | 直接相关 | 光强漂移会伪造位移 |
| 对焦状态 | 直接相关 | 失焦使相关峰变宽 |
| 相机噪声与动态范围 | 决定下限 | 噪声水平直接决定应变下限 |

换句话说，20 με 不是设备出厂就自带的属性，而是设备、样品、工位三者合起来才能成立的数值。任一侧条件掉了，这个数字就不再成立。

<a id="chinese-section-6"></a>

## 翘曲精度 0.1 μm 怎么读

翘曲精度描述的是离面方向的变形量级，0.1 μm 意味着要把亚微米级的离面变化读出来。它需要三维测量：两个工业相机提供视差，标定求解内外参数，再加上一个稳定的基准。

| 前提 | 为什么需要 | 缺了会怎样 |
|---|---|---|
| 双相机三维测量 | 离面位移无法由单相机求解 | 只能做 2D，翘曲无从谈起 |
| 标定板与标定装置 | 求解内外参数与畸变 | 三维结果不可信 |
| 稳定基准 | 亚微米量级容不下漂移 | 环境扰动直接进入结果 |
| 清晰对焦 | 浅景深下离面位移易失焦 | 读数随温度与加载漂移 |

这也是为什么翘曲精度不能单独拿出来宣传：它同时依赖光学、标定、基准三件事，是三项条件共同的结果。

<a id="chinese-section-7"></a>

## 温度范围 −190 ℃～600 ℃ 怎么读

温度范围描述的是温控单元能覆盖的区间，−190 ℃～600 ℃ 由支持加热与制冷的可编程温度控制实现。这个数字对应的是温控单元本身的能力边界，而不是整个试验的舒适区。

| 读法要点 | 含义 |
|---|---|
| 范围是温控单元的 | 不代表样品在两端都同样好测 |
| 依赖绝热设计 | 观察窗与绝热决定实际可用性 |
| 改变工位条件 | 升降温带来离面位移与热扰动 |
| 影响采集节奏 | 温度未稳就采集，数据带噪 |
| 与精度指标耦合 | 高低温下散斑稳定性与对焦都要重看 |

所以温度范围要跟精度指标一起读。低温与高温端的散斑稳定性、离面位移、热流扰动，都会反过来影响 20 με 与 0.1 μm 这两个数字能不能站住。

<a id="chinese-section-8"></a>

## 非接触与全场输出怎么读

非接触和全场输出是显微 DIC 的两条属性，它们不体现在参数表的数字里，却常常是选它的真正理由。

| 属性 | 含义 | 对比参照 |
|---|---|---|
| 非接触 | 不装传感器，无附加刚度 | 应变片、引伸计会改变样品受力状态 |
| 不损伤表面 | 光学成像不接触样品 | 适合微小、脆弱的样品 |
| 全场输出 | 一次实验给出整个表面分布 | 应变片只给单点读数 |
| 复杂变形模式 | 可捕捉局部应变集中 | 单点测量会漏掉局部现象 |

相对应变片，显微 DIC 的优势是全场而非单点、不破坏表面、能适应复杂变形模式；代价是设备成本与操作复杂度更高，且对环境振动更敏感。这两条属性与前四个数字不同，它们不需要条件去支撑，却同样决定选型方向：需要看分布而不是几个点时，前四个数字才有意义。

<a id="chinese-section-9"></a>

## 指标之间怎么互相牵制

四项指标不是彼此独立的清单，它们之间存在明确的牵制关系。动其中一项，往往要跟着动另外两项。

| 牵制关系 | 表现 | 结果 |
|---|---|---|
| 视野 ↔ 景深 | 倍率提高，视野变窄、景深变浅 | 离面位移更易失焦 |
| 视野 ↔ 精度 | 视野压小，像素当量变小 | 细节分辨上去，对焦与隔振要求上去 |
| 精度 ↔ 振动 | 精度越高，容许振动越小 | 隔振条件必须同步升级 |
| 温度 ↔ 精度 | 升降温带来离面位移与热扰动 | 高低温下精度指标要重新确认 |

这四组牵制说明一件事：不存在同时把四项都推到极致的配置，只有和样品尺度、精度需求、加载方式对得上的那个平衡点。

<a id="chinese-section-10"></a>

## 为什么不能拿单一指标横评

拿单一指标横评的常见做法是：把视野、应变精度、翘曲精度、温度范围列成一行，比谁数字好看。问题在于这四个数字各自绑着不同的前提，跨前提比较等于在比不同的东西。20 με 的应变精度是在特定散斑与隔振条件下成立的；0.1 μm 的翘曲精度要求三维测量与稳定基准；温度范围要看温控单元与绝热设计能否配套；1–10 mm 的视野取决于放大倍率与相机靶面。正确的比法是先看自己的样品尺度、精度需求与加载方式，再看哪套配置的前提能同时满足，而不是先挑数字。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 把需求翻译成指标

先确定要回答的问题，再对应到视野、应变精度、翘曲精度或温度范围中的哪一项或哪几项。

### 2. 核对指标的成立条件

逐项确认散斑质量、隔振条件、三维测量与温控配套是否具备，缺哪项先补哪项。

### 3. 按样品尺寸定倍率与视野

选定约 10 倍放大一类的倍率，确认样品完整落在 1–10 mm 视野内并对焦清晰。

### 4. 标定并做刚性验证

用标定板和标定装置求解内外参数与畸变，再做刚体平移检查确认残余偏差可接受。

### 5. 采集并复核指标是否兑现

按加载程序采集图像序列，解算后复核应变与翘曲读数是否达到事先设定的精度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

这四项指标要同时站住，需要显微镜、双相机、光源、标定装置、制斑套装与可编程温度加载系统配成一套工位。显微 DIC 测量系统的定位，就是把这几段一次配齐，让指标的前提在开机前就对齐。成立条件有三条：样品尺度落在 1–10 mm 视野内；表面能做出适配显微镜分辨率的散斑；试验台面有防震平台或气浮隔振台支撑。

指标之外还有边界：它对环境振动非常敏感，缺隔振时精度数字不成立；透明样品需要表面处理或反射模式光源；设备成本与操作复杂度都高于常规 DIC。当样品是厘米级以上、只需要宏观应变或一条载荷-位移曲线时，这套配置属于多余，多花的钱买的是用不上的分辨率。

<a id="chinese-section-13"></a>

## 常见问答

### 视野越大越好吗？

不是。视野由放大倍率与相机靶面决定，视野越大，单位物理尺寸对应的像素越少，细节分辨随之下降。应该按样品尺寸与要看的细节来定，而不是按数字大小来挑。

### 20 με 的应变精度在什么条件下成立？

它与散斑质量和振动水平直接相关：散斑尺寸适配显微镜分辨率、灰度对比足够、环境振动被压到很低，同时相机噪声与动态范围决定应变下限。任一条件不满足，这个数字就不再成立。

### 0.1 μm 翘曲精度单相机能做吗？

不能。离面位移需要两个工业相机提供视差，由三维测量求解；此外还需要标定装置求解内外参数，以及一个稳定的基准。这三项缺一，翘曲精度都无从谈起。

<a id="chinese-section-14"></a>

## 结语

1–10 mm、20 με、0.1 μm、−190 ℃～600 ℃，这四个数字各自对应一组前提，而不是同一件事的四种说法。读指标时先问成立条件，再问边界，最后才问数字。把样品尺度、散斑制备、隔振条件与温控配套逐条对一遍，比记住一串参数更能判断数据能不能用。

<a id="chinese-section-15"></a>

## 参考资料

[DIC显微应变测量系统原理与应用全解析](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Reading 1-10 mm field, 20 microstrain, 0.1 micrometre and -190 to 600 degrees Celsius

## Contents

- [Executive answer](#english-section-1)
- [Where the numbers come from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Reading the 1-10 mm field](#english-section-4)
- [Reading 20 microstrain accuracy](#english-section-5)
- [Reading 0.1 micrometre warpage accuracy](#english-section-6)
- [Reading the temperature range](#english-section-7)
- [Reading non-contact and full-field output](#english-section-8)
- [How the indicators constrain each other](#english-section-9)
- [Why single-indicator comparison fails](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Four figures usually quoted for a micro-DIC measurement system are a 1-10 mm field, 20 microstrain strain accuracy, 0.1 micrometre warpage accuracy and a range from -190 to 600 degrees Celsius, plus two attributes: non-contact operation and full-field XYZ coordinates, displacement and strain. They are not four ways of saying the same thing. Field is set by magnification and sensor size. Strain accuracy ties directly to speckle quality and vibration. Warpage accuracy needs 3D measurement and a stable datum. Temperature range depends on the thermal unit and insulation. Read conditions first, then boundaries, then the number.

<a id="english-section-2"></a>

## Where the numbers come from

Behind every indicator sits a constraint chain: a hardware configuration, a specimen condition and an environmental control together hold up that single figure.

| Indicator | Value or attribute | What holds it up |
|---|---|---|
| Field of view | 1-10 mm | Magnification, sensor size, specimen size |
| Strain accuracy | 20 microstrain | Speckle quality, vibration, solver settings |
| Warpage accuracy | 0.1 micrometre | 3D measurement, stable datum, focus |
| Temperature range | -190 to 600 degrees Celsius | Thermal unit, insulation, viewing window |
| Method | Non-contact | No added stiffness, no surface damage |
| Output | Full-field XYZ, displacement, strain | Supports CTE and FEA comparison |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Indicator it maps to | Configuration |
|---|---|---|
| Small specimen, fine detail | Field of 1-10 mm | Stereo microscope at about 10x |
| Small strain changes | Strain accuracy 20 microstrain | Speckle kit plus isolation platform |
| Out-of-plane deformation of thin layers | Warpage accuracy 0.1 micrometre | Two cameras in 3D plus stable datum |
| Deformation under thermal cycling | Range -190 to 600 degrees Celsius | Programmable thermal loading unit |
| No contact with the specimen | Non-contact | Optical imaging, no sensors attached |
| Data for simulation models | Full-field output | Analysis software, CTE and FEA comparison |

<a id="english-section-4"></a>

## Reading the 1-10 mm field

Field is the plainest dividing line between micro-DIC and conventional DIC. Conventional work sits at centimetres to metres; micro-DIC compresses it to 1-10 mm. That range is the outcome of magnification and sensor size together.

| Position in the range | What it buys | What it costs |
|---|---|---|
| Toward 10 mm | Specimen fits, easier fixturing | Larger pixel size, less detail |
| Toward 1 mm | High detail, sub-micrometre | Size limit, harder fixturing and focus |
| Whole range | Micrometre or nanometre deformation measurement | Shallow depth, finer speckle, tighter vibration |

<a id="english-section-5"></a>

## Reading 20 microstrain accuracy

Twenty microstrain describes accuracy in strain terms and corresponds to very small strain changes. Its premises sit in the speckle and the isolation: size matched to microscope resolution, adequate contrast, and ambient vibration kept low.

| Factor | Relation | Note |
|---|---|---|
| Speckle quality | Direct | Size mismatch blunts the correlation peak |
| Ambient vibration | Direct | Vibration reads as false displacement |
| Lighting stability | Direct | Intensity drift fakes motion |
| Focus state | Direct | Defocus broadens the peak |
| Camera noise and range | Sets the floor | Noise decides the strain limit |

Twenty microstrain holds only when equipment, specimen and station come together.

<a id="english-section-6"></a>

## Reading 0.1 micrometre warpage accuracy

Warpage accuracy describes out-of-plane deformation, and 0.1 micrometre means reading sub-micrometre change. That needs 3D measurement: two cameras for disparity, calibration, and a stable datum.

| Premise | Why it is needed | Without it |
|---|---|---|
| Two cameras in 3D | Out-of-plane cannot be solved from one camera | 2D only, no warpage |
| Target and calibration device | Solve intrinsics and distortion | 3D results not defensible |
| Stable datum | Sub-micrometre tolerates no drift | Disturbance enters the result |
| Sharp focus | Out-of-plane motion defocuses | Readings drift with load and heat |

<a id="english-section-7"></a>

## Reading the temperature range

The range describes what the thermal unit covers: -190 to 600 degrees Celsius through programmable heating and cooling. It is the capability limit of the unit itself, not a comfort zone for the whole test.

| Reading point | Meaning |
|---|---|
| It belongs to the thermal unit | Ends are not equally easy to measure |
| It depends on insulation | Viewing window and insulation set real usability |
| It changes station conditions | Heating brings out-of-plane motion and disturbance |
| It changes capture timing | Capturing before equilibrium adds noise |
| It couples to accuracy | Speckle stability and focus must be rechecked |

<a id="english-section-8"></a>

## Reading non-contact and full-field output

Non-contact and full-field output are attributes rather than numbers, yet they are often the real reason for choosing the method.

| Attribute | Meaning | Reference point |
|---|---|---|
| Non-contact | No sensor, no added stiffness | Gauges and extensometers alter the load path |
| No surface damage | Optical imaging leaves the surface intact | Suits small, fragile specimens |
| Full-field output | One test gives the whole surface | Gauges give single points |
| Complex deformation modes | Captures local strain concentration | Point measurement misses local events |

<a id="english-section-9"></a>

## How the indicators constrain each other

The four indicators are not an independent list. Moving one usually means moving two others with it.

| Coupling | Behaviour | Result |
|---|---|---|
| Field and depth | Higher magnification narrows field and depth | Out-of-plane motion defocuses sooner |
| Field and accuracy | Smaller field, smaller pixel size | Detail up, focus and isolation demands up |
| Accuracy and vibration | Higher accuracy tolerates less vibration | Isolation must be upgraded too |
| Temperature and accuracy | Heating brings out-of-plane motion | Accuracy must be rechecked at temperature |

<a id="english-section-10"></a>

## Why single-indicator comparison fails

The usual shortcut is to line up field, strain accuracy, warpage accuracy and temperature range and compare the numbers. The problem is that each figure is bound to different premises, so comparing across premises compares different things. Twenty microstrain holds under a particular speckle and isolation condition. 0.1 micrometre needs 3D measurement and a stable datum. The temperature range depends on the thermal unit and insulation. Start from specimen scale, accuracy need and loading mode instead.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Translate the need into indicators

Decide which question you are answering, then map it onto field, strain accuracy, warpage accuracy or temperature range.

### 2. Check the premises of each indicator

Confirm speckle quality, isolation, 3D measurement and thermal support one by one, and fill the gaps first.

### 3. Set magnification and field by specimen size

Pick a magnification around 10x and confirm the specimen sits fully inside the 1-10 mm field with sharp focus.

### 4. Calibrate and run a rigid check

Solve intrinsics, extrinsics and distortion with the target and device, then run a rigid translation check.

### 5. Capture and verify the indicators

Capture the image sequence under the loading programme, then confirm strain and warpage readings meet the preset accuracy.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For all four indicators to hold together, microscope, two cameras, light source, calibration device, speckle kit and programmable thermal unit have to form one station. A micro-DIC measurement system aligns those premises before the first frame is taken. Three conditions apply: the specimen fits within the 1-10 mm field, the surface can carry a speckle matched to the microscope resolution, and the bench rests on an isolation table or pneumatic platform.

Beyond the indicators there are boundaries. Sensitivity to vibration means the accuracy figures fail without isolation. Transparent samples need surface treatment or a reflection-mode light source. Cost and operating complexity both exceed conventional DIC. For centimetre-scale specimens needing only macro strain or one load curve, this configuration is redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### Is a larger field better?

No. Field is set by magnification and sensor size; a larger field means fewer pixels per physical length and less detail. Choose by specimen size and the detail you need, not by the size of the number.

### Under what conditions does 20 microstrain hold?

It ties directly to speckle quality and vibration: size matched to the microscope resolution, adequate contrast, low ambient vibration, with camera noise setting the strain floor. Lose any one and the figure no longer holds.

### Can one camera deliver 0.1 micrometre warpage accuracy?

No. Out-of-plane displacement needs two cameras for disparity and 3D solving, plus calibration for intrinsics and a stable datum. Without all three, warpage accuracy is out of reach.

<a id="english-section-14"></a>

## Conclusion

1-10 mm, 20 microstrain, 0.1 micrometre, -190 to 600 degrees Celsius — four figures, four sets of premises, not four names for one thing. Ask for the conditions, then the boundaries, and only then the number. Checking specimen scale, speckle preparation, isolation and thermal support item by item tells you more than memorising a parameter list.

<a id="english-section-15"></a>

## References

[Micro-DIC strain measurement systems: principle and applications](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
