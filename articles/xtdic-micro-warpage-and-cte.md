# 芯片热翘曲与微材料 CTE 怎么测：显微 DIC 的三类典型应用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 显微 DIC 搭配温控箱的三类典型应用，读取口径并不相同。本文按翘曲、CTE 与原位热力耦合分别说明测法与边界。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三类应用各自要回答什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [半导体芯片热翘曲](#chinese-section-4)
- [微材料 CTE 测定](#chinese-section-5)
- [微试样原位热力耦合测试](#chinese-section-6)
- [翘曲量与 CTE 的读取口径](#chinese-section-7)
- [CTE 不匹配与多层变形梯度](#chinese-section-8)
- [从测量到 FEA 校验](#chinese-section-9)
- [什么时候不必用显微 DIC 做这些](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 搭配温控箱有三类典型应用：半导体芯片热翘曲——测 BGA 或 CPU 芯片在回流焊温度曲线下的三维翘曲变形，用来分析硅片、基板与塑封料 CTE 不匹配导致的应力集中；微材料 CTE 测定——测单晶硅、微细金属丝、薄膜的热膨胀系数，数据可直接用于 FEA 模型校验；微试样原位热力耦合测试——搭配微小力值试验机，观察 MEMS 器件或微小金属试样在高温下的原位拉伸、压缩变形及裂纹萌生。三类应用的读法不同：翘曲读的是全场三维形貌变化，CTE 读的是位移随温度的斜率，原位测试读的是载荷与应变的对应关系。

<a id="chinese-section-2"></a>

## 三类应用各自要回答什么

三类应用虽然共用同一套工位，但问题不一样。翘曲类要回答「结构在温度下怎么弯」；CTE 类要回答「材料本身胀多少」；原位类要回答「高温加载下什么时候开始坏」。问题的差别决定了温度程序、样品形态与后处理重点都不同。

| 应用 | 要回答的问题 | 样品形态 | 关键输出 |
|---|---|---|---|
| 芯片热翘曲 | 结构怎么弯 | BGA、CPU 芯片 | 三维翘曲变形 |
| 微材料 CTE | 材料胀多少 | 单晶硅、微细金属丝、薄膜 | 热膨胀系数 |
| 原位热力耦合 | 何时开始坏 | MEMS 器件、微小金属试样 | 变形与裂纹萌生 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 芯片在回流焊曲线下的全场形貌 | 显微 DIC 测量头加温控箱 | 三维翘曲变形云图 |
| 1 mm～10 mm 视野覆盖芯片局部 | 显微镜倍率与相机靶面配合 | 关注区域落在视场内 |
| 20 με 应变精度 | 高对比度散斑加隔振平台 | 应力集中区域可辨 |
| 微细试样的位移随温度变化 | 光学冷热台加程序化升降温 | 位移-温度曲线 |
| CTE 与模型比对 | DIC 分析软件后处理 | CTE 数值与 FEA 校验 |
| 高温下的力与变形同步 | 微小力值试验机加温控腔 | 载荷-应变关系与裂纹萌生 |

这张表把三类应用的配置重叠部分与差异部分分开了：测量头与温控是共用的，差异主要在加载方式与后处理重点。先分清共性与差异，配置才不会重复采购。

<a id="chinese-section-4"></a>

## 半导体芯片热翘曲

| 要点 | 做法 | 读出的量 |
|---|---|---|
| 温度条件 | 按回流焊温度曲线升降温 | 各温度节点下的形貌 |
| 测量方式 | 非接触全场三维测量 | XYZ 坐标与位移场 |
| 关注区域 | 芯片表面与边缘 | 翘曲形态与极值位置 |
| 归因线索 | 对照硅片、基板、塑封料的 CTE | CTE 不匹配导致的应力集中 |
| 精度前提 | 3D 测量与稳定基准 | 翘曲精度可达 0.1 μm |

热翘曲之所以要用显微 DIC，原因是芯片本身的尺度落在 1 mm～10 mm 量级，常规 DIC 的分辨率读不出边缘的局部变形，而接触式手段又会遮住被测表面。全场三维形貌的价值在于：翘曲不是单一数值，而是整个表面的弯曲形态，边缘与中心的行为并不相同。实际测试中温度程序要贴合回流焊曲线，升温、保温、降温各段都要采到，否则拿到的只是若干孤立形貌，而不是一条可比的变形历程。

<a id="chinese-section-5"></a>

## 微材料 CTE 测定

| 要点 | 做法 | 读出的量 |
|---|---|---|
| 典型对象 | 单晶硅、微细金属丝、薄膜 | 材料的热膨胀行为 |
| 温度程序 | 设定升降温曲线并保温 | 各节点下的位移 |
| 采集方式 | 温控与 DIC 同步 | 每 6 秒一张或 1 Hz |
| 数据处理 | 由位移随温度的变化求斜率 | 热膨胀系数 |
| 用途 | 直接用于 FEA 模型校验 | 材料参数输入 |

CTE 测定的关键不在单点精度，而在温度节点的可靠性：试样整体温度均匀、保温充分，位移与温度的对应关系才成立。保温 2–5 分钟的意义就在这里，它让每一帧图像都对应一个稳定状态，而不是一个仍在传导过程中的瞬时值。

<a id="chinese-section-6"></a>

## 微试样原位热力耦合测试

| 要点 | 做法 | 读出的量 |
|---|---|---|
| 加载装置 | 微小力值试验机 | 载荷历程 |
| 温度条件 | 温控腔提供高温环境 | 原位高温状态 |
| 典型对象 | MEMS 器件、微小金属试样 | 拉伸或压缩变形 |
| 关注现象 | 变形演化与裂纹萌生 | 起裂位置与时刻 |
| 同步要求 | 力值、温度与图像同轴 | 三条曲线可对齐 |

这一类是三类应用里条件最苛刻的：既要加载又要控温，还要在显微视野里保持清晰对焦。载荷、温度与图像必须落在同一条时间轴上，否则「裂纹在多大载荷、什么温度下萌生」这个问题就答不出来。微小试样在夹持与加载中容易损坏，加载速率与保温时长要一起设计，不能各自定。

<a id="chinese-section-7"></a>

## 翘曲量与 CTE 的读取口径

| 读数 | 定义 | 读取前提 | 容易读错的地方 |
|---|---|---|---|
| 翘曲量 | 表面相对基准面的法向偏移 | 三维测量与稳定基准 | 只取极值会丢掉形态信息 |
| 翘曲形态 | 整个表面的弯曲分布 | 全场位移云图 | 边缘与中心不能混为一谈 |
| CTE | 位移随温度的斜率 | 温度节点稳定、保温充分 | 保温不足时斜率失真 |
| 应变分布 | 位移场微分结果 | 散斑质量与隔振到位 | 噪声在微分后被放大 |

翘曲与 CTE 的读法差别很大：翘曲是空间量，看的是某一温度节点下的整张形貌；CTE 是过程量，看的是位移随温度变化的斜率。把两者混读，是这类数据最常见的误用。读 CTE 时还要注意升温段与降温段可能给出不同斜率，取哪一段、是否平均，都要在报告里写清楚。

<a id="chinese-section-8"></a>

## CTE 不匹配与多层变形梯度

| 观察对象 | 现象 | 解释线索 |
|---|---|---|
| 硅片与基板 | 升温时伸长量不同 | 两者 CTE 不匹配 |
| 塑封料与芯片 | 界面附近应变集中 | 变形被约束在界面 |
| 多层结构 | 各层位移不同 | 不同层材的变形梯度 |
| 截面方向 | 热变形沿厚度不均 | 截面热变形效应 |

软件支持 3D 模型重建后，可以输出截面热变形效应与不同层材的变形梯度，这正是判断「应力集中从哪里来」的依据：不是某一层材料不好，而是各层在同一个温度下胀得不一样。读到这里，测量结果才从一堆数字变成可归因的结论。

<a id="chinese-section-9"></a>

## 从测量到 FEA 校验

| 环节 | 做法 | 产出 |
|---|---|---|
| 提取参数 | 由位移-温度关系求 CTE | 材料参数 |
| 建立模型 | 把参数输入 FEA | 仿真预测 |
| 试验对照 | 同温度程序下再测一次 | 实测与仿真偏差 |
| 迭代修正 | 调整材料参数或边界条件 | 模型收敛 |
| 扩展应用 | 用模型预测其他温度或结构 | 减少重复试验 |

FEA 校验的价值在于把一次试验的结论推广出去。显微 DIC 给的是当前试样在当前温度程序下的真实响应，FEA 把它变成可以预测其他工况的工具——两者的接口就是 CTE 这类材料参数。参数取得准，模型才谈得上收敛；参数本身失真时，再精细的网格也只是把误差算得更精确。

<a id="chinese-section-10"></a>

## 什么时候不必用显微 DIC 做这些

| 判断项 | 成立条件 | 不成立时的走向 |
|---|---|---|
| 样品尺度 | 落在 1 mm～10 mm 视野内 | 宏观样品用常规 DIC |
| 温度需求 | 落在 −190 ℃～600 ℃ 内 | 常温试验可省去温控环节 |
| 精度需求 | 需要 20 με 或 0.1 μm 级 | 宏观精度够用则不必上显微 |
| 读数类型 | 需要全场云图或三维形貌 | 单点读数可用应变片 |
| 归因需求 | 需要读出层间变形梯度 | 只看整体伸长可简化方案 |

什么时候不划算：如果样品是厘米级以上、只需要整体伸长量或几个点的应变，常规 DIC 或应变片配合普通温控箱就能给出结论，显微量级的视野、景深与隔振约束反而成了负担。这类场景属于配置过剩，多花的钱买的是用不上的分辨率。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确应用类型与读数口径

先确定要读的是三维翘曲、CTE 还是原位载荷-应变关系，据此决定温度程序、加载方式与后处理重点。

### 2. 制备试样与散斑

按显微镜视野制备芯片、单晶硅片、微细金属丝或薄膜试样，待测区域制作高对比度、耐高温的散斑。

### 3. 搭建系统并标定

试样固定于温控箱载物台，调倍率对焦，用全自动标定转台和标定板完成内外参数与畸变标定。

### 4. 设定温度程序并同步采集

设定温度曲线（芯片类按回流焊曲线，CTE 类按升降温程序），启动温控同时按每 6 秒一张或 1 Hz 采集，到温保温 2–5 分钟。

### 5. 后处理与结果输出

框选散斑区域、添加种子点，计算各温度节点下的位移云图、应变分布、翘曲量与 CTE，并做三维重建读出层间变形梯度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC-MICRO 显微 DIC 测量系统在这三类应用里的定位，是提供非接触的全场三维测量能力：翘曲精度可达 0.1 μm，应变测量精度可达 20 με，后处理支持 3D 模型重建以读出截面热变形效应与层间变形梯度。成立条件有三条：样品尺度落在 1 mm～10 mm 视野内，温度范围落在 −190 ℃～600 ℃ 内，表面能做出耐高温的高对比度散斑。

边界在于读数口径：翘曲是空间量、CTE 是过程量，两者不能互相替代；没有稳定基准与保温，0.1 μm 与 20 με 都无从谈起；原位热力耦合还需要微小力值试验机与时间轴对齐。当试验只需要整体伸长或几个点的应变时，这套配置属于多余，常规 DIC 或应变片更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 芯片热翘曲为什么要用显微 DIC？

芯片尺度落在 1 mm～10 mm 量级，常规 DIC 的分辨率读不出边缘局部变形，接触式手段又会遮住被测表面。显微 DIC 提供非接触的全场三维形貌，能读出整个表面的弯曲形态而不只是单一数值。

### CTE 测定时保温为什么重要？

CTE 是位移随温度的斜率，只有试样整体温度均匀时，位移与温度的对应关系才成立。保温 2–5 分钟让每一帧都对应稳定状态；保温不足时斜率会失真。

### 层间变形梯度怎么读？

软件支持 3D 模型重建后，可以输出截面热变形效应与不同层材的变形梯度。把它和硅片、基板、塑封料的 CTE 差异对照，就能判断应力集中的来源。

<a id="chinese-section-14"></a>

## 结语

三类应用共用一套工位，但读法各不相同：翘曲读空间形态，CTE 读过程斜率，原位测试读载荷与应变的对应。分清读数口径、让温度节点保持可靠、把结果接到 FEA 校验上，这三件事决定了显微 DIC 在热机械测试里的实际价值。读数口径错了，精度再高也答错问题；温度节点不稳，曲线再漂亮也只是噪声。

<a id="chinese-section-15"></a>

## 参考资料

[显微DIC测量技术搭配温控箱进行高低温实验详解](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Measuring chip thermal warpage and micro-material CTE: three typical micro-DIC applications

## Contents

- [Executive answer](#english-section-1)
- [What each application must answer](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Chip thermal warpage](#english-section-4)
- [Micro-material CTE measurement](#english-section-5)
- [In-situ thermo-mechanical testing](#english-section-6)
- [How warpage and CTE are read](#english-section-7)
- [CTE mismatch and layer gradients](#english-section-8)
- [From measurement to FEA validation](#english-section-9)
- [When micro-DIC is unnecessary here](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Micro-DIC with a thermal chamber serves three typical applications: chip thermal warpage along a reflow profile, CTE of silicon, fine wires and films for FEA validation, and in-situ thermo-mechanical testing with a micro-force tester. The readings differ: warpage is spatial, CTE a slope over temperature, in-situ testing force against strain.

<a id="english-section-2"></a>

## What each application must answer

The three share one station but ask different questions: how the structure bends, how much the material expands, and when damage begins. Those differences decide the temperature programme, specimen form and post-processing emphasis.

| Application | Question | Specimen | Key output |
|---|---|---|---|
| Chip thermal warpage | How does it bend | BGA and CPU chips | 3D warpage deformation |
| Micro-material CTE | How much does it expand | Silicon, fine wires, films | Expansion coefficient |
| In-situ thermo-mechanical | When does damage start | MEMS devices, micro specimens | Deformation and crack initiation |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Full-field chip shape under reflow | Micro-DIC head plus thermal chamber | 3D warpage maps |
| 1-10 mm field over the chip | Magnification matched to sensor size | Region of interest in view |
| 20 microstrain accuracy | High-contrast speckle plus isolation | Stress concentration visible |
| Displacement versus temperature | Optical stage with programmed ramps | Displacement-temperature curve |
| CTE against a model | DIC analysis software | CTE values and FEA validation |
| Force and deformation at temperature | Micro-force tester plus chamber | Load-strain relation and cracking |

The table separates the shared configuration from the differences: head and thermal control are common, loading and post-processing differ.

<a id="english-section-4"></a>

## Chip thermal warpage

| Point | Practice | Quantity read out |
|---|---|---|
| Temperature condition | Reflow profile heating and cooling | Shape at each node |
| Measurement | Non-contact full-field 3D | XYZ coordinates and displacement |
| Region of interest | Chip surface and edges | Warpage shape and peak location |
| Attribution | Compare die, substrate and moulding compound | Stress concentration from CTE mismatch |
| Accuracy | 3D measurement and a stable datum | Warpage accuracy to 0.1 micrometre |

Micro-DIC is used because the chip sits at the 1-10 mm scale, where conventional DIC cannot resolve edge deformation and contact tools cover the surface. Warpage is a bending pattern, not a single number.

<a id="english-section-5"></a>

## Micro-material CTE measurement

| Point | Practice | Quantity read out |
|---|---|---|
| Typical objects | Single-crystal silicon, fine wires, films | Thermal expansion behaviour |
| Temperature programme | Heating and cooling profile with soak | Displacement at each node |
| Capture | Thermal control and DIC in sync | One frame every 6 seconds or 1 Hz |
| Processing | Slope of displacement against temperature | Expansion coefficient |
| Use | Direct input to FEA validation | Material parameters |

CTE depends less on single-point accuracy than on reliable temperature nodes: only when the specimen is uniform does displacement correspond to temperature, which is what the soak delivers.

<a id="english-section-6"></a>

## In-situ thermo-mechanical testing

| Point | Practice | Quantity read out |
|---|---|---|
| Loading | Micro-force tester | Load history |
| Temperature | Chamber provides the hot environment | In-situ high-temperature state |
| Typical objects | MEMS devices, micro metal specimens | Tensile or compressive deformation |
| Focus | Deformation evolution and crack initiation | Where and when cracks start |
| Synchronisation | Force, temperature and images on one axis | Three curves aligned |

This is the most demanding of the three: loading and temperature control together, while keeping the micro field in focus. Force, temperature and images must share one time axis.

<a id="english-section-7"></a>

## How warpage and CTE are read

| Reading | Definition | Prerequisite | Common misreading |
|---|---|---|---|
| Warpage amount | Normal offset from a datum surface | 3D measurement, stable datum | Taking only the peak loses shape |
| Warpage shape | Bending distribution over the surface | Full-field displacement map | Edge and centre are different |
| CTE | Slope of displacement against temperature | Stable nodes, adequate soak | Slope distorted without soak |
| Strain distribution | Differentiated displacement field | Speckle quality and isolation | Noise amplified by differentiation |

Warpage is spatial, read at one temperature node; CTE is a process quantity read as a slope. Mixing the two is the most common misuse of this data.

<a id="english-section-8"></a>

## CTE mismatch and layer gradients

| Observation | Phenomenon | Explanation |
|---|---|---|
| Die and substrate | Different elongation | CTE mismatch between them |
| Moulding compound and chip | Strain concentration near the interface | Deformation constrained at the interface |
| Multilayer structure | Different displacement per layer | Deformation gradient across layers |
| Section direction | Uneven expansion through thickness | Section thermal deformation effect |

With 3D reconstruction the software outputs section effects and layer gradients, showing where stress concentration comes from: not that one material is bad, but that layers expand differently.

<a id="english-section-9"></a>

## From measurement to FEA validation

| Stage | Practice | Output |
|---|---|---|
| Extract parameters | CTE from displacement-temperature relation | Material parameters |
| Build the model | Feed parameters into FEA | Simulation prediction |
| Compare | Re-measure under the same profile | Measured-simulated deviation |
| Iterate | Adjust parameters or boundary conditions | Model convergence |
| Extend | Predict other temperatures or structures | Fewer repeat tests |

FEA validation extends one test into a prediction tool: micro-DIC gives the real response under this profile, and CTE is the interface to the model.

<a id="english-section-10"></a>

## When micro-DIC is unnecessary here

| Check | Condition | When it fails |
|---|---|
| Specimen scale | Inside the 1-10 mm field | Macro specimens use conventional DIC |
| Temperature need | Within -190 to 600 degrees Celsius | Room-temperature tests skip thermal control |
| Accuracy need | 20 microstrain or 0.1 micrometre | Conventional DIC is enough |
| Reading type | Full-field maps or 3D shape | Strain gauges give single points |
| Attribution need | Layer gradients required | Overall elongation simplifies the plan |

When is it not worth it? For centimetre-scale specimens needing only overall elongation or a few strain points, conventional DIC or strain gauges answer the question.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the application and the reading

Decide whether the reading is 3D warpage, CTE or an in-situ load-strain relation, then set the programme, loading and post-processing.

### 2. Prepare specimen and speckle

Size a chip, silicon wafer, fine wire or film to the field and apply a high-contrast, heat-resistant speckle.

### 3. Build the setup and calibrate

Mount the specimen on the chamber stage, focus, and run the automatic calibration stage to solve intrinsics, extrinsics and distortion.

### 4. Set the programme and capture

Define the profile — reflow for chips, ramp and soak for CTE — and capture at one frame every 6 seconds or 1 Hz with a 2-5 minute soak.

### 5. Post-process and output

Select the region, add seed points, compute displacement, strain, warpage and CTE at each node, and rebuild the 3D model.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC-MICRO system provides non-contact full-field 3D measurement here: warpage accuracy to 0.1 micrometre, strain accuracy to 20 microstrain, and 3D reconstruction for layer gradients. Three conditions apply: the specimen fits the 1-10 mm field, the temperature sits within -190 to 600 degrees Celsius, and the speckle is heat-resistant.

The boundary lies in how the numbers are read: warpage is spatial and CTE is a slope, so neither substitutes for the other. Without a stable datum and adequate soak the accuracy figures mean nothing, and for overall elongation this configuration is excessive.

<a id="english-section-13"></a>

## Frequently asked questions

### Why use micro-DIC for chip thermal warpage?

A chip sits at the 1-10 mm scale, where conventional DIC cannot resolve edge deformation and contact tools cover the surface. Micro-DIC reads the whole bending pattern rather than one number.

### Why does the soak matter for CTE?

CTE is the slope of displacement against temperature, and that relation only holds when the specimen is uniform. A 2-5 minute soak makes each frame a settled state.

### How are layer gradients read?

With 3D reconstruction the software outputs section effects and gradients between layers. Comparing them with CTE differences shows where stress concentration comes from.

<a id="english-section-14"></a>

## Conclusion

The three applications share one station but read differently: warpage is spatial shape, CTE a process slope, in-situ testing a force-strain relation. Separating the readings and connecting them to FEA validation is what makes the data useful.

<a id="english-section-15"></a>

## References

[Micro-DIC with a thermal chamber for high and low temperature testing](https://www.xtop3d.com/faqdetail/xwgwdsy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
