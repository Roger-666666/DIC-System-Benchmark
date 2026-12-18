# 什么时候不必上 3000 ℃ 方案：温度分档、降档配置与返工成本

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 3000 ℃ 档不是默认选项，它只在工况确实落在那个量级时才算配置，否则就是过剩。本文按需求分型、1500 ℃ 档与 3000 ℃ 档的差别、降档配置与返工成本拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [需求分型：谁真的需要 3000 ℃ 档](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [1500 ℃ 档与 3000 ℃ 档的差别](#chinese-section-4)
- [降档配置能省下什么](#chinese-section-5)
- [降档省不下的部分](#chinese-section-6)
- [返工成本从哪儿来](#chinese-section-7)
- [配置过剩的判断清单](#chinese-section-8)
- [温度补偿与不确定度](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

3000 ℃ 档是给工况确实落在那个量级的试验准备的，不是给所有高温试验准备的默认项。分型的方法是看三件事：温度档位、时间尺度、要回答的问题。工况温度远低于 3000 ℃ 时上这一档属于多余，因为链路里最吃余量的几项——散斑衰减、滤光带宽、防护窗厚度——都要按上限验证，而这些余量在低档位根本用不到。降档能省下图案验证、光路核算与存储成本，但省不下全场测量本身和温度补偿。真正要算的是返工成本：配置过高只是多花预算，配置过低要重做试验。这两种代价不对称，所以拿不准的时候宁可先补验证，也不要凭感觉降档。

<a id="chinese-section-2"></a>

## 需求分型：谁真的需要 3000 ℃ 档

先分型再谈配置：把试验按温度档位、时间尺度与要回答的问题分三类，需要 3000 ℃ 档的只是其中一部分。

| 类型 | 温度档位 | 典型问题 | 档位判断 |
|---|---|---|---|
| 高温长时 | 1500 ℃ 量级 | 蠕变、涂层失效 | 不必上 3000 ℃ 档 |
| 短时超高温 | 3000 ℃ 量级 | 喉衬烧蚀、靶板热冲击 | 需要 3000 ℃ 档 |
| 极限气动加热 | Ma7 量级 | 面板翘曲 | 需要按上限核算 |

分型里最容易出错的是把「温度高」直接等同于「要上 3000 ℃ 档」。喉衬的 2900 ℃ 是短时超高温，热防护系统的 Ma7 气动加热是持续工况，两者的配置重点不一样；而 1500 ℃ 量级的高温长时试验虽然也不低，但离 3000 ℃ 档的余量要求差得很远，按上限配就是浪费。分型还有一层用处：它把「要不要上这一档」变成一个可核对的问题，而不是一个默认前提。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 全场分布 | 全场应变测量 | 上万个测量点，±0.05% |
| 图案在超高温保持 | YSZ 涂层、纳米复合散斑 | 衰减＜5%，循环＞200 次 |
| 压住热辐射噪声 | 双窄带滤光 | 808 nm±5 nm、1064 nm±10 nm |
| 链路存活 | 蓝宝石防护窗 | 厚度 8 mm，隔绝 160 kW/m² |
| 抓瞬态过程 | 高速采集 | 1000 fps 追踪裂纹萌生 |
| 修正表观应变 | 实时温度场映射 | 不确定度＜50 με（@1500 ℃） |

这张表是判断「哪些配置在当前工况下用得上」的依据。逐行对着工况过一遍：温度档位不在 3000 ℃ 量级时，第二、三、四行的验证强度都可以降；过程不涉及瞬态时，第五行的帧率也可以降。最后一行则相反——温度补偿在任何档位都要保留，它不随档位变化。

<a id="chinese-section-4"></a>

## 1500 ℃ 档与 3000 ℃ 档的差别

| 维度 | 1500 ℃ 档 | 3000 ℃ 档 |
|---|---|---|
| 图案衰减要求 | 余量大 | 反射率衰减＜5% 需按上限验证 |
| 循环耐受 | 按实际循环次数 | 热冲击循环＞200 次 |
| 光学链路 | 余量较宽 | 滤光与防护窗按上限核算 |
| 不确定度 | ＜50 με（@1500 ℃） | 温度更高，余量变窄 |
| 验证成本 | 相对可控 | 需要按上限逐项验证 |

两档的差别不在「能不能测」，而在每一项要留多少余量。1500 ℃ 条件下应变测量不确定度＜50 με，往 3000 ℃ 走，光学链路、散斑与补偿算法的余量都变窄，档位要重新评估。这个差别是连续的而不是分档的——所谓分档，只是把连续余量在几个常用点上做了标记。所以工况刚好落在两档之间时，按更接近的那一档核算，再单独复核最吃余量的一项。

<a id="chinese-section-5"></a>

## 降档配置能省下什么

| 可省的部分 | 原因 | 省下的形式 |
|---|---|---|
| 图案上限验证 | 衰减与循环不必按 3000 ℃ 条件 | 验证工时与试样 |
| 光学链路核算 | 滤光带宽与窗口厚度可放宽 | 透过率与曝光余量 |
| 高速采集 | 过程不涉及瞬态 | 存储与解算成本 |
| 防护配置 | 热流密度低于上限 | 窗口规格与隔热套件 |

降档省下的是验证强度、透过率余量与存储成本。省下来的形式不只是预算，还有试验周期——按 3000 ℃ 上限验证图案需要做衰减与循环两套试验，降档之后这两套都可以按实际工况做，周期明显缩短。透过率余量也是实打实的收益：窗口不必按上限加厚，窄带不必收得那么紧，曝光时间就不必被拉长。

<a id="chinese-section-6"></a>

## 降档省不下的部分

| 省不下的部分 | 原因 |
|---|---|
| 全场测量本身 | 取决于要不要看分布，与温度档位无关 |
| 温度补偿 | 热膨胀在任何温度档都存在 |
| 图案可用性验证 | 降档也要验证附着力与对比度 |
| 标定与基准记录 | 任何档位都需要 |

有两样东西跟温度档位无关：全场测量本身和温度补偿。前者取决于要不要看应变分布而不是单点读数，后者是因为热膨胀在任何温度档都存在，不修正就会被读成应变。降档省的是余量，不是环节——环节砍掉一项，数据就不可信。图案可用性验证也省不掉：温度低了，附着力与对比度仍然会随时间和循环下滑，只是下滑得慢一些。

<a id="chinese-section-7"></a>

## 返工成本从哪儿来

| 返工来源 | 表现 | 代价 |
|---|---|---|
| 档位配低 | 图案或光路先撑不住 | 重做试验 |
| 档位配高 | 用不到的余量 | 多花预算与周期 |
| 帧率配低 | 错过裂纹萌生窗口 | 只能重采 |
| 温度补偿缺失 | 表观应变混进读数 | 数据需重新处理 |

返工成本分成两类，量级完全不同。档位配高只是多花预算与验证周期，不影响数据可用性；档位配低则会让图案或光路在试验中途撑不住，整场试验要重做。帧率配低同理——错过裂纹萌生窗口之后，重采的代价远高于当初多留一点存储。还有一种返工最隐蔽：漏掉温度补偿，数据看起来完整，但表观应变混在里面，只能重新处理甚至重新采集。

<a id="chinese-section-8"></a>

## 配置过剩的判断清单

| 判断问题 | 是 | 否 |
|---|---|---|
| 工况温度落在 3000 ℃ 量级？ | 按上限核算 | 考虑降档 |
| 过程有瞬态要抓？ | 保留 1000 fps | 降低帧率 |
| 需要看分布而非单点？ | 保留全场测量 | 考虑更简单的手段 |
| 循环次数超过 200 次？ | 验证图案耐受 | 按实际循环验证 |
| 接触式手段还够用？ | 先评估替代 | 上光学链路 |

这张清单按顺序问，能砍掉大部分配置过剩。最省事的判断是把每一项能力对到「这次要回答的问题」上：对不上的就是多余。反过来，若某一项确实要用而前提没验证过，那不是过剩而是缺口，要先补验证。清单的价值在于把「够不够」变成「用不用得上」——够不够是参数表回答的，用不用得上只有工况能回答。

<a id="chinese-section-9"></a>

## 温度补偿与不确定度

实时温度场映射补偿热膨胀引起的表观应变误差，在任何温度档都必要。1500 ℃ 条件下应变测量不确定度＜50 με，往 3000 ℃ 走余量变窄，档位要重新评估，不能直接外推。降档时这一环不能省：温度越低，热膨胀越小，但表观应变的量级仍然在测量不确定度附近，不修正一样会污染读数。反过来说，＜50 με 这个数字本身也不能跨档引用。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

| 读得出 | 读不出 |
|---|---|
| 表面散斑承载的位移与应变 | 材料内部缺陷与孔洞演化 |
| 全场应变分布 | 内部应力状态 |
| 裂纹萌生的时刻与位置 | 温度场本身，需实时温度场映射 |
| 当前档位下的不确定度 | 其他温度档位的不确定度 |

档位不只决定配置，也决定读数范围。＜50 με 是 1500 ℃ 条件下的不确定度，不能直接套到 3000 ℃。降档之后，图案、滤光与防护窗的余量都按新工况重新核算，读数的可信范围也跟着变——不能把高档位验证过的结论直接搬过来用。同样，低档位验证过的图案也不能直接拿到高温工况上用，衰减与循环耐受都要重新验证。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 按三件事分型

先看温度档位、时间尺度与要回答的问题，判断工况是否真的落在 3000 ℃ 量级。

### 2. 对照清单砍掉用不上的配置

逐项问清单里的五个问题，把对不上的配置先划掉，剩下的再谈核算。

### 3. 按实际工况核算余量

图案、滤光带宽、窗口厚度与帧率按实际工况核算，而不是按上限。

### 4. 验证前提并记录基准

用实际试样验证图案可用性与链路稳定性，完成标定并记录基准状态。

### 5. 解算并做温度补偿

解算全场结果，用实时温度场映射修正表观应变，标出不可解读的部分。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在选型这一环的定位，是把 3000 ℃ 档作为一个可选项与其他档位并列比较，而不是默认推荐。成立条件按档位核对：工况温度确实落在 3000 ℃ 量级时，图案衰减、循环耐受、滤光带宽与防护窗厚度才需要按上限核算；工况在 1500 ℃ 量级时，这些项按实际条件验证就够，但全场测量与实时温度场映射仍要成立。换句话说，档位决定余量，不决定要不要做全场测量。

边界很清楚：工况温度远低于 3000 ℃ 时上这一档属于多余，接触式手段够用时整套光学链路不划算，只做单点读数时全场测量也不必要。真正要权衡的是返工成本——配置过高多花预算和周期，配置过低要重做整场试验，两者不对称，所以拿不准时宁可先补验证，也不要凭感觉降档。还有一种常见的不必要：工况只在短时、单次条件下运行，却按上限做了图案的衰减与循环两套验证。

<a id="chinese-section-13"></a>

## 常见问答

### 1500 ℃ 档和 3000 ℃ 档差在哪？

差在每一项要留的余量，不在能不能测。1500 ℃ 条件下应变测量不确定度＜50 με，往 3000 ℃ 走，图案衰减、滤光带宽与防护窗厚度的验证强度都要按上限来。两档之间的余量是连续变化的，分档只是常用点上的标记。

### 降档之后最先撑不住的是哪一环？

通常是图案。散斑的附着力与对比度最先随温度和时间下滑，图案一旦剥落或对比度下降，后面的光路与算法再稳也算不出位移场。这也是为什么降档之后仍要按实际工况验证图案，而不是直接沿用旧的结论。

### 返工成本怎么估？

分两类估。档位配高只多花预算与验证周期；档位配低、帧率配低或漏掉温度补偿，会让数据不可用或需重新处理，代价远高于前者。两类代价不对称，所以拿不准时先补验证更划算。

<a id="chinese-section-14"></a>

## 结语

3000 ℃ 档只在工况确实落在那个量级时才值得上。分型看三件事：温度档位、时间尺度、要回答的问题；降档省的是余量与验证强度，省不下全场测量与温度补偿；返工成本则是不对称的——配高多花预算，配低要重做试验。先按清单砍掉用不上的配置，再按实际工况核算余量，比一上来按上限配齐更稳妥。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术攻克3000°C超高温应变测量难题](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When a 3000 degrees Celsius scheme is not needed: temperature tiers, downgraded configuration and rework cost

## Contents

- [Executive answer](#english-section-1)
- [Typing the need](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [What separates the two tiers](#english-section-4)
- [What a downgrade saves](#english-section-5)
- [What a downgrade cannot save](#english-section-6)
- [Where rework cost comes from](#english-section-7)
- [A checklist for excess](#english-section-8)
- [Temperature compensation and uncertainty](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The 3000 degrees Celsius tier is for tests whose condition really sits at that level, not a default for every hot test. Typing rests on temperature tier, time scale and the question. Far below that tier the configuration is redundant, because speckle decay, bandwidth and window thickness would be verified to the limit for nothing. A downgrade saves verification and storage, not full-field measurement or temperature compensation.

<a id="english-section-2"></a>

## Typing the need: who really needs the top tier

Type the need before configuring: sort tests by tier, time scale and question, and only some need the top tier.

| Type | Temperature tier | Question | Judgement |
|---|---|---|---|
| Long hot hold | 1500 degrees Celsius | Creep, coating failure | Top tier not needed |
| Short ultra-high heat | 3000 degrees Celsius | Liner ablation, shock | Top tier needed |
| Aerodynamic heating | Ma7 | Panel warpage | Work out at limit |

The common mistake is equating high temperature with needing the top tier. The liner at 2900 degrees Celsius is short and ultra-high, while the protection system under Ma7 heating is sustained. A long hold at 1500 degrees Celsius is hot but far from the top tier's margin.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Full-field distribution | Full-field strain | Tens of thousands of points, ±0.05% |
| Pattern holds | YSZ coating, nanocomposite | Decay below 5%, over 200 cycles |
| Suppress radiation noise | Narrow-band filtering | 808 nm±5 nm, 1064 nm±10 nm |
| Chain survives | Sapphire window | 8 mm, isolates 160 kW/m² |
| Catch transients | High-speed capture | 1000 fps on crack initiation |
| Correct apparent strain | Real-time temperature field mapping | Below 50 microstrain at 1500 degrees Celsius |

This table shows which items the condition actually uses. Below the top tier, rows two to four can be verified less harshly; with no transient, row five drops.

<a id="english-section-4"></a>

## What separates the 1500 and 3000 degrees Celsius tiers

| Dimension | 1500 degrees Celsius | 3000 degrees Celsius |
|---|---|---|
| Pattern decay | Ample margin | Below 5% verified at limit |
| Cycling endurance | Against actual cycles | Over 200 shock cycles |
| Optical chain | Wider margin | Filtering and window at limit |
| Uncertainty | Below 50 microstrain | Margin narrows with heat |
| Verification cost | Manageable | Verified item by item |

The two tiers differ not in whether measurement is possible but in how much margin each item needs. At 1500 degrees Celsius uncertainty is below 50 microstrain; towards 3000 degrees Celsius the margins narrow. A tier is only a label on a continuum.

<a id="english-section-5"></a>

## What a downgrade saves

| What can be saved | Why | Form of saving |
|---|---|---|
| Limit verification of pattern | Decay and cycling follow the condition | Time and specimens |
| Optical chain calculation | Bandwidth and thickness relaxed | Transmittance and exposure |
| High-speed capture | No transient involved | Storage and solving |
| Protection configuration | Heat flux below the limit | Window spec |

A downgrade saves verification intensity, transmittance margin and storage. The saving is not only budget but schedule: the top tier needs both decay and cycling tests, while a lower tier lets both follow the condition.

<a id="english-section-6"></a>

## What a downgrade cannot save

| Cannot be saved | Why |
|---|---|
| Full-field measurement | Depends on needing a distribution |
| Temperature compensation | Expansion exists at every tier |
| Pattern usability check | Adhesion and contrast need verifying |
| Calibration and baseline | Needed at every tier |

Two things are independent of the tier: full-field measurement and temperature compensation. The first depends on whether a distribution is needed rather than a point; the second exists because expansion occurs at every tier.

<a id="english-section-7"></a>

## Where rework cost comes from

| Source of rework | How it shows | Cost |
|---|---|---|
| Tier too low | Pattern or optics give way | Redo the test |
| Tier too high | Margin never used | Extra budget and schedule |
| Frame rate too low | Initiation window missed | Re-capture only |
| Compensation missing | Apparent strain mixed in | Data reprocessed |

Rework falls into two kinds with very different weight. A tier set too high costs budget and verification time but leaves the data usable. A tier set too low lets the pattern give way mid-test, and the test is redone. Missing the initiation window makes re-capture dearer than storage.

<a id="english-section-8"></a>

## A checklist for excess

| Question | Yes | No |
|---|---|---|
| Is the temperature at the top tier? | Work out at the limit | Consider a downgrade |
| Is there a transient to catch? | Keep 1000 fps | Lower the frame rate |
| Is a distribution needed? | Keep full-field | Simpler means |
| Are cycles beyond 200? | Verify pattern endurance | Verify actual cycles |
| Do contact methods suffice? | Assess the alternative | Use the optical chain |

Asked in order, this list removes most excess. Map each capability to a question in the current test: whatever does not match is redundant. A capability needed but unverified is a gap.

<a id="english-section-9"></a>

## Temperature compensation and uncertainty

Real-time temperature field mapping compensates apparent strain from thermal expansion and is needed at every tier. At 1500 degrees Celsius uncertainty is below 50 microstrain; above that the margin narrows. This link cannot be dropped on a downgrade: apparent strain still sits near that uncertainty.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

| Can be read | Cannot be read |
|---|---|
| Displacement and strain on surface speckle | Internal defects and pores |
| Full-field strain distribution | Internal stress state |
| When and where a crack initiates | Temperature, needs mapping |
| Uncertainty at the current tier | Uncertainty at another tier |

The tier sets the configuration and the reading range. Below 50 microstrain belongs to 1500 degrees Celsius and cannot be carried to 3000 degrees Celsius. After a downgrade, margins are reworked and the range changes.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Type the need on three things

Check tier, time scale and the question, then decide whether the condition sits at the top tier.

### 2. Cut unused configuration against the checklist

Ask the five questions in order and strike out what does not match.

### 3. Work out margins from the actual condition

Pattern, bandwidth, window thickness and frame rate follow the condition, not the limit.

### 4. Verify premises and record the baseline

Check pattern usability and chain stability on the real specimen, then calibrate and record baseline.

### 5. Solve and apply temperature compensation

Solve the result, correct apparent strain with real-time temperature field mapping, and mark what cannot be read.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On selection, the XTDIC 3D full-field strain measurement system treats the 3000 degrees Celsius tier as one option alongside other tiers, not a default. Conditions are checked per tier. Only when the condition really sits at that level do pattern decay, cycling endurance, bandwidth and window thickness need working out at the limit. At 1500 degrees Celsius those items follow the condition, while full-field measurement and temperature field mapping must still hold.

The boundary is clear: far below 3000 degrees Celsius this tier is redundant, when contact methods suffice the optical chain is not worth it, and when only point readings are needed full-field is unnecessary. What must be weighed is rework: too high costs budget, too low costs the test.

<a id="english-section-13"></a>

## Frequently asked questions

### What separates the 1500 and 3000 degrees Celsius tiers?

The difference lies in how much margin each item needs, not in whether measurement is possible. At 1500 degrees Celsius uncertainty is below 50 microstrain; above that, pattern decay, bandwidth and window thickness must be verified at limit.

### What gives way first after a downgrade?

Usually the pattern. Adhesion and contrast fall first with temperature and time, and once it flakes no algorithm recovers the displacement field.

### How should rework cost be estimated?

In two parts. A tier set too high costs budget and verification time only. A tier or frame rate set too low, or missing compensation, makes data unusable.

<a id="english-section-14"></a>

## Conclusion

The 3000 degrees Celsius tier is worth taking only when the condition really sits at that level. Typing rests on tier, time scale and the question; a downgrade saves margin but not full-field measurement or temperature compensation; and rework is asymmetric. Cutting unused configuration first beats configuring to the limit.

<a id="english-section-15"></a>

## References

[DIC conquers strain measurement at 3000 degrees Celsius](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
