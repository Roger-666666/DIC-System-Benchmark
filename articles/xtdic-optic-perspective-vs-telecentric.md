# 透视镜头与远心镜头：两种成像几何差在哪，DIC 该看哪几项

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两类镜头的成像几何](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [放大率随物距变化的差别](#chinese-section-4)
- [视差与形状保持](#chinese-section-5)
- [工作距离、景深与视场](#chinese-section-6)
- [哪类试样更吃镜头几何](#chinese-section-7)
- [常见误判：把镜头问题当算法问题](#chinese-section-8)
- [两类镜头的适用分界](#chinese-section-9)
- [换镜头前后的验证动作](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把透视镜头和远心镜头放在一起比较，差别不在于分辨率高低，而在于光线以什么角度进入镜头。透视镜头让一定范围内的斜射光线也能成像，物体近处成得大、远处成得小；远心镜头的物方主光线平行于光轴，入瞳位于无穷远，景深范围内物体沿光轴移动时像的大小不变。对单相机 DIC 来说，算法假设帧间只有面内变形，透视镜头却把离面位移翻译成放大率变化，再变成虚假的面内应变。选型盯住三项：放大率随物距是否稳定、视场边缘形状是否保持、景深能否覆盖预期离面位移。

<a id="chinese-section-2"></a>

## 两类镜头的成像几何

普通透视镜头，特别是有限共轭距镜头，入瞳位于有限距离，斜着射向镜头的光线也能被收集，于是同一物体近处成像大、远处成像小。远心镜头则不同：主光线在物方空间平行于光轴，入瞳在无穷远处，只有平行或非常接近平行于光轴的光线才能参与成像。

这种差异决定了后面的全部表现：一种是尺度随深度变化，一种是尺度在景深内被锁住。对 DIC 而言，镜头还决定了像素与毫米之间的换算系数，系数稳不稳、视场内是否一致，比边缘锐不锐更该先问。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 面内位移与应变 | 单相机 DIC 链路 | 追踪散斑亚像素位移，输出 U、V 与应变场 |
| 抑制离面位移干扰 | 物方远心镜头 | 景深内放大率恒定，近大远小被消除 |
| 保持视场边缘形状 | 消除透视畸变 | 视场边缘的正方形网格仍为正方形 |
| 试样表面轻微起伏 | 景深覆盖起伏范围 | 起伏范围内图像保持清晰 |
| 图像序列进入解算 | XTDIC 采集与全场计算 | 给出面内位移场与应变场 |

前四行是光学侧的考察点，最后一行落到采集与解算。表格给的是能力方向，具体镜头参数仍要与视场、景深、工作距离一起按现场确认。

<a id="chinese-section-4"></a>

## 放大率随物距变化的差别

| 镜头类型 | 放大率随物距 | 视场边缘形状 | 对 DIC 换算的影响 |
|---|---|---|---|
| 透视镜头 | 近大远小，随 Z 变化 | 方形易被看成梯形 | 同一物理长度对应不同像素数 |
| 远心镜头 | 景深内不变，超出景深失焦 | 保持原形 | 像素与毫米的换算基准稳定 |

放大率是 DIC 把像素位移换算成物理位移的尺子。透视镜头的这把尺子会随试样离镜头的远近伸缩：加载后试样稍微往镜头外挪一点，整幅图里的散斑像是被均匀放大，算法并不知道这是尺度变了，只会当成面内膨胀。远心镜头在景深范围内把尺子固定住。

恒定放大率只在景深内成立。一旦离面位移超出景深，图像失焦、散斑变糊，那已是图像质量下降，而不是放大率在变。

<a id="chinese-section-5"></a>

## 视差与形状保持

| 现象 | 透视镜头 | 远心镜头 |
|---|---|---|
| 视差 | 不同深度物体相对位置偏移 | 近平行成像，深度差不引起位置偏移 |
| 边缘形变 | 正方形网格边缘变梯形 | 正方形仍为正方形 |
| 中心与边缘一致性 | 换算系数不一致 | 全视场基准一致 |

视差指的是物体上离镜头远近不同的点，在像面上的相对位置会随深度改变。对带台阶、凹凸或初始弯曲的试样，透视镜头会让凸起处和凹下处按不同比例成像，散斑图案已经不再满足“只有面内变形”的前提。远心镜头只有近平行光轴的光线参与成像，深度差引起的横向位置变化被压下去，视场边缘的方形也保持方形。

<a id="chinese-section-6"></a>

## 工作距离、景深与视场

| 参数 | 透视镜头 | 远心镜头 |
|---|---|---|
| 工作距离 | 调焦范围宽松，可近可远 | 受镜头结构约束，需要预留工位 |
| 景深 | 与光圈、倍率相关 | 恒定放大率只在景深内成立 |
| 视场 | 容易做大 | 常用视场相对有限 |
| 选型余地 | 大 | 需按试样尺寸逐项匹配 |

两种几何带来的代价不同。透视镜头对工作距离宽容，代价是放大率跟着变；远心镜头把放大率锁住，却要求工位给出空间，景深有限，视场一般不容易做大。三件事要一起看：视场盖不盖得住测量区域，景深装不装得下预期离面位移，工作距离工位让不让得出来。

<a id="chinese-section-7"></a>

## 哪类试样更吃镜头几何

| 试样或工况 | 主要风险 | 对镜头几何的敏感度 |
|---|---|---|
| 平整、对中良好的板状试样 | 离面位移小 | 较低 |
| 带台阶、凹凸或初始弯曲的表面 | 深度差引起视差与尺度变化 | 高 |
| 加载中易发生面外挠曲的薄件 | 离面位移改变放大率 | 高 |
| 同时关注面外变形的工况 | 单相机无法给出 W | 需立体方案 |

试样表面越不平、加载路径越多带来面外运动，镜头几何的影响就越大。平整板件、对中良好、离面位移很小的准静态试验，透视镜头带来的偏差可能小到可以接受；带结构特征或容易挠曲的试样，深度差和离面位移同时存在，透视畸变会被放大成看得见的均匀偏差。

<a id="chinese-section-8"></a>

## 常见误判：把镜头问题当算法问题

| 观察到的现象 | 常见归因 | 更可能的根因 |
|---|---|---|
| 全场均匀偏正或偏负的应变 | 匹配算法不够稳 | 离面位移引起放大率变化 |
| 中心尚可、边缘偏差变大 | 畸变没修干净 | 透视畸变叠加视场位置差异 |
| 换子区尺寸后偏差仍在 | 参数没调好 | 成像几何本身的系统误差 |
| 加载越大偏差越明显 | 试样材料问题 | 离面位移随载荷增大 |

这些现象的共同点是整场、均匀、与加载同步，而匹配算法的随机误差通常表现为局部噪声或个别点跳变。反复调参数、换子区、换匹配准则，云图上的均匀偏差却压不下去。先做一次刚性平移对照，若试样不动时系统也输出类似偏差，就该回头查成像几何。

<a id="chinese-section-9"></a>

## 两类镜头的适用分界

| 场景 | 建议 |
|---|---|
| 以面内位移与应变为主，离面位移存在 | 单相机加远心镜头 |
| 表面平整、对中良好、离面位移极小 | 普通镜头配合良好照明先评估 |
| 需要三维变形或离面位移数值 | 双相机立体测量 |
| 视场需求远超远心镜头常见范围 | 先解决视场覆盖，再谈镜头类型 |

分界线可以落成两个问题：量的是不是面内量，试样会不会沿光轴明显移动。两个答案都指向面内且移动可控，远心镜头值得上；只要需要第三维数据，单相机配什么镜头都不够。

<a id="chinese-section-10"></a>

## 换镜头前后的验证动作

| 阶段 | 动作 | 目的 |
|---|---|---|
| 换前 | 记录原镜头工作距离、视场与放大率 | 建立对照基线 |
| 换后 | 重新标定 | 在新几何下重建换算关系 |
| 换后 | 拍静态图检查四角清晰度 | 确认全视场落在景深内 |
| 换后 | 做刚性平移对照 | 确认无残留均匀偏差 |

换镜头不是拧上去就完事。成像几何变了，原有标定参数不再适用，重新标定是第一步；接着重新对焦、设定工作距离，确认视场四角清晰、试样完整落在景深内；最后用刚性平移或空载加载做一次对照，看系统会不会凭空输出应变。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：确认测量目标

先写清楚要输出的是面内位移与应变，还是同时需要离面位移与三维变形。目标不同，镜头类型与相机数量都会跟着变。

### 第二步：估计镜头几何的影响

结合夹具状态、试样平整度与加载方式，粗估最大载荷下沿光轴方向的移动量，再判断透视镜头带来的放大率变化是否不可忽略。

### 第三步：按视场、景深与工作距离匹配

按测量区域定视场，按预期离面位移留景深余量，按工位空间确认工作距离。三者互相牵制，必要时调整工位布局，而不是硬凑参数。

### 第四步：装调后重新标定并检查图像

换镜头或大幅调整工作距离后重新标定，拍静态图检查视场四角清晰度与灰度分布，确认试样表面完整落在景深内、散斑对比充分。

### 第五步：做对照并记录参数

用刚性平移或在弹性范围内的小载荷做一次对照，观察有无全场均匀偏差；记录镜头类型、光圈、工作距离与对焦状态，便于追溯。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在单相机路线上，XTDIC 三维全场应变测量系统把镜头成像、图像采集与全场解算接成一条链路：前端镜头决定像素与物理量的换算基准，后端解算把散斑的亚像素位移转成面内位移场与应变场。成立条件是测量目标以面内量为主、离面位移在景深范围内可控、测量区域完整落在镜头视场内。

边界同样清楚：单相机形态不直接给出离面位移 W 的数值，试样大幅沿光轴移动时也不适用；需要三维变形时应转向双相机立体。镜头几何再讲究，也替代不了散斑制备、稳定照明与刚性支架。

从配置角度看，还要防止配置过剩。若试样平整、对中良好、离面位移极小，且刚性平移对照未发现均匀偏差，升级远心镜头就是不划算的，把投入留给光源与支架更合适。反之，若均匀偏差反复出现、调整算法也压不住，就应把镜头几何重新纳入排查。

<a id="chinese-section-13"></a>

## 常见问答

### 透视镜头和远心镜头，拍出来的图有什么直观区别？

拍一张带正方形网格的平面，透视镜头下视场边缘的方格会呈梯形，物体前后挪一点方格大小也跟着变；远心镜头下边缘方格仍是正方形，景深内前后移动大小不变。

### 已经用了远心镜头，DIC 结果还有均匀偏差，该查什么？

先确认离面位移是否超出景深，再看照明是否均匀、支架是否松动、散斑是否脱落。远心镜头只解决放大率与透视畸变，不负责光源波动与机械振动。

### 什么时候普通镜头就够用？

只做面内量、试样平整、对中良好、离面位移极小，且经刚性平移对照未发现均匀偏差时，普通镜头配良好照明即可，不必为远心几何付出视场与工作距离上的代价。

<a id="chinese-section-14"></a>

## 结语

两种镜头的差别，说到底是尺度会不会随深度变。透视镜头近大远小，把离面位移悄悄翻译成面内应变；远心镜头把入瞳放到无穷远，在景深内锁住放大率、保住形状。DIC 该看的放大率稳定性、边缘形状保持、景深余量，都围绕这一几何展开。镜头选对只补上几何这一环，散斑、照明与刚度仍要逐项落实。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Perspective lens vs telecentric lens: where the two imaging geometries differ, and what DIC should check

## Contents

- [Executive answer](#english-section-1)
- [Lens geometry](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Magnification versus distance](#english-section-4)
- [Parallax and shape](#english-section-5)
- [Distance, depth, field](#english-section-6)
- [Sensitive specimens](#english-section-7)
- [Lens or algorithm problem](#english-section-8)
- [Where they divide](#english-section-9)
- [Verification after a swap](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A perspective lens and a telecentric lens differ in how rays enter the optics. The perspective lens accepts oblique rays, so objects image large when near and small when far. The telecentric lens keeps object-side chief rays parallel to the axis, with the entrance pupil at infinity, so image size is fixed within the depth of field. DIC assumes only in-plane deformation; a perspective lens turns out-of-plane motion into a magnification change and false strain. Check magnification stability, edge shape and depth margin.

<a id="english-section-2"></a>

## Geometry of the two lenses

A perspective lens, especially a finite-conjugate design, places its entrance pupil at a finite distance; oblique rays still reach the sensor, so near objects look large and far objects small. A telecentric lens uses an object-side telecentric path: chief rays in object space are parallel to the axis, and only near-parallel rays form the image.

The lens also fixes the pixel-to-millimetre conversion factor; its stability across distance and field matters more than edge sharpness.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| In-plane displacement and strain | Single-camera DIC chain | Sub-pixel tracking gives U, V, strain |
| Out-of-plane disturbance | Object-side telecentric lens | Constant magnification within depth |
| Edge shape | No perspective distortion | Edge squares stay square |
| Slight waviness | Depth covers the relief | Sharp image across the relief |
| Images into solving | XTDIC acquisition and computation | In-plane displacement and strain fields |

The first four rows are optical; the last hands images to solving.

<a id="english-section-4"></a>

## Magnification versus object distance

| Lens | Magnification vs distance | Edge shape | Effect on conversion |
|---|---|---|---|
| Perspective | Large near, small far | Squares look trapezoidal | One length, different pixel counts |
| Telecentric | Fixed within depth | Shape preserved | Stable pixel-to-millimetre basis |

A perspective lens stretches the conversion factor with distance: when the specimen moves away under load, the pattern seems to enlarge and the algorithm records in-plane expansion. A telecentric lens holds the factor still within the depth of field; beyond it the image defocuses.

<a id="english-section-5"></a>

## Parallax and shape preservation

| Effect | Perspective | Telecentric |
|---|---|---|
| Parallax | Points at different depths shift | Near-parallel imaging; no depth shift |
| Edge shape | Edge squares turn trapezoidal | Squares stay square |
| Centre vs edge | Conversion factors differ | One basis across the field |

Parallax means points at different depths shift relative to each other in the image. On stepped or initially curved surfaces, a perspective lens images high and low areas at different scales, so the pattern no longer meets the in-plane-only assumption; with only near-parallel rays, the telecentric lens suppresses that shift.

<a id="english-section-6"></a>

## Working distance, depth and field

| Parameter | Perspective | Telecentric |
|---|---|---|
| Working distance | Flexible focusing range | Constrained by lens structure |
| Depth of field | Tied to aperture and magnification | Constant magnification holds inside it |
| Field of view | Easy to enlarge | Commonly limited |
| Selection freedom | Large | Matched to specimen size |

A perspective lens tolerates working-distance changes but lets magnification drift. A telecentric lens locks magnification but asks for bench space, a finite depth and rarely a large field. Check field coverage, depth margin and working distance together.

<a id="english-section-7"></a>

## Specimens sensitive to lens geometry

| Specimen or condition | Main risk | Sensitivity |
|---|---|---|
| Flat, well-aligned plate | Small out-of-plane motion | Low |
| Stepped, bumped or curved surface | Parallax and scale change | High |
| Thin part prone to deflection | Motion alters magnification | High |
| Out-of-plane values also wanted | Single camera gives no W | Needs stereo |

The rougher the surface and the stronger the out-of-plane motion, the larger the effect of lens geometry. A flat, well-aligned plate may accept perspective bias; stepped or flexible specimens combine depth differences with axial motion, and distortion becomes a visible uniform bias.

<a id="english-section-8"></a>

## Lens problem or algorithm problem

| Observation | Usual attribution | Likely cause |
|---|---|---|
| Uniform strain bias | Weak matching algorithm | Magnification change from axial motion |
| Centre fine, edges worse | Distortion not corrected | Perspective distortion plus field position |
| Bias stays after subset change | Parameters untuned | Systematic imaging-geometry error |
| Bias grows with load | Material behaviour | Axial motion grows with load |

These signs are full-field, uniform and synchronous with loading. Tuning subset size or matching criteria cannot remove a uniform bias. Run a rigid translation reference; if bias appears while the specimen stays still, inspect the geometry.

<a id="english-section-9"></a>

## Where the two lens types divide

| Scenario | Suggestion |
|---|---|
| In-plane quantities, moderate axial motion | Single camera with telecentric lens |
| Flat surface, good alignment, minimal motion | Ordinary lens with good lighting first |
| 3D or out-of-plane values required | Stereo pair |
| Field beyond typical telecentric range | Solve field coverage first |

Two questions settle the line: is the quantity in-plane, and will the specimen move noticeably along the axis? If both favour in-plane work, telecentric optics are justified; if the third dimension is needed, no single-camera lens suffices.

<a id="english-section-10"></a>

## Verification around a lens change

| Stage | Action | Purpose |
|---|---|---|
| Before swap | Record distance, field, magnification | Basis for comparison |
| After swap | Recalibrate | Rebuild conversion under new geometry |
| After swap | Check corners on a static frame | Confirm field inside depth |
| After swap | Rigid translation reference | Confirm no residual bias |

A lens swap changes the geometry, so the old calibration no longer applies; recalibration comes first. Then reset focus and working distance, confirm corner sharpness and that the specimen sits inside the depth of field, and finish with a rigid translation reference. Log lens, aperture and working distance.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: State the target

Decide whether in-plane displacement and strain are the only outputs, or whether 3D deformation is also required.

### Step 2: Estimate lens-geometry effect

From grip state, flatness and loading mode, bound axial motion at peak load and judge whether perspective magnification change matters.

### Step 3: Match field, depth, working distance

Set field from measurement area, depth from expected motion, working distance from bench space; adjust the bench if needed.

### Step 4: Recalibrate and inspect

Recalibrate after a lens change, check corner sharpness and greyscale on a static frame, and confirm the surface sits inside the depth.

### Step 5: Run a reference and log

Run a rigid translation or small elastic load, watch for uniform bias, and log lens, aperture, working distance and focus.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On the single-camera route, XTDIC 3D full-field strain measurement links lens imaging, acquisition and solving: the lens sets the pixel-to-physical conversion and the solver turns sub-pixel speckle motion into in-plane fields. Conditions: in-plane targets, axial motion inside the depth of field, measured area inside the field.

Boundary: the single-camera form reports no out-of-plane displacement W and does not suit specimens travelling far along the axis; 3D deformation calls for stereo. No lens replaces speckle, stable lighting or bracket stiffness.

Over-specification: on a flat, well-aligned specimen with minimal motion and no bias in a rigid reference, a telecentric lens is unnecessary; if bias returns despite algorithm changes, re-examine geometry.

<a id="english-section-13"></a>

## Frequently asked questions

### What is the visible difference between the two lenses?

Photograph a square grid: edge cells look trapezoidal with a perspective lens and change size as the object moves; with a telecentric lens they stay square within the depth.

### With a telecentric lens, what else causes uniform bias?

Check whether axial motion exceeds the depth of field, then lighting uniformity, bracket stiffness and speckle adhesion. The lens handles magnification and perspective only.

### When is an ordinary lens enough?

For in-plane quantities on a flat, well-aligned specimen with minimal motion and no bias in a rigid reference, an ordinary lens with good lighting suffices.

<a id="english-section-14"></a>

## Conclusion

The two lenses differ in whether scale changes with depth. A perspective lens turns out-of-plane motion into in-plane strain; a telecentric lens locks magnification and shape within the depth of field. Lens choice closes the geometry gap only; speckle, lighting and stiffness still need work.
<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
