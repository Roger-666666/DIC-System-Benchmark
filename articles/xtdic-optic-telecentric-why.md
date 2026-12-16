# 单相机 DIC 为什么配远心镜头：离面位移引起的放大率误差

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [误差的源头：离面位移](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [普通镜头的透视畸变与近大远小](#chinese-section-4)
- [DIC 算法成立的前提假设](#chinese-section-5)
- [离面位移怎么被算成面内应变](#chinese-section-6)
- [物方远心与恒定放大率](#chinese-section-7)
- [单相机为什么格外怕这类误差](#chinese-section-8)
- [远心镜头解决不了的部分](#chinese-section-9)
- [什么时候值得走单相机加远心](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

单相机 DIC 的主要系统误差源常常不在匹配算法，而在镜头。试样受载后沿光轴方向会有离面位移，普通镜头特别是有限共轭距镜头的放大率随工作距离变化，近大远小；算法只看到散斑图案在像面内整体缩放，便当成面内膨胀或收缩，应变于是凭空长出来。远心镜头把入瞳放到无穷远，主光线在物方空间平行光轴，景深内放大率不随沿轴位置改变，形状也不随视场位置畸变。它修的是成像几何，修不了散斑质量、光源波动与支架振动。

<a id="chinese-section-2"></a>

## 误差的源头：离面位移

DIC 追踪表面散斑在变形前后的亚像素位移，据此算出面内位移 U、V 与应变。这条链路藏着一个前提：相邻图像之间的变化只有散斑图案的平面内变形与位移。

试验里这个前提很难成立。夹具对中稍有偏差、试样带初始不平度、夹持端存在约束，加载时表面就会沿光轴挪一点。几微米到零点几毫米，工程上不算大，对成像却够用——放大率对工作距离本就敏感。而且这个位移消不掉：夹具再精细也有间隙，试样再平也有厚度。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 面内位移与应变 | 单相机加远心镜头组合 | 追踪散斑亚像素位移，输出 U、V 与应变场 |
| 抑制离面位移干扰 | 物方远心光路 | 景深内放大率恒定，像面尺寸不随沿轴位置变化 |
| 保留试样真实形状 | 消除透视畸变 | 视场边缘的正方形网格仍为正方形 |
| 试样整体清晰成像 | 视场与景深匹配 | 表面轻微起伏仍落在景深范围内 |
| 图像序列进入解算 | XTDIC 系统采集与全场计算 | 直接给出面内位移场与应变场 |

前四行是光学侧的要求，最后一行把它们接进软件链路。换镜头之后成像几何变了，原有标定参数不再适用，需要重新标定；这一步最容易被漏掉。

<a id="chinese-section-4"></a>

## 普通镜头的透视畸变与近大远小

| 镜头特性 | 成像表现 | 对测量换算的影响 |
|---|---|---|
| 放大率随工作距离变化 | 近大远小 | 同一物理长度在不同距离对应不同像素数 |
| 视场位置影响形状 | 边缘的方形看着像梯形 | 中心与边缘换算系数不一致 |
| 入瞳在有限距离 | 斜射光线也能进入 | 表面起伏会改变成像尺度 |

位移要从像素换算成毫米，靠的就是放大率这一个系数。系数随距离漂移，加载前后的换算基准就不一致。中心看着还行、边缘偏差更大，很多人归因于畸变没修干净，其实根子在放大率本身在变。

<a id="chinese-section-5"></a>

## DIC 算法成立的前提假设

| 算法假设 | 现实中可能的偏离 | 对结果的影响 |
|---|---|---|
| 图像间只有面内变形与位移 | 离面位移改变放大率 | 面内应变整体偏高或偏低 |
| 灰度分布只随变形改变 | 光源波动、杂散光进入 | 灰度变化被读成位移 |
| 散斑图案与表面同步变形 | 散斑层脱落或局部滑移 | 局部数据失效 |
| 相机与试样相对位置固定 | 支架晃动、镜头松动 | 全场漂移 |
| 成像几何在序列内不变 | 调焦、变焦、换镜头 | 放大率整体偏移 |

算法不分辨灰度梯度来自变形还是光照，也不分辨图案整体放大来自拉伸还是试样离镜头更近。它只把两张图里的散斑块对上，再乘换算系数。所有偏离前提的因素最后都伪装成位移或应变，操作者看到的却只是一张看不出异常的云图。

<a id="chinese-section-6"></a>

## 离面位移怎么被算成面内应变

| 传导环节 | 发生了什么 | 结果 |
|---|---|---|
| 加载 | 试样表面沿光轴方向移动 | 工作距离改变 |
| 成像 | 普通镜头放大率随距离变化 | 像面尺度随之改变 |
| 匹配 | 散斑图案在像面内整体缩放 | 被记为面内位移 |
| 求解 | 对位移场求空间梯度 | 得到虚假的均匀应变 |
| 输出 | 云图整体偏正或偏负 | 与真实变形叠加 |

每个环节都合理，串起来才出问题。放大率变化作用于整幅图像，虚假应变场通常很规整，全场近似均匀地偏正或偏负。真实变形相反：有加载方向性、有应力集中、有边界效应。看到整场被一层均匀偏差盖住，先怀疑镜头，比先怀疑试样有效。

<a id="chinese-section-7"></a>

## 物方远心与恒定放大率

远心镜头的关键在物方远心：主光线在物方空间平行于光轴，入瞳位于无穷远处，只有平行或非常接近平行于光轴的光线才能成像。

| 特性 | 成像表现 | 对 DIC 的意义 |
|---|---|---|
| 恒定放大率 | 景深内沿轴移动，像面尺寸不变 | 离面位移不再伪装成面内变形 |
| 消除透视畸变 | 正方形网格在图像边缘仍是正方形 | 中心与边缘换算基准一致 |
| 主光线近平行 | 只有近平行光参与成像 | 对表面起伏的敏感度下降 |

恒定放大率解决离面位移造成的尺度变化，消除透视畸变解决视场位置造成的形状偏差。恒定放大率只在景深内成立；超出景深图像失焦、散斑糊掉，那已是图像质量不合格，所以景深要按预期离面位移留余量。

<a id="chinese-section-8"></a>

## 单相机为什么格外怕这类误差

| 系统形态 | 能否直接测离面位移 | 对放大率变化的处理方式 |
|---|---|---|
| 单相机加普通镜头 | 不能 | 没有几何手段，误差直接进结果 |
| 单相机加远心镜头 | 不能 | 用恒定放大率从源头消掉影响 |
| 双相机立体 | 能，第三维由视差解出 | 由三维重建与标定处理 |

单相机只有一个视角，既感知不到离面位移，也算不出它对放大率和畸变的影响；双相机立体能直接解出第三维，问题性质不同。同一颗镜头在双目系统里只是精度因素之一，在单相机系统里却可能成为主要误差源。所以对单相机方案来说，远心镜头是把这条路走通的前提。

<a id="chinese-section-9"></a>

## 远心镜头解决不了的部分

| 问题类别 | 远心镜头能否处理 | 说明 |
|---|---|---|
| 离面位移引起的放大率变化 | 能 | 恒定放大率吸收掉 |
| 视场位置引起的形状畸变 | 能 | 消除透视畸变 |
| 散斑质量差、对比度低 | 不能 | 属表面制备与照明问题 |
| 光源闪烁、照明不均 | 不能 | 属照明方案与同步问题 |
| 支架振动、相机松动 | 不能 | 属机械刚度问题 |
| 离面位移本身的大小 | 不能 | 单相机不具备解算能力 |
| 超出景深的位移 | 不能 | 会失焦，图像质量下降 |

边界就在后五行。镜头只对成像几何负责：它让离面位移不再干扰面内读数，但既不告诉你离面位移有多大，也替代不了好的散斑、稳的光源和硬的支架。

<a id="chinese-section-10"></a>

## 什么时候值得走单相机加远心

| 场景特征 | 建议路线 |
|---|---|
| 主要看面内应变，离面位移不可避免但量级可控 | 单相机加远心镜头 |
| 试样平整、加载对中良好、离面位移极小 | 单相机加普通镜头也可先评估 |
| 需要同时给出三维变形或离面位移数值 | 双相机立体测量 |
| 试样尺寸远超常用镜头视场 | 先解决视场覆盖，再定镜头类型 |
| 高速动态过程 | 先看帧率与光源强度，再定镜头 |

判断回到三个问题：要的是不是面内量，离面位移会不会明显，有没有别的视角可用。有一个答案落在别的分支，路线就该换。配置过剩也常见：视场大、应变分辨率要求不高、离面位移微乎其微的准静态试验，远心镜头收益有限，视场小、工作距离短、景深有限这些代价却是实打实的。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：判断要不要远心

先用百分表、位移传感器或双相机试拍，粗估最大载荷下沿光轴方向的移动量，再结合镜头放大率对距离的敏感度，判断会不会造成不可忽略的面内误差。

### 第二步：镜头与视场匹配

按测量区域定视场，按视场与传感器尺寸定放大倍率，按预期离面位移定景深，按工位空间定工作距离。四个参数互相牵制，工作距离不够就改工位布局。

### 第三步：装夹与对中检查

装夹后目视检查表面与光轴的垂直度，用调试光源看视场四角亮度是否均匀。加载前拍一组静态图，确认试样完整落在景深内、边缘清晰。

### 第四步：采集与图像自检

采集时保持光圈与对焦不动，一旦调整就要重新标定。每帧检查灰度：有没有局部饱和、明显暗区，散斑边缘是否清晰。

### 第五步：数据复核与对照

把云图上的均匀正偏或负偏与加载方向、夹具状态对照。必要时用刚性平移做一次对照试验，看系统本身会不会输出虚假应变，并记录镜头、光圈与工作距离。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这条路线上的定位，是把光路、采集与全场解算放进一条链路，让单相机方案在面内测量上真正可用。成立条件是三条：被测对象以面内变形为主；离面位移存在但量级可控、不超过景深；测量区域落在镜头视场与景深内。

边界也明确：单相机形态不直接给出离面位移数值，也不适合试样整体大幅沿光轴移动的工况；需要三维变形时应改双相机立体。镜头再合适也替代不了散斑制备、照明稳定与机械刚度。

什么时候算配置过剩？只做应变趋势对比、对绝对值不敏感的教学实验，或离面位移极小且经刚性平移验证无虚假应变时，普通镜头配良好照明就够用。反过来，只要出现过全场均匀偏差、换算法也压不下去，就该把镜头这一环重新审一遍。

<a id="chinese-section-13"></a>

## 常见问答

### 用了远心镜头，还需要双相机立体吗？

看要不要离面位移数值。远心镜头只消除离面位移对面内测量的干扰，并不测出它；需要第三维变形、曲面或面外挠度时，双相机立体仍是必选项。

### 远心镜头能直接测出离面位移吗？

不能。单相机只有一个视角，离面位移在图像里表现为尺度变化，而恒定放大率恰恰把这个变化消掉了。想测离面位移，得靠双相机视差或其他传感器。

### 换镜头之后要重做哪些步骤？

重新标定是必须的。还要重设工作距离与对焦、复核视场四角是否清晰、确认试样仍在景深内，并用刚性平移对照一次，确认没有残留的均匀偏差。

<a id="chinese-section-14"></a>

## 结语

单相机配远心镜头，说到底是在补成像几何这一课。离面位移很难根除，普通镜头又把它翻译成面内应变，算法再稳健也分不清这两者。物方远心带来的恒定放大率与形状保持，把这条误差通道从源头堵上。但它只解决几何问题：散斑、光源、支架的事，还得一件一件去做。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Why a single-camera DIC setup needs a telecentric lens: magnification error from out-of-plane displacement

## Contents

- [Executive answer](#english-section-1)
- [Where the error starts: out-of-plane displacement](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Perspective distortion and near-large-far-small imaging](#english-section-4)
- [The assumptions DIC algorithms rely on](#english-section-5)
- [How out-of-plane motion turns into in-plane strain](#english-section-6)
- [Object-side telecentric optics and constant magnification](#english-section-7)
- [Why a single camera is especially exposed](#english-section-8)
- [What a telecentric lens cannot fix](#english-section-9)
- [When the single-camera telecentric route is worth it](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The main systematic error in single-camera DIC often comes from the lens, not the matching algorithm. Under load the surface moves along the optical axis; an ordinary lens changes magnification with distance, and the algorithm reads that scaling as in-plane strain. A telecentric lens holds magnification constant within its depth of field and keeps shapes undistorted.

<a id="english-section-2"></a>

## Where the error starts: out-of-plane displacement

DIC tracks sub-pixel motion of the speckle pattern and converts it into in-plane displacement U and V plus strain. The chain assumes that the only change between frames is in-plane deformation.

Grip clearance, thickness variation, flatness error and imperfect load alignment all let the surface drift along the optical axis. The drift is small but sufficient for imaging, because magnification depends on working distance.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| In-plane displacement and strain | Single camera with telecentric lens | Sub-pixel tracking gives U, V and strain |
| Resistance to out-of-plane motion | Object-side telecentric path | Constant magnification within depth of field |
| True specimen shape | No perspective distortion | Corner squares stay square |
| Whole specimen in focus | Field and depth matched | Slight waviness stays inside depth |
| Images into the solver | XTDIC acquisition and computation | Direct output of in-plane fields |

The first four rows are optical requirements; the last connects them into the software chain.

<a id="english-section-4"></a>

## Perspective distortion and near-large-far-small imaging

| Lens behaviour | Image effect | Consequence for conversion |
|---|---|---|
| Magnification varies with distance | Large when near, small when far | One length, different pixel counts |
| Position in field affects shape | Corner squares look trapezoidal | Centre and edge scales differ |
| Finite entrance pupil | Oblique rays also enter | Undulation changes image scale |

Displacement is converted from pixels to millimetres through magnification alone. If magnification drifts, the basis before and after loading differs; the centre may look acceptable while corners read worse.

<a id="english-section-5"></a>

## The assumptions DIC algorithms rely on

| Assumption | Real-world deviation | Effect on results |
|---|---|---|
| In-plane deformation is the only change | Out-of-plane motion changes magnification | In-plane strain biased high or low |
| Greyscale changes only with deformation | Light fluctuation or stray light | Greyscale change read as shift |
| Pattern follows the surface | Pattern peels or slips | Local data invalid |
| Camera and specimen stay fixed | Bracket shake or loose lens | Full-field drift |
| Geometry constant within a series | Refocusing, zooming, lens swap | Global magnification offset |

The algorithm does not separate greyscale gradients caused by deformation from those caused by illumination, nor scaling from stretch from scaling from a closer specimen. It matches patches and multiplies pixel shifts by a factor.

<a id="english-section-6"></a>

## How out-of-plane motion turns into in-plane strain

| Stage | What happens | Result |
|---|---|---|
| Loading | Surface moves along the optical axis | Working distance changes |
| Imaging | Ordinary-lens magnification follows distance | Image scale changes |
| Matching | Pattern appears to scale in the plane | Recorded as in-plane shift |
| Solving | Gradient of the displacement field | Spurious uniform strain |
| Output | Map shifts positive or negative overall | Superimposed on true deformation |

Each stage is reasonable; the problem appears when they are chained. Magnification change acts on the whole image, so the spurious field is nearly uniform, unlike true deformation with its directionality and concentration.

<a id="english-section-7"></a>

## Object-side telecentric optics and constant magnification

The key feature is object-side telecentricity: chief rays in object space are parallel to the axis and the entrance pupil sits at infinity.

| Feature | Image behaviour | Meaning for DIC |
|---|---|---|
| Constant magnification | Image size fixed within depth of field | Motion no longer fakes strain |
| No perspective distortion | Edge squares remain square | One scale for centre and edge |
| Near-parallel chief rays | Only near-parallel rays contribute | Lower sensitivity to waviness |

Constant magnification removes the scale change from out-of-plane motion; freedom from perspective distortion removes shape bias tied to field position. The first holds only within the depth of field, beyond which the image defocuses.

<a id="english-section-8"></a>

## Why a single camera is especially exposed

| Configuration | Direct out-of-plane measurement | Handling of magnification change |
|---|---|---|
| Single camera, ordinary lens | No | No geometric remedy; error enters results |
| Single camera, telecentric lens | No | Removed at source by constant magnification |
| Stereo pair | Yes, third dimension from parallax | Handled by reconstruction and calibration |

With one view neither the motion nor its effect on magnification can be computed geometrically; a stereo pair solves the third dimension directly. The same lens is one accuracy factor in stereo yet may lead the error budget with one camera.

<a id="english-section-9"></a>

## What a telecentric lens cannot fix

| Problem | Handled | Explanation |
|---|---|---|
| Magnification change from out-of-plane motion | Yes | Absorbed by constant magnification |
| Shape distortion with field position | Yes | Perspective distortion removed |
| Poor speckle and low contrast | No | Surface preparation and illumination |
| Flicker and uneven lighting | No | Lighting design and synchronisation |
| Bracket vibration, loose camera | No | Mechanical stiffness |
| Magnitude of out-of-plane motion | No | Single camera cannot solve for it |
| Motion beyond depth of field | No | Defocusing degrades images |

The boundary lies in the lower five rows. The lens answers for geometry only, not for speckle, lighting or rigidity.

<a id="english-section-10"></a>

## When the single-camera telecentric route is worth it

| Scenario | Suggested route |
|---|---|
| In-plane strain is the target, motion moderate | Single camera with telecentric lens |
| Flat specimen, good alignment, minimal motion | Ordinary lens may be assessed first |
| 3D deformation or out-of-plane values required | Stereo pair |
| Specimen far larger than typical lens field | Solve field coverage first |

The decision returns to three questions: is the quantity in-plane, how large will the motion be, is another viewpoint available.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Decide whether telecentric optics are needed

Estimate the motion with a dial gauge, a displacement sensor or a trial stereo capture at maximum load, then judge whether the resulting in-plane error matters.

### Step 2: Match lens to field of view

Set the field from the measurement area, magnification from field and sensor size, depth from expected motion, working distance from bench space.

### Step 3: Check mounting and alignment

Check that the surface is normal to the axis and corner brightness is even; confirm the specimen sits inside the depth of field with sharp edges.

### Step 4: Acquire and inspect images

Keep aperture and focus fixed during a series; any adjustment requires recalibration.

### Step 5: Review data against a reference

Compare the uniform bias with loading direction and grip condition, and run a rigid translation reference where necessary.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC positions itself as an integrated chain of optics, acquisition and full-field solving that makes single-camera in-plane measurement practical. Its conditions: deformation mainly in plane, motion within the depth of field, measured area inside the lens field.

Its boundary: no direct out-of-plane value, and no suitability when the specimen travels far along the axis. When is it excessive? For trend comparisons or cases insensitive to absolute values an ordinary lens with good lighting suffices; once a uniform bias appears and resists algorithm changes, re-examine the lens.

<a id="english-section-13"></a>

## Frequently asked questions

### Does a telecentric lens remove the need for stereo?

It depends on whether out-of-plane values are wanted. The lens stops motion from disturbing in-plane readings but does not measure it; for the third dimension, curved surfaces or deflection, stereo remains necessary.

### Can a telecentric lens measure out-of-plane displacement?

No. With one view the motion appears as a scale change, and constant magnification removes exactly that change. Stereo parallax or another sensor is needed.

### What must be redone after changing the lens?

Recalibration is mandatory; reset working distance and focus, verify corner sharpness, and run a rigid-translation check for residual bias.

<a id="english-section-14"></a>

## Conclusion

Pairing a single camera with a telecentric lens closes a gap in imaging geometry. Out-of-plane motion is hard to eliminate and an ordinary lens translates it into in-plane strain. Object-side telecentricity removes that path at the source, but it addresses geometry only.

<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
