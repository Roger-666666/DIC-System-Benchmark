# 什么时候不必上远心单相机 DIC：大尺寸、明显离面与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 远心单相机 DIC 在小尺寸复杂件压缩里好用，但它不是默认答案。这篇反过来问：大尺寸、明显离面、只要单点、景深不够、已有双相机，哪些情况其实不必上。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问什么情况下不需要](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [大尺寸试样：视场与分辨率的两难](#chinese-section-4)
- [明显离面位移：缺的是一个维度](#chinese-section-5)
- [只需单点应变时的配置过剩](#chinese-section-6)
- [景深不满足时别硬上](#chinese-section-7)
- [已有双相机系统时的复用](#chinese-section-8)
- [不划算的账要算全](#chinese-section-9)
- [上或不上的判断清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

远心单相机 DIC 在小尺寸复杂件压缩里合适，但它不是默认答案。先做反向判断：试样尺寸一大，单台相机的视场就装不下，想用高倍率看清细节又覆盖不了全身；压缩中离面位移一明显，超出远心景深，单相机读到的面内分量会被透视带偏，这时需要的是双相机立体；如果试验只关心某一个点的应变，上整套全场系统就是配置过剩。还有两类常被忽略：试样高度差与行程本身就不满足景深条件，远心恒定倍率不成立；试验台已经有一套双相机系统，再单买远心单相机属于重复投入。先排除这几类，再谈选型，钱和工期都省。

<a id="chinese-section-2"></a>

## 先问什么情况下不需要

选型习惯容易从「什么先进」出发，而不是从「要测什么」出发。远心单相机的卖点集中在恒定放大倍率、结构简单、对稀疏纹理友好，这些优势成立在小尺寸、面内为主、景深够用的场景里；离开这个场景，同样几项特性就变成了限制：单相机只有面内位移，视场受限于高倍率，恒定倍率失效于景深之外。所以值得先列一份「不需要」清单：尺寸过大、离面明显、只要单点、景深不满足、已有双相机。五条里中一条，就该停下来重新算账。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 它能做什么 | 成立条件 | 不成立时 |
|---|---|---|
| 小尺寸面内位移与应变 | 视场装得下试样 | 大尺寸换方案 |
| 统一尺度换算 | 高度差与行程在景深内 | 离面明显读不到 |
| 稀疏纹理下稳定相关 | 单幅内有可用梯度 | 纹理无梯度需补 |
| 简单标定与低成本 | 需求是全场面内结果 | 单点监测属过剩 |

这张表把能力、条件、边界放在同一行里看。能力不是无条件成立，条件不满足时，能力就变成短板：视场装不下，高分辨率就没有着落；景深罩不住，恒定倍率就失去前提；只需要单点，全场的能力就变成了多余的成本和工期。判断要不要上，不是问它好不好，而是逐行核对条件。

<a id="chinese-section-4"></a>

## 大尺寸试样：视场与分辨率的两难

| 大尺寸带来的问题 | 表现 | 建议 |
|---|---|---|
| 视场装不下 | 试样超出画面 | 分区域或换方案 |
| 要高倍率看细节 | 覆盖不了全局 | 无法两全 |
| 景深随倍率变浅 | 高低区失焦 | 需重新权衡 |
| 试样超出试验台 | 布置困难 | 立体或大视场方案 |

大尺寸试样是第一条红线。远心镜头的恒定倍率与较高的放大倍率绑定，倍率一高，视场就小；试样尺寸一大，想在一幅图里装下整个表面，就得退倍率，单像素对应的实际长度随之变粗，小特征又看不清了。想两头兼顾，要么分区拍摄再拼，要么换视场更大的方案。大尺寸钢件、构件、大板件这一类，本来就不是远心单相机的目标对象。

<a id="chinese-section-5"></a>

## 明显离面位移：缺的是一个维度

| 离面情形 | 单相机读到什么 | 后果 |
|---|---|---|
| 鼓出、翘曲 | 表观面内膨胀 | 应变被高估 |
| 整体前后移动 | 试样忽大忽小 | 比例漂移 |
| 倾斜 | 两侧比例不同 | 位移场不均 |
| 超出景深 | 边缘离焦发虚 | 相关失稳 |

明显离面位移是第二条红线，而且容易低估。压缩时试样鼓出、翘曲、整体朝镜头靠近，单相机只能记录图像上的表观位移；在远心景深内还能接受，一旦离面位移大到超出景深，成像开始发虚，局部梯度流失，相关失稳，恒定倍率也不再保护数据。更关键的是，单相机从原理上给不出离面的位移分量，试验若需要知道鼓出量、翘曲形态或厚度方向变化，单相机不是精度差一点，而是缺少这一个维度。这时正确做法是选双相机立体 DIC，用两个视角重建三维位移。

<a id="chinese-section-6"></a>

## 只需单点应变时的配置过剩

| 只测单点应变 | 全场系统 | 判断 |
|---|---|---|
| 关注一个危险点 | 采集整幅图像 | 用局部手段即可 |
| 只需一个方向应变 | 同时算多维 | 配置过剩 |
| 监测是否超标 | 输出全场云图 | 成本不划算 |
| 已有应变片或引伸计 | 全套标定与算法 | 重复投入 |

第三条红线是需求本身。全场 DIC 的价值在于给出空间分布，看清哪里应变高、哪里先屈服；如果试验目标只是某个截面或某个点的应变，应变片、引伸计这类单点手段已经能给出可信读数，上远心单相机 DIC 意味着为不需要的空间信息付钱：相机、镜头、标定、散斑工艺、采集与算力都按全场配置，最后只用了一个点的数据。这不是说单点手段更先进，而是需求与配置要匹配；确有全场需求时再上，才是合理投入。

<a id="chinese-section-7"></a>

## 景深不满足时别硬上

| 景深核对 | 结果 | 处理 |
|---|---|---|
| 高度差加行程小于景深 | 恒定倍率成立 | 可考虑单相机 |
| 接近景深边缘 | 边缘发软 | 留余量或改方案 |
| 超出景深 | 失焦相关失效 | 不要硬上 |
| 倍率升高后景深变浅 | 余量消失 | 重新选镜头 |

第四条是景深核对。远心单相机的一切优点都建立在高度差加离面行程落在景深内这个前提上。实际试验里常见的情况是：选型时按静态高度差算景深刚好够，压缩一加载，行程一叠上去就超了；或者为了看清小特征把倍率提上去，景深随之变浅，原本够用的余量消失。景深不够时，恒定放大倍率不成立，离焦让图像发虚，亚像素也找不到稳定峰形，继续硬上只会得到不可信的数据。

<a id="chinese-section-8"></a>

## 已有双相机系统时的复用

| 现状 | 再买远心单相机 | 判断 |
|---|---|---|
| 已有双相机立体 DIC | 功能重叠 | 复用为主 |
| 已有显微镜或单相机设备 | 视情况补齐 | 先评估差什么 |
| 实验室共用系统 | 排队与调度 | 算使用频率 |
| 外包检测可用 | 自购成本高 | 先比较周期 |

还有一种情况与试样无关：实验室已经有一套双相机立体 DIC。它能测三维，也包含面内结果，只是标定和操作更重；如果现有系统的视场、分辨率覆盖得了小试样，直接复用比单买一套远心单相机更合理。判断要点是：现有设备的视场与像素密度够不够看清最小特征，景深与标定能否支撑压缩试验，使用排期是否冲突。功能重叠的重复采购，往往不是缺设备，而是缺对现有设备的参数核对。

<a id="chinese-section-9"></a>

## 不划算的账要算全

| 成本项 | 单相机远心 | 双相机 | 不划算在哪 |
|---|---|---|---|
| 设备投入 | 一台相机加镜头 | 两台相机加镜头 | 需求单点时 |
| 标定与培训 | 二维平面标定板 | 内外参联合 | 低频使用时 |
| 散斑与试样 | 需工艺处理 | 需工艺处理 | 一次性试验 |
| 采集与算力 | 单路 | 双路同步 | 仅看趋势时 |

不划算的账要算全。远心镜头本身不便宜，高分辨率相机、同轴照明、散斑工艺、标定和人员培训都要计入；如果一年只做几次试验、每次只关心一个趋势，或者只测单点应变，这些固定投入摊到每次试验上就很重。反过来，若试样固定、批量大、要看全场分布、要对比不同高度区域，单相机远心的简单结构反而摊薄了成本。

<a id="chinese-section-10"></a>

## 上或不上的判断清单

| 判断项 | 若为是 | 结论 |
|---|---|---|
| 试样装不进视场 | 大尺寸 | 不上单相机 |
| 离面位移明显 | 读不到三维 | 转双相机 |
| 只需单点应变 | 空间信息多余 | 常规手段 |
| 景深不满足 | 恒定倍率失效 | 先改方案 |
| 已有双相机 | 功能重叠 | 复用优先 |

五条放回一张清单，顺序就清楚：先看尺寸与视场，再看离面位移与景深，接着看需求是不是单点，最后看现有设备。任何一条命中，都应该先停下来，而不是先采购。清单的作用不是否定远心单相机，而是把它留给真正合适的场景：小尺寸、面内为主、景深够用、需要全场分布。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列清测量需求

明确要测全场分布还是单点，是否需要离面位移与三维信息。

### 2. 核对试样与视场

量出试样尺寸、最小特征与高度差，判断单台远心相机视场能否覆盖。

### 3. 核对离面与景深

估算压缩离面行程，与景深叠加核对，判断恒定倍率是否成立。

### 4. 盘点现有设备

检查实验室是否已有双相机系统，评估复用可行性与排期。

### 5. 作出取舍

条件满足再上远心单相机；命中任一红线则改用单点、双相机或复用方案。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把 XTDIC 放在这套反向判断里，它的定位是合适才用的工具，而不是见试样就配的标配。远心单相机形态能做的，是小尺寸、面内为主的压缩试验里给出统一尺度的全场位移与应变：高分辨率相机负责微小特征，亚像素算法负责精度，二维平面标定板负责简单标定。成立条件只有在小尺寸、离面小、景深够、需求是全场时才齐；任何一条不满足，它都会从优势变成负担——大尺寸装不进视场，离面明显读不到三维，景深不够恒定倍率失效，只需单点则整套配置多余而不划算。边界不是缺点，而是选型依据：先证明需要，再证明合适，最后才谈采购。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么大尺寸试样不合适？

远心镜头高倍率与视场相互牵制，试样一大要么退倍率导致单像素实际长度变粗，要么装不进画面；高度起伏还会叠上浅景深，清晰区间更有限。

### 离面位移明显时单相机还能用吗？

离面行程留在景深内、且不需要离面数据时还能用；行程超出景深，图像离焦、相关失稳，而且单相机原理上给不出离面分量，需要三维时应转双相机。

### 什么时候只上单点手段更划算？

只需一个点或一个截面的应变、只需判断是否超标，或只是低频抽检时，应变片、引伸计这类手段成本低、读数直接，全套全场系统属于配置过剩。

<a id="chinese-section-14"></a>

## 结语

远心单相机 DIC 的好处写在它的适用条件里，而不是写在参数表上。小尺寸装得下、离面小、景深够、要的是全场分布，这四条齐了，它简单、统一、上手快；缺一条，它的优势就反过来变成限制。选型时先做减法：把大尺寸、明显离面、单点需求、景深不足、已有双相机这几种情况排掉，再看剩下的场景值不值得投入。能说清什么时候不用，才算真正会用。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# When not to use telecentric single-camera DIC: large parts, clear out-of-plane motion and surplus setups

## Contents

- [Executive answer](#english-section-1)
- [Start with when it is not needed](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Large specimens: field against resolution](#english-section-4)
- [Clear out-of-plane motion: a missing dimension](#english-section-5)
- [Single-point strain: a surplus setup](#english-section-6)
- [When depth of field does not fit](#english-section-7)
- [Reuse when a stereo system exists](#english-section-8)
- [The full cost account](#english-section-9)
- [A go or no-go checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A telecentric single-camera DIC suits small complex specimens in compression, but it is not the default answer. When the specimen is large, one field cannot hold it and higher magnification covers even less. When out-of-plane motion is clear and exceeds depth, the in-plane part carries perspective bias and stereo is required. When only one point of strain matters, a full-field system is surplus. When depth does not fit, constant magnification fails; when stereo exists, buying again duplicates capacity.

<a id="english-section-2"></a>

## Start with when it is not needed

Selection habits drift toward what is advanced rather than what must be measured. Constant magnification, simple structure and sparse-texture tolerance hold in small, mainly in-plane scenes with enough depth; outside them the same traits turn into limits. List the not-needed cases first: oversized specimen, clear out-of-plane motion, single-point need, shallow depth, existing stereo.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| It can | Condition | When not |
|---|---|---|
| In-plane fields | Specimen fits | Large, other route |
| One scale | Height, travel inside | Out-of-plane unreadable |
| Sparse texture | Gradient in one image | No gradient |
| Simple calibration | Full-field result wanted | Single point surplus |

The table reads capability, condition and boundary together. Capability is conditional: if the field will not hold the specimen, resolution has nowhere to work; if depth will not cover the stroke, constant magnification loses its premise; if one point is enough, full-field capacity becomes extra cost. Ask whether each condition holds.

<a id="english-section-4"></a>

## Large specimens: field against resolution

| Issue | Manifestation | Suggestion |
|---|---|---|
| Beyond field | Out of frame | Tile or change |
| High magnification | Cannot cover all | No both ways |
| Depth thins | High, low blur | Rebalance |
| Stage too small | Hard to arrange | Stereo, wide field |

Large specimens are the first red line. Constant magnification comes with high magnification, which means a small field. To fit a large surface in one frame, magnification drops, real length per pixel grows and small features blur again. Greater thickness and height variation also meet shallow depth.

<a id="english-section-5"></a>

## Clear out-of-plane motion: a missing dimension

| Motion | Camera reads | Consequence |
|---|---|---|
| Bulge, warp | Apparent expansion | Strain overestimated |
| Fore-aft shift | Part grows, shrinks | Scale drifts |
| Tilt | Unequal sides | Uneven field |
| Beyond depth | Edges defocus | Correlation fails |

Clear out-of-plane motion is the second red line and easily underestimated. Inside depth, bulge, warp or shift changes focus only; beyond it images soften, gradient drains, correlation fails. More fundamentally, one camera cannot supply the out-of-plane component. If bulge, warp or thickness change is wanted, the setup lacks a dimension; stereo DIC is the move.

<a id="english-section-6"></a>

## Single-point strain: a surplus setup

| Need | Full-field system | Judgement |
|---|---|---|
| One point | Captures whole image | Local method suffices |
| One strain direction | Computes more | Surplus |
| Check a limit | Outputs full map | Costly |
| Gauges fitted | Full calibration | Duplication |

The third red line is the need itself. Full-field DIC maps spatial distribution: where strain is high and yielding starts. If the target is one section or point, a strain gauge or extensometer gives trustworthy readings, while a telecentric system charges for distribution nobody reads: camera, lens, calibration, speckle and computing sized for full field.

<a id="english-section-7"></a>

## When depth of field does not fit

| Depth check | Result | Treatment |
|---|---|---|
| Height plus travel inside | Ratio holds | Single camera |
| Near the edge | Edges soften | Keep margin |
| Beyond depth | Correlation fails | Do not force |
| Higher magnification | Margin gone | Reselect lens |

The fourth check is depth of field; every advantage rests on height difference plus travel staying inside it. A selection made on static height may just fit, then loading adds stroke and exceeds it; or magnification rises to see small features, depth thins and the margin disappears. Without depth, constant magnification does not hold, defocus softens images and sub-pixel methods find no stable peak.

<a id="english-section-8"></a>

## Reuse when a stereo system exists

| Situation | Buying again | Judgement |
|---|---|---|
| Stereo present | Overlap | Reuse first |
| Microscope or camera | Partial coverage | Assess the gap |
| Shared lab system | Queue, schedule | Check frequency |
| External testing | Purchase costly | Compare turnaround |

Another case: the lab already owns a stereo DIC system. It measures three dimensions and includes in-plane results, with heavier calibration and operation. If its field and resolution cover the small specimen, reusing it beats buying a telecentric single camera. Check field and pixel density, depth and calibration, and scheduling conflicts. Duplicate purchase usually signals unchecked specs.

<a id="english-section-9"></a>

## The full cost account

| Cost item | Single camera | Stereo | Not worth when |
|---|---|---|
| Equipment | Camera, lens | Two cameras | Single point |
| Calibration, training | Planar target | Joint parameters | Low frequency |
| Speckle, specimens | Process needed | Process needed | One-off test |
| Acquisition | One channel | Two synchronised | Trend only |

A telecentric lens is not cheap; camera, coaxial illumination, speckle process, calibration and training all count. For a few tests a year, for one trend or one point of strain, fixed investment per test is heavy. With a fixed specimen, large batches and comparison across heights, the simple structure spreads cost.

<a id="english-section-10"></a>

## A go or no-go checklist

| Check | If yes | Verdict |
|---|---|---|
| Fits field | Large | Skip single camera |
| Clear out-of-plane | No depth | Move to stereo |
| Single-point strain | Extra data | Conventional method |
| Depth not met | Ratio fails | Fix approach |
| Stereo present | Duplicate | Reuse |

Order is clear: size and field first, out-of-plane and depth second, single-point need third, existing equipment last. The list reserves it for the scene where it fits: small, mainly in plane, enough depth, full-field wanted.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the measurement need

State whether full-field distribution or one point is wanted, and whether out-of-plane data is needed.

### 2. Check specimen and field

Measure specimen size, smallest feature and height difference; judge whether one field covers it.

### 3. Check motion and depth

Estimate compression travel, add height difference, and judge whether constant magnification holds inside depth.

### 4. Take stock of equipment

Check whether a stereo system already exists; assess reuse feasibility and scheduling.

### 5. Decide

Use the telecentric camera when conditions hold; otherwise switch to a point method, stereo, or reuse.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Inside this reverse check, XTDIC is a tool for the right case, not a default. Its telecentric form returns full-field displacement and strain at one scale in small, in-plane compression tests, using a high-resolution camera for tiny features and a planar target for calibration. The conditions line up only when the specimen is small, motion is small, depth covers the stroke and full-field distribution is wanted. Fail one and strength becomes burden: large specimens do not fit, clear out-of-plane motion is unreadable, thin depth breaks constant magnification, single-point needs make the setup surplus. Boundaries are selection criteria.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not for large specimens?

High magnification and field pull against each other: magnification drops and real length per pixel grows, or the specimen does not fit.

### Can a single camera still work with out-of-plane motion?

Inside depth and without depth data, yes. Beyond it images defocus, correlation fails, and one view gives no out-of-plane component; move to stereo when depth matters.

### When is a point method more worthwhile?

For one point or section, a pass-or-fail check or low-frequency sampling, a gauge or extensometer is cheaper and direct; a full-field system is surplus.

<a id="english-section-14"></a>

## Conclusion

The virtues of telecentric single-camera DIC live in its conditions. Small enough to fit, little out-of-plane motion, enough depth and full-field distribution wanted: with all four, it is simple, consistent and easy to learn; miss one and its strengths turn into limits. Rule out oversized, clear out-of-plane, single-point, shallow-depth and existing-stereo cases, then see whether the remainder deserves investment. Knowing when not to use it is part of knowing how.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
