# XTDIC-CONST试验中测量区域移出视野，后面的位移还能继续比较吗？

不能直接把失去观测的区域当作连续有效数据。DIC跟踪依赖可见且可匹配的表面纹理；试件移动、转动或遮挡使目标区域离开任一必要视野后，该区域的结果需要按有效性判断。重新进入视野也不自动证明与之前的跟踪连续。

## 为什么重新看到散斑不等于连续跟踪？
中间缺失的图像无法提供该段运动轨迹；重新出现的纹理也可能因姿态、焦点或遮挡改变而匹配失败。应检查原始图像、有效点和相关质量，并确认实际采用的参考与匹配方式，不能仅凭云图有颜色判断有效。

## 试验前怎样减少视野丢失？
根据预期位移、转动和变形范围预留视野余量，同时检查两相机可共同观察的区域、夹具遮挡与焦深。大视野和空间细节往往需要权衡；在代表性运动范围内试拍并确认所需部位始终可见。

## 能否把前后两段曲线直接接起来？
不宜未经核验拼接。两段若使用不同参考帧或点位，数值零点及物理对应关系可能不同。应明确缺失区间、重新关联方法和不确定度；无法验证连续性时分别报告，不用插值掩盖未观测的过程。

## 报告应记录什么？
记录相机视野、目标区域、参考帧、有效点范围、丢失及重新出现的时间、判定准则和处理方法。保留原始图像与质量信息，将无效或未观测区与真实位移变化区分开。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

---

# Can displacement still be compared after the measurement region leaves the field of view?

No. Do not treat an unobserved region as continuously valid data. DIC tracking relies on visible, matchable surface texture. When movement, rotation or occlusion takes the region out of a required view, assess validity; its return to view does not itself prove continuity with the earlier tracking.

## Why does seeing the speckles again not prove continuous tracking?
Missing images do not provide the trajectory through the gap. The reappearing texture may have changed, gone out of focus or been occluded, causing a mismatch. Inspect the original images, valid points and correlation quality, and confirm the reference and matching method. A colored contour alone does not establish validity.

## How can loss of view be reduced before a test?
Allow a field-of-view margin for expected translation, rotation and deformation. Check the common view of both cameras, fixture occlusion and depth. A wider view trades off with spatial detail; follow a representative motion path and confirm the required region remains visible.

## Can the two curves be joined directly?
Not without verification. The segments may use different reference frames or points, with different origins and physical correspondence. Identify the missing interval, reassociation method and uncertainty. If continuity cannot be validated, report the segments separately rather than interpolating the unobserved process.

## What should the report record?
Record the camera views, target region, reference frame, valid range, times of loss and return, validity criteria and processing. Preserve the original images and quality information; distinguish invalid or unobserved regions from actual displacement changes.

Source: XTOP 3D, XTDIC-CONST product introduction: https://www.xtop3d.com/products/xtdic-const.html
