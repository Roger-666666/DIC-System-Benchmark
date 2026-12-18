# 标记点还是散斑：姿态角解算与全场变形各用什么、怎么搭配

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 姿态角要几个确定的点，全场变形要一整片连续的纹理。这篇把标记点与散斑场的机理、精度来源和分区搭配讲开，再看相机怎么从双目双相机扩到更多台并用控制箱级联。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两种手段记的不是同一种信息](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [标记点怎么支撑姿态角解算](#chinese-section-4)
- [散斑场怎么给出连续变形](#chinese-section-5)
- [精度从哪来](#chinese-section-6)
- [组合用法：一次试验两种输出](#chinese-section-7)
- [相机从两台到更多台](#chinese-section-8)
- [控制箱级联与同步](#chinese-section-9)
- [边界：选错或都用错的代价](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

风洞试验里两件事经常一起要：模型此刻是什么姿态，构件表面又变形成了什么样。标记点测量适合解算模型姿态角，散斑测量适合获取构件完整变形场，实际测试中这两种手段可以搭配使用。差别在机理：标记点是离散、位置确定的特征点，解出的是点与点之间的空间关系；散斑场靠表面灰度纹理的连续匹配，解出的是面上每个位置的位移。前者给角度，后者给变形。相机配置上，三维姿态角与变形测量的基础是双目双相机，大尺寸模型可扩展更多台相机，系统支持控制箱级联。两种手段不是替代关系，选哪一种，看要的是角度还是变形。

<a id="chinese-section-2"></a>

## 两种手段记的不是同一种信息

| 对比项 | 标记点测量 | 散斑场测量 |
|---|---|---|
| 追踪对象 | 离散、可辨认的点 | 表面灰度纹理的连续分布 |
| 空间关系 | 点与点之间的位置关系 | 区域内逐点的位移 |
| 主要输出 | 姿态角 | 连续位移与变形场 |
| 适合场景 | 解算模型姿态角 | 获取构件完整变形场 |
| 短板 | 只给点位，不给连续场 | 依赖纹理质量与表面状态 |

标记点与散斑场常被放在一起比较，其实它们记录的不是同一类信息。标记点给的是几个点的坐标，散斑场给的是面上每个点的位移。前者的丰富度铺不满全场，后者的离散性又不够稳地定出几个基准方向。看懂这一点，就不会拿散斑场硬解姿态，也不会指望几个标记点画出变形云图。先问要什么输出，再选手段，顺序反过来就容易绕弯。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 落到结果上 |
|---|---|---|
| 模型姿态角 | 表面标记点与特征点追踪 | 俯仰、偏航、滚转 |
| 全场变形 | 表面散斑场与连续匹配 | 构件位移与变形场 |
| 两种输出同拍 | 共用采集与触发 | 角度与变形同时间轴 |
| 基础三维测量 | 双目双相机 | 三维坐标重建 |
| 大尺寸全表面 | 更多台相机 | 覆盖更大范围 |
| 多机同步 | 控制箱级联 | 统一采集链路 |

配置不是二选一。想要姿态角，标记点是基础；想要变形场，表面要留出能形成散斑纹理的区域；两样都要，就得在布点时想清楚哪块贴点、哪块留纹理，而不是整面贴满。相机数量也同样按覆盖范围定，不是越多越好。

<a id="chinese-section-4"></a>

## 标记点怎么支撑姿态角解算

| 环节 | 做法 | 输出 |
|---|---|---|
| 布点 | 贴在能代表机体轴线与机体平面的位置 | 姿态特征点集 |
| 追踪 | 帧间识别同一标记点 | 点位三维坐标时序 |
| 映射 | 模型坐标系对到世界坐标系 | 姿态变换关系 |
| 解算 | 由变换关系提取三角度 | 实时姿态角 |

姿态角要的就是少数几个确定方向之间的关系，标记点正好给这个。机身前后方向、机翼横向平面，只要在这些位置有稳定的标记点，点与点连出的方向就能代表机体轴线与平面。标记点离散，好处是身份明确、不易混；代价是它只回答这几个点在哪，点与点之间的表面怎么变形，它答不上来。布点前先在图上标出机体轴线与机翼平面的位置，点就贴在那里。

<a id="chinese-section-5"></a>

## 散斑场怎么给出连续变形

| 环节 | 做法 | 输出 |
|---|---|---|
| 表面准备 | 构件表面有可匹配的灰度纹理 | 散斑区域 |
| 连续匹配 | 帧间灰度相关匹配 | 逐点位移 |
| 全场解算 | 区域位移合成变形场 | 连续变形分布 |
| 与姿态对照 | 同一坐标系下看变形 | 局部变形可对比 |

散斑场走的是另一条路：不追几个点，而是让一个区域里的灰度纹理在帧间对上。纹理是连续的，匹配出来的是面上每个位置的位移，合成起来就是完整变形场。它擅长回答这块板哪里鼓了、哪里弯了，不擅长回答模型整体转了多少度——后者需要几个确定的基准方向，而不是大量点的平均。纹理准备得好不好，直接决定这块区域能不能出数据。

<a id="chinese-section-6"></a>

## 精度从哪来

| 精度来源 | 标记点路线 | 散斑路线 |
|---|---|---|
| 定位基础 | 标记点中心或边缘识别 | 灰度纹理匹配 |
| 空间约束 | 点位分布是否张开 | 纹理是否清晰均匀 |
| 基准 | 世界坐标系与水平基准 | 同一世界坐标系 |
| 影响因素 | 点丢失、反光 | 纹理退化、光照变化 |

两条路线的精度来源不一样。标记点看的是点认得准不准、分布得开不开；点都挤在机头一小块，姿态角再精细也代表不了整机。散斑场看的是纹理匹配稳不稳；表面太光滑、反光太强，匹配就容易漂。两条路线共用同一套世界坐标系，基准一偏，角度与变形一起偏。

<a id="chinese-section-7"></a>

## 组合用法：一次试验两种输出

| 做法 | 标记点负责 | 散斑场负责 | 结果 |
|---|---|---|---|
| 分区布置 | 姿态特征处贴点 | 变形关注区留纹理 | 各取所需 |
| 同拍采集 | 定基准与姿态 | 取连续位移 | 同一时间轴 |
| 联合解算 | 提供姿态变换 | 提供全场变形 | 互相印证 |

两种手段可搭配使用，常见做法是分区：姿态特征处贴标记点，变形关注区留散斑纹理，互不覆盖。采集共用一套触发与时间戳，解算共用一个世界坐标系。好处是两边能互相印证：模型整体转了一个角度，散斑场的刚体位移应当与之吻合，不吻合就说明基准或匹配出了问题，回头查比单看一种数据更快。

<a id="chinese-section-8"></a>

## 相机从两台到更多台

| 配置 | 适用对象 | 说明 |
|---|---|---|
| 双目双相机 | 三维姿态角与变形的基础配置 | 两台相机交会重建 |
| 更多台相机 | 大尺寸模型全表面测量 | 按覆盖范围加机位 |
| 控制箱级联 | 多台相机同步采集 | 统一采集与触发 |

源文的配置口径是：三维姿态角与变形测量的基础是双目双相机；大尺寸模型要做全表面测量，可以扩展更多台相机。加机位不是把相机摆上去就行：新增机位要标定，要与原有视场有重叠，触发与时间戳要统一，否则多出来的画面拼不进同一套坐标。相机的边际价值在覆盖盲区，不在数字好看；视场之间留有重叠，后续才好把机位并进同一套坐标。

<a id="chinese-section-9"></a>

## 控制箱级联与同步

| 同步环节 | 靠什么 | 注意 |
|---|---|---|
| 触发 | 控制箱级联与统一触发 | 各机位同一时刻曝光 |
| 时间戳 | 采集链路统一打标 | 与工况记录对齐 |
| 空间基准 | 共用世界坐标系 | 重叠视场便于衔接 |
| 数据输出 | 角度与变形同轴 | 分区数据可对照 |

同步是组合用法能不能成立的前提。多台相机各拍各的，姿态角与变形即使都算出来，也不在同一时刻。控制箱级联把触发与采集链路收拢到一处，多机同步采集才有落点，前面说的分区互校也才成立。

<a id="chinese-section-10"></a>

## 边界：选错或都用错的代价

两种手段都有够不着的地方。标记点只给离散点位，画不出连续变形云图；散斑场依赖表面纹理，纹理退化或被遮挡，位移场就缺块；两者都只看表面，内部结构与气动载荷读不到。模型表面既要贴点又要留纹理，布点区域与纹理区域会互相挤占，全表面贴满标记点反而没有可匹配的纹理。还要算一笔账：只测姿态角，贴标记点就够，铺散斑场属于多余；只关心某块构件的连续变形，散斑场更直接，不必为姿态再补一整套角度解算；两台相机装得下、只看一个区域时，把机位加到很多台也不会让结果更准。先定输出，再选手段，最后算相机数量，顺序这样排最省。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确角度与变形目标

定清要姿态角、全场变形还是两者都要，圈出变形关注区与姿态特征处。

### 2. 分区布点并留纹理

姿态特征处贴标记点，变形区留散斑纹理，避免两类区域相互覆盖。

### 3. 标定并配置多机

标定双目与世界坐标系，按覆盖范围决定是否加机位并接入级联。

### 4. 同步采集

统一触发与时间戳，同拍采集标记点与散斑图像，核对各机位重叠视场。

### 5. 联合解算与互校

分别解算姿态角与变形场，用刚体位移对照角度，剔除异常区域。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

同一套系统里，XTDIC 把两种手段放进同一个坐标系：标记点定基准、解姿态角，散斑场出连续变形，两类结果共用采集、触发与时间轴；大尺寸模型还能靠更多台相机与级联控制箱把覆盖范围补上。成立条件有三条：姿态特征处的标记点可见且稳定，变形关注区有可匹配的纹理，相机数量与覆盖范围匹配。

边界按缺口来划：只测姿态角时铺一层散斑场是多余；只关心某块构件变形时再解一整套姿态角是不必要；模型不大、区域集中，机位加到超出覆盖范围就显得配置过剩。两种手段都读不到内部结构与载荷，表面反光或纹理退化时，精度承诺也要打折。

<a id="chinese-section-13"></a>

## 常见问答

### 只贴标记点不做散斑，能不能出全场变形？

不能。标记点只给几个点的坐标，点与点之间的表面状态是未知的，画不出连续位移场。要变形云图，就得让关注区表面有可连续匹配的纹理。

### 散斑场能不能反过来解姿态角？

勉强可以，但不值得。姿态角是绕确定方向的刚体转动，需要几个基准方向；标记点身份明确，比大量纹理点的整体解算更稳，散斑场更适合守着自己擅长的连续场。

### 模型很大，两台相机装不下怎么办？

按覆盖范围增加机位，让相邻机位视场有重叠，再用控制箱级联统一触发与采集；新增机位要重新标定，并与原有坐标系统一。

<a id="chinese-section-14"></a>

## 结语

标记点与散斑场不是谁取代谁，它们回答的是不同问题。标记点把姿态的几条方向钉住，散斑场把方向之间的表面填满。先想清楚这次试验要的是角度还是变形，再决定哪块贴点、哪块留纹理，机位不够时再加。选对了手段，数据自然干净；选错了，再多相机也只是把错的东西拍得更清楚。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Markers or speckle: what solves attitude angles, what captures deformation, and how to pair them

## Contents

- [Executive answer](#english-section-1)
- [The two methods record different information](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [How markers support attitude solving](#english-section-4)
- [How a speckle field yields continuous deformation](#english-section-5)
- [Where accuracy comes from](#english-section-6)
- [Combined use: two outputs in one run](#english-section-7)
- [From two cameras to more](#english-section-8)
- [Cascaded control units and synchronisation](#english-section-9)
- [Boundaries: the cost of choosing wrong](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Tunnel tests often need two things at once: current attitude and surface deformation. Markers suit attitude solving; a speckle field suits the complete deformation field, and the two can be combined. Markers are discrete points giving spatial relations; speckle matches continuous grey texture giving per-point displacement. The two are often needed in one run.

<a id="english-section-2"></a>

## The two methods record different information

| Item | Marker measurement | Speckle field measurement |
|---|---|---|
| Tracked object | Discrete identifiable points | Continuous grey texture |
| Spatial relation | Positions between points | Per-point displacement in a region |
| Main output | Attitude angles | Deformation field |
| Best for | Solving model attitude | Complete part deformation |
| Weakness | Points only, no continuous field | Texture dependent |

Markers and speckle are often compared as if recording the same information. Markers give coordinates of a few points; speckle gives displacement of every point. Neither replaces the other, so speckle is not forced into attitude solving.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Model attitude | Surface markers, feature tracking | Pitch, yaw, roll |
| Full-field deformation | Surface speckle, continuous matching | Displacement field |
| Two outputs together | Shared capture and trigger | One time axis |
| Basic 3D measurement | Stereo pair | Reconstructed coordinates |
| Large full surface | More cameras | Wider coverage |
| Multi-camera sync | Cascaded control units | One capture chain |

Configuration is not either-or. Markers are the base for attitude; deformation needs surface texture; both mean deciding which area takes markers and which keeps texture. Camera count follows coverage.

<a id="english-section-4"></a>

## How markers support attitude solving

| Step | Action | Output |
|---|---|---|
| Placement | Markers at body axis and wing plane | Attitude feature set |
| Tracking | Same markers across frames | Point coordinate series |
| Mapping | Model frame to world frame | Attitude transform |
| Solving | Extract three angles | Live attitude angles |

Attitude is the relation between a few definite directions, and markers supply them. Markers along the fore-aft axis and wing plane connect into the body axis and plane. Their strength is clear identity; their limit is that they say nothing about how the surface between them deforms.

<a id="english-section-5"></a>

## How a speckle field yields continuous deformation

| Step | Action | Output |
|---|---|---|
| Surface preparation | Matched grey texture on the part | Speckle region |
| Continuous matching | Grey-level correlation across frames | Per-point displacement |
| Field solving | Combine region displacement | Continuous deformation |
| Cross-check | Compare with attitude in one frame | Local deformation revealed |

Speckle takes another route: instead of following points, it matches grey texture over a region between frames. Continuous texture yields displacement at every position, and the full deformation field follows. It answers where a panel bulges or bends, not how far the model turned, which needs definite reference directions.

<a id="english-section-6"></a>

## Where accuracy comes from

| Source | Marker route | Speckle route |
|---|---|---|
| Location basis | Marker centre or edge | Grey texture matching |
| Spatial constraint | Spread of points | Clear, even texture |
| Reference | World frame and horizontal datum | Same world frame |
| Risk | Lost points, reflection | Texture loss, lighting change |

The two routes draw accuracy differently. Markers depend on point identification and spread; clustered on the nose, they cannot represent the model. Speckle depends on texture matching; smooth surfaces let matches drift. Both share the world frame, so a biased datum offsets both.

<a id="english-section-7"></a>

## Combined use: two outputs in one run

| Practice | Markers handle | Speckle handles | Result |
|---|---|---|---|
| Zoned layout | Markers at attitude features | Texture in deformation zones | Each to its task |
| Shared capture | Reference and attitude | Continuous displacement | One time axis |
| Joint solving | Attitude transform | Full-field deformation | Mutual check |

In practice the two combine by zone: markers at attitude features, speckle over deformation areas, kept clear. Capture shares trigger and timestamps, solving shares one world frame. Rigid displacement in the speckle field should agree with the attitude angle; disagreement points to datum or matching.

<a id="english-section-8"></a>

## From two cameras to more

| Setup | Suitable for | Note |
|---|---|---|
| Stereo pair | Basic attitude and deformation | Two cameras intersect |
| More cameras | Full-surface work on large models | Add stations by coverage |
| Cascaded control units | Synchronous capture | One trigger chain |

The source sets the basis for three-dimensional attitude and deformation as a stereo pair; large models needing full-surface measurement can add cameras; cascaded control units keep multi-camera capture synchronous. Adding stations is not just placing cameras: new stations need calibration, overlapping fields and unified triggers, or their images will not join the same frame.

<a id="english-section-9"></a>

## Cascaded control units and synchronisation

| Sync item | Relies on | Note |
|---|---|---|
| Trigger | Cascaded units, common trigger | Same instant across stations |
| Timestamp | Unified capture chain | Aligned with run records |
| Spatial reference | Shared world frame | Overlap eases stitching |
| Output | Angles and deformation on one axis | Zoned data comparable |

Synchrony decides whether combination works. If cameras shoot separately, angles and deformation are not from the same instant. Cascaded control units gather trigger and capture into one chain, so synchronous capture and zoned cross-checking have a basis.

<a id="english-section-10"></a>

## Boundaries: the cost of choosing wrong

Each method has limits. Markers give discrete points, not a deformation map; speckle needs texture, and degraded or blocked texture leaves gaps; both read surfaces, not internal structure or aerodynamic load. Markers and speckle also compete for surface area, so covering everything with dots leaves no texture. Attitude alone makes speckle superfluous; one part's deformation alone makes attitude solving unnecessary; extra stations beyond coverage add no accuracy.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix angle and deformation goals

Decide whether attitude, deformation or both are needed, and mark deformation zones and attitude features.

### 2. Zone markers and texture

Apply markers at attitude features and keep speckle texture in deformation zones, without overlap.

### 3. Calibrate and expand stations

Calibrate stereo and world frames, add stations by coverage, connect cascaded control.

### 4. Capture synchronously

Share trigger and timestamps, capture markers and speckle together, check overlaps.

### 5. Solve and cross-check

Solve angles and deformation separately, compare rigid displacement, reject bad zones.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Within one system, XTDIC puts both methods in one frame: markers define reference and attitude, speckle yields continuous deformation, and both outputs share capture, trigger and time axis; large models extend coverage with more cameras and cascaded units. Conditions: visible attitude markers, usable texture, camera count matched to coverage.

Boundaries: attitude alone makes speckle superfluous; one part's deformation makes full attitude solving unnecessary; a small concentrated model makes extra stations redundant. Neither reads internal load, and reflective surfaces weaken accuracy.

<a id="english-section-13"></a>

## Frequently asked questions

### Markers only, no speckle: can a full deformation field still come out?

No. Markers give coordinates of a few points, and the surface between is unknown, so no continuous field can be drawn; a deformation map needs matchable texture.

### Can a speckle field solve attitude angles instead?

It can, awkwardly. Attitude is rigid rotation about definite directions, and identifiable markers are steadier than a mass of texture points. Speckle suits the continuous field.

### The model is large and two cameras cannot hold it; what then?

Add stations by coverage, overlap neighbouring fields, and use cascaded control units for one trigger chain. New stations are recalibrated into the same frame.

<a id="english-section-14"></a>

## Conclusion

Markers and speckle are not rivals; they answer different questions. Markers pin down attitude directions, and speckle fills the surface between them. Decide whether the run needs angles or deformation, allocate markers and texture accordingly, and add stations only when coverage falls short. Choose right and data comes clean; choose wrong and more cameras only show the error sharper.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
