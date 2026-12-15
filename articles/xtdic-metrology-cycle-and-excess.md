# 6 个月自检、12 个月送检：周期怎么定，什么时候不必自建工装

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两个周期的来历与分工](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [四个临时检定触发条件](#chinese-section-4)
- [周期管理表](#chinese-section-5)
- [自建工装的成本项](#chinese-section-6)
- [什么实验室值得自建](#chinese-section-7)
- [什么情况送检更划算](#chinese-section-8)
- [σ 趋势数据的用法与周期超期的后果](#chinese-section-9)
- [检定与日常自检的区别](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

周期不是拍脑袋定的：12 个月送检出法定证书，6 个月自主光栅工装自检做完整准确度加精度检定，四个触发条件补临时重检。先要回答的不是「多久检一次」，而是值不值得自建工装。高频复材疲劳、长期追踪同一批试样，自建能接上两次送检之间的状态；只做少量试验、低频使用、只看相对趋势，自建属于配置过剩，按 12 个月送检更直接。

<a id="chinese-section-2"></a>

## 两个周期的来历与分工

两个周期来自两种证据。第三方计量每 12 个月一次，出法定证书，用于对外出证、归档审核与争议凭据；自主光栅工装自检每 6 个月一次，做完整准确度加精度检定，出内部数据表与分级判定，说明这段时间内示值误差与重复性受控。

复材疲劳周期长，一年只送检一次，两次之间的镜头、支架、光源与标定状态无人知晓，复材疲劳数据已无法补做溯源。自检把 10 档梯度、三档两轮循环的 σ 与 B-1 级判定搬进实验室，配合 12 个月证书接上溯源链。掌握实操后可自主完成定期精度校验，降低送检成本，数据具备计量溯源依据；2D 与 3D 立体 DIC 走同一套比对逻辑。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 能力 | 具体体现 |
|---|---|---|
| 法定效力 | 第三方计量送检 | 每 12 个月一次，出具法定证书 |
| 周期内状态受控 | 自主光栅工装自检 | 每 6 个月一次完整准确度加精度检定 |
| 可追溯基准 | 光栅式指示表检定仪 | 持校准证书、位移误差 ≤1μm、有效期可查 |
| 完整准确度输入 | 移动端 10 档等间距位移 | 覆盖 50με、500με、2000με |
| 重复性与分级 | 全域平均与 σ 统计 | 三档两轮循环、汇总分级结论 |

被测对象是双目 XTDIC 系统：检定仪给位移，系统输出实测应变，判据与证书有效期共同决定结论。

<a id="chinese-section-4"></a>

## 四个临时检定触发条件

下列情形一出现，立即重检确认维持 B-1 级，不必等下一个 6 个月：更换镜头；调整相机支架；磕碰维修；重大专项复材疲劳试验前。前三项动的是光路与刚性，光圈曝光、共面性、重投影误差可能已变，原分级结论作废；最后一项是数据要溯源，须先确认读取端。

重检不是补测一档。任一档超限即不满足 B-1 级，处置是重标定、检修镜头后按 10 档梯度与三档两轮循环走完整流程，并更新证书编号与有效期。最容易翻车的是「觉得没动多少」：支架只挪一点，1N 外力下位移也可能不再 <0.1μm。

<a id="chinese-section-5"></a>

## 周期管理表

| 项目 | 周期 | 依据 | 产出 |
|---|---|---|---|
| 第三方计量送检 | 每 12 个月 | 法定计量要求，出证与归档需要 | 法定证书 |
| 自主光栅工装自检 | 每 6 个月 | 《数字图像相关装置的准确度和精度检验方法》；ASTM E83、JJG 762、ASTM E2208 | 完整准确度与精度数据、分级判定 |
| 临时检定 | 四个触发条件出现时 | 立即重检确认维持 B-1 级 | 更新后的分级结论与报告 |
| 检定仪校准证书 | 按证书有效期核对 | 位移误差 ≤1μm，超期则整套结果无效力 | 基准可追溯的凭据 |

把这张表贴进排期，两条固定周期与四个触发点就能看出谁先到期；产出栏也说明内部证据与法定证书不能互相顶替。

<a id="chinese-section-6"></a>

## 自建工装的成本项

| 成本项 | 具体内容 | 对周期决策的影响 |
|---|---|---|
| 工装 | 减震试验台、两块散斑标定块、千分尺测基准间距并记 L实（推荐 50mm/100mm） | 共面、标距、方向都要人维护，低频使用会闲置 |
| 检定仪 | 光栅式指示表检定仪、计量院校准证书、位移误差 ≤1μm | 证书有有效期，超期整套结果无效力 |
| 人力 | 懂共面、标距与光学锁定的操作者，每 6 个月排一次完整检定 | 人要长期留着，不能临时凑 |
| 场地 | 恒温 20±1℃、每小时波动 ≤0.5℃、湿度 40%~70%，无对流与阳光直射，静置 2 小时后开检 | 场地被长期占住，还要维持低扰动 |

最容易被低估的是人力与场地。工装与检定仪看得见，每 6 个月一次完整检定却要固定的人与恒温环境，采集期间光圈曝光全程固定、不得调镜头光源位置。低频课题组常把设备买齐，却把排期和场地让给别的事，每次自检都从头校准。

<a id="chinese-section-7"></a>

## 什么实验室值得自建

| 实验室特征 | 对应需求 | 自建带来的用处 |
|---|---|---|
| 高频做碳纤维复材循环疲劳 | 数据要贯穿微裂纹萌生、扩展到分层失效 | 10 档梯度与 σ 趋势能贴在试验序列旁 |
| 长期追踪同一批试样 | 两次送检之间的状态不能空白 | 每 6 个月一次内部判定把中间段接上 |
| 需要数据溯源与报告归档 | 六类要素与单项判定要能对上 | 自检记录与法定证书形成连续依据 |
| 已具备恒温场地与熟练操作者 | 成立条件已经齐了 | 增一套工装即可纳入排期 |

共同点是周期长、批次固定、数据要留痕。自检排进 6 个月周期，收益不在省一次送检，而在随时能回答设备当前还撑不撑得住 B-1 级。

<a id="chinese-section-8"></a>

## 什么情况送检更划算

| 情形 | 为什么送检更直接 | 自建的浪费点 |
|---|---|---|
| 一年只做少量短周期试验 | 每 12 个月一张法定证书够用 | 工装与检定仪大半时间闲置 |
| 低频使用、每次只做定性演示 | 不需要完整准确度与精度数据 | 还要维持 20±1℃ 场地与操作者 |
| 只看出相对趋势、不对外出数据 | 分级判定与六类要素报告用不上 | 10 档梯度与 30 组 σ 统计做了也不归档 |
| 场地与人力暂时不齐 | 先把法定效力接上 | 硬上工装容易在共面与标距上反复返工 |

判断口径很朴素：先看数据做什么用、追溯多久，再决定工装搬不搬进实验室。送检更划算不等于省掉检定，只是把完整准确度加精度检定交给第三方按 12 个月周期完成。

<a id="chinese-section-9"></a>

## σ 趋势数据的用法与周期超期的后果

| 趋势形态 | 读法 | 处置 |
|---|---|---|
| σ 稳定在低位 | 重复性受控，硬件状态没明显变化 | 按 6 个月周期继续排期 |
| 逐次抬升、逼近 20με | 离散度在变大，噪声要盖住慢速微裂纹扩展 | 提前查支架、镜头、光源与标定 |
| 单次跳高 | 更像事件性变化 | 对照四个触发条件，考虑立即重检 |
| 缺一次记录 | 趋势断开，中间段无从判断 | 补做完整检定，别用相邻两点硬推 |

σ 是重复性标准差，由 100με、800με、1500με 三档各两轮循环、汇总 30 组实测应变算出，室温下 σ≤20με 才算 B-1 级合格。单次合格只说明那一刻，把每 6 个月的 σ 排成序列才看得出缓慢抬升；趋势让排期有依据，不把合格当永久有效。

超期后果分三层：检定仪校准证书超期，整套结果无效力；自检超期，两次记录之间没有分级判定，B-1 级是否维持说不清；送检超期，法定证书断档，对外出证与归档审核失去凭据。超期不是晚几天补一下，是那段数据失去依据。

<a id="chinese-section-10"></a>

## 检定与日常自检的区别

| 对比项 | 完整检定 | 日常自检 |
|---|---|---|
| 目的 | 给准确度与重复性判定 | 确认设备能正常出图 |
| 输入 | 检定仪 10 档等间距位移、三档两轮循环 | 无梯度加载，只看当前状态 |
| 动作 | 每档静置 30s 采 20 张、算 ε测 与 σ、汇总分级 | 清镜头灰尘、查支架刚性（1N 下 <0.1μm）、调至 Δ>50、重投影误差 ≤0.05 像素、置信度 >0.95 |
| 产出 | 数据表、单项判定、六类要素报告 | 开机前的确认记录 |
| 周期 | 每 6 个月，或四个触发条件出现时 | 每次开机或试验前 |

两者是前后关系，不是替代关系。日常自检把环境与硬件拉回起点，完整检定才回答示值误差与离散度卡在哪；把开机确认当成 6 个月一次检定，报告就缺十级梯度误差与 σ，分级无从落笔。

<a id="chinese-section-11"></a>

## 试验实施流程

### 排期
把 12 个月送检与 6 个月自检写进同一张排期表，标出证书到期点，预留场地与操作者。

### 触发复核
试验前复核四个触发条件：更换镜头、调整相机支架、磕碰维修、重大专项复材疲劳试验前；命中即提前重检。

### 执行
按 10 档等间距位移做准确度检定，每档静置 30s 采 20 张；再按 100με、800με、1500με 各两轮循环、每轮 15 组，同档汇总 30 组算 σ。

### 判定
对照四条限值逐档核对，任一档超限即不满足 B-1 级；重复性看室温 σ≤20με；把 σ 接进趋势序列。

### 归档
按六类要素编制报告，记录检定日期、证书编号、有效期与适用工况（室温 20±1℃），连同数据表归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

放到周期管理里看，XTDIC 三维全场应变测量系统的价值在于让两次法定证书之间的数据说得清来源；高频复材疲劳实验室把 6 个月一次的内部判定接成连续序列，追踪同一批试样时不必等下一张证书。

成立条件要同时站住：持有效校准证书、位移误差 ≤1μm 的检定仪；20±1℃、每小时波动 ≤0.5℃、湿度 40%~70% 且无对流与阳光直射的场地；懂共面、标距与光学锁定的操作者；已标定的设备。缺一条，周期只是纸面排期。

边界要划清：自检给的是内部准确度与重复性证据，替代不了法定证书；结论只在室温 20±1℃ 内成立；高温或变温需另行评估；触发条件一出现，原分级结论作废，须立即重检。

配置过剩的情形：只做少量试验、低频使用、只看出相对趋势的课题组，自建工装加检定仪属于多余投入，按 12 个月送检更划算；数据仅内部比较，跑满 10 档梯度与六类要素报告也不值得。先问数据对外用不用、试样追踪多久、场地与人力能否长期留着；有一问答不上，完整检定交给第三方。

<a id="chinese-section-13"></a>

## 常见问答

### 6 个月自检和 12 个月送检能只留一条吗？
不建议。只留送检，两次证书之间的硬件状态没人记；只留自检，出证与归档拿不到法定证书。两条线并行，触发条件补临时重检。

### 周期超期几天，补做一次就行吗？
看超的是哪条线。检定仪证书超期，整套结果无效力，先让基准回到有效期；自检超期，那段没有分级判定，补做只从当天往后算；送检超期是证书断档。

### 只做少量试验，自建工装是不是配置过剩？
是。低频使用、只看相对趋势、不对外出数据时，四项成本摊不薄，每 6 个月一次完整检定也用不上；按 12 个月送检拿法定证书，保留日常自检就够了。

<a id="chinese-section-14"></a>

## 结语

周期答案不复杂：12 个月送检守住法定效力，6 个月自检守住中间状态，四个触发条件守住事件性变化。判断在前面：高频复材疲劳、长期追踪同一批试样，自建划算；只做少量试验、低频使用、只看相对趋势，自建就是配置过剩。σ 趋势、六类要素与证书有效期让排期站得住：先答数据做什么用、追溯多久，再定周期，最后决定工装搬不搬进实验室。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Setting DIC verification cycles: six-month self-checks, twelve-month calibration, and when a fixture is excess

## Contents

- [Executive answer](#english-section-1)
- [Where the two cycles come from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Four triggers for unscheduled verification](#english-section-4)
- [Cycle management table](#english-section-5)
- [Cost items of an in-house fixture](#english-section-6)
- [Which labs benefit from building a fixture](#english-section-7)
- [When external calibration pays off](#english-section-8)
- [Sigma trends and overdue cycles](#english-section-9)
- [Verification versus routine self-check](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Two cycles do different jobs: third-party calibration every 12 months yields a statutory certificate; a grating fixture self-check every 6 months runs a full accuracy and precision check. Four triggers add unscheduled re-checks between them. The first question is whether to build the fixture at all. Frequent fatigue and long tracking of one specimen batch justify it; few tests, rare use and relative-trend-only reading make it excess, so external calibration every 12 months is more direct.

<a id="english-section-2"></a>

## Where the two cycles come from

External metrology every 12 months gives a statutory certificate for reports, archiving, audit and disputes. The in-house check every 6 months gives an internal table and grade decision, showing indicated error and repeatability stayed controlled. Composite fatigue runs long: with one external calibration a year, hardware state between certificates is unknown and earlier fatigue data cannot be traced later. Self-verification moves 10 graded steps, σ and the B-1 decision into the lab; cost falls and data gains a metrological basis.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | Form |
|---|---|---|
| Statutory force | Third-party calibration | Every 12 months, certificate |
| Interval state | Grating fixture self-check | Full check every 6 months |
| Traceable reference | Grating calibrator | Certificate, ≤1μm, validity |
| Accuracy input | 10 equal steps | 50με, 500με, 2000με |
| Repeatability | Averaging and σ | Two cycles, grade decision |

The object is the stereo XTDIC system; the calibrator gives displacement, the system outputs measured strain, and limits plus certificate validity decide the outcome.

<a id="english-section-4"></a>

## Four triggers for unscheduled verification

Four events call for immediate re-verification to keep grade B-1, without waiting for the next 6-month slot: lens change, bracket adjustment, knock or repair, and before a major dedicated fatigue campaign. The first three alter optics or rigidity, so exposure, coplanarity and reprojection error may have shifted and the earlier grade is void; the last is about data traceability. A trigger check is not a partial retest: any step over a limit fails B-1, so recalibrate, service lenses and rerun all 10 steps.

<a id="english-section-5"></a>

## Cycle management table

| Item | Cycle | Basis | Output |
|---|---|---|---|
| Third-party calibration | 12 months | Statutory metrology | Statutory certificate |
| Grating fixture check | 6 months | Verification method; ASTM E83, JJG 762, ASTM E2208 | Data and grade |
| Unscheduled check | On a trigger | Keep grade B-1 | Updated report |
| Calibrator certificate | Against validity | ≤1μm; expiry voids result | Reference evidence |

In the schedule, the two cycles and four triggers show which date comes first; internal evidence and a statutory certificate do not replace each other.

<a id="english-section-6"></a>

## Cost items of an in-house fixture

| Item | Content | Effect |
|---|---|---|
| Fixture | Isolated bench, two blocks, gauge length 50mm/100mm | Upkeep, idle when rarely used |
| Calibrator | Grating calibrator, certificate, ≤1μm | Expiry voids the result |
| People | Operator for a full check every 6 months | Skill must stay in the lab |
| Space | 20±1℃, drift ≤0.5℃, 40%~70%, 2 hours settling | Room occupied long term |

People and space are underestimated: hardware is a visible purchase, but a full check every 6 months needs a fixed operator, a constant-temperature room and locked optics.

<a id="english-section-7"></a>

## Which labs benefit from building a fixture

| Lab profile | Need | Use of a fixture |
|---|---|---|
| Frequent composite fatigue | Micro-crack to delamination data | 10 steps and σ trend beside tests |
| Tracking one specimen batch | No gap between certificates | 6-month decision joins the interval |
| Traceability and archiving | Six report elements | Records plus certificate |
| Room and operator ready | Conditions met | Adding a fixture is scheduling |

The shared feature is long cycles and fixed batches. The gain is an answer about grade B-1 now, not one saved calibration; changing batches and internal-only data cannot spread the cost.

<a id="english-section-8"></a>

## When external calibration pays off

| Situation | Why external is direct | Waste in a fixture |
|---|---|---|
| Few short tests a year | One certificate every 12 months | Hardware mostly idle |
| Rare use, demonstration | No full check needed | Keeping a 20±1℃ room |
| Relative trends only | Grade and report unused | 10 steps and σ not archived |
| No room or people yet | Statutory force first | Rework on coplanarity |

Ask what the data is for and how long it must be traced. Better value from external calibration hands the full check to a third party on a 12-month cycle, while the lab keeps routine self-checks and trigger reviews.

<a id="english-section-9"></a>

## Sigma trends and overdue cycles

| Trend | Reading | Action |
|---|---|---|
| σ low and steady | Hardware stable | Keep the 6-month schedule |
| Rising toward 20με | Noise buries slow crack growth | Check bracket, lens, calibration early |
| Single jump | Event-driven | Consider immediate re-verification |
| Missing record | Interval unknown | Run a full check |

σ comes from two cycles at 100με, 800με and 1500με, 30 readings per step; σ≤20με at room temperature qualifies for B-1. A single pass covers one moment, a 6-month sequence reveals slow growth. An expired calibrator certificate voids the result; a missed self-check leaves no grade for the interval; a missed external calibration breaks the certificate chain.

<a id="english-section-10"></a>

## Verification versus routine self-check

| Aspect | Full verification | Routine self-check |
|---|---|---|
| Purpose | Accuracy and repeatability | Images still usable |
| Input | 10 steps, two cycles | No graded loading |
| Actions | 30s, 20 images, σ, grade | Clean lenses, <0.1μm under 1N, Δ>50, ≤0.05 pixel, >0.95 |
| Output | Table, judgement, report | Pre-run record |
| Timing | 6 months or a trigger | Before each run |

The two are sequential. A routine check resets hardware; only a full verification answers indicated error and scatter. Treating pre-run confirmations as the 6-month check leaves ten-step errors and σ out of the report.

<a id="english-section-11"></a>

## Test implementation workflow

### Scheduling
Put the 12-month calibration and 6-month self-check in one schedule; mark expiry, reserve room and operator.

### Trigger review
Before each campaign, check the four triggers; if any is hit, move re-verification ahead.

### Execution
10 equal steps, 30s settling, 20 images per step; then two cycles at 100με, 800με and 1500με, 15 sets per cycle, 30 readings for σ.

### Decision
Check four limits step by step; σ≤20με at room temperature; append σ to the trend.

### Archiving
Compile six report elements with date, certificate number and validity; archive table, grade and trend.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Seen through cycle management, XTDIC's value is keeping data between two statutory certificates describable: stereo imaging and averaging give measured strain against calibrator displacement.

Conditions: a calibrator with valid certificate and ≤1μm error; a room at 20±1℃, drift ≤0.5℃, humidity 40%~70%, no airflow or sunlight; an operator who knows coplanar fixtures, gauge length and locked optics; sound calibrated hardware.

Boundary: internal evidence, not a statutory certificate; valid at 20±1℃ only; high or changing temperature needs separate assessment; any trigger voids the earlier grade.

Excess cases: few tests, rare use and relative-trend-only reading make a fixture, calibrator and constant-temperature room redundant, so 12-month external calibration is better value; all 10 steps and a six-element report are not worth it for internal-only data.

<a id="english-section-13"></a>

## Frequently asked questions

### Can one of the two cycles be dropped?
No. External calibration alone leaves the interval unrecorded; self-checks alone give no statutory certificate for reports or audit. Both run in parallel, with four triggers for unscheduled checks.

### If a cycle is a few days late, is one catch-up check enough?
Depends on the line. An expired calibrator certificate voids the result; a missed self-check leaves no grade for the interval; a missed external calibration breaks the certificate chain.

### With only a few tests, is an in-house fixture excess?
Yes. Rare use, relative trends only and no external data cannot spread fixture, calibrator, people and space costs. A 12-month certificate plus routine self-checks is enough.

<a id="english-section-14"></a>

## Conclusion

The answer is short: 12-month calibration holds statutory force, 6-month self-checks hold the interval, four triggers hold event-driven change. Frequent fatigue and long tracking justify a fixture; few tests, rare use and relative-trend-only reading make it excess. Settle the data's use and trace length, set cycles, then decide on the fixture.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
