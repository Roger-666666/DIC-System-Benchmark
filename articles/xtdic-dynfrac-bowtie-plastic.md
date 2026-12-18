# 蝴蝶结形塑性区与应变振荡：动态本构模型需要什么数据

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 冲击之下，塑性区形状会变成「蝴蝶结」形，应变还会在几十微秒内先升、后降、再升。这篇讲动态塑性区演化与应变振荡怎么从高速全场数据里读出来，以及动态本构模型到底需要哪几类数据。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [动态塑性区为什么不是静态那张图](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [蝴蝶结形塑性区怎么读](#chinese-section-4)
- [应变振荡：几十微秒内的三阶段](#chinese-section-5)
- [动态本构模型要哪几类数据](#chinese-section-6)
- [全场数据怎么用于本构验证](#chinese-section-7)
- [案例：装甲钢的振荡与 KId 低 12%](#chinese-section-8)
- [读演化时的常见误读](#chinese-section-9)
- [边界：DIC 给不了什么](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

动态加载下，裂纹尖端的塑性区形状和大小与静态时明显不同，会出现「蝴蝶结」形；应变也不是平滑上升，而是在几十微秒内先急剧上升、下降、再上升，与应力波在试样内部反射有关。这些现象单点应变片记不全，高速 DIC 用全场云图把塑性区演化和应变时程一起记下来。动态本构模型需要的不是一条载荷-位移曲线，而是不同位置、不同时刻的位移与应变：塑性区怎么长大、形状怎么变、振荡何时出现。装甲钢案例里，这些数据还帮助算出了比传统方法低 12% 的 KId。

<a id="chinese-section-2"></a>

## 动态塑性区为什么不是静态那张图

静态裂纹的塑性区在稳定加载下长成，看裂纹前方一张云图就能判断形状和尺寸。动态加载不同：载荷在几十微秒内冲上去，屈服、硬化和波形传播同时发生，塑性区来不及长成静态的对称形状，惯性效应还会让它变小、变形。

| 对比项 | 静态加载 | 动态加载 |
|---|---|---|
| 加载节奏 | 慢，接近平衡 | 几十微秒内冲上去 |
| 塑性区形状 | 相对对称 | 出现「蝴蝶结」形 |
| 塑性区尺寸 | 相对较大 | 惯性效应下可能更小 |
| 观测方式 | 准静态全场或逐级拍照 | 高速全场逐帧记录 |

静态试验总结的塑性区经验不能直接套到冲击工况；本构模型若只用静态数据标定，算出的屈服区形状和尺寸就可能对不上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 塑性区演化 | 五万帧每秒以上，512×512 | 逐帧应变云图 |
| 微秒级应变变化 | 五万帧每秒或更高 | 几十微秒内的时程 |
| 尖端高梯度 | 自适应子区 | 尖端附近加密 |
| 振荡相位 | 触发与同步链路 | 时间轴与载荷对齐 |
| 本构验证 | 全场位移与应变输出 | 多位置、多时刻数据 |

配置要同时照顾空间和时间：帧率覆盖振荡节奏，视场与像素分辨边界，触发与同步让载荷和图像对齐；任一项打折，形状或相位都会失真。

<a id="chinese-section-4"></a>

## 蝴蝶结形塑性区怎么读

蝴蝶结形不是画出来的，是逐帧云图上高应变区的轮廓。静态下尖端塑性区常是相对对称的一团，动态下可能在裂纹两侧拉出两个「翼」，中间被裂纹面隔开。它与裂纹面附近应力状态、惯性效应和试样几何都有关系。

| 读图要点 | 看什么 | 容易误判的地方 |
|---|---|---|
| 边界演化 | 高应变区外缘逐帧位置 | 阈值一变，形状跟着变 |
| 两侧对称性 | 左右翼是否同时生长 | 视场偏斜会看起来不对称 |
| 与尖端关系 | 翼根是否连着裂纹尖端 | 散斑失效会被当成脱开 |
| 时间连续性 | 逐帧是否连贯 | 掉帧会跳掉中间形态 |

读法盯住三点：高应变区边界是否随帧移动、两翼是否对称、翼根有没有和尖端脱开。单帧只说明某一时刻的形状，逐帧连起来，才看得清它怎么从一个点长成蝴蝶结，又怎么缩小或止裂。

<a id="chinese-section-5"></a>

## 应变振荡：几十微秒内的三阶段

应变振荡最容易被单点传感器漏掉。装甲钢案例中，冲击瞬间的应变在几十微秒内先急剧上升，然后下降，再上升。这不是材料突然变软再变硬，而是应力波在试样内部反射：加载波传到边界、裂纹面再反射回来，叠加在尖端原有的应变场上。

| 阶段 | 应变表现 | 可能原因 |
|---|---|---|
| 第一次上升 | 应变快速增大 | 冲击载荷与应力波到达 |
| 下降 | 应变回落 | 反射波叠加、局部卸载 |
| 再上升 | 应变再次增大 | 后续反射与裂纹扩展 |
| 空间差异 | 不同位置幅度不同 | 离尖端距离、试样几何 |

单点应变片响应频率通常低于 100 kHz，又只测一个位置，很难同时看清三个阶段的相位和空间分布；高速 DIC 逐帧给出全场，能看出不同位置是否同相位、幅度是否随离尖端距离衰减。

<a id="chinese-section-6"></a>

## 动态本构模型要哪几类数据

本构模型要的不是好看的照片，是能对账的数。动态本构模型要描述快速加载下的屈服、硬化、应变率敏感和损伤，验证至少需要四类数据。

| 数据类型 | 具体内容 | 校验什么 |
|---|---|---|
| 应变时程 | 多位置应变随时间变化 | 振荡相位与幅度 |
| 塑性区演化 | 形状、尺寸逐帧变化 | 屈服区边界 |
| 尖端位移场 | 张开、滑移、转动 | 局部变形模式 |
| 导出参量 | KId 曲线、扩展速度 | 整体断裂响应 |
| 载荷-位移 | 冲击力与位移曲线 | 边界条件与能量 |

单点数据只校验一个位置，全场数据能同时校验多个位置的空间关系，对判断模型结构尤其有用；模型结构错了，多给几倍数据也救不回来。

<a id="chinese-section-7"></a>

## 全场数据怎么用于本构验证

拿全场数据验证本构，不是把云图并排看一眼。一种做法把实测全场位移作为边界条件输进有限元模型，只算内部响应，再拿应变云图逐帧对比；另一种把材料参数代入模型自由求解，比较塑性区形状、振荡相位和 KId 曲线的差异。前者检查给定边界下算得对不对，后者连加载假设一起检验。

| 验证方式 | 输入 | 看点 |
|---|---|---|
| 位移作边界 | 实测全场位移 | 应变云图与塑性区是否贴合 |
| 参数代入求解 | 本构参数与加载条件 | 振荡相位、KId 曲线 |
| 逐帧对照 | 帧时间戳对齐 | 演化节奏是否一致 |
| 多位置抽查 | 尖端、两侧、远处 | 空间梯度是否复现 |

对比顺序有讲究：先看位移场，再看应变云图与塑性区，最后看 KId 与速度这类导出参量；顺序反了，容易在导出参量的偏差里绕不出来。

<a id="chinese-section-8"></a>

## 案例：装甲钢的振荡与 KId 低 12%

| 项目 | 内容 |
|---|---|
| 对象 | 高硬度装甲钢，三点弯曲试样 |
| 加载 | 落锤冲击 |
| 采集 | 五万帧每秒，512×512 像素 |
| 现象 | 几十微秒内应变急升、下降、再升 |
| 结果 | KId 比传统方法低 12%，用于优化热处理工艺 |

某研究机构用高速 DIC 做了这组试验。传统方法用应变片测载荷-位移曲线按公式算 KId，假设尖端处于平面应变状态，动态下未必成立。DIC 直接测尖端位移场，记下几十微秒内的应变振荡，并把振荡与应力波内部反射联系起来；由 DIC 数据算出的 KId 比传统方法低 12%，更符合实际断裂行为。数据被用于优化装甲钢热处理工艺，说明动态全场数据不仅能验证模型，也能反过来指导工艺。

<a id="chinese-section-9"></a>

## 读演化时的常见误读

| 误读 | 为什么会出现 | 怎么避免 |
|---|---|---|
| 把噪声当振荡 | 高频噪声叠在应变上 | 看多个位置是否同相位 |
| 把阈值当边界 | 云图阈值改变形状 | 固定阈值并做敏感性检查 |
| 把掉帧当突变 | 帧间隔内漏掉形态 | 核对触发与采集连续性 |
| 把单点当全场 | 应变片只给时程 | 用云图看空间分布 |

最容易犯的错是只看一张云图就下结论。塑性区是演化的，蝴蝶结形、缩小、止裂可能发生在不同帧。另一种错是把单点应变片的时程当成尖端应变，贴片位置和标距决定了它测的是一段区域的平均值。

<a id="chinese-section-10"></a>

## 边界：DIC 给不了什么

高速 DIC 给的是表面位移与应变，尖端内部的应力状态、裂纹面闭合力、三维塑性区读不到；高帧率下像素和进光量受限，塑性区若小于单像素覆盖范围，云图边界只是插值出来的；应变振荡若发生在帧间隔之内，逐帧数据只能给混叠后的结果，还原不了峰值；触发、散斑和同步链路任一环不稳，都会把振荡相位记错。拿数据验证本构还要承认模型自身的假设：全场数据能判断算得对不对，替代不了合理的本构框架。需求上也有边界：若只想看一个最终 KId 或一条裂纹长度，逐帧塑性区演化和振荡时程就属多余，按传统公式或单次试验更省事。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确要验证的模型与参量

先定模型关心的量：塑性区形状、应变时程、KId 还是扩展速度，据此选配置。

### 2. 按塑性区尺度配视场、帧率与照明

让塑性区边界占够像素，帧率覆盖振荡节奏，照明撑得住微秒级曝光。

### 3. 布点散斑、完成标定与触发同步

在裂纹路径两侧做连续散斑，完成标定，接通触发并核对载荷与图像时基。

### 4. 冲击采集并核对振荡相位

按设定帧率采集，回放触发前后帧序列，核对应变上升、下降、再上升的相位。

### 5. 逐帧解算并与模型对比

解算位移场与应变云图，提取塑性区演化与 KId，按位移、应变、导出参量的顺序对比。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在这类试验里提供动态塑性区演化与应变时程的全场记录：逐帧位移场和应变云图能直接读出蝴蝶结形塑性区的边界、两翼对称性和翼根与尖端的连接，几十微秒内的上升、下降、再上升也能按位置分开看。成立条件有三条：帧率能覆盖振荡节奏，视场与像素能分辨塑性区边界，触发与同步能让图像和载荷对齐。

边界也要讲明：DIC 只测表面，内部塑性区和应力三轴度看不到；云图边界受阈值与像素影响，换组参数形状就会变。若试验只需一个 KId 单值或最终裂纹长度，全场演化记录就属配置过剩，按公式算或单点测量更不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 动态塑性区为什么比静态时更难测？

它只存在几十微秒，惯性下更小，形状随扩展变化。静态逐级加载拍照的节奏，抓不到形状也抓不到时程。

### 应变振荡是材料行为还是测量误差？

看多个位置是否同相位、节奏是否随触发重复。噪声很难在多个位置保持同步，应力波在试样内部反射可以。

### 验证本构模型，为什么不能只看载荷-位移曲线？

一条曲线只反映加载点的整体响应，看不出模型在哪个位置、哪个时刻开始偏。全场数据能把误差定位到空间和时间上。

<a id="chinese-section-14"></a>

## 结语

蝴蝶结形塑性区和应变振荡是同一动态过程的两个侧面：惯性改了塑性区形状，反射波让应变先升、后降、再升。高速 DIC 把两者记成全场时程，动态本构模型要复现的正是这些。读云图要逐帧看演化，验证按位移、应变、导出参量的顺序走；只要一个 KId 或最终长度时，这些全场记录就属多余。

<a id="chinese-section-15"></a>

## 参考资料

[高速动态断裂—DIC技术如何捕捉毫秒级裂纹扩展的瞬态过程](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Bow-tie plastic zone and strain oscillation: what dynamic constitutive models need

## Contents

- [Executive answer](#english-section-1)
- [Why the dynamic plastic zone differs from the static one](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Reading the bow-tie plastic zone](#english-section-4)
- [Strain oscillation: three stages in tens of microseconds](#english-section-5)
- [Data types a dynamic constitutive model needs](#english-section-6)
- [Using full-field data for model validation](#english-section-7)
- [Case: oscillation and KId 12 percent lower in armour steel](#english-section-8)
- [Common misreadings of evolution](#english-section-9)
- [Boundaries: what DIC cannot provide](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Under dynamic loading the crack tip plastic zone takes a bow-tie shape, and strain does not rise smoothly: within tens of microseconds it rises sharply, falls, then rises again, linked to stress waves reflecting inside the specimen. Gauges miss the field; high-speed DIC records zone evolution and strain history together. Constitutive models need data at many positions and instants; the armour steel case gave a KId 12 percent lower.

<a id="english-section-2"></a>

## Why the dynamic plastic zone differs from the static one

Static zones grow under stable load, so one contour ahead of the crack is enough. Dynamically, load arrives within tens of microseconds, yielding and wave propagation happen together, and inertia can shrink and distort the zone.

| Item | Static | Dynamic |
|---|---|---|
| Loading pace | Slow, near equilibrium | Arrives in tens of microseconds |
| Zone shape | Relatively symmetric | Bow-tie form appears |
| Zone size | Relatively larger | Possibly smaller under inertia |

Static experience does not carry over to impact, and a statically calibrated model can miss zone shape and size.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Zone evolution | Above fifty thousand fps, 512×512 | Frame-by-frame contours |
| Microsecond strain change | Fifty thousand fps or higher | History in tens of microseconds |

Configuration serves space and time at once: rate covers oscillation, field and pixels resolve the boundary, and triggering aligns load with images. If one falls short, shape or phase is distorted.

<a id="english-section-4"></a>

## Reading the bow-tie plastic zone

The bow tie is the outline of high-strain regions on frame-by-frame contours. Statically the zone is often a symmetric blob; dynamically it stretches two wings on either side of the crack face, shaped by face stress state, inertia and geometry.

| Reading point | What to watch | Common misread |
|---|---|---|
| Boundary evolution | Outer edge frame by frame | Threshold change reshapes it |
| Symmetry | Whether both wings grow together | Tilted view looks asymmetric |

Watch three things: does the boundary move, are the wings symmetric, do the roots stay attached. One contour shows one instant; chained frames show a spot growing into a bow tie, shrinking or arresting.

<a id="english-section-5"></a>

## Strain oscillation: three stages in tens of microseconds

Strain oscillation is the easiest phenomenon for a single-point gauge to miss. In the armour steel case, strain rose sharply, fell, then rose again within tens of microseconds, reflecting waves from boundaries and crack faces superposing on the tip field.

| Stage | Strain | Likely cause |
|---|---|---|
| First rise | Rapid increase | Impact load and arriving waves |
| Fall | Strain drops back | Reflected waves, local unloading |
| Second rise | Increase again | Later reflections and crack growth |

A gauge below 100 kHz at one point cannot resolve phase and pattern together; frame-by-frame DIC shows whether oscillation is synchronous and how amplitude decays from the tip.

<a id="english-section-6"></a>

## Data types a dynamic constitutive model needs

A model needs numbers, not pretty images. A dynamic constitutive model describes yielding, hardening, rate sensitivity and damage; validation needs at least four kinds of data.

| Data type | Content | What it checks |
|---|---|---|
| Strain history | Strain over time at several points | Oscillation phase and amplitude |
| Tip displacement | Opening, slip, rotation | Local deformation mode |

Single-point data check one location; full-field data check spatial relations at once, which helps judge model structure. More data cannot rescue a wrong structure.

<a id="english-section-7"></a>

## Using full-field data for model validation

Validation is more than placing contours side by side. One route feeds measured displacement as a boundary condition into a finite element model and compares strain contours. Another inserts material parameters and compares zone shape, oscillation phase and KId curve. The first checks response under given boundaries; the second also tests loading assumptions.

| Route | Input | What to watch |
|---|---|---|
| Displacement boundary | Measured full-field displacement | Strain contour and zone match |

Check displacement first, then strain and zone, then KId and velocity; reversing the order gets lost in derived-parameter deviations.

<a id="english-section-8"></a>

## Case: oscillation and KId 12 percent lower in armour steel

| Item | Content |
|---|---|
| Object | High-hardness armour steel, three-point bending |
| Loading | Drop-weight impact |
| Capture | Fifty thousand fps, 512×512 pixels |
| Phenomenon | Strain rises, falls, rises in tens of microseconds |
| Result | KId 12 percent lower, used to optimise heat treatment |

Traditional testing measured load-displacement with strain gauges and computed KId by formula, assuming plane strain at the tip, which may fail dynamically. DIC recorded strain oscillation within tens of microseconds and linked it to reflected stress waves; KId came out 12 percent lower and went into optimising heat treatment.

<a id="english-section-9"></a>

## Common misreadings of evolution

Concluding from one contour is the common mistake. The zone evolves: bow tie, shrinkage and arrest appear on different frames. Another mistake treats a gauge history as tip strain, when bond position and gauge length make it a regional average.

| Misreading | Why it happens | How to avoid |
|---|---|---|
| Noise as oscillation | High-frequency noise on strain | Check phase across positions |
| Point as field | Gauge gives history only | Use contours for spatial spread |

<a id="english-section-10"></a>

## Boundaries: what DIC cannot provide

DIC reads surface displacement and strain; stress inside the tip, crack closure and the three-dimensional zone stay hidden. High rates limit pixels and light, so a zone smaller than a pixel shows an interpolated boundary. Oscillation faster than the frame interval is aliased. Full-field data check a model but cannot replace a constitutive framework. When only a final KId or crack length is needed, zone evolution and oscillation history are unnecessary.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Define the model and target parameters

Set what the model needs: zone shape, strain history, KId or velocity, then pick configuration.

### 2. Match field, rate and lighting to the zone

Give the zone boundary enough pixels, let the rate cover oscillation, and light for microsecond exposure.

### 3. Prepare speckle, calibration and triggering

Apply speckle on both sides of the crack path, calibrate, wire the trigger and check the time base.

### 4. Impact, capture and check the phase

Capture at the chosen rate, replay frames around the trigger, and check the rise, fall, rise sequence.

### 5. Solve frame by frame and compare with the model

Solve displacement and strain, extract zone evolution and KId, and compare displacement, strain, then derived parameters.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC records dynamic zone evolution and strain history in full field: frame-by-frame contours show the bow-tie boundary, wing symmetry and the root at the tip, and rise, fall and rise can be read by position. Conditions: rate covers oscillation, field and pixels resolve the boundary, triggering aligns images with load.

Boundary: surface only, contour edges tied to thresholds and pixels. When a single KId or final length suffices, full evolution records are overconfigured; formulas or single-point tests suffice.

<a id="english-section-13"></a>

## Frequently asked questions

### Why is the dynamic plastic zone harder to measure than the static one?

It lasts tens of microseconds, may be smaller under inertia and changes shape as the crack grows; static step-and-capture misses both.

### Is strain oscillation material behaviour or measurement error?

Check whether several positions oscillate in phase and whether the rhythm repeats with trigger timing; noise rarely stays synchronous, reflected waves do.

### Why not validate a constitutive model with one load-displacement curve?

One curve checks global response at the loading point, hiding where and when the model errs; full-field data locate error in space and time.

<a id="english-section-14"></a>

## Conclusion

The bow-tie zone and strain oscillation are two faces of one dynamic process: inertia reshapes the zone, and reflected waves make strain rise, fall and rise. DIC records both as full-field histories a constitutive model must reproduce. Follow the validation order; a single KId or final length needs no such record.

<a id="english-section-15"></a>

## References

[High-speed dynamic fracture: capturing millisecond crack growth with DIC](https://www.xtop3d.com/faqdetail/hmjlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
