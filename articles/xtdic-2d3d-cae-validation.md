# 仿真要拿什么校：全场三维变形数据如何验证与修正有限元模型

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 云图并排看一眼，不算对标。位移、应变、挠度点、失效位置各看什么，差异怎么反推回边界条件与材料参数，这篇按验证闭环的顺序讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [仿真误差从哪几处来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [位移场与应变场的对标方式](#chinese-section-4)
- [失效点与裂纹位置核对](#chinese-section-5)
- [边界条件与材料参数的校正](#chinese-section-6)
- [验证闭环需要哪些数据](#chinese-section-7)
- [对标前的口径整理](#chinese-section-8)
- [边界：试验与仿真各自的盲区](#chinese-section-9)
- [什么时候不必做全场对标](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把仿真和试验放在一起对，常见的做法是挑几个测点比曲线，曲线对上了，失效位置却还是偏。3D-DIC 的全场三维变形数据，是验证和修正有限元模型直接、完整的实验依据：同一时刻的 U、V、W 位移云图与六分量应变张量铺满整个视场，能看出模型哪里偏硬、哪里偏软、哪里边界给错。对标不是两张云图并排看一眼，而是把坐标系、时间轴、滤波与应变窗统一后，逐项比位移、比应变、比最大挠度点、比塑性铰与裂纹萌生位置，再把差异反推回边界条件与材料参数。

<a id="chinese-section-2"></a>

## 仿真误差从哪几处来

| 误差来源 | 典型表现 | 试验能提供什么 |
|---|---|---|
| 几何与网格 | 圆角、过渡区失真 | 实际变形形态 |
| 边界条件 | 约束过刚或过软 | 夹持区位移 |
| 材料本构 | 硬化、各向异性偏差 | 全场应变分布 |
| 接触与装配 | 界面滑移被简化 | 连接区相对位移 |

仿真误差很少只来自一处。几何简化抹平圆角与过渡区，粗网格让高梯度区的应变失真；边界条件常被设成理想固支，实际夹具却有间隙、有滑移、有局部压陷；硬化规律、各向异性与损伤判据多从标准试样拟合，换到复杂结构未必成立；接触一旦简化成绑定，界面相对运动就整块消失。全场测量能把误差在空间上分开：哪块区域偏、偏在位移还是应变、偏在屈服前还是失效前。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 验证需求 | 配置侧重 | 输出 |
|---|---|---|
| 位移云图对标 | 立体视场覆盖有效段 | U、V、W 全场分布 |
| 应变场对标 | 稳定标定、合适应变窗 | 六分量应变张量 |
| 失效点与裂纹 | 局部加密、较高帧率 | 应变带与萌生位置 |
| 参数反推 | 多工况、多载荷步 | 位移与应变时程 |

验证配置的重点是可对标。视场覆盖模型关心的全部区域，别只罩住试样中间；应变窗与网格尺寸相称，否则试验应变与仿真应变不在同一空间尺度；失效点与裂纹附近提高空间密度，必要时提高帧率抓萌生时刻；同一试件多跑几个载荷步，反推参数靠的是多点约束，不是一条曲线。

<a id="chinese-section-4"></a>

## 位移场与应变场的对标方式

| 对标对象 | 比什么 | 看什么 |
|---|---|---|
| 位移云图 | U、V、W 分布 | 变形形态一致吗 |
| 应变场 | 主应变或等效应变 | 集中区位置与幅值 |
| 最大挠度点 | 位置与数值 | 刚度分布是否合理 |
| 关键点历程 | 位移、应变随时间 | 非线性段是否吻合 |
| 剖面曲线 | 沿路径的分布 | 局部偏差在哪一段 |

位移场对比先看云图形态：整体弯、局部鼓，还是某条路径突然转折。形态对了，再比关键剖面的位移曲线，看偏差集中在哪一段。应变场更敏感，先统一应变定义、应变窗与平滑，看集中区是否落在同一处，再比幅值；最大挠度点单独列出，它反映整体刚度；最后把关键点历程画在一起，弹性段、屈服段、软化段分开看，非线性段是否吻合比峰值是否相等更有信息量。

<a id="chinese-section-5"></a>

## 失效点与裂纹位置核对

| 核对项 | 试验给出 | 仿真给出 |
|---|---|---|
| 失效起点 | 应变集中带核心 | 单元失效或损伤变量 |
| 裂纹萌生 | 表面裂纹出现时刻 | 损伤起始判据 |
| 扩展路径 | 裂纹走向与长度 | 单元删除路径 |
| 塑性铰 | 转角集中位置 | 塑性应变集中区 |

失效点核对最见功力。试验侧给出应变集中带的位置、宽度与演化速度，裂纹萌生时刻从局部应变突变或散斑图跳变里读，走向由应变带延伸方向描出；仿真侧给的是损伤变量达到阈值的单元。分歧常见三类：位置偏，说明应力路径或边界给错；时刻偏早或偏晚，说明损伤参数不对；路径分叉，说明网格方向或各向异性没设对。塑性铰同理，位置对上再谈转角大小。

<a id="chinese-section-6"></a>

## 边界条件与材料参数的校正

| 调整对象 | 调整依据 | 注意事项 |
|---|---|---|
| 约束刚度 | 夹持区附近位移 | 别把间隙当刚度 |
| 摩擦与滑移 | 接触区相对位移 | 区分滑移与变形 |
| 弹性模量 | 弹性段应变幅值 | 用均匀段数据 |
| 硬化参数 | 屈服后应变分布 | 避免只对峰值 |
| 损伤参数 | 裂纹萌生时刻 | 结合失效位置 |

参数校正按敏感度排顺序，不靠反复试算碰运气。先看弹性段，在应变均匀区比模量；再看夹持区附近的位移，判断约束过刚还是过软，间隙与滑移分开处理，不要用提高约束刚度去掩盖没建出来的间隙；屈服以后，用集中区应变分布反推硬化参数，盯整条曲线而不是单个峰值；损伤参数放最后，用萌生时刻和失效位置一起校。每改一个参数，回到同一载荷步复核一遍。

<a id="chinese-section-7"></a>

## 验证闭环需要哪些数据

| 数据项 | 来源 | 用途 |
|---|---|---|
| 全场三维位移 | 立体测量各载荷步 | 形态与刚度对标 |
| 六分量应变 | 同一时刻解算 | 集中区与幅值对标 |
| 载荷与位移时程 | 试验机记录 | 时间对齐与加载核对 |
| 夹持区变形 | 视场边缘数据 | 边界条件反推 |
| 失效时刻与位置 | 图像突变与记录 | 损伤判据校正 |

闭环验证要备齐几样东西：各载荷步的全场三维位移与应变、与图像同步的载荷位移时程、夹持区附近的变形、失效或开裂的时刻与位置，以及完整的试验条件记录。时间对齐到同一时刻，不是同一加载百分比；坐标系统一到模型坐标系，或把模型导到试验坐标系；数据格式要能直接画剖面、提关键点。缺了夹持区数据，边界条件只能猜；缺了失效时刻，损伤参数无从校起。

<a id="chinese-section-8"></a>

## 对标前的口径整理

| 口径项 | 整理做法 | 不对齐的后果 |
|---|---|---|
| 坐标系 | 统一原点、轴向与正方向 | 位移分量对错位 |
| 时间对齐 | 以载荷或触发信号为基准 | 非线性段错开 |
| 应变定义 | 统一工程应变或对数应变 | 大变形下分歧明显 |
| 滤波与平滑 | 两侧同窗长或写明差异 | 峰值高低不一 |
| 应变窗 | 与网格尺度相称 | 局部应变被平均 |

对标前的整理比对标本身更花时间。坐标系统一原点与轴向，正方向写清，拉伸为正还是压缩为正两侧一致；时间以载荷信号或同步触发为基准，不能拿「加载到一半」这种模糊说法；应变定义统一到工程应变或对数应变，大变形阶段两者差得明显；滤波和平滑要么同窗长，要么写明差异；应变窗与仿真网格尺度相称，试验窗远小于网格，等于拿局部峰值去比单元平均值。

<a id="chinese-section-9"></a>

## 边界：试验与仿真各自的盲区

试验和仿真各有看不到的地方。试验这边，光学方法只读表面，内部应力、接触面压力、厚度方向的真实应变拿不到；夹持区被夹具挡住，背面与遮挡处没有数据；散斑质量、标定覆盖和振动也带来不确定度。仿真这边，本构是简化的，损伤判据多来自标准试样，装配间隙、残余应力、摩擦系数只能估；网格与应变窗不匹配时，局部峰值本身就不可信；接触算法在分离、滑移、大变形下容易出数值问题。盲区叠在一起的地方，稳妥的做法是承认不可比，只对双方都看得到的量做定量结论。

<a id="chinese-section-10"></a>

## 什么时候不必做全场对标

全场对标不是每个项目都值得做。模型只估弹性阶段的整体刚度，关心挠度和模态，少量位移计或加速度计测关键点就够；结构是简单杆系或梁，一维模型已与实测吻合，逐点对标看不出新东西；参数已由标准试样独立标定、同类结构也验证过，关键工况抽检即可；预算只够跑一轮试验，就把测点布在失效最可能出现的区域。判断标准归结为一句：全场对标是为了找出模型在哪里错，不打算改模型，或者误差来源已经清楚，多拍一套图只是增加处理量。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确对标目标

写清要校的是刚度、承载力还是失效位置，列出模型里最不确定的参数与区域。

### 2. 统一坐标与时间基准

坐标系、正方向、载荷时程与触发信号在试验前对齐，应变定义与单位写进大纲。

### 3. 采集全场三维数据

各载荷步记录 U、V、W 与六分量应变，夹持区与失效高发区留在视场内。

### 4. 逐项比对定位偏差

先看云图形态，再比剖面、最大挠度点与关键点历程，标出偏差集中区。

### 5. 修正模型回代复核

按敏感度顺序调整边界与材料参数，回到同一载荷步复核，看偏差是否收敛。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

CAE 验证里，XTDIC 三维全场应变测量系统不是给模型发合格证，而是给出一张能指出偏差位置的全场底图。立体模式下两台或多台相机同步采集，输出各载荷步的 U、V、W 位移场与六分量应变张量，夹持区、过渡区与失效高发区都留在视场内，修正模型时能按位置逐块对照。成立条件：表面能做散斑、变形区落在标定过的测量体积内、试验条件记录完整，模型能导出同一时刻、同一坐标系下的结果。边界也要讲清：内部应力、接触面压力与厚度方向真实应变测不到，本构的不确定性也不会因为多一套数据就消失。若项目只需验证整体刚度或模态，少量测点就够，上全场立体测量属于配置过剩，标定与处理时间花得并不划算；模型偏差本就出在三维变形与失效位置上，只拿单点曲线去校，改来改去也找不到病根。

<a id="chinese-section-13"></a>

## 常见问答

### 全场数据这么密，怎么和仿真网格对齐？

不必逐点对齐。先统一坐标与应变窗，把试验场映射到模型表面，再按单元尺度重采样或沿剖面比较，关键是空间尺度一致。

### 位移对上了，应变对不上，先查哪边？

先查应变窗与平滑设置，再查试验的离面或边界影响，最后查模型网格在集中区的密度。

### 只做位移对标不做应变对标行不行？

弹性阶段只关心刚度时可行；进入屈服、损伤阶段，应变分布决定失效位置，不做应变对标就很难判断模型是否可信。

<a id="chinese-section-14"></a>

## 结语

仿真和试验不是谁证明谁，而是互相挑错。全场三维数据把模型在空间上的偏差摊开给人看，模型则把全场数据里看不清的机理补上。口径对齐、盲区说清、该省的全场省掉，验证才不会变成一堆对不上的云图。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 应用局限性与 3D-DIC 的互补性](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# What a simulation needs for calibration: how full-field three-dimensional deformation data validates and corrects finite element models

## Contents

- [Executive answer](#english-section-1)
- [Where simulation error comes from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Comparing displacement and strain fields](#english-section-4)
- [Checking failure sites and cracks](#english-section-5)
- [Correcting boundaries and material parameters](#english-section-6)
- [What a validation loop needs](#english-section-7)
- [Aligning conventions before comparison](#english-section-8)
- [Boundaries: blind spots on both sides](#english-section-9)
- [When full-field comparison is unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Matching a simulation to a test often means comparing a few gauge curves, and the curves agree while the failure site stays wrong. Full-field 3D deformation from 3D-DIC is direct, complete evidence for validating and correcting finite element models: U, V, W maps and a six-component strain tensor show where the model is too stiff, too soft or wrongly constrained. Align frame, time and strain window first, then compare displacement, strain, deflection, plastic hinges and crack onset.

<a id="english-section-2"></a>

## Where simulation error comes from

| Error source | Typical symptom | Test evidence |
|---|---|---|
| Geometry, mesh | Fillets, transitions distorted | Actual shape |
| Boundaries | Constraint too stiff or soft | Motion near grips |
| Material | Hardening, anisotropy off | Full-field strain |

Simulation error rarely has one source. Geometry simplification smooths fillets, coarse mesh blurs gradients, and ideal clamps ignore gaps and slip in real grips. Coupon-fitted hardening and damage laws may not hold for a complex structure. Full-field data separates errors in space: which zone, which quantity, before or after failure.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Validation need | Configuration focus | Output |
|---|---|---|
| Displacement maps | Stereo over gauge section | U, V, W full field |
| Strain | Stable calibration, right window | Six-component tensor |
| Failure, cracks | Denser local points, high rate | Strain bands, onset site |
| Parameter update | Several load steps | Strain history |

Validation setups must be comparable. The field covers every zone the model cares about. Calibration stays stable and the strain window matches the mesh size, or test and simulation strain sit on different spatial scales. Around cracks, higher density and frame rate catch onset.

<a id="english-section-4"></a>

## Comparing displacement and strain fields

| Compared item | What is compared | What to read |
|---|---|---|
| Displacement | U, V, W field | Same shape? |
| Strain | Principal, equivalent strain | Band location, amplitude |
| Maximum deflection | Location, value | Stiffness distribution |
| Key-point history | Motion, strain over time | Nonlinear match |

Start with map shape: global bending, local bulging or a sharp turn along a path; if the shape is wrong, close numbers mean little. Section curves locate deviation. Strain comparison is more sensitive: unify definition, window and smoothing, check whether zones coincide, then compare amplitude. Maximum deflection reflects stiffness; key-point histories show whether the nonlinear segment matches.

<a id="english-section-5"></a>

## Checking failure sites and cracks

| Check item | Test gives | Simulation gives |
|---|---|---|
| Failure onset | Core of strain band | Element failure |
| Crack initiation | Surface crack time | Damage onset criterion |
| Growth path | Direction, length | Element deletion path |
| Plastic hinge | Rotation concentration | Plastic strain concentration |

Failure-site checking is where full-field data earns its keep. The test gives strain band location, width and growth rate; crack onset reads from a strain jump or speckle discontinuity, and the path follows the extending band. The simulation gives elements whose damage variable hits threshold. Wrong location means stress path or boundaries; wrong time means damage parameters; a branching path means mesh direction or anisotropy.

<a id="english-section-6"></a>

## Correcting boundaries and material parameters

| Adjusted item | Evidence used | Caution |
|---|---|---|
| Constraint stiffness | Motion near grips | Do not hide gaps |
| Friction, slip | Relative interface motion | Separate slip from strain |
| Elastic modulus | Strain amplitude, elastic stage | Use uniform zones |
| Damage parameters | Crack onset time | Pair with failure site |

Parameter correction follows sensitivity, not trial and error. Compare modulus in uniform strain zones first, then read motion near grips to judge whether constraints are too stiff or soft, treating gaps and slip separately. After yield, infer hardening from concentration-zone strain, tracking the whole curve. Damage parameters come last, from onset time and failure site together.

<a id="english-section-7"></a>

## What a validation loop needs

| Data item | Source | Use |
|---|---|---|
| 3D displacement | Stereo, every load step | Shape, stiffness comparison |
| Six-component strain | Same instant | Concentration, amplitude |
| Deformation near grips | Field edges | Boundary inference |
| Failure time, location | Image jumps, records | Damage criterion update |

A closed validation loop needs full-field 3D displacement and strain at each load step, load history synchronised with images, grip deformation, failure time and location, and complete test conditions. Align time to the same instant, not the same load percentage. Without grip data, boundary conditions stay guesses; without failure time, damage parameters cannot be calibrated.

<a id="english-section-8"></a>

## Aligning conventions before comparison

| Convention | Alignment practice | If not aligned |
|---|---|---|
| Coordinate frame | Same origin, axes, sign | Swapped components |
| Time alignment | Load or trigger reference | Nonlinear segment offset |
| Strain definition | One engineering or true | Wide gap at large strain |
| Strain window | Matched to mesh size | Local strain averaged |

Alignment takes longer than comparison and is worth it. Fix origin, axes and positive direction, keeping tension positive on both sides. Align time to the load signal or a shared trigger, not a vague half-load phrase. Unify strain definition, since engineering and logarithmic strain separate at large strain. Use one filter and window, and match strain window to mesh size.

<a id="english-section-9"></a>

## Boundaries: blind spots on both sides

Both sides have blind spots. The test reads surfaces only: internal stress, contact pressure and true through-thickness strain stay out of reach; grips hide their zones, backs carry no data, and speckle or calibration quality adds uncertainty. The simulation relies on simplified material models, coupon-fitted damage criteria and estimated gaps and friction. Where blind spots overlap, admit the quantities are not comparable and keep claims to what both sides see.

<a id="english-section-10"></a>

## When full-field comparison is unnecessary

Full-field comparison is not worth every project. If the model only estimates elastic stiffness or modes, a few gauges suffice. If a beam frame matches a one-dimensional model, point-by-point comparison reveals nothing new. If parameters were calibrated on coupons before, spot checks are enough. The comparison exists to find where the model is wrong; without an update plan, more maps add work.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the target

State what is checked: stiffness, capacity or failure site; list uncertain parameters.

### 2. Align frame and time base

Fix frame, positive direction, load history and trigger before testing; record strain definition in the plan.

### 3. Capture full-field 3D data

Record U, V, W and six-component strain each load step; keep grips and failure zones in view.

### 4. Compare item by item

Check map shape, then sections, maximum deflection and histories; mark where deviation concentrates.

### 5. Update and recheck

Adjust boundary and material parameters by sensitivity; recheck the same load step until deviation converges.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In CAE validation, XTDIC does not issue a pass certificate; it provides a full-field base map showing where the model deviates. Stereo mode shoots with two or more cameras in sync and returns U, V, W maps and a six-component strain tensor at each load step, keeping grips and failure zones inside the field for zone-by-zone correction. Conditions: usable speckle, the zone inside the calibrated volume, complete records, and a model exporting the same instant and frame. Boundaries: internal stress, contact pressure and through-thickness strain stay unmeasured; material-model uncertainty does not vanish with more data. For stiffness-only or modal checks, a stereo setup is over-configuration; where deviation sits in 3D deformation and failure sites, point curves never find the cause.

<a id="english-section-13"></a>

## Frequently asked questions

### How should full-field data map onto the simulation mesh?

Not point by point. Unify frame and strain window, map the field to the model surface, then resample by element size.

### Displacement matches but strain does not. Where to look first?

Check strain window and smoothing, then out-of-plane or boundary effects in the test, then mesh density in concentration zones.

### Is displacement-only comparison acceptable?

Fine for elastic stiffness. After yield, strain distribution decides failure sites, so skipping it leaves credibility unproven.

<a id="english-section-14"></a>

## Conclusion

Simulation and test do not prove each other; they find each other's mistakes. Full-field 3D data spreads the model's deviation open, while the model supplies mechanisms the field cannot show. Align conventions, state blind spots and skip work that adds nothing, and validation stays evidence.

<a id="english-section-15"></a>

## References

[Application limits of 2D-DIC and complementarity of 3D-DIC](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
