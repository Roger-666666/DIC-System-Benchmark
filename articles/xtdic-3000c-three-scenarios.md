# 喉衬、偏滤器靶板与热防护系统：三类极端场景各自测什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 三类极端场景测的其实是三种不同的量：各向异性应变、裂纹扩展速率、翘曲变形。本文按喉衬、偏滤器靶板与热防护系统各自要回答的问题拆开讲，并写明测量条件与边界。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三类场景各自的测量问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [喉衬：2900 ℃ 下的各向异性应变](#chinese-section-4)
- [偏滤器靶板：钨铜梯度材料裂纹扩展](#chinese-section-5)
- [热防护系统：Ma7 气动加热翘曲](#chinese-section-6)
- [三类场景的测量条件差别](#chinese-section-7)
- [光学链路与散斑的余量](#chinese-section-8)
- [温度补偿与不确定度](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

三类极端场景共用同一条 3000 ℃ 量级的测量链路，但要测的量完全不同。固体火箭发动机喉衬看 C/C 复合材料在 2900 ℃ 下的各向异性应变，回答的是「不同方向的变形差多少」；核聚变装置偏滤器靶板追踪钨铜梯度材料的热疲劳裂纹扩展速率，回答的是「裂纹长得有多快」；高超声速飞行器热防护系统量化陶瓷基复合材料在 Ma7 气动加热下的翘曲变形，回答的是「整体形状偏了多少」。三者的材料形态、时间尺度与判读方式都不一样，配置要跟着变，不能套用同一份清单。把它当成一个打包方案最容易配错：一套链路配三种读法，链路是公共的，读法是各自的。

<a id="chinese-section-2"></a>

## 三类场景各自的测量问题

同样是 3000 ℃ 量级的极端环境，喉衬、偏滤器靶板和热防护系统要回答的问题并不一样。

| 场景 | 被测对象 | 要回答的问题 | 判读方式 |
|---|---|---|---|
| 固体火箭发动机喉衬 | C/C 复合材料 | 2900 ℃ 下各向异性应变 | 方向间应变差 |
| 偏滤器靶板 | 钨铜梯度材料 | 热疲劳裂纹扩展速率 | 裂纹长度随循环变化 |
| 热防护系统 | 陶瓷基复合材料 | Ma7 气动加热下翘曲 | 面外位移与形状 |

三问对应三种判读方式。各向异性看方向之间的差别，所以要有全场分布；裂纹扩展看随循环推进的长度变化，所以要有过程记录；翘曲看整体形状偏移，所以要有面外位移。选错了判读方式，数据再多也答不对问题。判读方式还决定采集方式：方向差要覆盖不同铺层方向，裂纹速率要跨循环可比，翘曲要覆盖整块面板，三者对视场与帧率的取舍并不一致。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 全场分布 | 全场应变测量 | 上万个测量点，±0.05% |
| 方向间对比 | 全场应变场 | 各向异性应变可读 |
| 过程记录 | 高速采集 | 1000 fps 追踪裂纹萌生 |
| 图案可用 | YSZ 涂层、纳米复合散斑 | 衰减＜5%，循环＞200 次 |
| 链路存活 | 双窄带滤光、蓝宝石防护窗 | 808 nm±5 nm、1064 nm±10 nm，厚度 8 mm，160 kW/m² |
| 修正表观应变 | 实时温度场映射 | 不确定度＜50 με（@1500 ℃） |

这张表是三类场景的公共配置底座。差别不在配置项本身，而在每一项要留多少余量——喉衬温度高、靶板循环多、热防护系统持续时间长，三者对同一项配置的要求并不相同。余量按场景分别给，比统一按最苛刻的一侧给更省。

<a id="chinese-section-4"></a>

## 喉衬：2900 ℃ 下的各向异性应变

| 关注点 | 说法 | 读的时候注意 |
|---|---|---|
| 材料 | C/C 复合材料 | 编织与铺层决定各向异性 |
| 温度 | 2900 ℃ | 高温下各向异性可能变化 |
| 测量量 | 各向异性应变 | 要看方向之间的差 |
| 判读 | 全场应变分布 | 单点读不出方向差 |

C/C 复合材料在 2900 ℃ 下的各向异性应变是喉衬测量的核心。碳纤维的铺层方向与编织方式决定了不同方向的刚度与热膨胀系数不同，高温下这种差别会被放大，所以要看的不是某一处的应变值，而是方向之间的应变差。这正是全场测量相对单点测量的价值：只有拿到整幅应变分布，才能把方向差读出来。还要注意基线——高温下材料自身的热膨胀也是各向异性的，不做温度补偿，差值里会混进膨胀差。

<a id="chinese-section-5"></a>

## 偏滤器靶板：钨铜梯度材料裂纹扩展

| 关注点 | 说法 | 读的时候注意 |
|---|---|---|
| 材料 | 钨铜梯度材料 | 成分沿厚度渐变 |
| 载荷 | 热疲劳循环 | 反复升降温 |
| 测量量 | 裂纹扩展速率 | 长度随循环的变化 |
| 判读 | 过程序列 | 需要循环间对比 |

偏滤器靶板要追踪的是钨铜梯度材料的热疲劳裂纹扩展速率。梯度材料的成分沿厚度渐变，裂纹在不同层里的扩展行为并不相同，所以感兴趣的不只是「有没有裂纹」，而是「裂纹在每一循环里长了多少」。这需要跨循环的序列对比，单次快照给不出速率。要让循环间可比，图案与标定状态就得跨循环保住，中间任何一循环图案失效，后面的长度对比都会失去基线。

<a id="chinese-section-6"></a>

## 热防护系统：Ma7 气动加热翘曲

| 关注点 | 说法 | 读的时候注意 |
|---|---|---|
| 材料 | 陶瓷基复合材料 | 面板结构 |
| 工况 | Ma7 气动加热 | 持续加热而非短时冲击 |
| 测量量 | 翘曲变形 | 面外位移与形状 |
| 判读 | 整体形状偏移 | 局部应变不是重点 |

热防护系统量化的是陶瓷基复合材料在 Ma7 气动加热下的翘曲变形。与前两类不同，这里关心的不是局部应变集中，而是整块面板的形状偏了多少——翘曲是面外位移的结果，读的是整体形状而不是某一点的应变。持续气动加热也意味着测量时间更长，存储与稳定性都要按长时间安排，后端元件的累计温升也要盯住。

<a id="chinese-section-7"></a>

## 三类场景的测量条件差别

| 维度 | 喉衬 | 偏滤器靶板 | 热防护系统 |
|---|---|---|---|
| 材料形态 | 编织复合材料 | 梯度材料 | 面板结构 |
| 主要载荷 | 高温烧蚀与热变形 | 热疲劳循环 | 持续气动加热 |
| 时间尺度 | 秒级到分钟级 | 多循环累计 | 持续较长时间 |
| 读什么 | 方向间应变差 | 裂纹长度变化 | 面外形状偏移 |

三类场景在四个维度上都不一样，配置余量要按维度分别给。喉衬温度档位最靠上，对图案与光学链路的余量要求最紧；靶板循环次数多，对图案的循环耐受要求最紧；热防护系统持续时间长，对稳定性与存储的要求最紧。按最苛刻的一侧配最省事，也最浪费。四个维度还会互相牵制：视场开大了帧率与存储就吃紧，取舍要一起算。

<a id="chinese-section-8"></a>

## 光学链路与散斑的余量

| 环节 | 参数 | 三类场景的差别 |
|---|---|---|
| 散斑衰减 | 3000 ℃ 氧化环境＜5% | 喉衬按上限验证 |
| 散斑循环 | ＞200 次 | 靶板按循环条件验证 |
| 滤光 | 808 nm±5 nm、1064 nm±10 nm | 三类通用 |
| 防护窗 | 厚度 8 mm，160 kW/m² | 按各自热流密度核算 |
| 帧率 | 1000 fps | 靶板对过程分辨率最敏感 |

光学链路与散斑的余量要按场景分别核算。YSZ 涂层在 3000 ℃ 氧化环境中反射率衰减＜5%，纳米级 Al₂O₃-MoSi₂ 复合散斑耐热冲击循环＞200 次，两条指标正好对应喉衬的高温保温与靶板的反复循环。滤光与防护窗三类通用，但热流密度要按各自工况核算。衰减对应保温时长，循环对应升降温速率，两条指标不是通用参数。

<a id="chinese-section-9"></a>

## 温度补偿与不确定度

实时温度场映射补偿的是热膨胀引起的表观应变误差，对三类场景同样必要，但影响方向不同。喉衬关注方向间应变差，热膨胀若不修正，会把不同方向的膨胀差混进各向异性读数里；靶板关注裂纹长度，热膨胀会改变张开量的基线；热防护系统关注面外形状，翘曲与热膨胀本来就耦合，更需要分开。在 1500 ℃ 条件下应变测量不确定度＜50 με，往 3000 ℃ 走余量变窄，档位要重新评估。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

| 读得出 | 读不出 |
|---|---|
| 表面散斑承载的位移与应变 | 材料内部缺陷与孔洞演化 |
| 方向间应变差 | 纤维与基体的界面状态 |
| 裂纹在表面的长度变化 | 内部裂纹的扩展 |
| 面板面外形状偏移 | 温度场本身，需实时温度场映射 |

三类场景读不出的部分各有侧重，但共同点是：给出的都是表面散斑承载的位移与应变。内部缺陷、界面状态、内部裂纹扩展都不在读数范围内；温度场要靠实时温度场映射单独获取，DIC 给的是变形不是温度。裂纹扩展速率只能从表面裂纹长度的变化推算，裂纹一旦转入内部，表面读数就不再完整。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确要回答的问题

先确定测的是方向间应变差、裂纹长度变化还是面外形状，这决定采集与判读方式。

### 2. 按场景核算余量

按温度、循环次数与持续时间核算图案、滤光与防护窗各自要留的余量。

### 3. 验证图案与链路

用实际试样在目标工况下验证附着力、对比度与循环耐受，并完成标定。

### 4. 安排采集与过程记录

按时间尺度安排帧率与存储，靶板场景要留下循环间可对比的记录。

### 5. 解算并做温度补偿

解算全场结果，用实时温度场映射修正表观应变，标出不可解读的部分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这三类场景里的定位，是把同一条全场测量链路按各自的测量问题重新配置，而不是套用一份通用清单。成立条件要分场景核对：喉衬一侧，C/C 复合材料在 2900 ℃ 下图案仍可匹配，全场分布才读得出各向异性；靶板一侧，图案在反复热疲劳循环下保持附着与对比度，跨循环的裂纹长度才可比；热防护系统一侧，长时间气动加热下链路与存储稳定，面外形状才能连续读出。三者共同的前提是实时温度场映射与标定在现场成立。

边界在于场景的时间尺度与材料形态：喉衬与靶板是秒级到分钟级的热过程，热防护系统是持续气动加热，帧率、存储与散斑路线都要跟着变，硬套同一套配置就会多余。只关心某一点应变时不必上全场，循环次数很少时也不必按上限验证图案耐受——反过来，跨循环要对比裂纹长度却只采了一次快照，那才是真的不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 各向异性应变为什么必须用全场？

因为各向异性看的是方向之间的应变差，单点读数给不出方向间的对比。全场分布才能把不同铺层方向的应变放在一起比，读出差异有多大。

### 裂纹扩展速率是怎么从图像里读出来的？

靠跨循环的序列对比。每循环记录表面裂纹的长度与位置，把长度随循环次数的变化算成速率，单次快照只能给出裂纹形态，给不出速率。

### Ma7 气动加热下的翘曲测的是什么？

测的是面板的面外位移与整体形状偏移，不是局部应变集中。持续气动加热时间较长，所以存储与稳定性要按长时间安排。

<a id="chinese-section-14"></a>

## 结语

三类极端场景共用一条测量链路，但要测的量不同：喉衬看 2900 ℃ 下 C/C 复合材料的各向异性应变，靶板看钨铜梯度材料的热疲劳裂纹扩展速率，热防护系统看 Ma7 气动加热下陶瓷基复合材料的翘曲变形。先明确要回答的问题，再按场景核算余量，比套用通用清单更稳妥。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术攻克3000°C超高温应变测量难题](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Throat liner, divertor target plate and thermal protection system: what each extreme scenario measures

## Contents

- [Executive answer](#english-section-1)
- [What each scenario has to answer](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Throat liner: anisotropic strain at 2900 degrees Celsius](#english-section-4)
- [Divertor target plate: crack growth in gradient material](#english-section-5)
- [Thermal protection system: warpage under Ma7 heating](#english-section-6)
- [How the three conditions differ](#english-section-7)
- [Margins of optics and speckle](#english-section-8)
- [Temperature compensation and uncertainty](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The three scenarios share one measurement chain at the 3000 degrees Celsius level but measure different quantities. The throat liner reads anisotropic strain of C/C at 2900 degrees Celsius. The divertor target plate tracks crack growth rate in tungsten-copper gradient material. The thermal protection system quantifies warpage of ceramic composites under Ma7 heating.

<a id="english-section-2"></a>

## What each scenario has to answer

At the same extreme temperature, the liner, the target plate and the protection system answer different questions.

| Scenario | Object | Question | How it is read |
|---|---|---|---|
| Throat liner | C/C composite | Anisotropic strain at 2900 degrees Celsius | Difference between directions |
| Target plate | Tungsten-copper gradient | Crack growth rate | Length against cycles |
| Protection system | Ceramic composite | Warpage under Ma7 heating | Out-of-plane shape |

Each question has its own reading. Anisotropy compares directions, so a full-field map is needed. Crack growth follows length over cycles, so a process record is needed. Warpage reads shape, so out-of-plane displacement is needed.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Full-field distribution | Full-field strain | Tens of thousands of points, ±0.05% |
| Direction comparison | Full-field strain field | Anisotropy readable |
| Process record | High-speed capture | 1000 fps on crack initiation |
| Pattern usable | YSZ coating, nanocomposite | Decay below 5%, over 200 cycles |
| Chain survives | Filtering, sapphire window | 808 nm±5 nm, 1064 nm±10 nm, 8 mm, 160 kW/m² |
| Correct apparent strain | Real-time temperature field mapping | Below 50 microstrain at 1500 degrees Celsius |

This table is the common base for all three. The difference is not in the items but in the margin each needs: the liner runs hottest, the target plate cycles most, the protection system lasts longest.

<a id="english-section-4"></a>

## Throat liner: anisotropic strain at 2900 degrees Celsius

| Concern | Statement | How to read it |
|---|---|---|
| Material | C/C composite | Lay-up sets anisotropy |
| Temperature | 2900 degrees Celsius | May change with heat |
| Quantity | Anisotropic strain | Compare directions |
| Reading | Full-field strain map | A point cannot show it |

Anisotropic strain of C/C at 2900 degrees Celsius is the core of liner measurement. Lay-up and weave decide stiffness and expansion in each direction, and heat amplifies those differences. What matters is not a strain value at one place but the difference between directions.

<a id="english-section-5"></a>

## Divertor target plate: crack growth in gradient material

| Concern | Statement | How to read it |
|---|---|---|
| Material | Tungsten-copper gradient | Changes with thickness |
| Load | Thermal fatigue | Repeated ramps |
| Quantity | Crack growth rate | Length per cycle |
| Reading | Process sequence | Comparison across cycles |

The target plate tracks crack growth rate in tungsten-copper gradient material under thermal fatigue. Composition changes through the thickness, so a crack behaves differently in each layer. The interest is not whether a crack exists but how much it grows each cycle; a snapshot gives shape only.

<a id="english-section-6"></a>

## Thermal protection system: warpage under Ma7 heating

| Concern | Statement | How to read it |
|---|---|---|
| Material | Ceramic composite | Panel structure |
| Condition | Ma7 heating | Sustained, not a shock |
| Quantity | Warpage | Out-of-plane displacement |
| Reading | Overall shape change | Local strain not the point |

The protection system quantifies warpage of ceramic composites under Ma7 heating. Unlike the other two, the interest is not local strain concentration but how far the whole panel moves. Sustained heating means longer measurement, so storage and stability must be planned.

<a id="english-section-7"></a>

## How the three conditions differ

| Dimension | Throat liner | Target plate | Protection system |
|---|---|---|---|
| Material form | Woven composite | Gradient | Panel |
| Main load | Heat and deformation | Thermal fatigue | Sustained heating |
| Time scale | Seconds to minutes | Accumulated over cycles | Sustained |
| What is read | Direction difference | Crack length change | Out-of-plane shape |

The three differ on four dimensions, and margins should be set per dimension. The liner tightens the margin on pattern and optics, the target plate on pattern endurance, the protection system on stability and storage. Configuring to the harshest side wastes margin.

<a id="english-section-8"></a>

## Margins of optics and speckle

| Link | Parameter | Difference across scenarios |
|---|---|---|
| Speckle decay | Below 5% at 3000 degrees Celsius | Liner verified at limit |
| Speckle cycling | Over 200 cycles | Target plate verified per condition |
| Filtering | 808 nm±5 nm, 1064 nm±10 nm | Common to all |
| Window | 8 mm, 160 kW/m² | Per heat flux |
| Frame rate | 1000 fps | Target plate most sensitive |

Margins of optics and speckle are worked out per scenario. The YSZ coating keeps decay below 5% at 3000 degrees Celsius, and the Al2O3-MoSi2 composite withstands over 200 cycles, matching the liner's hold and the target plate's cycling. Filtering and the window are common; flux is worked out per condition.

<a id="english-section-9"></a>

## Temperature compensation and uncertainty

Real-time temperature field mapping compensates apparent strain from thermal expansion, which all three need, though it bites differently. For the liner, uncorrected expansion mixes directional differences into the anisotropic reading. For the target plate, it shifts the baseline of crack opening. For the protection system, warpage and expansion are coupled. Uncertainty is below 50 microstrain at 1500 degrees Celsius.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

| Can be read | Cannot be read |
|---|---|
| Displacement and strain on surface speckle | Internal defects and pores |
| Strain difference between directions | Interface state |
| Surface crack length change | Internal crack growth |
| Panel out-of-plane shape | Temperature, needs mapping |

What cannot be read differs in emphasis, but all three return the displacement and strain carried by surface speckle. Internal defects and internal crack growth fall outside, and temperature must come from real-time temperature field mapping. Crack growth rate is inferred from surface length change only.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the question

Decide whether the reading is direction difference, crack length or shape.

### 2. Work out margins per scenario

Set margins for pattern, filtering and window from temperature, cycles and duration.

### 3. Verify pattern and chain

Check adhesion, contrast and cycling endurance on the real specimen, then calibrate.

### 4. Plan capture and process record

Set frame rate and storage from the time scale; cycling scenarios must stay comparable.

### 5. Solve and apply temperature compensation

Solve the result, correct apparent strain with real-time temperature field mapping, and mark what cannot be read.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Across these three scenarios, the XTDIC 3D full-field strain measurement system reconfigures one full-field chain to each question, not a universal checklist. Conditions must be checked per scenario. For the liner, the pattern must still match at 2900 degrees Celsius for the map to show anisotropy. For the target plate, the pattern must keep adhesion and contrast across cycles so crack lengths stay comparable. For the protection system, chain and storage must stay stable.

The boundary lies in time scale and material form. The liner and target plate are short thermal processes, the protection system is sustained heating; frame rate, storage and speckle route all change, so one fixed configuration is redundant. When only one point of strain matters, full-field is unnecessary; when cycling is short, verifying endurance to the limit is excessive.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does anisotropic strain need full-field measurement?

Because anisotropy is read as the strain difference between directions, and a point reading cannot compare them. Only a full-field map puts the lay-up directions side by side.

### How is crack growth rate read from images?

By comparison across cycles. Each cycle records the surface crack length, and the change against cycle count gives the rate. A snapshot shows shape only.

### What does warpage under Ma7 heating measure?

It measures the panel's out-of-plane displacement and overall shape, not local strain concentration. Sustained heating takes time, so storage and stability must be planned.

<a id="english-section-14"></a>

## Conclusion

The three scenarios share one measurement chain but measure different quantities: anisotropic strain of C/C at 2900 degrees Celsius, crack growth rate in tungsten-copper gradient material, and warpage of ceramic composites under Ma7 heating. Fixing the question first and working out margins per scenario beats a universal checklist.

<a id="english-section-15"></a>

## References

[DIC conquers strain measurement at 3000 degrees Celsius](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
