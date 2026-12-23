# 薄膜、PCB、焊点与生物切片：面内测量的四个落点

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 面内测量最容易站住脚的，往往是那些天生就薄、天生就平的物件。四类试样，四种载荷，一套单相机流程。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [面内测量的共同前提](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [薄板与薄膜的拉伸、弯曲、撕裂](#chinese-section-4)
- [电路板的热变形分析](#chinese-section-5)
- [焊点与引线的循环载荷](#chinese-section-6)
- [生物组织的平面拉伸](#chinese-section-7)
- [这四类试验的布置要点](#chinese-section-8)
- [边界：一旦起拱就不再适用](#chinese-section-9)
- [四个落点的共同经验](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

面内测量最容易站住脚的，是那些天生就薄、天生就平的物件。纸张、塑料薄膜、金属箔材在拉伸、弯曲、撕裂中厚度很薄，离面位移的影响微乎其微；印刷电路板在温度循环下以面内膨胀与收缩为主；封装焊点和引线在循环载荷下，从特定视角能看到局部面内变形；皮肤、血管切片则可以做平面拉伸。四类对象的共同前提只有一条：变形老实待在物面内，离面位移极小或可以忽略。前提成立时，一台相机、一次内参与比例系数标定，就能把散斑移动换成面内位移与应变场。布置上守住正对、均匀光、合适散斑与离面控制四条，数据就站得住；试样一起拱、一翘，前提就破了，该换夹具或转三维。四个落点的价值，在于提醒选型者按对象挑工具，而不是拿工具去硬套对象。

<a id="chinese-section-2"></a>

## 面内测量的共同前提

| 条件 | 具体含义 | 对应布置 |
|---|---|---|
| 平面运动 | 变形主分量落在物面内 | 夹具与加载约束离面 |
| 离面量小 | 相对物距可忽略，约 1% 量级 | 预试验先量离面 |
| 相机正对 | 光轴垂直试样表面 | 机位与目标区对中 |
| 光照均匀 | 散斑对比稳定 | 灯位避开镜面反光 |
| 散斑合格 | 高对比、随机、尺寸合适 | 按视场与分辨率制备 |

面内测量不是把试样拍清楚就行，它先是一组力学与几何条件。被测物体在测试中要始终限制在二维平面内运动，离面位移极小或可以忽略；在此之上，相机正对、光照均匀稳定、散斑高质量才有意义。四类对象的材料、载荷和失效方式各不相同，共享的正是这组前提。前提成立时，单相机追踪散斑灰度分布在变形前后的变化，就得到面内 X、Y 位移与 εxx、εyy、εxy 应变场。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 试验对象 | 测量需求 | 配置 |
|---|---|---|
| 纸张、薄膜 | 拉伸、弯曲、撕裂应变 | 单相机、均匀照明 |
| 金属箔材 | 薄试样面内变形 | 高分辨率相机 |
| 电路板 | 温度循环面内应变 | 单相机、温控加载 |
| 焊点、引线 | 循环载荷局部变形 | 单相机、近摄镜头 |
| 皮肤、血管切片 | 平面拉伸应变 | 单相机、软夹持 |

XTDIC 用单相机模式承接这些试验，镜头与帧率按试样尺寸和载荷速度来选。采集要与加载框架或温控台对上时间，应变云图才能和载荷、温度记录一一对应。软件输出全场的 X、Y 位移与 εxx、εyy、εxy，试样表面的应变集中区、均匀区和边界效应都能直接读出来。需要更大视场或更细局部时，换镜头、调物距即可，标定跟着重做一遍。

<a id="chinese-section-4"></a>

## 薄板与薄膜的拉伸、弯曲、撕裂

| 材料 | 常见试验 | 面内关注点 |
|---|---|---|
| 纸张 | 拉伸、撕裂 | 裂口附近应变集中 |
| 塑料薄膜 | 拉伸、弯曲 | 大变形下的应变分布 |
| 金属箔材 | 拉伸、弯曲 | 薄试样均匀性与局部化 |

薄板与薄膜是 2D-DIC 最顺手的对象：厚度薄，离面位移的影响微乎其微。纸张、塑料薄膜和金属箔材在拉伸、弯曲、撕裂试验里，用一台相机就能记录全场变形。夹具和背板要把试样压平，因为一个褶皱、一个翘起的边角，就会把平面试验变成混合变形试验。做撕裂时，裂口尖端和周围区域要看细，视场和散斑尺寸都要跟着缩小。透光薄膜的散斑要薄而牢，既提供对比度，又不改变试样本来的力学行为。

<a id="chinese-section-5"></a>

## 电路板的热变形分析

| 阶段 | 观测内容 |
|---|---|
| 升温 | 面内膨胀应变 |
| 保温 | 应变随温度漂移 |
| 降温 | 收缩与残余应变 |
| 器件边界 | 局部应变集中 |

印刷电路板薄而平，是面内测量的合适对象。温度循环下，板子以面内热膨胀和收缩为主，单相机 2D-DIC 正好把这种面内热应变分布记录下来。器件、焊点和开孔会约束局部膨胀，应变往往在它们边界附近集中，这些位置是读图时的重点。夹具要让板子能自由伸缩，靠夹紧强行压平会逼出翘曲，平面前提当场失守。夹具若用平整背板或均匀支撑，板面与成像面更容易保持平行，标定结果也更稳。采集时把温度曲线与图像对齐，升温、保温、降温各阶段的应变变化才能分开看。

<a id="chinese-section-6"></a>

## 焊点与引线的循环载荷

| 对象 | 循环载荷下的关注点 |
|---|---|
| 焊点 | 局部面内变形集中 |
| 引线 | 根部与弯折处应变 |
| 视角 | 正对选定目标点 |
| 载荷记录 | 循环次数与波形 |

微电子封装里的焊点与引线，要在循环载荷下看疲劳行为，做法是从特定视角观察它们在循环载荷下的面内变形。目标很小，镜头和散斑尺寸都要匹配窄视场，景深也浅，对焦和平面性要求更高。单相机可以连续跟很多个循环，没有同步环节拖累，数据量也不大，长时间记录比较好管。读图时把循环次数、载荷波形与应变云图放在一起看，才能分辨哪一次循环开始出现局部化。若焊点区域有反光，布光角度要再调，必要时先做可移除的哑光处理，再制备散斑。

<a id="chinese-section-7"></a>

## 生物组织的平面拉伸

| 对象 | 试验形式 | 关注量 |
|---|---|---|
| 皮肤试样 | 平面拉伸 | 面内应变分布 |
| 血管切片 | 平面拉伸 | 局部变形与均匀性 |
| 夹持 | 软夹持减少损伤 | 边界效应 |

皮肤、血管切片这类生物组织，常做平面拉伸试验。组织软、模量低，载荷小，夹持要用软夹持并尽量让试样平铺在支撑面上，否则夹持边界会先破坏，测到的不是材料本身。表面散斑要薄、要牢，还要尽量不损伤试样，切片在测试中保持湿润。软组织最容易起拱或鼓出平面，所以支撑与夹持设计和光学布置一样重要。夹具边缘的应变集中要单独标记，判读时把它与材料本身的变形区分开。单相机方案简单、上手快，适合试验窗口短的生物力学课题。

<a id="chinese-section-8"></a>

## 这四类试验的布置要点

| 要点 | 做法 |
|---|---|
| 正对 | 光轴垂直试样，目标区居中 |
| 均匀光 | 两侧对称布光，避开镜面反光 |
| 散斑 | 高对比、随机、尺寸匹配视场 |
| 离面控制 | 夹具压平、背板支撑 |
| 采集 | 帧率匹配载荷，留预加载帧 |

四类试验的布置逻辑一致：相机正对，光线均匀，散斑尺寸与视场匹配，夹具把试样压平或托平。焦点要落在试样表面，不要落在夹具上，加载前留几帧作为基线。透明薄膜、软组织和反光焊点各有难点，一个怕散斑改变力学，一个怕脱水起拱，一个怕高光盖住图案。正式试验前做一次短预试验，专门看有没有起拱、边缘翘起或反光，花不了多少时间，却能决定单相机这条路走不走得通。

<a id="chinese-section-9"></a>

## 边界：一旦起拱就不再适用

这四个对象看着都平，但静止时平，不等于加载后还平。薄膜受压会起皱，电路板在器件和夹具的夹击下会翘，夹具不牢会让箔材边缘抬起，软组织在夹持压力下会鼓出平面。起拱一开始，离面位移就增大，投影变化混进面内应变，多测几遍取平均也压不下去。此时要么停下来改夹具、加背板，要么转三维系统；继续用单相机，只会得到一张看似完整、实则带系统误差的云图。若试验必须经历起拱阶段，就把这一段排除在面内测量窗口之外，或直接换立体系统。

<a id="chinese-section-10"></a>

## 四个落点的共同经验

四个对象、四种载荷，踩的坑却很像。第一条经验是挑对象：优先选本身平坦、加载方式又不容易逼出离面的试样，把夹具当成测量系统的一部分来设计。第二条是尺度对齐：散斑、镜头和视场要跟变形区的大小相配，焊点和小裂口不能用大视场的参数去凑。第三条是尽早、诚实地量离面量，预试验里看一眼比事后争论有用。前提守住，单相机省时省力；前提破了还硬用，只会把误差包装成结论。预试验还能顺便定下视场与曝光，正式采集时少走一轮返工。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认试样的平面性

看厚度、支撑方式和加载方向，判断试样在整个载荷范围内能不能保持平铺。

### 2. 设计夹具与加载

用平背板、软夹持或自由伸缩的工装，避免夹紧力和载荷把试样逼出平面。

### 3. 按视场制备散斑

让散斑尺寸匹配视场与分辨率，在纸、薄膜、电路板、焊点或组织表面制备，不改变试样力学。

### 4. 正对布置与布光

把变形区放在画面中心，光轴保持垂直，两侧对称布光，避开镜面反光盖住散斑。

### 5. 采集并检查离面征兆

拍下基线帧与加载帧，对齐载荷或温度记录，发现边缘翘起或起拱就停下来处理。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

四类薄而平的试样，在 XTDIC 里走的是同一条单相机流程：一台相机和一套软件，把表面变形测成面内位移场与应变场。成立条件包括试样加载中保持平面、离面量远小于物距、相机正对、光照与散斑合格。边界也直白：起拱、起皱、热翘曲，或者需要离面位移与完整应变张量时，单相机模式就不够用了。反向判断同样要讲：给控制良好的薄膜试验配立体系统属于配置过剩；反过来，明知电路板受热会翘还硬用 2D，省下的投入抵不过返工，并不划算。四类试验的配置不必求多，相机、镜头、标定板和合适工装就够。

<a id="chinese-section-13"></a>

## 常见问答

### 这四类对象为什么都适合单相机？

它们都薄或平，变形主分量在平面内：薄膜和箔材靠厚度，电路板靠形状，焊点靠选定视角，组织靠支撑。前提在，面内数据就站得住。

### 透明薄膜和软组织怎么做散斑？

用薄而可移除的涂层或细粉提供对比度，尽量不改变力学；软组织还要选温和、无害的制备方式，并在试验中保持湿润。

### 电路板测到一半开始翘，怎么办？

先停下来改夹具或让板子更自由地伸缩。如果翘曲本身就是研究对象，就该转三维，因为此时面内读数已经混进投影误差。

<a id="chinese-section-14"></a>

## 结语

四个落点讲的是同一件事：2D-DIC 的价值来自对象与方法的匹配，而不是把标准放低。薄膜、电路板、焊点和组织切片都把变形留在离平面很近的位置，一台相机足以给出面内位移与应变，布置也轻。起拱或翘曲一出现，前提就没了；修好夹具，或者换立体系统，比硬撑更体面。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 测量系统在特定场景下的应用优势](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Films, boards, solder joints and tissue slices: four landing points for in-plane measurement

## Contents

- [Executive answer](#english-section-1)
- [Shared premise of in-plane measurement](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Tension, bending and tearing of sheets and films](#english-section-4)
- [Thermal deformation of circuit boards](#english-section-5)
- [Cyclic loads on solder joints and leads](#english-section-6)
- [Planar tension of biological tissue](#english-section-7)
- [Layout points for these four tests](#english-section-8)
- [Boundary: once it arches, it no longer applies](#english-section-9)
- [Common lessons from four cases](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

In-plane measurement stands firmest on objects that are thin and flat by nature. Paper, plastic films and metal foils are tested in tension, bending or tearing, where out-of-plane motion barely matters. Printed circuit boards expand and shrink in plane under thermal cycling, solder joints and leads show local cyclic deformation from a chosen view, and skin or vessel slices can be stretched in plane. One camera covers all four while the object stays planar. Once it arches or warps, the reading mixes in projection error, and stereo becomes the honest choice.

<a id="english-section-2"></a>

## Shared premise of in-plane measurement

| Condition | Meaning | Layout response |
|---|---|---|
| Planar motion | Deformation in plane | Fixture limits motion |
| Small out-of-plane | Negligible against distance, 1% | Check motion first |
| Normal camera | Axis perpendicular to surface | Centre on zone |
| Even light | Stable speckle contrast | Avoid glare |
| Good speckle | Contrast, randomness, size | Match the field |

In-plane measurement starts with geometric conditions, not a sharp image. The object stays in a plane while loading, and out-of-plane displacement is negligible against working distance. Camera, lighting and speckle then follow. The four cases differ in material and load, yet share this premise; where it holds, one camera turns speckle motion into in-plane strain.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Object | Measurement need | Configuration |
|---|---|---|
| Paper, film | Tension, bending, tearing | One camera, even light |
| Metal foil | Thin-specimen deformation | High-resolution camera |
| Circuit board | Thermal-cycling strain | One camera, thermal stage |
| Solder joint, lead | Local cyclic deformation | One camera, close lens |
| Skin, vessel slice | Planar tension | One camera, soft grips |

XTDIC runs these tests in single-camera mode, choosing lens and frame rate by specimen and load speed. Acquisition syncs with the loading frame or thermal stage, aligning strain maps with records. Software returns X, Y displacement and εxx, εyy, εxy.

<a id="english-section-4"></a>

## Tension, bending and tearing of sheets and films

| Material | Typical test | In-plane focus |
|---|---|---|
| Paper | Tension, tearing | Strain near crack tip |
| Plastic film | Tension, bending | Large-deformation distribution |
| Metal foil | Tension, bending | Uniformity, localisation |

Thin sheets and films suit 2D-DIC: thickness is small, so out-of-plane movement barely matters. Paper, plastic films and metal foils are pulled, bent and torn while one camera records the full field. Grips and backing plates keep the specimen flat, since a wrinkle turns a planar test into a mixed one.

<a id="english-section-5"></a>

## Thermal deformation of circuit boards

| Stage | Observed quantity |
|---|---|
| Heating | In-plane expansion strain |
| Holding | Strain drift with temperature |
| Cooling | Shrink and residual strain |
| Component boundary | Local strain concentration |

Printed circuit boards are thin and mostly flat, good candidates for in-plane measurement. Under temperature cycling the board expands and shrinks in plane, and single-camera 2D-DIC maps the thermal strain distribution. Components and joints constrain expansion, so strain concentrates near their boundaries. Fixtures should let the board expand freely; clamping it flat breaks the premise.

<a id="english-section-6"></a>

## Cyclic loads on solder joints and leads

| Object | Focus under cyclic load |
|---|---|
| Solder joint | Local in-plane strain |
| Lead | Strain at root and bend |
| View | Square to the chosen points |
| Load record | Cycle count and waveform |

Solder joints and leads in microelectronic packages are checked under cyclic loading, watched from a specific view that keeps the target square to the camera. Targets are small, so lens and speckle size must match a narrow field. One camera follows many cycles without synchronisation overhead, and modest data keeps records manageable.

<a id="english-section-7"></a>

## Planar tension of biological tissue

| Specimen | Test form | Focus |
|---|---|---|
| Skin sample | Planar tension | In-plane strain field |
| Vessel slice | Planar tension | Local deformation, uniformity |
| Gripping | Soft grips | Edge effects |

Skin and vessel slices are tested in planar tension, with soft grips and small loads because the tissue is compliant. The specimen sits flat on a support, and surface speckle stays visible without damaging it. Out-of-plane motion appears easily in soft tissue, so support and grip design matter as much as optics. One camera keeps the setup simple for short test windows.

<a id="english-section-8"></a>

## Layout points for these four tests

| Point | Practice |
|---|---|
| Square view | Axis normal, zone centred |
| Even light | Symmetric lamps, glare avoided |
| Speckle | Contrast, randomness, right scale |
| Out-of-plane control | Flat fixture, backing support |
| Acquisition | Matched rate, baseline frames |

All four tests share one layout: camera square to the surface, light even from both sides, speckle sized to the field, fixtures holding the specimen flat. Focus sits on the surface rather than the fixture, and a few frames before loading give a baseline. A short pre-test watching for arching or edge lift tells you whether the single-camera route holds.

<a id="english-section-9"></a>

## Boundary: once it arches, it no longer applies

These objects look flat, but flat at rest does not mean flat under load. A film wrinkles in compression, a board bows when components and clamps fight its expansion, a weak fixture lets foil lift, and soft tissue bulges under grip pressure. Once arching starts, out-of-plane displacement grows and projection error enters the in-plane strain; averaging will not remove it. Stop, fix the fixture, or move to stereo.

<a id="english-section-10"></a>

## Common lessons from four cases

Four objects and four load types hit similar traps. Pick specimens whose planarity is inherent, and treat the fixture as part of the measurement. Match speckle, lens and field to the deforming zone. Measure out-of-plane motion early and honestly. Where the planar premise holds, one camera is efficient; where it fails, forcing 2D produces confident but wrong maps.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm specimen planarity

Check thickness, support and loading direction, and decide whether the specimen stays flat through the load range.

### 2. Design fixture and loading

Use flat backing, soft grips or free-expansion mounts so loading never forces the specimen to bow.

### 3. Prepare speckle for the field

Match speckle size to field and resolution, on paper, film, board, joint or tissue, without changing mechanics.

### 4. Set square view and even light

Centre the deforming zone, keep the axis normal, and light from both sides to avoid glare.

### 5. Acquire and watch for arching

Capture baseline and loading frames, sync load or temperature, stop if edge lift appears.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC serves these four cases with one camera and one software flow, making thin, flat specimens measurable. Conditions: the specimen stays planar under load, out-of-plane motion stays far below working distance, the camera faces the surface and light and speckle are sound. Boundaries: arching, wrinkling, thermal bowing or a need for W and full tensor components go beyond this mode. A stereo rig on a well-behaved film test is over-configuration, while forcing 2D on a board that bows under heat is poor value dressed as savings.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do these four objects suit one camera?

All are thin or flat and deform mainly in plane: films by thickness, boards by shape, joints by chosen view, tissue by support. Where that holds, in-plane data is sound.

### How do transparent films and soft tissue get speckle?

A thin removable coating or fine powder gives contrast without changing mechanics; soft tissue needs gentle preparation kept moist.

### The board starts bowing halfway through; what then?

Stop and fix the fixture or allow freer expansion. If bowing is the behaviour of interest, switch to stereo; in-plane readings now carry projection error.

<a id="english-section-14"></a>

## Conclusion

The four landing points share one message: 2D-DIC earns its place by matching the object, not by lowering the bar. Thin sheets, circuit boards, solder joints and tissue slices keep deformation close to the plane, so one camera delivers in-plane strain. Once arching appears, fix the fixture or bring in stereo.

<a id="english-section-15"></a>

## References

[Advantages of 2D-DIC systems in specific scenarios](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
