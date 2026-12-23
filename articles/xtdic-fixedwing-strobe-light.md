# 脉冲频闪与高帧频：怎么冻结姿态微调又不被杂光干扰

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 风洞里的图像不好拍：姿态微调和翼面形变又小又快，曝光一长就糊；环境杂光和气流光影还在帧间跳。高帧频、定焦镜头、脉冲触发频闪怎么配、怎么对齐，这篇拆开讲。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [风洞里的光和动为什么难搞](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [高帧频：先冻住再解算](#chinese-section-4)
- [定焦工业镜头：视场、畸变与景深](#chinese-section-5)
- [脉冲触发频闪：切出有效曝光](#chinese-section-6)
- [杂光与气流光影怎么压](#chinese-section-7)
- [曝光、帧频与频闪的匹配](#chinese-section-8)
- [光源与采集失配的症状](#chinese-section-9)
- [适配工况与边界](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

固定翼风洞图像不好拍，原因有两头：姿态微调和翼面弹性形变又小又快，曝光一长就糊；环境杂光与气流光影还在帧间变，亮度对不齐。源文用专用工业相机的高帧频冻住姿态微调与微风扰偏移，用定焦工业镜头在远距离大视场下保持清晰，用脉冲触发频闪在曝光瞬间补光、压制环境杂光和气流光影。三者要匹配：帧频再高、曝光没跟上，或频闪够亮但节拍不对，图像照样不能解算。若试验准静态、单帧曝光够长且环境光稳定，这套配置就多余。

<a id="chinese-section-2"></a>

## 风洞里的光和动为什么难搞

| 干扰来源 | 画面表现 | 后果 |
|---|---|---|
| 姿态微调、微风扰 | 标记点边缘发虚 | 角度解算发飘 |
| 风洞环境杂光 | 局部过曝或偏色 | 对比度下降 |
| 气流光影 | 亮度逐帧起伏 | 相关匹配变差 |
| 连续采样 | 帧间照明不一致 | 多帧平均失效 |

风洞不是摄影棚。模型在气流里做姿态微调，翼面还有弹性形变，位移小、变化快，曝光稍长就在图像上拖出边缘；洞内照明、观察窗与模型表面反光混成环境杂光；气流密度起伏加上姿态变化，又让光影逐帧漂移。源文把这组困难归到风洞环境光干扰强，用高帧频、定焦镜头和脉冲频闪一起对付。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 作用 |
|---|---|---|
| 冻结姿态微调 | 高帧频采集 | 无明显运动模糊 |
| 整机翼面入画 | 定焦工业镜头 | 大视场、景深足 |
| 曝光瞬间够亮 | 定制脉冲触发频闪 | 高照度补光 |
| 环境杂光、光影 | 频闪同步触发 | 压制杂光、亮度均匀 |
| 边缘不成像偏差 | 定焦镜头低畸变 | 全域清晰一致 |
| 稳态姿态多帧 | 定点批量采样 | 帧间可比 |

四项配置各管一段。相机定时间分辨率，帧频越高，姿态微调和翼面微小形变越不容易漏在帧间；镜头定空间分辨率与景深，要在远距离框进机身和翼面，还得让边缘和中心一样清楚；频闪定曝光瞬间的照度与照明条件；触发把频闪和相机锁在同一节拍。源文强调高照度，是因为脉冲频闪只在极短瞬间发光，亮度不够就补不上短曝光的缺口。

<a id="chinese-section-4"></a>

## 高帧频：先冻住再解算

高帧频在源文里对应高帧频采集，目标是清晰捕捉姿态微调、微风扰偏移、翼面微小弹性形变，无运动模糊，满足多姿态连续采样。逻辑是先冻住再解算：帧频与曝光决定单帧能冻住多大位移，曝光期间标记点若已移出几个像素，相关匹配会把拖影当成形变。多姿态连续采样还要求帧频稳定，不能这档快、下档慢，否则各档时间基准对不上。

| 帧频与曝光失配 | 画面表现 | 解算后果 |
|---|---|---|
| 曝光偏长 | 标记点边缘拖影 | 形变被高估 |
| 帧频偏低 | 帧间姿态跳变 | 微调被漏掉 |
| 帧率忽快忽慢 | 帧间隔不均 | 各档时序错位 |

<a id="chinese-section-5"></a>

## 定焦工业镜头：视场、畸变与景深

定焦工业镜头的指标正好对风洞条件。视场要覆盖完整机身与翼面，模型大，测头还只能装在顶部或侧壁，拍得远；畸变要小，否则边缘标记点被拉偏，三维重构跟着偏；景深要足，模型大姿态转动或翼面弯曲时前后位置在变，景深不够就有一侧发虚。源文说定焦镜头适配大视场、远距离工况、让全域清晰度一致，指的就是这三件事一起满足。选镜头还要和双测头布局一起看，两路到模型的距离不同，变焦虽方便构图，定焦在畸变和景深一致性上更省心，标定后也不用反复调焦。

<a id="chinese-section-6"></a>

## 脉冲触发频闪：切出有效曝光

| 环节 | 做法 | 作用 |
|---|---|---|
| 触发同源 | 相机曝光与频闪同节拍 | 脉冲落在曝光窗口 |
| 短脉冲 | 发光时间短于曝光 | 压低杂光占比 |
| 高照度 | 瞬间强补光 | 短曝光仍够亮 |
| 逐帧同步 | 每帧都同步触发 | 帧间亮度一致 |

脉冲触发频闪的关键在触发。它不是一直亮，而是和相机曝光同步，在快门打开瞬间发出高照度脉冲，把有效曝光切得很短。环境杂光和气流光影在大部分时间进不来，进入图像的主要是脉冲那一下的照明，亮度均匀、对比度稳定。源文用定制脉冲触发频闪，高照度，靠同步触发抑制风洞环境杂光和气流光影，使每次姿态采集的亮度与对比度一致。频闪和帧频要对得上，否则这帧亮下帧暗，多帧平均失去意义。

<a id="chinese-section-7"></a>

## 杂光与气流光影怎么压

杂光有两个来源：常亮的洞内照明、观察窗与模型表面的反射，以及气流起伏造成的光影抖动。前者持续，后者随机。频闪用极短脉冲提高有效照明占比，相当于给图像加一层时间门，持续杂光占比被压低；气流光影因脉冲短，帧与帧也更接近。压不住的部分靠布置：测头避开直射光源、窗口保持干净、镜头加遮光、频闪入射角避开镜面反射。

但频闪不是越亮越好。照度过高把标记点边缘推到饱和，灰阶梯度被削平，匹配反而找不到细节；照度不足则对比度低，噪声盖过纹理。合理做法是在短曝光下把灰度拉到有效区间，既不饱和也不发暗，再靠帧间一致保重复性。

<a id="chinese-section-8"></a>

## 曝光、帧频与频闪的匹配

| 匹配项 | 怎么设 | 失配后果 |
|---|---|---|
| 帧频与曝光 | 帧周期内留读出时间 | 丢帧或拖影 |
| 频闪与快门 | 触发与曝光同刻 | 亮度忽高忽低 |
| 脉冲宽度 | 短于曝光时间 | 拖影或照度不足 |
| 照度与增益 | 够亮就不拉高增益 | 噪声大、对比度差 |

匹配的核心是让一帧里的光、时间、读出对齐。帧频定帧周期，曝光必须短于帧周期并留读出时间，否则丢帧；频闪脉冲落在曝光窗口内，宽度短于曝光时间，太宽等于没切，太窄照度不够；照度够了别靠拉增益，增益上去噪声也上去，弱对比度标记点先丢。这些参数通常按风速和姿态节拍现场调一轮。

<a id="chinese-section-9"></a>

## 光源与采集失配的症状

| 症状 | 可能原因 | 处理 |
|---|---|---|
| 标记点边缘拖影 | 曝光偏长或帧频偏低 | 缩短曝光、提帧频 |
| 帧间亮度跳变 | 频闪与快门未对齐 | 检查触发相位 |
| 图像整体发暗 | 脉宽太窄或照度不足 | 加脉宽、调照度 |
| 局部过曝发白 | 杂光或镜面反光 | 改角度、加遮光 |

先分是光的问题还是时间的问题。边缘拖影多半是曝光偏长；整幅发暗、帧间忽明忽暗，查脉宽和触发相位；局部发白、反光斑随姿态移动，是杂光或镜面反射没避开，调测头角度比调灯直接。症状和原因对上号，比反复试参数快。

<a id="chinese-section-10"></a>

## 适配工况与边界

开口、闭口、低速、高速都要用频闪和高帧频，侧重点不同。开口段气流扰动大、光影抖动明显，短脉冲更能帮忙；闭口段壁面反光强，测头角度和遮光比亮度重要；低速段姿态微调小，高帧频主要让微调不被糊掉；高速段翼面振动和形变快，帧频得跟上，否则时序漏峰。边界也说清：短脉冲只压进入曝光窗口的杂光，遮挡和反光死角仍靠布置；频闪与触发不同步，亮度更乱；照度不足时延长曝光或提增益，前者带回模糊，后者带回噪声；视场与景深按整机定好后，翼面大变形超出景深的部分照顾不到。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 定工况与曝光需求

按风速、姿态节拍和翼面形变速度，估出需要的帧频、曝光时间与视场范围。

### 2. 选镜头与测头位置

按机身翼面尺寸和拍摄距离选定焦镜头，测头避开直射光源和镜面反射方向。

### 3. 架频闪并对触发

把频闪放在曝光窗口内，设脉宽和照度，与相机触发同源，检查帧间亮度。

### 4. 试采并调曝光匹配

空风与吹风各试采一段，看拖影、亮度跳变和局部过曝，逐项调参数。

### 5. 正式采集与复核

按姿态批量采集，复核帧间亮度与边缘清晰度，异常帧标出并补采。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 这套光学采集配置的角色，是让每一帧都清晰、亮度可比：专用工业相机高帧频冻住姿态微调与翼面微小形变；定焦工业镜头在大视场、远距离下控畸变、留景深；脉冲触发频闪在曝光瞬间补光，压制环境杂光与气流光影。成立条件有三：频闪能与相机曝光同步触发；照度足以在短曝光下拿到可用对比度；镜头视场和景深覆盖整机与翼面变形范围。边界同样直接：频闪只提高有效照明占比，消不掉遮挡和窗口反光死角；高帧频压缩单帧进光量，照度跟不上只能在模糊和噪声间取舍；频闪与采集失配时图像更不稳。若只做准静态测角、单帧曝光够长且环境光稳定，或现有照明已能拿到清晰图像，再配脉冲频闪和高帧频就是配置过剩，不划算。

<a id="chinese-section-13"></a>

## 常见问答

### 频闪一直亮着不行吗，非要脉冲触发？

常亮照明在长曝光下也能拍，但压不住气流光影的帧间起伏；脉冲触发把有效曝光切短，让进入图像的照明集中在瞬间，帧与帧才可比。

### 帧频越高越好吗？

不是。帧频高意味着单帧进光时间短，照度跟不上就得开增益，噪声会吃掉小形变；按姿态节拍和翼面变化速度够用即可，关键是曝光与帧频匹配。

### 频闪照度不低，为什么图像还是暗？

先查脉冲宽度是否太短、触发是否落在曝光窗口内，再看镜头光圈和增益；照度高不等于每帧都收到足够的光，时间对齐才是前提。

<a id="chinese-section-14"></a>

## 结语

频闪和高帧频解决的是同一件事的两面：一面把姿态微调、翼面微小形变冻在单帧里，一面把风洞里的杂光和气流光影挡在有效曝光之外。高帧频管时间，定焦镜头管空间，脉冲频闪管照明，触发把三者锁在一起。配不配，先看曝光够不够长、环境光稳不稳、单帧能不能直接用；能，就别把采购单拉长。

<a id="chinese-section-15"></a>

## 参考资料

[固定翼风洞三轴姿态 DIC 光学测试方案](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>


<a id="english-version"></a>

# Pulsed strobe and high frame rate: freezing trim without tunnel stray light

## Contents

- [Executive answer](#english-section-1)
- [Why light and motion are hard in a tunnel](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [High frame rate: freeze first, solve later](#english-section-4)
- [Fixed-focus industrial lens](#english-section-5)
- [Pulsed triggered strobe](#english-section-6)
- [Suppressing stray light and flow shadows](#english-section-7)
- [Matching rate, exposure and strobe](#english-section-8)
- [Symptoms of a light-capture mismatch](#english-section-9)
- [Conditions and boundaries](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Fixed-wing tunnel images are hard for two reasons: attitude trim and wing deformation are small and fast, blurring under long exposure, while stray light and flow shadows shift frame to frame. The source pairs high frame rate on industrial cameras, fixed-focus lenses for distant wide fields, and pulsed triggered strobe that fills light at exposure and suppresses stray light. All three must match; bright strobe on the wrong beat still gives unusable frames. For quasi-static tests with long exposure and steady light, the setup is surplus.

<a id="english-section-2"></a>

## Why light and motion are hard in a tunnel

| Disturbance | On the image | Result |
|---|---|---|
| Trim, light gust | Soft marker edges | Unstable solved angles |
| Tunnel stray light | Local overexposure or colour shift | Lower contrast |
| Flow shadows | Frame-to-frame brightness ripple | Poor correlation |
| Continuous capture | Uneven frame illumination | Averaging fails |

A tunnel is not a studio. Trim and elastic wing deformation are small and fast, dragging edges under long exposure. Lamps, window glare and surface reflection mix into stray light, while density changes drift shadows frame by frame.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Role |
|---|---|---|
| Freeze attitude trim | High frame rate | No motion blur |
| Model and wing | Fixed-focus industrial lens | Wide field, depth |
| Light at exposure | Pulsed triggered strobe | High-illumination fill |
| Stray light, shadows | Synchronised trigger | Even brightness |
| Low distortion | Fixed-focus lens | Even sharpness |
| Steady data | Batch sampling | Comparable frames |

The camera sets time resolution, keeping tiny trim from slipping between frames. The lens sets resolution and depth at distance with even sharpness. The strobe sets illumination at exposure, and triggering locks both on one beat. High illumination matters because a pulse emits briefly.

<a id="english-section-4"></a>

## High frame rate: freeze first, solve later

The source captures trim, gust drift and small wing deformation without motion blur across many attitudes. Freeze first, solve later: if a marker moves several pixels during exposure, correlation reads the smear as deformation. Stepping also needs a stable rate, or settings lose their time base.

| Mismatch | On the image | Solving result |
|---|---|---|
| Long exposure | Soft marker edges | Deformation overestimated |
| Low frame rate | Steps jump between frames | Trim missed |
| Uneven rate | Uneven spacing | Settings out of step |

<a id="english-section-5"></a>

## Fixed-focus industrial lens

A fixed-focus industrial lens fits three tunnel demands. Field covers fuselage and wing from roof or side wall at distance. Low distortion keeps edge markers from shifting reconstruction. Enough depth keeps the surface sharp as attitudes and wing bending move it. Top and side-wall heads sit at different distances, and fixed focus holds geometry steady after calibration.

<a id="english-section-6"></a>

## Pulsed triggered strobe

| Stage | Practice | Role |
|---|---|---|
| Common trigger | Camera and strobe share a beat | Pulse inside exposure |
| Short pulse | Emission shorter than exposure | Less stray light share |
| High illumination | Strong instant fill | Enough light, short exposure |
| Frame sync | Trigger every frame | Even brightness |

The strobe fires a high-illumination pulse as the shutter opens, cutting effective exposure short. Stray light and flow shadows are shut out, and pulse light keeps brightness even and contrast stable. Strobe and rate must agree, or frames alternate bright and dim.

<a id="english-section-7"></a>

## Suppressing stray light and flow shadows

Stray light has two sources: persistent lamps and reflection, and random flow-driven shadow ripple. A short pulse, acting as a time gate, raises the useful light share and brings frames closer. The rest yields to layout: heads clear of lamps, clean windows, lens shading, strobe angle off mirror reflection.

But brighter is not always better. Excess light saturates marker edges and flattens gradients, so correlation loses detail; too little leaves noise dominant. Pull grey levels into the useful range under short exposure, then rely on frame consistency.

<a id="english-section-8"></a>

## Matching rate, exposure and strobe

| Match item | Setting | Mismatch result |
|---|---|---|
| Rate and exposure | Leave readout in frame period | Dropped frames or blur |
| Strobe and shutter | Trigger at exposure start | Brightness swings |
| Pulse width | Shorter than exposure | Blur or weak light |
| Light and gain | Enough light, low gain | Noise, poor contrast |

Rate sets the frame period; exposure must fit inside with readout time left or frames drop. The pulse sits inside exposure, shorter than it; too wide is no cut, too narrow is dim. Tune on site by wind speed and cadence.

<a id="english-section-9"></a>

## Symptoms of a light-capture mismatch

| Symptom | Likely cause | Action |
|---|---|---|
| Marker edge smear | Exposure long or rate low | Shorten exposure, raise rate |
| Brightness jumps | Strobe and shutter off phase | Check trigger phase |
| Image too dark | Narrow pulse or weak light | Widen pulse, raise output |
| Local white-out | Stray light or mirror glare | Change angle, shade |

Split light from timing. Edge smear means long exposure; flickering dark frames point to pulse width and trigger phase; white patches moving with attitude mean stray light or glare, where tilting the head beats dimming.

<a id="english-section-10"></a>

## Conditions and boundaries

Open, closed, low and high speed all need strobe and high rate, differently. Open sections shake light strongly, so short pulses help; closed sections reflect, so head angle and shading outweigh brightness; at low speed, high rate keeps small trim sharp; at high speed, the rate must follow wing vibration. Boundaries: a short pulse suppresses only stray light inside exposure; occlusion and dead corners need layout; weak light at high rate forces blur or noise; deformation beyond set depth stays soft.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Set condition and exposure

Estimate frame rate, exposure and field from wind speed, attitude cadence and wing deformation speed.

### 2. Choose lens and heads

Pick a fixed-focus lens by model size and distance, and aim heads away from lamps and mirror glare.

### 3. Mount strobe and trigger

Place the pulse inside the exposure window, set width and output, share the camera trigger, check brightness.

### 4. Trial capture and tune

Capture short runs without and with flow; check smear, brightness jumps and white-out, then tune each item.

### 5. Capture and review

Capture each attitude in batches, review brightness and edge sharpness, mark abnormal frames and re-capture.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC's optical setup keeps fixed-wing tunnel frames sharp and comparable: high frame rate freezes trim and small wing deformation; the fixed-focus lens holds low distortion and enough depth; pulsed strobe fills light at exposure and suppresses stray light and flow shadows. Conditions: strobe pulses sync with exposure; illumination gives usable contrast at short exposure; field and depth cover the model. Boundaries: strobe cannot remove occlusion or dead corners; high rate cuts light per frame, forcing blur or noise; strobe and capture out of phase destabilise images. For quasi-static angles with steady light, the setup is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Why triggered pulses instead of steady light?

Steady light exposes long but cannot hold back frame-to-frame shadow ripple; triggered pulses cut exposure so light lands in an instant and frames compare.

### Is a higher frame rate always better?

No. Higher rate means less light per frame, and weak light forces gain that lets noise bury small deformation. Use the rate the cadence needs.

### Strong strobe output, so why is the image dark?

Check whether the pulse is too narrow or misses exposure, then aperture and gain. High output is not enough light per frame; timing comes first.

<a id="english-section-14"></a>

## Conclusion

Strobe and high rate solve two sides of one problem: one freezes trim and small wing deformation, the other keeps stray light and flow shadows outside the effective exposure. High rate handles time, the fixed-focus lens handles space, pulsed strobe handles light, and triggering locks all three. Ask whether exposure can run long, ambient light is steady, and single frames are usable; if so, do not lengthen the list.

<a id="english-section-15"></a>

## References

[Fixed-wing wind tunnel three-axis attitude DIC measurement](https://www.xtop3d.com/faqdetail/fdgdycl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
