# 微丝微梁、薄膜剥离、微柱压缩与界面力学：四类微尺度试验怎么做

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
>
> 微丝微梁拉伸、薄膜弯曲与剥离、微柱压缩、多材料微结构界面力学，是显微 DIC 最常做的四类微尺度试验。样品形态、加载方式与数据读法各不相同。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四类试验的共同前提](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [微丝与微梁拉伸怎么测](#chinese-section-4)
- [薄膜弯曲与剥离怎么做](#chinese-section-5)
- [微柱压缩怎么做](#chinese-section-6)
- [多材料微结构界面力学怎么做](#chinese-section-7)
- [四类试验的数据读法差在哪](#chinese-section-8)
- [各自的边界与不适用情形](#chinese-section-9)
- [四类试验怎么排布顺序](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 在微尺度力学里最常做的是四类试验：微丝微梁拉伸、薄膜弯曲与剥离、微柱压缩、多材料微结构界面力学。它们的样品形态差别很大——直径几十微米的金属丝、厚度仅几微米的薄膜、微小材料柱、金属-陶瓷微结构——加载方式也分别是拉伸、弯曲剥离、压缩与热或机械载荷，但共同点是样品都落在显微视野内、变形集中在局部，并且都要靠全场应变而不是单点读数来回答问题。读法上，拉伸关心弹性模量、屈服强度与断裂应变，薄膜关心局部应变集中与裂纹扩展，微柱关心应变演化与塑性行为，界面关心两种材料交界处的应变分布。

<a id="chinese-section-2"></a>

## 四类试验的共同前提

四类试验能放在同一套系统下做，前提有三条。第一，样品尺度落在显微视野内，太大就装不进视场，太小则分辨率跟不上。第二，表面能做出可识别的散斑，且散斑尺寸远小于样品特征尺寸，否则散斑层自己会改变样品的力学行为。第三，加载与环境条件配套：微力加载台给出毫牛级加载精度，防震、恒温、防尘三件事同时到位。三条里任何一条不满足，四类试验都做不出可用数据。这三条也是四类试验之间能互相借力的原因——同一套散斑工艺、同一台加载台、同一套环境条件，换的只是夹具与加载程序。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 几微米到几十微米的样品 | 高倍体式显微镜 | 样品完整落在视场内 |
| 亚微米级空间分辨率 | 光学放大 + 亚像素插值 | 可达 0.1 微米/像素 |
| 局部应变集中与裂纹 | 全场解算 | 应变场云图而非单点读数 |
| 微小载荷 | 微力加载台 | 加载精度可达毫牛级 |
| 不改变样品刚度 | 非接触光学测量 | 无附加刚度、无表面损伤 |
| 跨尺度对照 | 同一系统切换放大倍率 | 从毫米到微米连续观察 |

这六项里，前三项决定能不能看见，后三项决定看见的准不准。四类试验对这几项的侧重不同：微丝微梁最吃加载精度，薄膜最吃分辨率，微柱最吃全场，界面最吃跨尺度对照。

<a id="chinese-section-4"></a>

## 微丝与微梁拉伸怎么测

| 项目 | 做法 |
|---|---|
| 样品形态 | 直径几十微米的金属丝、硅微梁 |
| 加载方式 | 两端夹持后单轴拉伸 |
| 加载装置 | 微力加载台，精度毫牛级 |
| 关注量 | 弹性模量、屈服强度、断裂应变 |
| DIC 读法 | 取均匀变形段的应变场算模量与泊松比 |
| 散斑要求 | 尺寸远小于丝径，避免影响力学行为 |

微丝微梁拉伸是最基础的一类。整条应力-应变曲线上的三个点——弹性段的斜率、屈服点、断裂点——都要从全场应变里读出来，而不是从夹具位移推出来。夹具位移里混着夹持滑移与系统柔度，直接用它算模量会偏小，所以要用 DIC 测到的标距段应变来算。

<a id="chinese-section-5"></a>

## 薄膜弯曲与剥离怎么做

| 项目 | 做法 |
|---|---|
| 样品形态 | 厚度仅几微米的薄膜 |
| 加载方式 | 弯曲、剥离 |
| 关注量 | 局部应变集中与裂纹扩展 |
| DIC 读法 | 看应变集中区位置与随载荷的演化 |
| 散斑要求 | 颗粒远小于膜厚，且不改变薄膜刚度 |
| 边界 | 离面位移过大时易失焦 |

薄膜厚度只有几微米，应变集中区往往也只有几微米宽。显微 DIC 的价值就在于把这一小块区域从整张图里读出来，看它在哪里出现、随载荷怎么走、裂纹从哪里起。薄膜试验对离面位移敏感，弯曲会带来 Z 向位移，景深一浅就容易失焦，这一点要提前在方案里安排好。

<a id="chinese-section-6"></a>

## 微柱压缩怎么做

| 项目 | 做法 |
|---|---|
| 样品形态 | 微小材料柱 |
| 加载方式 | 单轴压缩 |
| 关注量 | 应变演化与塑性行为 |
| DIC 读法 | 逐帧跟踪整个压缩过程的应变场 |
| 加载装置 | 微力加载台，精度毫牛级 |
| 边界 | 端部摩擦与对中误差会污染结果 |

微柱压缩要评估的是微小材料的塑性行为。塑性是过程量，不是一个点，所以 DIC 的全场与连续采集在这里才真正显出用处：可以逐帧看到应变怎么在柱内分布、怎么随载荷演化。端部摩擦会约束横向变形，对中不好会把压缩变成偏心加载，这两项是微柱试验里最常见的污染源。

<a id="chinese-section-7"></a>

## 多材料微结构界面力学怎么做

| 项目 | 做法 |
|---|---|
| 样品形态 | 金属-陶瓷等多材料微结构 |
| 加载方式 | 热或机械载荷 |
| 关注量 | 界面应变分布 |
| DIC 读法 | 对比界面两侧的应变场与梯度 |
| 前提 | 两种材料表面都能做出可识别的散斑 |
| 边界 | 跨材料区域的相关匹配更依赖散斑质量 |

界面力学关心的是两种材料交界处的应变怎么分配。两种材料刚度不同、热膨胀系数不同，受载后界面附近会出现应变梯度，这正是全场测量能直接看到、单点测量看不到的东西。难点在于跨材料区域：散斑制备工艺要同时适配两种表面，否则界面处的数据最容易断。

<a id="chinese-section-8"></a>

## 四类试验的数据读法差在哪

| 试验 | 核心读数 | 取数位置 | 对噪声的敏感度 |
|---|---|---|---|
| 微丝微梁拉伸 | 模量、屈服强度、断裂应变 | 均匀变形段 | 中等，依赖标距段长度 |
| 薄膜弯曲剥离 | 应变集中与裂纹扩展 | 集中区局部 | 高，区域窄 |
| 微柱压缩 | 应变演化与塑性行为 | 整个柱身 | 高，依赖逐帧连续性 |
| 界面力学 | 界面应变分布 | 界面两侧 | 极高，跨材料匹配 |

四类试验读的不只是不同的物理量，连取数位置都不同。拉伸取均匀段，薄膜与界面取局部集中区，微柱取整个柱身随时间的演化。取数位置越窄、越靠近局部，对散斑质量与分辨率的要求就越高。所以准备方案时要先想清楚读数从哪里取：均匀段可以容忍粗一点的散斑，局部集中区则要求散斑尺寸与分辨率一起收紧。

<a id="chinese-section-9"></a>

## 各自的边界与不适用情形

| 试验 | 成立条件 | 不适用情形 |
|---|---|---|
| 微丝微梁拉伸 | 夹持不损伤样品、标距段清晰 | 样品太脆或夹持即断 |
| 薄膜弯曲剥离 | 离面位移可控、对焦稳定 | 大挠度弯曲导致失焦 |
| 微柱压缩 | 对中良好、端部摩擦可控 | 柱身太细无法做出散斑 |
| 界面力学 | 两种表面都能做散斑 | 一侧无法图案化 |
| 全部四类 | 尺度落在显微视野内 | 纳米尺度需接 AFM 或 SEM |

边界要提前认下来。纳米尺度要结合 AFM 或 SEM 做多尺度分析；样品大到超出显微视野时，常规 DIC 更合适。四类试验都不适用于散斑做不出来的表面。

<a id="chinese-section-10"></a>

## 四类试验怎么排布顺序

| 阶段 | 做什么 | 目的 |
|---|---|---|
| 起步 | 微丝微梁拉伸 | 工艺最简单，先把加载与散斑跑通 |
| 第二步 | 微柱压缩 | 验证全场连续采集与对中 |
| 第三步 | 薄膜弯曲剥离 | 提高分辨率要求，暴露离面位移问题 |
| 最后 | 界面力学 | 跨材料散斑最难，放到最后 |
| 全程 | 记录散斑与加载参数 | 换尺度时不必从零重做 |

四类试验的难度是递增的：先做最容易跑通的一类，把散斑、加载台与隔振这几件事稳定下来，再逐步上难度。记录每一轮的散斑参数与加载参数非常关键，换样品或换尺度时可以直接沿用。反过来做的话，一旦最复杂的那类试验数据不好，很难判断是夹具、散斑还是环境出的问题，返工的代价要高出不少。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 选定试验类型与目标量

按样品形态与要回答的问题选定四类中的一类，明确目标是模量、屈服、裂纹还是界面应变分布。

### 2. 制备并检查散斑

按样品特征尺寸选择纳米颗粒沉积或电子束刻蚀，让散斑尺寸远小于样品特征尺寸，并在显微镜下确认对比度。

### 3. 搭好加载与隔振工位

装好微力加载台与夹具，防震、恒温、防尘同时到位，再放样品并做对中检查。

### 4. 预试验与对焦确认

先做一次预试验确认样品不会在夹持或加载中损坏，并确认加载全程对焦稳定。

### 5. 采集、解算与验证

按载荷程序连续采集图像序列，解出全场应变，再用已知位移的标准样品或方法对比验证精度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

显微 DIC 测量系统在这四类试验里的定位，是把高倍体式显微镜、工业相机、微力加载台、制斑方案与解算软件收成一套工位，让同一种配置可以覆盖拉伸、剥离、压缩与界面四类加载方式。成立条件有三条：样品尺度落在显微视野内；表面能做出尺寸远小于样品特征尺寸的散斑；环境有防震、恒温与防尘的支撑。

边界同样清楚：纳米尺度要结合 AFM 或 SEM；散斑做不出来数据就不可用；薄膜的离面位移与微柱的端部摩擦都属于工艺问题，设备接不了手。当样品是厘米级以上、应变变化幅度不小、只需要宏观载荷-位移曲线时，这套配置属于多余，常规 DIC 或引伸计更省事。

<a id="chinese-section-13"></a>

## 常见问答

### 微丝拉伸为什么不能直接用夹具位移算弹性模量？

夹具位移里混着夹持滑移与系统柔度，直接用它算模量会偏小。正确做法是用 DIC 测到的标距段应变来算，取均匀变形段读数。

### 几微米厚的薄膜上散斑怎么做才不影响结果？

用纳米颗粒沉积或电子束刻蚀，让散斑尺寸远小于膜厚。散斑颗粒过大会改变薄膜自身的刚度，测到的响应里就混进了散斑层的影响。

### 界面力学试验最难的地方在哪？

难在跨材料区域。两种材料的表面处理工艺不同，散斑要同时适配两侧，否则界面附近的数据最容易中断或失真。

<a id="chinese-section-14"></a>

## 结语

四类微尺度试验共用同一套前提——样品落在显微视野内、散斑尺寸远小于样品特征尺寸、加载与环境条件配套。差别在读法：拉伸读三个点，薄膜读局部集中，微柱读全过程演化，界面读两侧梯度。按难度递增的顺序排布试验，先把最容易跑通的一类做稳，再逐步上难度，比一开始就做最复杂的一类要省力得多。

<a id="chinese-section-15"></a>

## 参考资料

[显微DIC在微小尺寸材料力学性能测试中的应用](https://www.xtop3d.com/faqdetail/wxclxw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Wire and micro-beam tension, film peeling, micro-pillar compression and interface mechanics: how to run four micro-scale tests

## Contents

- [Executive answer](#english-section-1)
- [What the four tests share](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Wire and micro-beam tension](#english-section-4)
- [Film bending and peeling](#english-section-5)
- [Micro-pillar compression](#english-section-6)
- [Interface mechanics in multi-material microstructures](#english-section-7)
- [How the readings differ](#english-section-8)
- [Boundaries and where each fails](#english-section-9)
- [How to sequence the four tests](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Four tests dominate micro-scale mechanics with micro-DIC: wire and micro-beam tension, film bending and peeling, micro-pillar compression, and interface mechanics in multi-material microstructures. Specimen forms differ widely, and so do the loading modes. What they share is a specimen inside the microscope field, deformation concentrated locally, and a need for full-field strain rather than point readings.

<a id="english-section-2"></a>

## What the four tests share

Three premises let all four run on one system. The specimen falls inside the microscope field; the surface carries a speckle far smaller than the specimen feature, otherwise the speckle layer alters the behaviour; and loading and environment match, with a millinewton stage plus isolation, constant temperature and dust control. Miss any one and no test yields usable data.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| Micrometre-scale specimen | High-power stereo microscope | Specimen inside the field |
| Sub-micrometre resolution | Magnification plus sub-pixel interpolation | Down to 0.1 micrometre per pixel |
| Local concentration and cracks | Full-field solving | Strain maps, not points |
| Tiny load | Micro-force stage | Millinewton-range accuracy |
| Unchanged stiffness | Non-contact optical measurement | No added stiffness, no damage |
| Cross-scale comparison | Magnification switching | Millimetre to micrometre view |

The first three decide whether you can see; the last three whether what you see is trustworthy. Each test leans differently: tension on loading accuracy, films on resolution, pillars on full-field data, interfaces on cross-scale comparison.

<a id="english-section-4"></a>

## Wire and micro-beam tension

| Item | Practice |
|---|---|
| Specimen | Metal wire, silicon micro-beam |
| Loading | Gripped at both ends, uniaxial tension |
| Device | Micro-force stage, millinewton accuracy |
| Quantities | Modulus, yield strength, fracture strain |
| DIC reading | Uniform-segment field for modulus, Poisson ratio |
| Speckle | Far smaller than wire diameter |

Tension is the most basic of the four. Three points on the stress-strain curve — elastic slope, yield point, fracture point — must be read from full-field strain rather than inferred from grip displacement, which carries slip and machine stiffness and understates the modulus.

<a id="english-section-5"></a>

## Film bending and peeling

| Item | Practice |
|---|---|
| Specimen | Film only a few micrometres thick |
| Loading | Bending, peeling |
| Quantities | Local concentration, crack growth |
| DIC reading | Where concentration appears and evolves |
| Speckle | Far smaller than film thickness, no stiffness change |
| Boundary | Out-of-plane motion defocuses |

A film is a few micrometres thick and its concentration zone is often just as narrow. Micro-DIC earns its place by reading that region: where it appears, how it moves with load, where the crack starts. Bending brings out-of-plane displacement, and a shallow depth of field defocuses quickly, so this must be planned.

<a id="english-section-6"></a>

## Micro-pillar compression

| Item | Practice |
|---|---|
| Specimen | Small material pillar |
| Loading | Uniaxial compression |
| Quantities | Strain evolution, plastic behaviour |
| DIC reading | Frame-by-frame strain field through compression |
| Device | Micro-force stage, millinewton accuracy |
| Boundary | End friction and misalignment contaminate results |

Pillar compression evaluates plastic behaviour, a process quantity rather than a single point. Continuous full-field capture makes it readable: how strain distributes and evolves with load. End friction constrains lateral deformation and poor centring turns compression into eccentric loading; both are usual contamination sources.

<a id="english-section-7"></a>

## Interface mechanics in multi-material microstructures

| Item | Practice |
|---|---|
| Specimen | Metal-ceramic and similar microstructures |
| Loading | Thermal or mechanical load |
| Quantities | Strain distribution at the interface |
| DIC reading | Compare fields on both sides |
| Premise | Both surfaces accept a speckle |
| Boundary | Cross-material matching needs good speckle |

Interface mechanics asks how strain is shared where two materials meet. Different stiffness and expansion coefficients produce a gradient near the interface, which full-field measurement shows and point measurement misses. The hard part is the cross-material region: patterning must suit both surfaces or the data breaks at the interface.

<a id="english-section-8"></a>

## How the readings differ

| Test | Core reading | Where to sample | Noise sensitivity |
|---|---|---|---|
| Wire and beam tension | Modulus, yield strength, fracture strain | Uniform segment | Moderate |
| Film bending, peeling | Concentration, crack growth | Local zone | High |
| Pillar compression | Strain evolution, plasticity | Whole pillar | High |
| Interface mechanics | Strain at the interface | Both sides | Highest |

The four differ not only in quantity but in where data is taken. Tension samples the uniform segment, films and interfaces sample narrow local zones, pillars sample the whole body over time. The narrower the region, the higher the demand on speckle and resolution.

<a id="english-section-9"></a>

## Boundaries and where each fails

| Test | Condition | Where it does not apply |
|---|---|---|
| Wire and beam tension | Grip does not damage, clear gauge | Brittle specimen breaks on gripping |
| Film bending, peeling | Out-of-plane motion controlled | Large deflection defocuses |
| Pillar compression | Good centring, low end friction | Pillar too thin for speckle |
| Interface mechanics | Both surfaces patternable | One side cannot be patterned |
| All four | Specimen inside the field | Nanometre scale needs AFM or SEM |

Accept these boundaries early. Nanometre scale requires AFM or SEM, and specimens larger than the field are better served by conventional DIC. None of the four works on a surface that cannot take a speckle.

<a id="english-section-10"></a>

## How to sequence the four tests

| Stage | What to do | Purpose |
|---|---|---|
| Start | Wire and beam tension | Simplest process, validate the basics |
| Second | Pillar compression | Validate capture and centring |
| Third | Film bending and peeling | Raise resolution, expose out-of-plane issues |
| Last | Interface mechanics | Hardest cross-material speckle |
| Throughout | Record speckle and loading parameters | Reusable when scale changes |

Difficulty rises across the four. Stabilise speckle, stage and isolation on the easiest test first, then step up. Recording each round's speckle and loading parameters lets the next specimen or scale reuse them.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Pick the test type and target

Choose one of the four by specimen form and the question to answer, and state whether the target is modulus, yielding, cracking or interface strain.

### 2. Prepare and inspect the speckle

Use nanoparticle deposition or electron-beam etching so speckle size stays far below the specimen feature, and check contrast under the microscope.

### 3. Build the loading and isolation station

Mount the micro-force stage and fixture, have isolation, temperature and dust control ready, then load the specimen and check centring.

### 4. Pilot test and focus check

Run a pilot test to confirm the specimen survives gripping and loading, and that focus holds through the whole load.

### 5. Capture, solve and verify

Capture the image sequence under the load programme, solve full-field strain, then verify accuracy with a known-displacement reference or another method.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

A micro-DIC measurement system assembles the stereo microscope, cameras, micro-force stage, speckle scheme and solving software into one station, so one configuration covers tension, peeling, compression and interface loading. Three conditions apply: the specimen fits the field, the surface carries a speckle far smaller than the specimen feature, and the environment provides isolation, temperature stability and dust control.

The boundary is equally clear. Nanometre scale needs AFM or SEM; without speckle the data is unusable; out-of-plane motion in films and end friction in pillars are process problems the instrument cannot solve. For centimetre-scale specimens needing only a macro load curve, this configuration is redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not compute modulus from grip displacement in a wire test?

Grip displacement carries grip slip and machine stiffness, so it understates the modulus. Use the gauge-segment strain measured by DIC, taken from the uniform deformation segment.

### How is speckle applied to a film a few micrometres thick?

Use nanoparticle deposition or electron-beam etching so speckle size stays far below the film thickness. Oversized particles change the film's own stiffness and contaminate the measured response.

### What is the hardest part of an interface mechanics test?

The cross-material region. The two surfaces need different preparation, and the speckle must suit both; otherwise the data breaks or degrades exactly at the interface.

<a id="english-section-14"></a>

## Conclusion

The four micro-scale tests share one set of premises: specimen inside the microscope field, speckle far smaller than the specimen feature, and matched loading and environment. What differs is the reading: three points for tension, local concentration for films, whole-process evolution for pillars, gradients on both sides for interfaces.

<a id="english-section-15"></a>

## References

[Micro-DIC applied to mechanical property testing of micro-scale materials](https://www.xtop3d.com/faqdetail/wxclxw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
