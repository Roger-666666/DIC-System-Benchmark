# 高温陶瓷与金属基散斑：附着力、对比度与热循环

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 散斑是全场测量的载体，也是超高温下最容易悄悄失效的一环。本文按附着力、对比度、热循环与氧化拆开讲，并写明陶瓷基与金属基的选材边界。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [散斑在超高温下要同时守住什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [附着力：剥落是怎么发生的](#chinese-section-4)
- [对比度：灰度差为什么下降](#chinese-section-5)
- [热循环：反复升降温的代价](#chinese-section-6)
- [氧化环境的影响](#chinese-section-7)
- [陶瓷基与金属基怎么选](#chinese-section-8)
- [失效的图像表现与核查](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

散斑是全场测量的载体：位移场能不能算出来，取决于图案还在不在、还看不看得清。高温陶瓷或金属基散斑材料要在超高温、氧化、热循环环境下同时保持附着力和对比度，这是全场测量成功的基石。耐高温散斑与特殊耐高温镜头、热漂移补偿算法、计算能力、模块化防护系统一起构成超高温测量链路，而它是最容易悄悄失效的一环——多数失效不是整体消失，而是局部剥落或灰度差缓慢下降，图像上未必显眼，应变云图里却已经出现空洞。也正因为如此，散斑往往是超高温试验里返工代价最大的一项：前面采完的整段数据，可能因为图案在保温中途失守而作废。

<a id="chinese-section-2"></a>

## 散斑在超高温下要同时守住什么

超高温对散斑的要求是叠加的：既要粘得住，又要看得清，还要在反复升降温之后仍然如此。

| 要守住的性质 | 为什么重要 | 失守之后 |
|---|---|---|
| 附着力 | 图案跟随试样表面移动 | 位移场与表面脱节 |
| 对比度 | 图像可被相关算法识别 | 匹配失败、结果发散 |
| 热循环耐受 | 多次升降温后性质不变 | 数据不可比 |
| 抗氧化 | 氧化气氛下不改变外观 | 灰度分布漂移 |

四条里任何一条失守，位移场就算不出来。所以散斑选材不是挑一个耐温数字高一点的就行，得把工况里的温度、气氛与升降温次数一起摆出来看。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 图案不剥落 | 高温陶瓷或金属基散斑 | 附着力在工况下保持 |
| 图案看得清 | 散斑材料与照明配合 | 灰度差足够 |
| 反复升降温后仍可用 | 耐热循环的散斑材料 | 多轮试验数据可比 |
| 氧化气氛下稳定 | 抗氧化散斑材料 | 灰度分布不漂移 |
| 成像在热辐射下存活 | 特殊耐高温镜头，冷却加隔热 | 1600 ℃ 热辐射下成像清晰 |
| 图像畸变可修正 | 热漂移补偿算法 | 位移精度可达微米级 |

这张表把散斑放在链路的中间位置：上游是成像链路，下游是补偿与解算。散斑这一行不成立，前后两行的投入都换不来可用数据。

<a id="chinese-section-4"></a>

## 附着力：剥落是怎么发生的

| 剥落诱因 | 机理 | 图像表现 |
|---|---|---|
| 基体与涂层膨胀不一致 | 界面剪切应力累积 | 边缘先起皮 |
| 界面氧化 | 界面处生成脆性层 | 局部成片脱落 |
| 升温速率过快 | 热冲击超过界面强度 | 裂纹贯穿图案 |
| 表面处理不足 | 界面结合弱 | 整体大面积剥落 |

附着力失效很少是均匀的，通常从边缘、缺口或应力集中处开始。麻烦在于它发生在保温过程中，剥落区域在图像上只是少了一块图案，早期的相关计算未必立刻报错。所以判断附着力要看整段保温，而不是看某一帧。做过对比的人都知道，同一种散斑材料在不同试样形状上的表现差别很大，试样越复杂、棱角越多，边缘越容易先出问题。

<a id="chinese-section-5"></a>

## 对比度：灰度差为什么下降

| 下降原因 | 机理 | 图像表现 |
|---|---|---|
| 热辐射抬高背景 | 试样自身发光叠加到图像上 | 整体发灰 |
| 散斑材料变色 | 高温下相变或成分变化 | 斑与底色差变小 |
| 表面污染 | 沉积物覆盖图案 | 局部灰度均匀化 |
| 镜头窗口污染 | 光路透过率下降 | 全局对比度降低 |

对比度下降比剥落更隐蔽。图案还在，位置也没变，只是灰度差一点点变小，相关性系数随之缓慢下滑。这种变化在单帧上看不出问题，累积到一定程度才会让应变结果发散，所以要按时间序列比对灰度分布。实际做的时候，可以把首帧的灰度直方图留作基准，后面每一段都和它比一眼，比等结果发散再回头查要省事。

<a id="chinese-section-6"></a>

## 热循环：反复升降温的代价

| 循环带来的影响 | 机理 | 后果 |
|---|---|---|
| 界面疲劳 | 反复膨胀收缩累积损伤 | 后期剥落 |
| 裂纹萌生 | 涂层内部应力释放 | 图案被裂纹切断 |
| 颜色变化 | 每次循环后成分继续变化 | 对比度逐次下降 |
| 基准漂移 | 首末两轮图案不一致 | 数据不可比 |

热循环的代价是累积的。单次升降温可能看不出变化，但每次循环都会留下一点损伤，几次之后图案与首轮已经不同。这意味着同一试样上的多轮试验不能默认数据可比，最好每轮都重新核查图案状态。如果试验计划里包含多轮循环，最好在首轮就把图案基准拍清楚，后面每轮对照着看，而不是等末轮才发现数据对不上。

<a id="chinese-section-7"></a>

## 氧化环境的影响

| 氧化带来的影响 | 机理 | 后果 |
|---|---|---|
| 材料氧化 | 表面成分改变 | 颜色与灰度变化 |
| 界面氧化 | 结合层被削弱 | 附着力下降 |
| 氧化膜剥落 | 氧化层与基体分离 | 图案随之脱落 |
| 速率差异 | 氧化随温度与时间加速 | 保温越久越明显 |

氧化和温度是绑在一起的：温度越高、时间越长，氧化越明显。散斑在氧化环境下的表现取决于材料本身，而不是靠外部保护能完全挡住的。这也是为什么散斑材料要按工况里的气氛来选，而不是只看温度档位。保温时长在这里同样关键，短时间内看不出问题的材料，长时间保温后未必还撑得住。

<a id="chinese-section-8"></a>

## 陶瓷基与金属基怎么选

| 维度 | 高温陶瓷基 | 金属基 |
|---|---|---|
| 耐温能力 | 面向更高温度区间 | 中高温区间更常用 |
| 与基体结合 | 依赖界面处理 | 与金属基体结合更自然 |
| 氧化表现 | 成分相对稳定 | 需关注氧化与变色 |
| 热循环 | 需关注脆性与裂纹 | 延展性相对好一些 |

选材的边界不在材料名本身，而在试样基体、工况温度、气氛与循环次数的组合。陶瓷基面向更高的温度区间，但界面结合与热循环要重点验证；金属基与金属试样结合更自然，氧化与变色则要盯紧。真正靠谱的做法是拿实际试样在目标工况下先做一轮验证。

<a id="chinese-section-9"></a>

## 失效的图像表现与核查

| 失效类型 | 图像信号 | 核查方式 |
|---|---|---|
| 局部剥落 | 局部图案缺失 | 逐帧比对图案覆盖率 |
| 对比度下降 | 灰度直方图收窄 | 按时间序列看灰度差 |
| 龟裂 | 图案被细纹切断 | 放大检查可疑区域 |
| 整体脱落 | 大面积空白 | 直接判为失效 |

散斑失效在图像上往往不显眼，所以核查要变成常规动作：按帧比对图案覆盖率、灰度差与相关性系数，发现局部异常先标记出来，再决定这段数据是保留还是剔除。核查的节奏可以跟着工况走，升温段、保温段、降温段各抽几帧看，比只在最后看结果要早发现问题。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

散斑再稳，也只承载试样表面的信息。DIC 读到的是表面位移与应变，不是材料内部状态；内部缺陷、孔洞演化、晶界滑移都在读数范围之外。散斑失效、镜头热漂移、标定参数漂移中任何一项出现，位移精度都要重新评估。温度场要靠实时温度场映射单独获取，DIC 给的是变形而不是温度。还有一条：散斑本身的制备工艺会引入厚度与附加刚度，选材时也要确认它不会干扰样品的变形行为。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 把工况里的温度、气氛与循环次数说清楚

散斑选材按这三条一起定，只看温度档位容易选错。

### 2. 用实际试样做一轮工况验证

在目标温度与气氛下跑一轮，核查附着力、对比度与循环后的状态。

### 3. 确认制备工艺不干扰样品

评估散斑层的厚度与附加刚度，避免它改变试样本身的热变形行为。

### 4. 配合镜头与防护完成标定

配套耐高温镜头与防护套件，完成系统标定并记录基准图案状态。

### 5. 采集中逐帧核查图案

按工况采集图像序列，逐帧比对图案覆盖率与灰度差，标记可疑时段。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统的能力建立在散斑这一载体之上：它追踪试样表面自然或人工散斑的移动，重构三维位移与应变场；配套的高温陶瓷或金属基散斑材料，面向超高温、氧化与热循环环境保持附着力与对比度，并可与特殊耐高温镜头、热漂移补偿算法、计算能力及模块化防护系统组成完整链路。成立条件有三条：散斑材料与工况的温度、气氛、循环次数相匹配；制备工艺不引入影响样品变形的附加约束；成像链路与标定在工况现场稳定成立。

边界同样清楚：散斑附着力或对比度守不住时，全场测量无从谈起；工况温度不高、循环次数很少时，专门为超高温准备的散斑材料并不划算，用常规手段就够；只读单点应变时，全场测量也不必要。判断依据是散斑在当前工况下能不能一直守得住，而不是材料名听起来够不够耐高温。换句话说，先问图案守不守得住，再问全场测量值不值。

<a id="chinese-section-13"></a>

## 常见问答

### 散斑没掉就一定还能用吗？

不一定。图案还在但灰度差下降，同样会让相关性系数下滑、结果发散。核查要看附着力与对比度两条，不能只数有没有缺块。

### 陶瓷基和金属基怎么选？

看试样基体、温度区间、气氛与循环次数的组合。陶瓷基面向更高的温度区间，金属基与金属试样结合更自然，氧化与变色要单独验证。

### 热循环要验证到什么时候才算够？

验证到计划循环次数跑完为止。单次升降温看不出累积损伤，只有把计划次数跑满，才能知道图案在末轮是否还可用。

<a id="chinese-section-14"></a>

## 结语

散斑在超高温下要同时守住附着力与对比度，还要扛住氧化与热循环的累积损伤。它是全场测量成功的基石，也是最容易悄悄失效的一环：局部剥落和灰度差下降在图像上都不显眼，却足以让位移场算不出来。选材按工况的温度、气氛与循环次数来定，用实际试样先验证一轮，采集中把图案核查做成常规动作。散斑守住了，镜头、补偿与算力的投入才谈得上回报；守不住，后面的结果都不用再看。

<a id="chinese-section-15"></a>

## 参考资料

[数字图像相关（DIC）技术：解锁超高温环境应变测量难题](https://www.xtop3d.com/faqdetail/gwybcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# High-temperature ceramic and metal-based speckle: adhesion, contrast and thermal cycling

## Contents

- [Executive answer](#english-section-1)
- [What speckle must hold at ultra-high temperature](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Adhesion: how flaking starts](#english-section-4)
- [Contrast: why the grey-level difference drops](#english-section-5)
- [Thermal cycling: the cost of repeated ramps](#english-section-6)
- [Effect of an oxidising environment](#english-section-7)
- [Choosing between ceramic and metal-based speckle](#english-section-8)
- [Failure appearance and how to check it](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Speckle is the carrier of full-field measurement: whether a displacement field can be computed depends on whether the pattern is still there and still resolvable. Ceramic or metal-based speckle has to keep adhesion and contrast under heat, oxidation and cycling. It is also the quietest failure link, since loss appears as local flaking or falling contrast.

<a id="english-section-2"></a>

## What speckle must hold at ultra-high temperature

The demands stack up: the pattern must stick, stay readable, and do both after repeated ramps.

| Property | Why it matters | Once it fails |
|---|---|---|
| Adhesion | Pattern follows the surface | Displacement decouples |
| Contrast | Recognisable to correlation | Matching fails |
| Cycling endurance | Unchanged after ramps | Data not comparable |
| Oxidation resistance | Stable in hot gas | Grey distribution drifts |

Lose any one and the displacement field cannot be computed. Selection is not about a higher rating but about temperature, atmosphere and ramp count.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Pattern does not flake | Ceramic or metal-based speckle | Adhesion retained |
| Pattern readable | Speckle matched to lighting | Grey difference sufficient |
| Usable after ramps | Cycling-resistant material | Comparable rounds |
| Stable in hot gas | Oxidation-resistant material | Grey distribution stable |
| Imaging survives radiation | Heat-resistant lens, cooling | Clear images at 1600 degrees Celsius |
| Distortion correctable | Thermal drift compensation | Micrometre-level displacement |

Speckle sits mid-chain, between imaging upstream and compensation downstream. If this row does not hold, the investment on both sides produces no usable data.

<a id="english-section-4"></a>

## Adhesion: how flaking starts

| Trigger | Mechanism | Appearance |
|---|---|---|
| Expansion mismatch | Interfacial shear accumulates | Edges lift first |
| Interfacial oxidation | Brittle layer forms | Patches come off |
| Fast ramp rate | Thermal shock exceeds strength | Cracks cross the pattern |
| Poor preparation | Weak interface | Large areas flake |

Adhesion failure is rarely uniform; it starts at edges, notches and stress concentrations. It happens during the hold, so the area simply loses a patch of pattern and correlation may not flag it. Judge adhesion over the whole hold, not from one frame.

<a id="english-section-5"></a>

## Contrast: why the grey-level difference drops

| Cause | Mechanism | Appearance |
|---|---|---|
| Radiation raises background | Specimen emission adds to the image | Overall grey cast |
| Speckle discolours | Phase or composition change | Spot difference shrinks |
| Surface contamination | Deposits cover the pattern | Local grey uniformity |
| Window fouling | Transmission drops | Global contrast falls |

Contrast loss is subtler than flaking. The pattern is still there and has not moved; the grey difference narrows slowly and the correlation coefficient slides with it. Keeping the first-frame histogram as a reference finds the problem earlier.

<a id="english-section-6"></a>

## Thermal cycling: the cost of repeated ramps

| Effect of cycling | Mechanism | Consequence |
|---|---|---|
| Interfacial fatigue | Damage accumulates | Late flaking |
| Crack initiation | Stress released in the layer | Pattern cut by cracks |
| Colour change | Composition keeps evolving | Contrast drops each round |
| Baseline drift | First and last rounds differ | Data not comparable |

Cycling damage accumulates. One ramp may show nothing, but each round leaves a little, and after several the pattern no longer matches the first. Multiple rounds cannot be assumed comparable, so capture the baseline in round one and compare every later round.

<a id="english-section-7"></a>

## Effect of an oxidising environment

| Effect | Mechanism | Consequence |
|---|---|---|
| Material oxidation | Surface composition changes | Colour and grey shift |
| Interfacial oxidation | Bond layer weakened | Adhesion drops |
| Oxide spallation | Oxide layer separates | Pattern comes off |
| Rate dependence | Faster at higher temperature | Worse over a long hold |

Oxidation and temperature are tied together: the hotter and the longer, the more obvious it becomes. How speckle behaves in hot gas depends on the material itself, and external protection cannot shield it fully. Holding time matters as much as the temperature level.

<a id="english-section-8"></a>

## Choosing between ceramic and metal-based speckle

| Dimension | Ceramic-based | Metal-based |
|---|---|---|
| Temperature range | Higher levels | Medium-high levels |
| Bond to substrate | Depends on interface treatment | Natural on metal specimens |
| Oxidation behaviour | Composition relatively stable | Watch oxidation and colour |
| Thermal cycling | Watch brittleness | Somewhat more ductile |

The boundary is not the material name but the combination of substrate, temperature, atmosphere and ramp count. Ceramic-based speckle targets higher levels but needs interface and cycling checks; metal-based bonds naturally to metal specimens, with oxidation watched separately. A verification round on the real specimen settles it.

<a id="english-section-9"></a>

## Failure appearance and how to check it

| Failure type | Image signal | How to check |
|---|---|---|
| Local flaking | Patches of pattern missing | Compare coverage per frame |
| Contrast loss | Narrower histogram | Track grey difference over time |
| Crazing | Fine cracks cut the pattern | Zoom into suspect regions |
| Total loss | Large blank areas | Treat as failed |

Speckle failure is inconspicuous, so checking has to become routine: compare coverage, grey difference and correlation coefficient per frame, mark anomalies, then decide whether to keep that data. Sampling ramp, hold and cool stages separately finds problems earlier.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

However stable the speckle, it only carries surface information. DIC reads surface displacement and strain, not the internal state; internal defects and void evolution fall outside its readings. Speckle failure, lens drift or calibration drift forces the accuracy level to be reassessed, and the temperature field must be mapped separately. The layer also adds thickness and stiffness, so confirm it does not disturb the specimen.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. State temperature, atmosphere and ramp count

Select speckle from all three, because temperature level alone misleads.

### 2. Run one verification round on the real specimen

Hold the target temperature and atmosphere, then check adhesion, contrast and post-cycling state.

### 3. Confirm the process does not disturb the specimen

Assess speckle thickness and added stiffness so the layer does not alter the deformation.

### 4. Pair optics and protection, then calibrate

Fit the lens and protection kits, complete calibration and record the baseline pattern.

### 5. Check the pattern during capture

Capture the sequence, compare coverage and grey difference per frame, and mark suspect intervals.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The capability of the XTDIC 3D full-field strain measurement system rests on the speckle carrier: it tracks natural or artificial surface speckle and reconstructs 3D displacement and strain. The accompanying ceramic or metal-based speckle holds adhesion and contrast under heat, oxidation and cycling, and combines with heat-resistant optics, thermal drift compensation and modular protection. Three conditions apply: the speckle matches the temperature, atmosphere and ramp count; the preparation adds no constraint on the specimen; imaging and calibration hold on site.

The boundary is clear: when adhesion or contrast cannot be held, full-field measurement is out of reach. When the temperature is modest and few ramps are planned, ultra-high temperature speckle is not worth the cost. When only point strain is read, full-field measurement is unnecessary. Ask whether the pattern holds before asking whether full-field is worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Is speckle usable as long as nothing has flaked off?

Not necessarily. A pattern that is still present but has lost grey difference still drags the correlation coefficient down. Check adhesion and contrast together.

### How to choose between ceramic and metal-based speckle?

Look at substrate, temperature range, atmosphere and ramp count together. Ceramic-based targets higher levels; metal-based bonds naturally to metal specimens.

### How many cycles make a valid verification?

As many as the plan contains. A single ramp does not show accumulated damage, so only a full run reveals whether the pattern survives the last round.

<a id="english-section-14"></a>

## Conclusion

At ultra-high temperature speckle must hold adhesion and contrast at once and survive the accumulated damage of oxidation and cycling. It is the foundation of full-field measurement and its quietest failure link: local flaking and falling grey difference are unobtrusive yet enough to break the displacement field. Select by temperature, atmosphere and ramp count, and verify once.

<a id="english-section-15"></a>

## References

[Digital image correlation for strain measurement at ultra-high temperature](https://www.xtop3d.com/faqdetail/gwybcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
