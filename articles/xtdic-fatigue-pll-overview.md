# 长周期高周疲劳试验里的 DIC：锁相环模块怎么用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高周疲劳要拍几十万次循环，靠相机连续拍根本存不下。锁相环（PLL）让相机触发跟着载荷波形的相位走，每个循环只在固定相位点拍一张。这篇讲清 PLL 的定义、闭环三步、高周与低周的分岔，以及普通工业相机和数十万次循环的数据账。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [长周期疲劳试验难在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [锁相环模块是什么](#chinese-section-4)
- [闭环相位跟踪的三步](#chinese-section-5)
- [高周与低周的分岔](#chinese-section-6)
- [普通工业相机为什么够用](#chinese-section-7)
- [数十万次循环的数据账](#chinese-section-8)
- [哪些环节会失锁](#chinese-section-9)
- [不装锁相环的后果与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高周疲劳的难点不在单张图算得准不准，而在循环次数太多、试验时间太长。成千上万次甚至数十万次循环，相机如果一直拍，图像存不下、算不过来，试验也没法持续。锁相环（PLL）模块解决的是触发时序：它用外部参考信号控制环路内部振荡信号的频率和相位，让输出频率自动跟踪输入频率，软件实时拿到频率，再在每个循环的固定相位点输出触发脉冲，同步控制双目相机拍照。这样只需普通工业相机，每个循环留几张相位确定的图，数据体量压得住，长周期试验才执行得下去。反过来，短时低周疲劳直接连续采集就行，硬上锁相环属于配置过剩。

<a id="chinese-section-2"></a>

## 长周期疲劳试验难在哪

| 难点 | 表现 | 后果 |
|---|---|---|
| 循环次数多 | 数十万次往复 | 图像总量失控 |
| 试验时间长 | 连续加载不停机 | 存储计算跟不上 |
| 相位要对齐 | 每循环同一相位 | 触发时序易漂 |
| 相机帧率有限 | 普通工业相机 | 不能全程连拍 |

疲劳试验的载荷是周期性正弦波形，试样每个循环都经历一次波峰和波谷。真正要看的，往往是同一相位下应变场随循环次数的演化，而不是每一帧都留着。麻烦在于，试验机输出的频率会漂，相位会缓慢爬行，采集系统若只按固定时序触发，拍到的点会一点点偏离目标相位，几十万次之后偏差已经不可忽略。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 跟踪载荷频率 | 内置锁相环 | 输出频率自动跟随输入 |
| 实时取频 | 软件实时获取频率 | 触发节奏跟着试验机 |
| 相位对齐 | 闭环比对触发与波形相位 | 拍在目标相位点 |
| 漂移补偿 | 自动补偿频率漂移与相位爬行 | 长时程不跑偏 |
| 同步成像 | 触发脉冲同步控制双目相机 | 左右图同一时刻 |

这套配置的重点在触发链，不在相机分辨率。锁相环把外部载荷波形变成可信的触发节拍，软件实时读频率，双目相机按节拍曝光。先接稳参考信号，再确认相位锁定，最后调相机。

<a id="chinese-section-4"></a>

## 锁相环模块是什么

| 环节 | 作用 |
|---|---|
| 外部参考信号 | 输入的载荷波形节拍 |
| 内部振荡信号 | 被参考信号控制的对象 |
| 频率跟踪 | 输出频率跟随输入频率 |
| 相位控制 | 输出相位跟住输入相位 |

锁相环（PLL）本身是个很成熟的电子学结构：利用外部输入的参考信号控制环路内部振荡信号的频率和相位，最终让输出信号频率对输入信号频率实现自动跟踪。放到疲劳 DIC 里，参考信号来自疲劳试验机的周期性正弦载荷波形，输出则是相机的触发脉冲序列。模块内置在测量系统里，软件还能实时获取频率用于采集控制，不用外挂独立同步仪器。

<a id="chinese-section-5"></a>

## 闭环相位跟踪的三步

| 步骤 | 系统动作 | 目的 |
|---|---|---|
| 比对 | 持续比对触发时序与载荷波形相位 | 发现偏差 |
| 补偿 | 自动补偿频率漂移与相位缓慢偏移 | 消除相位爬行 |
| 触发 | 每循环固定相位点输出触发脉冲 | 同步双目拍照 |

第一步是盯住偏差：系统持续把相机触发时序与载荷波形相位放在一起比对，频率漂了、相位挪了，都能看出来。第二步是自动补偿：频率漂移和相位缓慢偏移（也就是相位爬行）不需要人工改参数，环路自己修。第三步是落点：在每一个疲劳循环内选一个固定相位点——波峰、波谷或者任意指定相位——输出触发脉冲，同步控制双目相机拍照。三步闭环，拍到的才是同一相位的全场数据。

<a id="chinese-section-6"></a>

## 高周与低周的分岔

| 维度 | 短时低周疲劳 | 高周长时程疲劳 |
|---|---|---|
| 循环规模 | 次数少、时程短 | 成千上万到数十万次 |
| 采集方式 | 高速相机连续采集 | 锁相环按相位触发 |
| 数据量 | 可以接受 | 连续拍存不下 |
| 相机 | 高速相机 | 普通工业相机 |
| 工程性 | 单次试验可用 | 可长期执行 |

分岔点不在“精度”而在“时程”。短时间、低周次的疲劳试验，循环数有限，高速相机连续采集能覆盖全过程，事后挑帧也行。到了高周，成千上万次甚至数十万次循环，载荷周期性往复、试验要跑很长时间，连续采集意味着图像存储和计算完全不现实，长时间试验也难以执行，方案不具备工程通用性。所以高周疲劳必须换思路：不追求全帧，而是做到每个循环在固定相位有一帧。

<a id="chinese-section-7"></a>

## 普通工业相机为什么够用

| 条件 | 原因 |
|---|---|
| 每循环只拍固定相位 | 帧需求从连续降到定点 |
| 触发由锁相环给出 | 不依赖相机自由运行 |
| 载荷周期性往复 | 相位点可以重复 |
| 试验时程很长 | 相机多数时间待触发 |

有人会问，高周疲劳不用高速相机吗？恰恰相反。高周试验每个循环只需要固定相位的那几帧，相机大部分时间在等触发脉冲，帧率压力很小；真正难的是触发要准、要跟住相位。锁相环把节拍管住之后，普通工业相机就能承担成像，设备成本与长时间待机都更好安排。高速相机连续采集只适合短时间低周疲劳，搬到高周场景反而把数据量放大。

<a id="chinese-section-8"></a>

## 数十万次循环的数据账

| 项目 | 连续采集 | 按相位抽帧 |
|---|---|---|
| 每循环图像 | 大量 | 少量固定相位 |
| 存储 | 数十万次后失控 | 可控 |
| 计算 | 算不过来 | 只算抽取帧 |
| 试验执行 | 难以持续 | 可长时程运行 |

算一笔粗账就明白。数十万次循环，如果每个循环都连续拍，哪怕每循环只留很短一段，累积图像也是海量，存储、传输和解算三头都顶不住，更别说试验机还在一直转。按相位抽帧后，每个循环只保留波峰、波谷或指定相位的图像，数据体量从“跟时间走”变成“跟循环数走”，而且每循环帧数固定，容量可以提前估算。这也是高周疲劳必须依赖锁相环触发模块的原因：没有它，数据体量控制不住，高周方案不具备实用性。

<a id="chinese-section-9"></a>

## 哪些环节会失锁

锁相环不是接上就完事。常见失锁点有三个。第一是参考信号：载荷波形输出不稳、接触不良或试验机中途切换控制模式，环路拿到的节拍本身就变了。第二是频率漂移与相位爬行：长时间运行时试验机输出频率缓慢变化，环路补偿不及时，触发点会一点点偏离目标相位，单次差别很小，累积起来就不一样了。第三是触发与曝光的配合：触发脉冲给到相机，曝光和传输若有延迟，实际成像时刻也会偏移。这些都要在试验前用真实载荷波形联调确认。

<a id="chinese-section-10"></a>

## 不装锁相环的后果与边界

没有锁相环，高周疲劳试验通常只剩两条路：要么高速相机连续采集，数据量失控，试验跑不长；要么相机按自身固定时序自由运行，拍到的循环相位不固定，后续很难按同一相位对比应变场演化。两条路都谈不上工程通用性。边界也要说清：锁相环解决的是触发时序与数据体量，不解决散斑质量、光照均匀性、试样表面氧化或裂纹遮挡这些成像问题；参考信号本身不稳定时，环路也只能跟着抖。它成立的前提是载荷确实为周期性往复波形，且试验机能给出可用的同步参考信号。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认载荷波形与参考信号

确认试验机输出周期性正弦载荷波形，引出稳定的同步参考信号，检查接口与电平。

### 2. 联调锁相环与实时取频

接入锁相环触发模块，软件实时获取频率，观察输出频率是否自动跟随输入频率。

### 3. 选定触发相位点

与试验目的对齐，确定在波峰、波谷还是任意相位输出触发脉冲。

### 4. 双目相机同步试拍

触发脉冲同步控制双目相机，试拍检查左右图同步性与相位一致性。

### 5. 长时程采集与数据归档

按循环抽帧采集，监控频率漂移与相位爬行补偿状态，按循环序号归档图像。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里承担的是触发与全场采集的整合：系统内置锁相环触发模块，软件实时获取频率，闭环比对相机触发时序与载荷波形相位，自动补偿频率漂移与相位缓慢偏移，并在每个循环固定相位点同步控制双目相机拍照。成立条件有三条：载荷是周期性往复波形，试验机能提供可用的同步参考信号，触发相位点与曝光参数事先联调确认。边界同样明确：它管的是拍得准、拍得省，成不成立还得看散斑和成像质量；如果试验只是短时低周，高速相机连续采集就够用，上锁相环属于配置过剩；如果只做单调拉伸或静载，不需要按循环相位触发，这套触发链就是多余。在短时低周试验里硬上锁相环，流程变复杂、预算也上去，并不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 高周疲劳为什么不能用高速相机一直拍？

数十万次循环的连续图像，存储和计算都顶不住，长时间试验也难以执行。高周要的是每个循环固定相位的一帧，不是每一帧都留下。

### 锁相环只负责触发，相位拍偏了怎么办？

闭环会持续比对触发时序与载荷波形相位，并自动补偿频率漂移和相位缓慢偏移。前提是参考信号稳定，试验前用真实载荷波形联调过。

### 普通工业相机拍高周疲劳，帧率够吗？

够用。相机每个循环只在固定相位点被触发一次，大部分时间在等待触发，帧率压力很小；真正决定成败的是触发时序，而不是相机帧率。

<a id="chinese-section-14"></a>

## 结语

高周疲劳 DIC 的核心矛盾是循环太多、时间太长，而不是单帧精度不够。锁相环把外部载荷波形变成可信的触发节拍，闭环比对、自动补偿、固定相位触发三步走完，普通工业相机就能在数十万次循环里稳定出图，数据体量也压得住。先确认载荷是否周期性往复、参考信号稳不稳，再决定上不上这套模块；短时低周和静载试验，不必把简单问题复杂化。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# DIC in long-duration high-cycle fatigue tests: how the phase-locked loop works

## Contents

- [Executive answer](#english-section-1)
- [Where long-duration fatigue tests get hard](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [What the phase-locked loop module is](#english-section-4)
- [Three steps of closed-loop phase tracking](#english-section-5)
- [The split between high-cycle and low-cycle fatigue](#english-section-6)
- [Why an ordinary industrial camera is enough](#english-section-7)
- [The data account across hundreds of thousands of cycles](#english-section-8)
- [Where the loop can lose lock](#english-section-9)
- [Consequences and boundaries without a phase-locked loop](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

High-cycle fatigue fails on cycle count and test duration, not single-frame accuracy. Over thousands to hundreds of thousands of cycles, continuous imaging is too large to store, too slow to compute and impossible to sustain. A phase-locked loop (PLL) fixes trigger timing: an external reference signal controls the frequency and phase of an internal oscillator, so output frequency tracks input automatically. Software reads frequency live, and every cycle a trigger pulse fires the binocular cameras at fixed phase. Ordinary industrial cameras then suffice; short low-cycle tests need no loop.

<a id="english-section-2"></a>

## Where long-duration fatigue tests get hard

| Difficulty | Manifestation | Consequence |
|---|---|---|
| Many cycles | Hundreds of thousands | Volume explodes |
| Long duration | Continuous loading | Storage lags |
| Phase alignment | Same phase each cycle | Timing drifts |
| Limited frame rate | Industrial cameras | No continuous run |

Fatigue load is a periodic sinusoidal waveform; each cycle passes a peak and a trough. What matters is how the strain field at one phase evolves with cycle count. Machine frequency drifts and phase creeps, so fixed-timing triggers slowly miss the target phase and the offset becomes visible.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Track load frequency | Built-in phase-locked loop | Output tracks input |
| Real-time readout | Software reads frequency | Trigger follows machine |
| Phase alignment | Closed-loop phase comparison | Shoots target phase |
| Drift compensation | Auto-correct drift and creep | No drift over time |
| Synchronised imaging | Trigger pulse fires both cameras | Same-instant frames |

The trigger chain matters, not resolution. The loop turns the load waveform into a trustworthy beat, software reads frequency live, and cameras expose on that beat. Stabilise the reference, confirm phase lock, then tune cameras.

<a id="english-section-4"></a>

## What the phase-locked loop module is

| Element | Role |
|---|---|
| External reference signal | Input load rhythm |
| Internal oscillator | Controlled signal source |
| Frequency tracking | Output follows input |
| Phase control | Output follows input phase |

A phase-locked loop is a mature circuit: an external reference controls the frequency and phase of an internal oscillator, so output frequency tracks input automatically. Here the reference is the machine's sinusoidal load waveform and the output is the camera trigger train. Built into the system, software reads frequency live, with no separate synchroniser.

<a id="english-section-5"></a>

## Three steps of closed-loop phase tracking

| Step | System action | Purpose |
|---|---|---|
| Compare | Trigger timing against load phase | Reveal deviation |
| Compensate | Frequency drift and slow shift | Remove phase creep |
| Trigger | Pulse at fixed phase per cycle | Fire cameras together |

The loop first watches deviation, comparing camera trigger timing with load waveform phase. It then compensates frequency drift and slow phase shift, called phase creep, automatically. Finally it places the shot: at a fixed phase each cycle, peak, trough or chosen phase, a trigger pulse fires the binocular cameras.

<a id="english-section-6"></a>

## The split between high-cycle and low-cycle fatigue

| Aspect | Short low-cycle | High-cycle |
|---|---|---|
| Cycle count | Few, brief | Many, long |
| Acquisition | Continuous high-speed | Phase-triggered |
| Data volume | Acceptable | Too large |
| Camera | High-speed camera | Industrial camera |
| Engineering use | One-off test | Long-term running |

The fork lies in duration, not accuracy. A short low-cycle test has few cycles, so a high-speed camera captures the whole run and frames are picked afterwards. At high cycle counts, periodic reciprocating load and a long run make continuous capture unrealistic to store and compute, the test hard to execute and the approach lacking engineering generality. Keep one frame per cycle at fixed phase.

<a id="english-section-7"></a>

## Why an ordinary industrial camera is enough

| Condition | Reason |
|---|---|
| One fixed phase | Point-based frames |
| Loop supplies trigger | No free-running needed |
| Periodic load | Phase repeats |
| Long duration | Camera mostly waits |

Does high-cycle fatigue need a high-speed camera? The opposite. Each cycle needs only fixed-phase frames, and the camera waits most of the time, so frame-rate pressure is low; accurate phase-locked triggering is the hard part. Once the loop holds the beat, an ordinary industrial camera handles imaging with easier cost and standby. Continuous high-speed capture suits short low-cycle work only.

<a id="english-section-8"></a>

## The data account across hundreds of thousands of cycles

| Item | Continuous capture | Phase sampling |
|---|---|---|
| Frames per cycle | Many | Few fixed phases |
| Storage | Uncontrolled | Manageable |
| Computation | Too slow | Sampled frames only |
| Execution | Hard to sustain | Long-term capable |

A rough account: across hundreds of thousands of cycles, even a short burst per cycle accumulates enormous volume, so storage, transfer and solving buckle. Phase sampling keeps only peak, trough or chosen phase, so volume follows cycle count, and a fixed frame count lets capacity be estimated in advance. Without the trigger module, high-cycle work is not practical.

<a id="english-section-9"></a>

## Where the loop can lose lock

The loop is not set-and-forget. Common failure points: the reference signal, where an unstable waveform, poor contact or mode switch changes the beat; frequency drift and phase creep, where slow output shift outpaces compensation and trigger points edge away, tiny per cycle but cumulative; and trigger-exposure timing, where exposure or transfer delay shifts the imaging instant. Check all three with the real waveform.

<a id="english-section-10"></a>

## Consequences and boundaries without a phase-locked loop

Without a loop, high-cycle fatigue offers two poor options: continuous high-speed capture, where volume explodes and tests cannot run long, or free-running cameras whose cycle phase is not repeatable, so strain evolution at one phase cannot be compared. The loop cannot fix speckle quality, lighting, oxidation or crack occlusion either; an unstable reference passes jitter through. The premise is periodic reciprocating load plus a usable synchronisation signal.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm waveform and reference

Confirm the machine outputs a periodic sinusoidal load waveform, tap a stable reference, and check interface and level.

### 2. Commission loop and readout

Connect the loop trigger module, read frequency live in software, and check output tracks input.

### 3. Select trigger phase

Align with the test objective; choose peak, trough or arbitrary phase.

### 4. Trial-shot both cameras

Fire the binocular cameras from the pulse and check left-right sync and phase consistency.

### 5. Long-run acquisition

Sample frames by cycle, monitor drift and creep compensation, archive images by cycle index.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement integrates triggering with full-field acquisition. A built-in phase-locked loop trigger module, live frequency readout, closed-loop comparison of trigger timing against load phase, automatic compensation of drift and creep, and fixed-phase pulses firing the binocular cameras together. Conditions: periodic reciprocating load, a usable machine reference, pre-tested phase and exposure. Boundaries: speckle and image quality still decide usability; short low-cycle tests already work with continuous high-speed capture, so the loop is excessive configuration; monotonic or static tests need no phase triggering. Forcing it onto a short job adds cost without return.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not record high-cycle fatigue continuously with a high-speed camera?

Continuous images over hundreds of thousands of cycles overwhelm storage and computation; long tests fail. High-cycle work needs one fixed-phase frame per cycle.

### The loop only triggers; what if the phase is off?

The loop keeps comparing trigger timing with load phase and compensates drift and creep, provided the reference is stable and commissioned on the real waveform.

### Is an ordinary industrial camera frame rate enough?

Yes. The camera fires once per cycle at fixed phase and waits otherwise, so frame-rate pressure is low; timing decides success.

<a id="english-section-14"></a>

## Conclusion

High-cycle fatigue DIC fails on cycle count and duration, not single-frame accuracy. With comparison, compensation and fixed-phase triggering, ordinary industrial cameras capture stable images across hundreds of thousands of cycles while data volume stays manageable. Confirm a periodic load and stable reference before adding it; keep short low-cycle or static tests simple.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
