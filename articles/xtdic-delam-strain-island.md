# 5 mm 应变集中岛与 30% 高出：微应变级前兆怎么从噪声里读出来

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 分层扩展前，表面应变只动几十个微应变，等看到鼓包往往已经晚了。风电叶片层合板试验里，那个直径约 5 mm、高出周围 30% 的应变集中岛是怎么被读出来的，这篇把阶段、成因和读法拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [前兆为什么只有几十个微应变](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [案例里的四个阶段](#chinese-section-4)
- [应变集中岛为什么扩大并移动](#chinese-section-5)
- [临界尺寸后的应变突降](#chinese-section-6)
- [高应变带前沿与线状高应变区](#chinese-section-7)
- [从噪声里读微应变的条件](#chinese-section-8)
- [1 Hz 采集够不够](#chinese-section-9)
- [边界：岛不等于分层](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

复合材料分层在表面留下的前兆，量级小得让人没脾气：表面应变只动几十个微应变，等看到鼓包或应变集中，分层已经长到相当尺寸。可这几十个微应变并非不可读。风电叶片层合板疲劳试验里，分层扩展前先冒出一个直径约 5 mm 的应变集中岛，岛内应变比周围高 30%；随后岛扩大、朝一侧移动，到临界尺寸后应变突然下降，试件随即断裂。要读出这套过程，靠的是两千万像素级相机加微距镜头把视场缩到几毫米，连续采集，1 Hz 即可，再加上散斑、光照与标定三处稳定。

<a id="chinese-section-2"></a>

## 前兆为什么只有几十个微应变

微应变不是小信号三个字能打发的，它小在几处：绝对值低、变化慢，还和系统误差同量级。

| 原因 | 具体表现 | 对读数的影响 |
|---|---|---|
| 绝对值低 | 分层初期表面应变变化只有几十个微应变 | 低于常规设置的显示门槛 |
| 变化以趋势为主 | 单帧差异小，随循环累积才显现 | 看单帧像噪声 |
| 与系统误差同量级 | 散斑、光照、标定漂移也在同一档 | 真假信号混在一起 |
| 现象滞后 | 明显鼓包出现在较大尺寸之后 | 看得见时窗口已收窄 |

绝对值低是第一位：几十个微应变，彩色标尺一拉宽就看不见了。麻烦的是它变化还慢，单帧之间差别很小，只有把连续多帧放在一起看趋势，才认得出。更棘手的是量级重叠：散斑不匀、光照波动、标定漂移带来的误差也在这档，处理不好会把系统偏差当成前兆。等到表面出现明显鼓包或应变集中，分层已经发展到较大尺寸，前兆最值钱的那段窗口已经过去。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 目标 | 配置 | 说明 |
|---|---|---|
| 读出几十个微应变 | 两千万像素级相机加微距，视场缩到几毫米 | 单像素覆盖小，微小变化留得下 |
| 看清岛的边界与形状 | 全场云图与合适应变标尺 | 圆形、椭圆与线状可区分 |
| 跟住岛的移动 | 连续采集，1 Hz 一类低频 | 趋势比单帧可靠 |
| 排除系统误差 | 稳定散斑、光照与标定复核 | 误差成片，会伪装成热点 |
| 看分层是否穿透 | 正反两面同步测量 | 岛是否在两侧同时出现 |

这套配置的重点不是把参数拉满。视场缩到几毫米，意味着只能盯住一小块区域，所以试验前要按预埋缺陷的位置把镜头对准。疲劳试验里 1 Hz 已经够用，分层扩展是循环累积的过程，用不着高帧率；倒是几百上千个循环里标定不能漂。散斑要均匀、光照要稳，因为几十个微应变经不起一次整体灰度跳变。

<a id="chinese-section-4"></a>

## 案例里的四个阶段

| 阶段 | 云图表现 | 数值或结果 |
|---|---|---|
| 平静期 | 表面应变场均匀 | 无明显异常 |
| 前兆 | 出现应变集中岛 | 直径约 5 mm，高出周围 30% |
| 演化 | 岛扩大并向一侧移动 | 对应分层推进 |
| 临界 | 岛内应变突然下降 | 局部刚度丧失 |
| 断裂 | 试件迅速断裂 | 记录终止 |

风电叶片制造商的试验用玻璃纤维/环氧树脂层合板，层间预埋聚四氟乙烯薄膜模拟初始分层，循环加载中以 1 Hz 采集。平静期表面看不出什么；分层要动之前，先出现直径约 5 mm 的应变集中岛，岛内应变比周围高 30%。循环继续，岛扩大并朝一侧移动，方向就是分层推进的方向。到临界尺寸，岛内应变突然下降，刚度丧失，试件随即断裂。整套记录把前兆、演化与临界三段落在了同一组云图上。

<a id="chinese-section-5"></a>

## 应变集中岛为什么扩大并移动

| 岛的行为 | 力学上对应 | 判读时注意 |
|---|---|---|
| 出现 | 分层上方应力重分布 | 位置对应分层投影 |
| 扩大 | 分层面积增大 | 边界可能比真实轮廓平缓 |
| 定向移动 | 分层尖端在一侧推进 | 移动方向比位置更可靠 |
| 形状变化 | 界面脱开形状改变 | 圆形转椭圆是常态 |

应变集中岛不是分层本身的形状，而是分层上方表层受力的投影。分层面积增大，上方需要独自承担的变形范围跟着扩大，岛就铺开；分层尖端朝一侧走，载荷传递的不对称也跟着走，岛就朝那侧偏。盯住岛的中心位置与移动方向，比只看岛的面积更有信息量。

<a id="chinese-section-6"></a>

## 临界尺寸后的应变突降

| 时刻 | 云图表现 | 力学含义 |
|---|---|---|
| 临界前 | 岛内应变维持高位 | 表层仍在承担附加变形 |
| 临界 | 岛内应变突然下降 | 分层贯通、局部刚度丧失 |
| 随后 | 试件迅速断裂 | 承载路径失效 |

应变突降是最容易被误读的一段。有人看到应变降了，以为损伤缓解了，其实恰好相反：分层长到临界尺寸后，局部刚度丧失，表层不再需要承担那么多附加变形，读数自然回落。这个回落是终点信号，不是好转信号。把它当成寿命终点标定，比当成过程量去外推更稳妥。

<a id="chinese-section-7"></a>

## 高应变带前沿与线状高应变区

| 云图形态 | 对应对象 | 作用 |
|---|---|---|
| 移动的高应变带 | 分层尖端 | 前沿位置给出扩展位置 |
| 带的前沿 | 尖端当前所在 | 连续追踪得扩展速率 |
| 线状高应变区 | 基体开裂 | 窄长、沿纤维方向 |
| 面积较大的圆形或椭圆区 | 分层 | 面内铺开、成片 |

两种形态别混。高应变带是一条会走的带，前沿位置对应分层尖端，连续追前沿能得到扩展速率；线状高应变区是基体开裂留下的痕迹，沿纤维方向、窄而长；分层本身是面积较大的圆形或椭圆形高应变区。应变集中岛出现在扩展前，是前兆；高应变带跟随尖端，是过程量；两者时间上先后相接，别拿同一个判据去套。

<a id="chinese-section-8"></a>

## 从噪声里读微应变的条件

| 条件 | 要求 | 做不到会怎样 |
|---|---|---|
| 散斑均匀 | 对比度足够，全程不脱落 | 局部匹配漂移 |
| 光照稳定 | 灰度不整体跳变 | 全表面假热点 |
| 标定不漂 | 试验前后复核 | 位移场整体偏移 |
| 视场与像素匹配 | 单像素覆盖足够小 | 微应变被空间平均 |
| 连续记录 | 看趋势而非单帧 | 分不清信号与噪声 |

五条里任缺一条，几十个微应变的前兆都读不稳。前三项管的是别造出假信号，后两项管的是别把真信号抹掉。试验之前先拍一段静态图，看同一位置在不同时刻的应变读数散不散，比事后争论有没有分层省事得多。

<a id="chinese-section-9"></a>

## 1 Hz 采集够不够

| 采集安排 | 适合观测 | 不适合 |
|---|---|---|
| 1 Hz 连续 | 疲劳循环下的前兆与扩展 | 单次加载的瞬态 |
| 多帧平均后再看 | 压低随机噪声，保趋势 | 突变时刻会被抹平 |
| 与循环数对齐 | 得到速率曲线 | 对不齐就只剩云图 |

1 Hz 在疲劳试验里够用，因为分层扩展以循环计，不靠毫秒级变化。它的价值在连续性：能覆盖几百上千个循环，把岛的出生与成长串起来。代价是时间分辨率低，不适合看单次加载的瞬态；这类问题要另配高速方案。

<a id="chinese-section-10"></a>

## 边界：岛不等于分层

岛的大小不等于分层的面积。岛是表面应变场的投影，受铺层厚度、约束和局部弯曲影响，边界会比真实分层轮廓平缓，面积也可能偏大或偏小。测到的 5 mm 与 30% 是这组试件、这套配置下的读数，换铺层、换约束都得重新看。DIC 也读不到分层在第几层、厚度方向有多深；要判穿透，得靠双面同步测量。知道这些，才不会把一个好看的岛当成全部真相。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认预埋缺陷位置

按层间预埋薄膜的位置定视场，把镜头对准预期起裂区，别一上来就拉大视场。

### 2. 制斑与布光

表面做均匀高对比度散斑，光照与曝光调稳，避免反光、过曝吃掉微应变。

### 3. 标定与对零

完成标定，固定试件与相机，先记录静态基线，确认读数的散差不掩盖前兆。

### 4. 循环加载与 1 Hz 采集

按循环加载，以 1 Hz 连续拍图，图像时间戳与循环数逐一对齐。

### 5. 读岛与追前沿

解算云图，标出岛的直径、高出比例与位置，扩大移动时追高应变带前沿，应变骤降记为终点。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里的角色，是把肉眼看不见的微应变前兆稳定记录下来：两千万像素级相机加微距镜头把视场缩到几毫米，全场云图给出岛的位置、直径与高出比例，连续采集能把扩大与移动串成过程，双面测量再补上是否穿透。成立条件有三条：散斑均匀且在循环中不脱落，光照与标定在整段试验里稳定，视场与像素匹配到能分辨几十个微应变的变化。

边界同样要说：岛的面积不等于分层面积，厚度方向的信息单面读不出。若是只看终态、只想知道有没有分层，用常规无损检测扫一遍就够，高分辨全场配置属于配置过剩；若试验只需要一个最终承载力，不做连续记录也没必要上这套设备。要不要读前兆，才是决定配置的关键。

<a id="chinese-section-13"></a>

## 常见问答

### 几十个微应变这么小，相机真能分辨吗？

能，但要条件齐。两千万像素级相机配微距、视场缩到几毫米，单像素覆盖的实际尺寸足够小；散斑、光照、标定稳住，信号才浮在噪声之上。

### 为什么岛会移动，而线状高应变区不会？

线状区是基体开裂的痕迹，沿纤维固定不变；岛是分层上方受力的投影，尖端朝哪边推进，投影就往哪边偏。

### 1 Hz 会不会漏掉分层扩展的瞬间？

单次加载的瞬态会漏，疲劳扩展不会。扩展以循环累积，1 Hz 足以记录岛的出生、扩大与移动，只要图像与循环数对齐。

<a id="chinese-section-14"></a>

## 结语

微应变级前兆的难点，不在相机不够好，而在信号和误差挤在同一条窄缝里：量级低、变化慢，还被系统偏差包着。应变集中岛提供了一个可读的抓手：直径约 5 mm、高出周围 30%，扩大与移动对应分层推进，应变骤降标出临界。读它靠视场、像素、连续记录和稳定的散斑光照标定，缺一项都可能把前兆读成噪声，或把噪声读成前兆。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# A 5 mm strain island, 30 percent higher: reading microstrain precursors above the noise

## Contents

- [Executive answer](#english-section-1)
- [Why the precursor is only tens of microstrain](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Four stages in the case](#english-section-4)
- [Why the island expands and moves](#english-section-5)
- [The strain drop after critical size](#english-section-6)
- [Band fronts versus linear high-strain zones](#english-section-7)
- [Conditions for reading microstrain through noise](#english-section-8)
- [Is 1 Hz capture enough?](#english-section-9)
- [Boundaries: the island is not the delamination](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The surface precursor of delamination is tiny: strain moves by tens of microstrain, and by the time a bulge appears the delamination already has size. Yet the signal is readable. In a wind blade laminate fatigue test, an island about 5 mm across appeared before growth, its strain 30 percent above surroundings; it expanded and moved to one side, then strain dropped suddenly at critical size before fracture. Macro optics, a few-millimetre field and 1 Hz capture make it visible.

<a id="english-section-2"></a>

## Why the precursor is only tens of microstrain

Microstrain is not merely small; it is small in several ways.

| Cause | Manifestation | Effect on reading |
|---|---|---|
| Low magnitude | Early change: tens of microstrain | Below routine threshold |
| Slow trend | Single frames differ little | Looks like noise |
| Same order as error | Speckle, lighting, drift | True and false mix |
| Delayed appearance | Bulge at sizeable area | Warning window narrows |

Tens of microstrain vanishes once the colour scale is stretched. Change is slow, so single frames look like noise; only trends across frames reveal it. Errors from speckle, lighting and calibration sit in the same range and can pass for a precursor. By the time a bulge appears, the window has closed.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Target | Configuration | Note |
|---|---|---|
| Read tens of microstrain | Twenty-megapixel-class camera, macro lens, few-millimetre field | Small pixel footprint |
| Island edge and shape | Full-field contours, suitable scale | Round, oval, linear separate |
| Island movement | Continuous capture, 1 Hz class | Trends beat single frames |
| Rule out system error | Stable speckle, lighting, calibration check | Errors come in patches |
| Penetration | Front and back together | Island on both sides? |

The point is not maximum specs. A few-millimetre field watches a small region, so aim at the embedded defect. At 1 Hz fatigue work is covered; calibration must hold for hundreds of cycles. Uniform speckle and steady lighting protect tens of microstrain from a grey shift.

<a id="english-section-4"></a>

## Four stages in the case

| Stage | Contour | Value |
|---|---|---|
| Quiet | Surface strain uniform | No visible anomaly |
| Precursor | Strain concentration island | About 5 mm, 30 percent higher |
| Evolution | Island expands, moves sideways | Matches delamination advance |
| Critical | Strain inside island drops | Local stiffness lost |
| Fracture | Specimen fails quickly | Record ends |

A wind blade manufacturer tested a glass fibre/epoxy laminate with PTFE film between plies to seed delamination, capturing at 1 Hz. Before growth, an island about 5 mm across appeared, 30 percent higher. It widened and shifted sideways as delamination advanced. At critical size strain dropped, stiffness was lost, and the specimen fractured.

<a id="english-section-5"></a>

## Why the island expands and moves

| Island behaviour | Mechanical meaning | Reading note |
|---|---|---|
| Appears | Stress redistribution above | Position matches footprint |
| Expands | Delamination area grows | Boundary softer than edge |
| Moves sideways | Tip advances on one side | Direction beats position |
| Shape change | Interface outline shifts | Round to oval normal |

The island is not the delamination but the stress projection on the ply above. As the delaminated area grows, the region the surface ply carries widens. When the tip advances on one side, the island leans that way. Centre and direction beat area alone.

<a id="english-section-6"></a>

## The strain drop after critical size

| Moment | Contour | Meaning |
|---|---|---|
| Before critical | Island strain stays high | Surface ply carries extra deformation |
| Critical | Strain drops suddenly | Interface through, stiffness lost |
| After | Specimen fractures | Load path fails |

A sudden drop is easily misread as relief. The opposite is true: at critical size local stiffness is lost, the surface ply no longer carries the extra deformation, and the reading falls. It is an end marker, not recovery. Use it to mark failure, not to extrapolate.

<a id="english-section-7"></a>

## Band fronts versus linear high-strain zones

| Contour form | Object | Role |
|---|---|---|
| Moving high-strain band | Delamination tip | Front gives position |
| Band front | Current tip | Tracking gives growth rate |
| Linear high-strain zone | Matrix cracking | Narrow, along fibres |
| Larger circular or oval zone | Delamination | Spread in plane |

Keep the forms apart. A band travels; its front marks the tip, so tracking gives growth rate. Linear zones run along fibres and indicate matrix cracking; delamination forms larger circular or oval zones. The island precedes growth, the band accompanies it.

<a id="english-section-8"></a>

## Conditions for reading microstrain through noise

| Condition | Requirement | If missed |
|---|---|---|
| Uniform speckle | Enough contrast, no flaking | Local matching drift |
| Stable lighting | No whole-field grey jump | False hot spots |
| Calibration held | Check before and after | Field offset |
| Field-pixel match | Small pixel footprint | Microstrain averaged out |
| Continuous record | Trends over frames | Mistaken for noise |

Miss one and tens of microstrain become unreliable. The first three prevent false signals, the last two keep real signals from being erased. Shoot a static baseline first and check scatter.

<a id="english-section-9"></a>

## Is 1 Hz capture enough?

| Schedule | Suits | Not for |
|---|---|---|
| 1 Hz continuous | Precursor and growth under fatigue | Single-load transients |
| Multi-frame average | Suppressing random noise | Sudden events flattened |
| Aligned with cycles | Rate curves | Only contours remain |

At 1 Hz fatigue testing is covered, because delamination grows by cycle, not by millisecond. Continuity over hundreds of cycles links birth and growth of the island. Time resolution is low, so transients need another route.

<a id="english-section-10"></a>

## Boundaries: the island is not the delamination

The island is not the delamination. It is a surface projection shaped by ply thickness, constraints and local bending, so its boundary is softer than the real outline and area may be off either way. The 5 mm and 30 percent belong to this specimen and setup. DIC cannot tell which interface or how deep; penetration needs dual-side capture.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Locate the embedded defect

Aim the field at the expected initiation zone where film sits between plies.

### 2. Prepare speckle and lighting

Apply uniform high-contrast speckle, steady lighting and exposure, avoiding glare and overexposure.

### 3. Calibrate and baseline

Calibrate, fix specimen and camera, record a static baseline, check scatter stays low.

### 4. Load and capture at 1 Hz

Load cyclically, capture continuously at 1 Hz, aligning timestamps with cycle counts.

### 5. Read island and track front

Solve contours, mark diameter, excess and position, track band fronts, log the drop as endpoint.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC records the microstrain precursor the eye cannot see: a twenty-megapixel-class camera with macro lens narrows the field to a few millimetres, contours give island position, diameter and excess, continuous capture links expansion and movement, and dual-side measurement checks penetration. Conditions: uniform speckle that survives cycling, stable lighting and calibration, and field and pixels matched to tens of microstrain.

Limits: island area is not delamination area, and thickness information is unavailable from one side. For tests needing only end state or existence, routine non-destructive testing is enough and high-resolution setup is overkill; if only final load capacity matters, continuous recording is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a camera resolve tens of microstrain?

Yes, given conditions. A twenty-megapixel-class camera over a few millimetres makes each pixel cover a small distance, and stable speckle and calibration hold the signal above noise.

### Why does the island move, but a linear zone not?

A linear zone marks matrix cracks along fibres and stays put. The island projects stress above the delamination; as the tip advances, the projection leans that way.

### Does 1 Hz miss the moment delamination grows?

It misses single-load transients, but fatigue growth accumulates over cycles. At 1 Hz the birth, expansion and movement of the island are recorded.

<a id="english-section-14"></a>

## Conclusion

The difficulty is not camera quality but a signal squeezed between low magnitude, slow change and system errors. The island offers a handle: about 5 mm, 30 percent higher, expanding and moving with growth, dropping at critical size. Field, pixels, continuous recording and stable speckle and calibration make it readable.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
