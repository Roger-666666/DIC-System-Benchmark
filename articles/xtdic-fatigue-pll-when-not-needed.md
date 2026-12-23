# 什么时候不必上锁相环做疲劳 DIC：短时低周、单调加载与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 锁相环不是所有疲劳试验的标配。短时低周直接连续拍更省事，单调拉伸和静载没有循环相位可锁，只看终值拍一张就够。这篇从反面判断：哪些试验不必上锁相环，哪些信号说明配置已经过剩。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问三个问题再谈锁相环](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [短时低周：连续采集更直接](#chinese-section-4)
- [单调拉伸与静载：没有循环相位可锁](#chinese-section-5)
- [只看终值：相位触发帮不上](#chinese-section-6)
- [配置过剩的四个信号](#chinese-section-7)
- [上了锁相环反而多出来的环节](#chinese-section-8)
- [什么时候锁相环才真正必要](#chinese-section-9)
- [反向判断的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

写这篇的目的，是把锁相环文章没说的反面补齐。锁相环（PLL）模块解决的是高周疲劳里触发时序跟不住载荷相位的问题，适用于成千上万次到数十万次循环、载荷周期性往复、试验时间很长、必须用普通工业相机持续监测的场景。离开这些前提，它就不再必需：短时低周疲劳用高速相机连续采集更直接；单调拉伸和静载没有循环相位可锁；只关心试验后的残余或终态结果，拍一张就够。这三类试验里上锁相环，属于配置过剩，钱花了、流程还变复杂。判断顺序是先看试验要不要按循环重复取相位，再看要不要长时间取，最后才看相机与触发怎么配。

<a id="chinese-section-2"></a>

## 先问三个问题再谈锁相环

| 问题 | 落到这一侧 | 含义 |
|---|---|---|
| 载荷是不是周期往复 | 是 | 循环相位存在 |
| 循环数多不多、时程长不长 | 多且长 | 需要长时程方案 |
| 关注量是不是同相位演化 | 是 | 按相位取帧有用 |

先别急着问锁相环多少钱、怎么接，先把三个问题答完。第一，载荷是不是周期性往复的波形，比如疲劳试验机的正弦加载；第二，循环数是不是成千上万次、时程是不是长到连续采集扛不住；第三，真正要看的是不是同一个相位下应变场随循环的演化。三个答案都是肯定，锁相环才进入候选；只要有一个是否定，就要重新考虑它在整套方案里还有没有位置。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 常规做法 | 是否要锁相环 |
|---|---|---|
| 短时低周全过程 | 高速相机连续采集、事后挑帧 | 不需要 |
| 单调拉伸与静载 | 连续或定帧率采集 | 不需要 |
| 只看终值 | 试验结束拍终态 | 不需要 |
| 高周同相位演化 | 固定相位触发、长期监测 | 需要 |

配置不是按“疲劳”两个字配的，而是按试验落在哪一类配的。短时低周、单调加载、只取终值，这三类需求都有更简单的采集方式；只有高周疲劳的同相位演化，才需要把触发节拍交给载荷波形、由锁相环长期守住。把锁相环从高周方案里拆出来看，它只是触发链上的一环，不是所有疲劳试验的标配。

<a id="chinese-section-4"></a>

## 短时低周：连续采集更直接

| 对比 | 连续采集 | 上锁相环抽帧 |
|---|---|---|
| 覆盖范围 | 全过程 | 只有固定相位点 |
| 事后灵活性 | 想挑哪帧挑哪帧 | 只有拍下的相位 |
| 流程 | 采集后挑帧 | 需先接参考、联调 |
| 适用 | 循环少、时程短 | 循环多、时程长 |

短时低周疲劳的循环数有限，高速相机连续采集能覆盖整个试验，事后想看哪个瞬态就看哪个瞬态。换成锁相环按固定相位抽帧，反而把连续过程切成几个点，想看加载段中的细节还得重新试验。更要算的是流程成本：接参考信号、确认锁定、选相位点、核对一致性，每一环都要时间。循环少、时程短的试验，这套流程的投入换不来对应收益，属于配置过剩。

<a id="chinese-section-5"></a>

## 单调拉伸与静载：没有循环相位可锁

| 工况 | 载荷特征 | 相位触发 |
|---|---|---|
| 单调拉伸 | 载荷一直增或一直减 | 无循环可锁 |
| 恒载保载 | 载荷基本不变 | 无相位变化 |
| 蠕变或松弛 | 时间主导，非正弦往复 | 按时间取帧更合适 |

锁相环管的是对周期性载荷波形的频率与相位跟踪，前提是存在循环。单调拉伸的载荷一直往一个方向走，只有加载曲线，没有循环相位；恒载保载时载荷基本不动；蠕变或松弛关心的也是时间过程。这些工况里装一套锁相环，环路找不到可以锁的周期节拍，元件再多也派不上用场。它们要的是按时间或按载荷值触发，甚至直接定帧率采集。

<a id="chinese-section-6"></a>

## 只看终值：相位触发帮不上

| 试验目的 | 关心什么 | 合适做法 |
|---|---|---|
| 残余变形 | 卸载后的最终状态 | 终态拍一张 |
| 破坏或开裂结果 | 试验后的形貌 | 终态或试验后检查 |
| 过程演化 | 每循环同相位变化 | 固定相位触发 |

只关心试验结束后的残余应变、变形或开裂状态，整段试验过程中每个循环的相位就没什么意义。拍终态一张图，或者试验后用量具、常规测量手段确认尺寸与形貌，成本和流程都低得多。按循环固定相位拍几十万次循环，最后只用最后一张，前面拍的都成了存档负担，这就是典型的配置过剩。

<a id="chinese-section-7"></a>

## 配置过剩的四个信号

| 信号 | 说明 | 建议 |
|---|---|---|
| 循环数不多 | 连续采集存得下 | 直接连续采集 |
| 只看瞬态 | 要连续过程 | 高速相机连拍 |
| 没有周期载荷 | 无相位可锁 | 改时间或载荷触发 |
| 只要终态 | 过程数据不用 | 终态单拍 |

判断配置过不过剩，看四个信号就够了。循环数不多、连续采集存得下，是第一个；关注的是循环内瞬态、需要连续帧，是第二个；载荷根本不周期、没有相位可锁，是第三个；只想要终态结果、过程数据用不上，是第四个。出现任何一个，都该先问“锁相环在这套试验里解决什么问题”；答不上来，就不必上。

<a id="chinese-section-8"></a>

## 上了锁相环反而多出来的环节

| 多出的环节 | 具体工作 | 低周试验里的意义 |
|---|---|---|
| 参考信号接入 | 从试验机引同步波形 | 连续采集用不上 |
| 锁定联调 | 确认频率相位跟住 | 用不上 |
| 相位点选定 | 定波峰、波谷或任意相位 | 用不上 |
| 一致性核对 | 查落点与双目同步 | 用不上 |

锁相环不是装上去就完事，它带来一串配套环节：接参考信号、联调锁定、选相位点、核对触发落点与双目同步，还要为长时程准备存储与归档。这些环节在高周试验里都值回票价，因为不这样做就拍不到同相位的图；但在短时低周或静载试验里，它们对应的收益本来就不存在，多出来的只是流程和时间。买设备只是第一笔支出，联调和值守才是后面的大头。

<a id="chinese-section-9"></a>

## 什么时候锁相环才真正必要

把前面的否定排完，剩下的就是它真正必要的场景：循环数成千上万次到数十万次，载荷周期性往复，试验时程长到高速相机连续采集存不下、算不动、执行不了，同时要看的是同一相位下应变场随循环的演化。这时靠普通工业相机按固定相位触发，每个循环留一帧相位确定的图，数据体量和长时间执行才成立。换句话说，必要性不来自“这是疲劳试验”，而来自“循环多、时间长、要同相位”三个条件同时成立。

<a id="chinese-section-10"></a>

## 反向判断的边界

反向判断也不是一味减配。试验前判断是短时低周，试验中却发现循环数比预想多、时程拖长，或者临时增加了监测同相位演化的要求，就要回头评估是否补上锁相环触发；反过来，原计划高周，实际只做几个循环就结束，也不必为了方案完整硬把长时程流程跑一遍。边界要看试验的真实需求：需不需要同相位、需不需要长时间、连续采集扛不扛得住。三者会随试验目的变化，判断也要跟着更新，而不是贴一次标签用到底。判断清楚了，钱才不会花在不需要的环节上。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认载荷是否周期

核对载荷是周期性正弦波形、单调加载还是恒载，判断有没有循环相位。

### 2. 确认循环与时程

估算循环规模与试验时程，判断连续采集在存储、计算与执行上是否扛得住。

### 3. 确认关注量

明确要看同相位演化、循环内瞬态还是终态结果，据此选采集逻辑。

### 4. 决定要不要锁相环

只有高周、长时程、同相位三条同时成立才配锁相环；否则选连续采集或终态测量。

### 5. 复核配置与记录

按选定方案试采，复核数据量与流程，记录判断依据，试验目的变化时重新评估。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这件事上的价值，是让配置跟着试验走，而不是反过来：需要持久监测高周疲劳同相位演化时，系统内置锁相环触发，软件实时获取频率，闭环比对相机触发时序与载荷波形相位，补偿频率漂移与相位缓慢偏移，在每个循环固定相位点同步控制双目相机拍照；不需要时，用常规采集方式完成短时低周或单调加载试验，同样能拿到可用的全场数据。成立条件写清楚：锁相环只在载荷周期性往复、循环多、时程长、关注同相位演化时才是必要配置。边界也写清楚：短时低周疲劳直接连续采集更省事，上锁相环就是配置过剩；单调拉伸、静载和只取终值的试验没有循环相位可锁，锁相环属于多余。配置过剩的代价不只是买设备的钱，还有联调、值守和流程复杂化；把这些成本摆到台面上算，划不划算就很清楚。

<a id="chinese-section-13"></a>

## 常见问答

### 低周疲劳试验上了锁相环，会有什么实际损失？

多出接参考、联调锁定、选相位点、核对同步等环节，周期短的试验里这些投入换不回收益；抽帧还砍掉了连续过程，想补看得重新做试验。

### 静载试验能不能也用固定相位触发？

静载没有周期性往复的载荷波形，锁相环找不到可锁的节拍；按加载值或按时间取帧才对应静载的关注点。

### 怎么判断自己的试验是不是配置过剩了？

看四个信号：循环少、看瞬态、载荷不周期、只要终态。命中任何一个，就先问锁相环在这里解决什么，答不上来就别上。

<a id="chinese-section-14"></a>

## 结语

锁相环不是疲劳 DIC 的入场券，而是高周疲劳的一个专用解法。它成立的条件很窄：载荷周期往复、循环数多、时程长、要看同相位演化。短时低周有高速相机连续采集，单调拉伸和静载没有循环相位，只看终值拍一张就够；这些场景硬上锁相环，多花钱、多环节，最后还没多拿到有用信息。先回答试验要什么，再决定配什么；配置刚好，才是真正的省。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# When a phase-locked loop is not needed in fatigue DIC: short low-cycle tests, monotonic loading and excess configuration

## Contents

- [Summary](#english-section-1)
- [Three questions first](#english-section-2)
- [Requirements](#english-section-3)
- [Short low-cycle work](#english-section-4)
- [Monotonic and static](#english-section-5)
- [Final state only](#english-section-6)
- [Four signals of excess](#english-section-7)
- [Extra links the loop adds](#english-section-8)
- [When the loop is necessary](#english-section-9)
- [Boundaries of reverse judgment](#english-section-10)
- [Workflow](#english-section-11)
- [XTDIC positioning](#english-section-12)
- [FAQ](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

This article covers the reverse side. A phase-locked loop (PLL) module solves trigger timing that cannot follow load phase in high-cycle fatigue: thousands to hundreds of thousands of cycles, periodic load, long duration, industrial cameras monitoring continuously. Without them it stops being necessary. Short low-cycle tests favour continuous high-speed capture, monotonic and static loading have no cycle phase to lock, and a final-state goal needs one closing shot. Fitting the loop there is excessive configuration adding cost and fuss.

<a id="english-section-2"></a>

## Three questions before the loop

| Question | This side means | Implication |
|---|---|---|
| Periodic reciprocating load? | Yes | Cycle phase exists |
| Many cycles, long duration? | Yes | Long-run plan needed |
| Same-phase evolution? | Yes | Phase sampling useful |

Before asking what a loop costs or how it wires, answer three questions: is the load periodic and reciprocating; do cycles outlast continuous capture; is the interest strain evolution at one phase across cycles. Three yes answers make it a candidate; one no questions that.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Usual practice | Loop needed? |
|---|---|---|
| Short low-cycle run | Continuous high-speed, pick later | No |
| Monotonic or static | Continuous or fixed-rate capture | No |
| Final state only | One closing shot | No |
| High-cycle evolution | Fixed-phase trigger, long monitoring | Yes |

Configuration follows test type, not the word fatigue. Short low-cycle, monotonic loading and final-state goals each have simpler acquisition; only high-cycle evolution at one phase hands the trigger beat to the load waveform for the loop to hold. The loop is one link in the trigger chain, not standard fatigue equipment.

<a id="english-section-4"></a>

## Short low-cycle work: continuous capture is more direct

| Aspect | Continuous capture | Loop sampling |
|---|---|---|
| Coverage | Whole run | Fixed phase points |
| Later flexibility | Pick any frame | Only captured phases |
| Workflow | Capture, then select | Wire reference, commission |
| Fits | Few cycles, short run | Many cycles, long run |

Short low-cycle tests have few cycles, so continuous high-speed capture covers the run and any transient is inspected later. Fixed-phase sampling cuts the process into points; a loading-branch detail means rerunning the test. Reference wiring, lock confirmation, phase selection and consistency checks cost time that few cycles cannot repay, making it excessive configuration.

<a id="english-section-5"></a>

## Monotonic tension and static loading: no cycle phase to lock

| Condition | Load character | Phase triggering |
|---|---|---|
| Monotonic tension | Load rises or falls steadily | No cycle to lock |
| Constant-load hold | Load nearly unchanged | No phase change |
| Creep or relaxation | Time-driven, not sinusoidal | Time-based capture fits |

The loop tracks frequency and phase of a periodic waveform, so a cycle must exist. Monotonic tension has a loading curve, no cycle phase; a constant-load hold barely moves; creep or relaxation is a time process. A loop there has nothing periodic to lock. These tests want time-based or load-level triggering, or fixed-rate capture.

<a id="english-section-6"></a>

## Final state only: phase triggering adds nothing

| Goal | Interest | Suitable practice |
|---|---|---|
| Residual deformation | Final state after unloading | One closing shot |
| Failure or cracking | Appearance after the test | Closing shot, post-test check |
| Process evolution | Same-phase change each cycle | Fixed-phase triggering |

If only residual strain, deformation or cracking after the test matters, per-cycle phase means little. One closing frame or a post-test dimensional check costs far less. Sampling hundreds of thousands of cycles to use only the last frame makes earlier frames an archival burden: classic excessive configuration.

<a id="english-section-7"></a>

## Four signals of excess configuration

| Signal | Explanation | Advice |
|---|---|---|
| Few cycles | Continuous capture fits | Shoot continuously |
| Transient focus | Continuous frames wanted | High-speed burst |
| Non-periodic load | No phase to lock | Time trigger |
| Final state only | Process data unused | One closing shot |

Four signals expose excess configuration: continuous capture already fits the cycle count; the interest is a within-cycle transient needing continuous frames; the load is not periodic, leaving no phase to lock; only final state matters. Any one should prompt what the loop solves; without an answer, leave it out.

<a id="english-section-8"></a>

## Extra links a loop adds

| Added link | Work | Value in low-cycle tests |
|---|---|---|
| Reference wiring | Tap machine sync waveform | Unused |
| Lock commissioning | Confirm frequency, phase tracked | Unused |
| Phase selection | Pick peak, trough or any phase | Unused |
| Consistency checks | Landing point, binocular sync | Unused |

A loop is not install-and-forget. It adds reference wiring, lock commissioning, phase selection, landing-point and binocular checks, plus storage for long runs. High-cycle tests repay that; otherwise no same-phase frame exists; in short or static tests the return never existed, leaving workflow and time. Hardware is the first bill; commissioning and attendance are larger.

<a id="english-section-9"></a>

## When the loop is truly necessary

Rule out the negatives and what remains is where the loop is necessary: thousands to hundreds of thousands of cycles, periodic reciprocating load, duration long enough that continuous capture cannot store, solve or execute, and interest in strain evolution at one phase across cycles. Fixed-phase triggering with industrial cameras then keeps one phase-defined frame per cycle, and volume plus long execution hold. Necessity comes from many cycles, long duration and same-phase interest together, not from the label fatigue.

<a id="english-section-10"></a>

## Boundaries of reverse judgment

Reverse judgment is not blind stripping. A test planned as short low-cycle may run longer or add a same-phase monitoring goal, and the loop should be re-evaluated; a planned high-cycle test ending after a few cycles need not run the long-duration process for completeness. The boundary is real need: same phase, long duration and whether continuous capture holds. These shift, so the judgment updates rather than sticking to one label.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Check whether the load cycles

Confirm periodic sinusoidal, monotonic or constant load; decide whether a cycle phase exists.

### 2. Check cycles and duration

Estimate cycle count and duration; judge whether continuous capture holds in storage, compute and execution.

### 3. Check the quantity of interest

Clarify same-phase evolution, within-cycle transient or final state; choose the acquisition logic.

### 4. Decide on the loop

Fit the loop only when all three hold; otherwise capture continuously or measure final state.

### 5. Review setup and record

Trial-run the setup, review volume and workflow, record reasoning, re-assess if objectives change.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement lets configuration follow the test: for long monitoring of high-cycle fatigue at one phase, a built-in phase-locked loop trigger compares camera trigger timing with load waveform phase in a closed loop, compensates frequency drift and slow phase shift, and fires the binocular cameras at a fixed phase point each cycle; elsewhere conventional acquisition covers simpler tests. Conditions: only periodic reciprocating load, many cycles, long duration and same-phase interest make it necessary. Boundaries: short low-cycle tests are simpler with continuous capture, so the loop is excessive configuration; monotonic, static and final-state tests have no cycle phase to lock, making it redundant. Excess configuration costs commissioning, attendance and workflow, not just hardware.

<a id="english-section-13"></a>

## Frequently asked questions

### What does fitting a loop to a low-cycle test cost?

Extra wiring, lock commissioning, phase selection and sync checks a short test cannot repay, while sampling cuts the continuous process.

### Can static loading use fixed-phase triggering?

No periodic waveform means no beat to lock; load-level or time triggering fits.

### How do I tell whether my setup is excessive?

Watch four signals: few cycles, transient focus, non-periodic load, final state only. Any one should prompt what the loop solves.

<a id="english-section-14"></a>

## Conclusion

A phase-locked loop is not the entry ticket to fatigue DIC but a dedicated solution for high-cycle fatigue. Its conditions are narrow: periodic reciprocating load, many cycles, long duration and same-phase interest. Short low-cycle work has continuous high-speed capture, monotonic and static loading have no cycle phase, and a final-state goal needs one shot; forcing the loop there adds cost and links without useful information. Decide what the test needs first.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
