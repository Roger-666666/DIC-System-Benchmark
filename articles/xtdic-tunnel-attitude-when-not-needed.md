# 什么时候不必上 DIC 测风洞姿态角：单点惯导够用与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 不是所有风洞试验都需要双目加全场解算。这篇反过来问：只要单轴角度、只测准静态攻角、已有编码器或天平时，现成手段够不够；哪些配置看似完整，其实是过剩。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先问三个问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [只要单轴角度：编码器或惯导就够](#chinese-section-4)
- [准静态攻角不必上动态全场](#chinese-section-5)
- [已有编码器或天平：数据已在手里](#chinese-section-6)
- [什么情况下 DIC 才真的必要](#chinese-section-7)
- [配置过剩的几种表现](#chinese-section-8)
- [算一笔账：多出来的能力换什么](#chinese-section-9)
- [边界：反向判断也会误伤](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

姿态角测量不是越全越好。如果试验只关心一个静态或准静态攻角，或者只关心某一根轴的角度变化，现成的编码器、惯性器件就能给出读数，上双目相机加全场解算属于配置过剩；如果天平已经提供气动载荷、试验又只做稳态测力，姿态角不是本次必须拿的量，DIC 也不必要。反过来，只有当试验要连续、实时、无接触地同步拿到三维姿态角与全场变形，接触式手段又会扰动流场、测点又不够时，这套方案才划算。判断顺序是：要测的量是什么、模型动不动、现有传感器缺什么，最后才谈配置。标准不是系统能力强不强，而是缺口真不真实。

<a id="chinese-section-2"></a>

## 先问三个问题

| 先问 | 偏向不用 DIC 的回答 | 偏向用 DIC 的回答 |
|---|---|---|
| 要测什么量 | 单轴角度或单一攻角 | 三姿态角加全场变形 |
| 模型怎么动 | 静止、准静态、缓变 | 气流下连续偏转与振动 |
| 数据要多密 | 少量工况点、稳态值 | 连续时序、多区域同步 |
| 现有手段齐不齐 | 编码器、惯导、天平在位 | 接触式扰流、测点不够 |

这几问里，只要有两项的答案落在左边，就该先想想是不是把配置买大了。反过来，如果模型在气流里连续转头、还带振动和变形，左边那套单点手段就答不了，右边一列列出的缺口才是整套方案存在的理由。这几问问完，多数试验的配置方向已经定了八成。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 最小配置 | 不必加什么 |
|---|---|---|
| 静态安装角 | 角度尺或现成编码器 | 双目、锁相环、全场解算 |
| 单轴角度变化 | 单轴角度传感器或惯导 | 三姿态角解算与多机 |
| 稳态气动载荷 | 测力天平 | 全场变形测量 |
| 准静态攻角 | 机构读数或编码器 | 动态跟踪与三层抗振 |
| 三姿态角加变形 | 双目双相机、标记点与散斑场 | 按覆盖范围再加机位 |

源文的口径是：三维姿态角与变形测量的基础为双目双相机。这句话反过来说也成立——只有当需求本身是三维、且姿态与变形都要连续时，双相机才是基础配置；需求只落在前四行时，最小配置比“标准配置”更有价值。

<a id="chinese-section-4"></a>

## 只要单轴角度：编码器或惯导就够

| 需求 | 现成手段 | 为什么够 |
|---|---|---|
| 俯仰一类单轴角度 | 编码器、惯导 | 直接给出该轴读数 |
| 攻角大小 | 机构刻度或角度传感器 | 稳态下读一次即可 |
| 缓慢变化的角度 | 低采样角度传感器 | 不需要高频时序 |
| 有结构遮挡的单轴 | 惯导安装在机构上 | 不依赖光路与视场 |

只要单轴角度，双目系统的价值就缩水了。双相机之所以存在，是为了把三个角从同一个三维姿态里分开；需求只有一根轴时，标定世界坐标系、布置特征点、区分三个角，这些都是额外工作。编码器与惯导的读数直接对应那根轴，安装到位就能用。惯导的读数落在安装点，若关心的是整机姿态，要接受它给的是局部信息。单轴需求的现场，读数稳定、安装方便，比三维解算更值钱。

<a id="chinese-section-5"></a>

## 准静态攻角不必上动态全场

| 特征 | 准静态攻角 | 动态姿态角 |
|---|---|---|
| 变化速度 | 慢，工况点之间稳定 | 快，连续起伏 |
| 数据形态 | 每个工况一个值 | 连续时序 |
| 合适配置 | 编码器或机构读数 | 高速相机与同步触发 |
| 常见冗余 | 锁相环、三层抗振 | 不需要但也不排斥 |

准静态不是贬义。工况点之间角度是稳的，每个工况读一个值就够，高速采集、锁相环与三层抗振此时只是增加现场重量，并不增加信息。动态跟踪是留给那些在气流里持续运动的模型的，把它塞进准静态试验，属于用重装备做轻活。把动态配置省下来，标定与现场布置都能轻一截。

<a id="chinese-section-6"></a>

## 已有编码器或天平：数据已在手里

| 已有设备 | 已给什么 | 与 DIC 的关系 |
|---|---|---|
| 编码器 | 机构或单轴角度 | 只要单轴角度就直接用 |
| 惯导 | 安装点的姿态信息 | 单轴或整机姿态够用时不必再加 |
| 测力天平 | 气动载荷与力矩 | 载荷已有，与表面变形互补 |
| 单点位移传感器 | 局部单点位移 | 不扰流时可作对照 |

已有设备的意思是数据已经在手里。天平给的是载荷，不是模型表面的姿态与变形；惯导给的是安装点的姿态，不是全场；单点位移传感器给的是一个位置。若试验还要看三姿态角与全域变形，现有手段的缺口仍在，DIC 补的就是这块；如果缺口并不存在，再上一套只会让两套数据互相解释却没有新增结论。两套数据并存的前提，是各自回答的问题不重叠。

<a id="chinese-section-7"></a>

## 什么情况下 DIC 才真的必要

| 工况特征 | 接触式的问题 | DIC 能补什么 |
|---|---|---|
| 气流下连续姿态变化 | 传感器扰流、响应滞后 | 无接触、连续三角度 |
| 表面全场变形 | 测点有限 | 散斑场连续分布 |
| 旋转件姿态与变形 | 难以贴片引线 | 俯视低曝光与锁相环 |
| 大尺寸模型多区域 | 走线复杂、干扰大 | 多台相机与级联同步 |

这张表是反面清单：只有当这些缺口真实存在，配置才站得住。连续姿态变化对应的是双目与特征点，全场变形对应的是散斑场，旋转件对应的是锁相环，大范围对应的是多机与级联。每一样都能对上一个具体缺口，而不是对上一句“别人都有”。缺口清单越具体，配置越不容易跑偏。

<a id="chinese-section-8"></a>

## 配置过剩的几种表现

| 过剩表现 | 具体样子 | 后果 |
|---|---|---|
| 机位超出覆盖 | 两台够用却加到多台 | 标定与同步成本上升 |
| 抗振过度 | 稳态试验也上三层 | 现场布置变重 |
| 手段重复 | 已有编码器又配全套姿态解算 | 数据冗余、维护两套 |
| 全场空转 | 只要姿态角却铺满散斑 | 布点与算力浪费 |

配置过剩往往不是一次买多，而是一层层加出来的：先加机位，再加抗振，再加锁相环，最后连散斑场也铺上。每一层单看都合理，叠在一起就没人回答“这次试验用不用得上”。砍配置的办法是回到缺口清单，逐项问：去掉它，这次试验少拿到哪组数据？说得出少了什么，才留得住；说不出来，就该砍。

<a id="chinese-section-9"></a>

## 算一笔账：多出来的能力换什么

| 增加项 | 换来什么 | 什么时候不值 |
|---|---|---|
| 双目双相机 | 三维姿态角 | 只需单轴角度 |
| 锁相环 | 旋转件同相位 | 旋转件不转或只测转速 |
| 三层抗振 | 吹风时基准稳定 | 静态、无明显振动工况 |
| 多台相机与级联 | 大范围覆盖 | 模型小、区域集中 |
| 散斑场 | 连续变形场 | 只看姿态角 |

每一行都要回到同一个问题：这项能力这次试验用不用得上。新增机位换来的是覆盖，新增抗振换来的是基准稳定，新增锁相环换来的是同相位，新增散斑场换来的是连续变形。用不上的能力，买回来只是维护成本。

<a id="chinese-section-10"></a>

## 边界：反向判断也会误伤

反向判断也会误伤。需求拆得太碎，可能漏掉同步性：姿态角与变形有时来自同一次吹风，分开测再对齐反而更费事；现有手段之间也需要对照，编码器或天平的数据可以拿来验证光学结果，而不是非此即彼。另外，准静态不等于永远静态，工况切换的瞬间也会出现动态过程，要不要抓那一段，要事先说清。回头考虑 DIC 的时点通常有三个：接触式开始影响流场、测点数量与连续性不够、旋转件需要同相位采集。反向判断的底线是：不能为了省配置，把真正需要的缺口漏掉。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出要测的量与时序

写清要哪几个角度、每个工况要一个值还是连续序列。

### 2. 盘现有传感器

核对编码器、惯导、天平能提供什么，找出缺口清单。

### 3. 小范围试拍对照

缺口确实存在时，先小视场试拍，与现有读数对照。

### 4. 按缺口定配置

只补缺口对应的能力：特征点、散斑、锁相环或加机位。

### 5. 吹风复核再增减

吹风后核对新增数据是否被用到，用不上的配置及时撤掉。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在风洞姿态角测量里的位置，应该由缺口决定，而不是由配置表决定：当试验确实需要无接触、连续、实时的三维姿态角与全场变形，它能用双目双相机加标记点与散斑场一次给出，需要时再扩机位、加锁相环。成立条件有三条：现有手段确实补不上缺口，模型在气流中的姿态与变形需要连续记录，试验段允许光路与标记点。

边界要先摆出来：只要单轴角度或准静态攻角，编码器、惯导已经够用，整套双目与锁相环配置是不必要；已经由天平提供载荷数据、试验又不关心姿态与变形时，再上 DIC 属于多余；模型很小、工况稳态、只测几个点，把机位与抗振配到满，只会让标定、同步与现场布置变得不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 只有单轴角度需求，为什么说整套双目是多余的？

因为双目的主要任务是把三个角从三维姿态里分开。只问一根轴，编码器或惯导直接给读数，标定、布点、多机同步都成了额外负担，换不来新信息。

### 已经有编码器和天平，再上 DIC 会不会重复？

它们回答的问题不同：天平给载荷，编码器给机构角度，DIC 给表面姿态与变形。若前两者已覆盖本次试验的全部问题，再加 DIC 就是重复投入；若缺口在连续姿态或全域变形，就不算重复。

### 先用现有手段，什么时候再回头考虑 DIC？

当接触式开始影响流场、测点数量与连续性不够、或旋转件需要同相位采集时。最好先做小范围试拍，与现有读数对照后再决定。

<a id="chinese-section-14"></a>

## 结语

判断要不要上 DIC，比判断它好不好更重要。只测单轴角度、只读准静态攻角、已有编码器与天平给出关键数据时，现成手段更直接，整套全场配置反而多余。把缺口列出来，再一项项对配置，省下的是标定、同步与现场布置的功夫，留下的是真正被用到的数据。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When DIC is not needed for tunnel attitude angles: single-axis inertial units and over-configuration

## Contents

- [Executive answer](#english-section-1)
- [Ask three questions first](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [One axis only: an encoder or inertial unit suffices](#english-section-4)
- [Quasi-static angles do not need dynamic full-field capture](#english-section-5)
- [Existing encoders or balances: data already in hand](#english-section-6)
- [When DIC becomes truly necessary](#english-section-7)
- [Signs of over-configuration](#english-section-8)
- [Cost accounting: what added capability buys](#english-section-9)
- [Boundaries: reverse judgement can misfire](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

More capability is not always better. For one static or quasi-static angle, or a single axis, an encoder or inertial unit already gives the reading, so a stereo pair with full-field solving is over-configuration. With a balance supplying loads in steady runs, DIC is unnecessary. It pays only when continuous non-contact three-axis attitude and full-field deformation are needed.

<a id="english-section-2"></a>

## Ask three questions first

| Question | Leans against DIC | Leans towards DIC |
|---|---|---|
| What quantity | One axis or one angle | Three angles plus deformation |
| How the model moves | Static, quasi-static, slow | Continuous turn and vibration |
| Data density | A few steady points | Continuous, multi-zone |
| Existing tools | Encoder, inertial unit, balance | Contact disturbs flow |

If two answers fall on the left, the setup may be oversized. If the model turns continuously with vibration and deformation, single-point tools cannot answer.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Minimum setup | Not needed |
|---|---|---|
| Static mounting angle | Gauge or existing encoder | Stereo, loop, full-field solving |
| Single-axis variation | Single-axis sensor or inertial unit | Three-angle solving, extra cameras |
| Steady aerodynamic load | Force balance | Full-field deformation |
| Quasi-static angle | Mechanism reading or encoder | Dynamic tracking, damping layers |
| Three angles plus deformation | Stereo pair, markers, speckle | Extra stations by coverage |

The source sets a stereo pair as the basis for three-dimensional attitude and deformation. Read backwards, stereo is the basis only when the need is three-dimensional and continuous; in the first four rows a minimum setup serves better.

<a id="english-section-4"></a>

## One axis only: an encoder or inertial unit suffices

| Need | Existing tool | Why enough |
|---|---|---|
| Single angle such as pitch | Encoder, inertial unit | Reads that axis directly |
| Angle of attack | Mechanism scale or sensor | One reading per steady point |
| Slowly varying angle | Low-rate angle sensor | No high-frequency series |
| Axis behind structure | Inertial unit on mechanism | No optical path needed |

With a single axis, stereo loses value. Two cameras separate three angles from one attitude; for one axis, calibration, markers and angle separation are extra work. An encoder maps to the axis directly; an inertial unit reads at its mount.

<a id="english-section-5"></a>

## Quasi-static angles do not need dynamic full-field capture

| Feature | Quasi-static angle | Dynamic attitude |
|---|---|---|
| Speed of change | Slow, steady between points | Fast, continuous |
| Data form | One value per condition | Continuous series |
| Fitting setup | Encoder or mechanism reading | High-speed cameras, trigger |
| Common redundancy | Loop, three damping layers | Absent, not required |

Quasi-static is not a criticism. Between condition points the angle settles, so one value per condition is enough; high frame rate, a phase-locked loop and damping layers add weight without information. Dynamic tracking is for models that keep moving.

<a id="english-section-6"></a>

## Existing encoders or balances: data already in hand

| Existing tool | Already gives | Relation to DIC |
|---|---|---|
| Encoder | Mechanism or single-axis angle | Direct for one axis |
| Inertial unit | Attitude at its mount | Enough for one axis |
| Force balance | Loads and moments | Loads covered; deformation differs |
| Single-point sensor | Local displacement | Cross-check without contact |

Existing instruments mean data is already in hand. A balance gives load, not surface attitude; an inertial unit gives attitude at its mount; a single-point sensor gives one location. If the run also needs three-axis attitude and full-field deformation, the gap remains; without a gap, a second system adds cost.

<a id="english-section-7"></a>

## When DIC becomes truly necessary

| Condition | Problem with contact | What DIC adds |
|---|---|---|
| Continuous attitude in flow | Disturbance, slow response | Non-contact three angles |
| Full-field surface deformation | Few points | Continuous speckle field |
| Rotating parts | Hard to mount sensors | Top view, short exposure, loop |
| Large models, many zones | Wiring and disturbance | More cameras, cascaded sync |

This is the reverse checklist: only where these gaps exist does the configuration stand. Continuous attitude maps to stereo, deformation to speckle, rotating parts to the loop, coverage to extra stations. Each item answers a gap.

<a id="english-section-8"></a>

## Signs of over-configuration

| Sign | How it looks | Consequence |
|---|---|---|
| Stations beyond coverage | More cameras than two suffice | Calibration and sync cost |
| Excessive damping | Three layers in steady runs | Heavier site setup |
| Duplicated means | Encoder plus full attitude solving | Redundant data |
| Idle speckle field | Full speckle for angles only | Wasted layout and effort |

Over-configuration rarely arrives in one purchase; it accumulates. Each layer looks reasonable alone, and together nobody asks whether this run uses it. The way back is the gap list: remove an item and ask which data is lost.

<a id="english-section-9"></a>

## Cost accounting: what added capability buys

| Addition | Buys | Not worth when |
|---|---|---|
| Stereo pair | Three-axis attitude | One axis only |
| Phase-locked loop | Same-phase rotors | Part static or speed only |
| Three damping layers | Stable reference in flow | Static, low-vibration runs |
| More cameras, cascade | Wide coverage | Small, concentrated model |
| Speckle field | Continuous deformation | Attitude only |

Every row returns to one question: will this run use it? Stations buy coverage, damping buys reference stability, the loop buys phase alignment, speckle buys deformation. Unused capability is maintenance cost.

<a id="english-section-10"></a>

## Boundaries: reverse judgement can misfire

Reverse judgement can misfire. Splitting needs too finely misses synchrony, since attitude and deformation can come from one blow-down; existing sensors also deserve cross-checks against optical data. Quasi-static does not mean forever static, and condition changes carry transients. Return to DIC when contact sensors start altering flow, when points and continuity fall short, or when rotors need same-phase capture.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List quantities and timing

State which angles are needed and whether each condition takes one value or a series.

### 2. Inventory existing sensors

Check what encoders, inertial units and balances provide, and write the gap list.

### 3. Trial capture in a small field

Where a gap exists, capture a small field and compare against existing readings.

### 4. Set configuration by gap

Add only what the gap needs: markers, speckle, loop or extra stations.

### 5. Review and trim after the run

Check whether added data was used; remove unused stations and layers.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC's place should be set by the gap, not the configuration list. When a run truly needs non-contact, continuous three-axis attitude and full-field deformation, it delivers with a stereo pair, markers and speckle, adding stations or a loop as needed. Conditions: existing tools cannot close the gap, continuous records are needed, optical access is allowed.

Boundaries first: for one axis or a quasi-static angle, an encoder suffices and the stereo and loop setup is unnecessary; with a balance giving loads and no interest in attitude, DIC is redundant; for a small model in steady runs, filling stations and damping is not worth it.

<a id="english-section-13"></a>

## Frequently asked questions

### Why is a stereo pair redundant for a single-axis need?

Because the question is one axis. An encoder gives it directly; stereo separates three angles in space. The full setup adds calibration and sync work without new information.

### An encoder and balance already exist; would DIC duplicate them?

They answer different questions: balance gives load, encoder gives mechanism angle, DIC gives surface attitude and deformation. If the first two cover the run, DIC repeats cost.

### Using existing tools first, when should DIC be reconsidered?

When contact alters flow, points and continuity fall short, or rotating parts need same-phase capture. Compare against existing readings first.

<a id="english-section-14"></a>

## Conclusion

Deciding whether to adopt DIC matters more than whether it is good. For one axis, a quasi-static angle, or data covered by encoders and a balance, existing tools are more direct and the full-field setup is extra. List the gaps and match configuration item by item.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
