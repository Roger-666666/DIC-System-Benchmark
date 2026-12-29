# DIC散斑图像锐化后看起来更清楚，就能直接用于相关计算吗？

不能仅凭视觉清晰度决定。锐化会改变像素灰度分布，也可能放大噪声或产生边缘伪影；它未必能恢复失焦或运动模糊丢失的信息。处理后的图像是否适合相关计算，需要针对具体处理流程和测量任务验证。

## 为什么锐化可能影响相关结果？

DIC利用参考图和变形图中的灰度纹理寻找对应关系。锐化改变局部灰度梯度；若处理随图像内容或时间变化，参考与变形图的变化可能不再只反映真实变形。即使处理一致，也应评估它对位移偏差和噪声的影响。

## 发现图像模糊时应先做什么？

优先检查对焦、景深、照明、曝光时间和试样运动，并在试验条件允许时改善采集。检查散斑尺寸、对比度和饱和区域；不要把后期锐化当作重新采集的等价替代。保存未经处理的原始图像。

## 如果确需预处理，应如何验证？

保留原图与处理副本，记录算法和参数，并对参考图与变形图采用受控、可复现的流程。用静态序列和已知位移或其他独立参考，在相同采集条件下比较处理前后的偏差、噪声、有效区域和相关质量；验证应覆盖实际工况。

## 报告中应说明哪些信息？

说明图像采集条件、是否预处理、方法和参数、参考帧、相关设置及验证结果。标明失效和低质量区域，保留原始数据以便复核；不能只展示锐化后的图片或更平滑的云图就认定精度提高。

相关产品介绍：新拓三维 XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html （本文讨论一般DIC图像处理原则，不代表产品具备或需要特定锐化功能。）

# A sharper-looking DIC speckle image: can it be used directly for correlation?

Visual sharpness alone is not enough to decide. Sharpening changes pixel intensity distributions and can amplify noise or introduce edge artifacts; it may not recover information lost to defocus or motion blur. Suitability for correlation must be validated for the specific processing workflow and measurement task.

## Why can sharpening affect correlation?

DIC finds correspondences using the grayscale texture in reference and deformed images. Sharpening changes local intensity gradients. If processing varies with image content or time, differences may no longer reflect only real deformation. Even consistent processing should be assessed for displacement bias and noise.

## What should be checked when images are blurred?

First check focus, depth of field, lighting, exposure time and specimen motion, improving acquisition if the test permits. Inspect speckle size, contrast and saturated regions. Do not treat post-sharpening as equivalent to reacquisition; retain unprocessed originals.

## How should necessary preprocessing be validated?

Retain originals and processed copies, record the algorithm and parameters, and apply a controlled, reproducible workflow to reference and deformed images. Under the same acquisition conditions, compare bias, noise, valid area and correlation quality before and after processing using a static sequence and known displacement or another independent reference. Validation should cover actual conditions.

## What should be reported?

Report acquisition conditions, whether preprocessing was used, method and parameters, reference frame, correlation settings and validation results. Mark invalid and low-quality areas and retain raw data for review. Sharpened images or smoother maps alone do not establish improved accuracy.

Related product: XTOP 3D XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html (This article discusses general DIC image-processing principles and does not imply that the product provides or requires a specific sharpening feature.)
