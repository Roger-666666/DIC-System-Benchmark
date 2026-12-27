# XTDIC-CONST双相机重新对焦后，还能直接沿用原来的标定吗？

不应未经验证直接沿用。对焦、镜头或相机姿态变化可能改变成像几何或相对关系；是否需要重新标定应按设备使用要求确认。关键尺寸测量前应在实际工作状态下验证，必要时重新标定，而不是只看画面是否清晰。

## 清晰图像为什么不能代替几何验证？
清晰度关系到纹理识别，而立体重建还依赖相机内参、畸变和相对位置。图像看起来清晰并不能证明旧参数仍适用。可用适合工作体积的已知几何对象进行独立检查，并按规定评估误差。

## 哪些操作值得重新检查标定？
调焦、改变镜头或光圈、移动相机支架、碰撞以及明显的环境变化后，都应参照设备流程检查。不同操作影响程度不同；对可能改变几何关系的情况先验证或重新标定，再固定设置进行试验。

## 已有数据是否一定作废？
不一定，需区分变动前后的数据并查验记录。若变动发生在采集期间，旧标定可能不适用于后续帧；应依据独立验证、设备流程和任务允许的不确定度评估，无法追溯时明确限制，必要时重测。

## 报告需要保留哪些记录？
记录标定时间和所用参数、镜头及对焦设置、工作距离与视野、相机安装状态、验证对象及结果、变动发生的时间和处理决定。对比不同试验时，连同参考帧、坐标系及有效区域一起说明。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

---

# Can the original calibration be reused after refocusing both XTDIC-CONST cameras?

Do not reuse it without verification. Changes to focus, lenses or camera pose may alter imaging geometry or the relative camera relationship. Follow the equipment's instructions to determine whether recalibration is needed. Before critical dimensional measurements, verify the system in its actual working condition and recalibrate if necessary, rather than judging by image sharpness alone.

## Why is a sharp image not a substitute for geometric verification?
Sharpness affects texture recognition, while stereo reconstruction also depends on camera intrinsics, distortion and relative position. A clear image does not prove that the old parameters remain valid. Check independently with an object of known geometry suited to the working volume, and evaluate the error as prescribed.

## Which changes warrant a calibration check?
Check according to the equipment procedure after refocusing, changing a lens or aperture, moving a camera support, an impact, or a significant environmental change. The effects differ; where geometry may have changed, verify or recalibrate first, then fix the settings for the test.

## Are existing data necessarily invalid?
Not necessarily. Separate data from before and after the change and check the records. If the change occurred during acquisition, the old calibration may not apply to later frames. Assess using independent verification, the equipment procedure and the uncertainty allowed for the task; state limitations when traceability is unavailable, and repeat measurements if necessary.

## What should the report retain?
Record the calibration time and parameters, lens and focus settings, working distance and field of view, camera mounting state, verification object and results, the time of the change and the decision taken. When comparing tests, also describe the reference frame, coordinate system and valid region.

Source: XTOP 3D, XTDIC-CONST product introduction: https://www.xtop3d.com/products/xtdic-const.html
