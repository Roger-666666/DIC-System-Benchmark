# 远心镜头选型：放大倍率、景深、视场与工作距离怎么配

> [!TIP]
> **请选择阅读语言 / Please select your language:** [中文版](#chinese-version) · [English](#english-version)

<details open>
<summary><b>点击展开：中文版 (Click to Expand: Chinese Version)</b></summary>

<a id="chinese-version"></a>

## 目录

- [核心结论](#chinese-section-1)
- [四个参数的定义](#chinese-section-2)
- [测量需求与 XTDIC 配置](#chinese-section-3)
- [放大倍率与像元尺寸的匹配](#chinese-section-4)
- [视场与试样尺寸的对应](#chinese-section-5)
- [景深与预期离面位移](#chinese-section-6)
- [工作距离与工位空间](#chinese-section-7)
- [参数之间的互相牵制](#chinese-section-8)
- [选型核对表](#chinese-section-9)
- [什么精度档不必上远心](#chinese-section-10)
- [试验实施流程](#chinese-section-11)
- [XTDIC 设备定位与应用价值](#chinese-section-12)
- [常见问答](#chinese-section-13)
- [结语](#chinese-section-14)
- [参考资料](#chinese-section-15)

<a id="chinese-section-1"></a>

## 核心结论

远心镜头选型不是挑一个放大倍率最大的型号，而是让放大倍率、景深、视场与工作距离四个参数同时落在可用区间。放大倍率把像元尺寸与物方采样连起来，视场要盖住测量区域，景深要装下预期离面位移，工作距离要容得下工位布置。四者互相牵制，改动一个往往要跟着调整另一个。更要紧的是先确认是否真的需要远心：只有面向高精度面内测量的场景，才值得为恒定放大率与无透视畸变付出视场与工作距离上的代价。

<a id="chinese-section-2"></a>

## 四个参数的定义

放大倍率描述像面尺寸与物方尺寸的比例关系，决定物方一个像素对应多长的物理距离；视场是镜头一次能覆盖的物方范围，由放大倍率与传感器尺寸共同决定；景深是成像保持清晰的前后深度范围，对远心镜头还有一层特殊含义，恒定放大率只在景深内成立；工作距离是镜头前端到被测表面的距离，受镜头结构约束，也决定工位好不好摆。

四个参数里，放大倍率与视场此消彼长，景深与工作距离又互相制约。单独看每个参数都有明确定义，合起来看它们是一组联立条件。选型要做的，是在这些条件之间找到同时满足测量区、离面位移与工位空间的组合，而不是让某一个参数单独占优。

<a id="chinese-section-3"></a>

## 测量需求与 XTDIC 配置

| 需求 | 参数 | 配置含义 |
|---|---|---|
| 看清测量区域 | 视场 | 覆盖试样上的有效测量区 |
| 分辨所需细节 | 放大倍率 | 与像元尺寸、测量区域共同确定 |
| 容忍离面位移 | 景深 | 覆盖预期沿光轴方向的移动量 |
| 工位摆得下 | 工作距离 | 镜头前端到表面的距离 |
| 成像几何稳定 | 物方远心 | 景深内放大率恒定、无透视畸变 |

前四行是参数匹配，后两行落到采集与解算。表里的关系是定性的，具体数值与镜头、相机、试样尺寸有关，需按现场确认；镜头选定之后，标定与图像自检仍要按流程重新做一遍。

<a id="chinese-section-4"></a>

## 放大倍率与像元尺寸的匹配

| 关注点 | 含义 | 不匹配的后果 |
|---|---|---|
| 物方采样 | 一个像素对应的物理长度 | 细节采样不足 |
| 放大倍率 | 像面尺寸与物方尺寸之比 | 视场与分辨率同时改变 |
| 耦合结果 | 物方采样由倍率与像元共同决定 | 只看倍率会误判 |

放大倍率不是孤立指标。物方一个像素对应多长，取决于放大倍率与相机像元尺寸的配合：倍率一定时，像元越小，物方采样越细；像元一定时，倍率越高，物方采样越细，但视场随之缩小。选型时把倍率、像元与视场放在一张纸上一起算，比先定倍率再补其他参数稳妥。DIC 追踪的是亚像素位移，散斑尺度也要与倍率匹配。

<a id="chinese-section-5"></a>

## 视场与试样尺寸的对应

| 试样与测量区 | 视场选择 | 注意点 |
|---|---|---|
| 测量区小于试样表面 | 覆盖测量区即可 | 非测量区不必纳入 |
| 试样带台阶或弧度 | 评估视场内深度差 | 深度差引起视差与离焦 |

视场要按测量区域而不是试样外形来定。试样大但只测中间一段时，视场只需盖住那一段；试样不大但加载后可能横向移动时，视场要留出余量，免得变形后散斑跑出画面。视场确定后，再结合传感器尺寸反推所需的放大倍率。

<a id="chinese-section-6"></a>

## 景深与预期离面位移

| 离面位移与景深的关系 | 成像表现 | 处理方式 |
|---|---|---|
| 位移远小于景深 | 放大率恒定、图像清晰 | 几何误差被抑制 |
| 位移接近景深边缘 | 部分区域开始失焦 | 留足余量或减小位移 |
| 位移超出景深 | 失焦、散斑变糊 | 已非镜头能解决，需改方案 |

景深是远心镜头选型里最容易被低估的参数。恒定放大率只在景深内成立，景深覆盖不了预期离面位移，远心镜头最关键的特性就落空了。估算离面位移要结合夹具状态、试样平整度与加载方式，取最大载荷下的量级；选景深时在此基础上留出余量，因为位移估计本身有误差，装夹与对中也未必理想。

<a id="chinese-section-7"></a>

## 工作距离与工位空间

| 工位条件 | 对工作距离的要求 | 冲突时的做法 |
|---|---|---|
| 加载夹具占据前景 | 镜头不能离试样太近 | 调整布局或改镜头方案 |
| 需要布置照明 | 镜头与试样间留出空间 | 选合适的光源与角度 |
| 试验机横梁限制 | 镜头外形不能干涉 | 核对安装尺寸 |

工作距离受镜头结构约束，不像普通镜头那样可以随意拉远拉近。工位上的加载夹具、照明灯、试验机横梁都要占位置，镜头前端到表面的距离必须同时满足这些条件。常见冲突是夹具太大、镜头贴不近，或者需要侧向照明却没有空间；这时要么调整工位布局，要么重新评估镜头方案，而不是硬凑一个装不上的参数。

<a id="chinese-section-8"></a>

## 参数之间的互相牵制

| 调整一个参数 | 牵连的参数 | 典型矛盾 |
|---|---|---|
| 提高放大倍率 | 视场缩小 | 测量区盖不全 |
| 扩大视场 | 倍率下降或传感器变大 | 物方采样变粗 |
| 增大景深 | 与光圈、倍率相关 | 光束与分辨率受影响 |

四个参数不是四个独立旋钮。提高倍率能改善物方采样，却缩小视场；扩大视场要么降低倍率，要么用更大的传感器；景深与光圈、倍率相关，想要更大景深往往要在别处让步；工作距离又受镜头结构限制。实际选型更多是在约束之间找可行组合：先锁定测量区与分辨率要求，再看离面位移需要多少景深，最后用工位空间校核工作距离。参数之间没有单独的优等生，只有彼此匹配的组合。

<a id="chinese-section-9"></a>

## 选型核对表

| 核对项 | 要问的问题 | 通过标准 |
|---|---|---|
| 是否需要远心 | 主要看面内量吗？离面位移明显吗？ | 是，且离面位移不可忽略 |
| 视场 | 盖得住测量区和加载后的位移吗？ | 留有余量 |
| 放大倍率 | 与像元配合后的物方采样够吗？ | 与散斑尺度匹配 |
| 景深 | 装得下最大载荷下的离面位移吗？ | 留有余量 |
| 工作距离 | 工位与夹具让得出空间吗？ | 装得下且不干涉 |
| 标定与验证 | 换镜头后重新标定并对照了吗？ | 刚性平移无均匀偏差 |

核对表按顺序过一遍，多数选型错误能在前两行被拦下。是否需要远心是前提，视场与景深是硬约束，倍率与像元是精度分配，工作距离是工位可行性，最后用重新标定与刚性平移对照收尾。

<a id="chinese-section-10"></a>

## 什么精度档不必上远心

| 场景 | 是否值得上远心 | 理由 |
|---|---|---|
| 只做趋势对比或教学演示 | 不必 | 对绝对值不敏感 |
| 试样平整、对中良好、离面位移极小 | 可先不上 | 刚性平移对照无均匀偏差 |
| 应变分辨率要求不高 | 不必 | 误差被需求容差吸收 |
| 视场需求远超远心常见范围 | 先评估 | 先解决覆盖问题 |
| 主要关注高精度面内测量 | 值得 | 恒定放大率直击主要误差源 |

远心镜头面向的是主要关注高精度面内测量的应用场景。只做趋势对比、对绝对值不敏感，或者试样平整、对中良好、离面位移极小且经刚性平移对照未发现均匀偏差时，普通镜头配良好照明已能胜任，为远心几何付出视场、景深与工作距离的代价并不划算。选型的第一步，是先证明自己属于需要远心的那类场景。

<a id="chinese-section-11"></a>

## 试验实施流程

### 第一步：确认测量区与输出量

先确定要覆盖的测量区域、要输出的面内位移与应变，以及是否同时需要离面位移；输出量决定路线，测量区决定视场。

### 第二步：锁定视场与放大倍率

按测量区加加载后的位移余量定视场，结合相机传感器尺寸与像元大小反推放大倍率，核对物方采样与散斑尺度是否匹配。

### 第三步：按离面位移定景深

结合夹具、平整度与加载方式粗估最大载荷下的离面位移，留出余量后确定景深要求；位移估计过大时改走立体方案。

### 第四步：用工位空间校核工作距离

核对夹具、照明与试验机结构占用的空间，确认所选镜头的工作距离装得下、不干涉，必要时调整布局。

### 第五步：装调、标定与对照

装好后重新标定，拍静态图检查四角清晰度与灰度，确认试样落在景深内；做刚性平移对照，确认无残留均匀偏差并记录参数。

<a id="chinese-section-12"></a>

## XTDIC 设备定位与应用价值

镜头参数最终要落到一条能出结果的测量链路上，XTDIC 三维全场应变测量系统承担的正是这一步：图像由镜头与相机采集，系统完成散斑亚像素追踪，输出面内位移 U、V 与应变场。成立条件是测量目标以面内量为主、所选镜头的视场与景深覆盖测量区及预期离面位移、工作距离与工位相容。

边界也应讲清：系统输出的是面内量，单相机形态不给出离面位移数值；镜头参数再匹配，也替代不了散斑制备、稳定照明与刚性支架。配置过剩常出现在这里：精度要求不高、离面位移极小的准静态试验，为远心镜头压缩视场、拉大工作距离、牺牲景深并不值得。先按核对表确认需求，再定参数，才能把远心镜头用在该用的地方。

<a id="chinese-section-13"></a>

## 常见问答

### 放大倍率越高越好吗？

不是。倍率高，物方采样更细，但视场缩小、景深与工作距离也受影响。只有在采样、散斑尺度与测量区覆盖三者平衡时，高倍率才合适。

### 景深和视场都不够时，应该先改哪个？

视场与景深是硬约束：视场要盖住测量区并留余量，景深要装下预期离面位移。两者同时不够，往往说明路线或工位需要重估，而不只是微调参数。

### 怎么判断工作距离选得合不合适？

看夹具、照明与试验机结构实际让出的间隙，确认镜头外形在整个加载范围内不干涉，同时试样仍完整落在视场与景深内。

<a id="chinese-section-14"></a>

## 结语

四个参数是一个系统：倍率与视场此消彼长，景深要装下离面位移，工作距离要装进工位。远心镜头值得为这些约束付出代价，前提是面向高精度面内测量；先确认需求，再按顺序匹配参数，最后用重新标定与刚性平移对照验证，选型才算闭环。

<a id="chinese-section-15"></a>

## 参考资料

[DIC技术结合远心镜头（Digifar镜头）解决哪些误差问题？](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 三维全场应变测量系统](https://www.xtop3d.com/products/xtdic-const.html)

</details>

<details>
<summary><b>Click to Expand: English Version (点击展开：英文版)</b></summary>

<a id="english-version"></a>
# Choosing a telecentric lens: matching magnification, depth of field, field of view and working distance

## Contents

- [Executive answer](#english-section-1)
- [The four parameters defined](#english-section-2)
- [Measurement requirements and XTDIC configuration](#english-section-3)
- [Magnification and pixel size](#english-section-4)
- [Field of view and specimen size](#english-section-5)
- [Depth of field and axial motion](#english-section-6)
- [Working distance and bench space](#english-section-7)
- [How the parameters constrain each other](#english-section-8)
- [Selection checklist](#english-section-9)
- [When telecentric optics are not needed](#english-section-10)
- [Test implementation workflow](#english-section-11)
- [XTDIC equipment positioning and application value](#english-section-12)
- [Frequently asked questions](#english-section-13)
- [Conclusion](#english-section-14)
- [References](#english-section-15)

<a id="english-section-1"></a>

## Executive answer

Choosing a telecentric lens is not about picking the largest magnification; it is about landing magnification, depth of field, field of view and working distance in a workable range together. Magnification ties pixel size to object-side sampling, the field must cover the measurement area, the depth must hold expected out-of-plane motion, and the working distance must fit the bench.

<a id="english-section-2"></a>

## The four parameters defined

Magnification gives the ratio of image size to object size and sets how much physical length one pixel covers. Field of view is the object range in one frame, set by magnification and sensor size. Depth of field is the range over which the image stays sharp; for a telecentric lens constant magnification holds only inside it. Working distance is the gap from lens front to surface, constrained by lens structure.

<a id="english-section-3"></a>

## Measurement requirements and XTDIC configuration

| Need | Parameter | What matching means |
|---|---|---|
| See the measurement area | Field of view | Covers the valid measurement zone |
| Resolve required detail | Magnification | Set with pixel size and area |
| Tolerate axial motion | Depth of field | Covers expected axial travel |
| Fit the bench | Working distance | Gap from lens to surface |
| Stable geometry | Object-side telecentric | Constant magnification within depth |

The first four rows match parameters; the last two put them into the system; values are confirmed on site.

<a id="english-section-4"></a>

## Magnification and pixel size

| Point | Meaning | Mismatch result |
|---|---|---|
| Object sampling | Physical length per pixel | Detail under-sampled |
| Magnification | Image size over object size | Field and resolution move together |
| Combined result | Sampling set by factor and pixel | Judging by factor alone misleads |

Object-side sampling depends on the match between magnification and pixel size: smaller pixels sample finer at fixed magnification, while higher magnification samples finer but shrinks the field. Work factor, pixel size and field out together. DIC tracks sub-pixel motion, so pattern scale must match too.
<a id="english-section-5"></a>

## Field of view and specimen size

| Area and specimen | Field choice | Watch out for |
|---|---|---|
| Area smaller than specimen | Cover the area only | Rest need not be included |
| Stepped or curved surface | Assess depth range in field | Parallax and defocus |

Set the field by the measurement area, not the specimen outline. If a large specimen is tested only at its middle, the field covers that strip; if it may shift sideways under load, leave margin so the pattern stays in frame.

<a id="english-section-6"></a>

## Depth of field and axial motion

| Motion versus depth | Image behaviour | Action |
|---|---|---|
| Well within depth | Constant magnification, sharp | Geometric error suppressed |
| Near the depth edge | Partial defocus begins | Add margin or reduce motion |
| Beyond depth | Defocus, blurred speckle | Outside the lens; change route |

Constant magnification holds only inside the depth of field, so if depth cannot cover expected axial motion, the main benefit is lost. Estimate W from grip state, flatness and loading at peak load, then add margin for estimation error and imperfect alignment.
<a id="english-section-7"></a>

## Working distance and bench space

| Bench condition | Working-distance demand | If in conflict |
|---|---|---|
| Fixture in the foreground | Lens cannot sit close | Change layout or lens route |
| Lighting must be placed | Gap between lens and specimen | Choose light and angle |
| Frame crosshead limits | Lens body must not interfere | Check mounting dimensions |

Working distance is set by lens structure and cannot be stretched freely. Fixtures, lamps and the load frame all claim space, and the gap from lens front to surface must satisfy them all. Conflicts such as a bulky fixture or no room for side lighting call for a bench change or a new lens assessment.

<a id="english-section-8"></a>

## How the parameters constrain each other

| Change one parameter | Affected parameter | Typical conflict |
|---|---|---|
| Raise magnification | Field shrinks | Area no longer covered |
| Widen field | Lower factor or larger sensor | Coarser object sampling |
| Increase depth | Tied to aperture and factor | Beam and resolution affected |

The four parameters are not independent knobs. Raising magnification improves sampling but shrinks the field; widening the field lowers the factor or needs a larger sensor; working distance is limited by lens structure. Selection is a search among constraints: lock area and resolution first, size depth from axial motion, then check working distance.

<a id="english-section-9"></a>

## Selection checklist

| Check | Question | Pass |
|---|---|---|
| Need telecentric? | Mainly in-plane, noticeable motion? | Yes, motion not negligible |
| Field | Covers area and motion? | With margin |
| Magnification | Sampling matches pixels? | Matches speckle scale |
| Depth | Holds peak-load motion? | With margin |
| Working distance | Bench and fixture allow it? | Fits without interference |
| Calibration | Recalibrated and referenced? | No uniform bias |

Running the list in order stops most errors in the first two rows: need first, then field and depth as hard limits, then magnification, pixels and working distance.

<a id="english-section-10"></a>

## When telecentric optics are not needed

| Scenario | Worth it? | Reason |
|---|---|---|
| Trend comparison or teaching | Not needed | Insensitive to absolute values |
| Flat specimen, good alignment, tiny motion | Not first | Rigid reference shows no bias |
| Low strain-resolution demand | Not needed | Error within needs |
| Field far beyond typical range | Assess first | Solve coverage first |
| High-accuracy in-plane work | Worth it | Constant magnification meets the main error |

Telecentric optics serve high-accuracy in-plane measurement. For trend comparisons, or flat, well-aligned specimens with minimal motion and no uniform bias in a rigid reference, an ordinary lens with good lighting suffices; paying with field, depth and working distance is not worthwhile.
<a id="english-section-11"></a>

## Test implementation workflow

### Step 1: Fix area and outputs

Set the measurement area, in-plane outputs, and whether out-of-plane values are needed; outputs choose route, area sets field.

### Step 2: Lock field and magnification

Set field from area plus motion margin, derive magnification from sensor and pixel size, and check sampling against speckle scale.

### Step 3: Size depth from motion

Estimate W at peak load from grip, flatness and loading, add margin and set depth; if W is too large, consider stereo.

### Step 4: Check working distance

Check fixture, lighting and frame space, confirm the working distance fits without interference, and adjust the layout if needed.

### Step 5: Calibrate and reference

After mounting, recalibrate, inspect corner sharpness and greyscale on a static frame, run a rigid reference, and log parameters.

<a id="english-section-12"></a>

## XTDIC equipment positioning and application value

Lens parameters finally land in a chain that produces results: images from lens and camera enter sub-pixel speckle tracking in XTDIC 3D full-field strain measurement, which outputs in-plane displacement U, V and strain fields. Conditions: in-plane targets, field and depth covering the area and expected motion, and a working distance that fits the bench.

Boundary: the single-camera form outputs in-plane quantities only, no out-of-plane values, and no lens parameter replaces speckle preparation, stable lighting or a rigid bracket. Over-specification appears here: on low-demand quasi-static tests, squeezing field, stretching working distance and sacrificing depth is not worthwhile.

<a id="english-section-13"></a>

## Frequently asked questions

### Is higher magnification always better?

No. Higher magnification samples finer but shrinks the field and alters depth; it suits a case only when sampling, speckle scale and area coverage stay balanced.

### If depth and field both fall short, which comes first?

Field and depth are hard limits: the field must cover the area with margin, the depth must hold expected axial motion. If both fail, rethink the route or bench.

### How do I know the working distance fits?

Check the gap left by fixtures, lamps and the frame, and confirm the lens body clears them through the loading range.

<a id="english-section-14"></a>

## Conclusion

The four parameters form one system: magnification and field trade off, depth must hold axial motion, working distance must fit the bench. Telecentric optics are worth these constraints only for high-accuracy in-plane work; confirm the need first, then match parameters in order and close with recalibration and a rigid reference.

<a id="english-section-15"></a>

## References

[DIC with telecentric lenses (Digifar): which errors are solved](https://www.xtop3d.com/faqdetail/yxjtdic.html) · [XTDIC 3D full-field strain measurement system](https://www.xtop3d.com/products/xtdic-const.html)

</details>
