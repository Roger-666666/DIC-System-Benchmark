# 什么时候不必上 3D-DIC：平面假设成立时 2D 更省事

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 选型的顺序常被预算带偏：先问配几台相机，再问试件怎么变形。这篇把顺序倒回来，先看对象在不在平面里，再谈单相机什么时候够用、立体什么时候成了多余。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问对象在不在平面里](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [单相机够用的三种局面](#chinese-section-4)
- [立体配置的成本藏在哪](#chinese-section-5)
- [预算、周期与培训的账](#chinese-section-6)
- [判定清单：三条都满足才上 3D](#chinese-section-7)
- [别把「主流」当理由](#chinese-section-8)
- [边界：省不得的场合](#chinese-section-9)
- [什么信号说明该升级了](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

预算批下来先问「配几台相机」，顺序多半反了。3D-DIC 能给出 U、V、W 与六分量应变张量，但这份能力只在对象真的离开平面、或者报告真的要三维量时才用得上。薄材与薄膜的拉伸、弯曲、撕裂，电路板与焊点引线的面内热应变，高速平面冲击，这些场景里对象严格守在平面内，离面量远小于物距，单相机给出的面内位移与 εxx、εyy、εxy 已经够用，成本、搭建速度与上手门槛都更友好。反过来，对象一起拱一屈曲却硬上 2D，结论会错；只关心面内量却配了整套立体系统，则是配置过剩。

<a id="chinese-section-2"></a>

## 先问对象在不在平面里

| 先问的问题 | 答案是「是」 | 答案是「否」 |
|---|---|---|
| 加载后还在原平面吗 | 可考虑单相机 | 直接看立体方案 |
| 表面本身平不平 | 平板、试片 | 曲面、带曲率 |
| 离面量相对物距 | 小到可忽略 | 接近或超过 |
| 要报哪些量 | 面内位移与应变 | 含 W 或完整张量 |

选型的第一问不是预算，也不是相机数量，而是对象在不在平面里。拿受力路径图先看：载荷是沿板面拉压，还是会把中面顶出去；试件是平板、薄膜，还是带初始曲率的壳；夹具会不会在加载中把试件压翘。再用预试验把最大离面量测出来，与物距比一比。这几个问题答完，「一台还是两台」往往已经有答案；答不出来，就先别急着下单。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 单相机路线 | 立体路线 |
|---|---|---|
| 面内位移与应变 | U、V 与 εxx、εyy、εxy | 可给，但属大材小用 |
| 离面位移 W | 读不到 | 直接测量 |
| 完整应变张量 | 缺 εzz、εxz、εyz | 六分量齐备 |
| 曲面与起拱 | 误差不可控 | 适用 |
| 标定与处理 | 内参、比例系数，轻 | 立体标定、同步，较重 |

配置跟着对象走，不跟着习惯走。只测面内量时，单相机标内参与比例系数、一台机器直接解算，流程短；一旦要 W、要完整张量、要测曲面或起拱，立体路线才有用武之地。两条路线共用同一套散斑、照明与加载记录习惯，切换时不必把试验重学一遍。

<a id="chinese-section-4"></a>

## 单相机够用的三种局面

| 局面 | 典型对象 | 为什么够用 |
|---|---|---|
| 严格平面 | 纸张、塑料薄膜、金属箔材 | 厚度薄，离面影响可忽略 |
| 面内量为主 | 电路板、焊点、引线的面内热应变 | 只需面内位移与应变 |
| 高速平面过程 | 薄靶板冲击、平面裂纹扩展 | 单台相机免去同步难题 |

第一种局面是严格平面：纸张、塑料薄膜、金属箔材的拉伸、弯曲、撕裂，试样薄，加载又在平面内，离面位移小到可以忽略。第二种是面内量为主：电路板在温度循环下的面内膨胀收缩、焊点与引线在循环载荷下的面内变形，要的就是面内位移与应变。第三种是高速平面过程：薄靶板受冲击时的面内变形波与裂纹扩展、微秒级动态断裂、结构的面内振动模态，单台高速相机就能拍，省掉高帧率下多台相机同步的麻烦与成本，数据量也小一截。

<a id="chinese-section-5"></a>

## 立体配置的成本藏在哪

| 成本项 | 单相机 | 立体 |
|---|---|---|
| 相机与镜头 | 一套 | 两台或多台 |
| 同步 | 不需要 | 触发与帧同步 |
| 标定 | 内参与比例系数 | 立体标定、标定板 |
| 算力与存储 | 单路图像 | 多路匹配与重构 |
| 维护与培训 | 简单 | 环节更多 |

立体的成本不只多一台相机。两台或多台相机要同步，帧对不上立体匹配就废了；要做立体标定，标定板得在测量体积里摆够位置，换视场或换镜头就要重来；图像变成多路，匹配、重构、点云与张量解算都要算力，存储也翻倍；人员要懂双目几何、标定误差与匹配失败的样子，培训周期比单相机长。这些成本在长期、多工况的试验里摊得薄，在一次性、预算紧的试验里就很显眼。

<a id="chinese-section-6"></a>

## 预算、周期与培训的账

| 账目 | 单相机 | 立体 |
|---|---|---|
| 硬件投入 | 一台相机与镜头 | 两台或多台加同步 |
| 搭建周期 | 标定快、即摆即拍 | 布相机、标定、调同步 |
| 学习门槛 | 平缓 | 需要立体几何基础 |
| 出错后的返工 | 重拍成本低 | 标定或同步出错牵连全局 |
| 适合的项目 | 短期、筛选、教学 | 长期、关键工况 |

把账算细一点，单相机的优势集中在三处：硬件少，搭建快，学起来不费劲。标定主要是相机内参与比例系数，换试样、换视场都很快；数据处理只走一路图像，普通工作站就能跑，出结果快，适合先给初步判断或边加载边看。立体系统在这些方面都要多花时间，换来的是三维量与完整张量。项目周期只有几周、只做一轮筛选，或者团队里没人碰过双目几何，先用手上的单相机把面内量做扎实，比硬上立体更稳。

<a id="chinese-section-7"></a>

## 判定清单：三条都满足才上 3D

| 判定项 | 满足「不必上 3D」 | 不满足时 |
|---|---|---|
| 对象在平面里 | 加载全程守着平面 | 有弯曲、屈曲、曲面 |
| 离面量远低于物距 | 预试验里可忽略 | 与物距同量级 |
| 只要面内量 | 不需 W 与完整张量 | 要报离面或三维应变 |

把前面的讨论压成三条硬判据。第一，对象在平面里：加载全程表面不离开原平面，平板、薄膜、薄片满足，曲面件与受压薄壁不满足。第二，离面量远低于物距：预试验里量出的最大 W 相对物距小到可以忽略，源文给的参考是 1% 量级。第三，只需要面内量：试验报告里不出现 W，也不看 εzz、εxz、εyz。三条都满足，单相机就是合理选择；只要有一条不满足，尤其是第二条，就该考虑立体。判断时宁严勿松，离面误差是系统性的，事后补不回来。

<a id="chinese-section-8"></a>

## 别把「主流」当理由

3D-DIC 成为主流，有它的道理：真实变形多半在三维里发生，工业与科研对三维量的需求也在增长。但主流说的是通用趋势，不是每个试验的答案。拿「别人都上立体」当理由，通常有三个漏洞：一是把通用能力错当成必需能力，买了 W 与六分量却只看面内应变；二是低估了标定与同步的现场成本，设备到了才发现没人会调；三是忽略了对象本身，薄膜拉伸配立体，数据是多了，结论并不会更准。反过来，单相机也不是落后，它在严格平面场景里的准确、快速与低成本，是立体换不来的现实优势。

<a id="chinese-section-9"></a>

## 边界：省不得的场合

省成本也要看场合，省错了代价不小。薄壁件受压，面内应变会先出现一段看似正常的阶段，随后突然整体回落，这时起拱已经发生，单相机只能看到一张被压扁的投影，报出来的临界载荷与失效位置都偏；曲面件从第一帧起深度就不一致，硬上 2D 相当于把一张弯曲的皮摊平来量，边缘与中间的应变对不上；热载、冲击、非对称加载让变形路径偏离平面，透视误差随载荷增大，结论会随加载段变化而漂移；试验目的是验证三维仿真或判断离面失稳，单相机的数据从分量上就不完整。这些场合省下的设备钱，通常要用重做试验来还。

<a id="chinese-section-10"></a>

## 什么信号说明该升级了

用单相机做试验，也要留一只眼睛盯着升级信号。面内应变在加载中期整体回落、云图出现对称异常带，可能已经起拱；载荷曲线突然掉头、试件发出响声，说明屈曲发生了；夹具附近的位移与中间区域趋势相反，可能是局部翘起或夹持滑移；同一试验重复几次，面内应变云图形态差得多，或者与理论预估的差距随载荷单调拉大，先怀疑离面污染；试验目标中途增加，比如要报离面位移或完整张量，那就直接换立体。信号出现时，先用立体系统做一两个载荷步的抽样复核，再决定要不要补测；把升级条件写进试验大纲，比事后争论谁的责任有用。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 先判平面条件

画出受力路径与试件几何，判断加载全程是否守在平面内，预试验测出最大离面量并与物距比较。

### 2. 列出所需输出

写清要面内位移与应变，还是要离面位移、完整张量或失效位置，区分必需与可选。

### 3. 评估成本与周期

把硬件、同步、标定、算力与培训时间摆到同一张表上，对照项目周期与团队经验。

### 4. 按判定清单选型

三条判据全部满足选单相机；有一条不满足就选立体，并在大纲里写明原因与预期输出。

### 5. 预留升级条件

在大纲里写下升级信号与触发后的补测方案，关键工况保留原始图像与标定记录。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

对 XTDIC 三维全场应变测量系统来说，单相机与立体模式并排存在，本身就是一种态度：先看对象在不在平面里，再决定花多少硬件成本。单相机模式下输出面内位移 U、V 与 εxx、εyy、εxy，标定只做内参与比例系数，一台设备、一路数据，适合薄材薄膜、面内热应变与高速平面过程；立体模式下两台或多台相机同步拍摄，给出 U、V、W 与六分量张量，接住起拱、屈曲与曲面试件。成立条件：选单相机要同时满足平面性、光轴正对、光照均匀与散斑合格；选立体要让变形区落在标定过的测量体积内。边界也明确：离面量压在物距 1% 量级内、报告只看面内量时，配立体系统属于配置过剩，多出的同步、标定与算力并不划算；但对象会起拱、屈曲或本身带曲率，硬用 2D 省下的只是眼前成本，错结论的代价在后面。

<a id="chinese-section-13"></a>

## 常见问答

### 薄材拉伸用单相机，结果靠谱吗？

靠谱的前提是试样薄、加载在平面内、离面量相对物距可忽略，视角正对、散斑合格；满足这些，面内位移与应变的质量与立体测得的面内分量相当。

### 上立体系统一定要两台一样的高端相机吗？

不必等同的顶级配置，但两台或多台相机的分辨率、帧率与镜头要匹配，同步与标定要统一；可以省在算力上，不能省在同步精度上。

### 预算只够一套，怎么选更稳？

先看对象：严格平面、只要面内量，选单相机把标定、散斑与光照做到位；有起拱、屈曲或曲面风险，宁可压缩工况数量也要上立体，错结论的返工成本更高。

<a id="chinese-section-14"></a>

## 结语

3D-DIC 是通用工具，不是每个试验的必选项。先问对象在不在平面里，再问离面量有多大、报告要报哪些量，最后才是预算与设备。三条判据都满足，单相机又快又省；有一条不满足，别硬省。选型的成熟，不是永远选贵的或新的，而是知道什么时候不需要。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 应用局限性与 3D-DIC 的互补性](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# When 3D-DIC is not needed: 2D is simpler while the planar assumption holds

## Contents

- [Executive answer](#english-section-1)
- [First ask whether the object stays planar](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Three cases where one camera is enough](#english-section-4)
- [Where stereo costs hide](#english-section-5)
- [Budget, schedule and training](#english-section-6)
- [Checklist: three conditions before choosing 3D](#english-section-7)
- [Do not use mainstream as a reason](#english-section-8)
- [Boundaries: where saving backfires](#english-section-9)
- [Signals that it is time to upgrade](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Asking how many cameras to buy before asking what deforms is the wrong order. 3D-DIC returns U, V, W and a six-component tensor, yet that matters only when the object truly leaves the plane. Thin sheets and films, in-plane thermal strain on boards and solder joints, and planar high-rate impact stay in the plane. One camera gives U, V and εxx, εyy, εxy more cheaply and quickly; arched parts need stereo.

<a id="english-section-2"></a>

## First ask whether the object stays planar

| First question | If yes | If no |
|---|---|---|
| Stays in original plane? | Single camera viable | Look at stereo |
| Surface flat? | Plates, coupons | Curved shells |
| Out-of-plane versus distance | Negligible | Comparable or larger |
| Quantities reported | In-plane motion, strain | W or full tensor |

The first selection question is neither budget nor camera count; it is whether the object stays planar. Read the load path: in-plane tension, or a push on the mid-surface? Plate, film or curved shell? Will the fixture clamp it flat? Measure maximum out-of-plane motion in a pilot against distance; then one camera or several often answers itself.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Single camera | Stereo |
|---|---|---|
| In-plane motion, strain | U, V, in-plane strain | Works, but overkill |
| Out-of-plane W | Unreadable | Measured directly |
| Full strain tensor | Missing εzz, εxz, εyz | Six components |
| Calibration, processing | Intrinsics, scale; light | Stereo, sync; heavier |

Configuration follows the object, not habit. For in-plane quantities only, one camera with intrinsics and scale calibration keeps the chain short. Once W, the full tensor, curved surfaces or arching matter, stereo earns its keep. Both routes share speckle, lighting and load-record habits, so switching is easy.

<a id="english-section-4"></a>

## Three cases where one camera is enough

| Case | Typical object | Why enough |
|---|---|---|
| Strictly planar | Paper, plastic film, foil | Thin, negligible out-of-plane effect |
| In-plane quantities | Circuit board, solder joint, lead | Only in-plane strain needed |
| High-rate planar event | Thin target impact, planar crack | One fast camera avoids sync |

The first case is strictly planar: paper, plastic film and metal foil in tension, bending or tearing. The second is in-plane quantities: thermal expansion of circuit boards, fatigue of solder joints and leads. The third is high-rate planar events: deformation waves in a thin impacted target, microsecond fracture and in-plane vibration modes, where one fast camera avoids synchronising several.

<a id="english-section-5"></a>

## Where stereo costs hide

| Cost item | Single camera | Stereo |
|---|---|---|
| Synchronisation | Not needed | Trigger, frame sync |
| Calibration | Intrinsics, scale | Stereo target, full parameters |
| Computing, storage | One image stream | Multi-stream matching |
| Training | Simple | More steps |

Stereo costs more than one extra camera. Two or more cameras need frame sync; stereo calibration needs a target through the volume, and a new field or lens means redoing it; multiple image streams multiply matching, reconstruction and storage; staff must learn stereo geometry and mismatch symptoms. These costs thin out across long projects and stand out in one-off tests.

<a id="english-section-6"></a>

## Budget, schedule and training

| Account | Single camera | Stereo |
|---|---|---|
| Hardware | One camera, lens | Two or more, sync |
| Learning curve | Gentle | Stereo geometry needed |
| Fits | Short, screening, teaching | Long, critical cases |

The single-camera edge sits in three places: less hardware, faster setup, gentler learning. Calibration is mostly intrinsics and a scale factor, quick to repeat, and one image stream runs on ordinary workstations. Stereo takes longer on all three counts and pays back in 3D quantities. For a few-week project or a team new to stereo, one camera is steadier.

<a id="english-section-7"></a>

## Checklist: three conditions before choosing 3D

| Condition | Enough for 2D | Otherwise |
|---|---|---|
| Object stays planar | Throughout loading | Bending, buckling, curves |
| Out-of-plane far below distance | Negligible in pilot | Comparable to distance |
| In-plane outputs only | No W, no full tensor | W or 3D strain needed |

Three hard conditions decide. First, the object stays planar: plates, films and thin sheets satisfy it; curved parts and compressed thin walls do not. Second, out-of-plane motion stays far below working distance, maximum W negligible, the source line near the 1% level. Third, only in-plane quantities are reported: no W, no εzz, εxz or εyz. All three hold, one camera is sound; any one fails, especially the second, think stereo.

<a id="english-section-8"></a>

## Do not use mainstream as a reason

3D-DIC became mainstream for good reasons: real deformation is mostly three-dimensional. Mainstream describes a trend, not every test. Treating it as a reason has three holes: mistaking general capability for a required one, buying W and six components to read in-plane strain; underestimating calibration and sync work; ignoring the object, since stereo on a film tension test adds data, not accuracy. In planar scenes, one camera's accuracy, speed and cost remain advantages.

<a id="english-section-9"></a>

## Boundaries: where saving backfires

Saving cost has its occasions, and saving in the wrong place is expensive. A compressed thin wall shows normal-looking in-plane strain, then a sudden overall drop once arching begins; one camera sees a flattened projection, so critical load and failure site drift. A curved part has uneven depth from the first frame, so 2D measures a curved skin flattened. Thermal, impact or asymmetric loads steer deformation off-plane. To validate 3D simulations or judge out-of-plane instability, single-camera data is incomplete.

<a id="english-section-10"></a>

## Signals that it is time to upgrade

In-plane strain falling overall mid-load with a symmetric pattern suggests arching; a load curve turning down suggests buckling; grip motion trending against the centre suggests lift or slip; repeated runs giving very different maps, or a gap to theory growing with load, points to out-of-plane contamination. If the goal changes to W or the full tensor, switch to stereo, writing trigger conditions into the plan.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Check planar condition

Draw load path and geometry; judge whether loading stays planar; measure maximum W against distance in a pilot.

### 2. List required outputs

State whether in-plane strain, W, the full tensor or failure sites are needed; mark must-haves.

### 3. Weigh cost, schedule

Put hardware, sync, calibration, computing and training on one sheet against duration and experience.

### 4. Choose by checklist

Pick one camera if all three hold; otherwise stereo, recording reasons and outputs in the plan.

### 5. Leave upgrade path

Write upgrade signals and a recheck plan; keep raw images and calibration records.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

At XTDIC, single-camera and stereo modes sit side by side: check whether the object stays planar before spending. Single-camera mode returns in-plane U, V and εxx, εyy, εxy with intrinsics and scale calibration, fitting thin sheets, in-plane thermal strain and planar high-rate events. Stereo adds U, V, W and a six-component tensor for arching, buckling and curved parts. Conditions: the single-camera route needs planarity, a normal axis, even lighting and usable speckle; stereo needs the deforming zone inside the calibrated volume. When out-of-plane motion stays near the 1% level of working distance and the report asks only in-plane quantities, stereo is over-configuration and its costs do not pay off; when parts arch, buckle or start curved, saving on 2D just moves the cost.

<a id="english-section-13"></a>

## Frequently asked questions

### Is one camera reliable for thin-sheet tension?

Yes, when the sheet is thin, loading stays planar, out-of-plane motion is negligible against distance, and view and speckle are sound.

### Does stereo require two identical high-end cameras?

Not identical top models, but resolution, frame rate and lenses must match, and sync and calibration must be shared. Save on computing, not sync.

### With budget for one setup, what is safer?

Read the object first: strictly planar with in-plane outputs, one camera with sound calibration and speckle; arching, buckling or curved parts, cut cases before cutting stereo.

<a id="english-section-14"></a>

## Conclusion

3D-DIC is a general tool, not a required item for every test. Ask whether the object stays planar, how large out-of-plane motion is and which quantities the report needs, then talk budget. All three conditions met, one camera is faster and cheaper; one missed, do not force the saving.

<a id="english-section-15"></a>

## References

[Application limits of 2D-DIC and complementarity of 3D-DIC](https://www.xtop3d.com/faqdetail/dicjshb.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
