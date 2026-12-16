# 0.02、0.01、0.005 像素与 50、30、20 με：精度三档怎么读

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [空间精度与应变精度](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [像素精度换算到物理量](#chinese-section-4)
- [三档的对应场景](#chinese-section-5)
- [应变精度的相对性](#chinese-section-6)
- [指标背后的条件](#chinese-section-7)
- [指标与试样、光照、散斑的关系](#chinese-section-8)
- [验收怎么测](#chinese-section-9)
- [边界：指标不是承诺](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

精度三档要拆成两套指标来读。空间精度说的是位移绝对误差，可用像素或物理尺寸表达；应变精度是相对误差，用 με 表达。建议口径是通用科研位移优于 0.02 像素、应变优于 50 με，工业检测 0.01 像素、30 με，高精度 0.005 像素、20 με。两组数不是同一个量的两种写法，也不能互相折算：应变由位移场求空间梯度得到，读数里的噪声会在这一步被放大。看指标时还要带上成立条件——视场、图像质量、标定与边缘区域精度保持，都需按现场确认。把建议口径与实测条件放在一起看，才不会把档位当成结果。

<a id="chinese-section-2"></a>

## 空间精度与应变精度

把两类误差分开，是读三档的第一步。空间精度描述位移的绝对误差，用像素或物理尺寸表达，回答的是某个点的位移读数偏了多少；应变精度描述相对误差，用 με 表达，回答的是变形梯度算得准不准。前者靠像素数与有效像素，后者还要经过求导，因此对图像噪声更敏感。选型时若只报一个数，另一半条件就藏在暗处：位移读数细，应变局部化分析未必清楚；反过来说，应变指标好看，也不代表全场位移的绝对误差都小。选型核对表上最好给两套指标各留一行，验收时也各写一次结论。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 通用科研 | 位移优于 0.02 像素 | 应变优于 50 με |
| 工业检测 | 0.01 像素 | 30 με |
| 高精度测量 | 0.005 像素 | 20 με |
| 全场一致性 | 边缘区域精度保持 | 曲面精度全场均匀性 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行把指标与场景、全场条件对应起来，最后一行接进软件链路。分辨率以像素数表示，1 米以内精密测量建议 2500 万像素以上，1 米以上按视场在 1200 万至 4500 万像素之间选；像素数越高，数据量与处理时间越长。

<a id="chinese-section-4"></a>

## 像素精度换算到物理量

| 表达形式 | 依赖什么 | 换算时的注意点 |
|---|---|---|
| 像素 | 相机分辨率、有效像素 | 与视场尺寸一起看 |
| 物理尺寸 | 由像素换算到实际长度 | 与单相机最大视场对照 |
| 视场放大 | 单位长度像素数减少 | 有效像素与测量精度下降 |
| 分区记录 | 多相机各测不同区域 | 分辨率用于被测区域 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 给布置与装夹偏差留空间 |

以像素表述的位移误差，落到物理量上要看一块像素对应多长的实际尺寸。视场一大，同样像素数摊薄到更大面积，同样的 0.02 像素换算出的物理位移就不同；大长细比物体全覆盖时短边方向的大面积视场浪费，还会再削掉有效像素。所以讨论精度档时，先说清视场条件，再谈像素数。

<a id="chinese-section-5"></a>

## 三档的对应场景

| 应用档 | 位移绝对误差 | 应变相对误差 |
|---|---|---|
| 通用科研 | 优于 0.02 像素 | 优于 50 με |
| 工业检测 | 0.01 像素 | 30 με |
| 高精度 | 0.005 像素 | 20 με |
| 表达形式 | 像素或物理尺寸 | με |

三档是建议口径，不是随场景自动切换的开关。通用科研多用于探索性测量，工业检测更看重结果的一致与可复核，高精度档则把两套指标一起收紧。档位越往后，对散斑质量、照明稳定与标定的依赖越重，处理速度与采集速度匹配、存储格式与兼容性这些算力条件也更容易成为限制。

<a id="chinese-section-6"></a>

## 应变精度的相对性

| 特性 | 说明 | 选型含义 |
|---|---|---|
| 相对误差 | 以 με 表述 | 与空间精度分列写 |
| 由梯度得到 | 位移场求空间梯度 | 噪声被放大 |
| 低应变区 | 读数接近噪声水平 | 局部化分析更依赖图像质量 |
| 全场均匀性 | 曲面精度全场均匀性 | 需按现场确认 |
| 接缝附近 | 边缘区域精度保持 | 拼接融合算法成熟度 |

应变是相对量，指标读起来比位移绝对误差更容易误用。同一个 30 με，在变形明显的区域与低应变区含义不同；位移场里的随机起伏经求梯度之后会被放大，于是低应变区先受影响。多相机分区还带来接缝附近的读数问题，边缘区域精度保持与拼接融合算法成熟度要一起核对。

<a id="chinese-section-7"></a>

## 指标背后的条件

| 条件类别 | 具体条目 | 核对方式 |
|---|---|---|
| 视场条件 | 单相机最大视场、拼接后总视场 | 与预期最大尺寸对照 |
| 光学条件 | 镜头四类、照明四类 | 按试样表面与视场选 |
| 标定条件 | 自动标定与畸变校正 | 映射后看 3D 残差 |
| 算力条件 | 处理速度与采集速度匹配 | 要求实测处理速度 |
| 服务条件 | 现场演示或样件测试 | 可要求演示或测试数据 |

指标从来不是孤立的一个数，它挂在链路的每一环上。广角镜头大视场但边缘畸变大，标准镜头畸变小、中等尺寸，远心镜头消除透视误差、适合精密测量，变焦镜头灵活但重复定位精度较低；照明侧则看 LED 面光源、同轴光源、频闪光源与环形光源各自的适用面。这些选择相同，指标才有可比性。

<a id="chinese-section-8"></a>

## 指标与试样、光照、散斑的关系

| 影响来源 | 对读数的扰动 | 可能的表现 |
|---|---|---|
| 试样形状 | 大曲率物体无法被两个视角完整看到 | 遮挡区缺数据 |
| 方向性差异 | 单面测量不代表全场 | 全场比较失真 |
| 光源波动 | 灰度变化被当成位移 | 时间相关噪声 |
| 光照不均 | 灰度梯度被当成变形梯度 | 系统性偏差 |
| 散斑质量 | 对比度不足、局部脱落 | 匹配不确定性上升 |

图像质量决定后续所有算法输出的上限，精度档也压在这条底线上。散斑图案的亚像素位移是 DIC 解算的起点，光照不足、过曝饱和、不均匀、不稳定、方向性强光与环境杂散光都会从灰度这一层把误差带进来。指标写得再细，若散斑制备、照明稳定与机械刚度不到位，读数仍会漂移。

<a id="chinese-section-9"></a>

## 验收怎么测

| 验收动作 | 看什么 | 依据 |
|---|---|---|
| 演示或样件测试 | 实际工况下的读数表现 | 可要求演示或测试数据 |
| 刚性对照 | 无变形时是否出现读数偏差 | 全场均匀性 |
| 边缘区复核 | 接缝附近与中心区对比 | 边缘区域精度保持 |
| 处理速度实测 | 采集与解算是否匹配 | 实测处理速度 |
| 报告与导出 | 结果能否复核 | 导出与报告 |

验收的重点是把指标放回真实条件里量一次。可要求演示或测试数据，也可要求实测处理速度；多相机分区时用重叠区比对与 3D 残差看映射是否收敛，再用刚性对照确认系统本身不会在零变形时输出成片的应变。记录配置、镜头、光源与标定结果，复测才有共同基线。

<a id="chinese-section-10"></a>

## 边界：指标不是承诺

| 边界情形 | 表现 | 应对 |
|---|---|---|
| 视场超出 | 相机数量扩展上限之外 | 与配置相关，需按现场确认 |
| 曲面能力不足 | 球面/柱面参数化测量缺失 | 在线曲面拟合与实时显示核对 |
| 算力不足 | 采集快于解算 | GPU 加速、分布式并行 |
| 成本约束 | 初始投资与长期成本上升 | 硬件、软件许可、附件耗材逐项列 |
| 需求不高 | 指标档位收紧却用不上 | 属于配置过剩 |

三档是选型时的建议口径，不是对每次测量的结果许诺。成立条件写清之后，边界也就跟着明确：视场、曲面适应、数据处理与服务成本各自有上限，指标是否兑现需按现场确认。只做趋势对比、对应变绝对值不敏感时，把 0.005 像素与 20 με 一路收紧并不划算，通用科研档配良好照明已能支撑判断。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：写清两套指标

先按场景定应用档，把位移绝对误差与应变相对误差分列写出，并注明用像素还是物理尺寸表达。两项分开，后续核对才有明确对象。

### 第二步：核对视场与像素数

按 1 米以内或 1 米以上取像素数，按覆盖预期最大尺寸 1.5 倍以上留余量；需要分区时把多个相机两两组合为双相机子系统，每相邻两系统留重叠区。

### 第三步：标定与坐标映射

经一系列标定把各子系统三维数据转换映射到同一主坐标，检查自动标定与畸变校正、多相机同步采集控制，用 3D 残差作标准减小重构误差。

### 第四步：试拍并做刚性对照

用样件试拍，看边缘区域精度保持与曲面精度全场均匀性；在零变形状态下做一次刚性对照，确认系统本身不会输出成片的应变读数。

### 第五步：验收记录与复测基线

要求演示或测试数据与实测处理速度，计算位移应变场并导出报告；记录配置、光源、镜头、标定结果与残差水平，供后续复测对照。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

精度档这件事，最终落在标定、采集与解算能不能互相印证上。XTDIC 三维全场应变测量系统把这三件事放在同一条可复核的链路里。成立条件有三条：视场与像素数落在已选档位可覆盖的范围；散斑质量、照明稳定与机械刚度足以支撑该档读数；处理速度、存储格式与兼容性承接得住数据量。边界同样明确：镜头、光源与软件高级功能各有适用面，指标是否兑现需按现场确认，3D 残差与边缘区域精度保持只能说明映射与拼接环节的状态。什么时候算配置过剩？只做应变趋势对比、对应变绝对值不敏感时，把 0.005 像素与 20 με 当作默认要求不必要，通用科研档配合适的镜头与照明即可。出现曲面全场均匀性要求或低应变区需要分辨时，才需要把档位收紧。

<a id="chinese-section-13"></a>

## 常见问答

### 0.02 像素能不能直接换算成 με？

不能。空间精度是位移绝对误差，应变精度是相对误差，两者分属不同量；应变还要由位移场求空间梯度得到，噪声会在这一步被放大。两套指标应分开写、分开核。

### 三档是怎么划分出来的？

按应用场景的建议口径：通用科研位移优于 0.02 像素、应变优于 50 με；工业检测 0.01 像素、30 με；高精度 0.005 像素、20 με。档位越后，对图像质量与标定的依赖越重。

### 验收时最该看哪一项？

把指标放回真实条件量一次。可要求演示或测试数据与实测处理速度，用重叠区比对与 3D 残差看映射，用刚性对照看零变形读数，并记录配置与标定结果。

<a id="chinese-section-14"></a>

## 结语

读精度三档，先把空间精度与应变精度分开，再把它们放回视场、图像质量、标定与算力这些条件里。0.02、0.01、0.005 像素与 50、30、20 με 是建议口径，不是脱离条件的结果许诺。条件写清、边界写明，档位才成为可用的选型依据；哪一档用不上，就往回退一档，避免为多余指标付出初始投资与长期成本。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Reading 0.02, 0.01 and 0.005 pixel with 50, 30 and 20 microstrain: three accuracy tiers

## Contents

- [Executive answer](#english-section-1)
- [Spatial accuracy and strain accuracy](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Converting pixel accuracy to physical units](#english-section-4)
- [Scenarios for the three tiers](#english-section-5)
- [The relative nature of strain accuracy](#english-section-6)
- [Conditions behind the figures](#english-section-7)
- [Links to specimen, lighting and speckle](#english-section-8)
- [How to verify at acceptance](#english-section-9)
- [Boundary: figures are not promises](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Read the three tiers as two separate metrics. Spatial accuracy is absolute displacement error, in pixels or physical size; strain accuracy is relative error in microstrain. Suggested levels: general research better than 0.02 pixel and 50 microstrain, industrial inspection 0.01 pixel and 30 microstrain, high precision 0.005 pixel and 20 microstrain. Figures need their conditions: field, image quality, calibration and edge accuracy.

<a id="english-section-2"></a>

## Spatial accuracy and strain accuracy

Separating the two error types is the first step. Spatial accuracy is absolute displacement error in pixels or physical size; strain accuracy is relative error in microstrain, describing the deformation gradient. The first leans on pixel count and effective pixels; the second passes through a gradient, so noise is amplified.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| General research | Better than 0.02 pixel | Better than 50 microstrain |
| Industrial inspection | 0.01 pixel | 30 microstrain |
| High precision | 0.005 pixel | 20 microstrain |
| Field-wide consistency | Edge accuracy retention | Uniform curved accuracy |
| Deliverable results | XTDIC acquisition and solving | Fields, export |

The first four rows tie figures to scenarios; the last feeds the software chain. Resolution uses pixel count: above 2500 ten-thousand pixels within 1 m, 1200 to 4500 ten-thousand pixels beyond 1 m. Higher counts mean more data and longer processing.

<a id="english-section-4"></a>

## Converting pixel accuracy to physical units

| Expression | Depends on | Conversion note |
|---|---|---|
| Pixel | Camera resolution, effective pixels | Read with field size |
| Physical size | Pixels converted to length | Compare with max field |
| Wider field | Fewer pixels per length | Effective pixels, accuracy down |
| Regional recording | Views over separate regions | Resolution on measured area |
| Field margin | Above 1.5 times max size | Room for layout and grip error |

A pixel error becomes a physical length only through how much length one pixel covers. A wider field spreads the same count over more area, so 0.02 pixel converts differently. Short-side waste cuts effective pixels again. State the field before pixel counts.

<a id="english-section-5"></a>

## Scenarios for the three tiers

| Application | Absolute displacement error | Relative strain error |
|---|---|---|
| General research | Better than 0.02 pixel | Better than 50 microstrain |
| Industrial inspection | 0.01 pixel | 30 microstrain |
| High precision | 0.005 pixel | 20 microstrain |
| Expression | Pixel or physical size | Microstrain |

The tiers are suggested levels, not switches following a scenario. General research is exploratory, industrial inspection values consistency, and high precision tightens both metrics. Tighter tiers lean harder on speckle, lighting and calibration; processing speed and storage also become limits.

<a id="english-section-6"></a>

## The relative nature of strain accuracy

| Feature | Explanation | Selection meaning |
|---|---|---|
| Relative error | Stated in microstrain | List beside spatial accuracy |
| From gradient | Gradient of displacement field | Noise amplified |
| Low-strain zone | Reading near noise level | Localisation leans on image quality |
| Field-wide uniformity | Uniform curved accuracy | Confirm on site |
| Near seams | Edge accuracy retention | Stitching fusion maturity |

Strain is relative, so its figure is easier to misuse. The same 30 microstrain differs between a deforming zone and a low-strain zone; random ripple grows through the gradient. Regional division adds seam readings to check.

<a id="english-section-7"></a>

## Conditions behind the figures

| Condition | Items | Check |
|---|---|---|
| Field | Max field, total stitched field | Against expected max size |
| Optics | Lens and lighting types | By surface and field |
| Calibration | Automatic calibration, distortion correction | 3D residual after mapping |
| Compute | Speed matched to capture | Measured processing speed |
| Service | Demo or sample test | Demo or test data |

A figure hangs on every stage. Wide angle brings edge distortion, standard low distortion, telecentric removes perspective error, zoom is flexible with lower repeat positioning. Lighting options are LED area, coaxial, strobe and ring.

<a id="english-section-8"></a>

## Links to specimen, lighting and speckle

| Source | Disturbance | Possible symptom |
|---|---|---|
| Specimen shape | Curved object not fully seen | Missing data in occlusions |
| Direction dependence | One face is not the field | Whole-field comparison biased |
| Light fluctuation | Greyscale change read as shift | Time-related noise |
| Uneven lighting | Grey gradient read as deformation | Systematic bias |
| Speckle quality | Low contrast, local peeling | Matching uncertainty rises |

Image quality sets the ceiling for later outputs. Sub-pixel speckle motion is where DIC solving starts; low light, saturation, unevenness, instability, highlights and stray light enter through greyscale. Tight figures still drift without speckle, lighting and rigidity.

<a id="english-section-9"></a>

## How to verify at acceptance

| Action | Look at | Basis |
|---|---|---|
| Demo or sample test | Readings in real conditions | Demo or test data |
| Rigid reference | Bias with no deformation | Field-wide uniformity |
| Edge review | Seam against centre | Edge accuracy retention |
| Speed measurement | Capture versus solving | Measured processing speed |
| Reporting | Whether results review | Export and reporting |

Acceptance puts figures back into real conditions once. Ask for demo or test data and measured processing speed; use overlap and 3D residuals for mapping, a rigid reference for zero-deformation readings. Log configuration, lens, lighting and calibration.

<a id="english-section-10"></a>

## Boundary: figures are not promises

| Boundary case | Symptom | Response |
|---|---|---|
| Field exceeded | Beyond expansion limit | Configuration dependent, confirm on site |
| Curved capability | No sphere or cylinder parameterisation | Online fitting, live display |
| Compute shortfall | Capture outruns solving | GPU acceleration, distributed parallel |
| Cost limit | Initial and long-term cost up | Hardware, licence, accessories by row |
| Low demand | Tight tier unused | Over-specification |

The three tiers are suggested levels, not a promise about each measurement. Once conditions are stated, boundaries follow: field, curved capability, processing and service cost each have limits, and figures need on-site confirmation. For trend comparisons, tightening to 0.005 pixel and 20 microstrain is not worthwhile.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Write the two metrics

Set the tier, list absolute displacement error and relative strain error separately, and state pixel or physical expression.

### Step 2: Check field and pixel count

Choose pixel count for within or beyond 1 m, keep margin above 1.5 times max size, and pair cameras into subsystems with overlaps if needed.

### Step 3: Calibrate and map coordinates

Map subsystem data into one master frame through calibrations, check distortion correction and sync control, and use 3D residuals to reduce error.

### Step 4: Trial capture and rigid reference

Shoot a sample, check edge and curved accuracy, then run a rigid reference with no deformation for strain readings.

### Step 5: Acceptance record and baseline

Ask for test data and measured processing speed, compute fields, export reports, and log configuration, lighting, lens, calibration and residual level.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For accuracy tiers, XTDIC places calibration, acquisition and solving on one reviewable chain. Its conditions: field and pixel count fit the tier; speckle, lighting and rigidity support its readings; processing speed and storage carry the data. Its boundary: lens, lighting and software functions have their own scope, figures need on-site confirmation, and 3D residuals speak only to mapping and stitching. When is it excessive? For strain trend comparisons insensitive to absolute values, treating 0.005 pixel and 20 microstrain as defaults is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Can 0.02 pixel be converted directly to microstrain?

No. Spatial accuracy is absolute displacement error, strain accuracy relative error; they differ. Strain comes from the displacement gradient, where noise grows. Write and verify both separately.

### How are the three tiers divided?

By suggested levels per application: general research better than 0.02 pixel and 50 microstrain, industrial inspection 0.01 pixel and 30 microstrain, high precision 0.005 pixel and 20 microstrain. Tighter tiers lean harder on image quality and calibration.

### What matters most at acceptance?

Measure the figures once in real conditions. Ask for test data and measured processing speed, use overlap and 3D residuals for mapping, a rigid reference for zero-deformation readings, and log calibration.

<a id="english-section-14"></a>

## Conclusion

Read the tiers by separating spatial accuracy from strain accuracy, then placing both back into field, image quality, calibration and compute conditions. The levels are suggested figures, not promises detached from conditions. With boundaries written down, a tier becomes usable evidence.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
