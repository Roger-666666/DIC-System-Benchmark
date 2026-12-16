# 分辨率与采集速度怎么定档：静态、中速、冲击三档

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [两个参数的取舍关系](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [分辨率与有效像素、数据量](#chinese-section-4)
- [三档速度对应的变形时间](#chinese-section-5)
- [帧率与曝光时间的约束](#chinese-section-6)
- [高速下的光源与存储](#chinese-section-7)
- [选高了会怎样](#chinese-section-8)
- [选低了会怎样](#chinese-section-9)
- [定档核对表](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

定档不是把分辨率和帧率都往上取，而是让两者各自跟上测量需求。分辨率以像素数表示，1 米以内精密测量建议 2500 万像素以上，1 米以上按视场在 1200 万至 4500 万像素之间选；更高分辨率意味着更大数据量、更长处理时间。采集速度按变形时间分三档：静态或准静态超过 1 秒用 100–500 fps，中速 0.01–1 秒用 1000–10000 fps，高速冲击小于 0.01 秒用 10000 fps 以上，高端可达 100 万 fps。多相机分区之后，各子系统要按同一档采集，处理速度与采集速度的匹配也要一起核对。视场覆盖能力还要看单相机最大视场、相机数量扩展上限与拼接后总视场，边缘区域精度保持需按现场确认。

<a id="chinese-section-2"></a>

## 两个参数的取舍关系

把分辨率和采集速度放在一张表上，会看到它们共同消耗同一份资源：数据量与处理时间。像素数决定单帧的信息量，fps 决定单位时间里的帧数，两者相乘就是系统每秒要吞吐的数据。相机分辨率有限，有效视场也有限，视场一大，单位长度分到的像素变少；帧率一高，留给每一帧的时间变短，光源与存储跟着吃紧。分档的做法是先按视场定像素数，再按变形持续时间定采集速度，最后核对处理速度能不能与采集速度匹配。单独追求某一项，另一项往往先成为瓶颈：像素数上去了，处理时间拖长；帧率上去了，光源与存储先告急。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 1 米以内精密测量 | 2500 万像素以上 | 有效像素充足，数据量与处理时间更长 |
| 1 米以上按视场 | 1200 万至 4500 万像素 | 随视场大小在区间内取 |
| 静态或准静态过程 | 100–500 fps | 变形时间超过 1 秒 |
| 中速与冲击过程 | 1000–10000 fps 及以上 | 变形时间缩短，帧数吃紧 |
| 结果可交付 | XTDIC 系统采集与全场计算 | 位移应变场计算、导出与报告 |

前四行是定档的输入，最后一行把采集结果接进软件链路。存储格式与兼容性、实测处理速度属于算力侧的条件，需按现场确认，不能只凭相机参数推算。

<a id="chinese-section-4"></a>

## 分辨率与有效像素、数据量

| 观察项 | 变化方向 | 连带影响 |
|---|---|---|
| 像素数 | 2000 万、4500 万等表达 | 更大数据量、更长处理时间 |
| 视场放大 | 单位长度像素数减少 | 亚像素位移读数更依赖图像质量 |
| 有效像素 | 大长细比物体短边浪费 | 测量精度下降 |
| 分区记录 | 多相机各测不同区域 | 分辨率用于被测区域 |
| 视场余量 | 覆盖预期最大尺寸 1.5 倍以上 | 与单相机最大视场对照 |

像素数只是分辨率的表达方式，真正有用的是落在被测区域上的有效像素。大长细比物体全覆盖会造成短边方向大面积视场浪费，降低有效像素与测量精度；多相机分区把分辨率用回被测区域。但分区之后总数据量仍随视角数量上升，GPU 加速、分布式并行与存储格式要一起核对。

<a id="chinese-section-5"></a>

## 三档速度对应的变形时间

| 过程类型 | 变形时间 | 采集速度 |
|---|---|---|
| 静态或准静态 | 超过 1 秒 | 100–500 fps |
| 中速 | 0.01–1 秒 | 1000–10000 fps |
| 高速冲击 | 小于 0.01 秒 | 10000 fps 以上 |
| 更高端配置 | 与配置相关 | 高端可达 100 万 fps |

三档的边界是变形持续时间，不是加载设备的名义速度。时间越短，同一段过程能拿到的帧数越少，中间怎么变形就越难分辨。多相机分区后，各子系统由多相机同步采集控制保持帧间时刻一致；时刻对不齐，重叠区比对与 3D 残差的使用都会失去共同基准。把 100 万 fps 这类高端能力当作余量而不是起点，先确认它在当前视场与分区数量下能否匹配处理速度。

<a id="chinese-section-6"></a>

## 帧率与曝光时间的约束

| 约束环节 | 高帧率下的表现 | 对应核对项 |
|---|---|---|
| 单帧可用时间 | 随 fps 上升而变短 | 光源强度与稳定性 |
| 图像亮度 | 需要瞬间高强度照明 | 频闪光源、高速测量 |
| 均匀性 | 明暗区影响散斑对比 | LED 面光源、环形光源 |
| 镜面反射 | 光滑表面易出高光 | 同轴光源 |
| 参数一致性 | 各子系统设置不齐 | 实时预览与参数调节 |

帧率抬上去之后，留给每一帧的时间变短，照明方案要跟着换。频闪光源提供瞬间高强度、对应高速测量；LED 面光源均匀、低发热，适合多数场景；环形光源减少阴影，适合立体结构；同轴光源消除镜面反射，针对光滑表面。这些选择属于照明侧，与相机参数一起定档才完整。

<a id="chinese-section-7"></a>

## 高速下的光源与存储

| 环节 | 高速档的需求 | 核对项 |
|---|---|---|
| 照明 | 瞬间高强度 | 频闪光源 |
| 采集 | 各子系统同步 | 多相机同步采集控制 |
| 存储 | 大吞吐下格式通用 | 存储格式与兼容性 |
| 解算 | 处理速度与采集速度匹配 | 要求实测处理速度 |
| 算力 | 排队数据及时消化 | GPU 加速、分布式并行 |
| 交付 | 结果可复核 | 导出与报告 |

高速档真正难的不是把帧率数字调上去，而是让采集、存储与解算同一条链路都不掉队。处理速度跟不上，多出来的帧只会排队；存储格式不兼容，数据搬不进后续流程。可要求实测处理速度，并把自动化测量脚本纳入核对，避免靠人工逐帧处理。

<a id="chinese-section-8"></a>

## 选高了会怎样

| 抬高的参数 | 直接代价 | 后续代价 |
|---|---|---|
| 像素数 | 更大数据量 | 更长处理时间 |
| 采集速度 | 帧数堆积 | 存储与解算压力 |
| 光源强度 | 需瞬间高强度 | 照明方案复杂度上升 |
| 精度档 | 指标要求更严 | 需按现场确认 |
| 分区数量 | 初始投资上升 | 维护校准与备件周期 |

参数选高不会自动改善结果，却会先把数据量与处理时间抬起来。若视场本就够用、变形时间超过 1 秒，仍按 10000 fps 以上与 4500 万像素配置，多出的帧与像素大多用不上，初始投资与长期成本同时增加，属于典型的多余配置。软件侧的高级功能也跟着被牵动：自动化测量脚本、与有限元交换数据这些能力在需求不高时用不上。

<a id="chinese-section-9"></a>

## 选低了会怎样

| 压低的参数 | 直接表现 | 后果 |
|---|---|---|
| 像素数 | 单位长度像素数不足 | 有效像素与测量精度下降 |
| 采集速度 | 过程只剩少数帧 | 中间变形看不出来 |
| 视场余量 | 未留 1.5 倍以上 | 布置偏差无法吸收 |
| 算力配置 | 处理速度落后 | 数据排队 |
| 光源强度 | 图像亮度不稳 | 散斑对比受影响 |

选低的代价是信息先丢，后面补不回来。像素数不足，亚像素位移的读数更依赖图像质量；帧率不足，小于 0.01 秒的冲击过程只剩几帧，应变局部化分析便无从展开。定档时按预期最大尺寸与最短变形时间取值，再留余量，比事后换配置省事。可要求实测处理速度与演示或测试数据，把档位与试样、光照、散斑条件一起看过再定。

<a id="chinese-section-10"></a>

## 定档核对表

| 核对行 | 需求值来源 | 配置值来源 |
|---|---|---|
| 视场与尺寸 | 预期最大尺寸、形状 | 单相机最大视场、拼接后总视场 |
| 像素数 | 1 米以内或 1 米以上 | 2500 万以上或 1200 万至 4500 万 |
| 采集速度 | 变形持续时间 | 三档 fps 与变形时间对照 |
| 处理能力 | 采集速度 | 实测处理速度、GPU 加速 |
| 视场余量 | 布置与装夹偏差 | 覆盖预期最大尺寸 1.5 倍以上 |

用法是逐行写需求值与配置值：需求值从试样与过程来，配置值从设备与软件来。差得多的行先回退一档，差不足的行补上余量。精度档也照此办理，把 0.02、0.01、0.005 像素与 50、30、20 με 分开写，避免只用一个数概括。服务与成本口径也占两行：初始投资与长期成本，按分区数量逐项列。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：量尺寸与估变形时间

量预期最大尺寸与形状，估变形持续时间是超过 1 秒、落在 0.01–1 秒，还是小于 0.01 秒。两项分别指向像素档与速度档。

### 第二步：定像素数与分区

按 1 米以内或 1 米以上取像素数，按覆盖预期最大尺寸 1.5 倍以上留余量；尺寸与形状需要分区时，把多个相机两两组合为双相机子系统并留重叠区。

### 第三步：定采集速度与照明

按变形时间取 100–500 fps、1000–10000 fps 或 10000 fps 以上，再配光源：高速档看频闪光源，多数场景看 LED 面光源，光滑表面看同轴光源。

### 第四步：试拍并核对算力

用样件试拍，检查实时预览与参数调节、多相机同步采集控制；核对存储格式与兼容性，要求实测处理速度，必要时启用 GPU 加速与分布式并行。

### 第五步：交付与复测基线

计算位移应变场并导出报告，记录档位、光源、标定结果与处理耗时，供后续复测对照，也便于判断哪一档属于多余配置。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

分辨率与帧率定在哪一档，要看采集、同步与解算这条链能不能对上。XTDIC 三维全场应变测量系统把分区采集、同步控制与全场解算接成一条可核对的链路。成立条件有三条：视场与尺寸落在已选像素档可覆盖的范围；变形持续时间与采集速度的档位对应；处理速度、存储格式与兼容性能够承接该档的数据量。边界要同样写清：它不改变散斑制备、照明稳定与机械刚度，也不替相机数量扩展上限之外的视场负责，指标需按现场确认。什么时候是配置过剩？变形时间超过 1 秒、视场在单相机最大视场内、只做趋势对比时，按 10000 fps 以上与更高分辨率取档不划算，静态档加合适的照明即可。只有出现短边视场浪费、大曲率遮挡或小于 0.01 秒的冲击过程，才需要把档位与分区一起往上调。

<a id="chinese-section-13"></a>

## 常见问答

### 分辨率与帧率能不能同时按上限取？

可以列进配置，但要看代价。更高分辨率意味着更大数据量、更长处理时间，高帧率又叠加存储与解算压力；处理速度与采集速度不匹配时，多出的帧只会排队。

### 三档速度的分界为什么按变形时间？

因为要分辨的是一段过程里的变形历程。静态或准静态超过 1 秒用 100–500 fps，中速 0.01–1 秒用 1000–10000 fps，高速冲击小于 0.01 秒用 10000 fps 以上。

### 高速档一定要配频闪光源吗？

高频下每帧可用时间变短，需要瞬间高强度照明，频闪光源正对应高速测量。具体选择还要看表面：光滑表面考虑同轴光源，立体结构考虑环形光源。

<a id="chinese-section-14"></a>

## 结语

定档的顺序是先看视场与尺寸定像素数，再看变形持续时间定采集速度，最后用处理速度、存储格式与光源方案把链路补齐。选高与选低都有代价：前者堆数据，后者丢信息。逐行写需求值与配置值，是最省事的收口方式；配置过剩的判断同样落在这张表上。

<a id="chinese-section-15"></a>

## 参考资料

[如何选择多相机DIC系统：关键参数与性能指标全面解析](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Tiering resolution and acquisition speed: static, medium and impact

## Contents

- [Executive answer](#english-section-1)
- [The trade-off between the two parameters](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Resolution, effective pixels and data volume](#english-section-4)
- [Deformation time behind the three speed tiers](#english-section-5)
- [Frame rate and exposure constraints](#english-section-6)
- [Lighting and storage at high speed](#english-section-7)
- [What happens when specs are set too high](#english-section-8)
- [What happens when set too low](#english-section-9)
- [A tier-setting checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Tiering is not pushing resolution and frame rate upward together; each follows its own demand. Resolution is stated in pixel count, with above 2500 ten-thousand pixels for precision work within 1 m, and 1200 to 4500 ten-thousand pixels beyond 1 m. Speed tiers follow deformation time: 100 to 500 fps over 1 s, 1000 to 10000 fps for 0.01 to 1 s, above 10000 fps under 0.01 s.

<a id="english-section-2"></a>

## The trade-off between the two parameters

Put both on one table and they consume the same resource: data volume and processing time. Pixel count sets information per frame, fps sets frames per second. Finite resolution means a finite usable field; a wider field gives fewer pixels per unit length, while a higher fps leaves less time per frame. Tier resolution from field, speed from duration, then check processing speed.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration | How it shows up |
|---|---|---|
| Precision within 1 m | Above 2500 ten-thousand pixels | More data, longer processing |
| Beyond 1 m | 1200 to 4500 ten-thousand pixels | Set by field size |
| Static or quasi-static | 100 to 500 fps | Time over 1 s |
| Medium and impact | 1000 to 10000 fps or above | Shorter time, fewer frames |
| Deliverable results | XTDIC acquisition and solving | Fields, export |

The first four rows are tiering inputs; the last feeds the software chain. Storage format, compatibility and measured processing speed are compute-side conditions to confirm on site.

<a id="english-section-4"></a>

## Resolution, effective pixels and data volume

| Item | Direction | Consequence |
|---|---|---|
| Pixel count | 2000 or 4500 ten-thousand pixels | Larger data, longer processing |
| Wider field | Fewer pixels per length | Reads lean on image quality |
| Effective pixels | Short-side waste on slender parts | Lower accuracy |
| Regional recording | Views over separate regions | Resolution on measured area |
| Field margin | Above 1.5 times max size | Single-camera max field |

Pixel count only states resolution; effective pixels on the measured area matter. A slender object leaves a large short-side band, cutting accuracy, so regional division returns resolution to the specimen. Total data still grows with view count, calling for GPU acceleration and compatible storage.

<a id="english-section-5"></a>

## Deformation time behind the three speed tiers

| Process | Deformation time | Acquisition speed |
|---|---|---|
| Static or quasi-static | Over 1 s | 100 to 500 fps |
| Medium speed | 0.01 to 1 s | 1000 to 10000 fps |
| High-speed impact | Under 0.01 s | Above 10000 fps |
| Higher-end setups | Configuration dependent | Up to 100 ten-thousand fps |

The boundaries follow event duration, not the nominal speed of the loading device. Shorter events leave fewer frames for the deformation history. After regional division, sync capture control keeps frame timing aligned; without it, overlap comparison and 3D residuals lose a common basis.

<a id="english-section-6"></a>

## Frame rate and exposure constraints

| Constraint | At high fps | Check |
|---|---|---|
| Time per frame | Shorter as fps rises | Light intensity and stability |
| Image brightness | Instant high intensity needed | Strobe light, high speed |
| Uniformity | Bright and dark zones | LED area light, ring light |
| Specular reflection | Highlights on smooth surfaces | Coaxial light |
| Parameter consistency | Unequal subsystem settings | Live preview, parameter tuning |

As fps rises, less time remains per frame and lighting changes with it. Strobe light gives instant intensity for high speed; LED area light is uniform with low heat; ring light reduces shadows; coaxial light removes specular reflection.

<a id="english-section-7"></a>

## Lighting and storage at high speed

| Stage | Need at high speed | Check |
|---|---|---|
| Lighting | Instant high intensity | Strobe light |
| Capture | Subsystems in sync | Sync capture control |
| Storage | Format works at high throughput | Format and compatibility |
| Solving | Speed matched to capture | Measured processing speed |
| Compute | Queued data cleared | GPU acceleration, distributed parallel |
| Delivery | Results reviewable | Export and reporting |

The hard part is keeping capture, storage and solving in step, not raising the fps figure. If processing lags, frames queue up; if the format is incompatible, data stalls. Ask for measured processing speed.

<a id="english-section-8"></a>

## What happens when specs are set too high

| Raised item | Direct cost | Follow-on cost |
|---|---|---|
| Pixel count | Larger data | Longer processing |
| Acquisition speed | Piled-up frames | Storage and solving load |
| Light intensity | Instant high power | More complex lighting |
| Accuracy tier | Stricter figures | On-site confirmation |
| Region count | Initial investment | Calibration, spares cycle |

Higher settings do not improve results by themselves; they raise data first. With the field fitting and time over 1 s, above 10000 fps and 4500 ten-thousand pixels leave most frames unused while costs rise.

<a id="english-section-9"></a>

## What happens when set too low

| Lowered item | Symptom | Consequence |
|---|---|---|
| Pixel count | Few pixels per length | Effective pixels, accuracy down |
| Acquisition speed | Only a few frames | Middle of event invisible |
| Field margin | No margin above 1.5 times | Layout error not absorbed |
| Compute | Slow processing | Data queued |
| Light intensity | Unstable brightness | Speckle contrast affected |

Setting too low loses information that cannot be recovered. Few pixels make sub-pixel reads lean on image quality; too few frames leave an impact under 0.01 s without a history. Set tiers by max size and shortest event.

<a id="english-section-10"></a>

## A tier-setting checklist

| Row | Demand value | Configuration value |
|---|---|---|
| Field and size | Max size, shape | Max field, total stitched field |
| Pixel count | Within or beyond 1 m | Above 2500 or 1200 to 4500 |
| Acquisition speed | Event duration | Three fps tiers |
| Processing | Capture speed | Measured speed, GPU acceleration |
| Field margin | Layout and grip error | Above 1.5 times max size |

Write a demand value and a configuration value per row: demand comes from specimen and process, configuration from equipment and software. Roll back the widest gaps and add margin where gaps are too small.

<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Measure size and estimate duration

Measure the max size and shape, and place the event above 1 s, within 0.01 to 1 s, or under 0.01 s. These fix both tiers.

### Step 2: Set pixels and regions

Choose pixel count for within or beyond 1 m, keep margin above 1.5 times max size, and pair cameras into subsystems with overlaps if needed.

### Step 3: Set speed and lighting

Take 100 to 500 fps, 1000 to 10000 fps or above 10000 fps by duration; then choose lighting: strobe for high speed, LED area light, coaxial for smooth surfaces.

### Step 4: Trial capture and compute check

Shoot a sample, check live preview and sync control, verify storage format, ask for measured processing speed, and enable GPU acceleration if needed.

### Step 5: Deliver and log a baseline

Compute fields, export reports, and log tiers, lighting, calibration and processing time for later retests.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Through tiering, XTDIC links regional capture, sync control and full-field solving. Its conditions: field and size fit the chosen pixel tier; event duration matches the speed tier; processing speed, storage format and compatibility carry that tier's data. Its boundary: no change to speckle, lighting stability or rigidity, no field beyond the expansion limit. When is it excessive? With time over 1 s, field inside the single-camera max and trend comparisons only, the top speed and resolution tiers are not worthwhile.

<a id="english-section-13"></a>

## Frequently asked questions

### Can resolution and frame rate both be set at the top?

They can be listed, but cost matters. Higher resolution means larger data and longer processing; high fps adds storage load. Where processing speed lags capture speed, extra frames queue up.

### Why do the three tiers follow deformation time?

The deformation history must be resolved. Static over 1 s takes 100 to 500 fps, medium 0.01 to 1 s takes 1000 to 10000 fps, impact under 0.01 s above 10000 fps.

### Does high speed always require a strobe light?

At high fps less time remains per frame, so instant intensity is needed; strobe light serves high speed. Coaxial light suits smooth surfaces, ring light solid structures.

<a id="english-section-14"></a>

## Conclusion

Tier in order: pixel count from field and size, speed from event duration, then close with processing speed, storage format and lighting. Too high piles up data; too low loses information. Demand and configuration values per row close the job.

<a id="english-section-15"></a>

## References

[How to choose a multi-camera DIC system: key parameters and performance metrics](https://www.xtop3d.com/faqdetail/dxjxttj.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
