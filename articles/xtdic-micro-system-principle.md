# 显微 DIC 测量系统原理与组成全解析：三个单元、五步解算与关键指标

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [显微 DIC 是什么：显微镜加 DIC](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [三个单元各管什么](#chinese-section-4)
- [五步解算在显微下怎么走](#chinese-section-5)
- [光学放大与亚像素插值的位置](#chinese-section-6)
- [关键指标怎么读](#chinese-section-7)
- [五类应用场景](#chinese-section-8)
- [选购时看哪五条](#chinese-section-9)
- [显微 DIC 成立的条件与配置过剩](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 是把体式显微镜和数字图像相关法叠在一起的测量方案：显微镜负责把微米尺度的细节放大到相机的像素上，DIC 负责从图像序列里追出位移、再微分出应变。整套系统由三个单元构成——DIC 测量系统、约 10 倍光学放大的显微镜、可编程的温度加载系统；解算仍然是散斑制备、图像采集、子集匹配、位移场计算、应变场计算这五步，只是多了一层光学放大与亚像素插值。它换来的是 1–10 mm 视野、20 με 应变精度、0.1 μm 翘曲精度和 −190 ℃～600 ℃ 温度范围这些能力，代价是对振动极度敏感、散斑制备难度陡增、设备成本与操作复杂度都远高于常规 DIC。

<a id="chinese-section-2"></a>

## 显微 DIC 是什么：显微镜加 DIC

DIC 本身是非接触的图像分析方法：在被测表面做随机散斑图案，连续拍摄，利用算法追踪像素点的位移，算出应变分布。显微 DIC 在这条链前面接了一台体式显微镜，把测量尺度压到微米甚至纳米量级，分辨率可达亚微米级。

| 层面 | 常规 DIC | 显微 DIC |
|---|---|---|
| 成像前端 | 工业镜头直接成像 | 体式显微镜光学放大 |
| 典型视野 | 厘米到米级 | 1–10 mm |
| 空间分辨率 | 像素对应毫米量级 | 亚微米级 |
| 散斑制备 | 喷漆即可 | 需适配显微镜分辨率 |
| 环境要求 | 一般隔振即可 | 建议防震平台或气浮隔振台 |

差别不在算法，而在前端放大与随之而来的一切约束：视野变小、景深变浅、散斑要更细、振动要更小。理解这一点，才不会拿常规 DIC 的经验去套显微场景。显微量级下，任何一个环节的疏漏都会在结果里被同步放大。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 微米尺度全场位移与应变 | 显微 DIC 测量头（显微镜 + 双工业相机） | XYZ 3D 坐标、位移、应变全场 |
| 1–10 mm 级别视野 | 约 10 倍光学放大显微镜 | 视场与样品尺寸匹配 |
| 亚微米级形变分辨 | 光学放大 + 亚像素插值算法 | 纳米量级测量精度 |
| 温度场下的变形 | 可编程温度加载系统 | −190 ℃～600 ℃ 范围 |
| CTE 测定与 FEA 比对 | DIC 分析软件后处理 | 热膨胀系数、模型校验 |
| 图像进入解算 | XTDIC 采集与解算链路 | 直接输出云图与曲线 |

前五项是测量能力，最后一项把它们接成一条链。注意视野、放大倍率与相机分辨率三者是一组约束：换倍率就换视野，换相机就换像素当量，标定参数也要跟着重做。

<a id="chinese-section-4"></a>

## 三个单元各管什么

| 单元 | 组成 | 承担的任务 |
|---|---|---|
| DIC 测量系统 | 相机、光源、标定板和标定装置、制斑套装、软件 | 成像、标定、制斑与解算 |
| 显微镜 | 约 10 倍光学放大，适配两个工业相机 | 把微观细节放大到像素尺度 |
| 温度加载系统 | 支持加热与制冷的可编程温度控制 | 提供可控温度环境 |

三个单元是配套关系，不是可选项。显微镜放大后，双相机才能拿到有视差的图像对，立体测量才成立；温度加载系统一旦介入，观察窗、绝热与热流扰动都要重新考虑。缺了标定装置，显微下的内外参与畸变无从求解；缺了制斑套装，显微尺度的散斑根本做不出来。

<a id="chinese-section-5"></a>

## 五步解算在显微下怎么走

| 步骤 | 做法 | 显微下的特殊之处 |
|---|---|---|
| 散斑制备 | 喷涂、蚀刻或利用自然纹理 | 散斑尺寸须适配显微镜分辨率 |
| 图像采集 | 不同加载状态下连续拍摄 | 景深浅，离面位移易失焦 |
| 子集匹配 | 参考图取 subset，在变形图中找最佳匹配位置 | 子集覆盖的物理尺寸更小 |
| 位移场计算 | 相关性系数最大化确定每个子集位移 | 依赖亚像素插值提高精度 |
| 应变场计算 | 对位移场做微分运算 | 噪声放大更明显 |

五步与常规 DIC 完全同构，变化在每一步的量级。散斑尺寸与显微镜分辨率的匹配是第一道关：过大则子集内纹理不足，过小则被光学系统抹平。

<a id="chinese-section-6"></a>

## 光学放大与亚像素插值的位置

显微 DIC 在常规五步之外多出两层：光学放大和亚像素插值。前者把物理尺寸放大到像素上，后者把像素级的位移读数细化到亚像素。两者叠加，才让测量精度达到纳米量级。

| 层级 | 作用 | 边界 |
|---|---|---|
| 光学放大 | 提高单位物理尺寸的像素数 | 受视野与景深反向约束 |
| 亚像素插值 | 细化位移读数 | 依赖散斑灰度质量 |
| 两者叠加 | 纳米量级测量精度 | 不弥补振动与对焦问题 |

放大倍率不是越高越好。倍率上去，视野变窄、景深变浅、进入镜头的光变少，任何一点振动在图像上都被放大成像素位移。所以倍率的选择其实是视野、景深与信噪比三者的折中。

<a id="chinese-section-7"></a>

## 关键指标怎么读

| 指标 | 数值 | 读法与成立条件 |
|---|---|---|
| 测量视野 | 1–10 mm | 取决于放大倍率与相机靶面 |
| 应变测量精度 | 20 με | 与散斑质量、振动水平直接相关 |
| 翘曲精度 | 0.1 μm | 需 3D 测量与稳定基准 |
| 温度范围 | −190 ℃～600 ℃ | 取决于温控单元与绝热设计 |
| 测量方式 | 非接触 | 无附加刚度、不损伤样品 |
| 输出 | 全场 XYZ 坐标、位移、应变 | 可做 CTE 测定与 FEA 比对 |

这些指标不能拆开横评。20 με 的应变精度是在特定散斑与隔振条件下成立的；0.1 μm 的翘曲精度要求三维测量与稳定基准；温度范围要看温控单元与绝热设计能否配套。拿到指标先问条件，再问边界。参数表上并列的一行数字，往往对应着完全不同的试验前提。

<a id="chinese-section-8"></a>

## 五类应用场景

| 领域 | 典型对象 | 要解决的问题 |
|---|---|---|
| 材料科学 | 金属、陶瓷、聚合物 | 微尺度下的力学行为 |
| MEMS | 微结构器件 | 受力、热、电作用下的变形 |
| 生物医学 | 细胞、组织、生物材料 | 微观应变与力学特性 |
| 电子封装 | 焊点、芯片 | 热循环或机械载荷下的可靠性 |
| 薄膜与涂层 | 薄膜试样 | 弯曲、拉伸过程中的应力分布 |

五类场景的共同前提是样品尺度落在显微 DIC 的视野内，且表面能做出可识别的散斑。透明样品要先做表面处理或改用反射模式光源；生物样品还要额外考虑湿度与活性保持。

<a id="chinese-section-9"></a>

## 选购时看哪五条

| 建议 | 具体看什么 | 容易被忽略的点 |
|---|---|---|
| 明确测量需求 | 尺度、精度、加载方式 | 尺度定不下来，后面全是空谈 |
| 相机与镜头性能 | 分辨率、噪声水平、动态范围 | 噪声水平直接决定应变下限 |
| 软件功能 | 2D/3D DIC、热力耦合、自动化流程 | 自动化决定批量试验的可行性 |
| 售后服务 | 培训、维护、升级 | 显微系统对操作习惯依赖高 |
| 定制与扩展性 | 特殊工况、未来研究方向 | 温控与夹具往往要定制 |

五条里最该先落地的是第一条。尺度、精度、加载方式没定清楚，相机和镜头的参数就只是纸面数字，后面每一次调整都会连带改标定与散斑方案。

<a id="chinese-section-10"></a>

## 显微 DIC 成立的条件与配置过剩

| 判断项 | 成立条件 | 不成立时的走向 |
|---|---|---|
| 样品尺度 | 落在 1–10 mm 视野内 | 超出视野要考虑拼接或换方案 |
| 散斑制备 | 尺寸适配显微镜分辨率 | 做不出散斑则数据不可用 |
| 环境振动 | 防震平台或气浮隔振台 | 振动直接变成虚假位移 |
| 温度需求 | 落在 −190 ℃～600 ℃ 内 | 超范围要定制或换路线 |
| 精度需求 | 需要亚微米级或 20 με 级 | 宏观精度够用则不必上显微 |

什么时候不划算：如果样品本身是厘米级以上、应变变化幅度不小、只需要宏观的载荷-位移曲线，常规 DIC 或引伸计就能给出结论，显微 DIC 的视野、景深与振动约束反而成了负担。这类场景属于配置过剩，多花的钱买的是用不上的分辨率。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确测量需求

先定样品尺度、目标精度与加载方式，据此判断是否真的需要显微量级，再反推放大倍率与视野。

### 2. 制备与检查散斑

按显微镜分辨率选择喷涂、蚀刻或自然纹理方案，在体式显微镜下确认散斑尺寸与对比度落在可用区间。

### 3. 架设三个单元

装好显微镜、双相机与光源，配置温度加载系统与隔振平台，确认样品在视野内且对焦清晰。

### 4. 标定并做刚性验证

用标定板和标定装置求解相机内外参数与畸变，再做一次刚体平移检查，确认残余偏差在可接受范围。

### 5. 采集与后处理

按加载程序连续采集图像序列，导入软件做子集匹配与应变解算，输出云图、曲线与 CTE 等派生量。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

显微 DIC 测量系统在这条链上的定位，是把显微镜、双相机、标定装置、制斑套装与解算软件收成一套可用的工位，让研究者不必从零拼装各环节。成立条件有三条：样品尺度落在 1–10 mm 视野内，表面能做出适配显微镜分辨率的散斑，试验环境有防震平台或气浮隔振台支撑。

边界同样清楚：它对环境振动非常敏感，没有隔振就拿不到稳定数据；透明样品需要表面处理或反射模式光源；设备成本与操作复杂度都高于常规 DIC。当测量只要求宏观应变或整条载荷曲线时，这套配置属于多余，常规 DIC 或引伸计更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 显微 DIC 系统能否测量透明样品？

透明样品通常需要先做表面处理，例如喷涂散斑，或者在反射模式下配合特殊光源使用，否则难以获得足够的图像对比度。直接拍透明表面，算法找不到可追踪的灰度特征。

### 测量前如何制备散斑？

可以用喷漆、激光蚀刻、纳米颗粒沉积等方法，关键在于散斑尺寸要适配显微镜分辨率，避免过大或过小。过大则子集内纹理不足，过小则被光学系统抹平成一片灰。

### 显微 DIC 与传统应变片相比有哪些优势？

DIC 提供全场数据而非单点测量，不破坏样品表面，可适应复杂变形模式。但设备成本与操作复杂度更高，且对环境振动更敏感。选之前先看你要的是全场云图还是几个点的读数。

<a id="chinese-section-14"></a>

## 结语

显微 DIC 做的事很直接：把显微镜接到 DIC 前面，把测量尺度从厘米压到微米。三个单元、五步解算、几项关键指标，都是为这件事服务的。搞清楚样品尺度、散斑制备与隔振条件这三条前提，比记住一串指标数字更有用——它们决定了数据能不能用。

<a id="chinese-section-15"></a>

## 参考资料

[DIC显微应变测量系统原理与应用全解析](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Micro-DIC measurement systems explained: three units, five solving steps and key indicators

## Contents

- [Executive answer](#english-section-1)
- [What micro-DIC is: a microscope plus DIC](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [What each of the three units does](#english-section-4)
- [How the five solving steps run at micro scale](#english-section-5)
- [Where optical magnification and sub-pixel interpolation sit](#english-section-6)
- [Reading the key indicators](#english-section-7)
- [Five application areas](#english-section-8)
- [Five points for selection](#english-section-9)
- [Conditions and over-configuration](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Micro-DIC stacks a stereo microscope in front of digital image correlation. The microscope enlarges micrometre-scale detail onto camera pixels; DIC tracks displacement in the image sequence and differentiates it into strain. Three units make up the system: the DIC measurement set, a microscope at roughly 10x magnification, and a programmable thermal loading unit. Solving still follows five steps — speckle preparation, image capture, subset matching, displacement field computation and strain field computation — with optical magnification and sub-pixel interpolation added on top. The payoff is a 1-10 mm field, 20 microstrain accuracy, 0.1 micrometre warpage accuracy and a range from -190 to 600 degrees Celsius. The price is extreme sensitivity to vibration, far harder speckle preparation, and higher cost and operating complexity.

<a id="english-section-2"></a>

## What micro-DIC is: a microscope plus DIC

DIC itself is a non-contact image analysis method: a random speckle pattern is applied to the surface, images are captured continuously, and an algorithm tracks pixel motion to compute strain. Micro-DIC adds a stereo microscope ahead of that chain, pushing the measurement scale to micrometres or even nanometres, with sub-micrometre resolution.

| Layer | Conventional DIC | Micro-DIC |
|---|---|---|
| Imaging front end | Industrial lens directly | Stereo microscope magnification |
| Typical field | Centimetres to metres | 1-10 mm |
| Spatial resolution | Millimetres per pixel | Sub-micrometre |
| Speckle preparation | Spray paint suffices | Must match microscope resolution |
| Environment | Basic isolation | Isolation table or pneumatic platform |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Full-field micro displacement and strain | Micro-DIC head with microscope and two cameras | XYZ coordinates, displacement, strain fields |
| Field of 1-10 mm | Microscope at about 10x | Field matched to specimen size |
| Sub-micrometre resolution | Magnification plus sub-pixel interpolation | Nanometre-level measurement |
| Deformation under temperature | Programmable thermal loading unit | -190 to 600 degrees Celsius |
| CTE and FEA comparison | DIC analysis software | Expansion coefficient, model validation |
| Images into the solver | XTDIC capture and solving chain | Direct maps and curves |

<a id="english-section-4"></a>

## What each of the three units does

| Unit | Components | Task |
|---|---|---|
| DIC measurement set | Cameras, light source, calibration target and device, speckle kit, software | Imaging, calibration, patterning, solving |
| Microscope | About 10x, two industrial cameras | Enlarge detail to pixel scale |
| Thermal loading unit | Programmable heating and cooling | Controlled temperature environment |

<a id="english-section-5"></a>

## How the five solving steps run at micro scale

| Step | Method | What changes at micro scale |
|---|---|---|
| Speckle preparation | Spraying, etching or natural texture | Size must match microscope resolution |
| Image capture | Continuous capture under loading | Shallow depth, out-of-plane motion defocuses |
| Subset matching | Subset from reference image located in deformed image | Subset covers a much smaller physical area |
| Displacement field | Correlation maximum per subset | Relies on sub-pixel interpolation |
| Strain field | Differentiate the displacement field | Noise amplification more visible |

<a id="english-section-6"></a>

## Where optical magnification and sub-pixel interpolation sit

Micro-DIC adds two layers beyond the five steps: optical magnification raises the pixel count per physical length, and sub-pixel interpolation refines pixel-level displacement readings. Together they bring measurement accuracy to the nanometre range.

| Layer | Function | Boundary |
|---|---|---|
| Optical magnification | More pixels per physical size | Trades against field and depth |
| Sub-pixel interpolation | Finer displacement readings | Depends on greyscale quality |
| Combined | Nanometre-level accuracy | Does not fix vibration or focus |

<a id="english-section-7"></a>

## Reading the key indicators

| Indicator | Value | How to read it |
|---|---|---|
| Field of view | 1-10 mm | Set by magnification and sensor size |
| Strain accuracy | 20 microstrain | Tied to speckle quality and vibration |
| Warpage accuracy | 0.1 micrometre | Needs 3D measurement and a stable datum |
| Temperature range | -190 to 600 degrees Celsius | Depends on thermal unit and insulation |
| Method | Non-contact | No added stiffness, no surface damage |
| Output | Full-field XYZ, displacement, strain | Supports CTE and FEA comparison |

<a id="english-section-8"></a>

## Five application areas

| Area | Typical objects | Question to answer |
|---|---|---|
| Materials science | Metals, ceramics, polymers | Mechanical behaviour at micro scale |
| MEMS | Microstructures | Deformation under force, heat, electric load |
| Biomedicine | Cells, tissue, biomaterials | Micro strain and mechanical properties |
| Electronic packaging | Solder joints, chips | Reliability under thermal cycling or load |
| Films and coatings | Thin specimens | Stress distribution in bending and tension |

<a id="english-section-9"></a>

## Five points for selection

| Point | What to check | Commonly missed |
|---|---|---|
| Define the need | Scale, accuracy, loading mode | Without scale nothing else is meaningful |
| Camera and optics | Resolution, noise, dynamic range | Noise sets the strain floor |
| Software | 2D/3D DIC, thermo-mechanical coupling, automation | Automation decides batch feasibility |
| Service | Training, maintenance, upgrades | Micro systems rely on operator habits |
| Customisation | Special conditions, future directions | Thermal and fixture work is often custom |

<a id="english-section-10"></a>

## Conditions and over-configuration

| Check | Condition | When it fails |
|---|---|---|
| Specimen scale | Inside the 1-10 mm field | Stitching or another route |
| Speckle preparation | Matched to microscope resolution | Data unusable |
| Vibration | Isolation table or pneumatic platform | Vibration becomes false displacement |
| Temperature | Within -190 to 600 degrees Celsius | Custom unit or other route |
| Accuracy need | Sub-micrometre or 20 microstrain | Conventional DIC is enough |

When is it not worth it? For centimetre-scale specimens with visible strain changes where only a load-displacement curve is needed, conventional DIC or an extensometer answers the question. Micro-DIC then costs field, depth and vibration constraints for resolution nobody uses.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the measurement need

Settle specimen scale, target accuracy and loading mode, then decide whether micro scale is truly required before choosing magnification and field.

### 2. Prepare and inspect the speckle

Pick spraying, etching or natural texture against the microscope resolution, and confirm size and contrast under the microscope.

### 3. Set up the three units

Mount microscope, two cameras and light source, configure the thermal unit and isolation platform, and confirm the specimen sits in focus inside the field.

### 4. Calibrate and run a rigid check

Solve intrinsics, extrinsics and distortion with the calibration target, then run a rigid translation test to confirm residual bias.

### 5. Capture and post-process

Capture the image sequence under the loading programme, run subset matching and strain solving, and output maps, curves and derived quantities such as CTE.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The role of a micro-DIC measurement system here is to assemble microscope, two cameras, calibration device, speckle kit and solving software into one workable station. Three conditions apply: the specimen fits within the 1-10 mm field, the surface can carry a speckle matched to the microscope resolution, and the test sits on an isolation table or pneumatic platform.

The boundary is equally clear: high sensitivity to vibration, extra treatment for transparent samples, and higher cost and operating complexity. When only macro strain or a full load curve is required, this configuration is excessive.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a micro-DIC system measure transparent samples?

Transparent samples usually need surface treatment such as sprayed speckle, or a special light source in reflection mode. Otherwise there is not enough image contrast and the algorithm finds no trackable features.

### How is the speckle prepared before measurement?

Spray paint, laser etching or nanoparticle deposition all work. The key is that speckle size matches the microscope resolution — too large and subsets lack texture, too small and the optics blur it into flat grey.

### What advantages does micro-DIC have over strain gauges?

DIC gives full-field data rather than single points, does not damage the surface, and handles complex deformation modes. It costs more, is harder to operate and is more sensitive to vibration. Decide first whether you need a map or a few readings.

<a id="english-section-14"></a>

## Conclusion

Micro-DIC does one straightforward thing: it puts a microscope in front of DIC and pushes the scale from centimetres to micrometres. Three units, five solving steps and a handful of indicators all serve that. Understanding specimen scale, speckle preparation and isolation matters more than memorising figures — they decide whether the data is usable.

<a id="english-section-15"></a>

## References

[Micro-DIC strain measurement systems: principle and applications](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
