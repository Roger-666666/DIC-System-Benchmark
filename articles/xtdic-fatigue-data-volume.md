# 数十万次循环的数据怎么管：普通工业相机与按相位抽帧

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 数十万次循环，连续拍出来的图量会把存储、传输和解算一起拖垮。按相位抽帧把每循环的帧数压到固定几帧，普通工业相机配锁相环触发就能跑长时程。这篇算清数据体量的账，以及抽帧之后哪些事还得管。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [数据体量从哪来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [连续采集的数据账](#chinese-section-4)
- [按相位抽帧的账](#chinese-section-5)
- [普通工业相机怎么顶上来](#chinese-section-6)
- [存储与传输怎么减负](#chinese-section-7)
- [计算环节只算抽出来的帧](#chinese-section-8)
- [长时程试验的执行纪律](#chinese-section-9)
- [数据管理的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

数十万次循环的疲劳 DIC，难的不是算一张图，而是管住一整套图。连续采集的账很简单：循环次数乘每循环帧数，再乘单帧数据量，得出来的数会把存储、传输和解算一起拖垮。按相位抽帧把这笔账改写：每个循环只在固定相位点取帧，帧数跟循环数成固定比例，容量能在试验前估出来。能干这件事的前提是触发跟得住载荷波形，所以锁相环触发模块和普通工业相机是一套的组合：相机不需要高速连拍，只需要在触发脉冲到来时拍下相位确定的那一帧。管数据不是省着算，是把不该拍的帧从源头掐掉。

<a id="chinese-section-2"></a>

## 数据体量从哪来

| 来源 | 怎么放大 | 结果 |
|---|---|---|
| 循环次数 | 数十万次往复 | 图量线性累积 |
| 每循环帧数 | 连续拍摄时很多 | 总帧数暴涨 |
| 单帧信息量 | 双目、全场 | 每帧都占空间 |
| 试验时程 | 长时间不停机 | 只能边采边存 |

数据体量是三个数相乘：循环次数、每循环帧数、单帧占用。循环次数由试验决定，动不了；单帧占用由相机分辨率和双目数量决定，压缩空间有限；真正能动的是每循环帧数。连续采集把这个数放得很大，按相位抽帧把它压到每循环少数几帧。源头上少拍，后面的存储、传输和计算才谈得上管得住。打个粗略的比方：每个循环多留一小段画面，乘上数十万次循环，就是一个很难整理的庞大数字。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 控总量 | 每循环固定相位取帧 | 图量可估算 |
| 节拍跟载荷 | 锁相环触发 | 脉冲落在固定相位 |
| 相机不过载 | 普通工业相机 | 大部分时间等待 |
| 双目同步 | 触发脉冲同步控制双目相机 | 左右图成对 |
| 长时程运行 | 按循环归档、边采边存 | 试验能持续 |

配置的关键词是“少而准”。少，是每循环只要固定相位那一帧，不追全过程；准，是这一帧必须落在载荷波形的指定相位上，靠锁相环闭环比对和补偿来实现。普通工业相机配合触发脉冲，成像压力小，长时间待机也稳；双目同步让每对图是同一瞬间，后续解算不会因为左右时刻差而返工。

<a id="chinese-section-4"></a>

## 连续采集的数据账

| 项目 | 连续采集 | 压力落在谁身上 |
|---|---|---|
| 每循环帧数 | 大量 | 存储、传输 |
| 总图量 | 数十万次循环累积 | 容量与备份 |
| 解算 | 逐帧相关计算 | 算力与工期 |
| 试验执行 | 边拍边清空间 | 现场值守 |

连续采集在低周短时试验里是合理的，但放到数十万次循环上，每一项都变成压力。图量随时程线性增长，存储要有地方放，备份要有时间做，解算要逐帧跑，试验还不能为了倒数据停下来。更麻烦的是这种压力持续累积，越到后段越重，靠中途加硬盘、加算力都只是把墙往后推，不能把路打通。低周试验里这样做没有问题，因为循环数少，图量停在可处理的范围；高周试验把同一个做法放大数十万倍，压力就变成不可承受。

<a id="chinese-section-5"></a>

## 按相位抽帧的账

| 项目 | 连续采集 | 按相位抽帧 |
|---|---|---|
| 每循环帧数 | 多 | 少数固定相位 |
| 总量趋势 | 随时程膨胀 | 与循环数成比例 |
| 容量预估 | 难 | 试验前可算 |
| 后处理 | 大范围筛选 | 按编号直接取 |

按相位抽帧把变量从“时间”换成了“循环”。每个循环在波峰、波谷或任意指定相位取一帧，循环数与帧数一一对应，试验前按循环规模就能把总容量算个大概。后处理也简单：每循环的图像按编号排好，要对比哪个相位就取哪一组，不用在几千几万张连续帧里大海捞针。数据体量控制住了，长时程试验才有执行的基础。

<a id="chinese-section-6"></a>

## 普通工业相机怎么顶上来

| 环节 | 连续采集方案 | 按相位方案 |
|---|---|---|
| 相机 | 高速相机 | 普通工业相机 |
| 触发 | 自由或外触发连续拍 | 触发脉冲定点触发 |
| 帧率压力 | 全程高帧率 | 每循环少数几次 |
| 设备状态 | 长时间高负荷 | 长时间待机 |

高周疲劳换成普通工业相机，不是因为精度要求低，而是因为工作模式变了。每个循环只在固定相位点曝光，相机绝大部分时间在等触发脉冲，帧率压力从“全程高负荷”变成“偶发单帧”。设备不用一直顶着高帧率跑，长时间连续待机更稳，成本也更容易控制。当年用高速相机全程连拍的那股劲，到了高周反而成了数据体量的源头。

<a id="chinese-section-7"></a>

## 存储与传输怎么减负

| 减负点 | 做法 | 效果 |
|---|---|---|
| 源头减帧 | 只在固定相位触发 | 总帧数下降 |
| 成对组织 | 左右图按循环号配对 | 传输批次清晰 |
| 边采边归档 | 按循环分段写入 | 不积压临时文件 |
| 容量预留 | 按循环数估算总量 | 留出长时程余量 |

存储和传输的减负，源头在触发端。每循环只拍少数几帧，写进磁盘的数据量就小，传输批次也能按循环切分，左右图成对落盘，不会有“一堆连续帧等着对左右”的局面。归档要边采边做：按循环号分段写入，试验进行到哪、存到哪，临时空间不积压。容量按循环总数估算并留余量，长时程跑起来才不用中途为空间停机。备份也要配合分段：每批核对文件数与循环号区间，确认不缺段再清理临时目录。

<a id="chinese-section-8"></a>

## 计算环节只算抽出来的帧

| 环节 | 连续采集 | 按相位抽帧 |
|---|---|---|
| 输入帧 | 海量 | 每循环少数几帧 |
| 相关匹配 | 逐帧跑 | 只跑抽取帧 |
| 结果组织 | 事后筛选 | 按相位分组 |
| 可迭代性 | 算一次很久 | 改参数重算快 |

计算量跟输入帧数成正比，这一点上按相位抽帧的优势很直接：只算抽出来的那几帧，解算时间从“跑不完”回到“可以排期”。更实际的是可迭代性——全场结果出来发现参数要调，只需对几帧重算，而不是把海量连续帧再跑一遍。数据管住了，试验团队才敢按循环分批出结果、边测边判断。

<a id="chinese-section-9"></a>

## 长时程试验的执行纪律

数据管理不只是容量问题，还有执行纪律。试验前按循环数估算总容量并留余量；试验中按循环分段写入、按批备份，每批核对左右图是否成对、相位标号是否连续；试验后按循环号整理，相位点和改点记录一并归档。长时程试验最容易出的事故不是算错，而是跑到后段发现空间不够、备份缺批、左右图错位。把这些做成固定流程，数据管理才配得上“长周期”三个字。值守交接时对照容量与备份清单，也比口头说明可靠。

<a id="chinese-section-10"></a>

## 数据管理的边界

按相位抽帧能管住体量，但管不了全部。它假设每个循环都能被稳定触发、每帧相位都是确定的，如果参考信号不稳、触发丢了，编号和相位就会对不上，事后补不回来。它也只保留固定相位点，循环内过程没有数据，无法从已有图像里恢复。另外，抽帧后的数据仍要面对解算量和存储，只是规模从“不可行”回到“可承受”，并不是随便一台电脑就能瞬间跑完。边界认清，才不会把“管得住”误解成“没成本”。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 估算总数据量

按循环数、每循环固定相位帧数与单帧占用估算总量，预留长时程余量。

### 2. 配置触发与相机

接入锁相环触发模块，用普通工业相机按固定相位触发，双目同步曝光。

### 3. 试拍核对配对

试拍少量循环，核对左右图成对、循环号连续、相位点与设定一致。

### 4. 分段写入与备份

正式试验按循环分段存储，边采边备份，监控容量与丢帧情况。

### 5. 按循环整理归档

整理每循环固定相位图像，记录相位点与改点，按编号交付解算。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里管数据的方式是从触发端动手：锁相环触发模块在每个循环的固定相位点输出触发脉冲，同步控制双目相机拍照，普通工业相机只在脉冲到来时曝光，每个循环留下的帧数固定、相位确定。成立条件有三条：载荷为周期性往复波形、参考信号稳定可用、每个循环的固定相位点事先定好。边界也清楚：这套做法控制的是连续图像的体量，换不来循环内的连续过程；如果试验只是短时低周、循环数少，高速相机连续采集本来就存得下，上按相位抽帧和普通工业相机属于配置过剩；如果只关心试验后的终态，按循环抽帧也是多余。数据管理要的是“拍得少、拍得准、存得进”，这三点成立时才值得上；如果不成立，先掂量省下的图量够不够抵新增的触发与同步成本，划不划算一目了然。

<a id="chinese-section-13"></a>

## 常见问答

### 只靠多买硬盘，能不能撑过数十万次循环？

撑不过全程。硬盘能解决存放，解决不了逐帧解算的算力和试验中途停机倒数据的麻烦；越往后段，堆硬件的代价越高。

### 普通工业相机的图像质量够做全场应变吗？

够用。按相位触发时相机每循环只拍少数几帧，曝光条件可以按静态拍摄来调；决定成败的是触发相位和光照，而不是相机标称帧率。

### 按相位抽帧之后，循环内的数据还能补回来吗？

补不回来。抽掉的帧没有记录，循环内过程无从重建；要循环内数据，只能在试验设计阶段改用连续采集或另加高速相机。

<a id="chinese-section-14"></a>

## 结语

数十万次循环的数据账，核心不在多买硬盘，而在把每循环帧数从源头压下来。按相位抽帧借锁相环触发，让普通工业相机每个循环只在固定相位拍少数几帧，图量跟着循环数可控、可估算、可归档；存储、传输和解算三处压力一起降下来，长时程试验才跑得完。前提是脉冲落点稳、编号连续、左右成对。该连续拍的低周短时试验，不必为了省数据把连续采集换成抽帧；该抽帧的高周试验，也别指望硬盘和算力去硬扛。

<a id="chinese-section-15"></a>

## 参考资料

[长周期高周疲劳试验的 DIC 锁相环模块](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Managing data across hundreds of thousands of cycles: industrial cameras and phase sampling

## Contents

- [Summary](#english-section-1)
- [Where volume comes from](#english-section-2)
- [Requirements](#english-section-3)
- [Continuous capture account](#english-section-4)
- [Phase sampling account](#english-section-5)
- [Industrial cameras cope](#english-section-6)
- [Storage and transfer](#english-section-7)
- [Computing sampled frames](#english-section-8)
- [Execution discipline](#english-section-9)
- [Boundaries](#english-section-10)
- [Workflow](#english-section-11)
- [XTDIC positioning](#english-section-12)
- [FAQ](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Across hundreds of thousands of cycles, fatigue DIC struggles to manage data, not to compute one image. Continuous capture multiplies cycle count, frames per cycle and frame size, dragging storage, transfer and solving down together. Phase sampling rewrites the account: each cycle keeps frames only at fixed phase, so volume scales with cycles and capacity can be estimated before the test. That needs triggering that follows the load waveform, pairing a phase-locked loop module with ordinary industrial cameras.

<a id="english-section-2"></a>

## Where data volume comes from

| Source | How it grows | Result |
|---|---|---|
| Cycle count | Hundreds of thousands | Linear growth |
| Frames per cycle | Many in continuous mode | Total explodes |
| Frame payload | Binocular full field | Space per frame |

Data volume is three numbers multiplied: cycle count, frames per cycle, frame size. Cycle count and frame size are fixed; frames per cycle can move. Continuous capture inflates it; phase sampling cuts it to a few frames per cycle, which makes storage, transfer and computation manageable.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Volume control | Fixed-phase frames per cycle | Capacity estimated |
| Beat follows load | Phase-locked loop trigger | Pulse at fixed phase |
| Camera not overloaded | Industrial camera | Waits most of the time |
| Binocular sync | Pulse fires both cameras | Paired frames |

Few means one fixed-phase frame per cycle instead of the whole process; accurate means it lands on the designated phase, which closed-loop comparison and compensation deliver. An industrial camera fired by the pulse waits most of the time, and binocular sync keeps each pair at one instant.

<a id="english-section-4"></a>

## The continuous-capture account

| Item | Continuous capture | Pressure on |
|---|---|---|
| Frames per cycle | Many | Storage, transfer |
| Total volume | Accumulates over cycles | Capacity, backup |
| Solving | Frame-by-frame correlation | Compute, schedule |
| Execution | Clear space while shooting | On-site staffing |

Continuous capture suits short low-cycle tests, but across hundreds of thousands of cycles every item turns into pressure. Volume grows with duration, backup takes time, solving runs frame by frame, and the test cannot stop to offload data. Adding drives mid-test only pushes the wall back.

<a id="english-section-5"></a>

## The phase-sampling account

| Item | Continuous capture | Phase sampling |
|---|---|---|
| Frames per cycle | Many | Few fixed phases |
| Volume trend | Grows with time | Scales with cycles |
| Capacity estimate | Hard | Before the test |
| Post-processing | Wide sorting | Direct by index |

Phase sampling swaps time for cycles. One frame per cycle at peak, trough or a chosen phase makes cycles and frames correspond, so capacity can be estimated from cycle count before the test. Images are indexed per cycle; comparing a phase means taking that group, not searching thousands of continuous frames.

<a id="english-section-6"></a>

## How an ordinary industrial camera copes

| Link | Continuous capture | Phase sampling |
|---|---|---|
| Camera | High-speed camera | Industrial camera |
| Trigger | Free or external continuous | Fixed-point pulse |
| Frame-rate load | High throughout | A few shots per cycle |
| Equipment state | High load for hours | Standby for hours |

Switching to ordinary industrial cameras in high-cycle work is not about lower accuracy; the working mode changed. Exposed only at fixed phase, the camera waits for a trigger most of the time, so frame-rate load becomes occasional single frames. Equipment stands by more reliably and costs less to control.

<a id="english-section-7"></a>

## Relieving storage and transfer

| Point | Practice | Effect |
|---|---|---|
| Fewer source frames | Trigger at fixed phase only | Lower frame total |
| Paired organisation | Match left-right by cycle | Clean batches |
| Archive as you go | Write in cycle segments | No backlog |
| Capacity reserve | Estimate from cycle count | Headroom for long runs |

Relief starts at the trigger. A few frames per cycle means less written to disk, batches split by cycle, and left-right images landing as pairs. Archived during the test in cycle-numbered segments, stored volume tracks progress and temporary space does not pile up. Estimate capacity from total cycles with headroom so a long run never stops for space.

<a id="english-section-8"></a>

## Computing only the sampled frames

| Stage | Continuous capture | Phase sampling |
|---|---|---|
| Input frames | Huge | A few per cycle |
| Correlation | Frame by frame | Sampled frames only |
| Result layout | Filter afterwards | Grouped by phase |

Computation scales with input frames, so sampling wins directly: only sampled frames are solved, and solving time moves from never finishing to schedulable. Iteration matters more in practice; when results call for parameter changes, a few frames are recomputed instead of the whole continuous pile.

<a id="english-section-9"></a>

## Execution discipline for long tests

Data management is not only capacity but discipline. Before the test, estimate total capacity from cycle count with headroom. During the test, write in cycle segments and back up in batches, checking paired frames and continuous phase numbering. After the test, organise by cycle index and archive phase points with the data. Long tests usually fail on space running out late, a missing backup batch or misaligned pairs, not on calculation.

<a id="english-section-10"></a>

## Boundaries of data management

Phase sampling controls volume, not everything. It assumes each cycle is triggered reliably with a known phase; an unstable reference or lost trigger breaks numbering and phase, and the gap cannot be repaired later. It keeps only fixed phase points, so the within-cycle process is unrecoverable. Sampled data still faces solving and storage; scale moves from infeasible to bearable, not to instant results on any laptop.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Estimate total data volume

Estimate from cycle count, fixed-phase frames per cycle and frame footprint, with headroom for long runs.

### 2. Set trigger and camera

Connect the phase-locked loop module, use an industrial camera at fixed phase, synchronise both cameras.

### 3. Trial shots for pairing

Shoot a few cycles; check paired frames, continuous cycle numbers, phase matching the setting.

### 4. Segmented writing and backup

Store the main run in cycle segments, back up during acquisition, watch capacity and dropped frames.

### 5. Organise and archive by cycle

Organise fixed-phase frames per cycle, record phase point and changes, hand over by index.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement manages data from the trigger end: a phase-locked loop trigger module emits a pulse at a fixed phase point each cycle and fires the binocular cameras together, so the industrial camera exposes only on the pulse and every cycle leaves a fixed number of phase-defined frames. Conditions: periodic reciprocating load, a stable usable reference, a fixed phase point set in advance. Boundaries: the method controls continuous-image volume, not the within-cycle process; for a short low-cycle test with few cycles, continuous high-speed capture already fits in storage, so phase sampling is excessive configuration; if only the final state matters, per-cycle sampling is redundant. Where fewer, accurate, storable frames hold, it is worth adding; otherwise weigh saved volume against added trigger and sync cost.

<a id="english-section-13"></a>

## Frequently asked questions

### Can more drives carry a test through hundreds of thousands of cycles?

Not the whole run. Drives solve storage, not frame-by-frame compute or stopping mid-test to offload; hardware cost rises late in the run.

### Is an industrial camera good enough for full-field strain?

Yes. Triggered at fixed phase, it shoots a few frames per cycle and exposure is tuned like a still shot; trigger phase and lighting decide.

### Can within-cycle data be recovered after phase sampling?

No. Discarded frames were never recorded; that needs continuous capture or a second high-speed camera designed in from the start.

<a id="english-section-14"></a>

## Conclusion

The data account across hundreds of thousands of cycles is settled by cutting frames per cycle at the source, not by buying more drives. Phase sampling with phase-locked triggering lets an industrial camera keep a few fixed-phase frames each cycle, so volume scales with cycles and can be estimated; storage, transfer and solving all ease, and long tests finish. Short low-cycle tests fitting continuous capture should not switch to sampling, and high-cycle tests should not ask hardware to carry continuous recording.

<a id="english-section-15"></a>

## References

[DIC phase-locked loop module for long-duration high-cycle fatigue tests](https://www.xtop3d.com/faqdetail/sxhplgn.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
