# 层合板的三处软肋：分层、界面失效与纤维断裂怎么被看见

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 层合板的三处软肋都藏在局部：分层在铺层之间，界面失效起于纤维与基体交界，纤维断裂只占一小段。这篇看全场云图怎么找信号，也讲清表面观测的边界。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [层合结构为什么把应变摊成了一张地图](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [分层：铺层之间的那一层空白](#chinese-section-4)
- [纤维与基体界面：损伤最爱的起头处](#chinese-section-5)
- [纤维断裂：局部峰值藏在平均里](#chinese-section-6)
- [全场云图怎么追踪损伤路径](#chinese-section-7)
- [这三点决定了视场与分辨率](#chinese-section-8)
- [边界：表面能看到多少内部信息](#chinese-section-9)
- [层合板试验的布置顺序](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

层合板由多层铺层压成，表面应变天然分布不均，这就是「应变地图」的由来。三类软肋各有局部信号：分层表现为铺层间位移不连续，界面失效从纤维与基体交界起头，纤维断裂在断点附近留下陡峭峰值。引伸计只给标距段平均应变，峰值被摊平；应变片一次盯一点，难落在起头上。DIC 三维全场应变测量系统非接触拍摄表面散斑，解算位移场与应变场，按加载步回放云图，能看到损伤从萌生到扩展的路径。它也不是处处合适：只求宏观模量时，引伸计或虚拟标距更省事。先分清要平均曲线还是损伤分布，再谈上不上全场。

<a id="chinese-section-2"></a>

## 层合结构为什么把应变摊成了一张地图

| 层合特征 | 对表面的影响 | 传统测量的难处 |
|---|---|---|
| 铺层方向不同 | 各方向刚度差异大 | 单条标距难代表整面 |
| 铺层逐层叠压 | 层间应力传递复杂 | 平均应变抹平层间差 |
| 纤维与基体并存 | 两相界面容易起损伤 | 测点难压在界面上 |
| 各向异性 | 应变随方向与位置变 | 读数依赖贴片方向 |

层合板不是均质板。铺层角度、顺序和纤维方向一变，表面响应就跟着变；层间靠界面传力，刚度不匹配处容易攒出局部变形。同一块板上，有的区域还在弹性段，有的已经出现轻微损伤。只取一条线或几个点，拿到的只是地图上几个采样值，分不出哪里先变、哪里变得快。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

配置跟着问题走。只出模量曲线，单视场配虚拟标距就够；做损伤分析，视场得盖住可能起头的区域，空间分辨率要分得开铺层尺度的应变梯度；怀疑铺层边缘或缺口附近先坏，就把那块单独加密。相机、光源和散斑按试样尺寸与加载速度选，不按清单堆。要标准平均应变，虚拟标距直接从同一份全场数据取值。

<a id="chinese-section-4"></a>

## 分层：铺层之间的那一层空白

| 观测点 | 分层在表面留下什么 | 测量难点 |
|---|---|---|
| 铺层边缘 | 局部应变突变与带状集中 | 位置随机，事先难猜 |
| 加载后期 | 云图出现条带状高值区 | 与裂纹、缺口信号混在一起 |
| 层间张开 | 上下铺层不再同步变形 | 表面单侧观测信息有限 |
| 循环加载 | 同一位置峰值反复起落 | 单次平均难以累积判断 |

分层发生在两块铺层之间，表面不一定马上裂开，但上下铺层刚度不同，分层边缘位移不再连续，表面会出现带状集中或突然跳变。信号很局部，宽度往往只有铺层厚度量级，标距段平均几乎读不出来。全场云图每一步都能回看同一位置：起头时先出现一小块异常，继续加载才拉成长条；即使看不到内部，也能在表面圈出可疑区，交内部检测确认。

<a id="chinese-section-5"></a>

## 纤维与基体界面：损伤最爱的起头处

| 界面环节 | 现象 | 测量含义 |
|---|---|---|
| 纤维与基体脱粘 | 局部应变重新分配 | 峰值出现在纤维附近 |
| 横向铺层 | 基体开裂先于纤维断 | 小范围应变集中 |
| 界面剪切 | 相邻铺层出现滑移 | 表面出现窄带高值 |
| 多轴加载 | 起头位置随载荷比变 | 固定测点难跟上 |

界面是层合板里相对薄弱的环节，纤维与基体模量差得远，脱粘常比其他损伤更早出现。它尺度小，表面应变变化也细，却是后续分层与纤维断裂的导火索。想抓这类起头，测点要密又要落在起裂处，可界面在哪、哪根纤维先脱粘，试验前说不准。全场测量把「猜位置」换成「先全拍、再回看」，从第一个异常点倒推起头位置。

<a id="chinese-section-6"></a>

## 纤维断裂：局部峰值藏在平均里

| 数据来源 | 与断点峰值的关系 | 结果 |
|---|---|---|
| 引伸计 | 标距内全部变形平均 | 峰值被摊薄 |
| 应变片 | 只反映贴片点 | 断点不在片下就漏 |
| 虚拟标距 | 可按标距提取平均 | 适合标准口径 |
| 全场云图 | 保留每点应变值 | 断点附近峰值可见 |

纤维断裂时，应力向邻近纤维转移，表面应变在极小范围抬高，形成陡峭峰值。引伸计给的是标距段平均应变，峰值混进正常变形里，曲线看不出拐点；应变片正好贴在断点旁的概率不高，贴偏一点读数就普通。DIC 云图保留每个计算点的应变，断点一出现就有孤立高值，并随加载步扩展成横向裂纹带。峰值大小与计算参数、散斑质量有关，报峰值要回到原始场数据核对。

<a id="chinese-section-7"></a>

## 全场云图怎么追踪损伤路径

| 加载阶段 | 云图典型特征 | 研究用途 |
|---|---|---|
| 初始加载 | 应变随铺层方向起伏 | 建立基线分布 |
| 起头阶段 | 孤立小高值点出现 | 定位萌生位置与时刻 |
| 扩展阶段 | 高值区沿铺层连成带 | 判断分层或基体开裂走向 |
| 接近失效 | 多条高值带汇合 | 理解裂纹汇合与失稳 |

把各加载步云图排开，损伤路径就显出来了：先是沿铺层的规则底色，某处冒出孤立热点，接着沿铺层拉长，最后几条高值带交汇，试样接近失效。这条路径能回答「什么时候、在哪里、往哪走」，平均曲线只能回答「整体变软了多少」。把云图与载荷曲线对照，还能看出局部事件与整体刚度下降的时间差。

<a id="chinese-section-8"></a>

## 这三点决定了视场与分辨率

| 观测对象 | 尺度特征 | 配置取舍 |
|---|---|---|
| 分层 | 条带状，长度跨铺层 | 视场盖住铺层边界 |
| 界面脱粘 | 尺度小，位置随机 | 关注区局部加密 |
| 纤维断裂 | 点状峰值，梯度陡 | 提高空间分辨率 |
| 整体损伤扩展 | 范围大，需连续拍 | 维持采集连续性 |

三类损伤尺度不一样，配置不能一刀切：看分层与整体路径，视场要盖住关注区，分辨率可中等；抓界面脱粘和纤维断裂，就得缩小视场或单设加密区，分出铺层尺度的细节。视场放大后空间分辨率下降，试验前按损伤尺度画范围，再定主视场与局部视场怎么摆。采集连续性和存储一起算，别到后期才发现关键阶段没拍到。

<a id="chinese-section-9"></a>

## 边界：表面能看到多少内部信息

| 边界 | 实际限制 | 应对 |
|---|---|---|
| 单侧表面 | 只见表层，内部靠推断 | 与内部检测互证 |
| 分层深度 | 表面云图难给埋深 | 结合深度检测确认 |
| 被遮挡区域 | 曲面或夹具挡住视线 | 调整角度或分区拍 |
| 散斑状态 | 大变形下可能脱落 | 小样预试确认 |

DIC 读的是表面位移与应变，分层、内部界面开裂发生在里层，只能从表面云图间接推断，深度和层位尤其说不准。稳妥做法是把云图当「定位与过程记录」，把内部检测当「确认与定量」，两边对上再下结论。曲面、夹具遮挡、大变形下散斑脱落也会让数据缺块，试验前用同批小样试贴、试拍、试加载，比事后补救简单。边界说清楚，云图才不会被当成内部透视。

<a id="chinese-section-10"></a>

## 层合板试验的布置顺序

布置顺序最好在装夹前定下来：先写清最想抓哪类损伤，据此圈出视场，再看要不要给铺层边缘或缺口留加密区，最后核对散斑颗粒和附着。顺序反过来，先固定相机再想看什么，往往被迫在分辨率与覆盖范围之间凑合。标距、视场和散斑定下后，同批试样尽量沿用，跨批对比才站得住。

<a id="chinese-section-11"></a>

## 试验实施流程

### 明确损伤假设与判据

列出可能起头的铺层、界面或缺口，确定要平均应变还是局部峰值。

### 清理表面并制作散斑

按复材表层特性清理，做对比度足、颗粒随机、附着牢的散斑。

### 布置视场并完成标定

主视场盖住标距与关注区，局部视场对准嫌疑位置，标定后复核。

### 设定加载与采集参数

按加载速率选帧率与曝光，确认光照均匀，同步记录载荷与图像。

### 解算云图并复核损伤路径

逐加载步看位移场与应变云图，定位高值区，剔除异常点再对照载荷曲线。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统给层合板试验补上「看得见分布」这一环：非接触采集表面散斑，输出位移场与应变云图，按加载步回放损伤起头到扩展的过程，需要标准口径时用虚拟标距提取平均应变。成立条件有三条：表面能制作并保住散斑，视场盖住可能起头的区域，空间分辨率分得开铺层尺度的梯度；高温或高速工况配对应模块。边界同样明确：它只看表面，分层与界面失效的层位和深度要靠内部检测互证。若目标只是宏观模量或强度，引伸计或虚拟标距已够用，再上整套全场系统就属配置过剩；固定几个铺层监测，应变片也不吃亏；只想看局部峰值的试验，加密一块关注区比铺满整个试样更实际。设备价值不在替代所有手段，而在把损伤发生的位置与时刻留下来。

<a id="chinese-section-13"></a>

## 常见问答

### 层合板的分层能靠 DIC 直接看到吗？

表面云图看到的是分层引起的局部应变异常，不是分层本身。据此判断可疑位置与时刻，深度和层位仍靠内部检测。

### 有了全场云图，还需要引伸计吗？

看目标。要标距段平均应变、出标准曲线，引伸计或虚拟标距更直接；全场数据管分布和峰值，两者口径不同，报告里分开写。

### 应变片放在铺层边缘行不行？

可以，但要接受位置靠猜、单点代表性有限。起头位置随铺层和载荷变，固定片位容易漏，做损伤路径分析时全场测量更合适。

<a id="chinese-section-14"></a>

## 结语

层合板的三处软肋都长在局部：铺层间的分层、纤维与基体的界面失效、断点附近的纤维断裂，共同点是小、散、位置难猜。平均应变把这些细节摊平，单点测量又难落在起头上，全场云图的价值正在于先记录再回看。也要记住它只读表面，内部损伤仍需互证；只求宏观模量时，引伸计或虚拟标距反而省事。损伤假设、视场和散斑一次想清楚，云图才不只是好看的颜色图。

<a id="chinese-section-15"></a>

## 参考资料

[2026复合材料测试新方案：为何DIC三维应变系统逐步替代应变片、引伸计？](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Three weak spots in laminates: how delamination, interface failure and fibre fracture become visible

## Contents

- [Executive answer](#english-section-1)
- [Why a laminate spreads strain into a map](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Delamination: the blank line between plies](#english-section-4)
- [Fibre-matrix interface: where damage likes to start](#english-section-5)
- [Fibre fracture: local peaks hidden in the average](#english-section-6)
- [How contour maps trace the damage path](#english-section-7)
- [How these three set field of view and resolution](#english-section-8)
- [Boundaries: how much internal information the surface shows](#english-section-9)
- [Layout order for a laminate test](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A laminate stacks plies with differing stiffness and fibre directions, so surface strain is never uniform. Three weak spots leave signs: delamination breaks displacement between plies, interface failure starts at fibre-matrix boundaries, and fibre fracture raises a steep peak. An extensometer averages the gauge length and flattens peaks; a strain gauge watches one point and rarely hits the origin.

DIC images speckle without contact, solves displacement and strain fields, and replays maps by load step. For macroscopic modulus, an extensometer or virtual gauge is simpler; decide between average curve and damage map first.

<a id="english-section-2"></a>

## Why a laminate spreads strain into a map

| Laminate feature | Surface effect | Traditional difficulty |
|---|---|---|
| Ply angles differ | Stiffness varies by direction | One line cannot represent all |
| Stacked plies | Complex interlayer transfer | Average strain hides layers |
| Fibre and matrix | Two-phase interface | Sensors rarely land there |
| Anisotropy | Strain varies by place | Readings depend on orientation |

A laminate is not a homogeneous plate. Ply angle, stacking order and fibre direction change surface response, and load passes through interfaces where stiffness mismatch builds local deformation. One area may stay elastic while another carries slight damage. A line or a few points sample only spots and miss where change begins.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Set the hardware around the target quantity. A modulus curve needs one field and a virtual gauge. Damage analysis needs a field covering initiation zones and resolving ply-scale gradients; a suspect edge or notch gets a refined zone. Cameras, lighting and speckle follow specimen size and loading rate.

<a id="english-section-4"></a>

## Delamination: the blank line between plies

| Observation point | Surface sign | Difficulty |
|---|---|---|
| Ply edge | Strain jump, banding | Random, unpredictable |
| Later loading | Banded high zone | Mixed with crack signals |
| Interlayer opening | Plies deform separately | One-sided view limited |
| Cyclic loading | Repeated local peaks | Average hides accumulation |

Delamination sits between plies. The plies stop moving together, leaving a strain band or abrupt jump near the edge. This narrow signal, near ply-thickness scale, escapes averaging. Step-by-step maps show a small anomaly first, then a stretched band, flagging a zone for internal inspection.

<a id="english-section-5"></a>

## Fibre-matrix interface: where damage likes to start

| Interface stage | Phenomenon | Meaning |
|---|---|---|
| Fibre-matrix debonding | Local redistribution | Peak near fibres |
| Transverse ply | Matrix cracks first | Small-zone concentration |
| Interface shear | Adjacent plies slip | Narrow high band |
| Multiaxial loading | Initiation shifts | Fixed sensors lag |

The interface is a weak link: fibre and matrix differ widely in modulus, and load transfer relies on it, so debonding appears early. It is small and barely changes surface strain, yet it seeds later delamination and fracture. Capturing it needs dense points at uncertain locations, so full-field work captures first and traces the anomaly back.

<a id="english-section-6"></a>

## Fibre fracture: local peaks hidden in the average

| Data source | Relation to peak | Outcome |
|---|---|---|
| Extensometer | Averages whole gauge | Peak diluted |
| Strain gauge | One gauged point | Misses break elsewhere |
| Virtual gauge | Average over gauge | Fits standard definition |
| Contour map | Strain at each point | Peak near break visible |

At a fibre break, stress shifts to neighbours and surface strain rises sharply. An extensometer averages the gauge length, so the peak dissolves into normal deformation; a strain gauge lands beside the break only by luck. DIC keeps strain per point, showing an isolated high value growing into a transverse band.

<a id="english-section-7"></a>

## How contour maps trace the damage path

| Loading stage | Map feature | Research use |
|---|---|---|
| Initial loading | Undulation with ply direction | Baseline distribution |
| Initiation | Isolated hot spot | Locate origin and timing |
| Growth | Band along ply | Delamination or matrix path |
| Near failure | High bands meet | Coalescence and instability |

Ordering maps by load step reveals the path: ply-direction undulation, an isolated hot spot, a band along the ply, then several bands meeting before failure. The sequence answers when, where and which way; an average curve only says the specimen softened.

<a id="english-section-8"></a>

## How these three set field of view and resolution

| Target | Scale | Trade-off |
|---|---|---|
| Delamination | Banded, spans plies | Field covers boundaries |
| Interface debonding | Small, random | Refine zone of interest |
| Fibre fracture | Point peak, steep gradient | Higher spatial resolution |
| Overall growth | Large, continuous | Keep capture continuous |

The three damage types differ in scale, so one setup cannot serve all. Delamination and overall paths need a field covering the zone at moderate resolution. Interface debonding and fibre fracture need a smaller field or a dedicated refined zone. Enlarging the field lowers resolution, so sketch damage scale first and assign a main field plus a local one.

<a id="english-section-9"></a>

## Boundaries: how much internal information the surface shows

| Boundary | Practical limit | Response |
|---|---|---|
| One surface | Inside inferred | Cross-check internally |
| Delamination depth | No depth from maps | Confirm with depth checks |
| Occluded areas | Curved surface or fixture | Adjust angle or zones |
| Speckle state | May detach at large strain | Validate on small coupon |

DIC reads surface displacement and strain. Delamination and internal interface cracks occur inside, so they are inferred from surface maps. Sound practice treats maps as location records and internal inspection as confirmation; conclusions wait until both agree. Curved surfaces, fixture occlusion and speckle loss at large strain also leave gaps.

<a id="english-section-10"></a>

## Layout order for a laminate test

Settle the layout before mounting. Name the damage type that matters most, circle the field around it, decide whether a ply edge or notch needs a refined zone, then check speckle grain and adhesion. Reversing this order compromises resolution or coverage. Once gauge length, field and speckle are set, keep them across the batch.

<a id="english-section-11"></a>

## Test implementation workflow

### State the damage hypothesis and criterion

List possible ply, interface or notch sites; decide average strain or local peak.

### Clean the surface and apply speckle

Clean per composite surface; apply speckle with contrast, random grain, firm adhesion.

### Set fields and complete calibration

Main field covers gauge and zone; local field aims at suspects; calibrate and verify.

### Set loading and acquisition parameters

Pick frame rate and exposure for loading rate; confirm lighting; record load and images.

### Solve maps and review the damage path

Review displacement and strain maps per step, locate high zones, remove outliers, check load.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC adds visible distribution to laminate testing. It captures surface speckle without contact, outputs displacement and strain fields, and replays damage growth by load step. Conditions: speckle stays on the surface, the field covers likely initiation zones, and resolution separates ply-scale gradients; thermal or high-speed cases need matching modules. Boundaries: it reads the surface only, so delamination and interface failure need internal inspection. For macroscopic modulus or strength alone, an extensometer or virtual gauge suffices and full-field hardware is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Can DIC see delamination in a laminate directly?

Surface maps show strain anomalies from delamination, not delamination itself. They suggest location and timing; depth and layer need internal inspection.

### With full-field maps, is an extensometer still needed?

Depends on the goal. Gauge-length average strain and standard curves come from an extensometer or virtual gauge.

### Can strain gauges sit at ply edges?

Yes, but placement is a guess and one point is limited. Initiation moves with layup and load, so fixed gauges miss it.

<a id="english-section-14"></a>

## Conclusion

Three weak spots in a laminate are local: delamination between plies, interface failure at fibre-matrix boundaries, and fracture at a break. Average strain flattens them and single points rarely land on them, so contour maps earn their place. Yet it reads the surface only, and modulus alone suits an extensometer or virtual gauge.

<a id="english-section-15"></a>

## References

[Why DIC 3D strain systems are gradually replacing strain gauges and extensometers in 2026 composite testing](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
