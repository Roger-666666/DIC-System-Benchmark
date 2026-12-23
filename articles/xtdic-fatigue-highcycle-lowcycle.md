# 高周与低周疲劳的测量分岔：连续拍摄什么时候不够用

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 低周短时，高速相机连续拍还能覆盖；到了高周长时程，图像存储和计算顶不住，试验也拖不起。这篇讲清高周与低周在循环规模、采集方式、数据量和工程通用性上的分岔，以及普通工业相机和按相位触发为什么成为高周的选择。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [低周与高周差在哪](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [短时低周：连续采集还能用](#chinese-section-4)
- [高周连续拍摄撞上的三道墙](#chinese-section-5)
- [试验时程与执行难度](#chinese-section-6)
- [相机选择：高速与普通工业](#chinese-section-7)
- [分岔判断：三个维度](#chinese-section-8)
- [工程通用性怎么算](#chinese-section-9)
- [分岔的边界与例外](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高周和低周疲劳在测量上不是一套办法能通吃的。短时间、低周次的试验，循环数有限，高速相机连续采集能把全过程拍下来，事后挑帧，存储和计算都还周转得开。到了高周，成千上万次到数十万次循环、载荷周期性往复、试验时程拉得很长，连续拍摄意味着图像存不下、算不动，长时间试验也难以执行，方案不具备工程通用性。分岔点不在某个具体循环数，而在“循环够不够多、时间够不够长”这件事上。判断清楚了才谈得上选配置：低周用连续采集，高周用普通工业相机加按相位触发。反过来，低周硬套高周方案，或者高周硬扛连续采集，都是钱和工期一起搭进去。

<a id="chinese-section-2"></a>

## 低周与高周差在哪

| 对比项 | 低周疲劳 | 高周疲劳 |
|---|---|---|
| 循环规模 | 次数少、时程短 | 成千上万到数十万次 |
| 载荷特征 | 往复次数有限 | 周期性往复、长时间 |
| 采集思路 | 连续拍、事后挑帧 | 每循环固定相位取帧 |
| 相机 | 高速相机 | 普通工业相机 |
| 数据压力 | 短期可承受 | 存储计算不现实 |

低周疲劳的循环数有限，试验时程也短，高速相机连续采集的图量在可承受范围内，试验结束再挑需要的帧。高周疲劳则是另一种量级：载荷周期性往复，试验要跑很长时间，循环次数成千上万甚至数十万。两者的差别不只是多拍几张，而是采集逻辑从“全记录”变成“定点取”。这一变，相机、触发、存储和计算全跟着变。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 短时低周全过程 | 高速相机连续采集 | 事后按需挑帧 |
| 高周长时程 | 按循环固定相位取帧 | 数据量可控 |
| 节拍跟住载荷 | 锁相环触发 | 触发脉冲随波形走 |
| 双目同步 | 触发脉冲同步控制双目相机 | 左右图同一时刻 |
| 长时间运行 | 普通工业相机 | 设备与数据都扛得住 |

配置不是越贵越好，而是要看试验落在分岔的哪一侧。低周侧重点是拍全、拍清、拍得够快；高周侧重点是每一循环留一帧相位确定的图，并且让整套系统能连续运行很久。把高周的配置思路拿去套低周，高速相机连续采集本来够用，加一套按相位触发就多余了；反过来，低周思路拿去做高周，数据体量先把自己压垮。

<a id="chinese-section-4"></a>

## 短时低周：连续采集还能用

| 条件 | 说明 |
|---|---|
| 循环数有限 | 总图量算得过来 |
| 时程短 | 试验很快结束 |
| 关注瞬态过程 | 需要连续帧 |
| 事后可挑帧 | 不必边拍边定相位 |

短时低周疲劳并不是不能做 DIC，恰恰相反，高速相机连续采集在采集阶段就够用，只要总图量在存储和计算能承受的范围里。它的代价是事后工作量大：要按循环号、按载荷波形去挑出想要的帧，相位靠人工对齐。循环少、时程短的时候，这点工作量可以接受；一旦循环数往上走，挑帧本身也会变成做不完的活。

<a id="chinese-section-5"></a>

## 高周连续拍摄撞上的三道墙

| 墙 | 表现 | 结果 |
|---|---|---|
| 存储 | 数十万次循环的连续图像 | 存不下 |
| 计算 | 海量图像逐帧解算 | 算不动 |
| 执行 | 试验时程长、不能停机清数据 | 试验难持续 |

第一道是存储。数十万次循环，连续拍摄的图量根本不是一个硬盘阵列随便能装下的数，还得考虑传输和备份。第二道是计算。DIC 要对每张图做相关匹配和全场解算，图量一上来，算力再堆也追不上采集速度。第三道是执行。高周试验本来就要跑很长时间，采集系统中途停下来倒数据、清空间、重新标定，都会打断试验节奏。三道墙任何一道都足以让高周疲劳的连续采集方案失去工程上的可行性。

<a id="chinese-section-6"></a>

## 试验时程与执行难度

高周疲劳的时程一长，执行层面的问题就冒出来：设备要连续运行，数据要边采边存，操作人员不可能一直守着挑帧，试验中途也很难为采集系统停机。连续采集方案把压力全压在试验过程中，越到后段越重。按相位触发则把采集压缩成每循环少数几帧，系统负担平稳，试验能按计划跑完，后处理也有明确的帧可算。长时间试验难以执行，不是一句抽象的话，它落在存储容量、解算时长和现场值守这些具体环节上。值守要提前排班，存储余量要按试验时长留足，不能等报警了再处理。

<a id="chinese-section-7"></a>

## 相机选择：高速与普通工业

| 方案 | 适合 | 不适合 |
|---|---|---|
| 高速相机连续采集 | 短时、低周疲劳 | 高周长时程 |
| 普通工业相机按相位拍 | 高周、长时间监测 | 需要全过程连续帧 |

相机选择跟着分岔走。高速相机连续采集的强项是帧密、能记录瞬态过程，用在短时低周疲劳上正合适；但高周试验要的是每个循环在固定相位有一帧，帧密反而成了负担。普通工业相机按相位触发，每个循环只被触发少数几次，大部分时间在等待，设备压力小、成本好控制，长时间运行也稳当。相机不是越高速越好，而是看它跟采集逻辑配不配。短时低周试验如果配普通工业相机按相位拍，反而画蛇添足。

<a id="chinese-section-8"></a>

## 分岔判断：三个维度

| 维度 | 偏低周一侧 | 偏高周一侧 |
|---|---|---|
| 循环规模 | 有限 | 成千上万到数十万次 |
| 试验时程 | 短 | 很长 |
| 关注量 | 全过程或瞬态 | 同相位随循环演化 |

判断落在哪一侧，可以看三件事：循环规模有多大、试验时程有多长、真正关心的是不是同一相位下应变场随循环的变化。三件事里有两件偏向长时程，就该按高周思路配置；三件都轻，连续采集就够了。不必纠结具体数字，因为数字因试验而异；看的是量级和采集逻辑是否还成立。

<a id="chinese-section-9"></a>

## 工程通用性怎么算

| 指标 | 连续采集 | 按相位触发 |
|---|---|---|
| 数据量 | 随时程膨胀 | 与循环数成固定比例 |
| 后期人力 | 大量挑帧 | 按编号直接算 |
| 可重复执行 | 每次都要重新清数据 | 可按同一流程复用 |
| 工程通用性 | 不足 | 较高 |

工程通用性说白了，是同一套方案能不能在不同试样、不同时程的试验里反复用。连续采集在短时试验里没问题，时程一长就每次都要为存储和算力发愁，换一组试样又得重新算容量；按相位触发把每循环的帧数固定下来，容量可估算、流程可复用，这才是高周场景敢用的原因。不具备工程通用性，指的就是方案离不开“试验够短”这个隐含前提。

<a id="chinese-section-10"></a>

## 分岔的边界与例外

分岔不是一刀切。短时低周试验如果只关心某个瞬态时刻的应变场，连续采集仍然直接有效；高周试验如果偶尔需要观察某一循环的完整波形，也可以在固定相位抽帧之外临时加一段连续记录，但这不能当作全程方案。另一种情况是载荷并不是周期性往复，或者试验只加载几个循环就结束，那就不存在按循环相位取帧的需求。边界要按“时程、循环数、关注量”来划，而不是按试验名称来划；拿名称当依据，容易在短时试验里配出高周的系统。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 先量循环与时程

确认循环规模、试验时程和载荷是否周期性往复，判断落在分岔哪一侧。

### 2. 定采集逻辑

短时低周按连续采集准备容量；高周按时程确定每循环固定相位取帧。

### 3. 配相机与触发

低周侧选高速相机连续拍摄；高周侧用普通工业相机配锁相环触发。

### 4. 试采核对容量

用实际帧量估算存储与解算时长，核对按相位取帧后数据量是否可控。

### 5. 长时程执行与归档

按计划跑完试验，监控存储余量与触发状态，按循环编号归档，复核相位一致性。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里能覆盖两种采集逻辑：短时低周可以用高速相机连续采集、事后挑帧；高周长时程则靠锁相环触发，每个循环在固定相位输出触发脉冲，同步控制双目相机拍照，普通工业相机就能承担成像。成立条件很明确：高周侧要求载荷是周期性往复波形、试验机能给出同步参考信号、试验时程确实长到连续采集不可行；低周侧只要求连续采集的图量在存储与计算承受范围内。边界也要摆明：如果试验时程短、循环数少，连续采集本来够用，上按相位触发属于配置过剩，提前按高周思路堆存储和触发反而多花钱；如果载荷不循环，或只看一个终态结果，整套高周配置就是多余。按分岔选方案，钱才花在真正缺的那一环上。

<a id="chinese-section-13"></a>

## 常见问答

### 高周疲劳为什么不能靠增配存储硬扛连续拍摄？

数十万次循环的连续图量，存储还能勉强堆，逐帧解算的算力和试验中途的停机清数据却堆不出来。三道墙里只要有计算和执行在，加硬盘也救不了全程连拍。

### 短时低周疲劳用普通工业相机按相位拍行不行？

如果只关心少数几个相位点、循环数又少，可以拍；但低周常常要看瞬态全过程，普通相机按相位抽帧会漏掉过程。连续采集更适合这一侧。

### 试验时程多长才算进入高周这一侧？

没有固定小时数。看循环规模、时程长度和关注量三件事，只要连续采集的图量在存储、解算和试验执行上开始顶不住，就说明该换到按相位取帧这一侧了。

<a id="chinese-section-14"></a>

## 结语

高周与低周的分岔，说的是采集逻辑要不要换：短时低周，高速相机连续采集能覆盖，事后挑帧就行；高周长时程，连续拍摄在存储、计算和试验执行上同时撞墙，必须改成按循环固定相位取帧。分岔判断看循环规模、试验时程和关注量，不纠结具体数字。方案跟试验对上了才谈得上工程通用性；对不上，再贵的相机也只是把浪费拍得更清楚。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# High-cycle versus low-cycle fatigue: when continuous imaging stops being enough

## Contents

- [Summary](#english-section-1)
- [The difference](#english-section-2)
- [Requirements](#english-section-3)
- [Short low-cycle](#english-section-4)
- [Three walls](#english-section-5)
- [Duration and execution](#english-section-6)
- [Camera choice](#english-section-7)
- [Decision dimensions](#english-section-8)
- [Engineering generality](#english-section-9)
- [Boundaries](#english-section-10)
- [Workflow](#english-section-11)
- [XTDIC positioning](#english-section-12)
- [FAQ](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

High-cycle and low-cycle fatigue share no single measurement recipe. A short low-cycle test has limited cycles, so a high-speed camera records the whole run and frames are picked afterwards. High-cycle tests run thousands to hundreds of thousands of cycles with periodic reciprocating load and long duration: continuous imaging cannot be stored or solved, the test is hard to execute, and the approach lacks engineering generality. The fork depends on cycle count and duration, not a specific number. Low-cycle work uses continuous capture; high-cycle work uses industrial cameras triggered at fixed phase.

<a id="english-section-2"></a>

## The difference between low-cycle and high-cycle fatigue

| Aspect | Low-cycle | High-cycle |
|---|---|---|
| Cycles | Few, short | Thousands to hundreds of thousands |
| Acquisition | Continuous, pick later | Fixed phase per cycle |
| Camera | High-speed camera | Industrial camera |
| Data pressure | Tolerable short-term | Storage, compute unrealistic |

Low-cycle tests have limited cycles and short duration, so continuous capture gives a tolerable image count and frames are selected at the end. High-cycle tests are another order: periodic reciprocating load, long running, thousands to hundreds of thousands of cycles. The change is not more frames but a shift from full recording to fixed-point sampling; camera, trigger, storage and computation follow.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Short low-cycle run | Continuous high-speed capture | Frames picked later |
| Long high-cycle run | Fixed phase per cycle | Controlled volume |
| Beat follows load | Phase-locked loop trigger | Pulse tracks waveform |
| Long operation | Ordinary industrial camera | Handles duration |

Configuration matches the side of the fork, not the price tag. Low-cycle work needs complete, sharp, fast recording; high-cycle work needs one phase-defined frame per cycle and a system that runs long. Applying high-cycle hardware to a short test adds unnecessary phase triggering; low-cycle practice on a high-cycle test collapses under data volume.

<a id="english-section-4"></a>

## Short low-cycle work: continuous capture still fits

| Condition | Explanation |
|---|---|
| Limited cycles | Total frames fit |
| Short duration | Test ends quickly |
| Transient interest | Continuous frames wanted |
| Later selection | Phase aligned afterwards |

Short low-cycle fatigue is not impossible for DIC; continuous high-speed capture works at acquisition as long as total image count fits storage and computation. The cost is post-processing: frames are picked by cycle and load waveform, with phase aligned by hand. With few cycles that is acceptable; as cycles grow, picking becomes endless.

<a id="english-section-5"></a>

## Three walls that continuous high-cycle capture hits

| Wall | Symptom | Result |
|---|---|---|
| Storage | Continuous images over many cycles | Cannot store |
| Computation | Frame-by-frame solving of huge sets | Cannot finish |
| Execution | Long test, no time to stop and clear | Test cannot continue |

First wall: storage. Over hundreds of thousands of cycles, continuous images exceed any practical array, before transfer and backup. Second: computation. DIC correlates and solves every frame, so compute cannot keep pace with capture. Third: execution. A high-cycle test already runs long; stopping to offload data, clear space or recalibrate breaks its rhythm.

<a id="english-section-6"></a>

## Test duration and execution difficulty

Long duration raises execution problems: equipment runs continuously, data is stored as it arrives, nobody can pick frames by hand, and acquisition cannot stop mid-test. Continuous capture loads all pressure onto the test, heaviest late in the run. Phase-triggered capture reduces acquisition to a few frames per cycle, keeping system load steady so the test finishes on schedule.

<a id="english-section-7"></a>

## Camera choice: high-speed versus ordinary industrial

| Approach | Suits | Does not suit |
|---|---|---|
| High-speed continuous | Short low-cycle fatigue | Long high-cycle tests |
| Industrial camera, phase trigger | High-cycle monitoring | Full-process frames |

Camera choice follows the fork. Continuous high-speed capture is dense and records transients, suiting short low-cycle fatigue; high-cycle work needs one fixed-phase frame per cycle, so density becomes a burden. An industrial camera triggered at fixed phase fires a few times per cycle and waits otherwise, easing load and cost over long runs. Faster is not automatically better; fit matters.

<a id="english-section-8"></a>

## Decision dimensions

| Dimension | Low-cycle side | High-cycle side |
|---|---|---|
| Cycle count | Limited | Thousands to hundreds of thousands |
| Duration | Short | Very long |
| Interest | Whole process or transient | Same-phase evolution |

To place a test, check cycle count, duration, and whether the real interest is strain-field evolution at one phase across cycles. If two lean long, configure for high cycle; if all three are light, continuous capture suffices. Specific numbers vary, so judge the order of magnitude and whether the acquisition logic still holds.

<a id="english-section-9"></a>

## How engineering generality is judged

| Metric | Continuous capture | Phase triggering |
|---|---|---|
| Data volume | Grows with time | Fixed ratio to cycles |
| Post-processing | Heavy frame picking | Solve by index |
| Repeatability | Clear storage each run | Reusable workflow |
| Engineering generality | Lacking | Higher |

Engineering generality means one setup is reusable across specimens and durations. Continuous capture is fine for short tests, but long runs demand fresh storage and compute planning, so the method relies on the hidden premise that the test stays short. Phase triggering fixes frames per cycle, so capacity can be estimated and the workflow reused; that is why high-cycle work relies on it.

<a id="english-section-10"></a>

## Boundaries and exceptions

The fork is not a hard line. A short low-cycle test interested in one transient instant still works with continuous capture; a high-cycle test that occasionally needs a full waveform can add a continuous burst beside fixed-phase sampling, but not as the whole-run plan. Non-periodic load or a few-cycle test leaves no per-cycle phase to sample. Draw the boundary from duration, cycle count and interest, not the test name.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Measure cycles and duration

Confirm cycle count, duration and whether load is periodic reciprocating; place the test on the fork.

### 2. Set the acquisition logic

For short low-cycle, plan capacity for continuous capture; for high-cycle, fix one phase per cycle.

### 3. Match camera and trigger

Continuous high-speed capture on the low-cycle side; industrial cameras with phase-locked triggering on the high-cycle side.

### 4. Trial-run capacity

Estimate storage and solving time from real frame counts; confirm phase sampling keeps volume manageable.

### 5. Run and archive

Run to plan, watch storage headroom and trigger state, archive by cycle index, check phase consistency.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement covers both acquisition logics: short low-cycle tests use continuous high-speed capture with frames selected afterwards; long high-cycle tests use phase-locked triggering that emits a pulse at fixed phase each cycle and fires the binocular cameras together, so ordinary industrial cameras handle imaging. Conditions: high-cycle work needs periodic reciprocating load, a machine reference and a duration long enough that continuous capture fails; low-cycle work needs a frame count within storage and compute limits. Boundaries: a short test with few cycles works with continuous capture, so phase triggering is excessive configuration and extra hardware adds cost for nothing; with non-cyclic load or a single final-state goal, the high-cycle setup is redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### Why can more storage not save continuous high-cycle capture?

Over hundreds of thousands of cycles storage can barely expand, but per-frame solving and mid-test clearing cannot. With computation and execution walls standing, extra drives do not rescue full-run capture.

### Can a short low-cycle test use an industrial camera with phase triggering?

If only a few phase points matter and cycles are few, it can; but low-cycle work often needs the transient process, which phase sampling misses. Continuous capture fits better.

### When does duration push a test onto the high-cycle side?

No fixed hours. Watch cycle count, duration and interest; once continuous image volume strains storage, solving and execution, switch to fixed-phase sampling.

<a id="english-section-14"></a>

## Conclusion

The fork asks whether the acquisition logic must change. Short low-cycle tests work with continuous high-speed capture and later frame selection; long high-cycle tests hit storage, computation and execution walls together and must sample at fixed phase per cycle. Judge by cycle count, duration and interest, not a number. A setup matching the test earns engineering generality; one that does not wastes money faster.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
