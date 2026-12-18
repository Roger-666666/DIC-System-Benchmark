# 单点数据就够的风洞运动参数：稳态工况、天平数据与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 不是所有风洞运动参数都值得上 DIC。单点能答的问题、稳态的工况、天平与编码器已经给出的数据，以及低速小幅姿态的试验，先算清这几笔再谈配置。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问三个问题，再决定要不要上](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [只要单点或单轴角度时](#chinese-section-4)
- [稳态与准静态工况](#chinese-section-5)
- [已有天平或编码器数据时](#chinese-section-6)
- [低速小幅姿态的开口试验](#chinese-section-7)
- [配置过剩长什么样](#chinese-section-8)
- [不急的话，先少配一点](#chinese-section-9)
- [不上要留余量，上了也可能白上](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

风洞运动参数测量并不都需要 DIC。先问三个问题：要的是单点读数还是全场分布，工况是稳态还是瞬态，现有天平、编码器或单点传感器是否已经能回答。只要单点或单轴角度、且变化缓慢，单点传感器与编码器的数据往往更直接；只看稳态气动载荷、或靠天平就能给出载荷时程，DIC 不必要；低速、小幅姿态的开口试验，全场配置容易变成过剩。反过来，出现展向分布、多部件同步、高频振动或瞬时姿态，单点方案才不够用。DIC 的价值在全场、无接触与高动态，前提是这些恰好是试验缺的东西。

<a id="chinese-section-2"></a>

## 先问三个问题，再决定要不要上

要不要上，先用三个问题把范围框住。

第一个问题问输出：结果要的是几个点的数值、一个轴的角，还是机身、机翼、尾翼与旋翼的连续分布？第二个问题问工况：稳态、准稳态，还是高速瞬态、高频振动？第三个问题问现有的：天平给了什么，编码器给了什么，单点传感器给了什么？三问答完，如果缺口只是一个点的读数或一条稳态曲线，DIC 就是多余；如果缺口是同一时刻的多部位姿态与变形，才轮到它。

| 问题 | 指向不上 | 指向要上 |
|---|---|---|
| 输出 | 单点、单轴数值 | 多部位连续分布 |
| 工况 | 稳态、准稳态 | 高速瞬态、高频振动 |
| 现有数据 | 天平、编码器已够 | 缺同步的姿态与变形 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

把需求与配置对应起来，哪些不必上就清楚了。

| 需求 | 够用的方案 | 要不要 DIC |
|---|---|---|
| 单点位移或单轴角度 | 单点位移传感器、编码器 | 不必 |
| 整机气动载荷 | 天平 | 不必 |
| 稳态姿态与变形 | 单点加重复采样 | 多数不必 |
| 多部位同步姿态 | 双目全场成像 | 需要 |
| 高频振动与瞬时姿态 | 高帧率采集与匹配 | 需要 |

判断的关键不是参数高低，而是缺口在哪。天平擅长载荷，编码器擅长转动，单点传感器擅长一个位置的位移；它们的共同盲区是空间分布与同一时刻的多点对应。只有当缺口正落在这个盲区，DIC 才是答案。

<a id="chinese-section-4"></a>

## 只要单点或单轴角度时

只要单点或单轴角度，没必要上全场。

试验如果只关心某个剖面的一处位移，或只关心俯仰、偏航、滚转里的某一个角，单点位移传感器与编码器给出的就是直接的量。全场系统要把标记点、标定、视场与解算都跑一遍，换来的是空间分布，而这份分布在这种需求下用不上；全场精度还得靠标记点与标定撑着，单点方案的误差链反而更短。此时上 DIC 不划算，属于配置过剩。

| 只要 | 直接手段 | 全场配置的问题 |
|---|---|---|
| 一个位置的位移 | 单点位移传感器 | 视场与标定用不上 |
| 单轴角度 | 编码器 | 其余角度与分布多余 |
| 一个剖面的变形 | 少数测点 | 全场数据过细 |

<a id="chinese-section-5"></a>

## 稳态与准静态工况

稳态与准静态工况，时间维度上没有缺口。

工况只有稳态或准稳态、姿态变化缓慢时，难点在基准与读数，不在帧率。单点传感器加重复采样，配合天平与编码器，足以描述稳态姿态与变形；DIC 的高帧率、短曝光与逐帧匹配在这里发挥不出来，成本却要照付。若试验计划里还包含瞬态段，可以把 DIC 留给那一小段，稳态段用单点方案，而不是整段都开全场。

| 工况 | 单点方案 | DIC 的额外能力 |
|---|---|---|
| 稳态 | 够用 | 高帧率用不上 |
| 准稳态 | 够用 | 逐帧匹配富余 |
| 瞬态、高频 | 不够 | 正好用上 |

<a id="chinese-section-6"></a>

## 已有天平或编码器数据时

已有天平或编码器数据时，先看能不能直接用。

天平的强项是整机与部件的载荷、力矩，编码器的强项是转角与转速；如果试验要回答的是载荷、方向与转速，这两类数据比光学图像更直接，也更早拿到。只有在需要把载荷与姿态放到同一时刻对照、或需要机翼展向、尾翼、旋翼的连续分布时，DIC 才补上它们缺的那一块。若已有数据的采样与工况标签已经够细，再叠一套全场系统，只会多一份标定与同步的负担。

| 已有数据 | 能回答 | 缺口 |
|---|---|---|
| 天平载荷时程 | 整机与部件载荷 | 姿态分布、变形分布 |
| 编码器转角 | 转角与转速 | 多部位同步姿态 |
| 单点位移 | 一处位移 | 展向连续变形 |

<a id="chinese-section-7"></a>

## 低速小幅姿态的开口试验

低速、小幅姿态的开口试验，是最容易配置过剩的一类。

低速段模拟起飞、着陆与低空巡航，姿态变化较缓；开口试验段没有封闭壁面，阻塞效应小、边界层干扰弱，模型多做小幅姿态试验。这类工况姿态幅度小、变化慢，单点传感器与编码器按重复采样就能给出可信趋势，环境气流扰动反倒让全场数据的低频起伏更难解释。若确实要上 DIC，也只需按关注部位缩小视场、降低帧率，把配置压到与工况匹配。

| 特征 | 为什么不必上 | 若仍要上 |
|---|---|---|
| 低速段 | 姿态变化缓 | 降低帧率 |
| 开口段 | 阻塞小、干扰弱 | 重复采样、压扰动 |
| 小幅姿态 | 单点可表征 | 缩小视场与标记点 |

<a id="chinese-section-8"></a>

## 配置过剩长什么样

配置过剩有几种典型长相，对号入座比争论更省事。

第一种是帧率过剩：工况稳态、姿态缓慢，却配了按高频振动设计的采集。第二种是视场过剩：只关心一个剖面，却把整机与旋翼都装进画面。第三种是精度过剩：只要知道姿态大致走向，却按亚角级、微米级去布点与标定。第四种是同步过剩：各部位并不同时需要对照，却为同一时刻的多路数据配了整套触发。过剩不是设备不好，而是能力与问题不匹配，代价体现在标定、采集、存储与解算的时间上。

| 过剩类型 | 表现 | 代价 |
|---|---|---|
| 帧率过剩 | 稳态工况配高频采集 | 存储与曝光压力 |
| 视场过剩 | 只关心一处却拍全体 | 单像素精度被摊薄 |
| 精度过剩 | 只需趋势却按极限标定 | 标定与布点成本 |
| 同步过剩 | 不需同时刻也全同步 | 触发与同步复杂度 |

<a id="chinese-section-9"></a>

## 不急的话，先少配一点

如果只是不急，可以先少配一点，而不是直接不上。

折中的办法有几个：只测关注部件，缩小视场，保住亚角级与微米级；只在瞬态段开高帧率，稳态段降速采集；只在需要同步对照的工况用双目全场，其余工况用单点；标记点只布在基准轴线、基准平面与关键截面，不追求满布。这样配下来的系统，能力与问题对得上，也没有把预算花在用不上的维度上。

| 折中 | 做法 | 适合 |
|---|---|---|
| 缩视场 | 只覆盖关注部件 | 单部件变形 |
| 分时开高帧率 | 稳态降速、瞬态提速 | 稳态为主、少量瞬态 |
| 减少标记点 | 只布基准与关键截面 | 少数角度与位移 |

<a id="chinese-section-10"></a>

## 不上要留余量，上了也可能白上

不上 DIC 也有要留的余量，上了也可能白上。

不上全场时，单点方案仍要让测点位置与采样时刻可追溯，事后若发现缺口还有补测依据；天平与编码器的数据要能与姿态、风速标签对齐，否则以后想补也补不上。反过来，上了 DIC 也可能白上：标记点贴不住、反光压不住、视场放不下关注部位、相机在共振里稳不住，这些问题不会因为配置高就消失。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出要回答的问题

把输出、工况、现有数据三条写清，判断缺口是单点读数还是全场分布。

### 2. 盘点现有手段

确认天平、编码器、单点位移传感器能给出什么，采样与工况标签是否够用。

### 3. 做取舍判断

缺口在单点或稳态，先不上全场；缺口在同步多部位、瞬态振动，再按需配置。

### 4. 能折中就折中

缩小视场、分时提高帧率、只布基准与关键截面标记点，让能力对上问题。

### 5. 留好余量与记录

保留测点位置、工况标签与复核记录，未上全场的工况也能追溯与补测。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

方案阶段先问该不该上，再问怎么配：XTDIC 把这看成同一个判断。三维全场应变测量系统能做的是非接触的全场运动与变形测量：高速相机记录标记点，双目重建与灰度相关匹配输出三维位移、转角与变形，角度到亚角级、位移到微米级，适配开口与闭口、低速到高超声速各工况。成立条件有三条：缺口确在同一时刻的多部位姿态或连续变形，标记点与视场能够覆盖，标定与采集节奏与工况匹配。

反过来，不划算的边界也很清楚：只要单点读数、单轴角度或整机载荷，天平、编码器与单点传感器更直接，全场配置属于多余，不划算；稳态且姿态缓变的工况，高帧率与全场是不必要的投入；低速小幅姿态的开口试验，先按折中方案配，配置过剩的代价比省下的数据更实在。

<a id="chinese-section-13"></a>

## 常见问答

### 天平已经有载荷时程，为什么还要测姿态？

载荷与姿态是两个量：天平给的是力与力矩，姿态与变形要靠表面测量。若试验只需要载荷，天平已够；若要把载荷变化与姿态、变形对照，DIC 补的是后者，不是替代前者。

### 低速小幅姿态为什么容易配置过剩？

低速段姿态变化缓，开口段阻塞小、干扰弱，小幅姿态用单点与编码器重复采样就能读出趋势。按高频、全场的思路配，多出来的帧率与视场用不上，还要多付标定与解算的成本。

### 折中配置会不会牺牲精度？

不会，只要折中的是范围而不是精度。缩小视场反而让单像素覆盖更小，对微米级位移有利；只在瞬态段开高帧率，稳态段的数据照样连续；减少标记点要让基准与关键截面仍被覆盖。

<a id="chinese-section-14"></a>

## 结语

不必上 DIC 的情形，归纳起来就是缺口不在全场：只要单点、单轴或总载荷，天平、编码器与单点传感器更直接；稳态与准稳态，高帧率用不上；低速小幅姿态，全场容易过剩。要上的情形也清楚：同一时刻的多部位姿态、展向分布、高频振动与瞬时变化。先把缺口说清，再决定配置，比先买设备再找用途省事。

<a id="chinese-section-15"></a>

## 参考资料

[飞机模型风洞试验运动参数测量：风洞试验 DIC 测量方案](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When one-point data suffices in wind tunnel motion tests: steady runs, balance data and over-configuration

## Contents

- [Executive answer](#english-section-1)
- [Three questions before adopting](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [When one point or one axis is enough](#english-section-4)
- [Steady and quasi-steady runs](#english-section-5)
- [When balance or encoder data already answer](#english-section-6)
- [Low-speed small motion in an open section](#english-section-7)
- [What over-configuration looks like](#english-section-8)
- [A smaller compromise](#english-section-9)
- [Margins to keep, even without DIC](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Not every wind tunnel motion measurement needs DIC. Ask whether the answer is one point or a full field, steady or transient, and whether existing instruments suffice. For one point, one axis or slow change, those are more direct; for steady load alone, DIC is unnecessary; in low-speed small motion, full field is surplus. Where spanwise distribution, synced multi-part attitude or fast vibration appear, point sensing falls short.

<a id="english-section-2"></a>

## Three questions before adopting

Three questions bound the scope. Output: a few numbers, one axis angle, or continuous distributions? Condition: steady or fast transient? Existing data: what do balance, encoder and point sensors give? If the gap is one point or one steady curve, DIC is surplus; if it is several parts' attitude at one instant, DIC is the answer.

| Question | Points away | Points to DIC |
|---|---|---|
| Output | One point, one axis | Multi-part distribution |
| Condition | Steady, quasi-steady | Transient, fast vibration |
| Existing data | Balance, encoder enough | Missing synced attitude |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Set needs against configurations, and what to skip becomes clear.

| Need | Sufficient means | DIC needed? |
|---|---|---|
| One point or one axis | Point sensor, encoder | No |
| Steady attitude | Point sensor, repeat sampling | Mostly no |
| Synced multi-part attitude | Stereo full field | Yes |
| Fast vibration, instant attitude | High-rate capture | Yes |

The test is where the gap sits. A balance handles load, an encoder rotation, a point sensor one place; all share a blind spot: spatial distribution and simultaneous points. DIC answers only when the gap falls there.

<a id="english-section-4"></a>

## When one point or one axis is enough

For one point or one axis, full field is unnecessary: a point sensor or encoder gives the quantity directly. A full-field system runs markers, calibration, view and solving to buy a distribution this need does not use, and accuracy still rests on calibration. DIC here is poor value and surplus.

| Only need | Direct means | Problem with full field |
|---|---|---|
| One displacement | Point sensor | View, calibration unused |
| One axis angle | Encoder | Other angles surplus |
| One section | A few points | Over-detailed data |

<a id="english-section-5"></a>

## Steady and quasi-steady runs

Steady runs have no gap in time. With slow attitude change, difficulty sits in reference and reading, not frame rate. A point sensor with repeated sampling, plus balance and encoder, describes steady attitude; DIC's high rate and frame matching do nothing while cost stays. If a transient segment exists, give DIC that segment only.

| Condition | Point setup | DIC extra ability |
|---|---|---|
| Steady | Sufficient | High rate unused |
| Quasi-steady | Sufficient | Frame matching surplus |
| Transient, fast | Not enough | Put to use |

<a id="english-section-6"></a>

## When balance or encoder data already answer

With balance or encoder data, check first whether they can be used directly. A balance covers loads, an encoder angle and speed; for load and rotation both are more direct than images. DIC fills the gap only when loads must be compared with attitude at one instant or when wing and rotor distributions are needed.

| Existing data | Answers | Gap |
|---|---|---|
| Balance histories | Loads and moments | Attitude, deformation |
| Encoder angle | Angle and speed | Synced multi-part attitude |
| Point displacement | One place | Spanwise field |

<a id="english-section-7"></a>

## Low-speed small motion in an open section

Low-speed small motion in an open section invites over-configuration most. Low speed brings slow attitude change; an open section has small blockage and weak interference. Point sensors with repeated sampling give a trustworthy trend, while ambient disturbance makes full-field low frequencies harder to read. If DIC is still wanted, shrink the view and lower the rate.

| Feature | Why DIC is optional | If still used |
|---|---|---|
| Low speed | Slow change | Lower frame rate |
| Open section | Small blockage | Repeat sampling |
| Small motion | Point sensor enough | Shrink view |

<a id="english-section-8"></a>

## What over-configuration looks like

Over-configuration has familiar shapes. Excess frame rate: steady runs captured as for fast vibration. Excess view: one section of interest, yet the whole model in frame. Excess accuracy: a rough trend needed, yet markers aimed at sub-arc-second, micrometre levels. Excess synchronisation: parts need not be compared at one instant, yet all is triggered together. The equipment is fine; its abilities do not match the question.

| Type | Show | Cost |
|---|---|---|
| Rate surplus | Fast capture for steady | Storage, exposure |
| View surplus | Whole model for one part | Pixel scale diluted |
| Accuracy surplus | Limit calibration for trend | Calibration, markers |

<a id="english-section-9"></a>

## A smaller compromise

If the need is modest, configure less rather than skip it. Cover only the parts of interest for sub-arc-second and micrometre accuracy; raise rate only for transients; use the stereo field only where synced comparison matters; place markers on references and key sections. Abilities then match the question without spending on unused dimensions.

| Compromise | How | Fits |
|---|---|---|
| Small view | Parts of interest only | Single-part deformation |
| Timed rate | Slow steady, fast transient | Mostly steady runs |
| Fewer markers | References and sections | Few angles, displacements |

<a id="english-section-10"></a>

## Margins to keep, even without DIC

Even without DIC, leave margin. Point schemes need traceable locations and timestamps so gaps can be filled later; balance and encoder data must align with labels. DIC can still be wasted: markers that do not hold, glare that cannot be suppressed, a view that cannot hold the part, cameras that shake under resonance.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the questions

State output, condition and existing data, then judge the gap.

### 2. Take stock of existing means

Check what balance, encoder and point sensors give, and whether labels suffice.

### 3. Decide on adoption

Gap in one point or steady state: stay with point sensing; gap in synced parts or fast vibration: configure as needed.

### 4. Compromise where possible

Shrink the view, raise rate only for transients, limit markers to references and key sections.

### 5. Keep margins and records

Keep locations, labels and checks so unused runs stay traceable.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

When not to adopt and when to adopt are two sides of one judgement, XTDIC's role at the planning stage. High-speed cameras record markers, stereo reconstruction and grey-level correlation output displacement, rotation and deformation, angles reach a sub-arc-second level and displacement micrometres. Three conditions apply: the gap is synced multi-part attitude or continuous deformation, markers and view cover it, and calibration matches the run.

Boundaries are plain: for one reading, one axis or total load, a balance, encoder and point sensor are more direct and full field is surplus; for steady runs, high rate and full field are unnecessary; in low-speed small motion, start with the compromise, since over-configuration costs more than it adds.

<a id="english-section-13"></a>

## Frequently asked questions

### The balance already gives load histories, why measure attitude?

Load and attitude differ: a balance gives forces and moments, attitude and deformation need surface measurement. If loads must be compared with attitude, DIC adds the latter.

### Why is low-speed small motion prone to over-configuration?

Low speed brings slow attitude change, and an open section has small blockage and weak interference, so point sensors with repeated sampling read the trend. Rate and view sized for fast work go unused.

### Does compromise cost accuracy?

No, if scope shrinks, not accuracy. A smaller view makes each pixel cover less surface, helping micrometre precision; rate raised only for transients keeps steady data continuous; fewer markers are fine if references stay covered.

<a id="english-section-14"></a>

## Conclusion

Cases without DIC share one trait: the gap is not a full field. One point, one axis or total load suits balance, encoder and point sensors; steady runs do not use high rate; low-speed small motion invites surplus. Cases for DIC are clear: synced multi-part attitude, spanwise distribution, fast vibration and instant change.

<a id="english-section-15"></a>

## References

[Motion parameters of aircraft models in wind tunnel tests](https://www.xtop3d.com/faqdetail/fdsyydcs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
