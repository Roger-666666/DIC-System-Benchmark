# 散斑从哪里来：自然纹理、人工喷涂与标志点的取舍

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [三种特征来源](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [自然纹理：标识、铆钉、纤维](#chinese-section-4)
- [人工喷涂散乱斑点](#chinese-section-5)
- [标志点作全局控制点](#chinese-section-6)
- [三种来源对照表](#chinese-section-7)
- [特征质量的关注点](#chinese-section-8)
- [常见错误与场景匹配](#chinese-section-9)
- [来源选择表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

散斑不是额外配件，而是相关计算得以成立的那一层输入。数字图像相关法追踪物体表面随机散斑图案在变形前后的图像变化，求解全场位移与应变场；软件辨识追踪的是密集特征点。被测工件可以附加人为特征，也可以直接以结构材料自身纹理为识别特征，特征识别由此给出自然纹理、人工喷涂散乱斑点与标志点三类来源。三者职责不同：前两类供密集点追踪，标志点作全局控制点自动拼合多视场数据。取舍的关键不是哪一类更占优势，而是眼前这个工件、这套视场需要哪一种输入。

<a id="chinese-section-2"></a>

## 三种特征来源

特征识别处在实现过程的最前面，回答的是「软件要认什么」：以结构材料自身纹理为识别特征，还是在工件上附加人为特征，再用标志点把多个视场统一起来。成像环节用单个或多个相机拍摄变形的二维序列图像，三类来源最后都落到同一件事上——让密集特征点可辨识、可追踪，后面的左右图像空间匹配与序列图像时间域子集追踪才有对象。前两类进入密集特征点的辨识追踪，标志点进入多视场数据的自动拼合；两条路径在软件相关计算里汇合，入口却完全不同。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 表面可辨识 | 自然纹理作识别特征 | 标识、铆钉、纤维等 |
| 表面缺少随机变化 | 人工喷涂散乱斑点 | 在工件上附加人为特征 |
| 特征可追踪 | 密集特征点辨识追踪 | 左右图像空间匹配、时间域子集追踪 |
| 变形过程记录 | 单个或多个、低速或高速相机 | 实时拍摄二维序列图像 |
| 多视场统一 | 标志点作全局控制点 | 自动拼合多视场数据 |
| 各时刻场量 | 三维重建与解算 | 三维坐标网格、位移场、应变场 |
| 结果可交付 | 后处理与结果输出 | 云图、数据表格、动画 |

XTDIC 的配置围绕「让斑点可辨识、让位置可解算」展开，特征来源只决定前一项怎么满足。

<a id="chinese-section-4"></a>

## 自然纹理：标识、铆钉、纤维

自然纹理包括标识、铆钉、纤维等，属于结构材料自身纹理。它的特点是无需在工件上额外制备：相机记录的表面本来就有可辨识的差别，特征识别直接把这些当作识别特征，再交给左右图像空间匹配与序列图像时间域子集追踪。适合保留原表面状态的场合；反过来，若表面本身缺少足够的随机变化，可追踪的密集特征点就稀，软件相关计算也就少了匹配对象。

| 自然纹理项 | 归属 | 用途 |
|---|---|---|
| 标识 | 材料自身纹理 | 作为可辨识的识别特征 |
| 铆钉 | 材料自身纹理 | 作为可辨识的识别特征 |
| 纤维 | 材料自身纹理 | 作为可辨识的识别特征 |

<a id="chinese-section-5"></a>

## 人工喷涂散乱斑点

人工喷涂是在被测工件上附加人为特征：把散乱斑点铺到表面，主动构造随机散斑图案。它对应「被测工件附加人为特征」这一支，目的同样是给软件提供密集特征点，让图像之间的相关计算有对应位置可找。喷涂属于制备动作，做完之后仍要走同样的成像、三维重建与解算、软件相关计算；它不会替代畸变校正、左右图像空间匹配与三维点云重建这些环节。

| 环节 | 动作 | 后续依赖 |
|---|---|---|
| 制备 | 在工件上喷涂散乱斑点 | 表面形成可辨识的随机变化 |
| 成像 | 拍摄变形的二维序列图像 | 斑点在各帧清晰可见 |
| 相关计算 | 辨识追踪密集特征点 | 立体匹配、时间域子集追踪 |

<a id="chinese-section-6"></a>

## 标志点作全局控制点

标志点的职责与散斑图案不同。解算每个时刻的三维坐标网格、位移场与应变场之后，以标志点为全局控制点自动拼合多视场数据；它是视场之间的共同参照，不是被密集追踪的那一层特征。单个视场装不下被测物时，多个视场的数据需要放到同一坐标系，标志点提供这个基准；只有一个视场时，拼合没有输入，标志点也就派不上用场。

| 用途 | 输入 | 输出 |
|---|---|---|
| 全局控制 | 标志点 | 多视场共用的参照 |
| 数据拼合 | 各视场的三维坐标网格、位移场、应变场 | 自动拼合多视场数据 |
| 结果统一 | 分散的视场数据 | 同一坐标系下的场量 |

<a id="chinese-section-7"></a>

## 三种来源对照表

把三类来源放在一起看，差别集中在「给谁用」上。前两类直接进入密集特征点的辨识追踪，标志点进入多视场数据的拼合；两条路径在软件相关计算里汇合，但入口完全不同。

| 来源 | 提供的东西 | 作用环节 | 什么时候不必用 |
|---|---|---|---|
| 自然纹理 | 材料自身纹理 | 特征识别、密集点追踪 | 表面缺少可辨识变化时 |
| 人工喷涂散乱斑点 | 附加人为特征 | 特征识别、密集点追踪 | 自身纹理已经可辨识时 |
| 标志点 | 全局控制点 | 自动拼合多视场数据 | 只有一个视场时 |

<a id="chinese-section-8"></a>

## 特征质量的关注点

三类来源都要落到「可辨识、可追踪」上，关注点集中在随机性、对比度与不脱落。随机性决定图案有没有足够的随机变化供相关计算区分位置；对比度决定图像里斑点与背景能不能被分开；不脱落要求人为特征在加载过程中始终附着在表面，否则序列图像时间域子集追踪会在中途丢失对象。这些关注点不改变方法本身，只决定特征识别这一段的输入质量。

| 关注点 | 影响什么 | 失守时的表现 |
|---|---|---|
| 随机性 | 图案能否区分不同位置 | 密集特征点难以辨识 |
| 对比度 | 斑点与背景能否分开 | 左右图像空间匹配缺少依据 |
| 不脱落 | 特征在加载中是否持续可见 | 时间域子集追踪中途丢对象 |

<a id="chinese-section-9"></a>

## 常见错误与场景匹配

常见错误大多来自把职责混在一起：把标志点当成散斑图案，结果密集特征点不足；只做表面处理却忽略多视场拼合，各视场云图接不上；或以为换一种相机形态就能补上特征缺失。场景匹配可以顺着两条线看：表面状态决定取自然纹理还是人工喷涂，视场数量决定要不要布标志点。两条线互不替代，表面处理解决「有没有得认」，标志点解决「算出来的场量能不能放到一处」。

| 错误 | 混淆了什么 | 回到哪一步 |
|---|---|---|
| 只贴标志点 | 把全局控制点当成密集特征点 | 补自然纹理或人工喷涂 |
| 多视场不做拼合 | 忽略标志点的全局控制作用 | 布置标志点并重算 |
| 靠换相机补特征 | 混淆成像与特征识别 | 回到表面处理 |

<a id="chinese-section-10"></a>

## 来源选择表

把选择条件写成表，取舍就比较直白：先看表面，再看视场，两者各自给出答案。

| 条件 | 取哪种来源 | 原因 |
|---|---|---|
| 材料自身纹理可辨识 | 自然纹理 | 直接以自身纹理为识别特征 |
| 表面缺少随机变化 | 人工喷涂散乱斑点 | 附加人为特征构造散斑图案 |
| 多个视场的数据要统一 | 标志点 | 作全局控制点自动拼合 |
| 单个视场 | 不需要标志点 | 拼合没有输入 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 看表面状态

检查被测工件表面是否存在可辨识的随机变化，识别标识、铆钉、纤维等自然纹理，判断能否直接作为识别特征。

### 定人为特征

自身纹理不够时，在工件上人工喷涂散乱斑点，构造随机散斑图案，并确认斑点与背景可分开、加载中不脱落。

### 布标志点

按视场数量决定是否布置标志点：需要自动拼合多视场数据时，把它作为全局控制点安放到各视场共用的位置。

### 采集与特征核查

用单个或多个相机实时拍摄变形的二维序列图像，逐帧确认特征清晰可见，密集特征点没有被遮挡或丢失。

### 匹配与拼合

做左右图像空间匹配与三维点云重建，解算各时刻场量；多视场时以标志点自动拼合，再进入时间域子集追踪与微分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在特征制备这件事上，XTDIC 三维全场应变测量系统扮演的是接收端：自然纹理或人工喷涂散乱斑点经成像变成二维序列图像，标志点给出的全局控制关系用于自动拼合，随后统一进入畸变校正、左右图像空间匹配、三维点云重建与序列图像时间域子集追踪。

成立条件：表面存在可辨识的随机散斑图案或可附加人为特征，成像能连续记录变形的二维序列图像，多视场时有标志点作全局控制。边界：软件相关计算依赖的是图像上可辨识的密集特征点，设备替代不了表面制备，也不会把缺失的随机变化补出来；特征在加载中脱落、视场被遮挡，异常要回到特征识别这一段查。反向判断也清楚：材料自身纹理已经可辨识、又是单个视场时，额外喷涂、再布标志点属于多余动作，制备与拼合环节都换不来新的信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 标志点能不能代替散斑图案？

不能，职责不同。散斑图案（自然纹理或人工喷涂散乱斑点）提供被辨识追踪的密集特征点；标志点用作全局控制点，作用是把多视场数据自动拼合到同一坐标系。只有标志点而表面没有随机变化，软件相关计算仍缺少匹配对象。

### 自身纹理够用还要喷涂吗？

看表面状态。被测工件可以附加人为特征，也可以直接以结构材料自身纹理为识别特征；标识、铆钉、纤维等已经能支撑密集特征点辨识追踪时，喷涂只是多一道制备动作，并不改变后续成像与解算链条。

### 什么时候必须布标志点？

看视场数量。单个视场装得下被测物，拼合没有输入；需要把多个视场的三维坐标网格、位移场与应变场统一起来时，才以标志点为全局控制点自动拼合多视场数据。

<a id="chinese-section-14"></a>

## 结语

散斑从哪里来，决定了软件相关计算能认到什么。自然纹理取材料既有差别，人工喷涂主动附加随机散乱斑点，标志点把多视场统一到一处；三者分别是密集特征点的两个来源和拼合的一类控制点。把职责分清楚，出现匹配不上、云图接不上缝的情况时，就能直接回到特征识别这一段找原因。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Where the speckle pattern comes from: natural texture, spraying and targets

## Contents

- [Executive answer](#english-section-1)
- [Three feature sources](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Natural texture: marks, rivets and fibres](#english-section-4)
- [Artificially sprayed scattered dots](#english-section-5)
- [Targets as global control points](#english-section-6)
- [Comparison of the three sources](#english-section-7)
- [Points to watch in feature quality](#english-section-8)
- [Common mistakes and scenario matching](#english-section-9)
- [Source selection table](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The speckle pattern is not an accessory but the input on which correlation depends. DIC tracks the image change of a random speckle pattern and solves full-field displacement and strain by tracking dense feature points.

<a id="english-section-2"></a>

## Three feature sources

Feature identification comes first and answers what the software has to recognise: the texture of the structural material, artificial features added to the workpiece, and targets for unifying views. The first two feed dense point tracking; targets feed stitching.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Identifiable surface | Natural texture as feature | Marks, rivets, fibres |
| Surface lacking random variation | Artificially sprayed scattered dots | Add artificial features to the workpiece |
| Trackable features | Dense feature point identification and tracking | Left-right spatial matching, temporal subset tracking |
| Recording the process | One or more cameras, low or high speed | Capture a 2D sequence in real time |
| Unified multiple views | Targets as global control points | Automatic stitching of multi-view data |
| Field quantities at each instant | 3D reconstruction and solving | 3D coordinate grid, displacement field, strain field |
| Deliverable results | Post-processing and output | Contour maps, data tables, animations |

The feature source decides only how the first line is satisfied.

<a id="english-section-4"></a>

## Natural texture: marks, rivets and fibres

Natural texture includes marks, rivets and fibres, and belongs to the material's own texture. It needs no preparation: the surface recorded by the camera already carries identifiable differences, which feature identification takes as the feature and passes to stereo matching and temporal subset tracking.

| Natural texture item | Belongs to | Use |
|---|---|---|
| Marks | Material's own texture | Identifiable feature |
| Rivets | Material's own texture | Identifiable feature |
| Fibres | Material's own texture | Identifiable feature |

<a id="english-section-5"></a>

## Artificially sprayed scattered dots

Artificial spraying adds features by laying scattered dots on the surface, actively building a random speckle pattern. Its purpose is still to supply dense feature points for correlation. Spraying is a preparation action; imaging, reconstruction, solving and correlation still follow.

| Link | Action | Downstream dependency |
|---|---|---|
| Preparation | Spray scattered dots onto the workpiece | Identifiable random variation on the surface |
| Imaging | Capture the 2D image sequence of deformation | Dots visible in each frame |
| Correlation | Identify and track dense feature points | Stereo matching, temporal subset tracking |

<a id="english-section-6"></a>

## Targets as global control points

Targets have a different duty. After solving the 3D coordinate grid, displacement field and strain field at each instant, targets act as global control points for automatic stitching of multi-view data. They are a shared reference between views rather than the tracked feature layer.

| Use | Input | Output |
|---|---|---|
| Global control | Targets | Shared reference for several views |
| Data stitching | 3D coordinate grid, displacement field, strain field per view | Automatic stitching of multi-view data |
| Result unification | Dispersed view data | Field quantities in one coordinate frame |

<a id="english-section-7"></a>

## Comparison of the three sources

The difference lies in who consumes them: the first two feed dense point tracking, while targets feed multi-view stitching.

| Source | What it supplies | Link it acts on | When unnecessary |
|---|---|---|---|
| Natural texture | Material's own texture | Feature identification, dense point tracking | When the surface lacks identifiable variation |
| Sprayed scattered dots | Added artificial features | Feature identification, dense point tracking | When the texture is already identifiable |
| Targets | Global control points | Automatic stitching of multi-view data | With a single view |

<a id="english-section-8"></a>

## Points to watch in feature quality

All three sources have to stay identifiable and trackable, so attention falls on randomness, contrast and adhesion. Randomness distinguishes positions; contrast separates dots from the background; adhesion keeps added features on the surface during loading, otherwise temporal subset tracking loses its object.

| Point | What it affects | Symptom when weak |
|---|---|---|
| Randomness | Whether the pattern distinguishes positions | Dense feature points are hard to identify |
| Contrast | Whether dots separate from the background | Left-right spatial matching lacks a basis |
| Adhesion | Whether features stay visible during loading | Temporal subset tracking loses its object |

<a id="english-section-9"></a>

## Common mistakes and scenario matching

Mistakes usually mix up duties: treating targets as the speckle pattern leaves too few dense feature points, or skipping stitching leaves seams between views. Scenario matching follows two lines: surface state selects natural texture or spraying, and view count decides on targets.

| Mistake | What is confused | Step to return to |
|---|---|---|
| Placing only targets | Global control points taken as dense feature points | Add natural texture or spraying |
| Skipping stitching across views | Ignoring the global control role of targets | Place targets and recompute |
| Changing cameras to fix features | Confusing imaging with feature identification | Return to surface treatment |

<a id="english-section-10"></a>

## Source selection table

Look at the surface first and the views second; each line gives its own answer.

| Condition | Source to take | Reason |
|---|---|---|
| Material's own texture identifiable | Natural texture | Use the texture directly as the feature |
| Surface lacks random variation | Sprayed scattered dots | Add artificial features to build a pattern |
| Several views need unifying | Targets | Act as global control points for stitching |
| Single view | No targets needed | Stitching has no input |

<a id="english-section-11"></a>

## Test implementation workflow

### Inspect the surface state

Check for identifiable random variation on the workpiece, recognise marks, rivets and fibres, and judge whether the texture can serve directly as the identification feature.

### Decide on artificial features

When the texture is insufficient, spray scattered dots to build a random speckle pattern, and check that dots separate from the background and stay attached during loading.

### Place targets

Decide from the view count: when multi-view data has to be stitched, place targets as global control points at positions shared by the views.

### Capture and check features

Use one or more cameras to capture the 2D sequence in real time, and confirm frame by frame that features stay visible and dense points are not lost.

### Match and stitch

Perform left-right spatial matching and 3D point-cloud reconstruction, solve the fields, stitch views with targets when needed, then track subsets in time and differentiate.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On the preparation side, XTDIC is the receiving end: natural texture or sprayed dots become a 2D image sequence through imaging, targets supply global control for stitching, and everything enters distortion correction, spatial matching, reconstruction and temporal subset tracking.

Preconditions: an identifiable speckle pattern or added features, continuous imaging of the 2D sequence, and targets as global control for several views. Boundary: correlation depends on identifiable dense feature points; the equipment neither replaces surface preparation nor invents missing variation. Features lost during loading are traced back to feature identification. Judging the other way: with an identifiable texture and a single view, extra spraying and extra targets are unnecessary work.

<a id="english-section-13"></a>

## Frequently asked questions

### Can targets replace the speckle pattern?

No, the duties differ. The speckle pattern, natural texture or sprayed scattered dots, supplies dense feature points; targets act as global control points for stitching multi-view data into one frame. Without random variation, correlation still lacks matchable objects.

### Is spraying needed when the texture is usable?

It depends on the surface state. Artificial features may be added, or the material's own texture may be the feature. When marks, rivets and fibres already support dense point tracking, spraying only adds a preparation step and does not change the later chain.

### When are targets required?

Look at the view count. A single view has no stitching input; when the 3D coordinate grid, displacement field and strain field of several views must be unified, targets act as global control points for automatic stitching.

<a id="english-section-14"></a>

## Conclusion

Where the speckle comes from decides what correlation can recognise. Natural texture takes existing differences, spraying adds random scattered dots, and targets unify views. Separating those duties points straight back to feature identification when matching fails or maps show seams.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
