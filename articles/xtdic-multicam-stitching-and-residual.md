# 多相机拼接：重叠区、3D 残差与统一主坐标

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [拼接要解决的三件事](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [子系统划分与重叠区宽度](#chinese-section-4)
- [标定与坐标变换链](#chinese-section-5)
- [3D 残差怎么用](#chinese-section-6)
- [拼接处的错台与跳变](#chinese-section-7)
- [现场布置的几何约束](#chinese-section-8)
- [拼接质量的自检](#chinese-section-9)
- [什么时候不需要拼接](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

拼接不是把几张云图接在一起，而是让各子系统的三维数据说同一种坐标语言。做法是：把多个相机两两组合为传统双相机系统，各测不同区域；相机可平行阵列成一排，每组记录部分区域，每相邻两系统有重叠区；再经一系列标定把各子系统三维数据转换映射到同一主坐标，用 3D 残差作标准减小重构误差。三件事依次是分区、映射、比对，缺一件，拼接后总视场与边缘区域精度保持就没有依托。视场余量按覆盖预期最大尺寸 1.5 倍以上留，具体布置需按现场确认。

<a id="chinese-section-2"></a>

## 拼接要解决的三件事

从系统构成倒推，拼接要解决的第一件事是分区：多个视角各自记录部分区域，每一组仍按双相机立体的方式给出三维数据。第二件事是映射：各子系统三维数据要转换到同一主坐标，否则各区只是互不相干的云图。第三件事是比对：每相邻两系统有重叠区，用 3D 残差作标准减小重构误差，让接缝两侧的结果能对得上。三件事分别对应布置、标定与核算三个环节，任何一环省略，全场三维变形的表述都会断在接缝上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 分区记录 | 多个相机两两组合为双相机系统 | 每组记录部分区域 |
| 相邻区域接得上 | 每相邻两系统有重叠区 | 重叠区供比对 |
| 统一坐标 | 经一系列标定转换映射 | 数据落到同一主坐标 |
| 减小重构误差 | 3D 残差作标准 | 映射与比对有判据 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行是拼接链路的四个动作，最后一行把结果接进软件链路。视场覆盖能力要同时看单相机最大视场、相机数量扩展上限、拼接后总视场与边缘区域精度保持；可要求演示或测试数据，并要求实测处理速度。

<a id="chinese-section-4"></a>

## 子系统划分与重叠区宽度

| 划分项 | 做法 | 核对点 |
|---|---|---|
| 组合方式 | 两两组合为传统双相机系统 | 各测不同区域 |
| 阵列形态 | 相机可平行阵列成一排 | 与长边方向对应 |
| 区域分配 | 每组记录部分区域 | 区域之间不留空档 |
| 相邻衔接 | 每相邻两系统有重叠区 | 重叠区供 3D 残差比对 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 与单相机最大视场对照 |

重叠区既是几何上的接续，也是比对时的样本空间。太窄，可供对照的区域不足；铺得太宽，分区带来的分辨率利用率又会被抵消。宽度与视场尺寸、相机数量扩展上限和工位空间相关，需按现场确认；先把每相邻两系统的重叠区标出来，再谈标定与映射。

<a id="chinese-section-5"></a>

## 标定与坐标变换链

| 链路环节 | 内容 | 作用 |
|---|---|---|
| 自动标定与畸变校正 | 建立各子系统几何基准 | 给出可换算的成像关系 |
| 一系列标定 | 确定子系统之间的变换关系 | 支撑坐标映射 |
| 转换映射 | 三维数据映射到同一主坐标 | 全场用同一坐标表述 |
| 同步采集控制 | 各子系统帧间时刻一致 | 比对有共同时间基准 |
| 结果输出 | 统一坐标下的全场三维变形 | 供位移应变场计算 |

映射链不是一次换算就结束：镜头类型影响畸变校正，同步采集控制影响帧间时刻，重叠区比对又反过来检验映射是否收敛。软件侧的实时预览与参数调节、自动标定与畸变校正、多相机同步采集控制属于基本功能。

<a id="chinese-section-6"></a>

## 3D 残差怎么用

| 使用环节 | 3D 残差的角色 | 判断依据 |
|---|---|---|
| 重叠区比对 | 量化相邻系统的重构差异 | 差异是否集中 |
| 映射收敛 | 作标准减小重构误差 | 映射链是否稳定 |
| 边缘复核 | 与边缘区域精度保持对照 | 接缝附近读数是否稳 |
| 曲面对象 | 配合曲面精度全场均匀性 | 全场是否一致 |
| 复测对照 | 记录残差水平 | 与配置、标定结果一起归档 |

3D 残差是用来减小重构误差的标准，不是把差异抹平的修饰量。它从重叠区的比对中来，反映相邻两系统在同一区域给出的三维结果差多少。差异若集中在接缝附近，先查映射与同步；若散布全场，则要回到图像质量、镜头与照明条件。可要求演示或测试数据，看拼接融合算法成熟度。

<a id="chinese-section-7"></a>

## 拼接处的错台与跳变

| 现象 | 可能的来源 | 核对方向 |
|---|---|---|
| 接缝两侧读数不连续 | 坐标映射未收敛 | 3D 残差与标定结果 |
| 局部数据缺口 | 重叠区太窄或区域留空档 | 分区与重叠区宽度 |
| 边缘读数波动 | 边缘区域精度保持不足 | 与中心区对照 |
| 帧间对不上 | 各子系统时刻不齐 | 多相机同步采集控制 |
| 曲面接缝不匀 | 曲面精度全场均匀性不足 | 在线曲面拟合与实时显示 |

错台与跳变不是新问题，而是分区、映射、比对三个环节里某一环没走完的表现。把现象定位到环节，比直接调整算法更有效：读数不连续查映射，缺口查分区，波动查边缘区域精度保持，帧间对不上查同步。每次只动一处并记录残差水平，才能看出改动是否起作用。

<a id="chinese-section-8"></a>

## 现场布置的几何约束

| 约束 | 来源 | 布置动作 |
|---|---|---|
| 单相机最大视场 | 相机分辨率有限 | 按分区尺寸取视场 |
| 相机数量扩展上限 | 与配置相关 | 核对还能加多少组 |
| 工位空间 | 平行阵列成一排 | 与试样长边方向对齐 |
| 照明覆盖 | 光源适用面不同 | 按分区配光源 |
| 镜头选择 | 四类镜头畸变表现不同 | 广角、标准、远心、变焦对照 |

广角镜头大视场但边缘畸变大，标准镜头畸变小、中等尺寸，远心镜头消除透视误差、适合精密测量，变焦镜头灵活但重复定位精度较低；镜头选择会反过来改变分区数量。照明侧：LED 面光源均匀、低发热；同轴光源消除镜面反射，环形光源减少阴影，频闪光源对应高速测量。

<a id="chinese-section-9"></a>

## 拼接质量的自检

| 自检项 | 看什么 | 依据 |
|---|---|---|
| 重叠区比对 | 相邻系统结果差异 | 3D 残差 |
| 边缘区域 | 接缝附近读数 | 边缘区域精度保持 |
| 全场均匀性 | 曲面对象各区一致性 | 曲面精度全场均匀性 |
| 处理链路 | 采集与解算是否匹配 | 实测处理速度、存储格式与兼容性 |
| 交付物 | 结果能否复核 | 导出与报告 |

自检的顺序建议从重叠区往外走：先看 3D 残差，再看边缘区域精度保持，然后看曲面精度全场均匀性，最后核对算力与交付。GPU 加速、分布式并行、自动化测量脚本属于这道链路上的可用能力；若要求演示或测试数据，应把标定的配置、光源与分区一起记录。

<a id="chinese-section-10"></a>

## 什么时候不需要拼接

| 场景特征 | 建议形态 | 理由 |
|---|---|---|
| 尺寸落在单相机最大视场内 | 单相机或双相机 | 无需分区与统一主坐标 |
| 视场余量按 1.5 倍以上仍够 | 双相机立体 | 三维变形已可解出 |
| 表面平缓、遮挡区少 | 双相机立体 | 大曲率问题不突出 |
| 只关注一个面的应变趋势 | 单相机或双相机 | 全场比较不是需求 |
| 长边明显超出、短边浪费大 | 多视角分区拼接 | 提高分辨率利用率 |

拼接的收益来自视场与分辨率利用率，代价是标定链、同步采集控制、算力与运维。若单相机最大视场、相机数量扩展上限、拼接后总视场、边缘区域精度保持这些核对项都用不上，分区与统一主坐标便是不必要的投入，初始投资与长期成本同时上升。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：量尺寸与定分区

量预期最大尺寸与长短边比例，与单相机最大视场对照；按覆盖预期最大尺寸 1.5 倍以上留余量，判断是否需要分区及相机数量扩展上限够不够。

### 第二步：布置阵列与重叠区

把多个相机两两组合为传统双相机系统，各测不同区域；相机可平行阵列成一排，每相邻两系统留重叠区，并按分区配镜头与光源。

### 第三步：标定与统一主坐标

经一系列标定把各子系统三维数据转换映射到同一主坐标，检查自动标定与畸变校正、多相机同步采集控制是否生效。

### 第四步：用 3D 残差复核接缝

在重叠区比对相邻系统结果，用 3D 残差作标准减小重构误差；核对边缘区域精度保持与曲面精度全场均匀性，必要时调整分区。

### 第五步：自检后交付与归档

要求实测处理速度，核对存储格式与兼容性，计算位移应变场并导出报告；记录配置、标定结果、残差水平与处理耗时作为复测基线。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

拼接能不能拼得住，取决于坐标映射与解算是否共用一条流程。XTDIC 三维全场应变测量系统把分区采集、坐标映射与全场解算收在同一条可核对的流程里。成立条件有三条：被测尺寸或曲率使分区记录有必要；每相邻两系统能留出重叠区并完成一系列标定；处理速度与存储格式承接得住各子系统的数据量。边界同样清楚：拼接不改善散斑制备、光源波动与支架刚度，也不越过相机数量扩展上限，3D 残差与边缘区域精度保持只说明映射与接缝环节的状态，指标需按现场确认。什么时候算配置过剩？尺寸落在单相机最大视场内、遮挡区少、只做单面趋势对比时，分区、重叠区与统一主坐标这套动作多余，双相机立体加合适的镜头与照明即可。出现大长细比短边浪费或大曲率遮挡，才需要把拼接链路搭起来。

<a id="chinese-section-13"></a>

## 常见问答

### 重叠区留多宽合适？

与视场尺寸、分区数量和工位空间相关，需按现场确认。太窄则对照区域不足，太宽又抵消分区带来的分辨率利用率；先把每相邻两系统的重叠区标出来，再看 3D 残差。

### 3D 残差大说明什么？

说明相邻两系统在同一区域给出的三维结果差异偏大。用 3D 残差作标准减小重构误差，先查坐标映射与同步采集控制，再查图像质量、镜头与照明条件。

### 统一主坐标是不是只影响显示？

不是。各子系统三维数据要转换映射到同一主坐标，全场数据才能用同一坐标表述，跨区比较、位移应变场计算与导出报告都依赖它。

<a id="chinese-section-14"></a>

## 结语

拼接的三件事是分区、映射、比对：多个相机两两组合、各测不同区域，经一系列标定映射到同一主坐标，再靠重叠区与 3D 残差减小重构误差。顺序不能颠倒，缺哪一环，接缝就会把结果断开。几何上不需要分区时，这条链路不必搭。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Multi-camera stitching: overlap, 3D residuals and one master frame

## Contents

- [Executive answer](#english-section-1)
- [Three things stitching must solve](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Subsystems and overlap width](#english-section-4)
- [Calibration and the transform chain](#english-section-5)
- [Using 3D residuals](#english-section-6)
- [Mismatches and jumps at seams](#english-section-7)
- [Geometric constraints on site](#english-section-8)
- [Self-checks for stitching quality](#english-section-9)
- [When stitching is unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Stitching is not joining maps; it makes each subsystem speak one coordinate language. Cameras are paired into stereo systems over separate regions, with overlap between neighbouring pairs. Calibrations map 3D data into one master frame, and 3D residuals reduce reconstruction error.

<a id="english-section-2"></a>

## Three things stitching must solve

From system composition, the first task is division: views record partial regions, each pair still giving stereo 3D data. The second is mapping: data goes into one master frame, or regions stay unrelated. The third is comparison: overlap plus 3D residuals reduces reconstruction error. These map to layout, calibration and checking.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Regional recording | Cameras paired into stereo systems | Each group, a partial region |
| Joining regions | Overlap between neighbouring systems | Overlap supports comparison |
| One coordinate | Mapping through calibrations | Data in one master frame |
| Reducing error | 3D residual as criterion | Mapping has a check |
| Deliverable results | XTDIC acquisition and solving | Fields, export |

The first four rows are the stitching actions; the last feeds the software chain. Field coverage covers single-camera max field, expansion limit, total stitched field and edge accuracy retention. Ask for demo or test data and measured processing speed.

<a id="english-section-4"></a>

## Subsystems and overlap width

| Division item | Practice | Check |
|---|---|---|
| Pairing | Conventional stereo system pairs | Each pair, different region |
| Array shape | Cameras in a parallel row | Aligned with the long side |
| Region allocation | Each group, a partial region | No gap between regions |
| Neighbour joining | Overlap between adjacent systems | Overlap for 3D residual |
| Field margin | Above 1.5 times max size | Single-camera max field |

Overlap is a geometric joint and a sample space. Too narrow weakens the check; too wide cancels the resolution gain. Width depends on field size, expansion limit and bench space; mark every overlap before calibration.

<a id="english-section-5"></a>

## Calibration and the transform chain

| Stage | Content | Role |
|---|---|---|
| Automatic calibration | Geometric basis per subsystem | Convertible imaging relation |
| Calibration series | Relations between subsystems | Supports coordinate mapping |
| Transform | 3D data into one master frame | One coordinate for the field |
| Sync capture control | Equal frame timing | Common time basis for comparison |
| Output | Deformation in one frame | Feeds field solving |

The chain is not one conversion. Lens type affects distortion correction, sync control affects frame timing, and overlap comparison tests mapping convergence. Live preview, automatic calibration and sync control are basic functions.

<a id="english-section-6"></a>

## Using 3D residuals

| Stage | Role of 3D residual | Basis |
|---|---|---|
| Overlap comparison | Quantifies reconstruction difference | Whether difference clusters |
| Mapping convergence | Criterion to reduce error | Whether the chain is stable |
| Edge review | Against edge accuracy retention | Stable readings near seams |
| Curved objects | With field-wide curved accuracy | Uniformity over the field |
| Retest | Logged residual level | Archived with calibration |

The 3D residual reduces reconstruction error rather than smoothing differences. It comes from overlap comparison and shows how much neighbouring results differ. Clustering near a seam points to mapping or sync; field-wide spread points to image quality, lens and lighting.

<a id="english-section-7"></a>

## Mismatches and jumps at seams

| Symptom | Possible source | Check direction |
|---|---|---|
| Discontinuous readings | Mapping not converged | 3D residual, calibration |
| Local data gap | Narrow overlap or empty region | Division and overlap width |
| Edge reading drift | Edge accuracy retention low | Against the centre |
| Frame timing mismatch | Unequal subsystem timing | Sync capture control |
| Uneven curved seam | Field-wide curved accuracy low | Online fitting, live display |

Mismatches mean one of division, mapping or comparison is unfinished. Locating the symptom to a stage helps more than tuning algorithms. Change one item at a time and log the residual.

<a id="english-section-8"></a>

## Geometric constraints on site

| Constraint | Source | Layout action |
|---|---|---|
| Single-camera max field | Finite camera resolution | Field by region size |
| Expansion limit | Configuration dependent | Check how many groups fit |
| Bench space | Parallel row | Align with the long side |
| Lighting coverage | Different light sources | Lighting per region |
| Lens choice | Four distortion behaviours | Wide, standard, telecentric, zoom |

Wide angle brings edge distortion, standard low distortion, telecentric removes perspective error, zoom has lower repeat positioning. Lens choice feeds back into region count. Lighting: LED area is uniform, coaxial removes specular reflection, ring reduces shadows, strobe serves high speed.

<a id="english-section-9"></a>

## Self-checks for stitching quality

| Check | Look at | Basis |
|---|---|---|
| Overlap comparison | Difference between neighbours | 3D residual |
| Edge region | Readings near seams | Edge accuracy retention |
| Field uniformity | Curved regions consistent | Field-wide curved accuracy |
| Processing chain | Capture versus solving | Measured speed, storage format |
| Deliverable | Whether results review | Export and reporting |

Work outward from the overlap: 3D residual first, then edge accuracy retention, then field-wide curved accuracy, then compute and delivery. GPU acceleration, distributed parallel and automated measurement scripts belong here. Where demo or test data is requested, log configuration, lighting and division together.

<a id="english-section-10"></a>

## When stitching is unnecessary

| Case | Suggested form | Reason |
|---|---|---|
| Size within max field | Single camera or stereo pair | No division or master frame |
| Margin above 1.5 times fits | Stereo pair | 3D already solvable |
| Gentle surface, few gaps | Stereo pair | Curvature not prominent |
| One-face strain trend | Single camera or stereo pair | No whole-field comparison |
| Large long side, short-side waste | Regional views and stitching | Better resolution use |

Stitching pays through field and resolution use, and costs calibration, sync control, compute and upkeep. If max field, expansion limit, stitched field and edge accuracy are unused, division and a master frame are unnecessary.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Measure size and set regions

Measure max size and ratio against the max field, keep margin above 1.5 times max size, then judge division and the expansion limit.

### Step 2: Lay out array and overlaps

Pair cameras into stereo systems over regions, arrange a parallel row, leave overlap, and match lens and lighting per region.

### Step 3: Calibrate into one master frame

Map subsystem data into one master frame through calibrations, and check distortion correction and sync control.

### Step 4: Review seams with 3D residuals

Compare results in the overlap, use 3D residuals to reduce error, check edge and curved accuracy, and adjust division if needed.

### Step 5: Self-check, deliver and archive

Ask for measured processing speed, verify storage format, compute fields, export reports, and log configuration, calibration and residual level.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Along stitching, XTDIC gathers regional capture, mapping and solving into one checkable flow. Its conditions: size or curvature needs regional recording; neighbouring systems keep overlaps and calibrations; processing speed and storage carry the data. Its boundary: no improvement to speckle, lighting or rigidity, no field beyond the expansion limit, and residuals speak only to mapping and seams. When is it excessive? Inside the max field, with few gaps and one-face trends, division, overlap and a master frame are redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### How wide should the overlap be?

It depends on field size, region count and bench space, so confirm on site. Too narrow limits comparison; too wide cancels the resolution gain. Mark each overlap first, then read the 3D residual.

### What does a large 3D residual mean?

It means neighbouring results differ in one zone. Use the residual to reduce error, checking mapping and sync control first, then image quality, lens and lighting.

### Does a master frame only affect display?

No. Subsystem 3D data must be mapped into one master frame before the field shares a coordinate; cross-region comparison, field solving and reporting all depend on it.

<a id="english-section-14"></a>

## Conclusion

Stitching has three tasks in order: division, mapping, comparison. Cameras are paired over regions, calibrations map data into one master frame, and overlap with 3D residuals reduces error. Where division is unneeded, the chain is unnecessary.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
