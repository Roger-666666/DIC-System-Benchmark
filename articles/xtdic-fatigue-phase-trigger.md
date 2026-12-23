# 波峰、波谷还是任意相位：固定相位触发能拿到什么

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 疲劳试验每个循环都有波峰、波谷和中间的任意相位。相机拍在哪儿，决定了拿到的图能不能互相对比。这篇讲清固定相位点触发能拿到什么、三种相位点怎么选、双目怎么同步，以及哪些结果它天生给不了。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么相位点比帧数更值钱](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [三种相位点怎么选](#chinese-section-4)
- [固定相位点上的触发脉冲](#chinese-section-5)
- [双目同步：左右图同一瞬间](#chinese-section-6)
- [相位一致性怎么核对](#chinese-section-7)
- [按相位取帧拿得到与拿不到](#chinese-section-8)
- [换相位点与中途调整](#chinese-section-9)
- [相位触发的成立条件与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定相位触发拿到的不是更多图，而是可比的图。疲劳试验的载荷是周期性正弦波形，每个循环都有波峰、波谷和介于两者之间的任意相位。测量系统在每个循环的同一个相位点输出触发脉冲，同步控制双目相机拍照，于是第几个循环拍的、拍在波形的哪个位置，都是确定的。这样前后循环的应变场可以按相位直接对比，循环间的演化才看得出来。代价是放弃了循环内的其余时刻；要看整个过程，得靠连续采集，那是低周短时试验的路子。相位点选波峰、波谷还是中间某个位置，取决于关心的力学状态，而不是哪个点好拍。

<a id="chinese-section-2"></a>

## 为什么相位点比帧数更值钱

| 比较项 | 多拍帧 | 固定相位触发 |
|---|---|---|
| 图的数量 | 多 | 每循环少数几帧 |
| 相位是否知道 | 事后对波形 | 拍时就确定 |
| 循环间可比性 | 需要筛选 | 同相位直接比 |
| 数据压力 | 随时程增长 | 与循环数成比例 |

疲劳试验真正想看的是同一相位下应变场随循环次数怎么变。相机如果只是拍得多，帧的相位要靠事后对着载荷波形一帧帧挑，循环一多，筛选本身就成了大工程，还会因为相位不齐而失去可比性。固定相位触发把相位信息前置到拍摄时刻：脉冲发在波形的哪个位置，图就是哪个相位的。帧数少了，可用性反而高了。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 同相位对比 | 每循环固定相位输出触发脉冲 | 相位一致 |
| 相位可选 | 波峰、波谷或任意相位 | 对准关注状态 |
| 双目同步 | 触发脉冲同步控制双目相机 | 左右图同一时刻 |
| 节拍不漂 | 闭环比对触发与波形相位 | 循环间不跑偏 |
| 数据可控 | 只取固定相位点 | 存储计算可承受 |

配置的核心是把“拍哪里”交给载荷波形决定。锁相环触发让脉冲落在指定相位，闭环比对让它不随循环漂走，双目同步让左右相机在同一瞬间曝光。三者里少了任何一个，相位一致都只是暂时的：点选对了但会漂，或者拍到了但左右图差了半个节拍，都无法做全场对比。

<a id="chinese-section-4"></a>

## 三种相位点怎么选

| 相位点 | 看什么 | 适合 |
|---|---|---|
| 波峰 | 最大载荷附近的状态 | 峰值应变 |
| 波谷 | 最小载荷附近的状态 | 卸载后残余 |
| 任意相位 | 波形中间的指定位置 | 特定加载路径 |

波峰对应循环里载荷最大的位置，拍这里看的是峰值附近的应变场，最直接。波谷对应载荷最小的位置，适合看卸载后的状态或残余变形。任意相位则是把触发点放在波形中间的某个指定位置，比如加载段或卸载段上的某一点，用来观察特定加载路径下的响应。三种没有高下之分，只看试验要回答什么问题。要提醒的是，相位点选定之后要写进试验记录，否则后面拿到一堆图却说不清每张拍在波形哪儿。

<a id="chinese-section-5"></a>

## 固定相位点上的触发脉冲

| 环节 | 动作 | 结果 |
|---|---|---|
| 确定相位点 | 在波形上选定波峰、波谷或任意点 | 目标明确 |
| 持续比对 | 触发时序与载荷波形相位对照 | 知道偏没偏 |
| 输出脉冲 | 每循环到点发一个触发脉冲 | 拍点固定 |
| 同步拍照 | 脉冲同时给到双目相机 | 同一瞬间成像 |

触发脉冲不是按固定时间间隔发的，而是跟着载荷波形的相位走：每个循环走到选定的那个相位点，系统就输出一个脉冲。每个循环只发一个（或按设定发少数几个），所以相机大部分时间在等待，真正曝光只发生在相位点上。闭环比对在这里的作用，是让脉冲一直落在同一个相位：载荷频率漂一点、相位爬一点，脉冲跟着修正，而不是按开机时的设定一路发到底。

<a id="chinese-section-6"></a>

## 双目同步：左右图同一瞬间

| 同步内容 | 不同步的后果 |
|---|---|
| 左右相机同一脉冲触发 | 两图时刻不一致 |
| 同一相位点曝光 | 三维配准偏差 |
| 曝光参数一致 | 左右亮度不匹配 |

双目 DIC 要算三维位移与应变，前提是左右两张图拍的是同一时刻、同一状态。固定相位触发的好处是脉冲同时给到两台相机，曝光都发生在波形上的同一个相位点，不存在一台拍在波峰前、另一台拍在波峰后的情况。如果同步没做好，左右图之间就差了时间，重建出来的三维坐标和应变会带系统偏差，而且这种偏差每循环都在，不会因为多拍几张平均掉。

<a id="chinese-section-7"></a>

## 相位一致性怎么核对

| 核对项 | 怎么核对 | 合格表现 |
|---|---|---|
| 脉冲是否在点 | 看触发相对波形相位 | 每循环落点一致 |
| 循环间是否漂 | 比对前后循环的落点 | 不随循环数滑移 |
| 左右是否同步 | 对比左右图曝光时刻 | 同一瞬间 |
| 长时间是否稳 | 抽看后段循环 | 仍对得上 |

一致性不能凭感觉，要靠核对。最直接的是拿触发信号和载荷波形对时间轴，看每个循环的脉冲落点是不是都在同一个相位；再抽前后不同循环对比，看落点有没有系统性滑移；双目则核对左右图的曝光时刻是否一致。长时程试验还要专门看后段，因为频率漂移和相位爬行是慢慢积累的，前段一致不代表后段一致。

<a id="chinese-section-8"></a>

## 按相位取帧拿得到与拿不到

| 拿得到 | 拿不到 |
|---|---|
| 同相位应变场随循环演化 | 循环内的连续过程 |
| 峰值或残余状态对比 | 加载段瞬态细节 |
| 相位确定的三维全场 | 任意时刻的随机抓拍 |

固定相位触发拿到的是“点”，不是“线”。它能把每个循环在同一相位上的应变场串起来，看损伤累积、应变演化、局部化什么时候出现；但它不记录一个循环内载荷从谷到峰的连续变化，也不适合抓某个偶发的瞬态。如果试验的问题本身是循环内过程，那要回到高速相机连续采集；如果问题是循环之间的演化，按相位取帧才对口。

<a id="chinese-section-9"></a>

## 换相位点与中途调整

相位点不是焊死的。试验前可以按关注状态选波峰、波谷或任意相位；试验中如果发现关注的位置变了，也可以在系统里改触发相位点，但改点要在试验记录里标清楚，前后数据不能混在一起当成同一相位对比。中途调整还要注意：改的是脉冲在波形上的落点，不是拍照的频率上限，相机仍是在每个循环的该点被触发一次。改点之后重新核对一次相位一致性，比直接接着拍更稳妥；把改点前后的循环分开编号、分开解算，也比事后猜哪一段换了相位靠谱。

<a id="chinese-section-10"></a>

## 相位触发的成立条件与边界

固定相位触发成立的前提是：载荷为周期性往复波形，有可用的同步参考信号，系统能在每个循环识别到选定相位并给出触发脉冲。边界有三类。第一，载荷不周期或循环太少，没有稳定相位可锁，按相位触发无从谈起；第二，只关心终态结果，例如试验结束后的残余应变，拍终态一张就够，不必每循环取帧；第三，需要循环内连续过程，固定相位点天生给不了。把这三类排除掉，剩下的高周长时程试验，才是固定相位触发的主场。反过来，如果试验只跑几个循环就结束，锁相环和相位点都派不上用场，这套配置就属于多余的排场。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 选定触发相位点

按关注的力学状态确定波峰、波谷或任意相位，并记入试验方案。

### 2. 确认参考与锁定

接入载荷波形参考信号，确认锁相环锁定，脉冲落在选定相位。

### 3. 双目同步试拍

触发脉冲同步控制双目相机，试拍核对左右图曝光时刻一致。

### 4. 核对相位一致性

对时间轴检查触发落点，抽前后循环比对，确认没有系统性漂移。

### 5. 长时程采集与标记

按循环固定相位采集，记录相位点与改点情况，按循环号归档复核。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里能做的是相位触发的双目同步采集：系统在每一个疲劳循环的固定相位点——波峰、波谷或任意指定相位——输出触发脉冲，同步控制双目相机拍照，闭环比对触发时序与载荷波形相位并补偿漂移与相位爬行，让不同循环的图落在同一个相位上。成立条件有三条：载荷为周期性往复波形，参考信号可用，相位点事先明确并记录。边界同样要讲：固定相位点只给离散的相位快照，不给循环内的连续过程；如果试验时程短、循环少，高速相机连续采集就能覆盖，专门配相位触发属于配置过剩；如果只看终态结果，按循环取帧就是多余。选不选它，先看问题问的是循环内的过程还是循环之间的演化；答错这一条，后面的配置再讲究也不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 波峰和波谷都拍，是不是比只拍一个相位更好？

不一定。两个点交替拍，每循环图数翻倍，对比时还要分成两组；如果只关心峰值应变，专拍波峰更干净。要两个状态都看再设两个点。

### 任意相位触发是不是想拍哪里就拍哪里？

任意相位指的是在波形上指定一个固定位置，比如加载段中点，而不是每次随机抓拍。位置一旦选定，每个循环都在同一点触发。

### 按相位拍的图，还能重建出循环内的变化吗？

不能。每个循环只有固定相位那几帧，循环内从谷到峰的过程没有记录；要看这个过程，得靠连续采集。

<a id="chinese-section-14"></a>

## 结语

固定相位触发值钱的地方，是把“拍在波形哪儿”变成确定信息。波峰看峰值、波谷看卸载、任意相位对准特定加载路径，三种选法服务于不同问题；每循环一个触发脉冲，双目相机同一瞬间曝光，前后循环的图才能按相位放在一起比。它给的是离散快照，不是连续过程；该连续的时候别硬用相位触发，该定相位的时候也别用连拍去凑。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Peak, trough or any phase: what fixed-phase triggering gives you

## Contents

- [Summary](#english-section-1)
- [Phase over frame count](#english-section-2)
- [Requirements](#english-section-3)
- [Choosing a phase point](#english-section-4)
- [Pulse at fixed phase](#english-section-5)
- [Binocular sync](#english-section-6)
- [Checking consistency](#english-section-7)
- [What you get and miss](#english-section-8)
- [Changing the phase](#english-section-9)
- [Conditions and boundaries](#english-section-10)
- [Workflow](#english-section-11)
- [XTDIC positioning](#english-section-12)
- [FAQ](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Fixed-phase triggering gives comparable images, not more of them. Every fatigue cycle has a peak, a trough and any phase between. A trigger pulse at the same phase each cycle fires the binocular cameras together, so cycle index and waveform position are known. Strain fields from different cycles compare phase by phase, showing evolution. The cost is the rest of each cycle; seeing the whole process needs continuous capture. The phase choice follows the mechanical state of interest, not convenience.

<a id="english-section-2"></a>

## Phase matters more than frame count

| Item | More frames | Fixed-phase trigger |
|---|---|---|
| Frame count | Many | Few per cycle |
| Phase known? | Matched later | Set at capture |
| Comparison | Sorting | Direct |
| Data pressure | Grows with time | Scales with cycles |

Fatigue tests want the strain field at one phase tracked across cycles. If the camera merely shoots a lot, each frame's phase must be matched to the waveform afterwards; with many cycles, sorting becomes a project and misaligned phases ruin comparability. Fixed-phase triggering sets phase at capture: where the pulse lands, the frame sits.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Same-phase comparison | Pulse at fixed phase per cycle | Consistent phase |
| Phase choice | Peak, trough or any phase | Target the state |
| Binocular sync | One pulse fires both cameras | Same-instant frames |
| No beat drift | Closed-loop compare with waveform | No cross-cycle slip |

The load waveform decides where to shoot. Phase-locked triggering places the pulse at the chosen phase, closed-loop comparison keeps it from slipping, and binocular sync exposes both cameras together. Lose one and phase consistency is temporary: a drifting point cannot support full-field comparison.

<a id="english-section-4"></a>

## Choosing among three phase points

| Phase point | Shows | Suits |
|---|---|---|
| Peak | State near maximum load | Peak strain |
| Trough | State near minimum load | Residual state |
| Any phase | Chosen waveform point | Loading path |

Peak is where load is highest, showing strain near maximum; trough is where load is lowest, suited to unloaded or residual states. Any phase places the trigger on a chosen point between them for a specific loading path. None ranks above another; the test question decides. Record the chosen point, or later images cannot be tied to waveform positions.

<a id="english-section-5"></a>

## The trigger pulse at a fixed phase point

| Link | Action | Result |
|---|---|---|
| Choose phase | Select peak, trough or any point | Clear target |
| Continuous compare | Trigger timing against waveform phase | Deviation visible |
| Emit pulse | One pulse per cycle at the point | Fixed shot point |

The pulse follows waveform phase, not a fixed interval, leaving once per cycle at the chosen point. One pulse per cycle, or a few as set, lets the camera wait and expose only at phase points. Closed-loop comparison keeps it on the same phase: when frequency drifts or phase creeps, the pulse is corrected.

<a id="english-section-6"></a>

## Binocular sync: left and right at one instant

| Synchronisation | Consequence if lost |
|---|---|
| Both cameras on one pulse | Different instants |
| Same phase exposure | 3D registration bias |
| Matched exposure settings | Brightness mismatch |

Binocular DIC computes three-dimensional displacement and strain assuming left and right frames show the same instant and state. Fixed-phase triggering sends the pulse to both cameras together, so exposure falls on the same waveform point; one camera cannot sit before the peak while the other sits after. Poor sync leaves a time gap, and reconstructed coordinates carry a systematic bias.

<a id="english-section-7"></a>

## How phase consistency is checked

| Check | How | Passes when |
|---|---|---|
| Pulse on point | Trigger against waveform phase | Same landing |
| Cross-cycle drift | Early versus late cycles | No systematic slip |
| Left-right sync | Compare exposure instants | Same instant |
| Long-run stability | Inspect late cycles | Still aligned |

Consistency is checked, not assumed. The direct check overlays trigger signal and waveform, asking whether every pulse lands on the same phase; early and late cycles show whether landing points slip systematically; binocular checks compare exposure instants. Long tests need a look at late cycles, because drift and creep accumulate slowly and early alignment does not promise late alignment.

<a id="english-section-8"></a>

## What phase sampling gives and misses

| You get | You do not get |
|---|---|
| Same-phase strain evolution | Within-cycle process |
| Peak or residual comparison | Transient loading detail |
| Phase-defined 3D field | Random-instant shots |

Fixed-phase triggering gives points, not a line. It strings the strain field at one phase across cycles to show damage accumulation, strain evolution and when localisation appears; it does not record trough-to-peak change within a cycle, nor catch an occasional transient. If the question is within-cycle, use continuous capture; if cycle-to-cycle, phase sampling.

<a id="english-section-9"></a>

## Changing the phase point mid-test

The phase point is not welded shut. Before the test it is set to peak, trough or any phase by the state of interest; mid-test it can change, but the change must be recorded, since data before and after cannot be treated as one phase. Changing the point moves where the pulse lands, not frame rate; the camera still fires once per cycle. Numbering cycles before and after beats guessing later.

<a id="english-section-10"></a>

## Conditions and boundaries of phase triggering

Fixed-phase triggering holds when the load is periodic reciprocating, a usable synchronisation reference exists, and the system recognises the chosen phase each cycle. Three boundaries: non-periodic load or few cycles leaves no stable phase to lock; if only a final state matters, one closing frame suffices and per-cycle sampling is extra; if the within-cycle process matters, discrete phase points cannot supply it. Rule these out and high-cycle long-duration tests remain the home ground.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Select the trigger phase

Decide peak, trough or any phase from the mechanical state of interest and record it.

### 2. Confirm reference and lock

Connect the load waveform reference, confirm the loop locks, check the pulse lands on the chosen phase.

### 3. Binocular trial shots

Fire both cameras from the trigger pulse and confirm left and right exposure instants match.

### 4. Check phase consistency

Inspect trigger landing against time and compare early and late cycles for systematic drift.

### 5. Long-run capture and marking

Capture at fixed phase per cycle, record phase point and changes, archive by cycle index.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement handles phase-triggered binocular acquisition: at a fixed phase point each fatigue cycle, peak, trough or any chosen phase, it emits a trigger pulse, fires both cameras together, compares trigger timing with load waveform phase in a closed loop and compensates drift and phase creep so frames from different cycles land on the same phase. Conditions: periodic reciprocating load, a usable reference, a phase point recorded in advance. Boundaries: fixed phase gives discrete snapshots, not the continuous within-cycle process; with few cycles, continuous high-speed capture already covers the test, so dedicated phase triggering is excessive configuration; if only a final result matters, per-cycle sampling is redundant. Ask within-cycle or cycle-to-cycle; misjudge that and the configuration is a poor bargain.

<a id="english-section-13"></a>

## Frequently asked questions

### Is shooting peak and trough better than one phase?

Not always. Alternating points doubles frames per cycle and splits comparison; if peak strain is the only interest, peak alone is cleaner.

### Does any-phase triggering mean shooting at random?

No. Any phase is one designated fixed waveform position; once chosen, every cycle fires there.

### Can phase-sampled images rebuild within-cycle change?

No. Each cycle holds only fixed-phase frames, so trough-to-peak change is not recorded; use continuous capture.

<a id="english-section-14"></a>

## Conclusion

Fixed-phase triggering earns its keep by making waveform position a known quantity. Peak watches peak strain, trough watches unloading, any phase targets a specific loading path; one trigger pulse per cycle fires the binocular cameras together, so early and late cycles compare phase by phase. It gives discrete snapshots, not a continuous process: do not force it where continuous recording is needed, nor burst shooting where phase must be fixed.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
