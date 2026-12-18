# 几十微米内 0.2% 到 5%：高应变梯度与塑性区形状怎么读

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 应变从 0.2% 爬到 5% 以上，只隔几十微米。这段梯度决定塑性区多大、什么形状、集中系数多少。本文讲清读梯度需要什么条件，也讲清楚什么时候不值得为它配一套全场。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [梯度的量级：几十微米里翻了二十几倍](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [塑性区尺寸：0.2 mm 是怎么量出来的](#chinese-section-4)
- [形状演化：从圆形到心形](#chinese-section-5)
- [应变集中系数怎么算](#chinese-section-6)
- [云图读数容易踩的三个坑](#chinese-section-7)
- [案例：CT 试样塑性区的完整过程](#chinese-section-8)
- [读准梯度需要的前置条件](#chinese-section-9)
- [边界：云图给的终究是表面场](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把 0.2% 和 5% 放在同一个视场里看，真正难读的是中间那几十微米的过渡段。尖端场在理论上有奇异性，进入塑性后不再奇异，但金属疲劳裂纹扩展中，几十微米内应变还能从 0.2% 急剧升到 5% 以上。要读住这段，三件事得同时成立：位移分辨到 0.1 微米量级，测点密到能铺进几十微米，输出的是分布而非平均值。DIC 把 0.01 像素匹配、10 mm 视场、数万个测点接起来，云图直接量出塑性区尺寸、形状与应变集中系数。梯度没这么陡、只问裂没裂时，这套配置就不必上。

<a id="chinese-section-2"></a>

## 梯度的量级：几十微米里翻了二十几倍

金属疲劳裂纹扩展实验里，裂纹尖端前方几十微米内，应变从 0.2% 升到 5% 以上，跨过这段距离翻出二十几倍。应变片标距 1–3 mm，一栅盖过去，读到的是陡升段和远场一起平均的值。

| 距离区间 | 应变水平 | 变化幅度 | 单点手段表现 |
|---|---|---|---|
| 尖端前方几十微米 | 0.2% 到 5% 以上 | 二十几倍陡升 | 应变片只给平均 |
| 标距覆盖区 | 1–3 mm 内平均 | 梯度被抹平 | 峰值严重低估 |
| 远场 | 明显更低 | 平缓 | 能测准但信息少 |

梯度还有个后果：塑性区边界由应变等值线决定，等值线在哪闭合，塑性区就在哪收口。平均把等值线外推、压扁，形状跟着失真。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置对应 | 落到结果上 |
|---|---|---|
| 分辨几十微米陡升 | 视场 10 mm 量级 | 单像素尺寸足够小 |
| 微米级位移灵敏度 | 亚像素匹配 0.01 像素 | 0.1 微米位移分辨率 |
| 铺满梯度的测点 | 数万个测点同时解算 | 连续应变云图 |
| 捕捉早期小塑性区 | 千万像素级相机 | 0.2 mm 尺寸可读出 |
| 定量形状与集中系数 | 全场云图后处理 | 尺寸、形状、系数 |

配置的核心矛盾是视场与分辨率。视场放到 10 mm 量级配千万像素级相机，单像素对应的实际尺寸才够小，0.01 像素匹配才落成 0.1 微米位移；视场再大，同样的像素摊薄，陡升段会被重新平均。测点密度同理：数万个点铺在视场里，过渡段才有足够的点连成等值线。想抓 0.2 mm 的早期塑性区，空间分辨率还要明显小于它。

<a id="chinese-section-4"></a>

## 塑性区尺寸：0.2 mm 是怎么量出来的

塑性区尺寸是最直观的量化结果：云图上高应变区从尖端向前延伸多远、两侧张开多宽，直接量。案例里扩展初期塑性区只有 0.2 mm，比应变片栅长小得多，单点连「有没有」都回答不了。读法有讲究：先定应变阈值，再取外轮廓量长宽，得到该载荷步的瞬时尺寸；换载荷步重复，就是尺寸随载荷或循环数的曲线。误差主要来自阈值与平滑，阈值要固定，比较才成立。

| 读数项 | 怎么取 | 常见误差源 |
|---|---|---|
| 长度 | 沿扩展方向量外缘 | 阈值不统一 |
| 宽度 | 垂直裂纹面量两侧 | 云图过度平滑 |
| 面积 | 轮廓包围的范围 | 散斑局部失效 |
| 演化 | 各载荷步重复量 | 载荷步不同步 |

<a id="chinese-section-5"></a>

## 形状演化：从圆形到心形

尺寸之外，形状也在变。案例中塑性区从圆形演化为心形：初期只在尖端前方形成一小片近似圆形的区域；随裂纹扩展向两侧张开，中间沿裂纹面凹进去，轮廓像颗心。这对应尖端前方约束的改变，也是扩展由初期走向较稳态的直观信号。单点方法给不出形状，只能报告某处应变在涨；应变片更看不出「圆」还是「心」。看形状还要盯住视场边界：塑性区贴近边缘，轮廓被裁，判断就不成立。

| 阶段 | 云图形态 | 读数要点 |
|---|---|---|
| 扩展初期 | 尖端前方小范围圆形 | 尺寸约 0.2 mm |
| 扩展中段 | 向两侧张开，前缘外凸 | 看长宽比变化 |
| 后段 | 沿裂纹面内凹，呈心形 | 确认轮廓闭合 |
| 判读边界 | 贴近视场边缘会被裁 | 重设视场后复测 |

<a id="chinese-section-6"></a>

## 应变集中系数怎么算

应变集中系数衡量尖端比远场激烈多少：尖端峰值应变除以远场名义应变。听着简单，前提是有峰值。应变片跨 1–3 mm 平均，峰值被削平，代进公式得到偏低的系数，容易误判安全裕度。DIC 的取值要固定位置和时刻：尖端前方同一距离处取峰，远场取同一载荷步的名义值，两者相除；不同载荷步各算一次，就看得出系数随塑性区怎么变。峰值点易受噪声影响，通常在峰值附近取小范围平均，并写明取点规则。

| 量 | 取法 | 前提 |
|---|---|---|
| 尖端峰值应变 | 尖端前方固定距离取峰 | 云图分辨出峰值 |
| 远场名义应变 | 同一载荷步远场取 | 远场不受裂纹影响 |
| 集中系数 | 两者相除 | 取点规则固定 |
| 演化曲线 | 各载荷步重复计算 | 载荷同步到位 |

<a id="chinese-section-7"></a>

## 云图读数容易踩的三个坑

第一是平滑过度。后处理为了云图好看会加大平滑窗口，峰值被抹低，陡升段被拉长，看起来梯度变缓，其实是滤波造成的。第二是子区尺寸。子区太大，匹配稳但空间细节丢；太小，噪声上来。第三是把颜色当数值。色标是映射，不同载荷步如果自动缩放色标，同一颜色代表的应变并不一样，跨帧比较前要锁定色标范围。三件事都不涉及硬件，却直接决定读出来的梯度是真是假；出完云图先检查这三项，比事后争论数据可不可信省事。

<a id="chinese-section-8"></a>

## 案例：CT 试样塑性区的完整过程

7075 铝合金紧凑拉伸（CT）试样的疲劳裂纹扩展试验把这条路走通了。传统方法每 5000 次循环用显微镜人工读一次；3D-DIC 用五百万像素相机、10 Hz 采样，逐循环记录尖端位置并输出前方应变分布。初期塑性区仅 0.2 mm，应变片栅长 1–3 mm，分辨不出这么小的区域。DIC 云图记录了塑性区由圆形向心形的演化过程，同时给出尖端几十微米内 0.2% 到 5% 以上的应变梯度；由同一批位移场算出的 J 积分与标准柔度法吻合在 5% 以内。

| 项目 | 数值 | 读出的信息 |
|---|---|---|
| 采集 | 五百万像素，10 Hz | 3D-DIC 逐循环 |
| 早期塑性区 | 0.2 mm | 单点分辨不了 |
| 形状演化 | 圆形到心形 | 云图完整记录 |
| 梯度量级 | 0.2% 到 5% 以上 | 几十微米内陡升 |
| J 积分 | 吻合 5% 以内 | 对照标准柔度法 |

<a id="chinese-section-9"></a>

## 读准梯度需要的前置条件

梯度越陡，对前置条件越挑。散斑要细：几十微米里要有足够多的特征供匹配，散斑粗过这段距离，算法只能给出大致均值。标定要稳：0.1 微米的位移分辨率靠标定兑现，漂一下就全盘偏移。视场与像素要匹配，留出塑性区张开的余量。采集要与载荷同步：载荷没对齐，同一应变值对应的状态就说不清。

| 前提 | 要求 | 不满足的后果 |
|---|---|---|
| 散斑尺度 | 特征细于目标过渡段 | 陡升段匹配成大色块 |
| 标定 | 视场与畸变稳定 | 0.1 微米分辨率失真 |
| 视场余量 | 覆盖塑性区张开范围 | 轮廓被裁，形状失效 |
| 同步 | 图像与载荷对齐 | 梯度对应载荷说不清 |

<a id="chinese-section-10"></a>

## 边界：云图给的终究是表面场

云图终究是表面应变场。塑性区在厚度方向怎么分布、内部应力三轴度多高，表面云图读不出来；内部若有缺口或分层，表面看到的只是它投下的畸变。阈值带主观性，换个阈值，0.2 mm 这个读数就可能上下浮动，所以尺寸宜给区间和取法。视场与分辨率互相牵制，想看全塑性区就得放视场，陡升段跟着变粗。云图是位移场求导和平滑后的结果，别把光滑当成精确。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定梯度与量程

先估尖端应变大致落在 0.2% 到 5% 以上哪一段，据此选视场与镜头，留出塑性区张开的余量。

### 2. 制细散斑

在尖端区域做尺度细于目标过渡段的散斑，检查对比度，确认加载中不脱落、不过曝。

### 3. 标定与布光

完成视场与畸变标定，固定相机与试件，布稳定照明，记录参考图像。

### 4. 同步采集

按试验节奏设定采样，把图像时间戳与载荷、循环数对齐，必要时启用裂纹尖端识别。

### 5. 定阈值读云图

解算位移应变场，固定阈值与平滑参数，提取塑性区尺寸、形状和集中系数，注明取点规则。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这类梯度读数里的位置，是把单点上的陡升段变成可量的分布：0.01 像素亚像素匹配，10 mm 视场下 0.1 微米位移分辨率，数万个测点同时解算，塑性区尺寸、形状和应变集中系数从云图上直接读。成立条件：散斑细到覆盖几十微米的过渡段，标定稳定，视场留出塑性区扩展余量，阈值与平滑参数固定。边界：云图是表面场，厚度方向分布与内部三轴度读不到；阈值选取带人为因素，尺寸宜给区间；视场放大能看全塑性区，却牺牲陡升段的分辨率。什么时候不划算：梯度平缓、只需判断裂纹是否扩展、或只关心最终裂纹长度时，上全场读形状属于配置过剩，应变片加显微镜更直接；只有确实要回答塑性区多大、什么形状、集中系数多少，这套配置才花得值。

<a id="chinese-section-13"></a>

## 常见问答

### 几十微米的陡升段，测点要布多密才抓得住？

靠的是散斑与子区尺寸，不只是点间距。数万个测点铺在视场里，过渡段内仍要有多个匹配窗口，等值线才连得顺；散斑特征若比这段距离还粗，再密的点也只是把平均值画得更好看。

### 塑性区从圆形变心形，这个形状变化能说明什么？

说明尖端前方的约束变了：初期局限在尖端前方一小片，近似圆形；继续扩展后向两侧张开、沿裂纹面内凹，成了心形。这个转折对应扩展由初期走向较稳态，配合尺寸曲线看更有判断力。

### 应变集中系数能直接当断裂判据吗？

不能直接当。它依赖峰值取点规则、阈值和远场位置，换了设置数值会变；更适合做同一试件、同一套设置下的相对比较，比如看系数随载荷或循环数怎么涨。真要判失稳，还得配合 J 积分、应力强度因子或标准方法。

<a id="chinese-section-14"></a>

## 结语

0.2% 到 5% 以上，中间只隔几十微米，这就是裂纹尖端梯度难读的根源。单点测量把这段平均掉，曲线看着平滑，信息已经丢在标距里；DIC 把它铺成数万个点的云图，塑性区尺寸、圆形到心形的演化、应变集中系数才有得谈。梯度陡也有代价：散斑、标定、子区、阈值一样松不得。先确认自己真的需要读这段梯度，再决定要不要上这套配置。

<a id="chinese-section-15"></a>

## 参考资料

[传统方法之困—DIC 技术破解裂纹尖端全场应变测量难题](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# From 0.2 to 5 percent within tens of micrometres: reading steep strain gradients and plastic zone shape

## Contents

- [Executive answer](#english-section-1)
- [A twenty-fold rise over tens of micrometres](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Plastic zone size: how 0.2 mm is measured](#english-section-4)
- [Shape evolution: round to heart shaped](#english-section-5)
- [Calculating the strain concentration factor](#english-section-6)
- [Three traps in reading a contour](#english-section-7)
- [Case: plastic zone evolution in a CT specimen](#english-section-8)
- [Preconditions for reading the gradient](#english-section-9)
- [Boundaries: a contour is still a surface field](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Put 0.2 percent and 5 percent in one view and the hard part is the transition, tens of micrometres long. The tip field is singular before yielding and stays steep after. Reading it needs 0.1 micrometre sensitivity, enough points inside the rise, and a distribution, not an average. DIC combines 0.01 pixel matching, a 10 mm field and tens of thousands of points.

<a id="english-section-2"></a>

## A twenty-fold rise over tens of micrometres

In metal fatigue tests, strain ahead of the tip rises from 0.2 percent to above 5 percent within tens of micrometres, over twenty times. A 1-3 mm gauge spans it and averages with the far field.

| Range | Strain level | Change | Point tools |
|---|---|---|---|
| Tens of micrometres ahead | 0.2 to above 5 percent | Twenty-fold rise | Gauge returns average |
| Gauge footprint | Averaged over 1-3 mm | Gradient flattened | Peak underestimated |
| Far field | Clearly lower | Gradual | Accurate, uninformative |

The gradient also sets the plastic zone boundary; averaging pushes the strain contour outward and distorts the shape.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Resolve a steep rise | Field around 10 mm | Pixel footprint small enough |
| Micrometre sensitivity | 0.01 pixel matching | 0.1 micrometre resolution |
| Points inside the gradient | Tens of thousands solved together | Continuous contour |
| Early small zone | Ten-megapixel-class camera | 0.2 mm readable |
| Shape and concentration | Contour post-processing | Size, shape, factor |

The core tension is field against resolution. A 10 mm field with a ten-megapixel-class camera makes 0.01 pixel matching worth 0.1 micrometre; wider fields average the rise again. Tens of thousands of points sample the transition, and a 0.2 mm zone needs resolution well below its size.

<a id="english-section-4"></a>

## Plastic zone size: how 0.2 mm is measured

Plastic zone size is the most direct quantity: a contour shows how far the high-strain region extends ahead of the tip and how wide it opens. In the case below the early zone was only 0.2 mm, beyond point tools. Fix a threshold, trace the outer contour and measure length and width per load step.

| Reading | Method | Typical error source |
|---|---|---|
| Length | Outer edge along growth direction | Inconsistent threshold |
| Width | Outer edge on both sides | Over-smoothing |
| Area | Region inside the contour | Local speckle loss |
| Evolution | Repeat at each load step | Unsynchronised load step |

<a id="english-section-5"></a>

## Shape evolution: round to heart shaped

Shape changes too. The zone evolves from round to heart shaped: a small near-circular patch ahead of the tip early on, opening to both sides and turning concave along the crack face later. That turn reflects changed constraint and marks the shift to steadier growth. A point cannot report shape, nor can a clipped contour.

| Stage | Contour form | Reading point |
|---|---|---|
| Early growth | Small round patch ahead | Size about 0.2 mm |
| Mid growth | Opens sideways, front bulges | Aspect ratio change |
| Late growth | Concave along crack face | Confirm closed outline |
| Reading limit | Clipped near frame edge | Re-measure with wider field |

<a id="english-section-6"></a>

## Calculating the strain concentration factor

The concentration factor compares tip severity with the far field: peak tip strain divided by nominal far-field strain. It needs a peak. A gauge averaging over 1-3 mm flattens the peak and returns a lower factor, making a material look safer than it is. With DIC, fix the offset ahead of the tip, far-field location and load step.

| Quantity | Sampling | Premise |
|---|---|---|
| Peak tip strain | Fixed distance ahead of tip | Contour resolves the peak |
| Nominal strain | Far field, same load step | Far field unaffected |
| Factor | Peak divided by nominal | Sampling rule fixed |
| Evolution | Repeat each load step | Load synchronised |

<a id="english-section-7"></a>

## Three traps in reading a contour

Three traps sit between the field and a trustworthy gradient. Over-smoothing lowers peaks and stretches the steep segment, making a gradient look gentler. Subset size trades stability against detail. Colour scales are mappings: automatic rescaling makes one colour mean different strains, so lock the range.

<a id="english-section-8"></a>

## Case: plastic zone evolution in a CT specimen

In a 7075 aluminium compact tension fatigue test, microscopy read crack length every 5000 cycles while 3D-DIC (five-megapixel camera, 10 Hz) recorded tip position each cycle. The early zone was only 0.2 mm, below the 1-3 mm gauge length. DIC captured the round-to-heart evolution and the 0.2 to above 5 percent gradient; its J integral matched the standard method within 5 percent.

| Item | Value | Information |
|---|---|---|
| Acquisition | Five-megapixel, 10 Hz | Cycle-by-cycle 3D-DIC |
| Early zone | 0.2 mm | Below point resolution |
| Shape | Round to heart shaped | Fully recorded |
| Gradient | 0.2 to above 5 percent | Rise over tens of micrometres |
| J integral | Within 5 percent | Against standard method |

<a id="english-section-9"></a>

## Preconditions for reading the gradient

A steeper gradient is pickier. Speckle must be fine, or the segment becomes one patch across tens of micrometres. Calibration must hold, since 0.1 micrometre sensitivity depends on it. The field needs zone margin, and frames must align with load.

| Precondition | Requirement | If missed |
|---|---|---|
| Speckle scale | Features finer than transition | Segment matched as one patch |
| Calibration | Stable field and distortion | 0.1 micrometre distorted |
| Field margin | Covers zone opening | Outline clipped |
| Synchronisation | Images aligned with load | Load state unclear |

<a id="english-section-10"></a>

## Boundaries: a contour is still a surface field

A contour is still a surface field. Through-thickness distribution and interior triaxiality are invisible, and an internal notch projects only a distortion. Threshold choice is subjective, so a reported 0.2 mm deserves a range. Field and resolution trade off, and smoothing makes the contour processed, not photographic.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Set gradient and range

Estimate whether tip strain falls around 0.2 to above 5 percent, then choose field and lens with zone margin.

### 2. Make fine speckle

Apply speckle finer than the transition segment and check contrast, flaking and overexposure.

### 3. Calibrate and light

Calibrate field and distortion, fix camera and specimen, and record a reference image in stable light.

### 4. Capture with synchronisation

Set sampling to the test rhythm, align timestamps with load and cycles, and enable tip recognition.

### 5. Fix thresholds and read

Solve the field, fix threshold and smoothing, extract zone size, shape and concentration factor, and state sampling.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns the steep segment into a measurable distribution: 0.01 pixel matching, 0.1 micrometre resolution over 10 mm and tens of thousands of points solved together yield plastic zone size, shape and concentration factor. Conditions are fine-enough speckle for tens of micrometres, stable calibration, zone margin, and fixed threshold and smoothing. Boundaries are surface-only data, invisible interior fields, subjective thresholds and the field-resolution trade-off. For gentle gradients or growth detection alone, a full field is excess configuration; it pays when size, shape and concentration factor are the questions.

<a id="english-section-13"></a>

## Frequently asked questions

### How densely must points be placed to catch tens of micrometres?

Density works through speckle and subset size, not point spacing alone. Tens of thousands of points still need several matching windows inside tens of micrometres; coarser speckle only smooths an average.

### What does the round-to-heart change indicate?

It indicates changed constraint ahead of the tip: a small round patch early on, then sideways opening and concavity along the crack face. The turn marks the shift to steadier growth.

### Can the concentration factor serve as a fracture criterion?

Not directly. It depends on peak sampling, threshold and far-field location, so the number moves with settings; it suits relative comparison under one rule. A stability call still needs the J integral or a standard method.

<a id="english-section-14"></a>

## Conclusion

0.2 percent and above 5 percent sit tens of micrometres apart, the root of the difficulty. A point tool averages the segment away; DIC spreads it into tens of thousands of points, where zone size, round-to-heart evolution and concentration factor can be discussed. A steep gradient also demands fine speckle, stable calibration, suitable subsets and fixed thresholds.

<a id="english-section-15"></a>

## References

[Where traditional methods fail: full-field strain measurement at the crack tip](https://www.xtop3d.com/faqdetail/jdlwcld.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
