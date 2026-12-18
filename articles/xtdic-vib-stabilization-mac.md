# 模态指示函数、稳定图与 MAC：三个验证工具各管什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 模态指示函数、稳定图、MAC 经常一起出现在报告里，分工却常被讲混。一个管频域定频，一个管时域筛极点，一个管振型比相关性。本文按各自场合讲清楚，顺带说说物理合理性检查该放在哪一步。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三个工具的分工](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [模态指示函数：频域里定频](#chinese-section-4)
- [稳定图：时域里剔计算极点](#chinese-section-5)
- [MAC：振型相关性怎么定量](#chinese-section-6)
- [物理合理性检查](#chinese-section-7)
- [工具之间的配合顺序](#chinese-section-8)
- [工具用错时的典型误判](#chinese-section-9)
- [三个工具管不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

三个工具解决的是三个不同层面的事。模态指示函数用在频域法里，任务是在频谱上指出候选峰，帮人确定模态频率的位置；稳定图用在时域法，尤其是 ERA 与 SSI，做法是改变模型阶次，看哪些极点的频率与阻尼比稳定重复，把不稳定的计算极点剔掉；MAC 是定量指标，算两条振型向量的相关度，既能在实测与实测之间用，也能和 FEM 参考振型比。工具之外还有一道人工检查：振型是否符合结构动力学原理，节点线位置与对称性对不对。几件事串起来，识别结果才谈得上可靠。判断一次识别是否可靠，先问自己用了哪几个工具、各自看到了什么，比只报一个结果更有意义。

<a id="chinese-section-2"></a>

## 三个工具的分工

把三个工具混着用，是常见错误。模态指示函数回答「峰在哪里」，稳定图回答「极点是不是真的」，MAC 回答「振型像不像」，物理合理性检查回答「这个振型合不合常理」。前两个决定取哪些极点，后两个决定取出来的东西能不能信。顺序上也有讲究：频域工具先给候选，时域工具再确认极点，MAC 与合理性检查放在后面负责验收。

| 工具 | 主要场合 | 回答的问题 | 输出形式 |
|---|---|---|---|
| 模态指示函数 | 频域法 | 模态频率在哪 | 频谱上的候选峰 |
| 稳定图 | ERA、SSI 等时域法 | 哪些极点是物理模态 | 随阶次变化的极点 |
| MAC | 振型比较 | 两条振型是否相关 | 相关性数值 |
| 物理合理性检查 | 识别之后 | 振型是否合常理 | 判断与依据 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 对应能力 | 落到结果上 |
|---|---|---|
| 频域定频 | 位移时程做频谱分析 | 候选峰位置 |
| 时域筛极点 | 多阶模型拟合 | 稳定极点与阻尼比 |
| 振型相关 | 全场振型输出 | 实测对实测或对 FEM 的 MAC |
| 合理性判断 | 节点线与对称性可视 | 振型图与检查记录 |
| 结果留痕 | 原始数据与参数可回溯 | 工具使用过程可复查 |

<a id="chinese-section-4"></a>

## 模态指示函数：频域里定频

模态指示函数是频域法里的路标。对位移时程做频谱或频响分析之后，曲线上会出现多个峰，有的对应真实模态，有的来自噪声或泄漏，指示函数的作用是把这个峰标出来，提示这里值得看。它只负责定位，不负责判定：峰在这里，不等于这一定是某一阶模态，还要看振型是否合理、换一种算法峰还在不在。看谱时，窗函数与分段方式不同，峰的位置与高低都会变；报告里把处理参数写清楚，别人才知道这个峰是怎么来的。

| 用法 | 做什么 | 注意 |
|---|---|---|
| 标候选峰 | 在频谱上定位峰 | 峰不等于模态 |
| 多测点对照 | 全场测点分别看峰 | 局部峰可能是噪声 |
| 换窗或换段复核 | 看峰位是否稳定 | 泄漏会造出假峰 |
| 与稳定图配合 | 用极点结果回核 | 频域定频、时域确认 |

<a id="chinese-section-5"></a>

## 稳定图：时域里剔计算极点

稳定图属于时域法，ERA 与 SSI 用得最多。做法是让模型阶次从低到高逐次求解，把每次得到的极点按频率与阻尼比画在图上：物理模态的极点在阶次提高时会成串重复出现，计算极点则四处跳变。看到重复出现的稳定支，就可以认作物理模态；那些频率或阻尼比忽变的点，属于计算极点，直接剔除。它是提高时域识别可靠性的关键工具，但阶次扫描的起点、终点与稳定判据的宽严，都要在报告里交代清楚。阶次扫描的范围要覆盖目标阶次，又不能高到把噪声也拟合进去；阶次过高时稳定图上会出现大量伪极点，要回到频谱与振型核对。

| 看图要点 | 稳定极点的样子 | 计算极点的样子 |
|---|---|---|
| 频率 | 随阶次基本不动 | 忽上忽下 |
| 阻尼比 | 变化平缓 | 跳变明显 |
| 出现方式 | 多阶次重复出现 | 零散出现 |
| 与频谱对应 | 与候选峰对得上 | 对不上峰 |

<a id="chinese-section-6"></a>

## MAC：振型相关性怎么定量

MAC 把两条振型向量归一化后算相关度，结果高说明形态接近。它的用法有两类：实测振型对实测振型，看不同测次、不同工况之间是否稳定；实测振型对参考模型，例如 FEM 振型，看实测与仿真是否描述同一个形态。要注意 MAC 只看形态，不看频率，也不看尺度，所以它必须和频率、阻尼一起看；另外测点要一一对应，错阶对比算出来的数值没有意义。MAC 的数值最好连同测点数量一起给出：点少的时候，两条并不像的振型也可能算出偏高的相关度，点密时才更有分辨力。

| 用法 | 对比对象 | 能回答 |
|---|---|---|
| 测次之间 | 多次实测振型 | 振型是否稳定 |
| 实测对仿真 | FEM 振型 | 形态是否一致 |
| 换算法对照 | 不同算法识别结果 | 振型是否稳健 |
| 单阶核对 | 同阶振型 | 是否错阶或混阶 |

<a id="chinese-section-7"></a>

## 物理合理性检查

物理合理性检查不用软件给结论，靠人看振型图：节点线位置是否符合约束与几何，振型是否呈现应有的对称或反对称，幅值分布是否与激励位置说得通。有些错误 MAC 看不出来，比如整场振型整体方向反了，或某一小块测点明显离群，图上却一眼可见。做这一步时，把振型图与结构简图并排看，标出约束与激励位置，节点线偏了、对称性破了，一眼就能发现。

<a id="chinese-section-8"></a>

## 工具之间的配合顺序

实际流程里，三个工具是按顺序配合的：先在频域用模态指示函数定出候选频率，再在时域用稳定图确认极点并拿到频率与阻尼比，然后用 MAC 检查振型在测次之间、算法之间、实测与仿真之间是否一致，最后过一遍物理合理性检查。顺序不是死的，频域识别也可以直接用 MAC 做振型核对，但工具使用的记录要留下来。记录不必复杂：哪一步用了哪个工具、参数是什么、结论是保留还是剔除，几行字就够。

| 步骤 | 用什么 | 产出 |
|---|---|---|
| 定候选频率 | 模态指示函数 | 待确认的峰 |
| 确认极点 | 稳定图 | 频率与阻尼比 |
| 核对振型 | MAC | 相关性结论 |
| 过常理检查 | 节点线与对称性 | 合理或存疑 |
| 交叉验证 | 参考传感器 | 频率、阻尼、参考点分量 |

<a id="chinese-section-9"></a>

## 工具用错时的典型误判

工具用错，结论会错得很像对的。常见三种：把指示函数标的每一个峰都当模态；稳定图上阶次不够、稳定支还没形成就下结论；MAC 只报一个高值，不说是同阶还是错阶比出来的。还有一种更隐蔽：仿真振型用了不同的归一化或不同的测点集，MAC 算出来偏低，却被当成实测错误。避免误判有个笨办法：每个认定的模态，都要求它对得上至少两条独立线索，比如频谱有峰且稳定图有支。

| 误判 | 表现 | 纠正 |
|---|---|---|
| 见峰即模态 | 把噪声峰当模态 | 看振型与稳定支 |
| 阶次不够 | 稳定支未形成 | 提高阶次再看 |
| 错阶算 MAC | 数值无意义 | 先对阶再算 |
| 测点集不一致 | MAC 偏低 | 统一测点与归一化 |

<a id="chinese-section-10"></a>

## 三个工具管不到的部分

三个工具也有共同盲区：它们都在处理识别出来的结果，对原始数据的质量问题无能为力。图像模糊、丢帧、照明闪烁、标定偏差，这些会在频谱和极点上留下噪声，工具只能把不稳定的点筛掉，不能把坏数据变好。所以工具再熟，也要保留与参考传感器的对比，并把散斑、标定等不确定性来源单独评估。这也是参考传感器重要的原因：它不经过同一套图像处理与识别流程，是一条独立的对照线。把数据质量、识别工具与人工判断分开记录，复查时才知道问题出在哪一层。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 频域找候选峰

对位移时程做频谱分析，用模态指示函数标出候选频率并记录。

### 2. 时域扫阶次

用 ERA 或 SSI 逐次提高模型阶次，画出稳定图。

### 3. 取稳定极点

认准重复出现的物理极点，记录频率与阻尼比，剔除计算极点。

### 4. 算 MAC

在测次之间、算法之间、实测与仿真之间比对振型，注明阶次对应。

### 5. 做合理性检查

看节点线、对称性与幅值分布，结合参考传感器与不确定度下结论。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这三个工具里的作用，是提供足够密的全场位移与振型：高帧率相机记录振动，亚像素算法给出位移，频域分析支撑指示函数定频，时域数据支撑 ERA 与 SSI 的稳定图，全场振型则让 MAC 有足够多的点可比。成立条件有三条：帧率覆盖目标模态频率上限；激励与图像时间戳精确同步；测点在目标区域分布足够，让振型形态能分辨。

边界也清楚：只做单点频率确认时，指示函数加一只参考传感器就够，全场配置属于多余；数据质量差、信噪比低时，稳定图只会把大量点标成不稳定，工具救不回来；振型测点过稀时，MAC 数值再高也说明不了形态细节。

<a id="chinese-section-13"></a>

## 常见问答

### 稳定图和模态指示函数能互相替代吗？

不能。指示函数在频域里定位候选峰，回答峰在哪里；稳定图在时域里随模型阶次筛极点，回答哪些极点是物理模态。两者看的是不同侧面的证据，配合使用比单独用任一个更稳。

### MAC 高就说明振型对吗？

只说明两条振型形态相关。它不看频率、不看尺度，也不管振型是否合常理。MAC 高但频率明显偏离，或者节点线位置不对，仍然要查；MAC 要和频率、阻尼、物理合理性检查一起看。

### 物理合理性检查到底查什么？

查振型是否符合结构动力学原理：节点线位置是否与约束和几何相符，对称结构是否呈现应有的对称或反对称，幅值分布是否与激励位置说得通。这一步靠人看振型图，能发现指标看不出的整体性错误。

<a id="chinese-section-14"></a>

## 结语

模态指示函数、稳定图、MAC 并不是三选一的工具，而是同一条链路上的三道关卡：频域定出候选，时域确认极点，振型比对相关，最后用物理合理性检查兜底。工具的使用过程要留记录，阶次、判据、对比对象写清楚，别人才知道这个「可靠」是怎么来的。工具给证据，人做判断，两者缺一不可。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析如何进行可靠性验证?](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Modal indicator functions, stabilization diagrams and MAC: what each verification tool does

## Contents

- [Executive answer](#english-section-1)
- [Division of labour among the three tools](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Modal indicator functions: locating frequencies in the frequency domain](#english-section-4)
- [Stabilization diagrams: removing computational poles in the time domain](#english-section-5)
- [MAC: quantifying mode-shape correlation](#english-section-6)
- [Physical plausibility checks](#english-section-7)
- [How the tools work together](#english-section-8)
- [Typical misjudgements from misused tools](#english-section-9)
- [What the three tools cannot cover](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The three tools work at different levels. Modal indicator functions serve frequency-domain methods, marking candidate peaks to locate modal frequencies. Stabilization diagrams serve time-domain methods, especially ERA and SSI: model order is varied, poles with repeating frequency and damping are kept, unstable computational poles removed. MAC correlates two mode-shape vectors, between measurements or against FEM. One manual check remains: whether the shape follows structural dynamics.

<a id="english-section-2"></a>

## Division of labour among the three tools

Mixing the tools up is common. Indicator functions answer where the peak is, stabilization diagrams whether a pole is real, MAC whether shapes resemble each other, plausibility whether the shape makes sense. The first two decide which poles are taken; the last two whether they can be trusted.

| Tool | Main setting | Question answered | Output |
|---|---|---|---|
| Modal indicator function | Frequency-domain methods | Where is the modal frequency | Candidate peaks on a spectrum |
| Stabilization diagram | ERA, SSI and other time-domain methods | Which poles are physical | Poles across model orders |
| MAC | Shape comparison | Whether two shapes correlate | Correlation value |
| Plausibility check | After identification | Whether shape makes sense | Judgement, rationale |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Capability | Output |
|---|---|---|
| Frequency-domain location | Spectral analysis of histories | Candidate peak positions |
| Time-domain pole screening | Multi-order model fitting | Stable poles and damping ratios |
| Shape correlation | Full-field mode shapes | MAC between runs or against FEM |
| Plausibility judgement | Visible node lines and symmetry | Shape plots and check records |
| Traceability | Raw data and parameters retained | Reviewable tool usage |

<a id="english-section-4"></a>

## Modal indicator functions: locating frequencies in the frequency domain

Indicator functions are signposts in the frequency domain. After spectral analysis, the curve shows peaks, some from real modes and some from noise or leakage; the function marks those worth examining. It locates but does not decide: a peak does not prove a mode, which also needs a plausible shape and survival under another algorithm.

| Use | Action | Note |
|---|---|---|
| Mark candidate peaks | Locate peaks on the spectrum | A peak is not a mode |
| Multi-point comparison | Inspect peaks at all points | Local peaks may be noise |
| Recheck windows or segments | See whether peak position holds | Leakage creates false peaks |
| Pair with stabilization diagram | Cross-check against poles | Frequency locates, time domain confirms |

<a id="english-section-5"></a>

## Stabilization diagrams: removing computational poles in the time domain

Stabilization diagrams serve time-domain methods, most often ERA and SSI. Model order is solved from low to high, and poles are plotted by frequency and damping ratio: physical modes recur as a stable string, while computational poles jump around. Stable branches count as physical modes; jumping poles are removed. It is a key tool when order range and criteria are reported.

| Reading | Stable pole | Computational pole |
|---|---|---|
| Frequency | Nearly fixed across orders | Jumps up and down |
| Damping ratio | Changes gently | Jumps clearly |
| Occurrence | Repeats over many orders | Scattered |
| Spectrum match | Aligns with candidate peak | Matches no peak |

<a id="english-section-6"></a>

## MAC: quantifying mode-shape correlation

MAC normalises two mode-shape vectors and correlates them. It compares measured shapes across runs, or measured shapes with a FEM reference. MAC sees form only, not frequency or scale, so read it with frequency and damping; points must correspond, since mismatched orders give meaningless values.

| Use | Compared with | Answers |
|---|---|---|
| Across runs | Repeated measured shapes | Whether shapes are stable |
| Against simulation | FEM shapes | Whether forms agree |
| Across algorithms | Results from different algorithms | Whether shapes are robust |
| Order check | Same-order shapes | Whether orders are mixed |

<a id="english-section-7"></a>

## Physical plausibility checks

Plausibility checks are done by eye on shape plots: node lines against constraints and geometry, expected symmetry, amplitude distribution against excitation location. Some errors escape MAC, such as a whole-field shape reversing direction or a patch of outlying points, yet stand out on the plot. The check costs little and blocks many plausible-looking wrong results.

<a id="english-section-8"></a>

## How the tools work together

In practice the tools cooperate in sequence: indicator functions mark candidate frequencies, stabilization diagrams confirm poles and yield frequency and damping, MAC checks shapes across runs and algorithms, and plausibility closes the loop. The sequence is not rigid, but tool usage should be documented.

| Step | Tool | Output |
|---|---|---|
| Mark candidate frequencies | Modal indicator function | Peaks to confirm |
| Confirm poles | Stabilization diagram | Frequency and damping ratio |
| Check shapes | MAC | Correlation conclusion |
| Plausibility check | Node lines and symmetry | Reasonable or doubtful |
| Cross-validation | Reference sensors | Frequency, damping, reference components |

<a id="english-section-9"></a>

## Typical misjudgements from misused tools

Misused tools produce wrong conclusions that look right. Three cases are common: treating every marked peak as a mode; concluding before stable branches form at sufficient order; reporting one high MAC without saying whether orders matched. A subtler case is a simulation shape with different normalisation or point set, giving low MAC blamed on measurement.

| Misjudgement | Symptom | Correction |
|---|---|---|
| Peak equals mode | Noise peak taken as mode | Check shape and stable branch |
| Insufficient order | Stable branch not formed | Raise order and recheck |
| MAC across mismatched orders | Meaningless value | Match orders first |
| Inconsistent point sets | Low MAC | Unify points and normalisation |

<a id="english-section-10"></a>

## What the three tools cannot cover

The three tools share a blind spot: they process identified results and cannot fix raw data quality. Blurred images, dropped frames, flicker and calibration bias leave noise in spectra and poles; tools can drop unstable points but cannot make bad data good. Keep reference sensor comparison and assess speckle and calibration uncertainty separately.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Find candidate peaks

Run spectral analysis on displacement histories and mark candidate frequencies with a modal indicator function.

### 2. Sweep model orders

Use ERA or SSI at increasing model orders and build the stabilization diagram.

### 3. Take stable poles

Accept recurring physical poles, record frequency and damping, and remove computational poles.

### 4. Compute MAC

Compare shapes across runs, algorithms and simulation, noting matched orders.

### 5. Run plausibility checks

Inspect node lines, symmetry and amplitudes, then conclude with reference sensors and uncertainty.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For these tools, the XTDIC 3D full-field strain measurement system supplies dense displacement and shapes: a high-frame-rate camera records vibration, sub-pixel matching yields displacement, frequency and time-domain data support both tools, and full-field shapes give MAC enough points. Three conditions apply: frame rate covers the upper limit of the target modal frequency; excitation and image timestamps are precisely synchronised; points are dense enough to resolve the shape.

The boundary is clear: for single-point frequency, an indicator function plus one sensor suffices and the full-field setup is redundant; with poor data and low signal-to-noise ratio, stabilization diagrams flag many points unstable and cannot rescue it; with sparse shape points, a high MAC says nothing about shape detail.

<a id="english-section-13"></a>

## Frequently asked questions

### Can stabilization diagrams and indicator functions replace each other?

No. Indicator functions locate candidate peaks in the frequency domain; stabilization diagrams screen poles across model orders in the time domain. They provide evidence from different sides, and using both is steadier.

### Does a high MAC mean the shape is right?

It only means two shapes correlate. It ignores frequency, scale and plausibility. A high MAC with a clear frequency offset or misplaced node lines still needs checking; read it with frequency, damping and plausibility.

### What exactly does a plausibility check examine?

Whether the shape follows structural dynamics: node lines consistent with constraints and geometry, expected symmetry, amplitudes consistent with excitation. Shape plots catch whole-field errors that metrics miss.

<a id="english-section-14"></a>

## Conclusion

Indicator functions, stabilization diagrams and MAC are not alternatives but three gates on one chain: frequency nominates, time confirms poles, shape comparison checks correlation, plausibility closes the loop. Document orders, criteria and comparison objects so readers know where reliability comes from.

<a id="english-section-15"></a>

## References

[DIC modal analysis reliability validation](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
