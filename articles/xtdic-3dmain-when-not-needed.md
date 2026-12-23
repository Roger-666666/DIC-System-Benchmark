# 什么时候不用 3D-DIC：单点够用、平面试验与配置过剩

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 3D-DIC 的主流位置不假，但主流回答的是「全场、三维」这类问题。当报告只需要一个数、试件守在平面里、团队连标定与散斑都没理顺时，买回来的立体系统很可能变成闲置。这篇专门讲这三种不必上的情形。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先看报告要几个数](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [单点与少量点位：传感器更直接](#chinese-section-4)
- [平面试验：单相机仍是正解](#chinese-section-5)
- [预算、场地与人员的现实约束](#chinese-section-6)
- [三维配置过剩下的常见症状](#chinese-section-7)
- [反向自查清单](#chinese-section-8)
- [边界：这些迹象说明还是得上三维](#chinese-section-9)
- [什么时候先别急着下单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

3D-DIC 的主流位置不用怀疑，但要回答的问题不一定需要「全场三维」。关注点只是某个截面的一个应变值、或一条载荷与位移的曲线时，应变片、位移计与引伸计给出的数更直接，标定、散斑与后处理统统省掉；试件在试验中守在平面内、离面量远小于物距时，单相机足以把面内位移与 εxx、εyy、εxy 测准；预算、场地或人员还没就位时，立体系统只是多出一套需要维护的流程。预算有限不是缺点，花错地方才是。三种情形叠在一起，三维配置就是过剩。反过来，对象会弯曲、屈曲、扭转，或者报告要的是全场分布与失效位置，省掉的那一步迟早要补回来。

<a id="chinese-section-2"></a>

## 先看报告要几个数

| 报告要什么 | 数据形态 | 合适手段 |
|---|---|---|
| 某截面应变 | 单点或少量点 | 应变片、引伸计 |
| 载荷位移曲线 | 时间序列 | 位移计、试验机信号 |
| 面内全场 | 面内分布 | 单相机 DIC |
| 三维全场 | U、V、W 与张量 | 双相机或多台相机 |
| 曲面与屈曲 | 空间分布 | 立体 DIC |

选型最容易犯的错，是把「别人都在用」当成理由。先翻一遍报告模板：要的是几个点上的数，还是整片区域的分布？是某个时刻的峰值，还是全过程的时间序列？如果只是前者，单点测量手段成熟、便宜、溯源清楚，读数还能直接进控制回路。只有当问题离不开「场」——最大应变在哪、裂纹从哪起、失效点怎么走——全场光学测量才开始值回票价。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 说明 |
|---|---|---|
| 单点或少量点 | 常规传感器即可 | 不必用 DIC |
| 面内全场 | 单相机、面内输出 | 成本与部署更轻 |
| 三维全场 | 双相机或多台相机 | 给出 U、V、W |
| 曲面、屈曲、冲击 | 立体配置 | 应对离面运动 |
| 只需趋势对比 | 现有设备或简化配置 | 先验证再升级 |

XTDIC 同时提供单相机与立体两种模式，选哪一种不该由习惯决定。只测面内量、对象不离开平面，单相机模式做内参与比例系数标定就够；要测离面位移、屈曲模态或曲面变形，才需要两台或多台相机同步拍摄、立体标定与三维重建。把需求与档位摆在一张表里，是为了让两者对上，而不是把每一档都配齐。

<a id="chinese-section-4"></a>

## 单点与少量点位：传感器更直接

| 关注量 | 常规手段 | 相对全场的长处 |
|---|---|---|
| 局部点应变 | 应变片 | 直接、成熟 |
| 整体伸长 | 引伸计 | 读数直观 |
| 某点位移 | 位移计 | 实时、抗干扰 |

关键位置贴一片应变片就能读数，位移计对准标记点就能给出实时曲线，引伸计把标距内的平均伸长交代得很清楚。这些手段测点少、成本低、维护简单，还能直接并入控制回路。DIC 的长处落在「场」上，当你要的就是三五个确定的数，一张几百万点的云图反而要多花时间解释。当然，测点之外的意外集中区，单点传感器看不到，这就是它的边界。

<a id="chinese-section-5"></a>

## 平面试验：单相机仍是正解

| 试验类型 | 平面条件 | 单相机是否够 |
|---|---|---|
| 薄膜拉伸 | 离面量极小 | 够用 |
| 板材平面弯曲 | 加载在平面内 | 够用 |
| 印刷电路板热应变 | 面内胀缩为主 | 够用 |
| 高速平面冲击 | 视角垂直靶面 | 够用 |
| 曲面件受压 | 存在离面运动 | 不够 |

试验设计得足够「平」，立体系统就少了一半用武之地。薄板与薄膜试样厚度小，受拉时离面位移几乎可忽略；印刷电路板在温度循环里主要是面内膨胀与收缩；高速平面冲击要求相机正对靶板，本来也只看得到面内。这些试验里，单相机把标定简化为内参与比例系数，帧率与成本的压力都小得多。前提仍是那几条：平面性守住、光轴正对、光照均匀、散斑合格，缺一条就回到误差的话题上。

<a id="chinese-section-6"></a>

## 预算、场地与人员的现实约束

| 约束 | 立体系统多出的部分 | 现实影响 |
|---|---|---|
| 硬件 | 多台相机与同步装置 | 采购与维护增加 |
| 标定 | 立体标定与测量体积 | 改布置就要重做 |
| 算力与存储 | 数据量成倍增长 | 采集与处理更久 |
| 人员 | 立体原理与结果判断 | 培训周期拉长 |

立体系统的开销不只是多买一台相机。两台或多台相机要同步触发，标定要从单相机内参扩展成立体标定并覆盖测量体积，数据量成倍增长带来存储与算力压力，操作人员还得理解视差、立体匹配与三维重建。如果试验室一年只做几组平面试验，这些投入很难摊薄；把预算用在光照、散斑制备与夹具刚度上，对结果质量的帮助往往更直接。

<a id="chinese-section-7"></a>

## 三维配置过剩下的常见症状

| 症状 | 背后原因 | 后果 |
|---|---|---|
| 只出过面内云图 | 报告只要面内量 | 立体能力闲置 |
| 同步与标定常出错 | 人员不熟 | 试验反复重来 |
| 数据存不下 | 高帧率、长时采集 | 降帧或砍工况 |
| 离面量本来为零 | 试样严格平面 | 多买的信息无用 |

设备买回来用不出价值，通常有迹可循。报告模板里从不出现离面分量，说明需求本身只到面内；同步和标定每次都要折腾半天，说明人员储备没跟上硬件档位；高帧率一开存储先告急，只能降帧或砍工况，等于用配置的短板去换参数。最典型的一种是试样严格平面、离面量接近零，却配了整套立体系统，多出来的同步、标定与重建只剩下维护负担。

<a id="chinese-section-8"></a>

## 反向自查清单

| 自查问题 | 是 | 否 |
|---|---|---|
| 报告是否需要离面量 | 考虑立体 | 单相机可评估 |
| 试件是否始终在平面内 | 单相机够用 | 需要三维 |
| 是否只关心少数点位 | 常规传感器 | 需要全场 |
| 标定与人员是否就位 | 可上立体 | 先补配套 |
| 现有手段能否回答 | 不必新增 | 再谈选型 |

自查不必复杂，按顺序回答几个问题就行。报告要不要离面位移与面外应变？试件会不会弯曲、屈曲或扭转？关心的是三个点还是一个面？标定、人员、存储是否就位？现有传感器能否回答当前问题？只要有答案落在「面内、点位、没准备好」上，就该把立体配置先放一放。清单的价值不在于否定三维，而在于避免用复杂设备回答简单问题。

<a id="chinese-section-9"></a>

## 边界：这些迹象说明还是得上三维

反过来也要说清楚：下面这些迹象一出现，单相机与单点传感器就不够了。云图上出现无法用面内变形解释的异常，怀疑有起拱或面外分量；试验中试件发生屈曲、扭转、局部凹陷；需要判断裂纹萌生位置、失效点与塑性铰在哪；报告要给出三维位移场或六分量应变张量；对象本身是曲面或非规则形状。命中其中一条，平面假设就已经破了，继续用单相机只会把透视误差当成材料行为。这些判断靠的不是猜测，而是预试验与加载工况。

<a id="chinese-section-10"></a>

## 什么时候先别急着下单

别急着下单的情形通常有三种。需求还没稳定时，先把工况与关注量写清楚，用小规模预试验量出离面运动到底有多大；人员与标定流程还没理顺时，先把手上的设备用透，比多买相机更能提高产出；现有手段已经能回答问题时，升级的理由只剩下「别人有」，这种理由撑不过第一次维护。先想清楚再下单，比买完再想办法更省钱。等需求、人员与场地都就位，再按视场、帧率与测量体积选档位，预算才算花在要紧处。设备买回来不难，难的是让它每周都有合适的试验可做。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 写清报告要什么

列出报告需要的量：单点、曲线、面内场还是三维场，判断是否真的需要离面分量。

### 2. 评估试件变形形态

判断试件加载中会不会弯曲、屈曲或扭转，估算离面位移相对物距的量级。

### 3. 先用手上手段验证

用应变片、位移计或单相机做预试验，对比结果，确认平面假设是否站得住。

### 4. 决定配置档位

只需面内量的平面试验选单相机；出现离面运动或要空间分布，再考虑立体配置。

### 5. 小批量试跑再放量

拿几组典型工况跑通全流程，检查标定、同步、存储与结果解读，再定是否扩充。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在两种模式下都留了位置：单相机模式输出面内位移与 εxx、εyy、εxy，标定只做内参与比例系数，适合平面试验；立体模式由两台或多台相机同步拍摄，重建出 U、V、W 与六分量应变张量，接住屈曲、曲面与冲击。成立条件：单相机要守住平面性、光轴正对、光照均匀与散斑合格，立体模式要让变形区落在标定体积内。边界：只关心少数点位时，应变片与位移计更直接，XTDIC 不替代它们；试件严格平面、报告只写面内量时，配立体系统属于配置过剩，同步、标定与算力都成了多余开销。设备的价值在于接住合适的问题，而不是把每场试验都做成三维。

<a id="chinese-section-13"></a>

## 常见问答

### 只测一个应变值，还有必要做全场测量吗？

通常没必要。单点应变片或引伸计读数直接、成本低，还能进控制回路；只有当你想知道最大值落在哪、或者担心测点之外还有集中区时，全场测量才多出价值。

### 平面试验上了立体系统，结果会更好吗？

不会明显更好。平面试验里立体方案后处理更重、标定更繁琐，面内分量与单相机结果相当；除非怀疑存在未预料的离面运动，否则多出的投入换不来更有用的结论。

### 买了立体系统，什么情况算配置过剩？

报告从不出现离面量、试件始终在平面内、只关心少数点位、人员与标定流程也没准备好。这几条里占到两条以上，基本可以判定为配置过剩。

<a id="chinese-section-14"></a>

## 结语

三维全场测量是处理复杂变形问题的可靠路线，但不是每个问题的必经之路。单点够用时，传感器更直接；平面试验时，单相机更轻便；配套没就位时，先补流程比先加设备更有意义。把「什么时候不用」想明白，三维配置才能落在真正需要它的地方：屈曲、曲面、冲击与失效定位。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC 为何成为主流 DIC 应用技术](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# When not to use 3D-DIC: single points, planar tests and over-configuration

## Contents

- [Executive answer](#english-section-1)
- [Start with how many numbers the report needs](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Single points and few points: sensors are more direct](#english-section-4)
- [Planar tests: one camera remains the right answer](#english-section-5)
- [Budget, space and staffing constraints](#english-section-6)
- [Common symptoms of over-configuration](#english-section-7)
- [A reverse checklist](#english-section-8)
- [Boundaries: signs that 3D is still required](#english-section-9)
- [When not to order yet](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

3D-DIC holds the mainstream position, yet the question does not always need a full three-dimensional field. Where the report asks for one strain value or one load-displacement curve, strain gauges, displacement sensors and extensometers answer more directly. Where a specimen stays planar and out-of-plane motion stays far below working distance, one camera measures in-plane quantities well. Where budget, space or trained staff are not ready, stereo adds a flow to maintain.

<a id="english-section-2"></a>

## Start with how many numbers the report needs

| What the report needs | Data form | Suitable means |
|---|---|---|
| Strain at one section | Few points | Gauges, extensometers |
| Load-displacement curve | Time series | Displacement sensor |
| In-plane full field | In-plane distribution | Single-camera DIC |
| 3D full field | U, V, W, tensor | Stereo DIC |
| Curvature, buckling | Spatial distribution | Stereo DIC |

Selection goes wrong when popularity stands in for a reason. Read the report template first: numbers at a few points, or a distribution over an area? Point sensors are mature, cheap and traceable; only when the question depends on the field itself does full-field optics earn its cost.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Note |
|---|---|---|
| Few points | Regular sensors | DIC not required |
| In-plane full field | Single camera | Lighter setup |
| 3D full field | Two or more cameras | Gives U, V, W |
| Curved, buckling, impact | Stereo setup | Handles out-of-plane motion |
| Trend comparison only | Existing or simple setup | Validate, then upgrade |

XTDIC offers single-camera and stereo modes; the choice should follow the object, not habit. In-plane quantities on a flat specimen need only intrinsics and scale-factor calibration; out-of-plane displacement, buckling modes or curved surfaces need two or more synchronized cameras and stereo calibration.

<a id="english-section-4"></a>

## Single points and few points: sensors are more direct

| Quantity | Regular means | Strength |
|---|---|---|
| Local strain | Strain gauge | Direct, mature |
| Overall elongation | Extensometer | Intuitive reading |
| Displacement at a point | Displacement sensor | Real-time, robust |

A gauge bonded at the critical spot reads at once; a displacement sensor gives a real-time curve; an extensometer states average elongation. These tools use few points, cost little and can feed a control loop directly. DIC wins on the field; concentration outside the instrumented points stays invisible.

<a id="english-section-5"></a>

## Planar tests: one camera remains the right answer

| Test type | Planar condition | Enough |
|---|---|---|
| Thin film tension | Tiny out-of-plane motion | Yes |
| Plate bending in plane | Loading within plane | Yes |
| PCB thermal strain | In-plane expansion | Yes |
| High-speed planar impact | View normal to target | Yes |
| Curved part under load | Out-of-plane motion | No |

When a test is designed flat enough, stereo loses half its purpose. Thin films and plates have little thickness, so out-of-plane motion under tension is negligible; boards mainly expand in plane; planar impact demands a view square to the target. One camera then reduces calibration to intrinsics and scale factor, provided planarity, a square optical axis, even light and sound speckle hold.

<a id="english-section-6"></a>

## Budget, space and staffing constraints

| Constraint | What stereo adds | Effect |
|---|---|---|
| Hardware | Cameras, sync device | Higher purchase, upkeep |
| Calibration | Stereo calibration, volume | Redone after layout change |
| Storage | Multiplied data volume | Longer capture, processing |
| Staff | Stereo theory | Longer training |

Stereo cost is not one more camera. Synchronized triggering, stereo calibration over a measured volume and multiplied data all come with it. A laboratory running a few planar tests a year struggles to amortise that; money spent on lighting and speckle preparation often helps results more.

<a id="english-section-7"></a>

## Common symptoms of over-configuration

| Symptom | Cause | Consequence |
|---|---|---|
| Only in-plane maps delivered | Report needs in-plane only | Stereo idle |
| Sync, calibration often fail | Staff unfamiliar | Tests repeated |
| Storage runs out | High frame rate, long runs | Fewer frames or cases |
| Out-of-plane motion near zero | Strictly planar specimen | Extra data useless |

Signs show when equipment delivers little value. A report template that never mentions out-of-plane components says the need stops at in-plane quantities; sync and calibration taking half a day show training lags the hardware. Most telling is a strictly planar specimen with near-zero out-of-plane motion fitted with full stereo: sync and reconstruction become maintenance burden alone.

<a id="english-section-8"></a>

## A reverse checklist

| Check question | Yes | No |
|---|---|---|
| Need out-of-plane data? | Consider stereo | Single camera may do |
| Specimen stays planar? | One camera suffices | 3D needed |
| Only a few points? | Regular sensors | Full field needed |
| Staff and calibration ready? | Stereo possible | Support first |
| Existing equipment answers? | No purchase needed | Revisit selection |

The checklist is short and ordered. Does the report need out-of-plane data? Will the specimen bend, buckle or twist? Three points or a whole surface? Are calibration, staffing and storage in place? Any answer pointing to in-plane, few points or not ready means stereo can wait.

<a id="english-section-9"></a>

## Boundaries: signs that 3D is still required

Signs that one camera and point sensors fall short include anomalies in-plane deformation cannot explain, suggesting bulging or out-of-plane components; buckling, torsion or local indentation during the test; a need to locate crack initiation, failure points and plastic hinges; a report requiring a 3D displacement field or the six-component tensor; a curved or irregular specimen. Any one breaks the planar assumption, and a single camera would report perspective error as material behaviour.

<a id="english-section-10"></a>

## When not to order yet

Three situations argue against ordering yet. When the requirement is unsettled, write down load cases and quantities, then pre-test to measure out-of-plane motion. When staff and calibration workflow are not sorted, using existing equipment well yields more than adding cameras. When existing means already answer, the only reason left is that others have it.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. State what the report needs

List report quantities: points, curves, in-plane fields or 3D fields. Judge whether out-of-plane data is needed.

### 2. Assess specimen deformation

Judge whether the specimen bends, buckles or twists, and estimate out-of-plane displacement against working distance.

### 3. Verify with existing means

Use gauges, displacement sensors or one camera in a pre-test, then compare to confirm the planar assumption.

### 4. Choose the configuration tier

Pick single-camera mode for planar tests; consider stereo once out-of-plane motion appears.

### 5. Run a small batch first

Run several typical load cases, check calibration, sync, storage and interpretation, then decide on expansion.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC keeps room for both modes. Single-camera mode outputs in-plane displacement and εxx, εyy, εxy with intrinsics and scale-factor calibration, suited to planar tests; stereo mode uses two or more synchronized cameras to reconstruct U, V, W and the six-component strain tensor, taking on buckling, curvature and impact. Conditions: single-camera work keeps planarity, a square optical axis, even lighting and sound speckle; stereo work keeps deformation inside the calibrated volume. Boundaries: for a few points, gauges and displacement sensors are more direct; for a strictly planar specimen with an in-plane-only report, stereo is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Is full-field measurement necessary for one strain value?

Usually not. A gauge or extensometer reads directly and can feed a control loop. Full-field measurement earns its place when the maximum location matters.

### Will a stereo setup improve a planar test?

Not noticeably. Stereo adds heavier processing and calibration, while in-plane components match single-camera results. Unless unexpected out-of-plane motion is suspected, the extra cost buys little.

### When does a stereo purchase count as over-configuration?

Reports that never show out-of-plane data, a planar specimen, interest limited to a few points, staff or calibration not ready. Two or more together point to over-configuration.

<a id="english-section-14"></a>

## Conclusion

Three-dimensional full-field measurement is a reliable route to complex deformation problems, but not the mandatory path for every question. With few points, sensors are more direct; in a planar test, one camera is lighter; with support unready, fixing the workflow beats adding hardware. Knowing when not to use it keeps 3D-DIC for buckling, curved parts and impact.

<a id="english-section-15"></a>

## References

[Why 3D-DIC became the mainstream DIC technology](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
