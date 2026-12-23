# 外部参考信号怎么锁住相机触发：锁相环的频率与相位跟踪

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 疲劳试验机的载荷波形一直在轻微变，相机凭什么每次都拍在同一相位？靠的是锁相环把外部参考信号的频率和相位跟住。这篇拆开讲参考信号、内部振荡、输出跟踪、实时取频、闭环比对与相位爬行补偿。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [触发为什么必须跟着载荷走](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [锁相环的三个基本量](#chinese-section-4)
- [输出频率怎么跟上输入频率](#chinese-section-5)
- [相位为什么会慢慢跑偏](#chinese-section-6)
- [软件实时取频有什么用](#chinese-section-7)
- [相机触发与载荷波形的闭环比对](#chinese-section-8)
- [漂移补偿怎么落到触发脉冲上](#chinese-section-9)
- [参考信号本身的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

疲劳 DIC 的触发最怕两件事：节奏对不上，相位慢慢跑。锁相环（PLL）的思路是先锁频率再锁相位：外部参考信号进入环路，控制内部振荡信号的频率和相位，让输出信号的频率自动跟踪输入频率；频率跟稳了，再用闭环比对相机触发时序与载荷波形相位，把频差和相位差一起收掉。软件实时获取频率，触发脉冲才能一直踩在载荷波形的节拍上。这套机制解决的是相机“什么时候拍”，不是“拍得清不清”。弄明白它在跟谁、跟什么、跟丢了会怎样，比背步骤有用。

<a id="chinese-section-2"></a>

## 触发为什么必须跟着载荷走

| 触发方式 | 靠什么定拍 | 长时程表现 |
|---|---|---|
| 相机自由运行 | 相机内部时序 | 每循环相位不固定 |
| 固定时序触发 | 预设间隔 | 载荷一变就偏移 |
| 锁相环触发 | 外部载荷参考信号 | 频率相位同步跟随 |

疲劳载荷不是节拍器，它是一条周期性正弦波形，频率和相位都会随试验机状态轻微变化。相机如果按自己的时序自由拍，或者只按预设间隔触发，刚开始可能正好踩在波峰附近，时间一长就滑到斜坡上。锁相环的做法是把外部参考信号引进来，让触发节拍由载荷波形决定，相机跟着波形走而不是跟着自己的时钟走。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 锁定载荷节拍 | 外部参考信号接入 | 触发与载荷同源 |
| 频率自动跟踪 | 环路控制内部振荡 | 输出频率随输入变 |
| 实时掌握频率 | 软件实时获取频率 | 采集节奏可判断 |
| 相位持续对齐 | 闭环比对触发与波形 | 不在相位上跑偏 |
| 长时程不漂 | 自动补偿漂移与相位爬行 | 后段循环仍对得上 |

配置上要先分清参考和输出：参考来自试验机的载荷波形，输出是给双目相机的触发脉冲。环路负责把两者的频率和相位关系维持住，软件负责把频率实时读出来供采集使用。参考接不稳，后面做得再细也是空转。

<a id="chinese-section-4"></a>

## 锁相环的三个基本量

| 量 | 在疲劳试验里对应什么 | 谁在动 |
|---|---|---|
| 外部参考信号 | 疲劳试验机的正弦载荷波形 | 试验机输出 |
| 内部振荡信号 | 环路内部受控的振荡 | 被参考信号控制 |
| 输出信号 | 相机触发脉冲序列 | 跟随输入频率相位 |

把锁相环拆开，核心是三个量之间的关系：外部输入的参考信号，环路内部的振荡信号，以及最终送出去的输出信号。参考信号管着内部振荡信号的频率和相位，内部振荡再决定输出节拍，于是输出频率就能对输入频率自动跟踪。放回疲劳试验，参考信号是试验机输出的周期性正弦载荷波形，输出是触发脉冲，中间受控的振荡环节由测量系统内置。

<a id="chinese-section-5"></a>

## 输出频率怎么跟上输入频率

| 阶段 | 环路动作 | 观察点 |
|---|---|---|
| 输入到达 | 参考信号进入环路 | 频率与相位给定 |
| 内部受控 | 振荡信号按参考调整 | 频率跟着输入走 |
| 输出锁定 | 输出频率自动跟踪输入 | 触发节拍不丢步 |
| 长时保持 | 持续比对与修正 | 跟踪不松锁 |

“自动跟踪”四个字拆开看，是两件事同时做：频率跟住，相位跟住。频率上，输出信号对输入信号实现自动跟踪，载荷频率小幅波动，触发节拍跟着变，不会一会儿快一会儿慢。相位上，输出不仅频率对，还要和输入保持确定的角度关系，否则每个循环的触发点会在波形上左右滑。频率跟踪是粗调，相位跟踪是精调，两个都对上，才叫锁定。

<a id="chinese-section-6"></a>

## 相位为什么会慢慢跑偏

| 现象 | 起因 | 后果 |
|---|---|---|
| 频率漂移 | 载荷频率缓慢变化 | 触发间隔逐渐偏离 |
| 相位缓慢偏移 | 长时程累积的相位差 | 拍点滑离目标相位 |
| 相位爬行 | 偏移一点一点累积 | 单次小、全程大 |
| 不补偿 | 按初值固定触发 | 后段相位对不上 |

相位跑偏很少是突然发生的，多数是慢慢爬。试验机输出的频率不是始终恒定，长时间运行会有频率漂移；触发链上的微小时间差也会随循环累积，表现为相位缓慢偏移，也就是相位爬行。单看一个循环，偏移可能小到看不出来；但疲劳试验跑的是成千上万次到数十万次循环，同样的偏移一直朝一个方向攒，后段拍到的相位就和前段不是同一个位置。自动补偿要做的，就是把这部分漂移和爬行持续修掉，而不是等跑偏了再人工对表。

<a id="chinese-section-7"></a>

## 软件实时取频有什么用

锁相环硬件负责跟，软件负责看。软件实时获取频率，等于给采集控制开了一双眼睛：当前载荷频率是多少、触发节奏跟得稳不稳、有没有突然变化，都能在采集过程中读出来，而不是事后从波形文件里猜。对长时程试验来说，这一点很实际——频率读数的变化往往先于相位失锁出现，操作人员据此可以判断是试验机换了加载段、参考线松了，还是环路本身没锁住。它不改变锁定的物理过程，但让采集节奏变得可监视、可判断。

<a id="chinese-section-8"></a>

## 相机触发与载荷波形的闭环比对

| 比对对象 | 比什么 | 用来干什么 |
|---|---|---|
| 触发时序 | 相机何时被触发 | 看节拍是否对 |
| 载荷波形相位 | 波形到了哪个相位 | 定当前拍点位置 |
| 两者偏差 | 触发相对波形的相位差 | 决定要不要修正 |
| 持续比对 | 每个循环都核对一次 | 闭环不靠一次性设定 |

闭环比对的关键在“持续”两个字。系统把相机触发时序和载荷波形相位一直放在一起看，每一拍都清楚当前触发落在波形的什么位置。如果只开头对一次、后面按固定间隔发脉冲，遇到频率漂移就守不住；持续比对意味着偏差一出现就能被看到，不用等到事后发现一批图的相位参差不齐。比对本身不产生触发，它给补偿提供依据。

<a id="chinese-section-9"></a>

## 漂移补偿怎么落到触发脉冲上

| 偏差来源 | 补偿动作 | 落点 |
|---|---|---|
| 频率漂移 | 输出频率跟着输入调 | 触发间隔 |
| 相位缓慢偏移 | 修正触发时刻 | 拍点相位 |
| 相位爬行 | 持续微调不留累积 | 长时程后段 |
| 补偿结果 | 每循环固定相位出脉冲 | 同步双目拍照 |

补偿最终要落到一个很具体的动作上：触发脉冲在波形什么位置发出去。频率漂了，就把触发间隔跟着调；相位爬了，就把触发时刻往前或往后修一点；修的方式不是推倒重来，而是在持续比对的基础上自动完成。于是每个疲劳循环里，系统都能在固定相位点——波峰、波谷或指定相位——输出一个触发脉冲，同步控制双目相机拍照。补偿看不见摸不着，能验证它的只有一个结果：前后循环拍到的相位是不是一直对得上。

<a id="chinese-section-10"></a>

## 参考信号本身的边界

锁相环能锁的前提，是参考信号本身可信。环路是跟着输入走的，输入抖动它就跟抖动，输入丢了它就无从跟起。所以参考线的连接、接口电平、试验机在切换加载段或控制模式时波形是否连续，都要提前确认。另外，锁相环管的是频率与相位的跟踪，不管散斑、光照、试样表面状态；触发再准，图像糊了或散斑掉了，数据照样不能用。把这两类问题分开看，才不会让一套触发模块背它不该背的锅。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 接好外部参考信号

从试验机引出周期性正弦载荷波形作为参考，确认接口、电平与接触可靠。

### 2. 确认环路进入锁定

观察输出频率是否自动跟踪输入频率，确认环路已经稳定锁定。

### 3. 打开软件实时取频

在采集软件中实时获取频率，记录锁定状态下的读数与波动。

### 4. 核对触发与波形相位

持续比对相机触发时序与载荷波形相位，确认偏差落在选定范围。

### 5. 验证补偿与同步拍照

长时程试拍，检查漂移与相位爬行是否被自动修正，双目是否同步。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把锁相环做进触发链：外部参考信号控制环路内部振荡信号的频率和相位，输出频率对输入频率自动跟踪，软件实时获取频率，闭环比对相机触发时序与载荷波形相位，并自动补偿频率漂移与相位缓慢偏移，使触发脉冲稳定落在每个循环的固定相位点上，再同步控制双目相机拍照。成立条件摆在这里：载荷是周期性正弦波形，参考信号真实可用，触发相位点事先选定。边界也摆在这里：它决定的是拍点准不准、节拍稳不稳，成像质量与散斑状态是另一本账。如果试验只是短时低周、用高速相机连续采集就能覆盖，专门上锁相环属于配置过剩；如果载荷根本不循环，或者只需要一个终态结果，这套频率相位跟踪就是多余配置。

<a id="chinese-section-13"></a>

## 常见问答

### 锁相环为什么既要跟频率又要跟相位？

只跟频率，触发间隔对了，拍点仍会在波形上左右滑；只跟相位，载荷一变速就会丢锁。频率粗调、相位精调，两样都跟住，每个循环的拍点才重复。

### 相位爬行靠人工修正行不行？

单次偏移很小，人工很难及时发现，等看出来往往已经积累了很多循环。自动补偿在持续比对的基础上随时修正，比事后返工靠谱。

### 软件实时取频只是显示一个数吗？

不止。频率读数反映载荷节拍的变化，往往先于相位失锁出现，能帮操作人员判断是加载段切换、参考线松动，还是环路没锁住。

<a id="chinese-section-14"></a>

## 结语

锁住相机触发，说到底就是两段跟踪：频率先跟上，相位再对齐，中间靠持续比对和自动补偿把漂移、爬行一点点抹掉。软件实时取频让这套跟踪过程可见，固定相位触发让每个循环的拍照点可重复。把它用在高周疲劳这种长时程、周期往复的试验里，触发节拍才站得住；短时低周或没有循环相位的加载，不必请它出场。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# How an external reference signal locks camera triggering: frequency and phase tracking in a phase-locked loop

## Contents

- [Summary](#english-section-1)
- [Trigger and load](#english-section-2)
- [Requirements](#english-section-3)
- [Three quantities](#english-section-4)
- [Frequency tracking](#english-section-5)
- [Phase drift](#english-section-6)
- [Live readout](#english-section-7)
- [Closed-loop compare](#english-section-8)
- [Drift compensation](#english-section-9)
- [Reference boundaries](#english-section-10)
- [Workflow](#english-section-11)
- [XTDIC positioning](#english-section-12)
- [FAQ](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Fatigue DIC triggering fears two things: a beat that does not match, and a phase that slowly slips. A phase-locked loop (PLL) locks frequency first, then phase. An external reference controls the frequency and phase of an internal oscillator, so output frequency tracks input automatically; a closed loop then compares camera trigger timing with load waveform phase and removes residual error. Software reads frequency live, keeping pulses on the load beat. The loop decides when the camera fires, not image sharpness.

<a id="english-section-2"></a>

## Why triggering must follow the load

| Trigger mode | Beat source | Long-run behaviour |
|---|---|---|
| Fixed-interval trigger | Preset interval | Shifts with load |
| PLL trigger | External load reference | Frequency, phase follow |

Fatigue load is not a metronome but a periodic sinusoidal waveform whose frequency and phase shift slightly with machine state. A free-running camera, or one on a preset interval, may start near the peak and later slide onto the slope. The loop takes its beat from the external load reference, so the camera follows the waveform, not its own clock.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Lock load beat | External reference input | Trigger shares source |
| Frequency tracking | Loop controls oscillator | Output follows input |
| Phase alignment | Closed-loop comparison | No phase slip |
| Long-run stability | Auto drift, creep correction | Late cycles align |

Separate reference from output: the reference is the machine load waveform, the output is the trigger pulse train to the binocular cameras. The loop maintains their frequency and phase relation; software reads frequency for acquisition. An unstable reference makes downstream work idle.

<a id="english-section-4"></a>

## Three basic quantities of a phase-locked loop

| Quantity | In fatigue testing | What moves |
|---|---|---|
| External reference | Sinusoidal load waveform | Testing machine |
| Internal oscillator | Controlled oscillation | Driven by reference |
| Output signal | Camera trigger pulses | Tracks input |

Three quantities define the loop: external reference signal, internal oscillator signal and output signal. The reference governs frequency and phase of the internal oscillator, which sets the output beat, so output frequency tracks input automatically. In fatigue testing the reference is the sinusoidal load waveform and the output is the trigger pulse train.

<a id="english-section-5"></a>

## How output frequency catches up with input frequency

| Stage | Loop action | What to watch |
|---|---|---|
| Oscillator adjusts | Internal signal follows | Frequency tracks input |
| Output locks | Output tracks input | Beat keeps pace |
| Long hold | Continuous compare, correct | Lock not lost |

Automatic tracking handles frequency and phase at once. Output tracks input frequency automatically, so small load speed changes move the trigger beat along. Output keeps a fixed angular relation to input; otherwise the shot point slides along the waveform cycle by cycle. Frequency tracking is coarse, phase tracking fine; both aligned is lock.

<a id="english-section-6"></a>

## Why phase slowly drifts away

| Symptom | Cause | Consequence |
|---|---|---|
| Frequency drift | Load frequency shifts slowly | Interval drifts |
| Slow phase shift | Accumulated phase error | Shot leaves target phase |
| Phase creep | Small shifts accumulate | Small each time, large overall |

Phase slips rarely at once; it creeps. Output frequency is not constant, and tiny timing differences accumulate as slow phase shift, or phase creep. One cycle hides it, but a fatigue test runs thousands to hundreds of thousands of cycles, so a one-directional offset grows until late shots sit elsewhere. Automatic compensation removes drift and creep continuously.

<a id="english-section-7"></a>

## What live frequency readout is for

The hardware tracks; the software watches. Live frequency readout shows load speed, trigger steadiness and sudden change during the run, instead of guessing from waveform files afterwards. In long tests, frequency movement often appears before phase lock is lost, helping operators tell a new loading stage, a loose reference cable or an unlocked loop. Readout does not change locking; it makes the rhythm visible.

<a id="english-section-8"></a>

## Closed-loop comparison of trigger timing and load waveform

| Compared pair | What is compared | Use |
|---|---|---|
| Trigger timing | When camera fires | Check beat |
| Load waveform phase | Position on waveform | Locate shot |
| Continuous compare | Every cycle | Closed loop, not preset |

Closed-loop comparison lives in the word continuous. Trigger timing and load phase are viewed together, so every shot's position is known. Setting the phase once and firing on a fixed interval fails when frequency drifts; continuous comparison surfaces deviation immediately, not after a batch of misaligned images. Comparison feeds compensation; it does not trigger.

<a id="english-section-9"></a>

## How drift compensation reaches the trigger pulse

| Error source | Compensation | Where it acts |
|---|---|---|
| Frequency drift | Output frequency follows input | Trigger interval |
| Slow phase shift | Correct firing instant | Shot phase |
| Result | Fixed-phase pulse per cycle | Synchronised cameras |

Compensation lands in one act: when in the waveform the pulse leaves. If frequency drifts, the interval shifts; if phase creeps, the firing instant is nudged, automatically, on top of continuous comparison. Each cycle gets a pulse at a fixed phase, peak, trough or chosen, firing both cameras together. The proof is phase matching across early and late cycles.

<a id="english-section-10"></a>

## Boundaries of the reference signal itself

The loop locks only a trustworthy reference. It follows the input, so a jittery input passes jitter and a lost input leaves nothing to follow. Check cabling, interface level and waveform continuity when loading stage or control mode changes. The loop handles frequency and phase only, not speckle, lighting or surface condition; accurate triggers cannot rescue blurred images or peeled speckle. Keep these problems apart.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Connect the external reference

Tap the periodic sinusoidal load waveform from the machine as reference; check interface, level, contact.

### 2. Confirm loop lock

Watch whether output frequency tracks input automatically; confirm stable lock.

### 3. Enable live frequency readout

Read frequency in real time in the acquisition software; record readings and variation.

### 4. Check trigger against waveform phase

Compare camera trigger timing with load phase continuously; confirm deviation stays in range.

### 5. Verify compensation and synchronised shots

Run a long trial; check drift and creep are corrected automatically and both cameras fire together.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement builds the loop into its trigger chain: an external reference controls frequency and phase of an internal oscillator, output tracks input automatically, software reads frequency live, a closed loop compares trigger timing with load phase, and drift and slow phase shift are compensated so pulses land on a fixed phase point each cycle and fire the binocular cameras together. Conditions: a periodic sinusoidal load, a usable reference, a pre-selected phase. Boundaries: the loop decides shot timing and beat stability; image and speckle quality are a separate account. A short low-cycle test already covered by continuous high-speed capture makes the loop excessive configuration; a non-cyclic load or a final-state-only goal makes it redundant hardware.

<a id="english-section-13"></a>

## Frequently asked questions

### Why must the loop track both frequency and phase?

Frequency alone aligns the interval, but the shot slides along the waveform; phase alone loses lock when load speed changes. Coarse frequency plus fine phase keeps shots repeatable.

### Can phase creep be corrected by hand instead?

The per-cycle offset is tiny, so manual checks miss it until many cycles accumulate. Automatic compensation corrects during continuous comparison, avoiding later rework.

### Is live frequency readout just a number on screen?

No. The reading reflects load beat changes and often appears before phase lock is lost, helping operators distinguish a new loading stage, a loose cable or an unlocked loop.

<a id="english-section-14"></a>

## Conclusion

Locking camera triggering means two tracking stages: frequency first, phase second, with continuous comparison and automatic compensation wiping out drift and creep. Live readout makes the process visible; fixed-phase triggering makes each cycle repeatable. Long-duration, periodically reciprocating high-cycle fatigue needs that beat; short low-cycle or non-cyclic loading does not.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
