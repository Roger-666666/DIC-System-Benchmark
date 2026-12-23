# 水体吃光又反光：隔玻璃补光、镜面反射与曝光时间怎么定

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 隔玻璃拍水里的试样，光要过三关：水吸收、水散射、玻璃界面反射。这篇讲补光与曝光这笔账：外部高能量频闪怎么打进去、入射角怎么避开镜面反光、反光为什么能盖住散斑、短曝光与采样频率怎么一起定。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [水体吃光、玻璃反光：亮度账怎么记](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [吸收散射与光损耗](#chinese-section-4)
- [外部高能量频闪怎么补](#chinese-section-5)
- [入射角与镜面反光](#chinese-section-6)
- [反光掩盖散斑之后](#chinese-section-7)
- [运动拖影与极短曝光](#chinese-section-8)
- [采样频率与曝光怎么匹配](#chinese-section-9)
- [补光调试的边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

隔玻璃拍水里的试样，光要过三关：水吸收、水散射、玻璃界面反射。亮度不够，散斑对比度上不去；一味加亮，玻璃上的镜面反光又可能盖住散斑，相关计算直接失效。补光要靠外部大功率频闪隔着玻璃打进去，入射角要避开镜面反射方向；曝光时间要按被测物体的移动速度定得足够短，把运动拖影压掉，再配上合理的采样频率。亮度、角度、曝光三件事要一起调，单独拧哪一项都容易顾此失彼。很多现场问题不是设备不够亮，而是光打错了地方。

<a id="chinese-section-2"></a>

## 水体吃光、玻璃反光：亮度账怎么记

| 光损耗环节 | 怎么发生 | 图像上的表现 |
|---|---|---|
| 水体吸收 | 光在液体中传播被吸收 | 整体偏暗 |
| 水体散射 | 悬浮颗粒把光散开 | 画面发灰、对比度低 |
| 玻璃界面 | 入射光被表面反射 | 局部亮斑 |
| 观察窗口污渍 | 水渍油膜散射 | 局部发雾 |

水体对光有吸收与散射，玻璃表面又有一层反射，光从外部光源出发，到达试样再返回相机，来回都要挨这两刀。水越深、越浑，损失越大；光源能量不够，图像就灰，散斑的明暗边界糊在一起。另一头，玻璃界面的反射光若直接进了镜头，画面里会出现亮斑，把试样上的散斑特征盖住。亮度账要两头记：既要补回损耗，也要挡住反射。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置动作 | 解决什么 |
|---|---|---|
| 补足光损耗 | 外部大功率频闪隔玻璃补光 | 提高散斑对比度 |
| 规避镜面反光 | 优化入射角度 | 防止反光掩盖散斑 |
| 冻结运动 | 极短曝光时间 | 消除运动拖影 |
| 跟上位移变化 | 匹配合理采样频率 | 不漏快速过程 |

配置上先解决光源位置和角度，再定曝光与采样。频闪设备放在腔体外部，隔着玻璃把光打进去，能量要按水体与玻璃的光损耗来配；角度稍偏一点，把镜面反射方向让开镜头。曝光时间跟着物体速度走，采样频率跟着位移量走。顺序反了，先定曝光再找角度，常常是亮度够了，反光也来了。顺序对了，亮度与反光才不至于互相打架。

<a id="chinese-section-4"></a>

## 吸收散射与光损耗

| 损耗类型 | 与什么有关 | 应对 |
|---|---|---|
| 吸收 | 液体层厚度、洁净度 | 缩短光程、换清液 |
| 散射 | 悬浮颗粒、气泡 | 静置、过滤 |
| 玻璃透过损失 | 玻璃厚度、表面状态 | 保持窗口洁净 |
| 反射损失 | 入射角、表面粗糙度 | 调角度、加遮挡 |

吸收与散射是水体自带的损耗，液体越厚、越浑，回到镜头的光越少。实际试验里能做的，是在满足工况的前提下把光程控制住，让液体尽量清澈，试验前静置把气泡排掉，窗口擦干净。这些动作花不了多少成本，却直接影响散斑对比度。玻璃本身的透过损失相对固定，选厚度合适的窗口并保持洁净即可。

<a id="chinese-section-5"></a>

## 外部高能量频闪怎么补

| 补光要素 | 做法 | 注意 |
|---|---|---|
| 光源位置 | 腔体外部、隔着玻璃 | 与镜头分侧布置 |
| 光源能量 | 高能量频闪补偿损耗 | 按水层与玻璃配 |
| 触发同步 | 与相机曝光同步 | 每帧都有光 |
| 光线均匀性 | 覆盖整个测量区 | 避免局部过曝 |

水下高压密闭腔体里没法在内部布光，补光只能从外面打进去。外部大功率频闪设备隔着玻璃补光，用脉冲把足够能量在极短时间内送进测量区，既补偿水体与玻璃的光损耗，又配合短曝光冻结运动。光源与相机通常分侧布置，让照明方向与观察方向错开，减少直接反射进镜头的机会。频闪还要和相机曝光同步，否则会出现有的帧亮、有的帧暗。

<a id="chinese-section-6"></a>

## 入射角与镜面反光

| 反光来源 | 形成条件 | 处理手段 |
|---|---|---|
| 玻璃表面反射 | 入射角接近镜面反射方向 | 调整光源与相机夹角 |
| 水体表面反射 | 液面波动、光线斜射 | 遮挡液面、压低角度 |
| 试样表面反光 | 试样光滑或带液膜 | 漫射处理、换角度 |
| 窗口背面水膜 | 凝水、水渍 | 清洁、防雾 |

玻璃是平面，反射是有方向的：入射角等于反射角，光往哪打，反射就往哪走。只要光源、玻璃、镜头三者的几何关系摆得巧，让镜面反射方向偏离镜头视场，反光就进不来。实际操作中，把光源与镜头分到玻璃法线的两侧，或者把入射角压低，都比硬加遮光板省事。液面波动和试样表面液膜也会反光，前者靠遮挡与静置，后者靠改变观察角度。

<a id="chinese-section-7"></a>

## 反光掩盖散斑之后

| 现象 | 后果 | 处理 |
|---|---|---|
| 亮斑落在测量区 | 散斑特征被盖住 | 调角度重打光 |
| 局部过曝 | 灰度饱和、对比度丢失 | 降能量或散开光 |
| 反光随液面晃动 | 亮斑位置漂移 | 静置液面、遮挡 |
| 玻璃水渍发雾 | 整体对比度下降 | 清洁窗口 |

反光麻烦的地方不是亮，而是它会把散斑特征盖住。散斑相关靠的是特征点在变形前后能被认出来，亮斑一盖，这一块区域就失去了可用信息，相关计算在这片区域失效，严重时整幅图都算不出来。局部过曝同样棘手，灰度顶到上限，明暗差异被压平。所以看到画面里有亮斑，先别急着加亮，回头调角度、降能量、把光打散，让照明均匀落在测量区。

<a id="chinese-section-8"></a>

## 运动拖影与极短曝光

物体运动速度越高，对频闪曝光时间的要求越严苛。曝光过长，散斑在图像上被拉成一条条短线，这就是运动拖影，散斑模糊之后相关计算对不上。做法是按物体移动速度设置足够短的频闪曝光，把运动在曝光窗口内冻结住。短曝光意味着每帧进光时间少，需要频闪在这一瞬间给出足够能量，这也是为什么补光要走高能量脉冲路线。曝光、频闪能量、物体速度三者要放在一起算。拖影一旦出现，后期很难靠算法补回来，宁可把曝光压短、把频闪能量提上去。

<a id="chinese-section-9"></a>

## 采样频率与曝光怎么匹配

| 参数 | 依据 | 不匹配的后果 |
|---|---|---|
| 曝光时间 | 物体移动速度 | 拖影、散斑模糊 |
| 频闪脉宽 | 曝光窗口 | 亮度不足或拖影 |
| 采样频率 | 位移量大小 | 漏掉快速变化 |
| 同步方式 | 频闪与相机触发 | 帧间亮度不均 |

采样频率按位移量确定，物体移动越快，对频闪同步与采集帧率的要求越高。曝光时间管的是单帧清不清楚，采样频率管的是过程有没有被漏掉，两者不是一回事。曝光够短但采样太稀，快速变化的峰值会被跳过；采样够密但曝光太长，每帧都是糊的。比较稳的做法是先按速度定曝光与频闪能量，再按位移过程定采样，最后用试拍检查拖影与亮度。

<a id="chinese-section-10"></a>

## 补光调试的边界

补光不是越亮越好。能量加到一定程度，玻璃反光和局部过曝会先跳出来，散斑对比度反而下降；光源离窗口太近，热量与反射也难控制。可调的余地也有边界：水体浑浊到一定程度，散射把光散没了，再高的频闪能量也换不回清晰图像；窗口有水渍、气泡，先清洁再谈参数。补光调试的顺序是先清窗口与液体，再定角度，最后调能量与曝光，顺序对了能少走很多弯路。不少试验拍了一下午都不理想，回头一查，是窗口上的一层水膜在作怪。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 检查窗口与液体

清洁观察玻璃两面，确认无划痕、水渍与气泡，记录液体洁净度与光程情况。

### 2. 布置外部频闪

在腔体外部架设大功率频闪设备，与镜头分侧布置，确认照明覆盖整个测量区。

### 3. 调整入射角度

微调光源与相机夹角，让玻璃镜面反射方向偏离视场，试拍检查亮斑是否消失。

### 4. 设定曝光与采样

按物体移动速度设极短曝光与频闪脉宽，按位移量定采样频率，确认触发同步。

### 5. 试拍复核与采集

试拍若干帧检查散斑对比度与拖影，确认无反光遮挡后再正式采集并记录参数。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

补光这一环，XTDIC 三维全场应变测量系统配合外部频闪使用：相机与镜头全部布置在腔体外部，频闪隔着玻璃补光，散斑图像在极短曝光下采集，位移与应变场由这些图像解算出来。系统负责触发同步与采集，光的能量和角度则由现场布置决定。

成立条件有三条：测量区能被外部频闪均匀照亮；入射角避开玻璃镜面反射，画面里没有亮斑盖住散斑；曝光足够短、采样足够密，运动过程被完整记录。还有一条常被忽略：频闪触发与相机曝光要对得上，否则同一段试验里帧间亮度会跳。

边界也清楚：水体过浑、散射把光吃掉，或者窗口污渍不清，再加频闪能量也换不回清晰散斑；试样光滑反光、液面剧烈波动，靠调角度解决不了时，先改工况。如果试样在干燥环境、普通照明就能拍清，或者运动很慢、不需要短曝光，上高能量频闪与严苛同步就是配置过剩，不必要也不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 画面发暗，是不是频闪能量不够？

先别急着加能量。吸收散射与玻璃损耗确实吃光，但光束没覆盖测量区、角度偏了也会发暗。先查覆盖与角度，再谈能量，往往比换更大功率的光源管用。

### 亮斑盖住了散斑，该调光还是调角度？

先调角度。玻璃反光是有方向的，挪光源或挪相机比单纯降亮度省事，也不牺牲散斑对比度。角度调不开，再考虑遮挡与降能量。

### 曝光越短越好吗？

不是。曝光越短，每帧进光越少，频闪能量要跟着加，否则画面发暗。按物体速度定到刚好冻住运动即可，再用试拍确认对比度。

<a id="chinese-section-14"></a>

## 结语

隔玻璃补光是一笔平衡账：把水吃掉、散掉的光补回来，把玻璃反射挡在视场外，把曝光压到能冻住运动。先清窗口，再定角度，最后调能量与曝光，顺序对了就少返工。试样本来干燥、光线充足时，这套频闪配置就不必上。先算光够不够，再算设备贵不贵。

<a id="chinese-section-15"></a>

## 参考资料

[隔玻璃水下 DIC 的补光与曝光](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Water eats light and reflects it: lighting, glare and exposure through glass

## Contents

- [Executive answer](#english-section-1)
- [Two accounts: water loss and glass reflection](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Absorption, scattering and optical loss](#english-section-4)
- [Lighting with an external high-energy strobe](#english-section-5)
- [Incidence angle and specular glare](#english-section-6)
- [When glare covers the speckle](#english-section-7)
- [Motion smear and very short exposure](#english-section-8)
- [Matching sampling rate to exposure](#english-section-9)
- [Limits of lighting tuning](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Shooting through glass into water, light passes three gates: absorption, scattering and glass reflection. Too little light lowers speckle contrast; too much raises glare that can bury speckle and break correlation. Lighting comes from an external high-energy strobe aimed off the specular direction. Exposure must be short enough for specimen speed to remove smear, with sampling matched to displacement. Brightness, angle and exposure are tuned together.

<a id="english-section-2"></a>

## Two accounts: water loss and glass reflection

| Loss point | Cause | Image result |
|---|---|---|
| Water absorption | Light absorbed | Darker image |
| Water scattering | Particles spread light | Low contrast |
| Glass interface | Surface reflection | Bright spots |
| Window stains | Film scatters light | Hazy patches |

Water absorbs and scatters light and glass reflects some, so light is cut going in and coming back. Murkier water loses more; weak sources give grey images where speckle edges blur. Reflected light can enter the lens as bright spots that hide speckle. Keep two accounts: recover the loss, block the reflection.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Step | What it solves |
|---|---|---|
| Recover light | External high-energy strobe | Higher contrast |
| Avoid glare | Tuned incidence angle | Speckle stays visible |
| Freeze motion | Very short exposure | No smear |
| Follow displacement | Matched sampling rate | Fast events captured |

Set light position and angle first, then exposure and sampling. The strobe sits outside and fires through the glass, sized for water and glass losses; a small offset steers specular reflection from the lens. Exposure follows speed, sampling follows displacement.

<a id="english-section-4"></a>

## Absorption, scattering and optical loss

| Loss type | Depends on | Response |
|---|---|---|
| Absorption | Liquid depth, clarity | Shorter path, clean liquid |
| Scattering | Particles, bubbles | Settle, filter |
| Glass transmission | Thickness, surface state | Keep window clean |
| Reflection loss | Incidence angle | Tune angle, shield |

Absorption and scattering belong to the water: thicker or murkier liquid returns less light. Keep the path short within the condition, keep the liquid clear, settle bubbles and wipe the window. These steps cost little and act directly on speckle contrast. Glass loss is fairly fixed; choose suitable thickness.

<a id="english-section-5"></a>

## Lighting with an external high-energy strobe

| Element | Practice | Note |
|---|---|---|
| Source position | Outside chamber, through glass | Opposite the lens |
| Source energy | High-energy strobe | Sized to water and glass |
| Trigger sync | Locked to exposure | Every frame lit |
| Uniformity | Cover measuring area | Avoid local overexposure |

A high-pressure tank leaves no room for lamps inside, so light enters from outside. An external high-energy strobe pulses through the glass, offsetting water and glass loss while working with short exposure. Source and camera sit on opposite sides, so less light reflects into the lens. Sync with exposure keeps frame brightness even.

<a id="english-section-6"></a>

## Incidence angle and specular glare

| Glare source | Condition | Treatment |
|---|---|---|
| Glass surface | Near specular angle | Change source-camera angle |
| Water surface | Ripples, oblique light | Shield, lower angle |
| Specimen surface | Smooth or wet | Diffuse finish, new angle |
| Rear window film | Condensation, marks | Clean, prevent fog |

Glass is flat, so reflection is directional: incidence angle equals reflection angle. Arrange source, glass and lens so the specular direction misses the field. Putting source and lens opposite the glass normal, or lowering incidence angle, beats adding shields. Ripples and wet films reflect too; settle water and shift viewing angle.

<a id="english-section-7"></a>

## When glare covers the speckle

| Symptom | Consequence | Handling |
|---|---|---|
| Bright spot | Features covered | Re-aim light |
| Local overexposure | Grey saturated | Lower power, spread beam |
| Drifting glare | Spot moves per frame | Settle, shield surface |
| Hazy window | Contrast drops | Clean window |

Glare hurts not by brightness but by covering speckle. Correlation needs features recognisable before and after deformation; a bright spot removes information there, so correlation fails locally, or across the frame in bad cases. Overexposure flattens grey levels too. Do not add power first; adjust angle, lower energy, spread the beam.

<a id="english-section-8"></a>

## Motion smear and very short exposure

The faster the specimen moves, the tighter the exposure limit. Long exposure stretches speckle into a streak, which is motion smear, and blurred speckle no longer correlates. Set strobe exposure short enough for specimen speed to freeze motion inside the window. Short exposure admits little light per frame, so the strobe must deliver enough energy in that instant. Exposure, pulse energy and speed are calculated together.

<a id="english-section-9"></a>

## Matching sampling rate to exposure

| Parameter | Set by | Mismatch result |
|---|---|---|
| Exposure time | Specimen speed | Smear, blurred speckle |
| Strobe pulse | Exposure window | Dim frames or smear |
| Sampling rate | Displacement size | Fast events missed |
| Sync | Strobe and trigger | Uneven brightness |

Sampling follows displacement: faster motion demands tighter strobe sync and higher frame rate. Exposure governs whether one frame is sharp; sampling governs whether the process is captured. Short exposure with sparse sampling skips fast peaks, while dense sampling with long exposure blurs frames. Set exposure and strobe energy by speed, sampling by displacement, then test shots.

<a id="english-section-10"></a>

## Limits of lighting tuning

More light is not better. Beyond a point, glass glare and local overexposure appear first and speckle contrast drops; a source too close to the window brings heat and stray reflections. There are limits too: once water is turbid enough that scattering swallows the light, higher strobe energy cannot recover a clear image.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Check window and liquid

Clean both window faces, confirm no scratches, marks or bubbles, record liquid clarity and path length.

### 2. Place the external strobe

Mount the high-energy strobe outside the chamber, opposite the lens, confirm coverage of the measuring area.

### 3. Tune the incidence angle

Adjust the source-camera angle so specular reflection misses the field, test-shot for bright spots.

### 4. Set exposure and sampling

Set short exposure and pulse width by specimen speed, sampling by displacement, confirm trigger sync.

### 5. Test shots and acquisition

Take test frames, check speckle contrast and smear, then acquire formally and log all settings.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

On the lighting side, XTDIC full-field strain measurement works with an external strobe: cameras and lenses stay outside, the strobe lights through glass, speckle images are taken at very short exposure, and displacement and strain are solved from them. The system handles trigger sync and acquisition.

Three conditions hold. The area is lit evenly by the strobe; the incidence angle keeps glass glare out of the speckle; exposure is short and sampling dense enough to record the motion.

The boundary is clear. If water is too turbid or window stains remain, extra strobe energy cannot recover clear speckle; if a smooth specimen keeps reflecting, change the condition rather than the angle. For a dry specimen under ordinary light, high-energy strobe and tight sync are over-configuration, unnecessary and poor value.

<a id="english-section-13"></a>

## Frequently asked questions

### Why is the image dark: is strobe energy too low?

Usually absorption and scattering in the water plus glass loss, or the beam missing the area. Check angle and coverage before raising energy.

### A bright spot covers the speckle: change light or angle?

Angle first. Glare is directional reflection off flat glass, so moving source or camera removes it more cheaply than dimming the light.

### Is shorter exposure always better?

Not by itself. Shorter exposure needs more pulse energy and can darken frames; match it to specimen speed, then confirm contrast in test shots.

<a id="english-section-14"></a>

## Conclusion

Lighting through glass is a balance: recover what water absorbs and scatters, keep glass reflection out of the field, shorten exposure until motion stops smearing. Tune window cleanliness first, angle second, energy and exposure last. When the specimen is dry and well lit, none of this strobe work is needed.

<a id="english-section-15"></a>

## References

[Lighting and exposure for DIC behind glass in water](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
