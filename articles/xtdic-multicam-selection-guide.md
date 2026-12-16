# 多相机 DIC 系统怎么选：分辨率、帧率、精度与视场逐项拆

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么需要多相机](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [分辨率档位与数据量](#chinese-section-4)
- [采集速度三档](#chinese-section-5)
- [位移与应变两套精度指标](#chinese-section-6)
- [视场覆盖与曲面适应](#chinese-section-7)
- [数据处理与软件功能](#chinese-section-8)
- [镜头、照明与服务支持](#chinese-section-9)
- [成本与选型核对表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

选多相机 DIC 系统，不是把相机数量往上堆，而是让分辨率、采集速度、精度指标与视场覆盖各自对上测量需求。相机分辨率有限，有效视场就有限；大长细比物体全覆盖会在短边方向留下大片视场浪费，大曲率物体又无法被两个视角完整看到。多相机把多个相机两两组合为双相机子系统，各测不同区域，再经标定映射到同一主坐标，用 3D 残差减小重构误差，得到全场三维变形。逐项拆开看：1 米以内精密测量取 2500 万像素以上，1 米以上按视场在 1200 万至 4500 万像素之间选；静态或准静态 100–500 fps，中速 1000–10000 fps，冲击 10000 fps 以上；精度按 0.02、0.01、0.005 像素与 50、30、20 με 分档。

<a id="chinese-section-2"></a>

## 为什么需要多相机

从单相机走到多相机，触发点往往不是精度数字不够，而是视场与几何先卡住。相机分辨率有限，对应的有效视场也有限；想用一幅图像装下大长细比物体，短边方向会出现大面积视场浪费，落到试样上的有效像素随之减少，测量精度跟着下降。大曲率物体更难：两个视角无法同时把它完整看到，遮挡区没有数据。不同方向的力学性能可能完全不同，只测一个面并不代表全场。三个或更多视角的价值就在这里：把分辨率用在被测区域上，得到全场三维变形。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 大长细比或大曲率对象 | 多个视角分区记录 | 分辨率用于被测区域，减少短边浪费 |
| 全场三维变形 | 子系统映射到同一主坐标 | 输出统一坐标下的三维数据 |
| 相邻区域接得上 | 每相邻两系统留重叠区 | 用 3D 残差减小重构误差 |
| 动态过程 | 按变形时间选采集速度 | 静态、中速、冲击分档匹配 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行是选型侧的输入，最后一行把它接进软件链路。分辨率、速度、精度与视场四项要一起定，单独把某一项抬高，数据量与处理时间会先涨起来。

<a id="chinese-section-4"></a>

## 分辨率档位与数据量

| 视场条件 | 像素档位 | 代价与说明 |
|---|---|---|
| 1 米以内精密测量 | 2500 万像素以上 | 有效像素充足，数据量与处理时间更长 |
| 1 米以上按视场 | 1200 万至 4500 万像素 | 随视场大小在区间内取 |
| 常见像素数表示 | 2000 万、4500 万 | 以像素数描述相机等级 |
| 更高分辨率 | 与配置相关 | 更大数据量、更长处理时间 |

像素数只是分辨率的表达方式，真正决定单位长度上能分到多少像素。视场一大，同样的像素数摊薄到更大的面积，亚像素位移的读数就更依赖图像质量。所以 1 米以内与 1 米以上给出的是两个不同取法，而不是一条连续上扬的曲线。

<a id="chinese-section-5"></a>

## 采集速度三档

| 过程类型 | 变形时间 | 采集速度 |
|---|---|---|
| 静态或准静态 | 超过 1 秒 | 100–500 fps |
| 中速 | 0.01–1 秒 | 1000–10000 fps |
| 高速冲击 | 小于 0.01 秒 | 10000 fps 以上 |
| 更高端配置 | 与配置相关 | 高端可达 100 万 fps |

分档的依据是变形持续的时间，不是加载设备的名义速度。时间越短，同一段过程里能拿到的帧数越吃紧，光源强度与存储也要跟着抬。把静态试验按冲击档配，数据先堆起来；把冲击按静态档配，过程只剩几帧，中间怎么变形就看不到了。多相机分区之后，各子系统要按同一档速度同步采集，帧间时刻对不齐，拼接处的读数就没法比较。

<a id="chinese-section-6"></a>

## 位移与应变两套精度指标

| 应用档 | 空间精度（位移绝对误差） | 应变精度（相对误差） |
|---|---|---|
| 通用科研 | 优于 0.02 像素 | 优于 50 με |
| 工业检测 | 0.01 像素 | 30 με |
| 高精度 | 0.005 像素 | 20 με |
| 表达形式 | 像素或物理尺寸 | 相对误差，με |

空间精度说的是位移的绝对误差，可以用像素，也可以换算成物理尺寸；应变精度是相对误差，用 με 表达。两者不能互相替代：位移读数细，不代表应变场的局部化也清楚，因为应变由位移场求空间梯度得到，噪声会在这一步被放大。多相机分区后还要看边缘区域精度保持，接缝附近的读数与中心区不一致时，全场比较就失去意义。选型时把两套指标分开写进核对表，比只报一个数更有用。

<a id="chinese-section-7"></a>

## 视场覆盖与曲面适应

| 核对项 | 要问什么 | 判断依据 |
|---|---|---|
| 单相机最大视场 | 一个视角能装多大 | 与试样尺寸对照 |
| 相机数量扩展上限 | 还能加多少组 | 与配置相关 |
| 拼接后总视场 | 合起来覆盖多大 | 覆盖预期最大尺寸 1.5 倍以上 |
| 边缘区域精度保持 | 接缝附近读数是否稳 | 需按现场确认 |
| 曲面适应 | 球面/柱面参数化测量 | 曲面精度全场均匀性 |
| 融合算法 | 拼接融合算法成熟度 | 在线曲面拟合与实时显示 |

视场留余量是给布置误差和装夹偏差用的，1.5 倍以上这个口径针对预期最大尺寸。曲面侧可要求演示或测试数据，看曲面精度是否全场均匀，以及在线曲面拟合与实时显示能不能跑通；这两项属于软件能力，不是加相机就能自动得到。

<a id="chinese-section-8"></a>

## 数据处理与软件功能

| 环节 | 基本功能 | 高级功能 |
|---|---|---|
| 采集 | 实时预览与参数调节、多相机同步采集控制 | 自动化测量脚本 |
| 标定 | 自动标定与畸变校正 | 亚像素匹配精度提升 |
| 计算 | 位移应变场计算 | 应变局部化分析、曲面拟合与参数化测量 |
| 交付 | 导出与报告 | 与有限元交换数据 |
| 算力 | 处理速度与采集速度匹配 | GPU 加速、分布式并行 |

存储格式与兼容性也要一起问，并要求实测处理速度。采集速度抬上去之后，处理速度跟不上，多出来的帧只会变成排队的数据；GPU 加速与分布式并行针对这一环节，不能替代前端的图像质量。

<a id="chinese-section-9"></a>

## 镜头、照明与服务支持

| 类别 | 选项 | 适用面 |
|---|---|---|
| 镜头 | 广角 | 大视场、边缘畸变大 |
| 镜头 | 标准 | 畸变小、中等尺寸 |
| 镜头 | 远心 | 消除透视误差、精密测量 |
| 镜头 | 变焦 | 灵活、重复定位精度较低 |
| 照明 | LED 面光源 | 均匀、低发热、多数场景 |
| 照明 | 同轴光源 | 消除镜面反射、光滑表面 |
| 照明 | 频闪光源 | 瞬间高强度、高速测量 |
| 照明 | 环形光源 | 减少阴影、立体结构 |

服务侧看售前咨询、定制方案、现场演示或样件测试与技术团队背景；交付之后看培训、资料案例库与远程支持。这些条目不改变成像链路，却决定多相机布置能不能在现场落地。

<a id="chinese-section-10"></a>

## 成本与选型核对表

| 成本口径 | 包含内容 | 核对动作 |
|---|---|---|
| 初始投资 | 硬件、软件许可、附件耗材、集成安装调试 | 按分区数量逐项列 |
| 长期成本 | 维护校准、软件升级、备件周期、能耗耗材 | 按使用周期估 |
| 数据处理 | 存储格式与兼容性 | 要求实测处理速度 |
| 曲面能力 | 球面/柱面参数化测量 | 要求演示或测试数据 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 与单相机最大视场对照 |

把成本与能力放在同一张表里，才看得见配置过剩：分辨率、帧率、精度档都按上限取，初始投资与长期成本同时上去，而测量需求只用到其中一小段。核对表的用法是逐行写需求值与配置值，差得多的那几行先回退。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：把需求写成四项

先写清被测尺寸与形状、变形持续时间、要的是位移还是应变场、以及视场与曲面要求。四项定下来，分辨率、采集速度与精度档才有依据。

### 第二步：分区与重叠区布置

把多个相机两两组合为双相机子系统，各测不同区域；相机可平行阵列成一排，每相邻两系统留出重叠区，再按覆盖预期最大尺寸 1.5 倍以上留视场余量。

### 第三步：标定与坐标映射

经一系列标定把各子系统三维数据转换映射到同一主坐标，检查畸变校正与多相机同步采集控制是否生效，并用 3D 残差作标准减小重构误差。

### 第四步：试拍与参数复核

用样件试拍，看边缘区域精度保持、曲面精度全场均匀性与实时预览；核对帧率与光源强度、存储格式与实测处理速度，必要时调整参数。

### 第五步：数据交付与归档

计算位移应变场，做应变局部化分析与导出报告；记录配置、标定结果、残差水平与处理耗时，作为后续复测的对照基线。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

分档选完之后，还要看系统能不能把各档参数真正串起来。XTDIC 三维全场应变测量系统把分区采集、坐标映射与全场解算合成一条可核对的链路。成立条件有三条：被测对象超出单相机或双相机可完整看到的视场与曲率范围；不同区域的三维变形需要落在同一主坐标下比较；采集速度与精度档和变形时间、位移应变要求对得上。边界也清楚：它替代不了散斑制备、照明稳定与机械刚度，镜头、光源与软件高级功能各有适用面，指标是否兑现需按现场确认。什么时候算配置过剩？试样尺寸小、变形时间超过 1 秒、只要一个面的应变趋势时，分区、重叠区与统一主坐标带来的工作量不必要，单相机或双相机形态加合适的镜头与照明就够用。反过来，出现大长细比物体短边视场浪费、大曲率物体遮挡或单面数据解释不了全场时，才该把分区数量往上加。

<a id="chinese-section-13"></a>

## 常见问答

### 多相机是不是等于把多个相机一起拍？

不是简单叠加。多个相机两两组合为双相机子系统，各测不同区域，每相邻两系统有重叠区；之后经标定把三维数据映射到同一主坐标，并用 3D 残差减小重构误差。

### 分辨率选 2000 万还是 4500 万，怎么定？

看视场：1 米以内精密测量建议 2500 万像素以上，1 米以上按视场在 1200 万至 4500 万像素之间选。像素数越高，数据量越大、处理时间越长，够用即可。

### 拼接后总视场要留多少余量？

建议覆盖预期最大尺寸 1.5 倍以上，同时核对单相机最大视场、相机数量扩展上限与边缘区域精度保持。曲面对象还要看球面/柱面参数化测量与曲面精度全场均匀性。

<a id="chinese-section-14"></a>

## 结语

多相机选型的顺序是：先认清单相机与双相机在视场、曲率与方向性上的局限，再按尺寸与时间给分辨率和采集速度定档，把位移与应变两套精度指标分开写，最后用视场余量、数据处理与服务成本收口。逐项拆开，配置才有依据；哪一项说不出对应的测量需求，哪一项就该往回退一档。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# How to choose a multi-camera DIC system: resolution, frame rate, accuracy and field of view, item by item

## Contents

- [Executive answer](#english-section-1)
- [Why more cameras are needed](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Resolution tiers and data volume](#english-section-4)
- [Three speed tiers](#english-section-5)
- [Two accuracy metrics: displacement and strain](#english-section-6)
- [Field coverage and curved-surface capability](#english-section-7)
- [Data processing and software functions](#english-section-8)
- [Lenses, lighting and service support](#english-section-9)
- [Cost and a selection checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Choosing a multi-camera DIC system is not about stacking camera counts. Resolution, acquisition speed, accuracy figures and field coverage each need to match the measurement demand. Multiple cameras form stereo subsystems over separate regions, then map into one master frame using 3D residuals. Every item needs its own tier.

<a id="english-section-2"></a>

## Why more cameras are needed

The trigger for more views is usually geometry, not a weak accuracy figure. Camera resolution is finite, so the usable field is finite. Covering a slender object wastes a large band on the short side, and two views cannot fully see a strongly curved object at once. Direction-dependent behaviour also means one face is not the whole field. Three or more views spend resolution on the measured area and return full-field 3D deformation.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Slender or curved object | Multiple views over separate regions | Resolution spent on measured area |
| Full-field 3D deformation | Subsystems mapped to one master frame | Data in a common coordinate frame |
| Adjacent regions joined | Overlap between neighbouring systems | 3D residual reduces reconstruction error |
| Dynamic process | Speed tier from deformation time | Static, medium, impact |
| Deliverable results | XTDIC acquisition and solving | Displacement and strain fields, export |

The first four rows are selection inputs; the last connects them to the software chain. Resolution, speed, accuracy and field must be fixed together.

<a id="english-section-4"></a>

## Resolution tiers and data volume

| Field condition | Pixel tier | Cost or note |
|---|---|---|
| Precision work within 1 m | Above 2500 ten-thousand pixels | More data, longer processing |
| Beyond 1 m | 1200 to 4500 ten-thousand pixels | Set by field size |
| Common ratings | 2000 or 4500 ten-thousand pixels | Pixel count expresses resolution |
| Higher resolution | Configuration dependent | Larger data, longer processing |

Pixel count is only a way to state resolution; what matters is how many pixels fall on a unit length. A wider field spreads the same count over more area, so sub-pixel displacement reads depend more on image quality.

<a id="english-section-5"></a>

## Three speed tiers

| Process | Deformation time | Acquisition speed |
|---|---|---|
| Static or quasi-static | Over 1 s | 100 to 500 fps |
| Medium speed | 0.01 to 1 s | 1000 to 10000 fps |
| High-speed impact | Under 0.01 s | Above 10000 fps |
| Higher-end setups | Configuration dependent | Up to 100 ten-thousand fps |

The tier follows deformation duration, not the nominal speed of the loading device. Shorter events leave fewer frames, so lighting intensity and storage rise with the tier. All subsystems must share one tier and capture in sync.

<a id="english-section-6"></a>

## Two accuracy metrics: displacement and strain

| Application tier | Spatial accuracy | Strain accuracy |
|---|---|---|
| General research | Better than 0.02 pixel | Better than 50 microstrain |
| Industrial inspection | 0.01 pixel | 30 microstrain |
| High precision | 0.005 pixel | 20 microstrain |
| Expression | Pixel or physical size | Relative error in microstrain |

Spatial accuracy is absolute displacement error, in pixels or physical size. Strain accuracy is relative error in microstrain. They are not interchangeable: strain comes from the spatial gradient of displacement, where noise grows. Write both metrics into the checklist instead of quoting one number.

<a id="english-section-7"></a>

## Field coverage and curved-surface capability

| Check | Question | Basis |
|---|---|---|
| Max field of one camera | How large one view covers | Compared with specimen size |
| Expansion limit | How many more groups | Configuration dependent |
| Total stitched field | Combined coverage | Above 1.5 times expected max size |
| Edge accuracy | Stable readings near seams | Confirm on site |
| Curved surfaces | Sphere or cylinder parameterisation | Uniform accuracy over the field |
| Fusion algorithm | Maturity of stitching fusion | Online fitting and live display |

Field margin absorbs layout and grip error. For curved objects, ask for demo or test data on field-wide accuracy and online fitting.

<a id="english-section-8"></a>

## Data processing and software functions

| Stage | Basic functions | Advanced functions |
|---|---|---|
| Acquisition | Live preview, sync capture control | Automated measurement scripts |
| Calibration | Automatic calibration, distortion correction | Sub-pixel matching refinement |
| Solving | Displacement and strain fields | Localisation analysis, surface fitting |
| Delivery | Export and reporting | Finite element data exchange |
| Compute | Processing speed matched to capture | GPU acceleration, distributed parallel |

Ask also about storage format, compatibility and measured processing speed. If capture outruns processing, extra frames only queue up; GPU acceleration and distributed parallel address that stage, not image quality at the front end.

<a id="english-section-9"></a>

## Lenses, lighting and service support

| Category | Option | Where it fits |
|---|---|---|
| Lens | Wide angle | Large field, strong edge distortion |
| Lens | Standard | Low distortion, medium size |
| Lens | Telecentric | Removes perspective error, precision |
| Lens | Zoom | Flexible, lower repeat positioning |
| Lighting | LED area light | Uniform, low heat, most scenes |
| Lighting | Coaxial light | Removes specular reflection, smooth surfaces |
| Lighting | Strobe light | Instant high intensity, high speed |
| Lighting | Ring light | Fewer shadows, solid structures |

Service covers pre-sale consulting, custom plans, demos or sample tests; after delivery, training, case libraries and remote support matter.

<a id="english-section-10"></a>

## Cost and a selection checklist

| Cost item | Contents | Check |
|---|---|---|
| Initial investment | Hardware, software licence, accessories, integration | List per region group |
| Long-term cost | Maintenance calibration, upgrades, spares, consumables | Estimate over service life |
| Data handling | Storage format and compatibility | Ask for measured speed |
| Curved capability | Sphere or cylinder parameterisation | Ask for demo or test data |
| Field margin | Above 1.5 times expected max size | Compare with single-camera max field |

Putting cost beside capability exposes over-specification: upper-bound tiers raise initial and long-term cost while demand uses a small part. Write a demand value and a configuration value per row, then roll back the widest gaps.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Write the demand as four items

State size and shape, deformation duration, whether displacement or strain is the target, and field and surface needs. The four fix the tiers.

### Step 2: Lay out regions and overlaps

Combine cameras into stereo subsystems over separate regions, arrange them in a parallel row, and leave overlap between every neighbouring pair.

### Step 3: Calibrate and map coordinates

Use a series of calibrations to map each subsystem data into one master frame, then apply 3D residuals to reduce reconstruction error.

### Step 4: Trial capture and parameter review

Shoot a sample, check edge accuracy and live preview, then verify frame rate, lighting intensity, storage format and measured processing speed.

### Step 5: Deliver data and archive

Compute displacement and strain fields, export reports, and record configuration, calibration, residual level and processing time as a baseline.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Within this tiering method, XTDIC positions itself as a checkable chain joining regional capture, coordinate mapping and full-field solving. Its conditions: the object exceeds the field or curvature a single view or a stereo pair can see; regional 3D deformation must be compared in one master frame; speed and accuracy tiers match event time and required quantities. Its boundary: no substitute for speckle preparation, stable lighting or rigidity, and figures need on-site confirmation. When excessive? For small specimens, slow events or one-face trends, extra regions and overlaps are unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Do multiple cameras simply mean capturing together?

No. Cameras are combined pairwise into stereo subsystems over separate regions with overlaps; calibration then maps data into one master frame and 3D residuals reduce reconstruction error.

### How to choose between 2000 and 4500 ten-thousand pixels?

By field: within 1 m for precision work choose above 2500 ten-thousand pixels; beyond 1 m choose between 1200 and 4500 ten-thousand pixels. Higher counts mean more data and longer processing.

### How much margin should the stitched field keep?

Above 1.5 times the expected maximum size, while checking single-camera max field, expansion limit and edge accuracy retention. Curved objects also need sphere or cylinder parameterisation.

<a id="english-section-14"></a>

## Conclusion

The order is: recognise the field, curvature and direction limits of one or two views, tier resolution and speed by size and time, write the two accuracy metrics separately, then close with field margin, processing and service cost.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
