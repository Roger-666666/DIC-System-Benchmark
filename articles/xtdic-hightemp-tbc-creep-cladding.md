# 热障涂层、燃烧室蠕变与包壳管颈缩：三类高温数据怎么读

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 三类高温试验各自给出一组数字：1200 ℃ 下涂层边缘 1.5% 的应变集中、850 ℃ 与 100 小时条件下小于 3% 的蠕变误差、600 ℃ 高温水中的颈缩萌生。本文讲这些数字各自的口径与读法。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三类试验各自要什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [热障涂层失效分析](#chinese-section-4)
- [燃烧室面板热变形与蠕变](#chinese-section-5)
- [核燃料包壳性能评估](#chinese-section-6)
- [三组数字的口径](#chinese-section-7)
- [从读数到机理](#chinese-section-8)
- [读不出的部分](#chinese-section-9)
- [与仿真对账](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

三类高温试验读到的其实是三种不同性质的信息。热障涂层（TBC）在热循环载荷下给出的是全场应变分布，1200 ℃ 下涂层边缘应变集中达到 1.5%，说的是「哪里最先出问题」；燃烧室面板在 850 ℃、恒定载荷下 100 小时后的蠕变应变与理论模型预测误差小于 3%，说的是「模型算得准不准」；锆合金包壳管在 600 ℃ 高温高压水或蒸汽中呈现的局部颈缩萌生与扩展，说的是「过程进行到哪一步」。三个数字都不能脱离试验条件单独引用，也都不能直接换算成寿命。把它们放在一起读之前，先分清各自属于哪一类信息，比记住数值本身更重要。

<a id="chinese-section-2"></a>

## 三类试验各自要什么

三者的试样形态、时间尺度与介质都不一样，因此对测量提出的要求也不同。涂层看的是薄层与界面，蠕变看的是长时间慢变过程，包壳看的是管状试样在介质里的局部失稳。

| 试验对象 | 时间尺度 | 介质 | 测量要什么 |
|---|---|---|---|
| 涡轮叶片热障涂层 | 热循环多次 | 燃气环境 | 薄层全场应变分布 |
| 燃烧室面板 | 100 小时级 | 高温燃气 | 长时间慢变应变 |
| 锆合金包壳管 | 持续升压升温 | 高温高压水或蒸汽 | 局部颈缩的萌生与扩展 |

三类试验的共同点是都需要非接触的全场数据：涂层要看边缘和界面附近，蠕变要看整个标距段，颈缩要看管壁上哪一处先鼓起来。位置事先并不知道，所以单点布置等于赌位置。时间尺度也差得远：涂层关心的是每次循环里的瞬态变化，蠕变关心的是上百小时累积下来的慢变，颈缩则介于两者之间，是一个由慢到快的过程。介质同样不能忽略，燃气环境与高温高压水对光路和设备的要求并不一样。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 薄层与界面附近可分辨 | 陶瓷基散斑，高倍率成像 | 涂层边缘应变可读 |
| 长时间保温下图案稳定 | 耐高温陶瓷基涂料或刻蚀图案 | 100 小时尺度不失效 |
| 慢变过程不被漂移污染 | 背景参考点与时序分析 | 蠕变应变可信 |
| 介质环境下成像 | 耐高温视窗与冷却防护 | 相机在安全距离成像 |
| 局部失稳可捕捉 | 全场连续采集 | 颈缩萌生位置可见 |

这张表的读法是从左往右：先确认试验是否真的需要这一条，再看右边的配置。三类试验对同一行的需求强度并不一样，涂层最在意薄层分辨，蠕变最在意长时间稳定与漂移控制，包壳最在意介质环境下的连续采集。

<a id="chinese-section-4"></a>

## 热障涂层失效分析

| 观察对象 | 试验条件 | 读到的信息 |
|---|---|---|
| 涂层全场应变分布 | 热循环载荷 | 界面剥离与涂层开裂机制 |
| 涂层边缘 | 1200 ℃ | 应变集中达到 1.5% |
| 界面附近 | 热循环过程中 | 剥离从何处起始 |
| 涂层表面 | 循环次数累积 | 开裂的萌生与扩展 |

涡轮叶片热障涂层失效分析要做的是测量涂层在热循环载荷下的全场应变分布，据此揭示界面剥离与涂层开裂机制。1200 ℃ 下 TBC 涂层边缘应变集中达到 1.5%，这个数字的意义是位置：边缘是应变水平明显高于别处的区域，也就是失效敏感区。它不说明涂层一定在那里剥离，也不说明还能撑多少次循环。热循环载荷下涂层与基体的热膨胀并不一致，界面附近的应变梯度正是这种失配的直接体现，所以全场分布比任何单点读数都更能说明问题。

<a id="chinese-section-5"></a>

## 燃烧室面板热变形与蠕变

| 项目 | 条件或结果 |
|---|---|
| 材料 | 某型合金 |
| 温度 | 850 ℃ |
| 载荷 | 恒定载荷 |
| 时长 | 100 小时 |
| 结果 | 蠕变应变测量值与理论模型预测误差小于 3% |

燃烧室面板热变形与蠕变这组数据要读的是「模型与实验对得上」。某型合金在 850 ℃、恒定载荷下，100 小时后的蠕变应变测量值与理论模型预测误差小于 3%。小于 3% 的口径是这一次测量与这一次预测之间的偏差，不是模型在所有温度与时长下都被验证过。换个温度档或换个时长，误差是多少，需要重新测。长时试验里还有一个容易被忽略的成分：设备与环境的慢变漂移。100 小时尺度上，这点漂移若不被辨识出来，就会混进蠕变应变里，让「模型对得上」变成一种巧合。

<a id="chinese-section-6"></a>

## 核燃料包壳性能评估

| 观察内容 | 条件 | 读到的信息 |
|---|---|---|
| 蠕变 | 高温高压水或蒸汽 | 长期变形累积 |
| 肿胀 | 高温高压水或蒸汽 | 尺寸与形状变化 |
| 爆破行为 | 升压至失效 | 失效时刻与位置 |
| 局部颈缩 | 600 ℃ 高温水中 | 萌生与扩展过程 |

核燃料包壳性能评估是在高温高压水或蒸汽环境中测量锆合金包壳管的蠕变、肿胀与爆破行为，600 ℃ 高温水中可呈现包壳管局部颈缩的萌生与扩展。颈缩萌生是局部失稳的起点，它出现在管壁的哪一处、什么时候出现，要靠连续的全场采集才能看到；单帧图像或单点读数很难判断它是否已经开始。管状试样还有一层麻烦：圆周方向上的变形并不均匀，事先贴好的测点很可能正好落在颈缩区域之外。

<a id="chinese-section-7"></a>

## 三组数字的口径

| 数字 | 完整条件 | 属于哪一类信息 |
|---|---|---|
| 1.5% 应变集中 | 1200 ℃、TBC 涂层边缘 | 位置与水平 |
| 小于 3% 误差 | 850 ℃、恒定载荷、100 小时 | 模型与实验的偏差 |
| 颈缩萌生 | 600 ℃ 高温水 | 过程阶段 |

把这三组数字并列时要小心：它们不在同一个维度上。1.5% 是一个应变水平，小于 3% 是一个相对误差，颈缩萌生是一个过程状态。任何一条脱离条件单独引用，都会丢掉最关键的一半信息。写报告时把这三行都补上完整条件，读的人才不会把「应变水平」和「模型偏差」混为一谈。

<a id="chinese-section-8"></a>

## 从读数到机理

| 读到的现象 | 支持的机理判断 | 还需要什么 |
|---|---|---|
| 边缘应变集中 | 边缘是界面剥离的敏感区 | 循环次数与界面状态 |
| 蠕变应变与模型吻合 | 本构模型在该工况可用 | 其他温度与时长的验证 |
| 局部颈缩萌生 | 局部失稳已开始 | 扩展速率与爆破时刻 |

全场数据的价值在于把「哪里」和「多大」同时给出，剩下的机理判断仍需要结合材料状态、载荷历史与温度条件。数据本身不会说话，它只是把假设放到可以检验的位置。三类试验里这一点都成立：涂层要看界面，蠕变要看本构，包壳要看失稳判据，测到的应变只是这些判断的输入之一。

<a id="chinese-section-9"></a>

## 读不出的部分

应变集中不能直接换算成寿命，蠕变误差小于 3% 不能推广到其他工况，颈缩萌生也不能外推出爆破时刻。DIC 给出的是试样表面散斑承载的位移与应变，界面深处的脱粘、氧化层厚度、内部缺陷都不在读数范围内。温度场需要靠实时温度场映射单独获取，热膨胀引起的表观应变也要靠它分离。这几条限制对三类试验都适用，写结论时把它们一起写进去，比事后补充更诚实。

<a id="chinese-section-10"></a>

## 与仿真对账

| 对账环节 | 实验提供 | 仿真提供 |
|---|---|---|
| 涂层失效 | 全场应变分布 | 界面应力与剥离判据 |
| 蠕变 | 100 小时尺度应变 | 本构模型预测 |
| 包壳 | 颈缩萌生位置 | 局部失稳判据 |

对账的前提是两边的时间基准、载荷历史与坐标定义一致。蠕变这类长时试验尤其要注意：加载与升温的先后顺序不同，得到的应变历史也不同。包壳试验还要把升压速率与温度曲线对齐，否则仿真里的失稳时刻和实验里的颈缩时刻不在同一个时间轴上。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定条件与判读目标

把温度、载荷、时长与介质写清楚，明确要读的是位置、水平、偏差还是过程阶段。

### 2. 验证散斑在工况下稳定

用实际试样在目标温度与介质下验证陶瓷基散斑的附着力与对比度能否撑过计划时长。

### 3. 配防护与标定

装好耐高温视窗与冷却防护罩，完成标定并记录基准状态与参考点。

### 4. 连续采集与跟踪

按工况连续采集图像序列，跟踪参考点与关键区域，必要时启用热漂移补偿。

### 5. 解算与对账

解算全场位移与应变，与温度场数据和仿真结果对照，并标出不可解读的部分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这三类试验里承担的是同一件事：非接触地给出试样表面的全场位移与应变，让涂层边缘、标距段整体与管壁局部都落在同一张结果里。成立条件有三条：散斑在目标温度与介质下撑过计划时长；防护与冷却让相机在安全距离稳定成像；背景参考点与时序信息足以把慢变漂移从结果里剥离。

边界要讲在前面：只看单点应变时，全场测量并不必要；试验时长很短、漂移累积有限时，复杂补偿属于多余；工况简单、接触式手段能覆盖时，整套光学链路并不划算。1.5%、小于 3%、颈缩萌生这三组数字，都只有在各自条件被完整复现时才读得出来。条件对不上时，与其勉强引用，不如重做试验。

<a id="chinese-section-13"></a>

## 常见问答

### 1.5% 的应变集中意味着涂层快失效了吗？

不能这么说。它是 1200 ℃ 下涂层边缘的应变水平，说明边缘是失效敏感区。是否失效还要看热循环次数、界面状态与裂纹扩展。

### 蠕变误差小于 3% 能说明模型准确吗？

只能说明在这一个工况下对得上。850 ℃、恒定载荷、100 小时是这组数据的完整条件，换温度或换时长需要重新验证。

### 颈缩萌生为什么需要全场测量？

因为颈缩出现在管壁哪一处事先并不知道，单点布置容易错过。全场连续采集才能看到萌生位置与扩展过程。

<a id="chinese-section-14"></a>

## 结语

三类高温数据读的是三种信息：涂层边缘的 1.5% 是位置，850 ℃ 与 100 小时下小于 3% 的蠕变误差是模型偏差，600 ℃ 高温水中的颈缩萌生是过程阶段。把条件补全、把口径说清、把读不出的部分标出来，比记住三个数字更有用。下一次看到这三个数值时，先问条件是什么，再问它属于哪一类信息。

<a id="chinese-section-15"></a>

## 参考资料

[DIC高温全场应变测量系统：高温环境下应变监测应用优势？](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Thermal barrier coatings, combustor creep and cladding necking: how to read three kinds of high-temperature data

## Contents

- [Executive answer](#english-section-1)
- [What each test demands](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Thermal barrier coating failure](#english-section-4)
- [Combustor panel creep](#english-section-5)
- [Fuel cladding assessment](#english-section-6)
- [How to state the three numbers](#english-section-7)
- [From readings to mechanisms](#english-section-8)
- [What cannot be read](#english-section-9)
- [Reconciling with simulation](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The three tests deliver three different kinds of information. A thermal barrier coating (TBC) under thermal cycling gives a full-field strain distribution, with edge concentration reaching 1.5% at 1200 degrees Celsius, which answers where failure starts. Combustor panel creep at 850 degrees Celsius over 100 hours agrees with model prediction to within 3%, which answers how good the model is.

<a id="english-section-2"></a>

## What each test demands

Specimen shape, time scale and medium differ across the three, so the measurement requirements differ too. Coatings concern thin layers and interfaces, creep concerns a slow long process, and cladding concerns local instability of a tube inside a medium.

| Test object | Time scale | Medium | What the measurement needs |
|---|---|---|---|
| Turbine blade TBC | Repeated thermal cycles | Gas environment | Full-field strain in a thin layer |
| Combustor panel | 100-hour scale | Hot gas | Slow long-term strain |
| Zirconium alloy cladding tube | Continuous heating and pressurisation | Pressurised water or steam | Initiation and growth of local necking |

All three need non-contact full-field data: the coating edge and interface, the whole gauge section for creep, and the place on the tube wall where bulging begins. That place is unknown in advance, so point placement is a bet.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Thin layer and interface resolvable | Ceramic speckle, high magnification | Coating edge strain readable |
| Pattern stable over a long hold | Ceramic paint or etched pattern | Survives the 100-hour scale |
| Slow process free of drift | Reference points and time-series analysis | Creep strain credible |
| Imaging in a medium | Heat-resistant window and cooling protection | Camera at a safe distance |
| Local instability captured | Continuous full-field capture | Necking location visible |

Read this table left to right: confirm the test really needs the row, then look at the configuration.

<a id="english-section-4"></a>

## Thermal barrier coating failure

| Observed | Test condition | What is read |
|---|---|---|
| Coating full-field strain | Thermal cycling load | Interface debonding and cracking mechanisms |
| Coating edge | 1200 degrees Celsius | Concentration reaching 1.5% |
| Near the interface | During cycling | Where debonding starts |
| Coating surface | As cycles accumulate | Crack initiation and growth |

The task is to measure the full-field strain distribution of the coating under thermal cycling and use it to reveal interface debonding and cracking mechanisms. The 1.5% at 1200 degrees Celsius is positional: the edge is where strain is clearly higher, so it is the failure-sensitive zone. It does not prove the coating debonds there.

<a id="english-section-5"></a>

## Combustor panel creep

| Item | Condition or result |
|---|---|
| Material | A certain alloy |
| Temperature | 850 degrees Celsius |
| Load | Constant load |
| Duration | 100 hours |
| Result | Measured creep strain within 3% of model prediction |

This data set is about agreement between model and experiment. The error below 3% is the deviation between this measurement and this prediction, not a general validation across all temperatures and durations. At another temperature or duration the error must be measured again.

<a id="english-section-6"></a>

## Fuel cladding assessment

| Observed | Condition | What is read |
|---|---|---|
| Creep | Pressurised water or steam | Long-term deformation |
| Dimensional growth | Pressurised water or steam | Change in size and shape |
| Burst behaviour | Pressurisation to failure | Failure time and location |
| Local necking | 600 degrees Celsius water | Initiation and growth |

The assessment measures creep, dimensional growth and burst behaviour of zirconium alloy cladding tubes in pressurised water or steam, and 600 degrees Celsius water shows initiation and growth of local necking. Where and when necking begins can only be seen through continuous full-field capture.

<a id="english-section-7"></a>

## How to state the three numbers

| Number | Full condition | Kind of information |
|---|---|---|
| 1.5% strain concentration | 1200 degrees Celsius, TBC edge | Location and level |
| Error below 3% | 850 degrees Celsius, constant load, 100 hours | Model versus experiment deviation |
| Necking initiation | 600 degrees Celsius water | Process stage |

Care is needed when listing them side by side: they are not on the same dimension. One is a strain level, one a relative error, one a process state. Quoting any without its condition loses half the information.

<a id="english-section-8"></a>

## From readings to mechanisms

| Observed phenomenon | Mechanism it supports | What is still needed |
|---|---|---|
| Edge strain concentration | The edge is debond-sensitive | Cycle count and interface state |
| Creep matches the model | The constitutive model works here | Validation at other temperatures |
| Necking initiation | Local instability has begun | Growth rate and burst moment |

Full-field data gives where and how much at once, while mechanism judgement still needs material state, load history and temperature. Data does not speak by itself; it puts assumptions where they can be checked.

<a id="english-section-9"></a>

## What cannot be read

Strain concentration does not convert directly into life, an error below 3% does not extend to other conditions, and necking initiation does not extrapolate to the burst moment. DIC returns displacement and strain carried by surface speckle, so deep debonding, oxide thickness and internal defects are outside its readings. The temperature field must be mapped separately.

<a id="english-section-10"></a>

## Reconciling with simulation

| Reconciliation step | Experiment provides | Simulation provides |
|---|---|---|
| Coating failure | Full-field strain distribution | Interface stress and debonding criterion |
| Creep | Strain at the 100-hour scale | Constitutive model prediction |
| Cladding | Necking location | Local instability criterion |

Reconciliation assumes both sides share the same time base, load history and coordinates. Long creep tests make this especially important, since changing the order of loading and heating changes the strain history.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the condition and the reading goal

Write down temperature, load, duration and medium, and decide whether the reading is location, level, deviation or process stage.

### 2. Verify speckle stability in the condition

Use the real specimen at the target temperature and medium to check adhesion and contrast over the planned duration.

### 3. Fit protection and calibration

Install the window and cooling shroud, complete calibration, and record the baseline state and reference points.

### 4. Capture continuously and track

Capture the sequence continuously, track reference points and key regions, and enable drift compensation where needed.

### 5. Solve and reconcile

Solve displacement and strain, compare with temperature data and simulation, and mark what cannot be interpreted.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system does the same job in all three tests: non-contact full-field displacement and strain on the specimen surface, so the coating edge, the gauge section and the tube wall land in one result. Three conditions apply: speckle survives the planned duration at the target temperature and medium; protection and cooling keep imaging stable from a safe distance; and reference points and time series are enough to strip slow drift from the result.

The boundary comes first: when only point strain matters, full-field measurement is unnecessary; when the test is short and drift is limited, elaborate compensation is redundant; and when contact methods cover a simple condition, the optical chain is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Does a 1.5% strain concentration mean the coating is about to fail?

No. It is the strain level at the coating edge at 1200 degrees Celsius, showing the edge is failure-sensitive. Failure also depends on cycle count, interface state and crack growth.

### Does a creep error below 3% prove the model is accurate?

It only shows agreement at this one condition. 850 degrees Celsius, constant load and 100 hours are the full condition; another temperature or duration needs fresh validation.

### Why does necking initiation need full-field measurement?

Because where necking appears on the tube wall is unknown in advance, and point placement can miss it. Continuous full-field capture shows where it starts and how it grows.

<a id="english-section-14"></a>

## Conclusion

Three kinds of high-temperature data carry three kinds of information: 1.5% at the coating edge is a location, an error below 3% at 850 degrees Celsius over 100 hours is a model deviation, and necking initiation at 600 degrees Celsius water is a process stage. Stating the condition, the convention and what cannot be read matters more than memorising three numbers.

<a id="english-section-15"></a>

## References

[High-temperature full-field strain measurement system and its advantages](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
