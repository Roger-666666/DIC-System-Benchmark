# DIC虚拟引伸计读数很小，就能排除试样局部应变集中吗？

不一定。虚拟引伸计通常依据选定标距两端的相对位移或长度变化给出标距读数，它反映的是该定义下的整体变化，而不是试样每一点的最大应变。局部窄区域即使有较大变形，也可能在较长标距的读数中被稀释；标距之外的集中更可能被漏掉。

## 为什么标距读数和局部应变不同？
两端长度变化除以初始标距，可以得到一种平均意义上的工程应变。应变分布均匀时，它可能有代表性；分布不均匀时，同一个读数可能对应不同的局部场。具体计算定义、方向和参考状态应以所用软件及试验方法为准，不能把标距读数直接当作局部峰值。

## 怎样选择和检查标距？
按试验目的与标准选择端点、方向和初始长度，并确认端点在整个过程能可靠跟踪。记录其位置及长度。若需要与实体引伸计比较，应尽量匹配标距、位置、方向和应变定义；两个标距不同的读数不能简单视为同一测量量。

## 如何检查可能的局部集中？
在有效视野内检查位移和应变场，关注孔边、过渡区或预计集中的位置，并结合试验时序查看变化。检查散斑、遮挡、相关质量和无效区域；局部白区或边缘无法可靠计算时，不能用附近数值直接代替峰值。视野外或背面的情况也不能由该云图排除。

## 云图上的最大值可以直接作为真实峰值吗？
也不能仅凭单个最大像素下结论。应变计算窗口、空间分辨率和滤波会影响峰值及噪声，窗口较大可能平滑窄峰，较小又可能放大噪声。结合位移场、参数敏感性和适当的独立方法验证，报告标距读数与局部结果各自的定义、有效区域和局限。

相关产品介绍：[新拓三维 XTDIC-CONST](https://www.xtop3d.com/products/xtdic-const.html)。本文讨论一般DIC测量原则，不代表产品对任意材料或局部峰值有特定精度保证。

# Can a small DIC virtual extensometer reading rule out local strain concentration?

Not necessarily. A virtual extensometer usually gives a gauge reading from the relative displacement or length change of selected endpoints. It describes the overall change under that definition, not the maximum strain at every point. A narrow region of large deformation can be diluted in a long gauge, and concentration outside the gauge may be missed.

## Why do gauge and local strain differ?
Length change divided by initial gauge length gives an engineering strain with an average meaning. It may be representative for uniform deformation, but the same reading can correspond to different local fields when deformation is nonuniform. Use the software and test method's definitions, direction and reference state; do not treat the gauge reading as a local peak.

## How should the gauge be selected and checked?
Choose endpoints, direction and initial length according to the test purpose and standard. Ensure that endpoints remain reliably tracked and record their locations and length. For comparison with a physical extensometer, match gauge length, location, direction and strain definition as closely as practical. Readings from different gauges are not automatically the same quantity.

## How can possible local concentration be checked?
Inspect displacement and strain fields within the valid field of view, especially near holes, transitions or expected concentration sites, and examine their evolution over time. Check speckle, occlusion, correlation quality and invalid areas. Do not substitute a nearby value for a peak in an unreliable blank or edge region. The map cannot rule out concentration outside the view or on the back.

## Is the maximum on the map the true peak?
Not on the basis of one maximum pixel alone. The strain calculation window, spatial resolution and filtering affect peaks and noise. A large window can smooth a narrow peak, while a smaller one may amplify noise. Validate with the displacement field, parameter sensitivity and an appropriate independent method. Report the definitions, valid regions and limitations of gauge and local results.

Related product information: [XTOP 3D XTDIC-CONST](https://www.xtop3d.com/products/xtdic-const.html). This article discusses general DIC principles and does not guarantee a particular accuracy for arbitrary materials or local peaks.
