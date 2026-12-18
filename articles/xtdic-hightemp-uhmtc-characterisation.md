# UHTC、MMC 与陶瓷基复合材料：极端高温下测什么、读不出什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 新材料表征在极端高温下要测的是断裂韧性、热冲击抗力与裂纹尖端张开位移。本文按 1500 ℃ 以上、1600 ℃ 三点弯曲与轮机部件微动磨损三档，讲测什么、怎么读、读不出什么。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [新材料表征的测量问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [1500 ℃ 以上的断裂韧性与热冲击抗力](#chinese-section-4)
- [1600 ℃ 三点弯曲与 CTOD](#chinese-section-5)
- [轮机部件微动磨损](#chinese-section-6)
- [三类对象的数据差异](#chinese-section-7)
- [从读数到材料判据](#chinese-section-8)
- [读不出的部分](#chinese-section-9)
- [试验设计的取舍](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

极端高温下的新材料表征要测的量本身就不好直接读：断裂韧性、热冲击抗力、氧化行为都要靠位移与载荷曲线换算，裂纹尖端张开位移（CTOD）与断裂能也是从三点弯曲的位移场里提取出来的。可读的部分是明确的：超高温陶瓷（UHTC）与金属基复合材料（MMC）在 1500 ℃ 以上测断裂韧性、热冲击抗力与氧化行为；某碳化硅（SiC）纤维增强陶瓷基复合材料在 1600 ℃ 三点弯曲下测 CTOD 与断裂能；燃气轮机与蒸汽轮机关键部件则测螺栓预紧力松弛、转子热变形与叶片-轮盘榫连接微动磨损。读不出的部分同样明确：材料内部状态、氧化层厚度演化、裂纹尖端在厚度方向上的形状，都不在表面散斑承载的信息里。把可读与不可读先分清，再谈配置，结论会稳很多。

<a id="chinese-section-2"></a>

## 新材料表征的测量问题

三类对象的测量难点不在同一个地方。UHTC 与 MMC 的难点是温度档位高、试样小、破坏过程短；陶瓷基复合材料的难点是裂纹路径复杂；轮机部件的难点是试样形态与工况耦合。

| 对象 | 典型试验 | 测量难点 |
|---|---|---|
| 超高温陶瓷（UHTC） | 1500 ℃ 以上断裂韧性、热冲击抗力 | 温度档位高、破坏过程短 |
| 金属基复合材料（MMC） | 1500 ℃ 以上性能与氧化行为 | 增强相与基体变形不协调 |
| SiC 纤维增强陶瓷基复合材料 | 1600 ℃ 三点弯曲 | 裂纹路径复杂、多条裂纹 |
| 轮机关键部件 | 螺栓、榫连接等 | 试样形态与工况耦合 |

把难点分开看的意义在于：高温档位的方案解决的是「能不能成像」，而裂纹路径与试样形态的问题要靠视场、帧率与散斑尺寸来应对，两者不能互相替代。试样小的时候视场可以收窄，但空间分辨率要相应提高；试样形态复杂的时候光路布置本身就成了限制条件。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 高温档位下图案存活 | 陶瓷基散斑或刻蚀图案 | 1500 ℃ 以上稳定 |
| 裂纹尖端可分辨 | 合适的视场与散斑尺寸 | CTOD 可提取 |
| 短时破坏过程可捕捉 | 连续高速采集 | 裂纹萌生与扩展可见 |
| 强辐射下纹理可见 | 窄带滤光匹配照明波长 | 信噪比提升 |
| 设备在炉膛附近存活 | 耐高温视窗与冷却防护 | 安全距离成像 |

读这张表时先问「这一条在当前试验里是否成立」，成立才谈配置。

<a id="chinese-section-4"></a>

## 1500 ℃ 以上的断裂韧性与热冲击抗力

| 要测的量 | 怎么得到 | 备注 |
|---|---|---|
| 断裂韧性 | 由载荷与位移曲线换算 | 不是直接读数 |
| 热冲击抗力 | 由急冷急热后的损伤状态评估 | 依赖损伤判据 |
| 氧化行为 | 由质量与表面状态观察 | 表面散斑之外的量 |
| 全场应变分布 | DIC 直接给出 | 为上述换算提供输入 |

超高温陶瓷与金属基复合材料在 1500 ℃ 以上要测断裂韧性、热冲击抗力与氧化行为。这三项里只有全场应变分布是 DIC 直接给出的，断裂韧性与热冲击抗力都要经过换算，换算所依赖的假设同样会进到结果里。氧化行为更特殊，它主要表现为质量变化与表面状态变化，与散斑承载的位移信息不是一回事，需要另行观察。温度档位本身也会影响读数：同一材料在 1500 ℃ 以上与常温下的变形机制不同，得到的韧性值不能互相参照。

<a id="chinese-section-5"></a>

## 1600 ℃ 三点弯曲与 CTOD

| 项目 | 条件或内容 |
|---|---|
| 材料 | 某 SiC 纤维增强陶瓷基复合材料 |
| 试验方式 | 三点弯曲 |
| 温度 | 1600 ℃ |
| 提取的量 | 裂纹尖端张开位移（CTOD）、断裂能 |

某碳化硅纤维增强陶瓷基复合材料在 1600 ℃ 三点弯曲下测裂纹尖端张开位移（CTOD）与断裂能。CTOD 是一个局部量，定义在裂纹尖端附近，因此对成像分辨率与散斑尺寸的要求高于整体应变测量：视场选大了，尖端区域的细节就丢了；视场选小了，又看不到裂纹整体的扩展路径。三点弯曲的加载方式还会带来一个实际约束——支承辊与加载辊附近同样处在高温区，光路布置要避开它们。陶瓷基复合材料的裂纹往往不止一条，主裂纹与分支裂纹同时存在，提取 CTOD 时要先明确读的是哪一条。

<a id="chinese-section-6"></a>

## 轮机部件微动磨损

| 观察对象 | 试验内容 | 读到的信息 |
|---|---|---|
| 高温螺栓 | 预紧力松弛 | 随时间的预紧力变化 |
| 转子 | 热变形 | 整体与局部变形分布 |
| 叶片-轮盘榫连接 | 微动磨损 | 接触界面的相对位移 |
| 上述三类 | 服役温度下 | 变形与磨损的耦合 |

燃气轮机与蒸汽轮机关键部件测的是高温螺栓预紧力松弛、转子热变形、叶片-轮盘榫连接微动磨损。榫连接的微动磨损尤其值得说：它发生在接触界面，测到的是界面两侧的相对位移，而不是界面本身的磨损量。相对位移是磨损的驱动条件，不等于磨损结果。螺栓预紧力松弛是另一个容易误读的对象：测到的是螺栓与被连接件的变形，松弛量要结合预紧力模型换算，同样不是直接读数。

<a id="chinese-section-7"></a>

## 三类对象的数据差异

| 维度 | UHTC 与 MMC | 陶瓷基复合材料 | 轮机部件 |
|---|---|---|---|
| 主要读数 | 应变分布、换算量 | CTOD、断裂能 | 变形、相对位移 |
| 时间尺度 | 破坏过程短 | 加载过程 | 长时服役 |
| 关注区域 | 标距段整体 | 裂纹尖端局部 | 接触界面 |
| 数据性质 | 材料级 | 材料级 | 部件级 |

三类对象的数据不能直接横向比较。UHTC 与 MMC 的读数是材料级的性能指标，轮机部件的读数是部件级的服役响应，陶瓷基复合材料介于两者之间：测的是材料，但读的是裂纹这一局部过程。材料级数据可以拿来做选材对比，部件级数据只能说明这一件在当前工况下的响应，两者的外推范围完全不同。

<a id="chinese-section-8"></a>

## 从读数到材料判据

| 读到的现象 | 可支持的判断 | 不能直接支持 |
|---|---|---|
| 载荷位移曲线与应变分布 | 断裂过程的发展阶段 | 材料在别的温度档同样行为 |
| CTOD 随加载的变化 | 裂纹尖端的张开行为 | 裂纹在厚度方向上的形状 |
| 榫连接界面相对位移 | 存在微动条件 | 磨损量与磨损速率 |

判据这一层最容易出问题。CTOD 给出的是裂纹尖端在表面上的张开量，厚度方向上的裂纹形状不在读数里；相对位移给出的是微动条件，不是磨损结果。把这两条写清楚，结论才站得住。

<a id="chinese-section-9"></a>

## 读不出的部分

DIC 在这些试验里给出的是表面散斑承载的位移与应变。材料内部状态、孔洞演化、界面深处的脱粘、氧化层厚度变化都不在读数范围内。断裂韧性、热冲击抗力、断裂能都是换算量，依赖试样几何、加载方式与断裂判据的假设。温度场需要靠实时温度场映射单独获取，热膨胀引起的表观应变也要靠它分离。把这一段限制原样写进报告，比事后解释更省事。

<a id="chinese-section-10"></a>

## 试验设计的取舍

| 取舍点 | 选大一些 | 选小一些 |
|---|---|---|
| 视场 | 看到裂纹整体路径 | 看清尖端局部细节 |
| 散斑尺寸 | 图案在高温下更稳 | 空间分辨率更高 |
| 采集帧率 | 捕捉短时破坏过程 | 数据量与存储成本 |
| 成像距离 | 设备受热更少 | 视场与分辨率更好 |

这四项取舍互相牵制：视场、散斑尺寸、帧率与距离不能同时取最优。做法是先定要读的量，再反推需要哪一端——读 CTOD 就往小视场、细散斑走，读整体变形就往大视场走。取舍定下来之后再谈设备参数，顺序反了容易买回一堆用不上的配置。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定要读的量与温度档

明确要读的是整体应变、CTOD 还是相对位移，以及目标温度档位与试验方式。

### 2. 按读数定视场与散斑

据要读的量反推视场范围与散斑尺寸，用实际试样在目标温度下验证附着力与对比度。

### 3. 配防护、滤光与标定

装好耐高温视窗与冷却防护罩，配窄带滤光与匹配照明，完成标定并记录基准状态。

### 4. 采集与逐帧核查

按工况连续采集图像序列，逐帧核查对比度、对焦与裂纹区域，必要时启用热漂移补偿。

### 5. 解算与换算

解算全场位移与应变，按定义提取 CTOD 等量，与温度场数据和仿真结果对照并标出不可解读的部分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这三类对象上提供的是同一项能力：非接触地给出试样表面的全场位移与应变，为断裂韧性、热冲击抗力、CTOD 与断裂能的换算提供实验输入，并为榫连接微动这类界面问题给出相对位移。成立条件有三条：散斑在目标温度档与保温时长下保持附着力与对比度；视场、散斑尺寸与帧率与要读的量匹配；防护、滤光与标定在工况现场稳定。

边界同样要写清：只做常温性能测试时，高温档位的散斑与防护属于多余；只需整体应变时，为 CTOD 准备的小视场高分辨配置并不必要；磨损量本身只能靠其他手段测，光学链路在这类问题上并不划算。是否需要整套配置，取决于要读的量在当前试验里是否真的落在表面位移上。

<a id="chinese-section-13"></a>

## 常见问答

### 断裂韧性是 DIC 直接测出来的吗？

不是。DIC 直接给出的是表面位移与应变，断裂韧性要由载荷与位移曲线按试样几何和断裂判据换算，换算中的假设会进到结果里。

### 测 CTOD 时视场为什么不能随便选？

CTOD 定义在裂纹尖端附近，视场过大会丢掉尖端细节，视场过小又看不到裂纹整体路径。选视场要跟要读的量对应。

### 微动磨损能靠 DIC 测出磨损量吗？

不能。DIC 测到的是榫连接界面两侧的相对位移，这是微动条件而不是磨损结果，磨损量与磨损速率要另行测定。

<a id="chinese-section-14"></a>

## 结语

极端高温下的新材料表征，可读的是表面位移与应变，以及由此换算的断裂韧性、热冲击抗力、CTOD 与断裂能；读不出的是内部状态、氧化层厚度与裂纹在厚度方向上的形状。UHTC 与 MMC 在 1500 ℃ 以上、SiC 纤维增强陶瓷基复合材料在 1600 ℃ 三点弯曲下、轮机部件在服役温度下，三者测的量与读的层次都不同。把要读的量先定下来，再反推视场、散斑与帧率，比先堆配置更靠谱。

<a id="chinese-section-15"></a>

## 参考资料

[DIC高温全场应变测量系统：高温环境下应变监测应用优势？](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# UHTC, MMC and ceramic matrix composites: what can be measured at extreme temperature and what cannot

## Contents

- [Executive answer](#english-section-1)
- [Measurement questions for new materials](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Fracture toughness and thermal shock above 1500 degrees Celsius](#english-section-4)
- [Three-point bending at 1600 degrees Celsius and CTOD](#english-section-5)
- [Fretting wear in turbine components](#english-section-6)
- [How the three data sets differ](#english-section-7)
- [From readings to material criteria](#english-section-8)
- [What cannot be read](#english-section-9)
- [Test design trade-offs](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The quantities wanted at extreme temperature are mostly derived rather than read: fracture toughness and thermal shock resistance come from load and displacement curves, and crack tip opening displacement (CTOD) and fracture energy are extracted from a three-point bending field. What DIC reads directly is surface displacement and strain.

<a id="english-section-2"></a>

## Measurement questions for new materials

The difficulty sits in different places for the three objects. For ultra-high temperature ceramics (UHTC) and metal matrix composites (MMC) it is the temperature level and the short failure process; for ceramic matrix composites it is the crack path; for turbine components it is shape plus service condition.

| Object | Typical test | Difficulty |
|---|---|---|
| UHTC | Fracture toughness, thermal shock above 1500 degrees Celsius | High level, short failure |
| MMC | Properties and oxidation above 1500 degrees Celsius | Incompatible phase deformation |
| SiC ceramic composite | Three-point bending at 1600 degrees Celsius | Multiple crack paths |
| Turbine components | Bolts, fir-tree joints | Shape coupled with condition |

Separating the difficulties matters: the temperature level answers whether imaging is possible, while crack path and shape are answered by field, frame rate and speckle size.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Pattern survives the level | Ceramic paint or etched pattern | Stable above 1500 degrees Celsius |
| Crack tip resolvable | Suitable field and speckle size | CTOD extractable |
| Short failure captured | Continuous high-speed capture | Initiation and growth visible |
| Texture under radiation | Narrowband filter matched to illumination | Higher signal-to-noise |
| Hardware near the furnace | Heat-resistant window and cooling | Safe-distance imaging |

Read this table by asking first whether the row holds in the current test, and only then looking at the configuration.

<a id="english-section-4"></a>

## Fracture toughness and thermal shock above 1500 degrees Celsius

| Quantity wanted | How it is obtained | Note |
|---|---|---|
| Fracture toughness | Converted from load and displacement curves | Not a direct reading |
| Thermal shock resistance | Assessed from damage after rapid cooling and heating | Depends on a damage criterion |
| Oxidation behaviour | Observed from mass and surface state | Outside speckle-borne information |
| Full-field strain distribution | Given directly by DIC | Input for the conversions above |

Only the full-field strain distribution comes directly from DIC. Fracture toughness and thermal shock resistance are converted, and the conversion assumptions enter the result. Oxidation is different again, since it shows up as mass and surface state.

<a id="english-section-5"></a>

## Three-point bending at 1600 degrees Celsius and CTOD

| Item | Condition or content |
|---|---|
| Material | SiC fibre reinforced ceramic matrix composite |
| Test method | Three-point bending |
| Temperature | 1600 degrees Celsius |
| Extracted | Crack tip opening displacement (CTOD), fracture energy |

CTOD is a local quantity defined near the crack tip, so it demands more from resolution and speckle size than overall strain does. A wide field loses tip detail, while a narrow field loses the overall crack path. Three-point bending adds a constraint, because the rollers are also in the hot zone.

<a id="english-section-6"></a>

## Fretting wear in turbine components

| Observed | Test content | What is read |
|---|---|---|
| High-temperature bolts | Preload relaxation | Preload change over time |
| Rotor | Thermal deformation | Global and local deformation |
| Blade-disc fir-tree joint | Fretting wear | Relative displacement at the interface |
| All of the above | At service temperature | Deformation and wear coupled |

Fretting at the fir-tree joint deserves a note: what is measured is relative displacement across the contact interface, not the wear volume itself. Relative displacement drives wear; it is not the wear outcome.

<a id="english-section-7"></a>

## How the three data sets differ

| Dimension | UHTC and MMC | Ceramic matrix composite | Turbine components |
|---|---|---|---|
| Main reading | Strain distribution, derived quantities | CTOD, fracture energy | Deformation, relative displacement |
| Time scale | Short failure | Loading process | Long service |
| Region of interest | Whole gauge section | Local crack tip | Contact interface |
| Data level | Material | Material | Component |

The three cannot be compared side by side. UHTC and MMC readings are material-level indicators, turbine readings are component-level service responses, and the ceramic composite sits between: the specimen is a material but the reading is a local crack process.

<a id="english-section-8"></a>

## From readings to material criteria

| Observed phenomenon | What it supports | What it does not support |
|---|---|---|
| Load-displacement curve and strain field | Stages of the fracture process | Same behaviour at other temperatures |
| CTOD against load | Opening behaviour at the tip | Crack shape through the thickness |
| Interface relative displacement | Fretting conditions exist | Wear volume and wear rate |

The criterion layer is where mistakes creep in. CTOD gives the opening at the surface, not the crack shape through the thickness.

<a id="english-section-9"></a>

## What cannot be read

DIC returns displacement and strain carried by surface speckle. Internal state, pore evolution, deep debonding and oxide thickness are outside its readings. Fracture toughness, thermal shock resistance and fracture energy are converted quantities that depend on specimen geometry, loading method and fracture criteria. The temperature field must be mapped separately.

<a id="english-section-10"></a>

## Test design trade-offs

| Trade-off | Choosing larger | Choosing smaller |
|---|---|---|
| Field of view | See the whole crack path | Resolve tip detail |
| Speckle size | Pattern more stable at heat | Higher spatial resolution |
| Frame rate | Capture short failure | Lower data and storage cost |
| Imaging distance | Less heating of hardware | Better field and resolution |

The four pull against each other, so none can be optimised simultaneously. Fix the quantity to be read first, then work backwards: CTOD calls for a narrow field and fine speckle, overall deformation for a wider field.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix the quantity and the temperature level

Decide whether the reading is overall strain, CTOD or relative displacement, and fix the temperature level and test method.

### 2. Set field and speckle from the reading

Work backwards to the field and speckle size, then verify adhesion and contrast on the real specimen at temperature.

### 3. Fit protection, filtering and calibration

Install the window and cooling shroud, fit the narrowband filter and matched illumination, complete calibration and record the baseline.

### 4. Capture and check frame by frame

Capture the sequence continuously, check contrast, focus and the crack region, and enable drift compensation where needed.

### 5. Solve and convert

Solve displacement and strain, extract CTOD by definition, compare with temperature data and simulation, and mark what cannot be interpreted.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system provides the same capability across the three objects: non-contact full-field displacement and strain on the specimen surface, supplying experimental input for fracture toughness, thermal shock resistance, CTOD and fracture energy, and relative displacement for interface problems such as fretting. Three conditions apply: speckle keeps adhesion and contrast at the target level and hold time; field, speckle size and frame rate match the quantity being read; protection, filtering and calibration hold at the site.

The boundary is equally explicit: for room-temperature testing, high-level speckle and protection are redundant; when only overall strain is needed, the narrow-field setup for CTOD is unnecessary; and wear volume needs other means, so the optical chain is not worth it there.

<a id="english-section-13"></a>

## Frequently asked questions

### Is fracture toughness measured directly by DIC?

No. DIC gives surface displacement and strain, while fracture toughness is converted from load and displacement curves using specimen geometry and a fracture criterion.

### Why can the field of view not be chosen freely for CTOD?

CTOD is defined near the crack tip, so a wide field loses tip detail and a narrow field loses the overall path. The field has to match the quantity being read.

### Can DIC give the wear volume in fretting?

No. It gives relative displacement across the joint interface, which is the fretting condition rather than the wear result.

<a id="english-section-14"></a>

## Conclusion

At extreme temperature, what can be read is surface displacement and strain, plus the derived fracture toughness, thermal shock resistance, CTOD and fracture energy. What cannot be read is internal state, oxide thickness and crack shape through the thickness. UHTC and MMC above 1500 degrees Celsius, the SiC composite in three-point bending at 1600 degrees Celsius, and turbine components at service temperature differ in both quantity and level.

<a id="english-section-15"></a>

## References

[High-temperature full-field strain measurement system and its advantages](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
