# 强热辐射、散斑失效、热扰动与标定漂移：高温 DIC 的四道坎

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 高温 DIC 真正难的地方是四件事会互相放大。本文按物理成因、叠加关系与不解决的后果，把这四道坎逐条拆开，并写清先查哪一条。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四道坎从哪里来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [强热辐射干扰](#chinese-section-4)
- [高温散斑稳定性](#chinese-section-5)
- [热扰动与热漂移](#chinese-section-6)
- [相机热防护与标定漂移](#chinese-section-7)
- [四道坎的叠加关系](#chinese-section-8)
- [不解决的后果](#chinese-section-9)
- [排查顺序](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

高温环境下的全场应变测量有四道坎：强热辐射干扰成像、常规散斑在高温下失效、空气扰动与热膨胀带来热漂移、相机热防护与标定参数漂移。它们不是并列的四条清单，而是同一条链上的四个环节——辐射先压低对比度，对比度低又让散斑局部失效更早暴露，散斑失效再减少补偿算法能借用的参考信息，而漂移没被辨识时又会被误读成样品本身的变形。判断一套方案能不能用，要看这四道坎是否同时被按住；只解决其中一两条，剩下的会把它拖回到不可用的水平。

<a id="chinese-section-2"></a>

## 四道坎从哪里来

这四道坎的来源并不相同：两条来自被测对象本身，两条来自测量系统。热辐射与散斑失效是试样在高温下自己发生的物理化学变化，热扰动与标定漂移则是光路和设备在温度场里的响应。

| 来源 | 坎 | 机制 |
|---|---|---|
| 被测对象 | 强热辐射干扰 | 炽热物体自身发出的强烈红外辐射进入相机 |
| 被测对象 | 高温散斑稳定性 | 标记材料氧化、剥落、变色甚至汽化 |
| 测量系统 | 热扰动与热漂移 | 空气扰动改变折射率，相机与被测件受热膨胀 |
| 测量系统 | 相机热防护与标定 | 镜头不耐烘烤，高温下标定参数易漂移 |

把来源分开看的意义在于：前两条要靠材料与光学手段应对，后两条要靠算法与结构手段应对。采购时如果只补了前一半，测到的数据仍然带着系统误差。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 纹理不被辐射淹没 | 窄带滤光片匹配激光或 LED 照明波长 | 图像信噪比提升 |
| 散斑撑过保温时长 | 氧化锆、氧化铝等陶瓷基涂料，激光刻蚀或等离子喷涂 | 1000 ℃ 甚至 1600 ℃ 以上稳定 |
| 漂移可辨识可剔除 | 背景参考点、热膨胀模型与时序分析 | 环境温度导致的系统误差被剔除 |
| 相机在安全距离成像 | 耐高温视窗（如蓝宝石）、水冷或气冷防护罩 | 镜头不被烘烤 |
| 标定关系稳定 | 防护与冷却到位后的标定基准 | 几何关系可信 |

这张表也能反过来读：某一行如果当前试验并不需要，对应的配置就不必买；某一行如果没配齐，其他行的投入也拿不回可用数据。

<a id="chinese-section-4"></a>

## 强热辐射干扰

| 现象 | 成因 | 对测量的影响 |
|---|---|---|
| 背景灰度整体抬高 | 被测件自身辐射进入相机 | 散斑与基体的灰度差变小 |
| 纹理细节被淹没 | 辐射强度超过照明反射 | 相关性系数下降 |
| 局部过曝 | 辐射在某些角度更强 | 该区域位移解不出来 |

炽热物体自身发出的强烈红外辐射会干扰相机成像，把表面纹理淹没掉。这里的关键不是「图像变亮」这么简单：散斑能工作，靠的是散斑点与周围基体之间的灰度差；辐射把背景整体抬起来，等于把灰度差按比例压小，匹配算法能抓到的信息随之减少。应对办法是多光谱与主动照明——窄带滤光片精准匹配激光或 LED 照明波长（如蓝光），只让照明波段进入相机，把物体自身的热辐射挡在外面。

<a id="chinese-section-5"></a>

## 高温散斑稳定性

| 失效模式 | 触发条件 | 表现 |
|---|---|---|
| 氧化 | 长时间处于高温有氧环境 | 标记变色、灰度改变 |
| 剥落 | 热膨胀失配、附着力不足 | 图案局部脱落 |
| 变色 | 材料成分随温度变化 | 对比度缓慢下降 |
| 汽化 | 超出材料耐温上限 | 标记直接消失 |

常规散斑标记（例如油漆）在高温下容易氧化、剥落、变色甚至汽化失效。可替代的做法是氧化锆、氧化铝等耐高温陶瓷基涂料，以及激光直接刻蚀、等离子喷涂形成的高稳定性散斑，这类散斑可在 1000 ℃ 甚至 1600 ℃ 以上长期稳定。散斑失效很少是整体消失，更常见的是局部剥落加对比度缓慢下降，所以要逐帧核查。

<a id="chinese-section-6"></a>

## 热扰动与热漂移

| 误差来源 | 物理机制 | 图像上的表现 |
|---|---|---|
| 空气剧烈扰动 | 热气流密度不均 | 斑点位置随时间抖动 |
| 折射率变化 | 空气受热后折射率改变 | 光线路径偏折，视在位移 |
| 相机受热膨胀 | 相机与支架尺寸变化 | 整体平移与尺度变化 |
| 被测件受热膨胀 | 试样本身热胀 | 与真实变形混在一起 |

空气剧烈扰动与光线折射率变化，会让同一散斑点在不同帧里出现在略微不同的位置；相机与被测件受热膨胀，又会叠加一份缓慢变化的整体偏移。两者叠在一起，位移场里既有真实的力学变形，也有环境带来的系统误差。先进热漂移补偿算法的做法是结合背景参考点、热膨胀模型与时序分析算法，辨识并剔除环境温度变化导致的系统误差。

<a id="chinese-section-7"></a>

## 相机热防护与标定漂移

| 环节 | 问题 | 应对 |
|---|---|---|
| 精密镜头 | 无法承受高温烘烤 | 耐高温视窗（如蓝宝石） |
| 机身与光源 | 长期受热 | 主动水冷或气冷防护罩 |
| 成像距离 | 靠太近则受热更重 | 在安全距离内成像 |
| 标定参数 | 高温下易漂移 | 记录基准状态并复核 |

精密镜头无法承受高温烘烤，需要特殊热防护设计；同时高温下标定参数容易漂移。这两条是绑在一起的：防护没做好，镜头和机身受热，标定关系跟着变；标定参数漂移之后，即便图像清晰，解出来的位移与应变也不再对应真实几何。所以集成化热防护与冷却的定位，是让相机在安全距离内清晰成像，同时把标定基准稳住。

<a id="chinese-section-8"></a>

## 四道坎的叠加关系

| 先出问题 | 会连带影响 | 叠加后的结果 |
|---|---|---|
| 辐射淹没纹理 | 对比度下降 | 散斑局部失效更早暴露 |
| 散斑局部失效 | 可用参考信息减少 | 补偿算法辨识能力下降 |
| 漂移未被辨识 | 误差留在位移场里 | 标定漂移被误读成样品变形 |
| 标定漂移 | 几何关系失真 | 全场应变整体偏离 |

四道坎是串联的。辐射压低对比度之后，散斑的局部剥落会更早显形；散斑一旦失效，背景参考点能提供的信息也变少；漂移没被辨识出来，标定漂移就会被当成样品的变形读进去。反过来看也一样：任何一道坎没按住，另外三道坎的投入都会被它抵消。

<a id="chinese-section-9"></a>

## 不解决的后果

| 没按住哪一道 | 直接后果 | 后续判断风险 |
|---|---|---|
| 强热辐射 | 纹理淹没，位移解不出 | 把无数据误当成无变形 |
| 散斑失效 | 应变云图出现空洞 | 把空洞误当成局部异常 |
| 热漂移 | 位移场带系统偏移 | 把环境误差写进结论 |
| 标定漂移 | 应变整体偏离 | 与仿真对账对不上 |

最危险的不是拿不到数据，而是拿到一份看着合理、实际被系统误差污染的数据。空洞区域、没有变化的平缓区域、整体偏高的应变，都可能来自测量链路而不是材料本身。标注哪些部分不可解读，与标注测到了什么同样重要。

<a id="chinese-section-10"></a>

## 排查顺序

| 顺序 | 先查什么 | 判断依据 |
|---|---|---|
| 1 | 图像里纹理是否还看得清 | 灰度差是否足够 |
| 2 | 散斑有没有局部剥落或变色 | 逐帧对比图案完整性 |
| 3 | 背景参考点是否稳定 | 参考点位移是否随温度漂 |
| 4 | 标定基准是否仍然成立 | 复核几何参数 |

按这个顺序查的好处是每一步都能在图像上直接看到证据，不用先怀疑算法。纹理看不清就先改照明与滤光，图案不完整就换散斑材料与工艺，参考点在漂就上补偿算法，基准不成立就回到防护与标定。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 列出当前工况对应的坎

把温度档位、保温时长、介质与视野范围写清楚，判断这四道坎里哪几条会真的出现。

### 2. 验证散斑与纹理

用实际试样在目标温度下验证陶瓷基散斑的附着力与对比度，并确认纹理没被辐射淹没。

### 3. 搭滤光、防护与标定

配齐窄带滤光片与匹配波长的照明，装好耐高温视窗与冷却防护罩，完成标定并记录基准状态。

### 4. 采集与逐帧核查

按工况采集图像序列，逐帧核查纹理、对比度与参考点稳定性，必要时启用热漂移补偿。

### 5. 解算与标出不可解读区

解算全场位移与应变，把空洞区、漂移未修正区明确标出来，再与仿真或温度数据对照。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统在这条链上承担的是非接触全场测量这一段：追踪试样表面散斑的移动，重构三维位移与应变场；能不能在高温下用，取决于它是否与抗高温特种散斑、窄带滤光照明、热漂移补偿算法以及集成化热防护冷却配套成链。成立条件有三条：散斑材料与工艺匹配目标温度与保温时长；滤光片与照明波长真正对齐，辐射没有把纹理淹没；防护、冷却与标定基准在工况现场稳定。

边界写在前面：这四道坎并不是每次都会同时出现，温度不高、保温不长时整套高温配置属于多余；只测单点应变的场合，全场测量并不必要；接触式手段能覆盖的工况，光学链路也不划算。真正的判断依据是这四道坎在当前试验里是否都会出现。

<a id="chinese-section-13"></a>

## 常见问答

### 四道坎里哪一条最先出问题？

通常是辐射。它直接决定纹理还在不在，纹理没了后面的散斑、补偿都无从谈起。所以排查也从图像里看不看得清纹理开始。

### 散斑没整体消失就一定可用吗？

不一定。局部剥落加对比度缓慢下降更常见，表现为相关性系数下滑、应变云图出现空洞，这类失效在单帧图像上未必显眼。

### 热漂移补偿能替代相机防护吗？

不能。补偿算法处理的是环境温度变化带来的系统误差，镜头与机身受热带来的标定漂移要先靠防护与冷却稳住，两者是不同环节。

<a id="chinese-section-14"></a>

## 结语

四道坎各有各的物理成因：辐射来自被测对象自身的发光，散斑失效来自标记材料在高温下的物理化学变化，热扰动来自空气与折射率，标定漂移来自设备受热。它们串联在一条链上，任何一道没按住都会抵消另外三道的效果。排查时从图像证据出发，按纹理、图案、参考点、基准的顺序走，比一上来怀疑算法更快。

<a id="chinese-section-15"></a>

## 参考资料

[DIC高温全场应变测量系统：高温环境下应变监测应用优势？](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Strong thermal radiation, speckle failure, thermal disturbance and calibration drift: four barriers in high-temperature DIC

## Contents

- [Executive answer](#english-section-1)
- [Where the four barriers come from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Strong thermal radiation](#english-section-4)
- [Speckle stability at temperature](#english-section-5)
- [Disturbance and thermal drift](#english-section-6)
- [Camera protection and calibration drift](#english-section-7)
- [How the four barriers compound](#english-section-8)
- [Consequences of leaving them unresolved](#english-section-9)
- [Order of investigation](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Four barriers stand between a high-temperature test and usable data: radiation drowning texture, ordinary speckle failing, air disturbance creating drift, and optics plus calibration drifting. They sit on one chain, not in a list. Radiation lowers contrast, low contrast exposes local speckle failure earlier, and unidentified drift gets misread as specimen deformation.

<a id="english-section-2"></a>

## Where the four barriers come from

The four have different origins: two belong to the specimen, two to the measuring system. Radiation and speckle failure are changes in the hot object, while disturbance and calibration drift are responses of the optical path and hardware.

| Origin | Barrier | Mechanism |
|---|---|---|
| Specimen | Strong thermal radiation | The hot object emits radiation into the camera |
| Specimen | Speckle stability | Markers oxidise, flake, discolour or vaporise |
| System | Disturbance and drift | Air turbulence, hardware expansion |
| System | Protection and calibration | Lenses cannot take baking, calibration drifts |

Separating the origins matters because the first pair is answered with materials and optics, the second with algorithms and structure.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | What it produces |
|---|---|---|
| Texture not drowned | Narrowband filter matched to laser or LED wavelength | Higher signal-to-noise ratio |
| Speckle survives the hold | Ceramic paint, laser etching, plasma spraying | Stable at 1000 and even 1600 degrees Celsius |
| Drift identifiable | Reference points, expansion model, time-series analysis | Environmental error removed |
| Camera at a safe distance | Heat-resistant window, water or air cooled shroud | Lens protected |
| Calibration stays valid | Baseline recorded after protection | Geometry trustworthy |

The table also reads backwards: if a row is not needed, its configuration need not be bought.

<a id="english-section-4"></a>

## Strong thermal radiation

| Appearance | Cause | Effect on measurement |
|---|---|---|
| Background grey level rises | The hot part's own radiation enters the camera | Grey-level difference shrinks |
| Texture detail drowned | Radiation exceeds illumination reflection | Correlation falls |
| Local overexposure | Radiation stronger at some angles | Displacement unsolvable |

The hot object emits strong infrared radiation that interferes with imaging and drowns surface texture. The point is not simply a brighter image: speckle works on the grey-level difference between dots and matrix, and raising the background compresses it. The answer is multispectral active illumination, where a narrowband filter matches the laser or LED wavelength, for example blue light.

<a id="english-section-5"></a>

## Speckle stability at temperature

| Failure mode | Trigger | Appearance |
|---|---|---|
| Oxidation | Long exposure to hot oxidising environment | Marker discolours |
| Flaking | Expansion mismatch, weak adhesion | Pattern lost locally |
| Discolouration | Composition changes with temperature | Contrast declines slowly |
| Vaporisation | Beyond the material limit | Marker disappears |

Ordinary markers such as paint oxidise, flake, discolour or vaporise. Alternatives are zirconia or alumina ceramic paints, and patterns made by laser etching or plasma spraying, stable at 1000 and even 1600 degrees Celsius. Failure is rarely total; local flaking plus slow contrast loss is more common.

<a id="english-section-6"></a>

## Disturbance and thermal drift

| Error source | Mechanism | Appearance in the image |
|---|---|---|
| Air turbulence | Uneven hot gas density | Dot positions jitter |
| Refractive index change | Heated air bends the optical path | Apparent displacement |
| Camera expansion | Camera and mount change size | Global shift and scale change |
| Specimen expansion | The specimen expands itself | Mixed with real deformation |

Turbulent air and refractive index change make the same dot appear at slightly different positions across frames, while expansion of camera and part adds a slow global offset. Compensation combines reference points, an expansion model and time-series analysis to remove systematic error.

<a id="english-section-7"></a>

## Camera protection and calibration drift

| Link | Problem | Response |
|---|---|---|
| Precision lens | Cannot take baking | Heat-resistant window, for example sapphire |
| Body and lighting | Continuous heating | Water or air cooled shroud |
| Working distance | Closer means more heat | Image from a safe distance |
| Calibration parameters | Drift at temperature | Recheck the baseline |

Precision lenses cannot take baking and need dedicated thermal protection, while calibration parameters drift under heat. The two are tied: without protection the hardware heats and the calibration changes, and a clear image no longer maps to true geometry.

<a id="english-section-8"></a>

## How the four barriers compound

| First to fail | Knock-on effect | Compounded result |
|---|---|---|
| Texture drowned | Contrast drops | Speckle failure shows earlier |
| Speckle failure | Less reference information | Compensation loses power |
| Drift unidentified | Error stays in the field | Drift read as deformation |
| Calibration drift | Geometry distorted | Strain deviates globally |

The four are in series. Lowered contrast exposes local flaking sooner, flaking removes reference information, and unidentified drift is read as deformation. Any single barrier left open cancels the other three.

<a id="english-section-9"></a>

## Consequences of leaving them unresolved

| Barrier left open | Direct consequence | Risk in later judgement |
|---|---|---|
| Thermal radiation | Texture drowned, displacement unsolvable | No data read as no deformation |
| Speckle failure | Holes in the strain map | Holes read as local anomaly |
| Thermal drift | Systematic offset in the field | Environmental error in conclusions |
| Calibration drift | Global strain deviation | Simulation reconciliation fails |

The most dangerous outcome is not missing data but plausible data polluted by systematic error. Holes, flat regions and uniformly high strain may all come from the chain rather than the material.

<a id="english-section-10"></a>

## Order of investigation

| Order | What to check first | Evidence |
|---|---|---|
| 1 | Is the texture still visible | Grey-level difference sufficient |
| 2 | Any local flaking or discolouration | Pattern completeness across frames |
| 3 | Are reference points stable | Reference displacement against temperature |
| 4 | Does the baseline still hold | Recheck geometric parameters |

Working in this order means each step is settled by evidence in the image rather than by suspecting the algorithm. Unclear texture points to illumination and filtering, incomplete pattern to speckle material.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. List the barriers for this condition

Write down the temperature level, hold time, medium and field of view, then decide which barriers appear.

### 2. Verify speckle and texture

Use the real specimen at the target temperature to check adhesion and contrast, and confirm the texture is not drowned.

### 3. Set up filtering, protection and calibration

Fit the narrowband filter and matched illumination, install the window and cooling shroud, complete calibration and record the baseline.

### 4. Capture and check frame by frame

Capture the sequence, check texture, contrast and reference stability, and enable compensation where needed.

### 5. Solve and mark unreadable regions

Solve displacement and strain, mark holes and uncorrected drift regions, then compare with simulation or temperature data.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

The XTDIC 3D full-field strain measurement system covers the non-contact full-field part of this chain by tracking surface speckle and reconstructing 3D displacement and strain. Whether it works at high temperature depends on pairing it with heat-resistant speckle, narrowband filtered illumination, drift compensation and cooling protection. Three conditions apply: speckle material matches the target temperature and hold time; the filter aligns with the illumination; and protection, cooling and calibration hold at the site.

The boundary comes first: the four barriers do not always appear together. When the temperature is moderate and the hold short, the high-temperature configuration is redundant; when only point strain is needed, full-field measurement is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Which barrier usually fails first?

Radiation. It decides whether texture survives, and without texture speckle and compensation have nothing to work on. That is why investigation starts with texture visibility.

### Is speckle usable as long as it has not vanished?

Not necessarily. Local flaking plus slow contrast loss is more common, showing up as falling correlation and holes in the strain map.

### Can drift compensation replace camera protection?

No. Compensation handles systematic error from ambient temperature change, while drift of lens and body must be held down by protection and cooling first.

<a id="english-section-14"></a>

## Conclusion

Each barrier has its own cause: radiation from the hot object itself, speckle failure from change in the marker, disturbance from air and refractive index, calibration drift from heated hardware. They sit in series, so any one left open cancels the others.

<a id="english-section-15"></a>

## References

[High-temperature full-field strain measurement system and its advantages](https://www.xtop3d.com/faqdetail/gwhjyy.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
