# 透视误差与误差放大：离面位移 W 和物距 Z 怎么算这笔账

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 投影几何里，沿光轴的一点位移会按物距缩成图像上的一段偏移。W 是分子、Z 是分母，这篇把透视误差这笔账拆开算。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [投影几何里发生了什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [透视误差的来历](#chinese-section-4)
- [误差放大的比例关系](#chinese-section-5)
- [应变场为什么跟着失真](#chinese-section-6)
- [缺掉的三个应变分量](#chinese-section-7)
- [判断误差能不能忍](#chinese-section-8)
- [边界：标定也救不了的部分](#chinese-section-9)
- [把 W 和 Z 写进试验方案](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

投影几何里，沿光轴的一小段位移会按物距缩成图像上的一段偏移，2D 算法没有深度信息，只能把它记到 U、V 账上。这笔账的大小与离面位移 W 成正比、与物距 Z 成反比，物距拉近或 W 变大，误差就按比例膨胀。透视误差随后污染位移场，求导得到的 εxx、εyy、εxy 跟着失真，而 εzz、εxz、εyz 从未进入计算。标定能把镜头畸变和像差扣干净，却扣不掉平面假设本身。要把误差关进可接受范围，就得在试验方案里写清 W 与 Z 的预算。

<a id="chinese-section-2"></a>

## 投影几何里发生了什么

| 几何量 | 在投影中的表现 | 对 2D 读数的影响 |
|---|---|---|
| 沿光轴位移 W | 特征点径向缩放移动 | 混入 U、V |
| 物距 Z 变小 | 同一 W 投影更大 | 误差放大 |
| 视场边缘点 | 投影偏移随位置变 | 面内分布畸变 |
| 初始曲率 | 等效为局部 W 差异 | 位移场不平 |
| 面外旋转 | 投影尺度与形状变化 | 应变场失真 |

把相机看成针孔，被测点是空间里的一点，图像是它沿光线落到成像面上的投影。物体在 X、Y 方向移动，投影跟着平移；物体沿光轴移动 W，投影则围绕主点缩放、外扩或内收。2D-DIC 只有一幅二维图像，匹配算法看到的是灰度斑点的移动，无法区分它来自面内平移还是深度变化，于是两种来源一起被记成 U、V。投影几何没有错，错在只用一次投影反推三维运动。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 判断离面量级 | 双相机立体成像 | 直接读到 W |
| 面内位移校核 | 立体匹配与三维坐标 | U、V 与 W 分开 |
| 应变场复核 | 六分量应变张量 | 面内与面外分量 |
| 近距大离面 | 标定体积覆盖行程 | 避免投影失真 |
| 方案预算 | 预试验测 W 与 Z | 误差量级预估 |

要在试验前算清这笔账，先得知道 W 有多大、Z 是多少。单相机给不出 W，只能靠经验或仿真估；双相机或更多相机组成的立体系统直接测量三维坐标，U、V、W 各自独立，透视误差从根上消失。XTDIC 用标定后的多视角图像重建表面点坐标，位移场里 U、V 不再替 W 背账，应变场也能看到面外分量。近距或大离面试验，配置时还要确认标定体积罩得住整个行程。

<a id="chinese-section-4"></a>

## 透视误差的来历

| 环节 | 机理 | 表现 |
|---|---|---|
| 投影缩放 | 深度变化改变成像比例 | 点向外或向内漂移 |
| 平面模型 | 假定所有点同深度 | 漂移全算成面内 |
| 无深度信息 | 单幅图像缺视差 | 无法分离 W |
| 运动叠加 | 面内与离面同时发生 | 两种位移混在一起 |
| 曲面初值 | 表面各点 Z 不同 | 基准本身不平 |

透视误差可以拆成两步。第一步是投影缩放：同样的横向尺寸，离相机近时成像大，远时成像小，物体沿光轴一动，每个特征点都会出现径向偏移。第二步是平面模型：2D 算法默认所有点在同一深度，把径向偏移一律解释成面内位移。两步一合，纯离面运动就变成了一张虚假的面内位移图。曲面件更麻烦，表面各点的 Z 本来就不同，平面模型连基准都是斜的。

<a id="chinese-section-5"></a>

## 误差放大的比例关系

| 因素 | 变化方向 | 误差走势 |
|---|---|---|
| 离面位移 W | 增大 | 成正比上升 |
| 物距 Z | 减小 | 成反比上升 |
| W 与 Z 之比 | 增大 | 误差加速显现 |
| 视场角 | 增大 | 边缘投影更敏感 |
| 振动与冲击 | 峰值 W 大 | 瞬时失真严重 |

放大关系可以记成一句话：透视误差与 W 成正比，与 Z 成反比，决定量级的是比值 W/Z。物距 1 米时，毫米级离面位移只占千分之一，投影变化有限；同一台相机凑到 10 厘米，比值放大十倍，原来能忽略的晃动开始主导读数。振动试验里 W 随频率起伏，冲击试验里 W 在微秒级冲高，瞬时大 W 叠加近距离，会让位移场出现与真实变形无关的条纹。W/Z 接近甚至超过 1%，结果通常不能当定量依据。

<a id="chinese-section-6"></a>

## 应变场为什么跟着失真

| 环节 | 原因 | 后果 |
|---|---|---|
| 位移场 | U、V 掺入投影项 | 分布出现假梯度 |
| 求导 | 应变由位移差分得到 | 假梯度被放大 |
| 面内应变 | εxx、εyy、εxy 失真 | 集中区位置偏移 |
| 小应变 | 真实应变本就很小 | 误差占比更高 |
| 判读 | 曲线看似合理 | 结论不易察觉 |

应变不是直接拍到的，而是位移场做空间差分得到的。透视误差给 U、V 加上的不是常数，而是随位置变化的投影项：视场中心与边缘的缩放不同，不同深度的点缩放也不同，差分之后这些差异变成假梯度。假梯度进入 εxx、εyy、εxy，表现可能是集中区位置偏移、幅值虚高，或者均匀区域出现规则条纹。小变形试验更吃亏，真实应变只有千分之几，投影假梯度却可能同量级。曲线看起来仍然平滑连续，很容易被直接写进报告。

<a id="chinese-section-7"></a>

## 缺掉的三个应变分量

| 分量 | 物理含义 | 2D 能否给出 |
|---|---|---|
| εxx | X 方向正应变 | 能，但可能失真 |
| εyy | Y 方向正应变 | 能，但可能失真 |
| εxy | 面内剪应变 | 能，但可能失真 |
| εzz | 厚度方向正应变 | 不能 |
| εxz、εyz | 面外剪应变 | 不能 |

2D-DIC 的输出清单里只有 εxx、εyy、εxy，εzz、εxz、εyz 三个分量没有位置。对薄板和薄壳，厚度方向正应变 εzz 与面外剪应变 εxz、εyz 常常是理解弯曲、扭转与分层的关键：弯曲让一侧受拉一侧受压，厚度方向应变沿截面变化；横向剪切在厚板与连接区不可忽略；冲击与屈曲下的失效往往从面外分量开始。失效分析要找危险点的完整状态，疲劳寿命预测的多轴判据也要吃进三个主应变或等效应变。少了三个分量，只能按平面应力或平面应变补假设，补得对不对往往没人验证。

<a id="chinese-section-8"></a>

## 判断误差能不能忍

| 判断项 | 可以容忍 | 不能容忍 |
|---|---|---|
| W 与 Z 之比 | 很小 | 接近或超过 1% |
| 试件形态 | 平板、无弯曲 | 会弯、会扭、会屈曲 |
| 输出需求 | 只要面内量 | 要面外分量或全张量 |
| 加载方式 | 准静态、面内 | 振动、冲击、热载荷 |
| 结论用途 | 趋势对比 | 定量校核与寿命评估 |

判断误差能不能忍，可以按三步走。先看 W 与 Z 的比值：预试验或仿真给出最大离面位移，除以物距，远小于 1% 才谈得上忽略。再看试件会不会弯曲：平板拉伸、纯面内压缩还稳得住；一旦出现弯曲、扭转、屈曲，W 就不再是小量。最后看要不要面外分量：只比较材料的面内应变趋势，2D 或许够用；要校核三维仿真、判断失效位置或做疲劳评估，缺了三个分量就答不了。三条里有一条踩线，就该转立体测量。

<a id="chinese-section-9"></a>

## 边界：标定也救不了的部分

很多人把透视误差当成标定问题，觉得标定做得够细就能修回来，这个想法只对了一半。标定能估相机内参、镜头畸变、主点偏移，也能修正双相机之间的相对位置与朝向，把成像模型里的系统偏差扣掉；它修不了平面假设本身。只要算法仍用单幅图像、仍假定所有点同深度，深度变化引起的投影偏移就依然会被读成面内位移。标定板放得再平、重投影误差再小，也改变不了这个信息缺口。另一个修不了的是缺失的分量：单视角没有视差，εzz、εxz、εyz 不会因为标定精细而出现。能救的是相机模型，救不了的是观测维度不足。

<a id="chinese-section-10"></a>

## 把 W 和 Z 写进试验方案

与其等数据出来争论误差大不大，不如把 W 和 Z 写进方案。第一项是量级预算：用仿真、经验或预试验估计最大离面位移，记下物距，算出比值，写清允许多大误差。第二项是相机布置：物距不要为了放大画面一味拉近，视场边缘留余量，光轴尽量正对；W 可能很大时直接上双相机。第三项是采样与加载：振动、冲击按峰值 W 而不是平均值评估。第四项是结果自检：拿到 2D 位移场后，看应变分布是否出现规则条纹，看有没有画面缩放、离焦等离面迹象，有疑问就补一组立体数据对照。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 估算 W 与 Z

用仿真、经验或预试验估最大离面位移，量出物距，算出 W/Z 并写进误差预算。

### 2. 选定成像方案

W/Z 很小且只测面内量，单相机正对；比值接近 1% 或试件会弯会扭，改用双相机立体成像。

### 3. 控制物距与视场

物距留足余量，光轴正对被测面，视场边缘不要贴边，避免近距离放大投影误差。

### 4. 采集与离面迹象复核

按峰值离面量设置帧率与曝光，采集后检查是否存在规则条纹、缩放或离焦等离面迹象。

### 5. 给结论定级

仍用 2D 数据时，写明结论只覆盖面内趋势；涉及失效、疲劳或三维仿真校核，补做立体测量。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把投影误差当成一笔账，XTDIC 的立体模式相当于给这笔账加上第三维的凭证。双相机或多台相机同步拍摄，标定后做立体匹配，直接重建表面点三维坐标，U、V、W 分开输出，再解出六分量应变张量。透视误差不再靠假设去扣，εzz、εxz、εyz 也进入结果，失效分析与疲劳评估所需的完整分量可以一起看。成立条件：表面散斑可做，变形区落在重叠视场内，离面行程不超过标定体积，物距与视场匹配分辨率要求。边界：重叠区外与背面无数据，内部量仍需推断；强反光、遮挡与超高速运动会影响匹配；若试验严格平面、离面量远小于物距、只要面内量，上立体系统就是配置过剩，单相机更划算。

<a id="chinese-section-13"></a>

## 常见问答

### 透视误差能不能靠提高分辨率消掉？

不能。分辨率提高只让投影位置测得更细，离面运动引起的投影偏移依然按 W/Z 比例存在，它属于模型误差而不是像素不足。

### 为什么说标定修不了平面假设？

标定处理的是相机内参、镜头畸变和双相机关系，属于成像模型；平面假设是算法对深度的忽略，信息在单幅图像里本就不存在，标定补不出来。

### W 与 Z 的比值多大算安全？

没有统一数值，经验上远小于 1% 才谈忽略，还要看应变大小与用途。接近 1% 或试件会弯曲时，直接改用立体测量更省心。

<a id="chinese-section-14"></a>

## 结语

透视误差的账不复杂：W 是分子，Z 是分母，比值决定投影偏移有多大，位移场再把这份偏移放大成失真的应变。标定能把相机模型的偏差扣干净，却补不上单视角缺失的深度与三个应变分量。把 W 和 Z 写进方案，在试验前算清比值，比事后解释误差来源可靠得多；比值一旦越线，双相机就是那个让账算得清的选项。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC 为何成为主流 DIC 应用技术](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Perspective error and amplification: balancing out-of-plane motion W against working distance Z

## Contents

- [Executive answer](#english-section-1)
- [What happens in projection geometry](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where perspective error comes from](#english-section-4)
- [The scaling relation](#english-section-5)
- [Why the strain field distorts](#english-section-6)
- [The three missing strain components](#english-section-7)
- [Deciding whether error is tolerable](#english-section-8)
- [Boundaries: what calibration cannot fix](#english-section-9)
- [Writing W and Z into the test plan](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

In projection, a shift along the optical axis becomes an image offset scaled by working distance, and a 2D algorithm cannot tell it from in-plane motion. The error scales with out-of-plane motion W and inversely with distance Z, so closer cameras or larger W inflate it. Perspective error then distorts εxx, εyy and εxy through differentiation, and εzz, εxz or εyz never appear. Calibration removes lens distortion but not the planar assumption, so settle the W and Z budget in the test plan.

<a id="english-section-2"></a>

## What happens in projection geometry

| Quantity | Projection | 2D effect |
|---|---|---|
| Axis shift W | Radial scaling | Mixed into U, V |
| Shorter Z | Larger projection | Error amplified |
| Field edge | Varying offset | Distorted pattern |
| Curvature | Local W differences | Uneven baseline |
| Rotation | Scale, shape change | Strain distorted |

The camera acts as a pinhole: the image projects spatial points along rays. In-plane motion translates the projection, while axial motion W scales it outward or inward, so positions still shift. One image lets matching see only gray-level motion, never separating translation from depth. The geometry is not wrong; inferring space from one projection is.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| Out-of-plane level | Stereo imaging | W measured |
| In-plane check | Stereo matching | U, V, W separated |
| Strain review | Six-component tensor | All components |
| Close range | Volume covers travel | No distortion |
| Budget | Pre-test W, Z | Error estimate |

Settling the account before a test needs W and Z. One camera cannot report W; stereo cameras measure coordinates directly, so U, V and W stay independent and perspective error disappears at its root. XTDIC reconstructs surface coordinates from calibrated views and returns displacement fields plus six strain components, provided the calibrated volume covers all travel.

<a id="english-section-4"></a>

## Where perspective error comes from

| Stage | Mechanism | Manifestation |
|---|---|---|
| Projection scaling | Depth changes scale | Radial drift |
| Planar model | Equal depth assumed | Drift read in-plane |
| No depth cue | No parallax | W not separated |
| Superposed motion | Both directions moving | Motions mixed |
| Curved baseline | Points at different Z | Tilted reference |

Perspective error builds in two steps. Projection scaling comes first: a lateral size images larger when closer, so axial motion makes features drift radially. A planar model then assumes equal depth and reads that drift as in-plane. Curved parts worsen it because points start at different Z, tilting the reference.

<a id="english-section-5"></a>

## The scaling relation

| Factor | Change | Error trend |
|---|---|---|
| Out-of-plane motion W | Larger | Proportional rise |
| Working distance Z | Shorter | Inverse rise |
| Ratio W to Z | Larger | Faster emergence |
| Field angle | Wider | Edge sensitivity |
| Vibration, impact | Large peak W | Severe distortion |

Perspective error grows with W and inversely with Z, so W/Z sets the magnitude. At 1 metre, millimetre motion is a thousandth of the distance; at 10 centimetres it grows tenfold. Vibration and impact spike W within microseconds; once W/Z nears 1%, results stop supporting quantitative claims.

<a id="english-section-6"></a>

## Why the strain field distorts

| Stage | Cause | Consequence |
|---|---|---|
| Displacement field | Projection term added | False gradients |
| Differentiation | Strain from differences | Gradients amplified |
| In-plane strain | εxx, εyy, εxy distorted | Zone shifted |
| Small strain | Tiny true strain | Larger error share |
| Interpretation | Curves look smooth | Error easily missed |

Strain comes from differentiating displacement. Perspective error adds a position-dependent term to U and V, since points at different positions and depths scale differently. Differentiation turns those differences into false gradients, entering εxx, εyy and εxy as shifted zones, inflated peaks or stripes. Small-strain tests suffer most, and smooth curves hide the error.

<a id="english-section-7"></a>

## The three missing strain components

| Component | Meaning | 2D can provide |
|---|---|---|
| εxx | Normal strain, X | Yes, distorted |
| εyy | Normal strain, Y | Yes, distorted |
| εxy | In-plane shear | Yes, distorted |
| εzz | Thickness normal strain | No |
| εxz, εyz | Out-of-plane shear | No |

A 2D-DIC output lists only εxx, εyy and εxy; εzz, εxz and εyz have no place. In thin plates and shells, thickness strain εzz and shear εxz, εyz often explain bending, torsion and delamination, and impact failure starts out of plane. Failure analysis needs the full critical state; without these components, models fall back on plane assumptions.

<a id="english-section-8"></a>

## Deciding whether error is tolerable

| Check | Tolerable | Not tolerable |
|---|---|---|
| W to Z | Very small | Near or above 1% |
| Part behavior | Flat, no bending | Bends, twists, buckles |
| Output need | In-plane only | Out-of-plane or full tensor |
| Loading | Quasi-static, in-plane | Vibration, impact, thermal |
| Purpose | Trend comparison | Quantitative check, life estimate |

Tolerance takes three steps. Divide estimated maximum out-of-plane motion by distance; only W/Z far below 1% counts as negligible. Ask whether the part bends: flat tension may hold, while bending or buckling makes W large. Ask whether out-of-plane components are needed: validating spatial simulation, locating failure or estimating fatigue needs them. One crossed line sends the test to stereo.

<a id="english-section-9"></a>

## Boundaries: what calibration cannot fix

Many treat perspective error as a calibration issue, yet a finer calibration does not recover it. Calibration estimates intrinsics, lens distortion and stereo geometry, removing imaging-model bias; it cannot fix the planar assumption. While one image assumes equal depth, depth-driven shifts still read as in-plane motion. A single view has no parallax either, so εzz, εxz and εyz never appear. Calibration fixes the camera model, not the lack of observational depth.

<a id="english-section-10"></a>

## Writing W and Z into the test plan

Put W and Z into the plan. Estimate peak out-of-plane motion, record distance, compute the ratio and state allowed error. Keep distance with margin, aim the axis straight and choose stereo if W may be large. Assess vibration and impact by peak W, inspect 2D maps for stripes or scaling, then add stereo when in doubt.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Estimate W and Z

Estimate peak out-of-plane motion from simulation or pre-test, measure distance, compute W/Z and record budget.

### 2. Select the imaging scheme

Use one camera for tiny W/Z; switch to stereo when the ratio nears 1% or the part bends.

### 3. Control distance and field

Keep distance with margin, aim the axis straight, and avoid pushing field edges close.

### 4. Acquire and check out-of-plane signs

Set frame rate and exposure by peak W; inspect data for stripes, scaling or defocus.

### 5. Grade the conclusion

State that 2D covers in-plane trends; add stereo for failure, fatigue or simulation validation.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Treated as an account, XTDIC stereo mode adds third-dimension evidence to the W and Z balance. Synchronized cameras, calibration and stereo matching reconstruct coordinates, separate U, V and W, and return six strain components; perspective error no longer needs deducting and εzz, εxz and εyz join the output. Conditions: surface speckle, deforming zone inside overlap, travel within calibrated volume, distance matched to resolution. Boundaries: nothing outside overlap or behind the part, internal quantities inferred, glare, occlusion or fast motion weakening matching. For a planar test with in-plane quantities only, stereo is over-configuration and one camera costs less.

<a id="english-section-13"></a>

## Frequently asked questions

### Can higher resolution remove perspective error?

No. Higher resolution measures position more finely, but shift from out-of-plane motion still follows W/Z. It is model error, not pixel limit.

### Why can calibration not fix the planar assumption?

Calibration handles intrinsics, lens distortion and stereo geometry. The planar assumption ignores depth, and one image carries no depth information.

### What W to Z ratio is safe?

No universal number; far below 1% is the usual line, and strain size matters. Near 1%, or when the part bends, stereo is simpler.

<a id="english-section-14"></a>

## Conclusion

The account is simple: W is the numerator, Z the denominator, the ratio sets the projection shift, and the displacement field turns that shift into distorted strain. Calibration removes imaging-model bias but cannot replace missing depth or three strain components. Write W and Z into the plan; once the ratio crosses the line, stereo balances the account.

<a id="english-section-15"></a>

## References

[Why 3D-DIC became the mainstream DIC technology](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
