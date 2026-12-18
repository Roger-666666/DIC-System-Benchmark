# 俯仰、偏航、滚转：三个姿态角的正负号与参考基准怎么定

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 同一段风洞数据，两个人读出两种符号，问题多半不在算法，而在基准没写清。这篇把俯仰、偏航、滚转各自的参考面、投影线、转轴与正负约定逐条拆开，再看它们怎么从坐标系映射里出来。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [角度定义为什么容易出歧义](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [俯仰角：以水平面为基准](#chinese-section-4)
- [偏航角：投影线与水平基准轴](#chinese-section-5)
- [滚转角：绕向前轴线相对铅垂面](#chinese-section-6)
- [四种常见错法与符号约定](#chinese-section-7)
- [从坐标系映射里拆出三个角](#chinese-section-8)
- [基准误差怎么传到角度上](#chinese-section-9)
- [边界：定义管不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

俯仰、偏航、滚转在风洞报告里天天出现，真正落到数据上，歧义多半出在基准与符号：同样叫俯仰角，有人拿洞壁当地面，有人拿水平面；同样叫偏航角，有人直接量两条轴线的夹角，有人先投影再量。按本文口径，俯仰角以水平面为参考基准，是机体前后方向轴线与水平面的夹角，抬头为正、低头为负；偏航角是机体轴线投影到水平面上的投影线与世界坐标水平基准轴的夹角，反映朝左或朝右偏转的大小；滚转角以机体向前轴线为转轴，是机体平面相对竖直铅垂面扭转的夹角。三句话把参考面、投影与转轴都写全，后面才谈得上映射与解算。

<a id="chinese-section-2"></a>

## 角度定义为什么容易出歧义

| 容易混的地方 | 一种理解 | 另一种理解 |
|---|---|---|
| 俯仰的参照面 | 水平面 | 洞壁或地板平面 |
| 偏航的夹角 | 两条轴线直接夹角 | 投影到水平面后再量 |
| 滚转的转轴 | 机体向前轴线 | 机身竖直轴 |
| 正负号 | 抬头为正 | 抬头为负 |

这些分歧单看都不大，乘上模型姿态的变化量就麻烦了。基准面选错，俯仰角整体带固定偏置；偏航不做投影，模型抬头时偏航读数跟着动；滚转转轴选错，侧滑时滚转与偏航互相串。试验前把三句话写进方案，比事后争论谁的数据对更省事。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 | 输出 |
|---|---|---|
| 三角度统一基准 | 世界坐标系标定与水平基准 | 共用参照系 |
| 实时角度输出 | 特征点追踪与坐标映射 | 俯仰、偏航、滚转 |
| 符号一致 | 方案阶段写死正负约定 | 跨工况可比数据 |
| 基准可复核 | 标定记录与静态复核 | 可追溯的基准 |
| 旋转件姿态 | 锁相环降频采集 | 螺旋桨姿态角 |
| 变形同步 | 散斑场全场解算 | 配合角度看变形 |

表里最容易被跳过的是符号一致这一项。标定和采集都有工具兜底，符号却只写在人的约定里，换一个班组、换一份报告模板就可能翻过来。把正负约定与角度定义放在同一页方案里，数据交付时连同标定记录一起给，复核才有依据。

<a id="chinese-section-4"></a>

## 俯仰角：以水平面为基准

| 要素 | 约定 | 说明 |
|---|---|---|
| 参考基准 | 水平面 | 来自世界坐标系的水平基准 |
| 被量对象 | 机体前后方向轴线 | 机头所指方向 |
| 角度取法 | 轴线与水平面的夹角 | 向上抬或向下低头 |
| 正负号 | 抬头为正，低头为负 | 试验前写死 |

俯仰角描述模型在纵向平面里的抬头与低头。水平面不是洞壁，也不是支架平台，它由世界坐标系的水平基准确定；被量的轴线取机体前后方向。轴线向上抬，角度为正；向下低头，角度为负。这里最怕两件事：拿洞壁当地面，俯仰整体带偏置；拿局部外形线代替机体轴线，模型一变形读数就飘。

<a id="chinese-section-5"></a>

## 偏航角：投影线与水平基准轴

| 要素 | 约定 | 说明 |
|---|---|---|
| 投影 | 机体轴线投影到水平面上 | 不直接量空间夹角 |
| 基准轴 | 世界坐标水平基准轴 | 与投影线同处水平面 |
| 角度取法 | 投影线与基准轴的夹角 | 反映朝左或朝右偏转 |
| 方向 | 按方案约定左右 | 与航向口径一致 |

偏航角最容易写错的一步是省略投影。模型抬头时轴线本身是斜的，直接拿它与水平基准轴量夹角，读数里就混进了俯仰的成分；投影之后，投影线与基准轴都躺在同一个水平面里，夹角才只反映水平偏转。基准轴同样来自世界坐标系，不能顺手拿试验段里某条边梁代替，否则模型一偏，基准自己先动了。

<a id="chinese-section-6"></a>

## 滚转角：绕向前轴线相对铅垂面

| 要素 | 约定 | 说明 |
|---|---|---|
| 转轴 | 机体向前轴线 | 机身前后方向 |
| 被量平面 | 机体平面 | 机翼所在横向平面 |
| 参考平面 | 竖直铅垂面 | 由水平基准定出垂直方向 |
| 角度取法 | 机体平面相对铅垂面的扭转 | 一侧抬高、一侧压低 |

滚转角看的是机翼一侧抬高、一侧压低。转轴是机体向前轴线，参考面是竖直铅垂面，量的是机体平面相对这个铅垂面的扭转。铅垂面不是独立存在的东西，它由水平基准定出垂直方向；机体平面则由特征点拟合出来。两件事都依赖同一套世界坐标系，基准一歪，滚转跟着偏。

<a id="chinese-section-7"></a>

## 四种常见错法与符号约定

| 错法 | 表现 | 后果 |
|---|---|---|
| 基准面换成洞壁 | 俯仰整体偏置 | 与仿真对不上 |
| 偏航不做投影 | 俯仰变化混进偏航 | 横向稳定性误判 |
| 滚转转轴取错 | 侧滑时偏航与滚转串扰 | 姿态解耦失败 |
| 正负号未约定 | 同一数据两种读法 | 复核争论不休 |

前两种在固定翼试验里最常见，后两种要到机动或大侧滑工况才露头。错法看着是细节，处理起来却都指向同一件事：三个角必须绑定同一套世界坐标系和同一份符号约定。发现数据对不上时，先查基准和符号，再怀疑算法，往往更快找到原因。

<a id="chinese-section-8"></a>

## 从坐标系映射里拆出三个角

| 环节 | 做的事 | 输出 |
|---|---|---|
| 世界坐标系 | 标定水平基准与基准轴 | 全局参照 |
| 模型坐标系 | 由特征点定机体轴线与机体平面 | 局部参照 |
| 坐标映射 | 求模型坐标系到世界坐标系的变换 | 姿态变换关系 |
| 角度提取 | 从变换关系读三个角 | 实时数值 |
| 静态复核 | 与已知安装角对比 | 基准是否正确 |

相机捕捉模型表面特征点，把模型自身坐标系映射到风洞试验的世界坐标系，三个角从同一个姿态变换关系里拆出。映射里既有角度也有位置，角度靠轴向、平面方向定，位置靠点坐标定，互不替代。水平基准标偏，整套变换带偏置，三个角一起偏；特征点贴得偏一侧，局部变形会污染机体轴线与平面。

<a id="chinese-section-9"></a>

## 基准误差怎么传到角度上

| 误差来源 | 影响哪个角 | 表现 |
|---|---|---|
| 水平基准标偏 | 俯仰、滚转 | 整体固定偏置 |
| 基准轴方位偏 | 偏航 | 整体固定偏置 |
| 特征点分布偏一侧 | 三个角 | 对局部变形敏感 |
| 相机抖动 | 三个角 | 高频抖动叠加 |

误差传到角度上有两种形态：整体偏置与随机抖动。前者来自基准，一旦标定完成就固定下来，静态复核能发现；后者来自成像与相机位置，吹风时才出现，要靠支架抗振、静止标记点与动态修正外参去压。两种形态混在一起时，先做静态复核把偏置扣出来，再看动态序列。

<a id="chinese-section-10"></a>

## 边界：定义管不到的部分

定义再清楚，也有管不到的地方。三个角描述的是模型整体的刚体姿态，机翼弯曲、桨叶扭转这类局部变形不在其中，要看变形得靠散斑场。世界坐标系的水平基准靠标定得到，标定自身的误差会整体搬到三个角上，换个说法也改不掉。相机在强气流下抖动，角度序列会叠上高频分量，这属于硬件与动态定位要处理的事。三姿态角也代替不了载荷与角速度，天平、惯导各管一段；符号约定是纸面工作，基准稳定是现场工作，缺一样数据都难用。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 写死定义与正负号

在方案里写明三个角的参考面、投影、转轴与正负约定，并与仿真口径对齐。

### 2. 标定世界坐标系与水平基准

标定水平面与水平基准轴，记录标定结果，作为整套数据的公共参照。

### 3. 布置特征点定义模型坐标系

在机身前后方向与机翼横向平面上贴标记点，让机体轴线与机体平面有稳定代表。

### 4. 采集并映射求解

连续采集图像，求模型坐标系到世界坐标系的变换，输出三个角序列。

### 5. 静态复核基准

用已知安装角或静态姿态复核偏置，确认符号方向，再进入吹风。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把三个角的定义写进方案，往往是 XTDIC 进场前最该做的一件事：系统用相机捕捉模型表面特征点，把模型坐标系映射到世界坐标系，直接输出俯仰、偏航、滚转的实时数值；角度的物理含义是否清楚，决定了这组数值能不能与仿真对上。成立条件有三条：水平基准与基准轴标定可靠，特征点能稳定定出机体轴线与机体平面，符号约定在试验前统一。

边界在于，系统能统一的是基准与符号，改不了模型是不是在动、变形属不属于刚体。只做静态安装角测量，或者只要单轴角度，现成的编码器、惯导更省事，整套全场配置属于不划算；已有天平给出气动载荷、又不关心姿态变化时，DIC 也不必要。

<a id="chinese-section-13"></a>

## 常见问答

### 俯仰角的基准为什么必须是水平面，不能拿洞壁代替？

洞壁与支架平台会随安装、温度与振动变化，自身就不稳定；水平面由世界坐标系的水平基准定出，与模型是否低头无关。基准面换了，俯仰角就带一个说不清的固定偏置，与仿真数据也对不上。

### 偏航角为什么要先把轴线投影到水平面再量？

模型抬头时轴线是斜的，直接量空间夹角会把俯仰混进偏航。投影到水平面后，投影线与世界坐标水平基准轴躺在一个平面里，夹角只反映朝左或朝右偏转。

### 正负号约定不统一，数据会差在哪？

偏差不是随机噪声，而是整段序列符号相反或方向相反。复核时两组人对不上，追根溯源往往只是抬头为正还是为负没写清；约定统一后，同一组原始图像能稳定读出同一个符号。

<a id="chinese-section-14"></a>

## 结语

三个姿态角的难处，不在公式，而在每一句话里省略的那个词：哪个面、哪条线、绕哪根轴、哪边为正。写全这四项，坐标系映射才有意义，标定误差才查得清。至于要不要用 DIC 来读这三个角，先看试验是否真的需要连续、实时的三维姿态；如果只是一个静态安装角，一把角度尺配上现成编码器，可能比一套全场系统更合适。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Pitch, yaw and roll: fixing the signs and reference bases of three attitude angles

## Contents

- [Executive answer](#english-section-1)
- [Why angle definitions cause ambiguity](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Pitch: the horizontal plane as reference](#english-section-4)
- [Yaw: projected line and horizontal axis](#english-section-5)
- [Roll: about the fore-aft axis against the vertical plane](#english-section-6)
- [Four common errors and sign conventions](#english-section-7)
- [Extracting three angles from frame mapping](#english-section-8)
- [How datum error reaches the angles](#english-section-9)
- [Boundaries: what definitions cannot cover](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Pitch, yaw and roll fill every tunnel report, yet ambiguity sits in reference and sign. Here pitch is the fore-aft body axis against the horizontal plane, nose up positive; yaw is the projected axis against the world horizontal axis; roll twists the body plane about the fore-aft axis against the vertical plane. Write all three down, then map and solve.

<a id="english-section-2"></a>

## Why angle definitions cause ambiguity

| Ambiguity | One reading | Another reading |
|---|---|---|
| Pitch reference | Horizontal plane | Wall or floor plane |
| Yaw angle | Direct angle between axes | Measured after projection |
| Roll axis | Fore-aft body axis | Vertical body axis |
| Sign | Nose up positive | Nose up negative |

Each disagreement grows with model motion. A wrong reference offsets pitch; skipping projection leaks pitch into yaw; a wrong roll axis couples roll and yaw. Writing the three sentences before the run beats arguing over data afterwards.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Output |
|---|---|---|
| Shared reference | World frame and horizontal datum | One common frame |
| Live angle output | Feature tracking and mapping | Pitch, yaw, roll |
| Sign consistency | Fixed convention in the plan | Comparable runs |
| Reviewable datum | Calibration records, static check | Traceable reference |
| Rotor attitude | Phase-locked derated capture | Propeller angles |
| Deformation sync | Speckle full-field solving | Angles plus deformation |

Signs are the easiest row to skip. Calibration has tools behind it, while signs live in human agreement and flip with a new shift. Keep convention and definitions on one page, and deliver them with the calibration records.

<a id="english-section-4"></a>

## Pitch: the horizontal plane as reference

| Element | Convention | Note |
|---|---|---|
| Reference | Horizontal plane | From the world horizontal datum |
| Measured object | Fore-aft body axis | Direction the nose points |
| Angle | Axis against horizontal plane | Up or down |
| Sign | Nose up positive, down negative | Fixed before the run |

Pitch is the nose lifting or dropping in the longitudinal plane. The horizontal plane comes from the world datum, not the wall; the axis is the fore-aft body axis; nose up is positive. A wall reference adds offset, and a local shape line lets deformation move the reading.

<a id="english-section-5"></a>

## Yaw: projected line and horizontal axis

| Element | Convention | Note |
|---|---|---|
| Projection | Body axis projected onto horizontal plane | No direct spatial angle |
| Reference axis | World horizontal reference axis | Same plane as the projection |
| Angle | Projection against reference axis | Left or right deflection |
| Direction | Left or right per plan | Matches heading wording |

Yaw's easiest mistake is skipping projection. With the nose up, a direct spatial angle mixes pitch into yaw; projecting puts both lines in one horizontal plane. The reference axis also comes from the world frame, not from a nearby beam.

<a id="english-section-6"></a>

## Roll: about the fore-aft axis against the vertical plane

| Element | Convention | Note |
|---|---|---|
| Rotation axis | Fore-aft body axis | Fuselage direction |
| Measured plane | Body plane | Lateral wing plane |
| Reference plane | Vertical plane | Vertical set by the datum |
| Angle | Body plane twisted against vertical | One side up, one down |

Roll watches one wing rise as the other drops. The axis is the fore-aft body axis, the reference is the vertical plane, whose vertical comes from the horizontal datum, and the body plane is fitted from markers. One frame, one source of error.

<a id="english-section-7"></a>

## Four common errors and sign conventions

| Error | How it shows | Consequence |
|---|---|---|
| Wall used as reference | Fixed pitch offset | Disagrees with simulation |
| No yaw projection | Pitch leaks into yaw | Lateral stability misread |
| Wrong roll axis | Roll and yaw couple | Attitude solution fails |
| No sign convention | Two readings, one data set | Endless review |

The first two errors dominate fixed-wing runs; the last two surface in manoeuvres and sideslip. All four reduce to one matter: bind the angles to one world frame and one sign convention. When numbers disagree, check reference and sign before blaming the algorithm.

<a id="english-section-8"></a>

## Extracting three angles from frame mapping

| Step | Action | Output |
|---|---|---|
| World frame | Calibrate horizontal datum and axis | Global reference |
| Model frame | Markers define body axis and plane | Local reference |
| Frame mapping | Model frame to world frame | Attitude transform |
| Angle extraction | Read three angles from transform | Live values |
| Static review | Compare with known mounting angle | Datum validity |

Cameras capture feature points and map the model frame into the world frame, so three angles come from one attitude transform. Angles rest on axis and plane directions, position on point coordinates. A biased datum offsets everything, and one-sided markers let local deformation pollute the axis.

<a id="english-section-9"></a>

## How datum error reaches the angles

| Error source | Which angle | How it shows |
|---|---|---|
| Biased horizontal datum | Pitch, roll | Fixed offset |
| Biased axis azimuth | Yaw | Fixed offset |
| One-sided marker spread | All three | Sensitive to local strain |
| Camera shake | All three | High-frequency jitter |

Datum error reaches angles as offset or jitter. Offset comes from the reference, fixed after calibration and visible in a static check. Jitter comes from imaging and camera position, appearing only in the flow. Remove offset first, then read the dynamic series.

<a id="english-section-10"></a>

## Boundaries: what definitions cannot cover

Clear definitions still have limits. The three angles describe rigid attitude, not wing bending or blade twist, which need a speckle field. Datum error moves onto all three angles regardless of wording, and camera shake adds jitter. Angles cannot replace load or rate, which belong to a balance or inertial unit.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix definitions and signs

State reference plane, projection, axis and sign for each angle, aligned with simulation wording.

### 2. Calibrate world frame and datum

Calibrate the horizontal plane and reference axis, record them as the common frame.

### 3. Place features for the model frame

Markers along the fore-aft axis and wing plane define body axis and plane.

### 4. Capture and map

Collect frames, solve the model-to-world transform, output the three series.

### 5. Static review

Check offset and sign against a known mounting angle before the blow-down.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Writing the three definitions into the plan is often the first task before XTDIC enters: cameras capture feature points, map the model frame into the world frame and report live pitch, yaw and roll. Conditions: a reliable datum and axis, markers that define axis and plane, and a sign convention fixed early.

Boundaries: the system unifies reference and sign, not whether the model moves or deformation is rigid. For a static mounting angle or a single axis, an encoder is simpler and the full setup is not worth it; with a balance already giving loads and no attitude interest, DIC is unnecessary.

<a id="english-section-13"></a>

## Frequently asked questions

### Why must pitch use the horizontal plane rather than the wall?

Walls and platforms drift with installation, temperature and vibration. The horizontal plane comes from the world datum and ignores model pitch. Swap the reference and pitch carries an offset simulation cannot explain.

### Why project the body axis before measuring yaw?

With the nose up the axis is tilted, so a direct spatial angle mixes pitch into yaw. Projection puts the line and the world axis in one plane, leaving only left or right deflection.

### What goes wrong when sign conventions differ?

The error is a flipped sign or direction across a series, not random noise. Two reviewers disagree because nose up positive was never fixed. Fix it and one image set reads one way.

<a id="english-section-14"></a>

## Conclusion

Attitude angles are hard not for the formula but for the missing word: which plane, which line, which axis, which side positive. Write all four and frame mapping and error tracing gain meaning. For one static mounting angle, a gauge and encoder may fit better than a full-field system.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
