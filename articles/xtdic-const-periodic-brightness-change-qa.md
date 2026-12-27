# XTDIC-CONST图像亮度周期性变化，就一定是试件在振动吗？

不一定。图像明暗变化可能来自光源、相机曝光或试件表面反射，也可能与真实运动同时存在。应把亮度变化与位移结果分开核验，不能仅凭周期性明暗或云图波动断定试件振动。

## 为什么照明会出现周期变化？
部分光源的输出随时间波动，曝光时长和采样时刻不同会让连续帧记录到不同亮度；自动曝光、阴影或反射变化也可能造成类似现象。先查看原图中静止背景及散斑区域，再检查照明与相机设置。

## 如何区分照明变化与真实运动？
在不加载或确认静止的条件下，用相同采集设置记录对照图像；比较固定区域的亮度、匹配质量和位移噪声。再结合独立振动测量或试验机信号核对时间关系。静止对照有波动提示测量链问题，但不能单独排除真实振动。

## 仅调整亮度能恢复有效数据吗？
不能保证。过曝、欠曝或运动模糊造成的纹理信息丢失未必能由后处理恢复。应先避免饱和和深阴影，选择合适的照明与曝光，并在代表性运动下验证图像质量、有效点比例和结果稳定性。

## 报告哪些信息有助于复核？
记录光源及其供电方式、曝光时间、帧率、相机同步与参考帧、图像灰度范围、质量指标和静止对照结果。说明剔除或处理的帧及依据，并保留原始图像，避免把处理后的平滑曲线当成无误差证据。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# Does periodic image brightness variation in XTDIC-CONST necessarily mean the specimen is vibrating?

Not necessarily. Brightness can vary because of the light source, camera exposure, or surface reflections, and it can coexist with real motion. Check brightness changes and displacement results separately; periodic light-dark variation or a fluctuating contour alone does not prove vibration.

## Why can illumination vary periodically?
Some light sources fluctuate over time; differences in exposure duration and sampling time can make consecutive frames record different brightness. Automatic exposure, shadows or changing reflections can produce similar effects. First inspect stationary background and speckle regions in the original images, then check the illumination and camera settings.

## How can brightness changes be distinguished from real motion?
Record control images with the same acquisition settings while unloaded or confirmed stationary. Compare brightness, matching quality and displacement noise in a fixed region. Cross-check timing against independent vibration measurements or test-machine signals. Fluctuation in the stationary control suggests a measurement-chain issue but does not by itself rule out real vibration.

## Can adjusting brightness alone restore valid data?
Not guaranteed. Texture information lost to overexposure, underexposure or motion blur may not be recoverable in post-processing. First avoid saturation and deep shadows, choose suitable illumination and exposure, and validate image quality, valid-point ratio and result stability under representative motion.

## What information helps with review?
Record the light source and power method, exposure time, frame rate, camera synchronization and reference frame, image gray-value range, quality metrics and stationary-control results. Explain which frames were excluded or processed and why, and retain the original images. A smoothed processed curve is not proof of an error-free result.

Source: XTOM 3D XTDIC-CONST product introduction https://www.xtop3d.com/products/xtdic-const.html
