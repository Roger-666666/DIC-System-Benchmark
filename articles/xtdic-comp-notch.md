# 孔边、缺口与裂纹尖端：复材应力集中区的峰值应变怎么抓

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 孔边、缺口和裂纹尖端都有一个共同点：应变在很小的范围里急剧抬高。平均应变把它抹掉，单点应变片又难落在热点正中央。这篇看 DIC 怎么先全场定位、再局部加密，把峰值应变的来龙去脉抓清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [应力集中区为什么是复材的必争之地](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [孔边：峰值贴着孔壁走](#chinese-section-4)
- [缺口：从缺口根部的应变集中说起](#chinese-section-5)
- [裂纹尖端：高梯度区域怎么加密](#chinese-section-6)
- [视场与空间分辨率的取舍](#chinese-section-7)
- [取材与加载时的注意点](#chinese-section-8)
- [边界：峰值背后的奇异性与噪声](#chinese-section-9)
- [峰值数据拿来做什么](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

复材构件的失效常从孔边、缺口或裂纹尖端开始，这些位置在很小区域里形成陡峭峰值，峰值大小与位置决定裂纹何时起头、往哪走。引伸计测的是标距段平均应变，峰值混进平均里几乎看不见；应变片只反映贴片点，热点又随几何、铺层和载荷移动，单点很难压中。DIC 三维全场应变测量系统先用全场云图找出高值区，再缩小视场或加密计算，读出峰值附近的梯度。这些数据可用于强度评估、起头判据与仿真对标。边界也明显：尖端梯度越陡，对空间分辨率与散斑质量越苛刻，噪声越易被放大。

<a id="chinese-section-2"></a>

## 应力集中区为什么是复材的必争之地

| 位置 | 为什么是热点 | 对测量的要求 |
|---|---|---|
| 孔边 | 孔壁附近传力路径改变 | 沿孔周的环向应变 |
| 缺口根部 | 截面突变，应变集中 | 根部小范围高分辨率 |
| 裂纹尖端 | 尖端附近应变梯度陡 | 局部加密与连续追踪 |
| 缺口附近 | 峰值位置随载荷移动 | 全场记录而非定点 |

孔、缺口、裂纹都是几何突变处，载荷绕过它们时传力路径被压缩，局部应变自然高于其他区域。复材还有铺层与纤维方向，热点可能沿纤维拉长、随铺层偏转，未必是规则的圆或对称的瓣。按点布置的测量要等加载后才知道热点在哪，看到异常再补测常已错过起头阶段。全场测量先把热点从猜测变成观测，再精测。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

孔边与缺口试验的配置分两层：主视场盖住孔、缺口及周边，先看清分布与热点位置；确认热点后，用局部视场或加密计算提高空间分辨率，读峰值梯度。若关注裂纹扩展，采集要连续，帧率与曝光按扩展速度选。散斑颗粒细于关注的最小特征，光照均匀、对比度够，标定误差可控。峰值对分辨率敏感，报告要连同视场尺寸与计算参数一起写。

<a id="chinese-section-4"></a>

## 孔边：峰值贴着孔壁走

| 观测点 | 孔边现象 | 测量难点 |
|---|---|---|
| 孔周环向 | 两侧应变高于上下 | 峰值位置随载荷方向变 |
| 孔壁边缘 | 应变梯度最大 | 边界反光与遮挡 |
| 净截面 | 孔边削弱后平均应变升高 | 平均与局部混在一起 |
| 多孔排列 | 孔间应变场互相影响 | 视场需覆盖相邻孔 |

孔把原本连续的截面切开，载荷绕过孔壁，孔边两侧的应变明显高于其他方向，净截面平均应变也随之升高。引伸计跨孔读到的只是孔洞与净截面的混合平均，孔壁峰值被摊掉；应变片贴到孔壁附近极小区域，片基尺寸、方向与胶层都可能压低读数，哪个方向先起头加载前也不确定。全场云图沿孔周读出分布，看清峰值贴在哪段孔壁、如何转移；要精确峰值再局部加密。

<a id="chinese-section-5"></a>

## 缺口：从缺口根部的应变集中说起

| 缺口形态 | 应变集中特点 | 测量关注 |
|---|---|---|
| 根部圆弧 | 圆弧半径越小越集中 | 根部细化网格与散斑 |
| 缺口张开 | 加载后开口变宽 | 开口位移与根部应变 |
| 斜向纤维 | 集中区沿纤维偏移 | 峰值位置不固定 |
| 循环载荷 | 根部峰值反复出现 | 连续记录循环过程 |

缺口的应变集中从根部开始。截面在缺口处收窄，载荷线绕过根部，附近形成高应变区；缺口越尖、根部圆弧越小，高值区越窄越集中。复材铺层让高值区不再规整：纤维方向不同，应变沿纤维偏转，前缘分布不对称。引伸计跨缺口只能得到整体伸长；应变片贴在根部附近，位置稍偏就落到低值区。DIC 先拍根部全场分布，再按高值区大小决定是否局部放大。这类热点小、梯度陡，测量要跟着它走。

<a id="chinese-section-6"></a>

## 裂纹尖端：高梯度区域怎么加密

| 观测环节 | 尖端特征 | 配置要点 |
|---|---|---|
| 起裂前 | 尖端应变集中 | 视场覆盖尖端与周边 |
| 起裂瞬间 | 高值区变尖、变窄 | 帧率跟上扩展速度 |
| 稳态扩展 | 高值区随裂纹前移 | 连续采集、记录路径 |
| 接近失稳 | 尖端与韧带区叠加 | 大视场与局部兼顾 |

裂纹尖端的应变梯度比孔边、缺口都陡：离尖端越近应变上升越快，描述尖端状态的区域又极小。用全场方法测尖端，难点不在能不能拍到，而在空间分辨率够不够、应变计算窗口合不合适。视场越大，单像素代表的尺寸越大，尖端峰值越容易被平均掉；视场太小，又看不到周边与扩展路径。常见做法是主视场负责裂纹走向，尖端附近单独加密，全程连续采集后按帧回看高值区如何前移。

<a id="chinese-section-7"></a>

## 视场与空间分辨率的取舍

| 关注对象 | 尺度 | 取舍 |
|---|---|---|
| 孔周分布 | 孔边到净截面 | 主视场覆盖孔与板边 |
| 缺口根部 | 根部圆弧尺度 | 局部视场加密 |
| 裂纹尖端过程区 | 尖端附近极小区域 | 高分辨率与连续采集并重 |
| 裂纹扩展路径 | 跨试样长度 | 大视场留住全程 |

视场与空间分辨率此消彼长，这是孔边缺口试验最现实的约束。要同时看清全场热点和尖端细节，常见办法是主视场加局部视场：主视场负责覆盖，局部视场负责细节，两者共用一条加载时间轴。只有一套相机时，先保热点定位，再对最大应变区加密重测，但重测会丢掉首次加载的路径。更稳妥的是方案阶段按几何尺寸估算热点范围，把加密区提前摆好。

<a id="chinese-section-8"></a>

## 取材与加载时的注意点

| 环节 | 注意点 | 原因 |
|---|---|---|
| 试样表面 | 孔边缺口周边清洁 | 散斑附着与对比度 |
| 散斑颗粒 | 细于最小关注尺度 | 峰值梯度可分辨 |
| 孔壁与根部 | 边缘遮挡与反光 | 数据缺失或噪声 |
| 加载对中 | 避免附加偏心 | 峰值位置偏移 |

孔边缺口试样的散斑比平板拉伸更麻烦：孔壁、缺口根部有几何边缘，喷涂时容易堆积或断续，光照又可能在圆弧面形成反光或阴影。颗粒尺寸参照关注区最小尺度选，太粗会把峰值抹圆。加载对中同样影响读数：偏心会让孔两侧应变分布不对称，原本对称的峰值一高一低。试验前空载拍几张，检查孔边数据是否连续、边缘是否缺块；加载中避免触碰试样或调光源。

<a id="chinese-section-9"></a>

## 边界：峰值背后的奇异性与噪声

| 边界 | 具体表现 | 处理思路 |
|---|---|---|
| 尖端奇异性 | 越靠近尖端梯度越陡 | 报趋势与距尖端距离 |
| 空间分辨率 | 视场大则峰值被摊低 | 局部视场或加密计算 |
| 噪声放大 | 梯度大处噪声被放大 | 检查应变窗与平滑参数 |
| 表面信息 | 内部损伤与孔壁背面 | 与内部检测互证 |

裂纹尖端应变随距离趋近而升高，测量只能给出有限分辨率下的结果，所以尖端读数与距离强相关，报峰值要说清离尖端多远、用什么计算窗口。分辨率不足会把尖峰削平；窗口过大同样起平滑作用，过小又放大噪声。孔边与缺口峰值对散斑质量与标定误差也敏感，反光或丢点会造出假高值。稳妥做法是给出原始场、参数对比与缺块说明，关键结论用内部检测或仿真互证。

<a id="chinese-section-10"></a>

## 峰值数据拿来做什么

拿到峰值，用途有三类：强度与安全评估，用峰值应变判断热点是否接近材料允许水平；损伤起头判据，把峰值位置与载荷步对照，确定裂纹或基体开裂从哪开始；仿真对标，把实测峰值与分布作为有限元模型的校验依据。这些用途里峰值定义要前后一致：同一位置、同一计算参数、同一取样距离，否则前后批没法比。峰值要连同位置记录，只给数字不说在哪，对设计帮助有限。

<a id="chinese-section-11"></a>

## 试验实施流程

### 确认热点位置与加载方向

按几何与铺层确定孔边、缺口或尖端的可疑区，标出主应力方向。

### 制作细颗粒散斑

清理孔边与根部，散斑颗粒细于最小关注尺度，避免堆积与反光。

### 布置主视场与局部视场

主视场覆盖试样与扩展路径，局部视场对准热点并完成标定。

### 连续采集加载全过程

按扩展速度选帧率与曝光，记录载荷、时间与图像，避免中途触碰。

### 提取峰值并复核稳定性

在多组参数下读峰值，核对距离与窗口，检查缺块与异常帧后出结论。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统处理这类问题思路一致：先全场定位，再局部加密。主视场记录热点在哪、裂纹往哪走，局部视场读细峰值与梯度；要标准平均应变，虚拟标距从同一份数据取值。成立条件：表面与孔边能做出连续散斑，视场与分辨率匹配热点尺度，采集帧率跟得上扩展过程，标定与计算参数稳定。边界：尖端存在奇异性，结果与取样距离、计算窗口强相关；视场放大后分辨率下降，反光、遮挡与噪声影响峰值可信度；它只读表面，内部损伤仍需互证。若只需要孔边附近的平均应变或固定测点，贴片或引伸计更省，常规抽检配整套全场系统不必要；要定位热点、读梯度、追裂纹路径，全场测量才合适。

<a id="chinese-section-13"></a>

## 常见问答

### 孔边峰值应变一定要加密视场才能测吗？

要读峰值数值通常需要。主视场能判断热点在哪，但峰值附近的陡梯度要靠局部视场或加密计算分得开。

### 裂纹尖端的数据为什么和文献对不上？

尖端结果受取样距离、计算窗口与空间分辨率影响大，不写清条件就无法比较；先对齐定义再谈数值。

### 应变片能不能替代 DIC 测缺口根部？

单点贴片能提供一个位置的读数，但根部高值区很窄，位置稍偏就低估；要分布与路径，仍靠全场。

<a id="chinese-section-14"></a>

## 结语

孔边、缺口和裂纹尖端最容易出事，也最难测：热点小、梯度陡，位置还随载荷变。引伸计平均与应变片单点都不够用，全场定位加局部加密正好补上。别把峰值当成现成数字，奇异性、空间分辨率与噪声都会写进结果，取样距离和计算参数必须一并报告。热点在哪、峰值多大、裂纹往哪走，三件事说清，测量才服务于失效分析。

<a id="chinese-section-15"></a>

## 参考资料

[2026复合材料测试新方案：为何DIC三维应变系统逐步替代应变片、引伸计？](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Hole edges, notches and crack tips: capturing peak strain at composite stress concentrations

## Contents

- [Executive answer](#english-section-1)
- [Why stress concentration zones matter in composites](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Hole edge: peaks follow the hole wall](#english-section-4)
- [Notch: strain concentration at the root](#english-section-5)
- [Crack tip: how to refine high-gradient zones](#english-section-6)
- [Balancing field of view and spatial resolution](#english-section-7)
- [Notes on specimen preparation and loading](#english-section-8)
- [Boundaries: singularity and noise behind peaks](#english-section-9)
- [What peak data is used for](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Composite failure starts at a hole edge, notch or crack tip, where strain concentrates into a steep peak deciding when cracks begin. An extensometer averages the gauge length and hides the peak; a gauge reads one point, while hot spots move with geometry, layup and load. DIC first maps high-strain zones, then refines field or calculation. Peak data supports strength assessment, onset criteria and finite element validation. Boundaries: steeper gradients demand finer resolution, and noise grows.

<a id="english-section-2"></a>

## Why stress concentration zones matter in composites

| Location | Why a hot spot | Measurement need |
|---|---|---|
| Hole edge | Load path changes | Hoop strain around hole |
| Notch root | Section changes abruptly | High resolution at root |
| Crack tip | Steep strain gradient | Refinement, continuous tracking |
| Near notch | Peak moves with load | Full-field record |

Holes, notches and cracks are geometric changes; load bypasses them, compressing the path and raising local strain. Composites add layup and fibre direction, so hot spots may stretch along fibres, not neat circles. Sensors depend on placement, yet location is known only after loading; maps turn guess into observation.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Hole and notch tests use two layers. A main field covers the hole or notch and surroundings to show the distribution. A local field or refined calculation then raises resolution at the peak gradient. For crack growth, capture stays continuous at a frame rate matched to growth.

<a id="english-section-4"></a>

## Hole edge: peaks follow the hole wall

| Observation point | Hole-edge sign | Difficulty |
|---|---|---|
| Hoop direction | Strain higher at sides | Peak shifts with load |
| Hole wall | Steepest gradient | Glare, edge occlusion |
| Net section | Average strain rises | Average and local mixed |
| Multiple holes | Fields interact | Cover neighbours |

A hole cuts the section, so load bypasses the wall and strain at two sides rises. An extensometer spanning the hole reads a mixed average, flattening the wall peak. A strain gauge at the wall covers a tiny zone; size, orientation and adhesive can lower readings. Maps show where the peak sits around the circumference.

<a id="english-section-5"></a>

## Notch: strain concentration at the root

| Notch form | Concentration feature | Measurement focus |
|---|---|---|
| Root radius | Smaller radius, sharper peak | Refined root, speckle |
| Notch opening | Opening widens under load | Opening, root strain |
| Angled fibres | High zone shifts | Peak location varies |
| Cyclic loading | Root peaks repeat | Cycle record |

Notch concentration starts at the root. The section narrows, load lines bypass the root, and a high-strain zone forms; a sharper notch or smaller root radius strengthens it. Layup bends strain along fibres, leaving an asymmetric zone. An extensometer across the notch gives overall elongation; a gauge near the root misses if slightly off.

<a id="english-section-6"></a>

## Crack tip: how to refine high-gradient zones

| Stage | Tip feature | Setup point |
|---|---|---|
| Before initiation | Strain concentrates at tip | Field covers tip, surroundings |
| Initiation moment | High zone sharpens | Frame rate matches growth |
| Steady growth | High zone moves with tip | Continuous capture, path record |
| Near instability | Tip, ligament overlap | Balance wide, local fields |

Crack-tip strain rises fastest near the tip, where the zone defining tip state is tiny. The challenge is resolution and calculation window, not visibility. A wider field averages away the peak; too small a field loses the path. Pair a main field with a refined tip zone, capturing continuously.

<a id="english-section-7"></a>

## Balancing field of view and spatial resolution

| Target | Scale | Trade-off |
|---|---|---|
| Around hole | Hole edge, net section | Main field covers hole, edges |
| Notch root | Root radius scale | Refined local field |
| Crack-tip process zone | Tiny zone near tip | High resolution, continuous capture |
| Crack growth path | Across specimen length | Wide field keeps path |

Field of view and spatial resolution trade off. To see hot spots and tip detail, pair a main field with a local one: the main field covers, the local field resolves, both sharing a loading timeline. With one camera set, locate the hot spot and rerun refined, but that loses first-loading history. Estimate hot-spot extent from geometry beforehand.

<a id="english-section-8"></a>

## Notes on specimen preparation and loading

| Step | Point to watch | Reason |
|---|---|---|
| Specimen surface | Clean around hole, notch | Speckle adhesion, contrast |
| Speckle grain | Finer than smallest target | Resolve peak gradient |
| Hole wall, root | Edge occlusion, glare | Missing data, noise |
| Loading alignment | Avoid extra eccentricity | Peak location shifts |

Speckle is harder on hole and notch specimens. Hole walls and notch roots have edges where spray piles up or breaks, and curved surfaces glare. Grain size follows the smallest zone of interest; coarse grain rounds off peaks. Eccentricity makes strain around a hole unequal. Check edge continuity on unloaded images first.

<a id="english-section-9"></a>

## Boundaries: singularity and noise behind peaks

| Boundary | Manifestation | Approach |
|---|---|---|
| Tip singularity | Gradient steepens toward tip | Report sampling distance |
| Spatial resolution | Wide field lowers peak | Local field, refined calculation |
| Noise amplification | Noise grows in steep gradients | Check window, smoothing |
| Surface only | Internal damage, far hole wall | Cross-check internally |

Crack-tip strain rises toward the tip, while measurement has finite resolution. Tip readings depend on distance, so a peak report states sampling distance and calculation window. Insufficient resolution shaves the spike; a large window smooths it, a tiny one amplifies noise. Hole and notch peaks are sensitive to speckle quality; glare or lost points create false highs.

<a id="english-section-10"></a>

## What peak data is used for

Peak data serves three uses: strength and safety assessment, checking hot-spot strain against an allowable level; damage onset criteria, matching peaks with load step; and simulation validation, checking models against measured peaks. Definitions must stay consistent: same location, settings and sampling distance. A peak without location helps design little.

<a id="english-section-11"></a>

## Test implementation workflow

### Confirm hot spots and loading direction

Identify suspect zones at hole, notch or tip from geometry and layup; note direction.

### Apply fine speckle

Clean hole edge and root; grain finer than smallest target; avoid buildup, glare.

### Set main and local fields

Main field covers specimen and growth path; local field aims at hot spots; calibrate.

### Capture the whole loading history

Match frame rate and exposure to growth speed; record load, time and images.

### Extract peaks and check stability

Read peaks under several parameter sets; check distance and window; review gaps.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC handles hole, notch and crack-tip work with one logic: locate across the field, then refine locally. Conditions: continuous speckle on surface and hole edge, resolution matched to hot-spot scale, frame rate matched to growth, stable calibration. Boundaries: tip singularity ties results to sampling distance and calculation window; wider fields lower resolution; surface only. Full-field hardware earns its place when hot-spot location matters; for a fixed point near a hole, a gauge or extensometer is cheaper, and routine sampling makes it unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Must the field be refined to measure a hole-edge peak?

Usually yes. A main field locates the hot spot, but the steep gradient needs a local field or refined calculation.

### Why does crack-tip data differ from published values?

Tip results depend on sampling distance, calculation window and spatial resolution. Align definitions before comparing numbers.

### Can strain gauges replace DIC at a notch root?

A gauge gives one location, but the root high zone is narrow and a small offset underestimates it.

<a id="english-section-14"></a>

## Conclusion

Hole edges, notches and crack tips fail first and are hard to measure: hot spots are small, gradients steep, location moves with load. Average strain and single points fall short; full-field location plus local refinement fits the task. Singularity, resolution and noise all enter peaks. Report location, peak and crack path together.

<a id="english-section-15"></a>

## References

[Why DIC 3D strain systems are gradually replacing strain gauges and extensometers in 2026 composite testing](https://www.xtop3d.com/faqdetail/fhclcsfa.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
