# 显微尺度下的五步解算：散斑、采集、子集匹配、位移场与应变场

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 五步解算在显微尺度下并没有换算法，换的是每一步的量级与失败方式。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [显微尺度把哪一步变难了](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [第一步 散斑制备：喷涂、蚀刻与自然纹理](#chinese-section-4)
- [第二步 图像采集：不同加载状态连续拍摄](#chinese-section-5)
- [第三步 子集匹配：参考图取 subset](#chinese-section-6)
- [第四步 位移场计算：相关性系数最大化](#chinese-section-7)
- [第五步 应变场计算：对位移场微分](#chinese-section-8)
- [光学放大与亚像素插值插在哪](#chinese-section-9)
- [五步链上最常见的失效点](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

显微 DIC 的解算仍然是五步：散斑制备、图像采集、子集匹配、位移场计算、应变场计算，顺序与常规 DIC 完全同构。差别在于量级：散斑尺寸必须适配显微镜分辨率，否则子集内纹理不足或被光学系统抹平；图像采集受浅景深约束，离面位移就可能造成失焦；子集覆盖的物理尺寸更小，位移读数要靠亚像素插值细化；应变场是对位移场做微分，噪声放大更明显。显微 DIC 在这五步之上增加光学放大与亚像素插值算法，两者叠加让测量精度达到纳米量级。五个环节里只要有一个不成立，后面四步算得再稳也只是把误差往后传。

<a id="chinese-section-2"></a>

## 显微尺度把哪一步变难了

五步里没有哪一步被替换，但每一步的容错空间都被压窄了。常规 DIC 里做错的散斑也许还能出图，显微下同样的错误会直接让相关运算找不到匹配对象。

| 解算步骤 | 常规尺度下的常态 | 显微尺度下被压缩的地方 |
|---|---|---|
| 散斑制备 | 喷漆即可 | 尺寸须适配显微镜分辨率 |
| 图像采集 | 景深足够 | 景深浅，离面位移易失焦 |
| 子集匹配 | 子集覆盖较大物理面积 | 子集覆盖的物理尺寸更小 |
| 位移场计算 | 像素级读数基本够用 | 依赖亚像素插值提高精度 |
| 应变场计算 | 噪声可控 | 微分后噪声放大更明显 |

理解这张表的方式不是记住哪个更难，而是记住：显微下每一步的输入都比常规场景更脆弱，前一步的瑕疵不会被平均掉，只会被放大。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 关键环节 | 对应配置 |
|---|---|---|
| 可追踪的表面纹理 | 散斑制备 | 制斑套装：喷涂、蚀刻或自然纹理 |
| 变形前后的图像序列 | 图像采集 | 双工业相机 + 稳定光源 |
| 稳定的像素对应关系 | 子集匹配 | 显微 DIC 分析软件 |
| 亚像素级位移读数 | 位移场计算 | 光学放大 + 亚像素插值算法 |
| 全场应变分布 | 应变场计算 | 对位移场做微分运算 |
| 1–10 mm 视野与 20 με 精度 | 全链共同作用 | 约 10 倍放大显微镜配套 |

这六行是同一条链的六个位置。越靠前的环节越接近样品本身，越靠后越接近算法；配置选型时优先把前两项定死。

<a id="chinese-section-4"></a>

## 第一步 散斑制备：喷涂、蚀刻与自然纹理

散斑制备是五步里直接接触样品的一步，做法有喷涂、蚀刻，或直接利用样品表面的自然纹理。判据只有一条：散斑尺寸适配显微镜分辨率。

| 做法 | 适用情形 | 显微下要注意什么 |
|---|---|---|
| 喷涂 | 表面平整、可承受涂层 | 颗粒过细会被光学系统抹平 |
| 蚀刻 | 需要更细、更稳定的图案 | 图案尺寸须落在像素可分辨范围 |
| 自然纹理 | 表面已有足够灰度起伏 | 纹理须随机，不能有方向性 |

过大与过小都不可用：过大则子集内纹理不足，相关峰不尖锐；过小则被光学系统抹成一片灰。透明样品需要先做表面处理喷涂散斑，或在反射模式下配合特殊光源。

<a id="chinese-section-5"></a>

## 第二步 图像采集：不同加载状态连续拍摄

图像采集要做的是在不同加载状态下连续拍摄，让参考图像与变形后图像成对出现。显微下这一步的约束来自景深：视野只有 1–10 mm，景深极浅，样品的离面位移就足以让图像失焦。

| 采集要素 | 要求 | 显微下的额外考虑 |
|---|---|---|
| 加载状态 | 不同状态下连续拍摄 | 每次状态切换后重新确认对焦 |
| 图像质量 | 灰度稳定、对比度足够 | 避免照明波动造成的假位移 |
| 采样节奏 | 与加载程序同步 | 温度类试验须等热状态稳定 |
| 环境振动 | 越小越好 | 建议防震平台或气浮隔振台 |

采集阶段最容易被忽略的是「什么时候可以开始拍」。温度未稳、振动未消、对焦未清时拍下的图像，后面怎么解算都带着这份不确定。

<a id="chinese-section-6"></a>

## 第三步 子集匹配：参考图取 subset

子集匹配的做法是：在参考图像上划定一个 subset，再到变形后的图像里寻找它的最佳匹配位置。显微下子集覆盖的物理尺寸比常规场景小得多，这意味着子集内包含的纹理信息量更少，对散斑质量的要求更高。

| 匹配要素 | 含义 | 显微下的敏感点 |
|---|---|---|
| subset 大小 | 参与匹配的像素块尺寸 | 过大则抹平局部应变，过小则纹理不足 |
| 参考图像 | 作为基准的那一帧 | 参考帧须对焦清晰、无振动 |
| 搜索范围 | 变形后图像上的候选区域 | 超出范围会匹配到错误位置 |
| 相关性判据 | 判断匹配好坏的标准 | 纹理不足时判据失去区分度 |

子集尺寸不是越大越稳。子集越大，结果越平滑，但局部应变集中会被抹掉；子集越小，空间分辨率越高，噪声越容易进来。

<a id="chinese-section-7"></a>

## 第四步 位移场计算：相关性系数最大化

位移场计算通过相关性系数最大化，确定每个子集的位移，逐个子集排开就得到全场位移。这一步的精度上限由像素当量决定，而显微 DIC 靠光学放大与亚像素插值算法把这个上限往下压。

| 环节 | 作用 | 边界 |
|---|---|---|
| 光学放大 | 提高单位物理尺寸的像素数 | 受视野与景深反向约束 |
| 亚像素插值 | 细化像素级位移读数 | 依赖散斑灰度质量 |
| 相关性系数最大化 | 确定每个子集的位移 | 纹理不足时峰值不尖锐 |
| 两者叠加 | 纳米量级测量精度 | 不弥补振动与对焦问题 |

亚像素插值是把灰度信息读得更细，不是凭空增加信息。散斑灰度质量差时，插值给出的是被噪声污染的细分值。

<a id="chinese-section-8"></a>

## 第五步 应变场计算：对位移场微分

应变场计算是对位移场做微分运算，把位移梯度转成应变。微分天然放大噪声：位移场里的小抖动，在应变云图上会变成明显的条纹或斑块。

| 现象 | 成因 | 应对方向 |
|---|---|---|
| 应变云图出现条纹 | 位移场存在系统性抖动 | 从采集端的振动与照明入手 |
| 局部出现异常高值 | 散斑局部质量差或失焦 | 回到第一步与第二步检查 |
| 边缘数据不可用 | 子集在边界处信息不足 | 框选区域时留出余量 |
| 应变精度达不到 20 με | 散斑质量与振动水平不达标 | 改善制斑与隔振条件 |

应变是这条链的终点，也是最诚实的一环：前面任何一步留下的问题，都会在应变云图上以放大后的形态出现。

<a id="chinese-section-9"></a>

## 光学放大与亚像素插值插在哪

显微 DIC 在常规五步之外多出两层。光学放大作用在采集之前，决定一张图像里单位物理尺寸对应多少像素；亚像素插值作用在位移场计算之中，决定像素级读数能被细化到多细。

| 层级 | 作用位置 | 换来的能力 | 代价 |
|---|---|---|---|
| 光学放大 | 图像采集之前 | 1–10 mm 视野下的亚微米级分辨 | 视野变窄、景深变浅、进光变少 |
| 亚像素插值 | 位移场计算之中 | 亚像素级位移读数 | 依赖散斑灰度质量 |
| 两者叠加 | 贯穿全链 | 纳米量级测量精度 | 不弥补振动与对焦问题 |

放大倍率不是越高越好。倍率上去之后，任何一点振动在图像上都被放大成像素位移，所以倍率的选择本质上是视野、景深与信噪比三者的折中。

<a id="chinese-section-10"></a>

## 五步链上最常见的失效点

把五步连起来看，失效点其实不多，但每一种都会让整条链的输出失去意义。

| 失效点 | 出现在哪一步 | 表现 |
|---|---|---|
| 散斑尺寸失配 | 散斑制备 | 子集内纹理不足或一片灰 |
| 失焦 | 图像采集 | 相关峰变宽，位移读数漂移 |
| 振动 | 图像采集 | 出现与加载无关的虚假位移 |
| 参考帧选得不好 | 子集匹配 | 全场结果整体带偏 |
| 噪声放大 | 应变场计算 | 云图出现条纹与斑块 |

这五种里只有最后一种发生在算法端，其余四种都在样品与工位一侧。五步解算的可靠性，大部分在开机之前就定了。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定下测量尺度与视野

先确认样品尺度、目标精度与加载方式，据此确定约 10 倍放大一类的倍率与 1–10 mm 的视野。

### 2. 制备散斑并做尺寸检查

用喷涂、蚀刻或自然纹理做出散斑，在体式显微镜下确认尺寸与对比度落在可用区间。

### 3. 架设工位并标定

装好显微镜、双相机与光源，用标定板和标定装置求解内外参数与畸变。

### 4. 按加载程序采集图像序列

在不同加载状态下连续拍摄，每次切换后确认对焦清晰、照明稳定、振动已消。

### 5. 解算并复核应变场

依次做子集匹配、位移场计算与应变场计算，检查云图有无条纹与异常高值。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

五步解算在显微尺度下要成立，靠的不只是算法，还包括把显微镜、双相机、光源、标定装置与制斑套装收在一起的工位。显微 DIC 测量系统的定位正是把这五步需要的前端条件一次配齐。成立条件有三条：样品尺度落在 1–10 mm 视野内；表面能做出适配显微镜分辨率的散斑；试验台面有防震平台或气浮隔振台支撑。

它的边界同样写在这五步上：散斑做不出来，第一步就不成立；景深太浅而离面位移大，第二步会失焦；振动没控制住，第四步的位移场里会混进虚假位移。当测量只要求宏观应变或一条载荷-位移曲线时，这套显微解算链路属于不必要，常规 DIC 或引伸计已经够用。

<a id="chinese-section-13"></a>

## 常见问答

### 显微尺度下散斑尺寸怎么定？

以显微镜分辨率为准：散斑要足够大，才不会被光学系统抹平；要足够小，子集内才有足够的纹理起伏。做法是在体式显微镜下直接观察，把尺寸调到像素可分辨、对比明显的区间。

### 亚像素插值能不能弥补散斑质量差？

不能。亚像素插值是把已有灰度信息读得更细，它不增加信息量。散斑质量差或图像失焦时，插值只会把噪声一起细化，读数看着更精确，实际偏差更大。

### 显微 DIC 与应变片相比差别在哪？

DIC 给出全场数据而非单点读数，不破坏样品表面，可适应复杂变形模式。代价是设备成本与操作复杂度更高，且对环境振动更敏感。先想清楚你要的是全场云图还是几个点的数值。

<a id="chinese-section-14"></a>

## 结语

五步解算在显微尺度下没有秘密：散斑、采集、子集匹配、位移场、应变场，一步不少。真正变化的是每一环的容错空间变窄了，加上光学放大与亚像素插值这两层之后，精度上去了，条件也上去了。把这五步的前提逐条对一遍，比事后反复调参数更省时间。
<a id="chinese-section-15"></a>

## 参考资料

[DIC显微应变测量系统原理与应用全解析](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# The five solving steps at micro scale: speckle, capture, subset matching, displacement and strain

## Contents

- [Executive answer](#english-section-1)
- [Which step gets harder at micro scale](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Step 1 Speckle preparation](#english-section-4)
- [Step 2 Image capture](#english-section-5)
- [Step 3 Subset matching](#english-section-6)
- [Step 4 Displacement field](#english-section-7)
- [Step 5 Strain field](#english-section-8)
- [Where magnification and sub-pixel interpolation sit](#english-section-9)
- [Common failure points along the chain](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Micro-DIC still solves in five steps: speckle preparation, image capture, subset matching, displacement field and strain field, in the same order as conventional DIC. What changes is magnitude. Speckle size must match the microscope resolution. Capture is limited by shallow depth of field. Subsets cover a much smaller physical area, so readings rely on sub-pixel interpolation. Strain comes from differentiating displacement, which amplifies noise. Micro-DIC adds optical magnification and sub-pixel interpolation on top, bringing accuracy to the nanometre range. Break one link and the rest only carry the error forward.

<a id="english-section-2"></a>

## Which step gets harder at micro scale

No step is replaced, but the margin for error narrows in every one. A mediocre speckle still produces a map in conventional DIC; at micro scale the same mistake leaves correlation with nothing to match.

| Step | Normal at macro scale | Compressed at micro scale |
|---|---|---|
| Speckle preparation | Spray paint suffices | Size must match resolution |
| Image capture | Depth of field is ample | Shallow, out-of-plane motion defocuses |
| Subset matching | Subset covers a large area | Subset covers a much smaller area |
| Displacement field | Pixel-level readings suffice | Relies on sub-pixel interpolation |
| Strain field | Noise stays contained | Differentiation amplifies noise |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Key step | Configuration |
|---|---|---|
| Trackable surface texture | Speckle preparation | Speckle kit: spray, etch or natural texture |
| Image sequence before and after | Image capture | Two cameras plus stable light |
| Stable pixel correspondence | Subset matching | Micro-DIC analysis software |
| Sub-pixel displacement readings | Displacement field | Magnification plus sub-pixel interpolation |
| Full-field strain distribution | Strain field | Differentiate the displacement field |
| 1-10 mm field, 20 microstrain | Whole chain | Microscope at about 10x |

<a id="english-section-4"></a>

## Step 1 Speckle preparation

Speckle preparation is the step that touches the specimen: spraying, etching, or using the natural texture of the surface. There is one criterion — speckle size must match the microscope resolution.

| Method | When it fits | What to watch at micro scale |
|---|---|---|
| Spraying | Flat surface that tolerates a coating | Grains too fine get blurred out |
| Etching | Finer, more stable pattern needed | Pattern size must stay resolvable |
| Natural texture | Surface already has grey variation | Texture must be random, not directional |

Too large and subsets lack texture, so the correlation peak is not sharp; too small and the optics flatten it into grey. Transparent samples need surface treatment or a reflection-mode light source.

<a id="english-section-5"></a>

## Step 2 Image capture

Image capture means shooting continuously across loading states so reference and deformed images come in pairs. At micro scale the constraint is depth of field: in a field of only 1-10 mm, out-of-plane motion is enough to defocus the frame.

| Capture element | Requirement | Micro-scale consideration |
|---|---|---|
| Loading state | Continuous capture across states | Refocus after each change |
| Image quality | Stable greyscale, enough contrast | Avoid lighting drift as false motion |
| Sampling rhythm | Synchronised with loading | Thermal tests wait for equilibrium |
| Ambient vibration | As low as possible | Isolation table or pneumatic platform |

<a id="english-section-6"></a>

## Step 3 Subset matching

Subset matching takes a subset from the reference image and locates its best match in the deformed image. At micro scale a subset spans far less physical area, so it carries less texture information.

| Matching element | Meaning | Sensitive at micro scale |
|---|---|---|
| Subset size | Pixel block used for matching | Too large smooths local strain, too small lacks texture |
| Reference image | The baseline frame | Must be sharp and vibration-free |
| Search range | Candidate region in deformed image | Beyond it, matching lands wrong |
| Correlation criterion | Judge of match quality | Loses discrimination when texture is thin |

<a id="english-section-7"></a>

## Step 4 Displacement field

The displacement field comes from maximising the correlation coefficient for each subset. The accuracy ceiling is set by pixel size, and micro-DIC pushes it down with magnification and sub-pixel interpolation.

| Element | Function | Boundary |
|---|---|---|
| Optical magnification | More pixels per physical size | Trades against field and depth |
| Sub-pixel interpolation | Finer displacement readings | Depends on greyscale quality |
| Correlation maximum | Displacement of each subset | Peak not sharp when texture is thin |
| Combined | Nanometre-level accuracy | Does not fix vibration or focus |

<a id="english-section-8"></a>

## Step 5 Strain field

Strain is computed by differentiating the displacement field. Differentiation amplifies noise: small jitter in displacement becomes visible banding on the strain map.

| Symptom | Cause | Direction to fix |
|---|---|---|
| Banding on the map | Systematic jitter in displacement | Go back to vibration and lighting |
| Local spikes | Poor local speckle or defocus | Recheck steps one and two |
| Edges unusable | Subsets lack information at borders | Leave margin when selecting the region |
| Accuracy short of 20 microstrain | Speckle and vibration not adequate | Improve patterning and isolation |

<a id="english-section-9"></a>

## Where magnification and sub-pixel interpolation sit

Micro-DIC adds two layers beyond the five steps. Optical magnification acts before capture and decides how many pixels one physical length occupies. Sub-pixel interpolation acts inside displacement computation.

| Layer | Where it acts | What it buys | What it costs |
|---|---|---|---|
| Optical magnification | Before capture | Sub-micrometre resolution in a 1-10 mm field | Narrower field, shallower depth, less light |
| Sub-pixel interpolation | Inside displacement | Sub-pixel displacement readings | Depends on greyscale quality |
| Combined | Across the chain | Nanometre-level accuracy | Does not fix vibration or focus |

<a id="english-section-10"></a>

## Common failure points along the chain

Read end to end, there are only a handful of failure points, and each one removes the meaning of the chain.

| Failure point | Step | How it shows up |
|---|---|---|
| Speckle size mismatch | Preparation | Subsets lack texture or turn grey |
| Defocus | Capture | Broad correlation peak, drifting readings |
| Vibration | Capture | False displacement unrelated to loading |
| Poor reference frame | Subset matching | Whole field biased |
| Noise amplification | Strain field | Banding and blotches on the map |

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Settle scale and field

Confirm specimen scale, target accuracy and loading mode, then fix magnification around 10x and a field inside 1-10 mm.

### 2. Prepare and size-check the speckle

Use spraying, etching or natural texture, and confirm size and contrast under the stereo microscope.

### 3. Set up the station and calibrate

Mount microscope, two cameras and light source, then solve intrinsics, extrinsics and distortion with the target and device.

### 4. Capture across the loading programme

Shoot continuously across loading states, confirming focus, lighting and vibration after each change.

### 5. Solve and review the strain field

Run subset matching, displacement and strain in order, then check the map for banding and spikes.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For the five steps to hold at micro scale, algorithm alone is not enough; the front end has to bring microscope, two cameras, light source, calibration device and speckle kit together. A micro-DIC measurement system does exactly that. Three conditions apply: the specimen fits within the 1-10 mm field, the surface can carry a speckle matched to the microscope resolution, and the bench rests on an isolation table or pneumatic platform.

The boundary is written into the same five steps. Without a usable speckle, step one fails. With shallow depth and large out-of-plane motion, step two defocuses. With vibration uncontrolled, step four mixes in false displacement. Software repairs none of these. When only macro strain or one load-displacement curve is required, this chain is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### How is speckle size chosen at micro scale?

Use the microscope resolution as the reference. The speckle must be large enough not to be blurred flat, yet small enough that a subset still holds texture. Tune until grains are resolvable with clear contrast.

### Can sub-pixel interpolation compensate for poor speckle?

No. It reads existing greyscale information more finely and adds no information. With poor speckle or defocus it only refines the noise.

### How does micro-DIC compare with strain gauges?

DIC gives full-field data rather than single points, leaves the surface intact and handles complex deformation modes. It costs more and is more sensitive to vibration.

<a id="english-section-14"></a>

## Conclusion

There is no secret in the five steps at micro scale: speckle, capture, subset matching, displacement, strain. What changes is that every link tolerates less error, and the two added layers raise both accuracy and the conditions it needs.

<a id="english-section-15"></a>

## References

[Micro-DIC strain measurement systems: principle and applications](https://www.xtop3d.com/faqdetail/xwclyuyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
