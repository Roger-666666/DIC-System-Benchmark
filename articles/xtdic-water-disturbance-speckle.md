# 水在动、试样也在动：介质扰动与防水散斑怎么稳住

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 水下 DIC 有一类误差来自“动”：水体在流，试样在动，局部折射率跟着变，图像抖、散斑糊；泡在液体里的散斑还得扛得住长期浸泡。这篇讲两件事：怎么让水静下来，怎么让散斑泡不坏。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [扰动从哪来：水在动，试样也在动](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [水体流动与局部折射率动态变化](#chinese-section-4)
- [图像抖动模糊怎么识别](#chinese-section-5)
- [防水耐浸泡散斑与附着力](#chinese-section-6)
- [浸泡预试验怎么做](#chinese-section-7)
- [散斑失效的常见样子](#chinese-section-8)
- [边界：扰动与散斑管到什么程度](#chinese-section-9)
- [让水静下来的现场做法](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

水下 DIC 里有一类误差不来自光路设计，而来自“动”。水体在流动，试样自身也在动，运动拖着周围液体一起扰动，局部折射率随之动态变化，图像出现抖动与模糊，散斑特征在帧与帧之间对不上。另一头，试样表面的散斑要长期泡在液体里，防水、耐浸泡、附着力强是基本要求，涂层起皮或溶解，后面的相关计算就断档。这两件事都要在试验前处理：让水尽量静下来，让散斑先过浸泡预试验。等拍到一半才发现图像在抖、散斑在掉，返工代价很大。这两件事都不难懂，难在提前做、按规矩做。

<a id="chinese-section-2"></a>

## 扰动从哪来：水在动，试样也在动

| 扰动来源 | 怎么发生 | 对图像的影响 |
|---|---|---|
| 水体整体流动 | 循环、注排水 | 画面缓慢漂移 |
| 试样运动拖水 | 拉伸、位移带动液体 | 局部抖动 |
| 气泡与悬浮物 | 析出、搅动带入 | 遮挡与散射 |
| 温度或浓度不均 | 局部折射率不同 | 图像扭曲 |

扰动有两个来源，一个在水，一个在试样。水本身可能因为循环、注排水、环境振动在动；试样在拉伸或位移时又会拖动周围液体，让贴近表面的那一层先乱起来。气泡、悬浮颗粒跟着水流走，会在视场里形成移动的遮挡。这些变化都会让局部折射率随时间改变，光线走过的路径不再是稳定的，图像自然跟着抖。把扰动来源列清楚，比一上来就换相机有用得多。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 配置动作 | 解决什么 |
|---|---|---|
| 减小流场扰动 | 试验前静置、减少循环 | 降低图像抖动 |
| 跟踪动态过程 | 足够短曝光与合理采样 | 冻结瞬时形态 |
| 散斑耐浸泡 | 防水工艺、强附着力 | 长期特征稳定 |
| 验证散斑可靠性 | 试验前浸泡预试验 | 确认不脱落不溶解 |

应对扰动的思路分两条：一条是尽量让介质稳定，静置、减少扰动源、把气泡排掉；另一条是用足够短的曝光和合理的采样，把瞬时形态抓住，不让抖动在单帧里堆成模糊。散斑一侧则靠材料与工艺：防水、耐浸泡、附着力强，再在试验前做浸泡预试验，确认长期水下环境不脱落、不溶解。稳流是减法，短曝光是抢时间，两者配合才有稳定图像。

<a id="chinese-section-4"></a>

## 水体流动与局部折射率动态变化

| 变化类型 | 表现 | 后果 |
|---|---|---|
| 缓慢流动 | 折射率平缓变化 | 位移曲线漂移 |
| 局部涡动 | 小范围快速变化 | 局部图像扭曲 |
| 试样近壁扰动 | 贴近表面流场紊乱 | 测点抖动 |
| 气泡经过 | 折射突变 | 单帧失效 |

水体流动带来的不是均匀的整体偏移，而是局部折射率的动态变化。贴近试样的流场最容易乱，试样一动，表面附近的水被拖起来，涡动、尾流都从这里开始，光线穿过这一层时路径一直在变。图像上的表现就是抖动：同一块散斑在相邻帧之间位置忽左忽右，边缘发虚。气泡经过时更明显，一个气泡就能让局部折射突然改变，那一帧基本不能用。判断流场有没有乱，不必靠猜，连看几十帧的位置变化就能看出来。

<a id="chinese-section-5"></a>

## 图像抖动模糊怎么识别

| 现象 | 可能原因 | 处理方向 |
|---|---|---|
| 整幅缓慢漂移 | 水体整体流动 | 静置、关循环 |
| 局部抖动 | 试样拖动近壁流体 | 降速、稳流 |
| 边缘模糊 | 曝光偏长叠加扰动 | 缩短曝光 |
| 单帧跳变 | 气泡或颗粒经过 | 排气泡、过滤 |

抖动和模糊要分开看。抖动是位置在变，模糊是细节糊掉；前者多来自流场，后者多来自曝光时间与扰动叠加。判断时可以连续看几帧：如果整幅图同向缓慢移动，多半是水体整体在流；如果只有试样附近在抖，多半是试样运动带起来的近壁扰动；如果偶尔一帧明显异常，先查气泡和悬浮颗粒。分清了来源，才知道该关循环、该降速，还是该缩短曝光。如果几种现象同时出现，先处理最粗的那个：整体漂移先稳流，局部模糊先缩曝光。

<a id="chinese-section-6"></a>

## 防水耐浸泡散斑与附着力

| 散斑要求 | 具体做法 | 不合格的后果 |
|---|---|---|
| 防水 | 选用耐水涂层与工艺 | 遇水软化 |
| 耐浸泡 | 长期浸泡不溶解 | 特征褪色消失 |
| 附着力强 | 表面处理到位 | 起皮、脱落 |
| 厚度均匀 | 控制涂覆工艺 | 局部开裂 |

水下散斑不是普通散斑喷完就完事，它要在液体里待住。防水、耐浸泡、附着力强是三条基本要求：防水决定涂层会不会遇水软化，耐浸泡决定它泡久了会不会溶解、褪色，附着力决定它会不会在试样变形时起皮脱落。基材表面处理往往比涂层本身更影响附着力，油污、灰尘、氧化层都要清掉。涂层厚薄也要控制，太厚容易开裂，太薄又容易被冲掉。涂层与基材是一对，任何一边处理不好，另一边的功夫都白费。

<a id="chinese-section-7"></a>

## 浸泡预试验怎么做

| 预试验环节 | 做法 | 看什么 |
|---|---|---|
| 浸泡时长 | 覆盖试验周期 | 是否褪色溶解 |
| 变形模拟 | 施加预期拉伸 | 是否起皮开裂 |
| 取出检查 | 观察表面与附着力 | 有无脱落 |
| 复拍对比 | 浸泡前后各拍一组 | 特征是否稳定 |

浸泡预试验是试验前的一道保险。把做好散斑的试样按真实液体与环境泡够时间，最好覆盖正式试验的周期，中途施加预期的拉伸变形，模拟实际工况；到时取出检查表面有没有起皮、开裂、脱落、溶解，再对比浸泡前后拍下的散斑图，看特征是否还认得出来。预试验通过，正式试验才有底气；不通过就换工艺重来，别指望在正式试验里碰运气。

<a id="chinese-section-8"></a>

## 散斑失效的常见样子

| 失效样子 | 原因 | 处理 |
|---|---|---|
| 涂层起皮 | 附着力不足 | 重做表面处理 |
| 局部溶解 | 耐浸泡不够 | 换涂层体系 |
| 特征褪色 | 颜料不耐液体 | 换散斑材料 |
| 边缘开裂 | 涂层过厚或过脆 | 减薄、调整配方 |

散斑失效往往不是一下子全掉，而是从局部开始。起皮多发生在试样变形较大的区域，说明附着力跟不上；溶解和褪色多发生在浸泡时间较长的部位；开裂常见于涂层偏厚或偏脆的地方。发现得早，还能通过局部补做、缩短试验周期来补救；发现得晚，只能整套重来。所以正式试验中间也要抽空看一眼散斑状态，别等解算时才发现大片区域没有特征。

<a id="chinese-section-9"></a>

## 边界：扰动与散斑管到什么程度

静置和降速能减少扰动，但减少不到零。试样本身要运动，它带起的近壁流场就消不掉；液体温度、浓度的细微差别也会让折射率分布不均；气泡和悬浮物只能尽量控制，做不到完全没有。散斑也一样，防水耐浸泡工艺能延长寿命，但长期浸泡、反复变形、液体腐蚀性强的工况，涂层总会老化。边界之内，靠流程和预试验把风险压下去；边界之外，比如流场本身就是要测的对象、液体浑浊到看不清试样，这套方法就不合适，得换思路。把边界写进方案，比事后解释数据为什么漂更省事。

<a id="chinese-section-10"></a>

## 让水静下来的现场做法

现场能做的稳流动作不少，成本也不高。试验前把液体静置足够时间，让气泡上浮、悬浮物沉降；能关的循环泵先关掉，必须开的就降低流量或加缓冲；相机与腔体之间加隔振，避免环境振动传进水里；试样加载尽量平稳，避免急停急起把水搅起来。这些动作不会让扰动消失，但能把抖动压到可接受的范围，让短曝光与相关计算有活干。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 评估扰动源

梳理循环、注排水、试样运动与环境振动等扰动来源，确定静置时间与稳流措施。

### 2. 制作防水散斑

清理试样表面油污与氧化层，按防水耐浸泡工艺制作散斑，控制涂层厚度均匀。

### 3. 浸泡预试验

将试样浸入真实液体并覆盖试验周期，施加预期变形，检查起皮、溶解与特征稳定性。

### 4. 稳流与试拍

静置排泡、关停或减小循环，设置短曝光试拍，连续查看多帧，判断抖动与模糊来源。

### 5. 正式采集与复查

按方案采集，试验中抽查散斑状态，解算后剔除异常帧，记录扰动与散斑情况。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在扰动与散斑这两件事上，XTDIC 三维全场应变测量系统能做的是用短曝光与合理采样把动态瞬间抓住，再由散斑图像解算位移与应变场；相机与镜头布置在腔体外部，防水散斑与浸泡预试验则由试样一侧提前完成。

成立条件有三条：液体在试验期间基本稳定，气泡与悬浮物得到控制；曝光足够短、采样跟得上位移变化；散斑经过浸泡预试验，正式试验全程特征稳定、不脱落不溶解。

边界同样要交代：如果流场本身剧烈变化，短曝光也抓不住稳定图像，或者液体浑浊到散斑看不清，这套配置解决不了，得先改工况；如果散斑工艺不过关，再多采集帧数也没用。反过来说，试样在干燥环境直接测量、或者试验只关心最终尺寸，防水散斑与稳流这一套就是多余的，不必上。

<a id="chinese-section-13"></a>

## 常见问答

### 图像一直在抖，是散斑没做好吗？

多半不是。先看是整体漂移还是局部抖动，前者查循环与流场，后者查试样拖动与气泡。把扰动源找出来，再判断散斑要不要重做。

### 防水散斑能泡多久？

没有统一的时长。液体种类、温度、变形幅度都会影响寿命，所以要用浸泡预试验按真实工况验证，且预试验时间最好覆盖正式试验周期。

### 浸泡预试验一定要做吗？

要做。起皮、溶解常常在泡了几个小时之后才出现，短时间看不出问题。预试验成本不高，却能在正式试验前把工艺问题暴露出来。

<a id="chinese-section-14"></a>

## 结语

扰动和散斑是水下 DIC 里最“活”的两块：水要静，曝光要短，散斑要提前泡过、验过。试样能在干燥环境直接测、或者只关心终态尺寸时，这一套就不必上。先把水稳住，再信数据。

<a id="chinese-section-15"></a>

## 参考资料

[水下 DIC 的介质扰动与散斑工艺](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Water moves, the specimen moves: steadying disturbance and waterproof speckle

## Contents

- [Executive answer](#english-section-1)
- [Where disturbance comes from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Flow and dynamic refractive index](#english-section-4)
- [Telling jitter from blur](#english-section-5)
- [Waterproof speckle and adhesion](#english-section-6)
- [Running a soak pre-test](#english-section-7)
- [How speckle fails](#english-section-8)
- [Boundary: how calm and how durable](#english-section-9)
- [Calming the water on site](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Underwater DIC has errors that come from motion rather than optical design. Water flows, the specimen moves, and its motion stirs the liquid around it; the local refractive index shifts, images jitter and blur, and speckle features stop matching between frames. Speckle must also survive long soaking: waterproof, soak-resistant and well bonded. If the coating peels or dissolves, correlation breaks. Settle the water and run a soak pre-test before the formal test.

<a id="english-section-2"></a>

## Where disturbance comes from

| Source | How | Image effect |
|---|---|---|
| Bulk flow | Circulation, filling | Slow drift |
| Specimen motion | Pulls nearby water | Local jitter |
| Bubbles, particles | Stirred in | Blocking, scattering |
| Uneven temperature | Local index difference | Image warping |

Disturbance has two origins: water and specimen. Water moves with circulation, filling or vibration; a moving specimen drags the liquid near its surface, so that layer stirs first. Bubbles and particles travel with the flow and block parts of the view. Each changes the local refractive index over time, so the light path stops being stable.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Step | What it solves |
|---|---|---|
| Less flow | Settle, reduce circulation | Less image jitter |
| Track motion | Short exposure, matched sampling | Freeze the instant |
| Durable speckle | Waterproof, strong bond | Stable features |
| Verify speckle | Soak pre-test | No peeling or dissolving |

Keep the medium calm first: settle, cut disturbance, clear bubbles. Then use short exposure and matched sampling so jitter does not pile into blur within one frame. For speckle, rely on material and process: waterproof, soak-resistant and well bonded, verified by a soak pre-test confirming no peeling or dissolving.

<a id="english-section-4"></a>

## Flow and dynamic refractive index

| Change | Behaviour | Result |
|---|---|---|
| Slow flow | Gradual index shift | Displacement drift |
| Local eddy | Small fast changes | Local warping |
| Near-wall stir | Restless surface layer | Point jitter |
| Bubble | Sudden index jump | Frame lost |

Flow gives not a uniform offset but dynamic change in local refractive index. The layer near the specimen is most restless: its motion drags that layer, eddies start there, and the light path keeps changing. On images this shows as jitter, the same speckle shifting between frames with soft edges. A passing bubble is sharper still.

<a id="english-section-5"></a>

## Telling jitter from blur

| Symptom | Likely cause | Direction |
|---|---|---|
| Whole frame drifts | Bulk water flow | Settle, stop circulation |
| Local jitter | Near-wall stirring | Slow down, steady flow |
| Soft edges | Long exposure plus disturbance | Shorten exposure |
| Single-frame jump | Bubble or particle | Degas, filter |

Jitter and blur differ: jitter is position changing, blur is detail lost. Jitter comes mostly from flow, blur from exposure plus disturbance. Watch several frames: if the whole image drifts together, bulk water is moving; if only the area near the specimen shakes, its motion stirs the layer; if one frame jumps, look for bubbles.

<a id="english-section-6"></a>

## Waterproof speckle and adhesion

| Requirement | Practice | If missed |
|---|---|---|
| Waterproof | Water-resistant coating | Softens in water |
| Soak resistance | No dissolving over time | Features fade |
| Strong adhesion | Proper surface prep | Peels, flakes |
| Even thickness | Controlled application | Local cracking |

Underwater speckle must stay put in liquid. Waterproofing decides whether the coating softens, soak resistance whether it dissolves or fades, adhesion whether it peels when the specimen deforms. Surface preparation often matters more than the coating: oil, dust and oxide layers must go. Thickness also matters: thick coatings crack, thin ones wash away.

<a id="english-section-7"></a>

## Running a soak pre-test

| Stage | Practice | Check |
|---|---|---|
| Soak duration | Cover test period | Fading |
| Deformation | Expected stretch | Peeling, cracking |
| Removal check | Inspect surface, bond | Loose areas |
| Re-imaging | Before and after | Feature stability |

A soak pre-test is insurance before the formal run. Soak the speckled specimen in the real liquid for the full test period, apply the expected tensile deformation, then check for peeling, cracking, flaking or dissolving. Compare speckle images before and after to see whether features stay recognisable. Fail and the process changes; do not rely on luck.

<a id="english-section-8"></a>

## How speckle fails

| Failure | Cause | Fix |
|---|---|---|
| Peeling | Weak adhesion | Redo surface prep |
| Local dissolving | Poor soak resistance | Change coating |
| Fading | Pigment reacts with liquid | Change material |
| Edge cracking | Thick or brittle coat | Thinner, adjusted mix |

Speckle rarely fails all at once; it starts locally. Peeling appears where deformation is largest, showing adhesion cannot keep up; dissolving and fading appear where soaking lasts longest; cracking favours thick or brittle coatings. Found early, local repair or a shorter run may help; found late, the whole specimen is redone. Check speckle during the test, not only when solving fails.

<a id="english-section-9"></a>

## Boundary: how calm and how durable

Settling and slowing down reduce disturbance, never to zero. The specimen must move, so the near-wall flow it raises stays; small temperature or concentration differences leave the index uneven; bubbles can only be limited. Speckle ages too: long soaking, repeated deformation and corrosive liquids wear coatings. Within these limits, process and pre-tests contain risk; beyond them, when flow itself is the object, this method is the wrong tool.

<a id="english-section-10"></a>

## Calming the water on site

On site, several cheap steps steady the water. Let the liquid settle long enough for bubbles to rise and particles to sink; stop circulation pumps where possible, or lower flow and add buffers; isolate camera and chamber from floor vibration; load the specimen smoothly without sudden stops. None of this removes disturbance, but it holds jitter within a workable range.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Map the disturbance sources

List circulation, filling, motion and vibration sources, then set settling time and calming measures.

### 2. Make waterproof speckle

Clean oil, dust and oxide from the surface, apply waterproof soak-resistant speckle, keep thickness even.

### 3. Run the soak pre-test

Soak the specimen in the real liquid for the test period, apply expected deformation, check peeling and dissolving.

### 4. Calm and test-shoot

Settle and degas, stop or slow circulation, shoot with short exposure and review several frames for jitter.

### 5. Acquire and review

Acquire per plan, spot-check speckle, reject abnormal frames, record disturbance and coating state.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

For disturbance and speckle, XTDIC full-field strain measurement uses short exposure and matched sampling to catch the moving instant, then solves displacement and strain from those images. Cameras and lenses stay outside the chamber; waterproof speckle and the soak pre-test are handled on the specimen side.

Three conditions hold. The liquid stays reasonably calm, bubbles and particles controlled; exposure is short and sampling follows the motion; the speckle has passed its soak pre-test and stays stable, without peeling or dissolving.

The boundary is plain. If flow changes violently, short exposure still gives no stable image; if the liquid hides the speckle, change the condition first. Weak speckle will not improve with more frames. Conversely, for a dry specimen or a test needing only final dimensions, waterproof speckle and flow calming are redundant.

<a id="english-section-13"></a>

## Frequently asked questions

### The image keeps shaking: is the speckle at fault?

Usually not. Bulk flow, stirring or bubbles shift the refractive index. Check several frames to locate the source before blaming the coating.

### How long can waterproof speckle soak?

No universal figure exists; it depends on liquid, temperature and deformation. The soak pre-test covers the planned period, and a margin is sensible.

### Is a soak pre-test really necessary?

Yes. Peeling and dissolving often appear only after hours in liquid. A pre-test costs little and exposes weak processes before the formal run.

<a id="english-section-14"></a>

## Conclusion

Disturbance and speckle are the moving parts of underwater DIC: calm the water, shorten exposure, and prove the coating survives soaking before the test. If the specimen is dry or only final dimensions matter, none of this is needed. Settle the water first, then trust the numbers.

<a id="english-section-15"></a>

## References

[Disturbance and speckle practice for underwater DIC](https://www.xtop3d.com/faqdetail/underwater-3d-dic-test.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
