# 为什么上多相机：视场浪费、大曲率与分辨率利用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [单相机的视场天花板](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [大长细比试样的短边浪费](#chinese-section-4)
- [大曲率与多方向力学性质](#chinese-section-5)
- [子系统的划分与重叠区](#chinese-section-6)
- [统一主坐标与 3D 残差](#chinese-section-7)
- [相机并行阵列的布置](#chinese-section-8)
- [多机带来的新问题](#chinese-section-9)
- [什么时候两台就够](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

上多相机的理由不是相机越多越细，而是单相机或双相机有几处几何上绕不过去的天花板。分辨率有限使有效视场有限；大长细比物体要全覆盖，短边方向就会空出大面积视场，有效像素与测量精度一起被摊薄；大曲率物体又无法同时被两个视角完整看到。不同方向的力学性能可能完全不同，单面测量不代表全场。把多个相机两两组合为双相机子系统、各测不同区域，再经标定映射到同一主坐标并用 3D 残差减小重构误差，分辨率才被用在被测区域上，得到全场三维变形。

<a id="chinese-section-2"></a>

## 单相机的视场天花板

视场天花板的起点是相机分辨率，不是镜头能看多远。像素数决定了一幅图像能承载多少可分辨的细节，视场放大到某个尺寸，单位长度分到的像素就不够用；缩回视场，物体又装不进来。双相机立体补上了第三维，却没有把这块天花板抬高：两个视角仍要各自看到同一片区域，区域一大，两边同样摊薄。于是分辨率、有效视场与测量精度被绑在一起，加视角数量才是把分辨率分配到不同区域、让每块区域都留住有效像素的办法。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 大长细比对象 | 多个视角各记部分区域 | 短边方向不再空出大片视场 |
| 大曲率对象 | 分区视角互补遮挡 | 不同方向的表面都进入数据 |
| 全场三维变形 | 子系统映射到同一主坐标 | 各区结果落在统一坐标下 |
| 区域之间的衔接 | 每相邻两系统留重叠区 | 用 3D 残差减小重构误差 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行处理的是几何分配，最后一行把分配后的图像接进软件链路。相机数量扩展上限与拼接后总视场属于配置侧条件，需按现场确认，不能只凭视角数量推算。

<a id="chinese-section-4"></a>

## 大长细比试样的短边浪费

| 现象 | 成因 | 后果 |
|---|---|---|
| 短边方向大面积空白 | 单幅视场按长边尺寸取 | 视场被无试样的区域占掉 |
| 有效像素下降 | 分辨率摊薄到整个画幅 | 亚像素位移读数更依赖图像质量 |
| 测量精度下降 | 单位长度像素数减少 | 位移与应变场分辨率受限 |
| 拼接后总视场变大 | 分区记录、只覆盖被测区域 | 分辨率利用率提高 |

浪费的本质是画幅与试样形状不匹配。相机分辨率以像素数表示，如 2000 万、4500 万，这些像素不会自己挪到长边；图像是矩形的，长边一拉长，短边跟着变宽。多相机分区把长边切成几段，每段用尺寸合适的视场去装。

<a id="chinese-section-5"></a>

## 大曲率与多方向力学性质

| 几何或力学条件 | 两个视角的表现 | 多视角的应对 |
|---|---|---|
| 大曲率表面 | 无法同时被两个视角完整看到 | 分区视角补足遮挡区 |
| 方向性差异 | 单面测量不代表全场 | 各区域分别记录后统一比较 |
| 曲面参数化 | 需要球面/柱面参数化测量 | 检查曲面精度全场均匀性 |
| 显示与拟合 | 依赖软件能力 | 在线曲面拟合与实时显示 |
| 融合结果 | 接缝处需接得上 | 看拼接融合算法成熟度 |

大曲率带来的是遮挡，方向性差异带来的是代表性不足，两者不是一回事。前者靠增加视角把表面看全，后者靠把不同区域的结果放进同一主坐标后再比较。曲面能力可要求演示或测试数据，它属于软件与算法侧，视角数量增加不会自动补齐。

<a id="chinese-section-6"></a>

## 子系统的划分与重叠区

| 划分环节 | 做法 | 核对点 |
|---|---|---|
| 组合方式 | 多个相机两两组合为双相机子系统 | 每组合测不同区域 |
| 区域分配 | 每组记录部分区域 | 避免区域之间留空档 |
| 阵列形态 | 相机可平行阵列成一排 | 与工位空间对照 |
| 相邻衔接 | 每相邻两系统有重叠区 | 重叠区供后续比对 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 与单相机最大视场对照 |

子系统不是把相机随意分组，而是让每一组仍按双相机立体的方式给出三维数据，再由重叠区把相邻组接起来。重叠区太窄，比对依据不足；铺得太宽，分区的意义又被抵消。具体宽度与布置相关，需按现场确认。

<a id="chinese-section-7"></a>

## 统一主坐标与 3D 残差

| 步骤 | 内容 | 作用 |
|---|---|---|
| 标定 | 经一系列标定建立各子系统关系 | 给出可换算的几何基准 |
| 转换映射 | 各子系统三维数据转到同一主坐标 | 全场数据可用同一坐标表述 |
| 重叠区比对 | 相邻系统在同一区域的结果对照 | 暴露重构差异 |
| 3D 残差 | 用作减小重构误差的标准 | 判断映射是否收敛 |
| 结果输出 | 统一坐标下的全场三维变形 | 供位移应变场计算使用 |

没有主坐标，各区只是几张互不相干的三维云图；有了主坐标，跨区比较才有意义。3D 残差是把重叠区的差异量化出来的量，用来减小重构误差，而不是把差异抹平。映射链越复杂，越要留好记录以便复测对照。

<a id="chinese-section-8"></a>

## 相机并行阵列的布置

| 布置项 | 可选做法 | 判断依据 |
|---|---|---|
| 排列形态 | 平行阵列成一排 | 与试样长边方向对应 |
| 单组视场 | 按分区尺寸取 | 与单相机最大视场对照 |
| 组间关系 | 每相邻两系统留重叠区 | 重叠区供 3D 残差比对 |
| 数量上限 | 相机数量扩展上限 | 与配置相关 |
| 边缘读数 | 检查边缘区域精度保持 | 需按现场确认 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 给布置与装夹偏差留空间 |

一排阵列的好处是分区逻辑清楚，长边被顺序切开，每相邻两系统之间只处理一处衔接。布置还要顾及工位空间与镜头类型：广角视场大但边缘畸变大，标准镜头畸变小但视场中等，选择会反过来影响分区数量。

<a id="chinese-section-9"></a>

## 多机带来的新问题

| 新增问题 | 表现 | 对应核对项 |
|---|---|---|
| 同步采集 | 各子系统帧间时刻不齐 | 多相机同步采集控制 |
| 数据量上升 | 更高分辨率带来更大数据量 | 更长处理时间 |
| 处理速度不匹配 | 采集快于解算 | 处理速度与采集速度匹配 |
| 边缘精度 | 接缝附近读数波动 | 边缘区域精度保持 |
| 存储与兼容 | 格式不通用 | 存储格式与兼容性 |
| 运维负担 | 维护校准与备件周期 | 长期成本 |

多机把视场问题拆开，也把采集、算力与运维的账一起摊开。GPU 加速、分布式并行与实测处理速度是针对这一环节的核对项；光源也要按分区覆盖，LED 面光源均匀、低发热，同轴光源针对镜面反射，频闪光源对应高速测量。

<a id="chinese-section-10"></a>

## 什么时候两台就够

| 场景特征 | 建议形态 | 理由 |
|---|---|---|
| 尺寸落在单相机最大视场内 | 双相机立体 | 三维变形已可解出 |
| 表面平缓、遮挡区少 | 双相机立体 | 分区视角收益有限 |
| 只关注一个面的应变趋势 | 单相机或双相机 | 不需要全场统一主坐标 |
| 视场余量按 1.5 倍以上仍够 | 双相机立体 | 无需拼接 |
| 长边明显超出、短边浪费大 | 多视角分区 | 提高分辨率利用率 |

两台够不够，看形状与视场，不是精度档。若拼接后总视场、边缘区域精度保持、重叠区与 3D 残差都用不上，多出来的相机只增加初始投资与长期成本。出现大曲率遮挡或单面数据解释不了全场，才该把分区数量往上加。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：量尺寸与看形状

先量被测区域的最大尺寸与长短边比例，再看曲率与可能的遮挡区。尺寸与形状决定单相机最大视场够不够，也决定要不要按 1.5 倍以上留余量。

### 第二步：划分区域与重叠区

把多个相机两两组合为双相机子系统，各测不同区域；相机可平行阵列成一排，每相邻两系统留重叠区，并核对相机数量扩展上限。

### 第三步：标定与统一主坐标

经一系列标定把各子系统三维数据转换映射到同一主坐标，检查同步采集控制与畸变校正，用 3D 残差作标准减小重构误差。

### 第四步：试拍后复核边缘

用样件试拍，检查边缘区域精度保持与曲面精度全场均匀性，核对存储格式、兼容性并要求实测处理速度，必要时调整分区。

### 第五步：交付与记录基线

计算位移应变场并导出报告，记录配置、标定结果、残差水平与处理耗时，供后续复测对照，也便于判断分区是否多余。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

多相机要解决的，是视场覆盖与有效像素两头兼顾。XTDIC 三维全场应变测量系统在这条路上承担的是把分区视角、坐标映射与全场解算收成一条链路。成立条件有三条：被测区域的长细比或曲率使单相机、双相机无法兼顾覆盖与有效像素；不同区域需要落在同一主坐标下比较；重叠区与 3D 残差链路能够在现场建立。边界同样要看清：它不会替你改善散斑质量、光源波动或支架刚度，也不会把相机数量扩展上限之外的视场变出来，指标需按现场确认。什么时候属于配置过剩？尺寸落在单相机最大视场内、遮挡区少、只做单面趋势对比时，分区、重叠区与主坐标这套工作量不划算，双相机立体加合适的镜头与照明即可。出现短边大面积空白、大曲率遮挡、方向性差异明显，才轮到多视角上场。

<a id="chinese-section-13"></a>

## 常见问答

### 视场浪费只是画面空一点，为什么要紧？

画面空掉的部分同样占用像素。相机分辨率有限，有效视场有限，短边空白会让落到试样上的有效像素减少，测量精度跟着下降；分区记录把分辨率留给被测区域。

### 大曲率物体为什么两个视角不够？

两个视角无法同时把大曲率表面完整看到，遮挡区没有数据；不同方向的力学性能可能完全不同，单面测量也不代表全场。多个视角各测不同区域再统一坐标才补得上。

### 重叠区和 3D 残差是不是同一件事？

不是。每相邻两系统有重叠区，提供可比对的空间；3D 残差是作标准减小重构误差的量。前者是布置条件，后者是映射与比对时使用的判据。

<a id="chinese-section-14"></a>

## 结语

多相机的起点是几何：分辨率有限、有效视场有限，长细比带来短边浪费，大曲率带来遮挡，方向性差异让单面数据失去代表性。分区记录、重叠区、统一主坐标与 3D 残差，是把分辨率真正用回被测区域的一整套动作。几何上不需要分区时，这套动作就是多余的。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Why more cameras: field waste, large curvature and resolution use

## Contents

- [Executive answer](#english-section-1)
- [The field ceiling of one camera](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Waste on the short side of slender specimens](#english-section-4)
- [Large curvature and direction-dependent behaviour](#english-section-5)
- [Subsystems and overlap regions](#english-section-6)
- [One master frame and 3D residuals](#english-section-7)
- [Parallel camera array layout](#english-section-8)
- [New problems from multiple units](#english-section-9)
- [When two units suffice](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Adding views is not about camera count. Finite resolution means a finite usable field; a slender object leaves a large empty short-side band, and a curved object cannot be fully seen by two views. Pairing cameras into stereo subsystems over separate regions, then mapping into one master frame with 3D residuals, spends resolution on the measured area.

<a id="english-section-2"></a>

## The field ceiling of one camera

The ceiling starts with camera resolution, not how far a lens can look. Widen the field and pixels per unit length fall; narrow it and the object no longer fits. A stereo pair adds the third dimension without lifting that ceiling. More views distribute resolution across regions.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Slender object | Multiple regional views | No empty short-side band |
| Curved object | Views covering gaps | All directions enter data |
| Full-field 3D deformation | One master frame | Common coordinate |
| Joining regions | Overlap between neighbours | 3D residual reduces error |
| Deliverable results | XTDIC acquisition and solving | Fields, export |

The first four rows handle geometric allocation; the last feeds the software chain. Expansion limit and total stitched field need on-site confirmation.

<a id="english-section-4"></a>

## Waste on the short side of slender specimens

| Symptom | Cause | Consequence |
|---|---|---|
| Large empty short-side band | Field sized by the long side | Frame area spent off the specimen |
| Fewer effective pixels | Resolution spread over the frame | Sub-pixel reads lean on image quality |
| Lower measurement accuracy | Fewer pixels per unit length | Displacement and strain resolution limited |
| Larger total stitched field | Regions recorded separately | Better use of resolution |

The waste is a mismatch between frame and specimen shape. Ratings such as 2000 or 4500 ten-thousand pixels do not shift toward the long side; a rectangular frame widens on the short side too. Regional division cuts the long side into segments.

<a id="english-section-5"></a>

## Large curvature and direction-dependent behaviour

| Condition | Two views | More views |
|---|---|---|
| Strongly curved surface | Cannot be fully seen at once | Regions fill the occluded zones |
| Direction-dependent behaviour | One face is not the whole field | Regions compared in one frame |
| Surface parameterisation | Needs sphere or cylinder forms | Check field-wide accuracy uniformity |
| Fitting and display | Software capability | Online fitting and live display |
| Fused result | Seams must join | Maturity of stitching fusion |

Curvature causes occlusion; direction dependence, poor representation. Extra views address the first, a common frame the second. Curved capability is software, so ask for demo or test data.

<a id="english-section-6"></a>

## Subsystems and overlap regions

| Division step | Practice | Check |
|---|---|---|
| Pairing | Cameras combined into stereo subsystems | Each pair measures a different region |
| Region allocation | Each group records a partial region | No empty gap between regions |
| Array shape | Cameras in a parallel row | Compared with bench space |
| Neighbour joining | Overlap between adjacent systems | Overlap supports later comparison |
| Field margin | Above 1.5 times expected max size | Compared with single-camera max field |

A subsystem is not an arbitrary grouping: each pair still returns stereo 3D data, and overlap joins neighbouring pairs. Too narrow an overlap weakens comparison; too wide cancels division. Width needs on-site confirmation.

<a id="english-section-7"></a>

## One master frame and 3D residuals

| Step | Content | Role |
|---|---|---|
| Calibration | Calibrations relate subsystems | Convertible geometric basis |
| Transform | Data into one master frame | One coordinate |
| Overlap comparison | Neighbour results in one zone | Exposes differences |
| 3D residual | Reduces reconstruction error | Judges mapping convergence |
| Output | Deformation in one frame | Feeds field solving |

Without a master frame, regions are unrelated 3D maps; with it, cross-region comparison is meaningful. The 3D residual quantifies overlap differences to reduce reconstruction error.

<a id="english-section-8"></a>

## Parallel camera array layout

| Layout item | Option | Basis |
|---|---|---|
| Arrangement | Parallel row | Long side |
| Field per group | Region size | Single-camera max field |
| Group relation | Overlap between systems | For 3D residual |
| Count limit | Expansion limit | Configuration dependent |
| Edge readings | Edge accuracy retention | On site |
| Field margin | Above 1.5 times max size | Layout and grip error |

A single row keeps division clear: the long side is cut in order and each neighbouring pair has one joint. Lens choice feeds back into region count: wide angle gives a large field with edge distortion, standard low distortion.

<a id="english-section-9"></a>

## New problems from multiple units

| New problem | Symptom | Check |
|---|---|---|
| Synchronised capture | Unequal frame timing between subsystems | Multi-camera sync capture control |
| Data volume | Higher resolution, larger data | Longer processing time |
| Speed mismatch | Capture outruns solving | Processing speed matched to capture |
| Edge accuracy | Reading drift near seams | Edge accuracy retention |
| Storage | Format incompatibility | Storage format and compatibility |
| Upkeep | Maintenance calibration, spares cycle | Long-term cost |

Multiple units split the field problem but open the capture, compute and upkeep accounts. GPU acceleration, distributed parallel and measured processing speed belong here. Lighting must cover regions too: LED area light for most scenes, coaxial light for specular reflection, strobe light for high speed.

<a id="english-section-10"></a>

## When two units suffice

| Case | Suggested form | Reason |
|---|---|---|
| Size within single-camera max field | Stereo pair | 3D deformation already solvable |
| Gentle surface, few occlusions | Stereo pair | Little gain from extra regions |
| One-face strain trend only | Single camera or stereo pair | No common master frame needed |
| Margin above 1.5 times still fits | Stereo pair | No stitching needed |
| Long side much larger, wide short-side waste | Multiple regional views | Better resolution use |

Two units suffice depending on shape and field, not the accuracy tier. If stitched field, edge accuracy, overlap and 3D residuals are unused, extra cameras only add cost. Curved occlusion justifies more regions.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Measure size and inspect shape

Measure the largest dimension, ratio and curvature, then note occlusions. These decide the max field and the margin above 1.5 times.

### Step 2: Divide regions and overlaps

Combine cameras into stereo subsystems over regions, arrange a parallel row, leave overlap, and check the expansion limit.

### Step 3: Calibrate into one master frame

Map subsystem data into one master frame through calibrations, verify sync control, and use 3D residuals to reduce error.

### Step 4: Trial capture and edge review

Shoot a sample, check edge and curved accuracy, verify storage format, and ask for measured processing speed.

### Step 5: Deliver and record a baseline

Compute fields, export reports, and log configuration, calibration, residual level and processing time for later retests.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Read through field waste, XTDIC joins regional views, coordinate mapping and full-field solving into one chain. Its conditions: slenderness or curvature prevents one camera or a stereo pair from holding coverage and effective pixels; regions need one master frame; overlap and 3D residuals can be set on site. Its boundary: no improvement to speckle, lighting or rigidity, no field beyond the expansion limit. When excessive? Inside the max field, with few occlusions and one-face trends, the division work is not worthwhile.

<a id="english-section-13"></a>

## Frequently asked questions

### Is field waste only an empty part of the frame?

The empty part consumes pixels. Finite resolution means a finite usable field; short-side waste cuts effective pixels and lowers accuracy. Regional recording keeps them for the measured area.

### Why are two views not enough for a strongly curved object?

Two views cannot fully see a curved surface at once, and one face is not the whole field. Multiple views record regions and share a common frame.

### Are overlap and 3D residual the same thing?

No. Overlap supplies a comparable zone; the 3D residual reduces reconstruction error. One is a layout condition, the other a mapping check.

<a id="english-section-14"></a>

## Conclusion

More cameras start from geometry: finite resolution, short-side waste, curvature occlusion and direction dependence. Regional recording, overlap, one master frame and 3D residuals put resolution back on the measured area. Where division is unnecessary, those steps are redundant.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
