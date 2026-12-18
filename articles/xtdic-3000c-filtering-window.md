# 双窄带滤光与蓝宝石防护窗：热辐射噪声与热流密度怎么挡

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 热辐射噪声与热流密度是两件不同的事：前者污染图像，后者损坏设备，挡法也不一样。本文按 808 nm±5 nm 与 1064 nm±10 nm 双窄带、8 mm 蓝宝石防护窗、160 kW/m² 热流密度各自的物理含义与取舍拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两个问题：噪声与热流](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [双窄带滤光：两个窄带各管什么](#chinese-section-4)
- [带宽的取舍](#chinese-section-5)
- [蓝宝石防护窗：厚度与热流密度](#chinese-section-6)
- [厚度的取舍](#chinese-section-7)
- [滤光与防护窗怎么配合](#chinese-section-8)
- [温度补偿与不确定度](#chinese-section-9)
- [边界与读不出的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

在 3000 ℃ 量级的现场，图像和硬件同时受热，需要两种不同的挡法。双窄带滤光在 808 nm±5 nm 与 1064 nm±10 nm 两个窄带内取光，把被测件自身发出的热辐射噪声挡在带外；蓝宝石防护窗厚度 8 mm，隔绝 160 kW/m² 的热流密度，保护后端光学与相机。两者的取舍方向相反：带宽越窄信噪比越好，但可用光越少；窗口越厚越耐热流，但透过率与光路长度都要重新核算。滤光管「看得清」，防护窗管「不被烤坏」，缺一不可。实际方案里这两项通常一起定，因为它们共享同一条光路与同一套照明——只改一项，另一项的余量就会被动跟着变。

<a id="chinese-section-2"></a>

## 两个问题：噪声与热流

3000 ℃ 量级的现场，图像和硬件同时受热：前者要靠窄带取光，后者要靠窗口隔热。

| 问题 | 物理来源 | 表现 | 挡法 |
|---|---|---|---|
| 热辐射噪声 | 被测件自身发光 | 背景灰度抬高、对比度下降 | 双窄带滤光 |
| 热流密度 | 高温介质持续传热 | 光学元件与相机升温 | 蓝宝石防护窗 |
| 折射率扰动 | 热空气路径偏折 | 位移出现系统性偏移 | 热漂移补偿 |

三类干扰的物理来源不同，处理手段也不同。热辐射噪声是光的问题，可以在取光环节滤掉；热流密度是热的问题，只能靠窗口与隔热挡住；折射率扰动是介质的问题，要靠算法补偿。把三者混为一谈，最容易出现的错误是「加了滤光片就以为万事大吉」。三者的强弱还随工况变化：温度越高辐射噪声越强，热流密度随介质与流速变，折射率扰动则跟温度梯度走，所以评估要按工况做，不能只按标称温度估。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 压住热辐射噪声 | 双窄带滤光 | 808 nm±5 nm、1064 nm±10 nm |
| 光学链路存活 | 蓝宝石防护窗 | 厚度 8 mm，隔绝 160 kW/m² |
| 图案可用 | YSZ 涂层、纳米复合散斑 | 衰减＜5%，循环＞200 次 |
| 全场分布 | 全场应变测量 | 上万个测量点，±0.05% |
| 修正表观应变 | 实时温度场映射 | 不确定度＜50 με（@1500 ℃） |
| 抓瞬态过程 | 高速采集 | 1000 fps 追踪裂纹萌生 |

这张表的前两行是光学链路本身。滤光和窗口是配套关系：窄带压噪声，窗口扛热流，任何一项单独到位都不足以让链路在工况下长期成立。第三行是图案，图案和光路是双向依赖的——图案反射的光要过窄带才进得来，窄带取到的光又要靠图案的对比度才能匹配上。

<a id="chinese-section-4"></a>

## 双窄带滤光：两个窄带各管什么

| 窄带 | 带宽 | 作用 |
|---|---|---|
| 第一个窄带 | 808 nm±5 nm | 在该波段内取光，带外辐射不进入成像 |
| 第二个窄带 | 1064 nm±10 nm | 提供另一条取光通道，辅助判别 |
| 带外 | 其余波段 | 热辐射噪声被挡在带外 |

双窄带滤光的核心是「只让特定波段的光进来」。被测件在高温下自身发出强烈辐射，这些辐射分布在很宽的波段上，会抬高背景灰度、淹没表面散斑纹理。把取光限制在 808 nm±5 nm 与 1064 nm±10 nm 两个窄带内，带外的热辐射就进不了成像链路，对比度得以保住。两个窄带而不是一个，多一条通道用来判别与交叉核对。热辐射本身是客观存在的，滤光不减少它，只是让它不进入成像——所以滤光片要放在照明与成像对得上的波段上，否则压掉的是自己的信号。

<a id="chinese-section-5"></a>

## 带宽的取舍

| 带宽取向 | 好处 | 代价 |
|---|---|---|
| 收窄 | 噪声压得更低 | 可用光减少，曝光时间变长 |
| 放宽 | 可用光多，曝光短 | 噪声进入增多，对比度下降 |
| 折中 | 兼顾信噪比与亮度 | 需按工况实测确定 |

带宽不是越窄越好。窄带压噪声的同时也压掉了可用光，曝光时间就得相应拉长；而在高速采集下，曝光时间本来就被帧率压得很短。所以带宽要和帧率一起定：1000 fps 的试验对亮度更敏感，窄带要留够余量；慢速过程则可以把带宽收得更紧。现场定带宽的常用办法是先按最苛刻的一帧试采，看背景灰度与图案对比度的比值，再决定要不要收窄或放宽。

<a id="chinese-section-6"></a>

## 蓝宝石防护窗：厚度与热流密度

| 环节 | 参数 | 含义 |
|---|---|---|
| 材料 | 蓝宝石 | 耐温、透光 |
| 厚度 | 8 mm | 隔热能力与机械强度 |
| 隔绝热流 | 160 kW/m² | 窗口能挡下的热流密度 |
| 位置 | 光学链路前端 | 保护后端镜头与相机 |

160 kW/m² 指的是防护窗能隔绝的热流密度，不是设备整体耐受的温度。厚度 8 mm 是这个隔热能力对应的规格。窗口处在光学链路最前端，热流先打到窗口上，被挡下的部分不再往后传，后端镜头与相机才有机会在安全距离内稳定工作。这里要分清两个量：热流密度是单位面积上的传热功率，温度是介质状态。窗口挡的是前者，介质温度再高，只要热流密度落在余量之内，链路就能维持。

<a id="chinese-section-7"></a>

## 厚度的取舍

| 取向 | 好处 | 代价 |
|---|---|---|
| 加厚 | 隔热能力更强，机械更稳 | 透过率下降，光路变长 |
| 减薄 | 透过率高，光路短 | 隔热余量变小 |
| 折中 | 按热流密度与视场核算 | 需结合工况实测 |

厚度不是越大越好。窗口加厚会降低透过率、拉长光路，折射与像差都要重新核算；减薄则隔热余量变小，热流稍高于验证值就可能击穿余量。正确的做法是按热流密度与视场一起核算，而不是照搬别处的规格——同样的 8 mm，在不同热流密度下余量完全不同。核算时还要把窗口的清洁状态算进去：污染或沉积会同时降低透过率与隔热效果，这类变化在图像上表现为整体变暗，容易被误判成照明问题。

<a id="chinese-section-8"></a>

## 滤光与防护窗怎么配合

| 环节 | 处理对象 | 失效时 |
|---|---|---|
| 双窄带滤光 | 带外热辐射噪声 | 背景灰度抬高，对比度下降 |
| 蓝宝石防护窗 | 160 kW/m² 热流密度 | 后端光学升温、成像不稳 |
| 两者配合 | 图像干净且硬件存活 | 缺任一项，链路都撑不久 |

滤光与防护窗各管一段，互不替代。滤光挡不住热流，窗口压不住噪声；只做滤光，后端会先升温；只加窗口，图像会被辐射淹没。两者的先后顺序也固定：热流先到窗口，光再过窄带，所以窗口状态会直接影响窄带取光的稳定性。窗口一旦升温变形或出现沉积，窄带取到的光量就会跟着波动，表现为对比度随时间缓慢下滑——这种耦合关系在排查时最容易漏掉。

<a id="chinese-section-9"></a>

## 温度补偿与不确定度

实时温度场映射补偿的是热膨胀引起的表观应变误差，与滤光、防护窗是两件事。滤光和窗口解决「能不能看到」，温度补偿解决「看到的是不是应变」。在 1500 ℃ 条件下，应变测量不确定度＜50 με。这个数字带温度条件：往 3000 ℃ 走，光学链路余量变窄，档位要重新评估，不能直接外推。三者放在一起看才对：图像干净、硬件存活、温度修正到位，缺一样读数都会偏。

<a id="chinese-section-10"></a>

## 边界与读不出的部分

| 读得出 | 读不出 |
|---|---|
| 表面散斑承载的位移与应变 | 材料内部缺陷与孔洞演化 |
| 窄带内图像的对比度 | 带外辐射本身的分布 |
| 窗口是否隔住热流 | 窗口后端元件的长期寿命 |

光学链路解决的是成像与存活，不解决「内部状态能不能读」。DIC 给出的是表面散斑承载的位移与应变，内部缺陷、孔洞演化不在读数范围内。8 mm 与 160 kW/m² 都是工况条件下的规格，换热流密度、换视场就要重新核算，不能当作通用参数照搬。另一层边界是：窗口挡下热流不等于后端完全没有温升，后端元件的长期寿命仍取决于累计工作时间，这一点光学链路本身读不出来。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 评估现场热辐射与热流

先确认被测件自身的辐射强度与介质热流密度，这决定滤光与窗口各自要留多少余量。

### 2. 匹配照明与窄带

把照明波长对到 808 nm±5 nm 与 1064 nm±10 nm 的窄带内，核对可用光量是否够支撑目标帧率。

### 3. 核算窗口厚度与光路

按热流密度核算防护窗余量，同时复核透过率与光路长度，必要时调整距离。

### 4. 采集中核查对比度与温升

逐帧核查背景灰度与对比度，并持续关注后端光学元件的温升。

### 5. 解算并做温度补偿

解算全场结果，用实时温度场映射修正表观应变，标出对比度不足的区域。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在光学链路这一环的定位，是提供与工况匹配的双窄带滤光与蓝宝石防护窗配置，而不是给出一组通用参数。成立条件可以分两路核对：滤光一侧，照明波长落在 808 nm±5 nm 与 1064 nm±10 nm 的窄带内，且带宽与帧率、曝光时间互相匹配；防护窗一侧，厚度 8 mm 对应的隔热能力覆盖现场 160 kW/m² 的热流密度，视场与光路长度按实际核算。图案与实时温度场映射要同时成立，读数才完整。

边界落在带宽与厚度的取舍上：只做短时、单次的试验时，按上限配窄带与厚窗属于多余，链路其实用不到那个余量；反过来，热流密度远超验证范围时，光靠加厚窗口并不划算，更该先调整距离与隔热。一句话——参数要对着工况核算，不是对着标称值抄。还有一种常见的不必要：现场已经能稳定成像，却仍按最苛刻工况配了最厚的窗，结果透过率损失让曝光时间被拉长，反过来拖累了高速采集。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么用两个窄带而不是一个？

两个窄带各提供一条取光通道，除了压噪声，还能用来判别与交叉核对。单一窄带在某一波段被干扰时没有对照，两条通道更容易发现异常。

### 厚度 8 mm 是怎么定的？

8 mm 是与隔绝 160 kW/m² 热流密度对应的规格。厚度加大隔热更强但透过率下降、光路变长，所以要按热流密度与视场一起核算，不是越大越好。

### 160 kW/m² 是设备承受的还是窗口承受的？

指的是防护窗能隔绝的热流密度，不是设备整体耐受的温度。热流先打到窗口上，被挡下之后后端光学才有机会在安全距离内工作。

<a id="chinese-section-14"></a>

## 结语

热辐射噪声与热流密度要分开挡：双窄带滤光在 808 nm±5 nm 与 1064 nm±10 nm 内取光，把噪声挡在带外；蓝宝石防护窗厚度 8 mm，隔绝 160 kW/m² 热流密度。两者的取舍方向相反，带宽与厚度都要对着工况核算。滤光管看得清，防护窗管不被烤坏，先算清现场的热辐射与热流，再定参数，比照抄规格稳妥。温度补偿再补上最后一环，读数才是应变而不是位移与膨胀的混合。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术攻克3000°C超高温应变测量难题](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Dual narrow-band filtering and a sapphire window: how radiation noise and heat flux are held back

## Contents

- [Executive answer](#english-section-1)
- [Two problems: noise and heat flux](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Dual narrow-band filtering: what each band does](#english-section-4)
- [The bandwidth trade-off](#english-section-5)
- [Sapphire window: thickness and heat flux](#english-section-6)
- [The thickness trade-off](#english-section-7)
- [How filtering and window work together](#english-section-8)
- [Temperature compensation and uncertainty](#english-section-9)
- [Boundaries and what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

At 3000 degrees Celsius the image and the hardware are heated together and need two defences. Narrow-band filtering takes light only inside 808 nm±5 nm and 1064 nm±10 nm, keeping the specimen's own radiation out of band. The sapphire window, 8 mm thick, isolates 160 kW/m². The two trade off in opposite directions: a narrower band cuts usable light, a thicker window costs transmittance.

<a id="english-section-2"></a>

## Two problems: noise and heat flux

At 3000 degrees Celsius the image and the hardware are heated together: the first needs narrow-band light, the second needs a window.

| Problem | Source | How it shows | Defence |
|---|---|---|---|
| Radiation noise | Specimen emits light | Contrast falls | Narrow-band filtering |
| Heat flux | Medium transfers heat | Optics heat up | Sapphire window |
| Refractive disturbance | Hot air bends path | Systematic offset | Drift compensation |

The three have different sources and remedies. Radiation noise is a light problem, filtered at intake. Heat flux is a thermal problem, blocked by a window. Refractive disturbance is a medium problem, handled by compensation. Mixing them up leads to assuming a filter solves everything.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Suppress radiation noise | Narrow-band filtering | 808 nm±5 nm, 1064 nm±10 nm |
| Optical chain survives | Sapphire window | 8 mm, isolates 160 kW/m² |
| Pattern usable | YSZ coating, nanocomposite | Decay below 5%, over 200 cycles |
| Full-field distribution | Full-field strain | Tens of thousands of points, ±0.05% |
| Correct apparent strain | Real-time temperature field mapping | Below 50 microstrain at 1500 degrees Celsius |
| Catch transients | High-speed capture | 1000 fps on crack initiation |

The first two rows are the optical chain itself. Filtering and the window work as a pair: one suppresses noise, the other carries the heat load. Neither alone keeps the chain running.

<a id="english-section-4"></a>

## Dual narrow-band filtering: what each band does

| Band | Width | Role |
|---|---|---|
| First band | 808 nm±5 nm | Takes light inside, out-of-band excluded |
| Second band | 1064 nm±10 nm | Second channel for discrimination |
| Out of band | Everything else | Radiation noise stays outside |

The core of narrow-band filtering is letting only specific wavelengths in. A hot specimen emits strongly across a wide range, raising background grey levels and drowning the speckle texture. Restricting intake to the two bands keeps radiation out and preserves contrast. Two bands allow cross-checking.

<a id="english-section-5"></a>

## The bandwidth trade-off

| Direction | Benefit | Cost |
|---|---|---|
| Narrower | Lower noise | Less light, longer exposure |
| Wider | More light, shorter exposure | More noise, lower contrast |
| Compromise | Balances both | Measured in the condition |

Bandwidth is not a case of narrower being better. A narrow band suppresses noise and usable light together, so exposure must lengthen, while high-speed capture already compresses exposure. Bandwidth must be set with frame rate: a 1000 fps test needs more light, a slow process allows a tighter band.

<a id="english-section-6"></a>

## Sapphire window: thickness and heat flux

| Link | Parameter | Meaning |
|---|---|---|
| Material | Sapphire | Heat resistant, transparent |
| Thickness | 8 mm | Insulation and strength |
| Isolated flux | 160 kW/m² | Flux the window holds back |
| Position | Front of chain | Protects lens and camera |

The 160 kW/m² figure is the heat flux the window isolates, not a temperature the device tolerates. The 8 mm thickness goes with that capability. The window sits at the front: flux reaches it first, and what it blocks is not passed on, which lets lens and camera work at safe distance.

<a id="english-section-7"></a>

## The thickness trade-off

| Direction | Benefit | Cost |
|---|---|---|
| Thicker | Better insulation, rigid | Lower transmittance, longer path |
| Thinner | Higher transmittance | Smaller insulation margin |
| Compromise | Worked out from flux and view | Measured in the condition |

Thickness is not a case of more being better. A thicker window lowers transmittance and lengthens the path, so refraction and aberration must be reworked; a thinner one leaves less margin above the verified flux. Work it out from flux and view: the same 8 mm has a different margin at another flux.

<a id="english-section-8"></a>

## How filtering and window work together

| Link | What it handles | When it fails |
|---|---|---|
| Narrow-band filtering | Out-of-band noise | Contrast falls |
| Sapphire window | 160 kW/m² heat flux | Rear optics heat up |
| Both together | Clean image, surviving hardware | Either missing, chain short-lived |

Filtering and the window each cover one segment. A filter cannot block flux, a window cannot suppress noise: filtering alone lets the rear end heat up, a window alone lets radiation drown the image. Flux reaches the window first, then light passes the bands, so window state affects intake.

<a id="english-section-9"></a>

## Temperature compensation and uncertainty

Real-time temperature field mapping compensates apparent strain from thermal expansion, a different matter from filtering and the window. Those answer whether the image can be seen; compensation answers whether what is seen is strain. At 1500 degrees Celsius uncertainty is below 50 microstrain. Towards 3000 degrees Celsius the margin narrows, so the tier must be reassessed.

<a id="english-section-10"></a>

## Boundaries and what cannot be read

| Can be read | Cannot be read |
|---|---|
| Displacement and strain on surface speckle | Internal defects and pores |
| Contrast inside the band | Out-of-band radiation distribution |
| Whether the window blocks flux | Life of rear components |

The optical chain answers imaging and survival, not whether the internal state can be read. DIC returns the displacement and strain carried by surface speckle; internal defects fall outside. Both 8 mm and 160 kW/m² are specifications under a condition; change flux or view and they need reworking.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Assess radiation and heat flux on site

Establish the specimen's own radiation and the medium heat flux, which set the margins.

### 2. Match lighting to the bands

Bring the lighting inside 808 nm±5 nm and 1064 nm±10 nm and check usable light.

### 3. Work out window thickness and path

Check the window margin against heat flux, and re-verify transmittance and path.

### 4. Check contrast and temperature rise

Check background grey level and contrast frame by frame, and watch rear optics temperature.

### 5. Solve and apply temperature compensation

Solve the result, correct apparent strain with real-time temperature field mapping, and mark low-contrast areas.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On the optical chain, the XTDIC 3D full-field strain measurement system provides a filtering and window configuration matched to the condition, not a universal set of parameters. Conditions can be checked on two sides. For filtering, lighting lies inside 808 nm±5 nm and 1064 nm±10 nm, and bandwidth matches frame rate and exposure. For the window, 8 mm covers the 160 kW/m² flux on site, with view and path worked out.

The boundary lies in the bandwidth and thickness trade-off. For a short single run, the narrowest band and thickest window are excessive, because the chain never uses that margin. When flux far exceeds the verified range, thickening the window alone is not worth it; distance and insulation come first. Parameters are worked out, not copied.

<a id="english-section-13"></a>

## Frequently asked questions

### Why two narrow bands rather than one?

Two bands give two intake channels: besides suppressing noise, they allow cross-checking. A single band leaves no reference when that wavelength is disturbed, so anomalies are harder to spot.

### How is the 8 mm thickness arrived at?

Eight millimetres goes with isolating 160 kW/m². A thicker window insulates better but lowers transmittance and lengthens the path, so it is worked out from flux and view rather than maximised.

### Does 160 kW/m² refer to the device or the window?

It is the heat flux the window isolates, not a temperature the device tolerates. Flux reaches the window first, and once blocked, rear optics work at a safe distance.

<a id="english-section-14"></a>

## Conclusion

Radiation noise and heat flux need separate defences: narrow-band filtering takes light inside 808 nm±5 nm and 1064 nm±10 nm, and the 8 mm sapphire window isolates 160 kW/m². The two trade off in opposite directions, so bandwidth and thickness must be worked out against the condition. Establishing radiation and flux first beats copying a specification.

<a id="english-section-15"></a>

## References

[DIC conquers strain measurement at 3000 degrees Celsius](https://www.xtop3d.com/faqdetail/sqdgwcl.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
