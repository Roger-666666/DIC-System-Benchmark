# 0.143 mm 与那条「不归零」的曲线，分别说明了什么？

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两个数字、两条证据，先分清口径](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [0.143 mm 怎么读出来的：标尺、统计与云图](#chinese-section-4)
- [特征点曲线怎么来的：两处鼓胀中心各设跟踪点](#chinese-section-5)
- [曲线的四段形态：上升、峰值小幅波动、放电回落、停在半空](#chinese-section-6)
- [「不归零」意味着什么：回弹是部分的，残余留在壳体里](#chinese-section-7)
- [曲线与云图互证的读法（峰值位置与高值区对应）](#chinese-section-8)
- [与蓝光侧静置偏差的对照（0.06 mm，口径不同各按各读，只一句对照）](#chinese-section-9)
- [常见误读：把 0.143 当静置形貌偏差、把小幅波动当失效、把残余当可忽略](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

电芯充放电测试的输出很多，真正扛结论的是两个：一个数、一条线。数是动态加载过程 Z 向最大位移约 0.143 mm，由三维全局位移云图标尺与统计结果给出，回答「鼓到什么量级」；线是两处鼓胀中心特征点的位移曲线——持续上升、峰值后小幅波动、放电回落、停在半空，回答「回不回得去」。停在半空本身就是结论：电芯产生了不可逆残余鼓胀变形。本文把两个输出的口径、读法与常见误读拆开，并给蓝光侧静置偏差一句对照。

<a id="chinese-section-2"></a>

## 两个数字、两条证据，先分清口径

同一台电芯、同一轮循环，会拿到两个看起来相近的数：动态 Z 向最大位移约 0.143 mm，静置形貌偏差最大值约 0.06 mm。先别急着比大小——口径不同，各按各的读。0.143 mm 是 DIC 在加载过程中读出的 Z 向位移峰值，来自云图标尺与统计结果；0.06 mm 是蓝光侧静置状态下相对初始基准的形貌偏差最大值，本篇只作一句对照，细节归扫描系列。证据链也不同：一个长在时序曲线峰值上，一个长在静置节点的模型比对上。

| 项目 | Z 向最大位移 0.143 mm | 静置形貌偏差 0.06 mm |
| --- | --- | --- |
| 来源 | XTDIC-12M 云图标尺与统计 | 蓝光扫描模型比对 |
| 读数状态 | 动态加载过程中 | 静置节点上 |
| 载体 | 特征点曲线与位移云图 | 三维形貌偏差云图 |
| 读法 | 峰值量级 | 静置偏差最大值 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应能力 | 本案例体现 |
| --- | --- | --- |
| 加载全程覆盖 | 非接触追踪表面散斑 | 充放电循环连续采集 |
| Z 向变形量化 | 位移统计与标尺 | 最大位移约 0.143 mm |
| 鼓胀位置跟踪 | 特征点跟踪 | 两处鼓胀中心各设一点 |
| 回零判别 | 曲线与零位基准比对 | 放电后不归零 |
| 多形态输出 | 云图、曲线、三维视图 | 全过程可回放 |

这套输出的主角是 XTDIC-12M 三维全场应变测量系统，分析充放电过程 Z 向变形，输出 Z 向位移左相机色谱云图、Z 位移 3D 全局色谱云图与特征点变化曲线。本篇聚焦后两类输出的读法——数值怎么读出来、曲线怎么判形态。

<a id="chinese-section-4"></a>

## 0.143 mm 怎么读出来的：标尺、统计与云图

这个数立得住，靠三个来源叠在一起。第一是标尺：色谱标尺把颜色映射成位移数值，高值颜色对应多少量一目了然。第二是统计：软件对全场位移做统计，最大值取自统计结果，不是肉眼从云图上估的。第三是三维全局位移云图：平面云图立起来，中部向上隆起的空间形态直接可见，最大位移在哪、铺在哪一带，图自己会说话。

读的时候留两点。其一，0.143 mm 是动态加载过程的峰值——充电还在进行、壳体正鼓着时读到的数，不是放电结束后的静置值。其二，它是 Z 向单方向位移，不是空间总变形，其他方向不在这个数里。

<a id="chinese-section-5"></a>

## 特征点曲线怎么来的：两处鼓胀中心各设跟踪点

云图给空间，曲线给时间。做法是在两处鼓胀中心分别设置跟踪特征点，由软件逐帧记录两点的 Z 向位移，随充放电进程连成曲线。选点有讲究：必须落在高值中心——那里位移最大，最能代表鼓胀主体；设在边角或极耳周边，曲线低平得多，读不出主体。

两条曲线各认一处中心，合起来是一套判断材料：两处中心是否同步发育、峰值量级是否相当、回落节奏是否一致，都由这对曲线作答。曲线上任一时刻的值，都能回到当时的云图上找到对应位置——这是后面互证读法的底子。

<a id="chinese-section-6"></a>

## 曲线的四段形态：上升、峰值小幅波动、放电回落、停在半空

把特征点曲线从头到尾读一遍，形态分四段。

| 段落 | 曲线表现 | 读法 |
| --- | --- | --- |
| 充电上升段 | 位移随充电进程持续上升 | 鼓胀主体在发育 |
| 峰值段 | 达到峰值后出现小幅波动 | 位移到顶，附近有起伏 |
| 放电回落段 | 位移逐步回落 | 回弹开始 |
| 结束段 | 停在半空，不归零 | 残余留在壳体里 |

四段各说各的事。上升段的走势反映鼓胀随充电推进的节奏；峰值段的小幅波动是峰值附近的起伏，不代表失效，也不代表测量异常；放电回落段是壳体把弹性部分还回去；结束段的高度才是重点——它没有回到初始零位移基准，下一节细说。

<a id="chinese-section-7"></a>

## 「不归零」意味着什么：回弹是部分的，残余留在壳体里

曲线停在半空，翻译成结构语言：放电结束后特征点 Z 向位移无法回归至初始零位移基准，回弹是部分的，不是完全的。若鼓胀纯弹性，曲线会落回零位；停在半空说明有一层变形留在了壳体里、回不去。结论随之成立：电芯产生了不可逆残余鼓胀变形。

| 视角 | 工程含义 |
| --- | --- |
| 几何基准 | 一轮循环后壳体几何已不同于初始状态 |
| 可逆性 | 回弹只覆盖部分变形，残余不可逆 |
| 后续循环 | 残余会带入下一轮循环的起点 |
| 数据角色 | 曲线直接回答「回不回得去」 |

分寸也要讲清楚：这个结论说到「不可逆残余鼓胀存在」为止。残余位移能支撑什么判据、支撑不了什么判据，见常见问答，不越数据替结论说话。

<a id="chinese-section-8"></a>

## 曲线与云图互证的读法（峰值位置与高值区对应）

曲线与云图不是两套孤立输出，互证的读法分三步。

| 证据 | 来源 | 回答的问题 |
| --- | --- | --- |
| 位移云图 | XTDIC 逐帧输出 | 高值区在哪、怎么扩 |
| 特征点曲线 | 两处中心跟踪点 | 量级多大、回不回零 |
| 静置偏差 | 蓝光侧关键节点 | 静置形貌差多少 |

第一步，定位互证：曲线峰值时刻对应的云图上，高值区位置应当落在特征点所在的两处中心——峰值位置与高值区对应得上。第二步，量级互证：曲线峰值读数与云图标尺、统计给出的 0.143 mm 同源，两条路径指向同一个数。第三步，残余互证：曲线停在半空，云图放电后仍留高值区，同一件事的两种表达。三条都通，读法才算闭环。

<a id="chinese-section-9"></a>

## 与蓝光侧静置偏差的对照（0.06 mm，口径不同各按各读，只一句对照）

对照只有一句：蓝光侧静置状态下形貌偏差最大值约 0.06 mm，与本篇 0.143 mm 口径不同——一个在加载中读，一个在静置后读，各按各的口径，不做大小比较。互证的角色不变：放电完成后蓝光比对云图未恢复基准，与特征点曲线停在半空指向同一结论——不可逆残余鼓胀。两套数据互证，落点仍在 XTDIC 动态侧。

<a id="chinese-section-10"></a>

## 常见误读：把 0.143 当静置形貌偏差、把小幅波动当失效、把残余当可忽略

| 常见误读 | 正确口径 |
| --- | --- |
| 把 0.143 mm 当静置形貌偏差 | 它是动态加载 Z 向峰值；静置偏差约 0.06 mm，另一条证据链 |
| 把峰值小幅波动当失效征兆 | 波动是峰值附近的起伏，不构成失效判定 |
| 把残余位移当可忽略的零头 | 不归零即不可逆残余鼓胀，是正经结论 |
| 把曲线当精度指标 | 曲线给的是位移量级与形态，不是测量精度 |

三条误读展开说。其一，0.143 mm 是加载过程中的峰值，静置形貌偏差是另一个数、另一条证据链，口径混用会让后续比较全乱。其二，小幅波动只说明峰值附近位移有起伏，案例没有给出失效判定信息，别替数据下结论。其三，「停在半空」恰是这条曲线最有价值的部分——残余鼓胀是核心发现，把它当误差忽略，等于把结论扔了。

<a id="chinese-section-11"></a>

## 试验实施流程

### 表面散斑制备与视场确认

散斑对比度与分布密度决定追踪质量；视场罩住整面，边角与极耳不出画——后面特征点要设在高值中心，视场先把地盘留够。

### 双目标定与参考帧建立

采集前完成双目标定；参考帧取充电初始状态，零位基准从这一帧起算。曲线将来「归不归零」，全看这一帧立得稳不稳。

### 充放电工况与采集同步

充放电与 DIC 采集同步运行，连续采集不中断；工况切换点留档，曲线才能按充电、放电分段判读。

### 云图与特征点曲线处理

解算各帧 Z 向位移，输出左相机色谱云图与 3D 全局色谱云图；在两处鼓胀中心设跟踪点生成曲线，结合标尺与统计读出 Z 向最大位移约 0.143 mm。

### 与蓝光侧结果互证及交付

关键静置节点安排蓝光扫描，只作口径对照与残余互证；交付云图、三维模型、曲线、表格与视频。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把 XTDIC-12M 放进电芯鼓胀测试，它的价值按四层摆清楚。

能做什么：把输出读成结论——曲线与云图把峰值量级、峰值位置、回零与否一并给出，0.143 mm 与「不归零」都出自这条链路，动态鼓胀全过程可回放。

成立条件：特征点落在高值中心上；标尺与统计口径统一，云图颜色对齐标尺；参考帧在变形发生前建立；采集与充放电工况同步做实。

边界：它给出位移量级与曲线形态，不给出测量精度、失效判定与寿命结论；残余鼓胀只说到「存在不可逆残余」为止，静置节点的绝对几何形貌由蓝光侧补足。

什么时候属于配置过剩：只需要某个静置节点的最大偏差，量具更直接；不关心峰值时刻与回零形态，单点位移计就够——曲线与云图的判读价值用不上时，就是多余投入。

<a id="chinese-section-13"></a>

## 常见问答

### 0.143 mm 是不是测量精度指标？

不是。它是动态加载过程的 Z 向最大位移，来自三维全局位移云图标尺与统计结果，描述的是被测电芯的鼓胀量级；测量精度是另一套标定与评价话题，本案例未给出。

### 峰值后的小幅波动要不要紧？

数据不支撑「要紧」或「不要紧」的判定。它只是峰值附近的起伏，属于曲线形态的一部分；下失效结论需要失效判据，这条曲线本身给不了。

### 残余位移能不能当寿命判据？

不能单独当。它说明一轮充放电循环后存在不可逆残余鼓胀，是重要的过程证据；但寿命结论需要多轮循环数据与失效判据，单轮曲线支撑不了这种外推。

<a id="chinese-section-14"></a>

## 结语

0.143 mm 与那条不归零的曲线，是同一套数据里分工不同的两个出口：一个把鼓胀量级钉在数上，一个把「回弹是部分的」钉在线上。读的时候分清口径、对上位置、守住分寸——数值不替精度说话，波动不替失效说话，残余不替寿命说话。三个「不替」守住，这两个输出才各归各位；再加上蓝光侧静置偏差的一句对照，这件事才算读完整。

<a id="chinese-section-15"></a>

## 参考资料

[XTDIC 高温应用资料](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC技术与蓝光3D扫描联合测试新能源汽车动力电池充放电变形](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# What Does 0.143 mm Mean, and What Does the Curve That Never Returns to Zero Tell Us?

## Contents

- [Executive answer](#english-section-1)
- [Two numbers, two chains: definitions first](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How 0.143 mm is read: scale bar, statistics, map](#english-section-4)
- [Where the curves come from: one point per centre](#english-section-5)
- [Four stages of the curve](#english-section-6)
- [What not returning to zero means](#english-section-7)
- [Reading curves against maps](#english-section-8)
- [One-line blue-light comparison](#english-section-9)
- [Common misreadings](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Two outputs carry the conclusions of this test: a number and a curve. The number is the peak Z-displacement under dynamic loading, about 0.143 mm, read from the 3D global displacement map scale bar and statistics — it answers how much the cell bulges. The curve is the feature-point displacement at the two bulge centres — climbing, wavering slightly after the peak, falling back in discharge, then hanging mid-air. The hang itself is the conclusion: irreversible residual swelling. This piece sorts out the definitions, the reading method and the misreadings, with a one-line blue-light comparison.

<a id="english-section-2"></a>

## Two numbers, two chains: definitions first

One cell, one cycle, two similar-looking numbers: peak dynamic Z-displacement about 0.143 mm, peak static form deviation about 0.06 mm. Read each on its own terms — one is read during loading, the other at a static node; one grows on a time-series curve, the other on model comparison against the initial datum. Details of the blue-light side stay with the scanning series.

| Item | Z peak 0.143 mm | Static deviation 0.06 mm |
| --- | --- | --- |
| Source | Scale bar and statistics | Blue-light comparison |
| State | During loading | At a static node |
| Carrier | Curve and map | Deviation map |
| Reading | Peak magnitude | Peak static deviation |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | In this case |
| --- | --- | --- |
| Full-cycle coverage | Speckle tracking | Continuous acquisition |
| Z quantification | Scale bar statistics | Peak 0.143 mm |
| Position tracking | Feature points | One per centre |
| Zero check | Curve vs datum | Falls short |
| Output forms | Maps, curves, views | Replayable |

The core tool is the XTDIC-12M full-field strain system analysing Z-deformation through the cycle, outputting the left-camera Z-displacement map, the 3D global map and feature-point curves. This piece focuses on reading the latter two.

<a id="english-section-4"></a>

## How 0.143 mm is read: scale bar, statistics, map

The number stands on three sources. The scale bar maps colours to displacement values, so any high-value colour reads directly into a quantity. Statistics give the field-wide maximum — not estimated by eye. The 3D global map lifts the flat map into space, showing the upward bulge of the mid-cell and where the peak sits. Two cautions: 0.143 mm is read during loading, not after discharge; and it is a single-direction Z value, not total spatial deformation.

<a id="english-section-5"></a>

## Where the curves come from: one point per centre

Maps give space, curves give time. One tracking point sits at each bulge centre; the software records their Z-displacement frame by frame into curves. Placement matters: points on the high-value centres represent the main swelling; at corners or tabs the curves would run low and flat. Together the two curves show whether the centres developed in step, whether peaks match, whether fallback rhythms agree. Any value on a curve traces back to the map at that moment.

<a id="english-section-6"></a>

## Four stages of the curve

| Stage | Behaviour | Reading |
| --- | --- | --- |
| Charging rise | Climbs steadily | Swelling developing |
| Peak stage | Small fluctuation | Topped out, wavering |
| Discharge fallback | Falls back step by step | Rebound under way |
| End stage | Hangs mid-air | Residual stays |

Each stage speaks for itself: the rise shows the pace of swelling; the fluctuation is neither failure nor anomaly; the fallback is the elastic part handed back; the end-stage height is the point — it never returns to the initial zero datum.

<a id="english-section-7"></a>

## What not returning to zero means

The mid-air hang translates into structural language: after discharge the feature-point Z-displacement fails to return to the initial zero datum — rebound is partial. Purely elastic swelling would bring the curve back to zero; hanging means a layer of deformation stayed in the housing. Hence: irreversible residual swelling.

| Perspective | Meaning |
| --- | --- |
| Geometric datum | Housing geometry differs after one cycle |
| Reversibility | Residual is irreversible |
| Next cycle | Residual carries into the next start |
| Data role | Answers whether deformation returns |

Keep the proportion: the conclusion stops at existence; what the residual can and cannot support belongs to the FAQ below.

<a id="english-section-8"></a>

## Reading curves against maps

Cross-checking runs in three steps. Position: at the curve peak, the map high-value zones sit where the feature points are. Magnitude: the curve peak and the 0.143 mm from scale bar and statistics share one source. Residual: the mid-air curve and the map keeping high-value zones after discharge say the same thing.

| Evidence | Source | Answers |
| --- | --- | --- |
| Displacement map | XTDIC, frame by frame | Where zones are |
| Feature-point curve | Two centres | Magnitude, zero check |
| Static deviation | Blue-light nodes | Static form |

<a id="english-section-9"></a>

## One-line blue-light comparison

One line: the peak static form deviation from blue-light scanning is about 0.06 mm — a different definition from 0.143 mm, one read during loading, the other after; no size comparison. The role stays: after discharge the blue-light map keeps its deviation zone, corroborating the irreversible residual swelling. The two datasets cross-check, with the dynamic side in focus.

<a id="english-section-10"></a>

## Common misreadings

| Misreading | Correct reading |
| --- | --- |
| 0.143 as static deviation | It is the loading peak; static deviation is 0.06 mm |
| Fluctuation as failure | A minor wavering, not a verdict |
| Residual as negligible | The mid-air hang is the core finding |
| Curve as accuracy | It gives magnitude and shape |

Three notes. Mixing the definitions ruins later comparisons. The fluctuation carries no failure information; do not conclude on the data's behalf. The mid-air hang is the most valuable part of the curve — writing it off as error throws the conclusion away.

<a id="english-section-11"></a>

## Test implementation workflow

### Speckle and field of view

Contrast and density decide tracking quality; the view covers the whole face including corners and tabs — the feature points will sit on high-value centres.

### Calibration and reference frame

Stereo calibration precedes acquisition; the zero datum starts from the initial charge frame — whether the curve later returns to zero depends on it.

### Cycling synchronisation

Cycling and acquisition run in step without interruption; switch timestamps are logged for curve segmentation.

### Maps and curves

Per-frame Z-displacement is solved into both maps; tracking points at the two centres generate curves, and the scale bar yields the peak of about 0.143 mm.

### Cross-checking and delivery

Blue-light scanning at key static nodes for the one-line comparison and residual corroboration; deliverables include maps, models, curves, tables and videos.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Four layers. What it does: curve and map together deliver peak magnitude, peak position and return-to-zero; the whole process stays replayable. Conditions: feature points on high-value centres; one definition for scale bar and statistics; the reference frame precedes deformation; acquisition truly synchronised. Boundary: it gives magnitude and shape, not accuracy, failure verdicts or life conclusions; the residual finding stops at existence; static geometry comes from the blue-light side. When excessive: if only a static-node peak matters, gauges are more direct; if peak timing and zero shape are irrelevant, single-point sensors suffice — when curve and map reading goes unused, the setup is a redundant investment.

<a id="english-section-13"></a>

## Frequently asked questions

### Is 0.143 mm a measurement accuracy figure?

No. It is the peak Z-displacement under loading, from the map scale bar and statistics; it describes the swelling magnitude, not instrument accuracy.

### Should the fluctuation near the peak be a concern?

The data supports neither answer. It is a minor wavering near the peak; a failure conclusion needs criteria this curve cannot supply.

### Can residual displacement serve as a life criterion?

Not on its own. It shows irreversible residual swelling after one cycle; life conclusions need multi-cycle data and failure criteria.

<a id="english-section-14"></a>

## Conclusion

The number pins down the magnitude; the curve pins down that rebound is only partial. Read with definitions sorted, positions matched and proportions kept — the number does not speak for accuracy, the fluctuation not for failure, the residual not for life. Add the one-line blue-light comparison, and the swelling account is complete.

<a id="english-section-15"></a>

## References

[XTDIC high-temperature application](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC and blue-light 3D scanning for EV battery charge-discharge deformation](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>
