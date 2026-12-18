# 什么时候不必上高分辨 DIC 做分层监测：无损检测够用与配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 配置清单越写越长的方案，常常没人追问一句：这个需求不做行不行？这篇反着来，先讲哪些场合常规无损检测就够、哪些配置属于过剩，再说什么时候高分辨 DIC 才值得上。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [先说不用：哪些需求常规手段就够](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [无损检测已经够用的情形](#chinese-section-4)
- [只要终态尺寸的试验](#chinese-section-5)
- [透明材料：DVC 或常规透视更直接](#chinese-section-6)
- [配置过剩的四种表现](#chinese-section-7)
- [什么情况下高分辨 DIC 才值得上](#chinese-section-8)
- [成本与排期：容易被忽略的账](#chinese-section-9)
- [边界：反向判断也有边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

分层监测不是一律要上高分辨 DIC。先反问：你要的是有没有分层、面积多大，还是它什么时候开始、往哪长、尖端张开多少？只要前者，常规无损检测扫一遍就够；材料是玻璃纤维这类透明或半透明层合板，想直接看内部，X 射线 CT 加 DVC 更对路；只关心最终承载力或剩余强度，加载完再测一次即可。高分辨率 DIC 的价值在连续演化与微应变前兆，不在替代无损检测。配置过剩的典型样子是：花大价钱买了高像素与双面，最后只用了一张终态云图。判断顺序很重要：先问需求，再看材料，最后才在参数表里挑配置。

<a id="chinese-section-2"></a>

## 先说不用：哪些需求常规手段就够

在下笔写技术方案之前，先把不用什么说清楚，往往比列配置清单更能省钱。

| 需求 | 常规手段 | 是否够 |
|---|---|---|
| 有没有分层、面积多大 | 常规无损检测 | 够 |
| 分层在哪个位置 | 无损检测成像 | 够，能定位 |
| 只看最终承载或剩余强度 | 加载到破坏后测量 | 够 |
| 透明材料内部三维形貌 | X 射线 CT 加 DVC | 够，且更直接 |
| 何时起、往哪长、尖端张开多少 | 常规手段给不出 | 不够，才轮到高分辨 DIC |

这几类需求里，前四类都不需要在加载全程盯着表面。常规无损检测能确认分层存在与位置，查的是结果；终态试验只关心最后的强度和变形，做完再测；透明材料能直接成像内部，绕到表面反而是远路。只有当问题变成过程量——何时起、往哪走、张开多少——常规手段答不上来，才值得考虑高分辨率 DIC。分层监测里最常见的浪费，是把结果问题当作过程问题来做，方案越写越复杂，真正要的答案却没更清楚。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求层级 | 建议配置 | 不必上 |
|---|---|---|
| 只查有无与位置 | 常规无损检测 | 高分辨全场 |
| 只看终态 | 加载破坏后测量 | 连续采集 |
| 想看内部三维 | X 射线 CT 加 DVC，限透明或半透明 | 表面高分辨 |
| 要看前兆与演化 | 两千万像素级相机加微距，视场几毫米 | 常规配置不够 |
| 要判是否穿透 | 双面同步测量 | 单面高分辨 |

配置像台阶，不是一次到顶。先确认需求停在哪一层：只查有无，无损检测即可；看内部，透明材料走 CT 加 DVC；只有要过程量，才把视场缩小、像素提高、连续采集与双面配齐。跳级买单的结果，往往是多花的钱只换来一张没人再看第二眼的云图。台阶式配置的好处是每一步都能单独交付：结果类问题先闭环，再决定要不要往上加。

<a id="chinese-section-4"></a>

## 无损检测已经够用的情形

| 无损检测能回答 | 怎么答 | 局限 |
|---|---|---|
| 有没有分层 | 成像对比 | 不告诉起始时间 |
| 分层在哪 | 定位成像 | 不告诉扩展方向 |
| 面积多大 | 成像测量 | 不告诉过程速率 |
| 是否穿透 | 视手段而定 | 给不出应变场 |

常规无损检测是查结果的手段，已经能回答有无、位置、面积这几件事。若试验目的就是验收或筛查，或者只想在加载前后比对分层有没有扩大，它比上 DIC 省事得多。局限也清楚：不告诉起始时间，不告诉扩展方向，不给连续应变场；一旦问题涉及过程，才需要换工具。如果试验报告只需要一句加载后有没有分层、面积多少，那么再漂亮的应变云图也不会改变结论。

<a id="chinese-section-5"></a>

## 只要终态尺寸的试验

| 关心什么 | 什么时候测 | 用什么 |
|---|---|---|
| 最终强度 | 加载到破坏 | 试验机 |
| 剩余强度 | 预定循环后测一次 | 试验机与无损检测 |
| 终态分层面积 | 卸载后测 | 无损检测 |
| 终态形貌 | 卸载后切片或 CT | 切片、CT |

终态尺寸类试验的关键是测点选在结束后。加载全程上 DIC，等于为一段你不打算分析的过程买存储和人工。除非过程中可能出现你关心的变化，比如提前失效或异常扩展，否则先想清楚：结果到手之后，会不会真的去读那些中间帧？

<a id="chinese-section-6"></a>

## 透明材料：DVC 或常规透视更直接

| 材料 | 直接看内部的手段 | 备注 |
|---|---|---|
| 玻璃纤维等透明或半透明层合板 | X 射线 CT 加 DVC | 能测内部三维场 |
| 不透明碳纤维层合板 | 表面 DIC 加双面 | 内部要用切片等 |
| 只需位置与形貌 | 常规 CT 或切片 | 不必做全场相关 |

材料透明或半透明时，内部本来就能测，绕着表面反推是舍近求远。要三维位移与应变场，上 X 射线 CT 加 DVC；只要位置和形貌，常规 CT 成像读图可能就够了，连三维相关都不必做。材料不透明，才回到表面，配合双面判断是否穿透。先看材料，再谈配置，顺序不能反。反过来，材料不透明时硬要上 CT 加 DVC，成本高而衬度不足，同样是配置买偏。

<a id="chinese-section-7"></a>

## 配置过剩的四种表现

| 表现 | 常见信号 | 怎么改 |
|---|---|---|
| 高像素低利用 | 只导出终态一张云图 | 降配或改无损检测 |
| 双面用不上 | 只装一面，另一面从未对照 | 单面即可，省一路 |
| 连续采集变存档 | 海量图像没人分析 | 降低频率或只留关键段 |
| 视场过大 | 单像素覆盖太粗，前兆看不见 | 视场缩到关注区 |

配置过剩不只浪费钱，还会带来反效果：双面多一路相机，标定和同步就多一处出错；连续采集存下海量图，没人处理；视场拉得太大，单像素覆盖变粗，几十个微应变的前兆反而被平均掉。花得多的方案，不一定测得准，甚至可能把关键信号弄丢。

<a id="chinese-section-8"></a>

## 什么情况下高分辨 DIC 才值得上

| 判据 | 具体情形 | 为什么值得 |
|---|---|---|
| 关心前兆 | 要读几十个微应变的变化 | 无损检测给不了 |
| 关心过程 | 要速率、要何时起 | 需要连续记录 |
| 关心尖端 | 要 CTOD、要标定 CZM | 需要位移场 |
| 关心穿透 | 两面要同一时刻对照 | 需要双面同步 |

反过来，四条判据满足任意一条，高分辨 DIC 就开始有价值。注意关心二字：不是据说它能测前兆就上，而是你的结论确实依赖前兆、过程、尖端位移或穿透判断。判据越具体，配置越不容易买偏。

<a id="chinese-section-9"></a>

## 成本与排期：容易被忽略的账

| 成本项 | 内容 | 容易被忽略在哪 |
|---|---|---|
| 设备 | 高像素、微距、双面 | 只比单价，不比需求 |
| 试验 | 制斑、标定、布光 | 占用加载工时 |
| 数据 | 存储与处理时间 | 海量图像拖慢交付 |
| 经验 | 读云图与判证据 | 结论不稳定、返工 |

预算表上人们只写相机与镜头，真正的开销在试验侧：制斑要时间，标定要窗口，双面要两套光路和同步，数据要人处理，云图要经验去读。如果试验设计与读图的人手不到位，再好的设备也可能产出一堆没人信的结果。把这几项摆上桌，再决定上不上。排期上也是同理：连续采集会拉长试验窗口，制斑与标定还要额外占用加载前后的时间，赶工期的项目尤其要算清楚。

<a id="chinese-section-10"></a>

## 边界：反向判断也有边界

提醒一句：说不必上，不是把分层监测推给粗糙手段了事。无损检测有盲区：早期几十个微应变的前兆它看不见，分层扩展的动态过程它给不出，尖端张开位移它不测。如果试验目的本来就是研究分层怎样起始与扩展，前面那些够用的判断都不成立。反向判断的本意，是让配置贴着问题走，而不是一味砍配置；砍错了，比买贵了更麻烦。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 写出要回答的问题

把有无、位置、面积、过程、尖端、穿透逐条写下，圈出必须靠过程量的那几条。

### 2. 按问题选够用的手段

只有结果类问题，先约常规无损检测；有内部三维需求且材料透明或半透明，考虑 X 射线 CT 加 DVC。

### 3. 核定高分辨 DIC 的用途

确认它只负责前兆、演化、CTOD 或穿透判断，其余交给更便宜的手段。

### 4. 只配用得到的功能

视场只盖关注区，双面只在要判穿透时加，连续采集按需要而非按习惯开。

### 5. 留一次复核

试验结束后核对：采集的数据有没有被用到，没用到的功能下一轮就砍掉。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统值得上的场合，是问题落在过程量上：分层何时起、往哪长、尖端张开多少、是否穿透。它用两千万像素级相机加微距镜头把视场缩到几毫米，抓几十个微应变的前兆，用连续采集追高应变带前沿，双面同步判断穿透，并给出尖端张开位移。成立条件有三条：需求确实依赖前兆或演化，关注区能稳定落在视场内，散斑、光照与标定撑得住长时间采集。

反过来，边界也要摆明：只为验收、只关心终态尺寸或承载力的试验，常规无损检测更直接，上高分辨配置不划算；材料透明且想要内部三维场，X 射线 CT 加 DVC 更对路，表面高分辨就成了多余；单面就够的试验加双面，是配置过剩。先确认需求停在哪一层，再谈配什么。判断配置是过剩还是不足，最后落在一句话上：每一个花钱的功能，都要能对应到一条结论。

<a id="chinese-section-13"></a>

## 常见问答

### 只想知道分层面积，有必要上高分辨 DIC 吗？

没必要。面积是结果问题，常规无损检测直接量。高分辨配置只在需要读起始、扩展或尖端张开时才值回票价。

### 试验只能给终态数据，是不是说明 DIC 没用？

不是。说明你的问题是终态而不是过程。若剩余强度或终态面积能回答，加载后再测即可；只有路径本身影响结论时，连续记录才加值。

### 玻璃纤维层合板要不要同时上表面 DIC 和 DVC？

两样都要时才上。只关心连续演化，表面 DIC 够；只想看内部三维形貌，DVC 更直接；两者叠加要有明确的两个问题。

<a id="chinese-section-14"></a>

## 结语

分层监测的配置，应该由问题倒推，而不是从参数表顺着推。有无、位置、面积这类结果问题，常规无损检测就够；过程问题，何时起、往哪长、张开多少、是否穿透，才轮得到高分辨率 DIC 与双面测量；透明材料看内部，CT 加 DVC 更直接。把不用的功能砍掉，省下的不只是钱，还有标定、同步与处理上的出错机会。

<a id="chinese-section-15"></a>

## 参考资料

[复合材料分层与脱粘—DIC 技术如何监测分层扩展的尖端裂纹？](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When high-resolution DIC is not needed for delamination monitoring: enough NDT and signs of overconfiguration

## Contents

- [Executive answer](#english-section-1)
- [What not to use first](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Where non-destructive testing is enough](#english-section-4)
- [Tests that need only final size](#english-section-5)
- [Clear materials: DVC or plain CT is more direct](#english-section-6)
- [Four signs of overconfiguration](#english-section-7)
- [When high-resolution DIC is worth it](#english-section-8)
- [Cost and schedule: the overlooked ledger](#english-section-9)
- [Boundaries: reverse judgement has limits](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

High-resolution DIC is not automatically the answer to delamination monitoring. Ask first: is the question whether delamination exists and how large it is, or when it starts, where it grows and how far the tip opens? For the first, non-destructive testing suffices. In clear laminates, X-ray CT with DVC sees the interior directly. For final strength or residual capacity, measure after loading. It earns its cost on continuous evolution and microstrain precursors; buying pixels and dual-side capture for one end-state contour is overconfiguration.

<a id="english-section-2"></a>

## What not to use first

Before writing a plan, clarify what is not needed; that often saves more than listing specifications.

| Need | Routine means | Enough? |
|---|---|---|
| Exists, and area | Non-destructive testing | Yes |
| Location | Non-destructive imaging | Yes, it locates |
| Final or residual strength | Measure after loading | Yes |
| Internal 3D in clear materials | X-ray CT with DVC | Yes, more direct |
| Onset, direction, tip opening | Routine means cannot | No; high-resolution DIC |

The first four need no continuous surface watch. Non-destructive testing confirms existence and location; final-state tests measure strength afterwards; clear materials image the interior directly. Only when the question becomes a process variable do routine means fail.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Level of need | Suggested configuration | Not needed |
|---|---|---|
| Existence and location | Non-destructive testing | High-resolution full field |
| Final state only | Measure after loading | Continuous capture |
| Internal 3D | X-ray CT with DVC, clear materials | Surface high resolution |
| Precursor and evolution | Twenty-megapixel-class camera, macro lens, few-millimetre field | Routine setup insufficient |
| Penetration | Dual-side capture | Single-side high resolution |

Configuration is a staircase, not a top step. Confirm where the need stops: existence points to non-destructive testing; an internal view in clear materials to CT with DVC; only process variables justify a small field, more pixels, continuous capture and dual sides. Skipping levels buys one unread contour.

<a id="english-section-4"></a>

## Where non-destructive testing is enough

| It answers | How | Limit |
|---|---|---|
| Is there delamination | Imaging contrast | No onset time |
| Where it is | Imaging | No growth direction |
| Area | Imaging | No growth rate |
| Penetration | Depends on method | No strain field |

Non-destructive testing checks outcome and already answers existence, location and area. For acceptance, screening or area comparison, it is simpler than DIC. Its limits are clear: no onset time, no growth direction, no continuous strain field. When the question turns into process, the tool changes.

<a id="english-section-5"></a>

## Tests that need only final size

| Care about | When to measure | With what |
|---|---|---|
| Final strength | Load to failure | Test machine |
| Residual strength | Once after set cycles | Machine and non-destructive testing |
| Final area | After unloading | Non-destructive testing |
| Final morphology | After unloading | Sectioning or CT |

Final-state tests read at the end. Running DIC through loading buys storage and analysis for frames nobody reads, unless early failure or abnormal growth may occur. Will anyone inspect intermediate frames once results arrive?

<a id="english-section-6"></a>

## Clear materials: DVC or plain CT is more direct

| Material | Direct interior means | Note |
|---|---|---|
| Glass fibre, translucent | X-ray CT with DVC | Internal 3D fields |
| Opaque carbon fibre | Surface DIC plus dual sides | Interior needs sectioning |
| Only location and shape | Plain CT or sectioning | No correlation needed |

When the material is clear, the interior is measurable; inferring it from the surface is a detour. For 3D displacement and strain fields, use X-ray CT with DVC; for location and shape alone, plain CT may suffice. Read the material before configuring.

<a id="english-section-7"></a>

## Four signs of overconfiguration

| Sign | Typical signal | Fix |
|---|---|---|
| High pixels, low use | One end-state contour exported | Downgrade or use non-destructive testing |
| Dual sides unused | One side never compared | Single side, save a channel |
| Continuous capture as archive | Images nobody analyses | Lower rate or key segments |
| Field too wide | Pixel footprint too coarse | Shrink field to interest region |

Overconfiguration wastes money and backfires. A second camera adds a calibration and synchronisation point; continuous capture stores unprocessed images; a wider field coarsens each pixel until precursors average away. Expensive does not mean accurate.

<a id="english-section-8"></a>

## When high-resolution DIC is worth it

| Criterion | Situation | Why worth it |
|---|---|---|
| Precursor | Tens of microstrain must be read | Non-destructive testing cannot |
| Process | Rate and onset needed | Requires continuous record |
| Tip | CTOD, CZM calibration needed | Requires displacement field |
| Penetration | Both sides at one moment | Requires dual-side synchrony |

One criterion met and high-resolution DIC earns its place. Note the word need: the conclusion must depend on them, not on advertising.

<a id="english-section-9"></a>

## Cost and schedule: the overlooked ledger

| Cost item | Content | Overlooked where |
|---|---|---|
| Equipment | Pixels, macro lens, dual sides | Comparing price, not need |
| Test | Speckle, calibration, lighting | Eats loading time |
| Data | Storage and processing | Large sets slow delivery |
| Skill | Reading contours, grading evidence | Unstable conclusions, rework |

Budgets list camera and lens; real cost sits on the test side: speckle takes time, calibration a window, dual sides two light paths and synchrony, data hands, contours judgement. Without the people, hardware yields results nobody trusts.

<a id="english-section-10"></a>

## Boundaries: reverse judgement has limits

One caution: not needed does not push monitoring back to crude means. Non-destructive testing has blind spots: precursors of tens of microstrain stay unseen, dynamic growth unquantified, tip opening displacement unmeasured. If the purpose is studying how delamination starts and grows, the earlier yes answers no longer hold. Reverse judgement fits configuration to question; it does not cut blindly.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Write down the questions

List existence, location, area, process, tip and penetration; circle those needing process variables.

### 2. Pick the sufficient means

Result-only questions start with non-destructive testing; internal 3D in clear materials points to CT with DVC.

### 3. Fix what DIC must deliver

Confirm it only covers precursor, evolution, CTOD or penetration; leave the rest to cheaper tools.

### 4. Configure only functions used

Field covers the region of interest; dual sides only for penetration; capture by need, not habit.

### 5. Review once afterwards

Check whether captured data was used; cut unused functions in the next round.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC earns its cost when the question is a process variable: when delamination starts, where it grows, how far the tip opens, whether it penetrated. A twenty-megapixel-class camera with macro lens shrinks the field to a few millimetres for tens-of-microstrain precursors; continuous capture tracks band fronts; dual sides judge penetration; contours yield tip opening displacement. Conditions: real need for precursor or evolution, region in view, stable speckle and calibration.

Reverse limits: for acceptance, final size or load capacity, non-destructive testing is more direct and this setup does not pay; clear materials wanting internal 3D fields fit CT with DVC, not surface high resolution; dual sides on a single-side test is overconfiguration. Decide the level of need before naming equipment.

<a id="english-section-13"></a>

## Frequently asked questions

### Is high-resolution DIC needed just for delamination area?

No. Area is a result question; non-destructive testing measures it directly. High resolution pays only when onset, growth or tip opening is needed.

### Does final-state data mean DIC is useless?

No. It means the question is final state. If residual strength or final area answers it, measure after loading; DIC adds value only when the path matters.

### Glass fibre laminate: surface DIC and DVC together?

Only if both surface evolution and internal 3D fields are required. Otherwise, continuous evolution points to surface DIC, direct internal morphology to DVC.

<a id="english-section-14"></a>

## Conclusion

Configuration runs backwards from the question. Result questions on existence, location and area are served by routine non-destructive testing; process questions on onset, direction, opening and penetration bring in high-resolution DIC and dual-side capture; clear materials are served better by CT with DVC. Cutting unused functions saves money and removes calibration, synchrony and processing errors.

<a id="english-section-15"></a>

## References

[Composite delamination and debonding: how DIC monitors the tip crack of delamination growth](https://www.xtop3d.com/faqdetail/fckzlw.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
