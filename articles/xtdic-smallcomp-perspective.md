# 离面位移与台阶高度：透视效应怎么把平面应变带偏

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 压缩试验里试样一沿 Z 向动，或表面有台阶、孔洞、凸起，普通镜头就会把离面变化记成面内位移。这篇只讲一件事：透视效应怎么一步步把平面应变带偏，远心镜头又在哪个环节把它切断。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [透视效应从哪来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [近大远小怎么落到像素上](#chinese-section-4)
- [Z 向离面位移的连锁反应](#chinese-section-5)
- [台阶、孔洞与凸起](#chinese-section-6)
- [局部倍率不一致如何传进应变场](#chinese-section-7)
- [远心镜头怎么切断这条链路](#chinese-section-8)
- [边界：哪些异常不是透视效应](#chinese-section-9)
- [试验中如何核对尺度一致性](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

平面应变测量有个隐含前提：图像上的位移就是表面内的位移。传统镜头打破了这个前提。它近大远小，试样沿 Z 向离面移动时，表面同一点在图像里的位置会跟着漂；表面有台阶、孔洞、凸起时，不同高度区域到镜头的距离不同，局部放大倍率也不一样。算法按像素换算位移，漂移和倍率变化都被记成面内变形：位移场出现虚假分量，应变场再被求导放大，原本平整的压缩面可能算出并不存在的应变梯度。远心镜头从光路设计上切断这条链路，让放大倍率不随工作距离变化，使平面应变测量在高度起伏和离面位移下仍然站得住。前提是离面行程留在景深内，行程一大，离焦又成新问题。

<a id="chinese-section-2"></a>

## 透视效应从哪来

透视是小孔成像的天然结果。镜头把三维空间投影到二维像面，物体沿光轴方向的距离变化会折算成横向放大倍率变化：近的变大，远的变小。人眼靠经验能接受这种折算，测量算法却不会区分。DIC 假定被测表面是一个平面，用标定得到的比例尺把像素位移换算成实际位移；这个假定在大视场、小变形的平面试样上问题不大，但小尺寸压缩试验恰好在这个环节最脆弱，因为位移量级小、高度起伏相对显著，几何比例的任何漂移都会占到不小的份额。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 关注点 | 传统镜头 | 远心镜头 |
|---|---|---|
| 离面位移 | 变成表观漂移 | 不改变图像比例 |
| 台阶两侧 | 局部倍率不同 | 全区域同尺度 |
| 标定换算 | 单点比例尺 | 视场内统一 |
| 平面应变 | 混入虚假分量 | 面内分量可信 |

表里对比的不是清晰度，而是几何关系。清晰度不够可以换相机，几何关系一旦被投影破坏，换算法意义有限。远心镜头之所以被放进压缩试验配置，不是为了更好的画质，而是为了让同一像素代表同一实际长度这件事在整个高度范围内成立。

<a id="chinese-section-4"></a>

## 近大远小怎么落到像素上

把透视效应拆开看，是两次映射。第一次，物体表面点到镜头的物距决定放大倍率，物距短一点，像就大一点；第二次，相机把像面离散成像素，像素坐标参与后续相关与标定换算。压缩中试样受力，沿光轴方向的位移只要有一点，第一次映射里的物距就变了。标定是在某个初始位置做的，比例尺按那个位置定；一旦试样挪动，这个比例尺已经不再对应真实尺寸。算法看到像素坐标在变，就认定表面点在面内移动，位移由此产生偏差。

<a id="chinese-section-5"></a>

## Z 向离面位移的连锁反应

| 离面形式 | 成像变化 | 被读成 |
|---|---|---|
| 靠近镜头 | 整体变大 | 横向膨胀 |
| 远离镜头 | 整体变小 | 横向收缩 |
| 倾斜 | 两侧比例不同 | 位移不均 |
| 鼓出 | 中心先变大 | 应变偏高 |

压缩不是纯平面内的加载。试样受力后会鼓出、倾斜或整体向镜头方向靠，这些都属于 Z 向离面位移。对传统镜头来说，向镜头靠近会让整片表面看起来变大，相关算法追踪到的表观位置向外扩；看上去像试样在横向膨胀，实际可能只是离面靠近。这种虚假的横向位移进入位移场后，求导得到的面内正应变会被抬高，泊松效应评估跟着偏。更麻烦的是它随载荷变化，无法用一个固定系数扣掉，只能靠光路本身避免。小尺寸试样刚度低、行程短，离面分量更容易占到一个可观的比例，这也是它在压缩试验里比在大构件上更突出的原因。

<a id="chinese-section-6"></a>

## 台阶、孔洞与凸起

| 特征 | 工作距离变化 | 局部倍率 | 后果 |
|---|---|---|---|
| 凸起 | 靠近镜头 | 偏大 | 位移被放大 |
| 孔洞 | 远离镜头 | 偏小 | 位移被压缩 |
| 台阶 | 分上下两段 | 突变 | 位移场断层 |
| 边沿 | 过渡带 | 不连续 | 应变尖峰 |

小尺寸复杂件难测，表面几何是一大原因。台阶、孔洞、凸起不是装饰，它们让同一张图里的工作距离各不相同。凸起顶部离镜头近，像素代表的实际长度小，同样的像素位移换算出来更大；孔洞底部离得远，反过来显得更小。DIC 的应变换算离不开相邻点的位移差，两个区域的位移各按不同的尺子算，交界的台阶边沿就会出现不真实的位移断层，求导之后变成应变尖峰。尖峰往往正好落在结构关注点上，容易被误读成应力集中，其实只是比例尺在边沿换了一把。

<a id="chinese-section-7"></a>

## 局部倍率不一致如何传进应变场

| 环节 | 出现的偏差 | 传到下一步 |
|---|---|---|
| 图像 | 比例尺不一致 | 位移换算偏 |
| 位移场 | 相邻区域接不上 | 梯度失真 |
| 应变场 | 虚假集中或抵消 | 判据失准 |
| 结论 | 误判危险点 | 试验结论偏 |

这条传递链值得记住：几何误差从图像进入，先污染位移，再污染应变。局部倍率偏低的地方位移被压小，倍率偏高的地方位移被放大，交界处位移梯度被拉开，应变就在那里鼓包；如果交界两侧刚好一高一低，梯度还可能被抵消，暴露出虚假的低应变区。压缩试验关心的屈服、开裂、失稳判据都建立在应变场上，输入的比例尺不统一，后面再精细的亚像素算法也只是把错误的几何关系算得更平滑。

<a id="chinese-section-8"></a>

## 远心镜头怎么切断这条链路

远心的做法是把物方主光线做成平行于光轴的一束，物体沿光轴前后移动，像的大小不跟着变，放大倍率因此与工作距离无关。投影到像素这一步，同一视场内每个像素代表的实际长度一致，不管它落在台阶顶面还是孔洞底部，只要还在景深里。这样前面讲的物距变化就不再进入映射链，离面位移只体现为离焦程度的轻微变化，而不是尺寸变化。需要说清的是，它切的是比例随高度变这条链路，不是让所有误差消失：离面位移本身仍可能让表面走出景深，照明、散斑质量也仍然影响相关。记住这条边界，就不会把远心当包治百病的药。

<a id="chinese-section-9"></a>

## 边界：哪些异常不是透视效应

| 现象 | 是透视效应吗 | 处理 |
|---|---|---|
| 整体比例漂移 | 是 | 远心镜头 |
| 台阶边沿尖峰 | 是 | 统一尺度 |
| 离焦导致模糊 | 否 | 控制景深 |
| 散斑脱落后误配 | 否 | 优化散斑 |
| 照明不均噪声 | 否 | 同轴照明 |

不是所有异常都该记在透视效应上。图像整体比例随载荷漂移、台阶两侧换算出不同尺度、边沿出现规律性尖峰，是透视的典型特征；离焦模糊、散斑脱落的误匹配、照明不均的噪声各有原因，换远心镜头不会自动变好。把异常分门别类，再决定改镜头、景深、散斑还是照明，比一味提高算法鲁棒性有效。

<a id="chinese-section-10"></a>

## 试验中如何核对尺度一致性

| 核对项 | 做法 | 判定 |
|---|---|---|
| 高度差 | 台阶上下各放标记 | 尺度应一致 |
| 离面行程 | 全程看特征尺寸 | 比例不应漂 |
| 景深 | 行程端点查清晰度 | 不糊为限 |
| 标定 | 全视场比例复核 | 误差应均匀 |

核对不一定靠额外设备。在台阶顶面和孔洞底部各取一对特征点，压缩前后量它们的像素间距与实际间距之比，若比值随载荷变化，说明比例尺在漂。同时看压缩行程两端的图像清晰度，边缘开始发软通常说明已经接近景深边缘。标定时把标定板放在不同高度各拍一组，比较换算结果，也能验证倍率是否真的恒定。检查放在试验前，比事后争论数据可信有用。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 标定高度与行程

量出试样台阶、孔洞、凸起的高度差和压缩行程，确认离面位移范围。

### 2. 选远心镜头与景深

按最大高度差和行程选镜头，核对最远端仍落在景深内。

### 3. 布置特征与散斑

在高低区域各布可追踪特征与散斑，让台阶两侧都有纹理。

### 4. 标定并做尺度基线

用二维平面标定板标定，记录初始比例尺与各高度区的换算关系。

### 5. 压缩采集与复核

同步记录载荷与图像，复核比例尺随载荷的变化和边沿应变。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在透视效应这条链路里，XTDIC 的定位是把尺度不随高度和行程变作为测量前提：单相机配远心镜头，压缩全程用同一比例尺换算面内位移，台阶、孔洞、凸起不再各自一套放大倍率，离面位移只要留在景深里就不改成像尺寸；高分辨率相机与亚像素算法再把位移场和应变场算细。成立条件要写清：离面位移不能超出景深，高低区域都要有可用散斑，标定比例尺要在全视场复核过。边界同样明确：它解决的是投影几何问题，不是所有误差；离面位移大到走出景深，或试样尺寸大到视场装不下时，这套配置不必要也不够用，应改用立体方案；若只想知道某个截面的平均应变，上全场远心系统就是配置过剩。

<a id="chinese-section-13"></a>

## 常见问答

### 透视效应和镜头畸变是一回事吗？

不是。畸变是光学系统把直线拍弯，靠标定可以修正；透视效应是投影本身的近大远小，随物距变化，只有让放大倍率不随距离变才能从源头处理。

### 试样表面有台阶，必须上远心吗？

看台阶高度差相对于位移量有多大，以及台阶两侧是否都参与应变计算。高度差小、离面位移小，普通镜头加修正也许能过；台阶边沿正好是关注区域，远心更省心。

### 离面位移在景深内就完全没影响了吗？

成像比例不变了，但离面位移仍会让表面轻微离焦，也可能带来照度变化。远心对离焦不敏感，散斑质量仍要盯住，景深边缘的帧要单独检查。

<a id="chinese-section-14"></a>

## 结语

透视效应的麻烦在于它不声不响：图像依然清晰，相关依然收敛，位移场和应变场却已经按变了形的比例尺算出来。小尺寸压缩试验里，离面位移和台阶高度正好是常态，这条隐形偏差因此格外值得防。远心镜头不是让测量变高级，而是把投影比例钉住，让平面应变的前提重新成立。动手前先量高度差、估行程、查景深，再决定要不要换镜头、换方案，思路就顺了。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Out-of-plane motion and height steps: how perspective biases in-plane strain

## Contents

- [Executive answer](#english-section-1)
- [Where perspective comes from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How near-larger-far-smaller reaches pixels](#english-section-4)
- [Chain reaction of Z motion](#english-section-5)
- [Steps, holes and bosses](#english-section-6)
- [How local magnification reaches strain](#english-section-7)
- [How a telecentric lens breaks the chain](#english-section-8)
- [Boundaries: what is not perspective](#english-section-9)
- [Checking scale consistency in a test](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

In-plane strain measurement assumes image displacement equals surface displacement inside the plane. A conventional lens breaks that assumption. It images nearer points larger, so when the specimen moves along Z the same point drifts in the image; steps, holes and bosses put regions at different distances and local magnification differs. The algorithm reads drift and scale change as in-plane deformation, so displacement gains false components and strain amplifies them. A telecentric lens cuts this chain, since magnification no longer follows distance; its premise is travel inside depth.

<a id="english-section-2"></a>

## Where perspective comes from

Perspective is natural to pinhole imaging. A lens projects three-dimensional space onto a sensor, and distance along the optical axis folds into lateral magnification: nearer is larger, farther smaller. DIC assumes a planar surface and converts pixel motion with a calibrated scale. Small compression tests are fragile here: displacements are small while height variation is significant, so scale drift takes a large share.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Concern | Conventional | Telecentric |
|---|---|---|
| Out-of-plane motion | Apparent drift | Scale unchanged |
| Step sides | Different magnification | One scale everywhere |
| Calibration | Point scale | Uniform scale |
| In-plane strain | False components | In-plane part reliable |

The table compares geometry, not sharpness. Weak sharpness yields to a better camera; geometry broken by projection does not yield to a better algorithm. A telecentric lens enters compression setups so one pixel stands for one actual length across the height range.

<a id="english-section-4"></a>

## How near-larger-far-smaller reaches pixels

Perspective works through two mappings. Object distance sets magnification, then the camera samples the image into pixels that feed correlation and calibration. Compression moves the specimen slightly along the optical axis, so object distance changes. Calibration was done at the start, so the recorded scale no longer matches real size; the algorithm reads pixel shift as in-plane motion.

<a id="english-section-5"></a>

## Chain reaction of Z motion

| Motion | Image | Read as |
|---|---|---|
| Toward lens | Surface enlarges | Lateral expansion |
| Away from lens | Surface shrinks | Lateral contraction |
| Tilt | Uneven scale | Uneven displacement |
| Bulge | Centre enlarges first | High local strain |

Compression is not purely in-plane loading: under force the specimen bulges, tilts or moves toward the lens. With a conventional lens, moving closer enlarges the whole surface, so correlation tracks positions outward; it looks like lateral expansion, though the part only came closer. This false displacement raises normal strain and biases Poisson assessment. The error follows load, so the optics must keep it out.

<a id="english-section-6"></a>

## Steps, holes and bosses

| Feature | Distance | Magnification | Effect |
|---|---|---|---|
| Boss | Closer | Larger | Overestimated |
| Hole | Farther | Smaller | Compressed |
| Step | Two levels | Jump | Field breaks |
| Edge | Transition | Discontinuous | Strain spikes |

Small complex parts are difficult largely because of surface geometry. Steps, holes and bosses put regions of one image at different working distances. A boss top is close, so each pixel covers less length and the same shift means more motion; a hole bottom sits far and means less. Strain needs differences between neighbouring displacements; with different rulers, the step edge shows a break that becomes a strain spike at the features of interest.

<a id="english-section-7"></a>

## How local magnification reaches strain

| Stage | Error | Carried |
|---|---|---|
| Image | Uneven scale | Displacement bias |
| Displacement | Neighbours misaligned | Gradient distorted |
| Strain | False concentration | Criteria misread |
| Conclusion | Critical point misjudged | Biased |

The chain: geometric error enters at the image, pollutes displacement, then strain. Where magnification is low displacement shrinks; where it is high displacement inflates; at the junction the gradient stretches and strain bulges. If the two sides oppose, the gradient cancels and a false low-strain zone appears. Yield, cracking and buckling criteria rest on strain, so sub-pixel algorithms only smooth a wrong geometry.

<a id="english-section-8"></a>

## How a telecentric lens breaks the chain

Telecentric optics make object-side chief rays parallel to the axis, so an object moving forward or back keeps its image size and magnification is independent of working distance. Within the field every pixel stands for the same actual length, on a step top or hole bottom, while inside depth of field. Object-distance variation then leaves the mapping chain, and out-of-plane motion appears as slight defocus, not size change. The lens cuts the scale-with-height link, not every error.

<a id="english-section-9"></a>

## Boundaries: what is not perspective

| Observation | Perspective? | Treatment |
|---|---|---|
| Overall scale drift | Yes | Telecentric lens |
| Step-edge spikes | Yes | One scale |
| Defocus blur | No | Depth of field |
| Speckle-loss mismatch | No | Better speckle |
| Lighting noise | No | Coaxial illumination |

Not every anomaly is perspective. Overall scale drifting with load, different scales on two sides of a step, and regular edge spikes are typical signs. Defocus blur, mismatches after speckle peels and noise from uneven lighting have their own causes; a telecentric lens will not cure them. Sorting anomalies before changing lens, depth of field, speckle or lighting beats pushing robustness.

<a id="english-section-10"></a>

## Checking scale consistency in a test

| Check | Method | Criterion |
|---|---|---|
| Height difference | Markers on step top, bottom | Scales agree |
| Travel | Track feature size during loading | Ratio holds |
| Depth of field | Sharpness at stroke ends | No blur |
| Calibration | Review scale across field | Error even |

Compare pixel spacing to real spacing for features on a step top and in a hole bottom, before loading and at several loads; a changing ratio means drift. Sharpness at stroke ends shows when the depth-of-field limit nears. Imaging the target at several heights during calibration also checks whether magnification stays constant.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Calibrate heights and stroke

Measure height differences of steps, holes and bosses plus the compression stroke; confirm the out-of-plane range.

### 2. Select lens and depth of field

Choose the lens by largest height difference and stroke; confirm the farthest surface stays within depth of field.

### 3. Place features and speckle

Place trackable features and speckle on high and low regions so both step sides carry texture.

### 4. Calibrate and record baseline

Calibrate with a planar target; record initial scale and conversion at each height region.

### 5. Compress, acquire and review

Record load and images together; review how scale changes with load and check edge strain.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Here XTDIC rests on one premise: scale is fixed across height and stroke. A single camera with a telecentric lens converts in-plane displacement with one scale throughout compression, so steps, holes and bosses carry no separate magnification, and motion inside depth of field does not resize the image. Conditions: travel stays within depth of field, both height regions carry speckle, and scale is checked across the field. Boundary: it treats projection geometry, not every error; when motion leaves depth of field or the specimen outgrows the field, the setup is insufficient, and one section-average strain makes it surplus.

<a id="english-section-13"></a>

## Frequently asked questions

### Is perspective the same as lens distortion?

No. Distortion bends straight lines and calibration corrects it; perspective is the projection itself and changes with object distance, so only fixed magnification addresses it.

### Must a stepped surface use a telecentric lens?

It depends on height difference against displacement and whether both sides enter strain. Small variation may pass; when the edge matters, telecentric optics is easier.

### Is out-of-plane motion harmless inside depth of field?

Scale no longer changes, but the surface still defocuses and lighting may vary. Telecentric lenses tolerate defocus, yet speckle still needs watching and frames near the limit need review.

<a id="english-section-14"></a>

## Conclusion

Perspective is quiet trouble: images stay sharp, correlation converges, yet displacement and strain were computed on a changed scale. In small compression tests, out-of-plane motion and height steps are routine, so this hidden bias deserves attention. A telecentric lens pins the projection scale so the planar-strain premise holds again. Measure height difference, estimate travel, check depth of field, then decide.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
