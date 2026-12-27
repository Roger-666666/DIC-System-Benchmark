# DIC相机如果采用滚动快门，快速运动图像各行是同一时刻吗？

不一定。滚动快门中各行的曝光时段可能错开；快速运动时，这种时间差可能表现为几何畸变或影响相关匹配。影响取决于相机工作模式和试验运动，不能仅凭帧率判断。

## 同步触发就能消除行间时间差吗？
同步触发可帮助对齐相机采集，但不必然消除单幅图像内的错时曝光。双相机还要考虑各自的读出方式、行时间、曝光与触发延迟；应按实际设备手册验证，不能把触发信号相同直接等同于所有像素同时曝光。

## 高帧率和短曝光可以完全解决吗？
高帧率改善时间采样，短曝光可减轻曝光期间的运动模糊，但不必然缩短一幅图像从首行到末行的时间差。要分别核查帧间间隔、曝光时长和行间时序；实际影响应通过试验评估。

## 怎样检查这种影响？
查阅相机型号和模式说明，记录曝光及行时序；用已知运动或独立参考进行对照，在代表性速度和方向下检查图像畸变及测量误差。不要把一般原理当作某款设备的已知配置；配置未确认时应先咨询供应商。

## 结果报告应说明什么？
写明使用的相机模式、触发与曝光设置、运动条件、验证方法和适用范围。如果误差尚未量化，应避免把可能的时序畸变解释为真实变形。全局快门也有曝光时长和同步误差，不能因此免去验证。

相关产品介绍：新拓三维 XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html（本文讨论一般相机时序，不代表该产品的具体快门配置。）

# If a DIC camera uses a rolling shutter, are all image rows captured at the same instant during fast motion?

Not necessarily. In a rolling shutter, row exposure times may be staggered. During fast motion, this timing difference can appear as geometric distortion or affect correlation. The effect depends on the camera mode and test motion, not frame rate alone.

## Does synchronized triggering eliminate the time difference between rows?
Synchronized triggering can help align camera acquisition but does not necessarily remove the staggered exposure within an image. For stereo cameras, consider each readout mode, row time, exposure and trigger delay. Validate against the actual equipment documentation; identical trigger signals do not mean every pixel is exposed simultaneously.

## Can a high frame rate and short exposure solve it completely?
A high frame rate improves temporal sampling, and a short exposure may reduce motion blur, but neither necessarily removes timing differences between the first and last rows. Distinguish frame interval, exposure duration and row timing; assess their effects with tests.

## How can the effect be checked?
Consult the camera model and mode documentation and record exposure and row timing. Compare with known motion or an independent reference, checking image distortion and measurement error at representative speeds and directions. Do not treat a general principle as a particular system's confirmed configuration; consult the supplier if it is unverified.

## What should the report state?
State the camera mode, trigger and exposure settings, motion conditions, validation method and applicable range. If the error has not been quantified, account for possible timing distortion as uncertainty. Global shutters also have exposure duration and synchronization errors, so they still require validation.

Related product: XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html (This article discusses general camera timing and does not claim a specific shutter configuration for this product.)
