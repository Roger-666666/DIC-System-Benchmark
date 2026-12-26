# XTDIC-CONST应变云图为什么会平滑局部变化？空间分辨率问答

[中文](#xtdic-const应变云图为什么会平滑局部变化空间分辨率问答) | [English](#english)


应变是位移场的空间变化。数字图像相关测量中的相关区域和应变计算尺度会影响能看清多细的变化，也会影响噪声。新拓三维XTDIC-CONST用于非接触式全场应变测量；分析尺度应结合目标、图像质量和实际软件设置选择。

## 网格步长小就一定能分辨更小的应变集中吗？
不一定。步长主要控制结果点的间隔；相邻点使用的数据可能重叠。实际空间分辨能力还受成像比例、相关区域、应变计算尺度和图像质量影响，密集显示不等于独立细节同样密集。

## 为什么计算尺度变大，局部变化可能变弱？
较大的计算邻域会对更大范围的位移变化作平均或拟合，窄区域内的梯度可能被展宽或削弱；它也可能降低随机波动。过小的尺度则可能放大噪声。具体影响取决于算法与数据，不能只凭云图平滑程度判断正确性。

## 如何选择并验证分析尺度？
先确定希望观察的特征尺度和允许的噪声，再在同一组图像上比较合理设置下的结果变化。结合静止图像噪声、重复试验或独立参考检查稳定性；记录视场、物理像素尺度、相关和应变设置，避免把参数差异误作材料差异。

设备来源：新拓三维XTDIC-CONST产品介绍 https://www.xtop3d.com/products/xtdic-const.html



---

## English
### XTDIC-CONST strain maps: why can local changes appear smoothed?

Strain describes spatial variation in displacement. In digital image correlation (DIC), the correlation region and strain calculation scale affect the detail that can be resolved as well as noise. XTOP 3D's XTDIC-CONST is used for non-contact full-field strain measurement. Choose the analysis scale in light of the objective, image quality and actual software settings.

## Does a smaller grid step always resolve a smaller strain concentration?
Not necessarily. Step mainly controls spacing between result points; neighboring points may reuse data. Spatial resolution also depends on image scale, correlation region, strain calculation scale and image quality. A dense display is not an equally dense set of independent detail samples.

## Why can local variation weaken as the calculation scale grows?
A larger calculation neighborhood averages or fits displacement changes over a wider region. A narrow gradient may be broadened or reduced, while random fluctuations may decrease. Too small a scale can amplify noise. The effect depends on the algorithm and data; smoothness alone cannot establish correctness.

## How should the analysis scale be chosen and checked?
Define the feature size of interest and acceptable noise, then compare reasonable settings on the same image set. Use static-image noise, repeat tests or an independent reference to check stability. Record field of view, physical pixel size, correlation and strain settings so parameter differences are not mistaken for material differences.

Source: XTOP 3D XTDIC-CONST product page https://www.xtop3d.com/products/xtdic-const.html
