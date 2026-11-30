# 电芯充放电变形为什么要「看过程」而不只「看结果」：XTDIC 与蓝光扫描各补一半证据

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [末态测量为什么不够](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [两套证据的分工](#chinese-section-4)
- [输出一：位移与应变时序](#chinese-section-5)
- [输出二：两处鼓胀中心的演化](#chinese-section-6)
- [输出三：特征点曲线](#chinese-section-7)
- [输出四：残余鼓胀](#chinese-section-8)
- [非均匀性：边角与极耳](#chinese-section-9)
- [与蓝光侧互证](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

电芯在充放电循环里鼓胀，关系到电池包结构设计、密封可靠性与安全评估。难点在于鼓胀是随充放电不断演化的过程：哪里先鼓、怎么扩散、放电后能不能回去，答案都在过程里，单次测量拿不到。

XTDIC-12M 三维全场应变测量系统管动态侧，连续采集充放电全过程，给出 Z 向位移与应变时序、两处鼓胀中心从萌生到融合的演化、特征点曲线与放电后不归零的残余位移；蓝光三维扫描管静态侧，在关键静置节点给出完整三维形貌与尺寸偏差，互证动态结果。动态过程 Z 向最大位移约 0.143 mm，静置形貌偏差最大值约 0.06 mm。方案不引入额外约束，输出云图、三维模型、曲线、表格与视频，供电芯结构优化、失效机理研究与仿真对标取用。

<a id="chinese-section-2"></a>

## 末态测量为什么不够

传统单点方案很难拿到电芯完整全场动态变形信息，卡点有三个。

点替代不了场。鼓胀高度非均匀：中部两处先鼓，边角与极耳周边几乎不动。单点读数要么低估变形，要么把局部当整体。

末态替代不了路径。初期位移低、中段爬升、后期两处中心融合、放电后回落不清零——这条路径本身就是数据。只测最终形状，萌生位置、扩散方向、峰值时刻全部丢失。

接触会干扰对象。壳体薄，粘贴传感器或夹持装置会引入额外约束。非接触光学测量绕开这一层：DIC 追踪表面散斑，蓝光扫描重建表面，都不碰工件。

正确的问法是「过程怎么长的」，不是「最后鼓了多少」。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应能力 | 本案例体现 |
| --- | --- | --- |
| 全过程动态采集 | 非接触追踪表面散斑 | 充放电全程覆盖 |
| 位移与应变时序 | 三维全场应变测量 | Z 向位移云图按时序展开 |
| 鼓胀空间定位 | 全场空间分辨 | 中部两处独立高值中心 |
| 量级量化 | 位移统计与标尺 | Z 向最大位移约 0.143 mm |
| 残余变形判别 | 放电后回零校验 | 特征点回落但不归零 |

动态侧：制斑、建立参考帧后随充放电连续采集，实时解算位移与应变，输出 Z 向位移左相机色谱云图、Z 位移 3D 全局色谱云图与特征点变化曲线。静态侧是另一套手段（XTOM 蓝光三维扫描仪），在关键静置节点重建完整三维模型，细节归扫描系列。

<a id="chinese-section-4"></a>

## 两套证据的分工

| 维度 | DIC 动态侧 | 蓝光静态侧 |
| --- | --- | --- |
| 回答的问题 | 变形怎么发展 | 某时刻长什么样 |
| 数据形态 | 位移应变时序分布 | 关键节点三维模型 |
| 时间分辨率 | 连续覆盖全程 | 离散取静置节点 |
| 量化输出 | Z 向峰值约 0.143 mm | 静置偏差约 0.06 mm |
| 互证角色 | 给出演化路径 | 校核位置与形貌 |

分工的关键在「互证」。空间上，DIC 的两处鼓胀中心与蓝光高偏差区位置完全吻合，指向同一结论：鼓胀起源于中部局部，不是整体均匀膨胀。时间上，DIC 曲线放电后不归零，蓝光云图仍留偏差区，残余鼓胀被双方确认。一套说「我看见了」，另一套说「位置一致」——这才是互证。

<a id="chinese-section-5"></a>

## 输出一：位移与应变时序

DIC 的第一件事，是把全场位移与应变随充电进程按时序铺开。

采集是连续的：云图一帧接一帧更新，每帧都是当时表面的完整位移分布，形成一条可回放的演化记录——何时开始动、哪里动得快、何时停住。应变场同步可得：位移说「表面到哪里去了」，应变说「各处变形多剧烈」，高应变区往往是失效萌生的候选位置，对失效机理研究比单一位移峰值更有信息量。

| 问题 | 读法 | 对应输出 |
| --- | --- | --- |
| 变形何时明显 | 逐帧比对色带 | 位移云图序列 |
| 往哪个方向扩展 | 高值区边界推移 | 各帧高值区位置 |
| 量级到什么程度 | 标尺与统计 | Z 向最大位移约 0.143 mm |
| 哪些区域剧烈 | 应变高值区 | 应变时序分布 |

<a id="chinese-section-6"></a>

## 输出二：两处鼓胀中心的演化

按时间轴读云图：

| 阶段 | 云图表现 | 支撑的说法 |
| --- | --- | --- |
| 充电初期 | 位移低，蓝紫色为主 | 鼓胀微弱 |
| 充电中段 | 两处相互独立的高值中心 | 从局部位置萌生 |
| 扩散推进 | 高值区由中心向四周扩散 | 影响范围扩大 |
| 边角与极耳周边 | 始终蓝、青色低位移 | 鼓胀程度显著更低 |
| 充电后期 | 两处中心扩张并连通融合 | 中部形成连续高变形带 |

三个读图要点。其一，「两处相互独立」是空间事实：两个位置各自发育、后期才连成一片——加强筋、密封结构、模组固定面对的是两个局部变形源。其二，边角与极耳周边全程低位移，说明刚性分布不均或边界约束起了作用，中部才是结构上最「松」的区域。其三，3D 全局色谱云图把平面云图立起来，中部向上隆起的空间形态直接可见。

<a id="chinese-section-7"></a>

## 输出三：特征点曲线

云图给空间，曲线给时间。在两处鼓胀中心分别设跟踪特征点，记录其 Z 向位移：充电进程里持续上升，达到峰值后出现小幅波动；进入放电阶段逐步回落，但无法回归至初始零位移基准。

曲线把「峰值」和「回落」都量化了。峰值配合标尺与统计，给出动态加载 Z 向最大位移约 0.143 mm；回落段暴露一个关键事实——回弹是部分的，不是完全的。曲线回零说明鼓胀纯弹性，停在半空说明有一层塑性或结构性变形留在壳体里。两条曲线的斜率、峰值、回落幅度是否一致，也是判断两处中心发育是否同步的依据。

<a id="chinese-section-8"></a>

## 输出四：残余鼓胀

放电结束后，云图和曲线给出同向证据：特征点 Z 向位移回落但不回归零位基准；与蓝光扫描的比对显示放电后仍存在明显偏差区，位置与充电时的高值区对应。结论是电芯产生了不可逆残余鼓胀变形。

对单体电芯，这一轮循环已改变壳体几何基准；对成组模组，各电芯残余变形不一致会累积成界面应力，挤压极耳、顶盖与密封结构。末态减初态谁都会算，但「回弹了多少、卡在哪里」只有曲线和云图能说清。

<a id="chinese-section-9"></a>

## 非均匀性：边角与极耳

| 区域 | 云图表现 | 结构含义 |
| --- | --- | --- |
| 电芯中部两处 | 高值中心，后期融合 | 主要变形源所在 |
| 高值区外围 | 色带由高向低过渡 | 变形扩散通道 |
| 边角 | 持续蓝、青色 | 刚性或约束更强 |
| 极耳周边 | 持续低位移区间 | 局部结构抑制变形 |

非均匀性否定了「均匀膨胀」假设：按均匀膨胀做间隙设计，中部变形会超预留量；处处按最大值预留，边角空间又被浪费。全场数据摆出真实分布，设计才有依据。这也是单点方案的短板——点测不出「哪里不鼓」，而「哪里不鼓」也是设计输入。

<a id="chinese-section-10"></a>

## 与蓝光侧互证

蓝光扫描承担静态侧验证，说三点。位置：多时刻形貌比对显示高偏差区集中在中部两处，与 DIC 鼓胀中心高度对应。量级：静置形貌偏差最大值约 0.06 mm 与动态 0.143 mm 口径不同，各按各的读。残余：放电后蓝光云图中部高偏差区面积与强度明显降低，但未恢复基准绿色，与曲线不归零相互印证。

| 互证维度 | DIC 侧证据 | 蓝光侧证据 | 共同结论 |
| --- | --- | --- | --- |
| 起源位置 | 两处鼓胀中心 | 中部两处高偏差区 | 局部萌生，非均匀膨胀 |
| 残余变形 | 曲线不归零 | 偏差区未回基准绿 | 不可逆残余鼓胀 |
| 量级 | 动态 Z 向峰值约 0.143 mm | 静置偏差最大值约 0.06 mm | 不同口径，各按各的读 |

互证的意义不是多一台设备，而是把「看见了什么」变成「被独立确认了」。对做仿真标定的团队，两条证据链的一致性本身就是可信度。

<a id="chinese-section-11"></a>

## 试验实施流程

### 表面散斑制备与视场确认

表面清洁后制备散斑，对比度与分布密度决定追踪质量；视场罩住整面，边角与极耳不能出画。

### 双目标定与参考帧建立

采集前完成双目标定；以充电初始状态建立参考帧——趁壳体还没明显鼓胀时做，否则早期变形会被算丢。

### 充放电工况与采集同步

充放电装置与 DIC 采集同步运行，全程连续采集；工况切换时间点留档，曲线分段才对得上。

### 云图与特征点曲线处理

软件解算各帧位移与应变，输出左相机 Z 向位移色谱云图与 3D 全局色谱云图；在两处中心布置特征点，结合标尺统计给出 Z 向最大位移约 0.143 mm。

### 与蓝光侧结果互证及交付

关键静置节点安排蓝光扫描，从位置、量级、残余互证；交付云图、三维模型、曲线、表格与视频。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

能做什么：XTDIC-12M 在电芯充放电测试中动态连续采集壳体全场位移与应变，输出色谱云图、三维变形视图与时序曲线，还原动态鼓胀全过程——两处中心的萌生、扩散与融合，边角与极耳的低位移区间，峰值后小幅波动与放电回落不归零的曲线形态。

成立条件：散斑质量要够，制斑均匀、对比度足；视场覆盖整面，边角不出画；充放电与采集同步做实，切换点可追溯；参考帧取在变形发生之前。

边界：它给的是位移与应变时序场，不是绝对几何形貌——静置节点的三维模型与尺寸偏差由蓝光侧补足；案例没有给出安全或合格结论，判定靠设计输入与判据；云图色彩是相对标尺的映射，跨批次比较要对齐标尺。

什么时候属于配置过剩：只关心末态总变形量、不关心路径，量具更直接；只需少数指定位置位移，单点传感器就够；电芯刚性极高、变形淹没在噪声里，全场分辨率优势体现不出来；没有散斑条件或视场摆不开，光学方案无从谈起。「过程＋全场＋非接触」同时成立时这套配置才有价值，缺一条就该重新掂量。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么一定要测「过程」，末态测量不够用吗？

不够。萌生位置、扩散方向、峰值时刻、回弹幅度都在过程里。残余鼓胀判别、两处中心的融合时序，只有连续数据能给出。

### 0.143 mm 和 0.06 mm 是同一个数吗？

不是。0.143 mm 是动态加载过程 Z 向最大位移，由 DIC 云图标尺与统计给出；0.06 mm 是静置形貌偏差最大值，来自蓝光扫描相对初始基准模型的比对。一个在加载中、一个在静置后，口径不同。

### 蓝光扫描能不能替代 DIC？

不能互相替代，只能互证。DIC 擅长充放电工况下的全场动态连续监测，蓝光扫描擅长关键静置节点的形貌与尺寸偏差。只要一边不要，都是砍掉一半证据。

<a id="chinese-section-14"></a>

## 结语

电芯充放电变形的难点不在「测到」，而在「测全」：空间全场、时间全程、不被测量干扰。XTDIC-12M 把过程测全——两处中心怎么萌生、扩散、融合，曲线怎么爬升、回落、停在半空；蓝光扫描把状态测实——关键节点的形貌与偏差，位置吻合、残余一致。两条证据链合上，鼓胀才有完整交代，结构优化、失效机理研究与仿真对标拿到的才不是碎片。

<a id="chinese-section-15"></a>

## 参考资料

[XTDIC 高温应用资料](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC技术与蓝光3D扫描联合测试新能源汽车动力电池充放电变形](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Why Battery Charge-Discharge Deformation Needs the Process, Not Just the Result

## Contents

- [Executive answer](#english-section-1)
- [Why the end state is not enough](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How the two datasets divide the work](#english-section-4)
- [Output one: displacement and strain history](#english-section-5)
- [Output two: evolution of two bulge centres](#english-section-6)
- [Output three: feature-point curves](#english-section-7)
- [Output four: residual swelling](#english-section-8)
- [Non-uniformity: corners and tabs](#english-section-9)
- [Cross-checking with the blue-light side](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

EV cells swell during charge-discharge cycling, affecting pack structural design, sealing and safety assessment. Swelling is a process: where it starts, how it spreads, whether it comes back. A single measurement cannot reach those answers.

XTDIC-12M covers the dynamic side: continuous acquisition over the cycle, time-resolved Z-displacement and strain, two bulge centres evolving from onset to merging, and residual displacement failing to return to zero. Blue-light scanning covers the static side: 3D form and deviation at key nodes. Peak dynamic Z-displacement is about 0.143 mm; peak static form deviation about 0.06 mm. It adds no constraint and delivers maps, models, curves and videos.

<a id="english-section-2"></a>

## Why the end state is not enough

Single-point schemes struggle to capture full-field dynamic deformation.

A point cannot stand in for a field. Swelling is non-uniform: two central spots bulge first while corners and tabs barely move.

An end state cannot stand in for a path. Low displacement early, a climb mid-charge, two centres merging late, a partial fallback — the path itself is the data.

Contact interferes: once sensors or clamps add constraint, a thin housing deforms differently. DIC tracks speckle; blue-light scanning rebuilds the surface — neither touches the cell.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | In this case |
| --- | --- | --- |
| Continuous acquisition | Speckle tracking | Whole cycle |
| Field history | Full-field strain | Maps over time |
| Localisation | Full-field resolution | Two centres |
| Magnitude | Scale bar statistics | Z peak 0.143 mm |
| Residual check | Return-to-zero | Falls short |

The dynamic side: after speckling and referencing, acquisition runs continuously, returning the left-camera Z-displacement map, the 3D global map and feature-point curves. The static side is a separate technique (the XTOM blue-light 3D scanner) rebuilding a model at key nodes.

<a id="english-section-4"></a>

## How the two datasets divide the work

| Aspect | DIC dynamic side | Blue-light static side |
| --- | --- | --- |
| Question | How it develops | What an instant shows |
| Data form | Time-resolved fields | 3D models |
| Temporal resolution | Continuous | At static nodes |
| Quantified output | Z peak 0.143 mm | Static deviation 0.06 mm |
| Role in cross-check | Supplies the path | Position and form |

Spatially, the two bulge centres coincide with the high-deviation zones found by blue-light scanning — swelling originates locally mid-cell, not uniformly. Temporally, curves fail to return to zero while blue-light maps keep a deviation zone.

<a id="english-section-5"></a>

## Output one: displacement and strain history

Acquisition is continuous: frame after frame the map updates into a replayable record. Strain comes alongside: high-strain zones are failure-onset candidates.

| Question | Reading | Output |
| --- | --- | --- |
| When it shows | Colour bands | Map sequence |
| Which direction | Zone boundaries | Zone positions |
| What magnitude | Scale bar statistics | Z peak 0.143 mm |
| Hard regions | Strain highs | Strain map |

<a id="english-section-6"></a>

## Output two: evolution of two bulge centres

The most distinctive finding, read along the timeline:

| Stage | Map appearance | Statement |
| --- | --- | --- |
| Early charging | Low, blue-violet | Weak |
| Mid charging | Two centres | Local onset |
| Spreading | Zones expand | Area growing |
| Corners and tabs | Blue-cyan bands | Less bulging |
| Late charging | Centres merge | Continuous high band |

Three notes. First, "two mutually independent" is spatial: two positions develop separately and join only late, so ribs, sealing and fixing face two local sources. Third, the 3D global map shows the upward bulge directly.

<a id="english-section-7"></a>

## Output three: feature-point curves

Maps give space; curves give time. With feature points at the two bulge centres, Z-displacement climbs steadily during charging, fluctuates slightly after the peak, falls back in discharge, and never returns to the initial zero datum.

With the scale bar and statistics, the peak yields a peak Z-displacement of about 0.143 mm; the falling branch shows rebound is partial. A curve hanging in mid-air means plastic deformation stayed in. Whether the two curves agree is evidence on whether the centres developed in step.

<a id="english-section-8"></a>

## Output four: residual swelling

After discharge, map and curve agree: Z-displacement stops short of zero, and blue-light comparison shows a deviation zone where the high-value zones were — irreversible residual swelling.

For one cell, a cycle has moved the geometric datum; across a module, inconsistent residuals accumulate into interface stress on tabs and seals.

<a id="english-section-9"></a>

## Non-uniformity: corners and tabs

| Region | Map appearance | Meaning |
| --- | --- | --- |
| Two mid-cell spots | High centres, merging late | Main sources |
| Around the high zones | Grading bands | Spreading channels |
| Corners | Blue-cyan tones | Stiffer, constrained |
| Tab surroundings | Low bands | Suppressed |

Non-uniformity invalidates the uniform-expansion assumption: uniform-swelling gap design underestimates the mid-cell, while reserving the maximum everywhere wastes space. Points cannot measure "where it does not bulge" — also a design input.

<a id="english-section-10"></a>

## Cross-checking with the blue-light side

Blue-light scanning serves static verification; three points. Position: multi-instant comparison shows high-deviation zones at two central locations, matching the bulge centres. Magnitude: static deviation about 0.06 mm and dynamic 0.143 mm differ in definition. Residual: after discharge, the central zone shrinks yet the map does not return to datum green.

| Dimension | DIC evidence | Blue-light evidence | Conclusion |
| --- | --- | --- | --- |
| Origin | Two bulge centres | Two central zones | Local onset |
| Residual | Curve not to zero | Zone off datum green | Residual swelling |
| Magnitude | Z peak 0.143 mm | Static peak 0.06 mm | Different definitions |

The point of cross-checking is turning "we saw it" into "independently confirmed".

<a id="english-section-11"></a>

## Test implementation workflow

Five stages:

### Speckle preparation and field-of-view check

After cleaning, speckle is applied; contrast and density decide tracking quality. The field of view must cover the full face.

### Stereo calibration and reference frame

Stereo calibration fixes the camera relation. The reference frame is taken at the initial charge state — before visible swelling, or early deformation is miscounted.

### Cycling and acquisition synchronisation

The rig and DIC acquisition run in synchronisation; switching timestamps are logged so curve segmentation lines up.

### Map and feature-point curve processing

The software solves per-frame displacement and strain, outputs the left-camera colour map and the 3D global map. Feature points generate curves; the peak of about 0.143 mm follows from the scale bar.

### Cross-checking and delivery

Blue-light scanning is arranged at key nodes; comparison maps cross-check the DIC results on position, magnitude and residual. Deliverables go to optimisation, failure study and simulation.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

What it can do: the XTDIC-12M continuously captures full-field housing displacement and strain through the cycle, outputting colour maps, 3D views and time-series curves that reconstruct the process — onset, spreading and merging of two centres, low-displacement zones at corners and tabs, and a fallback short of zero.

Conditions: sufficient speckle quality; a full-face field of view; real synchronisation with traceable switch points; a reference frame preceding visible deformation.

Boundary: it delivers time-resolved fields, not absolute geometry — models and dimensional deviation at static nodes come from the blue-light side. The case yields no safety verdict. Map colours are relative to the scale bar, so cross-batch comparison requires an aligned scale.

When it is excessive: if only the end-state total bulge matters, gauges are more direct; if a few positions suffice, single-point sensors are enough; if deformation drowns in noise, the resolution advantage never shows; without speckle, an optical scheme cannot start. It earns its place when "process, full field, non-contact" all hold.

<a id="english-section-13"></a>

## Frequently asked questions

### Is measuring the process really necessary?

The end state alone is not enough: onset, direction, peak timing and rebound live in the process.

### Are 0.143 mm and 0.06 mm the same number?

No. 0.143 mm is the peak Z-displacement under load, per the DIC scale bar; 0.06 mm is the static form deviation peak from blue-light comparison against the initial datum.

### Can blue-light scanning replace DIC?

Neither replaces the other. DIC excels at continuous full-field monitoring, blue-light scanning at form and deviation at key static nodes. Dropping either discards half the evidence.

<a id="english-section-14"></a>

## Conclusion

The hard part is measuring swelling completely: full field in space, full cycle in time, without disturbing the object. The XTDIC-12M completes the process — how two centres start, spread and merge, how the curve climbs, falls back and stops mid-air. Blue-light scanning fixes the state. With both chains, the swelling has a full account.

<a id="english-section-15"></a>

## References

[XTDIC high-temperature application](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC and blue-light 3D scanning for EV battery charge-discharge deformation](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>
