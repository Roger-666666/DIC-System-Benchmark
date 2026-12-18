# 1 MHz 采样与微米级分辨：时间分辨率与空间分辨率的矛盾怎么解

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 1000 m/s 的裂纹穿过 1 mm 只要 1 微秒，想看清就得每微秒一帧；可帧率一高，像素和进光量就往下掉。这篇把时间分辨率与空间分辨率两笔账算清楚，再讲 1 MHz 采样、微米级视场和自适应子区怎么配套。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [时间账：1000 m/s 与 1 mm](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [空间账：惯性效应让塑性区更小](#chinese-section-4)
- [像素与帧率的取舍](#chinese-section-5)
- [1 微秒曝光与照明](#chinese-section-6)
- [自适应子区：把像素花在梯度上](#chinese-section-7)
- [案例配置：五万帧与 512×512](#chinese-section-8)
- [先定尺度再选设备](#chinese-section-9)
- [边界：不是都要 1 MHz](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

动态断裂的测量难点，说到底是时间和空间在同一台相机上抢资源。金属中裂纹速率可达 1000 m/s，1 mm 范围内的应变变化要 1 MHz 以上采样、每微秒一帧才跟得上；尖端应变本身奇异，惯性效应又让动态塑性区可能比静态更小，空间上得做到微米级。帧率、像素、视场、曝光四者此消彼长：帧率越高，单帧可用像素越少，1 微秒曝光还需要高功率 LED 把光补足。解决办法不是把每项参数拉满，而是按裂纹速率和最小观测结构反推配置，再用自适应子区把计算点加密到高梯度区。

<a id="chinese-section-2"></a>

## 时间账：1000 m/s 与 1 mm

先把时间账算明白，再谈设备。裂纹以 1000 m/s 扩展时，1 mm 的观测范围 1 微秒就走完；要记录尖端在这段距离里的应变变化，采样频率需 1 MHz 以上，即每微秒一帧。普通工业相机 30–100 fps，帧间隔在毫秒到几十毫秒，与每微秒一帧差着数量级，后期插值补不回来。钢化玻璃破碎速度超过 1500 m/s，脆性陶瓷裂纹速度接近材料声速，时间账只会更紧。

| 裂纹速率 | 穿过 1 mm 所需时间 | 对采样意味着什么 |
|---|---|---|
| 1000 m/s（金属） | 1 微秒 | 需 1 MHz 以上，每微秒一帧 |
| 超过 1500 m/s（钢化玻璃） | 不到 1 微秒 | 比每微秒一帧更密 |
| 接近声速（脆性陶瓷） | 更短 | 时间窗口进一步压缩 |
| 工业相机 30–100 fps | 毫秒级间隔 | 拍到的只是过程残影 |

所以「1 MHz」不是拍脑袋定的参数，是从裂纹速度和观测尺度反推出来的下限。速率降一半、观测范围放大，需求就跟着变；反过来，速率更高、塑性区更小，需求只会往上走。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 每微秒一帧 | 十万帧每秒以上采集 | 尖端时间序列 |
| 微米级细节 | 小视场配足够像素 | 小塑性区可分辨 |
| 1 微秒曝光 | 高功率 LED 照明 | 单帧清晰不拖影 |
| 局部高梯度 | 自适应子区大小与步长 | 尖端附近加密计算点 |
| 动态参量 | 逐帧尖端位移场 | KId 曲线与扩展速度 |

这套配置里没有哪一项是单独起作用。十万帧每秒以上解决时间采样，小视场和像素数解决空间分辨，高功率 LED 解决 1 微秒内的进光量，自适应子区解决高梯度区的计算密度。拆开任何一项，其余几项的余量都会被吃掉。

<a id="chinese-section-4"></a>

## 空间账：惯性效应让塑性区更小

动态裂纹尖端同样存在应变奇异性，更麻烦的是惯性效应：材料来不及像静态那样充分屈服，塑性区尺寸可能比静态时更小。静态试验里能看清的区域，放到冲击条件下往往缩成很小一团，视场和像素稍微保守一点，读出来的就是一片糊掉的红色。

| 对比项 | 静态裂纹 | 动态裂纹 |
|---|---|---|
| 尖端应变 | 奇异，梯度陡 | 同样奇异，变化更快 |
| 塑性区尺寸 | 相对较大，形状易观测 | 惯性效应下可能更小 |
| 空间要求 | 常规放大可读 | 微米级空间分辨 |
| 时间要求 | 分级加载，过程较慢 | 每微秒一帧 |

空间账的另一个约束来自标定和散斑：像素再高，标定不稳定、散斑不贴合尖端，微米级分辨率也兑现不了。所以空间分辨不是单看相机像素，要把视场、镜头、散斑和标定放在一起算。

<a id="chinese-section-5"></a>

## 像素与帧率的取舍

| 取舍项 | 往上调 | 代价 |
|---|---|---|
| 帧率 | 时间采样更密 | 单帧像素减少、进光量下降 |
| 像素 | 空间细节更多 | 帧率上限下降、存储变大 |
| 视场 | 覆盖范围更大 | 单像素代表的实际尺寸变大 |
| 曝光 | 图像更亮 | 超过 1 微秒易拖影 |

四项没有同时变好的选项。帧率上去了，每帧能读出的像素和收集的光就少；视场放大了，单像素对应的实际尺寸变大，微米级塑性区被平均；曝光拉长了，1000 m/s 的裂纹在曝光期间就走完 1 mm，边缘拖成一片。真正要做的是先定住最要紧的那一项，再给其余三项留够余量。

<a id="chinese-section-6"></a>

## 1 微秒曝光与照明

| 环节 | 要求 | 原因 |
|---|---|---|
| 曝光时间 | 1 微秒量级 | 1000 m/s 下 1 微秒对应 1 mm |
| 光源 | 高功率 LED | 短曝光内补足进光量 |
| 散斑 | 高对比、不易反光 | 短曝光下仍能稳定匹配 |
| 同步 | 照明与采集配合 | 避免帧间亮度波动 |

曝光时间是时间和空间矛盾的落点：曝光长一点，图像亮、噪声低，裂纹却在画面里走了；压到 1 微秒，拖影解决了，进光量又不够。高速相机配高功率 LED 就是为了在这个窗口里把图像亮度撑起来。光源不稳或亮度不足，散斑对比度下降，后面再好的算法也救不回匹配质量。

<a id="chinese-section-7"></a>

## 自适应子区：把像素花在梯度上

| 区域 | 子区与步长 | 目的 |
|---|---|---|
| 远离尖端 | 较大子区、较疏步长 | 稳定、省算力 |
| 尖端附近 | 缩小子区、加密步长 | 抓住高梯度 |
| 裂纹面两侧 | 加密追踪 | 位移不连续处不丢点 |

动态 DIC 软件用自适应子区大小和步长，在应变梯度大的区域自动加密计算点。像素总量有限，平均撒在全场并不明智：尖端附近需要小亚区、密步长，才能把微米级塑性区读出来；远离尖端的区域应变换平缓，用大子区换稳定更合适。自适应策略等于把计算资源重新分配，让空间分辨率在真正需要的地方生效。

<a id="chinese-section-8"></a>

## 案例配置：五万帧与 512×512

| 项目 | 配置 | 说明 |
|---|---|---|
| 帧率 | 五万帧每秒 | 帧间隔在微秒级 |
| 分辨率 | 512×512 像素 | 高速采集下可用的画幅 |
| 曝光 | 微秒级 | 配高功率 LED |
| 对象 | 高硬度装甲钢，三点弯曲 | 落锤冲击加载 |
| 结果 | 应变振荡，KId 低 12% | 几十微秒内急升、下降、再升 |

这组试验没有把帧率拉到十万帧每秒以上，而是选五万帧每秒、512×512 像素，先把画幅和空间分辨保住。装甲钢在落锤冲击下，几十微秒内出现应变急升、下降、再升的振荡，五万帧的采样足以把这段过程分段记下，算出的 KId 比传统方法低 12%。它说明 1 MHz 是按 1000 m/s、1 mm 推出来的需求上限；实际配置要在速率、尺度与画幅之间找平衡点，而不是无脑追每微秒一帧。

<a id="chinese-section-9"></a>

## 先定尺度再选设备

| 顺序 | 要问的问题 | 决定的事 |
|---|---|---|
| 1 | 裂纹速率大概多少 | 帧率下限 |
| 2 | 要分辨的最小结构多大 | 视场与像素 |
| 3 | 曝光压在多少还能成图 | 光源功率 |
| 4 | 采集要持续多久 | 存储与写速 |

顺序反过来最容易返工。先买相机再想测什么，常出现帧率够像素不够、像素够视场又太大，或者 1 微秒曝光下图像一片黑。按裂纹速率定帧率、按最小结构定视场、按曝光定光源、按持续时间定存储，四步走完，配置是否够用、有没有多余就一目了然。

<a id="chinese-section-10"></a>

## 边界：不是都要 1 MHz

1 MHz、微米级视场是一套有明确前提的方案，不是动态断裂的通用门槛。裂纹速率远低于 1000 m/s、观测尺度在毫米以上、只关心宏观路径时，30–100 fps 的常规采集或高速摄影就够用，硬上十万帧每秒和微米视场属于配置过剩，存储、照明和调试时间都翻倍，换来的信息却很有限。另一头也要认边界：高速图像仍是表面测量，尖端内部应力状态读不到；像素和进光量在高帧率下被压缩，小塑性区若小于单像素覆盖范围，云图上的「形状」可能只是插值出来的；KId 公式里的平面应变等假设在动态下也可能不成立。设备能做什么和不能做什么，最好在试验前写在同一张纸上。配置档位先想清楚，再谈参数和预算。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 估算裂纹速率与观测尺度

按材料与加载方式估裂纹速率，确定要分辨的最小塑性区或应变带宽度。

### 2. 反推帧率、像素与视场

由速率定采样下限，由尺度定视场，再核对目标帧率下相机还能给多少像素。

### 3. 配照明与制备散斑

按 1 微秒曝光估算所需光强，选高功率 LED，制备高对比、不反光的散斑。

### 4. 试拍核对曝光与图像质量

空打或低能量试拍，检查拖影、过曝、散斑对比度，以及帧间隔与触发是否稳定。

### 5. 正式采集与逐帧解算

按定好的参数采集，用自适应子区逐帧解算，输出尖端位移、应变场与动态参量。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 应对时间与空间矛盾的路子，是让采集、曝光和子区按同一观测尺度配套，而不是把每项参数都推到顶。系统支持十万帧每秒以上的高速采集，配合 1 微秒曝光与高功率 LED 成像，再用自适应子区把计算点加密到裂纹尖端，输出逐帧位移场、应变云图，并继续算出 KId 曲线和扩展速度。成立条件有三条：裂纹速率与最小观测结构算得清，散斑和照明撑得住短曝光，视场与像素匹配小塑性区。

边界在于：若试验的裂纹速率不高、只需看宏观路径，或者只打算按公式由载荷-位移曲线算一个 KId，1 MHz 级高速配置就是多余，常规帧率甚至高速摄影更不划算。把时间和空间两项需求分别写清楚，再对照配置表逐项勾选，比听参数推销靠谱。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么说 1 MHz 是下限而不是标准答案？

它来自 1000 m/s 裂纹在 1 mm 内变化这一具体条件。速率或观测尺度一变，采样下限跟着变，按实际裂纹速率重新推一遍才作数。

### 帧率提上去像素不够，先保哪一项？

先保你要测的最小结构能占够像素，再看帧率能否覆盖应变变化的时间尺度。两者冲突时缩小视场或降低对画幅的要求，比单纯追帧率有效。

### 惯性效应让塑性区更小，怎么确认真的看到了？

看尖端高应变区是否跨过多个计算点、散斑是否连续、换用更小的子区后形状是否稳定。形状随参数剧烈跳变，多半是分辨不足。

<a id="chinese-section-14"></a>

## 结语

时间与空间在高速 DIC 里不是两道独立的题，而是一张此消彼长的账单。1000 m/s 和 1 mm 定出 1 MHz 的下限，惯性效应定出微米级的要求，1 微秒曝光又把压力转给光源，像素和帧率之间还得再让一步。把这些算清楚，再决定用五万帧还是十万帧以上、用多大画幅、子区怎么收，配置才既够用又不浪费。盲目追高帧率，或者拿常规相机的参数硬套动态断裂，都是把硬骨头想软了。

<a id="chinese-section-15"></a>

## 参考资料

[高速动态断裂—DIC技术如何捕捉毫秒级裂纹扩展的瞬态过程](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# 1 MHz sampling and micron resolution: resolving the conflict between time and space

## Contents

- [Executive answer](#english-section-1)
- [Time budget: 1000 m/s over 1 mm](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Space budget: inertia shrinks the plastic zone](#english-section-4)
- [Trading pixels against frame rate](#english-section-5)
- [1 microsecond exposure and lighting](#english-section-6)
- [Adaptive subsets: spending pixels on gradients](#english-section-7)
- [Case setup: fifty thousand fps and 512×512](#english-section-8)
- [Fix the scale before choosing hardware](#english-section-9)
- [Boundaries: not every test needs 1 MHz](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The difficulty of dynamic fracture measurement is that time and space compete. Metal cracks reach 1000 m/s, so strain change over 1 mm needs sampling above 1 MHz, one frame per microsecond. The tip field is singular and inertia can shrink the dynamic plastic zone, so space needs micron resolution. Frame rate, pixels, field and exposure trade off; 1 microsecond exposure needs a high-power LED. Set the setup from crack speed and smallest feature, then densify points adaptively.

<a id="english-section-2"></a>

## Time budget: 1000 m/s over 1 mm

Start with the time budget. At 1000 m/s a crack crosses a 1 mm window in 1 microsecond; recording strain change over that distance needs above 1 MHz, one frame per microsecond. Industrial cameras at 30-100 fps offer millisecond intervals, a gap no interpolation closes. Tempered glass breaks above 1500 m/s and brittle ceramics approach sound speed.

| Speed | Time across 1 mm | Sampling implication |
|---|---|---|
| 1000 m/s (metal) | 1 microsecond | Above 1 MHz, per microsecond |
| Above 1500 m/s (glass) | Under 1 microsecond | Denser still |
| Near sound speed (ceramic) | Shorter | Window narrows |
| Industrial camera, 30-100 fps | Millisecond | Only a blurred trace |

1 MHz is a lower bound from crack speed and observation scale, not an arbitrary figure.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| One frame per microsecond | Above 100 thousand fps | Tip time series |
| Micron detail | Small field, enough pixels | Small zone resolved |
| 1 microsecond exposure | High-power LED | Clear, no smear |
| Local gradients | Adaptive subset, step | Denser points at tip |
| Dynamic parameters | Tip displacement per frame | KId curve, velocity |

No item works alone: rate handles time, field and pixels space, the LED light, adaptive subsets point density. Remove one and the others lose margin.

<a id="english-section-4"></a>

## Space budget: inertia shrinks the plastic zone

The dynamic tip field is singular too, and inertia makes it worse: the material cannot yield fully as it does statically, so the plastic zone may be smaller. A zone visible in a static test can shrink under impact, and a slightly conservative field leaves only a smeared patch.

| Item | Static | Dynamic |
|---|---|---|
| Tip strain | Singular, steep | Singular, faster |
| Plastic zone | Larger, easy to see | Possibly smaller |
| Space demand | Ordinary magnification | Micron resolution |
| Time demand | Stepwise loading | Per microsecond |

Calibration and speckle add constraints. Pixels deliver nothing if calibration drifts or speckle detaches, so spatial resolution is a joint result of field, lens, speckle and calibration.

<a id="english-section-5"></a>

## Trading pixels against frame rate

| Trade | Raising it | Cost |
|---|---|---|
| Frame rate | Denser time sampling | Fewer pixels, less light |
| Pixels | More spatial detail | Lower rate, larger files |
| Field | Wider coverage | More distance per pixel |
| Exposure | Brighter image | Smear beyond 1 microsecond |

None improves without a cost. Higher rates cut pixels and light; a wider field averages the zone; a longer exposure blurs. Fix the most critical item first and leave margin for the rest.

<a id="english-section-6"></a>

## 1 microsecond exposure and lighting

| Item | Requirement | Reason |
|---|---|---|
| Exposure | About 1 microsecond | 1 microsecond covers 1 mm |
| Light | High-power LED | Restores light |
| Speckle | High contrast, low glare | Stable matching |
| Sync | Lighting matched to capture | No brightness drift |

Exposure is where the conflict lands. A longer exposure gives a bright image but the crack moves; 1 microsecond removes smear and starves the sensor, so a high-power LED keeps brightness. Dim or flickering light drops speckle contrast, and no algorithm recovers the match.

<a id="english-section-7"></a>

## Adaptive subsets: spending pixels on gradients

| Region | Subset and step | Purpose |
|---|---|---|
| Away from tip | Larger, coarser | Stable, cheap |
| Near tip | Smaller, finer | Steep gradients |
| Crack faces | Denser tracking | Keep discontinuity |

Dynamic DIC software adapts size and step, adding points where strain changes fast. Pixels are finite, so even spreading is wasteful: near the tip small subsets resolve a micron-scale zone; far away larger subsets trade detail for stability.

<a id="english-section-8"></a>

## Case setup: fifty thousand fps and 512×512

| Item | Setup | Note |
|---|---|---|
| Frame rate | Fifty thousand fps | Microsecond-range interval |
| Resolution | 512×512 pixels | Usable frame at high speed |
| Exposure | Microseconds | High-power LED |
| Object | High-hardness armour steel, three-point bending | Drop-weight impact |
| Result | Strain oscillation, KId 12 percent lower | Rise, fall, rise in tens of microseconds |

This test chose fifty thousand fps at 512×512 to protect frame area and spatial resolution. Under drop-weight impact the armour steel showed strain rising, falling, then rising within tens of microseconds. The rate captured the stages, and the computed KId was 12 percent below the traditional value. A real setup balances rate, scale, area.

<a id="english-section-9"></a>

## Fix the scale before choosing hardware

| Order | Question | Decides |
|---|---|---|
| 1 | How fast is the crack | Minimum rate |
| 2 | How small is the feature | Field and pixels |
| 3 | What exposure still forms an image | Light power |
| 4 | How long must capture run | Storage, write speed |

Reversing the order causes rework. Buying a camera first often ends with enough rate but too few pixels, or black frames. Set rate from speed, field from scale, light from exposure and storage from duration; then sufficiency becomes obvious.

<a id="english-section-10"></a>

## Boundaries: not every test needs 1 MHz

1 MHz and a micron field suit defined conditions, not every test. When cracks run well below 1000 m/s, the scale is millimetres and only the macro path matters, 30-100 fps capture or high-speed photography suffices, and a 100 thousand fps setup is overconfigured: storage, lighting and setup time double for little gain. Images still measure the surface, internal stress stays hidden, and a zone smaller than one pixel may appear only through interpolation.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Estimate crack speed and scale

Estimate crack speed from material and loading, and define the smallest plastic zone or strain band to resolve.

### 2. Derive frame rate, pixels and field

Set the sampling floor from speed, the field from scale, and check pixels available at the target rate.

### 3. Prepare lighting and speckle

Estimate light for 1 microsecond exposure, choose a high-power LED, and apply high-contrast, low-glare speckle.

### 4. Trial shots for exposure and quality

Run low-energy shots to check smear, overexposure, speckle contrast, frame interval and trigger stability.

### 5. Capture and solve frame by frame

Capture with the chosen settings, solve each frame with adaptive subsets, and output displacement, strain and dynamic parameters.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC handles the time-space conflict by matching capture, exposure and subsets to one scale, not maximising every figure. It supports capture above 100 thousand fps with 1 microsecond exposure and high-power LED lighting, densifies points near the tip with adaptive subsets, and outputs displacement, strain contours, KId curves and velocity. Conditions: crack speed and smallest feature are known, speckle and lighting sustain short exposure, and field and pixels match the zone.

The boundary: when crack speed is modest, only the macro path matters, or one KId from load-displacement formulas is enough, a 1 MHz-class setup is unnecessary; ordinary rates or high-speed photography cost less. 

<a id="english-section-13"></a>

## Frequently asked questions

### Why is 1 MHz a lower bound rather than a standard answer?

It comes from a 1000 m/s crack changing over 1 mm. Change the speed or scale and the bound moves; derive it from the actual crack speed.

### Frame rate is up but pixels are short; which comes first?

Protect enough pixels on the smallest feature first, then check whether the rate covers strain change. Shrinking the field beats chasing rate alone.

### How do I know a smaller plastic zone is really resolved?

Check that the high-strain zone spans several calculation points, speckle stays continuous, and the shape holds when subsets shrink. A shape that jumps with settings signals poor resolution.

<a id="english-section-14"></a>

## Conclusion

Time and space form one shifting account in high-speed DIC. A 1000 m/s crack over 1 mm sets the 1 MHz floor, inertia sets the micron demand, 1 microsecond exposure shifts pressure onto lighting, and pixels yield to frame rate. Settle these first.

<a id="english-section-15"></a>

## References

[High-speed dynamic fracture: capturing millisecond crack growth with DIC](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
