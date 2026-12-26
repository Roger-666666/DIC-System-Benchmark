# XTDIC-CONST如何选择二维或三维测量？离面运动与方案判断

[中文](#zh) | [English](#en)

<a id="zh"></a>
## 中文

XTDIC-CONST是新拓三维的非接触式全场应变测量系统，官网介绍其支持平面二维和曲面三维变形测量。选择方案时，应先看试件运动、关注区域和结果用途，而不是只看相机数量。以下是通用选型与复核思路，不对应真实客户或测试结果。

## 二维DIC适合什么情况？
二维DIC一般分析图像平面内运动。表面近似平面、离面运动可忽略而目标是面内位移或应变时，可评估二维方案是否足够。薄或平整的试件加载时仍可能弯曲或转动，应在实际条件下确认。

## 离面运动为什么影响二维结果？
试件靠近或远离相机时，透视成像尺度可能改变，即使实际面内尺寸没有相应变化，图像纹理间距也可能变化。弯曲、转动和夹具移动也会影响判断。误差取决于成像几何及运动，不能套用一个通用阈值。

## 三维DIC能消除所有误差吗？
不能。双相机三维方案可重建两侧共同看见的表面，有助于分析离面位移，但结果仍依赖标定、同步、散斑、曝光和匹配质量。遮挡或反光区域可能无效；不能因为云图连续就认定测量准确。

## 选用XTDIC-CONST时应先明确什么？
先列出试件形状、预计运动方向和幅度、视场、关注部位、加载速度及结果用途。对三维方案，确认关键区域在两侧共同视野内，整个加载过程中都无遮挡；结合实际配置与设备说明确认方案，而非直接套用其他试验设置。

## 如何验证和报告测量结果？
在实际视场与加载条件下检查标定和试拍图像，必要时用已知运动或独立方法核对关键区域并比较重复试验。记录相机、镜头、参考帧和处理参数；说明坐标系、有效区域以及二维方案的离面假设，标记无效点。
参考：新拓三维XTDIC-CONST产品介绍 https://www.xtop3d.com/products/xtdic-const.html

<a id="en"></a>
## English: Choosing 2D or 3D measurement with XTDIC-CONST

XTDIC-CONST is XTOP 3D's non-contact full-field strain measurement system. Its product page describes planar 2D and curved-surface 3D deformation measurement. Choose a setup based on specimen motion, the region of interest and the intended use of the results, not camera count alone. This is a general selection and verification guide, not a real customer or test result.

### When is 2D DIC suitable?
2D DIC generally analyses motion in the image plane. If the surface is approximately planar, out-of-plane motion is negligible and the goal is in-plane displacement or strain, a 2D setup may be sufficient. Even thin or flat specimens can bend or rotate under load, so check this assumption under actual conditions.

### Why can out-of-plane motion affect a 2D result?
As a specimen moves toward or away from the camera, perspective magnification may change even without an in-plane size change, altering apparent texture spacing. Bending, rotation and fixture motion can also affect interpretation. The error depends on imaging geometry and motion; there is no universal threshold to apply blindly.

### Does 3D DIC eliminate all errors?
No. A stereo setup can reconstruct the surface visible to both cameras and help analyse out-of-plane displacement, but the result still depends on calibration, synchronization, speckle, exposure and matching quality. Occluded or reflective regions may be invalid. A smooth map does not automatically prove accuracy.

### What should be defined before selecting an XTDIC-CONST setup?
List specimen shape, expected motion direction and magnitude, field of view, target region, loading speed and intended use. For stereo measurement, ensure the critical area remains in both cameras' common view without occlusion throughout loading. Confirm the arrangement against the actual configuration and equipment documentation rather than copying another test setup.

### How should results be validated and reported?
Check calibration and trial images under the actual field-of-view and loading conditions. Where appropriate, use a known motion or an independent method to check key regions and compare repeated tests. Record cameras, lenses, reference frame and processing settings; report the coordinate system, valid regions and the out-of-plane assumption for 2D, and mark invalid points.

Source: XTOP 3D, XTDIC-CONST product description: https://www.xtop3d.com/products/xtdic-const.html
