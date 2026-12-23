# 多测了什么：三维位移场与六分量应变张量

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 两个视角带来一组空间坐标，也带来 W 与三个面外应变分量。这篇把多测的部分逐项摊开，也把它的代价讲清楚。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两台相机给出一组三维坐标](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [位移从面内扩到三维](#chinese-section-4)
- [六个应变分量各管什么](#chinese-section-5)
- [体积应变的近似评估](#chinese-section-6)
- [曲面与复杂形状不再受限](#chinese-section-7)
- [复杂曲面零件的变形与回弹](#chinese-section-8)
- [边界：张量也要讲有效性](#chinese-section-9)
- [拿到六个分量之后怎么用](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

2D-DIC 交出的是一张平面位移图和三个应变分量；3D-DIC 交出的是一组空间坐标、三个位移分量和六个应变分量。多出来的 W 不只是多一个数字，它把弯曲、扭转、回弹纳入同一套坐标；多出来的 εzz、εxz、εyz 让厚度方向与面外剪切进入判读。薄壁件可结合形状信息近似评估厚度方向应变，曲面件不必再被压平成平板来测。多测的部分也有代价：噪声放大、空间分辨率与应变窗的取舍、边缘与遮挡都会影响张量质量，读数还要讲有效性。

<a id="chinese-section-2"></a>

## 两台相机给出一组三维坐标

| 环节 | 单相机 | 双相机立体 |
|---|---|---|
| 输入 | 一幅图像 | 两幅同步图像 |
| 深度 | 无 | 由视差解出 |
| 坐标 | 平面 X、Y | 空间 X、Y、Z |
| 标定 | 内参与比例系数 | 内外参与相对姿态 |
| 输出 | 面内位移 | 三维位移与张量 |

立体视觉的原理不神秘：同一表面点从两个略微不同的角度看，会落到两幅图像的不同位置，这个位置差就是视差。双相机标定后，内参、镜头畸变与两机相对位置已知，视差可换算成深度，再结合平面坐标得到表面点的空间坐标。标定时用标定板从多个角度拍摄，解出参数并检查重投影误差。两台相机是底线，多台相机可从更多方向补充重叠视场，减少遮挡空洞。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 结果 |
|---|---|---|
| 三维位移场 | 双相机同步采集 | U、V、W |
| 六分量应变 | 立体匹配与应变解算 | 完整张量 |
| 薄壁厚度应变 | 形状信息结合面内应变 | εzz 近似 |
| 曲面件回弹 | 覆盖曲面的立体视场 | 变形与回弹量 |
| 仿真对标 | 空间坐标与全场数据 | 模型验证 |

配置对应输出清单。要看三维位移场，双相机同步采集加标定就够；要六分量应变张量，还要稳定匹配与合适的应变计算窗口。薄壁件测厚度方向应变，要在面内应变之外引入形状信息做近似。曲面件与回弹测量关心变形后的空间姿态，视场要罩住整个曲面，标定体积要容纳回弹行程。做仿真对标还要统一坐标系，否则实验场与模型场摆不到一起。

<a id="chinese-section-4"></a>

## 位移从面内扩到三维

| 分量 | 方向 | 物理意义 |
|---|---|---|
| U | X 方向 | 面内平移 |
| V | Y 方向 | 面内平移 |
| W | 沿光轴 Z 向 | 离面运动 |
| 合位移 | 空间矢量 | 三维运动轨迹 |
| 位移梯度 | 空间导数 | 应变张量来源 |

2D-DIC 只给 U、V，离面运动要么被误算进面内，要么被忽略。3D-DIC 把位移扩成三个分量：U 沿 X、V 沿 Y、W 沿光轴，三者来自同一组三维坐标，变形前后相减即得。W 的出现改变了对试验的理解：弯曲件的挠度、薄壁件的鼓出与屈曲模态、冲击件的后仰，都直接写在 W 里；U、V 则保留面内拉伸、压缩与剪切的信息。三个分量拼成空间矢量，还能给出运动轨迹；位移场在空间求导，就得到应变张量。要注意 U、V、W 都是相对相机坐标系的量，报告前要说明坐标系与参考时刻。

<a id="chinese-section-5"></a>

## 六个应变分量各管什么

| 分量 | 含义 | 主要反映 |
|---|---|---|
| εxx | X 方向正应变 | 拉伸或压缩 |
| εyy | Y 方向正应变 | 拉伸或压缩 |
| εzz | Z 方向正应变 | 厚度方向伸缩 |
| εxy | 面内剪应变 | 平面内角度变化 |
| εxz | X-Z 面剪应变 | 厚度方向剪切 |
| εyz | Y-Z 面剪应变 | 厚度方向剪切 |

应变张量在三维空间里有六个独立分量，各管一件事。εxx、εyy 是面内正应变，正为拉伸、负为压缩；εxy 是面内剪应变，反映平面内角度畸变；εzz 是厚度方向正应变，弯曲时一侧拉伸一侧压缩，沿厚度变化；εxz、εyz 是面外剪应变，描述沿厚度的位移梯度不一致，在厚板、夹层、连接区与冲击下尤其值得看。六个分量合起来才是完整应变状态，主应变与等效应变都由它们算出；只看三个面内分量，等于假设面外可忽略，而它在弯曲、扭转、屈曲与冲击里往往不成立。

<a id="chinese-section-6"></a>

## 体积应变的近似评估

| 评估项 | 依据 | 适用与限制 |
|---|---|---|
| 面内正应变 | εxx 与 εyy | 直接测量 |
| 厚度正应变 | εzz 近似 | 薄壁、非严格平面 |
| 体积应变 | 三个正应变之和 | 近似评估 |
| 形状信息 | 曲面法向与厚度 | 结合使用 |
| 局限 | 厚度不可直接成像 | 仅作近似 |

体积应变描述微元体积的相对变化，小变形下近似等于三个正应变之和。面内 εxx、εyy 能直接测，厚度方向 εzz 却难从表面图像读出。对薄壁但非严格平面的结构，可结合形状信息近似评估：由重建曲面得到法向与局部厚度，把面内应变与曲面几何关联，推出厚度方向应变的估计。它适合薄壁件的整体趋势判断，不适合当成逐点精确测量，前提是薄壁且变形连续。

<a id="chinese-section-7"></a>

## 曲面与复杂形状不再受限

| 对象 | 形状特点 | 三维测量的价值 |
|---|---|---|
| 汽车覆盖件 | 大曲率、薄壁 | 冲压成形与回弹 |
| 飞机蒙皮 | 大面积曲面 | 载荷下变形与屈曲 |
| 塑料件 | 自由曲面、装配 | 受力变形与配合 |
| 钣金件 | 折弯与冲压 | 成形与回弹 |
| 不规则试件 | 非平面几何 | 无需压平或近似 |

平面假设要求试件是平板或近似平板，这在工程里限制很大。3D-DIC 不要求被测面平坦，曲面、折弯、带加强筋的零件都能直接测，形状只影响视场与遮挡。覆盖件、飞机蒙皮、塑料件、钣金件在载荷下的变形与回弹都能在真实形状上测，不必为迁就 2D 把零件压平或只取一小块。视角布置也更灵活：两台相机能看到变形区并满足夹角，工装与空间限制就容易绕开。

<a id="chinese-section-8"></a>

## 复杂曲面零件的变形与回弹

| 环节 | 测什么 | 关注点 |
|---|---|---|
| 加载中 | U、V、W 与应变场 | 变形分布与集中区 |
| 卸载后 | 三维坐标与 W | 回弹量与方向 |
| 成形过程 | 全场应变路径 | 开裂与起皱风险 |
| 装配阶段 | 配合面位移 | 间隙与预紧 |
| 对标仿真 | 回弹前后形状 | 模型修正 |

复杂曲面零件的变形与回弹，最能体现三维测量的价值。加载中，U、V、W 与六个应变分量一起记录，能看到应变集中在哪里、哪个区域先进入塑性、离面位移沿曲面如何分布；卸载后同一套坐标再测，形状之差就是回弹量与方向。覆盖件关心冲压回弹，蒙皮关心载荷下的鼓出与屈曲波形，塑料件关心装配变形与间隙。把这些数据交给仿真，回弹预测的修正就有逐点依据；回弹量往往不大，标定与参考点要提前规划。

<a id="chinese-section-9"></a>

## 边界：张量也要讲有效性

六个分量都能算出来，不等于每个分量都可信。第一是噪声放大：应变来自位移差分，差分放大高频噪声，离面方向的坐标精度通常低于面内，W 求导得到的 εzz、εxz、εyz 更容易被噪声主导。第二是空间分辨率与应变窗的取舍：应变窗大，噪声压得住但小范围集中被抹平；应变窗小，细节出来但噪声抬头，裂纹尖端、孔边与连接区尤其难选。第三是边缘与遮挡：重叠视场边缘、曲面遮挡区、散斑质量差的局部，匹配不可靠，张量在那里要么缺值要么带尖峰。有效性判断要看图是否平滑、分量是否自洽、边缘有无异常条纹，再定结论。

<a id="chinese-section-10"></a>

## 拿到六个分量之后怎么用

拿到 U、V、W 与六个分量之后，先别急着把每张云图都放进报告。先看位移场：量级与方向是否符合加载预期，离面量是否落在标定体积内。再看正应变：εxx、εyy、εzz 的符号与加载方式是否对得上，厚度方向应变沿截面变化是否符合弯曲或拉伸的判断。然后看剪应变：εxy 出现在哪些区域，εxz、εyz 是否在连接区、厚板或冲击区抬头。接着提炼指标：由六个分量算主应变与等效应变，找危险点，再与仿真或失效位置比对。最后写清口径：坐标系、参考时刻、应变窗大小与平滑方式。分量多不代表结论强，能讲清每个分量，才算把多测的用上了。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确输出清单

列出要 U、V、W 中的哪些，要哪几个应变分量，是否做厚度方向近似与回弹对比。

### 2. 布置立体视场

双相机或多台相机成夹角，重叠视场覆盖变形区与回弹范围，确认曲面遮挡不影响关键区。

### 3. 标定与坐标统一

用标定板完成内外参标定，统一试验坐标系与参考时刻，记录标定体积与重投影误差。

### 4. 采集与匹配

同步拍摄，控制光照与散斑质量；按变形速度设帧率，采集后检查匹配残差与空洞。

### 5. 解算与有效性复核

输出 U、V、W 与六分量，检查噪声、应变窗敏感性与边缘异常，再提炼主应变与危险点。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

多测一个维度，最后要落到一份逐分量可交代的位移与应变账本，XTDIC 的三维全场测量围绕它组织。双相机或多台相机同步拍摄，标定、立体匹配、重建后得到 U、V、W 位移场，求导得到六分量应变张量；薄壁件可结合形状近似厚度方向应变，曲面件在真实形状上测变形与回弹。成立条件：表面可做散斑、变形区在重叠视场内、离面行程不超标定体积、相机满足立体夹角。边界：边缘、遮挡与强反光处匹配不可靠，厚度方向只能近似，噪声会放大到面外分量。若试验只关心面内三个分量、试件严格平面、离面量极小，立体系统属于配置过剩，单相机更划算；要回弹或完整张量，单相机给不出。

<a id="chinese-section-13"></a>

## 常见问答

### 六个分量是不是每个都要用？

不一定。连接、厚板或冲击问题要看 εxz、εyz；薄壁弯曲要看 εzz；普通面内拉伸以 εxx、εyy、εxy 为主。先拿到完整张量再决定用哪几个，比一开始就假定面外可忽略稳妥。

### 厚度方向应变为什么只能近似？

相机只能看到表面，厚度方向的变化没有直接图像信息。薄壁件可结合重建形状、法向与局部厚度，由面内应变推出估计；厚件或内部变化大的件，这个近似就不合适。

### 张量结果出现尖峰或空洞怎么办？

先查匹配质量与散斑，再看应变窗是否过小、是否落在遮挡或边缘区。适当放大窗口、剔除不可靠点或补拍视角，比直接平滑掉尖峰更能保住结论。

<a id="chinese-section-14"></a>

## 结语

3D-DIC 多测的部分，说到底是一组空间坐标带来的 W 与三个面外应变分量。它们让弯曲、扭转、屈曲、回弹与厚度方向的变化有了读数，也让薄壁件与曲面件不必再迁就平面假设。代价是噪声、分辨率与遮挡约束更明显，张量必须逐分量判断有效性。拿到六个分量之后，先核对物理意义，再提炼主应变与危险点，最后写清口径，多测的维度才真正变成结论的分量。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC 为何成为主流 DIC 应用技术](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Measuring more: three-dimensional displacement fields and the six-component strain tensor

## Contents

- [Executive answer](#english-section-1)
- [Two cameras give one set of 3D coordinates](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Displacement expands from plane to space](#english-section-4)
- [What each of the six strain components tells](#english-section-5)
- [Approximate assessment of volumetric strain](#english-section-6)
- [Curved and complex shapes no longer limited](#english-section-7)
- [Deformation and springback of curved parts](#english-section-8)
- [Boundaries: tensor validity matters](#english-section-9)
- [Using the six components after measurement](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A 2D-DIC output is a planar displacement map with three strain components; stereo adds spatial coordinates and six strain components. The extra W brings bending, torsion and springback into one frame, and εzz, εxz and εyz bring thickness and out-of-plane shear into interpretation. Thin walls approximate thickness strain from shape, and curved parts need no flattening. Costs appear too: amplified noise, resolution trade-offs, edge and occlusion effects affect validity.

<a id="english-section-2"></a>

## Two cameras give one set of 3D coordinates

| Stage | Single camera | Stereo pair |
|---|---|---|
| Input | One image | Two synced images |
| Depth | None | Solved from parallax |
| Coordinates | Planar X, Y | Spatial X, Y, Z |
| Calibration | Intrinsics, scale | Intrinsics, extrinsics |
| Output | In-plane motion | 3D motion, tensor |

Stereo vision is straightforward: one point seen from two angles lands at different image positions, and that offset is parallax. After calibration, intrinsics, distortion and pose are known, so parallax converts to depth and yields position. A target shot at several angles supplies reprojection checks.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| 3D displacement | Synchronized stereo | U, V, W |
| Six-component strain | Stereo matching, solving | Full tensor |
| Thickness strain | Shape information | Approximate εzz |
| Springback | Field over surface | Deformation |
| Simulation check | Spatial coordinates | Model validation |

Configuration maps to the output list. A displacement field needs synchronized stereo and calibration; a six-component tensor also needs stable matching and a strain window. Thickness strain on thin walls uses shape information. Curved parts and springback need a field over the surface and volume holding travel; simulation comparison needs one shared frame.

<a id="english-section-4"></a>

## Displacement expands from plane to space

| Component | Direction | Meaning |
|---|---|---|
| U | X axis | In-plane translation |
| V | Y axis | In-plane translation |
| W | Optical axis | Out-of-plane motion |
| Vector | Spatial resultant | Motion trajectory |
| Gradient | Spatial derivative | Strain tensor source |

2D-DIC returns only U and V, so out-of-plane motion is misread. Stereo extends displacement to U along X, V along Y and W along the axis, all differenced from the same coordinates. W carries deflection, bulging, buckling and impact recoil; U and V keep in-plane tension and shear. Differentiated in space, the field yields the strain tensor.

<a id="english-section-5"></a>

## What each of the six strain components tells

| Component | Meaning | Reflects |
|---|---|---|
| εxx | Normal strain, X | Tension, compression |
| εyy | Normal strain, Y | Tension, compression |
| εzz | Normal strain, Z | Through-thickness stretch |
| εxy | In-plane shear | Angular distortion |
| εxz | X-Z shear | Through-thickness shear |
| εyz | Y-Z shear | Through-thickness shear |

A spatial strain tensor has six independent components. εxx and εyy are in-plane normal strains, positive in tension; εxy is in-plane shear, measuring angular distortion. εzz is thickness normal strain, varying through a bent section; εxz and εyz are out-of-plane shears, key in thick plates and joints. Principal and equivalent strains need all six.

<a id="english-section-6"></a>

## Approximate assessment of volumetric strain

| Item | Basis | Scope |
|---|---|---|
| In-plane normal strain | εxx, εyy | Directly measured |
| Thickness normal strain | εzz approximate | Thin walls |
| Volumetric strain | Sum of normal strains | Approximate estimate |
| Shape information | Normals, thickness | Used together |
| Limit | Thickness not imaged | Estimate only |

Volumetric strain approximates the sum of three normal strains for small deformation. In-plane εxx and εyy are measured directly, while εzz is hard to read from surface images. For thin walls not perfectly flat, reconstructed shape gives normals and local thickness, linking in-plane strain to geometry. It suits trend judgement, not pointwise precision.

<a id="english-section-7"></a>

## Curved and complex shapes no longer limited

| Object | Shape feature | Value of 3D |
|---|---|---|
| Body panel | Large curvature, thin | Forming, springback |
| Aircraft skin | Wide curved surface | Deformation, buckling |
| Plastic part | Free-form surface | Load deformation, fit |
| Sheet metal | Bends, stamping | Forming, springback |
| Irregular coupon | Non-planar geometry | No flattening |

A planar assumption demands a flat specimen, a severe limit in practice. Stereo needs no flat surface because it reconstructs coordinates: shape affects field of view and occlusion, not the method. Curved, bent and stiffened parts are measured as they are, including body panels, aircraft skins, plastic parts and sheet metal. Viewpoints stay flexible while cameras see the zone properly.

<a id="english-section-8"></a>

## Deformation and springback of curved parts

| Stage | Measured | Focus |
|---|---|---|
| Loading | U, V, W, strain | Distribution, concentration |
| Unloading | Coordinates, W | Springback amount, direction |
| Forming | Full strain path | Cracking, wrinkling risk |
| Assembly | Mating-surface motion | Gap, preload |
| Simulation check | Shapes before, after | Model update |

Deformation and springback of curved parts show stereo value clearly. During loading, U, V, W and six components reveal where strain concentrates and how out-of-plane motion spreads. After unloading, shape difference gives springback amount and direction. Body panels care about springback, aircraft skins about bulging and buckling, plastic parts about fit. These maps give simulation point-by-point evidence.

<a id="english-section-9"></a>

## Boundaries: tensor validity matters

Six components can be computed without every one being trustworthy. First, noise amplification: strain comes from differences and out-of-plane coordinates are less accurate, so W-derived εzz, εxz and εyz attract noise. Second, resolution trades against strain window: large windows suppress noise but blur local detail, small windows reveal detail and raise noise. Third, edges and occlusion leave gaps or spikes. Check smoothness, component consistency and edge anomalies before trusting conclusions.

<a id="english-section-10"></a>

## Using the six components after measurement

With U, V, W and six components in hand, resist filling a report with every map. Check the displacement field first: consistent magnitudes, W inside the calibrated volume, continuous distribution. Then check normal strains for sign and section variation, and shear strains in joints, thick plates or impact zones. Extract principal and equivalent strains, locate maxima, compare with simulation, and state coordinates, reference instant and strain window.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the output list

List required U, V, W and strain components, plus thickness approximation or springback.

### 2. Arrange the stereo field

Angle cameras so overlap covers deformation and springback travel, without occlusion in critical areas.

### 3. Calibrate and unify coordinates

Calibrate intrinsics and extrinsics, unify coordinates and reference instant, record calibrated volume.

### 4. Capture and match

Capture in sync under controlled light and speckle; set frame rate to deformation speed and inspect gaps.

### 5. Solve and review validity

Output U, V, W and six components, review noise, window sensitivity and edge anomalies, extract principal strain.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Multi-dimensional measurement ends in a per-component ledger, and XTDIC stereo measurement is organised around it. Synchronized cameras, calibration and matching give U, V, W maps and a six-component tensor; thin walls approximate thickness strain from shape, curved parts need no flattening. Conditions: surface speckle, zone inside overlap, travel within volume, proper stereo angle. Boundaries: unreliable matching at edges, occlusion and glare, thickness approximated, amplified noise in out-of-plane components. For strictly planar tests with tiny W and in-plane quantities only, stereo is over-configuration; springback or a full tensor needs it.

<a id="english-section-13"></a>

## Frequently asked questions

### Are all six components always needed?

Not always. Joints, thick plates and impact need εxz, εyz; bent thin walls need εzz; in-plane tension needs εxx, εyy, εxy. Get the full tensor first.

### Why can thickness strain only be approximated?

Cameras see surfaces, and thickness change leaves no image. For thin walls, shape, normals and thickness estimate it from in-plane strain; thick parts do not.

### What if the tensor shows spikes or gaps?

Check matching and speckle first, then whether the window is small or the point sits at an edge. Enlarging the window, rejecting points or adding views beats smoothing spikes.

<a id="english-section-14"></a>

## Conclusion

3D-DIC adds one set of spatial coordinates, bringing W and three out-of-plane strain components into the reading. Bending, buckling, springback and thickness change gain numbers; thin walls or curved parts stop bending to a planar assumption. Noise, resolution and occlusion constraints remain, so validity is judged component by component; checking physical meaning turns extra dimensions into evidence.

<a id="english-section-15"></a>

## References

[Why 3D-DIC became the mainstream DIC technology](https://www.xtop3d.com/faqdetail/zddicyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
