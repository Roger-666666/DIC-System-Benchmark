# 出云图之后：截面曲线、主应变与集中区怎么读，边界在哪

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [输出都有什么](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [截面应变曲线](#chinese-section-4)
- [最大主应变](#chinese-section-5)
- [应变集中区域](#chinese-section-6)
- [变形轨迹与三种输出形式](#chinese-section-7)
- [读图常见误读](#chinese-section-8)
- [DIC 不能直接给什么](#chinese-section-9)
- [后处理清单](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

云图出来之后，测量并没有结束，只是从算场量转到读场量。位移平滑微分输出全场应变场云图，之后的后处理与结果输出负责把场量整理成能读、能交付的形式：可提取截面应变曲线、最大主应变、应变集中区域与变形轨迹，可输出云图、数据表格与动画。提取是从场量里挑出关注的对象，输出是决定用哪种载体呈现，两者都不改变已经算出的位移场与应变场。以 XTDIC 三维全场应变测量系统为例，后处理排在链条末端，读图时遇到的疑问多数要顺着链条往回找，而不是在出图环节里打转。

<a id="chinese-section-2"></a>

## 输出都有什么

软件 DIC 相关计算的链尾是位移平滑微分，它交出全场应变场云图；后处理与结果输出接手后，把这份场量拆成两类东西：一类是可提取的结果，一类是可输出的载体。可提取的四项分别是截面应变曲线、最大主应变、应变集中区域、变形轨迹；可输出的三种形式分别是云图、数据表格、动画。

| 类别 | 内容 | 读的是什么 |
|---|---|---|
| 提取结果 | 截面应变曲线 | 沿截面的应变分布 |
| 提取结果 | 最大主应变 | 场量中的主应变 |
| 提取结果 | 应变集中区域 | 局部高值位置 |
| 提取结果 | 变形轨迹 | 随时间的位置变化 |
| 输出形式 | 云图 | 全场分布 |
| 输出形式 | 数据表格 | 可查阅的读数 |
| 输出形式 | 动画 | 变形过程 |

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 配置 / 能力 | 具体体现 |
|---|---|---|
| 全场应变分布 | 位移平滑微分 | 输出全场应变场云图 |
| 沿线变化 | 提取截面应变曲线 | 沿截面读出分布 |
| 场量中的主应变 | 提取最大主应变 | 从场量里挑出主应变 |
| 局部高值位置 | 提取应变集中区域 | 定位集中区域 |
| 随时间的位置变化 | 提取变形轨迹 | 读出过程 |
| 结果可查阅 | 数据表格、动画 | 交付与查阅 |
| 计算结果可信 | 前端链条完整 | 特征识别、成像、匹配、重建、追踪、微分 |

XTDIC 的配置把后处理放在末端，前面每一环解算出的场量就是它的数据来源；后处理不另起一套计算，也不与前端的坐标系和计算参数脱开。

<a id="chinese-section-4"></a>

## 截面应变曲线

截面应变曲线读的是沿截面的应变分布。它把全场应变场云图上的一条线取出来，让沿线变化以曲线的形式呈现，再落到数据表格里便于查阅。云图适合看整体分布，截面曲线适合看某一条线上的走势；两者看的是同一份场量，只是观察方式不同。取哪条截面由测量目的决定，曲线本身不产生新的场量。

| 项目 | 内容 | 交付形式 |
|---|---|---|
| 数据来源 | 全场应变场云图 | 云图、数据表格 |
| 读取对象 | 沿截面的应变分布 | 截面应变曲线 |
| 用途 | 看沿线变化 | 数据表格、云图 |

<a id="chinese-section-5"></a>

## 最大主应变

最大主应变是从场量里挑出的主应变，属于「提取」而不是「再算一次」。它把关注点从整片分布收拢到一个可比较的量上，便于在云图与数据表格之间对照。既然读的是位移平滑微分得到的应变场，主应变的数值就沿用前端链条的设定：ROI 决定算哪块，子集尺寸、网格步长与应变计算窗口决定场量的粒度与微分邻域。

| 项目 | 内容 | 与前端的关系 |
|---|---|---|
| 来源 | 全场应变场 | 位移平滑微分的输出 |
| 读取对象 | 场量中的主应变 | 沿用 ROI 与计算参数 |
| 交付 | 云图、数据表格 | 提取不改变场量 |

<a id="chinese-section-6"></a>

## 应变集中区域

应变集中区域读的是局部高值位置，也就是在整片分布里把值得关注的那块挑出来。它和截面应变曲线的区别在于观察维度：一个定位区域，一个沿线展开。云图适合呈现区域的位置，动画适合看这块区域随过程怎么变化；把集中区域从云图上读出来，并不等于重新计算了应变场。

| 项目 | 内容 | 呈现形式 |
|---|---|---|
| 读取对象 | 局部高值位置 | 云图 |
| 与曲线的区别 | 定位区域而非沿线展开 | 云图、数据表格 |
| 随过程变化 | 结合变形轨迹看 | 动画 |

<a id="chinese-section-7"></a>

## 变形轨迹与三种输出形式

变形轨迹读的是随时间的位置变化，把「每个时刻」这条时间线显式地摆出来；它对应解算每个时刻三维坐标网格、位移场与应变场这条主线，也对应序列图像时间域子集追踪给出的逐时刻结果。三种输出形式各有分工：云图看全场分布，数据表格提供可查阅的读数，动画把过程连起来。

| 内容 / 形式 | 读什么 | 对应环节 |
|---|---|---|
| 变形轨迹 | 随时间的位置变化 | 时间域子集追踪、各时刻场量 |
| 云图 | 全场分布 | 位移平滑微分 |
| 数据表格 | 可查阅的读数 | 后处理与结果输出 |
| 动画 | 变形过程 | 序列图像与逐时刻场量 |

<a id="chinese-section-8"></a>

## 读图常见误读

误读大多来自把「提取、输出」当成「重新计算」。云图上不好读，去调出图参数并不能改变场量；截面曲线出现起伏，要回到截面应变曲线所取的那条线以及前端链条去看；把动画当成新的测量结果，也会忽略它只是把逐时刻场量连起来播放。还有一类误读是把三种输出形式看成三套独立结果，于是在云图、数据表格、动画之间对数，却忘了它们读的是同一份位移场与应变场。后处理不改变已算出的场量，它只改变观察角度。

| 误读 | 混淆了什么 | 回查方向 |
|---|---|---|
| 靠调出图改善云图 | 把输出当成重算 | 回到前端链条 |
| 把起伏当成新结果 | 忽略曲线取自同一场量 | 查截面与微分环节 |
| 把动画当成新场量 | 混淆过程呈现与计算 | 查时间域子集追踪 |

<a id="chinese-section-9"></a>

## DIC 不能直接给什么

数字图像相关法给出的是由图像相关计算得到的全场位移与应变场：追踪随机散斑图案在变形前后的图像变化，经畸变校正、左右图像空间匹配、三维点云重建、序列图像时间域子集追踪与位移平滑微分，才得到云图。它不替代加载工况的记录，不改变特征识别给出的散斑图案质量，也不把成像没有记录到的图像序列补出来；ROI 之外的区域不参与计算，那里同样没有可读的场量。后处理能提取的四项内容都建立在这份场量上，因此读图结论的适用范围，也就是前端链条的适用范围；出现可疑的高值或断线，先核对特征、图像序列、匹配与微分，而不是在出图阶段修饰。换句话说，后处理清单里能列的检查项，都指向前端已经交付的场量，没有一项能凭空生成新数据。

<a id="chinese-section-10"></a>

## 后处理清单

| 检查项 | 看什么 | 通过的表现 |
|---|---|---|
| 场量来源 | 位移平滑微分的输出 | 云图与前端链条一致 |
| 提取内容 | 截面应变曲线、最大主应变、应变集中区域、变形轨迹 | 四项都取自同一场量 |
| 输出形式 | 云图、数据表格、动画 | 与阅读目的匹配 |
| 时间线 | 每个时刻的三维坐标网格、位移场、应变场 | 动画与轨迹连续 |
| 异常回查 | 特征、序列图像、匹配、微分 | 问题能落到具体环节 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 确认场量

核对位移平滑微分已输出全场应变场云图，确认前端的特征识别、成像、匹配、重建与时间域子集追踪都已完成。

### 提取四项结果

按测量目的提取截面应变曲线、最大主应变、应变集中区域与变形轨迹，确认它们取自同一份场量。

### 选输出形式

决定用云图看全场分布、用数据表格查读数、用动画看变形过程，三者按交付与查阅的需要使用。

### 核时间线

对照每个时刻的三维坐标网格、位移场与应变场，检查变形轨迹与动画在时间上连续，没有缺帧或断线。

### 回查异常

遇到可疑高值或曲线起伏，先回查特征、图像序列、匹配与微分环节，再决定是否重新提取或重新出图。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 三维全场应变测量系统把后处理放在流程末端：位移平滑微分交出全场应变场云图之后，截面应变曲线、最大主应变、应变集中区域与变形轨迹的提取，以及云图、数据表格、动画的输出，都在这份场量上完成，不与前段的坐标系和计算参数脱开。

成立条件：前端链条完整，图像上有可辨识的随机散斑图案与密集特征点，二维序列图像连续，ROI 与计算参数已设定，位移场已经算出。边界：后处理只改变观察角度，不产生新的场量；设备给不出加载工况记录，也补不回特征脱落、视场遮挡或序列中断丢掉的信息，可疑读数只能沿链条回溯。反向判断也清楚：只做一次定性看分布、不需要沿线曲线与过程动画时，把四项提取和三种输出形式全套铺开属于配置过剩，多出的整理动作换不来对应的信息量。

<a id="chinese-section-13"></a>

## 常见问答

### 后处理会改变算出来的应变场吗？

不会。位移平滑微分已经输出全场应变场云图，后处理与结果输出只是从中提取截面应变曲线、最大主应变、应变集中区域、变形轨迹，再以云图、数据表格、动画的形式呈现，观察角度变了，场量没变。

### 云图、数据表格、动画怎么分工？

看目的。云图看全场分布，数据表格提供可查阅的读数，动画把逐时刻的场量连成变形过程；三者都来自同一份位移场与应变场，不是三套独立的结果。

### 看到可疑高值该先查哪里？

先沿前端链条回查：特征是否可辨识、二维序列图像是否连续、左右图像空间匹配与三维点云重建是否可靠、位移平滑微分与应变计算窗口是否合适。后处理阶段只做提取与呈现，改出图方式不会改变场量本身。

<a id="chinese-section-14"></a>

## 结语

出云图之后的动作可以归成两句话：提取是从同一份场量里挑出截面应变曲线、最大主应变、应变集中区域与变形轨迹，输出是决定用云图、数据表格还是动画来呈现。云图看分布，曲线看沿线走势，数据表格供查阅，动画把逐时刻场量连成过程，各自都有清楚的用途，也都不会越过那份场量。把这两句话与前端链条分开看，读图的边界也就清楚了——场量从哪来，结论就只能用到哪。

<a id="chinese-section-15"></a>

## 参考资料

[DIC数字散斑测量技术原理与实现过程](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# After the contour map: reading section curves, principal strain and concentration regions

## Contents

- [Executive answer](#english-section-1)
- [What the outputs are](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Section strain curves](#english-section-4)
- [Maximum principal strain](#english-section-5)
- [Strain concentration regions](#english-section-6)
- [Deformation trajectories and three output forms](#english-section-7)
- [Common misreadings](#english-section-8)
- [What DIC cannot deliver directly](#english-section-9)
- [Post-processing checklist](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

The measurement does not end with the contour map; it moves from solving fields to reading them. Displacement smoothing and differentiation output the full-field strain contour map, and post-processing then organises that field into readable, deliverable forms.

<a id="english-section-2"></a>

## What the outputs are

Displacement smoothing and differentiation hand over the full-field strain contour map. Post-processing splits this field into extractable results and output forms: section strain curves, maximum principal strain, concentration regions and trajectories; contour maps, data tables and animations.

| Category | Content | What is read |
|---|---|---|
| Extracted result | Section strain curve | Strain distribution along a section |
| Extracted result | Maximum principal strain | Principal strain in the field |
| Extracted result | Strain concentration region | Location of a local high value |
| Extracted result | Deformation trajectory | Positional change over time |
| Output form | Contour map | Full-field distribution |
| Output form | Data table | Readings for review |
| Output form | Animation | Deformation process |

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Configuration / capability | How it shows up |
|---|---|---|
| Full-field strain distribution | Displacement smoothing and differentiation | Output the full-field strain contour map |
| Variation along a line | Extract a section strain curve | Read the distribution along a section |
| Principal strain in the field | Extract maximum principal strain | Select the principal strain from the field |
| Location of a local high value | Extract strain concentration regions | Locate the region |
| Positional change over time | Extract deformation trajectories | Read the process |
| Results for review | Data tables, animations | Delivery and review |
| Trustworthy computed result | Complete upstream chain | Features, imaging, matching, reconstruction, tracking, differentiation |

XTDIC puts post-processing at the end; the fields from every earlier link are its only data source.

<a id="english-section-4"></a>

## Section strain curves

A section strain curve reads the distribution along a section, taking a line out of the full-field strain contour map and presenting its variation as a curve. A contour map suits the overall distribution; a section curve suits one line.

| Item | Content | Delivery form |
|---|---|---|
| Data source | Full-field strain contour map | Contour maps, data tables |
| Object read | Strain distribution along a section | Section strain curve |
| Use | See variation along a line | Data tables, contour maps |

<a id="english-section-5"></a>

## Maximum principal strain

Maximum principal strain is the principal strain selected from the field, an extraction rather than a second computation. It narrows attention to one comparable quantity.

| Item | Content | Relation to the upstream chain |
|---|---|---|
| Source | Full-field strain field | Output of displacement differentiation |
| Object read | Principal strain in the field | Reuses ROI and calculation parameters |
| Delivery | Contour maps, data tables | Extraction does not change the field |

<a id="english-section-6"></a>

## Strain concentration regions

A strain concentration region reads the location of a local high value. It differs from a section strain curve in the dimension: one locates a region, the other unfolds along a line.

| Item | Content | Presentation |
|---|---|---|
| Object read | Location of a local high value | Contour map |
| Difference from a curve | Locates a region rather than unfolding a line | Contour maps, data tables |
| Change over the process | Read together with deformation trajectories | Animations |

<a id="english-section-7"></a>

## Deformation trajectories and three output forms

A deformation trajectory reads positional change over time, matching the fields solved at each instant and the results of temporal subset tracking. Contour maps serve distribution, data tables readings, and animations the process.

| Content / form | What is read | Corresponding link |
|---|---|---|
| Deformation trajectory | Positional change over time | Temporal subset tracking, fields at each instant |
| Contour map | Full-field distribution | Displacement smoothing and differentiation |
| Data table | Readings for review | Post-processing and result output |
| Animation | Deformation process | Image sequence and fields at each instant |

<a id="english-section-8"></a>

## Common misreadings

Misreadings usually treat extraction and output as recomputation. Tuning a plot cannot change the field, and a fluctuation on a curve leads back to the chosen line and the upstream chain.

| Misreading | What is confused | Direction of review |
|---|---|---|
| Tuning the plot to improve a map | Output taken as recomputation | Return to the upstream chain |
| A fluctuation taken as a new result | Ignoring that the curve comes from the same field | Check the section and differentiation |
| An animation taken as a new field | Confusing process presentation with computation | Check temporal subset tracking |

<a id="english-section-9"></a>

## What DIC cannot deliver directly

DIC delivers full-field displacement and strain by image correlation: track the image change of a random speckle pattern, then pass through correction, matching, reconstruction, temporal tracking and differentiation. It neither replaces the loading record, changes the quality of the speckle pattern, nor invents image sequences never recorded. Areas outside the ROI take no part in calculation either. The four extractable contents rest on this field, so a reading conclusion reaches only as far as the upstream chain. A questionable high value is checked against features, the sequence, matching and differentiation first.

<a id="english-section-10"></a>

## Post-processing checklist

| Check | What to look at | Passing appearance |
|---|---|---|
| Field source | Output of displacement differentiation | Map consistent with the upstream chain |
| Extracted content | Section strain curve, maximum principal strain, concentration region, trajectory | All four taken from one field |
| Output forms | Contour maps, data tables, animations | Matched to the reading purpose |
| Time line | 3D coordinate grid, displacement field, strain field at each instant | Animation and trajectory continuous |
| Anomaly review | Features, image sequence, matching, differentiation | Problem placed at a specific link |

<a id="english-section-11"></a>

## Test implementation workflow

### Confirm the fields

Check that displacement differentiation has output the full-field strain contour map, and confirm that feature identification, imaging, matching, reconstruction and temporal tracking are complete.

### Extract the four results

Extract section strain curves, maximum principal strain, strain concentration regions and deformation trajectories by measurement purpose, and confirm they come from the same field.

### Choose output forms

Decide on contour maps for distribution, data tables for readings and animations for the process, using each as delivery and review require.

### Check the time line

Compare the 3D coordinate grid, displacement field and strain field at each instant, and check that trajectories and animations are continuous without gaps.

### Review anomalies

For a questionable high value or a curve fluctuation, review features, the image sequence, matching and differentiation before deciding on re-extraction or re-plotting.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC puts post-processing at the end of the workflow: after displacement differentiation hands over the full-field strain contour map, the extraction of section strain curves, maximum principal strain, concentration regions and trajectories, and the output of maps, data tables and animations all work on that field.

Preconditions: a complete upstream chain, an identifiable speckle pattern with dense feature points, a continuous 2D sequence, ROI and parameters set, and a solved displacement field. Boundary: post-processing changes the viewing angle, not the field; the equipment cannot supply a loading record or restore information lost to a broken sequence. Judging the other way: for one qualitative look at the distribution with no curves or animation, deploying all four extractions and three output forms is over-configuration.

<a id="english-section-13"></a>

## Frequently asked questions

### Does post-processing change the solved strain field?

No. Displacement differentiation has already output the full-field strain contour map; post-processing extracts the four results from it and presents contour maps, data tables and animations. The viewing angle changes, the field does not.

### How do maps, data tables and animations divide the work?

By purpose. A contour map shows the full-field distribution, a data table gives readings for review, and an animation connects fields at each instant into a process. All three come from one displacement and strain field.

### Where to look first for a questionable high value?

Back along the upstream chain: whether features are identifiable, the 2D sequence is continuous, spatial matching and reconstruction are sound, and displacement differentiation with the strain window is suitable. Post-processing only extracts and presents, so changing the plot leaves the field unchanged.

<a id="english-section-14"></a>

## Conclusion

After the contour map, extraction picks the four results out of one field and output chooses a contour map, data table or animation. Keeping this separate from the upstream chain clarifies the boundary: conclusions reach as far as the field's origin.

<a id="english-section-15"></a>

## References

[DIC digital speckle measurement principle and implementation process](https://www.xtop3d.com/faqdetail/szsbjsyl.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
