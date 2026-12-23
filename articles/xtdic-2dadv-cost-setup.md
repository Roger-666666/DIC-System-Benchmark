# 单相机、单标定：2D-DIC 的成本账与部署节奏

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 只算相机单价，这笔账很容易算偏。把标定、调试、算力、培训与换试样时间放进来，2D-DIC 的投入产出才看得清。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [一套 2D 系统由什么组成](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [硬件投入与维护](#chinese-section-4)
- [标定为什么更简单](#chinese-section-5)
- [数据处理与实时性](#chinese-section-6)
- [换试样与换场景的节奏](#chinese-section-7)
- [上手门槛与人员培训](#chinese-section-8)
- [边界：省下来的代价](#chinese-section-9)
- [什么时候这笔账才划算](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

算 2D-DIC 的账，不能只盯着相机单价，标定、调试、算力、培训和换试样的时间都要一起放进来。系统本身只有一台相机、一个镜头和配套软件，没有双相机同步标定系统；标定主要确定相机内参与比例系数，搭建和调试都短。二维图像计算量小，普通计算机就能处理，初步结果甚至近实时结果出得快；换试样、换场景时重来一遍也不费事，新人上手门槛低。省下的部分也有明确代价：被测面一起拱离面，读数就失真；离面位移与完整应变张量拿不出来；立体标定的成果也没法沿用。所以这笔账划不划算，取决于变形是否老实待在平面里。平面试验、频繁换样、预算与人员都紧的团队，用单相机是合适的；对象会弯曲、会扭转，省下的钱迟早以返工的形式还回去。

<a id="chinese-section-2"></a>

## 一套 2D 系统由什么组成

| 组成 | 作用 |
|---|---|
| 相机 | 拍摄散斑图，选帧率与分辨率 |
| 镜头 | 定视场、物距与成像质量 |
| 软件 | 标定、匹配、解算与出图 |
| 标定板 | 确定内参与比例系数 |
| 照明 | 均匀稳定，维持散斑对比 |

一套 2D 系统的主体很简单：一台相机、一个镜头、配套采集与解算软件。标定只用一块标定板，确定相机内参与比例系数，没有第二台相机，也就没有同步触发与立体标定的环节。相机按分辨率与帧率分档，看细微应变用高分辨率，拆瞬态过程用高帧率；镜头焦距与物距一起决定视场大小。照明、支架和散斑制备属于现场条件，按试样和视场来配。设备少，连接少，出问题的环节也跟着少，这是后面所有成本与节奏优势的源头。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 输出 |
|---|---|---|
| 面内位移 | 单相机、镜头正对 | X、Y 位移场 |
| 面内应变 | 同一套图像解算 | εxx、εyy、εxy |
| 薄材快速比对 | 中高分辨率相机 | 表面应变云图 |
| 瞬态平面过程 | 高帧率相机 | 逐帧变形 |
| 频繁换试样 | 快装支架与标定板 | 快速重新部署 |

XTDIC 用单相机模式覆盖这些需求，同时保留立体模式作为升级路径。标定、匹配、解算与出图都在同一套软件里完成，平面试验不必另外拼一套工具链。相机分辨率与帧率按试样尺寸和过程速度来选，不按相机数量来选；需求稳定在面内，配置就停在单相机这一档。若后续要升级立体模式，增加的是一台相机、同步装置与立体标定，前期在散斑和工装上的投入不会浪费。

<a id="chinese-section-4"></a>

## 硬件投入与维护

| 项目 | 2D 的做法 | 结果 |
|---|---|---|
| 相机数量 | 一台 | 采购与维护压力小 |
| 同步触发 | 不需要双相机同步 | 连线与故障点少 |
| 机位与空间 | 单机位占用小 | 现场布置灵活 |
| 维护 | 一台机身、简单标定件 | 校验与保管省事 |
| 升级 | 软件切到立体模式 | 按需扩展 |

硬件投入与维护低于三维方案，理由很直接：没有第二台相机，没有同步触发装置，也没有多台相机之间的标定系统需要长期保持稳定。一台机身配一个镜头和一块标定板，存放、检查、搬动都简单。省下来的经费与台面空间可以投到加载框架、试样制备或更多试验工况上，这些在常规测试里往往比多一台相机更管用。三维系统多一台相机，就多一路触发、一路存储和一套双机位置关系要维护，任一环节松动都会影响同步质量；单相机没有这类隐性工作量，日常校验也轻。

<a id="chinese-section-5"></a>

## 标定为什么更简单

| 步骤 | 内容 |
|---|---|
| 内参标定 | 焦距、主点、畸变 |
| 比例系数 | 像素与实际尺寸换算 |
| 标定板摆放 | 覆盖视场、对准工作面 |
| 复核 | 已知尺寸复测偏差 |

标定之所以更简单，是因为清单短：相机内参加上一个把像素换算成实际长度的比例系数。没有两台相机之间的相对位置要解，也没有两台相机之间的重叠视场要对齐。相机固定不动时，标定结果可以在同一平面的多件试样上沿用；移过机位，重做内参与比例系数也只要很短一遍。标定板摆位要覆盖整个视场，边角精度才不会悄悄掉下去。立体标定除了各自的内参，还要解两台相机之间的旋转与平移，标定板得在公共区域里摆出足够姿态；单相机省掉的正是这一整段。

<a id="chinese-section-6"></a>

## 数据处理与实时性

| 环节 | 特点 |
|---|---|
| 图像 | 二维灰度图，数据量小 |
| 匹配 | 面内亚像素追踪 |
| 解算 | 位移求导得应变 |
| 计算机 | 普通工作站可跑 |
| 输出 | 初步结果快，可近实时 |

进入解算链路的只有二维图像，所以计算量小、处理速度快，对计算机硬件的要求也不高。初步结果，很多情况下连近实时结果，都能在试验仍进行时给出，方便尽早发现坏帧或异常工况。高帧率采集仍会带来存储与传输压力，近实时解算也别理解成每一帧都能立刻出完整云图，节奏要和采集帧率、图像分辨率一起权衡。对需要边加载边看结果的试验，这种节奏很实用：应变集中区一出现就能调整加载或补拍，不必等整段数据拷完再处理。

<a id="chinese-section-7"></a>

## 换试样与换场景的节奏

| 变化 | 单相机的做法 |
|---|---|
| 更换试样 | 重新对焦、重做散斑 |
| 机位不动 | 标定结果可沿用 |
| 更换视场 | 移机后重做内参与比例 |
| 重新布光 | 按反光调整角度 |
| 批量试验 | 一台设备轮转快 |

搭建与调试时间短，在试样或场景经常更换时最能体现价值。一堂课可以轮换多件试片，一个实验室也能从一批平面试样切到另一批，不必重新搭一套立体机位。前提是管理到位：相机固定后做位置标记，动过就重标。移动相机或更换镜头都会让比例系数失效，一份简单的机位记录能挡掉不少无声的误差。

<a id="chinese-section-8"></a>

## 上手门槛与人员培训

| 能力 | 要学什么 |
|---|---|
| 散斑与光照 | 对比度、均匀性、反光 |
| 标定 | 标定板摆位、残差查看 |
| 采集 | 帧率与曝光设置 |
| 解算 | 读位移与应变云图 |
| 判读 | 识别平面前提的边界 |

学习曲线平缓，新人在简短培训后就能独立跑完一轮平面试验，软件流程也不长。培训不该停在按钮操作上，最值钱的一课是边界：看得出起拱、反光、散斑质量差这些征兆，知道先停下来改布置，而不是硬把一张云图当结论交出去。团队里只要有一两个人真正理解平面前提，其余成员按流程执行就不容易出大错。

<a id="chinese-section-9"></a>

## 边界：省下来的代价

省掉相机与同步，代价会以另一种方式出现。被测面一旦离面，透视误差就混进面内读数，取平均压不下去；起拱、受热翘起、冲击回弹都会让结果不可信。单个视角也给不出离面位移 W 与 εzz、εxz、εyz，厚度方向和平面外行为始终是空白。立体标定的成果同样不能沿用，日后升级意味着新硬件、新标定和新坐标约定。便宜的平面系统撑不起三维问题，越早承认这条边界，越省返工。另一个常被低估的代价是视角单一：试样侧面、背面以及被夹具遮住的区域都没有数据，想靠单相机拼出完整变形场并不现实。

<a id="chinese-section-10"></a>

## 什么时候这笔账才划算

这笔账划算，要同时满足几条：变形留在平面内，离面量远小于物距，只需要面内位移与面内应变，试样或场景更换频繁。预算紧、人手少、以教学或短周期比对为主的团队，正好落在这一档。一旦出现弯曲、屈曲、扭转或初始曲率，或者数据要拿去校对三维仿真，这笔账就不划算了。还有一种常被忽略的情况：薄片本身很平，夹具却让它受力起拱，此时单相机已经越界。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出要测的量与对象

写清需要哪几个位移与应变分量、试样多久换一次、加载中会不会离面，据此判断是否用单相机。

### 2. 配齐单相机硬件

按精度与速度选相机分辨率、帧率，按视场配镜头，备好软件、标定板、支架与照明。

### 3. 标定并记录机位

用标定板确定内参与比例系数，记下相机位置、物距与视场，锁定支架防止碰动。

### 4. 建立换试样流程

规定散斑制备、对焦、光照检查的步骤，明确移机或换镜头后必须重新标定。

### 5. 按批次复核精度

对重复试样和已知尺寸做比对，留意离面征兆，把每次布置变化记进试验记录。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

入门成本能压下来，靠的是 XTDIC 的单相机模式，软件栈并不因此拆成两套。成立条件很明确：被测面保持平面，离面量远小于物距，相机正对，且只需要 X、Y 位移与 εxx、εyy、εxy 面内应变。边界一侧也摆明：弯曲、屈曲、初始曲率或完整应变张量，都超出单相机的能力范围。这笔账并非总向着省钱的一边：给严格平面试验配立体系统属于配置过剩；反过来，明知试件会起拱还只留一台相机，省下的预算最后会变成返工，同样不划算。对教学实验室，这套模式让更多学生能轮流上手；对中小企业，它把光学全场测量的第一次尝试压到可接受的投入，但前提仍是场景守住平面。

<a id="chinese-section-13"></a>

## 常见问答

### 单相机系统便宜，是不是意味着精度也低？

不能这么推。面内精度取决于散斑、光照、标定和平面性，这几条守住，面内分量就站得住；它失守是在离面运动进来之后。

### 一次标定能管多久？

只要相机、镜头、支架和物距不变，试样又在同一平面内，标定结果就能继续用。移过机位，内参与比例系数都要重做。

### 团队已经有立体系统，还需要单相机模式吗？

需要。平面试样批量快筛、教学演示都可以用它，立体系统去处理曲面和弯曲工况，两台设备分工比抢一台更顺。

<a id="chinese-section-14"></a>

## 结语

2D-DIC 的账目好读：设备少、搭建短、算力轻、培训易，代价也列得明白。变形老实待在平面里、试验计划又经常换的时候，这是一笔合适的买卖。等试件开始弯曲，或者问题本身变成三维，省下的成本就会以返工的形式回来。先把对象和输出量想清楚，再决定这笔钱花在一台相机上还是两台相机上。

<a id="chinese-section-15"></a>

## 参考资料

[2D-DIC 测量系统在特定场景下的应用优势](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# One camera, one calibration: the cost ledger and deployment pace of 2D-DIC

## Contents

- [Executive answer](#english-section-1)
- [What a 2D system consists of](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Hardware investment and maintenance](#english-section-4)
- [Why calibration is simpler](#english-section-5)
- [Data processing and real-time behaviour](#english-section-6)
- [Changing specimens and scenes](#english-section-7)
- [Entry threshold and staff training](#english-section-8)
- [Boundary: the price of saving](#english-section-9)
- [When the balance works out](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Counting the cost of 2D-DIC means more than the camera price; calibration, debugging, computing and training belong in the ledger. A system is one camera, one lens and software, with no multi-camera sync calibration system. Calibration covers intrinsics and a scale factor, and two-dimensional images keep computing light enough for near real-time results. The saving has a price: once the surface leaves the plane, readings distort, out-of-plane quantities disappear and stereo calibration work cannot be shared. The balance works for planar, fast-changing, budget-limited work; bending or buckling calls for stereo.

<a id="english-section-2"></a>

## What a 2D system consists of

| Part | Role |
|---|---|
| Camera | Captures speckle images |
| Lens | Sets field and distance |
| Software | Calibration, matching, solving |
| Calibration target | Intrinsics and scale factor |
| Lighting | Even, steady illumination |

The core of a 2D system is simple: one camera, one lens and acquisition and solving software. Calibration needs only a target that fixes camera intrinsics and a scale factor; with no second camera, there is no sync trigger and no stereo calibration. Lighting, mounting and speckle preparation depend on specimen and field. Fewer devices also mean fewer failure points.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Output |
|---|---|---|
| In-plane displacement | One camera, lens | X, Y fields |
| In-plane strain | Same image set | εxx, εyy, εxy |
| Fast sheet comparison | Medium-to-high resolution | Surface strain maps |
| Transient planar process | High-frame-rate camera | Frame-by-frame deformation |
| Frequent specimen change | Quick mount, target | Fast redeployment |

XTDIC covers these needs in single-camera mode and keeps stereo as an upgrade path. One software stack handles calibration, matching, solving and maps. Camera resolution and frame rate follow specimen size and process speed, not camera count.

<a id="english-section-4"></a>

## Hardware investment and maintenance

| Item | 2D practice | Result |
|---|---|---|
| Camera count | One camera | Lighter purchase, upkeep |
| Sync trigger | Not required | Fewer cables, faults |
| Mount and space | Single station | Flexible placement |
| Maintenance | One body, simple target | Easier checks, storage |
| Upgrade | Software stereo mode | Expand when needed |

Hardware outlay and maintenance sit below stereo because there is no second camera, no synchronisation unit and no multi-camera calibration system to keep stable. One body with one lens and a target is easy to store, check and move. Money and bench space saved can go to loading frames, specimen preparation or more tests.

<a id="english-section-5"></a>

## Why calibration is simpler

| Step | Content |
|---|---|
| Camera intrinsics | Focal length, principal point, distortion |
| Scale factor | Pixels to physical size |
| Target placement | Cover field, align with surface |
| Check | Re-measure known dimension |

Calibration is simpler because the list is short: camera intrinsics plus a scale factor that converts pixels into physical length. There is no relative pose between two cameras to solve and no overlapping stereo field to align. With the camera fixed, results are reused across specimens in the same plane; after a move, intrinsics and scale return in a short pass.

<a id="english-section-6"></a>

## Data processing and real-time behaviour

| Stage | Trait |
|---|---|
| Images | Two-dimensional grey-scale frames |
| Matching | In-plane subpixel tracking |
| Solving | Differentiation into strain |
| Computer | Ordinary workstation |
| Output | Fast preliminary, near real-time |

Only two-dimensional images enter the chain, so computation is small, processing is quick and the computer requirement stays modest. Preliminary and often near real-time results appear while the test runs, helping spot a bad run early. High frame rates still load storage, and near real-time solving is not instant full-field maps at every frame.

<a id="english-section-7"></a>

## Changing specimens and scenes

| Change | Single-camera routine |
|---|---|
| New specimen | Refocus, reapply speckle |
| Same position | Reuse calibration |
| New field | Move, redo intrinsics, scale |
| New lighting | Adjust angle against glare |
| Batch runs | One rig cycles quickly |

Short setup and debug time pays off most when specimens or scenes change often. A class can cycle several coupons in one session, and a lab can move between planar batches without rebuilding a stereo rig. The condition is discipline: keep the camera fixed and mark its position, or recalibrate. Moving the camera invalidates the scale factor.

<a id="english-section-8"></a>

## Entry threshold and staff training

| Skill | What to learn |
|---|---|
| Speckle and light | Contrast, evenness, glare |
| Calibration | Target placement, residuals |
| Acquisition | Frame rate, exposure |
| Solving | Reading displacement, strain maps |
| Judgement | Recognising planar limits |

The learning curve is gentle: staff can run a complete planar test after brief training, and the software flow is short. Training should not stop at pressing buttons. The most valuable lesson is the boundary, knowing the signs of out-of-plane motion, glare and poor speckle, and fixing the layout first.

<a id="english-section-9"></a>

## Boundary: the price of saving

Saving cameras and synchronisation has a price. Once the surface moves out of plane, perspective error enters the in-plane reading and cannot be averaged away; arching, warping or rebound makes the result unreliable. One view also cannot output W, εzz, εxz or εyz. Stereo calibration work does not transfer: upgrading means new hardware, new calibration and new conventions. A cheap planar setup cannot become a three-dimensional answer.

<a id="english-section-10"></a>

## When the balance works out

The balance works when deformation stays in plane, out-of-plane motion is far below working distance, only in-plane quantities are wanted, and specimens change often. Tight budgets, small teams, teaching labs and short campaigns fit. It stops working once bending, buckling, torsion or curvature enters, or when the data must feed a three-dimensional simulation.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List quantities and objects

Write down which displacement and strain components are needed, how often specimens change, and whether the part stays planar.

### 2. Assemble the single-camera set

Choose camera resolution and frame rate, match a lens to the field, prepare software, target, mount and lighting.

### 3. Calibrate and record the station

Fix intrinsics and scale factor with the target, note camera position, working distance and field, lock the mount.

### 4. Set a specimen-change routine

Define speckle preparation, focusing, lighting checks and when recalibration follows a move.

### 5. Review accuracy by batch

Compare repeated specimens and known dimensions, watch for out-of-plane signs, log each layout change.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Single-camera mode keeps XTDIC entry cost low without splitting the software stack. Conditions: the surface stays planar, out-of-plane motion is far below working distance, the camera faces the surface, and only X, Y displacement plus εxx, εyy and εxy are needed. Boundaries: bending, buckling, curvature or a full strain tensor fall outside. The balance does not always favour saving: a stereo rig on a planar test is over-configuration, while one camera on a part that will arch is a false economy ending in rework.

<a id="english-section-13"></a>

## Frequently asked questions

### A cheaper single-camera system means lower accuracy?

Not by itself. In-plane accuracy depends on speckle, light, calibration and planarity; where those hold, in-plane components are sound. It loses when out-of-plane motion enters.

### How long does one calibration last?

While camera, lens, mount and working distance stay fixed and the specimen sits in one plane. After a move, redo intrinsics and scale.

### We already own a stereo system; is single-camera mode still useful?

Yes, for fast planar batches and teaching, and as a second station while the stereo rig handles curved or bending work.

<a id="english-section-14"></a>

## Conclusion

The 2D ledger is simple: fewer devices, shorter setup, lighter computing, easier training, and a clear list of what is given up. It is a good bargain when deformation lives in the plane and the programme changes often. Once the part bends, the saved cost returns as rework.

<a id="english-section-15"></a>

## References

[Advantages of 2D-DIC systems in specific scenarios](https://www.xtop3d.com/faqdetail/2dclyy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
