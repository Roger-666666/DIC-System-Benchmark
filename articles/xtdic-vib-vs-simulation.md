# 与理论与仿真对比：相对误差与模态置信因子怎么用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 仿真对照看起来只是把两个频率相减，实际难点在阶次对应、边界条件与判据解读。本文讲相对误差怎么算、±5% 怎么用、模态置信因子怎么看，以及超差之后先查什么。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [仿真对照管什么、不管什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [理论固有频率从哪来](#chinese-section-4)
- [相对误差怎么算怎么读](#chinese-section-5)
- [±5% 判据怎么用](#chinese-section-6)
- [振型相似度与模态置信因子](#chinese-section-7)
- [阶次对应与测点匹配](#chinese-section-8)
- [超出 ±5% 的排查顺序](#chinese-section-9)
- [仿真对照的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把实测结果和仿真摆在一起，是四条验证路径里成本最低的一条，也是最容易做歪的一条。它不需要额外传感器，只需要一份说得过去的模型：用理论公式或有限元（FEM）算出固有频率与振型，再和 DIC 实测值逐阶对比。频率看相对误差，误差落在 ±5% 的合理范围内，通常说明测量可靠；振型看相似度，常用模态置信准则（MAC），数值高表示两者高度相关。两项都过，仿真对照才算完成；只有频率对得上、振型对不上，仍然要往下查。判据给出的是方向，不是结论：误差落在范围里，说明这条链路值得信；落在范围外，正好指出下一步该查哪里。

<a id="chinese-section-2"></a>

## 仿真对照管什么、不管什么

仿真对照能给的结论有限，先弄清它的射程再动手，比算完再解释省事。它擅长判断量级与形态，对阻尼、局部细节和模型里没有的部件，本来就说不出太多。

| 对照内容 | 能回答 | 回答不了 |
|---|---|---|
| 固有频率 | 量级是否吻合 | 阻尼比准不准 |
| 振型 | 形态与节点线 | 局部微损伤的影响 |
| 参考点分量 | 测点响应是否合理 | 结构内部应力 |
| 模态阶次 | 阶次是否对应 | 模型未建的部件 |

还有一层容易被忽略：仿真对照比较的是同一阶模态，而不是同一张图上的两个峰值。模型里的阶次、实测里的阶次，要先按振型与节点线确认，再谈数值大小。否则算出来的误差再小，也可能是巧合。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 对照需求 | 对应能力 | 落到结果上 |
|---|---|---|
| 理论频率对比 | 全场位移时程 | 逐阶相对误差 |
| 振型对比 | 全场振型输出 | 与 FEM 算 MAC |
| 参考点核对 | 多点同步测量 | 参考点分量可比 |
| 阶次确认 | 频域与时域算法 | 节点线与阶次对应 |
| 误差排查 | 原始图像与参数可回溯 | 区分测量与模型问题 |

<a id="chinese-section-4"></a>

## 理论固有频率从哪来

理论固有频率有两个来源：简化解析公式，或 FEM 模态求解。前者快，但梁、板假设把边界与几何理想化了；后者细，但约束位置、连接刚度、材料参数都是人填的。振型是同一个道理，理论振型画在理想几何上，实测振型落在真实测点上，两者对比之前要先把测点坐标对上。取理论值时，最好把假设一并记下来：梁的细长比、板的边界是简支还是固支、模型里连接件是刚性还是弹性。实测与理论出现分歧时，先看哪一条假设在真实结构里不成立，往往比反复核对公式更快找到原因。

<a id="chinese-section-5"></a>

## 相对误差怎么算怎么读

相对误差的算法很直白：实测频率减理论频率取绝对值，再除以理论频率。读结果时看两件事：误差的符号与各阶的分布。多阶都偏高，多半是约束或材料刚度填硬了；各阶有高有低，更像阶次错配或局部模态干扰。

| 现象 | 可能原因 | 先查什么 |
|---|---|---|
| 各阶普遍偏高 | 模型刚度偏大 | 约束与材料参数 |
| 各阶普遍偏低 | 模型偏柔或质量偏大 | 密度与支承刚度 |
| 单阶误差突出 | 阶次错配或局部模态 | 振型与节点线 |
| 误差随阶次增大 | 网格与细节不足 | 网格密度与连接 |

遇到多阶误差分布，不妨画一张逐阶误差表，把实测值、理论值、相对误差与 MAC 并排列出。表上看不清的趋势，单看某一个数字很难发现。误差符号一致、随阶次缓慢变化，是模型刚度整体偏差的典型特征；忽正忽负，则更像阶次或测点出了问题。

<a id="chinese-section-6"></a>

## ±5% 判据怎么用

±5% 是常用的合理范围参照，不是及格线。它背后的逻辑是：试验与模型各有误差，量级差在 5% 以内，说明两者描述的是同一个结构；超出之后，要么模型有问题，要么测量有问题。要注意有限元边界条件简化本身就会造成典型频率偏差，＞5% 并不少见，所以超差时先别怀疑相机。把 ±5% 当参照而不是门槛，有两个现实原因：其一，理论模型本身有理想化，边界条件、连接刚度、材料参数都会让频率偏移；其二，DIC 测的是表面振动，真实结构的局部柔度与模型网格不完全等价。两项叠加，频率差几个百分点属于正常现象。

<a id="chinese-section-7"></a>

## 振型相似度与模态置信因子

模态置信准则（MAC）把两条振型向量放在一起算相关度，结果反映形态是否一致。实测振型对 FEM 振型可以用，两次实测之间也可以用。MAC 高说明形态对得上，但它对频率不敏感：频率差一截，振型有时仍然很像；反过来，频率对上了，节点线错位也会让 MAC 掉下来。MAC 还有一个常被忽视的用途：拿它检查同一套试验内部的振型是否稳定。同一阶振型在重复测量之间 MAC 明显下降，说明测点匹配、照明或激励条件在两次之间发生了变化，这时候拿它去和 FEM 对比，结果也站不住。

| 对比 | 看什么 | 说明 |
|---|---|---|
| 实测对 FEM | 同阶振型算 MAC | 形态是否一致 |
| 实测对实测 | 重复或不同工况 | 振型是否稳定 |
| 频率与 MAC 同看 | 两项都过 | 结论才完整 |
| 模态阶次 | 先对阶再算 MAC | 错阶会给出无意义低值 |

<a id="chinese-section-8"></a>

## 阶次对应与测点匹配

阶次对应是仿真对照里最容易翻车的一步。实测按频率排序，模型也按频率排序，看似一一对应，遇到密集模态或局部模态就容易错位。做法是先看频率接近程度，再看 MAC，必要时用节点线位置确认；只取模型上真实存在的测点，悬空的参考点不要硬凑。密集模态尤其考验这一步。两阶频率靠得很近时，实测与模型都可能给出两条相近的峰，单看频率分不清谁是谁；把两条振型分别算 MAC，往往能看出哪一对才是真正对应的。测点数量不足时，阶次判断要更保守。

<a id="chinese-section-9"></a>

## 超出 ±5% 的排查顺序

超出 ±5% 之后按顺序排查，比一上来重做试验省时间。先确认阶次对不对，再查边界条件与支承刚度，然后看材料参数与质量密度，最后才怀疑测点坐标、标定、同步与散斑。每排除一项，记下改动的参数与误差变化，这些记录本身就是不确定性评估的素材。排查顺序背后的原则是：先动模型，再动测量。模型改一处、重算一次的成本，通常低于重做一轮高速采集；即使最后证实是测量问题，前面的排查也帮你排除了模型因素，结论更扎实。

| 顺序 | 检查项 | 典型表现 |
|---|---|---|
| 1 | 阶次对应 | 单阶 MAC 偏低 |
| 2 | 边界与支承 | 多阶同向偏移 |
| 3 | 材料与密度 | 误差随阶次增大 |
| 4 | 测点坐标 | 振型局部错位 |
| 5 | 标定与同步 | 时程与相位异常 |

<a id="chinese-section-10"></a>

## 仿真对照的边界

仿真对照有明确的边界：它验证的是模型与实测在模态层面的吻合，不验证模型内部应力，也不验证模型里没建的部件。模型结构选错了，参数调得再准也只是把错误拟合得更漂亮。表面测点与实体网格之间的差异，也要在对比前说明。所以仿真对照的结论要写清楚前提：对比的是哪几阶、模型做了哪些简化、测点覆盖了哪些区域。只报一句「与仿真吻合」，读者无法判断这个吻合有多大的含金量；写清前提，后面的人才知道能不能复用这份结论。

| 边界 | 含义 | 后果 |
|---|---|---|
| 模型结构 | 简化假设是否成立 | 参数再准也救不回 |
| 表面数据 | DIC 只测表面 | 内部模态对不上 |
| 未建部件 | 附件与连接被忽略 | 局部模态缺失 |
| 阻尼 | 模型阻尼难填准 | 阻尼对比参考价值低 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 取理论与仿真值

用简化公式或 FEM 算出各阶固有频率与振型，记录约束与材料参数。

### 2. 对齐测点与阶次

把实测测点坐标映射到模型节点，先按频率粗排阶次。

### 3. 采集并识别

按远高于目标频率的帧率采集，提取频率、阻尼比与全场振型。

### 4. 算误差与相似度

逐阶算相对误差与 MAC，频率与振型两项并列对照。

### 5. 排查并记录

超差项按顺序检查阶次、边界与材料，把改动与误差变化记下来。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

放到仿真对照这件事上看，XTDIC 三维全场应变测量系统的作用是把实测一侧补齐：高帧率相机记录振动，亚像素算法给出位移，频域与时域算法提取固有频率与全场振型，再与 FEM 振型逐点算 MAC。成立条件有三条：模型边界与试验支承对得上；测点坐标与模型节点能一一对应；帧率覆盖目标模态频率上限，散斑与照明在短曝光下可用。

边界同样要讲清：模型结构本身不可信时，实测数据再密也只能暴露差异，不能替模型做决定；只想要某一阶频率、不做振型对比时，少量加速度计足够，全场配置不必要；视场铺得过大导致测点间距过粗，MAC 会因为空间分辨率不足而偏低，这种对比意义有限。换句话说，这套配置适合需要振型细节的仿真对照，不适合只求一个频率数字的场合。

<a id="chinese-section-13"></a>

## 常见问答

### ±5% 是硬性及格线吗？

不是。它是判断量级的常用参照，±5% 内通常说明测量可靠，超出则提示要么模型边界有简化，要么测量链路有偏差。有限元边界条件简化本身就可能带来 ＞5% 的偏差，所以要看多阶表现，而不是只盯单阶。

### MAC 多高算相关？

没有统一门槛，要看测点密度与对比对象。高 MAC 表示两条振型形态高度相关；若 MAC 偏低但频率吻合，先查阶次对应与节点线；若 MAC 高而频率偏差大，说明形态像但不是同一阶。

### 为什么要先对阶次再算 MAC？

MAC 比较的是两条向量的形态，错阶对比也能算出数值，只是没有意义。先把频率排序、节点线与模态指示函数几种线索合起来定阶，再算相似度，结果才可解释。

<a id="chinese-section-14"></a>

## 结语

仿真对照的价值，在于用较低成本给实测结果一个独立参照。相对误差看量级，±5% 是常用参照而非硬门槛，MAC 看形态，两者一起用才能既对得上频率又对得上振型。超差时按阶次、边界、材料、测点、测量的顺序查，比反复重测有效。模型本身不可信时，这门对照也要打折扣。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术用于振动模态分析如何进行可靠性验证?](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Comparison with theory and simulation: how to use relative error and the modal assurance criterion

## Contents

- [Executive answer](#english-section-1)
- [What simulation comparison covers and misses](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where theoretical frequencies come from](#english-section-4)
- [Computing and reading relative error](#english-section-5)
- [How to use the ±5% criterion](#english-section-6)
- [Mode-shape similarity and the modal assurance criterion](#english-section-7)
- [Order matching and measurement point mapping](#english-section-8)
- [Troubleshooting above ±5%](#english-section-9)
- [Boundaries of simulation comparison](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Simulation comparison is the cheapest of the four validation paths and the easiest to get wrong. No extra sensors are needed, only a reasonable model: theoretical formulas or finite element (FEM) analysis give natural frequencies and mode shapes, which are set against DIC values order by order. Frequencies are judged by relative error, with values inside a reasonable range such as ±5% usually indicating reliable measurement. Shapes are judged by similarity, commonly the modal assurance criterion (MAC), where a high value means strong correlation. Both must pass; matching frequency alone with a mismatched shape still needs investigation.

<a id="english-section-2"></a>

## What simulation comparison covers and misses

Know the range before running the numbers. Simulation comparison judges magnitude and form; damping, local detail and parts absent from the model are beyond it.

| Item | Answers | Cannot answer |
|---|---|---|
| Natural frequency | Whether magnitude agrees | Whether damping is accurate |
| Mode shape | Form and node lines | Effect of local minor damage |
| Reference component | Whether point response is plausible | Internal stress |
| Mode order | Whether orders correspond | Unmodelled components |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Comparison need | Capability | Output |
|---|---|---|
| Theoretical frequency comparison | Full-field displacement history | Order-by-order relative error |
| Shape comparison | Full-field mode shapes | MAC against FEM |
| Reference point check | Multi-point synchronous capture | Comparable reference components |
| Order confirmation | Frequency and time-domain algorithms | Node lines and matched orders |
| Error diagnosis | Traceable images and parameters | Separate measurement from model issues |

<a id="english-section-4"></a>

## Where theoretical frequencies come from

Theoretical frequencies come from simplified analytical formulas or FEM modal solution. Formulas are fast but idealise boundaries and geometry; FEM is detailed, yet constraint positions, joint stiffness and material parameters are all user input. The same holds for mode shapes: theoretical shapes live on ideal geometry while measured shapes sit on real points, so coordinates are aligned before comparison.

<a id="english-section-5"></a>

## Computing and reading relative error

Relative error is simple: subtract theoretical from measured frequency, take the absolute value and divide by the theoretical value. Read two things: the sign of the error and its distribution across orders. If several orders run high, constraints or material stiffness are set too stiff; mixed signs suggest order mismatch or local modes.

| Symptom | Likely cause | Check first |
|---|---|---|
| All orders high | Model too stiff | Constraints and material data |
| All orders low | Model too soft or heavy | Density and support stiffness |
| One order stands out | Order mismatch or local mode | Shape and node lines |
| Error grows with order | Grid and detail insufficient | Mesh density and joints |

<a id="english-section-6"></a>

## How to use the ±5% criterion

±5% is a common reference range, not a pass line. Test and model each carry error; agreement within 5% suggests both describe the same structure, while a larger gap points to a model or measurement problem. Simplified finite element boundary conditions alone commonly produce frequency deviations above 5%, so do not blame the camera first.

<a id="english-section-7"></a>

## Mode-shape similarity and the modal assurance criterion

MAC correlates two mode-shape vectors and reflects whether their form agrees. It applies between measured and FEM shapes, and between measurements. A high MAC means the forms match, but it is insensitive to frequency: shapes can still look alike when frequencies differ, and matching frequencies with displaced node lines can pull MAC down.

| Comparison | What to read | Meaning |
|---|---|---|
| Measured versus FEM | MAC of matching orders | Whether form agrees |
| Measured versus measured | Repeats or different conditions | Whether shapes are stable |
| Frequency and MAC together | Both pass | Complete conclusion |
| Mode order | Match orders before MAC | Mismatched orders give meaningless low values |

<a id="english-section-8"></a>

## Order matching and measurement point mapping

Order matching is where simulation comparison most often slips. Measured and model modes are both sorted by frequency, which looks one-to-one until closely spaced or local modes appear. Check frequency proximity first, then MAC, then node lines if needed; use only points that exist in the model and do not force unpaired points.

<a id="english-section-9"></a>

## Troubleshooting above ±5%

Above ±5%, follow a sequence instead of repeating the test. Confirm orders first, then boundary conditions and support stiffness, then material parameters and density, and only then point coordinates, calibration, synchronisation and speckle. Record each parameter change and its effect on error; those records feed uncertainty assessment.

| Step | Check | Typical sign |
|---|---|---|
| 1 | Order matching | Low MAC on one order |
| 2 | Boundaries and supports | Several orders shift together |
| 3 | Material and density | Error grows with order |
| 4 | Point coordinates | Local shape distortion |
| 5 | Calibration and sync | History and phase anomalies |

<a id="english-section-10"></a>

## Boundaries of simulation comparison

Simulation comparison verifies modal agreement between model and measurement; it does not verify internal stress or parts absent from the model. If the model structure is wrong, tuning parameters only fits the error more neatly. Differences between surface points and solid mesh elements should also be stated before comparison.

| Boundary | Meaning | Consequence |
|---|---|---|
| Model structure | Whether assumptions hold | Parameters cannot rescue it |
| Surface data | DIC measures the surface only | Internal modes disagree |
| Unmodelled parts | Attachments and joints omitted | Local modes missing |
| Damping | Hard to populate in models | Damping comparison of limited value |

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Obtain theoretical and simulated values

Compute natural frequencies and mode shapes from formulas or FEM, recording constraints and material data.

### 2. Align points and orders

Map measured coordinates to model nodes and sort orders roughly by frequency.

### 3. Capture and identify

Capture well above the target frequency and extract frequency, damping and full-field shapes.

### 4. Compute error and similarity

Calculate relative error and MAC per order, reading frequency and shape together.

### 5. Diagnose and record

Check orders, boundaries and materials in sequence, logging changes and error shifts.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For simulation comparison, the XTDIC 3D full-field strain measurement system completes the measured side: a high-frame-rate camera records vibration, sub-pixel matching yields displacement, algorithms extract frequencies and full-field shapes, and MAC is computed point by point against FEM shapes. Three conditions apply: model boundaries match test supports; measured coordinates map to model nodes; and frame rate covers the upper limit of the target modal frequency with usable speckle and lighting at short exposure.

The boundary also matters: when the model structure is unreliable, dense data can expose differences but cannot decide for the model; when only one frequency matters and shapes are not compared, a few accelerometers suffice and the full-field setup is unnecessary; and an oversized field of view coarsens point spacing, lowering MAC through poor spatial resolution and weakening the comparison.

<a id="english-section-13"></a>

## Frequently asked questions

### Is ±5% a hard pass line?

No. It is a common reference for magnitude; within ±5% measurement is usually reliable, while a larger gap suggests simplified model boundaries or a measurement deviation. Boundary simplification alone can produce deviations above 5%, so read several orders rather than a single one.

### How high should MAC be?

No universal threshold; it depends on point density and the reference. High MAC means strong shape correlation. If MAC is low but frequency agrees, check order matching and node lines; if MAC is high but frequency differs, the forms resemble each other without being the same order.

### Why match orders before computing MAC?

MAC compares vector form, and mismatched orders still give a number, just not a meaningful one. Combine frequency sorting, node lines and indicator functions to fix orders first.

<a id="english-section-14"></a>

## Conclusion

Simulation comparison gives measured results an independent reference at low cost. Relative error reads magnitude, with ±5% a common reference rather than a hard threshold; MAC reads form; together they confirm both frequency and shape. When results drift, check orders, boundaries, materials, points and measurement in that sequence before retesting. If the model itself is doubtful, this comparison loses weight.

<a id="english-section-15"></a>

## References

[DIC modal analysis reliability validation](https://www.xtop3d.com/faqdetail/mtfxyz.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
