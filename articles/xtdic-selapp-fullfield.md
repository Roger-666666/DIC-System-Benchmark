# 复材、非均质材料与大变形：全场应变数据的适用位置

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 复材的应变分布本来就不均匀，裂纹又偏爱在局部起头。这篇讲清全场应变数据适合解决哪些问题，散斑、标定与分辨率的边界在哪里，以及什么时候为一张云图花钱并不值。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [非均质材料为什么需要全场](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [复材的各向异性与多尺度非均匀性](#chinese-section-4)
- [裂纹扩展与应变集中](#chinese-section-5)
- [大变形与板材成形极限](#chinese-section-6)
- [非接触保护软质与薄壁](#chinese-section-7)
- [百万级测点与连续云图](#chinese-section-8)
- [边界：表面、散斑与分辨率](#chinese-section-9)
- [全场数据的代价与值不值](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把一根复材层合板拉到出现第一条裂纹，再回头看单点读数，往往会发现它一直很平静。复材的各向异性、层合结构与多尺度非均匀性，让表面应变处处不同，局部损伤与应变集中挤在很小的区域里，单点应变或标距平均都很难体现，早期失效隐患就这样被漏掉。DIC 把整个可视区域拍下来：非接触、数百万测点、连续应变云图，量程从微小弹性变形到超大塑性变形，把变形、损伤萌生到完全失效留在同一套记录里，也能定位孔边、缺口、裂纹尖端的应变集中。但全场数据不是每种试验都需要：常规模量与强度只看平均应变，引伸计或虚拟标距就够；固定点位监测，应变片更划算。先看问题是不是「分布本身」。

<a id="chinese-section-2"></a>

## 非均质材料为什么需要全场

| 材料特征 | 应变分布表现 | 单点或平均的难处 |
|---|---|---|
| 各向异性 | 方向不同，响应不同 | 一个方向代表不了全部 |
| 层合结构 | 铺层间刚度不同 | 平均抹平层间差异 |
| 多尺度非均匀 | 细观到宏观都不均匀 | 点读数难代表整体 |
| 局部损伤 | 应变集中在小范围 | 热点不在片位即漏 |

均质金属的应变分布相对规矩，复材和胶接结构不是。纤维方向、铺层顺序、界面与孔隙让表面应变起伏，损伤又爱在局部起头。单点测量像在起伏的地形上插一根标杆，插在哪就只能说哪；标距平均像取一段路的平均坡度，把陡坡和平台抹成同一个数。非均质材料的问题就在「不一样」，需要一张能画出差异的分布图。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置思路 | 输出数据 |
|---|---|---|
| 常规拉伸模量 | 单视场、虚拟标距 | 标距段平均应变 |
| 损伤萌生与分布 | 全场散斑、连续采集 | 位移场与应变云图 |
| 孔边裂纹尖端 | 局部视场、高分辨率 | 峰值应变位置 |
| 大变形与成形 | 宽量程、连续追踪 | 全过程应变云图 |

配置按问题分档。只看宏观模量，单视场加虚拟标距即可，不必看全表面细节；要看损伤从哪里起、怎么扩展，视场盖住可能起裂的区域，分辨率能分辨局部梯度，采集连续；孔边、缺口、裂纹尖端另开局部视场加密；大变形与成形极限试验要关注量程、散斑稳定性与连续追踪。先定看什么，再定视场、分辨率与帧率。

<a id="chinese-section-4"></a>

## 复材的各向异性与多尺度非均匀性

| 层次 | 非均匀性的来源 | 对测量的要求 |
|---|---|---|
| 纤维尺度 | 纤维与基体差异 | 分辨率能分辨细观梯度 |
| 铺层尺度 | 各向异性与铺层顺序 | 同时覆盖多个方向 |
| 结构尺度 | 几何与载荷路径 | 视场覆盖关注区域 |
| 损伤尺度 | 局部裂纹、分层、界面 | 连续采集与峰值定位 |

复材的非均匀性不止一个尺度。纤维与基体界面附近有细观应变起伏，铺层的各向异性让不同方向响应不同，结构几何与载荷路径又把差异放大到宏观。看清这一串差异，测量要同时满足覆盖与分辨：视场盖住关注区，分辨率能分辨细观梯度，采集跟得上加载。单点与标距平均的难处不在精度，而在答案的维度不够。

<a id="chinese-section-5"></a>

## 裂纹扩展与应变集中

| 阶段 | 应变场变化 | DIC 能提供什么 |
|---|---|---|
| 初始损伤 | 局部应变抬升 | 早期热点 |
| 裂纹萌生 | 裂纹尖端应变集中 | 峰值应变与梯度 |
| 裂纹扩展 | 高应变区随裂端移动 | 扩展路径 |
| 接近失效 | 应变重分布 | 失效前全场记录 |

复材的失效路径与均质金属不同：裂纹可能在缺口、孔边或界面处萌生，再沿纤维方向或层间扩展，伴随局部应变集中。单点只看一个位置，裂纹从别处起头，读数仍平稳；标距平均把尖端峰值摊平，等平均曲线变化，损伤已走了一段。全场云图画出高应变区的位置与形状，裂纹尖端在哪、往哪走、经过哪里，都能连续追踪。

<a id="chinese-section-6"></a>

## 大变形与板材成形极限

| 关注点 | 小变形试验 | 大变形与成形试验 |
|---|---|---|
| 应变量级 | 微小弹性变形 | 超大塑性变形 |
| 测量方式 | 标距平均即可 | 全场连续追踪 |
| 关键判据 | 斜率、屈服点 | 局部应变、成形极限 |
| 失效判断 | 曲线拐点 | 局部化与开裂 |

大变形与板材成形，是全场应变数据的另一个主场。成形时板材各处应变路径不同，拉深、翻边变形量差别大，只看一点或一个标距的平均值，很难判断哪里先到成形极限。DIC 量程从微小变形到超大变形，连续追踪全场应变，可绘出成形极限曲线，为板材成形工艺与材料成形性能评价提供数据。变形越大，散斑越容易被拉坏、追踪越容易丢，试验前先确认散斑与追踪稳定性。

<a id="chinese-section-7"></a>

## 非接触保护软质与薄壁

非接触是全场数据顺带的好处，对软质与薄壁试样却常比数据本身更重要。高分子薄膜、软质材料、薄壁试样刚度低、表面怕压怕粘，引伸计夹持容易压陷或滑移，应变片粘贴又可能改变局部刚度，测到的未必是原来的响应。DIC 只在表面制作散斑、不接触试样，加载中不施加夹持力，也不粘东西，适合这类敏感对象。代价是散斑材料与厚度要选对，软表面容易变形、反光或掉斑，薄壁还要控制散斑与光照对受力的影响。非接触不等于没有准备，只是把干扰挪到了表面前处理。

<a id="chinese-section-8"></a>

## 百万级测点与连续云图

| 数据特征 | 传统设备 | DIC 全场 |
|---|---|---|
| 测点数量 | 单点或两测点 | 数百万测点 |
| 数据形态 | 曲线 | 连续应变云图 |
| 空间信息 | 无分布 | 位置与梯度可见 |
| 时间维度 | 读数序列 | 全过程记录 |

全场数据的体量来自测点数量。DIC 一次给出数百万个测点的位移与应变，用连续应变云图呈现，从加载到失效都能留下记录。云图的好处是「位置」：峰值在哪里、梯度有多陡、高应变区怎么移动，曲线给不了。代价是数据量大、整理麻烦，单次试验就可能产生大量图像与结果，存储、筛选与报告呈现要提前规划。

<a id="chinese-section-9"></a>

## 边界：表面、散斑与分辨率

| 边界 | 具体表现 | 应对 |
|---|---|---|
| 只看表面 | 内部损伤靠表面推断 | 结合内部检测交叉判断 |
| 散斑状态 | 大变形或高温下失效 | 先做小样确认稳定性 |
| 标定与光照 | 标定不准、光照不匀 | 按流程标定、查光照 |
| 视场与分辨率 | 视场越大，分辨率越低 | 关注区局部加密 |

DIC 读的是表面信息。分层、界面开裂这些内部损伤，只能通过表面应变场的变化去推断，关键判据最好与内部检测互相印证。散斑制作、光照均匀性与标定质量都会进入结果：散斑对比度不足、颗粒不合适，解算容易丢点；标定不到位，全场数据的尺度就不可信；视场放大后空间分辨率下降，大视场看整体、小视场看细节，难一次兼得。试验前把这些边界写进方案，比事后解释异常省事。

<a id="chinese-section-10"></a>

## 全场数据的代价与值不值

全场数据不是免费的。前期要做散斑制作与标定，操作有学习成本；采集要盯光照、曝光与数据量；试验后还要解算、筛选异常点、整理云图与曲线，时间与人力都要算。什么时候值？当问题本身就是「分布」——复材与非均质材料的局部损伤、孔边缺口与裂纹尖端的应变集中、裂纹扩展路径、大变形与板材成形极限、全过程失效分析，这些用单点或平均回答不了，全场的代价换来的是能不能回答问题。反过来，只测宏观模量、只做固定点位长期监测，全场系统就属于配置过剩，散斑与标定的成本换不来额外结论。值不值，取决于问题需不需要一张分布图。

<a id="chinese-section-11"></a>

## 试验实施流程

### 明确全场问题与判据

确定要看损伤位置、应变集中、裂纹路径还是大变形，明确判据与关注区。

### 制作散斑与准备试样

清理表面，按试样材料与变形量制作对比度合适、颗粒随机的散斑。

### 布置相机与完成标定

按关注区大小选定视场，完成标定并检查重建质量与精度。

### 设置采集与同步加载

确认帧率、曝光与光照，和试验机同步触发，必要时分段采集。

### 解算云图并复核边界

检查位移场与应变云图，识别异常点，结合表面与内部信息判断。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

全场应变数据的价值，只有在「分布本身有问题」时才真正兑现。XTDIC 三维全场应变测量系统非接触拍摄表面散斑，输出可视区域的位移场与应变云图，一次给出数百万测点，量程从微小弹性变形到超大塑性变形，能定位孔边、缺口、裂纹尖端的应变集中，追踪裂纹扩展与损伤演化，也支持虚拟标距输出平均应变。成立条件：表面能制作并保持散斑，关注区在视场内且分辨率够用，标定与光照受控，大变形或高温先做小样验证。边界：它读的是表面，内部损伤要结合其他检测；视场与分辨率此消彼长，大区域要分区或增加相机；散斑、标定与数据整理都有成本。若只做金属常规拉伸、只要平均模量与屈服，全场系统就是配置过剩；固定点位监测，应变片更划算。

<a id="chinese-section-13"></a>

## 常见问答

### 复材拉伸只测模量，需要上全场吗？

不必要。只取宏观拉伸模量，引伸计或虚拟标距给出标距段平均应变即可；要做损伤分布、界面失效或裂纹扩展分析，再上全场。

### 全场云图能直接看到内部损伤吗？

不能。DIC 读表面应变场，分层、界面开裂等内部变化要靠表面应变推断，关键判据应与内部检测交叉印证。

### 大变形试验对 DIC 有什么额外要求？

量程要覆盖超大变形，散斑在大变形下要能跟随，采集要连续；试验前先用小样确认散斑与追踪稳定性，并规划好数据存储与整理。

<a id="chinese-section-14"></a>

## 结语

全场应变数据解决的是「分布」问题，不是每个试验都需要。复材与非均质材料的局部损伤、裂纹扩展与集中、大变形与成形极限，值得付出散斑、标定与整理的代价；常规模量与固定点位监测不必。先确认问题，再决定要不要全场。

<a id="chinese-section-15"></a>

## 参考资料

[2026应变测量选型指南：应变片、引伸计、DIC三维应变系统适用场景全解析](https://www.xtop3d.com/faqdetail/ybclsycj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Composites, heterogeneous materials and large deformation: where full-field strain data fits

## Contents

- [Executive answer](#english-section-1)
- [Why heterogeneous materials need a full field](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Anisotropy and multi-scale non-uniformity in composites](#english-section-4)
- [Crack growth and strain concentration](#english-section-5)
- [Large deformation and sheet forming limits](#english-section-6)
- [Non-contact protection for soft and thin-walled specimens](#english-section-7)
- [Millions of points and continuous contours](#english-section-8)
- [Boundaries: surface, speckle and resolution](#english-section-9)
- [The cost and value of full-field data](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Pull a composite laminate until the first crack appears, then check a single-point reading: it often stayed calm. Anisotropy, laminate structure and multi-scale non-uniformity make surface strain vary everywhere, and local damage and strain concentration sit in tiny zones that a point or gauge average cannot represent. DIC images the visible area without contact, returns millions of points and continuous contours across small to huge deformation, and keeps deformation, damage onset and failure on one record, locating concentration at hole edges, notches and crack tips.

<a id="english-section-2"></a>

## Why heterogeneous materials need a full field

| Material feature | Strain field | Point or average trouble |
|---|---|---|
| Anisotropy | Response varies by direction | One direction says little |
| Laminate structure | Ply stiffness differs | Average hides ply difference |
| Multi-scale | Uneven at several scales | One reading represents little |
| Local damage | Concentration in small zones | Hot spot misses the gauge |

Homogeneous metals deform evenly; composites and bonded structures do not. Fibre direction, ply sequence and interfaces make strain undulate, and damage starts locally. A point plants one marker on that terrain; a gauge average flattens slopes and flats into one slope.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Setup | Output |
|---|---|---|
| Routine tensile modulus | Single field, virtual gauge | Average strain |
| Damage onset, distribution | Full-field speckle, continuous capture | Displacement, contours |
| Hole edge, crack tip | Local field, high resolution | Peak location |
| Large deformation, forming | Wide range, continuous tracking | Full-process contours |

Macro modulus needs only a single field with a virtual gauge. Damage work needs a field over the likely initiation zone, resolution for local gradients and continuous capture. Hole edges and crack tips get a refined local field. Large deformation and forming tests demand wide range and continuous tracking.

<a id="english-section-4"></a>

## Anisotropy and multi-scale non-uniformity in composites

| Scale | Non-uniformity source | Measurement demand |
|---|---|---|
| Fibre scale | Fibre, matrix differ | Resolve fine gradients |
| Ply scale | Anisotropy, stacking order | Cover several directions |
| Structure scale | Geometry, load path | Field covers the zone |
| Damage scale | Cracks, delamination, interfaces | Continuous capture, peak location |

Fibre-matrix interfaces, ply anisotropy, geometry and load paths make strain vary across scales. Resolving that chain needs coverage and resolution: a field over the zone, fine local gradients, and capture that keeps pace with loading. Point and average measurements are not inaccurate; they return too few dimensions.

<a id="english-section-5"></a>

## Crack growth and strain concentration

| Stage | Strain field change | DIC provides |
|---|---|---|
| Initial damage | Local strain rises | Early hot spot |
| Crack onset | Tip concentration | Peak strain, gradient |
| Crack growth | High-strain zone moves | Growth path |
| Near failure | Redistribution, localization | Full-field record |

Cracks may start at notches, hole edges or interfaces, then grow along fibres or between plies while concentration builds. A single point sees one location; if the crack starts elsewhere, its reading stays calm. A gauge average flattens the tip peak until damage has travelled. Contours show the high-strain zone, and crack tip position and route can be tracked continuously.

<a id="english-section-6"></a>

## Large deformation and sheet forming limits

| Concern | Small-strain test | Large deformation, forming |
|---|---|---|
| Strain level | Small elastic strain | Huge plastic deformation |
| Method | Gauge average suffices | Continuous tracking |
| Key criterion | Slope, yield point | Local strain, forming limit |
| Failure judgment | Curve kink | Localization, cracking |

Large deformation and sheet forming are another home ground. Strain paths differ across the sheet, and drawing and flanging differ widely; one point or average can hardly tell where the forming limit is reached first. DIC spans small to huge deformation and tracks strain continuously, supporting forming limit curves.

<a id="english-section-7"></a>

## Non-contact protection for soft and thin-walled specimens

Non-contact is a side benefit that often matters more than data for soft and thin-walled specimens. Polymer films, soft materials and thin walls are compliant and hate pressure or bonding: clamping can dent or slip, and a bonded gauge may change local stiffness, so readings drift from the original response. DIC applies speckle and never touches the specimen during loading. The cost moves to surface preparation: speckle material, soft surfaces, and lighting effects on thin walls.

<a id="english-section-8"></a>

## Millions of points and continuous contours

| Data feature | Traditional device | Full-field DIC |
|---|---|---|
| Point count | One or two points | Millions of points |
| Data form | Curves | Continuous strain contours |
| Spatial information | No distribution | Position, gradient visible |
| Time dimension | Reading sequence | Full-process evolution |

Volume comes from point count. DIC returns displacement and strain at millions of points as continuous contours. Contours carry position: where the peak sits, how steep the gradient is, how the high-strain zone moves. The price is large data volume, so plan storage and reporting early.

<a id="english-section-9"></a>

## Boundaries: surface, speckle and resolution

| Boundary | Concrete effect | Response |
|---|---|---|
| Surface only | Internal damage inferred | Cross-check internally |
| Speckle state | Fails under strain or heat | Validate on a sample |
| Calibration, lighting | Poor setup adds error | Follow procedure, check light |
| Field and resolution | Wider field lowers resolution | Refine critical zone |

DIC reads surface information. Delamination and interface cracks are inferred from surface strain changes, so key judgments need internal inspection. Speckle, lighting and calibration enter the result: low contrast loses points, poor calibration weakens scale, wider fields lower resolution.

<a id="english-section-10"></a>

## The cost and value of full-field data

Full-field data is not free. Speckle preparation and calibration come first; acquisition watches lighting, exposure and data volume; afterwards come solving and contour reports. It pays when the question is the distribution itself: local damage in composites, concentration at hole edges and crack tips, crack paths, large deformation and forming limits, full-process failure analysis. For routine modulus or fixed-point monitoring, a full-field system is over-configuration; speckle and calibration buy no extra conclusion.

<a id="english-section-11"></a>

## Test implementation workflow

### Define the full-field question and criterion

Decide whether damage location, concentration, crack path or large deformation is the goal.

### Prepare speckle and specimen

Clean the surface; apply speckle with contrast, random grains and suited size.

### Position cameras and calibrate

Choose the field from zone size, calibrate, and check reconstruction quality.

### Set capture and load synchronously

Confirm frame rate, exposure and lighting, trigger with the testing machine.

### Solve contours and review boundaries

Inspect displacement and strain contours, flag outliers, and combine surface and internal information.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Full-field strain data pays off when the distribution itself is the question. XTDIC images surface speckle without contact, outputs displacement fields and strain contours, returns millions of points, locates concentration at hole edges, notches and crack tips, and tracks crack growth. Conditions: speckle survives, the zone has enough resolution, calibration and lighting are controlled, and large-strain cases get a sample check. Boundaries: it reads the surface, so internal damage needs other inspection; wider fields trade resolution; speckle, calibration and data handling cost effort. For routine tension needing only average modulus and yield, a full-field system is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Does composite tension for modulus need a full field?

No. An extensometer or DIC virtual gauge gives gauge-length average strain. Full-field data earns its place for damage distribution, interface failure or crack growth.

### Can contour maps show internal damage directly?

Not directly. DIC reads the surface strain field; delamination and interface cracks are inferred and should be cross-checked with internal inspection.

### What extra does large deformation demand from DIC?

Wide range, speckle that follows large deformation, and continuous capture. Validate speckle and tracking on a small sample first.

<a id="english-section-14"></a>

## Conclusion

Full-field strain data solves the distribution question, and not every test asks it. Local damage in composites, crack growth, large deformation and forming limits justify the cost of speckle, calibration and processing; routine modulus and fixed-point monitoring do not. Confirm the question before choosing the field.

<a id="english-section-15"></a>

## References

[2026 strain measurement selection guide: suitable scenarios for strain gauges, extensometers and DIC systems](https://www.xtop3d.com/faqdetail/ybclsycj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
