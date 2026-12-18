# 全场、抗热干扰与动态追踪：三项突破各自的成立条件

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 三项突破常被当成一个整体，其实每一项都有独立的成立条件。本文按上万个测点与 ±0.05% 的口径、3000 ℃ 燃气中的稳定前提、1000 fps 的代价逐项拆开，并写明哪一项最先成为瓶颈。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三项突破分别回答什么问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [突破一：测点规模与精度口径](#chinese-section-4)
- [突破二：3000 ℃ 燃气中的稳定前提](#chinese-section-5)
- [突破三：1000 fps 的代价](#chinese-section-6)
- [三项突破的串联关系](#chinese-section-7)
- [散斑与光学链路如何支撑突破](#chinese-section-8)
- [温度补偿与不确定度](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

三项突破的成立条件并不相同，混成一个整体来看，评审时容易漏掉短板。全场应变测量靠散斑在目标温度下仍可匹配、视场覆盖到关心的区域，口径是上万个测量点、精度 ±0.05%；抗极端热干扰靠耐高温光学系统与热漂移补偿算法两头同时到位，才能在 3000 ℃ 燃气中稳定工作；动态过程追踪靠帧率、照明与存储三样同时撑得住，1000 fps 才有意义。三项是串联关系，最先撑不住的那一项决定了整套方案的实际水平。所以方案讨论里最该问的不是「能不能测」，而是「哪一项最先撑不住、撑多久」。

<a id="chinese-section-2"></a>

## 三项突破分别回答什么问题

把三项突破拆开看，回答的是三个不同层次的问题：有没有数据、数据可不可信、能不能看到过程。

| 突破 | 回答的问题 | 不成立时 |
|---|---|---|
| 全场应变测量 | 有没有数据 | 只剩零散点值 |
| 抗极端热干扰 | 数据可不可信 | 云图随时间漂移 |
| 动态过程追踪 | 能不能看到过程 | 只剩最终状态 |

三问对应三种失败形态。全场不成立时不是精度差一点，而是根本没有分布可读；抗干扰不成立时数据看起来有，但漂移会把热变形与测量误差混在一起；动态追踪不成立时结论只能停在终态，裂纹从哪儿起、怎么扩的都不在数据里。三种失败里，后两种更容易被忽略——数据照样出得来，只是可信度与时间分辨率打了折，而这种折扣在报告里往往看不出来。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 全场分布 | 全场应变测量 | 上万个测量点，±0.05% |
| 燃气中稳定 | 耐高温光学系统加热漂移补偿 | 3000 ℃ 燃气中稳定工作 |
| 瞬态过程 | 高速采集 | 1000 fps 追踪裂纹萌生 |
| 散斑存活 | YSZ 涂层、纳米复合散斑 | 衰减＜5%，循环＞200 次 |
| 压噪声与热流 | 双窄带滤光、蓝宝石防护窗 | 808 nm±5 nm、1064 nm±10 nm，厚度 8 mm，160 kW/m² |
| 修正表观应变 | 实时温度场映射 | 不确定度＜50 με（@1500 ℃） |

这张表也是判断「哪一项最先撑不住」的工具。逐行对着当前工况过一遍，先出问题的通常不是标称值最大的那一行，而是工况最苛刻、却最早被当成默认项的那一行。表里的配置不是打包出售的，某一行的前提在当前工况下不成立，这一行就既提供不了结果，也不用提前采购。

<a id="chinese-section-4"></a>

## 突破一：测点规模与精度口径

| 口径 | 数值 | 成立条件 |
|---|---|---|
| 测点规模 | 上万个测量点 | 视场与子区设置决定 |
| 精度 | ±0.05% | 全场口径，依赖散斑可匹配 |
| 覆盖 | 表面微应变分布 | 视场覆盖到关心区域 |

上万个测量点与 ±0.05% 这组口径，成立条件有两个：散斑在目标温度下仍能匹配，视场覆盖到关心的区域。测点数量不是固定属性，它跟着视场和子区设置变；精度也不是型号标签，图案一旦剥落或对比度下降，档位就要重新评估。反过来看，如果试验只关心某个位置的应变值，全场测量的价值就不大。全场的意义在于位置事先未知——热冲击下裂纹从哪里起没人能提前指定，有了分布才谈得上回头加密采样。

<a id="chinese-section-5"></a>

## 突破二：3000 ℃ 燃气中的稳定前提

| 前提 | 具体要求 | 掉链子的表现 |
|---|---|---|
| 光学系统耐温 | 在该热环境保持成像 | 图像模糊或中断 |
| 热漂移补偿 | 有足够参考信息 | 云图随时间系统性偏移 |
| 标定状态 | 参数不漂 | 位移基线不归零 |

在 3000 ℃ 燃气中稳定工作，前提分两层。硬件层是耐高温光学系统要在这个热环境里保持成像能力；算法层是热漂移补偿要有足够的参考信息去识别畸变。燃气同时是热源和介质干扰源，比单纯的高温空气更难。现场核查的抓手是相关性系数：连续采集中它持续下滑，说明链路在漂，补偿还没跟上。这条不成立时数据照样能出，只是位移基线不归零，云图上出现随时间变大的系统性偏移。

<a id="chinese-section-6"></a>

## 突破三：1000 fps 的代价

| 环节 | 能力 | 代价 |
|---|---|---|
| 采集帧率 | 1000 fps | 数据量成倍上升 |
| 照明 | 高速下仍够亮 | 曝光时间被压短 |
| 存储与解算 | 序列变长 | 算力与存储成本 |

1000 fps 的意义在于抓住裂纹萌生那段时间窗，采样跟不上就只剩结果没有过程。代价在别处：曝光时间被压短，照明要求抬高，图像序列成倍变长，解算与存储都要跟着扩容。所以帧率不是越高越好，要看被测过程的时间尺度——过程本身持续足够长时，高帧率只是把成本抬上去。定帧率之前先估一下被测事件的持续时间，再反推需要的采样密度，比直接照搬参数表稳妥。

<a id="chinese-section-7"></a>

## 三项突破的串联关系

| 顺序 | 突破 | 前一项不成立时 |
|---|---|---|
| 第一环 | 全场应变测量 | 无数据可谈 |
| 第二环 | 抗极端热干扰 | 数据不可信 |
| 第三环 | 动态过程追踪 | 看不到过程 |

串联意味着不能跳级。第二环做得再好，第一环的散斑匹配不上，也就没有输入；第三环帧率再高，第二环的漂移没压住，抓到的过程同样带误差。评审时按顺序问，比并列比较参数表更容易找到真正的短板。串联还有一层好处：既然前一环是后一环的输入，前一环的余量就决定了后一环的天花板，所以资源应该先补在最靠前的那一环上。

<a id="chinese-section-8"></a>

## 散斑与光学链路如何支撑突破

| 支撑环节 | 做法 | 对应哪一项突破 |
|---|---|---|
| 散斑材料 | 等离子喷涂 YSZ 涂层 | 全场测量 |
| 散斑耐循环 | 纳米级 Al₂O₃-MoSi₂ 复合散斑 | 动态追踪 |
| 光学链路 | 双窄带滤光 808 nm±5 nm、1064 nm±10 nm | 抗热干扰 |
| 防护窗 | 蓝宝石，厚度 8 mm，隔绝 160 kW/m² | 抗热干扰 |
| 温度补偿 | 实时温度场映射 | 三项都受影响 |

三项突破各有各的支撑件。YSZ 涂层在 3000 ℃ 氧化环境中反射率衰减＜5%，支撑的是全场测量的图案可用；纳米级 Al₂O₃-MoSi₂ 复合散斑耐热冲击循环＞200 次，支撑的是反复热冲击下的动态追踪；双窄带滤光与蓝宝石防护窗支撑的是抗热干扰。温度补偿则横跨三项——表观应变不修正，哪一项的读数都要打折。支撑件之间不互相替代：滤光压不住散斑剥落，散斑耐不耐循环也不取决于防护窗有多厚。

<a id="chinese-section-9"></a>

## 温度补偿与不确定度

实时温度场映射的作用是补偿热膨胀引起的表观应变误差。热膨胀是真实位移，但不属于要测的载荷应变，不修正就会被读进去。在 1500 ℃ 条件下，应变测量不确定度＜50 με。这个数字带温度条件：往 3000 ℃ 走，光学链路、散斑与补偿算法的余量都会变窄，档位要重新评估，不能直接外推。温度补偿之所以放在三项之外单独讲，是因为它同时影响三项的读数——它不是第四项突破，而是三项共用的修正环节。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

| 读得出 | 读不出 |
|---|---|
| 表面散斑承载的位移与应变 | 材料内部缺陷与孔洞演化 |
| 应变集中带的位置 | 内部应力状态 |
| 裂纹萌生的时刻与位置 | 温度场本身，需实时温度场映射 |

三项突破一起成立时，得到的是表面散斑承载的位移与应变。内部缺陷、孔洞演化不在读数范围内；温度场要靠实时温度场映射单独获取，DIC 给的是变形不是温度。±0.05% 与＜50 με 这些数字都是条件成立时的结果，不是固定属性。三项里任何一项的前提松动，读数不会立刻变成零，而是慢慢失去可比性——所以边界要在试验前写清楚，而不是等数据出来再解释。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 逐项列出要回答的问题

先把测量问题拆成有没有数据、数据可不可信、能不能看到过程三层。

### 2. 验证散斑可匹配性

用实际试样在目标温度下核查附着力与对比度，确认全场测量有输入。

### 3. 验证光学系统与补偿

在目标工况下连续采集，看相关性系数是否随时间下滑。

### 4. 安排帧率与存储

按过程的时间尺度定帧率，核算曝光、照明与存储容量。

### 5. 解算并做温度补偿

解算全场结果，用实时温度场映射修正表观应变，标出不可解读的部分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这三项突破上的定位，是把每一项的前提分别做到位，而不是给出一个笼统的「超高温可用」。成立条件可以逐项核对：散斑在目标温度下可匹配、视场覆盖到位，全场测量才成立；耐高温光学系统与热漂移补偿同时到位，抗干扰才成立；帧率、照明与存储三者匹配，动态追踪才成立。三项之外还要加一条——实时温度场映射与标定在现场稳定，表观应变才修得干净。

边界落在「读不读得到」上：温度远低于 3000 ℃ 时整套配置过剩，只看单点应变时全场测量不必要，过程变化缓慢时 1000 fps 不划算。把这三项能力逐条对到当前试验的问题上，对不上的就是可以省下的开销。反过来，只要有一项确实要用而前提又没验证过，那就先补验证，而不是先补配置。

<a id="chinese-section-13"></a>

## 常见问答

### 上万个测量点是怎么算出来的？

测点数量由视场和子区设置决定，换一个视场就不是同一个数。它描述的是全场覆盖的密度，不是设备固有的参数。真正要核对的是散斑在目标温度下还能不能匹配。

### 3000 ℃ 燃气里「稳定工作」指什么？

指光学系统在这个热环境里保持成像，同时热漂移补偿有足够参考信息去识别畸变。两者缺一，图像会模糊或云图随时间系统性偏移。

### 1000 fps 是不是越高越好？

不是。帧率要对着被测过程的时间尺度选。过程本身持续足够长时，高帧率只是把曝光、照明、存储与解算成本一起抬上去。

<a id="chinese-section-14"></a>

## 结语

三项突破各有各的成立条件：全场测量要散斑可匹配、视场够；抗热干扰要光学系统与补偿算法同时到位；动态追踪要帧率、照明与存储三者匹配。串联关系决定了最先撑不住的那一项就是整套方案的天花板。把每一项的前提逐条核对，比记住三个数字更有用——数字会随工况变，前提不会。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术攻克3000°C超高温应变测量难题](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Full-field, thermal interference resistance and dynamic tracking: what each breakthrough needs to hold

## Contents

- [Executive answer](#english-section-1)
- [What each breakthrough answers](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Breakthrough one: point count and accuracy](#english-section-4)
- [Breakthrough two: stability in 3000 degrees Celsius gas](#english-section-5)
- [Breakthrough three: the cost of 1000 fps](#english-section-6)
- [How the three connect](#english-section-7)
- [How speckle and optics support them](#english-section-8)
- [Temperature compensation and uncertainty](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The three breakthroughs rest on different premises, and treating them as one block hides the weak link. Full-field strain needs speckle that still matches at the target temperature and a view covering the region of interest, quoted as tens of thousands of measurement points at ±0.05%. Interference resistance needs heat-resistant optics and drift compensation together to stay stable in 3000 degrees Celsius gas. Dynamic tracking needs frame rate, lighting and storage to hold together.

<a id="english-section-2"></a>

## What each breakthrough answers

Taken apart, the three breakthroughs answer three questions: does data exist, is it trustworthy, is the process visible.

| Breakthrough | Question it answers | When it fails |
|---|---|---|
| Full-field strain | Does data exist | Only scattered point values |
| Thermal interference resistance | Is it trustworthy | Maps drift over time |
| Dynamic tracking | Is the process visible | Only the final state remains |

Each question maps onto a distinct failure. Without full-field there is no distribution at all, not lower accuracy. Without interference resistance, data exists but drift mixes thermal deformation with error. Without tracking, conclusions stop at the final state.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Full-field distribution | Full-field strain | Tens of thousands of points, ±0.05% |
| Stable in gas | Optics, drift compensation | Stable in 3000 degrees Celsius gas |
| Transient process | High-speed capture | 1000 fps on crack initiation |
| Speckle survives | YSZ coating, nanocomposite | Decay below 5%, over 200 cycles |
| Suppress noise and flux | Filtering, sapphire window | 808 nm±5 nm, 1064 nm±10 nm, 8 mm, 160 kW/m² |
| Correct apparent strain | Real-time temperature field mapping | Below 50 microstrain at 1500 degrees Celsius |

This table also finds which link breaks first: usually not the row with the largest figure, but the harshest row taken as a default.

<a id="english-section-4"></a>

## Breakthrough one: point count and accuracy

| Item | Value | Condition |
|---|---|---|
| Point count | Tens of thousands of measurement points | Set by view and subsets |
| Accuracy | ±0.05% | Full-field figure, needs matchable speckle |
| Coverage | Surface microstrain distribution | View covers the region |

Tens of thousands of measurement points at ±0.05% rests on two conditions: the speckle still matches at the target temperature, and the view covers the region of interest. Point count follows view and subset settings, and accuracy is not a model label. Once the pattern flakes, the tier must be reassessed.

<a id="english-section-5"></a>

## Breakthrough two: stability in 3000 degrees Celsius gas

| Premise | Requirement | How it fails |
|---|---|---|
| Optics resist heat | Imaging holds in that environment | Image blurs or stops |
| Drift compensation | Enough reference information | Maps shift systematically |
| Calibration state | Parameters do not drift | Baseline not zero |

Staying stable in 3000 degrees Celsius gas has two layers: optics that keep imaging in that environment, and compensation with enough reference to identify distortion. Gas is both heat source and interfering medium, harder than hot air. The field check is the correlation coefficient: a steady decline means the chain is drifting.

<a id="english-section-6"></a>

## Breakthrough three: the cost of 1000 fps

| Link | Capability | Cost |
|---|---|---|
| Frame rate | 1000 fps | Data volume rises sharply |
| Lighting | Brightness at high speed | Exposure time shortened |
| Storage and solving | Longer sequences | Computing and storage cost |

The point of 1000 fps is to catch the window in which a crack initiates; if sampling cannot keep up, only the outcome remains. The cost sits elsewhere: shorter exposure, higher lighting demand, longer sequences. Frame rate is not a case of higher being better; it follows the time scale of the process.

<a id="english-section-7"></a>

## How the three connect

| Order | Breakthrough | If the previous one fails |
|---|---|---|
| First | Full-field strain | No data to discuss |
| Second | Thermal interference resistance | Data not trustworthy |
| Third | Dynamic tracking | Process invisible |

A series means no stage can be skipped. If the speckle does not match there is no input, and an uncompensated drift carries into whatever the frame rate captures. Asking in order finds the weak link faster than comparing figures.

<a id="english-section-8"></a>

## How speckle and optics support them

| Support | Approach | Which breakthrough it serves |
|---|---|---|
| Speckle material | Plasma-sprayed YSZ coating | Full-field |
| Cycling endurance | Nanoscale Al2O3-MoSi2 composite | Dynamic tracking |
| Optical chain | 808 nm±5 nm and 1064 nm±10 nm | Interference resistance |
| Protection window | Sapphire, 8 mm, isolates 160 kW/m² | Interference resistance |
| Temperature compensation | Real-time temperature field mapping | All three |

Each breakthrough has its own support. The YSZ coating keeps reflectance decay below 5% in an oxidising environment at 3000 degrees Celsius. The Al2O3-MoSi2 composite withstands over 200 thermal shock cycles. Filtering and the window support interference resistance, while temperature compensation cuts across all three.

<a id="english-section-9"></a>

## Temperature compensation and uncertainty

Real-time temperature field mapping compensates apparent strain from thermal expansion. Expansion is real displacement, but not the load strain being measured, and uncorrected it gets read in. At 1500 degrees Celsius the uncertainty is below 50 microstrain; towards 3000 degrees Celsius the margins narrow, so the tier must be reassessed.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

| Can be read | Cannot be read |
|---|---|
| Displacement and strain on surface speckle | Internal defects and pore evolution |
| Location of strain concentration | Internal stress state |
| When and where a crack initiates | Temperature itself, needs temperature field mapping |

With all three holding, the result is the displacement and strain carried by surface speckle. Internal defects fall outside, and temperature must come from real-time temperature field mapping, because DIC gives deformation, not temperature. Figures such as ±0.05% are outcomes of conditions, not fixed attributes.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the questions one by one

Split the problem into three layers: does data exist, is it trustworthy, is the process visible.

### 2. Verify speckle matchability

Use the real specimen at the target temperature to check adhesion and contrast.

### 3. Verify optics and compensation

Capture continuously under the target condition and watch the correlation coefficient.

### 4. Plan frame rate and storage

Set the frame rate from the time scale of the process, then check exposure, lighting and storage.

### 5. Solve and apply temperature compensation

Solve the result, correct apparent strain with real-time temperature field mapping, and mark what cannot be read.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On these three breakthroughs, the XTDIC 3D full-field strain measurement system is positioned to make each premise hold in turn, not to claim vague usability at high temperature. The conditions can be checked one by one: matchable speckle and sufficient view for full-field; optics plus drift compensation for interference resistance; frame rate, lighting and storage matched for tracking. Real-time temperature field mapping and stable calibration apply across all three.

The boundary sits on what is actually read. Far below 3000 degrees Celsius the configuration is excessive; when only point strain matters, full-field is unnecessary; when the process is slow, 1000 fps is not worth it. Whatever does not match a question in the current test is cost that can be saved.

<a id="english-section-13"></a>

## Frequently asked questions

### How is the count of tens of thousands of measurement points arrived at?

Point count follows view and subset settings, so another view gives another number. What matters is whether the speckle still matches at the target temperature.

### What does stable work in 3000 degrees Celsius gas mean?

It means optics keep imaging in that environment while compensation has enough reference to identify distortion. Lose either, and images blur or maps shift over time.

### Is a higher frame rate always better than 1000 fps?

No. Frame rate is chosen against the time scale of the process. When the process lasts long enough, a high frame rate only raises exposure, lighting, storage and solving costs.

<a id="english-section-14"></a>

## Conclusion

Each breakthrough has its own premise: matchable speckle and sufficient view for full-field, optics plus compensation for interference resistance, matched frame rate, lighting and storage for tracking. Because the three are in series, the first link to give way sets the ceiling. Checking each premise beats remembering three figures.

<a id="english-section-15"></a>

## References

[DIC conquers strain measurement at 3000 degrees Celsius](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
