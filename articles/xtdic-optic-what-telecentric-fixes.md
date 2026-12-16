# 远心镜头能修什么、不能修什么：一张边界清单

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [「修」字的三种含义](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [能修：离面位移引起的放大率变化](#chinese-section-4)
- [能修：视场边缘的形状畸变](#chinese-section-5)
- [不能修：散斑质量与相关性退化](#chinese-section-6)
- [不能修：光源波动与振动](#chinese-section-7)
- [不能修：超景深的大位移](#chinese-section-8)
- [边界清单表化](#chinese-section-9)
- [什么时候该转双相机立体](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

远心镜头不是通用的图像改良器，它只在成像几何这一个层面动手。物方远心的主光线平行于光轴、入瞳位于无穷远，所以在景深范围内沿光轴移动不改变像的大小，视场边缘的形状也不发生透视畸变；这两件事正好对应单相机 DIC 里离面位移引起的放大率误差和边缘形状偏差。散斑质量、光源波动、支架振动、超出景深的大位移，都不在它的职责范围。把能修与不能修分开列清，选型和排查才不会找错对象。

<a id="chinese-section-2"></a>

## 「修」字的三种含义

工程讨论里的“修”至少有三层意思：一是让误差不再进入结果，二是让图像看起来更正常，三是把产生问题的根源去掉。远心镜头做的是第一层。它既不消除离面位移，也不测量离面位移，只是让离面位移不再改变放大率，从而不再被算法误读成面内变形。

它也改变不了散斑、光源和支架的状态，只是让几何误差不再叠加到这些因素之上。分清这三层，就能理解为什么有些问题换了镜头就消失，有些问题换了镜头依旧存在。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 面内位移与应变 | 单相机加远心镜头 | 亚像素追踪散斑，输出 U、V 与应变 |
| 放大率不随物距变化 | 物方远心光路 | 景深内沿光轴移动，像面尺寸不变 |
| 视场位置不引起形状偏差 | 远心成像几何 | 视场边缘正方形仍为正方形 |
| 图像链进入解算 | XTDIC 采集与全场计算 | 给出面内位移场与应变场 |
| 识别不归镜头管的问题 | 边界清单 | 分别查散斑、光源、支架与景深 |

表格前四行是镜头与采集链路能承担的部分，最后一行提醒把不属于镜头的问题单独列出来。具体镜头参数与现场视场、景深、工作距离有关，需按实际工位确认。

<a id="chinese-section-4"></a>

## 能修：离面位移引起的放大率变化

| 环节 | 普通镜头 | 远心镜头 |
|---|---|---|
| 试样沿光轴移动 | 放大率随距离改变 | 景深内放大率不变 |
| 图像上的散斑 | 整体变大或变小 | 大小保持不变 |
| 算法解读 | 误判为面内膨胀或收缩 | 只响应面内变形 |
| 结果 | 叠加均匀虚假应变 | 该类系统误差被压掉 |

试样受载后沿光轴方向的离面位移 W 几乎不可避免，夹具间隙、对中偏差、试样初始不平度都会带来。普通镜头特别是有限共轭距镜头，放大率随到镜头的距离变化，近大远小；W 让整幅图的散斑像被均匀缩放，而 DIC 算法默认帧间变化只有面内变形与位移，于是把缩放算成了面内应变。远心镜头在景深内保持放大率恒定，这条传导链在成像环节就被切断。这是它能修的第一件事，也是单相机 DIC 看重它的原因。

<a id="chinese-section-5"></a>

## 能修：视场边缘的形状畸变

| 现象 | 普通透视镜头 | 远心镜头 |
|---|---|---|
| 视场中心 | 形状基本正常 | 形状正常 |
| 视场边缘 | 正方形网格看成梯形 | 正方形仍是正方形 |
| 中心与边缘换算 | 系数不一致 | 基准一致 |

透视畸变不只是让边缘“看着弯”，更实际的影响是中心与边缘的像素到毫米换算系数不一致。带台阶、带弧度或视场较大的试样，边缘区域的散斑图案形状被扭曲，匹配窗口里的图案与中心区不是同一套几何关系。远心镜头只有近平行光轴的光线参与成像，形状不随视场位置改变，正方形网格在图像边缘仍是正方形，整幅视场可以用同一套换算基准。这是它能修的第二件事。

<a id="chinese-section-6"></a>

## 不能修：散斑质量与相关性退化

| 问题 | 表现 | 该去哪里解决 |
|---|---|---|
| 散斑对比度不足 | 图案模糊、灰度差小 | 散斑制备与照明 |
| 散斑层脱落或滑移 | 局部图案不再随表面变形 | 表面处理与附着工艺 |
| 散斑过粗或过细 | 子区匹配不稳定 | 散斑尺度与相机分辨率匹配 |

远心镜头只改变光线进入的方式，不改变试样表面的散斑。对比度低、散斑层脱落、局部滑移、颗粒过粗或过细，都会直接降低图案与表面变形之间的相关性，算法再稳也找不回已经丢失的信息。这类问题要回到散斑制备、表面处理与照明，不在镜头选型里。

<a id="chinese-section-7"></a>

## 不能修：光源波动与振动

| 干扰 | 在图像上的表现 | 远心镜头能否处理 |
|---|---|---|
| 光源亮度波动 | 同一物理点帧间灰度变化 | 不能 |
| 照明不均匀 | 明暗区、局部灰度梯度 | 不能 |
| 支架或相机振动 | 全场位移漂移 | 不能 |
| 镜头松动或对焦漂移 | 放大率整体偏移 | 不能，且需重新标定 |

环境光、电源波动、灯具老化都会让同一物理点在连续帧里的灰度变化，算法可能把这种灰度变化误当成位移；支架刚度不足、相机或镜头松动则会让整幅图发生漂移。远心镜头对这两类干扰没有抑制作用，它只负责让光线以平行光轴的方式进入，并不能让光源变稳、让支架变硬。发现帧间灰度波动或全场漂移，应先查光源与机械结构。

<a id="chinese-section-8"></a>

## 不能修：超景深的大位移

| 离面位移量 | 远心镜头表现 | 后果 |
|---|---|---|
| 景深范围内 | 放大率恒定、图像清晰 | 几何误差被抑制 |
| 接近景深边缘 | 边缘开始失焦 | 散斑变糊、匹配变差 |
| 超出景深 | 明显失焦 | 图像质量不合格，与放大率无关 |

恒定放大率有一个前提：在景深范围内。离面位移一旦超出景深，图像失焦、散斑边缘变糊，匹配精度下降，这时问题已经不是放大率随距离变化，而是图像看不清。指望远心镜头解决大幅沿光轴移动的工况，是把它用在了职责之外；这种情况要么减小离面位移，要么增大景深，要么改用能直接解出第三维的方案。

<a id="chinese-section-9"></a>

## 边界清单表化

| 问题类别 | 远心镜头能否修 | 说明 |
|---|---|---|
| 离面位移引起的放大率变化 | 能 | 景深内恒定放大率吸收 |
| 视场位置引起的形状畸变 | 能 | 消除透视畸变 |
| 散斑质量与相关性退化 | 不能 | 散斑制备与表面处理 |
| 光源波动与照明不均 | 不能 | 照明方案与同步 |
| 支架振动与相机松动 | 不能 | 机械刚度与紧固 |
| 超出景深的离面位移 | 不能 | 失焦，图像质量下降 |
| 离面位移本身的大小 | 不能 | 单相机不具备解算能力 |

把清单摊开看，镜头能负责的是前两项，都是成像几何；后五项分别落在散斑、照明、机械、景深与系统形态上。排查时按这张表逐项对照，比笼统地怀疑镜头或算法更快找到根源。

<a id="chinese-section-10"></a>

## 什么时候该转双相机立体

| 需求 | 单相机加远心 | 双相机立体 |
|---|---|---|
| 只关心面内位移与应变 | 合适 | 可用，但配置更复杂 |
| 需要离面位移数值 | 给不出 | 由视差解出第三维 |
| 需要三维变形或曲面测量 | 不足 | 具备三维重建能力 |
| 离面位移大且超出景深 | 不适用 | 由三维重建处理 |

当问题从“离面位移干扰面内读数”变成“要测离面位移本身”，路线就该换。单相机只有一个视角，无法感知也无法测量 W，远心镜头只是把这个未知量对放大率的影响消掉；双相机立体靠两个视角的视差直接解出第三维，问题性质从避开变成测出。另外，试样整体大幅沿光轴移动、超出景深时，也应考虑立体方案，而不是继续加严对镜头的要求。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：列出当前的问题现象

把云图异常、图像异常与现场条件分开记录：是全场均匀偏差，是局部数据缺失，还是帧间灰度波动或整体漂移。

### 第二步：按边界清单归类

对照能修与不能修两张清单，把现象归到成像几何、散斑、照明、机械或景深哪一类，先排除不归镜头管的因素。

### 第三步：确认离面位移是否在景深内

结合夹具状态与加载方式粗估最大载荷下的离面位移，判断是否落在景深范围内；超出景深时先调整工位或方案。

### 第四步：装调、标定与图像自检

保持光圈与对焦不动，换镜头或调整工作距离后重新标定；拍静态图检查视场四角清晰度与灰度，确认无饱和、无明显暗区。

### 第五步：对照验证并决定是否升级

用刚性平移对照检查残留均匀偏差，若仍存在且确认来自离面位移，再考虑转双相机立体；记录镜头、工作距离与景深设置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把远心镜头放进 XTDIC 三维全场应变测量系统的链路里看，它只是前端光学的一个环节，价值在于把成像几何误差挡在解算之前：镜头端保持放大率与形状，采集端记录图像序列，解算端输出面内位移场与应变场。成立条件有三条：测量对象以面内位移与应变为主；离面位移在景深范围内可控；视场与工作距离匹配现场工位。

边界要写在前面：它不测离面位移，不改善散斑相关性，也抑制不了光源波动与支架振动。若把这些期望都压在镜头上，就容易出现配置过剩，在散斑质量差、照明不稳的工况下先升级远心镜头往往不划算，因为短板根本不在几何。先按清单补齐散斑、照明与刚度，再评估镜头，顺序才不会反。

<a id="chinese-section-13"></a>

## 常见问答

### 远心镜头能消除离面位移吗？

不能。它既不消除也不测量离面位移，只是让离面位移在景深范围内不再改变放大率。要测离面位移，得靠双相机视差或其他传感器。

### 换了远心镜头，为什么图像还是模糊？

先看离面位移是否超出景深，再看对焦、散斑对比度与表面反光。镜头只管成像几何，管不了大幅沿光轴移动造成的失焦，也管不了散斑质量差。

### 什么时候应该从单相机转向双相机立体？

需要离面位移数值或三维变形时，试样带较大曲率时，或者沿光轴移动已超出景深时。立体测量直接解出第三维，而不是绕开它。

<a id="chinese-section-14"></a>

## 结语

远心镜头是一件有边界的工具：它切断从离面位移到虚假面内应变的传导，也消除透视畸变；对散斑、光源、振动和超出景深的位移，它什么也做不了。在这个边界内使用，它精准有效；越过边界去要求它，就成了配置过剩。选型之前先把问题归对类，比换什么镜头都重要。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# What a telecentric lens fixes and what it cannot: a boundary list

## Contents

- [Executive answer](#english-section-1)
- [Three meanings of fix](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Fixes magnification change from axial motion](#english-section-4)
- [Fixes shape distortion at the field edge](#english-section-5)
- [Cannot fix speckle quality or correlation](#english-section-6)
- [Cannot fix light fluctuation or vibration](#english-section-7)
- [Cannot fix motion beyond the depth](#english-section-8)
- [Boundary list in table form](#english-section-9)
- [When to move to stereo](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A telecentric lens is not a general image enhancer; it works on imaging geometry alone. With object-side chief rays parallel to the axis and the entrance pupil at infinity, image size stays fixed when the object moves along the axis within the depth of field, and edge shapes keep their proportions. These two properties answer the magnification error from out-of-plane motion and the edge shape bias in single-camera DIC. Speckle, light fluctuation, vibration and motion beyond the depth are outside its job.

<a id="english-section-2"></a>

## Three meanings of fix

In engineering talk, fix carries three meanings: keep an error out of the result, make the image look normal, or remove the source. A telecentric lens does the first. It neither removes out-of-plane motion nor measures it; it stops that motion from changing magnification, so the algorithm no longer misreads it as in-plane deformation.

It also leaves speckle, lighting and brackets untouched.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| In-plane displacement and strain | Single camera, telecentric lens | Sub-pixel tracking gives U, V, strain |
| Stable magnification with distance | Object-side telecentric path | Image size fixed within depth |
| Uniform shape across field | Telecentric geometry | Edge squares stay square |
| Images into solving | XTDIC acquisition and computation | In-plane fields |
| Separating non-lens problems | Boundary checklist | Check speckle, light, bracket, depth |

The first four rows are optics and acquisition; the last is what the lens does not own.

<a id="english-section-4"></a>

## Fixes magnification change from axial motion

| Stage | Ordinary lens | Telecentric lens |
|---|---|---|
| Axial motion | Magnification follows distance | Fixed within depth |
| Pattern in image | Scales up or down | Size unchanged |
| Algorithm reading | In-plane expansion or contraction | In-plane strain only |
| Result | Uniform spurious strain | Error path cut |

Out-of-plane displacement W is almost unavoidable under load: grip clearance, alignment error and initial flatness all produce some. An ordinary lens changes magnification with distance, so W scales the whole pattern, and DIC reads that scaling as in-plane strain. A telecentric lens holds magnification constant within the depth of field.

<a id="english-section-5"></a>

## Fixes shape distortion at the field edge

| Effect | Perspective lens | Telecentric lens |
|---|---|---|
| Centre | Shape roughly normal | Shape normal |
| Edge | Square grid looks trapezoidal | Squares stay square |
| Centre vs edge | Factors differ | One basis |

Centre and edge no longer share one pixel-to-millimetre factor. On stepped or curved specimens the edge pattern is distorted and no longer matches the geometry at the centre. With only near-parallel rays, shape does not change with field position; the whole field uses one basis.

<a id="english-section-6"></a>

## Cannot fix speckle quality or correlation

| Problem | Sign | Where to solve it |
|---|---|---|
| Low speckle contrast | Blurred pattern, small grey range | Speckle and lighting |
| Peeling or slipping | Pattern stops following surface | Surface treatment |
| Grain too coarse or fine | Unstable subset matching | Speckle scale vs resolution |

The lens changes how rays enter, not the speckle on the surface. Low contrast, peeling, slip or a wrong grain size all reduce correlation between pattern and deformation. Lost information is not recovered by any algorithm; go back to surface preparation and lighting.

<a id="english-section-7"></a>

## Cannot fix light fluctuation or vibration

| Disturbance | Image symptom | Handled by lens |
|---|---|---|
| Light fluctuation | Grey level changes between frames | No |
| Uneven illumination | Bright and dark zones | No |
| Bracket or camera vibration | Full-field drift | No |
| Loose lens or focus drift | Global magnification shift | No; recalibrate |

Ambient light, supply fluctuation and lamp ageing vary the grey level between frames, which the algorithm can read as displacement; a weak bracket or loose camera shifts the whole image. The lens suppresses neither; it cannot steady a lamp or stiffen a support.

<a id="english-section-8"></a>

## Cannot fix motion beyond the depth

| Axial motion | Telecentric behaviour | Consequence |
|---|---|---|
| Within depth | Magnification fixed, sharp image | Error suppressed |
| Near depth limit | Edge begins to defocus | Speckle blurs, matching drops |
| Beyond depth | Clear defocus | Quality fails, unrelated to scale |

Constant magnification holds only inside the depth of field. Beyond it the image defocuses, speckle edges blur and matching accuracy falls; the issue is no longer a shifting scale but a poor image. Expecting the lens to handle large axial travel places it outside its duty.

<a id="english-section-9"></a>

## Boundary list in table form

| Problem class | Fixed by lens | Explanation |
|---|---|---|
| Magnification change from axial motion | Yes | Constant magnification absorbs it |
| Shape distortion with field position | Yes | Perspective distortion removed |
| Speckle quality and correlation | No | Preparation and surface treatment |
| Light fluctuation, uneven lighting | No | Lighting design and synchronisation |
| Bracket vibration, loose camera | No | Stiffness and fastening |
| Axial motion beyond depth | No | Defocus degrades the image |
| Size of out-of-plane displacement | No | Single camera cannot solve it |

The lens owns the first two rows; the other five fall to speckle, lighting, mechanics, depth and system form. Row-by-row checking beats blaming lens or algorithm.

<a id="english-section-10"></a>

## When to move to stereo

| Need | Single camera, telecentric lens | Stereo pair |
|---|---|---|
| In-plane quantities only | Suitable | Works, more complex |
| Out-of-plane values | Cannot give them | From parallax |
| 3D deformation, curved surfaces | Insufficient | 3D reconstruction |
| Large axial motion | Not suitable | Handled in reconstruction |

When the question changes from avoiding axial motion to measuring it, the route changes. One camera has one view and cannot sense or compute W; the lens only removes its effect on magnification. Stereo solves the third dimension from parallax, turning avoidance into measurement.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: List symptoms

Record what the strain map, image and bench show: uniform bias, local data loss, frame-to-frame grey change or drift.

### Step 2: Classify by the list

Match each symptom against geometry, speckle, lighting, mechanics or depth, and rule out first what the lens does not own.

### Step 3: Check motion against depth

Estimate out-of-plane displacement at peak load from grip state and loading mode; if it exceeds the depth, adjust bench or route.

### Step 4: Calibrate and inspect

Keep aperture and focus fixed, recalibrate after a lens or distance change, and check corner sharpness, saturation and dark zones.

### Step 5: Reference and upgrade

Run a rigid translation reference; if residual bias persists and comes from axial motion, consider stereo and log distance and depth.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Inside the XTDIC 3D full-field strain measurement chain, the telecentric lens is one front-end optical stage: the lens holds magnification and shape, acquisition records the series, and the solver outputs in-plane displacement and strain fields. Conditions: in-plane targets, axial motion within the depth of field, and field and working distance matched to the bench.

The boundary comes first: it does not measure out-of-plane displacement, improve speckle correlation, or suppress light fluctuation and vibration. Loading these expectations onto the lens leads to over-specification; upgrading the lens while speckle and lighting are weak is rarely worthwhile.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a telecentric lens remove out-of-plane displacement?

No. It neither removes nor measures it, and only keeps that motion from changing magnification within the depth of field. Measuring it needs stereo parallax or another sensor.

### With a telecentric lens, why is the image still blurred?

Check whether axial motion has left the depth of field, then focus, speckle contrast and surface reflection.

### When should a single camera switch to stereo?

When out-of-plane displacement or 3D deformation is wanted, when the specimen is curved, or when axial travel exceeds the depth of field.

<a id="english-section-14"></a>

## Conclusion

A telecentric lens is a boundary tool: it cuts the path from out-of-plane motion to false in-plane strain and removes perspective distortion, and does nothing for speckle, light, vibration or motion beyond the depth. Inside that boundary it is precise; outside it becomes over-specification.

<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
