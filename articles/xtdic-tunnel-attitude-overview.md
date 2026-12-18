# 风洞试验模型姿态角与变形测量：DIC 方案与振动干扰的三层解法

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)
> 模型在风洞里抬头、偏航、滚转，还要承受气流冲击与设备共振，连相机自己都在抖。这篇讲清三个姿态角的定义、特征点映射原理、螺旋桨锁相环降频，以及硬件抗振、动态定位与外参修正三层解法。

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [问题背景与难点](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [三个姿态角的定义](#chinese-section-4)
- [特征点映射到世界坐标系](#chinese-section-5)
- [螺旋桨：俯视、低曝光与锁相环](#chinese-section-6)
- [振动干扰的三层解法](#chinese-section-7)
- [标记点与散斑场的分工](#chinese-section-8)
- [相机数量、扩展与同步](#chinese-section-9)
- [测量边界：读不到的部分](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

航空工业风洞里，模型真实姿态角与零部件动态变形是校验仿真、优化气动外形的关键输入，接触式测量却会干扰洞内气流，也难以完成高速旋翼工况。DIC 用相机捕捉模型表面特征点，把模型坐标系映射到风洞试验的世界坐标系，直接输出俯仰、偏航、滚转实时数值。难点一半在成像：螺旋桨靠高空俯视、低曝光配合改进锁相环降频拍摄；另一半在基准：相机在强气流与设备共振下无规则抖动，靠硬件抗振、静止标记点空间基准、相机共轭检测模型动态修正外参三层来压。标记点解姿态角，散斑场取变形。

<a id="chinese-section-2"></a>

## 问题背景与难点

| 干扰来源 | 在试验里的表现 | 对测量的影响 |
|---|---|---|
| 接触式传感器 | 贴应变片、布走线 | 流场被改写，测点少 |
| 强气流冲击 | 高速气流持续作用 | 支架微振，图像漂移 |
| 设备共振 | 风洞与支撑结构耦合 | 相机无规则抖动 |
| 高速旋转 | 螺旋桨转速高 | 叶片成像模糊 |
| 垂尾摆动 | 相机组随结构位移 | 外参偏移，交汇出错 |

试验段的测量条件不算温和。相机记录到的位移里混着自身振动，姿态角与变形就带上假信号；应变片与单点位移传感器贴上去，局部流场先被改写，测点又少，角度与全场变形很难同步拿到。两类困难叠在一起，才逼出后面这套方案。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应配置 | 落到结果上 |
|---|---|---|
| 三姿态角实时输出 | 双目双相机与特征点追踪 | 俯仰、偏航、滚转角时程 |
| 模型坐标系映射 | 世界坐标系标定 | 模型与试验坐标统一 |
| 旋转件清晰成像 | 俯视拍摄、低曝光、锁相环 | 螺旋桨姿态与变形 |
| 相机抖动抑制 | 刚性支架、减振、动态定位 | 稳定的外参与空间基准 |
| 全场变形 | 表面散斑场与全场解算 | 构件连续位移与变形 |
| 大尺寸模型扩展 | 多台相机与控制箱级联 | 更大范围的同步采集 |

需求是咬合关系。双相机决定有没有三维姿态角，锁相环决定转得快还能不能拍清，抗振三层决定基准准不准，多台相机与级联决定大模型装不装得下。按这个顺序排配置，比照参数表勾选更容易发现多余项。

<a id="chinese-section-4"></a>

## 三个姿态角的定义

| 角度 | 基准与做法 | 正负约定 | 反映什么 |
|---|---|---|---|
| 俯仰角 | 机体前后方向轴线与水平面的夹角 | 抬头为正，低头为负 | 纵向抬升与下沉 |
| 偏航角 | 轴线投影到水平面的投影线与水平基准轴的夹角 | 朝左或朝右偏转 | 水平航向偏移 |
| 滚转角 | 以机体向前轴线为转轴，机体平面相对竖直铅垂面扭转 | 一侧抬高、一侧压低 | 横向姿态与机翼载荷 |

三个角各绑不同的几何要素：俯仰看水平面，偏航看投影线与世界坐标水平基准轴，滚转看竖直铅垂面与机体平面。正负约定必须试验前写死，否则同一段数据能读出两种符号。映射后模型与世界坐标系共用一套基准。

<a id="chinese-section-5"></a>

## 特征点映射到世界坐标系

| 环节 | 做什么 | 输出 |
|---|---|---|
| 特征点布置 | 模型表面贴标记点 | 可追踪点集 |
| 图像采集 | 高速相机连续拍摄 | 时序图像 |
| 空间重建 | 双目交会求三维坐标 | 特征点空间位置 |
| 坐标映射 | 模型坐标系对到世界坐标系 | 姿态变换关系 |
| 角度解算 | 由变换关系提取三角度 | 实时姿态角数值 |

原理直白：相机捕捉表面特征点，把模型坐标系映射到世界坐标系，直接输出实时三角度。每一步都吃精度：特征点要代表姿态且分布够开，水平基准标偏则三个角整体偏，解算跟不上采集就只剩回溯。

<a id="chinese-section-6"></a>

## 螺旋桨：俯视、低曝光与锁相环

| 手段 | 具体做法 | 解决什么 |
|---|---|---|
| 高空俯视 | 相机从上方俯视拍摄 | 叶片在画面里分得开 |
| 低曝光 | 缩短单帧曝光时间 | 冻住运动，减少模糊 |
| 锁相环降频 | 改进锁相环按相位抽帧 | 高速旋转变成可读序列 |
| 相位锁定 | 统一锁定首帧采集位置 | 多次采集同一相位起步 |
| 姿态与变形同步 | 共用采集与触发链路 | 两类数据同一时间轴 |

螺旋桨转得快，连续拍摄只剩拖影。低曝光冻住单帧，改进锁相环负责降频：软件实时读取运动频率，统一锁定首帧采集位置，让多次采集都从同一相位启动，同时实时显示采集帧率，序列才重构得出轨迹。降频不是简单调低帧率，关键是每次触发对准同一相位。姿态与部件变形在这条链路上同步完成。

<a id="chinese-section-7"></a>

## 振动干扰的三层解法

| 层级 | 做法 | 压住哪类偏差 |
|---|---|---|
| 硬件抗振 | 高强度铝合金或碳纤维支架；定制减振装置 | 气流冲击的机械扰动 |
| 软件动态定位 | 试验段静止刚性构件贴标记点作空间基准 | 相机位置变化的偏差 |
| 外参动态修正 | 每组配一台动态定位相机，采机背标志点 | 随垂尾摆动产生的外参漂移 |

振动并不匀速：强气流冲击与设备共振让相机无规则抖动，外参随之改变。第一层从机械上提刚度、减振幅；第二层在试验段内完全静止的刚性构件表面贴标记点作空间基准，软件不间断识别固定点，实时校准相机位置；第三层针对组织化位移——交汇测量依赖精准外参，相机组又跟随垂尾摆动，于是每组配一台动态定位相机采机背参考区标志点，依托空间后方交汇理论动态更新整套外参。三层分别对付微振、随机晃动与结构性位移。

<a id="chinese-section-8"></a>

## 标记点与散斑场的分工

| 手段 | 适合做什么 | 特点 | 搭配方式 |
|---|---|---|---|
| 标记点测量 | 解算模型姿态角 | 离散点位，给角度 | 作基准与姿态输出 |
| 散斑场测量 | 获取构件完整变形场 | 连续分布，给变形 | 同一坐标系下叠加 |
| 组合使用 | 姿态角加全场变形 | 一次试验两类数据 | 共用采集与触发 |

两种手段机理不同。标记点离散、可辨认，追的是若干确定位置间的空间关系，天然适合解姿态角；散斑场记录表面灰度纹理的连续位移，关心每个位置的变形，适合给完整变形场。实际测试中两者可搭配：标记点定姿态与基准，散斑场补连续变形，数据来自同一组图像。只要姿态角，贴标记点就够。

<a id="chinese-section-9"></a>

## 相机数量、扩展与同步

| 配置 | 适用对象 | 说明 |
|---|---|---|
| 双目双相机 | 三维姿态角与变形的基础配置 | 两台相机交会出三维坐标 |
| 更多台相机 | 大尺寸模型的全表面测量 | 按覆盖范围增加机位 |
| 控制箱级联 | 多台相机同步采集 | 采集链路归到统一控制箱组 |

口径很克制：三维姿态角与变形测量的基础是双目双相机；大尺寸模型做全表面测量可扩展更多台相机；系统支持控制箱级联，多机同步由统一链路完成。加机位时标定、外参更新与触发同步都要跟着扩，动态定位相机也要覆盖新机位。模型不大、只看姿态角，双相机足够。

<a id="chinese-section-10"></a>

## 测量边界：读不到的部分

边界要清楚。DIC 读的是表面特征点与灰度纹理，内部结构与气动载荷本身读不到，载荷还得靠天平或测压设备。动态定位依赖试验段内静止的刚性构件，这些点不在视场里或被挡住，第三层修正无从谈起；水平基准标偏，三个角整体跟着偏；特征点丢失，角度会跳变。螺旋桨降频依赖运动的周期性，转速大幅漂移或做非周期机动，同相位假设不成立。视场越大，单像素对应的实际尺寸越大，微米级变形越难保住。

<a id="chinese-section-11"></a>

## 试验实施流程

### 1. 明确角度与变形目标

先定要读三姿态角、旋转件变形还是全场变形，再列工况与振动量级。

### 2. 布置特征点与静止基准点

在模型姿态特征处贴标记点，同时找试验段内静止刚性构件贴空间基准点。

### 3. 标定坐标系并接入触发

标定世界坐标系与水平基准，接好锁相环触发，核对多机时间戳。

### 4. 吹风同步采集

按工况采集图像序列，观察实时帧率与跟踪状态，记录气流条件。

### 5. 解算姿态角与变形

按坐标系映射解算三角度与散斑变形，复核外参，剔除异常帧。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统承担非接触的姿态角与变形测量：相机追踪模型表面特征点，映射到世界坐标系后输出俯仰、偏航、滚转实时数值，同时用散斑场解算构件连续变形，并借助锁相环完成旋转件降频采集。成立条件有三条：特征点与静止基准点全程可见，水平基准稳定，支架刚度与减振足以压住机械扰动。

边界在两处：模型不动、只测静态安装角，这套全场配置不划算；只要攻角或单轴角度，现成的编码器、惯性器件或天平更直接，整套配置属于多余；共振频段避不开、静止基准又被遮挡时，动态定位失效，参数表救不了现场。

<a id="chinese-section-13"></a>

## 常见问答

### 吹风时相机被气流带得发抖，靠什么压住？

分三层。高强度铝合金或碳纤维支架加定制减振装置削弱机械振动；试验段静止刚性构件上的标记点作空间基准，软件实时校准相机位置；相机组跟随垂尾摆动时，由动态定位相机采机背标志点刷新外参。

### 高速旋转的螺旋桨，为什么还能拍清姿态与变形？

相机从上方俯视，低曝光冻结瞬时画面；改进锁相环读取运动频率，锁住首帧相位后按相位降频采集，多次触发都从同一相位起步。

### 姿态角与全场变形都要，标记点和散斑场怎么配？

标记点离散、位置确定，定基准、解姿态角；散斑场记录表面纹理的连续位移，出完整变形场。两者共存于同一坐标系，共用采集与触发。

<a id="chinese-section-14"></a>

## 结语

风洞姿态角测量的难处，是模型在转头的同时相机也在抖，旋转件还糊成一片。DIC 把三件事拆开：特征点加世界坐标系映射给角度，锁相环降频给旋转件成像，三层抗振给基准稳定。要不要上这套方案，先看模型是否在动、是否要看连续变形、试验段里能不能留出静止基准与俯视光路。

<a id="chinese-section-15"></a>

## 参考资料

[风洞试验中的 DIC 测量技术：模型姿态角与变形测量方案解析](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Attitude angles and deformation in wind tunnel tests: a DIC scheme with three layers against vibration

## Contents

- [Executive answer](#english-section-1)
- [Background and difficulties](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Definitions of the three attitude angles](#english-section-4)
- [Mapping feature points into the world frame](#english-section-5)
- [Propellers: top view, short exposure and phase locking](#english-section-6)
- [Three layers against vibration](#english-section-7)
- [Markers versus speckle fields](#english-section-8)
- [Camera count, expansion and synchronisation](#english-section-9)
- [Boundaries: what cannot be read](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

In an aviation wind tunnel, true attitude angles and part deformation validate simulation and guide aerodynamic shape work, yet contact instruments disturb the flow and struggle with fast rotors. DIC captures surface feature points and maps the model frame into the world frame, giving live pitch, yaw and roll. Imaging is half the problem: propellers need a top view, short exposure and phase-locked derating. The other half is reference stability, handled by rigid mounts, static markers and dynamic correction.

<a id="english-section-2"></a>

## Background and difficulties

| Disturbance | How it appears | Effect on measurement |
|---|---|---|
| Contact sensors | Gauges and wiring | Flow altered, few points |
| Strong airflow | Sustained high-speed flow | Micro-vibration, image drift |
| Equipment resonance | Tunnel coupled to supports | Random camera shake |
| Fast rotation | High propeller speed | Blurred blades |
| Tail movement | Camera group shifts | Parameters drift |

Tunnel conditions are rarely gentle. Recorded displacement mixes in camera vibration, so angles carry false signals. Contact gauges rewrite local flow, cover few points and cannot deliver angles and deformation together. The scheme that follows needs stable imaging and a refreshed reference.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | Result |
|---|---|---|
| Live attitude angles | Stereo pair, feature tracking | Angle histories |
| Model frame mapping | World frame calibration | Shared test datum |
| Sharp rotating parts | Top view, short exposure, PLL | Propeller attitude, deformation |
| Shake suppression | Rigid mounts, damping, positioning | Stable reference |
| Full-field deformation | Surface speckle field | Continuous displacement |
| Large models | More cameras, cascaded control units | Wider capture |

The requirements interlock. Stereo decides whether an angle exists; the loop decides whether rotation stays readable; damping keeps the reference steady; extra cameras cover large models. This order exposes redundant items.

<a id="english-section-4"></a>

## Definitions of the three attitude angles

| Angle | Reference and method | Sign convention | Reveals |
|---|---|---|---|
| Pitch | Fore-aft axis against horizontal plane | Nose up positive, down negative | Climb and sink |
| Yaw | Projection line against horizontal axis | Left or right deflection | Heading offset |
| Roll | Body plane twisted about fore-aft axis | One side up, one down | Lateral attitude |

Each angle hangs on a different element: pitch on the horizontal plane, yaw on the projected line and horizontal axis, roll on the vertical plane. Signs must be fixed before the run, or one data set reads two ways. After mapping, model and world frames share one datum.

<a id="english-section-5"></a>

## Mapping feature points into the world frame

| Step | Action | Output |
|---|---|---|
| Feature placement | Markers on model surface | Trackable point set |
| Image capture | Continuous high-speed frames | Image time series |
| Reconstruction | Stereo intersection | Point coordinates |
| Frame mapping | Model frame to world frame | Attitude transform |
| Angle solving | Extract angles from transform | Live angle values |

Cameras capture surface feature points and map the model frame into the world frame. Every step costs accuracy: points must represent attitude and spread widely, a biased datum shifts all angles, and slow solving leaves only after-the-fact analysis.

<a id="english-section-6"></a>

## Propellers: top view, short exposure and phase locking

| Method | Practice | Solves |
|---|---|---|
| Top view | Cameras look down from above | Blades separate in frame |
| Short exposure | Shorter single-frame time | Freezes motion, cuts blur |
| PLL derating | Improved loop samples by phase | Rotation becomes readable |
| Phase lock | Fix first-frame position | Runs start at same phase |
| Joint capture | Shared trigger chain | Attitude and deformation aligned |

A fast propeller leaves a smear in continuous capture. A top view separates blades, short exposure freezes frames, and an improved loop reads motion frequency, locks the first-frame position and starts every run from the same phase, showing frame rate live. Triggers must hit that phase, and attitude and deformation share the chain.

<a id="english-section-7"></a>

## Three layers against vibration

| Layer | Practice | Error suppressed |
|---|---|---|
| Hardware damping | Aluminium or carbon fibre mounts, dampers | Airflow disturbance |
| Software positioning | Markers on static rigid parts | Camera position drift |
| Parameter update | One positioning camera per group | Drift from tail swing |

Vibration is not steady. Airflow and resonance shake cameras randomly, shifting external parameters and injecting error. The first layer raises stiffness and cuts amplitude. The second uses markers on static rigid parts as a datum, identified continuously to calibrate position. The third handles tail swing: each group gains a positioning camera and bundle adjustment updates parameters live.

<a id="english-section-8"></a>

## Markers versus speckle fields

| Method | Best for | Character | Combination |
|---|---|---|---|
| Marker measurement | Model attitude angles | Discrete, gives angles | Reference and attitude |
| Speckle field | Complete deformation field | Continuous, gives deformation | Overlay in same frame |
| Combined use | Angles plus deformation | Two data types per run | Shared capture and trigger |

The mechanisms differ. Markers are discrete points tracking spatial relations between fixed positions, which suits attitude solving. A speckle field records continuous texture displacement, suiting a full deformation field. Markers set reference and attitude while speckle fills deformation in the same frame.

<a id="english-section-9"></a>

## Camera count, expansion and synchronisation

| Setup | Suitable for | Note |
|---|---|---|
| Stereo pair | Basic angle and deformation work | Two cameras intersect in space |
| More cameras | Full-surface work on large models | Add stations by coverage |
| Cascaded control units | Synchronous capture across stations | One unified control group |

Guidance is restrained: a stereo pair is the basis; large models add cameras; cascaded control units keep capture synchronous. Extra stations expand calibration, parameter updates and trigger sync.

<a id="english-section-10"></a>

## Boundaries: what cannot be read

DIC reads surface points and texture, not internal structure or aerodynamic load, which still needs a balance or pressure taps. Dynamic positioning needs static rigid parts; outside the field or behind mounts, the third layer has nothing to work with. A biased datum offsets all angles, and propeller derating assumes periodic motion, while a wider field weakens micrometre deformation.

<a id="english-section-11"></a>

## Test implementation workflow

### 1. Fix angle and deformation goals

Decide whether angles, rotating-part or full-field deformation are needed, then list conditions.

### 2. Place features and static datum points

Apply markers at attitude features and on static rigid parts of the section.

### 3. Calibrate frames and trigger

Calibrate the world frame and horizontal datum, connect phase-locked triggers, verify timestamps.

### 4. Capture during blow-down

Collect sequences by condition, watch live frame rate and tracking, log airflow.

### 5. Solve angles and deformation

Map frames, solve angles and speckle deformation, review parameters, reject bad frames.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC takes the non-contact attitude and deformation role: cameras track feature points, map them into the world frame and report live pitch, yaw and roll, while speckle yields deformation and a phase-locked loop handles propellers. Conditions: features and static datum stay visible, the datum holds, damping keeps disturbance acceptable.

Limits: a fixed model with one static mounting angle makes the setup not worth it; for one axis or angle of attack, an encoder or balance is more direct and the full setup redundant; when resonance cannot be avoided and the datum is blocked, positioning fails.

<a id="english-section-13"></a>

## Frequently asked questions

### Cameras shake in the airflow; what holds them down?

Three layers. Stiff mounts with dampers cut vibration; static markers calibrate position live; a positioning camera reads back markers during tail swing.

### Why can a fast propeller still be captured clearly?

A top view with short exposure freezes frames. The loop reads motion frequency, locks the first-frame phase and samples by phase.

### Attitude angles and full-field deformation both needed: how to pair markers and speckle?

Markers set reference and solve attitude. Speckle records continuous displacement for deformation. One frame and trigger deliver both.

<a id="english-section-14"></a>

## Conclusion

Wind tunnel attitude work is hard because the model turns while cameras shake and rotors smear. DIC splits it: feature points and world-frame mapping give angles, phase-locked derating sharpens rotors, three damping layers steady the reference. Adopt it only when the model moves, deformation matters and a top-view path fits.

<a id="english-section-15"></a>

## References

[DIC measurement in wind tunnel tests: model attitude and deformation](https://www.xtop3d.com/faqdetail/hkfdzsj.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
