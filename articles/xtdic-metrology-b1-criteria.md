# B-1 级的四个数：标距误差、示值误差、分辨力与重复性各卡在哪

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个指标分别在说什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [判据表：四条限值逐条读](#chinese-section-4)
- [为什么用十档梯度而不是单点](#chinese-section-5)
- [为什么必须全部十档同时满足](#chinese-section-6)
- [分辨力 50με 与示值误差 100με 的关系](#chinese-section-7)
- [重复性 σ 是另一条线](#chinese-section-8)
- [超限之后的标准处置](#chinese-section-9)
- [两类常见误读](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

读 B-1 级，钥匙是四个数：标距相对误差 δL≤0.25%、绝对应变示值误差 Δε≤0.0001（100με）、相对示值误差 δ≤0.5%、绝对应变分辨力 ≤0.00005（50με）。它们不是四选一的达标项，而是同一条准确度判据链上的四个环节，要在全部 10 档上同时站住。重复性 σ≤20με 另算一条线，反映的是离散度而非偏多少。本篇按定义、限值、梯度、档位全覆盖、分辨力与示值误差的分工、重复性定位、超限处置、常见误读拆开讲。以 XTDIC 系统为被测与读取端，四个数最后落到数据表的单项判定与整体分级。

<a id="chinese-section-2"></a>

## 四个指标分别在说什么

把四条限值放回各自环节。标距相对误差 δL 问基准间距量得准不准：千分尺测出的真实物理标距 L实 是应变的输入分母，取错就按比例整体偏移，忽略标距误差只校位移属于高频错误，它也是 ASTM E83 的一级指标。绝对应变示值误差 Δε 问 ε测 与理论应变 ε标 差多少，是绝对量。相对示值误差 δ 问同一偏差占当前应变的比例。绝对应变分辨力问能分辨的最小应变台阶。

于是 δL 卡输入，Δε 与 δ 卡输出，分辨力卡台阶：标距错是整体偏移，示值误差是逐档偏离，分辨力不足是台阶被噪声抹平；四条都要在每一档上对照。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 能力 | 具体体现 |
|---|---|---|
| 可比对的理论应变 | 光栅式指示表检定仪 | 持计量院校准证书，位移误差 ≤1μm |
| 梯度应变输入 | 移动端等间距位移 | 10 个档位，覆盖 50με 到 2000με |
| 稳定成像 | 双目相机与固定光源 | 灰度对比度 Δ>50，无过曝暗斑 |
| 逐档误差计算 | 软件全域平均输出 | 两块标定块中间区域给出 ε测 |
| 分级判定 | 数据表与判定规则 | 单项判定汇总为整体分级 |

被测对象是双目 XTDIC 系统。四个数能算出来的前提是检定仪位移与证书都在有效期内；基准超期，整套结果无效力，误差与 σ 都没有比较对象。

<a id="chinese-section-4"></a>

## 判据表：四条限值逐条读

| 指标 | 限值 | 卡在哪 |
|---|---|---|
| 标距相对误差 δL | ≤0.25% | 输入分母，标距量得准不准 |
| 绝对应变示值误差 Δε | ≤0.0001（100με） | 每档读数相对 ε标 的偏离量 |
| 相对示值误差 δ | ≤0.5% | 偏离占当前应变的比例 |
| 绝对应变分辨力 | ≤0.00005（50με） | 能分辨的最小应变台阶 |

读表要带「逐档」两字：限值不是给整台设备一个总评，而是对 10 档位移序列每档各核一次。B-1 级准确度判定写得很直白——全部 10 档同时满足四条，任一档超限即不满足。δL 更像一次性的输入校验，Δε、δ 与分辨力随应变水平变化，档位一多，短板就藏不住。

<a id="chinese-section-5"></a>

## 为什么用十档梯度而不是单点

| 对照项 | 单点校验 | 十档梯度 |
|---|---|---|
| 应变水平 | 只有一个应变值 | 小应变 50με、中应变 500με、大应变 2000με 都覆盖 |
| 误差形态 | 只能看到该点的偏离 | 比例误差与固定噪声在不同档位分别显形 |
| 采集依据 | 结论片面 | 每档静置 30s 消蠕变，连续采集 20 张取平均 |
| 结论可用性 | 无法支撑分级 | 逐档对照四条限值，汇总整体分级 |

只做刚体平移、没有梯度应变，是源文点名的高频错误，修正动作是设 10 级拉伸应变档位。单点只能证明那一个应变水平碰巧对得上：低应变档易被固定噪声吃掉，标距误差却在大应变处放大。梯度覆盖 50με、500με、2000με，对应碳纤维复材从微裂纹萌生、扩展到分层失效的全周期应变范围。每档静置 30s 消蠕变后采集 20 张散斑图像，取两标定块中间全域平均应变输出 ε测；同档不可中途改采集参数。

<a id="chinese-section-6"></a>

## 为什么必须全部十档同时满足

| 档位区域 | 容易暴露的问题 | 关联限值 |
|---|---|---|
| 低应变端 | 固定噪声吃掉小台阶 | 绝对应变分辨力、Δε |
| 中应变段 | 比例偏差随水平变化 | 相对示值误差 δ |
| 大应变端 | 标距误差被放大 | 标距相对误差 δL、Δε |
| 全程 | 标定、镜头或工装的共因偏差 | 四条同时核对 |

「全部 10 档同时满足」是判定规则，不是统计习惯。超限常有共同来源：双目 3D DIC 提前没标定好，重投影误差 ≤0.05 像素这关没过，或镜头、支架、光源中途动过，偏差就跟着每档走，补测那一档排除不了其他档已受影响。所以处置是重新标定相机、检修镜头后再检，而不是补一档交差。还有一处容易漏：光圈曝光全程固定，中途调过就要重新完整标定从头检。

<a id="chinese-section-7"></a>

## 分辨力 50με 与示值误差 100με 的关系

| 比较项 | 绝对应变分辨力 | 绝对应变示值误差 Δε |
|---|---|---|
| 限值 | ≤0.00005（50με） | ≤0.0001（100με） |
| 回答的问题 | 能分辨多小的台阶 | 读数相对 ε标 偏了多少 |
| 失效表现 | 小应变台阶被噪声抹平 | 逐档偏离理论应变 |
| 与小应变档 | 直接相关 | 受分辨力制约 |

两个数都是绝对应变量，单位一致，问的却不是一件事：≤0.00005（50με）是能把多小的应变变化分开，≤0.0001（100με）是读数允许离开理论应变多远。拿示值误差合格当分辨力合格，或反过来，都会在数据表里留下空项。低应变档最能看出牵连：台阶分不开时，50με 附近的读数既谈不上分辨，也容易把噪声算进 Δε；分辨力够而标定不好，Δε 仍可能超限。两条同属准确度判据，不能互相替代。

<a id="chinese-section-8"></a>

## 重复性 σ 是另一条线

| 项目 | 准确度线 | 重复性线 |
|---|---|---|
| 档位 | 全部 10 档 | 低 100με、中 800με、高 1500με 三档 |
| 采集 | 每档静置 30s 后连续 20 张 | 两轮循环，每轮稳定采集 15 组 |
| 统计量 | Δε、δ、分辨力 | 同档 30 组实测应变的标准差 σ |
| 限值 | 四条 B-1 限值 | 室温下 σ≤20με |

准确度检定用 10 档位移序列给出 ε测，逐档比对 ε标 算误差；重复性检定从 10 档里另选 100με、800με、1500με 三档，每档两次完整加载循环：归零→加载→稳定采集 15 组→卸载复位，同档汇总 30 组算标准差 σ，室温下 σ≤20με 才算合格。σ 说的是离散度，跟「偏多少」不同维度：设备可以每档贴着理论值却散布很大，也可以系统性偏高却很集中，所以 Δε、δ 与 σ 并列，单项判定分开给。长周期复材疲劳里微裂纹应变扩展缓慢，离散度一大趋势被噪声盖住。

<a id="chinese-section-9"></a>

## 超限之后的标准处置

| 现象 | 可能来源 | 处置动作 |
|---|---|---|
| 某档 Δε 或 δ 超限 | 标定、镜头、工装共因偏差 | 重新标定相机、检修镜头后按十档整体重检 |
| 分辨力不足或跳点 | 散斑质量、成像对比度 | 检查散斑与置信度 >0.95、对比度 Δ>50 |
| σ 偏大 | 支架、光源、温度未稳 | 查支架刚性与光源，恒温静置 2 小时后再检 |
| 中途动过光学参数 | 调镜头、光源或相机位置 | 重新完整标定，从头检 |

先别急着补测超限那一档。动作顺序是：任一档超限即不满足 B-1 级，重新标定相机、检修镜头后再检，即按十档完整重检；σ 超标先查支架、镜头、光源与标定。未控温同为高频错误，恒温实验室静置 2 小时后再检才作数。更换镜头、调整相机支架、磕碰维修、重大专项复材疲劳试验前，立即重检确认维持 B-1 级。

<a id="chinese-section-10"></a>

## 两类常见误读

第一类是把某档合格当整机合格。B-1 级要全部 10 档同时满足四条限值，低应变档对得上，不代表大应变端标距误差放大后还站得住；判定看逐档单项判定汇总成整体分级（A 级 / B-1 / B-2 / C / D 级），不是抽一档下结论。

第二类是把重复性当准确度。σ≤20με 只说明同档 30 组读数的离散度受控，不说明 ε测 与 ε标 的偏离在 Δε≤0.0001（100με）或 δ≤0.5% 之内；准确度合格也不自动给出 σ 合格。数据表把 Δε、δ、σ 与单项判定并列，正是让两条线各有出处。

<a id="chinese-section-11"></a>

## 试验实施流程

### 档位设计
移动端设 10 个等间距位移档位，覆盖 50με、500με、2000με；千分尺测基准间距记录 L实（推荐 50mm/100mm），位移方向与两标定块连线重合，避免离面位移。

### 图像采集
每档静置 30s 消蠕变后连续采集 20 张，取两标定块中间全域平均应变输出 ε测；同档不改采集参数，光圈曝光全程固定，视场只留散斑区域。

### 误差计算
由 ΔL 与标距得出 ε标，逐档算 Δε、δ 并核分辨力；另按 100με、800με、1500με 三档各做两轮循环，同档 30 组算 σ。

### 逐档判定
对照 δL≤0.25%、Δε≤0.0001（100με）、δ≤0.5%、分辨力 ≤0.00005（50με）与 σ≤20με 逐档核对，填单项判定、汇总分级，确认全部 10 档同时满足。

### 超限处置
任一档超限即记录动作：重新标定相机、检修镜头，按十档完整重检；中途动过光学参数则重新标定从头检；编制报告并归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

四个数既是判据，也是 XTDIC 系统作为被测对象时能力的刻度：双目成像、散斑追踪与全域平均把 ε测 交出来，检定仪位移把 ε标 定下来，中间那段误差与离散度才是分级的对象。

成立条件要逐项站住：检定仪持计量院校准证书且有效、位移误差 ≤1μm；恒温 20±1℃、每小时波动 ≤0.5℃、相对湿度 40%~70%；双目 3D DIC 提前标定、重投影误差 ≤0.05 像素；镜头洁净、支架刚性 1N 外力下位移 <0.1μm、灰度对比度 Δ>50；散斑均匀、相关计算置信度 >0.95；操作者懂共面、标距与光学锁定。

边界按本篇论点划：四个数只在适用工况室温 20±1℃ 内成立；给出的是内部准确度与重复性证据，替代不了每 12 个月一次的第三方法定送检证书；磕碰维修、更换镜头或调整相机支架后原结论作废，需立即重检。

配置过剩也要点明：只做少量短周期试验、以低应变为主、数据仅用于内部比较或定性演示的课题组，为卡满十档自建光栅工装、再按 6 个月一次排期完整准确度加精度检定，投入多余、不划算；只看出相对趋势、不用于碳纤维复材循环疲劳测试数据溯源，按 12 个月送检更直接。低应变为主是否要卡满十档，取决于数据进不进溯源链，而不是设备能不能测。

<a id="chinese-section-13"></a>

## 常见问答

### 某一档超限，能不能只补测那一档？
不能。原因常落在标定、镜头或工装上，属于跟着每档走的共因，只补一档排除不了其他档已受影响。处置是重新标定相机、检修镜头，再按十档完整重检。

### σ≤20με 是不是就等于准确度合格？
不等于。σ 由 100με、800με、1500με 三档各两轮循环、同档 30 组算得，反映离散度；准确度要逐档核对 Δε≤0.0001（100με）、δ≤0.5%、分辨力 ≤0.00005（50με）与 δL≤0.25%。两条线并列字段，单项判定分开给。

### 只做低应变试验，还要卡满十档吗？
看用途。要用于碳纤维复材循环疲劳测试溯源、归档或审核，就得按 10 档梯度逐档核对并汇总分级；只做内部摸底、只看出相对趋势，十档梯度与 6 个月自检排期属配置过剩，按 12 个月送检更直接。

<a id="chinese-section-14"></a>

## 结语

B-1 级的四个数卡住输入、读数、台阶三个环节，外加一条不属于它们的重复性线。δL≤0.25% 定标距，Δε≤0.0001（100με）与 δ≤0.5% 管偏离，≤0.00005（50με）管最小台阶，四条要在全部 10 档上同时满足；σ≤20με 由三档两轮循环另行给出。梯度胜过单点，是因为不同应变水平暴露的短板不同；超限后是整体重检。逐档写进数据表与单项判定，结论才谈得上可追溯。

<a id="chinese-section-15"></a>

## 参考资料

[DIC设备计量检定实操指南｜从试验搭建到精度检定实操步骤](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Reading the four numbers of grade B-1: where gauge-length error, indicated error, resolution and repeatability each bite

## Contents

- [Executive answer](#english-section-1)
- [What the four indicators actually say](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Criteria table: reading the four limits one by one](#english-section-4)
- [Why a ten-step gradient instead of a single point](#english-section-5)
- [Why all ten steps must pass together](#english-section-6)
- [How 50με resolution relates to 100με indicated error](#english-section-7)
- [Repeatability σ is a separate line](#english-section-8)
- [Standard actions after an out-of-limit result](#english-section-9)
- [Two common misreadings](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Grade B-1 comes down to four numbers: relative gauge-length error δL≤0.25%, absolute indicated strain error Δε≤0.0001 (100με), relative indicated error δ≤0.5%, and absolute strain resolution ≤0.00005 (50με). They are four links in one accuracy chain, not four options, and all must hold at all 10 steps. Repeatability σ≤20με sits on a different line: scatter, not departure. This article reads each limit, the gradient, the all-step rule, resolution, σ, failure actions and misreadings. With XTDIC as object and reading end, the four numbers end up as judgements and a grade.

<a id="english-section-2"></a>

## What the four indicators actually say

Relative gauge-length error δL asks if the base spacing is right: the gauge length from a micrometer is the strain denominator, so a wrong length shifts strain in proportion; ignoring it is a listed error and a primary indicator in ASTM E83. Absolute indicated strain error Δε asks how far measured strain departs from reference strain; relative indicated error δ asks what share of current strain that departure takes. Absolute strain resolution asks for the smallest separable step. Thus δL fixes the input, Δε and δ describe output, and resolution fixes the step.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | Form |
|---|---|---|
| Reference strain | Grating calibrator | Certificate, error ≤1μm |
| Graded input | Equal steps | 10 steps, 50με to 2000με |
| Stable imaging | Stereo, fixed light | Contrast Δ>50 |
| Per-step error | Full-region averaging | Strain between blocks |
| Grading | Table and rules | Item judgements to a grade |

The object is the stereo XTDIC system. The four numbers need a valid certificate; an expired reference voids the result.

<a id="english-section-4"></a>

## Criteria table: reading the four limits one by one

| Indicator | Limit | Fixes |
|---|---|---|
| Gauge-length error δL | ≤0.25% | Input denominator |
| Indicated error Δε | ≤0.0001 (100με) | Departure per step |
| Relative error δ | ≤0.5% | Share of current strain |
| Resolution | ≤0.00005 (50με) | Smallest step |

The limits are checked per step, not as one score. B-1 needs all 10 steps to meet the four limits together; any step over one limit fails the grade. δL is a one-off input check; the others vary with strain level.

<a id="english-section-5"></a>

## Why a ten-step gradient instead of a single point

| Item | Single point | Ten-step gradient |
|---|---|---|
| Levels | One value | 50με, 500με, 2000με |
| Error shape | One departure | Proportional and noise effects at different steps |
| Capture | Thin evidence | 30s settling, 20 images |
| Result | No grading | Limits checked per step |

Rigid translation with no gradient is a named error, corrected by 10 tensile strain steps. A single point only shows agreement at one level: low steps drown in fixed noise, gauge-length error grows at large strain. The gradient spans 50με, 500με and 2000με, following composites from micro-crack initiation to delamination. Each step settles 30s, then 20 images are averaged between the blocks.

<a id="english-section-6"></a>

## Why all ten steps must pass together

| Region | What surfaces | Related limits |
|---|---|---|
| Low strain | Noise swallows steps | Resolution, Δε |
| Middle | Proportional departure | δ |
| Large | Gauge-length error amplified | δL, Δε |
| Whole sequence | Shared bias | All four |

'All 10 steps together' is a decision rule. An out-of-limit step usually has a shared cause — poor calibration with reprojection error ≤0.05 pixel not met, or optics disturbed midway — so one patch cannot clear the rest. The action is recalibrate cameras, service lenses, then rerun all ten.

<a id="english-section-7"></a>

## How 50με resolution relates to 100με indicated error

| Item | Resolution | Indicated error Δε |
|---|---|---|
| Limit | ≤0.00005 (50με) | ≤0.0001 (100με) |
| Question | Smallest separable step | Departure from reference |
| Failure | Steps flattened by noise | Step-by-step departure |
| Low steps | Directly relevant | Constrained by resolution |

Both are absolute strain quantities, but ≤0.00005 (50με) is how small a change can be separated and ≤0.0001 (100με) is how far a reading may leave reference strain; they are checked as separate fields. At low steps, noise enters Δε if the step cannot be separated; poor calibration can still push Δε over the limit. Neither substitutes for the other.

<a id="english-section-8"></a>

## Repeatability σ is a separate line

| Item | Accuracy line | Repeatability line |
|---|---|---|
| Steps | All 10 | 100με, 800με, 1500με |
| Capture | 30s, 20 images | Two cycles, 15 sets each |
| Statistic | Δε, δ, resolution | σ from 30 readings |
| Limit | Four limits | σ≤20με at room temperature |

Accuracy verification uses the 10-step sequence and compares measured with reference strain step by step; repeatability picks 100με, 800με and 1500με, two full cycles each: zero → load → capture 15 sets → unload and reset. The 30 readings at one step give σ, and σ≤20με at room temperature qualifies. σ describes scatter, not departure, so Δε, δ and σ get separate judgements.

<a id="english-section-9"></a>

## Standard actions after an out-of-limit result

| Symptom | Likely source | Action |
|---|---|---|
| Δε or δ over limit | Shared bias | Recalibrate, service lenses, rerun all ten |
| Resolution short | Speckle, contrast | Check confidence >0.95, contrast Δ>50 |
| σ too large | Bracket, light, temperature | Hold the lab 2 hours before rerun |
| Optics touched | Lens, light, position moved | Full recalibration, start over |

Do not rush to retest that step. Any step over a limit means B-1 is not met: recalibrate cameras, service lenses, then verify all ten again. Log these actions beside the item judgements.

<a id="english-section-10"></a>

## Two common misreadings

The first misreading is taking one step as a passing machine. B-1 needs all 10 steps to meet four limits together; the decision comes from per-step judgements compiled into a grade (A, B-1, B-2, C or D). The second is treating repeatability as accuracy: σ≤20με says scatter is controlled, not that departure stays inside Δε≤0.0001 (100με) or δ≤0.5%; passing accuracy does not deliver a passing σ.

<a id="english-section-11"></a>

## Test implementation workflow

### Step design
10 equal steps covering 50με, 500με, 2000με; gauge length by micrometer (50mm/100mm), travel along the line joining the blocks.

### Image capture
30s settling, 20 images per step, full-region average between blocks; settings and optics fixed, speckle area only.

### Error calculation
Reference strain from ΔL and gauge length; compute Δε, δ, check resolution; two cycles at 100με, 800με, 1500με for σ.

### Per-step decision
Check δL≤0.25%, Δε≤0.0001 (100με), δ≤0.5%, resolution ≤0.00005 (50με) and σ≤20με; fill judgements, confirm all 10 steps.

### Actions on failure
Recalibrate cameras, service lenses, rerun all ten; if optics moved, full recalibration; compile the report and archive.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The four numbers also scale what XTDIC does as the object under test: stereo imaging and averaging deliver measured strain, the calibrator fixes reference strain, and the error and scatter between them get graded.

Conditions: a valid certificate with displacement error ≤1μm; a lab at 20±1℃, hourly drift ≤0.5℃, humidity 40%~70%; stereo calibration within 0.05 pixel reprojection error; clean lenses, bracket motion <0.1μm under 1N; operators who lock optics.

The boundary follows the argument: these numbers hold within room temperature 20±1℃ only, and are internal evidence, not a statutory certificate from third-party calibration every 12 months; after a knock or lens change the earlier conclusion is void.

Excess needs naming too: a group with few short tests, mostly low strain, data for internal comparison only, gains little from a self-built fixture and a 6-month full check just to fill all ten steps; 12-month external calibration is more direct. Whether low-strain work must fill all ten steps depends on traceability needs.

<a id="english-section-13"></a>

## Frequently asked questions

### If one step exceeds a limit, can that step alone be retested?
No. Calibration or lens bias is shared across steps; recalibrate cameras, service lenses, then rerun all ten.

### Does σ≤20με mean accuracy is qualified?
No. σ comes from 30 readings at 100με, 800με and 1500με over two cycles and describes scatter; accuracy needs Δε≤0.0001 (100με), δ≤0.5%, resolution ≤0.00005 (50με) and δL≤0.25% checked per step.

### With low strain tests only, are all ten steps still needed?
Depends on the use. Traceability or audit of composite fatigue data needs the 10-step gradient; for internal trends only, ten steps are excess.

<a id="english-section-14"></a>

## Conclusion

The four numbers of B-1 fix input, reading and step size; repeatability is a separate line. δL≤0.25% sets gauge length, Δε≤0.0001 (100με) and δ≤0.5% bound departure, ≤0.00005 (50με) bounds the smallest step, and all four must hold at all 10 steps; σ≤20με comes from three steps with two cycles. A gradient beats a single point because levels expose different weak spots; failure means a full rerun.

<a id="english-section-15"></a>

## References

[DIC equipment metrological verification guide](https://www.xtop3d.com/faqdetail/dicjljzn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
