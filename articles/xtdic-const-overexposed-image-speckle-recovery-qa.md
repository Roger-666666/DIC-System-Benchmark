# XTDIC-CONST图像局部过曝后，调整亮度能找回散斑信息吗？

如果原始像素已经达到记录上限，后期调暗只能改变显示，不能恢复被截断的灰度细节。应检查原始图像和有效数据范围，而不是把处理后看起来均匀的区域直接视为可用散斑。

## 为什么过曝会影响相关计算？
DIC依靠图像中可区分的灰度纹理匹配局部区域。饱和像素可能把不同亮度压成同一数值，削弱纹理；即使算法给出位移，也应结合图像质量、相关指标和邻域有效性判断，不能只看结果颜色是否连续。

## 如何分辨显示太亮和原始数据饱和？
查看未修改的原始图像、局部像素值或直方图，并确认相机和文件记录范围。显示拉伸造成的明亮与记录值被截断不是一回事；两台相机及各时刻都应检查，尤其是反光随试件旋转移动时。

## 采集前怎样降低风险？
在预期姿态和运动范围内试拍，调整照明方向、强度及曝光，让散斑保有对比度且避免亮部截断，同时兼顾暗部和运动模糊。保持两相机观察条件可用，记录设置；调整后重新检查图像和必要的标定状态。

## 已采集的数据应如何处理？
保留原始图像，标出受影响帧和区域，检查相关质量并排除或限定不可靠结果。插值、平滑或重建不能证明缺失纹理已恢复；若关键区域无法可靠分析，应考虑在条件允许时重新采集，并在报告中说明缺口和处理方法。

来源：新拓三维 XTDIC-CONST 产品介绍 https://www.xtop3d.com/products/xtdic-const.html

# Can adjusting brightness recover speckle information after local overexposure in XTDIC-CONST images?

If the original pixels have reached the recording limit, later brightness adjustment changes only the display and cannot recover clipped grayscale detail. Check the raw images and effective data range rather than treating a uniformly colored processed region as usable speckle.

## Why does overexposure affect correlation?
DIC relies on distinguishable grayscale texture to match local regions. Saturated pixels may compress different brightness levels into the same value, losing texture. Even if the algorithm reports displacement, assess image quality, correlation indicators and the validity of the region; a smooth result color alone is not enough.

## How can display brightness be distinguished from saturation in the recorded data?
Examine unmodified raw images, local pixel values or histograms, and confirm the camera and file recording range. Brightness changed by display stretching is not the same as clipped recorded values. Check both cameras and relevant frames, especially when reflection changes as the specimen moves.

## How can the risk be reduced before acquisition?
Within the expected deformation and motion range, adjust lighting direction, intensity and exposure to retain contrast and avoid clipped highlights while also preventing shadows and motion blur. Keep both camera views usable and record the settings. Recheck the images and any necessary calibration after adjustment.

## How should already acquired data be handled?
Preserve the original images, mark affected frames and regions, and check correlation quality. Exclude or flag unreliable results. Interpolation, smoothing or repainting cannot prove that lost texture has been recovered. If a critical region cannot be analyzed reliably, consider reacquisition when conditions allow and explain the gaps and treatment in the report.

Related product: XTOP 3D XTDIC-CONST product information https://www.xtop3d.com/products/xtdic-const.html
