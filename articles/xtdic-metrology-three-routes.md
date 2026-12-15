# 光栅工装自检、拉伸机校准与第三方送检：三条 DIC 检定路线怎么分工

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三条路线各自的输入与输出](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [光栅工装自检：十档梯度能给出什么](#chinese-section-4)
- [拉伸机校准：以加载设备为参照的路线](#chinese-section-5)
- [第三方送检：法定证书与 12 个月周期](#chinese-section-6)
- [三条路线对照](#chinese-section-7)
- [什么时候混用：6 个月自检 + 12 个月送检](#chinese-section-8)
- [选择判据与常见误配](#chinese-section-9)
- [各路线最容易忽略的前提](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

DIC 检定有三条常见路线，分工看基准与用途。光栅工装自检在室温下用十档等间距应变给出示值误差、分辨力与重复性，按 B-1 级逐项判定，周期 6 个月；拉伸机校准以加载设备为基准，与力学试验同链路，可向高温应变校准方向延伸；第三方送检出具法定证书，每 12 个月一次。合理做法是 6 个月自检加 12 个月送检，而非三选一：基准不同，结论不互替。

<a id="chinese-section-2"></a>

## 三条路线各自的输入与输出

三条路线都在给 XTDIC 读数找参照，喂进去的量不同。

光栅工装自检：输入是检定仪已知位移 ΔL、千分尺实测标距 L实（推荐 50mm/100mm）、20±1℃ 恒温房间与锁定的光学参数；输出是 ε测、Δε、δ、σ 与分级结论。

拉伸机校准：输入是加载设备施加的载荷与位移，输出是该试验链路下应变读数的偏差与稳定性。

第三方送检：整机送具备资质的计量机构，按《数字图像相关装置的准确度和精度检验方法》检查 2D 与 3D 立体 DIC，输出法定证书，周期 12 个月。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 能力 | 体现 |
|---|---|---|
| 可追溯基准 | 光栅式指示表检定仪 | 持校准证书，位移误差 ≤1μm |
| 梯度应变 | 十档等间距位移 | 覆盖 50με、500με、2000με |
| 稳定成像 | 双目相机与固定光源 | 对比度 Δ>50，重投影 ≤0.05 像素 |
| 重复读数 | 软件全域平均 | 两块标定块中间输出 ε测 |
| 同链路对照 | 拉伸机加载 | 与力学试验共用链路 |
| 法定溯源 | 第三方送检 | 12 个月一次，出证书 |

同一台 XTDIC，三条路线差别在参照量：光栅给位移，试验机给加载，计量机构给证书。

<a id="chinese-section-4"></a>

## 光栅工装自检：十档梯度能给出什么

检定仪固定在减震试验台，两块标定块分置固定端与移动端，平行共面，相机正对，千分尺测出 L实。移动端设 10 个等间距档位，覆盖 50με 到 2000με，每档静置 30s、连续采 20 张，取两块中间全域平均为 ε测。

单点只回答某一档偏多少，十档才看得出全量程是否受控、低应变是否被噪声吃掉、大应变是否被标距误差放大。由此给出四项：δL≤0.25%、Δε≤0.0001（100με）、δ≤0.5%、分辨力 ≤0.00005（50με）；再在 100με、800με、1500με 三档各做两轮循环，同档 30 组算 σ，室温 σ≤20με 为合格。全部 10 档同时满足才判 B-1 级。

| 设计 | 设置 | 给出 |
|---|---|---|
| 位移档位 | 10 个等间距 | 全量程误差分布 |
| 应变跨度 | 50με、500με、2000με | 小、中、大应变表现 |
| 稳定采集 | 静置 30s，每档 20 张 | 压低蠕变与噪声 |
| 判定 | 四条 B-1 限值 | 示值误差与分辨力 |
| 重复性 | 100με、800με、1500με 各两轮 | 同档 30 组算 σ |

边界：只在室温 20±1℃ 成立，不出法定证书，不评价加载设备。

<a id="chinese-section-5"></a>

## 拉伸机校准：以加载设备为参照的路线

另一条路把 DIC 架上拉伸试验机，以加载设备为基准。试样受载时 DIC 同步读表面应变，参照量来自试验机。长处是链路一致：装夹、视场、加载节奏与日常试验相同，校准状态贴近试验状态，并可向高温应变校准方向延伸。

限制也明确：基准是加载设备，其力值、位移与对中先要可溯源；同链路不等于同基准，结果不能直接套进 B-1 判定，也不替代法定证书。高温方向各家做法不一，这里不展开无出处的参数。

| 项目 | 拉伸机校准 |
|---|---|
| 参照 | 加载设备，自身可溯源 |
| 链路 | 与日常力学试验同链 |
| 能回答 | 该链路应变偏差与稳定性；可向高温应变校准延伸 |
| 不能回答 | 光栅工装的 B-1 判定；法定证书 |
| 前提 | 设备可溯源、对中良好、光学锁定 |

<a id="chinese-section-6"></a>

## 第三方送检：法定证书与 12 个月周期

第三条路最省事：整机送具备资质的计量机构，按同一检验方法覆盖 2D 与 3D 立体 DIC，出具法定证书，每 12 个月一次。它给对外要用的证书：验收、审核、合同与争议。给不了两次送检之间的状态——换镜头、调支架、磕碰维修，证书未到期设备已变，需临时检定；也不给某批次复材疲劳的十档数据。

| 项目 | 第三方送检 |
|---|---|
| 周期 | 每 12 个月一次 |
| 产出 | 法定证书 |
| 能判 | 送检时点整机状态 |
| 不能判 | 两次送检间的漂移；硬件变动后状态 |
| 适用 | 对外出证、验收、争议复核 |

<a id="chinese-section-7"></a>

## 三条路线对照

| 路线 | 周期 | 依据与基准 | 能判什么 | 不能判什么 |
|---|---|---|---|---|
| 光栅工装自检 | 每 6 个月 | 光栅式指示表检定仪，位移误差 ≤1μm | 室温示值误差、分辨力、重复性、B-1 分级 | 高温；法定证书；加载设备精度 |
| 拉伸机校准 | 随试验链路 | 加载设备 | 同链路应变偏差与稳定性；可向高温应变校准延伸 | 光栅工装的 B-1 判定；法定证书 |
| 第三方送检 | 每 12 个月 | 具备资质的计量机构与检验方法 | 送检时点整机状态；法定证书 | 两次送检间漂移；硬件变动后状态 |

周期、基准与结论绑在一起：选路线就是选拿什么当尺子、结论给谁用。

<a id="chinese-section-8"></a>

## 什么时候混用：6 个月自检 + 12 个月送检

光栅自检与第三方送检天然一组：一个补两次送检间的空档，一个给对外法定效力。到货或大修后先完整自检，之后每 6 个月做准确度加精度检定，每 12 个月送检。更换镜头、调整相机支架、磕碰维修、重大复材疲劳专项前，立即临时重检，确认是否维持 B-1 级。拉伸机校准放在日常试验前后，作同链路记录，不顶替前两者。

| 时间点 | 动作 | 产出 |
|---|---|---|
| 到货或大修后 | 光栅工装完整检定 | B-1 级结论与报告 |
| 每 6 个月 | 准确度加精度自检 | 内部报告，接上溯源链 |
| 每 12 个月 | 第三方送检 | 法定证书 |
| 换镜头、调支架、维修后 | 临时检定 | 确认是否维持 B-1 级 |
| 重大复材疲劳专项前 | 临时检定 | 批次数据可用性 |
| 日常力学试验 | 拉伸机同链路校准 | 链路状态记录 |

<a id="chinese-section-9"></a>

## 选择判据与常见误配

先问三件事：数据给谁看、追溯跨多久、设备会不会常动。对外出证与验收为主，送检是底线；高频复材疲劳、长期追踪，光栅自检值得建；试验与校准同链路对照，选拉伸机；三样都要，6 加 12 混用。

| 情形 | 建议路线 | 理由 |
|---|---|---|
| 对外出证、验收、争议复核 | 第三方送检 | 法定证书是硬要求 |
| 高频复材疲劳、长期追踪 | 光栅工装自检 | 6 个月周期补空档 |
| 试验与校准同链路对照 | 拉伸机校准 | 贴近日常试验 |
| 换镜头、调支架、维修后 | 临时检定 | 原结论已不代表当前 |
| 少量短周期试验、内部比较 | 以 12 个月送检为主 | 自建工装不划算 |

常见误配：把拉伸机校准当 B-1 合格；以为证书期内换镜头不影响状态；拿自检报告当法定证书；只做刚体平移或单点就宣称准确度合格。

<a id="chinese-section-10"></a>

## 各路线最容易忽略的前提

光栅路线最易漏基准与环境：检定仪校准证书须在有效期、位移误差 ≤1μm，超期整套结果无效力；房间恒温 20±1℃、每小时波动 ≤0.5℃、湿度 40%~70%、无对流与阳光直射，未控温先静置 2 小时再检。标距用千分尺实测并记 L实，标距误差是 ASTM E83 一级指标，只校位移等于漏判。光学参数锁死，每档至少 20 张，中途调镜头或光源需重新标定重检。

拉伸机路线最易漏加载设备自身：有无溯源、对中、视场是否同日常试验。

送检路线最易漏适用工况：证书写的是室温 20±1℃ 下的状态，超出需另行评估，且硬件一变即与当前设备脱节。

<a id="chinese-section-11"></a>

## 试验实施流程

### 按路线选定基准
先定数据要证明什么：室温准确度选光栅检定仪，同链路对照选拉伸机，法定效力选第三方。核对检定仪证书、有效期与位移误差 ≤1μm。

### 工装或试验机搭设
光栅路线：检定仪上减震台，两标定块固定两端、平行共面，相机正对；千分尺测 L实，移动方向与连线重合，视场只留散斑区，光学参数锁死。拉伸机路线：装夹对中，视场同日常试验。送检路线：整机、附件与记录一并交付。

### 加载与采集
光栅路线设 10 个等间距档位，覆盖 50με 到 2000με，每档静置 30s、采 20 张；100με、800με、1500με 三档各两轮循环，每轮采 15 组，同档不调参。拉伸机路线按日常载荷同步采集。

### 数据处理
光栅路线逐档整理 ΔL、ε标、ε测、Δε、δ、σ 与单项判定，四条限值全部 10 档满足才判 B-1，超限即重标定、检修镜头后完整重检。拉伸机路线与加载参照逐点比对并注明基准。

### 归档与周期排期
按六类要素编报告：基础信息、计量基准、工装参数、完整数据、分级依据、结论与附件。自检按 6 个月、送检按 12 个月排期，硬件变动及重大复材疲劳专项前加临时检定。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

三条路线并排看，XTDIC 位置很清楚：它是被检对象，是自检时输出 ε测 的读数端，不是基准本身。双目成像、散斑追踪、全域平均输出应变，使同一套硬件能进光栅工装做 6 个月自检，能上拉伸机做同链路校准，也能整机送检；它被检得住的成像前提是对比度 Δ>50、重投影 ≤0.05 像素、相关置信度 >0.95。

成立条件：持证有效的检定仪；20±1℃ 恒温低扰动房间；懂共面工装、标距与光学锁定的操作者；已标定、镜头与支架正常。缺一条流程就失守。

边界：光栅自检只在室温 20±1℃ 内有效，给的是内部准确度与重复性证据，不替代法定证书；换镜头、调支架、磕碰维修后原结论作废；高温应变靠拉伸机路线或送检评估，不能从室温结论外推。

配置过剩：一年只做少量短周期室温试验、数据仅用于内部比较或定性演示的实验室，自建光栅工装、按 6 个月排期做十档检定不划算，12 个月送检加日常链路校准更直接；只做单点定性展示，跑满十档加三档循环也属多余。

<a id="chinese-section-13"></a>

## 常见问答

### 只做 12 个月送检、不做 6 个月自检行不行？
看用途。只做内部参考、不追踪长期漂移时够用；复材疲劳跨越数月，两次送检之间无人知晓，要对外出证或长期追踪，6 个月自检把空档补上更稳。

### 拉伸机校准通过，能否直接判 B-1 级？
不能。B-1 建立在位移基准、标距 L实、十档梯度与每档 20 张这套条件上；拉伸机以加载设备为基准，结论只说明该链路的偏差，要 B-1 结论还得走光栅工装流程。

### 6 个月自检报告能当法定证书用吗？
不能。自检报告是内部受控证据，法定效力来自第三方每 12 个月出具的证书；报告写清分级结论、适用工况与六类要素，才谈得上可追溯。

<a id="chinese-section-14"></a>

## 结语

三条路线是三种证明方式：光栅工装自检证明室温下逐档示值误差、分辨力与重复性受控；拉伸机校准证明同链路下应变读数与加载一致；第三方送检给对外可用的法定证书。基准不同，结论不互替；周期不同，6 个月自检补 12 个月送检的空档。先想清数据要证明什么，再选路线。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Three DIC verification routes and how they divide the work: grating fixture self-check, tensile-machine calibration, third-party verification

## Contents

- [Executive answer](#english-section-1)
- [Inputs and outputs of the three routes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Grating fixture self-check: what ten steps deliver](#english-section-4)
- [Tensile-machine calibration referenced to the loading device](#english-section-5)
- [Third-party verification: statutory certificate every 12 months](#english-section-6)
- [Comparison of the three routes](#english-section-7)
- [When to mix: 6-month self-check plus 12-month verification](#english-section-8)
- [Selection criteria and common mismatches](#english-section-9)
- [Premises most easily missed on each route](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

DIC verification has three routes. The grating fixture self-check uses ten equal strain steps at room temperature for indicated error, resolution and repeatability against Grade B-1, every 6 months. Tensile-machine calibration references the loading device, shares the mechanical test chain and can extend toward high-temperature strain calibration. Third-party verification issues a statutory certificate every 12 months. The division: 6-month self-check plus 12-month verification.

<a id="english-section-2"></a>

## Inputs and outputs of the three routes

Grating self-check: known displacement ΔL, micrometer gauge length (50mm or 100mm), a 20±1℃ room and locked optics; output: strain, Δε, δ, σ and grade.

Tensile-machine calibration: load and displacement from the loading device; output: deviation and stability along the chain.

Third-party verification: a metrology body checks the system by the DIC device verification method for 2D and stereo 3D, returning a statutory certificate every 12 months.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Capability | Form |
|---|---|---|
| Traceable reference | Grating dial indicator calibrator | Certificate, error ≤1μm |
| Graded strain | Ten equal steps | 50με, 500με, 2000με |
| Stable imaging | Stereo cameras, fixed light | Contrast Δ>50, reprojection ≤0.05 pixel |
| Repeatable reading | Full-region averaging | Measured strain between blocks |
| Statutory trace | Verification | Every 12 months |

One XTDIC, three references: grating displacement, machine load, certificate.

<a id="english-section-4"></a>

## Grating fixture self-check: what ten steps deliver

Coplanar speckle blocks sit at the calibrator's fixed and moving ends, cameras square, gauge length by micrometer. The moving end runs 10 equal steps from 50με to 2000με; each settles 30s, 20 images are captured, averaged as measured strain.

Outputs: gauge-length error ≤0.25%, absolute error ≤0.0001 (100με), relative error ≤0.5%, resolution ≤0.00005 (50με); two cycles each at 100με, 800με, 1500με give σ from 30 readings, σ≤20με at room temperature. All 10 steps must hold for B-1; boundary: 20±1℃ only, no certificate, no loading-device judgement.

| Design | Setting | Delivers |
|---|---|---|
| Steps | 10 equal steps | Error across the span |
| Settling | 30s, 20 images per step | Creep and noise cut |
| Decision | Four B-1 limits | Indicated error, resolution |
| Repeatability | 100με, 800με, 1500με, two cycles | σ from 30 readings |

<a id="english-section-5"></a>

## Tensile-machine calibration referenced to the loading device

The other road mounts DIC on a tensile testing machine, referenced to the loading device. Gripping, field and rhythm match daily tests, so calibrated and test states sit close; it can extend toward high-temperature calibration.

Limits: the loading device needs traceable force, displacement and alignment; a shared chain is not a shared reference, so results cannot enter B-1 or replace the certificate. No unsourced high-temperature details.

| Item | Tensile-machine calibration |
|---|---|
| Reference | Loading device |
| Link | Daily test chain |
| Answers | Deviation, stability; high-temperature direction |
| Cannot answer | B-1 judgement; certificate |
| Premises | Traceable machine, aligned grip, locked optics |

<a id="english-section-6"></a>

## Third-party verification: statutory certificate every 12 months

The third road: a metrology body checks the system by the same method for 2D and stereo 3D, issuing a statutory certificate every 12 months. It supplies acceptance, audit and disputes, but not the state between visits: a lens change, bracket adjustment or repair leaves a valid certificate describing a changed system, needing temporary verification.

| Item | Third-party verification |
|---|---|
| Cycle | Every 12 months |
| Output | Statutory certificate |
| Decides | State at visit |
| Cannot decide | Drift; state after change |
| Fits | Reporting, acceptance, disputes |

<a id="english-section-7"></a>

## Comparison of the three routes

| Route | Cycle | Reference | Can judge | Cannot judge |
|---|---|---|---|---|
| Grating self-check | 6 months | Grating calibrator, certificate, ≤1μm | Error, resolution, repeatability, B-1 | High temperature; certificate; loading accuracy |
| Tensile calibration | Test chain | Loading device | Deviation, stability; high-temperature direction | B-1 judgement; certificate |
| Third-party verification | 12 months | Metrology body | State at visit; certificate | Drift; state after change |

<a id="english-section-8"></a>

## When to mix: 6-month self-check plus 12-month verification

Self-check and verification pair: one fills the gap between visits, the other carries legal weight outside. Self-check after arrival or repair, accuracy and repeatability every 6 months, verification every 12 months. Hardware change, repair or major fatigue triggers temporary verification; tensile calibration replaces neither.

| Timing | Action | Output |
|---|---|---|
| Arrival, repair | Full grating verification | B-1 decision, report |
| Every 6 months | Accuracy, repeatability | Internal report, traceability |
| Every 12 months | Verification | Certificate |
| Hardware change, repair | Temporary verification | Confirm B-1 |
| Before major fatigue | Temporary verification | Batch usability |
| Daily tests | Same-chain calibration | Chain state record |

<a id="english-section-9"></a>

## Selection criteria and common mismatches

Ask who reads the data and how long the trace runs. External reporting makes verification the floor; frequent fatigue justifies a fixture; same-chain comparison points to the tensile machine; all three give the 6-plus-12 mix. Mismatches: tensile calibration as a B-1 pass; trusting a certificate after a lens change; a self-check report as certificate; accuracy claimed from rigid translation or one point.

| Situation | Route | Reason |
|---|---|---|
| Reporting, acceptance | Verification | Certificate required |
| Frequent fatigue, tracking | Grating self-check | Covers gap |
| Same-chain comparison | Tensile calibration | Matches daily tests |
| Hardware change | Temporary verification | Outdated |
| Few short tests, internal use | 12-month verification | Fixture not worth it |

<a id="english-section-10"></a>

## Premises most easily missed on each route

Grating route: the calibrator certificate must be valid, displacement error ≤1μm, or the set is void; hold 20±1℃, hourly drift ≤0.5℃, humidity 40%~70%, no airflow or sunlight, standing 2 hours if uncontrolled. Gauge-length error is a first-order ASTM E83 item. Lock optics, capture 20 images per step, recalibrate after lens or light change.

Tensile route: traceability, alignment, daily-test field.

Third-party route: the certificate states a 20±1℃ condition; beyond it, evaluate separately; hardware change separates it from the current system.

<a id="english-section-11"></a>

## Test implementation workflow

### Pick the reference by route
Room-temperature accuracy uses the grating calibrator, same-chain comparison the tensile machine, legal effect metrology; check certificate, validity, displacement error ≤1μm.

### Set up the fixture or machine
Grating: calibrator on an isolated bench, coplanar blocks both ends, cameras square; micrometer gauge length, travel along block line, field cropped, optics locked. Tensile: aligned grip, daily-test field. Third-party: system, records.

### Load and capture
Grating: 10 equal steps 50με to 2000με, 30s settle, 20 images per step; two cycles each at 100με, 800με, 1500με, 15 sets per cycle. Tensile: daily-test load, capture in sync.

### Process the data
Grating: tabulate ΔL, reference strain, measured strain, Δε, δ, σ and judgement; all 10 steps must meet four limits, or recalibrate, service lenses, rerun all.

### Archive and schedule
Six element groups; self-checks every 6 months, verification every 12 months, temporary checks after hardware change, repair or before major fatigue.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC is object and reading end, not reference: stereo imaging, speckle tracking and full-region averaging let one set serve a 6-month grating self-check, same-chain calibration on a tensile machine, or verification.

Conditions: certified calibrator; 20±1℃ low-disturbance room; operators who know coplanar fixturing, gauge length, locked optics; calibrated equipment with sound lenses and bracket. Miss one and it fails.

Boundary: valid at 20±1℃ only; internal evidence, not a certificate; a lens change, bracket adjustment, knock or repair voids the earlier result; high-temperature strain needs the tensile or external route.

Excess: a lab running few short room-temperature tests a year for internal comparison gains little from a fixture and a 6-month ten-step schedule; 12-month verification is more direct. Single-point display needs no full routine.

<a id="english-section-13"></a>

## Frequently asked questions

### Is 12-month verification without 6-month self-checks acceptable?
For internal reference without drift tracking, yes. Composite fatigue runs for months; for external reporting or long tracking, the 6-month check fills the gap between visits.

### Does a passed tensile-machine calibration mean B-1?
No. B-1 rests on a displacement reference, gauge length, ten steps and 20 images per step; the tensile route describes that chain only.

### Can a 6-month self-check report serve as a statutory certificate?
No. It is internal evidence; legal effect comes from the certificate issued every 12 months.

<a id="english-section-14"></a>

## Conclusion

Three routes, three proofs: grating self-check for step-by-step error, resolution and repeatability at room temperature; tensile calibration for strain agreeing with loading on one chain; verification for a statutory certificate. Different references, no transfer; the 6-month check covers the 12-month gap.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
