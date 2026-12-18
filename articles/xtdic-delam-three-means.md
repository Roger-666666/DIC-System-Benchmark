# 高分辨微距、双面测量与 DVC：看内部裂纹的三种手段与边界

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 分层既要看细，又要看穿没穿，有时还想直接看里面。高分辨率 DIC、双面 DIC 与 DVC 各管一段，这篇把它们的能力、代价和边界摆在一起说清楚，省得配置买重或买偏。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么一种手段不够](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [高分辨率 DIC：像素、微距与视场](#chinese-section-4)
- [双面 DIC：怎么判穿透](#chinese-section-5)
- [DVC：透明与半透明材料的前提](#chinese-section-6)
- [三种手段的分工与组合](#chinese-section-7)
- [视场缩小的代价](#chinese-section-8)
- [案例：风电叶片层合板用了什么](#chinese-section-9)
- [边界：各手段看不到什么](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

看内部裂纹，DIC 一族其实有三套手段，各解决不同层面。高分辨率 DIC 用两千万像素级相机加微距镜头，把视场缩到几毫米，专门抓表面微米级应变异常；双面 DIC 在试件正反两面同步测量，比对两侧应变场，回答分层有没有穿透厚度；DVC 用 X 射线 CT 重建内部体积再做三维相关，直接测内部三维位移场与应变场，前提是材料透明或半透明。三套不是替代关系：一个管细，一个管穿没穿，一个管里面。用哪套、怎么组合，取决于材料、缺陷位置和要回答的问题。

<a id="chinese-section-2"></a>

## 为什么一种手段不够

分层是个多面问题：既小又深，既在表面留痕，又藏在内部，靠一件工具包打天下不现实。

| 要解决的问题 | 单靠哪种不够 | 更适合的手段 |
|---|---|---|
| 表面微应变异常 | 常规视场与像素看不出 | 高分辨率 DIC 配微距 |
| 是否穿透厚度 | 单面只给投影 | 双面 DIC 同步测量 |
| 内部三维裂纹网络 | 表面反演推不出形貌 | X 射线 CT 加 DVC |
| 透明材料直接看内部 | 表面路线反而绕远 | DVC，限透明或半透明 |

单靠高分辨率 DIC，能把表面看细，却解决不了深不深、穿没穿；单靠双面，能判穿透，给不出内部形貌；单靠表面法，对透明材料反而绕了远路，因为内部本来就能直接测。问题不同，手段就不同，这是三套并存的原因。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 边界提示 |
|---|---|---|
| 抓微米级表面应变异常 | 两千万像素级相机加微距，视场缩到几毫米 | 覆盖范围小 |
| 判分层是否穿透厚度 | 正反两面同步测量 | 只给穿没穿，不给形貌 |
| 测内部三维位移与应变场 | X 射线 CT 加 DVC | 限透明或半透明材料 |
| 连续看应变场演化 | 全场采集与高应变带追踪 | 需散斑与标定稳定 |
| 对比不同铺层试件 | 同条件同视场采集 | 变量只留铺层 |

配置不是越全越好。先把材料分清楚：玻璃纤维这类透明或半透明层合板，DVC 这条路开着；碳纤维层合板不透明，只能回到表面加双面。再看要回答的问题：抓前兆、判穿透，还是测内部三维场，对应三套不同配置。

<a id="chinese-section-4"></a>

## 高分辨率 DIC：像素、微距与视场

| 要素 | 做法 | 换来的能力 | 代价 |
|---|---|---|---|
| 像素 | 两千万像素级相机 | 单像素覆盖更小 | 数据量与处理时间上升 |
| 镜头 | 微距镜头 | 视场可缩到几毫米 | 工作距离短，布光要小心 |
| 视场 | 缩到几毫米 | 微米级应变异常可见 | 只能看局部 |
| 采集 | 连续记录 | 看异常何时出现与移动 | 存储与标定稳定性压力 |

三样是一起起作用的：像素给空间密度，微距把视场压下来，视场小才让每个像素代表更小的真实尺寸。只提高像素不缩视场，单像素覆盖的实际尺寸没变，微米级异常照样被平均掉；只缩视场不提高像素，范围小了，细节却没多。两者匹配，才有微米级表面应变异常。

<a id="chinese-section-5"></a>

## 双面 DIC：怎么判穿透

| 两侧表现 | 判断 | 注意事项 |
|---|---|---|
| 同一时刻两侧都出现异常 | 分层已穿透厚度 | 时间要对齐 |
| 只有一侧异常 | 分层仍在单侧附近 | 不等于不会继续扩展 |
| 两侧异常位置错开 | 可能各有各的分层 | 配合云图形态判断 |
| 两侧都平静 | 暂未见穿透迹象 | 不能替代内部检测 |

双面测量的逻辑很朴素：分层若贯穿厚度，正反两面铺层都受影响，表面应变场会在两侧同时留下异常；只在一侧，说明脱开还停在单侧附近。关键是同步，两面必须同一时刻对照，时间一对不齐，判断就失去意义。它回答的是穿没穿，给不出内部形貌，也判不出一共有几层界面参与。

<a id="chinese-section-6"></a>

## DVC：透明与半透明材料的前提

| 前提 | 说明 | 不满足会怎样 |
|---|---|---|
| 材料透射线 | 玻璃纤维这类透明或半透明材料 | 内部衬度不足，重建失败 |
| X 射线 CT 重建 | 先得到内部体积图像 | 无体积数据无从相关 |
| 体积内纹理可追踪 | 内部微结构在加载中可匹配 | 三维位移场算不稳 |
| 加载中可成像 | 能边加载边扫描或分步加载 | 只能看几个离散状态 |

DVC 能直接给内部三维位移场与应变场，但它有门槛：材料得让 X 射线穿得过去，内部还要有可追踪的纹理。玻璃纤维这类透明或半透明材料合适；不透明的碳纤维层合板，射线衬度与纹理都成问题，这条路走不通。另外它通常给的是离散状态，连续记录能力不如表面 DIC，二者是互补关系。

<a id="chinese-section-7"></a>

## 三种手段的分工与组合

| 组合 | 回答什么 | 适用 |
|---|---|---|
| 高分辨率 DIC 单用 | 表面微应变异常与演化 | 关注局部前兆 |
| 双面 DIC | 是否穿透厚度 | 需判深度方向扩展 |
| 高分辨率加双面 | 表面细，同时判穿透 | 局部两面一起看 |
| DVC | 内部三维裂纹网络 | 透明或半透明材料 |

组合要按问题来。碳纤维层合板不透明，DVC 用不了，常见做法是高分辨率 DIC 看局部异常，必要时加双面判穿透；玻璃纤维层合板可以用 DVC 直接看内部，同时用表面 DIC 看表面应变的连续演化，两边互相印证。三套叠着上不一定更好，可能只是预算和工期在出血。

<a id="chinese-section-8"></a>

## 视场缩小的代价

| 代价 | 具体表现 | 怎么缓解 |
|---|---|---|
| 覆盖范围小 | 只能盯局部，视野外发生什么不知道 | 按预期缺陷位置布视场 |
| 布光难 | 工作距离短，反光与阴影更明显 | 稳光源，调整角度 |
| 对中要求高 | 分层不在视场内就白测 | 试前确认关注区位置 |
| 追踪受限 | 分层走出视场就丢 | 预留移动方向余量 |

高分辨率是以视场换来的。视场缩到几毫米，分层一旦走出这个窗口，高应变带前沿就丢了，所以布视场时要把预期扩展方向和余量算进去。对中也更讲究，预埋缺陷偏出视场，拍到的是没异常的区域，容易被误判成没有前兆。这些代价事先说清，比事后返工便宜。

<a id="chinese-section-9"></a>

## 案例：风电叶片层合板用了什么

| 项目 | 做法 | 对应的手段 |
|---|---|---|
| 试件 | 玻璃纤维/环氧树脂层合板 | 半透明，DVC 有条件 |
| 初始缺陷 | 层间预埋聚四氟乙烯薄膜 | 已知分层位置 |
| 采集 | 3D-DIC，1 Hz | 表面连续记录 |
| 前兆 | 直径约 5 mm 的应变集中岛，高出 30% | 靠像素与视场看细 |
| 演化 | 岛扩大并向一侧移动 | 连续采集追前沿 |
| 临界 | 表面应变突然下降 | 终点信号 |

风电叶片制造商选的是表面 3D-DIC 路线，以 1 Hz 连续采集层合板疲劳试验。层间预埋聚四氟乙烯薄膜制造初始分层后，表面先出现直径约 5 mm、高出周围 30% 的应变集中岛，随后扩大并朝一侧移动，对应的就是分层推进。到临界尺寸，表面应变突然下降，刚度丧失，试件随即断裂。从材料看，玻璃纤维层合板也具备 DVC 条件；从问题看，这组试验要的是连续演化，表面 DIC 更顺手。

<a id="chinese-section-10"></a>

## 边界：各手段看不到什么

高分辨率 DIC 看不到视场之外，也看不到厚度方向；它抓的是表面异常，分层在第几层、有多深，单面定不出来。双面 DIC 能判穿透，给不出内部形貌，也判不出多层界面里到底哪几层脱开；两侧时间对不齐，结论就不可靠。DVC 受材料限制，不透明材料用不了，且多为离散状态，连续追踪不如表面测量。三套手段共同的边界是：都在测位移或应变，应力与牵引力要靠模型换算，不能直接说成分层界面强度。把边界写在前面，能省掉不少无效配置：不清楚边界，容易把表面手段当内部成像来用，做完才发现问题没答。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 先看材料再选手段

透明或半透明材料三条路都可考虑；不透明材料直接排除 DVC，围绕表面与双面设计。

### 2. 按问题定视场

要抓前兆就把视场缩到预期起裂区附近，要判穿透就配双面，把余量留给扩展方向。

### 3. 制斑与标定

表面做高对比度散斑，完成标定，固定相机与试件，双面时两侧分别标定。

### 4. 同步采集与对齐

按节拍连续采集，必要时两面同步触发，时间戳与循环数对齐。

### 5. 交叉判读

表面云图找异常，双面判穿透，必要时用 DVC 或切片对内部，别只信一套结果。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统常被当作高分辨率表面手段来用：两千万像素级相机加微距镜头把视场缩到几毫米，抓微米级应变异常；加双面配置后，正反两面同步测量能判断分层是否穿透厚度。它不直接看内部，强项在把表面应变场记细、记连续，用云图形态与时间演化给出证据。成立条件有三条：关注区落在视场内，散斑与标定稳定，双面测量时两侧时间对齐。

边界也清楚：厚度方向的位置、内部三维形貌读不到，不透明材料也没有 DVC 可补。判断是否配置过剩也不难：若只需要知道分层有没有、面积多大，常规无损检测更直接，高分辨率加双面就是多余的；若材料透明、想看内部三维场，直接上 X 射线 CT 加 DVC 更对路，不必把表面视场放到很小。手段的价值在对症，不在齐备。

<a id="chinese-section-13"></a>

## 常见问答

### 高分辨率 DIC 和双面 DIC 能不能只选一个？

看问题。读早期表面异常要的是高分辨率；判穿透要的是双面同步；两样都要，就在同一关注区把两套合起来用。

### 玻璃纤维层合板，用表面 DIC 还是 DVC？

两条路都开着，让问题定。要连续演化就用表面 DIC 以 1 Hz 记录；要直接看内部三维形貌就上 DVC，两者可以互相印证。

### 双面测量时两侧画面对不齐，会怎样？

两侧异常若不是同一时刻，就不能对照着判穿透，结论不可靠。要用同步触发，并把时间戳与循环数对齐。

<a id="chinese-section-14"></a>

## 结语

三种手段回答三个问题：表面够不够细、有没有穿透、里面长什么样。高分辨率用视场换细节，双面用同步换穿透判断，DVC 只对透明或半透明材料开口。按材料与问题选手段，比把配置堆齐省事；先把材料与问题摆清楚，剩下的才是参数。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# High-resolution macro, dual-surface measurement and DVC: three ways to view internal cracks and their limits

## Contents

- [Executive answer](#english-section-1)
- [Why one method is not enough](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [High-resolution DIC: pixels, macro lens and field](#english-section-4)
- [Dual-surface DIC: judging penetration](#english-section-5)
- [DVC: the transparent or translucent premise](#english-section-6)
- [Division of labour and combinations](#english-section-7)
- [The cost of shrinking the field](#english-section-8)
- [Case: what a wind blade laminate used](#english-section-9)
- [Boundaries: what each method cannot see](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Three methods look at internal cracks from different angles. High-resolution DIC pairs a twenty-megapixel-class camera with a macro lens, shrinking the field to a few millimetres to catch micron-level anomalies. Dual-surface DIC compares front and back strain fields to judge whether delamination penetrated through thickness. DVC reconstructs the interior from X-ray CT and correlates volume images for internal 3D displacement and strain in transparent or translucent materials. None replaces another: one handles detail, one penetration, one the interior.

<a id="english-section-2"></a>

## Why one method is not enough

Delamination is a multi-sided problem: small, deep, visible as a surface trace yet hidden inside.

| Problem | Single method limit | Better fit |
|---|---|---|
| Surface microstrain | Field and pixels miss it | High-resolution DIC, macro lens |
| Penetration | One side gives projection only | Dual-surface DIC |
| Internal 3D network | Surface inversion misses morphology | X-ray CT with DVC |
| Direct interior view | Indirect for clear materials | DVC, transparent or translucent only |

High-resolution DIC sees the surface finely but cannot tell depth or penetration. Dual-surface capture judges penetration without internal shape. For transparent materials the surface route is a detour, since the interior is measurable directly.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Limit |
|---|---|---|
| Micron-level anomaly | Twenty-megapixel-class camera, macro lens, few-millimetre field | Small coverage |
| Penetration | Front and back together | Penetration only, no shape |
| Internal 3D fields | X-ray CT with DVC | Transparent or translucent only |
| Continuous evolution | Full-field capture, band tracking | Stable speckle and calibration |
| Layup comparison | Same conditions, same field | Only layup varies |

Choose by material first. Glass fibre laminates are transparent or translucent, so DVC is open; opaque carbon fibre laminates must use surface plus dual-side capture. Then choose by question: precursor, penetration or internal 3D field.

<a id="english-section-4"></a>

## High-resolution DIC: pixels, macro lens and field

| Element | Practice | Gain | Cost |
|---|---|---|---|
| Pixels | Twenty-megapixel-class camera | Smaller pixel footprint | More data |
| Lens | Macro lens | Few-millimetre field | Short working distance |
| Field | A few millimetres | Micron-level anomaly visible | Local region only |
| Capture | Continuous recording | Timing and movement | Storage and stability |

The three work together: pixels give density, the macro lens shrinks the field, and a small field makes each pixel stand for a smaller real distance. Pixels without a small field still average out anomalies; a small field without pixels narrows the view without detail. Matched, they deliver micron-level strain.

<a id="english-section-5"></a>

## Dual-surface DIC: judging penetration

| Two sides | Judgement | Note |
|---|---|---|
| Anomaly on both at one moment | Through-thickness damage | Timestamps must align |
| One side only | Stays near that side | May grow |
| Anomalies at offset positions | Possibly separate flaws | Read contour shape |
| Both quiet | No penetration sign yet | Not a substitute for inspection |

Through-thickness delamination affects plies on both faces, so both strain fields show an anomaly at the same moment; one side alone means opening stays local. Synchrony is essential, since mismatched moments invalidate the call. It answers penetration, not internal shape or how many interfaces opened.

<a id="english-section-6"></a>

## DVC: the transparent or translucent premise

| Premise | Meaning | If missed |
|---|---|---|
| Material transmits X-rays | Glass fibre, transparent or translucent | Contrast too low |
| CT reconstruction | Volume image first | No volume, no correlation |
| Trackable internal texture | Microstructure matches under load | 3D field unstable |
| Imaging during loading | Stepwise or in situ | Discrete states only |

DVC gives internal 3D displacement and strain, but the material must pass X-rays and hold trackable texture. Glass fibre laminates fit; opaque carbon fibre ones fail on contrast and texture. DVC usually gives discrete states, so continuous surface DIC complements it.

<a id="english-section-7"></a>

## Division of labour and combinations

| Combination | Answers | Fits |
|---|---|---|
| High-resolution DIC alone | Microstrain anomaly and evolution | Local precursor focus |
| Dual-surface DIC | Whether penetration occurred | Depth-direction growth |
| High-resolution plus dual | Detail plus penetration | Both sides, one region |
| DVC | Internal 3D network | Clear materials |

Combine by question. Opaque carbon fibre laminates cannot use DVC, so high-resolution DIC targets local anomalies, with dual-side capture when penetration matters. Glass fibre laminates can use DVC inside and surface DIC for evolution, cross-checking. Stacking all three may just drain budget.

<a id="english-section-8"></a>

## The cost of shrinking the field

| Cost | Manifestation | Mitigation |
|---|---|---|
| Small coverage | Local region only | Set field by expected defect |
| Hard lighting | Glare at short distance | Stable source, adjust angle |
| Alignment sensitive | Out-of-field defect unseen | Confirm region before test |
| Tracking limited | Growth leaves the window | Reserve margin along growth |

High resolution is bought with field of view. With a few millimetres, the band front is lost once delamination exits the window; reserve margin along growth. Poor alignment shows an anomaly-free region, misread as no precursor. Stating costs early beats rework.

<a id="english-section-9"></a>

## Case: what a wind blade laminate used

| Item | Practice | Method |
|---|---|---|
| Specimen | Glass fibre/epoxy laminate | Translucent, DVC feasible |
| Initial defect | PTFE film between plies | Known location |
| Capture | 3D-DIC at 1 Hz | Continuous surface record |
| Precursor | Island about 5 mm, 30 percent higher | Pixels and field |
| Evolution | Island expands, moves sideways | Track front across frames |
| Critical | Surface strain drops suddenly | End signal |

The wind blade manufacturer chose the 3D-DIC surface route at 1 Hz. An island about 5 mm across appeared 30 percent above surroundings, then expanded and shifted sideways as delamination advanced. At critical size strain dropped and the specimen fractured. Glass fibre permits DVC too, but continuous evolution favoured surface capture.

<a id="english-section-10"></a>

## Boundaries: what each method cannot see

High-resolution DIC sees no further than its field and nothing through thickness; one side cannot tell interface or depth. Dual-surface capture judges penetration without internal shape. DVC is closed to opaque materials and often gives discrete states. All three measure displacement or strain; stress and traction come through model conversion.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Read the material first

Transparent or translucent laminates open all three routes; opaque ones exclude DVC.

### 2. Set field by question

For precursors shrink the field near the expected zone; for penetration add dual-side capture.

### 3. Prepare speckle and calibrate

Apply high-contrast speckle, calibrate, fix cameras and specimen, calibrate both sides.

### 4. Capture in sync

Capture at the test rhythm; trigger both sides together when needed; align timestamps with cycles.

### 5. Cross-check readings

Find anomalies in surface contours, judge penetration from both sides, use DVC or sectioning inside when possible.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC serves as a high-resolution surface route: a twenty-megapixel-class camera with macro lens narrows the field to a few millimetres for micron-level anomalies, and dual-side configuration judges penetration. It does not image the interior; it records surface strain finely and continuously, so shape and evolution become evidence. Conditions: the region stays in view, speckle and calibration hold, and both sides align in time.

Limits: depth and internal morphology stay unread, and opaque materials have no DVC to fall back on. Overconfiguration is easy to spot: if existence and area suffice, routine non-destructive testing is more direct and high-resolution plus dual-side is superfluous; for transparent materials wanting internal 3D fields, CT with DVC fits better.

<a id="english-section-13"></a>

## Frequently asked questions

### High-resolution DIC or dual-surface DIC: pick one?

Pick by question: high resolution for early anomalies, dual-side synchrony for penetration, both when both matter.

### Glass fibre laminate: surface DIC or DVC?

Both are open. Continuous evolution favours surface DIC at 1 Hz; direct internal 3D morphology favours DVC; the two cross-check.

### What happens when two sides are out of sync?

Anomalies from different moments cannot be compared, so penetration calls turn unreliable. Trigger both together, align timestamps.

<a id="english-section-14"></a>

## Conclusion

Three methods answer three questions: is surface detail fine enough, did delamination penetrate, what does the interior look like. High resolution buys detail with field of view, dual-side capture judges penetration by synchrony, and DVC opens the interior to clear materials only. Match method to question before stacking specifications.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
