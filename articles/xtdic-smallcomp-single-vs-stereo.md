# 单相机还是双相机：稀疏纹理、标定成本与立体匹配风险

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 小尺寸复杂试样做压缩，单相机远心 DIC 和双相机立体 DIC 都能上场，差别在纹理和变形形式。这篇把结构、成本、标定和立体匹配的风险摆在一起，帮你判断哪种更合适。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [单相机还是双相机难在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [单相机系统的结构与成本](#chinese-section-4)
- [立体匹配为什么怕稀疏纹理](#chinese-section-5)
- [压缩试验的适用条件](#chinese-section-6)
- [哪些情况该转双相机](#chinese-section-7)
- [标定与操作的投入差异](#chinese-section-8)
- [分辨率门槛](#chinese-section-9)
- [选择时的常见误判](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

小尺寸复杂试样压缩，单相机远心 DIC 和双相机立体 DIC 都能上场，分歧不在谁更先进，而在被测件给什么样的纹理、测什么样的变形。单相机结构简单、成本更低、标定更快，一块二维平面标定板就能完成；更关键的是它只在单幅图像内做相关，不要求在两幅图之间寻找同一物理点的对应位置，纹理稀疏、重复或对比度低时反而省心。代价是只测面内。压缩试验的变形以面内为主、离面位移留在远心景深内时，单相机是合适、高效的选择；一旦离面位移明显、需要真实三维变形，单相机就不够，得回到双相机立体。选之前先答两个问题：纹理好不好找对应，离面位移有多大。

<a id="chinese-section-2"></a>

## 单相机还是双相机难在哪

双相机立体 DIC 的精度建立在一个前提上：左右两幅图能可靠地找到同一个物理点的对应位置，也就是立体匹配。这个前提在纹理丰富、随机、对比度好的表面上很自然；在小尺寸复杂件上却未必。表面小，散斑颗粒做得细，低频纹理少，局部图案容易相似；台阶、孔洞、凸起造成遮挡和视角差异；压缩中表面还会倾斜。单相机没有这道匹配关卡，代价是放弃深度。两种方案的分歧，本质是拿深度换匹配鲁棒性。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 单相机远心 | 双相机立体 |
|---|---|---|
| 面内位移与应变 | 直接给出 | 先重建再投影 |
| 离面位移 | 只表现为离焦 | 可重建三维 |
| 稀疏重复纹理 | 单幅内相关 | 匹配容易出错 |
| 系统与标定 | 简单、二维标定板 | 双机、内外参联合 |

表里第一行与第二行决定了一切。只要变形以面内为主，单相机给出的就是最终要的量，双相机重建三维再投回平面，多了一道误差传递；如果离面位移不可忽略，单相机给出的面内分量就掺进了透视造成的假象，只有双相机能把真实三维位移分开。第三、四行是成本项：纹理越难匹配、标定越费工，单相机的相对优势越大。

<a id="chinese-section-4"></a>

## 单相机系统的结构与成本

| 环节 | 单相机 | 双相机 |
|---|---|---|
| 相机数量 | 一台 | 两台 |
| 标定件 | 二维平面标定板 | 标定板加转换件 |
| 同步 | 无需 | 两机需同步 |
| 空间占用 | 小 | 较大 |

单相机系统的结构可以很简单：一台相机、一只远心镜头、一套照明，光轴对准试样，压缩试验台上不用再为第二台相机找角度、留空间。成本相应更低，不只是相机数量少，还包括支架、同步和调试时间。标定也轻：远心镜头可以在整个视场保持恒定倍率，用一块二维平面标定板放在工作距离附近完成比例标定，一次标定，后面的试验沿用这组参数。对试验台空间紧张、试样又小的场合，这种简单本身就有价值——少一个相机，少一条同步线，少一处可能松动的位置。试样换了、行程调了，重新标定的代价也小，批量试验的节奏不会被标定拖住。

<a id="chinese-section-5"></a>

## 立体匹配为什么怕稀疏纹理

立体匹配要回答的问题是：左图里的一个点，在右图里对应哪一个点。做法是在极线附近搜索与它灰度分布最相似的区域。纹理越随机、特征越鲜明，匹配越明确；纹理稀疏，搜索就没了抓手；纹理重复，比如规则排列的微结构，可能有多个候选都相似，匹配就会选错，重建出扭曲的三维形状；对比度低，噪声与信号混在一起，相关峰不明显。小尺寸复杂件恰好容易同时碰到这几点：表面小、特征细、重复纹理多，台阶和凸起还带来遮挡，左图看得到右图未必看得到。单相机不需要跨视图找对应，这些风险直接绕开。

<a id="chinese-section-6"></a>

## 压缩试验的适用条件

| 条件 | 要求 | 压缩试验如何判断 |
|---|---|---|
| 变形形式 | 面内为主 | 看载荷与结构 |
| 离面位移 | 在远心景深内 | 实测或预估 |
| 纹理 | 单幅内可相关 | 不做立体匹配 |
| 标定 | 二维平面标定板可用 | 常规配置 |

单相机远心 DIC 在压缩试验里合适，靠的是几条条件同时成立。变形主要发生在平面内，离面位移相对小，而且留在远心镜头的景深范围内；表面纹理即使稀疏、重复或对比度低，只要单幅图像里有可用的局部梯度，相关就能工作；试验关心的是面内位移和应变，不需要重建离面轮廓。离面位移小是相对的，得和景深比，而不是和试样尺寸比。压缩行程一旦接近景深边缘，单相机的面内结果就开始失真。

<a id="chinese-section-7"></a>

## 哪些情况该转双相机

| 情形 | 单相机 | 双相机 |
|---|---|---|
| 明显离面位移 | 读不到 | 可重建 |
| 真实三维变形 | 仅面内 | 三维位移场 |
| 稀疏重复纹理 | 有优势 | 匹配风险高 |
| 大尺寸试样 | 视场难覆盖 | 可分区域 |

该转双相机的情况也要说清。试样在压缩中出现明显离面位移，比如鼓出、翘曲或整体前后移动超出景深，单相机读到的面内分量会被透视带偏，需要双相机把三维位移真正分开；试验目标本身就是三维变形场、离面轮廓或厚度方向变化，单相机从原理上给不出；试样尺寸大、单台相机视场覆盖不了而需要分区或多视角时，立体方案更合适。反过来，变形确实以面内为主时，上双相机不会让面内结果更准，只会带来匹配风险和标定成本。

<a id="chinese-section-8"></a>

## 标定与操作的投入差异

标定与操作的投入差异常被低估。双相机要标内外参：两台相机的相对位置、各自畸变、统一坐标系，标定件、流程和复核都更多；试验中相机支架一碰，外参就得重来。单相机用二维平面标定板标比例，流程短，复标快。操作上，单相机图像少一半，存储与计算压力小；双相机多一路同步，两台相机的曝光与帧率必须一致，否则立体匹配对不上。对批量的小尺寸压缩试验，这些差异累加起来，往往比单次精度的差别更影响能不能做完。

<a id="chinese-section-9"></a>

## 分辨率门槛

| 项目 | 单相机高分辨率 | 双相机 |
|---|---|---|
| 单幅像素 | 全部用于试样 | 分摊到重叠视场 |
| 像素实际长度 | 细 | 较粗 |
| 追平细节 | 参考基准 | 需更高规格 |

分辨率也影响选择。小尺寸试样要看清微小特征，最终落在相机像素上；单相机用高分辨率机型，500 万像素以上，整幅画面的像素都用来分辨试样表面，没有为第二视角分摊。双相机为了同时拍到重叠视场，单台相机覆盖的区域更宽，同样的像素数摊到更大的范围，每个像素代表的实际长度更粗；要追平单相机对微小特征的分辨，双相机往往需要更高规格的相机或更长的镜头，成本再上一层。分辨率和视场是一对矛盾，两台相机并不自动带来更高的细节。

<a id="chinese-section-10"></a>

## 选择时的常见误判

| 误判 | 实际情况 |
|---|---|
| 双相机一定更准 | 面内为主时未必 |
| 单相机便宜都选它 | 离面明显时不够 |
| 纹理差靠算法补 | 立体匹配有极限 |
| 看相机总数比像素 | 看单幅像素密度 |

选择时常见的误判，是把相机数量当成精度等级。双相机的优势在三维，不在面内；单相机的优势在简单与匹配鲁棒，不在深度。另两个误判也常见：一是纹理不好就靠算法硬扛，立体匹配在稀疏、重复纹理上的失败是信息不足，不是算力不足；二是只看总像素，两台低分辨率相机拼不出单台高分辨率相机的细节。把需求按面内、离面、纹理、视场四项写下来，对照两边，答案通常比凭印象清楚。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确变形构成

先判断压缩变形以面内为主还是含明显离面分量，明确要不要三维。

### 2. 评估表面纹理

检查表面是稀疏、重复、低对比还是随机丰富，评估立体匹配可行性。

### 3. 量景深与行程

用远心镜头景深对照离面行程，确认单相机能否覆盖整个压缩过程。

### 4. 定方案与标定

条件满足选单相机加二维平面标定板；否则选双相机并做联合标定。

### 5. 采集与交叉验证

同步记录载荷与图像，用少量截面或位移计对照，复核面内结果。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在小尺寸压缩里更常以单相机配远心镜头的形态出现：一套结构简单、成本更低的系统，用二维平面标定板完成标定，靠恒定放大倍率把高度差和压缩中的离面位移挡在比例之外，只做单幅内相关，不碰稀疏纹理的立体匹配难题。它擅长的是面内位移与应变，高分辨率与亚像素算法负责微小特征。成立条件要讲在明处：变形以面内为主，离面位移留在远心景深内，单幅纹理有可用梯度，试验要的是面内结果。边界也要讲在明处：离面位移明显超出景深、需要真实三维位移场，单相机就不够，应改双相机；试样尺寸大到视场装不下，单相机同样力不从心；若只需单点应变读数，这套全场系统属于配置过剩，也不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 稀疏纹理为什么单相机反而占优？

立体匹配要在两幅图里找同一物理点的对应，稀疏、重复纹理候选多、容易选错；单相机只在单幅内做相关，不需要跨视图对应，天然避开了这一步。

### 双相机是不是任何情况都更好？

不是。它换来的是三维重建能力，代价是标定更复杂、对纹理要求更高；变形以面内为主时，这些投入换不回面内精度的提升。

### 单相机的二维标定板够用吗？

在远心恒定倍率、景深覆盖试样的前提下，一块二维平面标定板能确定比例尺度，流程短；但离面行程超出景深，标定再准也补不回失真的面内数据。

<a id="chinese-section-14"></a>

## 结语

单相机还是双相机，说到底是先问变形长什么样，再问纹理给不给面子。小尺寸压缩试验里，变形多在平面内，离面位移有限，表面纹理又常常稀疏重复，单相机配远心镜头把结构、成本、标定和匹配风险一并降了下来。这套选择有明确的条件，也有明确的边界：条件满足时它合适、高效；离面明显、要大视场或要真三维时，双相机才是该走的路。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Single camera or stereo: sparse texture, calibration cost and matching risk

## Contents

- [Executive answer](#english-section-1)
- [Where the choice gets hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Structure and cost of a single camera](#english-section-4)
- [Why stereo matching dislikes sparse texture](#english-section-5)
- [Conditions for compression tests](#english-section-6)
- [When to move to stereo](#english-section-7)
- [Calibration and operating effort](#english-section-8)
- [The resolution threshold](#english-section-9)
- [Common misjudgements](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

For small complex specimens in compression, single-camera telecentric DIC and stereo both apply; the difference lies in texture and deformation, not rank. A single camera is simpler, cheaper and faster to calibrate with one planar target, and correlates inside one image without seeking the same point in a second view, which suits sparse, repeated or low-contrast texture. When deformation is mainly in plane and travel fits depth of field, it is fitting and efficient; with clear out-of-plane motion, stereo is needed.

<a id="english-section-2"></a>

## Where the choice gets hard

Stereo DIC rests on one premise: the same physical point can be matched reliably across left and right images. Random, rich, high-contrast texture makes that easy; small complex parts do not always offer it. Surfaces are small, speckle fine, low-frequency texture scarce, steps and bosses cause occlusion, and the surface tilts during compression. The trade is depth for matching robustness, or matching risk for depth.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Single camera | Stereo |
|---|---|---|
| In-plane strain | Direct | Reconstruct, project |
| Out-of-plane motion | Defocus only | Reconstruct depth |
| Sparse texture | One-view correlation | Matching may fail |
| Calibration | Planar target | Joint parameters |

With mainly in-plane deformation a single camera reports the wanted quantity, while stereo reconstructs depth and projects back, adding an error path. With out-of-plane motion, a single camera mixes perspective artefacts into in-plane data; only stereo separates true three-dimensional displacement. Harder texture and heavier calibration favour the single camera.

<a id="english-section-4"></a>

## Structure and cost of a single camera

| Stage | Single camera | Stereo |
|---|---|---|
| Cameras | One | Two |
| Calibration | Planar target | Target plus frame |
| Synchronisation | None | Two cameras |
| Footprint | Small | Larger |

A single-camera system can be one camera, one telecentric lens and one lighting unit, with no second camera to position on a compact stage. Cost is lower in mounts, synchronisation and setup time. The telecentric lens holds constant magnification, so one planar target sets the scale and later tests reuse it.

<a id="english-section-5"></a>

## Why stereo matching dislikes sparse texture

Stereo matching asks which point in the right image corresponds to a given point in the left, searching along the epipolar line for the most similar gray pattern. Random texture with distinct features makes the match clear; sparse texture leaves nothing to grip; repeated texture offers similar candidates, and matching may pick the wrong one, bending the reconstructed shape; low contrast buries the peak in noise. Small complex parts often combine a small area, fine features, repeated texture and occlusion. A single camera never searches across views.

<a id="english-section-6"></a>

## Conditions for compression tests

| Condition | Requirement | How to judge |
|---|---|---|
| Deformation | Mainly in plane | Load and structure |
| Travel | Inside depth | Measure or estimate |
| Texture | Correlates in one image | No stereo matching |
| Calibration | Planar target | Standard |

Several conditions must hold together: deformation occurs mainly in plane; out-of-plane travel stays inside depth of field; even sparse texture works if one image holds local gradient; and the target is in-plane displacement and strain. The second is most often missed: small is relative to depth of field, not specimen size. Once travel nears the depth limit, in-plane results drift; the limit belongs to the method.

<a id="english-section-7"></a>

## When to move to stereo

| Case | Single camera | Stereo |
|---|---|---|
| Clear out-of-plane | Blind | Reconstructs |
| True 3D field | In-plane only | Full field |
| Sparse texture | Favoured | Matching risk |
| Large specimen | Hard to cover | Can tile |

Move to stereo when the specimen bulges or warps beyond depth of field, because the in-plane part then carries perspective bias; when the target is a three-dimensional field or out-of-plane profile; or when the specimen outgrows one field. If deformation is genuinely in plane, a second camera does not improve the result; it imports matching risk and calibration cost.

<a id="english-section-8"></a>

## Calibration and operating effort

Calibration and operating effort are often underestimated. Stereo needs internal and external parameters: relative camera position, distortion of each, one coordinate frame, with more targets, steps and checks; a bumped mount means recalibration. A single camera sets scale with a planar target, so recalibration is quick, and it stores half the images. Stereo adds a synchronisation channel, and exposure and frame rate must agree or matching fails. In batch tests such differences decide whether work finishes.

<a id="english-section-9"></a>

## The resolution threshold

| Item | Single high-resolution | Stereo |
|---|---|---|
| Pixels per view | All on specimen | Shared across overlap |
| Real length per pixel | Finer | Coarser |
| Matching detail | Reference | Higher grade needed |

Resolution also shapes the choice. A single camera above 5 million pixels spends every pixel on the specimen surface, sharing nothing with a second view. Stereo cameras cover overlapping fields, so at equal pixel count each pixel stands for a longer real length. Matching a single camera on detail usually costs higher-grade cameras or longer lenses.

<a id="english-section-10"></a>

## Common misjudgements

| Misjudgement | Reality |
|---|---|
| More cameras, better | Not for in-plane motion |
| Single camera cheap | Not when depth matters |
| Algorithms fix texture | Matching has limits |
| Count total pixels | Check pixel density |

The commonest misjudgement takes camera count for accuracy class. Stereo wins in depth, not in plane; a single camera wins in simplicity and matching robustness, not in depth. Two others recur: expecting algorithms to rescue poor texture, when matching fails from missing information rather than compute; and counting total pixels, when two lower-resolution cameras cannot reproduce one high-resolution camera's detail.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the deformation

Judge whether compression deformation is mainly in plane or carries out-of-plane motion; state whether depth is needed.

### 2. Assess surface texture

Check whether texture is sparse, repeated, low-contrast or random and rich; judge stereo matching feasibility.

### 3. Compare depth and travel

Set out-of-plane travel against telecentric depth of field; confirm one camera covers the stroke.

### 4. Choose setup and calibrate

Choose one camera with a planar target when conditions hold; otherwise use stereo with joint calibration.

### 5. Acquire and cross-check

Record load and images together; compare a few sections or displacement gauges against the in-plane result.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In small compression work, XTDIC more often appears as one camera with a telecentric lens: a simple, lower-cost system calibrated with a planar target, using constant magnification to keep height differences and compression travel out of the scale, correlating within one image and avoiding stereo matching on sparse texture. It measures in-plane displacement and strain. Conditions: deformation is mainly in plane, travel stays inside depth of field, and one image carries usable gradient. Boundaries: clear out-of-plane motion or a true three-dimensional field needs stereo; a specimen that outgrows the field defeats one camera; single-point strain monitoring makes a full-field setup surplus.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does sparse texture favour a single camera?

Stereo matching seeks the same point in two views, and sparse or repeated texture offers many candidates and wrong picks. A single camera correlates within one image and needs no cross-view correspondence.

### Is stereo always better?

No. It buys depth at the price of heavier calibration and stricter texture demand. When deformation is mainly in plane, those costs return no better in-plane accuracy.

### Is a planar target enough for a single camera?

With constant magnification and the specimen inside depth of field, one planar target sets the scale. If travel leaves depth of field, no calibration recovers distorted data.

<a id="english-section-14"></a>

## Conclusion

Single or stereo comes down to asking how the deformation looks, then whether the texture cooperates. In small compression tests, deformation is mostly in plane, out-of-plane travel is limited, and texture is often sparse or repeated, so one camera with a telecentric lens lowers structure, cost, calibration and matching risk together. When depth, a wide field or true three dimensions matter, stereo is the road.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
