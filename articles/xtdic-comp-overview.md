# 复合材料测试为什么换掉应变片和引伸计：一笔损伤局部化的测量账

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 复材的麻烦不在测不到，而在测不全：平均应变抹平峰值，单点贴片又可能伤到表层纤维。这篇把引伸计、应变片与 DIC 的账算清楚，也说明什么时候该换、什么时候不必换。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [复材的三处结构难题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [引伸计的强项与盲区](#chinese-section-4)
- [应变片在复材上的三笔账](#chinese-section-5)
- [DIC 的四个动作](#chinese-section-6)
- [哪些复材试验适合交给 DIC](#chinese-section-7)
- [选型建议怎么落到试验](#chinese-section-8)
- [边界：DIC 也有看不见的地方](#chinese-section-9)
- [一套试验里的分工](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

复合材料测试的难处集中在两句话：变形不均匀、损伤局部化。层合结构、纤维与基体界面、各向异性叠在一起，试样表面各处的应变本来就不一样。引伸计给的是标距段平均应变，裂纹、分层、纤维断裂处的峰值会被平均掉，早期微小损伤很难识别；应变片只能盯住一个点，想看全域就得贴大量片，粘贴工艺还可能伤到复材表层纤维。DIC 三维全场应变测量系统的做法是非接触拍摄表面散斑，解算整个表面的三维位移场与应变场，用应变云图把损伤从局部萌生、扩展到整体失效的路径摆出来，也能用虚拟引伸计输出标距段平均应变，对上标准拉伸的口径。孔边、缺口、高温与动态冲击这些工况也接得住。但它不是所有复材试验的必选项：只拿宏观拉伸模量等基础数据时，引伸计或虚拟标距更省；固定点位长期监测，应变片仍然顺手。选型从来不是站队，先分清要平均值、单点还是全场分布，再谈设备。

<a id="chinese-section-2"></a>

## 复材的三处结构难题

| 结构特征 | 对测量的影响 | 传统手段的难处 |
|---|---|---|
| 层合结构 | 铺层之间刚度与应力不同 | 平均应变掩盖层间差异 |
| 纤维与基体界面 | 损伤容易从界面起头 | 单点难落在起裂位置 |
| 各向异性 | 不同方向力学响应不同 | 一条标距线代表不了表面 |

复材不是均质金属，测点位置、加载方向和铺层顺序都会改变读数，缺陷又偏偏爱在局部冒头。常见的复材拉伸、弯曲、冲击、高低温耦合试验，如果只拿到单点或平均应变，就很难还原真实力学行为。这不是设备坏，而是测量方式与材料特性不匹配。所以复材试验的测量方案，往往要先看局部，再谈整体。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置思路 | 得到的数据 |
|---|---|---|
| 常规拉伸模量 | 单视场、虚拟标距 | 标距段平均应变 |
| 损伤演化分析 | 全场散斑、连续采集 | 应变云图与损伤路径 |
| 孔边与缺口 | 局部视场、高空间分辨率 | 应力集中区峰值应变 |
| 高温与动态冲击 | 高温模块、高速采集 | 极端工况下全场应变 |

配置跟着要回答的问题走。关心模量与强度，虚拟标距加标准加载就够；关心损伤从哪里开始，就要让视场盖住可能起裂的区域，并让空间分辨率能分辨局部应变梯度；高温或冲击工况再补相应模块，模块按工况增配，不做无效堆叠。

<a id="chinese-section-4"></a>

## 引伸计的强项与盲区

| 维度 | 表现 |
|---|---|
| 标准口径 | 标准方法常用，计量溯源清晰 |
| 输出内容 | 两测点相对位移与标距段平均应变 |
| 盲区 | 局部峰值被平均，早期微小损伤不易识别 |
| 接触风险 | 夹持对薄型、软质、脆性复材有损伤风险 |
| 适用场合 | 常规拉伸、模量、屈服等标准化测试 |

引伸计在标准试验里的位置没有被动摇，数据稳定、操作直接，谈复材替代不能把它一棍子打死。问题出在拿它做损伤分析：标距内的平均曲线很平滑，裂纹和分层留下的局部高应变却看不见，等平均曲线出现明显变化，损伤往往已经扩展了一段。夹持位置和预紧力也会改变薄试样的局部受力，平均曲线代表不了裂纹附近的真实状态。

<a id="chinese-section-5"></a>

## 应变片在复材上的三笔账

| 账目 | 具体表现 |
|---|---|
| 覆盖账 | 单点测量，看全域要贴大量片，效率低 |
| 工艺账 | 粘贴要求高，片位与方向直接影响精度 |
| 表层账 | 粘贴可能损伤复材表层纤维，引入误差 |
| 长处 | 小巧灵活，适合狭小空间与长期定点监测 |

应变片的长处是灵活，复杂结构表面、狭小位置、需要多点同步的长期监测，它都能上。可复材试样本身怕工艺损伤，表层纤维一旦被粘贴工序伤到，测到的变形就不再是原来的结构响应。片贴得越多，这种风险叠加得越明显，也越难判断哪一处读数先失真。

<a id="chinese-section-6"></a>

## DIC 的四个动作

| 动作 | 说明 |
|---|---|
| 非接触 | 不粘贴、不夹持，保护复材表层 |
| 全场采集 | 高清相机捕捉散斑，解算表面位移与应变场 |
| 云图追踪 | 把萌生、扩展、失效的路径画出来 |
| 虚拟引伸计 | 按标距提取平均应变，对标标准口径 |

非接触这一点对复材尤其重要，薄型复材、柔性复材、高端航空复材都经不起反复粘贴与夹持。全场数据则把「点」换成「面」，损伤不再靠事后猜位置。需要输出标准平均应变时，虚拟引伸计在同一个全场数据里按标距取值，不必再换一套设备。散斑质量和视场覆盖决定这套数据能不能信，非接触只是第一步。

<a id="chinese-section-7"></a>

## 哪些复材试验适合交给 DIC

| 试验目标 | 更合适的选择 | 理由 |
|---|---|---|
| 损伤演化 | DIC 全场 | 看局部萌生与扩展路径 |
| 孔边缺口 | DIC 局部视场 | 定位应力集中区峰值 |
| 高温拉伸 | DIC 配高温模块 | 非接触，减少夹持干扰 |
| 动态冲击 | DIC 配高速采集 | 瞬态过程全场记录 |
| 宏观模量 | 引伸计或虚拟标距 | 只需要平均应变 |
| 长期定点 | 应变片 | 单点长期监测已经够用 |

把这张表看顺了，选型就不容易拧巴：要分布、要峰值、要全过程，交给 DIC；要标距平均、要单点长期，交给传统设备。真正容易出错的是把损伤分析塞给引伸计，或者只测一个模量却配齐全套全场系统。

<a id="chinese-section-8"></a>

## 选型建议怎么落到试验

| 先问的问题 | 答案 | 建议路线 |
|---|---|---|
| 要平均值还是分布 | 平均应变 | 引伸计或虚拟标距 |
| 测一处还是整个表面 | 整个表面 | DIC 全场 |
| 试样怕不怕夹持粘贴 | 怕损伤 | 优先非接触 |
| 是否高温或动态 | 是 | 加对应模块 |
| 是否长期跟踪 | 长期定点 | 应变片监测 |

选型不是挑一台通用设备，而是按试验目标排组合。复材常规拉伸可以引伸计与虚拟标距并行核对；损伤研究以 DIC 为主；有高温或冲击时提前确认模块、视场与散斑方案能不能跟上。试验前把这些写进方案，比做完再补说明省事。同一批试验尽量固定视场与标距，跨批比较才有意义。

<a id="chinese-section-9"></a>

## 边界：DIC 也有看不见的地方

| 边界 | 说明 | 应对办法 |
|---|---|---|
| 只看表面 | 内部损伤只能从表面应变推断 | 配合内部检测手段交叉判断 |
| 散斑状态 | 高温或大变形下散斑可能失效 | 先评估散斑稳定性 |
| 视场与分辨率 | 视场越大，空间分辨率越低 | 关注区局部加密 |
| 曲面遮挡 | 复杂曲面存在局部遮挡 | 调整视角或分区测量 |

DIC 读的是表面信息，分层、界面开裂这些内部变化要靠表面应变场反推，遇到关键判据时最好与内部检测互相印证。散斑制作、光照均匀性、标定质量都会进入结果；高温下散斑能不能稳住、大变形下追踪会不会丢点，需要在试验前做小样确认。视场与分辨率的取舍要在试验前定，靠后期放大图像补不出细节。

<a id="chinese-section-10"></a>

## 一套试验里的分工

复材拉伸试验里，虚拟引伸计负责标准口径的平均应变，全场云图负责损伤定位，孔边与缺口区域单独加密视场，高温或冲击工况再挂对应模块。报告里写清测量方式与标距，避免把平均值和全场峰值混着解读。引伸计如果你还想保留，也可以同时挂上，与虚拟标距互为对照，数据定义不同就分开写。分工写清楚，读数才不会互相打架。

<a id="chinese-section-11"></a>

## 试验实施流程

### 明确试验目标与判据

先确定要平均应变还是全场分布，要模量、峰值还是损伤位置。

### 制样与散斑制作

清理复材表面，制作对比度足够、颗粒随机、尺寸合适的散斑图案。

### 布置相机与完成标定

按试样尺寸确定视场，完成标定并检查重建结果是否稳定。

### 设置虚拟标距与加载

按标准要求划虚拟标距，确认帧率、曝光与光照均匀，再开始加载。

### 解算全场数据并复核

检查位移场、应变云图与峰值位置，剔除异常点后给出结论。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把复材测试从单点、平均读数推进到全场分布：非接触采集表面散斑，输出位移场与应变场云图，可追踪损伤萌生与扩展，也能用虚拟引伸计按标距输出平均应变，孔边、缺口、高温与动态冲击都有对应配置。成立条件很明确：试样表面能制作散斑，视场盖住关注区，完成标定，高温或高速工况配好相应模块。边界也要说清：它读的是表面，内部损伤要靠表面应变推断；视场放大后空间分辨率会下降，关注区需要局部加密。若试验只求宏观拉伸模量等基础标准数据，引伸计或虚拟标距已经够用，再配整套全场系统就是配置过剩；固定点位的长期监测交给应变片更划算。设备价值不在参数表堆得多满，而在能不能回答损伤在哪里、从哪开始。

<a id="chinese-section-13"></a>

## 常见问答

### 复材试验一定要上 DIC 吗？

不一定要。只测宏观模量、强度等标准数据，引伸计或虚拟标距足够；做损伤演化、孔边缺口、高温或动态冲击分析时，全场数据才显出价值。

### 虚拟引伸计能替代接触式引伸计吗？

能输出标距段平均应变，口径上能对上标准测试；但前提是全场数据与标距设置正确。涉及计量溯源或标准方法强制要求时，仍按标准执行。

### 应变片贴多了会伤复材吗？

有可能。粘贴工艺可能伤到表层纤维，片贴得越多风险越叠加；定点长期监测可以继续用应变片，全域损伤分析更适合非接触方式。

<a id="chinese-section-14"></a>

## 结语

复材测试换设备，换的不是新鲜感，而是测量方式与材料特性的匹配度。引伸计守住标准平均应变，应变片守住定点长期监测，DIC 补上全场分布与损伤路径。先把要回答的问题写清楚，再决定哪套上场，配置就不会过剩，数据也不容易误读。账算清楚，配置和结论才不会互相拖累。

<a id="chinese-section-15"></a>

## 参考资料

[2026复合材料测试新方案：为何DIC三维应变系统逐步替代应变片、引伸计？](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Why composite testing is moving away from strain gauges and extensometers: the measurement case for localized damage

## Contents

- [Executive answer](#english-section-1)
- [Three structural difficulties in composites](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Extensometer: standard strength and blind spots](#english-section-4)
- [Three costs of strain gauges on composites](#english-section-5)
- [Four actions of DIC](#english-section-6)
- [Which composite tests suit DIC](#english-section-7)
- [How selection advice lands in a test](#english-section-8)
- [Boundaries: what DIC cannot see](#english-section-9)
- [Division of work in one test](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Composite testing faces uneven deformation and localized damage. Laminates, fibre-matrix interfaces and anisotropy make surface strain vary across a coupon. An extensometer reports gauge-length average strain, averaging away peaks at cracks, delamination and fibre fracture, so early damage is missed. A strain gauge watches one point; covering a surface takes many, and bonding may harm surface fibres. DIC images speckle without contact, solves surface displacement and strain fields, and traces damage on contour maps. A virtual extensometer returns gauge-length average strain for standard tests; notch, heat and impact cases have matching setups. Yet not every test needs DIC: basic modulus work suits an extensometer or virtual gauge, and fixed-point monitoring still suits strain gauges.

<a id="english-section-2"></a>

## Three structural difficulties in composites

| Feature | Effect on measurement | Difficulty for traditional tools |
|---|---|---|
| Laminate structure | Stiffness differs by ply | Average strain hides differences |
| Fibre-matrix interface | Damage starts at interfaces | One point rarely lands there |
| Anisotropy | Response varies with direction | One gauge covers one line |

A composite is not a homogeneous metal. Sensor position, loading direction and ply sequence change readings; defects appear locally. Tension, bending, impact and thermal tests returning only point or average strain struggle to recover real behaviour; the method does not fit the material.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Setup | Output |
|---|---|---|
| Tensile modulus | Single field, virtual gauge | Average strain over gauge |
| Damage evolution | Full-field speckle, continuous capture | Strain contour, damage path |
| Hole edge and notch | Local field, high resolution | Peak strain at concentration |
| High temperature and impact | Thermal module, high-speed capture | Full-field strain under extremes |

Configuration follows the question. Modulus and strength need only a virtual gauge and standard loading. Damage onset needs a field covering the initiation zone and resolving local gradients. High temperature or impact adds the matching module; avoid stacking everything at the start.

<a id="english-section-4"></a>

## Extensometer: standard strength and blind spots

| Aspect | Performance |
|---|---|
| Standard practice | Common in standards, traceable |
| Output | Relative displacement, average strain |
| Blind spot | Peaks averaged out, early damage missed |
| Contact risk | Clamping may damage thin or brittle parts |
| Typical use | Routine tension, modulus and yield tests |

The extensometer keeps its place in standard tests: stable data, simple operation, clear traceability. Trouble starts in damage analysis. The average curve stays smooth while local peaks stay invisible, and by the time it shifts, damage has grown.

<a id="english-section-5"></a>

## Three costs of strain gauges on composites

| Cost | Concrete effect |
|---|---|
| Coverage | One point per gauge; many for a surface |
| Workmanship | Bonding quality, orientation affect accuracy |
| Surface | Bonding may harm surface fibres |
| Strength | Small, flexible, suits tight spaces |

Strain gauges stay flexible: complex surfaces, tight locations and multi-point monitoring suit them. Yet composites are sensitive to processing damage; once surface fibres are harmed, readings no longer reflect the structure, and risk grows with every gauge.

<a id="english-section-6"></a>

## Four actions of DIC

| Action | Explanation |
|---|---|
| Non-contact | No bonding or clamping; surface intact |
| Full-field capture | Cameras track speckle, solve fields |
| Contour tracking | Maps onset, growth, failure paths |
| Virtual extensometer | Average strain over a set gauge |

Non-contact matters for composites: thin, flexible and aerospace-grade materials tolerate little bonding or clamping. Full-field data replaces points with a surface, so damage location is not guessed. When standard average strain is needed, a virtual extensometer reads it from the same data set.

<a id="english-section-7"></a>

## Which composite tests suit DIC

| Test goal | Better choice | Reason |
|---|---|---|
| Damage evolution | Full-field DIC | Shows onset and growth path |
| Hole and notch | DIC, local field | Locates concentration peak |
| High-temperature tension | DIC with thermal module | Non-contact, less clamping |
| Dynamic impact | DIC with high-speed capture | Records the transient surface |
| Basic modulus | Extensometer or virtual gauge | Only average strain needed |
| Long-term point | Strain gauge | Single-point monitoring suffices |

Read the table: distribution, peaks and full history go to DIC; gauge average and long-term points stay traditional. Common mistakes: handing damage analysis to an extensometer, or buying full-field hardware to measure one modulus.

<a id="english-section-8"></a>

## How selection advice lands in a test

| Question first | Answer | Suggested route |
|---|---|---|
| Average or distribution | Average strain | Extensometer or virtual gauge |
| One spot or whole surface | Whole surface | Full-field DIC |
| Sensitive to bonding or clamping | Yes | Prefer non-contact |
| High temperature or dynamic | Yes | Add matching module |
| Long-term tracking | Fixed point | Strain gauge monitoring |

Selection is not one universal machine; it arranges a combination around the goal. Routine tension pairs an extensometer with a virtual gauge for cross-checking; damage studies centre on DIC. Heat or impact needs module, field and speckle checked early. Put this in the plan, not after.

<a id="english-section-9"></a>

## Boundaries: what DIC cannot see

| Boundary | Explanation | Response |
|---|---|---|
| Surface only | Internal damage inferred from strain | Cross-check internally |
| Speckle condition | Speckle may fail under heat or strain | Validate on a coupon first |
| Field and resolution | Wider field lowers resolution | Refine the critical zone |
| Curved occlusion | Complex surfaces block views | Adjust angles or measure in zones |

DIC reads surface information; delamination and interface cracks are inferred from the strain field, so key judgments need internal inspection. Speckle preparation, even lighting and calibration all enter the result. Whether speckle survives heat or large strain needs a small-sample check.

<a id="english-section-10"></a>

## Division of work in one test

In a composite tensile test, the virtual extensometer reports average strain while contour maps locate damage. Hole and notch zones get a refined field; high temperature or impact adds the matching module. The report states method and gauge length so averages and peaks are never mixed. A retained extensometer runs alongside, labelled separately.

<a id="english-section-11"></a>

## Test implementation workflow

### Define the test goal and criterion

Decide between average strain and full-field distribution, and which quantity decides.

### Prepare the specimen and speckle

Clean the composite surface; apply speckle with contrast, random grains and suitable size.

### Position cameras and calibrate

Set the field to specimen size, calibrate, and check reconstruction stability.

### Set the virtual gauge and load

Mark the virtual gauge, confirm frame rate, exposure and even lighting, then load.

### Solve full-field data and review

Inspect displacement, strain contours and peak locations; remove outliers before conclusions.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC moves composite testing from points and averages to full-field distribution. It captures surface speckle without contact, outputs displacement and strain contours, traces damage onset and growth, and provides virtual gauge-length average strain for hole edges, notches, heat and impact. Conditions: speckle applies, the field covers the zone, calibration is complete, and thermal or high-speed modules are fitted. Boundaries: it reads the surface only, so internal damage is inferred; wider fields lower resolution and need refinement. If only basic modulus data is needed, an extensometer or virtual gauge is enough and full-field hardware is over-configuration; fixed-point monitoring suits strain gauges.

<a id="english-section-13"></a>

## Frequently asked questions

### Does every composite test need DIC?

No. Modulus and strength only need an extensometer or virtual gauge. For damage evolution, notch peaks, heat or impact, full-field data earns its place.

### Can a virtual extensometer replace a contact extensometer?

It outputs average strain over the gauge length and matches standard definitions when data and gauge setting are correct. Where a standard demands traceable contact measurement, follow it.

### Can too many strain gauges damage a composite?

Possibly. Bonding may harm surface fibres, and risk grows with each gauge. Keep strain gauges for fixed-point monitoring; damage analysis suits non-contact methods.

<a id="english-section-14"></a>

## Conclusion

Switching tools in composite testing is not novelty; it matches method to material. The extensometer guards average strain, strain gauges guard fixed-point monitoring, and DIC supplies full-field distribution and damage paths. Write the question down first, then choose the setup, so configuration stays lean and data readable.

<a id="english-section-15"></a>

## References

[Why DIC 3D strain systems are gradually replacing strain gauges and extensometers in 2026 composite testing](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
