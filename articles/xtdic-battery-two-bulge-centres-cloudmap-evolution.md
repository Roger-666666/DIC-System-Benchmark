# 两处鼓胀中心怎么从萌生走到连通融合：Z 向位移云图的时序读法

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [云图为什么能当时间轴读](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [阶段一：充电初期，蓝紫色的低位移底图](#chinese-section-4)
- [阶段二：两处相互独立的高值中心萌生](#chinese-section-5)
- [阶段三：由中心向四周扩散，边角与极耳持续低位移](#chinese-section-6)
- [阶段四：充电后期连通融合，中部连续高变形带](#chinese-section-7)
- [3D 全局色谱云图：把隆起立起来看](#chinese-section-8)
- [左相机云图与全局云图的分工](#chinese-section-9)
- [阶段读法小结与常见误读](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

电芯充放电鼓胀是一条随时间展开的曲线：先在哪里起鼓、怎样扩散、放电后能否退回原位，都在过程里。Z 向位移云图把它变成可逐帧回放的图案。

XTDIC-12M 连续采集充放电全程，输出 Z 向位移左相机色谱云图、Z 位移 3D 全局色谱云图与特征点变化曲线。按时间轴读：初期全场蓝紫色低位移；随后两处相互独立的鼓胀高值中心萌生，由中心向四周扩散；边角与极耳周边始终保持蓝、青色低位移区间；充电后期连通融合，中部形成大范围连续高变形带。Z 向最大位移约 0.143 mm；曲线峰值后小幅波动，放电后回落不归零，指向不可逆残余鼓胀。

非接触方案不引入额外约束，云图、三维模型、曲线、表格、视频一并交付，供结构优化、失效机理研究与仿真对标取用。

<a id="chinese-section-2"></a>

## 云图为什么能当时间轴读

DIC 采集是连续的：制斑、标定、建立参考帧后，相机随充放电逐帧拍摄，每帧解算当时全表面的 Z 向位移分布，再映射成颜色。一张图不再是孤立切片，而是序列里的一格——相邻帧摆在一起，色块的长大、推移、合并就是时间本身。

关键在「连续」。若只在几个离散时刻各测一张，帧间发生了什么只能猜：谁先起鼓、何时连通，都会落进采样间隙。连续采集把间隙填满，云图才有可回放的时间轴。每帧是全场而非单点，读图能看到「哪里在动」和「哪里不动」——后者同样是结论。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应能力 | 本案例体现 |
| --- | --- | --- |
| 全过程动态采集 | 非接触连续追踪散斑 | 充放电全程逐帧覆盖 |
| 位移时序分布 | 三维全场应变测量 | Z 向位移左相机色谱云图 |
| 鼓胀空间定位 | 全场空间分辨 | 中部两处独立高值中心 |
| 隆起形态呈现 | 3D 全局位移映射 | Z 位移 3D 全局色谱云图 |
| 量级与残余 | 标尺统计与特征点曲线 | 峰值约 0.143 mm、回落不归零 |

配置围绕一件事：全过程、全场、不接触能否同时做到。动态侧由 XTDIC-12M 承担，输出云图、三维变形视图与特征点变化曲线；蓝光三维扫描是另一套手段，在关键静置节点给出绝对几何形貌。本节落点始终在动态侧的时序读法。

<a id="chinese-section-4"></a>

## 阶段一：充电初期，蓝紫色的低位移底图

把时间轴拨到起点：充电初期整体位移偏低，云图以蓝紫色为主——鼓胀尚未明显发育的底图。蓝紫色不等于「没变形」，只说明此刻 Z 向位移落在色谱低值端；壳体仍在缓慢响应，量级还小。

这张底图有两个用处：给后续帧提供比较基准，后面的黄红色块都相对它长出；又暴露一个易忽略的事实——即便最初阶段，表面也非整齐划一，中部已有微弱色阶差异。读演化第一步是认出底图，而不是急着找峰值。

<a id="chinese-section-5"></a>

## 阶段二：两处相互独立的高值中心萌生

随 SOC 升高，底图开始变化：电芯表面逐步生成两处相互独立的鼓胀高值中心。「独立」是空间事实——两个位置各自发育、各有色阶核心，中间隔着相对低值区，并未连成一片。

| 空间事实 | 云图依据 | 结构含义 |
| --- | --- | --- |
| 两处高值中心 | 两个分离的颜色核心 | 存在两个局部变形源 |
| 各自发育 | 核心独立扩大 | 发育节奏可分别跟踪 |
| 中间低值间隔 | 两核心之间色阶较低 | 尚未连通，非整体抬升 |
| 后期才融合 | 间隔被高值填满 | 局部源扩张后相遇 |

「两处」对结构设计很实在：加强筋、密封结构、模组固定面面对的不是一个均匀抬升的面，而是两个局部变形源。按整体均匀膨胀预留间隙，这两处会先顶到边界；处处按峰值预留，边角空间又白占。识别萌生位置比记住峰值有用。

<a id="chinese-section-6"></a>

## 阶段三：由中心向四周扩散，边角与极耳持续低位移

中心出现后是扩散：高值区由中心向四周逐步推进，色带一圈圈外扩。但扩散不均匀——电芯边角、极耳周边始终保持蓝、青色低位移区间，边角鼓胀程度显著低于中部。

| 区域 | 云图表现 | 读法 |
| --- | --- | --- |
| 两处中心及外围 | 高值色块向外推移 | 变形扩散通道 |
| 电芯中部 | 色阶整体偏高 | 主要变形所在 |
| 边角 | 持续蓝、青色区间 | 鼓胀程度显著更低 |
| 极耳周边 | 全程低位移 | 局部结构抑制变形 |

这组对比是非均匀性的直接证据：中部在动、边角与极耳几乎不动，说明刚性分布或边界约束起作用。单点方案在此露短——测在中部高估整体，测在边角低估风险，而「哪里不鼓」同样也是设计输入。

<a id="chinese-section-7"></a>

## 阶段四：充电后期连通融合，中部连续高变形带

时间轴走到后段，两处中心扩张到临界点：不断扩张并相互连通融合，在中部形成大范围连续高变形带。分隔两核心的低值间隔被高值填满，「两处」的读法变成「一条带」。

融合是时序分水岭。两处变形源在量级与范围上都已足够大，影响区相遇并叠加；对密封与结构，风险形态从局部顶起变成中部整体隆起。特征点变化曲线也在此前后逼近峰值，随后小幅波动，与云图连通时机对得上。

<a id="chinese-section-8"></a>

## 3D 全局色谱云图：把隆起立起来看

左相机云图是平面投影，读高低色阶分布；Z 位移 3D 全局色谱云图把同一份数据立起来，直接呈现中部向上隆起的空间鼓胀形态。平面图上的「一片黄红」在三维视图里变成隆起山包，哪里抬得高、坡面如何过渡，一眼可辨。

两者互补而非重复：平面图便于逐帧比对色块边界推移，追踪扩散与融合节奏；三维图便于理解隆起的空间形状，与装配关系对读。两者同源，由同一批位移场解算，不存在哪张「更正」。

<a id="chinese-section-9"></a>

## 左相机云图与全局云图的分工

| 观察维度 | Z 向位移左相机色谱云图 | Z 位移 3D 全局色谱云图 |
| --- | --- | --- |
| 呈现方式 | 平面色阶分布 | 立体隆起形貌 |
| 擅长回答 | 何处先鼓、怎样扩散融合 | 隆起的空间形态 |
| 时序比对 | 逐帧色块推移清晰 | 立体形态逐帧变化 |
| 量级读取 | 依标尺与统计 | 与左相机同源 |

一句话概括：左相机云图管「什么时候、在哪里」，全局云图管「鼓成什么样」。读时序时用左相机云图串起四阶段，再用全局云图在关键帧把隆起立起来核一遍。蓝光三维扫描只在静置节点作互证——高偏差区位置与鼓胀中心吻合，残余形貌未回基准。

<a id="chinese-section-10"></a>

## 阶段读法小结与常见误读

四阶段连起来：低位移底图 → 两处独立中心 → 向四周扩散而边角极耳持续低位 → 后期融合成中部连续高变形带。

| 充电阶段 | 云图表现 | 支撑的说法 |
| --- | --- | --- |
| 初期 | 蓝紫色、位移低 | 鼓胀微弱 |
| 两中心萌生 | 两处独立高值中心 | 局部起源 |
| 向外扩散 | 由中心向外推进 | 影响范围扩大 |
| 边角与极耳 | 蓝、青色低位移 | 非均匀特性 |
| 充电后期 | 融合成中部连续高变形带 | 局部源相遇 |

读图也有几个常见坑。

| 常见误读 | 正确口径 |
| --- | --- |
| 末态云图当全程 | 逐帧回放看萌生与融合 |
| 颜色深浅当全部依据 | 色阶依标尺，结合统计 |
| 两处中心当均匀膨胀 | 边角极耳低位移否定均匀 |
| 峰值当全部结论 | 回落不归零同样关键 |

末态图只给结果不给路径；颜色深浅依附标尺，跨批次先对齐；峰值之外，放电后是否归零决定残余判断。

<a id="chinese-section-11"></a>

## 试验实施流程

### 表面散斑制备与视场框定

清洁表面后制斑，对比度与分布密度决定逐帧追踪能否跟住；视场罩住整面，边角与极耳不出画。

### 双目标定与充电初始参考帧

先完成双目标定，再以充电初始状态建立参考帧，趁壳体未明显鼓胀时取，否则早期低位移底图会被算丢。

### 充放电工况与连续采集同步

充放电装置与 DIC 采集同步、全程连续，不只在若干时刻抓拍；工况切换点留档，曲线分段才对得上。

### 云图解算与特征点曲线处理

逐帧解算位移与应变，输出 Z 向位移左相机色谱云图与 Z 位移 3D 全局色谱云图；在两处中心布置跟踪特征点，结合标尺给出 Z 向最大位移约 0.143 mm。

### 静置节点互证与成果交付

关键静置节点安排蓝光扫描作互证，核对高偏差区位置与残余形貌；交付云图、三维模型、曲线、表格与视频。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

能做什么：XTDIC-12M 沿时间轴给出壳体全场 Z 向位移与应变，产出左相机色谱云图、3D 全局色谱云图和特征点变化曲线——两处中心的萌生、扩散、融合，边角与极耳低位移，峰值后波动与放电回落不归零都在其中。

成立条件：散斑均匀、对比度足；视场覆盖整面，边角不出画；参考帧取在鼓胀之前，同步与切换点可追溯。

边界：它给的是位移与应变时序场，不是静置节点的绝对三维几何，那部分由蓝光侧补；案例未给出安全或合格判定；颜色相对标尺，跨批次前须对齐。

什么时候属于配置过剩：只关心末态总鼓量，量具更直接；只盯少数点位，单点传感器足够；刚性大、变形淹没在噪声，全场优势不出来；没有制斑或视场摆不开，光学方案无从下手。「过程、全场、非接触」三条同时成立才划算，缺一条就该重新掂量。

<a id="chinese-section-13"></a>

## 常见问答

### 两处鼓胀中心为什么是相互独立的？

云图上先出现两个分离的高值核心，各自发育、中间隔着低值区，后期才连通。这不是整体均匀抬升，而是两个局部变形源——加强筋、密封与固定面对两处。

### 云图的色带能跨帧直接比吗？

可以，但有前提：同批次、同标尺下，逐帧色块的推移就是扩散与融合的证据。跨批次要先对齐标尺，深浅只是相对标尺的映射。

### 边角与极耳的低位移说明什么？

说明鼓胀高度非均匀。中部隆起时边角与极耳始终是蓝、青色低位移区间，程度显著更低；这否定整体均匀膨胀，也提醒单点不能代表全场——「哪里不鼓」也是设计输入。

<a id="chinese-section-14"></a>

## 结语

读 Z 向位移云图，是给充放电鼓胀补上时间维度：低位移底图起笔，两处独立中心落墨，扩散与边角低位形成对照，后期融合收束成中部连续高变形带；特征点曲线再补上峰值波动与放电不归零。读顺时间轴，鼓胀才从一个数字还原成过程，结构优化、失效机理研究与仿真对标拿到的才不是碎片。

<a id="chinese-section-15"></a>

## 参考资料

[XTDIC 高温应用资料](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC技术与蓝光3D扫描联合测试新能源汽车动力电池充放电变形](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# How Do Two Bulge Centres Grow and Merge in Z-Displacement Colour Maps?

## Contents

- [Executive answer](#english-section-1)
- [Why the colour map can be read as a timeline](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Stage one: the blue-violet low-displacement base](#english-section-4)
- [Stage two: two independent high-value centres emerge](#english-section-5)
- [Stage three: spreading outward, corners and tabs stay low](#english-section-6)
- [Stage four: merging into a continuous mid-cell band](#english-section-7)
- [The 3D global colour map: standing the bulge up](#english-section-8)
- [Left-camera map versus the global map](#english-section-9)
- [Reading recap and common misreadings](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Cell swelling is a timeline, not an instant: onset, spread and return all live in the process. Z-displacement colour maps make it replayable frame by frame.

The XTDIC-12M captures the whole cycle, returning the left-camera Z-displacement map, the 3D global Z-displacement map and feature-point curves: a blue-violet low base; two independent bulge centres that emerge and spread; corners and tabs staying blue-cyan; late merger into a continuous mid-cell band. Peak Z-displacement is about 0.143 mm; curves fall back short of zero — irreversible residual swelling. The setup adds no constraint.

<a id="english-section-2"></a>

## Why the colour map can be read as a timeline

After speckling, calibration and a reference frame, cameras capture frame after frame; each solves full-field Z-displacement and maps it to colour. A frame becomes one cell of a sequence — band growth and merger are time itself.

Few instants leave gaps to guesswork. Continuous capture fills them. Each frame is a field, not a point, so the map shows where deformation is active and where it is not — the latter is evidence too.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | In this case |
| --- | --- | --- |
| Dynamic capture | Speckle tracking | Frame-by-frame |
| Field history | Full-field strain | Z-displacement map |
| Localisation | Full-field resolution | Two centres mid-cell |
| Uplift | 3D mapping | 3D global map |
| Magnitude and residual | Scale, curves | Peak 0.143 mm; no return |

The configuration asks whether process, full field and non-contact hold at once. XTDIC-12M covers the dynamic side; blue-light scanning is the static side at resting nodes.

<a id="english-section-4"></a>

## Stage one: the blue-violet low-displacement base

At the start: low displacement, a field dominated by blue-violet — the base before swelling develops. Blue-violet does not mean no deformation; Z-displacement sits at the low end of the scale.

The base gives later frames a datum and hints at faint mid-cell tonal differences. Reading starts by recognising it, not hunting for the peak.

<a id="english-section-5"></a>

## Stage two: two independent high-value centres emerge

As SOC rises, two mutually independent bulge centres appear: two colour cores, each developing on its own with a lower-value interval between.

| Spatial fact | Map evidence | Structural meaning |
| --- | --- | --- |
| Two high centres | Separate cores | Local sources |
| Separate growth | Cores widen alone | Timing apart |
| Low interval | Tonal gap | Not yet merged |
| Late merger | Gap fills | Sources meet |

Two centres matter: ribs, seals and fixings face two local sources. Clearance for uniform expansion lets these spots reach the boundary first; peak clearance everywhere wastes corner space.

<a id="english-section-6"></a>

## Stage three: spreading outward, corners and tabs stay low

High-value zones spread outward, bands widening ring by ring — but unevenly. Corners and tab surroundings stay in blue-cyan low-displacement bands throughout, with bulging markedly less than mid-cell.

| Region | Map appearance | Reading |
| --- | --- | --- |
| Centres and periphery | High bands outward | Spreading channels |
| Mid-cell | High tones | Main deformation |
| Corners | Blue-cyan bands | Less bulging |
| Tab surroundings | Low throughout | Suppressed locally |

This evidences non-uniformity: the middle moves, corners and tabs barely do. Single points stumble — mid-cell overstates the whole, a corner understates risk, and "where it does not bulge" is a design input.

<a id="english-section-7"></a>

## Stage four: merging into a continuous mid-cell band

Late in charge the two centres expand and merge into a broad continuous high band mid-cell. The low interval fills with high tones; "two spots" becomes "one band".

Merger is a watershed — both sources grow until their influence zones meet. For sealing and structure the risk shifts from local lift to broad rise. Feature-point curves near their peak here, then fluctuate, matching the maps.

<a id="english-section-8"></a>

## The 3D global colour map: standing the bulge up

The left-camera map is a flat projection; the 3D global Z-displacement map stands the same data up, showing the upward bulge. A yellow-red patch becomes a mound, its height and slopes visible.

They are complementary: the flat map suits band shifts, the 3D view suits assembly shape. Both share one displacement field, so neither is more correct.

<a id="english-section-9"></a>

## Left-camera map versus the global map

| Dimension | Left-camera Z-displacement map | 3D global Z-displacement map |
| --- | --- | --- |
| Presentation | Flat tones | Raised 3D form |
| Question | Where and when | What shape |
| Time reading | Frame-by-frame bands | Frame-by-frame form |
| Magnitude | Scale and statistics | Same source |

The left-camera map handles when and where; the global map handles shape. String the four stages on the flat map, stand the bulge up at key frames. Blue-light scanning adds one cross-check at resting nodes: high-deviation zones match the centres, residual form off datum.

<a id="english-section-10"></a>

## Reading recap and common misreadings

Strung together: low base, two centres, outward spread with low corners and tabs, then merger into a continuous mid band.

| Stage | Map appearance | Statement |
| --- | --- | --- |
| Early charge | Blue-violet, low | Weak |
| Onset | Two independent centres | Local |
| Spreading | Outward from centres | Wider |
| Corners and tabs | Blue-cyan bands | Non-uniform |
| Late charge | Merged mid band | Meet |

| Misreading | Correct reading |
| --- | --- |
| Final map as whole story | Replay for onset and merger |
| Tone depth as sole magnitude | Tones follow a scale; add statistics |
| Two centres as uniform | Low corners and tabs reject |
| Peak as whole conclusion | Short of zero matters |

The end frame gives results, not paths; tone depth needs an aligned scale; beyond the peak, return to zero decides residual swelling.

<a id="english-section-11"></a>

## Test implementation workflow

### Speckle preparation and field-of-view framing

Clean and speckle; contrast and density decide tracking. Cover the whole face, keeping corners and tabs in frame.

### Stereo calibration and early reference frame

Calibrate, then reference at initial charge — before swelling, or the low base is lost.

### Cycling and continuous acquisition synchronisation

Run rig and acquisition together, capture continuously, log switches for segmentation.

### Map solving and feature-point curves

Solve per-frame fields into both maps. Feature points at the two centres, with scale statistics, give a peak Z-displacement of about 0.143 mm.

### Resting-node cross-check and delivery

Blue-light scanning at key nodes gives one cross-check; deliver maps, models, curves, tables, videos.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

What it can do: the XTDIC-12M delivers full-field Z-displacement and strain over time — left-camera maps, a 3D global map and feature-point curves. Two-centre onset, spread and merger, low corner and tab bands, a curve short of zero are within reach.

Conditions: even, high-contrast speckle; a full-face view; a reference before swelling; traceable synchronisation.

Boundary: time-resolved fields, not absolute resting-node geometry — from the blue-light side. No safety verdict; judgement relies on design inputs. Colour follows a scale bar, so cross-batch comparison needs alignment.

When excessive: end-state total only — a gauge; a few positions — single-point sensors; noise-drowned deformation — full-field resolution never pays; no speckle or view — optics cannot start. It earns its place only when process, full field and non-contact all hold.

<a id="english-section-13"></a>

## Frequently asked questions

### Why are the two centres mutually independent?

Two cores develop with a lower interval between, joining only late — two local sources, not a uniform lift. Ribs, seals and fixings face two spots.

### Can colour bands be compared across frames?

Yes, within one batch under one scale bar: frame shifts evidence spread and merger. Across batches, align the scale bar, since tone depth is relative.

### What does low displacement at corners and tabs mean?

Non-uniformity. The middle rises while corners and tabs stay blue-cyan and less swollen. That rejects uniform expansion; a single point cannot stand for the field.

<a id="english-section-14"></a>

## Conclusion

Reading a Z-displacement map adds time: a low base, two independent centres, spread against low corners, and late merger into a continuous mid band. Feature-point curves add fluctuation and a fallback short of zero. Read that timeline and swelling returns from a number to a process for structural optimisation, failure study and simulation benchmarking.

<a id="english-section-15"></a>

## References

[XTDIC high-temperature application](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC and blue-light 3D scanning for EV battery charge-discharge deformation](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>
