# YSZ 涂层与纳米复合散斑：反射率衰减与热冲击循环

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 超高温散斑的成败点不在图案好不好看，而在两条指标能不能同时守住：反射率衰减与热冲击循环耐受。本文按等离子喷涂工艺、＜5% 衰减与＞200 次循环各自的成立条件拆开讲，并写明边界。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [超高温散斑为什么是成败点](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [等离子喷涂 YSZ 涂层](#chinese-section-4)
- [反射率衰减＜5% 的成立条件](#chinese-section-5)
- [纳米级 Al₂O₃-MoSi₂ 复合散斑](#chinese-section-6)
- [热冲击循环＞200 次的成立条件](#chinese-section-7)
- [两条路线怎么选](#chinese-section-8)
- [散斑失效的表现与核查](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

超高温散斑要守住的是两条互相独立的指标：一条是反射率衰减，等离子喷涂氧化钇稳定氧化锆（YSZ）涂层在 3000 ℃ 氧化环境中散斑反射率衰减＜5%；另一条是热冲击循环耐受，纳米级 Al₂O₃-MoSi₂ 复合散斑耐热冲击循环＞200 次。两条指标对应的工况形态不同——长时间保温看衰减，反复急冷急热看循环。散斑一旦剥落或对比度下降，位移场就算不出来，所以它是整条测量链路里最先该验证的一环。后面每一环——滤光、防护窗、补偿算法——都建立在图案还可用这个前提上，前提没了，后面都是空谈。

<a id="chinese-section-2"></a>

## 超高温散斑为什么是成败点

散斑是全场测量的载体，温度一高，它往往先于光学系统出问题。

| 失效模式 | 在图像上的样子 | 后果 |
|---|---|---|
| 剥落 | 图案局部缺失 | 应变云图出现空洞 |
| 对比度下降 | 灰度差变小 | 相关性系数下滑 |
| 龟裂 | 细密裂纹贯穿图案 | 局部匹配失败 |
| 变色 | 图案与基体灰度趋同 | 匹配信噪比下降 |

常规涂料在超高温下会氧化、剥落、变色甚至汽化，图案直接消失。这类失效在图像上未必显眼——整体还在，只是局部相关性掉下来，所以要逐帧核查，不能只看第一帧。散斑在超高温下同时要扛氧化、热循环和热膨胀失配三件事，任何一件扛不住，位移场都算不出来。这也是为什么散斑验证要用实际试样：试样材质、形状与表面状态都会改变图案的附着条件，换个试样结果就可能不同。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 图案在氧化环境中保持 | 等离子喷涂 YSZ 涂层 | 3000 ℃ 反射率衰减＜5% |
| 图案扛得住反复热冲击 | 纳米级 Al₂O₃-MoSi₂ 复合散斑 | 热冲击循环＞200 次 |
| 全场分布 | 全场应变测量 | 上万个测量点，±0.05% |
| 压住热辐射噪声 | 双窄带滤光 | 808 nm±5 nm、1064 nm±10 nm |
| 光学链路存活 | 蓝宝石防护窗 | 厚度 8 mm，隔绝 160 kW/m² |
| 修正表观应变 | 实时温度场映射 | 不确定度＜50 με（@1500 ℃） |

这张表的前两行是散斑本身，后四行是它的配套。配套再齐，图案没了也白搭——所以验证顺序是先散斑、后光路。反过来，配套不齐时图案就算完好，读数也会被热辐射噪声和表观应变污染，两头都得顾。

<a id="chinese-section-4"></a>

## 等离子喷涂 YSZ 涂层

| 环节 | 做法 | 关键点 |
|---|---|---|
| 材料 | 氧化钇稳定氧化锆（YSZ） | 陶瓷基，耐氧化 |
| 工艺 | 等离子喷涂 | 涂层与基体结合质量 |
| 图案 | 喷涂形成散斑 | 颗粒尺寸与分布 |
| 环境 | 3000 ℃ 氧化环境 | 衰减＜5% 的前提 |

等离子喷涂是把 YSZ 涂层做在试样表面形成散斑的工艺路线。陶瓷基材料本身耐氧化，这是它能进 3000 ℃ 氧化环境的前提；但喷涂出来的涂层能不能长期贴住，取决于工艺参数——结合强度、孔隙率、厚度都会影响附着力。工艺参数不对，材料再好也会在升降温时整片剥落。喷涂工艺还有一个附带的好处：图案直接长在涂层上，不依赖额外涂料，图案与基体的热膨胀失配相对可控。

<a id="chinese-section-5"></a>

## 反射率衰减＜5% 的成立条件

| 条件 | 说明 | 变了会怎样 |
|---|---|---|
| 温度 | 3000 ℃ | 温度更高，衰减加快 |
| 环境 | 氧化环境 | 气氛不同，衰减不同 |
| 保温时长 | 时间越长衰减越累积 | 长时保温要重新评估 |
| 喷涂工艺 | 决定初始反射率与附着 | 工艺变了，初始值就变 |

＜5% 这个数字是「在 3000 ℃ 氧化环境中」的衰减量，它不是材料的固定属性。换成还原气氛、换成更长的保温时长、换一套喷涂参数，衰减都会变。所以引用这个指标时要连工况一起写：温度、气氛、时长、工艺，四项缺一项，数字就不能直接搬。衰减本身不致命，致命的是衰减带来的对比度下降——反射率掉了，图案与基体的灰度差变小，匹配的信噪比跟着掉。

<a id="chinese-section-6"></a>

## 纳米级 Al₂O₃-MoSi₂ 复合散斑

| 关注点 | 复合散斑的特点 | 对应的工况 |
|---|---|---|
| 尺度 | 纳米级 | 图案更细，匹配更稳 |
| 组成 | Al₂O₃ 与 MoSi₂ 复合 | 兼顾耐温与抗热震 |
| 耐受 | 热冲击循环＞200 次 | 反复急冷急热 |
| 边界 | 循环次数与升降温速率相关 | 速率越猛，次数越少 |

纳米级 Al₂O₃-MoSi₂ 复合散斑解决的是另一类问题：反复热冲击。它不是 YSZ 涂层的升级版，而是面向不同工况的另一条路线。复合的意义在于单一组分很难同时兼顾耐温与抗热震，复合之后两头都能占住一些。纳米级尺度带来的另一个好处是图案更细，在相同视场下能给出更稳的匹配。

<a id="chinese-section-7"></a>

## 热冲击循环＞200 次的成立条件

| 条件 | 说明 | 边界 |
|---|---|---|
| 升降温速率 | 速率越猛，热震越强 | 速率提高，次数下降 |
| 温差 | 循环上下限之间的跨度 | 温差加大，寿命缩短 |
| 保温段 | 每循环的停留时间 | 停留越久，累计损伤越多 |
| 次数口径 | ＞200 次 | 超过后仍需逐次核查 |

＞200 次同样是条件性的。热冲击循环的损伤由升降温速率、温差和每循环停留时间共同决定，三者越苛刻，能扛的循环数越少。＞200 次是一个下限口径，不是寿命承诺——过了这个次数图案未必立刻失效，但必须逐次核查附着力与对比度，不能想当然继续用。循环试验最容易被忽略的是升降温速率：同样标称温差，急速升降温和缓慢升降温对图案的损伤完全不是一回事。

<a id="chinese-section-8"></a>

## 两条路线怎么选

| 工况形态 | 该看哪条指标 | 选哪条路线 |
|---|---|---|
| 长时间保温 | 反射率衰减 | 等离子喷涂 YSZ 涂层 |
| 反复急冷急热 | 热冲击循环 | 纳米级 Al₂O₃-MoSi₂ 复合散斑 |
| 两者都有 | 两条都要验证 | 先按更苛刻的一侧验证 |
| 只做单次短时 | 两者余量都大 | 不必按上限配置 |

选路线的第一步是判断工况形态。长时间保温的试验，衰减是主控项；反复急冷急热的试验，循环是主控项。两者都有的工况，要按更苛刻的一侧验证。反过来，如果试验只是单次短时加热，两条路线都有余量，就不必按上限去配置。判断工况形态时最容易出错的是把「温度高」等同于「工况苛刻」——保温时长和循环次数往往比温度值本身更能决定图案能不能撑住。

<a id="chinese-section-9"></a>

## 散斑失效的表现与核查

| 核查项 | 正常 | 异常时处理 |
|---|---|---|
| 相关性系数 | 保持稳定 | 下滑则重新评估图案 |
| 应变云图 | 连续无空洞 | 空洞处标记为不可解读 |
| 逐帧对比度 | 随时间变化平缓 | 突变则检查剥落 |
| 边界区域 | 与中心一致 | 边缘先失效要单独核查 |

散斑失效在数据上通常表现为相关性系数下滑和应变云图出现空洞。这类现象要逐帧核查，因为失效往往是局部先发生——边缘、缺口、应力集中区这些位置温度或应变更苛刻，图案会先掉。核查时把这些区域单独拎出来看，比只看全场平均更早发现问题。全场平均会把局部失效摊平，等到平均值明显下滑时，图案往往已经坏了一大块。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

散斑解决的是「图案能不能用」，不解决「内部状态能不能读」。DIC 给出的是表面散斑承载的位移与应变，内部缺陷、孔洞演化、界面状态都不在读数范围内。温度场要靠实时温度场映射单独获取，不修正热膨胀引起的表观应变，读数就会带上系统偏差。＜5% 与＞200 次这两个数字都带工况条件，换工况就要重新验证，不能当作材料常数使用。还有一层边界：图案完好也不代表测量可信，光学链路与补偿算法掉链子时，云图照样会漂。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判断工况形态

先分清是长时间保温还是反复急冷急热，这决定后面验证哪一条指标。

### 2. 用实际试样做图案验证

在目标温度与气氛下验证附着力、对比度与衰减，并记录初始状态作为后续核查的基准。

### 3. 核算循环条件

明确升降温速率、温差与每循环停留时间，据此评估循环耐受。

### 4. 逐帧核查图案

采集中持续看相关性系数与云图空洞，边缘与应力集中区单独核查。

### 5. 解算并做温度补偿

解算全场结果，用实时温度场映射修正表观应变，并把图案失效的区域标为不可解读。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在散斑这一环的定位，是提供与超高温工况匹配的图案制备方案，而不是承诺任意温度下图案都不变。成立条件可以按两条指标分别核对：YSZ 涂层在 3000 ℃ 氧化环境中反射率衰减＜5%，前提是温度、气氛、保温时长与喷涂工艺都落在验证过的范围内；纳米级 Al₂O₃-MoSi₂ 复合散斑耐热冲击循环＞200 次，前提是升降温速率与温差没有超过验证时的条件。图案之外，光学链路与实时温度场映射要同时成立，读数才完整。

边界在于工况形态：长时间保温看衰减，反复急冷急热看循环，两者不是同一个问题，用一条路线去覆盖两种工况就会配置过剩。只做单次短时加热时，两条指标都有余量，按上限配齐并不划算；反过来，图案没验证过就上全套光路，属于把资源投在了后一环上。一句话——先补图案验证，再补光路，顺序反了成本更高。

<a id="chinese-section-13"></a>

## 常见问答

### YSZ 涂层和普通陶瓷涂料差在哪？

差别在工艺与附着。等离子喷涂出来的 YSZ 涂层与基体结合更牢，才能在 3000 ℃ 氧化环境中把反射率衰减压在＜5%。普通涂料在这个温度下容易氧化、剥落甚至汽化。

### ＜5% 的衰减是永久的吗？

不是。它是 3000 ℃ 氧化环境下的衰减量，随保温时长累积。气氛变了、时长变了、工艺变了，数字都要重新验证。

### ＞200 次循环够用吗？

够不够看循环条件。升降温速率越猛、温差越大、停留越久，能扛的次数越少。＞200 次是下限口径，过了之后仍要逐次核查图案。

<a id="chinese-section-14"></a>

## 结语

超高温散斑要守住的是两条互相独立的指标：反射率衰减与热冲击循环耐受。YSZ 涂层对应前者，纳米级 Al₂O₃-MoSi₂ 复合散斑对应后者，两条都带工况条件。先判断工况形态，再按对应的那条指标验证图案，比一上来配齐所有部件更省事——图案是整条链路里最先该被验证的一环，也是最容易在方案评审里被跳过的一环。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术攻克3000°C超高温应变测量难题](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# YSZ coating and nanocomposite speckle: reflectance decay and thermal shock cycling

## Contents

- [Executive answer](#english-section-1)
- [Why speckle decides the outcome](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Plasma-sprayed YSZ coating](#english-section-4)
- [What the decay below 5% needs](#english-section-5)
- [Nanoscale Al2O3-MoSi2 composite speckle](#english-section-6)
- [What over 200 cycles needs](#english-section-7)
- [Choosing between the two routes](#english-section-8)
- [How speckle fails and how to check](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Speckle at ultra-high temperature has to hold two independent figures. The plasma-sprayed YSZ coating keeps reflectance decay below 5% in an oxidising environment at 3000 degrees Celsius, and the nanoscale Al2O3-MoSi2 composite speckle withstands over 200 thermal shock cycles. Long holds and repeated shock are different conditions. Once the pattern flakes, the displacement field is lost.

<a id="english-section-2"></a>

## Why speckle decides the outcome

Speckle carries full-field measurement, and at high temperature it usually fails before the optics do.

| Failure mode | How it looks | Consequence |
|---|---|---|
| Flaking | Pattern partly missing | Holes in strain map |
| Contrast loss | Grey-level difference shrinks | Correlation falls |
| Cracking | Fine cracks across pattern | Local matching fails |
| Discolouration | Pattern merges with substrate | Signal drops |

Ordinary paint flakes or vaporises at this temperature and the pattern disappears. Such failure is not always obvious: the pattern is still there, only local correlation drops, so frames must be checked one by one. Speckle has to survive oxidation, cycling and expansion mismatch together.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Pattern holds in oxidising gas | Plasma-sprayed YSZ coating | Decay below 5% at 3000 degrees Celsius |
| Pattern survives shock | Al2O3-MoSi2 composite | Over 200 thermal shock cycles |
| Full-field distribution | Full-field strain | Tens of thousands of points, ±0.05% |
| Suppress radiation noise | Narrow-band filtering | 808 nm±5 nm, 1064 nm±10 nm |
| Optical chain survives | Sapphire window | 8 mm, isolates 160 kW/m² |
| Correct apparent strain | Real-time temperature field mapping | Below 50 microstrain at 1500 degrees Celsius |

The first two rows are the speckle itself; the rest is its support. A lost pattern makes the support useless, so verify speckle before the optical path.

<a id="english-section-4"></a>

## Plasma-sprayed YSZ coating

| Link | Approach | What matters |
|---|---|---|
| Material | Yttria-stabilised zirconia | Ceramic, oxidation resistant |
| Process | Plasma spraying | Coating-to-substrate bond |
| Pattern | Speckle from spraying | Particle size and distribution |
| Environment | 3000 degrees Celsius, oxidising | Premise of decay below 5% |

Plasma spraying lays the YSZ coating onto the surface to form the speckle. The ceramic base resists oxidation, which lets it enter an oxidising environment at 3000 degrees Celsius. Whether it stays attached depends on process parameters: bond strength, porosity and thickness. With the wrong parameters a good material still flakes.

<a id="english-section-5"></a>

## What the decay below 5% needs

| Condition | Note | If it changes |
|---|---|---|
| Temperature | 3000 degrees Celsius | Higher, faster decay |
| Atmosphere | Oxidising | Other gas, other decay |
| Hold time | Decay accumulates with time | Long holds need reassessment |
| Spraying process | Sets initial reflectance and adhesion | New process, new initial value |

The figure below 5% is the decay in an oxidising environment at 3000 degrees Celsius, not a fixed property. Change the atmosphere, the hold time or the spraying process and the decay changes. Quote it with the condition: temperature, atmosphere, hold time and process.

<a id="english-section-6"></a>

## Nanoscale Al2O3-MoSi2 composite speckle

| Concern | Feature | Condition it serves |
|---|---|---|
| Scale | Nanoscale | Finer pattern, steadier matching |
| Composition | Al2O3 with MoSi2 | Heat plus shock resistance |
| Endurance | Over 200 thermal shock cycles | Repeated rapid ramps |
| Boundary | Tied to ramp rate | Faster ramps, fewer cycles |

The nanoscale Al2O3-MoSi2 composite answers a different problem: repeated thermal shock. It is not an upgraded YSZ coating but another route for another condition. Compositing matters because a single phase rarely covers both heat and shock resistance.

<a id="english-section-7"></a>

## What over 200 cycles needs

| Condition | Note | Boundary |
|---|---|---|
| Ramp rate | Faster ramps, stronger shock | Higher rate, fewer cycles |
| Temperature range | Span between limits | Wider span, shorter life |
| Hold segment | Dwell in each cycle | Longer dwell, more damage |
| Counting basis | Over 200 cycles | Check each cycle beyond that |

Over 200 cycles is likewise conditional. Cycling damage depends on ramp rate, range and dwell time together; the harsher each, the fewer cycles survive. It is a lower bound, not a life promise: beyond it the pattern does not fail at once, but adhesion and contrast must be checked.

<a id="english-section-8"></a>

## Choosing between the two routes

| Condition shape | Which figure matters | Which route |
|---|---|---|
| Long hold | Reflectance decay | Plasma-sprayed YSZ coating |
| Repeated rapid ramps | Thermal shock cycles | Al2O3-MoSi2 composite |
| Both present | Verify both | Start from harsher side |
| Single short heating | Both have margin | No need to configure to limit |

Choosing starts from the shape of the condition. For long holds decay governs; for repeated rapid ramps, cycling governs. Where both are present, verify against the harsher side. For a single short heating both have margin.

<a id="english-section-9"></a>

## How speckle fails and how to check

| Check | Normal | When abnormal |
|---|---|---|
| Correlation coefficient | Stays stable | Falling means reassess pattern |
| Strain map | Continuous, no holes | Mark holes unreadable |
| Frame contrast | Changes smoothly | Sudden change, check flaking |
| Edge regions | Consistent with centre | Check separately if edges fail |

Failure shows up as a falling correlation coefficient and holes in the strain map. It must be checked frame by frame, because failure is often local first: edges, notches and concentration zones see harsher temperature. Isolating those regions finds problems earlier than a field average.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

Speckle answers whether the pattern is usable, not whether the internal state can be read. DIC returns the displacement and strain carried by surface speckle; internal defects fall outside. Temperature comes from real-time temperature field mapping, because uncorrected expansion is read in as strain. Both figures carry conditions.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Judge the shape of the condition

Separate a long hold from repeated rapid ramps, which decides which figure to verify.

### 2. Verify the pattern on the real specimen

Check adhesion, contrast and decay at the target temperature and atmosphere, and record the baseline.

### 3. Work out the cycling condition

Fix ramp rate, temperature range and dwell time, then assess cycling endurance.

### 4. Check the pattern frame by frame

Watch the correlation coefficient and map holes during capture, checking edges separately.

### 5. Solve and apply temperature compensation

Solve the result, correct apparent strain with real-time temperature field mapping, and mark what cannot be read.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On the speckle link, the XTDIC 3D full-field strain measurement system provides a pattern route matched to the condition, not a pattern that never changes. Conditions can be checked against each figure: the YSZ coating holds decay below 5% at 3000 degrees Celsius, provided temperature, atmosphere, hold time and process stay inside the verified range; the Al2O3-MoSi2 composite withstands over 200 cycles, provided ramp rate and range stay inside it.

The boundary lies in the shape of the condition. Long holds test decay and repeated shock tests cycling; they are not the same problem, so covering both with one route is excessive. For a single short heating, both have margin and configuring to the limit is not worth it. Fitting the optical path before the pattern is verified puts resources in the wrong link.

<a id="english-section-13"></a>

## Frequently asked questions

### How does a YSZ coating differ from ordinary ceramic paint?

The difference is process and adhesion. A plasma-sprayed YSZ coating bonds more firmly to the substrate, which keeps decay below 5% at 3000 degrees Celsius. Ordinary paint flakes or vaporises there.

### Is the decay below 5% permanent?

No. It is the decay in an oxidising environment at 3000 degrees Celsius and accumulates with hold time. Change the atmosphere, duration or process, and it needs re-verification.

### Are over 200 cycles enough?

That depends on the cycling condition. Faster ramps, wider range and longer dwell all reduce the cycles survived. Over 200 is a lower bound, and beyond it the pattern still has to be checked.

<a id="english-section-14"></a>

## Conclusion

Speckle at ultra-high temperature has to hold two independent figures: reflectance decay and thermal shock endurance. The YSZ coating answers the first, the Al2O3-MoSi2 composite the second, and both carry conditions. Judge the shape of the condition first, then verify the matching figure.

<a id="english-section-15"></a>

## References

[DIC conquers strain measurement at 3000 degrees Celsius](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
