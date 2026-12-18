# 显微 DIC 的三个单元怎么配：测量系统、显微镜与温度加载

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 三个单元各管一段：成像、放大、温度。本文讲它们怎么对接，以及哪一处配错会最先失效。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三个单元的分工边界](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [DIC 测量系统：相机、光源、标定与制斑](#chinese-section-4)
- [显微镜：约 10 倍放大与双相机适配](#chinese-section-5)
- [温度加载系统：可编程加热与制冷](#chinese-section-6)
- [单元之间的接口](#chinese-section-7)
- [缺一个单元会怎样](#chinese-section-8)
- [三个单元与五步解算的对应](#chinese-section-9)
- [配置搭配时的三组取舍](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 的三个单元是一段光路上的三段，不是三件可以各自采购的设备。DIC 测量系统管成像、标定、制斑与解算；体式显微镜管放大，以约 10 倍光学放大把微米尺度的细节推到相机像素上，并适配两个工业相机；温度加载系统管环境，提供支持加热与制冷的可编程温度控制。三段接好之后，系统给出非接触的 XYZ 三维坐标、位移与应变全场测量，测量视野 1–10 mm，应变测量精度 20 με，翘曲精度 0.1 μm，温度范围 −190 ℃～600 ℃，并支持 CTE 测定与 FEA 比对。配错任何一段，失效都是连锁的：倍率一变，视野、景深、散斑尺寸与标定参数要一起重做；温度一介入，振动与热扰动的影响会被显微视野同步放大。

<a id="chinese-section-2"></a>

## 三个单元的分工边界

三个单元的分工可以用一句话划开：谁产生图像，谁决定图像对应的物理尺度，谁改变样品所处的环境。这三个问题彼此独立又互相牵制，所以配置清单要逐项对齐，而不能只挑其中一项的参数去优化。

| 单元 | 拿到什么 | 交出什么 | 不负责什么 |
|---|---|---|---|
| DIC 测量系统 | 表面散斑与图像序列 | 位移场、应变场与派生量 | 不决定视野大小 |
| 显微镜 | 光路与样品细节 | 像素尺度的放大图像 | 不做相关解算 |
| 温度加载系统 | 温度程序 | 可控的加热与制冷环境 | 不参与成像 |

显微镜放大之后，双相机才能拿到有视差的图像对，立体测量才成立；温度加载系统一旦介入，样品在试验过程中的位置与姿态都要重新确认。把三个单元当成三张独立清单去采购，最后往往卡在接口上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 主要落在哪个单元 | 配置要点 |
|---|---|---|
| 微米尺度全场位移与应变 | 测量系统 + 显微镜 | 双工业相机与约 10 倍放大配套 |
| 1–10 mm 级别视野 | 显微镜 | 倍率与相机靶面一起定 |
| 亚微米级形变分辨 | 显微镜 + 解算软件 | 光学放大叠加亚像素插值 |
| 温度场下的变形 | 温度加载系统 | 可编程加热与制冷，−190 ℃～600 ℃ |
| 稳定的三维基准 | 标定链路 | 标定板与标定装置求解内外参数 |
| CTE 测定与 FEA 比对 | 解算软件后处理 | 热膨胀系数与模型校验数据 |

前五项是测量能力，最后一项把它们接成一条链。视野、放大倍率与相机分辨率是一组互相锁定的约束：换倍率就换视野，换相机就换像素当量，标定参数也要跟着重做。

<a id="chinese-section-4"></a>

## DIC 测量系统：相机、光源、标定与制斑

DIC 测量系统是三个单元里直接产出数据的一段，由相机、光源、标定板和标定装置、制斑套装、软件组成。它在显微场景下的负担比常规 DIC 重：同样一套相机，在 1–10 mm 视野里每个像素对应的物理尺寸小得多，噪声与动态范围直接决定应变读数的下限。

| 组成 | 常规场景下的角色 | 显微场景下的额外要求 |
|---|---|---|
| 相机 | 记录灰度图像 | 两个工业相机成对工作，提供视差 |
| 光源 | 提供稳定照明 | 均匀稳定，避免浅景深下出现阴影 |
| 标定板和标定装置 | 求解内外参数 | 需覆盖显微视野的尺度 |
| 制斑套装 | 做出随机散斑 | 散斑尺寸适配显微镜分辨率 |
| 软件 | 采集与解算 | 支持 2D/3D DIC 与后处理 |

制斑套装常被当成耗材看待，其实是三个单元里最容易决定成败的一环。喷涂、蚀刻或利用自然纹理都可以，判据只有一条：散斑尺寸与显微镜分辨率匹配。

<a id="chinese-section-5"></a>

## 显微镜：约 10 倍放大与双相机适配

显微镜在系统里的作用很单纯：把物理尺寸放大到像素上。约 10 倍光学放大配两个工业相机，是显微 DIC 测量头的典型形态。倍率不是越高越好，倍率上去，视野变窄、景深变浅、进入镜头的光变少。

| 显微镜相关量 | 变化方向 | 连带影响 |
|---|---|---|
| 放大倍率 | 提高 | 视野变窄、景深变浅 |
| 测量视野 | 1–10 mm | 决定能放进去的样品尺寸 |
| 景深 | 变浅 | 离面位移容易造成失焦 |
| 通光量 | 下降 | 需要更长曝光或更稳的光源 |

倍率的选择本质上是视野、景深与信噪比三者的折中。定下倍率，就等于同时定下了样品尺寸上限与散斑尺寸上限。

<a id="chinese-section-6"></a>

## 温度加载系统：可编程加热与制冷

温度加载系统支持加热与制冷，由可编程温度控制实现。它在配置上并不复杂，复杂的是它把另外两个单元的工作条件一起改了：样品在升降温过程中会膨胀，离面位移变大，浅景深下容易失焦。

| 温度相关项 | 数值或形态 | 对另外两个单元的影响 |
|---|---|---|
| 温度范围 | −190 ℃～600 ℃ | 决定绝热与隔振的配套要求 |
| 控制方式 | 可编程温度控制 | 升温、保温、降温按程序执行 |
| 样品离面位移 | 随温度变化 | 可能在景深外失焦，需重新对焦 |
| 基准稳定性 | 依赖平台 | 振动会直接变成虚假位移 |

温度程序一旦写进试验方案，采集节奏就要跟着温度节点走，而不是反过来。这是三个单元里会主动改变试验时序的一段。

<a id="chinese-section-7"></a>

## 单元之间的接口

三个单元之间的接口不多，但每一处都可能是失效点。把接口列出来，比记住单项参数更有用。

| 接口 | 对接的两端 | 配错的后果 |
|---|---|---|
| 光路 | 显微镜与双相机 | 视差不足，三维测量不成立 |
| 标定 | 标定装置与显微视野 | 内外参数与畸变无从求解 |
| 散斑 | 制斑套装与显微镜分辨率 | 子集内纹理不足或被光学抹平 |
| 基准 | 隔振平台与整套工位 | 振动被放大成像素位移 |
| 时序 | 温度程序与图像采集 | 温度未稳就采集，数据带噪 |

五处接口里，光路与标定决定数据能不能算，散斑决定算出来的结果可不可信，基准与时序决定这次试验要不要重做。

<a id="chinese-section-8"></a>

## 缺一个单元会怎样

三个单元是配套关系，不是可选项。拿掉其中一段，剩下的两段凑不出一套可用的系统。

| 缺失项 | 直接后果 | 能否用别的手段补 |
|---|---|---|
| 显微镜 | 视野回到厘米级 | 换常规 DIC，失去显微能力 |
| 双相机 | 只能做 2D 测量 | 离面位移与翘曲无法求解 |
| 标定装置 | 内外参数与畸变未知 | 难以给出可信的三维结果 |
| 制斑套装 | 表面无可追踪纹理 | 相关算法找不到匹配对象 |
| 温度加载系统 | 只能做常温试验 | 热变形与 CTE 测不了 |

缺项的代价通常不在当天显现，而在数据处理阶段：解算能跑完，云图也出得来，只是结论经不起复核。

<a id="chinese-section-9"></a>

## 三个单元与五步解算的对应

散斑制备、图像采集、子集匹配、位移场计算、应变场计算这五步，在显微 DIC 里由三个单元分段承担，显微 DIC 在此基础上增加光学放大与亚像素插值算法。

| 解算步骤 | 主责单元 | 显微下的特殊之处 |
|---|---|---|
| 散斑制备 | 制斑套装 + 显微镜 | 尺寸须适配显微镜分辨率 |
| 图像采集 | 相机 + 光源 + 显微镜 | 景深浅，离面位移易失焦 |
| 子集匹配 | 解算软件 | 子集覆盖的物理尺寸更小 |
| 位移场计算 | 解算软件 | 依赖亚像素插值提高精度 |
| 应变场计算 | 解算软件 | 位移场微分，噪声放大更明显 |

五步与常规 DIC 完全同构，变化在每一步的量级。光学放大把物理尺寸放大到像素上，亚像素插值把像素级读数细化，两者叠加才让测量精度达到纳米量级。

<a id="chinese-section-10"></a>

## 配置搭配时的三组取舍

实际配置时有三组取舍最常出现。第一组是视野与分辨率：把视野压向 1 mm 一端，分辨率上去了，但样品尺寸与装夹都要重做。第二组是放大与稳定性：倍率提高之后，同样的环境振动在图像上被放大成更大的像素位移，隔振条件必须同步升级。第三组是温度与时序：温度范围越宽，升降温过程中的离面位移与热扰动越需要预留时间。三组取舍没有通用解，只有和样品尺度、精度要求、加载方式对得上的那个解。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 把需求拆到三个单元

先定样品尺度、目标精度与加载方式，再逐项落到成像、放大与温度三段配置上。

### 2. 确认显微镜倍率与视野

按样品尺寸选定约 10 倍放大一类的倍率，确认视野落在 1–10 mm 区间且样品能完整放进去。

### 3. 制备并检查散斑

用喷涂、蚀刻或自然纹理做出散斑，在显微镜下确认尺寸与对比度落在可用区间。

### 4. 标定并验证基准

用标定板和标定装置求解内外参数与畸变，再做刚体平移检查确认残余偏差可接受。

### 5. 接入温度程序并采集

按可编程温度控制执行升降温与保温，同步连续采集图像序列，再导入软件解算。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

三个单元配齐之后，显微 DIC 测量系统的价值在于接口已经被对齐过：相机、光源、标定装置、制斑套装、显微镜与解算软件收成一个可用的工位，研究者不必从零拼装三段。成立条件有三条：样品尺度落在 1–10 mm 视野内；表面能做出适配显微镜分辨率的散斑；试验台面有防震平台或气浮隔振台支撑。

这套配置的能力边界也很明确：三个单元对环境振动非常敏感，缺了隔振就拿不到稳定数据；透明样品需要表面处理或改用反射模式光源；设备成本与操作复杂度都高于常规 DIC。当测量只要求宏观应变或一条载荷-位移曲线时，三单元配置属于多余，常规 DIC 或引伸计更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 三个单元里哪一个最先该定？

先定显微镜的倍率与视野，因为它同时锁定了样品尺寸上限、散斑尺寸上限与景深。倍率定不下来，相机与光源的参数都只是纸面数字。

### 已经有工业相机，还需要配显微镜吗？

需要。常规工业镜头直接成像，视野在厘米到米级；显微 DIC 要的是 1–10 mm 视野与亚微米级分辨率，这只能由体式显微镜的光学放大提供。显微镜还负责适配两个工业相机，形成有视差的图像对。

### 温度加载系统是必须的吗？

不是。温度加载系统只在试验需要加热或制冷环境时才是必需的，常温试验可以省略。但一旦介入，观察窗、绝热与热流扰动都要重新考虑，采集节奏也要跟着温度程序走。

<a id="chinese-section-14"></a>

## 结语

三个单元的配法可以归结为一句话：成像、放大、温度各管一段，接口处不能有断点。比起记住单项参数，更该先确认样品尺度、散斑制备与隔振条件这三条前提，它们决定数据能不能用。

<a id="chinese-section-15"></a>

## 参考资料

[DIC显微应变测量系统原理与应用全解析](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Configuring the three units of micro-DIC: measurement set, microscope and thermal loading

## Contents

- [Executive answer](#english-section-1)
- [Where the division of labour falls](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [The measurement set: cameras, light, calibration, patterning](#english-section-4)
- [The microscope: about 10x with two cameras](#english-section-5)
- [The thermal loading unit](#english-section-6)
- [Interfaces between the units](#english-section-7)
- [What happens when one unit is missing](#english-section-8)
- [How the units map onto the five solving steps](#english-section-9)
- [Three trade-offs when configuring](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The three units of micro-DIC are three segments of one optical path, not three devices bought separately. The measurement set handles imaging, calibration, patterning and solving. The stereo microscope handles magnification at roughly 10x and accepts two industrial cameras. The thermal loading unit handles the environment with programmable heating and cooling. Together they deliver non-contact full-field XYZ coordinates, displacement and strain over a 1-10 mm field, with 20 microstrain strain accuracy, 0.1 micrometre warpage accuracy and a range from -190 to 600 degrees Celsius. Misconfigure one segment and the failure cascades.

<a id="english-section-2"></a>

## Where the division of labour falls

The split can be stated in one line: who produces the image, who sets the physical scale behind it, and who changes the environment. The three questions are independent yet coupled.

| Unit | Takes in | Hands over | Not responsible for |
|---|---|---|---|
| Measurement set | Surface speckle and image sequence | Displacement, strain, derived quantities | Field size |
| Microscope | Optical path and specimen detail | Magnified image at pixel scale | Correlation solving |
| Thermal loading unit | Temperature programme | Controlled heating and cooling | Imaging |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Which unit carries it | Configuration point |
|---|---|---|
| Full-field micro displacement and strain | Measurement set plus microscope | Two cameras matched to about 10x |
| Field of 1-10 mm | Microscope | Magnification and sensor size set together |
| Sub-micrometre resolution | Microscope plus software | Magnification stacked with sub-pixel interpolation |
| Deformation under temperature | Thermal loading unit | Programmable control, -190 to 600 degrees Celsius |
| Stable 3D datum | Calibration chain | Target and device solve intrinsics and extrinsics |
| CTE and FEA comparison | Post-processing | Expansion coefficient and model validation data |

<a id="english-section-4"></a>

## The measurement set: cameras, light, calibration, patterning

The measurement set is the segment that directly produces data: cameras, light source, calibration target and device, speckle kit and software. Inside a 1-10 mm field, noise and dynamic range set the strain floor.

| Component | Role in conventional work | Extra demand at micro scale |
|---|---|---|
| Cameras | Record greyscale images | Two cameras paired for disparity |
| Light source | Stable illumination | Even and steady under shallow depth of field |
| Target and calibration device | Solve intrinsics and extrinsics | Must cover the micro field |
| Speckle kit | Create random pattern | Size matched to microscope resolution |
| Software | Capture and solve | 2D/3D DIC and post-processing |

<a id="english-section-5"></a>

## The microscope: about 10x with two cameras

The microscope does one simple job: enlarge physical size onto pixels. Roughly 10x magnification with two industrial cameras is the typical micro-DIC head. Raising it narrows the field and shallows the depth of field.

| Microscope quantity | Direction | Knock-on effect |
|---|---|---|
| Magnification | Up | Narrower field, shallower depth |
| Field of view | 1-10 mm | Sets the specimen size that fits |
| Depth of field | Shallower | Out-of-plane motion defocuses |
| Light throughput | Down | Longer exposure or steadier light |

<a id="english-section-6"></a>

## The thermal loading unit

The thermal loading unit supports heating and cooling through programmable control. What complicates matters is that it changes the working conditions of the other two units: the specimen expands and a shallow depth of field loses focus.

| Thermal item | Value or form | Effect on the other units |
|---|---|---|
| Temperature range | -190 to 600 degrees Celsius | Sets insulation and isolation needs |
| Control | Programmable | Heating, soak and cooling follow a programme |
| Out-of-plane motion | Varies with temperature | May defocus, so refocus |
| Datum stability | Depends on platform | Vibration becomes false displacement |

<a id="english-section-7"></a>

## Interfaces between the units

There are few interfaces between the three units, but each one is a potential failure point. Listing them beats memorising single parameters.

| Interface | Connects | Consequence when mismatched |
|---|---|---|
| Optical path | Microscope and two cameras | Insufficient disparity, 3D fails |
| Calibration | Calibration device and micro field | Intrinsics and distortion unsolvable |
| Speckle | Speckle kit and microscope resolution | Subsets lack texture or blur out |
| Datum | Isolation platform and whole station | Vibration amplified into pixel motion |
| Timing | Temperature programme and capture | Capture before thermal equilibrium |

<a id="english-section-8"></a>

## What happens when one unit is missing

The three units are a matched set, not a menu of options. Remove one segment and the remaining two do not add up to a usable system.

| Missing item | Direct consequence | Possible workaround |
|---|---|---|
| Microscope | Field returns to centimetres | Conventional DIC, micro capability lost |
| Second camera | 2D measurement only | Out-of-plane and warpage unsolvable |
| Calibration device | Intrinsics and distortion unknown | 3D results not defensible |
| Speckle kit | No trackable texture | Correlation finds nothing to match |
| Thermal unit | Room temperature only | Thermal deformation and CTE unavailable |

<a id="english-section-9"></a>

## How the units map onto the five solving steps

Speckle preparation, image capture, subset matching, displacement field and strain field — the five steps are carried across the three units, and micro-DIC adds optical magnification and sub-pixel interpolation.

| Step | Responsible unit | What changes at micro scale |
|---|---|---|
| Speckle preparation | Speckle kit plus microscope | Size matched to resolution |
| Image capture | Cameras, light, microscope | Shallow depth, defocus risk |
| Subset matching | Software | Subset covers smaller physical area |
| Displacement field | Software | Relies on sub-pixel interpolation |
| Strain field | Software | Differentiation amplifies noise |

<a id="english-section-10"></a>

## Three trade-offs when configuring

Three trade-offs come up most often. The first is field against resolution: pushing toward the 1 mm end raises resolution but forces new sizing and fixturing. The second is magnification against stability: at higher magnification the same ambient vibration shows up as larger pixel motion. The third is temperature against timing: the wider the range, the more time out-of-plane motion and thermal disturbance need. None has a universal answer.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Split the need across three units

Settle specimen scale, target accuracy and loading mode, then map each onto imaging, magnification and temperature.

### 2. Fix magnification and field

Choose a magnification around 10x against specimen size and confirm the field falls inside 1-10 mm.

### 3. Prepare and inspect the speckle

Use spraying, etching or natural texture, and confirm size and contrast under the microscope.

### 4. Calibrate and verify the datum

Solve intrinsics, extrinsics and distortion with the target and calibration device, then run a rigid translation check.

### 5. Add the temperature programme and capture

Run heating, soak and cooling under programmable control, capture the sequence in step, then solve.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Once the three units are assembled, the value of a micro-DIC measurement system is that the interfaces have already been aligned: cameras, light source, calibration device, speckle kit, microscope and solving software arrive as one workable station. Three conditions apply: the specimen fits within the 1-10 mm field, the surface can carry a speckle matched to the microscope resolution, and the bench rests on an isolation table or pneumatic platform.

The boundary of this configuration is equally clear. The units are highly sensitive to ambient vibration, and without isolation the data is not stable. Transparent samples need surface treatment or a reflection-mode light source. Cost and operating complexity both exceed conventional DIC. When only macro strain or a single load-displacement curve is required, the three-unit configuration is redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### Which of the three units should be fixed first?

Fix the microscope magnification and field first, because they simultaneously lock the specimen size limit, the speckle size limit and the depth of field. Until magnification is settled, camera and light parameters are paper figures.

### Do I still need a microscope if I already own industrial cameras?

Yes. An industrial lens images directly with a field from centimetres to metres, while micro-DIC needs a 1-10 mm field and sub-micrometre resolution, which only stereo microscope magnification provides.

### Is the thermal loading unit mandatory?

No. It is required only when the test needs a heated or cooled environment, and room-temperature work can omit it. Once involved, viewing window, insulation and thermal disturbance need rethinking.

<a id="english-section-14"></a>

## Conclusion

Configuring the three units comes down to one line: imaging, magnification and temperature each own a segment, and no interface may be left open. Before memorising single parameters, confirm specimen scale, speckle preparation and isolation — those three decide whether the data is usable.
<a id="english-section-15"></a>

## References

[Micro-DIC strain measurement systems: principle and applications](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
