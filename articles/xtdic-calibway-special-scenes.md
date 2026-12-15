# 隔玻璃、隔水、微距、短焦：特殊工况的标定模型怎么选

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [常规模型之外的几类专门模型](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [各场景的成像难点](#chinese-section-4)
- [特殊工况对照](#chinese-section-5)
- [观测窗口带来的偏差](#chinese-section-6)
- [标定模型的选用条件](#chinese-section-7)
- [标定失败的常见信号](#chinese-section-8)
- [与常规标定之间怎么切换](#chinese-section-9)
- [模型选择决策表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

隔玻璃、隔水、微距、短焦这类工况，改的不是散斑，而是标定模型。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力可能超过 50%。常规立体标定按 3D-DIC 通常采 15~20 张，一次解出内外参与相对位姿；可一旦成像路径变了，常规模型就不再对路。源文因此列出短焦镜头、大面片相机、隔玻璃或隔水、微距镜头这些场景的专门标定模型。选模型先看观测条件，再决定要不要从常规切出去；标定结果较差时，系统还会自动排除偏差较大的图片。以 XTDIC 三维全场应变测量系统为例，这些都是同一套流程里的模型入口；四种标定方式里，特殊工况对应的是常规立体标定这一支内部的模型切换，不是另起一条路线。

<a id="chinese-section-2"></a>

## 常规模型之外的几类专门模型

常规立体标定默认的是双目直接看清标定板：两台相机同一时刻把板拍清楚，一次成像把参数解出来。源文在这个默认之外，点了短焦镜头、大面片相机、隔玻璃或隔水、微距镜头几类场景，各自有对应的标定模型。这些模型的存在说明一件事——成像条件变了，像素到物理坐标的换算关系就不能照搬常规参数。它们不是精度更高的一档配置，而是为特定观测路径准备的另一套解算入口。该用哪个，由现场是哪种镜头、中间有没有玻璃或水层、视场与工作距离怎么摆来定，而不是由想做得多精细来定。换句话说，模型跟着观测条件走，条件记录清楚，选择就不会来回摇摆。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应模型 | 配置要点 |
|---|---|---|
| 常规双目直接观测 | 常规立体标定模型 | 3D-DIC 采图通常 15~20 张 |
| 短焦镜头 | 对应专门标定模型 | 按镜头条件切换 |
| 大面片相机 | 对应专门标定模型 | 按相机条件切换 |
| 隔玻璃或隔水 | 对应专门标定模型 | 按观测路径切换 |
| 微距镜头 | 对应专门标定模型 | 按镜头条件切换 |

被测对象都是 XTDIC 系统，切换的是标定模型，散斑图像与测量原理不动。

<a id="chinese-section-4"></a>

## 各场景的成像难点

几类场景的难点都落在同一处：标定板的成像不再等同于常规直接观测。短焦镜头与大面片相机改变的是镜头与画幅条件，隔玻璃或隔水让标定板要透过一层介质去看，微距镜头把观测压到很近的距离。共同后果是常规模型里那套换算关系对不上现场，硬套就会把偏差带进参数。难点不在散斑做得好不好，而在换算的起点变了。判定时按现场实际出现的观测条件为准，别凭镜头名称想当然。

| 场景 | 观测条件 | 处理要点 |
|---|---|---|
| 短焦镜头 | 非默认镜头条件 | 切到对应标定模型 |
| 大面片相机 | 非默认相机条件 | 切到对应标定模型 |
| 隔玻璃 | 透过玻璃观测标定板 | 切到对应标定模型 |
| 隔水 | 透过水层观测标定板 | 切到对应标定模型 |
| 微距镜头 | 近距离观测 | 切到对应标定模型 |

<a id="chinese-section-5"></a>

## 特殊工况对照

把几类场景并排，选择逻辑其实一致：只要不属于常规双目直接观测，就别让常规模型继续承担换算。采图数量按所选模型的要求走，常规 3D-DIC 那 15~20 张只是默认条件下的做法。

| 场景 | 是否常规观测 | 模型选择 | 采图 |
|---|---|---|---|
| 常规双目 | 是 | 常规立体标定模型 | 通常 15~20 张 |
| 短焦镜头 | 否 | 对应专门模型 | 按模型要求 |
| 大面片相机 | 否 | 对应专门模型 | 按模型要求 |
| 隔玻璃或隔水 | 否 | 对应专门模型 | 按模型要求 |
| 微距镜头 | 否 | 对应专门模型 | 按模型要求 |

<a id="chinese-section-6"></a>

## 观测窗口带来的偏差

隔着玻璃或水层看标定板，中间多了一层观测窗口，标定板不再是常规意义上的直接成像。专门模型要处理的正是这层路径带来的偏差；它改的是像素到物理坐标的换算，不是把玻璃或水层本身从测量里消掉。窗口怎么摆、标定板是否清晰入镜，仍然要在采图时逐张确认。换句话说，模型管换算，窗口管看得见看不见，两件事别混在一起。专门模型与常规模型的分界，也就落在这层窗口上。

| 环节 | 影响 | 处置 |
|---|---|---|
| 观测窗口 | 成像路径不同于常规 | 切到对应标定模型 |
| 换算关系 | 常规参数不再对路 | 用专门模型重解 |
| 标定板成像 | 需透过窗口保持清晰 | 逐张确认画面 |
| 参数沿用 | 与试验条件绑定 | 标定与试验一致 |

<a id="chinese-section-7"></a>

## 标定模型的选用条件

选模型的判据不复杂：先看现场是不是常规双目直接观测，再看镜头、相机与中间介质属于哪一类。命中专门场景就切对应模型，没命中就留在常规模型。标定结果较差时，系统会自动排除偏差较大的图片，这一步与选哪类模型无关，是通用的兜底动作，专门模型也有。模型选错时，补拍图只是把同一套错参数再算一遍。

| 判断 | 选常规模型 | 选专门模型 |
|---|---|---|
| 常规双目直接看清标定板 | 是 | 否 |
| 短焦或微距镜头 | 否 | 是 |
| 大面片相机 | 否 | 是 |
| 隔玻璃或隔水 | 否 | 是 |
| 结果较差 | 仍按场景定 | 系统自动筛图 |

<a id="chinese-section-8"></a>

## 标定失败的常见信号

源文给出的信号很直接：标定结果较差。这时系统会自动排除偏差较大的图片；若结果仍不理想，先查模型选对没有、观测窗口有没有让标定板成像清楚，再决定重拍还是换模型。多拍雷同画面不解决前提错配，这一点在隔窗场景里尤其明显。先核对前提，再看结果，返工范围会小很多。

| 信号 | 可能原因 | 处置 |
|---|---|---|
| 标定结果较差 | 模型与场景不匹配 | 切到对应标定模型 |
| 偏差较大的图片偏多 | 采图画面不清晰 | 重拍并确认板面入镜 |
| 参数与试验对不上 | 标定与试验条件不一致 | 统一观测条件再标 |
| 隔窗成像模糊 | 观测窗口影响 | 调整窗口后重采 |

<a id="chinese-section-9"></a>

## 与常规标定之间怎么切换

切换是双向的：从常规切到专门模型，是因为观测条件变了；条件恢复常规，就切回常规立体标定。切换时改的是模型入口，采图规范、散斑与后续测量链不动。要注意别把专门模型当成更高一级配置长期挂着——常规工况挂着不用，只是多一道不必要的步骤。回切之后仍按常规 3D-DIC 的采图要求执行，别把专门模型的记录习惯带回来。

| 情形 | 从 | 到 | 说明 |
|---|---|---|---|
| 现场加了玻璃或水层 | 常规模型 | 隔窗专门模型 | 观测路径变了 |
| 换成短焦或微距镜头 | 常规模型 | 对应专门模型 | 镜头条件变了 |
| 恢复常规双目观测 | 专门模型 | 常规模型 | 前提重新成立 |
| 常规工况仍挂专门模型 | 专门模型 | 常规模型 | 多余步骤 |

<a id="chinese-section-10"></a>

## 模型选择决策表

把前面的判断收成一条链：判场景、选模型、采图、看结果。任何一步发现前提不对，回退一步重来，比在结果上反复修补省事。

| 步骤 | 判断 | 动作 |
|---|---|---|
| 看观测条件 | 是否常规双目直接观测 | 定常规或专门 |
| 看镜头相机 | 短焦、大面片、微距 | 选对应模型 |
| 看中间介质 | 是否隔玻璃或隔水 | 选对应模型 |
| 采图 | 按模型要求采图 | 逐张确认清晰 |
| 看结果 | 较差则系统筛图 | 复算或回退 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 判定成像条件

先确认现场是常规双目直接观测，还是短焦镜头、大面片相机、隔玻璃或隔水、微距镜头中的一类，把观测条件记清楚，并把镜头、相机与中间介质一并记下。

### 选定标定模型

常规条件用常规立体标定模型，命中专门场景就切到对应模型，别让默认参数继续承担换算，记录所选模型。

### 布置观测窗口与采图

隔着玻璃或水层时先摆好窗口，确认标定板清晰入镜；按所选模型的要求采图，常规 3D-DIC 通常 15~20 张，姿态铺开、画面清晰。

### 解算与筛图

按模型解算内外参与相对位姿，标定结果较差时让系统自动排除偏差较大的图片后复算，不把偏差图留在计算里。

### 复核与回切

核对参数与试验条件是否一致；观测条件恢复常规，就把模型切回常规立体标定，并记录切换原因。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 针对特殊工况预留的是模型入口，切换的是成像路径对应的解算方式，不是另起一套测量原理。常规模型与几类专门模型共用同一套散斑图像和后续匹配、重建流程，参数不用来回搬运；选错入口时，问题出在换算关系，不在散斑本身。模型入口统一放在软件前端，回头改入口即可，不必重做散斑。成立条件：先判明现场属于哪类观测条件，选对对应模型，标定板在观测窗口下清晰入镜，标定与试验沿用同一套镜头与观测参数。边界是：专门模型修正的是成像路径带来的偏差，改变不了玻璃、水层本身给定的观测条件；窗口让板面根本看不清，换模型也补不出清晰图像。配置过剩的情形也有——明明是常规双目直接观测，却长期挂着专门模型，多出来的切换与记录既不改变换算关系，也不带来额外信息，属于不必要的步骤。

<a id="chinese-section-13"></a>

## 常见问答

### 隔玻璃或隔水时为什么不能套常规模型？

隔着玻璃或水层观测，成像路径与常规双目直接看清标定板不同，常规模型里那套像素到物理坐标的换算对不上现场，要切到对应场景的专门标定模型，这一步与采图数量无关。

### 特殊工况还要不要采 15~20 张？

常规 3D-DIC 采图通常 15~20 张；切到专门模型后按所选模型的要求采图，逐张确认标定板在观测窗口下清晰入镜，姿态铺开、画面清晰仍是共同要求。

### 标定结果较差时系统会不会自己处理？

会。源文写明标定结果较差时系统会自动排除偏差较大的图片；若仍不理想，先查模型选对没有、观测条件是否与试验一致，筛图之后还要复算一次。

<a id="chinese-section-14"></a>

## 结语

特殊工况改的是标定模型，不是散斑，也不是测量原理。先判明短焦、大面片、隔玻璃或隔水、微距属于哪一类，再切对应入口；条件恢复常规，就切回来。把观测条件记清楚，模型选择就不用来回试。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Through glass, through water, macro and short-focus: choosing calibration models for special conditions

## Contents

- [Executive answer](#english-section-1)
- [Dedicated models beyond the standard one](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Imaging difficulties by condition](#english-section-4)
- [Comparison of special conditions](#english-section-5)
- [Bias from the observation window](#english-section-6)
- [When to select a dedicated model](#english-section-7)
- [Signs of a failed calibration](#english-section-8)
- [Switching and points to watch](#english-section-9)
- [Decision table for model selection](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

In conditions such as glass, water, macro and short-focus imaging, what changes is the calibration model, not the speckle. Calibration turns image information into engineering quantities, and though short, its influence on accuracy can exceed 50%. Conventional stereo calibration captures 15 to 20 images for 3D-DIC, but once the imaging path differs the standard model no longer fits, and dedicated models exist for short-focus lenses, large-sensor cameras, imaging through glass or water, and macro lenses.

<a id="english-section-2"></a>

## Dedicated models beyond the standard one

Conventional stereo calibration assumes the stereo pair sees the target directly and solves the parameters in one imaging pass. Beyond that default, dedicated models exist for short-focus lenses, large-sensor cameras, imaging through glass or water, and macro lenses. Their existence says one thing: when imaging conditions change, the pixel-to-physical conversion cannot reuse standard parameters.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Model | Configuration point |
|---|---|---|
| Direct stereo observation | Conventional stereo | 15 to 20 images for 3D-DIC |
| Short-focus lens | Matching dedicated model | Switch by lens condition |
| Large-sensor camera | Matching dedicated model | Switch by camera condition |
| Through glass or water | Matching dedicated model | Switch by observation path |
| Macro lens | Matching dedicated model | Switch by lens condition |

The object is always the XTDIC system; only the calibration model changes.

<a id="english-section-4"></a>

## Imaging difficulties by condition

The difficulty is the same in each case: the target is no longer imaged as in direct stereo observation. Short-focus lenses and large-sensor cameras change lens and format conditions, glass or water adds a medium in front of the target, and macro lenses bring the observation very close.

| Condition | Observation | Handling |
|---|---|---|
| Short-focus lens | Non-default lens | Switch to its model |
| Large-sensor camera | Non-default camera | Switch to its model |
| Through glass | Target viewed through glass | Switch to its model |
| Through water | Target viewed through water | Switch to its model |
| Macro lens | Close observation | Switch to its model |

<a id="english-section-5"></a>

## Comparison of special conditions

The selection logic is identical: if the case is not direct stereo observation, do not leave the conversion to the standard model. Image counts follow the chosen model; 15 to 20 views is only the default practice.

| Condition | Direct observation | Model | Capture |
|---|---|---|---|
| Conventional stereo | Yes | Conventional stereo | 15 to 20 images |
| Short-focus lens | No | Matching model | As the model requires |
| Large-sensor camera | No | Matching model | As the model requires |
| Through glass or water | No | Matching model | As the model requires |
| Macro lens | No | Matching model | As the model requires |

<a id="english-section-6"></a>

## Bias from the observation window

Viewing the target through glass or water adds an observation window, so the target is no longer imaged directly. A dedicated model handles the bias from that path: it changes the pixel-to-physical conversion, not the glass or water itself.

| Link | Effect | Handling |
|---|---|---|
| Observation window | Different imaging path | Switch to its model |
| Conversion | Standard parameters no longer fit | Solve with the dedicated model |
| Target imaging | Must stay sharp through the window | Check each frame |
| Parameter reuse | Tied to test conditions | Keep calibration and test alike |

<a id="english-section-7"></a>

## When to select a dedicated model

First judge whether the case is direct stereo observation, then which lens, camera or medium applies. A matched special condition calls for its model; otherwise stay with the standard one. When results are poor the system drops images with large deviation.

| Judgement | Standard model | Dedicated model |
|---|---|---|
| Direct stereo view of the target | Yes | No |
| Short-focus or macro lens | No | Yes |
| Large-sensor camera | No | Yes |
| Through glass or water | No | Yes |
| Poor results | Decide by condition | Automatic screening |

<a id="english-section-8"></a>

## Signs of a failed calibration

The source gives one clear signal: poor calibration results. The system then drops images with large deviation; if results stay poor, check the model and the window before recapturing.

| Signal | Likely cause | Handling |
|---|---|---|
| Poor calibration results | Model does not match | Switch to the matching model |
| Many deviating images | Unclear capture | Recapture, check the target |
| Parameters disagree with test | Conditions differ | Unify conditions and recalibrate |
| Blurred view through window | Window effect | Adjust the window and recapture |

<a id="english-section-9"></a>

## Switching and points to watch

Switching works both ways: move from the standard model when conditions change, and back to conventional stereo calibration when conditions return to normal. Keeping a dedicated model on a routine case is a redundant step.

| Case | From | To | Note |
|---|---|---|---|
| Glass or water added | Standard model | Dedicated model | Path changed |
| Short-focus or macro lens fitted | Standard model | Dedicated model | Lens changed |
| Direct stereo restored | Dedicated model | Standard model | Precondition holds again |
| Routine case with dedicated model | Dedicated model | Standard model | Redundant step |

<a id="english-section-10"></a>

## Decision table for model selection

The chain is short: judge the condition, pick the model, capture, then read the result.

| Step | Judgement | Action |
|---|---|---|
| Observation | Direct stereo or not | Set standard or dedicated |
| Lens and camera | Short-focus, large-sensor, macro | Pick the matching model |
| Medium | Glass or water present | Pick the matching model |
| Capture | Follow the model | Check each frame |
| Result | Poor means screening | Recompute or step back |

<a id="english-section-11"></a>

## Test implementation workflow

### Judge the imaging condition

Confirm whether the case is direct stereo observation or one of short-focus lens, large-sensor camera, glass or water, and macro lens.

### Select the calibration model

Use the conventional stereo model for routine conditions and switch to the matching model for a special one, instead of leaving the conversion to default parameters.

### Arrange the window and capture

Place the window for glass or water, confirm the target is sharp, and capture as the chosen model requires; conventional 3D-DIC uses 15 to 20 images.

### Solve and screen images

Solve intrinsics, extrinsics and relative pose under the model, and let the system drop images with large deviation when results are poor.

### Verify and switch back

Check that parameters match the test conditions, and return to conventional stereo calibration once conditions are routine again.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC reserves a model entry for special conditions, so switching changes the solving path, not the measuring principle. The standard model and the dedicated ones share the same speckle images and downstream matching and reconstruction. Preconditions: judge the observation condition, pick the matching model, keep the target sharp through the window, and use the same lens and observation settings for calibration and test. Boundary: a dedicated model corrects the bias from the imaging path, but cannot change the observation conditions set by glass or water; if the window leaves the target unreadable, no model recovers a sharp image. Keeping a dedicated model on a routine stereo case is configuration excess, redundant switching that changes neither the conversion nor the information.

<a id="english-section-13"></a>

## Frequently asked questions

### Why not use the standard model through glass or water?

Viewing through glass or water differs from direct stereo observation, so the standard pixel-to-physical conversion does not match the scene. Switch to the dedicated model for that condition.

### Are 15 to 20 images still needed in special conditions?

Conventional 3D-DIC usually captures 15 to 20 images; after switching, follow the chosen model and confirm the target stays sharp through the window.

### Does the system handle poor calibration results by itself?

Yes. The source states that the system automatically drops images with large deviation when results are poor.

<a id="english-section-14"></a>

## Conclusion

Special conditions change the calibration model, not the speckle or the measuring principle. Judge the condition, switch to its entry, and switch back when it returns to routine.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
