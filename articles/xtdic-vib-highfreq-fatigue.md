# 高频循环载荷下的应变集中与微裂纹：振动疲劳寿命模型怎么建

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 振动疲劳最关键的早期过程，常常发生在裂纹还看不见的时候。本文讲原位、实时全场观测怎么抓住局部应变集中、微裂纹萌生与扩展，以及这些记录怎么进入寿命模型。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [振动疲劳难在损伤是渐进的](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [局部应变集中：最早出现的信号](#chinese-section-4)
- [微裂纹萌生与扩展路径](#chinese-section-5)
- [热-机耦合载荷下的热端部件](#chinese-section-6)
- [从观测到寿命模型](#chinese-section-7)
- [原位实时观测的成立条件](#chinese-section-8)
- [边界：表面应变之外](#chinese-section-9)
- [哪些场景不必上全场配置](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

振动疲劳是渐进过程：局部应变集中先出现，微裂纹随后萌生并扩展，损伤一步步累积，直到结构失去承载能力。难点在于整个过程发生在高频循环加载下，损伤位置又不固定，单点应变片只能贴在哪测哪。DIC 结合全场应变测量，在循环加载中做原位、实时观测：高速相机记录表面运动，亚像素算法分辨亚微米级位移与应变，局部应变集中、微裂纹萌生与扩展、损伤演化因此有了连续的空间记录，可用来建立更贴近实际的振动疲劳寿命预测模型。这类观测不追求替代寿命试验，而是让模型少一点猜测。

<a id="chinese-section-2"></a>

## 振动疲劳难在损伤是渐进的

疲劳试验的常规做法是在危险点贴应变片，按循环次数记录应变幅值。问题是危险点往往事先并不知道：局部应变集中可能出现在缺口根部、材料缺陷附近或支撑边界，应变片贴偏了，数据看着正常，裂纹却已经在别处长出来了。

振动疲劳还叠加高频因素：循环次数累积快，裂纹萌生与早期扩展的时间窗口短，人工巡检很难跟上；等到肉眼可见，往往已经进入扩展后期。原位、实时的全场观测，价值就在于把这段最容易被错过的早期过程留下来。

| 阶段 | 损伤特征 | 单点观测的难处 |
|---|---|---|
| 早期 | 局部应变集中 | 危险点位置未知 |
| 中期 | 微裂纹萌生 | 窗口短，易错过 |
| 后期 | 裂纹扩展 | 路径偏离测点 |
| 全程 | 损伤演化 | 单点代表性不足 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

振动疲劳测量要同时抓住空间上的局部性与时间上的连续性，配置围绕这两点展开。

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 高频循环加载 | 高速相机，数万帧每秒 | 记录循环中的表面运动 |
| 微小应变识别 | 亚像素匹配算法 | 亚微米级位移与应变 |
| 局部集中定位 | 全场应变分布 | 应变集中区域可辨 |
| 裂纹萌生监测 | 连续图像序列 | 萌生时刻与位置 |
| 扩展路径追踪 | 原位实时观测 | 裂纹路径连续记录 |
| 寿命模型输入 | 全场应变演化数据 | 损伤演化曲线 |

<a id="chinese-section-4"></a>

## 局部应变集中：最早出现的信号

局部应变集中是振动疲劳最早能看到的信号。它通常出现在几何突变、材料不均匀或约束边界附近，幅值明显高于周边区域，是裂纹最可能萌生的位置。

单点应变片能测出某个位置的应变幅值，却无法判断这个位置是不是全场幅值最大的那一处，也看不出集中区域的形状与范围。全场应变测量把整个表面的应变分布记录下来，集中区域在哪里、有多大、随循环次数怎么变化，都能直接看到。对后续布点来说，这些信息也很有用：先看清哪里集中，再决定应变片贴在哪里。

<a id="chinese-section-5"></a>

## 微裂纹萌生与扩展路径

微裂纹的萌生与扩展是渐进过程：先在应变集中区出现微小损伤，随后形成可辨认的裂纹，再沿一定路径向前扩展。到了后期，裂纹改变局部刚度与应变分布，扩展路径可能偏离最初的集中区。

高速相机加全场应变测量的价值，是在高频循环加载中连续记录这条路径：裂纹在哪个位置萌生，朝哪个方向扩展，每一步应变场怎么重分布。单点测量只能给出某处的应变跳变，很难还原路径；全场数据则把路径与过程中的应变演化一起保存下来。

<a id="chinese-section-6"></a>

## 热-机耦合载荷下的热端部件

发动机热端部件同时承受高频机械振动与热载荷，属于热-机耦合工况。温度变化会改变材料性能，也会引起热变形；机械振动叠加其上，局部应变集中与裂纹萌生位置可能随之改变。

这类工况下的监测要在同一次试验中同时记录表面变形与裂纹演化：微裂纹在哪里萌生、沿什么路径扩展、与载荷循环和温度变化是什么对应关系。全场原位观测能把这些信息放在同一时间轴上，为热-机耦合条件下的寿命评估提供依据。温度本身如何测量属于另一类传感器的事，这里关注的是变形与损伤的空间记录。

<a id="chinese-section-7"></a>

## 从观测到寿命模型

振动疲劳寿命模型通常分成裂纹萌生与裂纹扩展两段，需要应变幅值、应力集中、材料参数与损伤演化规律作为输入。常规试验给出的是少数测点的数据，模型标定依赖假设；全场观测能提供更密的应变分布和更连续的损伤记录。

具体来说，局部应变集中数据用于定位薄弱区域，微裂纹萌生时刻与位置用于标定萌生寿命，扩展路径与速率用于修正扩展模型，损伤演化全过程用于检验寿命预测。观测数据不会自动变成模型，但能让模型里的关键假设有实测依据。

| 观测所得 | 对应模型环节 | 作用 |
|---|---|---|
| 局部应变集中 | 薄弱区域识别 | 确定危险位置 |
| 萌生时刻与位置 | 萌生寿命 | 标定起始阶段 |
| 扩展路径与速率 | 扩展模型 | 修正扩展规律 |
| 损伤演化全程 | 寿命预测 | 检验整体模型 |

<a id="chinese-section-8"></a>

## 原位实时观测的成立条件

原位实时观测要成立，几个条件要同时满足。帧率覆盖高频循环加载，循环中的表面运动才不会漏掉；位移与应变分辨率足够，微小应变才能从噪声里分出来；被测区域完整落在视场内，裂纹路径才不会跑出画面；照明与表面纹理在循环加载中保持稳定，长时间观测不中断。

| 条件 | 具体要求 | 不满足的后果 |
|---|---|---|
| 帧率覆盖 | 数万帧每秒，跟得上循环加载 | 循环过程漏帧 |
| 应变分辨 | 亚像素算法，亚微米级位移 | 微小应变被噪声淹没 |
| 视场完整 | 覆盖应变集中与路径区域 | 裂纹跑出画面 |
| 照明稳定 | 长时间观测亮度与纹理稳定 | 数据中途失效 |
| 同步记录 | 载荷循环与图像时间对齐 | 无法对应循环次数 |

<a id="chinese-section-9"></a>

## 边界：表面应变之外

全场光测记录的是表面位移与应变。裂纹在表面之下的走向、内部损伤的分布不能直接读出；表面应变集中也不等于内部应力集中，后者仍要借助模型推断。

长时间高频观测还会遇到数据量问题：图像序列越长，存储与处理压力越大，实时性会打折，必要时得靠离线分析补。另一个现实限制是裂纹尺度：裂纹很小时，像素分辨率可能不足以分辨尖端，早期形貌需要更高倍率与更小视场，视场一大就看不细。

| 限制 | 具体表现 | 应对 |
|---|---|---|
| 仅测表面 | 内部裂纹走向不可见 | 结合模型或其他检测 |
| 数据量大 | 长时间序列存储处理压力大 | 离线分析或数据缩减 |
| 裂纹尺度小 | 像素分辨不足 | 更高倍率、更小视场 |
| 表面应变不等于内部应力 | 需模型换算 | 结合力学分析 |

<a id="chinese-section-10"></a>

## 哪些场景不必上全场配置

判断要不要上全场配置，可以看危险点是否已知、是否关心裂纹路径。

| 场景 | 判断 |
|---|---|
| 危险点已知，只看应变幅值 | 单点应变片更省事 |
| 只需要寿命总循环数 | 常规疲劳试验足够 |
| 关心萌生位置与扩展路径 | 全场原位观测有价值 |
| 需要内部裂纹深度 | 光测表面给不出 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确加载与观测目标

先确定循环加载方式、频率范围与关心的损伤阶段，再定帧率、视场与倍率。

### 2. 制备纹理与稳定照明

在高频循环下保持表面纹理清晰、照明稳定，避免长时间观测中途失效。

### 3. 同步载荷与高速采集

把载荷循环信号与相机触发对齐，以足够帧率连续记录图像序列。

### 4. 逐帧计算全场应变

对连续图像做全场位移与应变计算，整理成随时间与循环次数变化的应变场。

### 5. 追踪损伤并对照寿命模型

标出应变集中区、微裂纹萌生位置与扩展路径，把结果用于寿命模型标定与检验。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

振动疲劳场景里，XTDIC 三维全场应变测量系统提供高频循环载荷下的全场应变记录：高速相机以数万帧每秒记录表面运动，亚像素算法给出亚微米级位移与应变，原位实时观测把局部应变集中、微裂纹萌生与扩展、损伤演化保存在连续图像序列里，为振动疲劳寿命模型提供实测输入。

成立条件：帧率跟得上循环加载，应变分辨率足以分辨微小应变，被测区域完整落在视场内，照明与纹理在长时间观测中保持稳定，载荷循环与图像时间对齐。

边界：危险点已知、只需应变幅值时，单点应变片更直接，全场配置属于多余；只需要总寿命循环数时，常规疲劳试验已经够用；裂纹深度与内部损伤，光测表面给不出直接答案。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么不能等裂纹肉眼可见再测？

振动疲劳的早期阶段以局部应变集中和微裂纹萌生为主，这段时间最容易错过，却对寿命模型最关键。等到肉眼可见，往往已进入扩展后期，起点信息已经丢失。

### 高频加载下能看清微裂纹吗？

取决于帧率、分辨率与视场。微裂纹萌生时尺度很小，需要更高倍率与稳定照明；高频循环又要求帧率跟得上。两者要一起满足，局部视场下的原位观测比大视场更容易看清细节。

### 全场应变怎么进入寿命模型？

局部应变集中用于确定危险位置，萌生时刻与位置用于标定萌生寿命，扩展路径与速率用于修正扩展模型。全场数据让模型的关键假设有实测依据，但模型结构本身仍要正确。

<a id="chinese-section-14"></a>

## 结语

振动疲劳的损伤是渐进的，等裂纹可见时，最关键的那段过程往往已经过去。DIC 结合全场应变测量，在高频循环加载下原位、实时记录局部应变集中、微裂纹萌生与扩展以及损伤演化，为振动疲劳寿命模型提供连续的实测依据，热-机耦合工况下的热端部件监测是典型应用。前提是帧率、分辨率、视场与长时间稳定性同时到位；危险点已知或只看总寿命时，全套配置并不必要。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术在高频振动与模态分析研究中的应用](https://www.xtop3d.com/faqdetail/gpzdmt.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Strain concentration and micro-cracks under high-frequency cyclic loading: building vibration fatigue life models

## Contents

- [Executive answer](#english-section-1)
- [Why vibration fatigue is progressive](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Local strain concentration: the earliest signal](#english-section-4)
- [Micro-crack initiation and growth paths](#english-section-5)
- [Hot-section parts under thermal-mechanical loading](#english-section-6)
- [From observation to life models](#english-section-7)
- [Conditions for in-situ real-time observation](#english-section-8)
- [Boundaries: beyond surface strain](#english-section-9)
- [When a full-field setup is unnecessary](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Vibration fatigue is progressive: local strain concentration appears first, micro-cracks initiate and grow, and damage accumulates until the structure loses capacity. It occurs under cyclic loading at locations unknown in advance, while a gauge measures only where bonded. DIC with full-field strain measurement observes in situ and in real time: a high-speed camera records motion, sub-pixel matching resolves sub-micrometre displacement and strain, and strain concentration, crack initiation and growth and damage evolution gain continuous records for realistic life models.

<a id="english-section-2"></a>

## Why vibration fatigue is progressive

Conventional fatigue tests bond gauges at critical points and record strain amplitude against cycles. Those points are often unknown: concentration may appear at a notch root, a material defect or a support boundary, and a misplaced gauge reads normal while a crack grows elsewhere.

High frequency adds difficulty: cycles accumulate fast, the initiation window is short, and manual inspection cannot keep up. Once a crack is visible, growth is late. In-situ real-time full-field observation preserves that early stage.

| Stage | Feature | Point sensing issue |
|---|---|---|
| Early | Strain concentration | Location unknown |
| Middle | Crack initiation | Short window |
| Late | Crack growth | Path off gauge |
| Whole | Damage evolution | Not representative |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

Fatigue measurement must capture both spatial locality and temporal continuity; the configuration follows those two needs.

| Requirement | Configuration | Result |
|---|---|---|
| Cyclic loading | High-speed camera | Surface motion in cycles |
| Small strain | Sub-pixel matching | Sub-micrometre displacement |
| Concentration site | Strain map | Concentration zones |
| Initiation monitoring | Continuous sequences | Time, place |
| Path tracking | In-situ observation | Crack path |
| Life model input | Strain evolution | Damage curves |

<a id="english-section-4"></a>

## Local strain concentration: the earliest signal

Strain concentration is the earliest signal of vibration fatigue. It usually appears near geometric changes, material inhomogeneity or constraint boundaries, with amplitude above nearby regions.

A gauge reads amplitude at one point but cannot say whether it peaks on the surface, nor show the zone's shape and extent. Full-field strain measurement records the whole surface: where the zone lies, how large it grows, how it changes with cycles. 

<a id="english-section-5"></a>

## Micro-crack initiation and growth paths

Initiation and growth are gradual: tiny damage appears in the concentration zone, a recognisable crack forms, then grows along a path. Later it changes local stiffness and strain, and the path may leave the original zone.

High-speed full-field strain measurement records that path under cyclic loading: where the crack starts, which direction it takes, how strain redistributes at each step. Point measurement gives a strain jump at one location; full-field data keeps the path with strain evolution.

<a id="english-section-6"></a>

## Hot-section parts under thermal-mechanical loading

Hot-section engine parts carry high-frequency vibration and thermal load together, a thermal-mechanical condition. Temperature alters material properties and causes thermal deformation; vibration adds to that, and strain concentration and crack initiation may shift.

Monitoring must record surface deformation and crack evolution in one test: where micro-cracks start, which path they take, how they relate to cycles and temperature. Full-field in-situ observation places these on one time axis. Temperature is another sensor's task; the focus is spatial records of deformation and damage.

<a id="english-section-7"></a>

## From observation to life models

Fatigue life models split initiation and growth, needing strain amplitude, stress concentration, material parameters and damage laws. Conventional tests give few points and rely on assumptions; full-field observation supplies denser strain maps and continuous records.

Strain concentration locates weak regions, initiation time and place calibrate life, growth path and rate correct growth models, evolution checks prediction. Observation does not become a model by itself, but grounds assumptions in measurement.

| Observation | Model stage | Role |
|---|---|---|
| Strain concentration | Weak region | Locate site |
| Initiation time, place | Life | Calibrate start |
| Growth path, rate | Growth model | Correct law |
| Damage evolution | Prediction | Check model |

<a id="english-section-8"></a>

## Conditions for in-situ real-time observation

Several conditions hold together: frame rate covers cyclic loading so surface motion is not missed; resolution separates small strain from noise; the region fits the view so crack paths stay in frame; lighting and texture stay stable.

| Condition | Requirement | Failure |
|---|---|---|
| Frame rate | High fps, matching cycles | Missed frames |
| Resolution | Sub-pixel, sub-micrometre | Small strain lost |
| View | Concentration, path in view | Crack leaves frame |
| Lighting | Brightness, texture over time | Data lost midway |
| Sync | Load cycles, images aligned | No cycle mapping |

<a id="english-section-9"></a>

## Boundaries: beyond surface strain

Optical full-field measurement records surface displacement and strain. Crack path below the surface and internal damage cannot be read directly; surface concentration is not internal stress concentration and needs model inference.

Long observation meets data volume: longer sequences raise storage and processing load, real-time work suffers, and offline analysis may be needed. Small cracks may fall below pixel resolution, needing higher magnification.

| Limit | Manifestation | Response |
|---|---|---|
| Surface only | Internal crack path unseen | Other inspection |
| Data volume | Long sequences strain storage | Offline analysis |
| Small cracks | Below pixel resolution | Higher magnification |

<a id="english-section-10"></a>

## When a full-field setup is unnecessary

Two questions: is the critical point known, and does the crack path matter?

| Scenario | Judgement |
|---|---|
| Critical point known, amplitude only | Strain gauge simpler |
| Total cycles only | Conventional test suffices |
| Initiation place, path matter | Full-field in-situ observation helps |
| Internal crack depth needed | Optical surface cannot give it |

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define loading and observation goals

Fix loading mode, frequency range and damage stage, then set frame rate, view and magnification.

### 2. Prepare texture and stable lighting

Keep texture clear and lighting stable under cyclic loading so long observation survives.

### 3. Synchronise load and high-speed capture

Align load signal with camera trigger and record sequences fast enough.

### 4. Compute full-field strain frame by frame

Compute full-field displacement and strain from consecutive images, by time and cycles.

### 5. Track damage and check the life model

Mark concentration, initiation sites and growth paths, then calibrate and check life models.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In vibration fatigue, the XTDIC 3D full-field strain measurement system provides cyclic-load strain records: a high-speed camera records motion at tens of thousands of fps, sub-pixel matching gives sub-micrometre displacement and strain, and in-situ observation keeps strain concentration, crack initiation and growth and damage evolution in continuous sequences for life models.

It holds when frame rate matches cycles, resolution separates small strain, the region fits the view, lighting and texture stay stable, and cycles align with images.

The boundary: when the critical point is known and strain amplitude is enough, a strain gauge is more direct and the full-field setup is redundant; for total cycles, a conventional test suffices; crack depth and internal damage cannot be read from the surface.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not wait until a crack is visible?

Early fatigue is dominated by strain concentration and crack initiation, the stage easiest to miss yet key for models. Once visible, starting information is lost.

### Can micro-cracks be seen under high-frequency loading?

It depends on frame rate, resolution and field of view. New cracks are small, needing higher magnification and stable lighting, while cycling demands frame rate.

### How does full-field strain enter a life model?

Strain concentration locates the critical site, initiation time and place calibrate life, growth path corrects growth models. Full-field data grounds assumptions, but model structure must still be right.

<a id="english-section-14"></a>

## Conclusion

Vibration fatigue damage is gradual; by the time cracks are visible, the critical stage has passed. DIC with full-field strain measurement observes strain concentration, crack initiation and growth and damage evolution in situ and in real time under cyclic loading, giving life models continuous measured evidence; hot-section parts under thermal-mechanical loading are typical. Frame rate, resolution, view and stability must hold; when critical points are known or only total life matters, the setup is unnecessary.

<a id="english-section-15"></a>

## References

[DIC in high-frequency vibration and modal analysis research](https://www.xtop3d.com/faqdetail/gpzdmt.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
