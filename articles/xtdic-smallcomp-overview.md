# 小尺寸复杂试样压缩：单相机远心 DIC 怎么破解变形监测

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 小尺寸复杂结构件做压缩，表面有台阶、孔洞和凸起，压缩中还会离面位移，普通镜头的透视效应会把面内应变悄悄带偏。远心镜头加单相机 DIC 的思路，是把视场内的放大倍率固定住，再把微小特征看清。这篇把原理、选型和适用条件讲透。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [小尺寸压缩的难点](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [透视效应怎么带偏面内应变](#chinese-section-4)
- [高度差与局部放大倍率](#chinese-section-5)
- [远心镜头与恒定放大倍率](#chinese-section-6)
- [单相机与双相机的取舍](#chinese-section-7)
- [分辨率、亚像素与微小特征](#chinese-section-8)
- [散斑施加与同轴照明](#chinese-section-9)
- [什么情景下这套方案成立](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

小尺寸复杂结构件做压缩，麻烦是叠在一起的：表面有台阶、孔洞和凸起，高度不齐；压缩中试样又会沿 Z 向离面位移；面内变形量本就小，还要分辨焊点、微型梁、细小筋条这类微小特征。传统镜头近大远小，离面位移和高度差都会变成表观偏移和局部倍率变化，混进位移场与应变场。远心镜头让物方主光线平行光轴，放大倍率不随工作距离变化，只要在景深内，全视场就是同一把尺子。再配单相机和二维平面标定板，结构简单、标定快捷，还绕开稀疏纹理的立体匹配难题。成立条件也明确：变形以面内为主、离面位移留在景深里；试样一大或离面一明显，就该换思路。

<a id="chinese-section-2"></a>

## 小尺寸压缩的难点

小尺寸试样的压缩试验，不是把大试样按比例缩小那么简单。尺寸一缩，光学测量的老问题会被逐项放大：表面一点高度差，在视场里就是一段工作距离差；压缩位移量级本就小，混进离面分量后面内读数立刻可疑；表面还要分辨焊点、微型梁、细小筋条，对空间分辨率要求更高。散斑也更难做，表面又小又复杂，图案不好施加，照明均匀性也不容易控制。透视效应、高度差、分辨率、散斑，四件事凑在一起才难测。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 面内位移与应变 | 单相机加远心镜头 | 统一尺度 |
| 高度起伏表面 | 恒定放大倍率 | 局部倍率一致 |
| 压缩离面行程 | 景深罩住行程 | 表观位置不偏 |
| 微小特征 | 500 万像素以上相机 | 焊点筋条可辨 |
| 稀疏纹理 | 单相机免立体匹配 | 不靠对应点 |

表里的需求是一环扣一环的。想要统一尺度，镜头必须恒定放大倍率；想要在压缩行程中一直成立，景深就要罩住整个离面行程；想要看清微小特征，相机要到 500 万像素以上；想要在稀疏、重复纹理上不掉链子，单相机反而是优势。配置不是越贵越好，而是这几项彼此对齐：镜头、景深、分辨率、标定手段，缺一项都会露短。

<a id="chinese-section-4"></a>

## 透视效应怎么带偏面内应变

传统镜头的成像规律是近大远小：物体离镜头越近，图像里显得越大，越远越小。一旦试样压缩中沿 Z 向离面位移，或表面本身有高度起伏，同一点在不同时刻的成像比例就变了。算法并不知道高度在变，只会把图像上的表观位置偏移当成面内位移，位移场先被污染，求导得到的应变场再被放大一遍。小尺寸试样面内变形量小，这点系统误差的比重就更显眼。

<a id="chinese-section-5"></a>

## 高度差与局部放大倍率

| 表面特征 | 工作距离 | 传统镜头后果 |
|---|---|---|
| 凸起 | 离镜头更近 | 局部被放大 |
| 孔洞 | 离镜头更远 | 局部被缩小 |
| 台阶 | 分段各不相同 | 比例尺跳变 |
| 位移场 | 相邻区域接不上 | 应变场失真 |

结构件表面很少是平的。台阶、孔洞、凸起让不同区域到镜头的工作距离各不相同。传统镜头下，凸起离得近、局部放大倍率偏高；凹陷离得远、局部倍率偏低，同一张图里就出现了好几把尺子。DIC 的位移和应变是逐点按像素尺度换算的，比例尺一跳，相邻区域的位移场就接不上，应变场出现虚假的集中或抵消。这类误差不是算法精度不够，而是输入图像的几何关系已经不一致，靠后处理补不回来。

<a id="chinese-section-6"></a>

## 远心镜头与恒定放大倍率

| 光学特性 | 含义 | 对压缩试验 |
|---|---|---|
| 物方主光线 | 平行于光轴 | 不随高度偏折 |
| 放大倍率 | 不随工作距离变 | 全区域统一尺度 |
| 景深 | 覆盖有限高度范围 | 行程须落在其中 |
| 视场边缘 | 与中心同一比例 | 结果可比 |

远心镜头换了一条光学路线：物方空间的主光线平行于光轴，物体前后挪动，成像大小不变。放大倍率不随工作距离变化，视场边缘和中心保持同一比例尺。只要高度起伏落在景深内，台阶两侧、凸起与孔洞之间就是统一尺度，全区域可用同一套换算参数算位移和应变，局部倍率变化引入的系统误差不再进入数据。它也有边界：超出景深，离焦模糊照样让相关运算失稳，所以离面行程必须提前估清。

<a id="chinese-section-7"></a>

## 单相机与双相机的取舍

| 维度 | 单相机远心 | 双相机立体 |
|---|---|---|
| 系统结构 | 简单紧凑 | 两台相机 |
| 成本 | 较低 | 较高 |
| 标定流程 | 二维平面标定板 | 内外参联合 |
| 纹理要求 | 不挑纹理 | 依赖立体匹配 |
| 适用变形 | 面内为主 | 明显离面 |

双相机立体 DIC 要在左右两幅图里找到同一物理点的对应位置来重建三维，这一步叫立体匹配。小尺寸复杂件表面常纹理稀疏、重复或对比度低，匹配容易出错，算出的三维反而不可靠。单相机没这个问题：只在二维图像内做相关，不需要跨视图找对应点；结构更简单，成本更低，标定通常用一块二维平面标定板就能完成。代价是它只知道面内位移，所以适用条件要讲清：变形主要发生在平面内，离面位移较小、留在景深内。压缩试验多数满足，但也只是多数。

<a id="chinese-section-8"></a>

## 分辨率、亚像素与微小特征

小尺寸意味着每个像素代表的实际长度很小，微小特征能不能被分辨，直接决定测量有没有意义。远心镜头可以搭配高分辨率相机，500 万像素以上的机型在同样视场内能给出更多像素；再叠加上亚像素算法，位移与应变的解算精度可以进入像素以下。微电子焊点、微型梁、细小筋条这类对象，特征尺度小、边缘密集，空间分辨率不够时，相邻特征会糊成一片，相关窗口里没有可用的梯度，算法再巧也无从下手。分辨率和视场相互牵制，选型先想清楚要看的最小特征。

<a id="chinese-section-9"></a>

## 散斑施加与同轴照明

| 环节 | 难点 | 做法 |
|---|---|---|
| 散斑施加 | 表面小且起伏 | 喷涂或光刻 |
| 照明 | 高度差致受光不均 | 同轴照明 |
| 灰度值 | 整体高低不定 | 只看局部梯度 |
| 离焦 | 高度不同 | 远心不敏感 |

小尺寸复杂件的散斑不好施加：表面小、曲面多，喷涂颗粒不好控制；光刻则擅长规则、精细的图案，选哪种要看试样表面和特征尺度。照明同样受挑战，高度差让不同区域受光不均。好在这一环节 DIC 有容忍度：它不依赖灰度值整体高低，看的是局部灰度分布和相关性，照明略有不均也不至于失效；远心镜头对离焦不敏感，景深内高度不同的区域仍能保持清晰纹理。再配同轴照明，把光沿光轴均匀打上去，阴影和反光少很多，散斑图更干净。

<a id="chinese-section-10"></a>

## 什么情景下这套方案成立

| 情景 | 判断 | 建议 |
|---|---|---|
| 面内为主 | 离面在景深内 | 单相机远心 |
| 纹理稀疏重复 | 立体匹配易出错 | 单相机远心 |
| 试样尺寸大 | 视场装不下 | 另选立体方案 |
| 离面明显 | 超出景深范围 | 换立体 DIC |
| 只需单点应变 | 全场属于多余 | 常规手段即可 |

上这套方案之前，先过一遍情景。变形以面内为主、离面位移在景深内，表面纹理稀疏或重复、双相机匹配没把握，特征尺度很小、需要高分辨率，这些是单相机远心 DIC 的舒适区。反过来，试样大、视场装不下，或离面位移明显超出景深，单相机读不到真正的三维变形，应该回到立体 DIC；只关心某一个点的应变，全场测量就是配置过剩；表面完全做不出散斑、照明也稳不住，再多硬件也换不回可靠数据。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认试样与变形形式

量清试样尺寸、表面高度起伏和压缩行程，判断变形是否以面内为主。

### 2. 选镜头与校核景深

按最小特征选远心镜头，核对离面行程是否落在景深内，再定相机分辨率。

### 3. 制作散斑并布置照明

按表面条件选喷涂或光刻，布置同轴照明，检查全视场散斑对比度。

### 4. 标定与采集

用二维平面标定板完成标定，设定帧率与曝光，同步记录压缩载荷与图像。

### 5. 解算与复核

用亚像素算法解算位移与应变，复核高度差区域的尺度一致性，剔除异常帧。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这类试验里扮演面内变形的高分辨率记录者：单相机配远心镜头，靠恒定放大倍率把高度差和压缩离面位移带来的透视偏差挡在门外，用高分辨率图像和亚像素算法分辨微小特征的位移与应变，标定只用二维平面标定板，流程短、上手快。成立条件有三：变形以面内为主、离面位移落在远心景深内、表面能做出可用的散斑。边界也清楚：它不测真实三维，离面超出景深就不再成立，大尺寸试样装不进视场，单纯要一个单点应变值时整套配置就是多余。先看试样和行程，再定。

<a id="chinese-section-13"></a>

## 常见问答

### 远心镜头真能消掉透视效应吗？

在景深范围内可以。物方主光线平行光轴，放大倍率不随工作距离变，离面位移和高度差不再改变成像比例；超出景深，离焦模糊仍会影响相关计算。

### 单相机只测面内，压缩试验够用吗？

多数小尺寸压缩试验够用，因为变形以面内为主、离面位移小；但离面位移一旦接近或超出景深，就该换立体 DIC，不能拿面内数据硬撑三维结论。

### 纹理稀疏为什么单相机反而省心？

双相机要在两幅图里找同一物理点的对应点，稀疏、重复或低对比纹理容易匹配出错；单相机只在单幅图像内做相关，不跨视图找对应，避开了这道坎。

<a id="chinese-section-14"></a>

## 结语

小尺寸复杂件的压缩测量，难点不在某一个环节，而在高度差、离面位移和微小特征凑到了一起。远心镜头把缩放关系固定下来，单相机把系统做轻，高分辨率与亚像素把视野推到微小尺度，同轴照明和合适的散斑工艺把输入图像做干净。它们相互支撑，不是几个参数的堆叠。要不要用，先问三件事：变形是不是主要在面内，离面行程是否在景深内，是否真的需要全场而不仅是单点。答案清楚，配置就清楚。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Small complex specimens in compression: how single-camera telecentric DIC handles deformation

## Contents

- [Executive answer](#english-section-1)
- [Why small compression specimens are hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How perspective bias in-plane strain](#english-section-4)
- [Height steps and local magnification](#english-section-5)
- [Telecentric lenses and constant magnification](#english-section-6)
- [Single camera versus stereo](#english-section-7)
- [Resolution, sub-pixel and tiny features](#english-section-8)
- [Speckle application and coaxial illumination](#english-section-9)
- [Where this setup holds](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Small complex parts in compression stack difficulties: uneven height from steps, holes and bosses; out-of-plane Z motion during loading; tiny in-plane deformation; and features such as solder joints, micro beams and fine ribs. Conventional lenses image nearer objects larger, turning out-of-plane motion and height differences into apparent shifts and local magnification changes. A telecentric lens makes object-side chief rays parallel to the optical axis, so magnification does not change with distance; within depth of field the field shares one scale. A single camera with a planar target keeps calibration simple and avoids matching sparse texture across views. Conditions: in-plane deformation dominates, out-of-plane travel fits depth of field.

<a id="english-section-2"></a>

## Why small compression specimens are hard

Shrinking a specimen is not a matter of scale. A small height difference becomes a working-distance difference; a small compression displacement is suspect once out-of-plane motion leaks in; and solder joints, micro beams and fine ribs demand resolution. Speckle is harder on a small complex surface, and even lighting is difficult. Perspective, height difference, resolution and speckle arrive together.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Setup | Outcome |
|---|---|---|
| In-plane strain | Single camera, telecentric lens | One scale |
| Uneven height | Constant magnification | Matched magnification |
| Out-of-plane travel | Depth of field covers stroke | No apparent shift |
| Tiny features | Camera above 5 million pixels | Joints and ribs resolved |
| Sparse texture | No stereo matching | No correspondence needed |

The rows depend on each other. One scale needs constant magnification; staying valid through the stroke needs depth of field; tiny features need pixels; sparse texture favours one view. Specifications must line up, not pile up.

<a id="english-section-4"></a>

## How perspective bias in-plane strain

Conventional lenses follow simple perspective: nearer objects look larger. A flat specimen is fine, but once the part moves along Z or its surface varies in height, the imaging scale of the same point changes between frames. The algorithm sees apparent shifts and reads them as in-plane displacement; strain derived from that field amplifies the error. Small true deformation makes this error weigh more.

<a id="english-section-5"></a>

## Height steps and local magnification

| Feature | Distance | Effect |
|---|---|---|
| Boss | Closer | Locally magnified |
| Hole | Farther | Locally shrunk |
| Step | Varies | Scale jumps |
| Displacement | Misaligned | Strain distorted |

Real parts are rarely flat. Steps, holes and bosses put different regions at different working distances. A boss is closer and magnified, a recess farther and shrunk, so one image carries several rulers. DIC converts pixels point by point; when scale jumps, neighbouring fields no longer join and strain shows false concentration. The cause is inconsistent geometry.

<a id="english-section-6"></a>

## Telecentric lenses and constant magnification

| Property | Meaning | In compression |
|---|---|---|
| Chief ray | Parallel to axis | No height bending |
| Magnification | Independent of distance | One field scale |
| Depth of field | Limited height range | Stroke inside |
| Field edge | Same ratio | Regions comparable |

A telecentric lens takes a different route: chief rays run parallel to the axis, so image size stays fixed as the object moves forward or back. Magnification is independent of working distance, and centre and edge share one scale. While height variation stays inside depth of field, both sides of a step use one conversion. Beyond that range, defocus blurs correlation, so travel must be estimated first.

<a id="english-section-7"></a>

## Single camera versus stereo

| Aspect | Single camera | Stereo |
|---|---|---|
| Structure | Simple | Two cameras |
| Cost | Lower | Higher |
| Calibration | Planar target | Joint parameters |
| Texture | Indifferent | Matching needed |
| Motion | Mainly in-plane | Clear out-of-plane |

Stereo DIC reconstructs depth by matching the same physical point across two views; sparse, repeated or low-contrast texture makes that search error-prone. A single camera correlates within one image, needs no cross-view correspondence, is simpler and cheaper, and calibrates with one planar target. It loses depth, so conditions matter: in-plane deformation dominates and motion stays small inside depth of field. Most compression tests qualify, but only most.

<a id="english-section-8"></a>

## Resolution, sub-pixel and tiny features

Small parts mean each pixel covers a very short length, so resolving features decides whether measurement means anything. A telecentric lens pairs with a high-resolution camera above 5 million pixels, and sub-pixel algorithms push solving below the pixel grid. Solder joints, micro beams and fine ribs are small and edge-dense; too few pixels blur them and correlation windows lose usable gradient. Field and resolution pull against each other; decide the smallest feature first.

<a id="english-section-9"></a>

## Speckle application and coaxial illumination

| Stage | Difficulty | Practice |
|---|---|---|
| Speckle | Small, uneven | Spray or lithography |
| Lighting | Uneven | Coaxial illumination |
| Gray level | Varies | Local gradient only |
| Defocus | Different heights | Telecentric tolerant |

Spray particles are hard to control on curved surfaces, while lithography suits fine regular patterns, so the choice follows the surface. Lighting is uneven where height varies. DIC tolerates this: it uses local gradient and correlation rather than overall gray level, and a telecentric lens tolerates slight defocus inside depth of field. Coaxial illumination spreads light along the axis, cutting shadow and glare.

<a id="english-section-10"></a>

## Where this setup holds

| Scenario | Judgement | Suggestion |
|---|---|---|
| Mainly in-plane | Travel inside field | Single-camera telecentric |
| Sparse texture | Matching risky | Single-camera telecentric |
| Large specimen | Field will not fit | Other stereo setup |
| Out-of-plane | Beyond depth | Stereo DIC |
| One-point strain | Field redundant | Conventional means |

Check the scenario first. In-plane motion dominates, travel fits depth of field, texture is sparse or repeated and matching looks risky, and features are tiny: these are the comfortable cases. Large specimens that will not fit the field, or motion beyond depth of field, need stereo DIC. One gauge strain value makes full-field setup redundant.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm specimen and deformation mode

Measure specimen size, height variation and compression stroke; judge whether deformation stays mainly in plane.

### 2. Select lens and check depth of field

Choose a telecentric lens by smallest feature; confirm out-of-plane travel lies within depth of field.

### 3. Apply speckle and set lighting

Choose spray or lithography by surface condition, arrange coaxial illumination, check contrast across the field.

### 4. Calibrate and acquire

Calibrate with a planar target, set frame rate and exposure, record load and images together.

### 5. Solve and review

Solve displacement and strain with sub-pixel algorithms, check scale consistency across height steps, drop abnormal frames.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC acts as the high-resolution recorder of in-plane deformation: a single camera and telecentric lens keep perspective bias from height differences and out-of-plane travel out, high resolution and sub-pixel algorithms resolve tiny features, and a planar target keeps calibration short. Three conditions hold: deformation is mainly in plane, travel stays within depth of field, and the surface takes usable speckle. The boundary is plain: no true depth, failure beyond depth of field, no room for large parts, and redundancy when one gauge strain value suffices.

<a id="english-section-13"></a>

## Frequently asked questions

### Does a telecentric lens really remove perspective effects?

Within depth of field, yes. Chief rays run parallel to the axis, so magnification is fixed; beyond that range, defocus blurs correlation.

### Is a single camera enough for compression tests?

For most small compression tests, where deformation is mainly in plane, yes. Once travel nears or exceeds depth of field, stereo DIC is needed.

### Why is sparse texture easier for a single camera?

Stereo matching must find the same point in two views, and sparse, repeated or low-contrast texture invites errors. A single camera correlates within one image instead.

<a id="english-section-14"></a>

## Conclusion

Small complex specimens are hard because height variation, out-of-plane motion and tiny features arrive together. The telecentric lens fixes scale, the single camera keeps the system light, sub-pixel algorithms reach tiny features, and coaxial illumination with suitable speckle keeps images clean. Ask first: is deformation mainly in plane, does travel fit depth of field, and is a field needed at all.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
