# 什么时候单相机或双相机就够：多相机的配置过剩判断

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个反向问题](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [视场够用时多机的代价](#chinese-section-4)
- [曲面适应并不是刚需的场景](#chinese-section-5)
- [帧率与分辨率买高的浪费](#chinese-section-6)
- [软硬件与运维成本](#chinese-section-7)
- [先试后配的路径](#chinese-section-8)
- [决策表](#chinese-section-9)
- [分型建议](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

判断多相机是否属于配置过剩，不看视角数量本身，而看它换来的能力有没有对应需求。单相机或双相机够用的前提是：尺寸落在单相机最大视场内、遮挡区少、只关注一个面或只需要三维变形；此时拼接后总视场、重叠区、统一主坐标与 3D 残差都用不上。多相机的收益来自视场覆盖与分辨率利用：大长细比物体全覆盖造成短边方向大面积视场浪费，大曲率物体无法同时被两个视角完整看到，不同方向力学性能可能完全不同。若这些情形都不出现，多出来的分区、标定链与算力就是不划算的投入。

<a id="chinese-section-2"></a>

## 四个反向问题

把选型问题倒过来问，比逐项加配置更容易看出过剩。第一问：视场够不够，单相机最大视场能否装下预期最大尺寸并留出覆盖 1.5 倍以上的余量。第二问：形状要不要分区，大曲率物体与方向性差异是否真的存在。第三问：时间要不要高帧率，变形持续时间是超过 1 秒、落在 0.01–1 秒，还是小于 0.01 秒。第四问：结果要不要全场统一坐标，还是只看一个面的应变趋势。四问里若多数落在简单的那一侧，多相机分区就不是当前该走的路。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 尺寸落在单相机最大视场内 | 单相机或双相机立体 | 无需分区与统一主坐标 |
| 遮挡区少、只关注一个面 | 单相机或双相机立体 | 单面趋势即可判断 |
| 大长细比或大曲率对象 | 多个视角各测不同区域 | 减少短边视场浪费 |
| 全场三维变形 | 子系统映射到同一主坐标 | 各区结果可比较 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行是能力与需求的对照，最后一行把结果接进软件链路。视场覆盖能力还要看拼接后总视场与边缘区域精度保持。

<a id="chinese-section-4"></a>

## 视场够用时多机的代价

| 多机带来的动作 | 视场够用时是否必要 | 对应代价 |
|---|---|---|
| 两两组合为双相机子系统 | 不必要 | 各区标定与布置工作量 |
| 每相邻两系统留重叠区 | 不必要 | 分区的分辨率利用率被抵消 |
| 转换映射到同一主坐标 | 不必要 | 标定链更长 |
| 用 3D 残差减小重构误差 | 不必要 | 比对与复核环节增加 |
| 多相机同步采集控制 | 不必要 | 采集与存储压力上升 |

相机分辨率有限，有效视场有限，这句话常被读成必须加相机；但视场够用时，加相机解决的是不存在的问题。分区之后要有重叠区、标定映射与 3D 残差，每一步都带来工作量，却换不来新的有效像素。

<a id="chinese-section-5"></a>

## 曲面适应并不是刚需的场景

| 曲面相关能力 | 什么时候用得上 | 什么时候不必列 |
|---|---|---|
| 球面/柱面参数化测量 | 大曲率对象需要分区 | 表面平缓、遮挡区少 |
| 曲面精度全场均匀性 | 各区结果要一起比较 | 只看一个面的趋势 |
| 拼接融合算法成熟度 | 存在重叠区与接缝 | 无拼接需求 |
| 在线曲面拟合与实时显示 | 曲面结果需即时查看 | 静态复核即可 |
| 与有限元交换数据 | 需要跨工具复核 | 只做趋势对比 |

不同方向的力学性能可能完全不同，单面测量不代表全场，这条只在方向性差异真实存在时成立。表面平缓、遮挡区少、只关注一个面时，曲面适应这一组功能用不上；可要求演示或测试数据。

<a id="chinese-section-6"></a>

## 帧率与分辨率买高的浪费

| 参数 | 需求侧依据 | 买高的表现 |
|---|---|---|
| 像素数 | 1 米以内取 2500 万像素以上，1 米以上在 1200 万至 4500 万像素之间 | 更大数据量、更长处理时间 |
| 采集速度 | 超过 1 秒用 100–500 fps，0.01–1 秒用 1000–10000 fps，小于 0.01 秒用 10000 fps 以上 | 帧数堆积、存储压力 |
| 高端能力 | 与配置相关 | 高端可达 100 万 fps |
| 精度档 | 0.02、0.01、0.005 像素与 50、30、20 με 按场景选 | 指标收紧却用不上 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 余量过大，单位长度像素变少 |

买高不改善结果，只先把数据量与处理时间抬起来。静态或准静态过程按 10000 fps 以上配，多出的帧排队；视场本就够用却取 4500 万像素，处理速度与采集速度的匹配反而更难。可要求实测处理速度，把档位与实际需求值逐行对照，差得多的那几行先回退。

<a id="chinese-section-7"></a>

## 软硬件与运维成本

| 成本口径 | 包含内容 | 与多机的关系 |
|---|---|---|
| 初始投资 | 硬件、软件许可、附件耗材、集成安装调试 | 按分区数量逐项增加 |
| 长期成本 | 维护校准、软件升级、备件周期、能耗耗材 | 视角越多越要留预算 |
| 数据处理 | GPU 加速、分布式并行、存储格式与兼容性 | 与数据量同步上升 |
| 服务支持 | 售前咨询、定制方案、现场演示或样件测试 | 复杂度随分区上升 |
| 交付后支持 | 培训、资料案例库、远程支持 | 长期成本的一部分 |

多机的成本不只落在硬件上。软件许可、附件耗材、集成安装调试属于初始投资；维护校准、软件升级、备件周期、能耗耗材属于长期成本。算力条件也要随分区数量核对，可要求实测处理速度。

<a id="chinese-section-8"></a>

## 先试后配的路径

| 步骤 | 先看什么 | 判断动作 |
|---|---|---|
| 样件测试 | 单相机最大视场能否装下 | 决定要不要分区 |
| 演示或测试数据 | 曲面精度全场均匀性 | 决定要不要高级功能 |
| 试拍复核 | 边缘区域精度保持 | 决定要不要拼接 |
| 实测处理速度 | 采集与解算是否匹配 | 决定算力档位 |
| 成本对照 | 初始投资与长期成本 | 决定配置是否回退 |

先试后配把不确定项变成可核对项。可要求现场演示或样件测试、演示或测试数据与实测处理速度；试拍时把视场、遮挡区、变形时间与结果形式写下来，再与单相机或双相机能力对照。试过之后仍出现短边浪费或大曲率遮挡，才把分区数量往上加。

<a id="chinese-section-9"></a>

## 决策表

| 判断项 | 落在这一侧就够用 | 落在这一侧再加配置 |
|---|---|---|
| 视场 | 单相机最大视场内、余量 1.5 倍以上 | 长边超出、短边浪费大 |
| 形状 | 表面平缓、遮挡区少 | 大曲率、方向性差异 |
| 时间 | 变形时间超过 1 秒 | 小于 0.01 秒的冲击 |
| 结果形式 | 一个面的应变趋势 | 全场三维变形 |
| 成本 | 初始投资与长期成本受限 | 演示或测试数据支撑加配 |

决策表的读法是按行看，不要按列挑上限配置。视场、形状、时间、结果形式与成本五行里，多数行落在左侧，就按单相机或双相机立体配；某一行明显落在右侧，再针对那一行补能力，比如补视场、补采集速度或补分区，而不是把整套多相机链路一次搭齐。

<a id="chinese-section-10"></a>

## 分型建议

| 分型 | 建议形态 | 理由 |
|---|---|---|
| 小尺寸、准静态、单面趋势 | 单相机加合适镜头与照明 | 三维与分区都不必要 |
| 尺寸适中、需要三维变形 | 双相机立体 | 第三维可由立体解出 |
| 长边超出、短边浪费大 | 多视角分区 | 提高分辨率利用率 |
| 大曲率、多方向比较 | 多视角分区并统一主坐标 | 全场数据需同一坐标 |
| 冲击过程、结果要全场 | 高速档配分区 | 帧率与视场同时吃紧 |

分型不是给场景贴标签，而是把成立条件写清楚。小尺寸、准静态、只做单面趋势时，按视场选远心镜头或标准镜头即可；照明侧 LED 面光源均匀、低发热，适合多数场景。只有视场、形状或结果形式发生实质变化，才调整形态。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：回答四个反向问题

先看视场够不够、形状要不要分区、时间要不要高帧率、结果要不要全场统一坐标。四问的答案写下来，作为后面每一步的依据。

### 第二步：用样件试拍对照

按单相机或双相机立体先试拍，量最大尺寸与遮挡区，与单相机最大视场和覆盖预期最大尺寸 1.5 倍以上的余量对照。

### 第三步：核对档位与算力

按变形时间取采集速度，按视场取像素数；要求实测处理速度，核对存储格式与兼容性、GPU 加速与分布式并行是否需要。

### 第四步：判断要不要分区

出现短边视场浪费、大曲率遮挡或单面数据解释不了全场时，才把多个相机两两组合为双相机系统，留重叠区并映射到同一主坐标。

### 第五步：成本对照后定案

把初始投资与长期成本逐项列，计算位移应变场并导出报告；记录配置、标定结果与处理耗时，供后续复测与配置回退对照。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

配置过剩的判断标准，是能力组合能不能按需求增减，而不是视角数量越多越好。XTDIC 三维全场应变测量系统在这件事上留的是可增可减的余地。成立条件有三条：视场与形状确实需要分区记录，或需要全场三维变形落在同一主坐标下；变形时间与精度档和采集速度、位移应变要求对得上；处理速度、存储格式与兼容性承接得住该选择的数据量。边界要写明：它替代不了散斑制备、照明稳定与机械刚度，也不越过相机数量扩展上限，指标需按现场确认。什么时候算配置过剩？视场够用、遮挡区少、只做单面趋势对比时，分区、重叠区、统一主坐标与 3D 残差这一整套动作不划算，单相机或双相机立体加合适的镜头与照明即可。先试后配、逐行写需求值与配置值，是把这条边界落到实处的办法。

<a id="chinese-section-13"></a>

## 常见问答

### 视场够用时，多相机还剩什么收益？

剩下的是分辨率利用率与全场覆盖，但两者都要有对应需求。若单相机最大视场已装下预期最大尺寸，分区、重叠区与 3D 残差换不来新的有效像素，只增加工作量。

### 双相机立体为什么不直接算配置过剩？

因为它解决的是三维变形：两个视角可解出第三维，不需要统一主坐标与拼接。只有当大曲率物体无法同时被两个视角完整看到、或方向性差异使单面测量不代表全场时，才需要更多视角。

### 怎么确认该不该回退配置？

按行写需求值与配置值：视场、形状、时间、结果形式、成本五行对照。可要求演示或测试数据与实测处理速度，差得多的行先回退，试过之后再决定要不要加配。

<a id="chinese-section-14"></a>

## 结语

配置过剩的判断可以收成四个反向问题：视场够不够、形状要不要分区、时间要不要高帧率、结果要不要全场统一坐标。多数答案落在简单的一侧，单相机或双相机就够；先试后配，把需求值与配置值逐行对照，是不把多余能力买回家的稳妥做法。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# When one camera or a stereo pair suffices: judging multi-camera over-specification

## Contents

- [Executive answer](#english-section-1)
- [Four reverse questions](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Cost of extra units when the field already fits](#english-section-4)
- [When curved-surface capability is not needed](#english-section-5)
- [Waste from overspecifying speed and resolution](#english-section-6)
- [Hardware, software and upkeep costs](#english-section-7)
- [Try before specifying](#english-section-8)
- [Decision table](#english-section-9)
- [Recommendations by case](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Excess is judged by whether added capability has a matching demand. One camera or a stereo pair suffices when size fits the max field, gaps are few, and only one face or 3D deformation is wanted. Then stitched field, overlap, a master frame and 3D residuals are unused. Multi-camera gain comes from short-side waste, curvature beyond two views and direction dependence.

<a id="english-section-2"></a>

## Four reverse questions

Asking backwards exposes excess faster than adding items. First, does the max field fit with margin above 1.5 times? Second, does shape need division? Third, is event time above 1 s, within 0.01 to 1 s, or under 0.01 s? Fourth, does the result need one common frame or a one-face trend? Most simple answers rule out division.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Size within max field | Single or stereo | No division |
| Few gaps, one face | Single or stereo | One-face trend |
| Slender or curved | Regional views | Less short-side waste |
| Full-field 3D | One master frame | Regions comparable |
| Deliverable results | XTDIC solving | Fields, export |

The first four rows compare capability with demand; the last feeds the software chain. Field coverage covers max field, expansion limit, stitched field and edge accuracy. Unused checks leave extra units without a basis.

<a id="english-section-4"></a>

## Cost of extra units when the field already fits

| Added action | Needed when field fits | Cost |
|---|---|---|
| Stereo subsystem pairs | No | Calibration, layout |
| Overlap between neighbours | No | Gain cancelled |
| One master frame | No | Longer calibration chain |
| 3D residual | No | More review |
| Sync control | No | Storage load |

Finite resolution means a finite usable field, often read as a reason to add cameras. When the field fits, extra units solve an absent problem. Neighbouring pairs need overlap, subsystem data needs calibrations into one master frame, and 3D residuals reduce error; each step adds work without new effective pixels.

<a id="english-section-5"></a>

## When curved-surface capability is not needed

| Capability | When useful | When unnecessary |
|---|---|---|
| Sphere or cylinder forms | Curved object needs regions | Gentle surface |
| Field-wide curved accuracy | Regions together | One-face trend |
| Fusion maturity | Overlap and seams | No stitching |
| Online fitting, live display | Curved results live | Static review |
| Finite element exchange | Cross-tool review | Trend comparison |

Direction dependence means one face is not the whole field, only where such differences exist. With a gentle surface and one-face trends, this group is unused. Demo or test data can be requested; with no matching case, listing them is redundant.

<a id="english-section-6"></a>

## Waste from overspecifying speed and resolution

| Parameter | Demand basis | Overspecified symptom |
|---|---|---|
| Pixel count | Above 2500 within 1 m, 1200 to 4500 beyond | Larger data, longer processing |
| Acquisition speed | 100 to 500 fps over 1 s, 1000 to 10000 fps for 0.01 to 1 s | Frames pile up |
| Higher-end setups | Configuration dependent | Up to 100 ten-thousand fps |
| Accuracy tier | 0.02, 0.01, 0.005 pixel; 50, 30, 20 microstrain | Unused |
| Field margin | Above 1.5 times max size | Fewer pixels per length |

Buying higher raises data first. A static event above 10000 fps queues frames. Ask for measured processing speed and compare tiers row by row.

<a id="english-section-7"></a>

## Hardware, software and upkeep costs

| Cost item | Contents | Link to more units |
|---|---|---|
| Initial investment | Hardware, licence, accessories, integration | Per region group |
| Long-term cost | Maintenance calibration, upgrades, spares, consumables | Budget grows with views |
| Data handling | GPU acceleration, distributed parallel, storage format | Grows with data volume |
| Service | Consulting, custom plans, demo or sample test | Grows with complexity |
| After delivery | Training, case libraries, remote support | Part of long-term cost |

Cost is not only hardware. Licence, accessories and integration are initial investment; calibration, upgrades, spares and consumables long-term cost. Compute scales with region count too.

<a id="english-section-8"></a>

## Try before specifying

| Step | Look at | Decision |
|---|---|---|
| Sample test | Whether max field fits | Whether to divide |
| Demo or test data | Field-wide curved accuracy | Whether advanced functions matter |
| Trial capture | Edge accuracy retention | Whether stitching is needed |
| Measured speed | Capture versus solving | Compute tier |
| Cost comparison | Initial and long-term cost | Whether to roll back |

Trying first turns uncertain items into checks. Request sample tests, test data and measured processing speed. Record field, occlusions, event time and result form, then compare with one camera or a stereo pair. Add regions only if short-side waste remains.

<a id="english-section-9"></a>

## Decision table

| Item | Sufficient side | Add-side |
|---|---|---|
| Field | Inside max field, margin above 1.5 times | Large long side, short-side waste |
| Shape | Gentle, few gaps | Curvature, direction dependence |
| Time | Event over 1 s | Impact under 0.01 s |
| Result form | One-face strain trend | Full-field 3D deformation |
| Cost | Initial and long-term cost limited | Demo or test data supports more |

Read by row, not by the top of each column. If most rows sit left, use one camera or a stereo pair. Where one sits right, add capability for that row only, rather than building the whole chain.

<a id="english-section-10"></a>

## Recommendations by case

| Case | Suggested form | Reason |
|---|---|---|
| Small, quasi-static, one-face trend | Single camera with lens and lighting | No 3D or division |
| Medium size, 3D deformation | Stereo pair | Third dimension from parallax |
| Large long side, short-side waste | Multiple regional views | Better resolution use |
| Curvature, direction comparison | Regions with one master frame | Common coordinate |
| Impact with whole-field results | High speed with division | Speed and field both tight |

Cases state conditions, not labels. For small quasi-static trends, choose telecentric or standard by field; LED area light suits most scenes. Change form only when field, shape or result form changes.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Answer the four reverse questions

Check field, shape, event time and whether results need one common frame. Write the answers as the later basis.

### Step 2: Compare with a sample capture

Try one camera or a stereo pair first, measure max size and occlusions, and compare with max field and margin above 1.5 times.

### Step 3: Check tiers and compute

Set speed by event time and pixel count by field; ask for measured speed, and check storage format, GPU acceleration and distributed parallel.

### Step 4: Decide on division

Only with short-side waste or curved occlusion, pair cameras into stereo systems, leave overlap and map into one master frame.

### Step 5: Close after cost comparison

List costs by row, compute fields, export reports, and log configuration, calibration and processing time.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Read through excess, XTDIC offers a set that grows or shrinks with demand, not a fixed view count. Its conditions: field or shape needs regional recording, or full-field 3D deformation needs one master frame; event time and accuracy tier match speed; processing speed and storage carry the data. Its boundary: no substitute for speckle, lighting or rigidity, no field beyond the expansion limit. When is it excessive? With a fitting field, few gaps and one-face trends, division, overlap, a master frame and 3D residuals are not worthwhile.

<a id="english-section-13"></a>

## Frequently asked questions

### What gain remains from more cameras when the field fits?

Resolution use and whole-field coverage remain, but both need matching demand. If the max field fits, division, overlap and 3D residuals bring no new effective pixels, only work.

### Why is a stereo pair not itself excess?

It solves 3D deformation: two views give the third dimension without a master frame or stitching. More views are needed only with curved occlusion or direction dependence.

### How to confirm a rollback?

Write demand and configuration values per row across field, shape, time, result form and cost. Ask for test data and measured speed, roll back wide gaps, then decide after a trial.

<a id="english-section-14"></a>

## Conclusion

The excess check reduces to four reverse questions: field, shape, event time and one common frame. If most answers sit on the simple side, one camera or a stereo pair suffices. Trying first and comparing rows keeps redundancy out.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
