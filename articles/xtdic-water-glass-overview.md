# 水下与隔玻璃环境做 DIC：多层介质折射下的精度怎么保住

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 水下高压舱里做 DIC，相机不能下水，只能隔玻璃拍；光要穿过空气、玻璃、水三层介质，还有反光和流动扰动。这篇把四类难点、三类工况、精度账与配置要点一次讲清。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [水下测量的四类难点](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [三类典型工况](#chinese-section-4)
- [折射、补光与曝光的精度账](#chinese-section-5)
- [系统配置要点](#chinese-section-6)
- [测量成立的前提](#chinese-section-7)
- [硬件实施思路](#chinese-section-8)
- [边界：读不到与做不稳的部分](#chinese-section-9)
- [高压工况的额外变量](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

水下 DIC 的难处不在相关算法，而在成像链。光线依次穿过空气、玻璃、水体，折射率差异带来图像畸变，水对光的吸收与散射吃掉亮度，水流和试样运动又让局部折射率不断变化，相机还只能放在腔体外部隔窗拍摄。常规方案直接搬进去，常见结果是散斑识别漂移、位移算不准、运动目标跟丢。可行的做法围绕三条：测头全部外置、标定在真实介质里完成、补光与曝光按运动速度配。这三条做实，水下高压、腐蚀溶液、液体内部构件都能拿到可用的全场位移与应变；干燥环境里的普通试样硬上这套配置，就是多余。

<a id="chinese-section-2"></a>

## 水下测量的四类难点

| 难点 | 怎么发生 | 直接后果 |
|---|---|---|
| 光学折射 | 空气—玻璃—水折射率不同 | 图像畸变、成像比例改变 |
| 光照衰减 | 水体吸收散射、玻璃损耗 | 亮度不足、反光与光斑 |
| 介质扰动 | 水体流动、试样拖动 | 局部折射率变化、图像抖动模糊 |
| 硬件约束 | 高压水环境不能下相机 | 测头只能舱外隔窗布置 |

四类里最容易被低估的是第一类：隔窗成像不是把相机对准玻璃就行，光线多穿两层介质，成像比例已经变了，标定若不跟着改，位移与应变会整体偏。第二类和第三类常在图像上同时出现，一边是亮度不够、一边是水面或玻璃上的反光，散斑特征被盖住，相关计算就容易失配。第四类看似是工程问题，其实决定了整套光路的布置方式。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 隔窗成像 | 相机与镜头布置在腔体外部 | 与水、腐蚀介质完全隔离 |
| 折射修正 | 标定板放入水体内部 | 折射畸变纳入标定模型 |
| 暗环境补光 | 外部大功率频闪隔玻璃补光 | 补足水体与玻璃的光损耗 |
| 抑制镜面反光 | 优化补光入射角度 | 避免反光掩盖散斑特征 |
| 冻结运动 | 极短曝光与匹配的采样频率 | 消除运动拖影与散斑模糊 |

配置顺序不能颠倒。先定窗口和光路，再谈补光角度，最后用同介质标定把折射误差收进去；如果先按舱外条件标定、再放进水里拍，成像比例对不上，后面算得再快也只是错得整齐。采样频率也要跟着位移量走，物体移动越快，对频闪同步和采集帧率的要求越高。

<a id="chinese-section-4"></a>

## 三类典型工况

| 工况 | 典型场景 | 关键约束 |
|---|---|---|
| 隔玻璃且腔内不能布光 | 水下高压密闭舱、高温熔炉内部、危险有毒腔体 | 光只能从外部打进去 |
| 测头不能接触介质 | 酸碱腐蚀溶液、高污染粉尘、强氧化环境 | 镜头必须完全隔离 |
| 试样浸在液体里 | 浮球表面运动、高分子浸泡膨胀拉伸、海洋模拟 | 防水散斑与液体扰动 |

第一类工况只给一条窄窄的观察窗口，补光、成像都得从外面绕进来，窗口玻璃质量直接写进误差预算。第二类把设备保护放在第一位，腐蚀性介质碰到镜头就是硬损伤，测头必须留在腔外。第三类的难点在试样本身：它泡在液体里，运动还会带动液体，局部折射率跟着变，图像会抖，散斑工艺也要经得住长期浸泡。

<a id="chinese-section-5"></a>

## 折射、补光与曝光的精度账

| 因素 | 作用机理 | 处理方式 |
|---|---|---|
| 玻璃质量 | 平行度与厚度不均引入畸变 | 选平整度高、厚度均匀的窗口 |
| 多层折射 | 空气—玻璃—水改变成像比例 | 在试验一致的介质条件下标定 |
| 压力形变 | 高压下玻璃与腔体微变形 | 评估最大工作压力下的光路变化 |
| 曝光时间 | 曝光过长产生运动拖影 | 按移动速度设足够短的曝光 |
| 散斑涂层 | 浸泡后脱落或溶解 | 防水耐浸泡工艺并做预试验 |

这五项里，玻璃和散斑是材料问题，折射和曝光是方法问题，压力形变则要按工况单独评估。玻璃受压后的微小变形会间接改变光路，高压试验不能只按常压状态校一遍；水下散斑也要先在浸泡环境里做预试验，确认长期浸泡不脱落、不溶解，再进正式试验。

<a id="chinese-section-6"></a>

## 系统配置要点

| 配置项 | 做法 | 目的 |
|---|---|---|
| 玻璃窗口 | 选平整、厚度均匀的玻璃并评估承压形变 | 降低折射畸变 |
| 补光 | 外部大功率频闪隔玻璃补光 | 补偿水体与玻璃的光损耗 |
| 光路角度 | 优化入射角度 | 规避玻璃镜面反射 |
| 曝光与采样 | 极短曝光配合理采样频率 | 消除运动拖影 |
| 标定 | 标定板置于水体内部 | 修正介质带来的系统误差 |
| 散斑 | 防水耐浸泡工艺加浸泡预试验 | 全程特征稳定 |
| 相机位置 | 相机、镜头全部外置 | 与水、腐蚀介质隔离 |

这七项里，最贵也最容易被省掉的是标定板入水。有人图省事在舱外标好再推过去，结果折射改了比例，数据整体偏。其次要留意补光：水体和玻璃都在吃光，外部光源能量不够，画面就灰，散斑对比度上不去；反过来一味加亮，镜面反光又会盖住散斑。角度和能量要一起调。

<a id="chinese-section-7"></a>

## 测量成立的前提

| 前提 | 说明 | 缺了会怎样 |
|---|---|---|
| 光路洁净 | 窗口无划痕污渍、角度避开反射 | 散斑被反光盖住 |
| 同介质标定 | 标定板在水中、窗口与试验一致 | 尺度偏、位移漂 |
| 曝光足够短 | 与物体运动速度匹配 | 拖影、散斑模糊 |
| 散斑稳得住 | 防水、附着力强、预试验通过 | 特征脱落、相关失败 |
| 采样够密 | 按位移量确定采样频率 | 漏掉快速变化 |

五条前提是串联的：光路不干净，后面全白搭；标定介质不对，尺度就是错的；曝光和采样不够，动态过程被抹平；散斑一旦脱落，相关计算直接断档。它们没有哪一条能靠后期处理补回来，所以都要在试验前逐项确认。

<a id="chinese-section-8"></a>

## 硬件实施思路

| 环节 | 实施内容 |
|---|---|
| 腔体与窗口 | 高平整度玻璃，评估最大工作压力下的形变 |
| 照明 | 外部大功率频闪设备隔着玻璃补光 |
| 成像 | 相机与镜头全部布置在腔体外部 |
| 标定 | 标定板放入水体内部完成标定 |
| 试样准备 | 防水耐浸泡散斑，先做浸泡预试验 |

硬件思路就一句话：能在舱外解决的，绝不放进舱内。相机外置避开了高压与腐蚀，补光外置避开了腔内布光限制，标定板则要破例放进水里，因为它代表的就是那条真实光路。试样一侧，散斑工艺与浸泡预试验要提前排进周期，别等试验当天才发现涂层起皮。

<a id="chinese-section-9"></a>

## 边界：读不到与做不稳的部分

DIC 读的是表面位移与应变，液体内部的流场、压力与温度分布读不到，需要别的传感器补。多层介质折射、光照衰减、水体扰动是精度的主要来源，光路一旦有气泡、污渍或角度没调好，数据就可能整体漂移。高压下窗口与腔体会变形，不同压力点的光路并不相同，不能拿一组标定参数通吃。相机不能入水、镜头不能碰腐蚀介质，这是硬边界。

<a id="chinese-section-10"></a>

## 高压工况的额外变量

高压密闭舱比常压水槽多两笔账。第一笔是窗口玻璃：压力上来后玻璃和腔体会发生微小形变，光路折射状态跟着变，标定若只在常压做，高压点就会有系统偏差；第二笔是设备位置：舱体承压时结构可能微动，相机支架与窗口的相对位置也要确认稳固。做法是在最大工作压力下评估玻璃形变，把压力点纳入标定或复核计划，试验中留出稳定时间再采集。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 确认工况与光路

明确是隔玻璃、不可接触还是浸泡工况，确定窗口位置、相机外置方案与补光角度。

### 2. 准备窗口与散斑

检查玻璃平整度与厚度均匀性，制作防水耐浸泡散斑，并完成浸泡预试验。

### 3. 同介质标定

把标定板放入水体内部，按真实试验介质与窗口条件完成标定，记录压力状态。

### 4. 补光与采集

设置外部频闪补光与极短曝光，按移动速度匹配采样频率，试拍确认无反光遮挡。

### 5. 解算与复核

解算位移与应变场，检查跟踪连续性，剔除抖动帧，按工况归档并复核系统偏差。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这类试验里承担隔着透明窗口的非接触全场测量：相机与镜头布置在腔体外部，外部频闪隔着玻璃补光，标定在试验介质中完成，位移与应变场从散斑图像中解算出来，适用于水下高压舱、腐蚀溶液与液体内部构件等设备不能进入的场景。成立条件有三条：光路能穿过窗口并保持洁净，标定与试验的介质条件一致，补光与曝光足以冻住运动并压住反光。

边界也要写清楚：如果试样本来就在干燥环境、相机能直接对准，隔玻璃与防水散斑这一整套配置就是多余；只需要单点应变或终态尺寸，应变片、引伸计或后续测量更省钱；窗口玻璃质量不达标、高压形变无法评估，或者液体扰动大到图像持续模糊，再加配置也换不回稳定数据。这套方案的适用前提，是“设备进不去、测头不能碰”，而不是“水下一定比常规高级”。

<a id="chinese-section-13"></a>

## 常见问答

### 为什么不能把相机直接放进水里拍？

高压水环境会损坏设备，腐蚀性介质会直接伤镜头，所以测头只能留在腔体外部，隔着观察玻璃成像。防护解决后，才是折射与补光的补偿。

### 标定板为什么一定要放进水体内部？

空气—玻璃—水多层折射会改变成像比例，只有在与试验相同的介质和窗口条件下标定，才能把折射畸变纳入模型，修正介质带来的系统误差。

### 玻璃反光和运动拖影怎么同时处理？

补光时优化入射角度避开镜面反射，同时用足够高的能量补足光损耗、用足够短的曝光冻结运动，再按移动速度匹配采样频率，三者一起调。

<a id="chinese-section-14"></a>

## 结语

水下 DIC 拼的不是算法，是整条成像链：窗口玻璃选得对不对，标定有没有放进水里，光打进去会不会被反射盖住，散斑泡久了还牢不牢。把这四件事按顺序做实，高压舱、腐蚀液、浸没试样都能测；如果试样本来就能直接拍，就不必为了“水下”两个字把系统复杂化。先问清介质、窗口和运动速度，再决定配置，钱花在刀刃上。

<a id="chinese-section-15"></a>

## 参考资料

[水下环境试验的 DIC 测量精度](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# DIC behind glass in water: keeping accuracy through layered media refraction

## Contents

- [Executive answer](#english-section-1)
- [Four difficulties of underwater measurement](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Three typical working conditions](#english-section-4)
- [The accuracy budget: refraction, light and exposure](#english-section-5)
- [System configuration points](#english-section-6)
- [Premises for a valid measurement](#english-section-7)
- [Hardware implementation approach](#english-section-8)
- [Boundaries: what cannot be read](#english-section-9)
- [Extra variables under high pressure](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Underwater DIC fails on the imaging chain, not the algorithm. Light crosses air, glass and water, so refraction distorts the image; water absorbs and scatters light; flow and motion shift the local refractive index. Cameras stay outside the chamber, viewing through a window. A normal setup moved inside shows speckle drift, biased displacement and lost tracking. Three rules help: probes outside, calibration in the real medium, lighting and exposure matched to speed. Applied to an ordinary dry specimen, the same setup is redundant.

<a id="english-section-2"></a>

## Four difficulties of underwater measurement

| Difficulty | How it arises | Consequence |
|---|---|---|
| Optical refraction | Different indices in air, glass, water | Distortion, scale change |
| Light attenuation | Absorption, scattering, glass loss | Dim images, glare spots |
| Medium disturbance | Flow and specimen motion | Index shifts, jitter, blur |
| Hardware limits | Cameras cannot enter water | Probes stay outside |

Refraction is the most underrated difficulty. Viewing through glass adds two layers and changes the imaging scale; ignore it and displacement and strain are biased. Attenuation and disturbance often appear together, where dim images and reflections mask speckle, so correlation fails.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Window imaging | Cameras and lenses outside | Isolated from water and acid |
| Refraction correction | Calibration target in water | Distortion inside the model |
| Lighting | External strobe through glass | Offsets optical loss |
| Glare control | Optimised incidence angle | Speckle stays visible |
| Motion freezing | Short exposure, matched rate | No smear or blur |

Order matters. Fix window and path first, then lighting angle, then absorb refraction by calibrating in the same medium. Calibrating outside biases the scale. Sampling follows displacement: faster motion demands tighter strobe timing and frame rate.

<a id="english-section-4"></a>

## Three typical working conditions

| Condition | Typical scene | Key constraint |
|---|---|---|
| Glass, dark interior | High-pressure tank, furnace, toxic chamber | Light enters from outside |
| Probe cannot touch | Acid or alkali solution, dust, oxidation | Lenses fully isolated |
| Specimen immersed | Floating ball, soaked polymer, ocean test | Waterproof speckle |

The first offers only a narrow window, so glass quality enters the error budget. The second prioritises hardware protection, because corrosive media damage lenses. The third centres on the specimen: its own motion stirs the liquid, so the local refractive index changes, images jitter, and speckle must survive long soaking.

<a id="english-section-5"></a>

## The accuracy budget: refraction, light and exposure

| Factor | Mechanism | Treatment |
|---|---|---|
| Glass quality | Flatness and thickness vary | Flat, uniform window |
| Layered refraction | Three media change scale | Calibrate in same medium |
| Pressure flex | Glass and chamber deform | Assess at maximum pressure |
| Exposure time | Long exposure smears motion | Short exposure for speed |
| Speckle coating | Peels or dissolves | Waterproof process, pre-test |

Glass and speckle are material issues; refraction and exposure are method issues; pressure deformation needs case-by-case review. Flex under pressure changes the optical path, so one ambient calibration cannot serve all pressures. Waterproof speckle needs a soak pre-test.

<a id="english-section-6"></a>

## System configuration points

| Item | Practice | Purpose |
|---|---|---|
| Window | Flat, uniform glass, flex assessed | Less distortion |
| Lighting | External strobe through glass | Recover lost light |
| Path angle | Tuned incidence angle | Avoid specular glare |
| Exposure | Short exposure, matched rate | Remove smear |
| Calibration | Target inside water | Correct systematic error |
| Speckle | Waterproof, soak pre-tested | Stable features |
| Cameras | All mounted outside | Isolate hardware |

Putting the calibration target into water is the costliest item and the easiest to skip. Calibrating outside to save effort leaves the scale wrong. Lighting is the second trap: weak sources give dull images, excess brightness hides speckle in glare; tune angle and power together.

<a id="english-section-7"></a>

## Premises for a valid measurement

| Premise | Explanation | If missing |
|---|---|---|
| Clean path | No stains, angle off reflection | Speckle hidden |
| Same-medium calibration | Target in water, same window | Scale wrong |
| Short exposure | Matched to speed | Smear, blur |
| Stable speckle | Waterproof, adhesive, pre-tested | Features peel |
| Dense sampling | Rate set by displacement | Fast events missed |

The five premises work in series. A dirty path ruins everything downstream; wrong calibration medium sets the wrong scale; long exposure and slow sampling smooth away events; peeled speckle breaks correlation. None can be recovered afterwards.

<a id="english-section-8"></a>

## Hardware implementation approach

| Stage | Implementation |
|---|---|
| Window | Flat glass, deformation assessed |
| Illumination | High-power strobe outside glass |
| Imaging | Cameras and lenses outside |
| Calibration | Target inside water |
| Specimen | Waterproof speckle, soak pre-test |

The rule is simple: whatever stays outside is safe. External cameras avoid pressure and corrosion, external lighting avoids interior lamp limits, and only the calibration target enters water because it traces the real path. Coating and soak pre-testing are scheduled early.

<a id="english-section-9"></a>

## Boundaries: what cannot be read

DIC reads surface displacement and strain. Flow, pressure and temperature inside the liquid need other sensors. Refraction, attenuation and disturbance dominate the error budget; bubbles, stains or a poor angle shift the whole dataset. Under pressure, window and chamber deform, so one calibration cannot cover every pressure. Cameras cannot enter water or touch corrosive media, a hard boundary solved only by external placement.

<a id="english-section-10"></a>

## Extra variables under high pressure

A pressure chamber adds two accounts. First, the window: pressure flexes glass and chamber, altering refraction, so ambient calibration leaves an offset at pressure. Second, position: the structure may move under load, so camera mount and window must stay firm. Assess glass deformation at maximum pressure, include pressure points in calibration checks, allow settling time, then acquire.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Confirm condition and path

Decide between through-glass, non-contact or immersed, and fix window, camera layout and lighting angle.

### 2. Prepare window and speckle

Check glass flatness and thickness, apply waterproof speckle and finish the soak pre-test.

### 3. Calibrate in the medium

Place the target inside water, calibrate under real medium and window, and record pressure state.

### 4. Light and acquire

Set external strobe and short exposure, match sampling to speed, and test-shot for glare.

### 5. Solve and review

Solve displacement and strain, check tracking continuity, reject jitter frames and archive by condition.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC full-field strain measurement acts as a non-contact system viewing through a transparent window. Cameras and lenses stay outside, an external strobe lights through glass, calibration runs in the test medium, and fields are solved from speckle images. It suits high-pressure tanks, corrosive solutions and submerged parts. Three conditions hold: a clean path through the window, calibration matching the medium, and enough light with short exposure to freeze motion and suppress glare.

The boundaries are clear. If the specimen sits in dry air and cameras aim directly, the through-glass and waterproof-speckle setup is redundant. If only single-point strain or final size is needed, gauges or later measurement cost less. If window quality is poor, pressure flex is unknown or disturbance keeps images blurred, extra hardware will not help. The premise is that equipment cannot enter, not that underwater is automatically better.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not put the camera directly into the water?

High pressure damages equipment and corrosive media attack lenses, so probes stay outside and view through glass. Protection is solved first; refraction and lighting remain.

### Why must the calibration target go into water?

Air, glass and water change the imaging scale. Calibrating in the same medium and window includes distortion in the model and corrects systematic error.

### How are glare and motion smear handled together?

Tune the incidence angle away from specular reflection, use enough power with short exposure to freeze motion, and match sampling to speed.

<a id="english-section-14"></a>

## Conclusion

Underwater DIC depends on the whole imaging chain: window quality, calibration in water, light lost to reflection, and speckle that survives soaking. Handle these four and pressure tanks, corrosive baths and immersed parts become measurable. If the specimen can be viewed directly, skip the complexity. Ask about medium, window and speed first, then choose the configuration.

<a id="english-section-15"></a>

## References

[DIC accuracy in underwater tests](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
