# 从制斑到互证：一次充放电联合测试的五段作业流程

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [流程按阶段与判据拆，不按设备拆](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [阶段一：表面清洁与散斑制备](#chinese-section-4)
- [阶段二：双目标定与参考帧建立](#chinese-section-5)
- [阶段三：充放电工况与采集同步](#chinese-section-6)
- [阶段四：云图解算与特征点处理](#chinese-section-7)
- [阶段五：蓝光侧静置扫描与三维互证及交付](#chinese-section-8)
- [各段失败信号与处置](#chinese-section-9)
- [留档清单与可追溯性](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

一次电芯充放电联合测试，不是把设备摆齐就算完成。拆成五段作业——制斑、标定与参考帧、工况同步、云图解算、蓝光互证与交付——每段明确输入、动作与完成信号，流程才可复制、出错才有抓手。动态侧由 XTDIC-12M 承担，连续采集全过程，给出 Z 向位移左相机色谱云图、Z 位移 3D 全局色谱云图与特征点变化曲线；Z 向最大位移约 0.143 mm，放电后曲线不归零，指向不可逆残余鼓胀。蓝光三维扫描只在关键静置节点做另一套证据，静置偏差最大值约 0.06 mm，与 DIC 互证。方案不引入额外约束，输出云图、三维模型、曲线、表格与视频。下面按五段逐段给判据，不按设备列配置。

<a id="chinese-section-2"></a>

## 流程按阶段与判据拆，不按设备拆

按设备拆，得到一张清单：相机、光源、充放电装置、扫描仪各就各位，却回答不了「这一步算不算做完」。按阶段判据拆，每段有可检查的完成信号，上一段不过就不进下一段。

| 阶段 | 核心动作 | 完成判据 |
| --- | --- | --- |
| 一 制斑 | 清洁并制斑 | 对比度足、视场含边角极耳 |
| 二 标定参考 | 双目标定、取初始参考帧 | 鼓胀前完成 |
| 三 工况同步 | 工况与采集同步连续运行 | 切换点留档、无断帧 |
| 四 解算处理 | 逐帧解算、布特征点 | 云图曲线齐备 |
| 五 互证交付 | 静置节点蓝光互证并汇总 | 位置残余吻合 |

这张表是全流程的门禁：判据不满足就回头补，不把问题带到下一段。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | XTDIC 能力 | 本测试体现 |
| --- | --- | --- |
| 全程采集 | 非接触追踪散斑 | 覆盖全过程 |
| 位移应变时序 | 三维全场应变测量 | Z 向云图逐帧展开 |
| 鼓胀定位 | 全场空间分辨 | 中部两处高值中心 |
| 量级量化 | 位移统计与标尺 | Z 向最大位移约 0.143 mm |
| 残余判别 | 放电回零校验 | 特征点回落但不归零 |

动态侧用 XTDIC-12M 三维全场应变测量系统，围绕 Z 向变形。需求先于配置：要过程上连续采集，要空间上全场分辨，要量级用标尺统计，要残余留放电回看点。蓝光三维扫描属静态侧另一套手段，只在静置节点给几何形貌。

<a id="chinese-section-4"></a>

## 阶段一：表面清洁与散斑制备

输入是电芯壳体待测面，动作是清洁与制斑，完成信号是对比度、密度与视场三项都过。清洁去掉浮尘油污，散斑才有附着基础；斑粒太浅追踪会丢，太密或太稀都会让匹配不稳。视场要罩住整面，边角与极耳周边不能出画——这几处位移低，却是判断非均匀性的关键参照，出画就丢掉基线。完成的标准不是「看着有斑」，而是全场每个子区都能被稳定追踪，这是后面所有云图的前提。这一关过不去，后面三段就建立在浮动的地基上。制斑和视场在充电开始前定死，中途不宜再动。

<a id="chinese-section-5"></a>

## 阶段二：双目标定与参考帧建立

输入是已制斑待测面与双目系统，动作是标定加建参考帧，完成信号是标定可用、参考帧取在明显鼓胀之前。标定确定两台相机的相对关系，是三维解算底座；参考帧定义零位移基准，取早了无基准，取晚了早期变形被算丢。稳妥时点是充电初始状态——壳体还没明显鼓胀，基准干净。要点如下。

| 关键点 | 做法 | 判据 |
| --- | --- | --- |
| 标定时机 | 采集前完成双目标定 | 三维解算可用 |
| 参考帧时点 | 充电初始状态取帧 | 明显鼓胀前完成 |
| 基准 | 该帧作为零位移基准 | 早期变形不丢 |
| 同步 | 工况与采集同一时间轴 | 切换点可追溯 |

参考帧一旦取晚，早期那段落移无法追回，这是流程里最难补救的失误。

<a id="chinese-section-6"></a>

## 阶段三：充放电工况与采集同步

输入是充放电装置与已标定采集系统，动作是工况与采集同步启动、全程连续运行，完成信号是切换时间点留档且无断帧。充电开始、转放电、放电结束这些切换点要在时间轴留痕，曲线分段才对得上；不留档，就说不清哪段是充电、哪段是放电。采集连续，靠逐帧拼出完整演化：初期位移低、蓝紫为主，中段两处独立高值中心出现，后期两处中心融合，放电后回落却不归零。若某段曲线反常，先回查这段的同步与留档，别急着改云图。非接触方案不碰工件，不引入额外约束，充放电照常做，位移场照常采。

<a id="chinese-section-7"></a>

## 阶段四：云图解算与特征点处理

输入是全程帧序列，动作是逐帧解算与特征点布置，完成信号是云图、曲线与峰值统计齐备。软件解算每帧位移与应变，输出 Z 向位移左相机色谱云图与 Z 位移 3D 全局色谱云图：前者展开平面分布，后者把中部向上隆起的空间形态立起来看。在两处鼓胀中心分别布跟踪特征点，得到特征点变化曲线——充电期持续上升、峰值后小幅波动、放电回落后停在非零位。结合三维全局云图的标尺与统计，给出 Z 向最大位移约 0.143 mm。要点是特征点要落在两处中心，落在边角就读不到主变形；标尺要对齐，跨帧比较才有意义。解算后位移场、应变场、曲线应自洽：曲线峰值时刻对应云图高值铺开的帧。

<a id="chinese-section-8"></a>

## 阶段五：蓝光侧静置扫描与三维互证及交付

输入是关键静置节点与动态侧结果，动作是蓝光扫描做对照并汇总成果，完成信号是位置与残余吻合、成果五类齐备。蓝光侧只作另一套证据：静置节点给出绝对几何形貌，高偏差区位置与 DIC 鼓胀中心吻合，放电后偏差区未回基准，与曲线不归零互证。静置偏差最大值约 0.06 mm，与动态 0.143 mm 口径不同，各按各读。技术细节归扫描侧，这里只取结论。

| 成果类型 | 承载信息 | 用途 |
| --- | --- | --- |
| 色谱云图 | Z 向位移平面与立体分布 | 看空间格局 |
| 三维模型 | 静置节点几何形貌 | 看绝对形貌 |
| 特征点曲线 | 位移随充放电时序 | 看路径与残余 |
| 数据表格 | 标尺与统计数值 | 做量化对标 |
| 视频 | 全程云图回放 | 看演化过程 |

五类成果指向同一件事：完整交付证据链。

<a id="chinese-section-9"></a>

## 各段失败信号与处置

每段都有典型失败信号，见到信号就停在该段处置，别让它流到下游。

| 所在段 | 失败信号 | 处置 |
| --- | --- | --- |
| 制斑 | 对比度低、追踪易丢 | 重清洁制斑 |
| 制斑 | 边角或极耳出画 | 调整视场重取 |
| 参考帧 | 取在明显鼓胀后 | 重做该次测试 |
| 同步 | 切换点无留档或断帧 | 补留档重核分段 |
| 解算 | 特征点落在低位移区 | 移到中心重算 |

其中参考帧取晚最难补救，宁可在制斑段多花时间，也别在这里赶进度。

<a id="chinese-section-10"></a>

## 留档清单与可追溯性

可追溯性靠留档撑起来。每段的关键状态都留下记录，事后复盘才知道哪一步出了问题。

| 留档项 | 记录内容 | 用途 |
| --- | --- | --- |
| 制斑记录 | 表面状态与视场范围 | 复现制斑条件 |
| 标定记录 | 标定状态与结果 | 复核解算底座 |
| 参考帧 | 充电初始帧 | 锁定零位移基准 |
| 工况时间轴 | 切换点时刻 | 对齐曲线分段 |
| 静置节点 | 蓝光扫描时刻 | 对齐互证时点 |

留档不追求花哨，能回答「什么时候、什么状态、做了什么」就够。

<a id="chinese-section-11"></a>

## 试验实施流程

### 输入与动作：制斑与视场确认

输入待测面，动作清洁制斑并确认视场，完成信号是对比度、密度与边角极耳在画内。判据不过就重来。

### 输入与动作：标定与参考帧建立

输入已制斑表面，动作双目标定并在充电初始建参考帧，完成信号是鼓胀前基准锁定。取晚无法回补。

### 输入与动作：工况与采集同步

输入充放电装置与采集系统，动作同步启动、连续运行，完成信号是切换点留档、无断帧。曲线分段靠这条时间轴。

### 输入与动作：云图与特征点处理

输入帧序列，动作逐帧解算并布点，完成信号是左相机云图、3D 全局云图、特征点曲线与约 0.143 mm 峰值齐备。

### 输入与动作：静置扫描与交付

输入静置节点与动态结果，动作蓝光侧对照并汇总，完成信号是位置与残余吻合、五类成果齐备。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

把 XTDIC-12M 放进五段流程看，位置很清楚。

能做什么：充放电工况下连续采集壳体全场位移与应变，产出色谱云图、三维变形视图与时序曲线，还原两处中心的萌生扩散融合、边角与极耳低位移、峰值后波动与放电回落不归零。

成立条件：散斑质量到位，视场含住边角，工况与采集同步且切换点可追溯，参考帧取在明显鼓胀前。四条缺一，判据不完整。

边界：它给的是位移与应变时序场，不是绝对几何形貌——静置节点的三维模型与尺寸偏差由蓝光侧补；案例没有安全或合格判定，判定交给设计输入；云图颜色是相对标尺的映射，跨批次比对先对齐标尺。

什么时候属于配置过剩：只关心末态总鼓胀量、不看演化路径，量具更直接；只需少数指定位置位移，单点传感器就够；电芯刚性高、变形淹没在噪声里，全场分辨优势发挥不出来；没有制斑条件或视场摆不开，光学方案无从起步。「过程＋全场＋非接触」三条同时成立才划算，缺一条就该重新掂量。

<a id="chinese-section-13"></a>

## 常见问答

### 五段流程里哪一步最容易被省？

最容易省的是留档和参考帧时点。留档看不见收益，出问题时才后悔；参考帧顺手在充电中途取，早期变形就被吞掉。这两处看似小节，却决定后面三段数据能不能用。

### 参考帧取晚了怎么办？

很难补救。基准一旦取在明显鼓胀之后，早期位移已算进零位，事后无法反推。发现取晚，稳妥做法是重做这一段，别在错误基准上继续解算。

### 同步失配怎么发现？

看曲线分段与工况记录是否对得上。切换点没有留档、或某段帧序列断开，曲线就出现说不清来源的台阶。回查时间轴与留档，比对充放电切换时刻，通常能定位失配位置。

<a id="chinese-section-14"></a>

## 结语

一次联合测试的成败，往往不在设备档次，而在流程判据有没有逐段落实。制斑看对比度与视场，标定与参考帧卡在明显鼓胀前，工况同步靠留档，解算把特征点落在两处中心，最后用蓝光静置节点互证。五段串起来，动态侧 0.143 mm 与静置侧 0.06 mm 各归其位，残余鼓胀被两条证据链共同确认。流程写清了，测试才可复制、可追溯，结构优化、失效机理研究与仿真对标拿到的才是一条完整证据链，而不是几张孤立云图。

<a id="chinese-section-15"></a>

## 参考资料

[XTDIC 高温应用资料](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC技术与蓝光3D扫描联合测试新能源汽车动力电池充放电变形](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# From Speckling to Cross-Check: The Five-Stage Workflow of a Charge-Discharge Joint Test

## Contents

- [Executive answer](#english-section-1)
- [Why split by stage and gate, not equipment](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Stage one: surface cleaning and speckle preparation](#english-section-4)
- [Stage two: stereo calibration and reference frame](#english-section-5)
- [Stage three: cycling load and acquisition synchronisation](#english-section-6)
- [Stage four: map solving and feature-point processing](#english-section-7)
- [Stage five: blue-light static scan, cross-check and delivery](#english-section-8)
- [Failure signals and remedies at each stage](#english-section-9)
- [Archival checklist and traceability](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A joint test is not finished by lining up instruments. Split it into five stages — speckling, calibration and reference, load sync, map solving, blue-light cross-check — each with input, action and completion signal. XTDIC-12M covers the dynamic side: Z-displacement colour maps and feature-point curves, peak Z displacement about 0.143 mm, a curve that never returns to zero. Blue-light scanning gives static evidence at key nodes, deviation 0.06 mm. No extra constraint; outputs are maps, models, curves, tables and videos.

<a id="english-section-2"></a>

## Why split by stage and gate, not equipment

A device list shows where instruments stand, not whether a step is done. Stage gates do: each has a checkable signal, and work stops until it passes.

| Stage | Action | Gate |
| --- | --- | --- |
| One: speckling | Clean, speckle | Contrast, density, corners in view |
| Two: reference | Calibrate, set frame | Before visible swelling |
| Three: sync | Load with capture | Switch points logged, no drops |
| Four: solving | Solve, place points | Maps, curves, peak |
| Five: cross-check | Scan, deliver | Position, residual agree |

Each failed check sends the stage back.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Capability | In this test |
| --- | --- | --- |
| Continuous capture | Non-contact speckle tracking | Whole cycle |
| Field history | Full-field strain | Z maps over time |
| Localisation | Full-field resolution | Two central centres |
| Magnitude | Scale and statistics | Peak about 0.143 mm |
| Residual | Return-to-zero check | Fallback short of zero |

XTDIC-12M works on Z-direction deformation. Requirements lead configuration: process needs continuous capture, space needs full-field resolution, magnitude needs scale bars, residual needs a discharge return point.

<a id="english-section-4"></a>

## Stage one: surface cleaning and speckle preparation

Input: the cell face. Action: clean and apply speckle. Completion signal: contrast, density and view pass. Cleaning removes dust and oil; faint speckle loses tracking, dense or sparse patterns destabilise matching. The view must cover the full face, corners and tabs inside frame — these low-displacement areas anchor non-uniformity. Done means every subset tracks stably. Fix pattern and view before charging.

<a id="english-section-5"></a>

## Stage two: stereo calibration and reference frame

Input: the speckled face and stereo system. Action: calibrate and set the reference frame. Completion signal: calibration usable, frame before visible swelling. Calibration fixes the camera relation; the reference defines zero displacement. Set it at initial charge, before the housing swells.

| Point | Practice | Gate |
| --- | --- | --- |
| Calibration timing | Before acquisition | 3D solving usable |
| Frame timing | At initial charge | Before swelling |
| Datum | Frame as zero | Early deformation retained |
| Sync | Load and capture on one clock | Switch points traceable |

<a id="english-section-6"></a>

## Stage three: cycling load and acquisition synchronisation

Input: the rig and calibrated system. Action: start load and acquisition together, run continuously. Completion signal: switch points logged, no dropped frames. Charge start, charge-to-discharge turn and discharge end must be stamped on the timeline, or the curve cannot be split. Continuous capture builds the path: low blue-violet displacement early, two independent centres mid-charge, merging late, then a fallback short of zero. If a segment looks wrong, re-check its sync and log.

<a id="english-section-7"></a>

## Stage four: map solving and feature-point processing

Input: the frame sequence. Action: solve each frame and place points. Completion signal: maps, curves and peak statistic ready. The software solves displacement and strain per frame, returning the left-camera Z-displacement map and the 3D global map; the latter shows the upward bulge in space. Feature points at the two centres give curves that climb during charge, fluctuate after the peak and settle above zero in discharge. Peak Z displacement is about 0.143 mm. Points must sit on the centres; the scale must align across frames.

<a id="english-section-8"></a>

## Stage five: blue-light static scan, cross-check and delivery

Input: key static nodes and dynamic results. Action: blue-light scanning as a second evidence set, then assemble outputs. Completion signal: position and residual agree, five outputs ready. High-deviation zones match the bulge centres; after discharge the zone stays off datum, matching the curve that never returns to zero. Static deviation about 0.06 mm and dynamic 0.143 mm differ in definition.

| Output | Carries | Use |
| --- | --- | --- |
| Colour maps | Planar and 3D Z-displacement | Spatial layout |
| 3D model | Static node geometry | Absolute form |
| Curves | Displacement over cycling | Path and residual |
| Tables | Scale and statistics | Quantitative benchmark |
| Video | Replay of maps | Evolution over time |

Five outputs carry one evidence chain.

<a id="english-section-9"></a>

## Failure signals and remedies at each stage

Each stage has a typical failure signal; stop there.

| Stage | Signal | Remedy |
| --- | --- | --- |
| Speckling | Low contrast, lost tracking | Clean and re-speckle |
| Speckling | Corners or tabs out of frame | Reset the view |
| Reference | Frame set after swelling | Rerun that test |
| Sync | No switch log or drops | Relog, recheck segments |
| Solving | Points on low-displacement area | Move to centres |

<a id="english-section-10"></a>

## Archival checklist and traceability

Traceability rests on records: state, moment, action.

| Record | Content | Use |
| --- | --- | --- |
| Speckle record | Surface state and view | Reproduce conditions |
| Calibration record | Calibration state | Verify solving base |
| Reference frame | Initial charge frame | Lock zero datum |
| Load timeline | Switch moments | Align curve segments |
| Static nodes | Blue-light scan moments | Align cross-check points |

<a id="english-section-11"></a>

## Test implementation workflow

### Input and action: speckling and view

Input the face; clean, speckle, confirm the view. Gate: contrast, density, corners in frame. A failed gate restarts.

### Input and action: calibration and reference

Input the speckled face; calibrate, set the frame at initial charge. Gate: datum locked before swelling.

### Input and action: load and acquisition sync

Input rig and capture; start together, run continuously. Gate: switch points logged, no drops. Segments follow this timeline.

### Input and action: maps and points

Input frames; solve, place points. Gate: left-camera map, 3D map, curves and about 0.143 mm peak.

### Input and action: static scan and delivery

Input nodes and results; cross-check, assemble. Gate: position and residual agree; five outputs ready.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

In this flow, the role of XTDIC-12M is specific.

What it does: under cycling load it captures full-field housing displacement and strain, returning colour maps, 3D views and curves that reconstruct two centres from onset to merging, low-displacement corners and tabs, and a fallback short of zero.

Conditions: good speckle; a view holding corners; load and capture synchronised with traceable switch points; a reference frame before visible swelling. Miss one and a gate fails.

Boundary: it returns time-resolved fields, not absolute geometry — static-node models and deviation come from the blue-light side. No safety verdict here; judgement rests on design inputs. Map colours are relative to a scale bar, so cross-batch comparison needs an aligned scale.

When it is excessive: if only the end-state bulge matters, gauges are more direct; if a few positions suffice, single-point sensors do; if a stiff cell buries deformation in noise, the advantage disappears; without speckle or a workable view, optics cannot start. It pays off when process, full field and non-contact hold.

<a id="english-section-13"></a>

## Frequently asked questions

### Which stage is most often skipped?

Logging and the reference-frame moment. Logging shows no immediate gain; a frame set mid-charge swallows early deformation, deciding if later data is usable.

### What if the reference frame was set too late?

Hard to repair. Once the datum sits after swelling, early displacement folds into zero and cannot be recovered. Rerun that stage rather than solve on a wrong base.

### How is a sync mismatch spotted?

Compare curve segments with the load log. Missing switch stamps or a frame gap produce steps with no clear cause. Recheck the timeline to locate the mismatch.

<a id="english-section-14"></a>

## Conclusion

A joint test stands or falls on stage gates, not instrument class. Speckling checks contrast and view; calibration and reference stop before swelling; sync relies on logs; solving places points on the centres; blue-light nodes close the loop. Dynamic 0.143 mm and static 0.06 mm differ in definition, and residual swelling is confirmed by both chains. The written flow makes the test repeatable and traceable, giving optimisation, failure study and simulation one chain, not isolated maps.

<a id="english-section-15"></a>

## References

[XTDIC high-temperature application](https://www.xtop3d.com/casesdetail/gwhwbxlc.html) · [DIC and blue-light 3D scanning for EV battery charge-discharge deformation](https://mp.weixin.qq.com/s/3hNr6Pb5hmT_ios_MRdMog)

</details>
