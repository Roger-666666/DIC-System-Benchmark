# 薄壁柔性桨叶的散斑与跟踪：掉斑、模糊与丢点怎么压

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 薄壁柔性桨叶不能贴传感器，只能靠表面散斑被相机追。散斑掉了、图像糊了、点丢了，数据就断。这篇专讲这三件事怎么压。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [薄壁桨叶为什么不能用贴片](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [散斑三要素：颗粒、对比度、附着](#chinese-section-4)
- [掉斑：从局部脱落到数据断档](#chinese-section-5)
- [运动模糊：快门、帧率与转速的账](#chinese-section-6)
- [丢点的三类成因与区分](#chinese-section-7)
- [鲁棒匹配：能接回什么、接不回什么](#chinese-section-8)
- [重复采样与统计平均](#chinese-section-9)
- [边界：散斑与跟踪做不稳的条件](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

薄壁柔性桨叶是旋翼测量的硬骨头：表面不能贴传感器，贴了会改局部刚度与气动外形；转速一高，大形变和运动模糊又一起来。DIC 走非接触路线，保留原始力学边界，靠鲁棒散斑匹配追踪旋转中的瞬态运动，同步给出叶根至叶尖的位移与转角分布。能不能测成，卡在三件事上：散斑的颗粒尺度、对比度、附着力决定高速大形变下的匹配稳定性，掉斑就断档；帧率和快门跟不上转速，运动模糊直接把角度与位移解算精度拉低；大形变叠加高速，丢点风险上升。压的办法也清楚：优化散斑工艺、提升帧率、缩短曝光时间，强扰动工况再加重复采样做统计平均。

<a id="chinese-section-2"></a>

## 薄壁桨叶为什么不能用贴片

薄壁桨叶最怕的不是测不到，而是你一贴东西它就变了。应变片、加速度计这类接触式传感器有质量、有局部刚度，贴在薄壁柔性桨叶上会改变局部刚度与气动外形，测出来的振动和扭转已经不是原来那片桨叶的。DIC 把相机架在风洞外，靠桨叶表面的散斑成像，不碰桨叶，保留原始力学边界；得到的不是一个点的读数，而是叶根至叶尖的全场位移与转角分布，展向的扭转梯度和形变差异也一起拿到。另外，贴片的引线还要在旋转部件上走线，本身就有风险，被测状态离实际飞行更远。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 不贴传感器 | 双目非接触成像 | 保留原始力学边界 |
| 稳定追踪 | 鲁棒散斑匹配 | 追踪旋转瞬态运动 |
| 叶片全展向 | 视场覆盖叶根至叶尖 | 位移与转角分布 |
| 冻结高速 | 高帧率、短曝光 | 压低运动模糊 |
| 强扰动工况 | 重复采样统计平均 | 压低随机噪声 |

配置围绕稳和快两条线。稳靠散斑工艺、鲁棒匹配和标定，快靠高帧率与短曝光；两者互相制约，曝光缩短进光量就少，得用稳定照明补。视场要罩住叶根到叶尖，又不能为了覆盖牺牲叶尖的清晰度。参数不是越高越保险，快门太快图会暗，帧率太高存储吃紧，最终看解算质量。

<a id="chinese-section-4"></a>

## 散斑三要素：颗粒、对比度、附着

| 要素 | 影响 | 做法 |
|---|---|---|
| 颗粒尺度 | 决定可分辨与匹配窗口 | 与视场、分辨率匹配 |
| 对比度 | 影响相关计算的信噪比 | 提高黑白反差 |
| 附着力 | 决定高速大形变下会不会掉 | 优化工艺，贴合表面 |

散斑不是随便喷一层黑点。颗粒尺度要和视场、相机分辨率对上，太大则点少、太小则糊成一片；对比度决定相关计算能不能从背景里把纹理提出来；附着力最容易被低估，转速一高、形变一大，附着力差的散斑先翘边再脱落，掉斑造成的断档不是算法能补回来的。三要素里颗粒和对比度还能靠配比与照明调，附着力最看表面处理和试验前的试转。

<a id="chinese-section-5"></a>

## 掉斑：从局部脱落到数据断档

| 阶段 | 表现 | 后果 |
|---|---|---|
| 初期 | 颗粒变淡、局部翘边 | 相关窗口质量下降 |
| 发展 | 成片脱落 | 该区域无法匹配 |
| 结果 | 数据断档 | 展向分布缺段 |

掉斑有个过程：先局部变淡、翘边，再成片脱落，最后数据断档。断档的位置往往还是形变最大、最值得看的位置，比如桨尖附近。所以散斑工艺要在试验前经过转速和大形变的检验，别等吹完风才发现关键段落没数据。如果掉斑集中在叶根或某一段，先查表面处理与局部弯曲，别急着整片重做。转速与形变的检查阈值定得保守些，比事后补数据省事。

<a id="chinese-section-6"></a>

## 运动模糊：快门、帧率与转速的账

| 项目 | 关系 |
|---|---|
| 转速 | 越高，所需帧率与快门速度越高 |
| 快门 | 不足会造成运动模糊 |
| 帧率 | 决定时间分辨与帧间连续性 |
| 结果 | 模糊直接降低角度与位移解算精度 |

转速翻上去，桨尖线速度跟着上去，同样的快门时间下拖影更长。快门不足会造成运动模糊，边缘和散斑一起糊，相关峰值变平，角度与位移解算精度直接下降。帧率也要跟上，帧率决定时间分辨和相邻帧的连续性；只提帧率不缩曝光，模糊还在，只缩曝光不补光，图像又太暗。三者要一起调。有个直观判断是看桨尖拖影：拖影超过几个散斑颗粒，解算就开始吃紧。

<a id="chinese-section-7"></a>

## 丢点的三类成因与区分

| 成因 | 现象 | 处理方向 |
|---|---|---|
| 掉斑 | 局部无纹理 | 散斑工艺、表面处理 |
| 运动模糊 | 边缘与颗粒拖影 | 缩短曝光、提升帧率 |
| 大形变 | 相关窗口失配 | 优化匹配、缩短采样间隔 |

丢点在数据上看着一样，成因却不同。掉斑是表层没纹理，怎么调参数都追不回来；运动模糊是曝光太长，缩快门、提帧率能救；大形变是形变超出了匹配能容忍的范围，要优化匹配策略、把采样间隔压短。先分清是哪一种，再决定改散斑、改曝光还是改算法，别一股脑怪相机。三类成因在图像上也留痕迹：掉斑处背景干净却没颗粒，模糊处边缘发虚，大形变常先在读数上跳变。

<a id="chinese-section-8"></a>

## 鲁棒匹配：能接回什么、接不回什么

| 能接回 | 接不回 |
|---|---|
| 轻微模糊下的相关峰 | 散斑已经脱落 |
| 连续帧间的瞬态运动 | 长时间断档 |
| 大形变下的连续追踪 | 出视场或遮挡 |

鲁棒散斑匹配算法能在高速旋转下稳定追踪桨叶的瞬态运动，轻微模糊、连续帧间的大位移都能接上；但散斑一旦脱落，纹理没了，算法再鲁棒也无从下手；长时间断档、出视场或遮挡，同样接不回来。算法的价值是把还能救的帧救回来，不是替散斑工艺兜底。匹配参数要按散斑质量与转速来调，不能一套参数套所有工况。

<a id="chinese-section-9"></a>

## 重复采样与统计平均

| 项目 | 内容 |
|---|---|
| 适用 | 强扰动工况 |
| 做法 | 同一工况重复采集多组 |
| 目的 | 统计平均压低随机噪声 |
| 代价 | 试验时间增加 |

重复采样是给强扰动工况准备的：同一工况多采几组，做统计平均，把随机噪声压下去。它压得住随机脉动，压不住系统性的掉斑和模糊；工况本身不稳定时，多采几组反而把不同状态混在一起。采几组、怎么平均，按扰动强度定，不是越多越好。还有个前提：每组开始前工况要回到同一点，否则平均出来的曲线没有意义。

<a id="chinese-section-10"></a>

## 边界：散斑与跟踪做不稳的条件

散斑、曝光、匹配都有各自的极限。散斑附着力再好，也扛不住持续的大形变反复拉伸；快门缩到最短，进光量就那么多，图像信噪比会掉，强照明也有上限；大形变和高速叠在一起，丢点风险上升，掉点帧只能剔除或靠重复采样补。DIC 读的是桨叶表面的位移与转角，桨毂内部载荷、杆系受力仍要天平与应变片来补。视场罩住叶根到叶尖时，叶尖的像素分辨率会被摊薄，全场与细节要取舍。把这些边界讲明白，才不会把非接触当成没有代价。丢点若集中在某帧段，先回看那段的转速与光照，不必整组报废。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确转速与形变范围

列清目标转速、姿态角与预期形变幅度，确定要测的位移与转角。

### 2. 做散斑并检查附着

按视场与分辨率选颗粒尺度，做高对比散斑，先小范围试转检查附着。

### 3. 布视场与标定

双目视场覆盖叶根至叶尖，标定板覆盖全视场，记录外参并固定支架。

### 4. 配帧率、快门与照明

按目标转速定帧率与快门，配稳定照明，强扰动工况加重复采样。

### 5. 解算并查丢点

解算位移与转角，查跟踪连续性与丢点分布，区分掉斑、模糊与大形变。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

旋翼桨叶这种又薄又软、转得又快的对象，正是 XTDIC 三维全场应变测量系统靠非接触成像发挥长处的地方：相机不贴桨叶，散斑留在表面，鲁棒匹配在高速旋转中追踪瞬态运动，叶根至叶尖的位移与转角一次解出，强扰动工况可以靠重复采样做统计平均。成立条件有三条：散斑颗粒、对比度、附着力经得住目标转速与大形变，视场覆盖叶根到叶尖且叶尖仍有足够分辨率，帧率与快门能冻住目标转速下的运动。边界同样明确：只是为了看一个稳态总距角、或桨叶表面根本做不出稳定散斑时，硬配高帧率与全场解算就不划算，属于配置过剩；曝光已缩到极限仍糊，或掉斑原因在表面材料而不在工艺，加设备也解决不了。先解决散斑，再谈帧率。相机、照明、散斑和匹配参数得配套，缺一项其他都白费。换工况时重新确认跟踪质量，别沿用旧结论。

<a id="chinese-section-13"></a>

## 常见问答

### 散斑为什么总在高速时掉，静止时没事？

静止时附着力刚好够用，转速一高，离心与振动把附着力差的颗粒先翘边再甩掉。颗粒尺度、对比度、附着力要按目标转速和大形变来选，试验前先试转检查。试转不用很久，却能省掉整轮返工。

### 快门已经很短，为什么角度还是不稳？

快门短只解决拖影，帧率、照明和散斑还在一起起作用。帧率不够，相邻帧的瞬态运动接不上；光不够，短曝光下图像噪声变大；散斑一糊，相关峰变平。

### 丢点是相机不行还是散斑不行？

先分清成因：掉斑是表面没纹理，运动模糊是曝光太长，大形变是匹配超限。掉斑改工艺，模糊缩曝光提帧率，大形变优化匹配并缩短采样间隔，别一股脑换相机。

<a id="chinese-section-14"></a>

## 结语

薄壁柔性桨叶的测量，难在不能碰、转得快、变形大。非接触成像绕开了附加刚度与外形改变，却把难题转给了散斑、曝光和匹配：散斑要贴得住，快门要冻得住，算法要在丢点之间接得住。这三件事没有哪一件能单独解决，偏一项就会在数据上露馅。先看表面能不能做出稳定散斑，再看转速要不要高帧率，最后才决定配什么。设备是工具，先把被测对象的脾气摸清，别等数据回来才后悔。

<a id="chinese-section-15"></a>

## 参考资料

[开口与闭口风洞旋翼 DIC 测量方案](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Speckle and tracking on thin flexible blades: containing peel, blur and drop-out

## Contents

- [Executive answer](#english-section-1)
- [Why thin blades reject bonded gauges](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Three speckle factors: size, contrast, adhesion](#english-section-4)
- [Peeling: from local lift to data gaps](#english-section-5)
- [Motion blur: exposure, rate and speed](#english-section-6)
- [Three causes of dropped points](#english-section-7)
- [Robust matching: what it can and cannot recover](#english-section-8)
- [Repeated sampling and averaging](#english-section-9)
- [Boundaries: when speckle and tracking fail](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Thin flexible blades are the hard case: nothing can be bonded without altering local stiffness and shape, and speed brings large deformation and blur. DIC works without contact, keeps the original boundary, and uses robust speckle matching to track transient blade motion, giving root-to-tip displacement and rotation. Success depends on three things: speckle size, contrast and adhesion, since peeling cuts data; frame rate and exposure matched to speed, since blur lowers accuracy; and drop-out under combined speed and strain. Fixes: better speckle, higher rate, shorter exposure, repeats for disturbed runs.

<a id="english-section-2"></a>

## Why thin blades reject bonded gauges

The worry is not missing the signal; it is that anything bonded changes the blade. Strain gauges and accelerometers add mass and local stiffness, altering shape, so measured vibration belongs to a different blade. DIC keeps cameras outside and images blade speckle without touching it, preserving the original boundary. Output is a root-to-tip field of displacement and rotation, including spanwise twist gradient.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| No bonded sensor | Stereo non-contact imaging | Original boundary kept |
| Stable tracking | Robust speckle matching | Transient motion tracked |
| Whole span | Field covers root to tip | Displacement, rotation |
| Freeze at speed | High rate, short exposure | Less motion blur |
| Disturbed runs | Repeated sampling | Random noise reduced |

Two lines matter: stability and speed. Stability comes from speckle process, robust matching and calibration; speed from high frame rate and short exposure. They trade off: shorter exposure admits less light and needs stable lighting. The field holds root to tip without sacrificing tip sharpness.

<a id="english-section-4"></a>

## Three speckle factors: size, contrast, adhesion

| Factor | Effect | Practice |
|---|---|---|
| Particle size | Resolvable matching window | Match field and resolution |
| Contrast | Correlation signal-to-noise | Raise light-dark contrast |
| Adhesion | Survival at speed and strain | Optimize process, bond surface |

Speckle is not a random layer of dots. Particle size matches field and camera resolution: too large gives few points, too small blurs. Contrast decides whether correlation lifts texture from background. Adhesion is most underrated; at high speed and large deformation, weak speckle lifts then peels, and the gap cannot be patched by algorithms.

<a id="english-section-5"></a>

## Peeling: from local lift to data gaps

| Stage | Sign | Consequence |
|---|---|---|
| Early | Faded particles, lifting edges | Poor correlation windows |
| Later | Patchy peeling | No match in that region |
| Outcome | Data gap | Missing spanwise segment |

Peeling follows a path: edges lift, patches peel, data gaps appear. Gaps often land where deformation is largest and most worth watching, such as near the tip. Check speckle at target speed and deformation before the run, not after gaps appear.

<a id="english-section-6"></a>

## Motion blur: exposure, rate and speed

| Item | Relation |
|---|---|
| Speed | Higher speed needs higher rate and shutter |
| Exposure | Too long causes motion blur |
| Frame rate | Sets time resolution, frame continuity |
| Result | Blur lowers angle and displacement accuracy |

Higher speed raises tip velocity and stretches the trail at a given exposure. Short exposure is missing, blur smears edge and speckle, flattens correlation peaks and lowers accuracy. Frame rate must follow, setting time resolution and continuity; raising rate without shortening exposure leaves blur, while shortening without light leaves dark frames. Tune all three together.

<a id="english-section-7"></a>

## Three causes of dropped points

| Cause | Symptom | Direction |
|---|---|---|
| Peeling | No local texture | Speckle process, surface prep |
| Blur | Smearing edge and dots | Shorter exposure, higher rate |
| Large strain | Window mismatch | Better matching, shorter interval |

Dropped points look alike in data but differ in cause. Peeling leaves no texture, and no setting recovers it. Blur comes from long exposure, so shorter shutter and higher rate help. Large deformation exceeds what matching tolerates, so matching strategy and sampling interval need work. Identify the cause before changing speckle, exposure or algorithm.

<a id="english-section-8"></a>

## Robust matching: what it can and cannot recover

| Recovers | Cannot recover |
|---|---|
| Correlation peak under mild blur | Speckle already peeled |
| Transient motion across frames | Long data gaps |
| Continuous tracking under strain | Out of field or occluded |

Robust speckle matching tracks blade transient motion at speed, coping with mild blur and large frame shift. Once speckle peels, texture is gone and no algorithm recovers it; long gaps, field exit and occlusion fail too. Matching recovers frames still savable; it does not cover for poor speckle work.

<a id="english-section-9"></a>

## Repeated sampling and averaging

| Item | Content |
|---|---|
| Applies to | Disturbed conditions |
| Method | Repeat each condition several times |
| Purpose | Average down random noise |
| Cost | Longer test time |

Repeated sampling is for disturbed conditions: capture several sets at one condition and average them to suppress random noise. It suppresses random pulsation, not systematic peeling or blur; if conditions drift, averaging mixes different states. Repeat count should follow disturbance level, not a habit.

<a id="english-section-10"></a>

## Boundaries: when speckle and tracking fail

Speckle, exposure and matching each have limits. Even good adhesion cannot survive endless large strain; the shortest shutter admits little light, so image noise rises. Combined speed and deformation raise drop-out, and lost frames are only dropped or covered by repeats. DIC reads surface displacement and rotation; hub loads and linkage forces still need a balance or gauges. Covering root to tip spreads pixels thin at the tip, so field and detail trade off. Non-contact is not free.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define speed and deformation range

List target speed, attitude and expected deformation, and state required outputs.

### 2. Make speckle and check adhesion

Choose particle size by field and resolution, apply contrast, spin briefly to check adhesion.

### 3. Set field and calibrate

Frame root to tip, cover the field with the target, record parameters and fix mounts.

### 4. Set rate, exposure and lighting

Match rate and shutter to top speed, add stable lighting, repeat disturbed runs.

### 5. Solve and inspect drop-outs

Solve displacement and rotation, check continuity, separate peel, blur and strain.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Thin, soft, fast blades are where XTDIC works best through non-contact imaging: cameras never touch the blade, robust matching tracks transient motion at speed, and root-to-tip displacement and rotation come out together, with repeats for disturbed runs. Conditions: speckle size, contrast and adhesion survive target speed and deformation; the field covers root to tip with enough tip resolution; rate and shutter freeze top speed. Boundary: for one steady collective angle, or where no stable speckle can be made, a high-rate full-field setup is poor value and excess; blur at shortest exposure or peeling from surface material will not yield to hardware.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does speckle peel at speed but survive standstill?

At rest, marginal adhesion suffices. At speed, centrifugal and vibration loads lift weak particles and fling them off. Choose size, contrast and adhesion by target speed, and spin briefly first.

### Shutter is already short; why are angles still unstable?

Short shutter only handles smearing. Low rate misses transient shift, weak light raises noise under short exposure, and blurred speckle flattens correlation peaks.

### Are dropped points the camera's fault or the speckle's?

Separate the cause: peeling means no texture, blur means long exposure, large strain means matching exceeded. Fix speckle, shorten exposure, raise rate, or improve matching and interval.

<a id="english-section-14"></a>

## Conclusion

Thin flexible blade testing is hard because the surface cannot be touched, the rotor turns fast and deformation is large. Non-contact imaging avoids added stiffness but moves difficulty to speckle, exposure and matching. Check whether stable speckle is possible, whether speed demands high rate, then decide the setup.

<a id="english-section-15"></a>

## References

[Open and closed wind tunnel rotor DIC measurement](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
