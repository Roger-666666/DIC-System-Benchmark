# 什么时候不必上 DIC 做裂纹尖端分析：单点参数够用与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 不是每个裂纹试验都需要全场。只测 CMOD、只测长度、常温低梯度时，引伸计、显微镜和柔度法更直接。本文反过来问：先列输出清单，再看单点够不够；真需要分布类量时，全场才值。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问清楚：要的到底是哪个量](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [只测 CMOD：引伸计就够的情形](#chinese-section-4)
- [只测扩展长度：显微镜与柔度法的位置](#chinese-section-5)
- [常温低梯度：全场还能多给什么](#chinese-section-6)
- [配置过剩的四种典型症状](#chinese-section-7)
- [返工成本：哪些情况上了全场反而更麻烦](#chinese-section-8)
- [该上全场的四条硬信号](#chinese-section-9)
- [边界：反向判断也会失手的地方](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

不是每个裂纹试验都需要全场。断裂力学关心的量粗分三类：裂纹张开量 CMOD、裂纹长度或 da/dN、尖端应变场与由它导出的断裂参量。前两类单点就能给：引伸计测 CMOD 又稳又便宜，显微镜加柔度法给长度，每 5000 次循环读一次对只求趋势的试验够了。只有第三类——塑性区多大什么形状、应变集中系数多少、几十微米内 0.2% 到 5% 以上的梯度、复杂几何或混合加载下的 J 积分与应力强度因子——才非全场不可。案例里全场给出 0.2 mm 塑性区和 5% 以内的 J 积分对照；但只问「裂没裂、长多快」时，这些配置就过剩了。

<a id="chinese-section-2"></a>

## 先问清楚：要的到底是哪个量

判断顺序应该倒过来：先列输出清单，再逐项看单点能否覆盖。CMOD 与长度是低阶量，引伸计、显微镜、柔度法都有成熟路径；应变分布、塑性区形状、集中系数是高阶量，只能全场。容易混淆的是断裂参量：柔度法同样能给 J 积分与 K 因子，只是对几何与加载有假设；标准几何、单一加载下，柔度法给的参量够用，全场只是交叉验证。

| 输出清单 | 单点能否覆盖 | 建议 |
|---|---|---|
| CMOD | 引伸计直接测 | 不需要全场 |
| 裂纹长度、da/dN | 显微镜、柔度法 | 低速需求不必 |
| J 积分、K 因子 | 柔度法可给 | 标准试件不必 |
| 塑性区、集中系数 | 覆盖不了 | 需要全场 |
| 复杂几何、混合加载 | 假设易失效 | 视情况上全场 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

确实要上全场时，配置按目标量选，不必一律顶格。看塑性区形状与集中系数，视场 10 mm 量级、千万像素级相机、0.01 像素匹配对应 0.1 微米位移分辨率是门槛；看几十微米应变梯度，散斑与像素还得再对紧；只要逐循环长度曲线，五百万像素、10 Hz 已够，案例就是这么配的。清单里只有 CMOD 或长度时，下表的全场项一项都用不上。

| 目标 | 必要配置 | 非必要加项 |
|---|---|---|
| 只测 CMOD | 引伸计 | 相机、散斑、标定 |
| 只测长度趋势 | 显微镜加读数规程 | 高频采集、全场解算 |
| 长度曲线 | 五百万像素、10 Hz | 千万像素级 |
| 塑性区形状 | 千万像素级、10 mm 视场 | 更高帧率 |
| 几十微米梯度 | 细散斑、亚像素、视场余量 | 大视场广域覆盖 |

<a id="chinese-section-4"></a>

## 只测 CMOD：引伸计就够的情形

CMOD 是裂纹口张开量，引伸计挂在裂纹嘴两侧直接测，稳定、便宜、与标准试验方法衔接成熟。规范化的断裂韧性试验把它当基础量，靠载荷-位移曲线与柔度关系反推长度与参量。这类试验上全场，只是多一套设备、一轮标定、一份图像存储，对结论没有增量。简单判据：报告里没有「应变分布」「塑性区」「集中系数」这些词，CMOD 就够；若还要问「裂纹尖端附近」，再考虑全场。

| 情形 | 推荐手段 | 理由 |
|---|---|---|
| 标准断裂韧性试验 | 引伸计加载荷曲线 | 有成熟换算链 |
| 监控裂纹是否起裂 | CMOD 曲线拐点 | 单量足够灵敏 |
| 要解释起裂机理 | 全场 DIC | 分布信息不可少 |

<a id="chinese-section-5"></a>

## 只测扩展长度：显微镜与柔度法的位置

只测裂纹长度时，显微镜人工读数是老办法：每 5000 次循环在显微镜下找到尖端记一个数，成本低、上手快。柔度法连显微镜都省了，从载荷-位移曲线反推长度。两者都适合只关心「长多快」的试验。全场的优势在别处：裂纹路径曲折时，显微镜得一路跟着找，全场图像把整条路径留在画面里；需要每个循环的长度曲线时，自动追踪能省掉停机读数。所以路径直、读数间隔要求不严，显微镜或柔度法就够；路径曲折、要逐循环曲线，才轮到自动追踪。

<a id="chinese-section-6"></a>

## 常温低梯度：全场还能多给什么

「常温低梯度」常被误上全场：应变水平不高，几十微米内的陡升段不明显；或试件均质、裂纹笔直、加载单一。此时云图仍然好看，但塑性区边界随阈值浮动、集中系数随取点变化，额外结论有限；把预算花在载荷与位移测量精度、试件数量上往往更划算。常温不是问题，问题是梯度有没有陡到要按微米读。应变在毫米尺度缓变时，1–3 mm 标距的应变片已够。

| 场景特征 | 全场增量信息 | 更划算的做法 |
|---|---|---|
| 应变在毫米尺度缓变 | 很少 | 应变片测趋势 |
| 均质材料、直裂纹 | 形状变化单一 | 柔度法加显微镜 |
| 只关心失稳载荷 | 无 | 载荷、位移传感器 |
| 研究目标与分布无关 | 零 | 单点量测足够 |

<a id="chinese-section-7"></a>

## 配置过剩的四种典型症状

配置过剩往往不是采购时看出来的，而是试验设计时露头。第一种：买了一整套全场设备，试验中只用它输出的裂纹长度，应变云图从没打开过。第二种：标准 CT 或三点弯曲的柔度标定已成熟，却每次试验都重做散斑、标定、全场解算，只为得到柔度法本来就能给的 J 积分。第三种：视场按最大分辨率选得极小，塑性区一展开就贴边，还得换视场重来，看似高配实则低效。第四种：为「以后可能看分布」把采集频率和像素拉满，数据量、解算与存储成本全上去，分析时只取长度曲线。

| 症状 | 表现 | 调整方向 |
|---|---|---|
| 只用长度输出 | 云图从未打开 | 改用单点或精简 |
| 标准试件重做全场 | 柔度法已成熟 | 保留柔度法对照 |
| 视场过小 | 塑性区贴边重来 | 按行程重选视场 |

<a id="chinese-section-8"></a>

## 返工成本：哪些情况上了全场反而更麻烦

上了全场又发现不合算，返工成本不只是钱。时间上，散斑、标定、试采集、解算与复核都要排进周期；塑性区出视场或散斑脱落，还要重新制样。管理上，阈值、平滑、回路这些参数要留痕，复核要人力；参数没固定，换个人算出的数对不上。最隐蔽的是机会成本：预算被全场占了，试件数量、加载精度或循环次数只能压缩，而疲劳试验的分散性恰好看重复数。「先配再说」的代价，往往在试验后段才显出来。

<a id="chinese-section-9"></a>

## 该上全场的四条硬信号

反面之外，也要知道什么时候该上。一是输出清单里有分布类量：塑性区尺寸与形状、应变集中系数、尖端前方位移场。二是梯度陡到微米级：几十微米内从 0.2% 升到 5% 以上，毫米标距无法分辨。三是几何或加载超出柔度标定范围：不规则试件、混合加载、非对称约束。四是需要位移场作有限元边界条件，或把实验与仿真云图并排校验本构模型。命中任意两条，全场投入比较站得住；只命中一条且是间接需求，先用单点验证。

| 硬信号 | 命中的含义 |
|---|---|
| 要分布类量 | 单点无法替代 |
| 梯度在几十微米内剧变 | 标距平均会抹平 |
| 几何或加载超出标定范围 | 柔度法假设易失效 |
| 要校验有限元模型 | 需要全场位移作输入 |

<a id="chinese-section-10"></a>

## 边界：反向判断也会失手的地方

反向判断也有边界。一是现在只要 CMOD，但后续可能要解释为什么提前断裂，不留全场数据事后补不回来；折中是留一趟全场试件，其余用引伸计。二是试件少、成本高，如贵重材料或大型构件，单次信息量比省钱重要，全场值得上。三是单点方案有隐性前提：裂纹路径可预期、读数规程稳定；路径曲折或散斑条件特殊时，单点的便宜会被返工吃掉。判断不是一劳永逸，试验前要把输出清单、试件数量、预算与风险摆上桌。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列输出清单

把试验报告要回答的问题逐条写出，区分总量类（CMOD、长度）与分布类（塑性区、集中系数、位移场）。

### 2. 先配单点方案

为总量类量选引伸计、显微镜或柔度法，确认精度与读数规程够用，写清读数间隔。

### 3. 判断是否需要全场

对照四条硬信号：要分布、梯度陡、几何超范围、要校验模型；命中不足则保持单点方案。

### 4. 需要时按目标选配置

按目标定视场、像素与采样：长度曲线用五百万像素、10 Hz 即可，看塑性区与梯度再上升。

### 5. 留对照与复核

关键状态保留柔度法或单点对照，固定阈值与平滑参数，记录取舍依据与返工风险。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在裂纹试验里的定位要说实话：它不是每个试验的标配，是问题落到分布类量时的工具。它能给 0.01 像素匹配、10 mm 视场下 0.1 微米位移分辨率，数万个测点同时解算，塑性区尺寸、形状和应变集中系数从云图直接读，位移场还能算 J 积分、K 因子与裂纹长度曲线，复杂几何和混合加载不用重做柔度标定。成立条件：输出清单里确有分布类量，散斑、标定、视场与同步到位，梯度陡到毫米标距读不出。边界：只测 CMOD 或只测扩展长度时，引伸计、显微镜、柔度法更直接，此时上全场属于配置过剩，多出的标定、解算与复核都是成本；标准试件上柔度法成熟，5% 以内吻合只是校验，不是必须；试件数量多、预算紧时，全场更适合抽一部分试件做。先证明单点不够，再谈全场值不值。

<a id="chinese-section-13"></a>

## 常见问答

### 预算有限，先买引伸计还是先配 DIC？

先看输出清单。要 CMOD 或长度，先买引伸计配显微镜；要塑性区、集中系数或复杂加载下的参量，引伸计解决不了，直接配全场。两者不是替代关系，常见组合是引伸计做全程监测、全场抽关键试件。

### 有没有简单的筛子，提前判断需不需要全场？

三问：报告里有没有分布类词？几十微米内应变是否剧烈变化？几何和加载是否超出柔度标定？三问都否，单点方案大概率够；有一项为是且它是主要目标，再考虑全场。筛子挡不住全部漏网，却能挡住大多数配置过剩。

### 已经买了 DIC，哪些试验可以降配用？

只测 CMOD 或长度趋势的试验，把 DIC 留作抽检或干脆不用，全程用引伸计与显微镜；逐循环长度曲线可用低一档的像素与帧率；只有需要形状与梯度的试件，再开足 10 mm 量级视场与亚像素配置。降配是把成本花在真正要量上。

<a id="chinese-section-14"></a>

## 结语

裂纹尖端分析上不上 DIC，答案不在设备参数表，在输出清单里。只测 CMOD，引伸计够；只测长度或只求趋势，显微镜与柔度法够；常温低梯度、毫米尺度缓变，应变片测趋势就够。需要塑性区形状、集中系数、几十微米内 0.2% 到 5% 以上梯度、复杂几何或混合加载下的参量时，全场才有单点给不了的信息。先证明单点不够，再决定要不要配全场；配置过剩的代价，常常比设备价格更持久。

<a id="chinese-section-15"></a>

## 参考资料

[传统方法之困—DIC 技术破解裂纹尖端全场应变测量难题](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When a full field is not needed for crack tip analysis: sufficient point parameters and excess configuration

## Contents

- [Executive answer](#english-section-1)
- [Which quantity is wanted](#english-section-2)
- [Measurement needs and configuration](#english-section-3)
- [CMOD only: an extensometer suffices](#english-section-4)
- [Length only: microscopy and flexibility](#english-section-5)
- [Mild room-temperature gradients](#english-section-6)
- [Four symptoms of excess configuration](#english-section-7)
- [Rework cost](#english-section-8)
- [Four hard signals for a field](#english-section-9)
- [Boundaries of the reverse check](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Not every crack test needs a field. Fracture questions fall into three groups: CMOD, crack length or da/dN, and tip strain with derived parameters. The first two have point tools: extensometer, microscopy and flexibility, with one reading per 5000 cycles suiting trend checks. Distribution quantities, zone shape, concentration factor, a rise from 0.2 to above 5 percent within tens of micrometres, or complex-geometry parameters, need a field.

<a id="english-section-2"></a>

## Which quantity is wanted

Reverse the order: list outputs, then check point coverage. CMOD and length are low-order with mature routes; strain distribution, zone shape and concentration factor are high-order. Flexibility also yields J and K, under assumptions on geometry and loading; on a standard specimen with one loading mode a field merely cross-checks.

| Output | Point tools? | Advice |
|---|---|---|
| CMOD | Extensometer direct | No field |
| Length, da/dN | Microscopy, flexibility | Not for slow trends |
| J integral, K factor | Flexibility gives | Not if standard |
| Zone, concentration | Cannot cover | Field needed |
| Complex geometry | Assumptions fail | Case by case |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Where a field is justified, configuration follows the target. Plastic zone shape needs a 10 mm field and a ten-megapixel-class camera, where 0.01 pixel matching gives 0.1 micrometre; a length curve ran on five megapixels at 10 Hz. With only CMOD or length listed, none of it is used.

| Target | Required | Unnecessary |
|---|---|---|
| CMOD only | Extensometer | Camera, speckle |
| Length trend | Microscopy | High-rate capture |
| Length curve | Five megapixels, 10 Hz | Ten-megapixel-class |
| Zone shape | Ten-megapixel-class, 10 mm | Higher rate |
| Fine gradient | Fine speckle, sub-pixel | Wide coverage |

<a id="english-section-4"></a>

## CMOD only: an extensometer suffices

CMOD is the crack mouth opening, read directly by an extensometer spanning the mouth; steady, cheap and aligned with established practice. Standardised toughness tests use it as a base and derive length and parameters through flexibility. Adding a field buys equipment, calibration and storage without changing the conclusion. If the report never mentions distribution, zone or concentration, CMOD is enough.

| Situation | Means | Reason |
|---|---|---|
| Standard toughness test | Extensometer, load curve | Mature conversion |
| Detect initiation | CMOD knee | Sensitive enough |
| Explain initiation | Full-field DIC | Distribution needed |

<a id="english-section-5"></a>

## Length only: microscopy and flexibility

For length alone, manual microscopy is the old route: one tip reading every 5000 cycles, cheap and quick to learn. Flexibility skips the microscope and infers length from the load-displacement curve. Both suit tests asking only how fast the crack grows. The field wins on curved paths or cycle-by-cycle curves, where an image holds the whole path and tracking removes stop-and-read.

<a id="english-section-6"></a>

## Mild room-temperature gradients

A mild room-temperature gradient is often given a field unnecessarily: strains are modest, the steep rise is absent, or the material is homogeneous with a straight crack and single loading. Contours still look good, but the zone edge moves with threshold, adding little; money is better spent on load accuracy or more specimens. A 1-3 mm gauge tracks strain that varies over millimetres.

| Scene | Extra information | Better spending |
|---|---|---|
| Strain varies over millimetres | Little | Strain gauge |
| Homogeneous, straight crack | Single shape change | Flexibility, microscopy |
| Only failure load wanted | None | Load, displacement sensors |
| Target unrelated to distribution | Zero | Point tools |

<a id="english-section-7"></a>

## Four symptoms of excess configuration

Excess configuration rarely shows at purchase; it surfaces in test design. First, a full-field set is bought and only length is read, the contour never opened. Second, on a standard CT or bend specimen with mature flexibility calibration, speckle, calibration and solving are redone for a J integral flexibility already gives. Third, the field is shrunk for resolution, the zone touches the edge, forcing a switch. Fourth, rate and pixels are maxed for future needs while analysis keeps only the length curve.

| Symptom | Sign | Direction |
|---|---|---|
| Length output only | Contour never opened | Point tools or leaner |
| Full field, standard specimen | Flexibility mature | Keep flexibility reference |
| Field too small | Zone touches edge | Re-choose field |

<a id="english-section-8"></a>

## Rework cost

When a field does not pay, rework costs more than money. Time goes to speckle, calibration, trial capture, solving and checking; a zone leaving the field or flaking speckle means remaking the specimen. Thresholds and smoothing must stay traceable, and checking takes labour. The hidden cost is opportunity: field budget squeezes specimen count, load accuracy or cycles, while fatigue scatter depends on repeats.

<a id="english-section-9"></a>

## Four hard signals for a field

Know also when a field is right. One, the list holds distribution quantities: zone size and shape, concentration factor, near-tip displacement. Two, a gradient rising from 0.2 to above 5 percent within tens of micrometres. Three, geometry or loading beyond the flexibility calibration. Four, a field serving as finite element boundary or model check. Two hits make the investment defensible; one indirect hit suggests proving the point route first.

| Hard signal | Meaning |
|---|---|
| Distribution quantities | Point tools cannot replace |
| Gradient within tens of micrometres | Gauge averaging erases it |
| Beyond calibration | Flexibility assumptions fail |
| Finite element check | Field input needed |

<a id="english-section-10"></a>

## Boundaries of the reverse check

The reverse check has limits. First, only CMOD is needed now, but early failure may need explaining later and missing field data cannot be recovered; keep one full-field specimen beside extensometer tests. Second, with few costly specimens, information per test matters more than saving. Third, the point route assumes a predictable path and stable reading rule; curved paths eat the saving through rework.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List outputs

Write every question the report must answer, separating total quantities from distribution quantities.

### 2. Configure the point route

Choose extensometer, microscopy or flexibility for total quantities, confirm accuracy and the reading interval.

### 3. Decide on a field

Check four hard signals: distribution wanted, steep gradient, geometry beyond calibration, model to check; too few hits keeps the point route.

### 4. Size the field by target

Set field, pixels and sampling by target: five megapixels at 10 Hz for a length curve.

### 5. Keep references and checks

Keep flexibility or point references at key states, fix threshold and smoothing, record the trade-off.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC is honest about its place: not standard equipment for every crack test, but the tool for questions landing on distribution. It offers 0.01 pixel matching and 0.1 micrometre resolution over 10 mm, tens of thousands of points solved together, zone size, shape and concentration from the contour, and the J integral and length curve. Conditions: distribution quantities on the list, speckle, calibration, field and synchronisation ready, and a gradient too steep for a millimetre gauge. Boundaries: for CMOD or length alone, an extensometer or flexibility is more direct and a field is excess configuration; on standard specimens the 5 percent agreement with flexibility is a check, not a requirement.

<a id="english-section-13"></a>

## Frequently asked questions

### With a limited budget, extensometer first or DIC first?

Start from the output list. For CMOD or length, an extensometer and microscopy cost little; for plastic zone or complex loading, a field is direct. Common practice pairs the two.

### Is there a simple screen for whether a field is needed?

Three questions: distribution words in the report, sharp strain change within tens of micrometres, geometry beyond flexibility calibration. Three noes mean point tools suffice; a main-target yes brings the field into play.

### Which tests can run at lower configuration once DIC is at hand?

For CMOD or length trends, use extensometers and microscopy, keeping DIC for spot checks; for cycle curves, drop pixels and frame rate; full field only where shape matters.

<a id="english-section-14"></a>

## Conclusion

Whether crack tip analysis needs DIC is answered by the output list, not the specification sheet. CMOD alone takes an extensometer; length alone takes microscopy and flexibility; a mild gradient over millimetres takes a strain gauge. Plastic zone shape, concentration factor, a rise from 0.2 to above 5 percent within tens of micrometres, or complex-loading parameters need a field. Prove the point route insufficient first; excess configuration costs longer than its price.

<a id="english-section-15"></a>

## References

[Full-field strain measurement at the crack tip](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
