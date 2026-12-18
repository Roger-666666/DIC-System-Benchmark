# 高速动态断裂：毫秒级裂纹扩展怎么被定量记录

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 冲击载荷下裂纹每秒能跑上千米，1 毫米范围内应变在 1 微秒内就变完。这篇讲高速 DIC 用十万帧以上采集、预触发循环记录和自适应子区过掉时间、空间、触发三道坎，落到 KId、扩展速度、塑性区与止裂四条价值。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [动态断裂难在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [高速相机与微秒级曝光](#chinese-section-4)
- [同步触发与循环记录](#chinese-section-5)
- [自适应子区：梯度区加密](#chinese-section-6)
- [四条应用价值](#chinese-section-7)
- [案例：装甲钢落锤冲击](#chinese-section-8)
- [传统手段的局限](#chinese-section-9)
- [边界与前提](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

冲击、爆炸、高速碰撞下，裂纹扩展速率可达每秒数百米甚至上千米，钢化玻璃破碎速度超过 1500 m/s，脆性陶瓷的裂纹速度接近材料声速。要定量记录这个过程，得同时过三关：金属中 1000 m/s 的裂纹要在 1 mm 内看清，采样频率需 1 MHz 以上，即每微秒一帧；惯性效应让尖端塑性区比静态更小，空间上要微米级分辨；起裂随机，得靠同步触发与预触发循环记录抓住。高速相机配高功率 LED 做 1 微秒曝光、声发射或应变片触发、自适应子区加密，三项接起来，才能得到 KId 曲线、扩展速度、动态塑性区演化与止裂数据。

<a id="chinese-section-2"></a>

## 动态断裂难在哪

动态断裂的测量难，难在时间、空间、触发三个量互相牵扯。速率越快，单帧能曝的时间越短；塑性区越小，单像素要覆盖的实际尺寸越少；起裂越随机，越不能靠人工发令。三者叠在一起，普通设备几乎没有余量。

| 难点 | 成因 | 卡在哪 |
|---|---|---|
| 时间分辨率 | 裂纹速率可达 1000 m/s | 1 mm 内变化需 1 MHz 以上，每微秒一帧 |
| 空间分辨率 | 尖端应变奇异，惯性效应下塑性区更小 | 需微米级分辨 |
| 同步触发 | 动态断裂事件随机 | 早了浪费存储，晚了错过关键数据 |

这三笔账不先算，配置就只能靠猜。传统手段各有缺口：高速摄影只记录宏观形态，给不出定量应变场；应变片响应频率通常低于 100 kHz，且只测单点，抓不到尖端动态应变场。动态断裂力学长期缺可靠实验数据，理论模型验证多赖间接方法，原因就在这里。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 微秒级过程 | 十万帧每秒以上，曝光 1 微秒 | 每微秒一帧的序列 |
| 尖端细节 | 微米级空间分辨 | 小塑性区可分辨 |
| 随机起裂 | 声发射或应变片触发，循环记录 | 触发前几毫秒图像 |
| 高梯度区 | 自适应子区大小与步长 | 梯度大处加密计算点 |
| 动态参量 | 尖端位移场代入动态公式 | KId、速度、止裂 |

配置不是把帧率拉到顶就完事。曝光压到 1 微秒，照明必须够强；视场放小，空间分辨才够；预触发长度要覆盖起裂前的过程。帧率、像素、进光量三者互相挤占，试验前要按观测尺度算清楚。

<a id="chinese-section-4"></a>

## 高速相机与微秒级曝光

| 环节 | 做法 | 成立条件 |
|---|---|---|
| 采集 | CMOS 高速相机，十万帧每秒以上 | 帧率与像素按目标取舍 |
| 曝光 | 1 微秒短曝光 | 高功率 LED 补光 |
| 成像 | 清晰散斑图像 | 光强足、对比度够 |

高速相机的帧率上到十万帧每秒以上，单帧曝光时间就被压到 1 微秒量级。这个时间窗里要拿到清晰散斑图像，靠的是高功率 LED 把光打足。帧率越高，可用像素越少、进光量越紧，所以选型第一件事不是看上限帧率，而是看目标帧率下还能保留多少像素、能不能在 1 微秒内成图。

<a id="chinese-section-5"></a>

## 同步触发与循环记录

| 环节 | 做法 | 解决什么 |
|---|---|---|
| 触发源 | 声发射传感器或应变片 | 起裂瞬间给信号 |
| 记录策略 | 相机循环记录模式 | 保留触发前几毫秒 |
| 设置要点 | 阈值与预触发长度 | 过早费存储，过晚丢数据 |

动态断裂的起裂时刻没法预约。相机先进入循环记录模式，图像不断写入缓存，收到声发射传感器或应变片送来的触发信号后，把触发前几毫秒的图像一并锁定保存，起裂前后的过程就都在手里。触发阈值设高了会漏触发，设低了容易被干扰提前触发；预触发长度不够，起裂前的参考状态就丢了。这两项要在试打阶段调好，不能等正式冲击再碰运气。

<a id="chinese-section-6"></a>

## 自适应子区：梯度区加密

| 项目 | 固定子区 | 自适应子区 |
|---|---|---|
| 子区大小 | 全场一个值 | 按局部梯度调整 |
| 步长 | 均匀分布 | 梯度大处加密 |
| 适用场景 | 应变平缓区域 | 裂纹尖端高梯度区 |

动态 DIC 软件采用自适应子区大小和步长，在应变梯度大的区域自动加密计算点。尖端附近子区取大了，应变集中被平均掉；取小了，图像噪声又容易让匹配跳掉。自适应做法是按局部梯度折中：平缓处用大子区换稳定，尖端附近缩小亚区、加密步长，把有限的像素用在刀刃上。

<a id="chinese-section-7"></a>

## 四条应用价值

| 价值 | 数据从哪来 | 用途 |
|---|---|---|
| KId 实时测量 | 尖端位移场结合动态断裂力学公式 | 评估冲击载荷下断裂韧性 |
| 扩展速度 | 每帧尖端位置 → 长度-时间曲线微分 | 扩展规律定量化 |
| 动态塑性区 | 全场应变云图的动态演化 | 为动态本构模型提供验证数据 |
| 止裂行为 | 裂纹止裂瞬间的应变场变化 | 揭示止裂机理 |

四条价值分两类：KId 曲线和扩展速度是参数，直接给设计提供输入；塑性区演化和止裂是过程证据，回答「为什么会这样断」。扩展速度靠自动追踪每一帧的尖端位置得到，传统方法要在高速照片上人工标记，效率低、误差大；塑性区形状和大小在动态下与静态明显不同，会出现「蝴蝶结」形，正好给动态本构模型提供验证数据。

<a id="chinese-section-8"></a>

## 案例：装甲钢落锤冲击

| 项目 | 内容 |
|---|---|
| 对象 | 高硬度装甲钢，三点弯曲试样 |
| 加载 | 落锤冲击 |
| 采集 | 五万帧每秒，512×512 像素 |
| 现象 | 几十微秒内应变急升、下降、再升 |
| 结果 | KId 比传统方法低 12%，用于优化热处理工艺 |

某研究机构用高速 DIC 做了这组试验。传统方法用应变片测载荷-位移曲线再按公式算 KId，前提是假设裂纹尖端始终处于平面应变状态，动态条件下未必成立。DIC 直接测量尖端位移场，发现冲击瞬间有明显的「应变振荡」：应变在几十微秒内先急剧上升，然后下降，再上升，这与应力波在试样内部反射有关。由 DIC 数据算出的 KId 比传统方法低 12%，更符合实际断裂行为，数据被用于优化装甲钢的热处理工艺。

<a id="chinese-section-9"></a>

## 传统手段的局限

| 手段 | 能做什么 | 缺口 |
|---|---|---|
| 高速摄影 | 记录裂纹宏观形态 | 给不出定量应变场 |
| 应变片 | 单点测量，响应频率通常低于 100 kHz | 抓不到尖端动态应变场 |
| 间接方法 | 用载荷-位移曲线反推 | 依赖平面应变等假设 |

高速摄影能看清裂纹怎么走，但画面里没有应变数字；应变片能记时程，可一个点代表不了尖端前后几十微米到毫米级的分布，响应频率通常低于 100 kHz，跟 1 MHz 的需求差一截。传统公式法把动态问题按准静态处理，遇到应力波反射引起的振荡就会偏。三者不是没用，而是各自只覆盖了动态断裂的一块拼图。

<a id="chinese-section-10"></a>

## 边界与前提

高速 DIC 测的仍是表面位移与应变，尖端内部的应力三轴度、裂纹面状态读不到。高帧率换来的是像素和进光量的让步，视场稍大，微米级塑性区就可能被平均；预触发只能保存有限长度的缓存，触发太晚依然救不回来；散斑在冲击、振动下可能脱落或模糊，解算会出空洞。另外，KId 由位移场代入动态断裂力学公式得到，公式本身的假设（如平面应变）在动态下不一定满足，算出的数值要和仿真、传统方法互相对照。这些边界先说清楚，才不至于把高速图像当成全部答案。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确观测目标与尺度

先定要看 KId 曲线、扩展速度还是塑性区演化，据此选帧率、像素与视场。

### 2. 制备散斑并布置照明

在试件表面做高对比散斑，按 1 微秒曝光的需求布置高功率 LED，确认亮度够、不过曝。

### 3. 架设相机与触发链路

固定高速相机，连接声发射传感器或应变片，核对触发信号到相机的链路通畅。

### 4. 试打确定触发参数

用低能量试打调触发阈值与预触发长度，确认循环记录能稳定保存触发前几毫秒的图像。

### 5. 正式冲击与解算

按设定帧率采集，解算位移与应变场，提取尖端位置、KId 与扩展速度，并标注不确定度。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这类冲击试验里的位置，是把毫秒级的瞬态断裂过程变成可逐帧解算的图像序列。系统以十万帧每秒以上的高速采集配合 1 微秒曝光和高功率 LED，靠声发射或应变片触发与循环记录保住起裂前后几毫秒，再用自适应子区在尖端高梯度区加密，输出尖端位移场、KId 曲线、扩展速度与塑性区演化云图。成立条件有三条：散斑在冲击下可追踪，照明与触发链路稳定，视场与像素能分辨目标塑性区。

边界同样要讲明：如果裂纹扩展是准静态、只需要一个 KId 单值，或者只关心裂纹宏观路径，那么十万帧级高速相机加预触发这一套就属于配置过剩，用常规采集、高速摄影或应变片公式法更不划算；把冲击试验硬套 1 MHz 采样、微米级视场，往往只是多花钱和多背存储，对结论没有帮助。

<a id="chinese-section-13"></a>

## 常见问答

### 普通工业相机为什么拍不了动态断裂？

30–100 fps 的帧间隔是毫秒到几十毫秒级，而 1000 m/s 的裂纹在 1 mm 内走完只要 1 微秒，拍到的只是模糊的最终形态，时间上根本跟不上。

### 预触发记录为什么非开不可？

起裂时刻随机，等看到裂纹再按快门已经晚了。循环记录把触发前几毫秒的图像留在缓存里，才能拿到起裂瞬间和之前的参考状态。

### 帧率越高越好吗？

不是。帧率上去，单帧像素和进光量都下降，还可能缩小视场。应按裂纹速度、观测尺度与目标参量倒推需要多少帧率和像素，够用即可。

<a id="chinese-section-14"></a>

## 结语

动态断裂的难点不在某一个参数，而在时间、空间、触发三件事同时收紧。1 MHz 的时间账、微米级的空间账、随机起裂的触发账，少算一笔，数据就断链。高速相机、预触发循环记录、自适应子区三项手段各管一段，接起来才有 KId 曲线、扩展速度和塑性区演化。装甲钢案例里 KId 低 12% 提醒我们：动态下按准静态公式算，可能高估材料的断裂韧性。先用裂纹速度和塑性区尺寸判断要不要上高速 DIC，再定帧率与视场，比直接堆顶配稳妥。

<a id="chinese-section-15"></a>

## 参考资料

[高速动态断裂—DIC技术如何捕捉毫秒级裂纹扩展的瞬态过程](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# High-speed dynamic fracture: how millisecond crack growth is recorded quantitatively

## Contents

- [Executive answer](#english-section-1)
- [Where dynamic fracture gets hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [High-speed camera and microsecond exposure](#english-section-4)
- [Synchronous triggering and circular recording](#english-section-5)
- [Adaptive subsets in steep gradients](#english-section-6)
- [Four application values](#english-section-7)
- [Case: drop-weight impact on armour steel](#english-section-8)
- [Limits of traditional methods](#english-section-9)
- [Boundaries and premises](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Under impact, explosion or high-speed collision, cracks can run at hundreds of metres per second or beyond: tempered glass breaks above 1500 m/s and brittle ceramics approach sound speed. Three barriers follow. A 1000 m/s crack needs sampling above 1 MHz, one frame per microsecond, to resolve 1 mm. Inertia shrinks the tip plastic zone, demanding micron resolution. Initiation is random, triggering decides what is captured. Together they yield KId, velocity and zone data.

<a id="english-section-2"></a>

## Where dynamic fracture gets hard

The difficulty is that time, space and trigger timing tighten each other. Faster cracks leave less exposure; smaller plastic zones leave fewer pixels; random initiation rules out manual starts.

| Difficulty | Cause | Where it bites |
|---|---|---|
| Time resolution | Crack speed up to 1000 m/s | Above 1 MHz for 1 mm |
| Space resolution | Singular tip, inertia shrinks zone | Micron resolution |
| Synchronous trigger | Random initiation | Early wastes, late misses |

Traditional tools each miss a piece. High-speed photography records macro shape but no strain field. Strain gauges respond below 100 kHz and read one point, so the tip field is lost. Dynamic fracture mechanics has long lacked reliable data.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Microsecond process | Above 100 thousand fps, 1 microsecond exposure | One frame per microsecond |
| Tip detail | Micron-level resolution | Small plastic zone resolved |
| Random initiation | Acoustic emission or strain gauge trigger, circular recording | Frames from milliseconds before |
| Steep gradients | Adaptive subset size and step | Points added where strain changes |
| Dynamic parameters | Tip field in dynamic formulas | KId, velocity, arrest |

Pushing frame rate to its ceiling is not the point. A 1 microsecond exposure demands strong light; a small field delivers micron resolution; pre-trigger depth must cover initiation. Rate, pixels and light compete, so calculate from the observation scale.

<a id="english-section-4"></a>

## High-speed camera and microsecond exposure

| Step | Practice | Condition |
|---|---|---|
| Capture | CMOS camera above 100 thousand fps | Rate and pixels traded by target |
| Exposure | 1 microsecond | High-power LED lighting |
| Imaging | Clear speckle images | Enough light and contrast |

At 100 thousand frames per second and above, exposure drops to about 1 microsecond. Clear speckle images in that window rely on a high-power LED. Higher rates leave fewer pixels and less light, so count the pixels surviving at the target rate.

<a id="english-section-5"></a>

## Synchronous triggering and circular recording

| Step | Practice | What it solves |
|---|---|---|
| Trigger source | Acoustic emission sensor or strain gauge | Fires at initiation |
| Recording mode | Camera circular recording | Keeps milliseconds before trigger |
| Settings | Threshold and pre-trigger depth | Early wastes, late misses |

Initiation cannot be scheduled. The camera records circularly into a buffer; when the sensor fires, frames from a few milliseconds before the trigger are locked. A high threshold misses events; a low one invites false triggers. Tune threshold and pre-trigger depth in trial shots.

<a id="english-section-6"></a>

## Adaptive subsets in steep gradients

| Item | Fixed subset | Adaptive subset |
|---|---|---|
| Size | One value everywhere | Adjusted by local gradient |
| Step | Uniform | Denser where gradient is steep |
| Fit | Calm strain regions | Crack tip gradients |

Dynamic DIC software adapts subset size and step, adding points where strain changes fast. A large subset averages out tip concentration; a small one lets noise break matching. The adaptive route uses larger subsets in calm regions and finer spacing near the tip.

<a id="english-section-7"></a>

## Four application values

| Value | Source data | Use |
|---|---|---|
| Real-time KId | Tip field in dynamic formulas | Impact toughness assessment |
| Growth velocity | Tip position per frame, length-time differentiated | Quantitative growth law |
| Dynamic plastic zone | Evolution of strain contours | Validation for constitutive models |
| Crack arrest | Strain field at the arrest instant | Arrest mechanism analysis |

KId curves and velocity are parameters that feed design; zone evolution and arrest are process evidence explaining the failure. Velocity comes from tracking the tip in every frame; manual marking on high-speed photos is slow and error-prone. The bow-tie zone validates dynamic constitutive models.

<a id="english-section-8"></a>

## Case: drop-weight impact on armour steel

| Item | Content |
|---|---|
| Object | High-hardness armour steel, three-point bending |
| Loading | Drop-weight impact |
| Capture | 50,000 fps, 512×512 pixels |
| Phenomenon | Strain rises, falls, rises within tens of microseconds |
| Result | KId 12 percent lower, used to optimise heat treatment |

The traditional route measured load and displacement with strain gauges and computed KId by formula, assuming plane strain at the tip, which may not hold dynamically. DIC measured the tip field directly and found strain oscillation within tens of microseconds: a sharp rise, a fall, then another rise, linked to stress waves reflecting inside the specimen. Its KId was 12 percent lower and used to optimise heat treatment.

<a id="english-section-9"></a>

## Limits of traditional methods

| Method | What it does | Gap |
|---|---|---|
| High-speed photography | Records macro morphology | No strain field |
| Strain gauge | Single point, below 100 kHz | Misses the dynamic tip field |
| Indirect route | Back-calculated from load and displacement | Relies on plane strain assumptions |

High-speed photography shows the path but no strain numbers. A gauge records a history, yet one point cannot represent the distribution around the tip, and its bandwidth below 100 kHz falls short of 1 MHz. Formula methods treat a dynamic event as quasi-static and drift when waves reflect.

<a id="english-section-10"></a>

## Boundaries and premises

DIC reads surface displacement and strain; triaxiality inside the tip stays invisible. High frame rates trade pixels and light, so a wider field can average out a micron-scale zone. Pre-trigger holds a finite buffer; a late trigger cannot be recovered. Speckle may flake or blur under impact. KId inherits formula assumptions, so compare with simulation and traditional routes.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the target and scale

Decide whether the test needs a KId curve, crack velocity or zone evolution, then set frame rate, pixels and field of view.

### 2. Prepare speckle and lighting

Apply high-contrast speckle and arrange high-power LED lighting for 1 microsecond exposure, checking brightness without overexposure.

### 3. Mount camera and trigger chain

Fix the high-speed camera, connect the acoustic emission sensor or strain gauge, and confirm the trigger path to the camera.

### 4. Tune trigger settings in trial shots

Use low-energy trial impacts to set threshold and pre-trigger depth, checking that early frames are saved.

### 5. Run the impact and solve

Capture at the chosen rate, solve displacement and strain, extract tip position, KId and velocity, and mark uncertainty.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC turns a millisecond-scale transient fracture event into frame-by-frame image sequences. Using capture above 100 thousand frames per second, 1 microsecond exposure, high-power LED lighting, sensor triggering with circular recording, and adaptive subsets, it outputs tip displacement, KId curves, velocity and zone contours. Conditions: trackable speckle, a stable lighting and trigger chain, and a field that resolves the plastic zone.

The boundary is plain: for quasi-static growth, a single KId value, or only the macro crack path, a 100 thousand fps camera with pre-trigger is overconfigured; conventional capture or gauge formulas cost less. Forcing 1 MHz sampling onto a routine impact test mostly adds storage and expense.

<a id="english-section-13"></a>

## Frequently asked questions

### Why do industrial cameras fail on dynamic fracture?

At 30-100 fps the interval is milliseconds, while a 1000 m/s crack crosses 1 mm in about 1 microsecond. It records a blurred final shape.

### Why is pre-trigger recording necessary?

Initiation is random; pressing the shutter after the crack appears is too late. Circular recording keeps a few milliseconds before the trigger, capturing initiation and the reference state.

### Is a higher frame rate always better?

No. Higher rates cut pixels and light and may shrink the field. Derive rate and pixel count from crack speed, observation scale and target parameters.

<a id="english-section-14"></a>

## Conclusion

The difficulty is not one parameter but three tightening together: a 1 MHz time budget, a micron space budget and a random trigger budget. High-speed imaging, pre-trigger recording and adaptive subsets each cover a link. The 12 percent lower KId in armour steel warns that quasi-static formulas can overestimate toughness.

<a id="english-section-15"></a>

## References

[High-speed dynamic fracture: capturing millisecond crack growth with DIC](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
