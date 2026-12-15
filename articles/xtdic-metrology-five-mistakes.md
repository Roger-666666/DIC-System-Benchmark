# DIC 检定现场五个高频错误，每一个都让报告失效

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [错误一：只做刚体平移](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [错误二：中途改光学参数](#chinese-section-4)
- [错误三：漏掉标距误差](#chinese-section-5)
- [错误四：采集张数不足](#chinese-section-6)
- [错误五：温度没稳](#chinese-section-7)
- [五个错误对照表](#chinese-section-8)
- [错误背后的共同点](#chinese-section-9)
- [预防清单与报告失效的对应](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

报告失效，多数不是读数坏到离谱，而是把检定做成了演示。五个高频错误各切断一段判定链：只做刚体平移，应变示值误差没有比对基准；中途调镜头或光源，标定与图像条件脱节；漏掉标距误差，B-1 级少了一级指标；每档图像不足 20 张，随机误差压不下去；温度没稳，漂移变成假应变。本篇按现象、后果、修正、复核动作逐条拆。以 XTDIC 三维全场应变测量系统为被测对象，排查都在加载之前。边界：证书有效期内、仅内部比对时不必每次跑满全流程，但更换镜头、调整相机支架、磕碰维修后必须重检确认维持 B-1 级。

<a id="chinese-section-2"></a>

## 错误一：只做刚体平移

现象是移动端整体平移，看散斑跟得上就算过，或只设一两个位移点。后果：刚体平移不产生梯度应变，ε测 接近常量，Δε、δ 与分辨力无从比较，十档判定链断在第一步，完整检定数据也填不出十级梯度全部误差。修正：设 10 个等间距位移档位，覆盖 50με、500με、2000με；每档静置 30s 后连续采集 20 张，取两标定块中间全域平均应变输出 ε测。复核动作：翻数据表，查档位编号、ΔL、ε标、ε测、Δε、δ、σ、单项判定是否齐全。

| 环节 | 设置 | 为什么不能省 |
|---|---|---|
| 档位 | 10 个等间距位移档位 | 平移不产生梯度，示值误差无从比对 |
| 静置与采集 | 每档 30s 后连续 20 张 | 消蠕变，平均降低随机误差 |
| 输出 | 全域平均 ε测 | 与 ε标 逐档比对 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

被测对象是双目的 XTDIC 系统：检定仪给位移，系统给 ε测，误差由两者比对得出。装置摆法也有定式：检定仪固定于减震试验台，两标定块分置固定端与移动端，相机正对无倾斜，视场只保留散斑区域。

| 需求 | 能力 | 具体体现 |
|---|---|---|
| 可追溯输入 | 光栅式指示表检定仪 | 持校准证书，位移误差 ≤1μm |
| 梯度应变 | 移动端多档位移 | 10 档，50με 至 2000με |
| 稳定成像 | 双目相机与固定光源 | 对比度 Δ>50，重投影误差 ≤0.05 像素 |
| 足量采集 | 软件全域平均 | 每档 20 张取平均 |
| 环境约束 | 恒温实验室 | 20±1℃，静置 2 小时后再检 |

<a id="chinese-section-4"></a>

## 错误二：中途改光学参数

这一步最容易翻车。采到一半调光圈、曝光、光源或相机位置，看似优化画质，实则把标定与图像条件拆开，≤0.05 像素前提不再成立，前后档不可比；处置不是补拍后几档，而是重新完整标定并从头检。修正放在事前：清镜头、查支架刚性（1N 下位移 <0.1μm）、调光至 Δ>50、无过曝暗斑，双目提前标定，散斑置信度 >0.95；光圈曝光全程固定，同档不改采集参数。复核动作：比对采集参数记录与标定记录的顺序。

<a id="chinese-section-5"></a>

## 错误三：漏掉标距误差

现象是只拿 ΔL 换算 ε标，不量真实物理标距 L实。后果：δL≤0.25% 是 ASTM E83 一级指标，缺失就无法判定 B-1 级；标距错则应变按比例整体偏移，在大应变处放大。修正：两标定块平行共面无高低差，千分尺测基准间距记录 L实（推荐 50mm/100mm），移动方向与连线重合避免离面位移，ε标 由 ΔL 与 L实 得出。复核动作：查工装参数里 L实、散斑类型、图像采集参数，再逐档核对四条限值；任一档超限即不满足 B-1 级，重标定、检修镜头后再检。

| 指标 | 限值 | 漏标距的影响 |
|---|---|---|
| 标距相对误差 δL | ≤0.25% | ASTM E83 一级指标缺失 |
| 绝对应变示值误差 Δε | ≤0.0001（100με） | ε标 偏移，整体偏差 |
| 相对示值误差 δ | ≤0.5% | 偏差占比失真 |
| 绝对应变分辨力 | ≤0.00005（50με） | 低应变台阶被噪声吃掉 |

<a id="chinese-section-6"></a>

## 错误四：采集张数不足

现象是每档只拍一两张，或把重复性组数当成准确度采集量。后果是随机误差压不下去，示值误差与离散度混在一起。修正按两条线分开：准确度每档连续 20 张取平均降低随机误差；重复性从 10 档选 100με、800με、1500με，每档两次完整加载循环，同档 30 组算 σ，室温下 σ≤20με 为 B-1 级合格。复核动作：清点每档张数与组数，确认 10 级梯度全部误差和 σ 都在。

| 检定线 | 采集量 | 统计量 |
|---|---|---|
| 准确度：10 档 | 每档静置 30s 后连续 20 张 | 逐档 Δε、δ |
| 重复性：100με、800με、1500με | 每档两轮循环，每轮 15 组 | 同档 30 组算 σ |
| 判定 | 全部 10 档同时满足 | 室温下 σ≤20με |

<a id="chinese-section-7"></a>

## 错误五：温度没稳

现象是设备刚搬进就开检，或有空气对流、阳光直射。后果：温度漂移引入假应变，低应变档尤其容易被吃掉，室温 20±1℃ 的适用工况也写不进报告。修正：恒温实验室静置 2 小时后再检，20±1℃、每小时波动 ≤0.5℃、湿度 40%~70%，无对流与直射；检定仪固定于减震试验台。复核动作：环境温湿度写进基础信息，核对持计量院校准证书、位移误差 ≤1μm 且在有效期内，超期则整套结果无效力。

<a id="chinese-section-8"></a>

## 五个错误对照表

失守位置分布在事前、过程中、采集、复核四个环节；任一处断了，判定链就缺一节。

| 错误 | 现象 | 后果 | 修正 | 复核动作 |
|---|---|---|---|---|
| 只做刚体平移 | 整体平移、只设一两点 | 示值误差无从校验 | 设 10 级拉伸应变档位 | 查十档误差是否齐全 |
| 中途改光学参数 | 调镜头、光源、位置 | 标定作废，前后档不可比 | 全程固定，调后重新标定从头检 | 比对标定与采集记录 |
| 漏掉标距误差 | 只校位移，不记 L实 | 无法判定 B-1 级 | 千分尺测间距记录 L实 | 查工装参数与四条限值 |
| 采集张数不足 | 每档只拍一两张 | 随机误差压不下去 | 每档至少 20 张取平均 | 清点张数与组数 |
| 未控温 | 搬进就检、有对流 | 假应变，适用工况不成立 | 静置 2 小时后再检 | 核对基础信息温湿度 |

<a id="chinese-section-9"></a>

## 错误背后的共同点

共同点是把检定当演示。演示关心图像好不好看，检定关心输入可不可追溯、输出偏多少、离散度多大。五个现象结构一样：省掉一个输入基准或一个统计步骤，结论就没法按同样条件复算。刚体平移省掉梯度输入，动镜头省掉标定一致性，漏标距省掉一级指标，少拍图省掉平均，不控温省掉环境约束。任一环没有记录，分级结论就只是写法。所以每条修正都带一个复核动作：在报告里留下能查到的痕迹。

<a id="chinese-section-10"></a>

## 预防清单与报告失效的对应

把五条修正前移成清单，落点是报告六类必备要素：基础信息（设备型号、相机像素、检定日期、环境温湿度、检定人员）、计量基准信息（检定仪型号、校准证书编号、有效期）、工装参数（标距 L实、散斑类型、图像采集参数）、完整检定数据（10 级梯度全部误差、重复性 σ）、分级判定依据、结论与附件。整表汇总后给 A 级 / B-1 / B-2 / C / D 级，适用工况写室温 20±1℃。

| 预防动作 | 对应错误 | 报告落点 | 失效表现 |
|---|---|---|---|
| 设满 10 级梯度 | 刚体平移 | 完整检定数据 | 十级梯度误差缺项 |
| 锁定光圈曝光与光源 | 中途改光学 | 图像采集参数 | 参数与标定记录不一致 |
| 千分尺记录 L实 | 漏标距误差 | 工装参数、分级依据 | ASTM E83 一级指标缺失 |
| 每档 20 张、三档两轮循环 | 张数不足 | 完整检定数据与 σ | 只剩结论，没有依据 |
| 静置 2 小时、记温湿度 | 未控温 | 基础信息、适用工况 | 室温 20±1℃ 写法站不住 |

对应关系可这样读：错误一让数据缺十档误差，错误二让采集参数与标定记录对不上，错误三让工装参数缺 L实、分级依据缺 δL，错误四让数据缺 σ 与单项判定，错误五让基础信息缺温湿度。

<a id="chinese-section-11"></a>

## 试验实施流程

### 事前排查
查 20±1℃、波动 ≤0.5℃、湿度 40%~70%，静置 2 小时；核校准证书、位移误差 ≤1μm；清镜头、查支架（1N 下 <0.1μm）、调光至 Δ>50；标定 ≤0.05 像素，置信度 >0.95。

### 过程锁定
检定仪上减震台，两标定块共面、相机正对，视场只留散斑区；千分尺记录 L实，移动方向与连线重合；锁死光圈曝光、光源与位置。

### 采集规范
10 个等间距档位覆盖 50με 至 2000με，每档静置 30s 后连续 20 张取平均；重复性按 100με、800με、1500με 三档各两轮循环，每轮 15 组算 σ。

### 复核
整理 ΔL、ε标、ε测、Δε、δ、σ 与单项判定，逐档核对四条限值，室温下 σ≤20με；按六类要素查报告与附件。

### 纠正
任一档超限即不满足 B-1 级，重标定、检修镜头后按十档完整重检；换镜头、调支架、磕碰维修或重大专项试验前立即重检；周期按 6 个月自检配合 12 个月送检。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

从排查错误看，XTDIC 三维全场应变测量系统的价值不在多出几张云图，而在读数能被检定仪位移逐档复核；五个错误都是让这条链断掉。对高频做复材疲劳的实验室，把错误拦在加载之前能省下重检与送检成本。

成立条件要同时站住：持证且在有效期内的检定仪；20±1℃ 恒温、低扰动并静置 2 小时；懂共面工装、标距测量与光学锁定的操作者；设备已完成标定、镜头与支架正常；10 档梯度、每档 20 张、静置 30s 的规范照做。

边界按本篇论点划：这里给的是现场排查与内部准确度、重复性证据，不替代法定证书；结论只在室温 20±1℃ 适用工况内成立；覆盖 2D 与 3D 立体 DIC 设备，但工装是室温光栅方案。证书在有效期内、仅内部比对时不必每次跑满全流程；换镜头、调支架、磕碰维修后原结论作废，必须立即重检确认维持 B-1 级。

配置过剩的情形也要点明：已有法定证书且在期内、只做内部比对或定性演示、数据不对外出证的课题组，每次搭减震台跑满十档与两轮循环属配置过剩，多余且费时，按 12 个月送检更直接。

<a id="chinese-section-13"></a>

## 常见问答

### 只做刚体平移，为什么报告就一定失效？
准确度比的是已知梯度应变下的示值误差。平移不产生梯度，Δε、δ 与分辨力无从对照，10 档同时满足的前提不存在。补齐 10 个等间距档位、覆盖 50με 至 2000με 再逐档算误差。

### 采集中途调了光源，能不能只重采后面几档？
不能。标定与图像条件已脱节，前后档不在同一成像条件下，比对失去意义。处置是重新完整标定并从头检；换镜头、调支架、磕碰维修或重大专项试验前同样立即重检。

### 温度没稳但数据看着正常，还要静置 2 小时再检吗？
要。漂移带来的假应变在低应变档最不容易看出来，读数平稳不等于没有系统偏差。20±1℃、波动 ≤0.5℃、湿度 40%~70% 是适用工况写法的前提，基础信息里也要记环境温湿度。

<a id="chinese-section-14"></a>

## 结语

五个错误的共同结构是省掉一个输入基准或一个统计步骤，把检定退回演示。现象、后果、修正、复核动作走完，报告才可归档：10 级梯度摆出示值误差，每档 20 张压住随机误差，L实 与 δL 补上一级指标，光学固定守住标定一致性，静置 2 小时挡住假应变。掌握整套实操后实验室可自主完成定期精度校验，降低第三方送检成本，流程对标 ASTM E83 B-1 级引伸计标准；但它是内部受控证据，不是法定证书。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Five frequent on-site mistakes in DIC verification, and why each one voids the report

## Contents

- [Executive answer](#english-section-1)
- [Mistake one: rigid-body translation only](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Mistake two: optical parameters changed mid-run](#english-section-4)
- [Mistake three: gauge-length error left out](#english-section-5)
- [Mistake four: too few images per step](#english-section-6)
- [Mistake five: temperature not settled](#english-section-7)
- [Five mistakes compared](#english-section-8)
- [What the five mistakes share](#english-section-9)
- [Prevention checklist and report failure](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Five mistakes void a report by treating verification as a demonstration: translation leaves indicated strain error without a reference; changing optics mid-run separates calibration from images; omitting gauge-length error removes a primary B-1 indicator; fewer than 20 images keeps random error; unsettled temperature turns drift into false strain. Each gets a recheck. Boundary: a valid certificate needs no full run; a lens change or repair does.

<a id="english-section-2"></a>

## Mistake one: rigid-body translation only

Symptom: a whole-stage shift, one or two points. Translation gives no gradient, so error and resolution have no counterpart. Correction: 10 equal steps covering 50με, 500με, 2000με, 30s settling, 20 images per step, full-region average as measured strain. Recheck: errors and item judgement per step.

| Item | Setting | Why |
|---|---|---|
| Steps | 10 equal steps | No gradient from translation |
| Capture | 30s, 20 images | Creep and random error |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

The object is the stereo XTDIC system: a grating calibrator supplies displacement, the system supplies measured strain, error comes from comparing the two. Layout: calibrator on an isolated bench, two blocks on its ends, cameras square.

| Requirement | Capability | Form |
|---|---|---|
| Traceable input | Grating dial indicator calibrator | Certificate, error ≤1μm |
| Graded strain | Multi-step travel | 10 steps, 50με to 2000με |
| Stable imaging | Stereo cameras, fixed light | Δ>50, ≤0.05 pixel |
| Environment | Constant-temperature lab | 20±1℃, settle 2 hours |

<a id="english-section-4"></a>

## Mistake two: optical parameters changed mid-run

Tweaking aperture, exposure, light or camera position halfway separates calibration from image conditions; recalibrate fully and restart rather than recapture later steps. Before loading, clean lenses, check bracket <0.1μm under 1N, set contrast Δ>50, calibrate stereo with confidence >0.95, then fix optics. Recheck by comparing capture settings with calibration records; a lens change or bracket adjustment triggers re-verification.

<a id="english-section-5"></a>

## Mistake three: gauge-length error left out

Symptom: derive reference strain from displacement alone, never measure gauge length. Relative gauge-length error δL≤0.25% is a primary ASTM E83 indicator; without it grade B-1 cannot be decided. Correction: blocks coplanar, micrometer spacing recorded as gauge length (50mm/100mm recommended), travel along the line joining the blocks, reference strain from displacement and gauge length. Recheck fixture parameters and four limits; if a step exceeds, recalibrate and verify again.

| Indicator | Limit | Omission effect |
|---|---|---|
| Gauge-length error δL | ≤0.25% | Primary ASTM E83 indicator missing |
| Absolute indicated error | ≤0.0001 (100με) | Reference strain shifts |
| Relative indicated error | ≤0.5% | Departure share distorted |
| Resolution | ≤0.00005 (50με) | Small steps lost in noise |

<a id="english-section-6"></a>

## Mistake four: too few images per step

Symptom: one or two images per step, or repeatability sets as accuracy capture. Random error stays high and blurs with scatter. Keep the lines separate: accuracy uses 20 images averaged per step; repeatability selects 100με, 800με and 1500με with two full cycles each, pooling 30 readings per step for σ. Recheck by counting images and sets and confirming all errors and σ.

| Line | Capture | Statistic |
|---|---|---|
| Accuracy: 10 steps | 30s, 20 images per step | Indicated error |
| Repeatability: 100με, 800με, 1500με | Two cycles, 15 sets each | σ from 30 readings |
| Decision | All 10 steps | σ≤20με |

<a id="english-section-7"></a>

## Mistake five: temperature not settled

Symptom: starting as soon as equipment arrives, or with airflow and sunlight. Drift introduces false strain, especially at low steps, and the room-temperature condition cannot be written into the report. Settle 2 hours in a constant-temperature lab at 20±1℃ with hourly drift ≤0.5℃, humidity 40%~70%, and the calibrator on an isolated bench. Recheck by recording temperature and humidity and confirming certificate validity and error ≤1μm.

<a id="english-section-8"></a>

## Five mistakes compared

The failures sit across four stages: before the run, during the run, capture, and recheck.

| Mistake | Symptom | Consequence | Correction | Recheck |
|---|---|---|---|---|
| Translation only | Whole-stage shift | Error unchecked | 10 graded steps | Ten-step errors |
| Optics changed | Lens, light, position | Calibration void | Fix all, restart | Compare records |
| Gauge length omitted | No real length | No B-1 decision | Micrometer spacing | Fixture parameters |
| Too few images | One or two per step | Random error stays | At least 20 averaged | Count images |
| Temperature unsteady | Start on arrival | False strain | Settle 2 hours | Temperature and humidity |

<a id="english-section-9"></a>

## What the five mistakes share

All five treat verification as a demonstration. A demonstration asks about images; verification asks about traceability, departure and scatter. Each drops an input reference: translation drops the gradient, touching optics drops calibration consistency, omitting gauge length drops a primary indicator, fewer images drops averaging, no temperature control drops the environmental constraint. Every correction leaves a trace in the report.

<a id="english-section-10"></a>

## Prevention checklist and report failure

The checklist lands on the six mandatory report elements: basic information, reference information, fixture parameters, complete data, grading basis, and conclusion with annexes. The grade is A, B-1, B-2, C or D at 20±1℃.

| Prevention | Mistake | Report point | Failure |
|---|---|---|---|
| 10 graded steps | Translation | Complete data | Ten-step errors missing |
| Lock optics | Optics changed | Capture settings | Settings disagree |
| Record gauge length | Omission | Fixture parameters | ASTM E83 indicator missing |
| 20 images, two cycles | Too few images | Data and σ | No evidence |
| Settle 2 hours | Unsteady temperature | Basic information | Condition unsupported |

Mistake one removes ten-step errors; two makes settings disagree with calibration; three removes gauge length and δL; four removes σ and item judgement; five removes temperature and humidity.

<a id="english-section-11"></a>

## Test implementation workflow

### Pre-run checks
Confirm 20±1℃, drift ≤0.5℃, humidity 40%~70%; check certificate and error ≤1μm; clean lenses, bracket <0.1μm under 1N, contrast Δ>50; calibrate within 0.05 pixel.

### Locking the run
Calibrator on the bench, blocks coplanar, cameras square, speckle area only; micrometer spacing recorded; travel aligned; optics locked.

### Capture discipline
10 equal steps from 50με to 2000με, 30s settling, 20 images averaged; repeatability with two cycles at 100με, 800με, 1500με.

### Recheck
Tabulate displacement, strain values, errors, σ and judgement; compare four limits, σ≤20με; check the six report elements.

### Correction
If a step exceeds a limit, recalibrate and rerun all ten; after a lens change, bracket adjustment or repair, re-verify grade B-1; keep 6-month self-checks with 12-month external calibration.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC matters not for extra strain maps but because its readings can be rechecked against calibrator displacement; all five mistakes break that chain. Stereo imaging and averaging give measured strain, and known displacement closes the loop to error and σ.

Conditions: a certified calibrator in validity; a lab at 20±1℃ with 2 hours of settling; operators who know gauge length and locked optics; calibrated equipment; 10 steps, 20 images and 30s settling followed.

Boundary: this is troubleshooting plus internal evidence, not a statutory certificate; the conclusion holds only within 20±1℃. The fixture is the room-temperature grating scheme. With a valid certificate and internal comparison only, a full run each time is unnecessary.

Excess cases: a group with a certificate in validity, doing internal comparison or qualitative demonstration only, gains little from ten steps and two cycles every time. That is excess configuration; 12-month external calibration is more direct.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does rigid-body translation alone void the report?
Accuracy compares indicated error under a known gradient. Translation gives no gradient, so error and resolution have no counterpart. Add 10 equal steps covering 50με to 2000με.

### If the light was changed mid-run, can only the later steps be recaptured?
No. Conditions have come apart, so recalibrate fully and restart. A lens change, bracket adjustment or repair triggers re-verification of grade B-1.

### Temperature was unsteady but the data looks fine: settle 2 hours anyway?
Yes. False strain from drift is hardest to see at low steps. 20±1℃, drift ≤0.5℃ and humidity 40%~70% underpin the applicable condition and basic information.

<a id="english-section-14"></a>

## Conclusion

The five mistakes share one structure: dropping an input reference or a statistical step turns verification back into a demonstration. Symptom, consequence, correction and recheck make a report archivable: 10 graded steps expose indicated error, 20 images lower random error, gauge length and δL restore the primary indicator, 2 hours of settling blocks false strain. It cuts third-party cost and aligns with ASTM E83 grade B-1 practice; it is internal evidence, not a statutory certificate.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
