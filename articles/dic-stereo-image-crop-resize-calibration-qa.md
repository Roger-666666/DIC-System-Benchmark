# DIC双相机图像裁剪或缩放后，还能直接使用原标定吗？

不能仅凭图像看起来正常就沿用。裁剪会改变像素坐标原点，缩放会改变像素尺度并可能引入重采样；双相机图像及标定参数必须保持一致。是否支持参数转换，以所用软件的说明和验证结果为准。

## 裁剪改变了什么？
裁剪后的像素坐标相对原图偏移。若重建仍按原坐标解释，匹配点可能对应错误的射线；左右图裁剪区域或偏移不一致还可能影响对应关系。保留原始图像及裁剪参数，不要只保留处理后的图片。

## 缩放只改变显示大小吗？
显示缩放不一定改变测量数据；另存为不同分辨率则改变采样格点。插值可能改变散斑灰度和噪声，非等比例缩放还会改变各方向的像素尺度。应区分显示操作与对测量文件的实际处理。

## 应如何处理已有数据？
优先使用与标定匹配的原始分辨率和采集设置。若必须处理图像，按软件或设备供应商支持的流程同步处理左右图及相关参数；无法确认转换正确性时，使用相同设置重新标定并保留处理记录。

## 如何验证处理后的结果？
用已知尺寸或位移的独立对象，在工作范围内多个位置检查三维重建和位移；对比原始图像流程，检查边缘、残差和跟踪质量。记录裁剪偏移、缩放比例、插值方式及软件版本，并报告验证范围与不确定度。

相关产品介绍：新拓三维 XTDIC-CONST https://www.xtop3d.com/products/xtdic-const.html（本文讨论一般图像处理原则，不代表该产品支持特定的标定参数转换。）

---

# Can the original calibration be used directly after cropping or resizing stereo DIC images?

Do not assume so merely because the images look normal. Cropping changes the pixel-coordinate origin; resizing changes pixel scale and may introduce resampling. Both camera images and calibration parameters must remain consistent. Whether a parameter transformation is supported depends on the software's documentation and validation.

## What does cropping change?
Cropped pixel coordinates are shifted relative to the original image. Interpreting them in the old coordinates can produce incorrect epipolar geometry; different crop regions or offsets in the two views can also affect correspondence. Keep the original images and crop parameters, not just the processed files.

## Does resizing only change the display size?
Display zoom does not necessarily change measurement data. Saving at another resolution changes sampling; interpolation can alter gray levels and noise, and nonuniform scaling changes pixel scale differently in each direction. Distinguish display operations from actual processing of the measurement files.

## How should existing data be handled?
Prefer the original resolution and acquisition settings that match the calibration. If images must be processed, follow a workflow supported by the software or equipment supplier for both views and the associated parameters. If the transformation cannot be verified, recalibrate with the same settings and retain the processing record.

## How should the processed result be checked?
Compare against an independent verification object, checking stereo reconstruction and results at several positions in the working volume. Compare with the original-image workflow where possible. Record the crop, scaling, interpolation and software version, and reassess traceable accuracy and uncertainty.

Related product: [XTDIC-CONST](https://www.xtop3d.com/products/xtdic-const.html). This article discusses general image-processing principles and does not claim that the product supports a particular calibration-parameter transformation.
