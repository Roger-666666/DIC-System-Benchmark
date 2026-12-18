# 相机自己在抖：风洞测量中的硬件抗振、动态定位与外参实时修正

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 风洞里相机抖动不是小毛病，它改的是外参，最后都会落到姿态角和变形上。这篇把抗振拆成硬件、静止基准、外参修正三层，讲清各自对付哪种振动、怎么配、什么时候开始不够用。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [振动从哪来](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [第一层：支架与减振装置](#chinese-section-4)
- [第二层：静止标记点作空间基准](#chinese-section-5)
- [第三层：共轭检测与外参动态修正](#chinese-section-6)
- [三层各管什么](#chinese-section-7)
- [怎么判断抗振有没有生效](#chinese-section-8)
- [现场次序：先机械，再基准](#chinese-section-9)
- [边界：抗振压不住的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

风洞试验段里，强气流冲击与设备共振会让测量相机无规则抖动。相机一晃，外部参数跟着变，姿态角与全场变形都会引入误差，而且误差带随机性，多测几遍不一定平均得掉。抗振要按三层做：硬件上把相机固定支架做成高强度铝合金或碳纤维结构、配定制减振装置，削弱机械扰动；软件上在试验段内完全静止的刚性构件表面贴标记点作空间基准，全程不间断识别固定点，实时校准相机位置；针对相机组随垂尾摆动产生的整体位移，每组相机再配一台动态定位相机，采机背参考区标志点，用空间后方交汇理论动态更新外参。三层分别对付微振、随机晃动与结构性位移。

<a id="chinese-section-2"></a>

## 振动从哪来

| 振动来源 | 怎么出现 | 对相机的影响 |
|---|---|---|
| 强气流冲击 | 高速气流持续作用 | 支架与相机高频微振 |
| 设备共振 | 风洞运行与支撑结构耦合 | 相机无规则抖动 |
| 垂尾摆动 | 相机组随结构一起位移 | 外参整体偏移 |
| 减振不足 | 残余机械扰动传进相机 | 图像与基准漂移 |

几种来源混在一起，性质却不同。气流冲击与设备共振作用在相机自身，让外参随时间随机变化；垂尾摆动作用在整组相机上，位移更有方向性；减振不足只是把前两种放大。分开看，才知道哪一层该出手，也才不至于用软件去补硬件的短板。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 落到结果上 |
|---|---|---|
| 削弱机械振动 | 高强度铝合金或碳纤维支架、定制减振装置 | 相机本体更稳 |
| 抵消随机晃动 | 静止刚性构件标记点、实时识别 | 相机位置持续校准 |
| 修正整体位移 | 每组一台动态定位相机、机背标志点 | 外参动态更新 |
| 姿态角与变形解算 | 坐标映射与全场解算 | 稳定的角度与变形 |
| 大模型分布式布点 | 多台相机与控制箱级联 | 各机位同步修正 |

配置顺序对应三层。支架与减振是前提，振幅压不下来，后面再准的校准也是在噪声里做；静止标记点是参照，相机位置变化要有一个不动的东西可比；动态定位相机给整组外参兜底，专门对付相机组整体位移。三样都到位，输出才稳。

<a id="chinese-section-4"></a>

## 第一层：支架与减振装置

| 做法 | 具体要求 | 作用 |
|---|---|---|
| 支架材料 | 高强度铝合金或碳纤维 | 提高刚度，减小振幅 |
| 连接方式 | 与试验段刚性构件固连 | 避免引入柔性环节 |
| 减振装置 | 定制相机减振装置 | 削弱气流冲击的扰动 |
| 复核 | 静态与吹风对比 | 确认残余抖动可接受 |

支架的思路是用刚度换位移：材料刚度越高，同样的气流冲击下相机振幅越小。碳纤维与高强度铝合金怎么选，看安装条件与结构形态；连接处同样关键，支架再硬，中间多一个柔性转接，刚度就白加了。减振装置不是把相机悬空，而是在支架与相机之间加一层可控的衰减环节，让高频扰动先被削掉一部分。刚度与减振要配合，只做一项，效果有限。

<a id="chinese-section-5"></a>

## 第二层：静止标记点作空间基准

| 要点 | 做法 | 为什么 |
|---|---|---|
| 贴点位置 | 试验段内完全静止不动的刚性构件 | 自身不随模型振动 |
| 点属性 | 标记点 | 便于连续识别 |
| 识别方式 | 软件全程不间断识别固定点 | 得到相机位置变化量 |
| 使用方式 | 实时校准相机位置 | 抵消晃动偏差 |

第二层换了个参照系：相机在动，世界不能跟着动。试验段里总有一些完全静止不动的刚性构件，在它们表面粘贴标记点，这些点就是空间基准。软件全程不间断识别固定点，算出相机相对基准的位置变化，实时校准相机位置，把随机晃动带来的偏差抵消掉。这一层对付的是随机晃动，前提是这些点始终在视场里、不被支架与线缆挡住。

<a id="chinese-section-6"></a>

## 第三层：共轭检测与外参动态修正

| 环节 | 做法 | 目的 |
|---|---|---|
| 识别对象 | 相机组随垂尾摆动产生的位移 | 找到外参失效的根源 |
| 动态定位相机 | 每组配一台，采机背参考区标志点 | 单独跟踪机背位置 |
| 解算理论 | 空间后方交汇理论 | 求更新后的外参 |
| 更新方式 | 动态更新整套相机组外参 | 适配分布式多机位测试 |

第三层解决最容易漏掉的一种：相机组本身的刚体位移。试验中相机组会跟随垂尾摆动产生位移，而交汇测量依赖精准的外参，外参不动，交汇出来的点就全偏了。做法是每组相机配一台专门用于动态定位的相机，采集机背参考区域标志点，依托空间后方交汇理论动态更新整套相机组外参。按组配置、按组更新，这一层也适配分布式多机位的测试布局。

<a id="chinese-section-7"></a>

## 三层各管什么

| 层级 | 对付的问题 | 时间尺度 | 失效条件 |
|---|---|---|---|
| 硬件抗振 | 支架与相机的机械振动 | 高频微振 | 共振频段避不开 |
| 软件动态定位 | 相机位置随机变化 | 慢变晃动 | 静止基准不可见 |
| 外参动态修正 | 相机组整体位移 | 结构性漂移 | 定位相机看不到机背 |

三层不是替代关系。硬件管物理振幅，决定相机抖得多厉害；动态定位管位置漂移，决定单台相机的位置读数准不准；外参修正管整组位移，决定多台相机之间的相对关系还成不成立。实际吹风时三层同时工作，任何一层失效，输出里都会出现特征相近的误差，所以排查时要按层对号。

<a id="chinese-section-8"></a>

## 怎么判断抗振有没有生效

| 观察项 | 怎么看 | 说明什么 |
|---|---|---|
| 静止点残差 | 固定标记点解算位置的波动 | 残余晃动水平 |
| 角度序列 | 模型静止时的角度噪声 | 姿态角底噪 |
| 外参漂移 | 更新前后的外参差值 | 相机组是否整体位移 |
| 图像清晰度 | 标记点边缘是否发虚 | 高频抖动是否残留 |

判断抗振有没有生效，不用等全场数据。模型不动、只吹风，看静止标记点在图像里的解算位置波动，就能读出残余晃动有多大。角度序列的底噪与外参漂移量是另外两个直接指标：前者看姿态角还干不干净，后者看相机组有没有整体走位。三个指标一起看，才能分清是支架不够硬，还是基准没跟上。

<a id="chinese-section-9"></a>

## 现场次序：先机械，再基准

次序不能乱。先查支架刚度与连接方式，把明显偏软、偏松的环节换掉；再加减振装置，把高频扰动压下去；接着在静止刚性构件上布标记点，确认视场；最后才启用动态定位相机与外参动态修正。次序颠倒，等于用软件去补硬件的短板，补到最后噪声还在。如果共振频段与风洞运行节奏重合，先改支架；如果静止基准被遮挡，先挪点，而不是加算法。

<a id="chinese-section-10"></a>

## 边界：抗振压不住的部分

三层方案也有边界。它压的是相机自身与相机组外参的误差，模型表面特征点被气流吹掉、视场被遮挡，这层损失换不回来。共振频段与相机工作节奏重合时，减振装置只能削幅、不能消振，得从支架结构上改。静止标记点要是连视场都进不去，动态定位就失去参照，第二层与第三层都无从启动。动态定位相机同样在风里，它本身也得固定牢靠。成本也要算：加相机、加减振、加固定点，都是为姿态角与变形的可信度付的账，试验规模小、工况稳态时，这笔账未必划算。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 排查振动来源与频段

对照强气流、设备共振与结构摆动，找出主要频段与作用对象。

### 2. 做支架与减振

用高强度铝合金或碳纤维支架固连试验段，加装定制减振装置并复核。

### 3. 布静止标记点

在试验段内静止刚性构件表面贴标记点，确认全程在视场内。

### 4. 装动态定位相机

每组配一台动态定位相机对准机背参考区，标定并接通外参更新。

### 5. 吹风复核残余抖动

模型静止吹风，检查静止点残差、角度底噪与外参漂移。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

在振动环境里读数，XTDIC 的价值不在于把相机变稳，而在于给出一套能逐层复核的基准：高强度铝合金或碳纤维支架配定制减振装置压机械扰动，静止刚性构件标记点作空间基准、软件实时校准相机位置，动态定位相机采机背标志点并按空间后方交汇理论动态更新外参。成立条件有三条：支架与减振把振幅压到可接受范围，静止基准点全程可见，动态定位相机能稳定看到机背参考区。

边界落在三处：模型静止、只吹一次稳态风，姿态角靠现成编码器就能读，这套三层抗振配置属于不必要；试验段里找不到可用于静止基准的刚性构件时，第二层与第三层都落不了地，再硬的支架也只剩第一层；共振频段与相机节拍重合又改不了结构，参数表解决不了。

<a id="chinese-section-13"></a>

## 常见问答

### 相机抖了，调高帧率能不能把抖动平均掉？

平均只对零均值、样本足够的随机噪声有效。相机抖动改变的是外参，映射到角度上带系统性成分，多拍并不能把它平均掉。三层抗振做的是把抖动本身压小，而不是事后靠帧数凑。

### 静止标记点贴在哪、贴多少才够？

贴在试验段内完全静止的刚性构件表面，要能被相机全程看到，不被支架、线缆遮住。数量以能稳定定出相机位置变化为准，视场边缘可以多留几个作备份。

### 相机组跟着垂尾一起摆，静态标定的外参还能用吗？

静态外参对应标定那一刻的相机位置，组体一摆就失效。这时要靠每组配的动态定位相机采集机背参考区标志点，用空间后方交汇理论动态更新整套外参。

<a id="chinese-section-14"></a>

## 结语

风洞里最容易被忽略的误差源，是测量系统自己的镜头在抖。把它拆成机械振动、随机晃动与整组位移三类，再分别用支架减振、静止基准与外参动态修正去接，姿态角与变形才有干净可言。要不要全上三层，先问振动多大、相机组会不会整体摆、试验段里有没有能贴静止点的刚性构件。答案清楚，配置自然能减。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When the camera shakes: hardware damping, dynamic positioning and live parameter updates in tunnel tests

## Contents

- [Executive answer](#english-section-1)
- [Where vibration comes from](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Layer one: mounts and dampers](#english-section-4)
- [Layer two: static markers as datum](#english-section-5)
- [Layer three: conjugate checking and parameter updates](#english-section-6)
- [What each layer handles](#english-section-7)
- [How to tell damping works](#english-section-8)
- [Field order: mechanics before reference](#english-section-9)
- [Boundaries: what damping cannot fix](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Strong airflow and equipment resonance shake measurement cameras randomly. A shifting camera changes external parameters, injecting error into attitude angles and deformation, and the error is random enough that repeated runs do not average it out. The answer has three layers: high-strength aluminium or carbon fibre mounts with custom dampers, static markers on rigid parts calibrated live, and one positioning camera per group reading markers on the back area and updating parameters by bundle adjustment.

<a id="english-section-2"></a>

## Where vibration comes from

| Source | How it appears | Effect on cameras |
|---|---|---|
| Strong airflow | Sustained high-speed flow | High-frequency micro-vibration |
| Equipment resonance | Tunnel coupled to supports | Random camera shake |
| Tail swing | Camera group shifts with structure | Overall parameter offset |
| Weak damping | Residual disturbance enters camera | Image and datum drift |

The sources differ in nature. Airflow and resonance act on the camera itself, making parameters vary randomly; tail swing moves the whole group with direction; weak damping amplifies both. Told apart, each layer knows its target.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Cut mechanical vibration | Aluminium or carbon fibre mounts, dampers | Steadier camera body |
| Offset random shake | Markers on static rigid parts, live tracking | Continuous position calibration |
| Correct group shift | One positioning camera per group | Live parameter updates |
| Angle and deformation | Frame mapping and solving | Stable output |
| Distributed stations | More cameras, cascaded control units | Synchronous correction |

Configuration follows the layers. Mounts and dampers come first; static markers give camera position a fixed reference; positioning cameras backstop group parameters. Together they hold output steady.

<a id="english-section-4"></a>

## Layer one: mounts and dampers

| Practice | Requirement | Purpose |
|---|---|---|
| Mount material | Aluminium or carbon fibre | Higher stiffness, lower amplitude |
| Connection | Bolted to rigid section parts | No flexible joint |
| Damping | Custom camera dampers | Cut airflow disturbance |
| Review | Static versus flow-on | Acceptable residual shake |

Mounts trade stiffness for displacement: stiffer material means smaller amplitude under the same airflow. The joint matters as much, since one flexible adapter wastes the stiffness. A damper adds a controlled attenuation stage so high-frequency disturbance is cut before reaching the camera; either alone does little.

<a id="english-section-5"></a>

## Layer two: static markers as datum

| Point | Practice | Why |
|---|---|---|
| Location | Fully static rigid parts in section | They do not move with model |
| Type | Markers | Easy to identify continuously |
| Tracking | Software identifies fixed points non-stop | Yields camera position change |
| Use | Calibrate camera position live | Offset shake error |

The second layer changes the reference: the camera moves, the world must not. Rigid parts that stay completely still carry markers, identified continuously to compute how the camera shifted and calibrate position live. Random shake is handled here, provided points stay visible.

<a id="english-section-6"></a>

## Layer three: conjugate checking and parameter updates

| Step | Practice | Purpose |
|---|---|---|
| Target | Group shift from tail swing | Find why parameters fail |
| Positioning camera | One per group, reads back markers | Track back area separately |
| Theory | Spatial bundle adjustment | Solve updated parameters |
| Update | Refresh whole-group parameters live | Suit distributed stations |

The third layer covers group motion, the easiest to miss. Camera groups swing with the tail, while intersection relies on accurate external parameters; frozen parameters put every reconstructed point off. Each group gets a positioning camera reading back markers, and bundle adjustment refreshes the set, which suits distributed stations.

<a id="english-section-7"></a>

## What each layer handles

| Layer | Problem | Time scale | Fails when |
|---|---|---|---|
| Hardware damping | Mechanical camera vibration | High-frequency shake | Resonance overlaps |
| Software positioning | Random camera drift | Slow wander | Static datum invisible |
| Parameter update | Whole-group shift | Structural drift | Back area unseen |

The layers do not replace each other. Hardware limits physical amplitude; positioning tracks slow drift; parameter updating handles structural shift. All three run during the blow-down, and any failure shows up as error with similar features, so troubleshooting goes layer by layer.

<a id="english-section-8"></a>

## How to tell damping works

| Check | How to read | Meaning |
|---|---|---|
| Static point residual | Fluctuation of fixed markers | Residual shake level |
| Angle series | Angle noise at rest | Attitude noise floor |
| Parameter drift | Difference before and after update | Whole-group shift |
| Image sharpness | Blurred marker edges | Remaining high-frequency shake |

Checking damping needs no full data set. With the model static and flow on, static marker fluctuation reads residual shake; angle noise at rest and parameter drift across updates show whether angles are clean and the group stayed put.

<a id="english-section-9"></a>

## Field order: mechanics before reference

Order matters. Check mount stiffness and joints first and replace soft or loose links, add dampers to cut high-frequency disturbance, place markers on static rigid parts and confirm coverage, and only then enable positioning cameras and live parameter updates. Reversing the order asks software to patch hardware. If resonance overlaps the tunnel rhythm, change the mount first; if static markers are blocked, move them first.

<a id="english-section-10"></a>

## Boundaries: what damping cannot fix

Limits exist. The layers suppress camera and parameter error; they cannot recover markers blown off or a blocked field. Dampers cut amplitude but cannot remove resonance matching the camera rhythm, which needs a structural change. Without visible static markers, positioning has no reference and layers two and three cannot start. The positioning camera shakes too, so it needs a firm mount. The cost is real: extra camera, dampers and fixed points, which may not pay off in small steady runs.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Survey vibration sources

Compare airflow, resonance and structural swing to identify dominant bands and targets.

### 2. Build mounts and damping

Clamp aluminium or carbon fibre mounts to the section, fit custom dampers, review.

### 3. Place static markers

Apply markers on static rigid parts inside the section, confirm full visibility.

### 4. Fit positioning cameras

One per group aimed at the back reference area, calibrated with updates enabled.

### 5. Review residual shake

Run flow with the model static, check residuals, angle noise and parameter drift.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In a vibrating section, XTDIC offers a reference checkable layer by layer: aluminium or carbon fibre mounts and dampers cut disturbance, static markers calibrate position live, and a positioning camera updates parameters by bundle adjustment. Conditions: residual amplitude acceptable, static markers visible, positioning camera sees the back area.

Boundaries: for a static model in one steady run, an encoder suffices and the three layers are unnecessary; without static parts, layers two and three cannot start; unavoidable resonance with a fixed mount leaves only layer one.

<a id="english-section-13"></a>

## Frequently asked questions

### Can a higher frame rate average out camera shake?

Averaging only helps zero-mean noise with enough samples. Shake changes external parameters and leaves a systematic part in angles, so more frames do not help; the layers cut the shake.

### Where should static markers go, and how many?

On fully static rigid parts, visible throughout and clear of mounts and cables. Enough to define camera position change steadily.

### The camera group swings with the tail; are static parameters still valid?

Static parameters describe camera position at calibration. Once the group swings they fail; positioning cameras read back markers, and bundle adjustment updates the set live.

<a id="english-section-14"></a>

## Conclusion

The most overlooked error source in a tunnel is the measuring camera's own shake. Split it into mechanical vibration, random wander and whole-group shift, then answer with mounts, static datum and live parameter updates. Before fitting all three layers, ask how strong the vibration is, whether the group swings and whether static rigid parts can carry markers. Clear answers trim the setup.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
