# 平面假设一破：离面位移如何把 2D-DIC 的结果带偏

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 单相机 2D 测的是平面里的位移，可试件一弯、一起拱，投影位置的变化就被算成了面内位移。这篇顺着误差传导链走一遍，看离面量怎么一步步污染应变结果。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [平面假设到底假设了什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [离面位移从哪来](#chinese-section-4)
- [透视误差的传导链](#chinese-section-5)
- [误差放大与应变失真](#chinese-section-6)
- [哪些对象天生坐不住平面](#chinese-section-7)
- [守住平面假设的实操条件](#chinese-section-8)
- [边界：2D 读不到的分量](#chinese-section-9)
- [从 2D 结果里识别离面污染](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

把 2D-DIC 的读数偏差算到镜头或算法头上，方向多半找错了。单相机方案能不能信，先决条件是平面假设：被测表面在加载全程都贴着成像平面运动。只要出现弯曲、扭转、屈曲或者非对称载荷，离面位移 W 就会让表面点在图像里挪位，2D 算法按平面模型解算，把这段投影变化记成面内位移 U、V。透视误差与 W 成正比、与物距成反比，物距越近、试件动得越开，误差被放得越大，接着由错误位移场解出的 εxx、εyy、εxy 一起失真，εzz、εxz、εyz 则根本拿不到。要么守住平面条件，要么换立体方案。

<a id="chinese-section-2"></a>

## 平面假设到底假设了什么

| 假设对象 | 内容 | 一旦不成立 |
|---|---|---|
| 几何 | 表面近似一个平面 | 曲面点深度不同 |
| 运动 | 全程只在 X、Y 方向动 | W 被漏掉 |
| 成像 | 投影比例在物距内不变 | 位移被缩放 |
| 输出 | 面内位移与面内应变 | 缺离面分量 |

平面假设说起来简单，落到试验里是一串连锁约定：物面是个平面，加载后仍在原平面内动，成像比例全程不变。物面有初始曲率，或者加载后往外鼓出一点，约定就松动了。2D 解算不会报警，只会照旧给出一张平滑的位移云图，看不出哪部分来自真实拉伸，哪部分来自深度变化。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 得到的结果 |
|---|---|---|
| 面内位移与应变 | 单相机、光轴正对 | U、V 与 εxx、εyy、εxy |
| 含离面的位移场 | 双相机立体成像 | U、V、W 与深度变化 |
| 完整应变张量 | 两台或多台相机标定匹配 | 六个应变分量 |
| 离面量预判 | 立体测量或位移传感器对照 | 最大离面量范围 |
| 误差复核 | 两种方案同场比对 | 透视误差量级估计 |

配置怎么选，取决于一个前置问题：这次试验要不要知道离面量。只做面内拉伸且离面极小，单相机标内参与比例系数就够，标定快、处理轻；试件会弯曲、扭转或带初始曲率，就由双相机从两个角度拍同一块散斑，经立体标定与立体匹配重建三维坐标，W 变成直接读数。拿不准离面多大时，先用立体系统做预试验量出量级，再决定要不要回到单相机。

<a id="chinese-section-4"></a>

## 离面位移从哪来

| 来源 | 典型情形 | 表现 |
|---|---|---|
| 弯曲与扭转 | 梁、板、壳受弯受扭 | 中面整体偏移 |
| 屈曲与失稳 | 薄壁件受压、受剪 | 突然起拱 |
| 复杂载荷 | 非对称、冲击、热载荷 | 变形路径走三维 |
| 材料各向异性 | 复材、生物组织 | 内部结构牵动非均匀变形 |
| 曲面几何 | 初始曲率、不规则形状 | 深度本来就不一致 |

离面位移不是异常，而是大多数受力状态的自然结果。梁和板一受弯，中面就往外拱；薄壁件受压到某个程度，面外鼓包往往先于材料屈服出现；冲击、非对称加载和温度变化，都会让变形路径偏离原平面。复合材料有铺层方向，生物组织有内部纹理，受力后各处拉伸与转动不一致，变形天然落在三维空间。更简单的例子是曲面本身：车身覆盖件、机翼蒙皮、容器壁都带初始曲率，深度处处不同。

<a id="chinese-section-5"></a>

## 透视误差的传导链

| 环节 | 发生了什么 | 2D 的解读 |
|---|---|---|
| 表面点离面移动 | 沿光轴方向移动 W | 未被记录 |
| 投影位置改变 | 成像平面上位置偏移 | 记为 U、V |
| 位移场出错 | 叠加了虚假面内分量 | 与真实拉伸混在一起 |
| 应变解算 | 对错误位移场求导 | 面内应变整体偏移 |

透视误差的源头是投影几何，不是算法有缺陷。相机把一个三维点投到成像平面，深度一变，投影位置就跟着变；2D 算法只看两帧图像的灰度匹配，不知道中间有深度变化，于是把投影移动直接当成面内位移。即使试件在 X、Y 方向完全不动，只沿光轴平移一段，2D 结果里也会出现一张看似有模有样的面内位移场。弯曲同时带来真实拉伸时，虚假分量与真实应变叠在一起，从云图上很难分开。

<a id="chinese-section-6"></a>

## 误差放大与应变失真

| 因素 | 变化方向 | 对结果的影响 |
|---|---|---|
| 离面位移 W | 增大 | 透视误差成比例增大 |
| 物距 | 减小 | 透视误差随之增大 |
| 振动与冲击 | 加剧 | 位移场波动、失真 |
| 应变求导 | 放大系数 | 局部应变偏移 |

放大规律用两句话就够：透视误差与离面位移量 W 成正比，与物距成反比。相机凑近拍，同样的离面量造成的投影偏移更明显；试件振幅越大、冲击后回弹越剧烈，误差跟着水涨船高，严重时结果失真到失去工程参考价值。应变由位移场求导得到，偏差经过这一步还会被放大，局部应变集中区的位置与幅值都可能被改写。这类偏差是系统性的，重复采几遍取平均也压不下去。

<a id="chinese-section-7"></a>

## 哪些对象天生坐不住平面

| 对象类型 | 为什么会离面 | 典型试验 |
|---|---|---|
| 薄壁与板壳 | 受压屈曲、受弯起拱 | 压缩、弯曲、剪切 |
| 梁与长构件 | 挠度沿跨度变化 | 静载弯曲、疲劳 |
| 复合材料层合板 | 铺层不对称、分层 | 压缩、冲击后压缩 |
| 曲面零件 | 初始曲率、回弹 | 成形、载荷变形 |
| 连接与接头 | 偏心受力、局部翘起 | 剪切、拉脱 |

有一类试件，从设计上就注定要靠离面位移工作。薄壁结构的承载能力来自屈曲前后的面外变形，压缩试验里最值得看的恰恰是起拱那一刻；梁和长构件受弯，挠度沿跨度分布，单相机只能看到中面上一条被压扁的投影。复合材料层合板铺层不对称时会耦合出弯曲，冲击后压缩以局部鼓包和分层为主要特征。曲面件和连接接头也一样，初始曲率与偏心受力让离面量从一开始就存在。对这些对象，平面假设不是严不严的问题，而是根本不成立。

<a id="chinese-section-8"></a>

## 守住平面假设的实操条件

| 条件 | 要求 | 失守的后果 |
|---|---|---|
| 平面性 | 表面平坦，离面量远小于物距 | 透视误差抬头 |
| 光轴正对 | 尽量垂直于被测平面 | 斜视带来额外投影偏差 |
| 光照 | 均匀稳定、避免反光 | 匹配质量下降 |
| 散斑 | 高对比、随机、尺寸合适 | 亚像素精度变差 |

要让 2D 结果站得住，现场有四件事要落到细处。表面尽量平，加载后最大离面量相对物距小到可以忽略，源文的参考是 1% 量级，实际门槛还要靠预试验确认；光轴尽量垂直于被测面，斜着拍会让面内位移也带出投影偏差；照明均匀稳定，金属反光盖住散斑就没法匹配；散斑图要有足够对比度、随机分布、颗粒尺寸与视场相称。四条一起构成 2D 可信的地基。

<a id="chinese-section-9"></a>

## 边界：2D 读不到的分量

2D 的输出清单是固定的：面内位移 U、V，加上面内应变 εxx、εyy、εxy，到此为止。离面位移 W 不在里面，εzz、εxz、εyz 三个分量也不在里面。这个缺口在判断失效时很要命：薄板屈曲的临界点看的是面外鼓包，层合板分层更多体现在厚度方向应变与面外剪切，裂纹前沿的张开也常伴随离面分量。只看面内三个分量，相当于把三维应力状态压成一张平面图。能用面内量推断吗？可以粗略判断，比如应变突降常伴随起拱，但推断代替不了测量，读不到就是读不到。

<a id="chinese-section-10"></a>

## 从 2D 结果里识别离面污染

即使手里只有 2D 数据，也有几个迹象提示离面污染进来了。其一，面内位移场出现与加载方向不符的整体缩放或同步漂移，比如单轴拉伸时横向位移异常增大，像被均匀放大过；其二，重复试验里同一位置的应变云图形态差得多，或加载到某一时刻后应变突然整体下降；其三，位移时间曲线在加载瞬间出现尖峰，与载荷曲线对不上；其四，实测应变与理论预估的差距随载荷增大而拉大。出现这些信号时，别急着调阈值或换滤波，把立体系统搬来做同场对照，量出 W 的实际大小再判断结论还能不能用。迹象只是线索，确认仍要靠三维测量。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 判断对象会不会离面

列清试件的受力形式与几何形状，预判弯曲、屈曲、扭转是否出现，标出关心的应变分量。

### 2. 定下相机方案

以面内量为主且离面极小，用单相机正对；有弯曲、曲面或屈曲风险，用两台或多台相机立体成像。

### 3. 标定与散斑准备

单相机标内参与比例系数，立体系统用标定板完成内外参；散斑做高对比、随机、尺寸合适。

### 4. 控制现场条件

光轴对正被测面，照明均匀稳定避开反光；需要时先做预试验，量出最大离面量。

### 5. 复核与对照

先用面内量检查异常迹象，再决定是否用立体结果复核；把离面量记录进试验报告。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统解决离面污染的办法不是把 2D 算得更准，而是把深度补进解算里。立体模式下两台或多台相机同步拍摄同一块散斑，经标定与立体匹配重建三维坐标，直接给出 U、V、W 位移场和包含 εzz、εxz、εyz 在内的应变张量，平面假设不再参与计算。成立条件有三条：被测表面能形成可用散斑，测量区落在标定过的测量体积内，相机视角能覆盖变形区。边界也清楚：视场外与遮挡背面没有数据，内部应力只能推断；只做薄材面内拉伸、离面量压在物距的极小比例内，上立体系统就是配置过剩，单相机更省事；明知试件会屈曲或弯曲，还拿 2D 数值讨论失效机理，结论从一开始就不成立。

<a id="chinese-section-13"></a>

## 常见问答

### 离面位移多小才算不影响 2D 结果？

没有一刀切的数值，量级上要求远小于物距，源文的参考是 1% 左右，还要结合焦距、视场与精度目标，用预试验量过再定。

### 单相机斜着装行不行？

会引入额外投影偏差：斜视让面内位移也投到非预期方向，等于人为放大透视误差。光轴尽量正对是原则，角度偏差越大越不可靠。

### 2D 结果已经出来了，还能补救吗？

处理阶段没法把离面分量从单目位移场里分离出来。能补的是判断：用位移传感器或立体测量核对离面量，确认污染程度，再决定是否重做。

<a id="chinese-section-14"></a>

## 结语

平面假设是 2D-DIC 的入场券，不是它的事后说明。开拍之前想清楚试件会不会弯、会不会拱、表面本来平不平，比事后对着云图反复调参有用得多。离面量小、工况简单，单相机又快又省；对象天生在三维里变形，就让立体方案来接。选错方案的成本，不在多买一台相机的钱，而在结论被带偏之后还得重做。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 应用局限性与 3D-DIC 的互补性](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# When the planar assumption breaks: how out-of-plane displacement skews 2D-DIC results

## Contents

- [Executive answer](#english-section-1)
- [What the planar assumption presumes](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where out-of-plane displacement comes from](#english-section-4)
- [The perspective error chain](#english-section-5)
- [Error amplification and strain distortion](#english-section-6)
- [Objects that cannot stay planar](#english-section-7)
- [Practical conditions for keeping the assumption](#english-section-8)
- [Boundaries: components 2D cannot read](#english-section-9)
- [Spotting contamination in 2D data](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Blaming optics or algorithms for a biased 2D-DIC reading usually misses the cause. A single-camera setup rests on one premise: the surface stays in the image plane throughout loading. Bending, torsion, buckling or asymmetric load brings out-of-plane displacement W, shifting surface points in the image; the planar model reads that as in-plane displacement U and V. Perspective error scales with W and inversely with working distance, so εxx, εyy and εxy drift, while εzz, εxz and εyz never appear. Hold the plane or move to stereo.

<a id="english-section-2"></a>

## What the planar assumption presumes

| Presumed | Content | If violated |
|---|---|---|
| Geometry | Surface nearly flat | Depth varies across field |
| Motion | X, Y movement only | W goes unrecorded |
| Imaging | Scale constant over distance | Displacement rescaled |
| Output | In-plane displacement, strain | Out-of-plane components missing |

The planar assumption is a chain of conventions: a flat surface, motion confined to the original plane, constant imaging scale. A slight initial curvature or a small outward bulge loosens every link. The solver raises no alarm; its smooth map hides where stretching ends and depth change begins.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| In-plane motion | Single camera, normal axis | U, V, in-plane strain |
| Out-of-plane motion | Stereo pair | U, V, W, depth change |
| Full tensor | Calibrated camera pair | Six strain components |
| Motion estimate | Stereo or sensor | Maximum W |
| Error review | Same-scene comparison | Perspective error scale |

Configuration follows one question: does the test need out-of-plane motion? For in-plane tension with negligible W, one camera with intrinsics and scale stays quick. Once bending, torsion or initial curvature appears, two cameras shoot the same speckle and stereo matching rebuilds coordinates in three dimensions, so W is read directly.

<a id="english-section-4"></a>

## Where out-of-plane displacement comes from

| Source | Typical case | Manifestation |
|---|---|---|
| Bending, torsion | Beams, plates, shells | Mid-surface shift |
| Buckling, instability | Thin walls under compression | Sudden outward bulge |
| Complex load | Asymmetric, impact, thermal | Three-dimensional path |
| Anisotropic material | Composites, biological tissue | Non-uniform internal pull |
| Curved geometry | Initial curvature, irregular shape | Uneven depth baseline |

Out-of-plane motion is the ordinary result of loading, not an anomaly. A bent beam arches, a compressed thin wall bulges before yielding, and impact, asymmetric load or temperature steer deformation off the original plane. Layered composites and tissue deform unevenly inside; a curved panel already varies in depth.

<a id="english-section-5"></a>

## The perspective error chain

| Stage | Event | 2D reading |
|---|---|---|
| Surface point moves | Travels along optical axis | Not recorded |
| Projection shifts | Image position changes | Logged as U, V |
| Displacement map | False in-plane part | Mixed with real stretch |
| Strain solve | Derivative of wrong map | In-plane strain biased |

Perspective error starts in projection geometry, not in a faulty algorithm. A camera projects a three-dimensional point; change its depth and the image position moves. The 2D solver only matches grey patterns between frames, so it counts that shift as in-plane motion. Even pure axial translation yields a plausible false field.

<a id="english-section-6"></a>

## Error amplification and strain distortion

| Factor | Direction | Effect |
|---|---|---|
| Out-of-plane W | Larger | Error scales up |
| Working distance | Shorter | Error grows |
| Vibration, impact | Stronger | Field fluctuates, distorts |
| Strain derivative | Amplifies noise | Local strain shifts |

The rule is short: perspective error rises with W and falls with working distance. A closer camera enlarges the shift from the same travel; strong vibration or impact rebound pushes the error further until results lose engineering value. Strain is a derivative of displacement, so bias is magnified again. Being systematic, the bias survives averaging.

<a id="english-section-7"></a>

## Objects that cannot stay planar

| Object | Why it leaves plane | Typical test |
|---|---|---|
| Thin plates, shells | Buckling, bending arch | Compression, shear |
| Beams, long members | Deflection along span | Bending, fatigue |
| Composite laminates | Asymmetric layup, delamination | Compression after impact |
| Curved parts | Initial curvature, springback | Forming, loading |
| Joints, connectors | Eccentric load, local lift | Shear, pull-off |

Some specimens work through out-of-plane motion by design. Thin walls carry load by bulging, and the arch at buckling is what matters; a bent beam deflects along its span, leaving a flattened mid-surface projection. Asymmetric laminates couple bending, impact damage shows as local bulges, and curved parts or eccentric joints start with W present.

<a id="english-section-8"></a>

## Practical conditions for keeping the assumption

| Condition | Requirement | If lost |
|---|---|---|
| Planarity | Flat surface, tiny W | Perspective error grows |
| Normal axis | Perpendicular to surface | Extra projection bias |
| Lighting | Even, steady, glare-free | Poor matching |
| Speckle | Contrasted, random, right size | Weaker subpixel accuracy |

Keeping the assumption takes four field conditions. The surface stays flat with W tiny against working distance; the source line sits near the 1% level, yet focal length and field set the real threshold, so confirm in a pilot. The optical axis faces the surface squarely, lighting stays even, and speckle needs contrast, randomness and matched grain size.

<a id="english-section-9"></a>

## Boundaries: components 2D cannot read

The 2D output list is fixed: in-plane U, V and strain εxx, εyy, εxy. W is absent, and so are εzz, εxz and εyz. The gap matters for failure: buckling is read from the outward bulge, delamination lives in through-thickness strain, and crack opening carries an out-of-plane part. Inference from strain drops is not measurement.

<a id="english-section-10"></a>

## Spotting contamination in 2D data

Several signs in 2D data point to contamination. The in-plane map shows scaling or drift contradicting load direction, such as abnormal lateral growth in uniaxial tension. Repeated runs vary widely, strain may drop overall at one moment, displacement traces spike at loading, and measured strain drifts from theory as load rises. Treat these as clues; bring stereo for a same-scene check.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Review the object

List load type and geometry, anticipate bending, buckling and torsion, and mark required strain components.

### 2. Choose the camera scheme

Use one normal camera for plane quantities; use two or more cameras for bending or curves.

### 3. Calibrate and apply speckle

Calibrate intrinsics and scale for one camera or full parameters for stereo; apply high-contrast random speckle.

### 4. Control field conditions

Face the optical axis to the surface, keep lighting even, and run a pilot to measure maximum W.

### 5. Review against signs

Check in-plane data for contamination signs, decide whether stereo should recheck, and record measured W.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC does not fix out-of-plane contamination by sharpening 2D arithmetic; it writes depth back into the solution. In stereo mode, two or more cameras shoot the same speckle in sync, and calibration plus stereo matching rebuilds coordinates, returning U, V, W maps with a tensor including εzz, εxz and εyz, so the planar assumption leaves the calculation. Conditions: usable speckle, the zone inside the calibrated volume, overlapping views. Boundaries remain: nothing exists outside the field or behind occlusion, and internal stress stays inferred; for thin-sheet tension with tiny W, a stereo setup is over-configuration and one camera costs less.

<a id="english-section-13"></a>

## Frequently asked questions

### How small must W be to leave 2D results intact?

No single figure. It should stay far below working distance, near the 1% source reference; focal length, field and accuracy target decide.

### Can the single camera be mounted at an angle?

Not advised. An oblique view projects in-plane motion onto unintended directions and enlarges perspective error; closer to normal is more dependable.

### Can existing 2D results be corrected afterwards?

Not by processing. The out-of-plane part cannot be separated from a single-view field. Check the contamination level with stereo or a displacement sensor, then decide.

<a id="english-section-14"></a>

## Conclusion

The planar assumption is the entry ticket for 2D-DIC, not a footnote. Before recording, ask whether the part bends, arches or starts curved; that beats tuning filters afterwards. Small W and simple loading favor one camera; parts deforming in three dimensions need stereo. A wrong setup costs a conclusion that must be redone.

<a id="english-section-15"></a>

## References

[Application limits of 2D-DIC and complementarity of 3D-DIC](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
