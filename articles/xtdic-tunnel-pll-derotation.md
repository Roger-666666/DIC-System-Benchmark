# 螺旋桨转得太快看不清：锁相环降频拍摄与同相位触发

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 螺旋桨一高速旋转，连续拍摄只剩拖影。这篇讲清高空俯视与低曝光怎么把单帧冻住，锁相环如何读频、锁相、同相位触发并实时显示帧率，以及强晃动耦合时还需要补什么。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [为什么转快了就拍不清](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [高空俯视与低曝光](#chinese-section-4)
- [锁相环的三个动作](#chinese-section-5)
- [同相位触发与轨迹重构](#chinese-section-6)
- [强晃动耦合怎么办](#chinese-section-7)
- [四个常见误区](#chinese-section-8)
- [边界：锁相环管不到的地方](#chinese-section-9)
- [姿态与变形怎么同步](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

螺旋桨和旋翼在风洞里转起来，普通连续拍摄只能得到一片拖影：运动模糊与帧率不够是两道坎，转速越高越难跨。成像端先做两件事：相机从上方高空俯视，让叶片在画面里展开；用低曝光缩短单帧时间，把瞬时位置冻住。时序端靠改进后的锁相环：软件实时读取被测物体运动频率，统一锁定首帧图像采集位置，让多次采集都从运动物体同一相位启动，同时实时显示采集帧率，采集序列才能重构运动轨迹。遇到强晃动耦合，也就是设备跟着被测件一起振动，还要配合动态定位算法抑制整体晃动失真。姿态采集与部件变形同步完成，不必另起一套采集。

<a id="chinese-section-2"></a>

## 为什么转快了就拍不清

| 难点 | 原因 | 表现出来的样子 |
|---|---|---|
| 运动模糊 | 曝光期间叶片已转过一段 | 边缘发虚，标记拖尾 |
| 帧率不够 | 采样跟不上旋转频率 | 看得到转动，分不出相位 |
| 相位不齐 | 多次采集起点不同 | 轨迹拼不起来 |
| 同步错位 | 旋转件与模型分开拍 | 姿态与变形对不上时间 |

几个难点里，模糊是光学问题，帧率与相位是时序问题。曝光能压住模糊，可压缩曝光会让进光变少；旋转频率摆在那里，连续采集又绕不开采样与相位。锁相环的思路不是硬追转速，而是让每次采集停在同一个位置上。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 落到结果上 |
|---|---|---|
| 叶片清晰成像 | 高空俯视、低曝光 | 单帧冻住瞬时位置 |
| 旋转相位稳定 | 改进锁相环、外部触发 | 多次采集同一相位起步 |
| 频率跟踪 | 软件实时读取运动频率 | 跟着旋转节奏采集 |
| 轨迹重构 | 同相位序列与解算 | 旋转运动轨迹 |
| 姿态与变形同步 | 共用采集与触发链路 | 角度与变形同一时间轴 |
| 强晃动耦合 | 动态定位算法 | 抑制整体晃动失真 |

这张表和别的试验差别在触发这一行。相机再快，若每次触发落在转动的不同位置，拼出来的序列也是错位的。锁相环把触发从按时间改成按相位，这是后面能做轨迹重构的前提，也是低曝光之外真正吃功夫的一环。

<a id="chinese-section-4"></a>

## 高空俯视与低曝光

| 手段 | 做法 | 解决什么 |
|---|---|---|
| 高空俯视 | 相机从上方俯视拍摄 | 叶片在画面中展开、便于分辨 |
| 低曝光 | 缩短单帧曝光时间 | 冻结高速运动、减小模糊 |
| 两者叠加 | 俯视机位配短曝光 | 画面展开且单帧冻住 |

高空俯视解决的是叶片在画面里的展开问题：从上方看，叶片不至于重叠成一条线，标记点分得开、追得住。低曝光解决的是时间问题：曝光期间叶片转过的角度要小到不拖影。两者一管空间、一管时间。俯视机位要让叶片全程不相互遮挡，低曝光则要把单帧压到标记点边缘仍清楚。低曝光有代价，进光减少、对比度下降，标记点容易辨认不清，所以它必须跟锁相环配合，而不是单独硬扛。

<a id="chinese-section-5"></a>

## 锁相环的三个动作

| 动作 | 软件做什么 | 目的 |
|---|---|---|
| 读频 | 实时读取被测物体运动频率 | 掌握旋转节奏 |
| 锁相 | 统一锁定首帧图像采集位置 | 定下相位原点 |
| 触发 | 多次采集都从同一相位启动 | 序列可叠、可重构 |
| 显示 | 实时显示采集帧率 | 现场判断跟不跟得上 |

锁相环在这里不是光学器件，而是一套触发逻辑。软件实时读取被测物体的运动频率，先统一锁定首帧图像的采集位置，把相位原点定下来；此后每次采集都从这个原点对应的相位启动，多次采集的起点才能对齐。优化后的外部触发锁相环让相机按相位抽帧，把高速旋转拍成可读的低频序列。这三个动作是串行的：读频在前，锁相在中，触发在后。螺旋桨、旋翼的动态测试都用这套逻辑。

<a id="chinese-section-6"></a>

## 同相位触发与轨迹重构

| 环节 | 关键点 | 不正会怎样 |
|---|---|---|
| 首帧锁定 | 第一帧定在统一位置 | 后续相位没有原点 |
| 同相位启动 | 每次采集从同一相位开始 | 序列相互错位 |
| 帧率显示 | 现场读采集帧率 | 跟不上也不知道 |
| 轨迹重构 | 同相位序列按序重排 | 轨迹发散成一片 |

降频拍摄常被理解成把帧率调低，实际正相反：相机每次仍在高速抓拍，只是触发按相位抽点，图像落在旋转的同一批位置上，读起来像慢动作，轨迹才重构得出来。重排时按相位先后把帧放回旋转过程，轨迹才连续，而不是一堆孤立的点。同相位假设建立在运动有周期上，螺旋桨稳速旋转时最稳；首帧相位没锁对，后面每一帧都带同一个偏移。

<a id="chinese-section-7"></a>

## 强晃动耦合怎么办

| 情形 | 发生什么 | 处理 |
|---|---|---|
| 设备跟着被测件振动 | 相机与旋转件一起晃 | 动态定位算法抑制整体晃动 |
| 相位对齐但像在晃 | 轨迹仍带整体抖动 | 先稳位置再谈重构 |
| 姿态与变形同拍 | 两条链路共用一个时间轴 | 同步输出并复核晃动 |

还有一种情况更隐蔽：设备跟随被测件一起振动，也就是强晃动耦合。此时锁相环把相位对齐了，整幅图像本身却在晃，轨迹照样失真。方案里配的是动态定位算法，用来抑制这种整体晃动失真。它和锁相环管两件事：一个管时间上的相位，一个管空间上的位置，缺一个，重构出来的轨迹都不干净。

<a id="chinese-section-8"></a>

## 四个常见误区

| 误区 | 实际 |
|---|---|
| 降频就是把相机帧率调低 | 按相位抽帧，单帧仍是高速抓拍 |
| 曝光越短越好 | 进光变少，标记点难辨认 |
| 锁相环能消掉一切模糊 | 它管相位，冻结靠低曝光 |
| 有锁相环就不怕振动 | 强晃动耦合还要动态定位 |

这几个误区都来自把手段当成了目的。锁相环的目的不是让相机变慢，而是让多次采集落在同一相位上；抗模糊也不是靠后期处理，而是低曝光在单帧里解决。把成像、时序、定位三件事分开看，才知道哪一步没做到位。

<a id="chinese-section-9"></a>

## 边界：锁相环管不到的地方

锁相环降频也有边界。它依赖运动的周期性，转速频繁漂移、启停或做非周期机动时，同相位的前提就松了；低曝光压到极限，标记点对比度不足，匹配照样丢点；强晃动耦合下单靠锁相环不够，要配动态定位算法；俯视光路被遮挡，这套做法也无从谈起。还有一点常被忽略：拍清只是第一步，姿态角与部件变形的解算要共用同一套空间基准与时间轴，否则同相位的序列也对不上模型姿态。拍清、对齐、稳像三步里缺哪一步，重构出来的轨迹都只是表面好看。

<a id="chinese-section-10"></a>

## 姿态与变形怎么同步

| 同步对象 | 靠什么 | 输出 |
|---|---|---|
| 旋转件相位 | 锁相环与外部触发 | 同相位图像序列 |
| 模型姿态角 | 特征点与坐标映射 | 实时三角度 |
| 部件变形 | 散斑场与全场解算 | 连续变形场 |
| 两类数据 | 共用采集与触发链路 | 同一时间轴 |

方案里提到，锁相环在解决旋转成像的同时，也支持姿态与部件变形的同步采集。同步的关键是共用采集与触发链路：旋转件的同相位序列、模型的姿态角、构件的变形场，都落在同一个时间轴上。分开拍再对齐，时间戳和相位差往往对不齐，这也是源文强调同步采集的原因。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认转速与光路

了解被测件旋转频率与试验段条件，确认上方俯视机位与光路可行。

### 2. 设低曝光与俯视机位

把相机架到俯视位置，压低单帧曝光，试拍确认叶片边缘不发虚。

### 3. 接入锁相环触发

接入优化后的外部触发锁相环，读取运动频率，锁定首帧采集位置。

### 4. 同相位采集

按相位触发采集，观察实时帧率与序列相位是否一致。

### 5. 复核晃动并重构轨迹

检查强晃动耦合影响，必要时启用动态定位，重排序列重构轨迹。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把旋转件拍清并重构轨迹，XTDIC 靠的不是单点参数，而是成像与时序的配合：高空俯视配低曝光冻住单帧，改进锁相环实时读取运动频率、锁定首帧采集位置、同相位触发并实时显示采集帧率，强晃动耦合时再由动态定位算法抑制整体晃动，姿态与部件变形在同一时间轴上输出。与只给转速数字的测量相比，它多给的是旋转过程中的姿态与变形。成立条件有三条：旋转运动有稳定周期，俯视光路与被测件可见，低曝光下标记点仍能辨认。

边界也要讲清：若只想知道转速或单一转动相位，现成的转速测量手段更直接，整套锁相环与全场采集配置属于多余；模型静止、旋转件不转或转得极慢，低曝光与同相位触发都用不上，这套配置不必要；转速剧烈变化又无法稳定在某一相位时，同相位前提不成立，轨迹重构的可信度会打折。

<a id="chinese-section-13"></a>

## 常见问答

### 螺旋桨转速一直在变，锁相环还锁得住吗？

锁相环靠读取运动频率来定相位，转速缓变时能跟着调整；转速大幅漂移、启停或做非周期机动时，同相位假设会松动，轨迹重构的可信度随之下降，这时要重新评估。

### 低曝光会不会把图像拍得太暗？

会损失进光，所以低曝光要和俯视机位、锁相环一起用，靠提升单帧清晰度来换取匹配成功率；若标记点在短曝光下已难辨认，就得调整曝光与现场条件，而不是一味压低。

### 强晃动耦合时，锁相环还管用吗？

管用，但不够。锁相环对齐的是时间上的相位，整幅图像随设备一起晃时，还要靠动态定位算法抑制整体晃动失真，两者各管一段时间与空间。

<a id="chinese-section-14"></a>

## 结语

高速旋转件的测量难点，一半在光，一半在时序。俯视与低曝光把单帧冻住，锁相环把多次采集钉在同一相位，实时帧率让人在现场就知道跟没跟上，强晃动耦合再交给动态定位。要不要上这套配置，先看旋转件是否真需要连续、同相位的轨迹；只测转速，或者叶片根本不转，这套配置就显得多余。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Too fast to see: phase-locked derating and same-phase triggering for propellers

## Contents

- [Executive answer](#english-section-1)
- [Why speed defeats ordinary capture](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Top view and short exposure](#english-section-4)
- [Three actions of the phase-locked loop](#english-section-5)
- [Same-phase triggering and trajectory rebuilding](#english-section-6)
- [Coping with strong shake coupling](#english-section-7)
- [Four common misunderstandings](#english-section-8)
- [Boundaries: what the loop cannot cover](#english-section-9)
- [Synchronising attitude and deformation](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A propeller running in a tunnel smears in ordinary capture: blur and low frame rate are two barriers growing with speed. A top view spreads blades in frame, short exposure freezes each instant, and an improved loop reads motion frequency live, locks the first-frame position and starts every acquisition from the same phase, showing frame rate so trajectories rebuild. Strong shake coupling still needs dynamic positioning.

<a id="english-section-2"></a>

## Why speed defeats ordinary capture

| Difficulty | Cause | How it shows |
|---|---|---|
| Motion blur | Blade turns during exposure | Soft edges, trailing markers |
| Low frame rate | Sampling lags rotation | Motion seen, phase lost |
| Phase mismatch | Runs start at different points | Tracks fail to join |
| Timing mismatch | Rotor and model shot separately | Attitude and deformation misaligned |

Blur is optical; frame rate and phase are timing problems. Short exposure cuts blur but reduces light, and rotation frequency sets a sampling limit. The loop does not chase speed; it stops every acquisition at the same position.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Sharp blades | Top view, short exposure | Frozen instant per frame |
| Stable phase | Improved loop, external trigger | Runs start at same phase |
| Frequency tracking | Reads motion frequency | Capture follows rhythm |
| Trajectory rebuilding | Same-phase series, solving | Rebuilt motion track |
| Attitude and deformation | Shared capture and trigger chain | One time axis |
| Strong shake coupling | Dynamic positioning | Overall shake suppressed |

The trigger row sets this table apart. However fast the camera, triggers landing at different positions produce misaligned series. The loop changes triggering from time to phase, the premise for rebuilding tracks.

<a id="english-section-4"></a>

## Top view and short exposure

| Method | Practice | Solves |
|---|---|---|
| Top view | Cameras look down from above | Blades spread, markers separate |
| Short exposure | Shorter single-frame time | Freezes motion, cuts blur |
| Combined | Top station with short exposure | Spread frame, frozen instant |

A top view solves where the blade appears: from above, blades do not collapse into one line and markers separate. Short exposure solves when it is frozen: rotation during exposure must stay small. One handles space, the other time; short exposure costs light, so it works with the loop, not alone.

<a id="english-section-5"></a>

## Three actions of the phase-locked loop

| Action | Software does | Purpose |
|---|---|---|
| Read frequency | Reads motion frequency live | Knows rotation rhythm |
| Lock phase | Fixes first-frame position | Sets phase origin |
| Trigger | Starts each run at that phase | Align and rebuild |
| Display | Shows frame rate live | Judge capture on site |

The loop is trigger logic, not optics. Software reads motion frequency live, locks the first-frame position as phase origin, and starts every later acquisition from that phase so runs align. With external triggering, cameras sample by phase and turn fast rotation into a readable low-frequency sequence.

<a id="english-section-6"></a>

## Same-phase triggering and trajectory rebuilding

| Step | Key point | If wrong |
|---|---|---|
| First-frame lock | First frame at one position | No phase origin |
| Same-phase start | Each run begins at that phase | Series misaligned |
| Frame-rate display | Watch capture rate live | Falling behind unseen |
| Trajectory rebuilding | Reorder aligned series | Tracks scatter |

Derated capture is often read as lowering frame rate; in fact the camera still shoots fast, with triggers sampling by phase so images land at the same rotation positions and tracks rebuild. The assumption rests on periodic motion; a wrong first-frame phase shifts every later frame.

<a id="english-section-7"></a>

## Coping with strong shake coupling

| Case | What happens | Handling |
|---|---|---|
| Equipment vibrates with part | Camera and rotor shake together | Dynamic positioning suppresses shake |
| Phase aligned, image shaking | Tracks carry overall jitter | Stabilise position first |
| Attitude and deformation | Two chains share one axis | Output together, review shake |

A subtler case is strong shake coupling, where equipment vibrates with the test article. Phase aligns, but the image shakes and tracks distort; dynamic positioning suppresses that overall shake. The loop governs time phase, positioning governs space location; missing either leaves tracks dirty.

<a id="english-section-8"></a>

## Four common misunderstandings

| Misunderstanding | Reality |
|---|---|
| Derating means lower frame rate | Sampling by phase, each frame still fast |
| Shorter exposure always better | Less light, markers hard to read |
| Loop removes all blur | It handles phase; exposure freezes |
| Loop removes vibration | Shake coupling needs positioning |

These mistakes treat means as ends. The loop does not slow the camera; it puts acquisitions on one phase, and blur is handled by short exposure inside each frame. Imaging, timing and positioning are three separate jobs.

<a id="english-section-9"></a>

## Boundaries: what the loop cannot cover

The loop has limits. It assumes periodic motion; drifting speed, starts, stops or non-periodic manoeuvres loosen that premise. Pushed to extremes, short exposure loses marker contrast and matching drops points. Shake coupling needs positioning algorithms, and a blocked top-view path defeats the method. Sharp images are only step one: attitude and deformation solving also need one spatial reference, or aligned series still miss the model attitude.

<a id="english-section-10"></a>

## Synchronising attitude and deformation

| Object | Relies on | Output |
|---|---|---|
| Rotor phase | Loop and external trigger | Same-phase image series |
| Model attitude | Feature points and mapping | Live three angles |
| Part deformation | Speckle field and solving | Continuous field |
| Both data sets | Shared capture and trigger chain | One time axis |

The source notes the loop also supports synchronous capture of attitude and part deformation. One capture and trigger chain puts same-phase rotor images, attitude angles and deformation fields on one time axis; shooting separately and aligning later leaves phases that rarely match.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm speed and optical path

Learn rotation frequency and section conditions, confirm a top-view station is feasible.

### 2. Set top view and short exposure

Move cameras above, shorten single-frame exposure, test that blade edges stay sharp.

### 3. Connect phase-locked triggering

Connect the improved external-trigger loop, read frequency, lock the first frame.

### 4. Capture at same phase

Trigger by phase, watch live frame rate and check series phases agree.

### 5. Review shake and rebuild

Check strong shake coupling, enable positioning if needed, reorder and rebuild tracks.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Sharpening rotors and rebuilding tracks rests on imaging and timing: a top view with short exposure freezes frames, an improved loop reads frequency, locks the first frame, triggers at the same phase and shows frame rate, dynamic positioning handles shake coupling, and attitude and deformation share one axis. Conditions: stable periodic rotation, a visible top-view path, readable markers.

Boundaries: for speed alone, a tachometer is more direct and the loop and full-field setup is redundant; for a static or slow part, short exposure and phase locking are unnecessary; when speed varies too hard to hold a phase, the premise fails.

<a id="english-section-13"></a>

## Frequently asked questions

### Speed keeps changing; can the loop stay locked?

The loop reads frequency to set phase and follows slow drift. Under large drift, starts or non-periodic manoeuvres the premise loosens and rebuilt tracks lose credibility.

### Does short exposure make frames too dark?

It costs light, so short exposure works with the top view and the loop. If markers become unreadable, adjust exposure and site conditions rather than pushing lower.

### Does the loop still help under strong shake coupling?

Yes, but not alone. The loop aligns phase in time; when the image shakes with the equipment, dynamic positioning suppresses overall shake.

<a id="english-section-14"></a>

## Conclusion

Measuring fast rotors is half light, half timing. Top view and short exposure freeze frames, the loop pins runs to one phase, live frame rate shows whether capture keeps up, and dynamic positioning answers shake coupling. Before fitting this setup, ask whether continuous same-phase tracks are truly needed; for speed alone or stationary blades, it is simply extra.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
