# 恒定放大倍率：远心镜头怎么在整个视场统一尺度

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 小尺寸复杂件做压缩，表面高低不一，试样还会前后移动，普通镜头的放大倍率跟着变，一张图里就有好几把尺子。远心镜头把放大倍率做成常数，这篇讲清它靠什么做到、在什么范围内成立、压缩试验要核对哪几件事。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [一把尺子为什么难](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [物方主光线与光轴平行](#chinese-section-4)
- [倍率不随工作距离变化](#chinese-section-5)
- [景深：恒定倍率只在有限高度内成立](#chinese-section-6)
- [高度起伏区域的尺度一致](#chinese-section-7)
- [统一尺度如何避开系统误差](#chinese-section-8)
- [压缩试验的适用条件](#chinese-section-9)
- [容易混淆的几个边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

普通镜头下，放大倍率随工作距离变化，同一张图里不同高度的区域各有一把尺子；小尺寸复杂件表面有台阶、孔洞、凸起，压缩中还会离面位移，这把尺子就跟着晃。远心镜头让物方空间的主光线都平行于光轴，物体前后挪动不改变成像大小，放大倍率写成一个常数。全视场、全高度范围只要在景深内，都用同一尺度把像素换算成位移，高度差和离面行程不再各自生出比例偏差，位移场和应变场里那部分系统误差也就没了来路。成立条件同样直接：高度起伏和离面行程必须在景深以内；出了这个范围，恒定倍率不再有效，离焦接管误差。

<a id="chinese-section-2"></a>

## 一把尺子为什么难

测量位移和应变，本质是拿图像长度去换算真实长度，换算系数就是放大倍率。普通镜头只有一个标称倍率，实际值是物距的函数：物体靠近一点倍率大一点，远一点倍率小一点。平面试样把这个函数压成一个点，因为全表面物距一致；小尺寸压缩试验压不住。表面高度有起伏，压缩又让试样沿光轴移动，同一测量区域的物距在不同时刻、不同位置都不一样。标定只在一个位置做过一次，比例尺拿去量别的高度，就不再是原来的尺子。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 远心镜头给什么 | 不满足会怎样 |
|---|---|---|
| 全区域同尺度 | 倍率不随工作距离变 | 高低区换算不一致 |
| 压缩全程稳定 | 景深罩住行程 | 超出后离焦失稳 |
| 微小特征换算 | 高分辨率相机 | 像素尺度太粗 |
| 高度起伏表面 | 视场内统一比例 | 台阶边沿出假应变 |

表里四项指向同一件事：尺子要在空间和时间上都稳住。远心镜头负责空间上的稳定，景深负责行程内的稳定，相机分辨率负责尺子刻度的粗细。三样里少了哪一样，另外两样都补不上：倍率再恒定，像素不够也分辨不清细小筋条；分辨率再高，试样走出景深照样糊；景深够深，镜头本身若近大远小，高度差依旧变成倍率差。

<a id="chinese-section-4"></a>

## 物方主光线与光轴平行

| 光学安排 | 普通镜头 | 远心镜头 |
|---|---|---|
| 物方主光线 | 随视场倾斜 | 平行于光轴 |
| 有效倍率 | 随物距改变 | 基本为常数 |
| 视场边缘 | 与中心略不同 | 与中心一致 |
| 投影方式 | 中心透视 | 近似平行投影 |

理解远心，抓住物方主光线就够了。普通镜头的主光线像扇面一样从镜头张开，不同位置的点，光线与光轴夹角不同，物体沿光轴移动时各点的放大变化也不完全一样。远心镜头在物方加了一组光学元件，把主光线整理成一束与光轴平行的线。物体沿光轴移动，这些光线仍以同样几何关系落到像面，像的大小不变。

<a id="chinese-section-5"></a>

## 倍率不随工作距离变化

| 工作距离变化 | 普通镜头 | 远心镜头 |
|---|---|---|
| 靠近镜头 | 成像变大 | 尺寸不变 |
| 远离镜头 | 成像变小 | 尺寸不变 |
| 压缩回弹 | 比例来回漂 | 比例不动 |
| 多高度区域 | 各段倍率不同 | 全图同一倍率 |

恒定放大倍率带来的直接结果，是工作距离从变量变成常量。压缩试验里试样会鼓出、回弹、轻微倾斜，普通镜头下每一项都伴随一次倍率变化；远心镜头下，只要还在景深内，这些动作只改变离焦程度，不改变成像尺寸。对 DIC 来说这很关键：相关算法追踪的是像素位移，乘以的倍率若与高度和时刻无关，像素位移就只对应面内位移。标定也简化成一次求常数，二维平面标定板放在某个位置标好，整个视场共用这组参数，不必为每个高度区单独换算。

<a id="chinese-section-6"></a>

## 景深：恒定倍率只在有限高度内成立

| 情形 | 倍率是否恒定 | 图像是否可用 |
|---|---|---|
| 行程在景深内 | 恒定 | 清晰，可相关 |
| 行程到景深边缘 | 恒定 | 开始发软，需复核 |
| 行程超出景深 | 不适用 | 模糊，易失配 |
| 高度差超出景深 | 不适用 | 高处或低处糊 |

远心镜头不是无条件的尺子。恒定倍率只在景深范围内成立，这是它最需要讲清的边界。景深是镜头能同时保持清晰的高度区间，由光圈、倍率和工作距离共同决定；倍率越高、视场越小，景深往往越浅。小尺寸试验常用高倍率，景深本来就薄，压缩行程和表面高度差加起来稍大一点，试样高低两端就会有一端先模糊。模糊图像里散斑边缘发虚，相关窗口找不到稳定梯度，算出的位移漂，再乘上恒定倍率也是漂的。

<a id="chinese-section-7"></a>

## 高度起伏区域的尺度一致

| 区域 | 到镜头距离 | 远心成像尺度 | 换算 |
|---|---|---|---|
| 凸起顶面 | 较近 | 同一倍率 | 同一尺度 |
| 台阶两侧 | 有落差 | 同一倍率 | 同一尺度 |
| 孔洞底部 | 较远 | 同一倍率 | 同一尺度 |
| 边沿过渡 | 连续变化 | 同一倍率 | 无跳变 |

台阶、孔洞、凸起是复杂件表面的常态，它们把同一片表面分成几段不同高度的区域。普通镜头下，凸起顶面离得近，成像偏大；孔洞底部离得远，成像偏小；同一张图里位移按两套系数换算，交界处就出现数学上的跳变。远心镜头把各段拉回同一倍率：凸起顶面、台阶两侧、孔洞底部，只要在景深内，像素尺寸对应的实际长度相同。高度差不再是误差来源，而只是图像里不同深度的位置信息。

<a id="chinese-section-8"></a>

## 统一尺度如何避开系统误差

系统误差和随机误差不一样，它不会因为多采几帧、换个算法就互相抵消。倍率随高度和行程变化，正属于这一类：误差方向固定，大小随位置变化，重复多少次都在同一处把位移拉大或压小。统一尺度把这类误差的入口关掉。位移场不再被局部的比例偏差扭曲，应变场求导时也不会在台阶边沿凭空鼓出尖峰；同一压缩载荷下，不同高度区域的应变可以直接比较，哪个区域先进入大变形、哪里存在应变集中，判断依据是同一把尺子量出来的，而不是靠人为挑系数去凑。

<a id="chinese-section-9"></a>

## 压缩试验的适用条件

| 条件 | 要求 | 压缩试验通常如何 |
|---|---|---|
| 变形形式 | 面内为主 | 多数满足 |
| 离面行程 | 在景深内 | 需实测确认 |
| 表面高度差 | 在景深内 | 需实测确认 |
| 散斑纹理 | 高低区都可用 | 需工艺处理 |

压缩试验常被当作远心单相机的典型场景，因为变形以面内为主。但条件要逐条落到自己的试样上。第一，离面行程有多大，要从载荷与试样刚度估出来，或预试验实测，不能默认它小；第二，表面高点与低点的落差是多少，叠加行程后是否仍在景深内；第三，凸起顶面和孔洞底部能不能都做出可用散斑，高低区纹理都要有梯度；第四，关心的是不是面内位移与应变，如果有明显离面变形需要重建，单相机就不够用了。

<a id="chinese-section-10"></a>

## 容易混淆的几个边界

| 说法 | 准确理解 | 处理 |
|---|---|---|
| 远心对所有高度恒定 | 只在景深内 | 核对行程 |
| 远心没有透视 | 消除倍率随高度变 | 仍需控景深 |
| 倍率恒定就不失真 | 离焦仍影响相关 | 查清晰度 |
| 单相机可测三维 | 只测面内位移 | 三维需立体 |

远心常被说得过满。恒定倍率成立的前提是成像清晰，景深之外这条性质无从谈起；它把透视造成的倍率变化挡掉，但离焦、照明不均、散斑脱落下滑等问题照旧存在。单相机只给出面内位移，试样若发生明显离面变形，不能因为镜头是远心就把它当作三维测量。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 量高度差与行程

量出试样表面高点与低点的高度差，估算压缩全程的离面行程。

### 2. 选倍率与工作距离

按视场和最小特征定倍率，再按高度差与行程选工作距离。

### 3. 核对景深余量

把高度差、行程与景深三者对齐，确认全程在景深内留有余量。

### 4. 标定与散斑

用二维平面标定板标定，在高低区域分别检查散斑对比度与梯度。

### 5. 压缩采集与复核

同步采集载荷与图像，核对全程倍率一致性并剔除模糊帧。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 用远心镜头做的事，说到底是把放大倍率从变量变成常数。单相机配恒定倍率镜头，整个视场、整个高度范围按同一尺度换算面内位移，台阶、孔洞、凸起不再各有一套系数；高分辨率相机把微小特征落到足够像素上，亚像素算法再把位移精确到像素以下。成立条件要摆在前面：高度差与离面行程都落在景深内，高低区域都有可用散斑，测量目标是面内位移与应变。边界也摆在前面：行程或高度差超出景深，恒定倍率不再成立，需要重新选镜头或改方案；试样尺寸大到视场装不下，或关心明显离面变形，这套单相机配置既不必要也不够用；只做单点应变监测时，整套全场系统属于配置过剩。

<a id="chinese-section-13"></a>

## 常见问答

### 恒定倍率是说所有高度都准吗？

只在景深内。景深内倍率不随高度变，成像清晰可相关；超出景深，图像先模糊，倍率恒定也失去了意义。

### 远心镜头是不是把透视问题都解决了？

它解决倍率随工作距离变这一项，离焦、照明不均、散斑脱落的影响仍在；明确这一点，才不会对结果有不切实际的预期。

### 压缩试验一定要用远心吗？

变形以面内为主、高度差和行程都在景深内时，它让尺度统一；若试样高度差很小、普通镜头标定后误差可接受，也可以不上。

<a id="chinese-section-14"></a>

## 结语

远心镜头的价值不在复杂，而在把一个变量按住不动。放大倍率一旦不随工作距离变化，高度差不再是误差，压缩行程也不再是误差，位移和应变回到同一把尺子上。选它之前先做三件事：量高度差、估离面行程、查景深余量。三件事都对得上，恒定倍率才落到实处。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Constant magnification: how a telecentric lens unifies scale across the field

## Contents

- [Executive answer](#english-section-1)
- [Why one ruler is hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Chief rays parallel to the optical axis](#english-section-4)
- [Magnification independent of working distance](#english-section-5)
- [Depth of field: constant magnification has limits](#english-section-6)
- [One scale across height regions](#english-section-7)
- [How one scale avoids systematic error](#english-section-8)
- [Conditions for compression tests](#english-section-9)
- [Easily confused boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Conventional lenses change magnification with working distance, so regions at different heights share one image but not one ruler; small complex parts also move out of plane in compression. A telecentric lens keeps object-side chief rays parallel to the optical axis, so moving the object forward or back does not change image size: magnification becomes a constant. Within depth of field, pixels convert to displacement with one scale. Conditions: height variation and travel stay inside depth of field; beyond it, defocus takes over.

<a id="english-section-2"></a>

## Why one ruler is hard

Displacement and strain come from converting image length into real length, and the factor is magnification. A conventional lens has one nominal value that is really a function of distance: closer is larger. A flat specimen reduces that function to one point; a small compression test cannot. Height varies and loading moves the specimen along the axis, so object distance differs by region and moment, and one calibration no longer fits.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Telecentric | If missing |
|---|---|---|
| One scale | Fixed magnification | Uneven scale |
| Stable stroke | Depth covers travel | Defocus |
| Tiny features | Resolution | Coarse pixels |
| Uneven surface | Uniform scale | Edge strain |

The rows point to one thing: the ruler must hold in space and time. The lens handles space, depth of field handles stroke, resolution handles graduations. None substitutes for another: pixels cannot resolve fine ribs, resolution cannot save a part outside depth of field, and depth cannot fix a scale that follows distance.

<a id="english-section-4"></a>

## Chief rays parallel to the optical axis

| Arrangement | Conventional | Telecentric |
|---|---|---|
| Chief rays | Tilt across field | Parallel to axis |
| Magnification | Varies with distance | Nearly constant |
| Field edge | Unlike centre | Same as centre |
| Projection | Central perspective | Near-parallel |

In a conventional lens, object-side chief rays fan out, so rays at different field positions change magnification differently as the object moves. Telecentric designs make chief rays parallel to the axis. As the object moves along the axis, those rays reach the sensor with the same geometry and image size holds.

<a id="english-section-5"></a>

## Magnification independent of working distance

| Working distance | Conventional | Telecentric |
|---|---|---|
| Closer | Image grows | Size unchanged |
| Farther | Image shrinks | Size unchanged |
| Rebound | Ratio drifts | Ratio holds |
| Height regions | Varies | One ratio |

Constant magnification turns working distance from a variable into a constant. During compression the specimen bulges, springs back or tilts; under a conventional lens each action changes magnification, while under a telecentric lens, inside depth of field, they change focus only. When the multiplier is independent of height and time, pixel shift maps to in-plane displacement. Calibration simplifies: one planar target yields a constant reused across the field.

<a id="english-section-6"></a>

## Depth of field: constant magnification has limits

| Case | Magnification | Usable? |
|---|---|---|
| Travel inside | Constant | Sharp |
| Travel at edge | Constant | Softening |
| Travel beyond | Not applicable | Blurred |
| Height beyond | Not applicable | End blurs |

Constant magnification holds only inside depth of field, the first boundary. Depth of field is the height range kept sharp, set by aperture, magnification and working distance; higher magnification usually means shallower depth. Small tests use high magnification, so depth is thin, and once travel plus height difference grows, one end blurs first.

<a id="english-section-7"></a>

## One scale across height regions

| Region | Distance | Ratio | Conversion |
|---|---|---|---|
| Boss top | Nearer | Same | Same scale |
| Step sides | Different | Same | Same scale |
| Hole bottom | Farther | Same | Same scale |
| Edge | Continuous | Same | No jump |

Steps, holes and bosses divide one surface into regions at different heights. Under a conventional lens a boss top is closer and larger, a hole bottom farther and smaller, so one image uses two factors and the junction jumps. A telecentric lens brings all regions back to one ratio while inside depth of field.

<a id="english-section-8"></a>

## How one scale avoids systematic error

Systematic error differs from random error: more frames or another algorithm will not average it away. Magnification varying with height and stroke is of that kind, with a fixed direction and position-dependent size, so every repeat stretches or compresses the same spot. One scale closes that entrance. Displacement is no longer twisted by local ratio bias, strain no longer grows a spike at a step edge, and regions at different heights compare directly under one load.

<a id="english-section-9"></a>

## Conditions for compression tests

| Condition | Requirement | In compression |
|---|---|---|
| Deformation | Mainly in plane | Usually met |
| Travel | Inside depth | Measure it |
| Height difference | Inside depth | Measure it |
| Speckle | Both levels usable | Process care |

Often compression is the typical case for one telecentric camera because deformation is mainly in plane. Still, each condition must be checked on the actual specimen. Estimate travel from load and stiffness or measure it beforehand. Check whether height difference plus travel stays inside depth of field. Check whether boss tops and hole bottoms both take usable speckle.

<a id="english-section-10"></a>

## Easily confused boundaries

| Claim | Precise reading | Treatment |
|---|---|---|
| Constant at all heights | Only inside depth | Check travel |
| No perspective | No ratio change | Control depth |
| No distortion | Defocus affects correlation | Check sharpness |
| One camera, 3D | In-plane only | Stereo |

Constant magnification presumes a sharp image; outside depth of field the property has no meaning. It blocks ratio change caused by perspective, while defocus, uneven lighting and speckle loss remain. A single camera reports in-plane displacement; with clear out-of-plane deformation, a telecentric lens does not make it three-dimensional.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Measure height difference and travel

Measure height difference between highest and lowest points; estimate out-of-plane travel for the full compression stroke.

### 2. Choose magnification and working distance

Set magnification by field and smallest feature; choose working distance from height difference and travel.

### 3. Check depth-of-field margin

Align height difference, travel and depth of field; confirm the whole stroke sits inside with margin.

### 4. Calibrate and check speckle

Calibrate with a planar target; check speckle contrast and gradient on high and low regions.

### 5. Compress, acquire and review

Acquire load and images together; review magnification consistency through the stroke and drop blurred frames.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns magnification from a variable into a constant with a telecentric lens. A single camera with a fixed-ratio lens converts in-plane displacement with one scale across the field and height range, so steps, holes and bosses carry no separate factors; sub-pixel algorithms refine displacement below a pixel. Conditions: height difference and travel stay inside depth of field, both levels carry speckle, and the target is in-plane strain. Boundaries: when either leaves depth of field, constant magnification stops and the lens or approach must change; when the specimen outgrows the field, or clear out-of-plane deformation matters, the setup is neither necessary nor sufficient; for single-point strain monitoring, a full-field system is surplus.

<a id="english-section-13"></a>

## Frequently asked questions

### Is constant magnification accurate at every height?

Only inside depth of field. Within it, magnification is independent of height and images stay sharp; beyond it images blur first.

### Does a telecentric lens solve every perspective issue?

It solves magnification changing with working distance. Defocus, uneven lighting and speckle loss remain, so expectations should stay modest.

### Must compression tests use a telecentric lens?

When deformation is mainly in plane and height difference plus travel fit depth of field, it unifies scale. With tiny height variation, a conventional lens can also serve.

<a id="english-section-14"></a>

## Conclusion

A telecentric lens is valuable not for complexity but for holding one variable still. Once magnification no longer follows working distance, height difference is no longer an error source and neither is compression travel; displacement and strain return to one ruler. Before choosing it: measure height difference, estimate out-of-plane travel, check margin. When all three agree, constant magnification becomes real.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
