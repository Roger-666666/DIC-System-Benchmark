# 裂纹扩展自动追踪与 da/dN：每 5000 次循环人工读数怎么省掉

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 疲劳裂纹扩展试验的人工读数，钱不只花在工时上：每 5000 次循环记一个数，过程细节全丢了。本文讲内置裂纹识别怎么把尖端位置变成连续曲线、怎么复核，也讲清楚哪些试验不必为自动追踪配全套设备。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [人工读数的成本藏在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [内置裂纹识别算法在做什么](#chinese-section-4)
- [裂纹长度-时间曲线怎么变成 da/dN](#chinese-section-5)
- [10 Hz 采样与 5000 次循环的节奏](#chinese-section-6)
- [曲折路径与视野边界](#chinese-section-7)
- [案例：7075 铝合金 CT 试样的逐循环记录](#chinese-section-8)
- [自动追踪结果的复核办法](#chinese-section-9)
- [边界：识别失败与数据缺口](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

疲劳裂纹扩展试验的核心输出是 da/dN：每个循环裂纹长多少。传统做法靠显微镜人工读数，案例里每 5000 次循环才记一次，大量过程细节丢掉，读数还带主观因素。DIC 软件内置裂纹识别算法，自动检测尖端位置并输出裂纹长度随时间曲线，3D-DIC 用五百万像素相机、10 Hz 采样，可逐循环记录尖端位置，同时保留尖端前方应变分布，初期 0.2 mm 的塑性区也能读到。省掉的不只是人力：连续曲线直接作 da/dN 拟合输入，路径一变，追踪仍跟得上。只想要少量离散点时，人工读数仍够用。

<a id="chinese-section-2"></a>

## 人工读数的成本藏在哪

人工读数的成本不只是工时。采样稀疏：每 5000 次循环停一次、在显微镜下找尖端、记一个数，裂纹在两次读数之间怎么走看不到，da/dN 只能靠稀疏点差分，斜率对读数误差敏感。第二是主观一致：不同人、同一人不同疲劳状态下判断尖端位置会有差别，裂纹面粗糙或反光时更容易看偏。第三是停机：读数要停加载、对焦、找位置，试验节奏被打断，周期拉长。

| 成本项 | 人工读数 | 后果 |
|---|---|---|
| 采样密度 | 每 5000 次循环一次 | 过程曲线缺失 |
| 一致性 | 人眼判断尖端 | 读数带主观偏差 |
| 试验节奏 | 停机对焦读数 | 周期被拉长 |
| 路径变化 | 靠肉眼跟 | 曲折路径易跟丢 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

要自动追踪，配置要围绕尖端始终在视场里、始终可识别来选。3D-DIC 用五百万像素相机、10 Hz 采样，视场覆盖裂纹经过的整段路径，尖端加载中带着散斑。da/dN 关注的单次扩展量不大，视场宁大勿小，像素也不能太低，尖端要落在足够的散斑细节上。采集与循环数同步，长度曲线的时间轴才对得上。

| 需求 | 配置对应 | 落到数据上 |
|---|---|---|
| 尖端可识别 | 尖端区域散斑完整 | 识别输入不缺 |
| 覆盖扩展路径 | 视场覆盖整段行程 | 尖端不出画面 |
| 采样自动 | 定频连续采集 | 长度随时间曲线 |
| 与循环同步 | 图像与循环数对齐 | da/dN 横轴可靠 |
| 辅助信息 | 同步输出前方应变场 | 塑性区一并留存 |

<a id="chinese-section-4"></a>

## 内置裂纹识别算法在做什么

裂纹识别算法是从位移场里找尖端：尖端两侧位移不连续、场里出现突变带，算法沿裂纹面追到端点，记为当前帧的尖端坐标，再累计得出长度。识别不是每帧从零猜：上一帧的尖端位置作为下一帧起点，在邻域里搜索，尖端随循环缓慢前移，比逐帧全图搜索稳。算法还会叠加几何约束，比如尖端只能沿裂纹面推进，避免被散斑噪声拽跑。输出的是坐标序列和长度曲线，不是单个数字。

| 环节 | 算法做什么 | 省掉什么 |
|---|---|---|
| 找裂纹带 | 定位位移突变带 | 人眼找裂纹 |
| 定尖端 | 沿裂纹面追到端点 | 显微镜对焦判断 |
| 跨帧跟踪 | 上一帧位置作起点 | 每帧重新找 |
| 输出 | 尖端坐标与长度曲线 | 手工抄录整理 |

<a id="chinese-section-5"></a>

## 裂纹长度-时间曲线怎么变成 da/dN

有了长度随时间的连续曲线，da/dN 的求法与常规一致：长度对循环数求导，或相邻点差分。区别在数据密度：人工每 5000 次循环一个点，差分步长就是 5000 次循环；逐循环记录能把步长缩得很小，局部起伏看得出来，拟合模型也更从容。求导前要平滑：原始曲线含识别噪声，直接差分会把噪声放大成毛刺；窗口别开太大，否则真拐点也被抹掉。

| 步骤 | 做法 | 注意点 |
|---|---|---|
| 长度序列 | 逐帧尖端位置累计 | 剔除明显跳点 |
| 求导 | 对循环数差分或拟合 | 步长要写明 |
| 平滑 | 轻滤波后求导 | 窗口别过大 |
| 拟合 | da/dN 对应力强度因子范围作图 | 与对照方法并排 |

<a id="chinese-section-6"></a>

## 10 Hz 采样与 5000 次循环的节奏

采样频率和循环数是两个时间尺度。案例里 3D-DIC 是 10 Hz，每秒十帧；每 5000 次循环读数一次是另一回事，试验机循环频率远高于 10 Hz，所以「逐循环记录」不是每个循环一帧，而是记录与循环计数的连续对应。10 Hz 给的长度-时间曲线已足够密，与循环计数对齐后能按循环数重采样。要不要更高：一次循环里裂纹明显步进、或要看循环内细节时才需要；只看扩展速率，10 Hz 已足够。

| 量 | 人工读数 | 案例 DIC |
|---|---|---|
| 时间节奏 | 每 5000 次循环 | 10 Hz 连续 |
| 长度点 | 离散少量 | 连续曲线 |
| 与循环关系 | 读数时记一次 | 帧与计数对齐 |
| 适用 | 粗略速率 | 局部波动也可见 |

<a id="chinese-section-7"></a>

## 曲折路径与视野边界

人工读数默认裂纹一直朝前长，显微镜跟着尖端走；复合材料、焊接接头这类非均匀材料的裂纹常沿界面或薄弱区曲折前进，一段横向一段纵向，人工追踪既慢又容易跟丢。全场图像不依赖预设路径：每一帧的裂纹带都在画面里，识别沿实际裂纹带走。边界也在这里：尖端走出视场，算法再强也没有输入；视场放大能看细节，却缩短可追踪的长度范围。稳妥做法是视场按整段路径布置，分辨率不足时在末端换视场或分段试验，换视场要重新标定并标清衔接点。

<a id="chinese-section-8"></a>

## 案例：7075 铝合金 CT 试样的逐循环记录

7075 铝合金紧凑拉伸（CT）试样的疲劳裂纹扩展试验给出一组直接对照：传统方法用显微镜人工读尖端位置，每 5000 次循环记一次；3D-DIC 用五百万像素相机、10 Hz 采集，自动记录尖端位置并输出裂纹长度随时间曲线，同时给出尖端前方应变分布。扩展初期塑性区只有 0.2 mm，应变片标距 1–3 mm 读不出，DIC 云图能看到；同一批数据算出的 J 积分与标准柔度法吻合在 5% 以内，说明连续曲线不只看趋势，也能进入定量链路。人工读数还可抽几个循环数做对照，检查识别有没有跑偏。

| 项目 | 人工读数 | DIC 自动追踪 |
|---|---|---|
| 试样 | 7075 铝合金 CT | 同左 |
| 采集 | 每 5000 次循环停机 | 五百万像素，10 Hz |
| 输出 | 离散长度点 | 长度-时间曲线 |
| 附带 | 无 | 尖端应变分布 |
| 校验 | — | J 积分吻合 5% 以内 |

<a id="chinese-section-9"></a>

## 自动追踪结果的复核办法

自动不等于不用管。复核分三层：先看曲线本身，长度随循环数应单调前移，出现回跳、台阶或长时间不动，先查识别是否跳到裂纹另一侧或散斑噪声上。再抽帧核对，挑开始、快速扩展段、结束几帧，人工标尖端位置与算法结果比，差得多就查设置。最后看物理一致性，把长度曲线求出的速率与载荷、循环数放一起看趋势。复核成本远低于全程人工读数，却能挡住绝大多数识别错误。

<a id="chinese-section-10"></a>

## 边界：识别失败与数据缺口

自动追踪的边界要提前知道。散斑在尖端破碎或脱落，位移场在那里成空洞，识别失去依据；裂纹面闭合、接触或氧化让位移不连续变弱，算法可能把尖端定在偏后位置。裂纹分叉时该追哪一条要事先约定规则，否则长度曲线会跳。视场边缘、遮挡和过曝同样造成缺帧。还有老问题：DIC 读的是表面场，内部裂纹前缘看不到；表面长度与内部前缘长度并不总相等，判扩展速率时要说明取的是哪一个。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 规划扩展路径与视场

按预估裂纹走向布置视场，覆盖从初始到终止的长度范围，留出两侧张开余量。

### 2. 制备散斑与标定

尖端可能经过的整段路径都做散斑，完成视场与畸变标定，确认尖端位置可分辨。

### 3. 设定采样与同步

按试验节奏设采集频率，图像帧与循环计数对齐，试采集一段确认对应关系。

### 4. 启用识别并连续采集

开启内置裂纹识别，逐帧输出尖端位置，监控曲线是否连续，异常帧先标记不删。

### 5. 复核与求 da/dN

抽帧人工核对尖端位置，平滑后对循环数求导，标注步长与剔除点，再作 da/dN 曲线。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在疲劳裂纹扩展试验里的作用，是把尖端定位从「停机去找」变成「图像连续输出」：3D-DIC 以 10 Hz 连续采集，内置裂纹识别逐帧给出尖端位置与长度-时间曲线，逐循环的尖端位置可按循环数重采样，尖端前方应变分布同步保留，塑性区尺寸、J 积分也能用同一批数据算出。成立条件：整段路径都有有效散斑，尖端始终在视场内，图像与循环数同步，识别结果经过抽帧复核。边界：测的是表面裂纹长度，内部前缘看不到；分叉、闭合、尖端破碎或出视场时识别失效，需要约定规则或补人工确认；换视场或重新标定会在曲线上留下衔接点。什么时候不划算：试验只要求每 5000 次循环一个长度值、只关心大致速率、裂纹走向笔直时，人工读数加显微镜就够，全套自动追踪属于配置过剩；只有局部波动、曲折路径或同步应变场真的进入分析目标，自动追踪的投入才值得。

<a id="chinese-section-13"></a>

## 常见问答

### 自动追踪的尖端位置和人工读数差多少？

没有固定差值，取决于散斑、视场和识别设置。稳妥的用法是把人工读数当抽检：开始、快速段、结束各抽几帧对照，差别超出尖端分辨率就查设置，而不是硬给一个全局误差。

### 10 Hz 对疲劳扩展试验够不够，要不要更高？

看分析目标。只要长度-时间曲线和 da/dN，10 Hz 已经比每 5000 次循环的记录密得多；要看单个循环内的步进、或与载荷波形逐点对齐，才需提高采样，代价是存储与解算量上去。

### 裂纹路径曲折或走到视场边缘，识别还能跟住吗？

曲折本身不是问题，裂纹带在画面里，算法沿实际路径走；真正的边界是出视场和散斑失效。视场按整段路径布置、留两侧余量；必须换视场时重新标定并标出衔接点。

<a id="chinese-section-14"></a>

## 结语

把每 5000 次循环停机读一次换成连续自动追踪，省下三样东西：人力与停机时间、稀疏采样丢掉的过程细节、人眼判断的主观偏差。换来的是连续长度-时间曲线、同步的尖端应变场，以及可直接求导的 da/dN 输入；前提是散斑覆盖整段路径、视场放得下尖端、识别经过抽帧复核。只靠离散点就能交差的试验，不必为自动追踪配全套设备。先看分析要不要过程，再决定省不省这份人工。

<a id="chinese-section-15"></a>

## 参考资料

[传统方法之困—DIC 技术破解裂纹尖端全场应变测量难题](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Automatic crack growth tracking and da/dN: removing the manual reading every 5000 cycles

## Contents

- [Executive answer](#english-section-1)
- [Where the cost of manual reading hides](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [What the built-in crack recognition does](#english-section-4)
- [From the length-time curve to da/dN](#english-section-5)
- [10 Hz sampling against the 5000-cycle rhythm](#english-section-6)
- [Curved paths and the field edge](#english-section-7)
- [Case: cycle-by-cycle records on a CT specimen](#english-section-8)
- [Checking automatic tracking results](#english-section-9)
- [Boundaries: recognition failure and data gaps](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Fatigue tests aim at da/dN. Manual microscopy read the tip once every 5000 cycles, losing most of the process. Built-in recognition finds the tip automatically and outputs crack length against time; 3D-DIC with a five-megapixel camera at 10 Hz recorded tip position and the strain field ahead. Continuous curves feed da/dN fitting and stay trackable on curved paths.

<a id="english-section-2"></a>

## Where the cost of manual reading hides

Manual reading costs more than labour. Stopping every 5000 cycles leaves growth between readings unseen, so da/dN relies on sparse differences and is sensitive to reading error. Operator judgement varies, and each reading means stopping the load, focusing and searching, stretching the test.

| Cost item | Manual reading | Consequence |
|---|---|---|
| Sampling density | Once every 5000 cycles | Process curve missing |
| Consistency | Eye judgement | Subjective offset |
| Test rhythm | Stop, focus, read | Longer test |
| Path changes | Followed by eye | Curved paths lost |

Sparse sampling also hides bursts, pauses and path changes.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Automatic tracking needs the tip inside the field and recognisable throughout. The case used 3D-DIC with a five-megapixel camera at 10 Hz, a field over the whole path, and speckle on the tip; capture stayed synchronised with the cycle count so the time axis is trustworthy.

| Requirement | Configuration | Result |
|---|---|---|
| Tip recognisable | Intact speckle | Input present |
| Path covered | Field spans travel | Tip in frame |
| Automatic sampling | Continuous fixed rate | Length against time |
| Cycle sync | Frames aligned | Reliable da/dN axis |
| Extra data | Strain field exported | Plastic zone kept |

<a id="english-section-4"></a>

## What the built-in crack recognition does

Recognition looks for the tip in the displacement field: the crack shows as a jump band, so the algorithm follows the face to its end and records the tip coordinate. The previous position starts the next search, suiting a slowly advancing tip better than a fresh full-image search. Geometric constraints keep it on the crack face and away from speckle noise.

| Step | What happens | Replaces |
|---|---|---|
| Find band | Locate displacement jump | Eye search |
| Fix tip | Follow face to end | Microscope judgement |
| Track frames | Start from last position | Fresh search each frame |
| Output | Tip coordinates, length curve | Manual transcription |

<a id="english-section-5"></a>

## From the length-time curve to da/dN

With a continuous length-time curve, da/dN follows the usual recipe: differentiate length against cycle count, or difference neighbouring points. Readings every 5000 cycles set the step at 5000, while cycle-by-cycle records shrink it and expose local fluctuation. Smooth before differentiating, since recognition noise becomes spikes; a wide window erases real turning points.

| Step | Practice | Caution |
|---|---|---|
| Length series | Accumulate tip positions | Remove obvious jumps |
| Differentiate | Differences or fit versus cycles | State the step |
| Smooth | Light filter before derivative | Window not too wide |
| Fit | da/dN against stress intensity range | Beside reference data |

<a id="english-section-6"></a>

## 10 Hz sampling against the 5000-cycle rhythm

Sampling rate and cycle count are two time scales. The case ran at 10 Hz, ten frames per second, while reading once per 5000 cycles is separate; the machine cycles far faster than 10 Hz. Cycle-by-cycle recording therefore means continuous correspondence with the counter, and the curve can be resampled by cycles. Higher rates matter only for in-cycle steps.

| Quantity | Manual | DIC case |
|---|---|---|
| Timing | Every 5000 cycles | 10 Hz continuous |
| Length points | Few, discrete | Continuous curve |
| Cycle link | Logged at reading | Frames aligned |
| Use | Rough rate | Fluctuation visible |

<a id="english-section-7"></a>

## Curved paths and the field edge

Manual reading assumes a straight crack, with the microscope following the tip; in composites or welded joints the crack turns along interfaces or weak zones, and manual tracking is slow and easily lost. A full-field image holds the crack band each frame, so recognition follows the real path. The boundary is field exit, and a wider field shortens trackable length. Lay the field over the whole path and mark any switch.

<a id="english-section-8"></a>

## Case: cycle-by-cycle records on a CT specimen

A 7075 aluminium compact tension fatigue test gives the comparison. Microscopy read the tip every 5000 cycles; 3D-DIC with a five-megapixel camera at 10 Hz recorded tip position automatically, output length against time and kept the strain field ahead. The early 0.2 mm plastic zone was invisible to a 1-3 mm gauge, and the J integral matched the standard method within 5 percent.

| Item | Manual | DIC tracking |
|---|---|---|
| Specimen | 7075 aluminium CT | Same |
| Capture | Stopped every 5000 cycles | Five-megapixel, 10 Hz |
| Output | Discrete length points | Length-time curve |
| J integral | None | Within 5 percent |

<a id="english-section-9"></a>

## Checking automatic tracking results

Automatic does not mean unattended. Check the curve first: length should advance monotonically, and a jump back, plateau or long stall points to recognition slipping to the other crack face. Then sample frames at start, fast growth and end against hand marks. Finally read growth rate beside load and cycles.

<a id="english-section-10"></a>

## Boundaries: recognition failure and data gaps

Boundaries should be known in advance. Broken or flaked speckle leaves a hole and recognition loses its basis; closure, contact or oxidation weakens the discontinuity and the tip may sit too far back. With branching, the band to follow must be fixed or the curve jumps. Edges, shadowing and overexposure drop frames. Surface length differs from internal front length.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Plan path and field

Lay the field over the expected path, covering initial to final length with margin for opening.

### 2. Speckle and calibrate

Speckle the whole path, calibrate field and distortion, and confirm the tip is resolvable.

### 3. Set sampling and synchronisation

Set capture rate to the test rhythm, align frames with the counter, and run a short trial.

### 4. Enable recognition and capture

Enable recognition, output tip position per frame, watch continuity, and mark odd frames rather than deleting them.

### 5. Check and compute da/dN

Compare sampled frames with hand marks, smooth before differentiating, state step and removed points, and plot da/dN.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC changes tip location from stopping the test to continuous image output: 3D-DIC captures at 10 Hz, built-in recognition gives tip position and a length-time curve frame by frame, tip positions resample against cycles, and the strain field ahead is kept. Conditions are speckle along the path, the tip inside the field, images synchronised with cycles, and results spot-checked. Boundaries are surface length only, recognition failing at branches, closure, broken speckle or field exit, and recalibration leaving a joint. When one length value per 5000 cycles is enough, manual reading suffices and a tracking set is excess configuration; it pays when local fluctuation or curved paths enter the analysis.

<a id="english-section-13"></a>

## Frequently asked questions

### How far is the tracked tip from a manual reading?

No fixed difference; it depends on speckle, field and settings. Use manual readings as spot checks at start, fast growth and end, and inspect settings when the gap exceeds tip resolution.

### Is 10 Hz enough for fatigue growth?

Depends on the goal. For a curve and da/dN, 10 Hz is far denser than one record per 5000 cycles; higher rates serve in-cycle steps or waveform alignment, at more cost.

### Can recognition follow a curved path or the field edge?

Curvature is not the limit, since the band stays in frame; field exit and speckle failure are. Lay the field over the whole path and mark any field switch on the curve.

<a id="english-section-14"></a>

## Conclusion

Continuous tracking replaces a stop-and-read every 5000 cycles and saves labour, downtime, lost process detail and operator judgement. In exchange comes a length-time curve, a synchronised tip strain field and da/dN input, provided speckle covers the path, the field holds the tip and results pass spot checks. Tests needing only discrete points need not carry the full set.

<a id="english-section-15"></a>

## References

[Where traditional methods fail: full-field strain measurement at the crack tip](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
