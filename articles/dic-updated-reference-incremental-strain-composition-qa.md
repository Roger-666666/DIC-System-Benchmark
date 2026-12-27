# DIC逐帧更新参考图像后，各帧应变能直接相加得到总应变吗？

不一定。逐帧结果的参考状态、坐标方向和应变量定义可能随时间变化；尤其在大变形或转动下，直接相加各帧应变分量通常不能得到相对于初始状态的总应变。应确认软件的参考更新与输出定义。

## 为什么逐帧更新参考？
相邻图像之间的变化较小时，逐帧相关有时有助于维持跟踪，但每一步误差也可能传递和累积。它并不保证散斑损坏、遮挡或离开视野后的材料点仍能可靠跟踪。

## 为什么不能简单相加？
各增量可能描述不同构形和方向。有限变形下，应按材料点的运动映射复合变形，再依据选定的应变定义从总变形计算；小变形、小转动且坐标和定义一致时，相加才可能是近似。不要把同一像素位置误当成始终相同的材料点。

## 换参考后怎样检查连续性？
记录参考帧、更新时刻和坐标系，检查更新前后共同可跟踪区域的位移与相关质量。对失相关或遮挡区标记无效，不用插值结果掩盖缺测；若参考改变或跟踪重启，应说明曲线对应的参考状态。

## 如何验证累计结果？
在可行范围内，将累计结果与固定初始参考的分析或独立位移测量比较，并用已知位移、刚体运动或重复试验检查漂移。比较时统一材料位置、时间、坐标和应变定义，报告处理方法及不确定度。

相关产品介绍：新拓三维 XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html（本文讨论一般DIC分析原则，不代表该产品的具体参考更新功能或输出定义。）

---

# Can frame-by-frame DIC strains be added directly to obtain total strain when the reference image is updated?

Not necessarily. The reference state, coordinate directions and strain definition of incremental results can change over time. Especially under large deformation or rotation, adding strain components from successive frames is not equivalent to strain relative to the initial state. Check the software's reference-update method and output definition.

## Why update the reference frame?
Updating can keep the deformation between matched images smaller and help maintain correlation. Each incremental result, however, is referenced to a later configuration rather than the original one. Tracking the same material points and understanding how increments are combined remain essential.

## Why is simple addition unreliable?
Increments can be expressed in different configurations and directions. For finite deformation, the deformation gradients should be composed consistently and the chosen total strain measure calculated from the result. Direct addition may approximate the result for small strains and rotations in a common coordinate system, but should not be assumed valid across discontinuities or lost tracking.

## How can continuity be checked?
Record the reference-update interval, masks and tracking status. Check overlap of valid regions and consistency of coordinates and material-point tracking. Do not treat cracks, out-of-view regions or failed correlations as continuous data; examine accumulated drift and consult the software's diagnostics and definitions.

## How can accumulated results be validated?
Where feasible, compare with an initial-reference analysis or an independently known deformation and check representative points throughout the sequence. Document the tracked material points, timing, coordinates and strain definition, together with limitations and uncertainty.

Related product: XTDIC-CONST, XTOP3D: https://www.xtop3d.com/products/xtdic-const.html. This article discusses general DIC principles; it does not assert a particular reference-update method or output definition for the product.
