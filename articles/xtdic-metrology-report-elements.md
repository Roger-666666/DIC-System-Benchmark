# 一份能归档的 DIC 检定报告，六类要素缺一不可吗？

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么要素缺失会让报告失去效力](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [六类要素清单](#chinese-section-4)
- [基础信息与计量基准信息](#chinese-section-5)
- [工装参数与采集参数](#chinese-section-6)
- [检定数据：十档误差与 σ](#chinese-section-7)
- [分级依据引用哪三个标准](#chinese-section-8)
- [结论写法与适用工况](#chinese-section-9)
- [附件三项与数据表对应](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

归档报告的难点不在结论写得多肯定，而在结论能否被逐项复原。六类要素连成一条从输入到判定的记录链：谁在何种温湿度下、用哪台持证检定仪、按什么标距与采集参数，测出十档误差与 σ，再按哪份标准判到哪一级，最后落到适用工况和三项附件。少一类，链条断在那一环，归档与审核便站不住。以 XTDIC 三维全场应变测量系统为被测对象，报告只把已发生的检定如实写清，不能替检定补数据。内部摸底可简写，对外归档须齐全。

<a id="chinese-section-2"></a>

## 为什么要素缺失会让报告失去效力

报告是证据链的文本化，不是结论的包装。审核者从结论往回追：等级由哪张表汇总，ε测 来自哪次采集，标距与基准是否仍在有效期内。缺一环就只能靠口头解释，而口头解释不进档案。

常见失效不是算错数据，而是数据对、报告缺：型号与相机像素没写、证书编号漏填、散斑类型与采集参数含糊、只给分级不给逐档误差、附件只剩现场照片。源文把报告指标缺失与工装错误、梯度不合理、误差算法错误并列，后果一致：整套结果无效，无法用于碳纤维复合材料循环疲劳测试的数据溯源。基准证书超期同样让结果无效力；报告缺有效期限，无从判断。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 报告要回答 | 对应配置 | 落点 |
|---|---|---|
| 输入可追溯 | 光栅式指示表检定仪，≤1μm，持计量院证书 | 计量基准信息 |
| 环境受控 | 20±1℃，波动 ≤0.5℃，湿度 40%~70% | 基础信息 |
| 成像稳定 | 双目相机锁定光圈曝光，Δ>50，≤0.05 像素 | 采集参数 |
| 标距量准 | 千分尺测 L实，推荐 50mm/100mm | 工装参数 |
| 读数可复算 | 全域平均 ε测，置信度 >0.95 | 完整检定数据 |
| 等级可判 | 数据表字段与逐档规则 | 分级依据与结论 |

被测对象是双目的 XTDIC 系统；它输出实测应变，报告把基准、条件与判定规则一并写清。

<a id="chinese-section-4"></a>

## 六类要素清单

| 要素 | 必备内容 | 缺失影响 |
|---|---|---|
| 基础信息 | 设备型号、相机像素、检定日期、环境温湿度、检定人员 | 无法回溯条件与人员 |
| 计量基准信息 | 检定仪型号、校准证书编号、有效期限 | 基准不可追溯 |
| 工装参数 | 标距 L实、散斑类型、图像采集参数 | 无法复现复核 |
| 完整检定数据 | 十级梯度全部误差、重复性标准差 σ | 只剩结论 |
| 分级判定依据 | ASTM E83、JJG 762、ASTM E2208 | 判定无出处 |
| 结论与附件 | 等级、室温 20±1℃；装置实拍图、应变云图样例、校准证书复印件 | 审核无从佐证 |

六类按顺序咬合：前两类定凭什么测，第三类定怎么测，第四类给测出什么，第五类给按什么判，第六类收束成结论并附佐证。

<a id="chinese-section-5"></a>

## 基础信息与计量基准信息

基础信息回答谁、何时、在什么条件下做的，具体落到设备型号、相机像素、检定日期、环境温湿度与检定人员；计量基准信息回答拿什么当准尺，落到检定仪型号、校准证书编号与有效期限。后者更容易被漏：位移误差 ≤1μm 只是能力描述，证书编号与有效期限才是可追溯凭据；超期仍用，前面十档数据全部作废。摸底记录可只留环境与人员摘要，归档时两栏都要填全。

<a id="chinese-section-6"></a>

## 工装参数与采集参数

| 参数 | 记录 | 关联判定 |
|---|---|---|
| 标距 L实 | 千分尺实测，推荐 50mm/100mm | δL≤0.25% |
| 散斑类型 | 均匀、高对比、无大面积掉漆 | 置信度 >0.95 |
| 共面与视场 | 平行共面、无高低差、只留散斑区 | 避免离面位移与背景噪声 |
| 位移方向 | 移动端与两标定块连线重合 | 避免额外应变误差 |
| 图像采集参数 | 光圈曝光固定，静置 30s、每档 20 张 | 十档可比性 |
| 相机与支架 | 1N 下 <0.1μm，≤0.05 像素 | 系统偏差受控 |

这些是复现条件，不是过程描述。中途调镜头、光源或相机位置，采集参数便与后面数据对不上；源文要求重新完整标定、从头再检，报告里也应记下这一步，而不是悄悄替换参数。

<a id="chinese-section-7"></a>

## 检定数据：十档误差与 σ

| 字段 | 来源 | 作用 |
|---|---|---|
| 档位编号 | 10 个等间距位移档位 | 定位每一档 |
| 光栅位移 ΔL | 检定仪设定值 | 回算理论应变 |
| 理论应变 ε标 | ΔL 与标距 | 误差比较基准 |
| 实测应变 ε测 | 软件全域平均 | 被测结果 |
| 绝对应变误差 Δε | ε测 与 ε标 之差 | 对照 ≤0.0001（100με） |
| 相对误差 δ | 误差与理论值之比 | 对照 ≤0.5% |
| 重复性标准差 σ | 同档 30 组统计 | 室温下 σ≤20με |
| 单项判定 | 逐档对照限值 | 汇总分级依据 |

完整指 10 档每档都有误差，覆盖 50με、500με、2000με，且 σ 单独成栏，不能拿准确度判据顶替。准确度每档静置 30s 后连续采集 20 张；重复性另取 100με、800με、1500με，每档两次加载循环、每轮 15 组，同档 30 组算 σ。只写达到 B-1 级而不附逐档数据，等于抽走判定链中段；任一档超限即不满足，需重标定相机、检修镜头后再检。汇总给出 A 级 / B-1 / B-2 / C / D 级。

<a id="chinese-section-8"></a>

## 分级依据引用哪三个标准

| 标准 | 承担什么 | 写到什么程度 |
|---|---|---|
| ASTM E83 | 引伸计分级与标距误差等指标的出处 | 判到某级时列出对应限值 |
| JJG 762 | 检定规程，说明检定项目与判定方式 | 注明所依判定口径 |
| ASTM E2208 | 数字图像相关装置准确度与精度检验框架 | 说明 2D 与 3D 立体 DIC 同一逻辑 |

三份文件分别给等级标尺、检定规程与光学方法的检验框架。写依据是让每条限值指回出处——δL≤0.25%、Δε≤0.0001、δ≤0.5%、绝对应变分辨力 ≤0.00005（50με）、σ≤20με 若没有来源，达到某级就只是自述。依据《数字图像相关装置的准确度和精度检验方法》，2D 与 3D 立体 DIC 适用同一逻辑：已知位移进、实测应变出、比对误差、看离散度。

<a id="chinese-section-9"></a>

## 结论写法与适用工况

结论写三件事：本次覆盖哪 10 档与哪三档重复性、逐档对照限值后汇总到哪一级、结论在何种条件下有效。措辞要能被数据表反查，写全部 10 档满足 B-1 级、σ≤20με，而非一句精度良好。适用工况写明室温 20±1℃，恒温属前置校验项，超出该温度区间的试验数据不能引这份报告作溯源依据；相对湿度 40%~70%、每小时波动 ≤0.5℃ 一并写入，工况描述才与基础信息一致。

结论还要交代设备状态：证书有效、未换镜头、未调支架、未磕碰维修，判定才继续成立；触发临时检定另出记录，旧结论作废。只写等级不写工况，是归档时常见也难补救的缺项。

<a id="chinese-section-10"></a>

## 附件三项与数据表对应

| 附件 | 佐证什么 | 对应点 |
|---|---|---|
| 装置实拍图 | 共面、正对、视场覆盖两块标定块 | 工装与采集参数栏 |
| 应变云图样例 | 全域平均 ε测 区域与散斑质量 | ε测、置信度 >0.95 |
| 校准证书复印件 | 型号、编号、有效期、≤1μm | 计量基准信息栏 |
| 原始数据表 | 逐档 ΔL、ε标、ε测、Δε、δ、σ、单项判定 | 完整检定数据与分级 |

三项附件里，实拍图管装置搭得对不对，云图样例管读数从哪里来，证书复印件管基准有没有资格。原始数据表是第四类要素的展开：报告里每个等级、每个误差数字，都要能在表里找到同一档位的同一行；表里有而报告没有属详略差别，报告有而表里没有则是无源之数。按同一日期与人员装订，追溯链才闭合。内部摸底可只留数据表和现场图，对外归档三项附件缺一不可。

<a id="chinese-section-11"></a>

## 试验实施流程

### 汇总原始数据
按档位整理 ΔL、ε标、ε测、Δε、δ 与 σ，核对每档 20 张图像、三档各 30 组齐全，形成原始数据表。

### 填写前三类要素
补齐型号、相机像素、日期、温湿度与人员；录入检定仪型号、证书编号、有效期限；记录 L实、散斑类型与采集参数。

### 引用标准并列出限值
写明三份标准的引用口径，把 δL≤0.25%、Δε≤0.0001、δ≤0.5%、分辨力 ≤0.00005、σ≤20με 与逐档数据并排。

### 撰写结论与适用工况
给出分级结论，写明室温 20±1℃、证书状态与设备未变更；超限档位记录重标定、检修镜头后复检。

### 附附件与归档
附上装置实拍图、应变云图样例、校准证书复印件，连同数据表按同一日期装订，标注摸底或归档用途。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

从报告角度看，XTDIC 三维全场应变测量系统给出的是可入档的实测应变序列与云图样例；等级由检定仪输入、数据表与标准引用共同得出。高频做碳纤维复材循环疲劳的实验室，把六类要素固化成模板，每次 6 个月自检产出格式一致的记录，第三方送检维持 12 个月一次。

成立条件有四条：检定仪证书在有效期内、位移误差 ≤1μm；环境维持 20±1℃ 且湿度 40%~70%；工装与光学参数按前文记录锁定；操作者能把数据表与报告逐项对上。缺一条，报告就只是纸面齐全。

边界要划在用途上：记录给的是内部准确度与重复性证据，不替代法定第三方证书；结论只在室温 20±1℃ 的适用工况内成立，高温或变温需另行评估；更换镜头、调整相机支架、磕碰维修后，原结论作废，须重检并另出记录。

配置过剩也按用途判断：只做内部研发摸底、数据不对外也不进审核的课题组，凑齐六类要素、拍实拍图、附证书复印件属于多余动作，留数据表和结论摘要就够；一年少量短周期试验、仅看相对趋势时，自建工装跑满十档不划算，12 个月送检更直接。论文归档、项目验收、复材疲劳长期追踪要对外出证，六类要素一项都不能少。

<a id="chinese-section-13"></a>

## 常见问答

### 只写达到的等级、不附逐档误差可以吗？
不建议。等级是逐档判定的汇总，缺十级梯度误差与 σ，审核者看不出哪档接近限值，也判断不了处置是否到位。数据表可作附件，但报告要给出索引与汇总口径。

### 内部摸底记录能当对外归档报告用吗？
不能。摸底常省证书编号、有效期、人员与三项附件，用于比较趋势足够；要支撑论文归档、项目验收或客户审核，就得补齐六类要素与适用工况，两者不可顶替。

### 校准证书复印件过期，补一份新的就行吗？
不能只换附件。基准超期意味着当时那套结果已无效力，需确认新证书覆盖的检定仪状态，再按十档梯度与三档重复性完整复检，重新出数据表与报告。只换附件等于把失效基准留在链里。

<a id="chinese-section-14"></a>

## 结语

六类要素本质是同一问题的六种答案：凭什么测、怎么测、测出什么、按什么判、判到哪一级、拿什么佐证。十档误差与 σ 让结论有依据，三个标准让限值有出处，三项附件让装置与基准可复核，适用工况让结论不被挪用到别的温度。摸底与归档的差别不在数据，而在记录链是否闭合；把这条链写全，报告才谈得上可追溯。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# What makes a DIC verification report archivable: are six element groups all needed

## Contents

- [Executive answer](#english-section-1)
- [Why a missing element voids the report](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [The six element groups at a glance](#english-section-4)
- [Basic information and reference information](#english-section-5)
- [Fixture and capture parameters](#english-section-6)
- [Verification data: ten-step errors and σ](#english-section-7)
- [Which three standards the grading cites](#english-section-8)
- [Writing the conclusion and its applicable condition](#english-section-9)
- [Three annexes and the link to the data table](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

An archivable report is judged by whether its conclusion can be reconstructed item by item. Six groups form one chain: who measured, at which temperature, with which certified calibrator, at which gauge length, what error and σ at ten steps, which standard gave the grade, and under which condition it holds. With XTDIC as the object, a report states what happened; an internal note may be short, an archive may not.

<a id="english-section-2"></a>

## Why a missing element voids the report

A report is an evidence chain written down. Reviewers work backwards from the grade to the table, the capture and certificate validity; without text, only verbal explanation remains. Failure often means correct data with missing fields: model, pixels, certificate number, speckle type, per-step errors. The source text lists missing indicators beside wrong fixtures and faulty error logic, all voiding traceability for carbon-fibre composite fatigue. An expired certificate voids the run too.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Question | Setting | Lands in |
|---|---|---|
| Traceable input | Grating calibrator, ≤1μm, certificate | Reference information |
| Controlled room | 20±1℃, ≤0.5℃, 40%~70% | Basic information |
| Stable imaging | Fixed optics, Δ>50, ≤0.05 pixel | Capture settings |
| Gauge length | Micrometer, 50mm/100mm | Fixture parameters |
| Recomputable | Averaged strain, >0.95 | Complete data |

The object is stereo XTDIC; the report states reference and rules.

<a id="english-section-4"></a>

## The six element groups at a glance

| Element | Content | If absent |
|---|---|---|
| Basic information | Model, pixels, date, temperature, humidity, operator | No trace of conditions |
| Reference information | Calibrator model, certificate number, validity | Untraceable reference |
| Fixture parameters | Gauge length, speckle type, capture settings | No reproduction |
| Complete data | Ten-step errors, repeatability σ | Conclusion without basis |
| Grading basis | ASTM E83, JJG 762, ASTM E2208 | No cited source |
| Conclusion and annexes | Grade, 20±1℃; setup photo, strain map sample, certificate copy | No audit support |

The groups interlock: legitimacy, method, results, rule, then a usable statement with support.

<a id="english-section-5"></a>

## Basic information and reference information

Basic information says who, when and under what conditions: model, pixels, date, temperature, humidity, operator. Reference information names the ruler: calibrator model, certificate number, validity. Displacement error ≤1μm describes capability, while number and validity are traceable credentials; an expired one discards all ten steps. An internal note may keep an environment summary, an archive fills both columns.

<a id="english-section-6"></a>

## Fixture and capture parameters

| Parameter | Record | Linked limit |
|---|---|---|
| Gauge length | Micrometer, 50mm/100mm | δL≤0.25% |
| Speckle type | Uniform, high contrast, no flaking | Confidence >0.95 |
| Coplanarity, field | Parallel, speckle only | Avoids out-of-plane motion |
| Travel direction | Along the line joining blocks | Avoids added error |
| Capture settings | Fixed optics, 30s, 20 images | Ten-step comparability |

These are reproduction conditions, not a narrative. Changing lenses, light or camera position mid-run means settings no longer match the data; recalibration and a fresh run are needed, and the report should record it.

<a id="english-section-7"></a>

## Verification data: ten-step errors and σ

| Field | Origin | Role |
|---|---|---|
| Step number | 10 equal steps | Locates the step |
| Displacement ΔL | Calibrator setting | Reconstructs reference strain |
| Reference strain | ΔL and gauge length | Baseline |
| Measured strain | Full-region average | Result under test |
| Absolute error Δε | Difference of strains | Against ≤0.0001 (100με) |
| Relative error δ | Error over reference | Against ≤0.5% |
| Repeatability σ | 30 readings per step | σ≤20με |

Complete means errors at all 10 steps, spanning 50με, 500με, 2000με, with σ in its own column. Accuracy uses 30s settling and 20 images per step; repeatability takes 100με, 800με, 1500με, two cycles each, 15 sets per cycle, 30 readings per step. Stating B-1 without per-step numbers removes the chain's middle; any failed step needs recalibration, lens service and a rerun.

<a id="english-section-8"></a>

## Which three standards the grading cites

| Standard | Carries | How far to write |
|---|---|---|
| ASTM E83 | Grade scale, gauge-length error | List limits behind the grade |
| JJG 762 | Regulation, decision style | State the convention |
| ASTM E2208 | Accuracy framework | One logic for 2D and 3D |

Citing them lets each limit point to a source; without that, δL≤0.25%, Δε≤0.0001, δ≤0.5%, resolution ≤0.00005 (50με) and σ≤20με are claims. The DIC verification method keeps one logic for 2D and stereo 3D: displacement in, strain out, error compared, scatter assessed.

<a id="english-section-9"></a>

## Writing the conclusion and its applicable condition

A conclusion states the 10 steps covered, the grade produced and the condition it holds under. Wording must be checkable against the table: all 10 steps meet B-1 with σ≤20με, not that precision looks fine. Name 20±1℃ as the applicable condition, since constant temperature is a pre-check; data outside that band cannot cite the report. State equipment status too: certificate valid, no lens change, bracket adjustment or repair.

<a id="english-section-10"></a>

## Three annexes and the link to the data table

| Annex | Supports | Link |
|---|---|---|
| Setup photo | Coplanar blocks, square cameras | Fixture and capture columns |
| Strain map sample | Region behind averaged strain | Measured strain, >0.95 |
| Certificate copy | Model, number, validity, ≤1μm | Reference information column |
| Raw data table | ΔL, strains, errors, σ | Complete data, grade |

The photo covers the rig, the map sample the reading source, the certificate copy the reference. The raw table expands the fourth element: every grade and error must find its own row; a figure with no row is unsupported. Internal notes may keep only the table and photos; an archive needs all three annexes.

<a id="english-section-11"></a>

## Test implementation workflow

### Compile the raw data
Tabulate ΔL, strains, Δε, δ and σ; confirm 20 images per step and 30 readings at three steps.

### Fill the first three groups
Enter model, pixels, date, temperature, humidity, operator; add calibrator model, certificate number, validity; record gauge length, speckle type, capture settings.

### Cite standards and list limits
State the citation convention and check δL≤0.25%, Δε≤0.0001, δ≤0.5%, resolution ≤0.00005, σ≤20με.

### Write conclusion and condition
Give the grade, the 20±1℃ condition, certificate status and unchanged hardware; log recalibration and rerun.

### Attach annexes and archive
Add the setup photo, strain map sample, certificate copy; bind with the table and mark internal or external use.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC supplies an archivable strain sequence and a map sample; the grade comes from calibrator displacement, the table and cited standards. Six groups as a template give uniform records at each 6-month self-check, with third-party calibration at 12 months.

Conditions: a valid certificate with ≤1μm; a room at 20±1℃ and 40%~70%; locked fixture and optics; an operator matching report to table.

Boundary: internal evidence, not a statutory certificate; the grade holds within 20±1℃, and a lens change or repair voids it.

Excess is decided the same way. For internal scouting with no audit, six groups and annexes are redundant; a raw table plus a short conclusion is enough. With few short tests a year and only relative trends, a fixture and ten steps are not worthwhile; 12-month calibration is more direct. For theses, acceptance or long fatigue tracking, no element can be dropped.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a report give only the grade?
Not advisable. Without ten-step errors and σ, a reviewer cannot see which step neared a limit; the report needs an index to the table.

### Can a scouting note serve as an archived report?
No. It drops certificate number, validity, operator and annexes; fine for in-house trends. Once theses, acceptance or customer review depend on it, six groups and the applicable condition are needed.

### If the certificate copy expires, is a new one enough?
No. An expired reference already voided that run. Confirm the calibrator state, repeat the gradient and three repeatability steps, and issue a new table and report.

<a id="english-section-14"></a>

## Conclusion

The six groups answer one question six ways: what legitimises measurement, how it was done, what came out, which rule applies, which grade follows, what supports it. Ten-step errors and σ give the conclusion a basis, three standards a source for limits, three annexes a check on rig and reference. An internal note and an archive differ not in data but in whether the chain closes.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>