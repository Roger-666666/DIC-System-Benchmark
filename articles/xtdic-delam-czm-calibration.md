# CTOD 与牵引-分离关系：内聚力模型参数怎么用 DIC 数据标定

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 内聚力模型的参数靠猜、靠仿真反推都站不住，DIC 能补的是位移这一侧：尖端张开位移与张开过程。这篇讲 CTOD 怎么从云图读、牵引-分离关系怎么被数据约束，以及铺层对比怎么用同一套数据完成。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [界面参数为什么难标定](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [CTOD 怎么从云图里读](#chinese-section-4)
- [牵引-分离关系怎么拼出来](#chinese-section-5)
- [铺层顺序对比实验怎么设计](#chinese-section-6)
- [从对比结果到铺层优化](#chinese-section-7)
- [标定的前提与校验](#chinese-section-8)
- [案例能给标定提供什么](#chinese-section-9)
- [边界：模型假设与数据限度](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

内聚力模型（CZM）把界面损伤写成牵引力与分离位移的关系，可参数从哪来一直是个硬骨头：界面刚度、峰值牵引力、分离位移，靠猜或靠仿真反推都站不住。DIC 能补的是实验这一侧：分层尖端张开位移（CTOD）和从应变云图读出的张开过程，两样拼起来就是牵引-分离曲线的依据，用来约束 CZM 参数。同一套云图还能对比不同铺层顺序的试件，看出哪层界面更早出现异常，把结论反馈到铺层优化。前提是视场缩到分层尖端、连续记录、散斑与标定稳定。

<a id="chinese-section-2"></a>

## 界面参数为什么难标定

CZM 参数难标定，一半难在界面本身看不见，一半难在实验数据给不到点上。

| 难点 | 具体表现 | 后果 |
|---|---|---|
| 界面不可见 | 牵引力在层间，传感器贴不进去 | 只能从位移倒推 |
| 数据形状不对 | 传统手段给开口处张开量，不是尖端值 | 曲线起点和形状对不上 |
| 多模式干扰 | 基体开裂与分层同时发生 | 位移里混着别的贡献 |
| 尺寸效应 | 试件约束与真实构件不同 | 标定值不能直接套用 |

界面不可见是第一层难：牵引力作用在层与层之间，只能从张开位移倒推。第二层是数据形状：引伸计给的是开口处张开量，不是分层尖端的局部张开，曲线起点就对不上。第三层是干扰：分层旁边常有基体开裂，位移变化混着别的损伤贡献，不区分就把错数据喂给模型。第四层是外推：小试件标出的参数，用到带约束的构件上要重新确认。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 说明 |
|---|---|---|
| 读到分层尖端 | 两千万像素级相机加微距，视场缩到尖端附近 | 局部张开读得全 |
| 得到 CTOD | 全场位移云图在尖端上下的差值 | 需准确识别尖端 |
| 看张开过程 | 连续采集，与加载或循环对应 | 曲线需要多点 |
| 分离耦合贡献 | 云图形态与线状高应变区对照 | 基体开裂会干扰 |
| 对比铺层 | 不同铺层试件同条件、同视场采集 | 变量只留一个 |

这套配置的要点是盯住尖端。视场缩到几毫米后只能看局部，镜头要沿预设的分层界面瞄。连续采集是为了拿张开过程而不是单点值，疲劳试验里 1 Hz 一类频率已经能给出足够的点。散斑、光照和标定要稳，否则张开位移的差值会被系统误差淹没。

<a id="chinese-section-4"></a>

## CTOD 怎么从云图里读

| 读什么 | 怎么读 | 注意 |
|---|---|---|
| 尖端位置 | 高应变带前沿或梯度最陡处 | 先定位，再取位移 |
| 上下取点 | 尖端两侧沿张开方向取点 | 步长保持一致 |
| 张开量 | 上下表面对应点位移之差 | 减掉刚体位移 |
| 张开过程 | 同一位置在连续帧上的张开量 | 与载荷或循环对齐 |

CTOD 是分层尖端的张开位移，读它分两步：先在云图上定位尖端，通常取高应变带前沿或梯度最陡处；再在尖端上下表面对应点取位移，作差得到张开量。最容易出错的是基准：相机抖动、试件刚体位移都会混进差值，所以要先扣掉平动与转动，再谈张开。连续记录让同一位置的张开量随时间连成一条线，这条线就是标定的输入。

<a id="chinese-section-5"></a>

## 牵引-分离关系怎么拼出来

| 量 | 含义 | 数据从哪来 |
|---|---|---|
| 界面刚度 | 曲线初始段斜率 | 张开初期位移与载荷增量 |
| 峰值牵引力 | 界面强度 | 损伤起始点 |
| 分离位移 | 完全脱开时的张开量 | 曲线终点 |
| 断裂能 | 曲线下面积 | 牵引-分离曲线积分 |

CZM 的牵引-分离曲线有三个特征：初始刚度、峰值牵引力、下降段。DIC 提供的是分离位移一侧的数据，牵引力要靠试验机载荷与界面面积等条件换算，这一步绕不开模型假设。所以标定不是 DIC 直接测出参数，而是用实测的位移-时间曲线去约束参数，让仿真曲线与实测张开过程对上。把这句话说清楚，比宣称能直接标定参数实在。

<a id="chinese-section-6"></a>

## 铺层顺序对比实验怎么设计

| 要素 | 做法 | 判据 |
|---|---|---|
| 变量 | 只改铺层顺序 | 其他条件保持一致 |
| 观测量 | 同条件同视场采集的云图 | 高应变区何时起、多大 |
| 对比层 | 看异常落在哪一层的投影位置 | 哪层界面更早分层 |
| 重复 | 每种铺层不止一次 | 排除偶然 |

铺层对比最怕变量不干净。同一批材料、同一加载条件、同一视场与采集设置，只换铺层顺序，云图才有可比性。读的时候看两件事：异常出现的早晚与面积大小。哪层界面更早出现成片高应变区，哪层的抗分层能力就更弱。这里用的是云图的相对比较，不是绝对值，所以散斑与标定条件一致比绝对精度更要紧。

<a id="chinese-section-7"></a>

## 从对比结果到铺层优化

| 对比发现 | 设计调整方向 | 怎么验证 |
|---|---|---|
| 某界面总是先分层 | 调整相邻铺层顺序或角度 | 换顺序重做对比 |
| 异常面积增长快 | 加强该界面附近的铺层设计 | 跟踪高应变带前沿 |
| 多模式同时活跃 | 结合基体开裂位置调铺层 | 看线状区与片状区先后 |

对比结果要变成设计动作才有意义。流程可以反复用：改铺层顺序，做对比试验，看异常起得早晚与面积变化，再改下一轮。DIC 云图在这里扮演筛子，把明显更差的顺序筛掉，把候选留下做更完整的验证。铺层优化不靠一次试验定论，靠几轮对比后趋势收敛。

<a id="chinese-section-8"></a>

## 标定的前提与校验

| 前提 | 要求 | 不满足会怎样 |
|---|---|---|
| 尖端可辨 | 云图能稳定定位尖端 | CTOD 取点漂移 |
| 位移可信 | 刚体位移已扣除 | 张开量混入整体运动 |
| 模式清楚 | 基体开裂与分层可分开 | 位移归属错误 |
| 加载同步 | 位移与载荷、循环对齐 | 曲线错位 |
| 校验 | 与独立数据或仿真对照 | 可靠性无从判断 |

标定出来的参数，最后要拿什么验？两条路：回到云图，看用参数跑出的仿真云图与实测云图形态是否一致；或者与独立测得的界面量级对照。校验不过，先查散斑、标定与尖端取点，别急着调参数。

<a id="chinese-section-9"></a>

## 案例能给标定提供什么

| 案例观察 | 数值或做法 | 对 CZM 的意义 |
|---|---|---|
| 试件 | 玻璃纤维/环氧树脂层合板 | 界面清晰，便于验证 |
| 初始缺陷 | 层间预埋聚四氟乙烯薄膜 | 人为指定分层位置 |
| 采集 | 3D-DIC，1 Hz | 张开过程可连续记录 |
| 前兆 | 直径约 5 mm 的应变集中岛 | 分层上方出现位移异常 |
| 临界 | 表面应变突然下降 | 界面失效的终点信号 |

风电叶片制造商那组试验，给标定提供的不是现成参数，而是可用的观测链：层间预埋聚四氟乙烯薄膜让分层位置已知，1 Hz 连续记录让岛的扩大与移动留下过程，临界时应变骤降标出终点，研究者据此建立了扩展速率与循环次数的关系。同样的记录换一种用法，就能为 CTOD 与牵引-分离关系的标定提供实验侧数据；案例本身没有直接给出参数，这一点要说清楚。

<a id="chinese-section-10"></a>

## 边界：模型假设与数据限度

边界有两层。数据这层：DIC 给位移和应变，不给牵引力；牵引力要结合载荷与模型换算，标定值带着模型假设。几何这层：单面测量读不到分层深度和界面层号，张开大小受铺层厚度与约束影响，小试件的参数不能直接搬到大构件。还有模式这层：基体开裂与分层同时活跃时，位移里的贡献难拆开，标定结果会偏。把这几层说清楚，用参数的人才知道能信到什么程度；标定报告里也该写明试件、铺层与加载条件，方便别人复核。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 指定界面与尖端区域

在试件上确定要标定的界面，按分层预计起裂点定视场，让尖端落在云图中心附近。

### 2. 制斑与标定

表面做均匀散斑，完成标定，固定试件与相机，记录静态基线。

### 3. 同步采集位移与载荷

连续采集图像，同时记录载荷与循环数，时间戳逐一对齐。

### 4. 读 CTOD

定位尖端，取上下表面对应点位移作差，扣掉刚体位移，连成张开过程曲线。

### 5. 拟合并校验

用张开过程约束 CZM 参数，把仿真云图与实测云图比对，不合格回到前几步查。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类标定工作里的定位，是提供界面位移的实验侧数据：全场云图定位分层尖端，上下表面位移差给出 CTOD，连续采集把张开过程连成曲线，并排对比还能看出不同铺层顺序下哪层界面更早出现异常。成立条件有三条：尖端在视场内清晰可辨，散斑与标定在加载全程稳定，位移已扣除刚体运动。

边界也要讲明：牵引力不是 DIC 测出来的，标定结果是位移数据与模型共同约束出来的；厚度方向的信息单面读不到。若试验只是比一比几种铺层谁更抗分层，加载后用常规无损检测扫一遍终态可能已经够用，上全场高分辨配置属于配置过剩；若只关心最终承载力，不做连续记录也没必要。

<a id="chinese-section-13"></a>

## 常见问答

### 内聚力模型的参数，真能靠 DIC 直接测出来吗？

不能直接测。DIC 给的是位移一侧：CTOD 与张开过程；牵引力要结合载荷换算，参数是位移数据与模型共同约束出来的结果。

### CTOD 取点时最容易错在哪？

一端在尖端定位：定位偏一点，上下取点就错位；另一端在基准：不扣刚体位移，相机抖动与试件平动会混进张开量。

### 铺层对比为什么要求同视场同条件？

对比看的是云图的相对差异，铺层之外再变一个条件，就说不清差异来自铺层还是来自视场与标定。条件一致，比较才立得住。

<a id="chinese-section-14"></a>

## 结语

用 DIC 标定 CZM，价值不在测出参数四个字，而在把界面的张开过程变成可核对的数据。尖端位置、上下表面位移差、扣掉刚体运动后的张开曲线，是模型缺的实验侧输入。参数最终要靠仿真云图与实测云图互相对照才算立住，标定与校验是一对，缺一不可。清楚 DIC 给位移不给牵引力，边界就守住了。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# CTOD and traction-separation: calibrating cohesive zone parameters with DIC data

## Contents

- [Executive answer](#english-section-1)
- [Why interface parameters are hard to calibrate](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Reading CTOD from contours](#english-section-4)
- [Building the traction-separation relation](#english-section-5)
- [Designing the layup comparison test](#english-section-6)
- [From comparison to layup optimisation](#english-section-7)
- [Premises and checks for calibration](#english-section-8)
- [What the case offers calibration](#english-section-9)
- [Boundaries: model assumptions and data limits](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A cohesive zone model writes interface damage as traction against separation, yet its parameters are hard to get: interface stiffness, peak traction and separation displacement cannot be guessed or back-calculated from simulation alone. DIC supplies the experimental side, the delamination tip opening displacement CTOD and the opening history read from strain contours, which together underpin a traction-separation curve for calibration. The same contours compare layup sequences and show which interface delaminates first.

<a id="english-section-2"></a>

## Why interface parameters are hard to calibrate

Calibration is hard partly because the interface is invisible and partly because experimental data rarely lands where the model needs it.

| Difficulty | Manifestation | Consequence |
|---|---|---|
| Interface invisible | Traction acts between plies | Infer from displacement |
| Wrong data shape | Extensometers give mouth opening | Curve start mismatches |
| Mixed modes | Matrix cracking occurs alongside | Contributions mix |
| Size effect | Constraints differ from structures | Values do not transfer |

Traction acts between plies, so sensors cannot reach it; only opening displacement is available. Extensometers measure mouth opening, not local tip opening, so the curve starts wrong. Nearby matrix cracks contaminate the field. Values from small specimens need rechecking on constrained structures.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Note |
|---|---|---|
| Locate the tip | Twenty-megapixel-class camera, macro lens, field around tip | Local opening captured |
| Obtain CTOD | Displacement difference across tip | Accurate tip detection |
| Opening history | Continuous capture with load or cycles | Curves need many points |
| Separate coupling | Contour shape against linear zones | Matrix cracking interferes |
| Compare layups | Same load and field across specimens | One variable only |

Hold the tip in view. A few-millimetre field sees a local region, so aim along the intended interface. Continuous capture gives an opening history, not one value; at 1 Hz fatigue work supplies enough points. Stable speckle and calibration keep the difference above system error.

<a id="english-section-4"></a>

## Reading CTOD from contours

| Read | How | Note |
|---|---|---|
| Tip position | Band front or steepest gradient | Locate before sampling |
| Paired points | Along opening direction both sides | Keep spacing equal |
| Opening | Displacement difference of pairs | Remove rigid motion |
| Opening history | Same position over frames | Align with load or cycles |

CTOD is the opening displacement at the delamination tip. Locate the tip at the band front or steepest gradient, sample paired points above and below, and subtract rigid-body translation and rotation. Continuous records turn the difference into a curve for calibration.

<a id="english-section-5"></a>

## Building the traction-separation relation

| Quantity | Meaning | Data source |
|---|---|---|
| Interface stiffness | Initial slope | Early opening against load |
| Peak traction | Interface strength | Damage onset |
| Separation | Opening at full decohesion | Curve end |
| Fracture energy | Area under curve | Integral of traction-separation |

A cohesive curve has initial stiffness, peak traction and a softening branch. DIC supplies the separation side; traction is converted through machine load and interface area, bringing model assumptions. Calibration constrains parameters with measured opening history until simulation matches the test.

<a id="english-section-6"></a>

## Designing the layup comparison test

| Element | Practice | Criterion |
|---|---|---|
| Variable | Change stacking sequence only | Hold all else fixed |
| Observation | Contours at same field and settings | When and how large |
| Interface | Which ply projection shows it | Which interface delaminates earlier |
| Repetition | Repeat each sequence | Rule out chance |

Layup comparison fails when variables are dirty. Same batch, load, field and capture settings, only stacking changed, and contours become comparable. Read when the anomaly appears and how large it grows. Relative comparison matters more than absolute accuracy, so consistent speckle and calibration count.

<a id="english-section-7"></a>

## From comparison to layup optimisation

| Finding | Design action | How to verify |
|---|---|---|
| One interface always delaminates first | Adjust adjacent sequence or angle | Rerun comparison |
| Anomaly area grows quickly | Reinforce layup near that interface | Track band front |
| Several modes active together | Adjust layup near matrix cracks | Watch order of zones |

Findings become useful when they turn into design actions. Change sequence, run the comparison, read how early and large the anomaly is, change again. DIC acts as a sieve, dropping clearly worse sequences and keeping candidates.

<a id="english-section-8"></a>

## Premises and checks for calibration

| Premise | Requirement | If missed |
|---|---|---|
| Tip visible | Stable tip location | CTOD sampling drifts |
| Displacement sound | Rigid motion removed | Opening mixed with motion |
| Modes separated | Matrix cracking separated | Wrong attribution |
| Synchronised | Aligned with load | Curve offset |
| Check | Compared with independent data | Reliability unknown |

Parameters need a check: run simulation with them and compare contour shape against measurement, or magnitudes with independent interface data. If it fails, inspect speckle, calibration and tip sampling before tuning.

<a id="english-section-9"></a>

## What the case offers calibration

| Case observation | Value or practice | Meaning for CZM |
|---|---|---|
| Specimen | Glass fibre/epoxy laminate | Clear interface for checking |
| Initial defect | PTFE film between plies | Known delamination location |
| Capture | 3D-DIC at 1 Hz | Opening history recorded |
| Precursor | Island about 5 mm across | Displacement anomaly above |
| Critical | Strain drops suddenly | End signal of interface failure |

The wind blade manufacturer's test offers an observation chain, not ready parameters: the film fixes where delamination starts, 1 Hz records how the island expands and moves, and the drop marks the end. The study built growth rate against cycles; read differently, the same records supply the experimental side for CTOD calibration.

<a id="english-section-10"></a>

## Boundaries: model assumptions and data limits

DIC measures displacement and strain, not traction; traction comes through load and model conversion, so calibrated values carry assumptions. One side gives no depth or interface number, and opening depends on ply thickness and constraints, so small-specimen values do not transfer to structures directly. When matrix cracking and delamination are both active, contributions are hard to split.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Name interface and tip region

Fix the interface to calibrate, set the field around the initiation point, tip near centre.

### 2. Prepare speckle and calibrate

Apply uniform speckle, calibrate, fix specimen and cameras, record a baseline.

### 3. Capture displacement with load

Capture continuously while logging load and cycles, aligning timestamps.

### 4. Read CTOD

Locate the tip, difference paired points, remove rigid motion, build the opening history.

### 5. Fit and check

Constrain parameters with the opening history, compare simulated and measured contours, recheck if it fails.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC supplies the experimental side of interface displacement: contours locate the delamination tip, the difference across the tip gives CTOD, continuous capture turns opening into a history, and side-by-side comparison shows which interface in a layup reacts first. Conditions: the tip stays clear in the field, speckle and calibration hold through loading, and rigid-body motion is removed.

Limits: traction is not measured by DIC, and calibration is constrained jointly by displacement data and model assumptions; thickness information is unavailable from one side. If a test only compares which layup resists delamination better, routine non-destructive testing after loading may suffice and a full-field high-resolution setup is overkill; for final load alone, continuous recording is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Can cohesive parameters be measured directly by DIC?

No. DIC gives the displacement side, CTOD and opening history; traction needs load conversion, so parameters are constrained jointly by data and model.

### Where do CTOD sampling errors come from?

From tip location first, since a small offset mispairs points, and from the reference, since camera shake and specimen translation enter the difference.

### Why must layup comparison share field and settings?

The comparison reads relative contour differences. Change another condition beyond stacking and the difference could come from field or calibration.

<a id="english-section-14"></a>

## Conclusion

DIC adds value to cohesive calibration not by measuring parameters but by turning interface opening into checkable data: tip location, paired displacement difference, and an opening curve after removing rigid motion. Parameters stand only when simulated contours match measured ones. Calibration and checking are one pair.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
