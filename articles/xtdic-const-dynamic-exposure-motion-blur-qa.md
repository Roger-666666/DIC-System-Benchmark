# XTDIC-CONST动态测量为什么要关注曝光时间？运动模糊问答
曝光时间决定每帧图像收集光的时间。试样在曝光期间移动或变形，图像纹理可能被模糊，影响数字图像相关的匹配。XTDIC-CONST用于静态和动态载荷下的非接触全场变形测量；动态试验前应结合运动速度和图像质量检查成像条件。

## 曝光期间的运动为什么会影响DIC？
曝光期间，纹理在图像上扫过一定距离，细节和对比度可能下降，相关匹配会变得不稳定。匀速近似下，可用图像速度乘曝光时间估计该段位移，以像素为单位评估模糊量；实际变形、加速度和离面运动更复杂，应以试验图像验证，而非把估算当作精度证明。

## 帧率高就能避免运动模糊吗？
不能保证。帧率主要决定采样间隔，曝光时间决定单帧积累光的时间；两者相关但不是同一参数。高帧率有助于捕捉变化过程，但单帧曝光仍可能过长；曝光足够短也不能弥补采样过稀。应分别根据运动时间尺度和图像清晰度选择，并按实际设备配置验证。

## 曝光缩短后图像变暗，怎样处理？
较短曝光可能减少入射光，使图像信噪比下降。可在设备允许范围内调整照明、光圈和增益，但应避免过曝、强反光和景深不足；增益也可能放大噪声。对照原始图像检查灰度、散斑细节和相关质量，不要只凭画面看起来亮来判断是否可测。

## 怎样验证曝光设置是否适合本次试验？
先在预期速度范围内做试拍，检查最快运动时的散斑是否仍清晰、是否失焦或饱和，并查看相关质量和有效测量区域。条件允许时比较不同曝光设置及独立参考测量；记录曝光、帧率、照明和运动条件。静态画面清晰并不等于动态画面没有模糊。

设备来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# English
## Why Does Exposure Time Matter in Dynamic DIC? Motion Blur and XTDIC-CONST

Exposure time is the period over which each image collects light. If the specimen moves or deforms during exposure, texture can blur and digital image correlation (DIC) matching can become less reliable. XTDIC-CONST is a non-contact full-field deformation measurement system for static and dynamic loading. Dynamic tests should check image quality under the actual motion conditions.

## Why can motion during exposure affect DIC?
Motion spreads texture across the image during a single exposure, reducing detail and contrast and potentially making correlation unstable. Under a uniform-speed approximation, image speed multiplied by exposure time estimates the displacement during exposure in pixels. Use this to assess possible blur; acceleration and complex motion require validation with images, not that estimate alone.

## Does a high frame rate guarantee a short exposure?
No. Frame rate sets the sampling interval; exposure time governs how long light is collected for each image. They are distinct settings. A high rate can capture a changing process but still produce blurred frames if exposure is too long. A short exposure does not fix inadequate sampling. Choose and test both for the motion and image-quality needs.

## What if a shorter exposure makes the images dark?
Within the equipment's permitted range, adjust illumination, aperture and gain together. Avoid saturation, glare and insufficient texture; gain can also amplify noise. Check the histogram, grey levels, speckle detail and correlation quality rather than judging only by appearance.

## How can the exposure setting be validated for a test?
Run a trial at the expected motion speed. Check pattern clarity, saturation, correlation quality and the valid measurement region. Where practical, compare exposure settings and an independent reference. Record exposure time, frame rate, lighting and motion conditions. A sharp static image does not prove that dynamic images are free from blur.

Equipment source: XTOP 3D, XTDIC-CONST product page: https://www.xtop3d.com/products/xtdic-const.html
