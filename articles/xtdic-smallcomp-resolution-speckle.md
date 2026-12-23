# 微小特征与散斑：500 万像素、亚像素算法、喷涂与光刻

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 小尺寸复杂件做压缩，最后都落到两件事上：能不能看清焊点、微型梁、细小筋条，能不能给表面做出可用的散斑。这篇讲分辨率、亚像素算法、散斑工艺和照明怎么配齐。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [微小特征的测量门槛](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [高空间分辨率与相机像素](#chinese-section-4)
- [亚像素算法能补多少](#chinese-section-5)
- [小尺寸表面散斑难在哪](#chinese-section-6)
- [喷涂与光刻怎么选](#chinese-section-7)
- [同轴照明与不均匀照明](#chinese-section-8)
- [远心对离焦不敏感怎么用](#chinese-section-9)
- [边界与常见误区](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

小尺寸复杂件的压缩测量，最后都落到能不能看清微小特征、能不能给表面做出可用散斑这两件事上。特征尺度小，位移和应变又小，像素不够时相邻焊点、微型梁、细小筋条糊成一片，再好的相关算法也找不到可追踪的纹理；表面又小又复杂，散斑难施加，照明难均匀。可行的路线是把分辨率、算法、散斑、照明四件事一起配齐：远心镜头配高分辨率相机，500 万像素以上，让每个像素代表的实际长度足够小；亚像素算法把位移解算推进到像素以下；散斑按表面条件选喷涂或光刻；照明用同轴照明压低阴影与反光。四件事缺一件，输入图像就缺一块，后面补不回来。

<a id="chinese-section-2"></a>

## 微小特征的测量门槛

微小特征的测量门槛有两道。第一道是看得见：两个相邻特征的间距如果只占几个像素，边缘的过渡像素会把它们连在一起，图像上分不开，位移场自然也分不开。第二道是量得准：位移量级小，量化到一个像素就太粗，需要亚像素把峰值位置定得更细。表面条件又在抬高门槛：小尺寸复杂件能给的散斑纹理有限，测试空间小，照明稍有不均对比度就掉，焊接、台阶、孔洞附近还容易出高光。门槛不是一道，是分辨率、算法、纹理、照明叠起来的一摞。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 门槛 |
|---|---|---|
| 分辨微小特征 | 高分辨率相机 | 单像素实际长度够小 |
| 位移算到像素以下 | 亚像素算法 | 局部梯度清晰 |
| 散斑可用 | 喷涂或光刻 | 高低区都有纹理 |
| 照明稳定 | 同轴照明 | 阴影反光受控 |

表里四行是按图像形成的顺序排的。相机决定采样密度，算法决定在采样基础上能读多细，散斑决定有没有可读的纹理，照明决定纹理能不能被稳定拍下来。配置时常见两种偏法：只追相机像素，结果散斑做得糊、梯度不足，亚像素算法无处发力；或者只在算法上使劲，图像本身像素不够、特征已经糊在一起，再精细的插值也画不出细节。

<a id="chinese-section-4"></a>

## 高空间分辨率与相机像素

| 相机配置 | 能分辨什么 | 限制 |
|---|---|---|
| 像素偏少 | 轮廓可见 | 相邻特征粘连 |
| 500 万像素以上 | 焊点、微型梁、筋条 | 仍受镜头倍率限制 |
| 只看像素不看倍率 | 数字好看 | 单像素实际长度仍粗 |

高空间分辨率是微小特征测量的第一道账。相机像素数决定一幅图能采多少点，镜头倍率决定这些点落在多大的实际面积上，两者一起决定每个像素代表多长。选型时常见的误区是只看相机像素数，不看镜头倍率：像素再高，视场覆盖得大，单像素对应的实际长度照样粗。反过来，倍率拉得很高、像素却不多，视场装不下试样，或者景深被压得很浅。合理的做法是先定试样上要看的最小特征，再倒推需要的像素密度和视场，最后挑相机与镜头。

<a id="chinese-section-5"></a>

## 亚像素算法能补多少

亚像素算法解决的是采样之后的那一段精度。一个像素对应的实际长度有限，但相关峰的位置并不只落在整像素上；对相关函数在峰值附近做插值或拟合，位移解算可以细到像素的若干分之一。它成立有前提：散斑要有可用的局部灰度梯度，纹理不能糊、不能过曝、不能欠曝，否则峰值形状被噪声或平坦灰度抹平，亚像素只是把噪声算得更细。它也不能凭空恢复分辨率：两个特征已经粘成一个，亚像素不会把它们分开。把亚像素当成算法红利可以，把它当成分辨率的替代品不行。

<a id="chinese-section-6"></a>

## 小尺寸表面散斑难在哪

| 难点 | 表现 | 影响 |
|---|---|---|
| 面积小 | 可用区域有限 | 颗粒不好布置 |
| 高度起伏 | 高低区附着不同 | 纹理不均匀 |
| 压缩变形 | 表面拉伸 | 散斑易起皮 |
| 纹理重复 | 图案相似 | 相关易歧义 |

小尺寸试样最难的往往不是相机，而是散斑施加。试样表面小，可用面积有限，纹理要细、要随机、要有足够对比度；表面还可能有台阶、孔洞、凸起，高低区域附着条件不一样；压缩时表面要经历较大变形，散斑得跟得住、不能起皮脱落。手工乱喷容易颗粒过大、分布不均，细密结构处喷不进去，重复纹理又会让相关产生歧义。颗粒尺度要和最小特征匹配：太粗盖住了细节，太细又可能趋近均匀灰度、失去梯度。

<a id="chinese-section-7"></a>

## 喷涂与光刻怎么选

| 手段 | 特点 | 适用情形 |
|---|---|---|
| 喷涂 | 随机颗粒、操作直接 | 一般表面 |
| 光刻 | 精细、可重复 | 高分辨率需求 |
| 颗粒粗细 | 影响相关尺度 | 按最小特征定 |
| 附着 | 压缩变形下不掉 | 需预处理确认 |

喷涂和光刻不是谁替代谁。喷涂胜在方便，试样表面处理干净后就能做，颗粒粗细靠工艺控制；缺点是均匀性依赖手法，重复纹理不易做到。光刻胜在精细和一致，图案尺度小、边界清楚，适合微电子焊点这类微小对象；代价是流程长，对表面状态和试样大小有要求。实际试验里先判断最小特征需要多细的纹理，再判断表面能不能做光刻；都不确定时，先做小样验证附着与对比度，比整批试样返工省事。

<a id="chinese-section-8"></a>

## 同轴照明与不均匀照明

| 照明问题 | 后果 | 处理 |
|---|---|---|
| 高度起伏挡光 | 阴影压住纹理 | 同轴照明 |
| 镜面反光 | 局部过曝 | 控制入射角 |
| 照明不均 | 对比度起伏 | 看局部梯度 |
| 整体偏暗 | 信噪比下降 | 留曝光余量 |

照明在小尺寸复杂表面上比在大试样上更挑。表面高度起伏，光打上去有的地方亮、有的地方暗，台阶背面、孔洞底部、凸起侧面都容易形成阴影；金属或光滑区域还可能有镜面反光，局部过曝后灰度过饱，相关直接失效。同轴照明把光沿镜头光轴方向投到试样上，入射方向与观察方向接近，粗糙表面得到均匀照明，阴影和镜面反光被压下去，散斑的灰度分布更平稳。即便如此，DIC 对散斑图案灰度值的整体高低并不敏感，真正依赖的是局部灰度分布与相关性，所以照明略有起伏时，只要局部梯度还在、没有过曝和死黑，相关仍能工作。

<a id="chinese-section-9"></a>

## 远心对离焦不敏感怎么用

远心镜头对离焦不敏感，这一点在微小特征测量里很实用。试样表面有高度差，压缩中又有离面位移，普通镜头下边缘会随高度变化发虚；远心镜头在景深范围内，不同高度的区域都能保持清晰，散斑边缘不糊，局部梯度得以保留，亚像素算法才有稳定的峰形可读。要注意它是容忍度更高，不是没有边界：离开景深，清晰度照样掉；离焦时照度也会变化，图像略变暗，曝光有余量才不至于把暗处变成低对比。

<a id="chinese-section-10"></a>

## 边界与常见误区

| 误区 | 实际情况 | 做法 |
|---|---|---|
| 像素越高越好 | 受镜头倍率限制 | 先定最小特征 |
| 算法可救一切 | 模糊纹理无峰 | 管好输入质量 |
| 散斑越密越好 | 过密近似均匀 | 控制颗粒尺度 |
| 照明越亮越好 | 易过曝失梯度 | 留曝光余量 |

几个误区反复出现。一是把相机像素当单一指标，忽略了镜头倍率、视场与景深；二是把亚像素算法当成能救一切的工具，输入图像糊了、散了，峰值就不成立；三是散斑越密越好，颗粒细到接近像素尺寸会趋近均匀灰度，反而没有纹理；四是照明越亮越好，过曝之后梯度被削平。把这些误区按输入、采样、算法、照明四层归位，排查问题就不容易乱。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定最小特征与量级

量出焊点、微型梁、细筋条的最小尺度，确认位移与应变的量级。

### 2. 配相机与镜头

按最小特征定像素密度，选 500 万像素以上相机与远心镜头倍率、视场匹配。

### 3. 选散斑工艺

按表面状态和纹理尺度选喷涂或光刻，先做小样验证颗粒与附着。

### 4. 布同轴照明

沿光轴布置照明，检查全视场对比度，避开阴影与过曝。

### 5. 采集与解算复核

设定曝光与帧率，用亚像素算法解算，复核高低区梯度与峰形。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在这套微小特征测量里，XTDIC 提供的是从看清到算准的一条链：远心镜头配 500 万像素以上高分辨率相机，让焊点、微型梁、细小筋条的相邻特征落在足够像素上；亚像素算法在相关峰附近细化，把位移解算推进到像素以下；散斑按表面条件选喷涂或光刻，同轴照明压住阴影与反光，远心对离焦的容忍又给高度差留出余地。成立条件要讲清：局部灰度梯度要在，散斑不能糊、不能掉；试样高度差与行程要在景深内；照明不能过曝或留下大片阴影。边界也讲清：分辨率不够、特征已经粘连，再好的算法也分不开；重复、过密的纹理让相关失去单值对应；试样过大或离面位移明显，这套单相机远心配置既不必要也不够用。

<a id="chinese-section-13"></a>

## 常见问答

### 像素越高，微小特征就测得准吗？

不只看像素。像素密度还要由镜头倍率和视场决定，倍率不够，太多像素落在很大的实际面积上；像素够、纹理糊，也读不到细节。

### 亚像素算法能突破分辨率吗？

不能。它只在相关峰附近细化位置，前提是散斑有可用梯度和清晰峰形；特征已经粘连、图像过曝或发虚时，亚像素只是把噪声算细。

### 散斑喷涂和光刻怎么选？

看表面和纹理尺度。喷涂操作直接、适应性强；光刻更精细、可重复，适合微小结构和一致图案；不确定时先做小样验证附着与对比度。

<a id="chinese-section-14"></a>

## 结语

微小特征的测量，说到底是输入图像质量与算法细节的接力。相机与镜头把特征分开，散斑把表面变得可追踪，照明把纹理稳定地拍下来，亚像素算法再把峰位读细。任何一棒掉了，后面都补不回来。小尺寸复杂件做压缩，选型时不妨按这条链倒着问：最小特征有多大，需要多少像素，表面能做什么散斑，照明是否均匀，最后再决定算法与曝光。链条清楚，精度才有地方生长。

<a id="chinese-section-15"></a>

## 参考资料

[小尺寸复杂试样压缩的远心单相机 DIC 方案](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Tiny features and speckle: 5 million pixels, sub-pixel algorithms, spray and lithography

## Contents

- [Executive answer](#english-section-1)
- [The threshold for tiny features](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Spatial resolution and camera pixels](#english-section-4)
- [How far sub-pixel algorithms reach](#english-section-5)
- [Why speckle is hard on small surfaces](#english-section-6)
- [Spray or lithography](#english-section-7)
- [Coaxial illumination and uneven light](#english-section-8)
- [Using the telecentric tolerance of defocus](#english-section-9)
- [Boundaries and common myths](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Small complex parts in compression come down to two things: resolving tiny features such as solder joints, micro beams and fine ribs, and getting usable speckle onto the surface. Small features and small displacements mean too few pixels blur neighbours together, leaving correlation nothing to track. The workable route combines resolution, algorithm, speckle and lighting: a telecentric lens with a high-resolution camera above 5 million pixels shortens the real length per pixel; sub-pixel algorithms push solving below the pixel; spray or lithography supplies speckle; coaxial illumination cuts shadow and glare.

<a id="english-section-2"></a>

## The threshold for tiny features

Tiny features face two thresholds. Seeing them: if neighbouring features sit only a few pixels apart, transition pixels join them, and what the image does not separate the displacement field cannot separate. Measuring them: displacements are small, one pixel is coarse, and sub-pixel peak location is needed.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Setup | Threshold |
|---|---|---|
| Tiny features | High resolution | Short real length |
| Sub-pixel reading | Sub-pixel algorithm | Clear gradient |
| Speckle | Spray or lithography | Both levels textured |
| Lighting | Coaxial illumination | Shadow controlled |

The rows follow how the image forms: camera sets sampling density, algorithm sets reading fineness, speckle sets whether texture exists, lighting sets capture steadiness. Two biases recur: chasing pixel count while speckle is soft, so sub-pixel algorithms lack gradient; or pushing the algorithm while features have merged, where interpolation invents no detail.

<a id="english-section-4"></a>

## Spatial resolution and camera pixels

| Setup | Resolves | Limit |
|---|---|---|
| Few pixels | Outline | Neighbours merge |
| Above 5 million pixels | Joints, beams, ribs | Magnification |
| Pixels without magnification | Good numbers | Long real length |

Spatial resolution is the first account. Pixel count sets samples per image; magnification sets the real area they cover; together they set the real length of a pixel. Reading pixel count alone misleads: high count over a wide field still leaves a long real length. High magnification with few pixels may not fit the specimen or may thin depth of field. Set the smallest feature first, derive pixel density and field, then choose camera and lens.

<a id="english-section-5"></a>

## How far sub-pixel algorithms reach

Sub-pixel algorithms handle accuracy after sampling. A pixel covers a finite length, yet a correlation peak does not sit only on whole pixels; fitting near the peak locates displacement to a fraction of a pixel. The premise is usable local gradient: soft, overexposed or underexposed texture flattens the peak, and sub-pixel processing then refines noise. It cannot restore resolution either; merged features stay merged.

<a id="english-section-6"></a>

## Why speckle is hard on small surfaces

| Difficulty | Manifestation | Effect |
|---|---|---|
| Small area | Limited room | Poor grain layout |
| Height variation | Different adhesion | Uneven texture |
| Compression | Surface stretches | Peeling risk |
| Repeated texture | Similar patterns | Correlation ambiguity |

The hard part is often applying speckle, not the camera. The area is small and texture must be fine, random and contrasty; steps and bosses give different adhesion on high and low regions; compression stretches the surface, so speckle must follow without peeling. Hand spraying makes grains coarse or uneven, fine structures resist penetration, and repeated texture blurs matching.

<a id="english-section-7"></a>

## Spray or lithography

| Method | Character | Suitable case |
|---|---|---|
| Spray | Random, direct | General surfaces |
| Lithography | Fine, repeatable | High resolution |
| Grain size | Sets scale | Smallest feature |
| Adhesion | Holds in compression | Pre-test confirmation |

Neither replaces the other. Spray is convenient: clean the surface and apply, grain size set by process; evenness depends on hand skill and repeated texture is hard to achieve. Lithography is fine and consistent, suited to solder joints and similar tiny objects; it costs a longer flow and demands on surface and specimen size. Judge how fine texture must be, then whether the surface takes lithography.

<a id="english-section-8"></a>

## Coaxial illumination and uneven light

| Lighting issue | Result | Treatment |
|---|---|---|
| Height | Shadow masks texture | Coaxial illumination |
| Reflection | Local clipping | Incidence angle |
| Uneven light | Contrast varies | Local gradient |
| Dim overall | Lower signal | Exposure margin |

Lighting is choosier on small complex surfaces. Height variation makes some areas bright, others dark; step backs, hole bottoms and boss sides form shadow; smooth areas may clip and destroy correlation. Coaxial illumination sends light along the lens axis, close to the viewing direction, so rough surfaces light evenly and shadow and glare drop. DIC depends on local gray distribution and correlation, not overall level, so mild variation is tolerable while gradient survives.

<a id="english-section-9"></a>

## Using the telecentric tolerance of defocus

A telecentric lens tolerates defocus, which helps on tiny features. Height varies and compression adds out-of-plane motion; a conventional lens softens edges with height, while a telecentric lens keeps different heights sharp inside depth of field, so speckle edges stay clean and sub-pixel algorithms read stable peaks. This is tolerance, not an absent boundary: outside depth of field sharpness drops, and defocus lowers illumination slightly, so exposure needs margin.

<a id="english-section-10"></a>

## Boundaries and common myths

| Myth | Reality | Practice |
|---|---|---|
| More pixels, better | Magnification limits | Smallest feature first |
| Algorithms save all | Blurred texture, no peak | Guard input quality |
| Denser speckle, better | Too dense looks uniform | Control grain size |
| Brighter light, better | Clipping kills gradient | Exposure margin |

Several myths recur: pixel count as the only metric; sub-pixel algorithms as a rescue tool, though blurred input yields no peak; denser speckle as better, though grains near pixel size look uniform; brighter light as better, though clipping flattens gradient.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Find the smallest feature

Measure the smallest scale of joints, beams and fine ribs; confirm displacement and strain magnitude.

### 2. Match camera and lens

Set pixel density by smallest feature; choose a camera above 5 million pixels matching magnification and field.

### 3. Choose a speckle process

Choose spray or lithography by surface and texture scale; verify grain and adhesion on a small sample.

### 4. Set up coaxial illumination

Arrange illumination along the axis; check contrast across the field and avoid shadow and clipping.

### 5. Acquire and review solving

Set exposure and frame rate, solve with sub-pixel algorithms, review gradient and peak shape on both levels.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For tiny feature measurement, XTDIC provides a chain from seeing to solving: a telecentric lens with a high-resolution camera above 5 million pixels places neighbouring joints, beams and fine ribs on enough pixels; sub-pixel algorithms refine near the correlation peak and push displacement below the pixel; speckle comes from spray or lithography by surface condition; and coaxial illumination suppresses shadow and glare. Conditions: local gradient must exist, speckle must neither blur nor peel, travel must stay inside depth of field, and lighting must avoid clipping. Boundaries: merged features cannot be separated; repeated or over-dense texture breaks correlation; and for a large specimen or clear out-of-plane motion, this setup is unnecessary and insufficient.

<a id="english-section-13"></a>

## Frequently asked questions

### Do more pixels make tiny-feature measurement accurate?

Not by themselves. Pixel density also depends on magnification: without enough, many pixels cover a large real area, and soft texture reads no detail.

### Can sub-pixel algorithms break the resolution limit?

No. They refine peak location when speckle has usable gradient and a clear peak; with merged features, clipping or blur they refine noise.

### Spray or lithography for speckle?

Judge surface and texture scale. Spray is direct and adaptable; lithography is finer and repeatable. When unsure, verify adhesion and contrast on a small sample.

<a id="english-section-14"></a>

## Conclusion

Tiny feature measurement is a relay between input image quality and algorithm detail. Camera and lens separate features, speckle makes the surface trackable, lighting captures texture steadily, and sub-pixel algorithms read peak positions finely. For small parts in compression, ask along the chain in reverse: how small is the feature, how many pixels, what speckle, then set algorithm and exposure.

<a id="english-section-15"></a>

## References

[Telecentric single-camera DIC for small complex specimens in compression](https://www.xtop3d.com/faqdetail/jcxsyj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
