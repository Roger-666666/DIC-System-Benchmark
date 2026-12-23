# 外参复用与工况切换：开口、闭口之间怎么少折腾

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 开口段和闭口段来回换，费时间的常常是重装相机和重标定。这篇讲外参复用的前提、切换时改什么、以及什么时候必须重新标。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [切换工况最费时间的是哪一步](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [标定三件事：标定板、视场、相机姿态](#chinese-section-4)
- [大视场与远场精度衰减](#chinese-section-5)
- [外参复用成立的前提](#chinese-section-6)
- [参数配置怎么按段切换](#chinese-section-7)
- [光学屏蔽与稳定照明](#chinese-section-8)
- [切换前的复核清单](#chinese-section-9)
- [边界：什么时候必须重新标定](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

开口段和闭口段来回切换，最耗时间的往往不是吹风，而是重新布测点、重新找基准、重新标定。DIC 的相机外参在两类试验段之间可以复用，标定完成后靠参数配置就能从开口段的强扰动动态采集切到闭口段的稳态高精度标定，不必反复调试传感测点，多工况对比的周期随之缩短。但复用有硬前提：相机支架、镜头和观察窗没被动过，标定板精度、视场覆盖度和相机姿态在第一次标定时就过关，大视场的远场精度衰减也控制在可接受范围。边界同样清楚：支架动过、窗口换过、视场调过，外参必须重标；只吹一个试验段、只做一组工况，谈复用就没多大意义。复用省的是重复劳动，不是省掉标定本身。

<a id="chinese-section-2"></a>

## 切换工况最费时间的是哪一步

先说清楚一件事：外参复用省下的是重复标定，第一次标定该花的功夫一点不能少。开口段要短曝光、重复采样，闭口段要稳态多帧、高精度标定，两段的采集节奏差得远；如果每换一段就把双相机拆下来重装、把测点重贴一遍，光准备就能吃掉大半天。DIC 把相机固定在同一位置，靠软件里的参数配置而不是硬件拆装来适配工况，标定外参留着，换段只改采集与解算参数。还有一点：测点重贴之后，前后工况的数据还得重新对齐，比较起来更费劲。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置 | 结果 |
|---|---|---|
| 两段快速切换 | 外参复用、参数配置 | 不必反复调试测点 |
| 三维重建精度 | 标定板精度、视场覆盖、相机姿态 | 控制重建误差 |
| 大视场测量 | 全视场标定、盯远场 | 压低远场精度衰减 |
| 开口强扰动 | 短曝光、重复采样 | 动态采集稳住 |
| 闭口稳态 | 稳态多帧、高精度标定 | 亚角级转角、微米级位移 |

支撑复用的不是某一项硬件，而是第一次标定把三件事做扎实：标定板本身够准，标定视场覆盖住叶根到叶尖，相机姿态稳定且被记录清楚。这三件事决定了三维重建精度，也决定了换段之后旧外参还能不能信。第一次标定做扎实，比换段时补救便宜得多；外参是两段之间不该丢的东西。

<a id="chinese-section-4"></a>

## 标定三件事：标定板、视场、相机姿态

| 要素 | 作用 | 要求 |
|---|---|---|
| 标定板精度 | 决定重建基准的准确度 | 板本身精度要过关 |
| 视场覆盖度 | 覆盖叶根到叶尖 | 边缘也要有标定约束 |
| 相机姿态 | 影响双目交会与重建 | 固定好并记录 |

标定板精度是地基，板不准，后面算得再快也是偏的；视场覆盖度决定标定约束够不够，标定板只盖住画面中间，叶尖那片就没有约束，三维重建在边缘会松；相机姿态影响双目的交会角度与重建稳定性，架好之后要锁紧，并记下每次的状态，换段时才知道有没有动过。标定板和视场是试验前一次定好的，相机姿态却可能在开关观察窗或换段时被碰到。

<a id="chinese-section-5"></a>

## 大视场与远场精度衰减

| 项目 | 说明 |
|---|---|
| 现象 | 大视场下远场区域精度衰减 |
| 原因 | 标定约束与像素覆盖都摊薄 |
| 处理 | 标定板覆盖全视场，必要时分区标定 |
| 影响 | 叶尖位移与转角误差放大 |

大视场旋翼测量绕不开远场衰减：视场拉大，同样的相机分辨率摊到叶尖上的像素变少，标定板又常常盖不到最边上，重建误差就在边缘悄悄放大。办法是让标定板尽量覆盖全视场，把叶尖区域也纳入约束，并在试验前用已知尺寸核对远场精度，别只看画面中心。核对用的尺寸块不用复杂，只要落在画面边缘、尺寸已知，就能看出重建有没有走样。

<a id="chinese-section-6"></a>

## 外参复用成立的前提

| 前提 | 说明 | 缺了会怎样 |
|---|---|---|
| 支架未动 | 相机支架、镜头没被碰过 | 外参失效，要重标 |
| 窗口未换 | 观察窗位置与状态不变 | 光路变了，重建偏 |
| 视场未调 | 焦距、光圈、方位未改 | 旧参数不适用 |
| 记录完整 | 标定状态与环境记清楚 | 无法判断能否复用 |

复用听起来省事，前提却一条都不能松。相机支架被碰一下、镜头调过焦、观察窗换过玻璃，外参就已经不是原来那组了，拿旧参数硬套，图像照样能出，角度和位移却带着系统偏差。最稳妥的做法是把这些状态写进记录，换段前逐条核对。记录不必复杂，时间、相机位置、镜头参数和标定日期几项就够用。

<a id="chinese-section-7"></a>

## 参数配置怎么按段切换

| 工况 | 采集与解算配置 |
|---|---|
| 开口段动态 | 短曝光、高帧率、重复采样 |
| 闭口段稳态 | 稳态多帧、高精度标定采集 |
| 共通项 | 散斑、视场、标定外参 |
| 切换动作 | 改参数配置，不动硬件 |

两段切换时，变的是采集与解算参数，不变的是相机位置、散斑和标定外参。开口段把快门压短、帧率提上去，强扰动工况加重复采样做统计平均；闭口段放慢节奏，用稳态多帧把随机噪声压下去，把亚角级转角、微米级位移的标定精度发挥出来。参数配置最好按段存成两套，切换时整套调用，避免漏改一项。切换时最怕改了一半：帧率改了曝光没改，或曝光改了照明没动。

<a id="chinese-section-8"></a>

## 光学屏蔽与稳定照明

| 干扰 | 来源 | 处理 |
|---|---|---|
| 折射率脉动 | 开口射流与环境交换 | 短曝光、重复采样 |
| 内壁反光 | 闭口腔体与观察窗 | 遮挡、调整观察角 |
| 照明不匀 | 光源布置与遮挡 | 稳定照明、光学屏蔽 |

两段的光学环境都不干净，只是脏法不同。开口段怕气流折射率脉动和外部杂光，靠短曝光、稳定照明和光学屏蔽压；闭口段怕腔体反光，靠遮挡、挡板和观察角避。屏蔽和照明在第一次布置时就固定下来，换段时不必重搭，这也是复用的一部分。照明要稳，亮度、角度别让气流扰动带着跑，否则两段数据的亮度基线对不上。

<a id="chinese-section-9"></a>

## 切换前的复核清单

| 检查项 | 判断 | 处理 |
|---|---|---|
| 支架与镜头 | 有无碰动、松动 | 动过就重标 |
| 观察窗 | 有无更换、脏污 | 清洁或重标 |
| 标定板 | 覆盖是否仍全 | 不足就补标 |
| 远场 | 已知尺寸核对 | 超差就分区处理 |

换段前花十分钟走一遍清单，比吹完风再怀疑数据划算。复核不是为了走形式，而是确认外参还成立；任一项没过，就老老实实重标，别指望后面靠算法把系统偏差修回来。清单最好贴在风洞旁边，换段的人顺手就能勾。

<a id="chinese-section-10"></a>

## 边界：什么时候必须重新标定

外参复用不是永远有效。只要相机、镜头、支架、观察窗任何一个环节变了，或视场、焦距被调整，旧外参就不能再用；长期试验里支架的微动、温度变化带来的漂移，也要靠定期复核去发现。复用的前提是第一次标定足够扎实，标定板精度不够、视场覆盖不全，复用只会把同一个偏差带到所有工况。还有一层边界：能复用的是外参和参数配置，散斑状态、光源老化、窗口脏污这些会随试验变化的东西，得单独检查。只做一个试验段、一组工况时，做一套完整的外参管理流程属于配置过剩，收益很小。复用还是重标，看切换频率与精度要求。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 固定相机与观察窗

把双相机、镜头、支架和观察窗一次装牢锁紧，记下初始姿态与位置。

### 2. 做覆盖全视场的标定

标定板覆盖叶根到叶尖，确认标定板精度，记录外参与远场精度。

### 3. 存两套参数配置

按开口段动态与闭口段稳态各存一套采集与解算参数，标注适用工况。

### 4. 切换前逐项复核

换段前核对支架、镜头、窗口、标定板覆盖与远场，确认外参仍成立。

### 5. 采集、解算与归档

按段调用参数采集与解算，查跟踪连续性，把复核记录与数据一起归档。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

对多工况对比试验来说，XTDIC 三维全场应变测量系统省下来的其实是切换成本：相机和观察窗固定后，第一次标定把外参、视场与远场精度定下来，开口段走强扰动动态采集、闭口段走稳态高精度标定，两段之间只改参数配置，不拆硬件、不重贴测点，多工况对比的周期自然短下来。成立条件有三条：标定板精度过关且覆盖全视场，相机支架、镜头和观察窗在换段时没有被碰动，第一次标定后做过远场复核并留了记录。边界也说清楚：支架动过、窗口换过、视场调过，外参必须重标，复用无从谈起；只吹一个试验段、只做一组工况，专门维护一套外参复用流程并不划算；标定板精度不足或远场早已衰减，复用只会把偏差重复下去。先算清换段频率，再决定要不要把复用做成一件事。

<a id="chinese-section-13"></a>

## 常见问答

### 外参复用是不是换段后就不用再标定了？

不是。复用的是没动过的那组外参，前提是支架、镜头、观察窗都没变。换段前要做复核，任何一项动过就得重标，别拿旧参数硬套。

### 标定板只盖住画面中间，叶尖还能测准吗？

悬。标定视场覆盖不够，边缘区域缺少约束，大视场下远场精度衰减会更明显。标定板尽量覆盖叶根到叶尖，必要时补标，并用已知尺寸核对远场。

### 开口、闭口切换时，照明和屏蔽要重搭吗？

不必重搭，但要检查。光源、遮光与光学屏蔽在第一次布置时固定好，两段都能用；开口段靠短曝光和重复采样压折射率脉动，闭口段靠遮挡与观察角避腔体反光。

<a id="chinese-section-14"></a>

## 结语

外参复用这件事，说到底是把功夫花在前面：第一次标定做扎实、相机和窗口锁住、记录留全，后面换段才谈得上省事。它省的是重复标定和拆装，不是标定本身，也救不了精度不够的标定板和被碰歪的支架。要不要做这套管理，先看有多少工况要对比；工况少、只吹一段，老老实实标一次就够了。这笔账算在前面，比换段时手忙脚乱强，也省得把时间花在重复劳动上。

<a id="chinese-section-15"></a>

## 参考资料

[开口与闭口风洞旋翼 DIC 测量方案](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Extrinsic reuse and condition switching: less fuss between open and closed sections

## Contents

- [Executive answer](#english-section-1)
- [Which switch step costs the most time](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Three calibration items: target, field, camera pose](#english-section-4)
- [Large field and far-field accuracy decay](#english-section-5)
- [Premises for extrinsic reuse](#english-section-6)
- [Switching parameter sets by section](#english-section-7)
- [Optical shielding and stable lighting](#english-section-8)
- [Checklist before switching](#english-section-9)
- [Boundaries: when recalibration is mandatory](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Switching between open and closed sections, time goes not into blowing wind but into re-placing points, re-finding datums and recalibrating. DIC camera external parameters carry over between sections; after calibration, parameter settings move from disturbed open-section dynamic acquisition to steady closed-section calibration without re-debugging points, shortening comparison campaigns. Reuse needs mounts, lenses and window untouched, with target accuracy, coverage and camera pose sound from first calibration and far-field decay controlled. Move the mount, window or field: recalibrate. With one section and one condition, reuse matters little.

<a id="english-section-2"></a>

## Which switch step costs the most time

Reuse saves repeated calibration, not the first calibration. Open runs need short exposure and repeats, closed runs need steady frames and precise calibration; if every switch means dismantling both cameras and re-placing points, preparation alone eats half a day. DIC fixes cameras in one position and adapts conditions through software parameter settings rather than hardware changes, keeping external parameters and changing only acquisition and solving settings.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Configuration | Result |
|---|---|---|
| Fast switching | Extrinsic reuse, settings | No re-debugging points |
| Reconstruction accuracy | Target, coverage, camera pose | Reconstruction error controlled |
| Large field | Full-field calibration, far check | Far-field decay limited |
| Disturbed open runs | Short exposure, repeats | Dynamic data stable |
| Steady closed runs | Steady frames, precise calibration | Sub-degree angle, micron shift |

Reuse rests not on one hardware item but on three things done well at first calibration: accurate target, field covering root to tip, stable recorded camera pose. Those set reconstruction accuracy and whether old parameters stay trustworthy.

<a id="english-section-4"></a>

## Three calibration items: target, field, camera pose

| Item | Role | Requirement |
|---|---|---|
| Target accuracy | Sets reconstruction datum | Accurate target itself |
| Field coverage | Covers root to tip | Edge constraints included |
| Camera pose | Affects stereo intersection | Fixed and recorded |

Target accuracy is the foundation; a poor target biases everything after it. Field coverage decides whether constraints are enough: if the target only fills the frame center, the tip has no constraint and reconstruction loosens at the edge. Camera pose affects stereo intersection and stability, so lock it after mounting and record its state each time.

<a id="english-section-5"></a>

## Large field and far-field accuracy decay

| Item | Note |
|---|---|
| Symptom | Accuracy decays in far field |
| Cause | Constraints and pixels spread thin |
| Treatment | Full-field target, zone calibration |
| Effect | Tip displacement error grows |

Large-field rotor tests face far-field decay: widen the field and fewer pixels land on the tip, while the target often stops short of the edge, so error grows quietly there. Let the target cover as much of the field as possible, bring the tip zone under constraint, and verify far-field accuracy with a known dimension before the test.

<a id="english-section-6"></a>

## Premises for extrinsic reuse

| Premise | Explanation | If missing |
|---|---|---|
| Mount untouched | Cameras, lenses not bumped | Parameters invalid |
| Window unchanged | Position and state fixed | Path changed, bias |
| Field untouched | Focal length, aperture, aim fixed | Old settings unusable |
| Complete records | Calibration state logged | Cannot judge reuse |

Reuse sounds easy, but no premise can be relaxed. A bumped mount, refocused lens or replaced window means external parameters are no longer the same set; applying old values still produces images, with systematic bias in angles and displacement. Log these states and check them item by item before a switch.

<a id="english-section-7"></a>

## Switching parameter sets by section

| Condition | Acquisition and solving |
|---|---|
| Dynamic open | Short exposure, high rate, repeats |
| Steady closed | Steady frames, precise calibration |
| Shared | Speckle, field, external parameters |
| Switch action | Change settings, not hardware |

Across a switch, acquisition and solving settings change while camera position, speckle and external parameters stay. Open runs shorten shutter and raise rate, adding repeats for disturbed conditions; closed runs use steady frames to average noise, drawing out sub-degree angles and micron displacement. Store two parameter sets, one per section, and call the whole set on switching.

<a id="english-section-8"></a>

## Optical shielding and stable lighting

| Disturbance | Source | Treatment |
|---|---|---|
| Index pulsation | Jet and room exchange | Short exposure, repeats |
| Wall reflection | Cavity and viewing window | Shading, viewing angle |
| Uneven lighting | Lamp layout, blockage | Stable light, shielding |

Both sections have dirty optics, in different ways. Open runs suffer index pulsation and stray room light, answered by short exposure, stable lighting and optical shielding; closed runs suffer cavity reflection, answered by shading, baffles and viewing angle. Fix shielding and lighting at first setup so a switch needs no rebuild; that is part of reuse too.

<a id="english-section-9"></a>

## Checklist before switching

| Check | Judgment | Action |
|---|---|---|
| Mount and lens | Bumped or loose | Recalibrate |
| Viewing window | Replaced or dirty | Clean or recalibrate |
| Target | Still covers field | Add calibration |
| Far field | Known-size check | Zone treatment |

Ten minutes on the checklist before a switch beats doubting data afterward. It confirms external parameters still hold. If any item fails, recalibrate; do not expect algorithms to subtract a systematic bias later.

<a id="english-section-10"></a>

## Boundaries: when recalibration is mandatory

Reuse does not last forever. Change the camera, lens, mount or window, or adjust field and focal length, and old parameters are void; mount creep and temperature drift need periodic checks. Reuse assumes a sound first calibration; a weak target or partial coverage only repeats the same bias. Only parameters and settings are reusable, while speckle state, lamp aging and window dirt change with the campaign. For one section and one condition, managing reuse is excess and yields little.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix cameras and window

Mount both cameras, lenses, brackets and window firmly; record initial pose and position.

### 2. Calibrate over the full field

Cover root to tip with the target, confirm accuracy, record parameters and far-field accuracy.

### 3. Store two parameter sets

Save one acquisition and solving set for open runs and one for closed runs.

### 4. Reinspect before switching

Check mount, lens, window, target coverage and far field; confirm parameters still hold.

### 5. Acquire, solve and archive

Acquire and solve with section settings, check tracking continuity, archive records with data.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For multi-condition comparison, what XTDIC saves is switching cost: with cameras and window fixed, first calibration sets external parameters, field and far-field accuracy; open runs use dynamic acquisition and closed runs steady precise calibration, and a switch changes settings only, with no dismantling or re-placing points. Conditions: accurate target covering the full field, mounts, lenses and window untouched, and a recorded far-field check. Boundary: moved mounts, a changed window or adjusted field void the parameters; for one section and one condition, a reuse process is poor value; with a weak target or decayed far field, reuse repeats the bias. Count your switches first.

<a id="english-section-13"></a>

## Frequently asked questions

### Does extrinsic reuse mean no calibration after a switch?

No. Reuse covers the untouched parameter set, with mount, lens and window unchanged. Check before switching; if anything moved, recalibrate.

### If the target covers only the frame center, is the tip still accurate?

Doubtful. Partial coverage leaves edges unconstrained, and far-field decay grows. Cover root to tip, add calibration if needed, verify the far field with a known size.

### Do lighting and shielding need rebuilding between sections?

No rebuild, but check them. Lamps, shading and shielding fixed at first setup serve both sections; open runs add short exposure and repeats, closed runs shade reflection. Confirm state on switching.

<a id="english-section-14"></a>

## Conclusion

Extrinsic reuse puts the effort up front: calibrate soundly, lock cameras and window, keep complete records, and later switches get easier. It saves repeated calibration and dismantling, not calibration itself, and cannot rescue a weak target or a bent mount. Decide by how many conditions you compare; with one section and one run, calibrate once and move on.

<a id="english-section-15"></a>

## References

[Open and closed wind tunnel rotor DIC measurement](https://www.xtop3d.com/faqdetail/fkbkfdsy.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
