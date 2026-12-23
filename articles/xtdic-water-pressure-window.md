# 高压密闭舱的窗口账：玻璃受压形变与相机外置布置

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高压密闭舱里的 DIC，窗口是一笔单独的账。相机、镜头全部外置，隔着一块承压玻璃往里拍；压力上来，玻璃与腔体微变形，光路跟着变。这篇讲窗口怎么选、形变怎么估、外置怎么布置。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [高压舱多了哪几笔账](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [相机与镜头全部外置的布置](#chinese-section-4)
- [腔体与窗口微形变](#chinese-section-5)
- [压力怎么作用在光路上](#chinese-section-6)
- [玻璃选型看哪几项](#chinese-section-7)
- [最大工作压力怎么评估](#chinese-section-8)
- [边界：外置与承压的代价](#chinese-section-9)
- [试验前要确认的现场条件](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高压密闭舱里的 DIC，窗口是一笔单独的账。相机、镜头全部布置在腔体外部，隔着一块承压玻璃往里拍；压力上来后，玻璃与腔体都会发生微形变，光路折射状态跟着变，成像比例与标定结果都可能漂移。窗口玻璃的平行度、厚度均匀性决定平时成像规不规整，最大工作压力下的形变决定高压时还准不准。这笔账要在选窗口时就算，而不是等升压后看图像发虚再回头查。窗口这笔账算不清，后面补光再细也难救。

<a id="chinese-section-2"></a>

## 高压舱多了哪几笔账

| 账目 | 来源 | 影响 |
|---|---|---|
| 设备防护 | 高压水环境不能进相机 | 测头全部外置 |
| 窗口质量 | 平行度、厚度均匀性 | 常压成像规整度 |
| 承压形变 | 压力使玻璃与腔体微变形 | 光路随压力变化 |
| 密封与安装 | 窗口压紧、支架微动 | 距离与角度漂移 |

常压水槽只需要考虑折射和补光，高压密闭舱还要多算两笔：一笔是窗口，玻璃既要透光又要承压，压力会让它和腔体一起发生微形变；另一笔是位置，腔体承压时结构可能微动，相机支架与窗口的相对关系也要确认稳固。这两笔账不解决，常压标定好的参数拿到高压下就不一定成立。把这几笔账列成清单，选窗口和布相机时逐项打勾。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置动作 | 解决什么 |
|---|---|---|
| 设备不入舱 | 相机与镜头全部外置 | 与水、高压隔离 |
| 窗口可控 | 选平整、厚度均匀的玻璃 | 降低成像畸变 |
| 高压可用 | 评估最大工作压力下形变 | 掌握光路变化 |
| 状态可复核 | 压力点纳入标定或复核 | 修正压力带来的偏差 |

配置的核心是把所有怕水怕压的部件留在舱外，只让光穿过窗口。窗口玻璃按平整度与厚度均匀性选，再按最大工作压力评估形变；标定与复核跟着压力状态走，常压标一次，高压关键点再核对。相机支架要独立稳固，不与承压腔体刚性连在一起，避免腔体微动直接传给镜头。

<a id="chinese-section-4"></a>

## 相机与镜头全部外置的布置

| 布置项 | 做法 | 目的 |
|---|---|---|
| 相机位置 | 腔体外部，隔窗正对 | 避开高压与水 |
| 镜头 | 与相机一同外置 | 不接触介质 |
| 支架 | 独立于承压腔体 | 减少腔体微动影响 |
| 观察距离 | 尽早固定并记录 | 便于复核与复现 |

相机和镜头全部布置在腔体外部，这一点没有折中余地。高压水环境不能直接把相机测头放入水中，腐蚀性介质更会直接伤镜头，测头只能留在外面隔窗成像。外置带来一个连带要求：镜头到试样的距离变长，视场和景深要重新安排，观察窗的有效通光范围也会限制取景。支架最好落在独立基础上，别把腔体承压时的微小位移原样传给相机。外置之后，镜头离得远，补光的角度与能量也要跟着重算。

<a id="chinese-section-5"></a>

## 腔体与窗口微形变

| 形变部位 | 什么时候发生 | 对测量的影响 |
|---|---|---|
| 窗口玻璃 | 升压后弯曲 | 折射状态改变 |
| 腔体壁 | 承压后微鼓 | 窗口位置偏移 |
| 密封压紧处 | 装配与升压 | 局部应力、角度变化 |
| 相机支架 | 环境与振动 | 观察距离漂移 |

腔体与窗口的微形变，单看数值都不大，但放在光学路径上就不能忽略。窗口玻璃受压后弯曲，两个面的曲率变了，光线穿过时的折射状态也跟着变；腔体壁承压后微鼓，窗口的位置与倾角可能偏移；密封压紧处受力不均，还会带来局部应力。这些变化叠加起来，表现为成像比例漂移、视场轻微移动。它们不是一次性偏差，而是随压力变化的偏差，所以要在不同压力点分别看。有条件的，可以在不同压力点各拍一组静态图做对照。

<a id="chinese-section-6"></a>

## 压力怎么作用在光路上

| 压力阶段 | 光路发生什么 | 应对 |
|---|---|---|
| 常压 | 基准光路 | 完成同介质标定 |
| 升压过程 | 玻璃与腔体逐步形变 | 暂不采集，等稳定 |
| 稳压 | 形变趋于稳定 | 复核成像比例 |
| 卸压 | 形变回弹 | 确认是否复原 |

压力对光路的影响是间接的：它不改变折射率本身，而是通过玻璃弯曲、腔体微动改变光穿过的几何形状和厚度分布。玻璃弯曲后，中心与边缘的等效厚度不再一致，图像畸变随之变化；窗口倾角微偏，成像比例与视场位置都会动。这些变化在升压过程中是渐进的，到稳压阶段才趋于稳定，所以采集要放在稳压之后，而不是边升压边拍。

<a id="chinese-section-7"></a>

## 玻璃选型看哪几项

| 选型指标 | 为什么重要 | 建议 |
|---|---|---|
| 平行度 | 两侧面不平行引入楔形偏差 | 优先高平整度 |
| 厚度均匀性 | 局部厚度差改变光程 | 选厚度均匀的板 |
| 承压能力 | 最大工作压力下形变可控 | 按工况留余量 |
| 表面质量 | 划痕污渍影响成像 | 保持洁净 |

玻璃选型要同时看光学指标和承压指标。平行度与厚度均匀性决定常压下成像规不规整，是 DIC 精度的基础；承压能力决定高压下形变有多大，要在最大工作压力下评估，而不是只看常压表现。两者有时会拉扯：越厚越刚，但光程与重量也上去；越薄越轻，形变风险又高。选型时把工况压力、观察距离和视场一起摆出来权衡，别只按厚度挑。

<a id="chinese-section-8"></a>

## 最大工作压力怎么评估

| 评估环节 | 做什么 | 输出 |
|---|---|---|
| 压力清单 | 列出试验涉及的压力点 | 明确复核范围 |
| 形变评估 | 最大工作压力下看玻璃形变 | 判断光路变化量 |
| 光路复核 | 稳压后核对成像比例 | 各压力点偏差 |
| 现场确认 | 检查支架、密封与窗口 | 排除安装松动 |

最大工作压力评估不是算一个数就完事，而是要把压力点、形变和光路变化连起来看。先列出试验涉及的压力点，明确哪些点需要复核；再在最大工作压力下评估玻璃形变，判断光路变化是否在可接受范围；正式试验时在稳压后核对成像比例，记录各压力点的偏差。如果某个压力点图像明显发虚或比例跳变，先查窗口与密封，再查支架是否松动。复核不是走过场，每个压力点都要留下可追溯的记录。

<a id="chinese-section-9"></a>

## 边界：外置与承压的代价

相机外置解决了防护，但也带来距离与视场上的限制：隔着窗口看，有效通光范围有限，镜头离得远，能覆盖的测量区就那么大。承压形变能评估、能复核，但评估不到零；压力越高、窗口越大，形变对光路的影响越明显。DIC 读的是表面位移与应变，舱内压力、温度与流场分布读不到，需要另配传感器。如果压力变化已经让图像持续模糊，或者窗口形变超出可接受范围，继续加配置也换不回稳定数据，得从窗口与腔体设计上找办法。把这些限制提前写进方案，现场就不会手忙脚乱。

<a id="chinese-section-10"></a>

## 试验前要确认的现场条件

高压试验前，有几项现场条件要逐条确认：窗口玻璃洁净、无划痕与水渍；密封压紧均匀，没有偏压；相机支架独立、紧固，线缆不拉扯；观察距离与角度与标定状态一致；压力表与采集触发的时间关系清楚。这些条件看着琐碎，却直接决定高压下数据能不能用。试验中留出稳压时间，别在压力还在爬升时就开始采集。这一步最容易被赶工期的人跳过。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认压力与窗口

梳理试验压力点与最大工作压力，核对窗口玻璃的平行度、厚度均匀性与承压评估结果。

### 2. 布置外置相机

将相机与镜头全部布置在腔体外部，支架独立固定，确认观察距离、角度与视场覆盖。

### 3. 完成同介质标定

把标定板放入水体内部，在与试验一致的窗口和介质条件下完成标定，记录压力状态。

### 4. 压力点复核

按压力清单逐点升压，稳压后复核成像比例与视场位置，记录各点偏差并检查支架。

### 5. 采集与归档

在稳压状态采集位移与应变数据，试验后核对压力记录，按压力点归档并标注异常帧。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

面对高压密闭舱，XTDIC 三维全场应变测量系统采取的是全外置路线：相机与镜头全部布置在腔体外部，隔着观察玻璃采集，标定板置于水体内部完成同介质标定，位移与应变场由隔窗图像解算。系统本身不进舱，也就避开了高压与水的直接威胁。

成立条件有三条：窗口玻璃平整、厚度均匀，并在最大工作压力下评估过形变；相机支架独立稳固，观察距离与角度在加压过程中不漂；标定与复核跟着压力状态走，关键压力点有对照数据。

边界要说明白：如果窗口形变在最大工作压力下已大到图像明显发虚，或者腔体微动让视场持续漂移，再加采集帧数也换不回稳定结果，得改窗口或结构设计。反过来说，如果试样在常压、干燥环境就能测，或者只关心最终尺寸与单点应变，这套外置加承压评估的配置就是多余的，投入不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么相机不能放进舱里？

高压水环境会损坏设备，腐蚀性介质会直接伤镜头，所以测头只能留在腔体外部，隔着观察玻璃成像。防护解决之后，折射与补光再按隔窗条件补偿。

### 窗口玻璃是不是越厚越好？

不是。厚玻璃刚度好、形变小，但光程、重量与成本都上去。选型要综合平行度、厚度均匀性和最大工作压力下的形变评估，不是单看厚度。

### 高压试验为什么不能在升压过程中采集？

升压时玻璃与腔体还在形变，光路状态一直在变，成像比例也没稳定。等压力稳住、形变趋缓再采集，并在采集前核对一次比例。

<a id="chinese-section-14"></a>

## 结语

高压密闭舱的 DIC，窗口账要单独算：相机镜头全外置，玻璃按平整度与厚度均匀性挑，最大工作压力下的形变提前评估，压力点逐个复核。试样能在常压干燥环境直接测，这笔账就不存在。先定窗口，再谈加压。

<a id="chinese-section-15"></a>

## 参考资料

[高压密闭舱 DIC 的窗口与布置](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# The window account in a pressure chamber: glass flex and external cameras

## Contents

- [Executive answer](#english-section-1)
- [Extra accounts in a pressure chamber](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Mounting cameras and lenses outside](#english-section-4)
- [Slight flex in chamber and window](#english-section-5)
- [How pressure acts on the light path](#english-section-6)
- [Choosing the window glass](#english-section-7)
- [Assessing maximum working pressure](#english-section-8)
- [Boundary: what external mounting costs](#english-section-9)
- [Site conditions to confirm](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

DIC in a pressure chamber adds a window account. Cameras and lenses sit entirely outside, viewing through a pressure-bearing glass; once pressure rises, glass and chamber flex slightly, the refraction state shifts, and imaging scale and calibration can drift. Parallelism and thickness uniformity set routine image quality, while flex at maximum working pressure decides accuracy under load. Settle this when choosing the window, not after images go soft.

<a id="english-section-2"></a>

## Extra accounts in a pressure chamber

| Account | Source | Effect |
|---|---|---|
| Protection | Water and pressure | Probes outside |
| Window quality | Parallelism, thickness | Routine image quality |
| Pressure flex | Glass, chamber deform | Path shifts with pressure |
| Sealing, mounting | Clamping, bracket play | Distance, angle drift |

An ambient tank needs only refraction and lighting; a pressure chamber adds two. The window must pass light and carry pressure, and pressure flexes it with the chamber. The structure may move under load, so bracket and window relation needs checking. Without these, ambient calibration does not hold at pressure.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Step | What it solves |
|---|---|---|
| Hardware outside | Cameras and lenses outside | Isolated from water |
| Controllable window | Flat, uniform glass | Less imaging distortion |
| Pressure service | Assess flex at maximum pressure | Path change tracked |
| Recheckable state | Pressure points in calibration | Correct pressure bias |

The core is leaving everything that fears water and pressure outside; only light crosses the window. Choose glass by flatness and thickness uniformity, assess flex at maximum working pressure, and let calibration follow the pressure state. The camera bracket stands independently, not rigidly on the chamber.

<a id="english-section-4"></a>

## Mounting cameras and lenses outside

| Item | Practice | Purpose |
|---|---|---|
| Camera | Outside, facing window | Avoid pressure and water |
| Lens | Outside with camera | No contact with medium |
| Bracket | Independent of chamber | Less chamber movement |
| Viewing distance | Fixed early, recorded | Easy recheck, repeat |

Cameras and lenses all sit outside, no compromise. High-pressure water cannot take a camera inside, and corrosive media damage lenses, so probes view through the window. External mounting lengthens lens-to-specimen distance, changing field and depth of field. Mount the bracket on an independent base so chamber movement is not passed on.

<a id="english-section-5"></a>

## Slight flex in chamber and window

| Part | When it flexes | Effect |
|---|---|---|
| Window glass | Bows at pressure | Refraction changes |
| Chamber wall | Slight bulge | Window position shifts |
| Seal clamp | Assembly, pressurising | Stress, angle change |
| Camera bracket | Vibration | Distance drifts |

Slight flex looks small but matters optically. A window bowing under pressure changes face curvature and refraction; a bulging chamber wall can shift window position and tilt; uneven clamping adds local stress. Together they show as scale drift and slight field movement, pressure-dependent, so inspect each pressure point.

<a id="english-section-6"></a>

## How pressure acts on the light path

| Stage | Path behaviour | Response |
|---|---|---|
| Ambient | Reference path | Same-medium calibration |
| Pressurising | Glass, chamber flex | Do not acquire yet |
| Holding | Flex settles | Recheck imaging scale |
| Releasing | Flex springs back | Confirm recovery |

Pressure affects the path indirectly: it bends glass and shifts the chamber, altering the geometry and thickness light crosses. A bowed window has unequal effective thickness at centre and edge, so distortion changes; a slight tilt moves scale and field. Changes progress during pressurising and settle at holding pressure, so acquire after pressure is steady.

<a id="english-section-7"></a>

## Choosing the window glass

| Criterion | Why it matters | Advice |
|---|---|---|
| Parallelism | Wedge bias | Favour high flatness |
| Thickness uniformity | Local path shifts | Choose uniform plate |
| Pressure capacity | Flex must stay controlled | Margin for condition |
| Surface quality | Scratches disturb imaging | Keep clean |

Glass selection weighs optical and mechanical criteria. Parallelism and thickness uniformity decide routine image regularity; pressure capacity decides flex under load and must be assessed at maximum working pressure. The two pull apart: thicker glass is stiffer but adds path length and weight; thinner flexes more. Weigh pressure, distance and field together.

<a id="english-section-8"></a>

## Assessing maximum working pressure

| Step | Action | Output |
|---|---|---|
| Pressure list | List test points | Recheck scope |
| Flex assessment | Glass at maximum pressure | Path change size |
| Path recheck | Scale at steady pressure | Deviation per point |
| Site check | Bracket, seal, window | No loose mounting |

Assessing maximum working pressure chains pressure points, flex and path change. List the points involved and mark which need rechecking; assess glass flex at maximum working pressure; verify imaging scale at holding pressure and log deviation per point. If one point goes soft or jumps, check window and seal first, then bracket tightness.

<a id="english-section-9"></a>

## Boundary: what external mounting costs

External mounting solves protection but limits distance and field: a window gives finite aperture, and a distant lens covers only so large an area. Flex can be assessed and rechecked, never to zero; higher pressure and larger windows make its effect stronger. DIC reads surface displacement and strain, not pressure or temperature inside, which need other sensors. If flex already blurs images steadily, the window design must change.

<a id="english-section-10"></a>

## Site conditions to confirm

Before a pressure test, confirm conditions one by one: window clean, without scratches or water marks; seal clamped evenly; camera bracket independent and tight, cables not pulling; viewing distance and angle matching calibration; pressure gauge and trigger timing clear. These look trivial but decide whether data at pressure is usable. Allow settling time at each point.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm pressure and window

List pressure points and maximum working pressure; check window parallelism, thickness uniformity and flex assessment.

### 2. Mount cameras outside

Mount cameras and lenses outside on an independent bracket; confirm distance, angle and field coverage.

### 3. Calibrate in the medium

Place the target in water, calibrate under matching window and medium, record the pressure state.

### 4. Recheck at pressure points

Pressurise point by point, recheck scale and field at holding pressure, log deviation, inspect bracket.

### 5. Acquire and archive

Acquire at steady pressure, compare pressure logs, archive results by pressure point.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For a high-pressure chamber, XTDIC full-field strain measurement takes the all-external route: cameras and lenses stay outside, imaging passes through the window, the target sits in water for same-medium calibration, and displacement and strain are solved from those images. Nothing enters the chamber.

Three conditions hold. The window is flat and uniform, with flex assessed at maximum working pressure; the bracket is independent and firm, so distance and angle hold during pressurising; calibration and rechecks follow the pressure state, with data at key points.

The boundary is clear. If window flex softens images, or chamber movement shifts the field, more frames will not help; change the window or structure. Conversely, if the specimen can be measured in dry air, or only final size and single-point strain matter, external mounting and pressure assessment are redundant and poor value.

<a id="english-section-13"></a>

## Frequently asked questions

### Why can the camera not go inside the chamber?

High pressure and water damage equipment; corrosive media attack lenses. Probes outside stay safe; refraction and lighting are handled through the window.

### Is thicker window glass better?

No. Thicker glass flexes less but adds path length, weight and cost. Choose by parallelism, thickness uniformity and assessed flex at maximum working pressure.

### Why not acquire while pressure is rising?

Glass and chamber are still flexing, so the path keeps changing. Acquire after pressure holds, when flex has settled and scale can be rechecked.

<a id="english-section-14"></a>

## Conclusion

A pressure chamber adds a window account: keep cameras and lenses outside, choose glass for flatness and uniformity, assess flex at maximum working pressure, and recheck the path at pressure points. Where the specimen can be measured in dry air, this account does not exist. Settle the window first, then pressurise.

<a id="english-section-15"></a>

## References

[Window and layout for DIC in a pressure chamber](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
