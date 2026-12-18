# 重复性测试与统计指标：均值、标准差与再现性

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 重复性测试不复杂，难在条件真的保持一致。做几次、算哪些统计量、波动到多少算大，这些问题先想清楚再上相机，比测完再解释省事。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [重复性测的是什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [条件一致性：哪些必须锁住](#chinese-section-4)
- [多次测量怎么安排](#chinese-section-5)
- [均值、标准差与波动](#chinese-section-6)
- [振型与阻尼的重复性怎么读](#chinese-section-7)
- [再现性：换人、换时段、换装夹](#chinese-section-8)
- [波动大时先查什么](#chinese-section-9)
- [重复性测试的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

重复性测试要回答的问题很朴素：同一套结构、同一套散斑与照明、同样的激励与环境，DIC 测出来的模态结果会不会变。做法是多次测量，每次记录模态频率、阻尼比与振型，再算均值、标准差等统计指标。波动小，说明重复性良好；波动大，先别急着怀疑算法，往往是指标本身选得不合适，或者条件没有锁住。这条路径不依赖理论模型，也不需要额外传感器，是四条验证路径里最能暴露随机误差的一条，也是最容易被做成「测一次就算」的一条。换个角度看，它测的是整套流程的稳定性：相机、散斑、照明、触发、算法，哪一环今天和昨天不一样，都会在多次结果里留下痕迹。

<a id="chinese-section-2"></a>

## 重复性测的是什么

重复性测的不是准确度，而是稳定度。它回答「再做一次还是这个数吗」，顺带把随机误差的大小摆出来；系统误差它看不见，标定错了、坐标映射错了，重复多少次都会稳定地错下去。所以重复性要通过，还得配合仿真对照或传感器对照。这也解释了为什么重复性好的结果不能直接当准确结果用，两条性质要分开验证。

| 看什么 | 重复性测试能给 | 给不了 |
|---|---|---|
| 频率波动 | 多次结果的离散程度 | 与真值的偏差 |
| 阻尼波动 | 识别稳定性 | 阻尼模型是否正确 |
| 振型一致性 | 形态是否可重复 | 振型是否对应真模态 |
| 随机误差 | 标准差大小 | 标定与系统误差 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 重复需求 | 对应能力 | 落到结果上 |
|---|---|---|
| 多次一致采集 | 固定帧率与曝光设置 | 每次位移尺度一致 |
| 逐次识别 | 同一套频域与时域算法 | 结果可比 |
| 振型比较 | 全场振型输出 | 多次之间算 MAC |
| 过程可追溯 | 原始图像与参数留存 | 异常次可回查 |
| 再现性抽查 | 可重新装夹与标定 | 跨条件对比 |

<a id="chinese-section-4"></a>

## 条件一致性：哪些必须锁住

重复性测试最容易失败的地方，是以为条件没变。激励方式要一致：力锤敲击的位置、方向与力度，激振器的信号类型与幅值，换成随机激励和阶跃激励，结果就不能放在一组比。环境参数要一致：温度、支承与夹持状态、周围振动源。采集设置也要一致：帧率、曝光、增益、标定文件，任何一项改过，前后两次就不是同一个试验。把这些写成一页清单，每次测量前对一遍，比事后回忆可靠。清单还要写明谁负责核对、什么时候核对，口头约定「条件不变」在连续几小时的试验里很容易走样，写下来并在每次采集前打勾，成本很低。

| 条件 | 要锁住什么 | 改了会怎样 |
|---|---|---|
| 激励 | 位置、方向、力度或信号 | 激励谱变化 |
| 环境 | 温度、支承、外部振动 | 频率与阻尼漂移 |
| 采集设置 | 帧率、曝光、增益 | 位移尺度变化 |
| 标定 | 标定文件与状态 | 全场尺度偏移 |

<a id="chinese-section-5"></a>

## 多次测量怎么安排

次数不必追求多，但要有起码的重复。每次测量之间保留完整流程：重新触发、重新采集、重新识别，而不是把同一段数据切几段当多次。组内测量之间可以短暂间隔，看看短时漂移；条件允许时跨时段再做一组，能暴露温度与支承的慢变化。所有原始数据、参数文件与识别结果按次编号保存，后面算标准差才有据可查。测量间隔也要记：两次之间隔了几分钟还是隔了一夜，对温度敏感的结构，结论可能完全不同。

| 安排 | 做法 | 能看出 |
|---|---|---|
| 连续多次 | 同一时段重复采集 | 短时随机误差 |
| 跨时段 | 隔一段时间再测 | 温度与漂移影响 |
| 重新装夹 | 拆装后重测 | 安装重复性 |
| 编号存档 | 数据与参数按次保存 | 结果可追溯 |

<a id="chinese-section-6"></a>

## 均值、标准差与波动

均值给出多次测量的中心，标准差给出离散程度，两者要成对看：均值漂了、标准差很小，说明有系统性的变化；均值稳定、标准差大，说明随机误差占主导。判读波动大小时，最好用相对量而不是绝对值，比如标准差相对均值的比例，不同阶之间才好比较。还有一条实用经验：先看逐次序列，再看统计量，序列里若有阶梯式跳变，往往对应某次中途改过参数或换过散斑。如果只有两三次测量，标准差的参考价值有限，不宜拿它去卡很窄的阈值；次数少时，逐次数值本身更值得看。

| 指标 | 含义 | 怎么读 |
|---|---|---|
| 均值 | 多次结果的中心 | 看是否跨次漂移 |
| 标准差 | 结果的离散程度 | 越大随机误差越重 |
| 相对波动 | 标准差与均值之比 | 便于跨阶比较 |
| 逐次序列 | 每次结果的排列 | 阶梯跳变提示条件变了 |

<a id="chinese-section-7"></a>

## 振型与阻尼的重复性怎么读

频率的重复性最好读，数值小、变化直观；阻尼比和振型要麻烦一些。阻尼比对噪声、滤波与算法参数都敏感，多次之间差得多不一定是试验不稳，先固定算法再比；振型的重复性用模态置信准则（MAC）逐次比对，同一阶振型在多次之间保持高相关，说明测点匹配与全场位移是稳定的。把频率、阻尼、振型三项分开报告，比用一个笼统的「重复性良好」有说服力。还有一点：振型对比前要先确认阶次没串，串了阶的 MAC 再高也没意义。

| 对象 | 重复性怎么看 | 敏感因素 |
|---|---|---|
| 频率 | 逐次数值与相对波动 | 采样与阶次 |
| 阻尼比 | 同算法下多次比较 | 噪声与滤波 |
| 振型 | 多次之间算 MAC | 测点匹配与照明 |
| 参考点分量 | 与参考传感器对照 | 坐标与归一化 |

<a id="chinese-section-8"></a>

## 再现性：换人、换时段、换装夹

重复性管的是同一条件同一套流程，再现性还要往前走一步：换一个操作者、换一个时段、重新装夹或重新标定之后，结果还能不能对上。严格意义上的再现性测试成本高，但哪怕只做「拆装后重测」这一项，也能暴露很多问题：安装状态、相机位置、散斑状态的变化都会在这里显形。再现性抽查的记录最好单独成表，写清改动了哪一项、结果偏移了多少、偏移是否可接受，方便后来人判断能不能复用。

| 变化项 | 再现性关注 | 常见表现 |
|---|---|---|
| 操作者 | 流程是否可复制 | 装夹与触发差异 |
| 时段 | 温漂与支承变化 | 频率缓慢偏移 |
| 装夹 | 安装状态是否稳定 | 局部刚度变化 |
| 标定 | 尺度是否可重建 | 位移整体缩放 |

<a id="chinese-section-9"></a>

## 波动大时先查什么

波动大先按条件、采集、算法的顺序查。条件上看出激励和装夹是否稳定；采集上看曝光是否足够、图像是否模糊、有无丢帧；算法上看阶次是否稳定、极点是否落在同一支。逐次对照原始图像与时程，比盯着统计结果猜更有效。查完仍波动大，就要考虑被测结构本身是否非线性，或者某阶模态信噪比确实不够。排查时别一次改多项，改一项看一次，才知道是谁的影响。

| 对象 | 先查 | 再查 |
|---|---|---|
| 频率 | 阶次与极点 | 采样与频率分辨率 |
| 阻尼 | 算法与滤波设置 | 信噪比 |
| 振型 | 测点匹配与照明 | 散斑状态 |
| 峰值 | 标定与同步 | 激振稳定性 |

<a id="chinese-section-10"></a>

## 重复性测试的边界

重复性测试的边界在于它只覆盖「同一条件」这一种情形。它不能证明结果接近真值，也不能替代与其他对象的对比；条件锁得太死，得到的重复性会偏乐观；条件放得太松，又不叫重复性。合理的做法是写清楚锁住了哪些条件、放开了哪些条件，让读者知道这个标准差代表什么。如果被测结构本身在试验过程中就发生了变化，例如螺栓松动或裂纹扩展，重复性测试反而能把这种变化测出来。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出条件清单

把激励、环境、采集设置与标定状态写成清单，逐次核对。

### 2. 固定流程

统一装夹、散斑、照明与触发方式，测量之间不改参数。

### 3. 多次采集

按次重新采集与识别，保存原始数据、参数文件与结果编号。

### 4. 算统计量

逐次算频率、阻尼与振型，报告均值、标准差与相对波动。

### 5. 做再现性抽查

拆装或跨时段再测一组，比较两组统计量并记录差异。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在重复性测试里的价值，是把「每一次」的细节留得住：高帧率相机记录振动，亚像素算法给出位移，频率、阻尼与振型按同一套流程输出，原始图像与参数可回溯，多次结果才能逐次编号对比。成立条件有三条：每次激励、装夹与采集设置保持一致；散斑与照明处于同一状态；标定文件在多次之间不更换。

边界也清楚：只测一次、不打算比较波动时，重复性测试没有意义，多做几轮属于多余；需要检验结构本身是否非线性时，重复性测试回答不了，它只覆盖同一条件；条件锁不住，例如现场环境一直在变时，算出来的标准差更多反映环境，而不是测量系统。

<a id="chinese-section-13"></a>

## 常见问答

### 重复几次才算够？

没有硬性次数。至少三次才能看出离散趋势，条件允许时跨时段再做一组。关键是每次都是完整流程，而不是把同一段数据反复切片；次数再多，条件不一致也没有意义。

### 标准差多大算波动小？

没有统一阈值，要看被测对象与阶次。实用做法是看相对波动与逐次序列：多次之间数值接近、序列没有阶梯跳变，就可以认为重复性良好；某一阶明显突出，单独说明那一阶即可。

### 重复性通过就说明结果准吗？

不能这样推。重复性只说明随机误差小，标定误差、坐标映射错误这类系统误差不会在多次测量中暴露。它要和仿真对照、参考传感器对照一起看，才能支撑准确度的结论。

<a id="chinese-section-14"></a>

## 结语

重复性测试是四条路径里最容易执行、也最容易被敷衍的一条。把条件清单列出来、把每次流程走完整、把频率与阻尼与振型分开算统计量，再用拆装或跨时段做一次再现性抽查，得到的不只是一个「波动小」的结论，还有一份可复用的不确定度依据。条件变了就说条件变了，比硬报一个好看的标准差诚实得多。把条件写清楚，把数据留完整，这份重复性记录才能成为下次试验的起点。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析如何进行可靠性验证?](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Repeatability tests and statistics: mean, standard deviation and reproducibility

## Contents

- [Executive answer](#english-section-1)
- [What repeatability measures](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Condition consistency: what must be locked](#english-section-4)
- [Planning repeated measurements](#english-section-5)
- [Mean, standard deviation and scatter](#english-section-6)
- [Reading repeatability of shapes and damping](#english-section-7)
- [Reproducibility: another operator, session or mounting](#english-section-8)
- [What to check when scatter is large](#english-section-9)
- [Boundaries of repeatability testing](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Repeatability testing asks a plain question: with the same structure, speckle, lighting, excitation and environment, do DIC modal results change? Measure several times, record frequency, damping ratio and mode shape each run, then compute mean and standard deviation. Small scatter indicates good repeatability; large scatter means poorly chosen metrics or unlocked conditions before a bad algorithm. This path needs no model or extra sensors and exposes random error best.

<a id="english-section-2"></a>

## What repeatability measures

Repeatability measures stability, not accuracy. It answers whether the next run gives the same number and exposes random error; systematic error stays hidden, since wrong calibration repeats the same mistake. Passing repeatability therefore still needs simulation or sensor comparison.

| Item | Repeatability gives | Cannot give |
|---|---|---|
| Frequency scatter | Spread across runs | Deviation from truth |
| Damping scatter | Identification stability | Whether damping model is right |
| Shape consistency | Whether form repeats | Whether shape is a true mode |
| Random error | Standard deviation | Calibration and systematic error |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Repeatability need | Capability | Output |
|---|---|---|
| Consistent capture | Fixed frame rate and exposure | Same displacement scale per run |
| Run-by-run identification | One frequency and time-domain pipeline | Comparable results |
| Shape comparison | Full-field mode shapes | MAC between runs |
| Traceability | Retained images and parameters | Outlier runs rechecked |
| Reproducibility spot check | Remounting and recalibration | Cross-condition comparison |

<a id="english-section-4"></a>

## Condition consistency: what must be locked

Repeatability fails most often when conditions are assumed unchanged. Keep excitation consistent: hammer position, direction and force, shaker signal type and amplitude; random and step excitation cannot share one group. Keep environment consistent: temperature, supports, clamping, nearby vibration. Keep capture settings consistent: frame rate, exposure, gain and calibration file; change one and the runs stop being the same test. Verify a short checklist before every run.

| Condition | What to lock | If changed |
|---|---|---|
| Excitation | Position, direction, force or signal | Excitation spectrum shifts |
| Environment | Temperature, supports, external vibration | Frequency and damping drift |
| Capture settings | Frame rate, exposure, gain | Displacement scale changes |
| Calibration | File and state | Full-field scale offset |

<a id="english-section-5"></a>

## Planning repeated measurements

Run count should be modest but real. Each run keeps the full sequence: retrigger, recapture, re-identify, rather than slicing one record into several runs. Short gaps expose short-term drift; a later session exposes slow temperature and support changes. Number raw data, parameter files and results per run so statistics can be traced.

| Arrangement | Method | What it shows |
|---|---|---|
| Consecutive runs | Repeated capture in one session | Short-term random error |
| Across sessions | Repeat after an interval | Temperature and drift |
| Remounting | Retest after disassembly | Mounting repeatability |
| Numbered archive | Data and parameters saved per run | Traceable results |

<a id="english-section-6"></a>

## Mean, standard deviation and scatter

The mean gives the centre of repeated results, the standard deviation the spread; read them together. A drifting mean with small deviation signals systematic change; a stable mean with large deviation signals random error. Judge scatter in relative terms, such as standard deviation over mean. Read the run sequence before statistics; a step change marks a mid-series parameter change.

| Metric | Meaning | How to read |
|---|---|---|
| Mean | Centre of repeated results | Whether it drifts across runs |
| Standard deviation | Spread of results | Larger means more random error |
| Relative scatter | Standard deviation over mean | Comparable across orders |
| Run sequence | Order of results | Steps mean changed conditions |

<a id="english-section-7"></a>

## Reading repeatability of shapes and damping

Frequency is easiest to read; damping ratio and mode shape are harder. Damping is sensitive to noise, filtering and algorithm settings, so fix the algorithm before comparing. Shape repeatability is tracked with the modal assurance criterion (MAC) run by run; high correlation of one order across runs shows stable point matching and full-field displacement. Report frequency, damping and shape separately rather than one blanket claim of good repeatability.

| Object | How to read repeatability | Sensitive to |
|---|---|---|
| Frequency | Run values and relative scatter | Sampling and orders |
| Damping ratio | Compare runs under one algorithm | Noise and filtering |
| Mode shape | MAC across runs | Point matching and lighting |
| Reference component | Against reference sensor | Coordinates and normalisation |

<a id="english-section-8"></a>

## Reproducibility: another operator, session or mounting

Repeatability stays within one condition and one procedure; reproducibility goes further, asking whether results still agree with another operator, another session, a fresh mounting or a new calibration. Full reproducibility testing costs time, but even remounting after disassembly reveals much: mounting state, camera position and speckle condition all surface here.

| Change | Reproducibility focus | Typical sign |
|---|---|---|
| Operator | Whether procedure copies | Mounting, trigger differences |
| Session | Temperature and support drift | Slow frequency shift |
| Mounting | Whether installation is stable | Local stiffness change |
| Calibration | Whether scale is rebuilt | Global displacement scaling |

<a id="english-section-9"></a>

## What to check when scatter is large

Check conditions, capture, then algorithms. On conditions, see whether excitation and clamping are stable; on capture, whether exposure suffices and images are sharp without dropped frames; on algorithms, whether orders stay fixed and poles sit on one branch. Compare raw images and histories run by run. If scatter persists, the structure may be nonlinear or a mode may have weak signal.

| Object | Check first | Then |
|---|---|---|
| Frequency | Orders and poles | Sampling and resolution |
| Damping | Algorithm and filtering | Signal-to-noise ratio |
| Mode shape | Point matching and lighting | Speckle condition |
| Peak | Calibration and sync | Excitation stability |

<a id="english-section-10"></a>

## Boundaries of repeatability testing

Repeatability covers only one condition. It cannot prove results close to truth or replace comparison with other references; locking conditions too tightly makes repeatability optimistic, relaxing them stops it being repeatability. State which conditions were locked and which were relaxed so readers know what the standard deviation represents.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Build a condition checklist

List excitation, environment, capture settings and calibration state, and verify before each run.

### 2. Freeze the procedure

Standardise mounting, speckle, lighting and triggering, with no parameter changes between runs.

### 3. Capture repeatedly

Recapture and re-identify per run, archiving raw data, parameter files and result numbers.

### 4. Compute statistics

Report mean, standard deviation and relative scatter for frequency, damping and shapes.

### 5. Spot-check reproducibility

Retest after remounting or in another session, comparing the two sets and recording differences.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In repeatability testing, the XTDIC 3D full-field strain measurement system preserves every run: a high-frame-rate camera records vibration, sub-pixel matching yields displacement, frequency, damping and shapes come from one pipeline, and images and parameters stay traceable. Three conditions apply: excitation, mounting and capture settings stay identical; speckle and lighting stay unchanged; the calibration file is not replaced.

The boundary is clear: when only one test is planned, repeatability testing is pointless and extra runs are redundant; when nonlinearity is the question, repeatability cannot answer it; and when conditions cannot be locked, standard deviation reflects the environment more than the instrument.

<a id="english-section-13"></a>

## Frequently asked questions

### How many runs are enough?

No fixed count. Three runs show a trend, and another session adds value. Each run must be a complete procedure, not one record sliced; more runs with inconsistent conditions mean nothing.

### How small should the standard deviation be?

No universal threshold; it depends on the object and order. Read relative scatter and the run sequence: close values without step changes indicate good repeatability; report an outlying order alone.

### Does passing repeatability mean the result is accurate?

Not necessarily. Repeatability shows small random error; calibration error and coordinate mapping mistakes do not appear across runs. Pair it with simulation and sensor comparison for an accuracy claim.

<a id="english-section-14"></a>

## Conclusion

Repeatability is the easiest of the four paths to run and the easiest to fake. List the conditions, complete each run, report frequency, damping and shape statistics separately, and add a remounting or cross-session spot check. The result is small scatter plus reusable uncertainty evidence. Saying conditions changed beats a flattering standard deviation.

<a id="english-section-15"></a>

## References

[DIC modal analysis reliability validation](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
