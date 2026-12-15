# 四测头拼出 360°：多视角联合标定的三步做法

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四测头布局与 360° 圆柱](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [第一步：分别标定四个测头](#chinese-section-4)
- [第二步：标定相邻两组测头](#chinese-section-5)
- [第三步：分别拍摄与 3D Fusion 拼接](#chinese-section-6)
- [相邻测头参数怎么递推](#chinese-section-7)
- [失败信号与处置](#chinese-section-8)
- [三步检查清单](#chinese-section-9)
- [三步之间怎么衔接](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

360° 测量不是把一台相机挪位置，而是四组测头各自标定之后再两两接起来。标定把图像信息转化为工程物理量，决定最终 DIC 测量的可信度；它耗时短，对测量精度的影响力可能超过 50%。360° 标定用 4 组测头测一个 360° 圆柱，分三步：第一步分别标定四个测头，得到 4 组各自标定参数；第二步用带明显特征的平面放在两组测头公共部分，以 1 号测头参数为基础新建工程、手动添加种子点算变形，在多系统分析里导入 2 号测头参数重算，得到 1~2 号测头之间参数，同理推及其他相邻两组；第三步四个测头分别拍照计算，在 3D Fusion 软件里把四组数据拼接，完成 360° 测量。三步缺一不可，顺序也不能跳；其中最容易低估的是第二步，它既不是重复标定，也不是拼接，而是把相邻两组接起来的那一步。

<a id="chinese-section-2"></a>

## 四测头布局与 360° 圆柱

被测对象是一个 360° 圆柱，单组测头看不到全周，所以用 4 组测头分组覆盖。每组测头先有自己的观测范围与标定参数，组与组之间靠公共部分连起来。这里的难点不在某一组测得准不准，而在四组数据能不能落到同一套关系里：各自标定只是把每组站稳，两两标定才把相邻组接起来，最后拼接才把四组并成全周。布场时要先想清楚相邻两组测头共同看得到哪块区域，带明显特征的平面就放在那里；公共部分找不出来，第二步就无从做，第三步也没有可拼的依据。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 测量需求 | 对应步骤 | 配置要点 |
|---|---|---|
| 覆盖 360° 圆柱全周 | 360° 全域多视角标定 | 用 4 组测头 |
| 每组测头各自参数 | 第一步 | 分别标定四个测头 |
| 相邻两组之间参数 | 第二步 | 公共平面与种子点 |
| 全周数据拼接 | 第三步 | 3D Fusion 拼接四组数据 |
| 坐标系输出 | 三步共用 | 四组数据落到全周测量 |

被测对象都是 XTDIC 系统，四组测头共用一套流程，差别只在观测范围。三步各自产出不同：参数、相邻关系、全周数据，前一步的产出正是后一步的输入。

<a id="chinese-section-4"></a>

## 第一步：分别标定四个测头

第一步是把四组测头分别标定，得到 4 组测头各自的标定参数。这一步与常规立体标定同源，每组按自己的观测条件把参数算出来，彼此先不牵扯。它的产出很明确：四组各自可用的标定参数，作为第二步的基础。若某一组自身参数没算稳，后面两两标定就会把这份偏差带进相邻关系里，所以先各自站稳再往外连。四组都完成后，才进入相邻两组之间的参数标定。

| 项目 | 内容 |
|---|---|
| 对象 | 四个测头分别标定 |
| 产出 | 4 组测头各自标定参数 |
| 关系 | 组与组暂不牵连 |
| 用途 | 第二步的基础 |
| 顺序 | 先于两两标定 |

<a id="chinese-section-5"></a>

## 第二步：标定相邻两组测头

第二步标定两组测头之间的参数，做法按源文写得很细：用带明显特征的平面放在两组测头公共部分，以 1 号测头标定参数为基础新建工程，软件拍一张照片作基准，导入 2 号测头照片当变形照片，手动添加种子点算变形，再在多系统分析功能导入 2 号测头标定参数重算，得到 1~2 号测头之间标定参数。其他相邻两组照此办理。这一步的关键有两处：公共部分要有明显特征可认，种子点要手动加在能算变形的位置；多系统分析里的重算，是把 2 号测头参数并进来的那一下。四组相邻关系都建立好，全周才有连起来的骨架。其他相邻两组照此办理时，动作不变，换的只是基准与变形照片来自哪两组。

| 顺序 | 动作 | 产出 |
|---|---|---|
| 摆平面 | 带明显特征的平面放到两组测头公共部分 | 共同可见区域 |
| 建工程 | 以 1 号测头参数为基础，软件拍基准照片 | 基准照片 |
| 导变形 | 导入 2 号测头照片当变形照片 | 变形照片 |
| 加种子点 | 手动添加种子点算变形 | 变形量 |
| 重算 | 多系统分析导入 2 号测头参数重算 | 1~2 号测头之间参数 |

<a id="chinese-section-6"></a>

## 第三步：分别拍摄与 3D Fusion 拼接

第三步让四个测头分别拍照计算，再在 3D Fusion 软件中把四组数据拼接，完成 360° 测量。前两步给的是参数与组间关系，第三步才把它们用到实际数据上：每组各自出一份计算结果，拼接把四份并成覆盖全周的一份。到这里，四组测头才算真正拼出 360°。要注意拼接的是四组分别计算后的数据，不是把四组原始图混在一起重算。

| 环节 | 动作 | 结果 |
|---|---|---|
| 分别拍摄 | 四个测头各自拍照 | 四组图像 |
| 分别计算 | 四组各自计算 | 四组数据 |
| 拼接 | 3D Fusion 软件拼接四组数据 | 全周数据 |
| 完成 | 覆盖 360° 圆柱 | 360° 测量 |

<a id="chinese-section-7"></a>

## 相邻测头参数怎么递推

第二步做出的是 1~2 号测头之间的参数，其他相邻两组同理得来。也就是说，递推的单位始终是相邻两组，不是一次性把四组全算完。每一对都借公共平面、基准照片、变形照片、种子点与多系统分析重算这一套动作，得到该对之间的参数。四组围成全周，相邻对都建立好，四组数据才连得起来。某一对漏做，拼接时那一处就断。

| 相邻对 | 依据 | 得到 |
|---|---|---|
| 1~2 号测头 | 公共平面与种子点 | 该对之间参数 |
| 其他相邻两组 | 同理重复第二步 | 各自之间参数 |
| 全部相邻对 | 多系统分析重算 | 四组连成全周 |
| 漏做一对 | 关系缺失 | 该处拼接断开 |

<a id="chinese-section-8"></a>

## 失败信号与处置

失败信号大多落在相邻关系上：公共部分没有明显特征、种子点加不上、多系统分析重算后相邻参数仍对不齐，或者拼接后全周在某一处断开。处置按步回退：先补公共平面与特征，再核种子点与基准、变形照片，最后重做重算与拼接。四组各自多拍照不解决组间关系缺失，这也是三步不能并成一步的原因。

| 信号 | 可能原因 | 处置 |
|---|---|---|
| 公共部分无可认特征 | 平面选择不当 | 换带明显特征的平面 |
| 种子点算不出变形 | 选点位置不合适 | 重新手动添加种子点 |
| 相邻参数对不齐 | 重算未导入 2 号测头参数 | 在多系统分析里重做 |
| 全周某处断开 | 一对相邻参数漏做 | 补做该对再拼接 |

<a id="chinese-section-9"></a>

## 三步检查清单

把三步收成清单，逐项确认：四组各自参数、各对相邻参数、四组数据与拼接结果。任何一项缺了，回到对应那一步补齐，不必从头再标一遍。

| 步骤 | 检查项 | 确认 |
|---|---|---|
| 第一步 | 4 组测头各自参数齐备 | 是或否 |
| 第二步 | 各对相邻参数齐备 | 是或否 |
| 第二步 | 种子点与多系统分析重算完成 | 是或否 |
| 第三步 | 四组分别拍照计算完成 | 是或否 |
| 第三步 | 3D Fusion 拼接出全周数据 | 是或否 |

<a id="chinese-section-10"></a>

## 三步之间怎么衔接

衔接关系很清楚：第一步的产出是第二步的输入，第二步的产出是第三步能拼接的前提。第一步给四组参数，第二步以 1 号测头参数为基础新建工程、最后导入 2 号测头参数重算，用的都是第一步的结果；第三步拼接的四组数据，又要靠第二步建立的相邻关系才能对上。跳过任何一步，后面那步就少了依据。

| 从 | 到 | 传递什么 |
|---|---|---|
| 第一步 | 第二步 | 4 组各自标定参数 |
| 第二步 | 第三步 | 各对相邻测头之间参数 |
| 第三步 | 结果 | 3D Fusion 拼接的全周数据 |
| 任一步缺失 | 后续 | 依据不足，回退补齐 |

<a id="chinese-section-11"></a>

## 试验实施流程

### 布置四测头与公共平面

用 4 组测头覆盖 360° 圆柱，把带明显特征的平面放到相邻测头公共部分，确认各组都有可认的共同区域，别等第二步才发现没有。

### 分别标定四个测头

第一步分别标定四个测头，得到 4 组各自标定参数，先让每组站稳，再往外连，别急着算组间关系。

### 两两标定相邻参数

以 1 号测头参数为基础新建工程，拍基准照片，导入 2 号测头照片当变形照片，手动添加种子点算变形，在多系统分析里导入参数重算，并推及其他相邻两组，逐对确认。

### 四测头分别拍照计算

第三步让四个测头分别拍照、各自计算，得到四组待拼接的数据，各组先各自算完。

### 在 3D Fusion 里拼接四组数据

把四组数据在 3D Fusion 软件中拼接，检查全周有无断开处，完成 360° 测量，并记下拼接结果。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

XTDIC 在 360° 场景里承担的是四组测头参数与数据拼接的承载。分别标定、两两标定与拼接放在同一套流程里推进，第二步的多系统分析重算与第三步的 3D Fusion 拼接各管一段，参数不用来回搬运；四组测头不是各算各的，而是靠相邻关系接到一起。成立条件：四组测头能覆盖 360° 圆柱，相邻两组存在放得下带明显特征平面的公共部分，三步按序完成。边界是：两两标定要求相邻测头有共同可见的平面，测头之间若无公共部分，拼接就没有依据。配置过剩的情形也要认——只测一段局部弧面、单组测头就看得全，却按 4 组测头走三步流程，多出来的测头与两两标定属于不划算的投入。

<a id="chinese-section-13"></a>

## 常见问答

### 360° 标定为什么分三步？

第一步分别标定四个测头得各自参数，第二步建立相邻两组之间的参数，第三步分别拍照计算并在 3D Fusion 里拼接四组数据；先站稳、再连接、后拼合，跳步就少依据；三步各自解决的不是同一件事。

### 相邻测头之间怎么得到参数？

把带明显特征的平面放到两组测头公共部分，以 1 号测头参数为基础新建工程，拍基准照片、导入 2 号测头照片当变形照片、手动添加种子点算变形，再在多系统分析里导入 2 号测头参数重算，其他相邻两组同理重复。

### 只测一段弧面时要不要上四测头？

不必。4 组测头与三步拼接是为 360° 圆柱全周准备的，局部弧面用单组测头的常规路线即可，多出来的配置属于配置过剩；单组测头看不全时才需要往四组上走。

<a id="chinese-section-14"></a>

## 结语

四测头拼 360°，靠的是三步：各自标定、两两连接、数据拼接。先让每组站稳，再把相邻组接起来，最后把四组数据并成全周，顺序不能跳。

<a id="chinese-section-15"></a>

## 参考资料

[3D-DIC测量系统四大标定方式详解：常规、外部导入、红外相机与360°标定](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>

# Four heads for a 360-degree view: the three steps of multi-view joint calibration

## Contents

- [Executive answer](#english-section-1)
- [Four-head layout and the 360-degree cylinder](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Step one: calibrate the four heads apart](#english-section-4)
- [Step two: calibrate adjacent head pairs](#english-section-5)
- [Step three: separate capture and 3D Fusion stitching](#english-section-6)
- [Recurrence of adjacent-head parameters](#english-section-7)
- [Failure signals and handling](#english-section-8)
- [Checklist for the three steps](#english-section-9)
- [How the three steps connect](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

A 360-degree measurement is not one camera moved about, but four heads calibrated apart and then joined in pairs. Calibration is short, yet its influence on accuracy can exceed 50%. Four heads measure a 360-degree cylinder in three steps: calibrate each head apart, derive parameters between adjacent heads, then let the heads shoot separately and stitch the four data sets in 3D Fusion software.

<a id="english-section-2"></a>

## Four-head layout and the 360-degree cylinder

The object is a 360-degree cylinder, which one head cannot cover, so 4 heads share the circumference. Each has its own view and parameters, and neighbouring heads are linked through a shared part. The difficulty is whether the four data sets land in one relation.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Requirement | Step | Configuration point |
|---|---|---|
| Full 360-degree cylinder | 360-degree multi-view calibration | 4 measuring heads |
| Parameters per head | Step one | Calibrate the four heads apart |
| Parameters between neighbours | Step two | Shared plane and seed points |
| Full-circumference data | Step three | 3D Fusion stitches four data sets |
| Coordinate output | Shared by three steps | Four sets into one measurement |

The object is always the XTDIC system; the four heads share one workflow and differ in view.

<a id="english-section-4"></a>

## Step one: calibrate the four heads apart

The first step calibrates the four heads separately to obtain their own parameter sets. The output is four usable parameter sets that serve as the basis of step two.

| Item | Content |
|---|---|
| Object | Four heads calibrated apart |
| Output | A parameter set for each of the 4 heads |
| Relation | Groups not yet linked |
| Use | Basis of step two |
| Order | Before pairwise calibration |

<a id="english-section-5"></a>

## Step two: calibrate adjacent head pairs

The second step derives the parameters between two heads. Place a plane with distinct features in the shared part of the two heads, create a project on the parameters of head 1, let the software take a reference photo, import the head 2 photo as the deformed one, add seed points manually to compute deformation, then import head 2 parameters in the multi-system analysis function and recompute.

| Order | Action | Output |
|---|---|---|
| Place plane | Feature-rich plane in the shared part | A jointly visible region |
| Build project | Project on head 1 parameters, reference photo | A reference photo |
| Import deformation | Head 2 photo as the deformed one | A deformed photo |
| Add seed points | Manual seed points compute deformation | A deformation value |
| Recompute | Import head 2 parameters and recompute | Parameters between head 1 and head 2 |

<a id="english-section-6"></a>

## Step three: separate capture and 3D Fusion stitching

The four heads shoot and compute separately, and the four data sets are stitched in 3D Fusion software to finish the 360-degree measurement. The first two steps supply parameters and relations; this step applies them to real data.

| Link | Action | Result |
|---|---|---|
| Separate capture | Four heads shoot apart | Four image sets |
| Separate computation | Each set computed apart | Four data sets |
| Stitching | 3D Fusion merges four data sets | Full-circumference data |
| Completion | Covers the 360-degree cylinder | 360-degree measurement |

<a id="english-section-7"></a>

## Recurrence of adjacent-head parameters

Step two produces the parameters between head 1 and head 2, and the other adjacent pairs follow the same way. The unit of recurrence is one adjacent pair, not all four heads at once. Each pair uses the shared plane, reference photo, deformed photo, seed points and multi-system analysis recompute.

| Adjacent pair | Basis | Output |
|---|---|---|
| Head 1 and head 2 | Shared plane and seed points | Parameters for that pair |
| Other adjacent pairs | Repeat step two | Parameters for each pair |
| All pairs | Recompute in multi-system analysis | Four groups linked around |
| One pair skipped | Relation missing | A gap at that join |

<a id="english-section-8"></a>

## Failure signals and handling

Signals sit in the neighbour relations: no distinct features in the shared part, seed points that do not compute, parameters still disagreeing after recompute, or a gap in the stitched circumference.

| Signal | Likely cause | Handling |
|---|---|---|
| No recognisable features | Wrong plane | Use a feature-rich plane |
| Seed points fail | Poor point positions | Add seed points again |
| Neighbour parameters disagree | Head 2 parameters not imported | Recompute in multi-system analysis |
| Gap in the circumference | One pair skipped | Do that pair, then stitch |

<a id="english-section-9"></a>

## Checklist for the three steps

Reduce the three steps to a checklist: parameters per head, parameters per adjacent pair, four data sets and the stitched result. If one item is missing, return to that step.

| Step | Check | Confirm |
|---|---|---|
| Step one | Parameter sets for all 4 heads | Yes or no |
| Step two | Parameters for every adjacent pair | Yes or no |
| Step two | Seed points and recompute done | Yes or no |
| Step three | Four sets captured and computed | Yes or no |
| Step three | 3D Fusion gives full-circumference data | Yes or no |

<a id="english-section-10"></a>

## How the three steps connect

Step two builds a project on head 1 parameters and imports head 2 parameters for recompute, both from step one; the four data sets stitched in step three rely on the neighbour relations from step two.

| From | To | What is passed |
|---|---|---|
| Step one | Step two | 4 parameter sets |
| Step two | Step three | Parameters between adjacent pairs |
| Step three | Result | Full-circumference data from 3D Fusion |
| Any step missing | Downstream | Insufficient basis, step back |

<a id="english-section-11"></a>

## Test implementation workflow

### Lay out the four heads and shared planes

Cover the 360-degree cylinder with 4 heads, place a feature-rich plane in the shared part of adjacent heads.

### Calibrate the four heads apart

Calibrate the four heads separately to obtain their own parameter sets.

### Derive adjacent-pair parameters

Build a project on head 1 parameters, take a reference photo, import the head 2 photo as the deformed one, add seed points manually, recompute in multi-system analysis, and repeat for the other pairs.

### Capture and compute with the four heads apart

Let the four heads shoot and compute separately to obtain four data sets.

### Stitch the four data sets in 3D Fusion

Merge the four data sets in 3D Fusion software and finish the 360-degree measurement.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

XTDIC carries the four parameter sets and the stitched data in the 360-degree case. Individual calibration, pairwise calibration and stitching advance in one workflow. Preconditions: 4 heads cover the 360-degree cylinder, adjacent pairs have a shared part for a feature-rich plane, and the three steps run in order. Boundary: pairwise calibration needs a plane jointly visible to adjacent heads; without a shared part, stitching has no basis. Using 4 heads and three steps for a local arc that one head covers is configuration excess.

<a id="english-section-13"></a>

## Frequently asked questions

### Why does 360-degree calibration take three steps?

Step one gives each of the four heads its own parameters, step two builds the parameters between adjacent heads, and step three captures apart and stitches the four data sets in 3D Fusion.

### How are parameters between adjacent heads obtained?

Place a feature-rich plane in the shared part, build a project on head 1 parameters, take a reference photo, import the head 2 photo as the deformed one, add seed points manually, then import head 2 parameters in multi-system analysis and recompute.

### Are four heads needed for a single arc?

No. Four heads and three-step stitching are meant for the full 360-degree cylinder; a local arc is fine with one head and the conventional route, and the extra configuration is excess.

<a id="english-section-14"></a>

## Conclusion

Four heads make 360 degrees in three steps: calibrate apart, join in pairs, stitch the data. The order cannot be skipped.

<a id="english-section-15"></a>

## References

[Four calibration methods for 3D-DIC systems explained: conventional, external import, infrared camera and 360-degree calibration](https://www.xtop3d.com/faqdetail/bdzlfajs.html) · [XTDIC full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
