# 应变片、引伸计与单点测量：裂纹尖端的标距平均与贴片干扰

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 裂纹尖端前方几十微米内应变差出二十几倍，应变片跨 1–3 mm 一平均，峰值就没了；贴上去还可能挡住裂纹。本文拆开讲单点测量的失效方式，也说明哪些场合单点本来就够。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [标距平均是怎么把峰值抹平的](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [贴片干扰：应变片为什么会改变扩展](#chinese-section-4)
- [引伸计与 CMOD：只给一个张开量](#chinese-section-5)
- [单点与全场的分工](#chinese-section-6)
- [全场能看到、单点看不到的三件事](#chinese-section-7)
- [案例：0.2 mm 塑性区为什么读不出](#chinese-section-8)
- [什么条件下单点仍然够用](#chinese-section-9)
- [边界：全场也有读不到的地方](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

应变片和引伸计不是不准，是量的东西和断裂力学要的对不上。应变片标距 1–3 mm，读的是标距内的平均应变；金属疲劳裂纹尖端前方几十微米内，应变能从 0.2% 升到 5% 以上，平均之后峰值被严重低估。贴片还会改动尖端局部刚度，胶层和栅丝挡在扩展路径上。引伸计只给裂纹张开位移 CMOD，一个数，没有分布。DIC 把这片区域拆成数万个点：0.01 像素亚像素匹配、10 mm 视场下 0.1 微米位移分辨率，非接触不贴片，塑性区尺寸、形状和应变集中系数都能直接读。只测 CMOD 或最终长度时，单点仍更省事。

<a id="chinese-section-2"></a>

## 标距平均是怎么把峰值抹平的

尖端场的变化很急。线弹性阶段理论上具有奇异性，进入塑性后不再奇异，梯度依然陡峭：金属疲劳裂纹扩展实验中，尖端前方几十微米内应变从 0.2% 急剧升到 5% 以上。应变片的敏感栅有物理长度，标距通常 1–3 mm，读数本质是栅长内的平均值。

| 测量对象 | 取样尺度 | 读到的量 | 漏掉的量 |
|---|---|---|---|
| 电阻应变片 | 1–3 mm 栅长 | 标距内平均应变 | 尖端峰值与梯度 |
| 引伸计 | 刀口间距 | 裂纹张开位移 CMOD | 应变分布 |
| 显微镜读数 | 肉眼判断尖端 | 裂纹长度 | 塑性区与应变场 |
| 单点位移计 | 一个测点 | 局部时程 | 空间分布与形状 |

这不是精度不够，是尺度不匹配。即便标距缩到 1 mm，和几十微米的陡升段比仍差着量级；精度再高的应变片，只要栅长跨过整个梯度区，输出的就还是平均值。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置对应 | 落到数据上 |
|---|---|---|
| 分辨几十微米梯度 | 小视场，10 mm 量级 | 单像素代表的尺寸够小 |
| 位移灵敏度 | 亚像素匹配 0.01 像素 | 0.1 微米位移分辨率 |
| 全场分布 | 千万像素级相机、数万个测点 | 完整应变云图 |
| 不改尖端状态 | 非接触光学测量 | 不贴片、不引线 |
| 断裂参量 | 位移场积分或外推 | J 积分、应力强度因子 |

配置要对着梯度来。视场 10 mm 量级配千万像素级相机，单像素对应的实际尺寸才够小，0.01 像素匹配才兑现成 0.1 微米位移分辨率；视场一放大，同样的像素摊到更大的面上，几十微米的变化又被平均回去。像素高不等于读得细，视场、像素、散斑对比度得一起对上，尖端散斑加载中不能脱落或过曝，图像还要与载荷、循环数对齐。

<a id="chinese-section-4"></a>

## 贴片干扰：应变片为什么会改变扩展

贴片改变的远不是一个读数。栅丝、基底和胶层叠在一起有厚度，贴在尖端附近等于加了一层局部增强，尖端刚度变了，扩展路径就可能被带偏。胶层和栅丝还挡住表面，散斑没法做，裂纹走过去也看不清。疲劳试验里贴片只有一次机会，长时循环后胶层老化、栅丝疲劳，漂移脱落都不罕见，试验中间没法补片，换位置只能重做试件。

| 干扰来源 | 机理 | 后果 |
|---|---|---|
| 局部增强 | 基底与胶层有厚度 | 尖端刚度改变，路径偏移 |
| 遮挡表面 | 栅丝覆盖尖端区域 | 无法同步做光学观测 |
| 胶层老化 | 长时循环加载 | 读数漂移或脱落 |
| 位置固定 | 贴片点一次定死 | 换位置要重做试件 |

<a id="chinese-section-5"></a>

## 引伸计与 CMOD：只给一个张开量

引伸计挂在裂纹嘴两侧，测裂纹张开位移 CMOD。它稳定、便宜、和标准试验方法衔接成熟，配柔度公式能从载荷-位移曲线反推裂纹长度和断裂参量。但对尖端分析来说，CMOD 是积分性质的总量：裂纹口张开多少，背后是整个尖端前方应变场累积的结果，从一个数反推分布，像只知道总重量去猜一袋米的颗粒排布。

| 器件 | 输出 | 能支撑的分析 | 缺什么 |
|---|---|---|---|
| 引伸计 | CMOD 时程 | 柔度法、长度反推 | 应变分布 |
| 应变片 | 标距平均应变 | 局部趋势、载荷标定 | 峰值与梯度 |
| 显微读数 | 离散长度点 | 扩展速率粗估 | 塑性区信息 |
| 全场 DIC | 位移与应变云图 | 塑性区、J 积分、尖端追踪 | 内部信息 |

CMOD 适合监测裂纹是否在扩展，不适合回答尖端几十微米里应变怎么摆。塑性区多大、什么形状、集中系数多少，都藏在分布里。

<a id="chinese-section-6"></a>

## 单点与全场的分工

把单点和全场对立起来没意义，分工很清楚。

| 任务 | 单点手段就能做 | 需要全场 |
|---|---|---|
| 判裂纹是否扩展 | CMOD 曲线或显微镜 | 不必 |
| 裂纹长度粗估 | 柔度法、读数 | 要逐循环曲线时 |
| 断裂参量 | 柔度法标定 | 复杂几何、复杂加载 |
| 塑性区尺寸形状 | 做不到 | 必须 |
| 应变集中系数 | 做不到 | 必须 |

先问要输出什么：一个张开量、一条长度曲线，还是一张能读出形状的云图。前两个单点够用，第三个只有全场给得了。不少试验配了整套全场设备，最后只用它的裂纹长度输出，这是配置和问题没对上；反过来，要看 0.2 mm 塑性区却只贴应变片，属于方法欠配，数据事后补不回来。

<a id="chinese-section-7"></a>

## 全场能看到、单点看不到的三件事

一是空间分布。云图能看出高应变区在哪、多大、什么形状，单点只知道某个位置在涨，涨的边界不知道。二是集中系数。尖端峰值与远场名义应变一除就是，没有峰值就无从算起，应变片给的正是被平均过的值。三是路径两侧的差异。复合材料、焊接接头里裂纹沿界面或薄弱区曲折走，全场能同时给出裂纹两侧的位移和转动。

<a id="chinese-section-8"></a>

## 案例：0.2 mm 塑性区为什么读不出

7075 铝合金紧凑拉伸（CT）试样的疲劳试验很典型。传统做法用显微镜人工读数，每 5000 次循环记一次；3D-DIC 用五百万像素相机、10 Hz 采样，自动记录每次循环的尖端位置并输出尖端前方应变分布。扩展初期塑性区只有 0.2 mm，应变片标距 1–3 mm，一个栅长盖住整个塑性区还绰绰有余，读出来自然是摊平的平均值。DIC 云图把塑性区从圆形到心形的演化完整记了下来，算出的 J 积分与标准柔度法吻合在 5% 以内。

| 项目 | 数值 | 结果 |
|---|---|---|
| 试样 | 7075 铝合金 CT | 疲劳裂纹扩展 |
| 采集 | 五百万像素，10 Hz | 3D-DIC 连续记录 |
| 早期塑性区 | 0.2 mm | 应变片分辨不出 |
| 塑性区演化 | 圆形到心形 | 云图完整记录 |
| J 积分 | 吻合 5% 以内 | 对照标准柔度法 |

<a id="chinese-section-9"></a>

## 什么条件下单点仍然够用

反向判断很重要。只测 CMOD，引伸计更简单更稳，也更容易和既有规程对齐，上全场属于配置过剩。只测最终长度，显微镜或柔度法足够。只做整体强度校核，尖端细节不是输出项。加载均匀、没有梯度的场合，单点本来就对。试验空间受限、光路摆不下、表面做不了散斑时，强行上全场只能得到一堆没法匹配的图像。先列输出清单，再看单点能否覆盖；覆盖不了的部分，才是全场的预算该花的地方。

<a id="chinese-section-10"></a>

## 边界：全场也有读不到的地方

DIC 测的是表面位移与应变。内部应力三轴度、裂纹面闭合力、内部缺口形貌读不到，不透明试件的裂纹走向也读不到。0.01 像素说的是匹配精度，不等于绝对精度，散斑脱落、标定漂移、镜头畸变都会带误差，定量数值要与标准方法或仿真对照。视场放大提高空间分辨率，代价是可观测区域变小，裂纹长了会跑出视场。全场不是单点的简单升级，而是换了一种量：拿空间分布换掉了总量。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出输出清单

先写清楚要 CMOD、裂纹长度还是塑性区与应变集中系数，再定单点够不够、要不要上全场。

### 2. 评估贴片干扰

若保留应变片，避开尖端高梯度区与裂纹可能经过的路径，记录贴片位置和胶层厚度。

### 3. 制备散斑与光路

尖端区域做高对比散斑，布置稳定照明，确认加载中不脱落、不局部过曝。

### 4. 标定与同步

完成视场标定，把图像时间戳与载荷、循环数对齐，设置采集频率与视场。

### 5. 解算与对照

解算位移应变场，提取塑性区与集中系数，与单点读数或标准方法交叉核对并标注不确定度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统接手的正是单点替换不了的那部分：把尖端区域铺成数万个测点的位移应变云图，0.01 像素匹配、10 mm 视场下 0.1 微米位移分辨率，塑性区尺寸、形状和应变集中系数直接从云图上量，位移场还能继续算 J 积分、应力强度因子和裂纹长度。成立条件有三条：尖端散斑加载中可追踪，标定与光路稳定，视场与像素能分辨目标梯度。边界也清楚：测的是表面场，内部应力状态与裂纹面形貌读不到；视场与可观测长度互相牵制；定量结果要与柔度法或仿真对照。值不值看输出清单：只测 CMOD 或裂纹长度，引伸计和显微镜更直接，上全场属于配置过剩；只在整体强度校核里顺带看看裂纹，多余的全场设备既占预算又添环节。真正需要塑性区形状、集中系数或复杂加载下的断裂参量时，全场的预算才花得值。

<a id="chinese-section-13"></a>

## 常见问答

### 应变片标距选 1 mm，能不能贴着尖端读？

标距缩短确实能减少平均，但 1 mm 跨过的区域仍远大于几十微米的陡升段，峰值还是会被摊平；越靠近尖端贴片干扰越大，栅丝被裂纹穿过就失效。更稳的做法是尖端留给光学全场，应变片退到旁边做辅助监测。

### 只测 CMOD 的试验，上全场是不是浪费？

清单里只有 CMOD 和据此反推的裂纹长度，引伸计就够，全场属于配置过剩。只有还想知道尖端前方应变分布、塑性区形状或复杂几何下的断裂参量时，全场的预算才说得通。

### 贴片胶和引伸计刀口会影响裂纹扩展路径吗？

会。胶层与基底改变局部刚度，刀口可能压住裂纹口改变约束，路径经过贴片或刀口时影响更直接。非均匀材料路径本就曲折，这种干扰更难从数据里剥离，关键试验宁愿不贴。

<a id="chinese-section-14"></a>

## 结语

应变片给平均值，引伸计给张开量，显微镜给长度——单点的问题不是不准，而是每样只覆盖一部分。尖端几十微米内有 0.2% 到 5% 以上的陡升，标距 1–3 mm 的平均、贴片的局部干扰、CMOD 的总量性质叠在一起，把最关键的信息滤掉了。反过来也别一律铺开：先列输出清单，只测 CMOD 或长度就守住单点，需要形状与分布时再让全场接手。

<a id="chinese-section-15"></a>

## 参考资料

[传统方法之困—DIC 技术破解裂纹尖端全场应变测量难题](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Strain gauges, extensometers and point measurement: gauge-length averaging and bonding interference at the crack tip

## Contents

- [Executive answer](#english-section-1)
- [How gauge length averages out the peak](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Bonding interference: why a gauge changes growth](#english-section-4)
- [Extensometer and CMOD: one opening value](#english-section-5)
- [Division of labour between point and field](#english-section-6)
- [Three things a field sees that a point cannot](#english-section-7)
- [Case: why a 0.2 mm plastic zone stayed invisible](#english-section-8)
- [When point measurement is still enough](#english-section-9)
- [Boundaries: what a full field cannot read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Strain gauges and extensometers are not inaccurate; they measure a quantity fracture mechanics does not need. A gauge averages over 1-3 mm while strain ahead of a fatigue crack rises from 0.2 percent to above 5 percent within tens of micrometres, and bonding alters tip stiffness. DIC samples tens of thousands of points at 0.01 pixel matching and 0.1 micrometre resolution without contact.

<a id="english-section-2"></a>

## How gauge length averages out the peak

The field ahead of a tip changes fast: before yielding it is theoretically singular, after yielding the gradient stays steep, with strain rising from 0.2 percent to above 5 percent within tens of micrometres. A gauge averages over 1-3 mm.

| Object | Sampling scale | Read | Lost |
|---|---|---|---|
| Strain gauge | 1-3 mm grid | Average strain | Tip peak |
| Extensometer | Knife-edge spacing | Crack opening | Distribution |
| Microscopy | Tip judgement | Crack length | Plastic zone |
| Point sensor | One location | Local history | Field shape |

This is a scale mismatch, not an accuracy problem. Even a 1 mm grid spans far more than the steep segment, and a precise gauge crossing the whole gradient still returns an average.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Resolve tens of micrometres | 10 mm field | Small pixel footprint |
| Displacement sensitivity | 0.01 pixel matching | 0.1 micrometre resolution |
| Full-field data | Ten-megapixel-class camera | Complete strain contour |
| Undisturbed tip | Non-contact optics | No bonding |
| Fracture parameters | Integration, extrapolation | J integral, K factor |

Configuration follows the gradient. A 10 mm field with a ten-megapixel-class camera makes 0.01 pixel matching worth 0.1 micrometre; widen the field and detail is averaged away. Field, pixel count, speckle contrast and load synchronisation must align.

<a id="english-section-4"></a>

## Bonding interference: why a gauge changes growth

A bonded gauge changes more than a reading. Grid, backing and adhesive stiffen the surface near the tip and can deflect the crack, while the patch blocks speckle. After long cycling the gauge may drift, and moving it means rebuilding the specimen.

| Source | Mechanism | Consequence |
|---|---|---|
| Local stiffening | Backing and adhesive | Path deflected |
| Blocked surface | Grid covers the tip | No optical view |
| Adhesive ageing | Long cycling | Drift or debonding |
| Fixed position | Chosen once | Rebuild to move |

<a id="english-section-5"></a>

## Extensometer and CMOD: one opening value

An extensometer spans the crack mouth and returns CMOD, and a flexibility relation turns the load-displacement record into crack length. But CMOD is an integrated total produced by the whole field ahead of the tip; inferring a distribution from it is like guessing grain layout from sack weight.

| Device | Output | Supports | Missing |
|---|---|---|---|
| Extensometer | CMOD history | Flexibility method | Strain distribution |
| Strain gauge | Averaged strain | Local trend | Peak and gradient |
| Microscopy | Length points | Rough growth rate | Plastic zone |
| Full-field DIC | Displacement, strain contours | Plastic zone, J integral | Interior data |

CMOD monitors whether a crack grows, not how strain is arranged ahead of the tip, where plastic zone size, shape and concentration factor live.

<a id="english-section-6"></a>

## Division of labour between point and field

Point tools and a full field are not rivals; the division is clear.

| Task | Point tools | Full field |
|---|---|---|
| Detect growth | CMOD or microscopy | No |
| Rough length | Flexibility method | For cycle curves |
| Fracture parameters | Flexibility calibration | Complex geometry |
| Plastic zone shape | Not possible | Required |
| Concentration factor | Not possible | Required |

Ask first what the output list holds: an opening value, a length curve, or a contour with readable shape. Buying full-field hardware and using only crack length is configuration without a matching question; bonding gauges for a 0.2 mm zone is under-configuration that later data cannot repair.

<a id="english-section-7"></a>

## Three things a field sees that a point cannot

First is spatial distribution: a contour shows where the high-strain zone sits, its size and shape; a point reports rising strain at one place. Second is the concentration factor, tip peak over far-field nominal strain, which needs the peak averaging removed. Third is asymmetry: a field captures both sides of a curved path.

<a id="english-section-8"></a>

## Case: why a 0.2 mm plastic zone stayed invisible

In a 7075 aluminium compact tension fatigue test, manual microscopy read crack length once every 5000 cycles while 3D-DIC with a five-megapixel camera at 10 Hz recorded tip position every cycle. Early plastic zone was only 0.2 mm, smaller than any 1-3 mm gauge length; DIC followed it from round to heart shaped and its J integral matched the standard method within 5 percent.

| Item | Value | Result |
|---|---|---|
| Specimen | 7075 aluminium CT | Fatigue growth |
| Acquisition | Five-megapixel, 10 Hz | Continuous 3D-DIC |
| Early zone | 0.2 mm | Gauge could not resolve |
| Evolution | Round to heart shaped | Fully recorded |
| J integral | Within 5 percent | Against standard method |

<a id="english-section-9"></a>

## When point measurement is still enough

Reverse checks matter. When only CMOD is needed, an extensometer is simpler and steadier, so a full field is excess configuration; when only final length is needed, microscopy or the flexibility method suffices. If the optical path or speckle cannot be arranged, forcing a field yields unusable images.

<a id="english-section-10"></a>

## Boundaries: what a full field cannot read

DIC reads surface displacement and strain. Interior triaxiality, crack-face closure and internal morphology stay invisible, and opaque specimens hide their path. Sub-pixel matching is precision, not absolute accuracy: speckle loss, calibration drift and distortion add error, so values need checking against a standard method or simulation.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the required outputs

Decide whether CMOD, crack length, or plastic zone is the output, then choose point tools or a full field.

### 2. Assess bonding interference

Keep gauges away from the steep region and likely crack path, and record placement and adhesive thickness.

### 3. Prepare speckle and optical path

Apply high-contrast speckle near the tip, light it stably, and check for flaking or overexposure.

### 4. Calibrate and synchronise

Calibrate the field, align image timestamps with load and cycles, and set acquisition rate and field of view.

### 5. Solve and cross-check

Solve displacement and strain, extract plastic zone and concentration factor, and compare with gauge readings or a standard method.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC answers what point measurement cannot replace: tens of thousands of points become a contour at 0.01 pixel matching and 0.1 micrometre resolution over 10 mm, so plastic zone size, shape and concentration factor are read directly and the field still feeds the J integral. Conditions are trackable tip speckle, stable calibration, a field resolving the gradient, and synchronised images. The boundary is surface-only data, field against observable length, and values needing comparison. For CMOD alone or length alone, a full-field set is excess configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a 1 mm gauge sit beside the tip?

Shortening the grid reduces averaging, but 1 mm still spans far more than tens of micrometres, so the peak stays diluted; closer bonding interferes more, and a crack crossing the grid destroys the reading.

### Is a full field wasteful for CMOD only?

Where only CMOD and derived crack length are wanted, an extensometer is enough and full-field hardware is excess configuration. The budget is justified only for strain distribution, plastic zone shape, or complex-geometry fracture parameters.

### Do adhesive and knives change the crack path?

They can. Adhesive and backing alter local stiffness, and a knife edge may constrain the crack mouth. In non-uniform materials the path is already curved, so this interference is hard to separate.

<a id="english-section-14"></a>

## Conclusion

A gauge gives an average, an extensometer an opening value, microscopy a length; each covers part of the picture. Where strain rises from 0.2 percent to above 5 percent within tens of micrometres, averaging, bonding interference and the integrated nature of CMOD filter out the key information. A full field should not be automatic either: list outputs first, keep point tools for CMOD or length.

<a id="english-section-15"></a>

## References

[Where traditional methods fail: full-field strain measurement at the crack tip](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
