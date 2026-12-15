# DIC 设备计量检定实操：从试验搭建到精度检定的完整流程

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么材料实验室要自己动手做检定](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [检定前先过四道前置校验](#chinese-section-4)
- [工装搭建与标距设定](#chinese-section-5)
- [准确度检定：十档应变怎么设、图像怎么采](#chinese-section-6)
- [B-1 级判据：四个数要同时站住](#chinese-section-7)
- [重复性检定：三个档位、两轮循环、三十组数据](#chinese-section-8)
- [数据表与分级判定怎么整理](#chinese-section-9)
- [检定报告的六类必备要素](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

DIC 设备的计量检定，不是开机拍两张散斑图就算完，而是拿一套可追溯的基准——光栅式指示表检定仪——去验证系统的应变示值误差与重复性。流程分四段：前置校验卡住环境与基准设备，工装与标距定准输入，十档梯度应变做准确度，三档两轮循环做重复性，最后落到十档同时满足的 B-1 级判定与要素齐全的报告。以 XTDIC 三维全场应变测量系统为例，走顺这套流程的实验室可按 6 个月周期自主校验，第三方送检压到 12 个月一次。边界也要说清：它替代不了法定证书，设备不稳先修再检。

<a id="chinese-section-2"></a>

## 为什么材料实验室要自己动手做检定

不少材料力学实验室采购三维 DIC 系统后，缺一套标准化检定流程。自己用光栅式指示表检定仪校准时，问题常出在几处：工装搭错、标定块没放正；应变梯度设置不合理，只测一两个点；误差计算逻辑不对；报告指标缺项。任意一项出问题，整套结果就失效，无法用于碳纤维复合材料循环疲劳测试的数据溯源。

复材疲劳周期长，每年一次送检，中间状态无人知晓。依据《数字图像相关装置的准确度和精度检验方法》，2D 与 3D 立体 DIC 适用同一逻辑：给已知位移，读实测应变，比对误差，看离散度。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 能力 | 具体体现 |
|---|---|---|
| 可追溯的输入基准 | 光栅式指示表检定仪 | 位移误差 ≤1μm，提供理论应变参照 |
| 梯度应变输入 | 移动端多档位移 | 十档等间距，覆盖 50με 到 2000με |
| 稳定成像 | 双目相机与固定光源 | 灰度对比度 Δ>50，重投影误差 ≤0.05 像素 |
| 可重复读数 | 软件全域平均 | 两块标定块中间区域输出 ε测 |
| 可分级判定 | 数据表与判定规则 | 分级结论与单项判定一一对应 |

被测对象是双目的 XTDIC 系统。它按既定流程给出实测应变，合格与否由检定仪的位移与判定规则说了算。

<a id="chinese-section-4"></a>

## 检定前先过四道前置校验

四项前置校验任意一项不达标，后面的数据都会失真，检定结果直接失效。

| 校验项 | 关键指标 | 不达标的后果 |
|---|---|---|
| 环境条件 | 恒温 20±1℃，每小时波动 ≤0.5℃，相对湿度 40%~70%，无对流与阳光直射 | 温度漂移、气流扰动变成图像噪声 |
| 计量基准设备 | 检定仪持计量院校准证书，位移误差 ≤1μm | 基准超期，整套结果无效力 |
| 系统硬件自检 | 镜头洁净、支架刚性（1N 外力下位移 <0.1μm）、灰度对比度 Δ>50、无过曝暗斑 | 支架微动与画质差叠加进读数 |
| 标定块散斑质量 | 散斑均匀、黑白对比高、无大面积空白掉漆、相关计算置信度 >0.95 | 子区匹配不稳，读数跳点 |

双目 3D DIC 还要提前标定，重投影误差 ≤0.05 像素；标定不好，后面每档都带着同一股系统偏差。

<a id="chinese-section-5"></a>

## 工装搭建与标距设定

装置按标准示意搭：光栅检定仪固定在减震试验台上，两块散斑标定块分别固定在固定端与移动端，双目相机正对标定块平面，垂直无倾斜，视场完整覆盖两块标定块。

| 工装要点 | 正确做法 | 出错后的后果 |
|---|---|---|
| 共面性 | 两块标定块平行共面、无高低差 | 一块成像偏虚，两块读数不一致 |
| 标距测量 | 千分尺测基准间距，记录真实物理标距 L实（推荐 50mm/100mm，匹配复材疲劳试样常用标距） | 标距取错，应变按比例整体偏移 |
| 位移方向 | 检定仪移动方向与两标定块连线完全重合 | 离面位移混入，引入额外应变误差 |
| 视场范围 | 只保留散斑区域，裁掉无关背景 | 背景参与计算，噪声升高 |
| 光学参数 | 光圈、曝光全程固定，不调镜头、光源、相机位置 | 标定失效，数据从头再来 |

这一段难在「别动」：标距量准、方向对正、光学参数锁死，十档数据才有意义。

<a id="chinese-section-6"></a>

## 准确度检定：十档应变怎么设、图像怎么采

准确度看示值误差，即设备读出的应变与检定仪给出的理论应变差多少。做法是把移动端设成 10 个等间距位移档位，位移增量均匀分布，覆盖小应变 50με、中应变 500με、大应变 2000με，对应碳纤维复材从微裂纹萌生、扩展到分层失效的全周期应变范围。

| 环节 | 设置 | 目的 |
|---|---|---|
| 档位数量 | 10 个等间距位移档位 | 避免只校验单一应变导致结论片面 |
| 应变跨度 | 50με、500με、2000με 三段都覆盖 | 小、中、大应变都有依据 |
| 稳定时间 | 每档静置 30s 消除机械蠕变 | 防止蠕变混入读数 |
| 采集张数 | 每档连续采集 20 张散斑图像 | 平均后降低随机误差 |
| 计算区域 | 两块标定块中间全域平均应变 | 输出实测应变 ε测 |

同档图像不可中途调采集参数。误差量化用 ε测 与理论应变 ε标 相比，逐档对照判据。

<a id="chinese-section-7"></a>

## B-1 级判据：四个数要同时站住

B-1 级要求全部 10 个应变档位同时满足四条限值，少一条、差一档都不算。

| 指标 | 限值 | 读法 |
|---|---|---|
| 标距相对误差 δL | ≤0.25% | 标距量得准不准，是第一级输入 |
| 绝对应变示值误差 Δε | ≤0.0001（100με） | 读数相对理论应变允许偏离的量 |
| 相对示值误差 δ | ≤0.5% | 偏差占当前应变的比例 |
| 绝对应变分辨力 | ≤0.00005（50με） | 能分辨的最小应变台阶 |

为什么强调全部十档？标距误差在大应变处放大，低应变档易被固定噪声吃掉，只验一端会藏起短板。任意一档超限即不满足 B-1 级，处置是重标定、检修镜头后整体重检，而不是挑那档补测。

<a id="chinese-section-8"></a>

## 重复性检定：三个档位、两轮循环、三十组数据

准确度只说明读数偏多少，重复性还要说明读数散不散。长时循环疲劳里微裂纹应变扩展缓慢，离散度一大，趋势就被噪声盖住。

| 项目 | 设置 | 判定 |
|---|---|---|
| 选档 | 低应变 100με、中应变 800με、高应变 1500με | 三个典型档位代表不同应变水平 |
| 循环 | 每档两次完整加载循环：归零→加载→稳定采集 15 组→卸载复位 | 覆盖加载与复位两侧 |
| 样本量 | 同档汇总 30 组实测应变数据 | 够算标准差 |
| 离散度 | 计算标准差 σ | 室温下 σ≤20με 为 B-1 级合格 |

σ 超标先查支架、镜头、光源与标定，再谈合格与否。

<a id="chinese-section-9"></a>

## 数据表与分级判定怎么整理

检定做完，数据要落到一张规整的表里，字段缺项，报告就没法自证。

| 字段 | 来源 | 作用 |
|---|---|---|
| 档位编号 | 十档位移序列 | 定位每一档 |
| 光栅位移 ΔL | 检定仪设定值 | 回算理论应变 |
| 理论应变 ε标 | 由 ΔL 与标距得出 | 误差比较的基准 |
| DIC 实测应变 ε测 | 软件全域平均 | 被测结果 |
| 绝对应变误差 Δε | ε测 与 ε标 之差 | 准确度判定 |
| 相对误差 δ | 误差与理论值之比 | 准确度判定 |
| 重复性标准差 σ | 同档 30 组统计 | 重复性判定 |
| 单项判定 | 对照限值 | 汇总分级的依据 |

整表汇总后给出分级结论：A 级、B-1、B-2、C、D 级，明确这台设备当前能撑住哪类试验的数据要求。

<a id="chinese-section-10"></a>

## 检定报告的六类必备要素

实验室自主检定记录与第三方计量证书，都要包含六类内容，缺一项，归档与审核环节就站不住。

| 要素 | 内容 | 缺失的影响 |
|---|---|---|
| 基础信息 | 设备型号、相机像素、检定日期、环境温湿度、检定人员 | 无法回溯谁在什么条件下做的 |
| 计量基准信息 | 检定仪型号、校准证书编号、有效期限 | 基准不可追溯，结果失去效力 |
| 工装参数 | 标距 L实、散斑类型、图像采集参数 | 无法复现，也无法复核 |
| 完整检定数据 | 十级梯度全部误差数据、重复性标准差 | 只剩结论，没有依据 |
| 分级判定依据 | 引用 ASTM E83、JJG 762、ASTM E2208 | 判定无标准出处 |
| 结论与附件 | 达到的等级、适用工况（室温 20±1℃）；装置实拍图、应变云图样例、校准证书复印件 | 审核时无从佐证 |

「适用工况」常被忽略，它限定了数据在什么温度下有效。

<a id="chinese-section-11"></a>

## 试验实施流程

### 环境与计量基准校验
确认 20±1℃、每小时波动 ≤0.5℃、湿度 40%~70%；核对校准证书与有效期，位移误差 ≤1μm。

### 硬件自检与双目标定
清理镜头，查支架刚性（1N 下位移 <0.1μm），调光至对比度 Δ>50、无过曝暗斑；完成标定 ≤0.05 像素；确认散斑与置信度 >0.95。

### 工装搭建与标距测量
检定仪上减震台，两块标定块固定于两端，相机正对无倾斜；千分尺测基准间距并记录 L实；确认移动方向与连线重合，视场只留散斑区，锁定光圈曝光。

### 梯度加载与图像采集
设 10 个等间距位移档位覆盖 50με 至 2000με；每档静置 30s 后连续采集 20 张，同档不调参；随后按 100με、800με、1500με 三档各做两轮循环，每轮稳定采集 15 组。

### 数据整理与分级判定
按档位整理 ΔL、ε标、ε测、Δε、δ、σ 与单项判定，汇总分级；对照四条限值逐档核对，超限即记录处置动作；按六类要素编制报告并归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这里是两个角色：被测对象与数据读取端。双目成像、散斑追踪、全域平均输出 ε测，配合检定仪的位移输入完成闭环核对。对高频做复材疲劳的实验室，自主检定省下每次送检的等待与费用。

成立条件要同时站住：持证且有效的检定仪；20±1℃ 恒温与低扰动环境；懂工装共面、标距与光学锁定的操作者；设备已完成标定、镜头与支架正常。缺一条流程就失守。

边界要说清：它给的是内部准确度与重复性证据，不替代法定证书；只覆盖室温，高温或变温需另行评估；结论只在适用工况内成立；磕碰、换镜头、调支架后原结论作废。

配置过剩的情形：一年只做少量短周期试验、数据仅用于内部比较的课题组，自建工装并排期做十档检定不划算，12 个月送检更直接；只做定性演示、不对外出数据，也不必跑满 B-1。先问数据做什么用、追溯多久，再选自检还是送检。

<a id="chinese-section-13"></a>

## 常见问答

### 自主检定能替代第三方法定计量证书吗？
不能。自主检定是内部核查，证明一段时间内示值误差与重复性受控；对外出证、有争议或客户要求法定证书时，仍需每 12 个月送第三方。两者是「6 个月自检 + 12 个月送检」的配合。

### 十档里有一档超限，能不能只补测那一档？
不建议。超限说明该应变水平偏差或分辨不足，原因可能在标定、镜头或工装，只补一档排除不了其他档位受影响。处置是重标定、检修镜头，按十档完整重检。

### 只用室温、少量试样，还值得自建光栅工装吗？
看用途。论文归档、项目验收、长期追踪的数据，自建工装按 6 个月自检能把溯源链接上；只摸参数、不对外出数据，按 12 个月送检更经济。

<a id="chinese-section-14"></a>

## 结语

DIC 计量检定是「先把输入定准，再看输出偏多少」。四道前置校验决定数据有没有效；十档梯度应变与三档两轮循环分别回答准确度和重复性；四条 B-1 限值要十档同时满足；六类要素齐全的报告才谈得上可追溯。流程跑顺能明显降低送检成本，但它给的是内部受控证据，不是法定证书。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# DIC metrological verification in practice: from setup to accuracy and repeatability

## Contents

- [Executive answer](#english-section-1)
- [Why material labs verify DIC systems themselves](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Four pre-checks before verification starts](#english-section-4)
- [Fixture setup and gauge-length setting](#english-section-5)
- [Accuracy verification: ten strain steps](#english-section-6)
- [Grade B-1 criteria: four limits that must hold together](#english-section-7)
- [Repeatability verification: three steps, two cycles](#english-section-8)
- [Organising the data table and grading decision](#english-section-9)
- [Six mandatory elements of a verification report](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Verifying a DIC system means checking indicated strain error and repeatability against a traceable reference, a grating-type dial indicator calibrator. Four parts: pre-checks on environment and reference equipment, a fixture and gauge length fixing the input, ten graded steps for accuracy, three steps with two cycles for repeatability, then a B-1 decision and a complete report. With XTDIC as the object, a lab can verify itself every 6 months and cut third-party calibration to every 12 months. Boundary: in-house verification is not a statutory certificate, and unstable equipment needs repair first.

<a id="english-section-2"></a>

## Why material labs verify DIC systems themselves

Labs often buy 3D DIC without a standard verification procedure. Self-checking with a grating calibrator, errors cluster: misaligned fixture, one or two strain steps only, wrong error logic, missing report items. Any one invalidates the result and breaks traceability for cyclic fatigue tests of carbon-fibre composites.

Composite fatigue runs long; one external calibration a year leaves the state between unknown. The DIC device verification method applies one logic to 2D and stereo 3D: known displacement in, measured strain out, error compared, scatter assessed.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | Concrete form |
|---|---|---|
| Traceable reference | Grating dial indicator calibrator | Displacement error ≤1μm, reference strain |
| Graded strain input | Multi-step travel | Ten equal steps, 50με to 2000με |
| Stable imaging | Stereo cameras, fixed light | Contrast Δ>50, reprojection error ≤0.05 pixel |
| Repeatable reading | Full-region averaging | Measured strain between the two blocks |
| Gradable decision | Data table and rules | Grade tied to item judgement |

The object is the stereo XTDIC system; pass or fail comes from the calibrator and the rules.

<a id="english-section-4"></a>

## Four pre-checks before verification starts

If any pre-check fails, everything after is distorted.

| Check | Key indicator | Consequence if it fails |
|---|---|---|
| Environment | 20±1℃, hourly drift ≤0.5℃, humidity 40%~70%, no airflow or sunlight | Drift and air disturbance become noise |
| Reference equipment | Certificate held, displacement error ≤1μm | Expired reference voids the result |
| Hardware self-check | Clean lenses, bracket <0.1μm under 1N, contrast Δ>50, no overexposure | Bracket motion and poor images enter readings |
| Speckle quality | Uniform, high contrast, no flaking, confidence >0.95 | Matching unstable, readings jump |

Stereo DIC also needs calibration within 0.05 pixel error; otherwise one systematic bias enters every step.

<a id="english-section-5"></a>

## Fixture setup and gauge-length setting

The calibrator sits on an isolated bench, two blocks on its fixed and moving ends, cameras square to the plane, field covering both.

| Point | Correct practice | What goes wrong otherwise |
|---|---|---|
| Coplanarity | Parallel, coplanar, no height difference | One block blurs, readings disagree |
| Gauge length | Micrometer measurement; 50mm/100mm recommended for composite fatigue | Wrong length shifts strain proportionally |
| Motion direction | Travel along the line joining blocks | Out-of-plane displacement adds error |
| Field of view | Speckle area only | Background raises noise |
| Optics | Aperture and exposure fixed | Calibration dies, run restarts |

The difficulty is restraint: accurate gauge length, aligned direction, locked optics.

<a id="english-section-6"></a>

## Accuracy verification: ten strain steps

Indicated error is how far measured strain departs from the reference. Set 10 equal steps covering 50με to 2000με, following composites from micro-crack initiation to delamination.

| Item | Setting | Purpose |
|---|---|---|
| Steps | 10 equal steps | Avoid a one-sided check |
| Span | 50με, 500με, 2000με | Evidence at three strain levels |
| Settling | 30s per step | Remove creep |
| Images | 20 per step | Averaging lowers random error |
| Area | Full-region average between blocks | Produces measured strain |

Settings stay fixed within a step. Measured and reference strain give absolute and relative indicated error, checked step by step.

<a id="english-section-7"></a>

## Grade B-1 criteria: four limits that must hold together

Grade B-1 needs all 10 steps to meet four limits at once.

| Indicator | Limit | Meaning |
|---|---|---|
| Relative gauge-length error | ≤0.25% | Gauge length accuracy |
| Absolute indicated error | ≤0.0001 (100με) | Allowed departure from reference |
| Relative indicated error | ≤0.5% | Departure share of current strain |
| Absolute resolution | ≤0.00005 (50με) | Smallest resolvable strain step |

Why all ten? Gauge-length error amplifies at large strain, low steps drown in noise; testing one end hides the weak point. If any step exceeds a limit, recalibrate, service lenses and rerun all ten — not retest one step.

<a id="english-section-8"></a>

## Repeatability verification: three steps, two cycles

Accuracy says how far readings depart; repeatability says how much they scatter. In long fatigue, slow micro-crack growth is buried by scatter.

| Item | Setting | Decision |
|---|---|---|
| Steps | 100με, 800με, 1500με | Three typical levels |
| Cycles | Two per step: zero → load → capture 15 sets → unload | Load and return covered |
| Sample | 30 readings per step | Enough for standard deviation |
| Scatter | σ | σ≤20με at room temperature qualifies |

High σ means excessive scatter; check bracket, lens, light and calibration first.

<a id="english-section-9"></a>

## Organising the data table and grading decision

Data belongs in a tidy table; a missing field weakens the report.

| Field | Source | Role |
|---|---|---|
| Step number | Ten-step sequence | Identifies the step |
| Displacement ΔL | Calibrator setting | Reconstructs reference strain |
| Reference strain | From ΔL and gauge length | Comparison baseline |
| Measured strain | Full-region average | Result under test |
| Absolute error Δε | Difference of the two | Accuracy decision |
| Relative error δ | Error against reference | Accuracy decision |
| Repeatability σ | 30 readings per step | Repeatability decision |
| Item judgement | Checked against limits | Basis for the grade |

The table ends in a grade: A, B-1, B-2, C or D — which test data class the system can support.

<a id="english-section-10"></a>

## Six mandatory elements of a verification report

| Element | Content | Impact if missing |
|---|---|---|
| Basic information | Model, pixels, date, temperature and humidity, operator | No trace of who and when |
| Reference information | Calibrator model, certificate number, validity | Reference untraceable |
| Fixture parameters | Gauge length, speckle type, capture settings | Cannot reproduce |
| Complete data | Ten-step errors, repeatability σ | Conclusion without evidence |
| Grading basis | ASTM E83, JJG 762, ASTM E2208 | Decision without source |
| Conclusion and annexes | Grade, applicable condition (20±1℃); setup photo, strain map sample, certificate copy | Nothing for audit |

The applicable condition is often skipped; it bounds the temperature range.

<a id="english-section-11"></a>

## Test implementation workflow

### Environment and reference check
Confirm 20±1℃, drift ≤0.5℃, humidity 40%~70%; check certificate and validity, displacement error ≤1μm.

### Hardware self-check and stereo calibration
Clean lenses, bracket <0.1μm under 1N, contrast Δ>50; calibrate within 0.05 pixel; confirm confidence >0.95.

### Fixture and gauge length
Calibrator on the bench, blocks on both ends, cameras square; micrometer spacing recorded; travel aligned, speckle area cropped, optics locked.

### Graded loading and capture
10 steps from 50με to 2000με, 30s settling, 20 images per step; then two cycles each at 100με, 800με, 1500με, 15 sets per cycle.

### Compilation and grading
Tabulate ΔL, strain values, Δε, δ, σ and judgement; check four limits; record actions on failure; compile and archive the report.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC is both object and reading end: stereo imaging, speckle tracking and averaging output measured strain; the calibrator supplies displacement. For labs running composite fatigue often, self-verification saves time and cost.

Conditions: a certified calibrator in validity; a lab holding 20±1℃; operators who know coplanar fixtures, gauge length and locked optics; calibrated equipment with sound hardware.

Boundary: internal evidence, not a statutory certificate; room temperature only; valid only within its applicable condition; after a knock, lens change or bracket adjustment it is void.

Excess cases: a group running few short tests a year for internal comparison gains little from a fixture and ten-step checks; 12-month external calibration is more direct. 

<a id="english-section-13"></a>

## Frequently asked questions

### Can in-house verification replace a statutory certificate?
No. It is an internal check that error and repeatability stay controlled. External reports, disputes or customer requirements still need third-party calibration every 12 months.

### If one step fails, can that step alone be retested?
Not advisable. The cause may be calibration, lens or fixture and can affect other steps; recalibrate, service lenses and rerun all ten.

### With room temperature only, is a fixture worth building?
Depends on use. For archiving, acceptance or long-term tracking, a fixture with 6-month self-checks links traceability; for internal exploration only, 12-month external calibration is cheaper.

<a id="english-section-14"></a>

## Conclusion

DIC verification fixes the input first, then reads how far output departs. Four pre-checks decide validity; ten steps answer accuracy, three-step cycles repeatability; four B-1 limits must hold at all ten steps; six report elements make it traceable. Run well, it lowers cost, but it is internal evidence, not a statutory certificate.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
