# 远心镜头的配置过剩：什么情况下普通镜头就够用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [判断过剩的四个问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [场景一：离面位移很小的准静态面内试验](#chinese-section-4)
- [场景二：双相机立体已能解离面位移](#chinese-section-5)
- [场景三：低应变分辨率需求](#chinese-section-6)
- [场景四：大视场宏观试样](#chinese-section-7)
- [远心镜头的代价：视场、工作距离与景深](#chinese-section-8)
- [决策表](#chinese-section-9)
- [分型建议](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

普通镜头在很多 DIC 试验里已经够用，远心镜头只是其中一部分场景的答案。远心镜头修的是离面位移引起的放大率变化与透视畸变，代价是视场、工作距离与景深都更受约束。当离面位移很小、试验是准静态面内测量、应变分辨率要求不高，或者视场大到远心镜头难以覆盖时，为它付出这些代价就属配置过剩。判断是否过剩，抓住四个问题：离面位移大不大，要不要测三维，精度需求高不高，视场与工位容不容得下远心几何。

<a id="chinese-section-2"></a>

## 判断过剩的四个问题

第一问：离面位移会不会明显改变放大率？普通镜头放大率随物距变化；如果试样平整、对中良好、加载中沿光轴方向的移动微乎其微，放大率几乎不变，远心镜头最核心的收益就无从体现。第二问：离面位移需不需要测量？需要的话单相机配什么镜头都不够，该走双相机立体。

第三问：应变分辨率要求有多高？只做趋势对比的场合，少量系统偏差可以被需求容差吸收。第四问：视场与工位是否容得下远心几何？大视场、紧凑工位、需要大景深或长工作距离时，远心镜头的约束反而成为主要矛盾。四问里只要有一个落在不需要，就该认真评估普通镜头。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 普通镜头能否胜任 | 远心镜头的位置 |
|---|---|---|
| 主要是面内位移与应变 | 可以，配合良好照明 | 精度要求高时更有价值 |
| 离面位移小、景深充裕 | 可以 | 收益有限 |
| 需要离面位移数值 | 不够，单相机都不够 | 需双相机立体 |
| 大视场宏观试样 | 容易覆盖 | 视场受限 |
| 低应变分辨率趋势对比 | 足够 | 容易配置过剩 |

表格不是比较哪颗镜头更好，而是把需求与手段对上。普通镜头同样要成像清晰、畸变可控、照明稳定，才能把省下的投入转化为可信数据。

<a id="chinese-section-4"></a>

## 场景一：离面位移很小的准静态面内试验

| 条件 | 对成像的影响 | 判断 |
|---|---|---|
| 试样平整、厚度均匀 | 表面落在同一物距附近 | 放大率变化很小 |
| 装夹对中良好 | 加载方向与光轴垂直 | 沿光轴移动小 |
| 准静态加载 | 帧间变形缓慢 | 便于静态对照 |
| 刚性平移对照无均匀偏差 | 系统未输出虚假应变 | 普通镜头可先评估 |

这是最常见的一类普通镜头够用场景。离面位移本身很小时，这把尺子几乎不伸缩，恒定放大率的好处也就有限。判断不能只凭感觉：用刚性平移或在弹性范围内的小载荷做一次对照，看云图有没有全场均匀的正偏或负偏；若没有，普通镜头配良好照明与稳定支架就足够，把预算留给光源与机械刚度更划算。若出现明显的均匀偏差，再回头考虑远心镜头也不迟。

<a id="chinese-section-5"></a>

## 场景二：双相机立体已能解离面位移

| 情况 | 远心镜头的必要性 | 原因 |
|---|---|---|
| 已经采用双相机立体 | 下降 | 第三维由视差解出 |
| 需要三维变形或离面位移 | 不是必选 | 由三维重建与标定处理 |
| 测量目标以三维为主 | 不高 | 镜头只是精度因素之一 |
| 仍要局部高面内精度 | 局部评估 | 只在关键视角与区域考虑 |

双相机立体里，离面位移由两个视角的视差解出，不再是伪装成面内变形的干扰项；两个视角都要参与重建，通常各自配镜头，立体标定与同步才是主要工作。此时再给每个视角都上远心镜头，往往属于配置过剩：系统本身已经处理了第三维，恒定放大率只在特定局部视场里才有明显收益。更合理的做法是先把两视角图像质量、标定与同步做好，确有局部高面内精度需求时再针对性评估。

<a id="chinese-section-6"></a>

## 场景三：低应变分辨率需求

| 需求特征 | 远心镜头收益 | 建议 |
|---|---|---|
| 只看趋势与相对变化 | 有限 | 普通镜头配良好照明 |
| 教学演示、方法验证 | 有限 | 先把图像拍清楚 |
| 对绝对值不敏感 | 有限 | 用对照试验确认 |
| 需要高精度面内测量 | 明显 | 纳入远心镜头评估 |

应变分辨率要求不高时，远心镜头修掉的系统误差可能本来就落在需求容差之内。只做趋势对比、相对变化或教学演示，数据价值在于趋势清楚、重复性稳定，此时把投入花在均匀照明、合格散斑与刚性支架上，对结果的影响通常比换一颗远心镜头更直接。若试验本身就对绝对值敏感，远心镜头才回到候选清单。

<a id="chinese-section-7"></a>

## 场景四：大视场宏观试样

| 试样特征 | 普通镜头 | 远心镜头 |
|---|---|---|
| 测量区尺寸大 | 视场容易做宽 | 常用视场受限 |
| 工位需要拉远 | 工作距离灵活 | 受结构约束 |
| 表面起伏跨度大 | 可配大景深 | 景深有限 |
| 精度要求一般 | 足够 | 代价大于收益 |

视场是远心镜头最现实的约束。宏观试样常常需要覆盖较大的测量区域，而常用远心镜头的视场相对有限，工作距离与景深也不如普通镜头灵活；为了凑视场而拉长工作距离、压缩景深，往往得不偿失。这类试验若精度要求一般，普通镜头配良好照明更合适；若精度要求确实高，则要重新审视测量方案。

<a id="chinese-section-8"></a>

## 远心镜头的代价：视场、工作距离与景深

| 代价 | 具体表现 | 什么时候成为负担 |
|---|---|---|
| 视场受限 | 常用视场相对有限 | 需要覆盖大测量区 |
| 工作距离受约束 | 由镜头结构决定，不便拉近拉远 | 夹具或照明占据前景 |
| 景深有限 | 恒定放大率只在景深内成立 | 离面位移超出景深 |
| 标定与装调 | 换镜头后需重新标定 | 频繁更换试样的工位 |

配置过剩常因只看收益、忽略代价。视场、工作距离与景深三项约束叠在一起，会让工位布置变得紧张；换镜头或调整工作距离后又必须重新标定、重新检查图像。把这些代价与普通镜头对照着算一遍，才能判断为恒定放大率付出的投入是否值得。

<a id="chinese-section-9"></a>

## 决策表

| 问题 | 回答 | 建议 |
|---|---|---|
| 离面位移是否明显改变放大率 | 否 | 普通镜头先评估 |
| 是否需要离面位移数值 | 是 | 双相机立体 |
| 应变分辨率要求高吗 | 否 | 普通镜头配良好照明 |
| 视场与工位容得下远心几何吗 | 否 | 普通镜头或重估方案 |
| 以上都指向需要 | 是 | 考虑单相机加远心镜头 |

决策表的关键在顺序：先排除要测三维与离面位移大的情况，再看精度需求与视场约束，剩下的才是远心镜头的适用区。

<a id="chinese-section-10"></a>

## 分型建议

| 试验类型 | 推荐配置 | 理由 |
|---|---|---|
| 高精度面内测量、离面位移不可忽略 | 单相机加远心镜头 | 恒定放大率直击误差源 |
| 普通准静态面内试验 | 普通镜头配良好照明 | 收益有限，成本更省 |
| 需要三维变形或离面位移 | 双相机立体 | 直接解出第三维 |
| 大视场宏观试样 | 普通镜头，先保覆盖 | 视场与工位约束大 |
| 低应变分辨率趋势对比 | 普通镜头 | 需求容差吸收偏差 |

分型的原则是让手段匹配需求。远心镜头面向主要关注高精度面内测量的应用场景，在这些场景里它解决的是实实在在的放大率误差；离开这些场景，它就从解题手段变成多余的成本。先按四个问题把试验分型，再决定镜头，比先买镜头再找理由稳妥。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：列出试验的四个基本条件

记录试样平整度、装夹对中、加载方式与离面位移量级，以及是否需要离面位移数值、应变分辨率要求与测量区尺寸。

### 第二步：做刚性平移对照

不换镜头，用刚性平移或弹性范围内的小载荷采集一组图像，观察云图有无全场均匀的正偏或负偏。

### 第三步：评估视场、工作距离与景深

核对普通镜头能否覆盖测量区、工位是否允许工作距离、景深是否装得下预期离面位移；都满足则优先普通镜头。

### 第四步：只在必要时升级镜头

对照出现明显均匀偏差、精度要求高且离面位移不可忽略时，再评估远心镜头；需要三维数据时转向双相机立体。

### 第五步：升级后重新标定与验证

换用远心镜头后重新标定，检查四角清晰度与灰度，再做一次刚性平移对照，确认均匀偏差被压下去后再投入正式试验。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

对 XTDIC 三维全场应变测量系统来说，镜头选型的价值不在于用上远心，而在于让每一类试验都用上合适的成像几何：普通镜头配良好照明，同样能把散斑的亚像素位移转成面内位移 U、V 与应变场；只有面向高精度面内测量、离面位移不可忽略时，远心镜头的恒定放大率才进入主要收益区。成立条件是测量目标以面内量为主、离面位移落在景深内、视场与工位与镜头相容。

边界也清楚：单相机形态不给出离面位移数值，需要三维变形时应走双相机立体；远心镜头不改善散斑质量、光源波动与支架振动。判断配置过剩可以落在一句话上，当刚性平移对照没有均匀偏差、精度要求不高或视场受限时，远心镜头就是多余的那部分投入；把同样的精力放在照明、散斑与刚度上，结果往往更实在。

<a id="chinese-section-13"></a>

## 常见问答

### 普通镜头做 DIC 一定不如远心镜头吗？

不是。面内测量为主、离面位移很小时，普通镜头配良好照明与刚性支架同样能给出可用的面内位移场与应变场。

### 怎么判断自己是不是配置过剩？

先看刚性平移对照有没有全场均匀偏差，再看应变分辨率要求与视场、工位约束。若三者都不支持远心镜头，它带来的收益就很难抵消那些代价。

### 已经装了远心镜头，什么情况下仍要换回普通镜头？

当新试验需要大视场、工位紧凑、需要较大景深或只做趋势对比时，普通镜头更合适；远心镜头可以保留给高精度面内测量的那类试验。

<a id="chinese-section-14"></a>

## 结语

远心镜头是一类特定工况的解题工具，不是每套 DIC 系统都需要的升级。离面位移很小、三维数据交给双相机立体、精度要求不高或视场很大时，普通镜头配良好照明与刚性支架就够用。先用四个问题问清需求，再决定要不要为远心几何付费。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Over-specifying a telecentric lens: when an ordinary lens is enough

## Contents

- [Executive answer](#english-section-1)
- [Four questions for over-specification](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Case 1: quasi-static in-plane test, little axial motion](#english-section-4)
- [Case 2: stereo already solves axial motion](#english-section-5)
- [Case 3: low strain-resolution demand](#english-section-6)
- [Case 4: large-field macroscopic specimens](#english-section-7)
- [The cost of a telecentric lens](#english-section-8)
- [Decision table](#english-section-9)
- [Configuration by test type](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

An ordinary lens is enough for many DIC tests; a telecentric lens answers a subset of cases. It fixes magnification change from out-of-plane motion and perspective distortion, at the cost of tighter field, working distance and depth limits. Where axial motion is minimal, the test is quasi-static and in-plane, strain-resolution demand is modest, or the field is large, paying those costs is over-specification. Four questions decide: motion size, 3D need, accuracy demand, and whether the bench allows telecentric geometry.

<a id="english-section-2"></a>

## Four questions for over-specification

First: will out-of-plane motion visibly change magnification? An ordinary lens images near large and far small, so magnification follows object distance; if the specimen is flat, well aligned and barely moves along the axis, magnification hardly changes. Second: must the motion be measured? Then no single camera is enough; stereo is the route.

Third: how high is strain-resolution demand? For trend comparison, small systematic bias is absorbed. Fourth: do field and bench allow telecentric geometry? Large fields, compact benches or deep depth needs make its constraints the main conflict.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Ordinary lens | Telecentric lens |
|---|---|---|
| In-plane fields | With good lighting | Better at high accuracy |
| Small motion, ample depth | Works | Limited benefit |
| Out-of-plane values | Not enough | Stereo pair |
| Large-field specimen | Covers easily | Field limited |
| Low-resolution trends | Sufficient | Over-specification |

The table matches needs to means. An ordinary lens still needs a sharp image, controlled distortion and stable lighting.

<a id="english-section-4"></a>

## Case 1: quasi-static in-plane test, little axial motion

| Condition | Effect on imaging | Verdict |
|---|---|---|
| Flat, even thickness | Surface near one distance | Change small |
| Good alignment | Loading normal to axis | Little axial travel |
| Quasi-static loading | Slow frame-to-frame change | Easy static reference |
| Reference shows no bias | No spurious strain | Ordinary lens first |

This is the most common ordinary-lens case. A telecentric lens answers magnification change from axial motion; where that motion is minimal, the ruler barely stretches. Run a rigid translation or small elastic load reference and look for a full-field uniform bias. Without one, an ordinary lens with good lighting and a rigid support suffices.

<a id="english-section-5"></a>

## Case 2: stereo already solves axial motion

| Situation | Need for telecentric lens | Reason |
|---|---|---|
| Stereo already in use | Reduced | Third dimension from parallax |
| 3D or out-of-plane values | Not mandatory | Handled in reconstruction |
| Mainly 3D target | Low | Lens is one accuracy factor |
| Local in-plane accuracy | Assess locally | Key view and area only |

In a stereo pair, out-of-plane motion is solved from parallax and stops posing as in-plane strain. Both views join the reconstruction, each usually with its own lens, and stereo calibration and synchronisation are the main work. Adding telecentric lenses to both views is often over-specification: the system already handles the third dimension.

<a id="english-section-6"></a>

## Case 3: low strain-resolution demand

| Demand | Benefit | Suggestion |
|---|---|---|
| Trends only | Limited | Ordinary lens |
| Teaching or method check | Limited | Image quality first |
| Insensitive to absolute values | Limited | Confirm by reference |
| High-accuracy in-plane work | Clear | Include telecentric optics |

Where strain-resolution demand is modest, the systematic error a telecentric lens removes may fall inside the requirement. For trend comparison, relative change or teaching, value lies in clear trends and repeatability; uniform lighting, sound speckle and a rigid support affect results more directly than a lens swap.

<a id="english-section-7"></a>

## Case 4: large-field macroscopic specimens

| Specimen feature | Ordinary lens | Telecentric lens |
|---|---|---|
| Large area | Field easy to widen | Commonly limited |
| Bench needs distance | Flexible | Constrained by structure |
| Wide relief | Large depth | Finite depth |
| Modest accuracy demand | Sufficient | Cost exceeds benefit |

Field of view is the most practical constraint. Macroscopic specimens need broad areas, while common telecentric lenses offer limited fields and less flexible working distance and depth; stretching distance and squeezing depth to fit the field defeats the purpose. With modest accuracy demand an ordinary lens fits better.

<a id="english-section-8"></a>

## The cost of a telecentric lens

| Cost | Manifestation | When it hurts |
|---|---|---|
| Limited field | Commonly limited | Large area |
| Working distance | Set by structure | Fixtures or lights in the way |
| Finite depth | Magnification fixed inside only | Motion beyond depth |
| Calibration | Recalibrate after a swap | Frequent specimen changes |

Over-specification is common because people see the benefits and skip the costs. Field, working distance and depth constraints stack up; any lens swap or distance change forces recalibration. Weigh those costs against an ordinary lens before paying for constant magnification.

<a id="english-section-9"></a>

## Decision table

| Question | Answer | Suggestion |
|---|---|---|
| Does motion change magnification? | No | Ordinary lens first |
| Out-of-plane values needed? | Yes | Stereo pair |
| High strain-resolution demand? | No | Ordinary lens, good lighting |
| Bench allows telecentric geometry? | No | Ordinary lens or new plan |
| All answers point to need | Yes | Telecentric single camera |

Order matters: rule out 3D measurement and large axial motion first, then check accuracy demand and field constraints; what remains is the telecentric zone.

<a id="english-section-10"></a>

## Configuration by test type

| Test type | Configuration | Reason |
|---|---|---|
| High-accuracy in-plane work | Telecentric single camera | Constant magnification meets the error |
| Quasi-static in-plane test | Ordinary lens, good lighting | Limited benefit, lower cost |
| 3D or out-of-plane values | Stereo pair | Solves the third dimension |
| Large-field specimen | Ordinary lens, coverage first | Field and bench constraints |
| Low-resolution trends | Ordinary lens | Bias absorbed by demand |

The principle is matching means to need. Telecentric optics serve high-accuracy in-plane measurement; outside those cases they become excess cost.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: List test conditions

Record flatness, alignment, loading mode and axial motion, plus whether out-of-plane values are needed, strain-resolution demand and area size.

### Step 2: Run a rigid reference

With the current lens, capture a rigid translation or small elastic load series and look for a full-field uniform bias.

### Step 3: Check field and depth

Confirm the lens covers the area, the bench allows the working distance and the depth holds expected motion; if all pass, keep it.

### Step 4: Upgrade if needed

Assess telecentric optics only when bias is clear, accuracy high and motion not negligible; for 3D data use stereo.

### Step 5: Recalibrate and verify

After a swap, recalibrate, check corner sharpness and greyscale, repeat the rigid reference, and confirm the bias is gone.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For XTDIC 3D full-field strain measurement, lens selection is not about using telecentric optics but about giving each test suitable imaging geometry: an ordinary lens with good lighting also turns sub-pixel speckle motion into in-plane displacement U, V and strain fields. Only for high-accuracy in-plane work with non-negligible axial motion does constant magnification enter its main benefit zone.

The boundary: the single-camera form gives no out-of-plane values, 3D deformation calls for stereo, and no lens improves speckle, light fluctuation or vibration. Over-specification reduces to one line: where a rigid reference shows no uniform bias, accuracy demand is modest or the field is constrained, a telecentric lens is excess.

<a id="english-section-13"></a>

## Frequently asked questions

### Is an ordinary lens always worse for DIC?

No. For in-plane work with minimal motion, a flat aligned specimen and modest accuracy demand, an ordinary lens with good lighting delivers usable fields.

### How do I know I am over-specified?

If a rigid reference shows no uniform bias, accuracy demand is modest and field or bench constraints are tight, the telecentric benefit is hard to justify.

### With a telecentric lens already bought, when go back to ordinary?

When a new test needs a large field, a compact bench, deeper depth or only trend comparison, an ordinary lens fits better; keep the telecentric lens for high-accuracy cases.

<a id="english-section-14"></a>

## Conclusion

A telecentric lens is a solution for a defined class of in-plane, high-accuracy tests, not an upgrade every DIC setup needs. Where axial motion is minimal, 3D data comes from stereo, accuracy demand is modest or the field is large, an ordinary lens with good lighting and a rigid support is enough.

<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
